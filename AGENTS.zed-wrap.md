# Zed-wrap fork: rebase conflicts and releases

This repo forks `zed-industries/zed` to ship one extra feature, editor tab wrapping (`tab_bar.wrap_tabs`). `main` is always the latest upstream stable tag plus exactly one commit, "personal: Zed-wrap - tab wrapping patches + CI". `.github/workflows/personal-build.yml` re-rebases that commit onto every new stable tag and publishes a macOS release that the installed app auto-updates from.

Use this file when a `personal build` run is red, when anything on `main` needs a manual change, or before adding fork-specific content.

## Rules

- **Diagnose on request, change on approval.** The owner asks why a run failed and decides whether to fix it. Push only after that go-ahead: a published release self-installs on the owner's machine.
- **Work in a throwaway worktree** created from `fork/main`, and delete it afterwards.
- **Keep the owner's primary checkout equal to `fork/main`.** After every push, fetch and hard-reset it without asking, aborting a stuck merge first. If it has uncommitted changes, stash them with a message instead of discarding them, and say so. The owner asked for this to happen without a question each time.
- **Let CI build.** Local `cargo` builds are heavy and the owner asks for them only on request. The check in step 4 replaces compiling.
- **Keep fork-only material in fork-owned files**: this file, `.opencode/`, `.github/workflows/personal-build.yml`, the README title and blurb. Each fork edit inside an upstream-owned file becomes a rebase conflict the next time upstream touches that spot. The patch has to edit `crates/**`; everything else stays out of shared files, which is why the setting has no page under `docs/`.
- **Land every change in the single patch commit** with `git commit --amend`. The next rebase replays the top commit only and silently drops anything beneath it.
- **Leave the README without the "reviewed this PR" marker.** That repo-wide rule is for PRs to upstream; the owner removed the marker from this fork on purpose.

Remote names below are the owner's checkout's: `fork` is this repo, `origin` is upstream. Run `git remote -v` to map them in any other clone.

## Reading a run

| Run | Meaning | Action |
| --- | --- | --- |
| `sync` red, log ends with `conflict outside .github/workflows` | Upstream changed code the patch commit touches. Conflicts under `.github/workflows/` never get here: the sync job settles those itself. | Steps 1–6. |
| `sync` red, `failed to push some refs` | `main` moved while the run waited for a runner, usually because of a manual push. | Re-dispatch the workflow. |
| `build` cancelled with no steps | No macOS runner was assigned (free-tier capacity). | Nothing; `retry` re-dispatches up to five times, waiting 15 min, 30 min, 1 h, 2 h, then 4 h between attempts. |
| `build` red | Compile or bundling failure, usually after a manual resolution. | Read the job log, fix, then steps 2–6. |
| Green, `build` skipped | No stable tag since the last release. | Nothing. |

```sh
gh run view <run-id> --repo kbilkis/zed-WITH-TAB-WRAPPING --json jobs
gh run view <run-id> --repo kbilkis/zed-WITH-TAB-WRAPPING --job <job-id> --log | grep -E 'basing on|CONFLICT|error'
```

## Fixing a conflict

### 1. Check whether the patch still rebases

No checkout needed: `git merge-tree` performs the same rebase as CI in memory and writes nothing to any branch.

```sh
git fetch fork main
TAG=$(git ls-remote --tags https://github.com/zed-industries/zed.git 'v*' | grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+$' | sort -V | tail -1)
git fetch --no-tags https://github.com/zed-industries/zed.git "refs/tags/${TAG}"
BASE=$(git rev-parse 'FETCH_HEAD^{commit}')
git merge-tree --write-tree --merge-base="fork/main~1" "${BASE}" fork/main
```

Exit status 0 means clean: stop here, the next scheduled run will build it. Exit status 1 prints one `CONFLICT` line per file. A conflict under `.github/workflows/` needs no fixing: the sync job resolves it without a human.

### 2. Replay the rebase

```sh
WT="$(mktemp -d)/zed-wrap"
git worktree add --detach "${WT}" fork/main
git -C "${WT}" rebase --onto "${BASE}" HEAD~1
```

Done when `git -C "${WT}" diff --name-only --diff-filter=U` lists the same files as step 1.

### 3. Resolve each file

- `git -C "${WT}" diff -- path/to/file` shows both sides: upstream's new code and the patch.
- `git -C "${WT}" diff fork/main~1 fork/main -- path/to/file` shows what the patch changed there before the rebase.
- Keep upstream's change and the patch's feature together.

Read the whole function, not only the lines between the markers. Around code the patch re-indented, git draws the markers a few lines off, so lines outside them can be wrong too.

Files under `.github/workflows/` are never merged by hand: step 5 restores that directory from the old `main` anyway. When git stops on such a file, resolve the source files first, then run step 5's two restore lines and `GIT_EDITOR=true git rebase --continue`.

Done when `grep -cE '^(<<<<<<< |=======$|>>>>>>> )' path/to/file` prints 0 for every file. After resolving more than an import list, also run `rustfmt --check path/to/file` from the worktree root: exit status 0 means the file parses and is formatted. The first run makes rustup download the toolchain pinned by `rust-toolchain.toml`.

### 4. Prove the result without compiling

The resolved tree must be the old patch commit plus exactly upstream's changes. These commands compare the changed lines of both, ignoring indentation and order:

```sh
cd "${WT}" && git add -A
norm() { grep -E '^[+-]' | grep -vE '^(\+\+\+|---)' | sed -E 's/^[+-]//; s/^[[:space:]]+//' | sort; }
git diff -U0 "fork/main~1" "${BASE}" -- . ':!.github' ':!README.md' | norm > /tmp/upstream.txt
git diff -U0 fork/main -- . ':!.github' ':!README.md' | norm > /tmp/resolved.txt
diff /tmp/upstream.txt /tmp/resolved.txt
```

Every differing line must belong to a hunk resolved by hand where both sides rewrote the same lines, such as an import list. A difference anywhere else means git dropped or duplicated content, typically an upstream condition missing from a line the patch had re-indented. Fix it and re-run until the output passes this test.

### 5. Finish the commit

```sh
GIT_EDITOR=true git rebase --continue
git rm -rq .github/workflows
git checkout fork/main -- .github/workflows
git commit --amend --no-edit
```

The middle two lines restore `.github/workflows` byte-for-byte as it was on `main`. The sync job pushes with `GITHUB_TOKEN`, which GitHub allows to push only commits that leave workflow files unchanged. Apply an intended workflow edit after them.

Done when all three checks pass:

```sh
[ "$(git rev-parse HEAD~1)" = "${BASE}" ] && echo base-ok
git log -1 --format=%s | grep -q '^personal: Zed-wrap' && echo subject-ok
git diff --stat fork/main HEAD -- .github | grep -c .   # 0 unless a workflow changed on purpose
```

### 6. Push and let CI build

```sh
git fetch fork main
git push --force-with-lease fork HEAD:main
gh workflow run personal-build.yml --repo kbilkis/zed-WITH-TAB-WRAPPING --ref main
gh run list --repo kbilkis/zed-WITH-TAB-WRAPPING --workflow personal-build.yml --limit 1
git worktree remove --force "${WT}"
```

The fetch must directly precede the push: `--force-with-lease` compares against the last fetched `fork/main`, which protects a commit CI pushed in the meantime.

Then bring the owner's primary checkout to the new `main`. Run `git merge --abort` there first when `git status` reports a merge in progress, and stash uncommitted changes first when there are any:

```sh
git -C <primary-checkout> fetch fork main && git -C <primary-checkout> reset --hard fork/main
```

Done when `git -C <primary-checkout> rev-parse HEAD` prints the same commit as `git rev-parse fork/main`. The next session then loads this file and the `.opencode/` config from that checkout.

`sync` finishes within about a minute and the macOS build takes one to two hours. A successful run publishes a release whose notes name the base:

```sh
gh release view --repo kbilkis/zed-WITH-TAB-WRAPPING --json tagName,body --jq '"\(.tagName) \(.body)"'
```

## Reference

- **Recurring conflicts.** `crates/workspace/src/pane.rs` (the `use gpui::{…}` list and the tab construction in `render_tab`) and the first lines of `README.md`. Each new stable tag can trigger one.
- **Workflow files are a frozen snapshot.** The sync job pushes with `GITHUB_TOKEN`, which cannot change files under `.github/workflows/`, so that directory changes only when someone pushes by hand. Upstream's workflow edits never reach `main`, and the patch differs from upstream in about 19 of those files. The sync job settles any conflict there by keeping the snapshot; a conflict anywhere else still goes red.
- **Workflow behaviour.** Jobs fail visibly: `continue-on-error` on a job once hid real failures behind green runs for nine days. `retry` re-dispatches only after a build ended without reporting a real failure (no runner, lost runner), because real failures repeat. For a build that never got a runner, `needs.build.result` reads `abandoned`, not the documented `cancelled`, so the build flags its own failures in a job output and `retry` re-dispatches everything else. The cooldown between attempts grows so a chain outlasts the hours when free macOS runners are scarcest: 10:00–12:00 UTC gave a runner to 1 of 7 requests in Nov–Dec 2026, against 18 of 19 at 07:00–09:00. GitHub emails whoever triggered a failed run, and for scheduled runs the owner. The first attempt of a chain therefore emails the owner, while `retry` attempts are dispatched by the Actions bot and email nobody: a chain that runs out of retries ends silently until the next scheduled run. Issues are disabled in this repo, so an issue cannot serve as a notification channel.
