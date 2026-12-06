# GRA-LAB02 — Diagnose a Rejected Push, Resolve a Conflict, Recover a Reference

**Planned learner time:** 90 minutes. Allow **20–30 extra minutes for first-time path/evidence setup**, separate from teaching.
**Environment:** Bash + Git 2.23 or newer; earlier smoke checks used Git 2.47.3.
**Network/account requirement:** None. A local bare repository simulates the shared remote.
**Outcome:** Explain a rejected push using the graph, preserve both contributors' intent during a conflict, verify the remote, and recover a displaced local commit using reflog.

## Safety contract and workspace

Read the [lab handbook](../../lab-handbook.md), [GRA-LAB01](GRA-LAB01-explore-divergent-history-merge-rebase.md), and [conflict/recovery lesson](../lessons/GRA-L02-merge-rebase-conflicts-and-recovery.md). Do not use a real GitHub URL, credential, force-push, production repository or global configuration change.

Use one Bash terminal named **COLLAB**. We will change its directory explicitly as we switch contributors:

| Location under `week3-gitgraph-lab2` | Role |
|---|---|
| `seed` | Copy of the course app; initial shared history |
| `remote.git` | Local bare repository: Git data, no working files |
| `alice` | First contributor's clone |
| `bob` | Second contributor's clone and isolated recovery branch |

The application/source history may come from the clean Week 2 repository; alternatively use the pristine supplied starter. Only copies are changed. The course root is the outer folder containing `students/`; a student ZIP need not contain course `.git` metadata or an instructor folder.

**Part G contains two guarded `reset --hard` operations**: one deliberately displaces a committed note on `recovery-demo`, and the other restores it. These are not general cleanup commands. They are allowed only in this lab's clean Bob clone on that disposable branch. Do not copy them into other projects.

Run one numbered action at a time. A STOP message means stop manually, not close the terminal. Expected push/rebase failures are part of the exercise; do not enable `set -e` or chain them with `&&`.

Create `GRA-LAB02-evidence.txt` outside the lab directory. Save paths, graphs, errors, full IDs, conflict-stage contents and final checks. No browser DevTools is needed; terminal output is the evidence. Record any unexecuted step instead of submitting the expected output as your result.

## Part A — Build an isolated local remote (15 minutes)

### A1. Select and copy the course application

Before source inspection or any repository-changing command, check inherited Git settings:

```bash
if [ -n "${GIT_DIR+x}${GIT_WORK_TREE+x}${GIT_COMMON_DIR+x}${GIT_INDEX_FILE+x}${GIT_OBJECT_DIRECTORY+x}${GIT_ALTERNATE_OBJECT_DIRECTORIES+x}${GIT_CONFIG_COUNT+x}${GIT_CONFIG_PARAMETERS+x}" ]; then
  printf 'STOP: inherited Git context settings exist; get setup support before continuing.\n'
else
  printf 'Git context is clear.\n'
fi
```

`${NAME+x}` checks presence without printing values. Continue only with `Git context is clear.` Otherwise Git could use a different database, index or working tree despite `pwd` or `-C`, invalidating the recovery guards. Preserve organizational settings and ask for setup support; do not change global configuration. Repeat this preflight in a new terminal before resuming.

1. In **COLLAB**, check Git and select your course app:

   ```bash
   git --version
   read -r -p "Paste the absolute course app path, then press Enter: " SOURCE_APP
   ```

   Use the clean Week 2 `starter-app` path from your notes, or the pristine `students/starter-app` under the course root. Paste the path without extra quote characters. `read -r -p` prompts and saves your answer without interpreting backslashes.

2. Verify the source:

   ```bash
   printf 'Source: %s\n' "$SOURCE_APP"
   test -f "$SOURCE_APP/.gitignore" && test -f "$SOURCE_APP/backend/main.py" && test -f "$SOURCE_APP/frontend/src/App.jsx" && echo "Course app paths found"
   ls -a "$SOURCE_APP"
   ```

   Continue only with the confirmation and known course files. If `.git` is a file rather than a directory (linked worktree/submodule), STOP and select the ordinary standalone course copy.

3. If the source has a `.git` directory, inspect it without modifying it:

   ```bash
   git -C "$SOURCE_APP" status --short
   git -C "$SOURCE_APP" symbolic-ref --short HEAD
   git -C "$SOURCE_APP" log -2 --oneline
   git -C "$SOURCE_APP" remote -v
   ```

   `-C` selects a directory for that one Git command. Require clean status (no file rows), `main`, known course history, and no remotes. STOP otherwise. If the source has no `.git` entry, skip these checks; a fresh student ZIP is valid.

4. Set and check the destination:

   ```bash
   LAB_ROOT="$HOME/week3-gitgraph-lab2"
   printf 'Lab root: %s\n' "$LAB_ROOT"
   if [ -e "$LAB_ROOT" ]; then
     echo "STOP: destination exists; preserve it and use the resume section"
   else
     echo "Destination is available"
   fi
   ```

   `$HOME` is your home directory. Save the printed absolute path. Continue only with the available message.

5. Create the directory and copy:

   ```bash
   mkdir "$LAB_ROOT"
   cp -R "$SOURCE_APP" "$LAB_ROOT/seed"
   ```

   `-R` copies the directory, including existing course Git history if present. Both commands normally succeed silently. STOP on errors; do not continue into a partial copy.

6. Enter the seed:

   ```bash
   cd "$LAB_ROOT/seed"
   pwd
   ls -a
   ```

   Require the saved lab root followed by `/seed`.

### A2. Establish the seed history without discarding inherited commits

1. If the copied seed **already has `.git` as a directory**, run:

   ```bash
   git rev-parse --show-toplevel
   git status --short
   git symbolic-ref --short HEAD
   git log -2 --oneline
   ```

   Require exactly `LAB_ROOT/seed`, clean status, `main`, and your inherited commits. Skip initialization; do not create another root or delete `.git`.

2. If the seed has **no `.git` entry**, first check for an unexpected parent repository:

   ```bash
   if git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
     echo "STOP: this destination is inside another repository"
   else
     echo "Independent fresh seed: ready to initialize"
   fi
   ```

   The redirections hide output for the deliberate yes/no check. Continue only with the independent message, then run:

   ```bash
   git init
   ```

   Expect an initialized-repository message for `seed/.git`.

3. **Both routes:** in COLLAB at `seed`, set local identity and inspect:

   ```bash
   git config --local user.name "GitGraph Lab Seed"
   git config --local user.email "gitgraph-seed@example.invalid"
   printf '\n.DS_Store\n' >> .git/info/exclude
   cat .gitignore
   git status --short --untracked-files=all
   if [ -f .dockerignore ]; then cat .dockerignore; fi
   if [ -f compose.yaml ]; then cat compose.yaml; fi
   if [ -d k8s ]; then cat k8s/*.yaml; fi
   if [ -f .github/workflows/ci.yml ]; then cat .github/workflows/ci.yml; fi
   ```

   Local config writes are silent. The reserved `.invalid` address is not an account. `printf` appends Finder's `.DS_Store` metadata rule to Git's supported local exclusion list, without changing source or global settings. STOP if files include credentials, plain `.env`, unknown local configuration, generated dependencies or unrelated data. Review the optional supplied `.dockerignore`, `compose.yaml`, `k8s/` and `.github/workflows/ci.yml` as later-week source configuration, not as commands to execute; absent optional files/folders print nothing and are valid. A local Git commit/push does not run GitHub Actions. Ignore rules are not a secret scanner.

4. Check the lab status file is new:

   ```bash
   if [ -e ops/release-status.txt ]; then
     echo "STOP: status file already exists; inspect the prior attempt"
   else
     echo "Ready for a new status record"
   fi
   ```

   Continue only with Ready. Then create it:

   ```bash
   mkdir -p ops
   printf 'release_status=baseline\n' > ops/release-status.txt
   cat ops/release-status.txt
   ```

   `mkdir -p` creates the directory if needed; `>` writes the file; `\n` adds a newline. Expect `release_status=baseline`.

5. Stage only known paths and inspect **before** committing:

   ```bash
   git add -- .gitignore README.md backend frontend ops/release-status.txt
   if [ -f .dockerignore ]; then git add -- .dockerignore; fi
   if [ -f compose.yaml ]; then git add -- compose.yaml; fi
   if [ -d k8s ]; then git add -- k8s; fi
   if [ -f .github/workflows/ci.yml ]; then git add -- .github/workflows/ci.yml; fi
   git diff --cached --stat
   git diff --cached --check
   git status --short
   ```

   `--` separates paths from options, `--cached` selects staging, `--stat` summarizes, and `--check` checks whitespace. Expect only intended source/status changes and no whitespace-check output. In an inherited repo, unchanged app files do not become new changes.

6. Commit the seed state:

   ```bash
   git commit -m "baseline: add app and release-status record"
   git branch -M main
   git status --short --branch
   ```

   `-m` supplies a message; `-M` names this controlled seed branch `main`. Expect a commit summary and clean `## main`. This commit is a root only for a fresh seed; it has an inherited parent when starting from Week 2. STOP on any commit error.

### A3. Create the local remote and both clones before either contributor works

1. In **COLLAB**, still at `seed`:

   ```bash
   git clone --bare . "$LAB_ROOT/remote.git"
   git --git-dir="$LAB_ROOT/remote.git" symbolic-ref HEAD refs/heads/main
   git --git-dir="$LAB_ROOT/remote.git" show-ref
   ```

   `.` means this directory. `--bare` creates Git data without working files; `--git-dir=...` addresses that database directly. Setting symbolic HEAD is normally silent. Expect a `refs/heads/main` row from `show-ref`. This simulates Git storage, not hosted pull requests or branch protection.

2. Create **both** clones now, while remote main is still the shared baseline:

   ```bash
   git clone "$LAB_ROOT/remote.git" "$LAB_ROOT/alice"
   git clone "$LAB_ROOT/remote.git" "$LAB_ROOT/bob"
   git -C "$LAB_ROOT/alice" status --short --branch
   git -C "$LAB_ROOT/bob" status --short --branch
   git -C "$LAB_ROOT/alice" remote -v
   git -C "$LAB_ROOT/bob" remote -v
   ```

   Expect both on clean `main...origin/main`, with origins pointing only to your local `remote.git`. STOP if either path is external or either clone is not clean.
3. Save the baseline graph:

   ```bash
   git --no-pager log --graph --oneline --decorate --all
   ```

   `--no-pager` avoids a full-screen viewer. `--graph` draws ancestry, `--oneline` shortens each commit, `--decorate` labels refs, and `--all` includes all refs.

## Part B — Alice publishes a change (10 minutes)

1. In **COLLAB**, explicitly switch directory and set this clone's identity:

   ```bash
   cd "$LAB_ROOT/alice"
   pwd
   git config --local user.name "Alice Example"
   git config --local user.email "alice@example.invalid"
   ```

   Clones do not inherit the seed's local identity configuration. Confirm `pwd` ends in `/alice`.

2. Replace the status file:

   ```bash
   printf 'release_status=api-smoke-check-recorded\n' > ops/release-status.txt
   git diff -- ops/release-status.txt
   ```

   Expect a diff replacing the baseline line. This is **synthetic training evidence**, not an actual application smoke test.

3. Stage and review:

   ```bash
   git add -- ops/release-status.txt
   git diff --cached --check
   git diff --cached --stat
   ```

   Expect one intended file and a silent whitespace check. Then commit and push:

   ```bash
   git commit -m "ops: record API smoke-check evidence"
   git push origin main
   ```

   `origin` names the local bare remote; `main` is the branch to update. Expect a successful update, not an authentication prompt. STOP if the first push fails.

4. Independently inspect the destination and save the evidence:

   ```bash
   git --no-pager log --graph --oneline --decorate --all
   git --git-dir="$LAB_ROOT/remote.git" rev-parse refs/heads/main
   git --git-dir="$LAB_ROOT/remote.git" log --oneline -3 refs/heads/main
   ```

   `-3` limits the log to three entries. The remote should now name Alice's commit, a descendant of the baseline.

## Part C — Bob commits from the stale baseline and is rejected (10 minutes)

1. In **COLLAB**, move to the clone created **before** Alice's push:

   ```bash
   cd "$LAB_ROOT/bob"
   pwd
   git config --local user.name "Bob Example"
   git config --local user.email "bob@example.invalid"
   cat ops/release-status.txt
   ```

   Expect `/bob` and `release_status=baseline`. Do not fetch/pull yet. If Alice's new value is already present, STOP: the intended starting state has changed.

2. Replace the same line differently:

   ```bash
   printf 'release_status=frontend-smoke-check-recorded\n' > ops/release-status.txt
   git diff -- ops/release-status.txt
   git add -- ops/release-status.txt
   git diff --cached --check
   ```

   Review the intended one-line change, then commit:

   ```bash
   git commit -m "ops: record frontend smoke-check evidence"
   git --no-pager log --graph --oneline --decorate --all
   ```

   Save Bob's graph and full ID with `git rev-parse HEAD`.

3. Predict in your notes whether Bob's current commit includes Alice's commit. Then run this **expected-to-fail** command by itself:

   ```bash
   git push origin main
   ```

   Expect a rejection such as `[rejected] main -> main (fetch first)` or `(non-fast-forward)`. Wording varies. **Nonzero exit is the evidence: keep the terminal open and continue.** Do not force-push.

4. Capture the exact error and inspect:

   ```bash
   git status --short --branch
   git branch -vv
   git --no-pager log --graph --oneline --decorate --all
   ```

   `-vv` includes tracking details. Bob's commit should still exist. A rejected push does not automatically fetch/merge Alice's work or erase Bob's commit. If the push succeeds, STOP and inspect remote history; do not claim the fault was reproduced.

## Part D — Fetch and diagnose (10 minutes)

**Predict before fetching:** distinguish the remote's actual main, Bob's `origin/main`, and Bob's local main. Which one moves on fetch? Explain why the rejected proposal was from Alice's current remote tip to Bob's tip, not from the baseline to Bob.

1. In **COLLAB**, at `/bob`, fetch:

   ```bash
   git fetch origin
   ```

   `fetch` updates remote-tracking information without integrating it into Bob's checked-out files. Expect `origin/main` to advance.

2. Inspect and save:

   ```bash
   git status --short --branch
   git --no-pager log --graph --oneline --decorate --all
   git rev-list --left-right --count origin/main...main
   ```

   The `...` notation selects commits unique to either side; `--left-right --count` counts remote-only then local-only commits. Expect **`1 1`**. Bob's `main` and `origin/main` each have one child of the same baseline.
3. Write a bounded diagnosis from the rejection **and** graph. If counts differ, STOP and inspect the attempt history. A real authentication, permissions, hook or network error needs a different explanation; the word “rejected” alone is not enough.

## Part E — Rebase private work and resolve the intended conflict (20 minutes)

Bob's commit has not been shared and no collaborator depends on its ID in this exercise. Rebase can therefore replay it on Alice's published commit. This is not blanket permission to rewrite a shared branch.

### E1. Pause at the conflict and inspect it

1. In **COLLAB**, at `/bob`, run separately:

   ```bash
   git rebase origin/main
   ```

   This is another **expected nonzero result**. Expect `CONFLICT (content)` for `ops/release-status.txt`; rebase is paused, not complete. Do not run a generic reset or start another rebase.

2. Inspect the paused state:

   ```bash
   git status
   git diff --name-only --diff-filter=U
   git diff --cc -- ops/release-status.txt
   cat ops/release-status.txt
   ```

   `--name-only` prints paths; `--diff-filter=U` selects unresolved paths; `--cc` shows a combined conflict diff. Expect exactly the status file and markers like `<<<<<<<`, `=======`, `>>>>>>>`. These are conflict delimiters, not content to keep. Save the full output **before editing**.

3. Inspect the three staged versions:

   ```bash
   git show :1:ops/release-status.txt
   git show :2:ops/release-status.txt
   git show :3:ops/release-status.txt
   ```

   `:1:path` is the base; `:2:path` and `:3:path` are the two sides. Here the checked-out rebase base includes Alice's change, while the replayed commit is Bob's. Do not select “ours/theirs” by intuition; identify each value and the action that created it. Save these three values.

### E2. Resolve meaning, not just markers

**Prediction/reflection:** if the resolution said “all tests passed,” which observation would be invented? Identify both recorded evidence items and the still-unknown integrated behavior before comparing with the supplied resolution. These are synthetic reports, not a request to execute additional tests.

1. In your notes, state what must be retained: both **reported** smoke-check records, with integrated verification still pending. Explain why simply keeping one side would lose information.
2. For this guided exercise, write the combined record in **COLLAB**, still at `/bob`:

   ```bash
   cat > ops/release-status.txt <<'STATUSFILE'
   release_status=integration-pending-verification
   evidence=api-smoke-check-recorded
   evidence=frontend-smoke-check-recorded
   STATUSFILE
   ```

   `>` replaces this lab file. `<<'STATUSFILE'` supplies literal content through the closing delimiter, alone on its line. This intentionally does **not** claim actual integrated tests passed.

3. Read and review the result:

   ```bash
   cat ops/release-status.txt
   git diff --check
   git diff -- ops/release-status.txt
   ```

   Expect the three lines above and no whitespace/conflict-marker error from `--check`. Review the meaning as well: absence of markers is not proof of correctness.

4. Stage the resolved file, then inspect before continuing:

   ```bash
   git add -- ops/release-status.txt
   git status
   git diff --cached
   git diff --cached --check
   git diff --name-only --diff-filter=U
   ```

   Expect no unresolved-path output; status should say conflicts are fixed but rebase is still in progress. If another path remains unresolved, STOP and inspect it rather than continuing blindly.

5. Continue this rebase:

   ```bash
   GIT_EDITOR=true git rebase --continue
   ```

   `NAME=value command` applies an environment value to that command only. Here `GIT_EDITOR=true` accepts the existing commit message without opening an editor; it is not a permanent editor setting. Expect successful rebase completion.

   If you cannot safely resolve an unexpected conflict, save evidence and use `git rebase --abort` **only while rebase is in progress** to return toward the pre-rebase state. Abort discards the in-progress resolution; it is not the next step on the successful path.

6. Verify and save:

   ```bash
   cat ops/release-status.txt
   git --no-pager log --graph --oneline --decorate --all
   git show -s --format='commit=%H%nparents=%P%nsubject=%s' HEAD
   git status --short --branch
   ```

   `show -s` omits patches; `%H` is full ID, `%P` parents, `%s` subject, `%n` newline. Bob's replayed commit should have a new ID, descend from Alice's, retain both evidence lines, and have clean status. `main` may be ahead of `origin/main` before the push.

## Part F — Push and independently verify the remote (5 minutes)

1. In **COLLAB**, at `/bob`:

   ```bash
   git push origin main
   ```

   Expect success without force: Bob's rebased commit is now a descendant of the remote tip. If rejected again, STOP, fetch and inspect what changed; do not force the update.

2. Check the destination itself:

   ```bash
   git --git-dir="$LAB_ROOT/remote.git" log --graph --oneline --decorate -5 refs/heads/main
   git --git-dir="$LAB_ROOT/remote.git" show refs/heads/main:ops/release-status.txt
   git rev-parse HEAD
   git --git-dir="$LAB_ROOT/remote.git" rev-parse refs/heads/main
   git status --short --branch
   ```

   `ref:path` reads a file from a committed snapshot. Expect the combined record, equal local/remote IDs, and clean `main...origin/main`. Save this evidence. It does not establish hosted review, branch protection, CI or deployment behavior.

## Part G — Recover a moved local branch (15 minutes)

**Predict the recovery boundary:** a rescue branch adds a name to a retained commit. Does that alone restore files, move main, or change the remote? Contrast the disposable recovery below with a bad published commit that a teammate already depends on. Keep all existing guards and use only the supplied actions.

### G1. Create a committed note on a disposable branch

1. In **COLLAB**, confirm the directory and clean state:

   ```bash
   pwd
   git rev-parse --show-toplevel
   git status --porcelain
   git symbolic-ref --short HEAD
   ```

   `--porcelain` is stable compact status. Require exactly `LAB_ROOT/bob`, no status lines, and `main`. STOP on any changes or other directory. Do not discard uncommitted work.

2. Make the separate recovery branch and note:

   ```bash
   git switch -c recovery-demo
   printf 'recovery_exercise=temporary_commit\n' > ops/recovery-note.txt
   git add -- ops/recovery-note.txt
   git diff --cached --check
   git diff --cached --stat
   ```

   Require only the intended note. Then commit:

   ```bash
   git commit -m "recovery lab: add temporary note"
   git show -s --format='%H %s' HEAD
   git status --porcelain
   ```

   Save the full note commit ID and subject. Require a clean status before the next action. The note is committed so Git has an object to recover; reflog is not a guarantee for uncommitted data.

### G2. Deliberately displace the branch tip

1. In **COLLAB**, still at `/bob`, inspect the graph:

   ```bash
   git --no-pager log --graph --oneline --decorate --all
   ```

2. Run the guarded destructive demonstration **once**, only after G1 succeeded:

   ```bash
   if [ "$(git rev-parse --show-toplevel)" = "$LAB_ROOT/bob" ] &&
      [ "$(git symbolic-ref --short HEAD)" = "recovery-demo" ] &&
      [ "$(git show -s --format=%s HEAD)" = "recovery lab: add temporary note" ] &&
      [ -z "$(git status --porcelain)" ]; then
     git reset --hard HEAD~1
   else
     echo "STOP: reset requires this lab's clean Bob clone on recovery-demo at the note commit"
   fi
   ```

   `$(...)` reads command output; `-z` checks it is empty; `&&` requires every condition, including the note commit's subject. `HEAD~1` means one first-parent step back. `--hard` moves the branch **and** replaces index/working files with that snapshot. Expect `HEAD is now at ...` and the note to disappear from the working tree. Do not repeat the reset; the note-subject guard should now stop you rather than move farther back.

### G3. Find the actual displaced commit

1. In **COLLAB**, at `/bob`, read full-ID reflog entries:

   ```bash
   git reflog --date=local --format='%H %gd %gs' -n 15
   ```

   Reflog records **local ref movements**. `-n 15` limits entries; `%H` prints full ID, `%gd` the reflog selector, `%gs` its subject. Find `commit: recovery lab: add temporary note`. The newest reset entry usually points to the **new** tip, not the displaced note. Save the matching entry.

2. Prompt for the full candidate ID from that entry:

   ```bash
   read -r -p "Paste the full note commit ID from your reflog: " RECOVER_ID
   git show -s --format='%H %s' "$RECOVER_ID"
   git show "$RECOVER_ID:ops/recovery-note.txt"
   ```

   Require the note's exact subject and `recovery_exercise=temporary_commit`. If either lookup fails or content differs, STOP and inspect the reflog; do not guess or use another learner's hash.

3. Preserve the candidate under a new name:

   ```bash
   git branch rescue/recovered-note "$RECOVER_ID"
   git show --stat rescue/recovered-note
   git show rescue/recovered-note:ops/recovery-note.txt
   ```

   Branch creation is normally silent. If that branch already exists, STOP and inspect it rather than overwriting it. Save the rescue ref and content.

### G4. Restore the disposable branch, not main or the remote

1. Confirm there is still no uncommitted work:

   ```bash
   git status --porcelain
   git symbolic-ref --short HEAD
   ```

   Expect no status lines and `recovery-demo`. Then restore through the verified rescue ref:

   ```bash
   if [ "$(git rev-parse --show-toplevel)" = "$LAB_ROOT/bob" ] &&
      [ "$(git symbolic-ref --short HEAD)" = "recovery-demo" ] &&
      [ -z "$(git status --porcelain)" ]; then
     git reset --hard rescue/recovered-note
   else
     echo "STOP: restore requires this lab's clean Bob clone on recovery-demo"
   fi
   ```

2. Verify the result:

   ```bash
   git --no-pager log --graph --oneline --decorate --all
   git status --short --branch
   cat ops/recovery-note.txt
   git rev-parse HEAD rescue/recovered-note
   ```

   Expect restored note content, clean `recovery-demo`, and equal IDs for HEAD/rescue. Do not push these recovery-demo refs. Explain why a local expiring reflog is not a permanent backup and cannot recover every overwritten change.

## Evidence and reflection (5 minutes)

**Transfer reflection:** if the lost content had never been committed, or the candidate object had been pruned, why would the same reflog plan be insufficient? Separate locating a commit, preserving it with a ref, and choosing a policy-safe restoration. Explain using the evidence already collected; no extra runtime steps are required.

Submit:

1. Baseline graph, Alice's published graph and Bob's pre-fetch graph.
2. Actual rejected-push output and the fetched graph/counts.
3. Actual paused-rebase error, conflict diff and all three stage values.
4. Your explanation of the chosen resolution, the resolved file and clean rebase result.
5. Successful push plus the file and commit ID read from the bare remote.
6. Full-ID reflog entry, rescue ref, recovered note and final status.
7. What caused this rejection, why forcing was not the default repair, and what was not tested.

## Resume after a terminal closes

1. In a new **COLLAB** Bash terminal, restore the recorded absolute root. With the default name:

   ```bash
   LAB_ROOT="$HOME/week3-gitgraph-lab2"
   printf '%s\n' "$LAB_ROOT"
   ls "$LAB_ROOT"
   ```

   Require the expected directories for your last completed checkpoint. If you used a different name, use that saved path. Do not rerun mkdir/copy/clone over an existing attempt.
2. Use your last evidence entry to choose `seed`, `alice` or `bob`, then explicitly `cd` there. For Parts C onward:

   ```bash
   cd "$LAB_ROOT/bob"
   pwd
   git status
   git --no-pager log --graph --oneline --decorate --all
   ```

3. If status says rebase is in progress, resume the inspection/resolution in Part E; do not run a new rebase, reset or switch. If the resolution is staged, review `git diff --cached` before `git rebase --continue`.
4. If interrupted during recovery, inspect `git reflog --date=local --format='%H %gd %gs' -n 15` and `git branch --list recovery-demo rescue/recovered-note`. Do not repeat the displacement reset. Restore `RECOVER_ID` using G3's prompt/verification; if the rescue branch already exists, inspect its subject/content and resume at G4 only when it matches. If already restored, run the final checks without another reset.
5. `SOURCE_APP` is not needed after copying. Files and Git state persist; only shell variables must be reconstructed.

## Troubleshooting and cleanup

| Observation | Discriminating check | Safe next action |
|---|---|---|
| Alice's first push fails | `git remote -v`, seed/default branch, exact error | Confirm the local bare path/main; never substitute a real remote |
| Bob's supposedly stale file contains Alice's value | `git log`, clone timing | STOP; preserve evidence and use a separately named fresh attempt |
| Bob's push succeeds unexpectedly | Bare remote log and Bob's ancestry | STOP: the intended divergence was not reproduced |
| Rebase does not conflict | Both commits' diffs on the same baseline line | Report the deviation; do not manufacture unrelated conflicts |
| Continue fails | `git status`, unresolved-path list, local identity | Resolve only the reported condition or abort the in-progress rebase |
| Reflog note not found | More local reflog entries and saved note ID | Inspect, do not guess; a never-created/pruned commit cannot be conjured back |
| Reset guard prints STOP | Current path, branch, status | Do not bypass the guard or run an unguarded reset |

Keep the whole lab directory until evidence is reviewed: it contains the remote, both clones and local reflog. There is no running service or cloud account to clean up. Do not recursively delete directories, prune objects or erase `.git` to reset this exercise.

## Validation disclosure and references

On 2026-11-08, a scripted author replay completed Parts A–G, saved-ref reconstruction and the retained-directory cleanup handoff using the completed Week 2 repository on macOS arm64, Git 2.54.0 (Apple Git-157)/Bash 3.2.57. Session paths and noninteractive values replaced home/prompt inputs; Git configuration was isolated and only file transport was permitted. Bob's push and rebase each exited 1 as intended; fetch showed `1 1`, all three conflict stages matched their contributors, resolution/push verified the remote's exact content/ID, and reflog rescue restored the note without changing main or the remote. Guards rejected main, dirty state and repeated displacement. A separate fresh-seed check reproduced and verified the cumulative-workflow staging correction; it did not repeat the full fresh-source collaboration sequence. No hosted Actions, application, learner or cross-OS approval is claimed.

Earlier Git 2.47.3/Bash 5.2.37 Linux checks covered rejected pushes, the expected rebase conflict, resolution and reference recovery in disposable repositories. Those historical checks do not validate later revisions of the fresh/inherited setup and guarded resume path; the dated checks here describe subsequent evidence. A novice-observed walkthrough and cross-OS validation remain outstanding.

Focused checks on 2026-10-19 used Git 2.50.1/Bash 3.2.57 on macOS arm64 with isolated Git configuration and local disk remotes only. Fresh and inherited-source routes passed the intended push rejection, same-line rebase conflict, three-stage inspection, combined resolution, remote-content/ID verification and full-ID reflog recovery. Reset guards blocked main, dirty state and a repeated displacement; restoration recovered the note without changing main or the remote. Saved-ref reconstruction was checked, not every possible interrupted state. No hosted collaboration, application execution or full beginner walkthrough was tested.

- [Git push](https://git-scm.com/docs/git-push)
- [Git rebase](https://git-scm.com/docs/git-rebase)
- [Git reflog](https://git-scm.com/docs/git-reflog)
- [Git reset](https://git-scm.com/docs/git-reset)
- [Pro Git rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
