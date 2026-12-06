# GRA-LAB01 — Explore Divergent History, Merge, and Rebase

**Planned learner time:** 90 minutes. Allow **20–30 extra minutes for first-time workspace/evidence setup**, separate from teaching.
**Level:** Guided beginner lab; Week 2 object/ref concepts required.
**Environment:** Bash on Linux, macOS, or Ubuntu on WSL2; Git 2.23 or newer; earlier smoke checks used Git 2.47.3.
**Network/account requirement:** None. All repositories and clones are local.
**Outcome:** Show divergence, compare merge with rebase, and prove whether equal final trees imply equal histories.

## Read first: source, workspace and evidence

Use the [lab handbook](../../lab-handbook.md), [branch/graph lesson](../lessons/GRA-L01-branches-are-pointers-and-graphs.md), and [merge/rebase lesson](../lessons/GRA-L02-merge-rebase-conflicts-and-recovery.md). A branch is a movable name for a commit, not a separate folder.

Use one Bash terminal named **GRAPH**. The lab creates three disposable directories in your home directory:

| Directory | Purpose |
|---|---|
| `week3-gitgraph-lab1` | Original divergent history |
| `week3-lab1-merge-case` | Independent merge comparison |
| `week3-lab1-rebase-case` | Independent rebase comparison |

For the source, prefer your clean Week 2 lab repository (`~/week2-gitcore-app-lab/starter-app` if following the rewritten GIT-LAB02). Its history will be **copied and retained**, not replaced. Alternatively use the pristine supplied starter at `students/starter-app` under the course root. A student ZIP need not have `instructors/` or a course `.git`; the lab creates only its own repositories.

No command below should run in a real workplace repository. Do not reset or delete source history, change global Git settings, or add an external remote. Run one numbered action at a time and obey each STOP before continuing.

Open `GRA-LAB01-evidence.txt` in a notes folder **outside all three repositories**. Save actual paths, versions, graphs, full IDs and results. No browser or DevTools is required; copy terminal output as text. Sample IDs/graphs are illustrations, never submission evidence.

## Part A — Establish a safe baseline (15 minutes)

### A1. Select and verify the source

Before source inspection or any repository-changing command, check inherited Git settings:

```bash
if [ -n "${GIT_DIR+x}${GIT_WORK_TREE+x}${GIT_COMMON_DIR+x}${GIT_INDEX_FILE+x}${GIT_OBJECT_DIRECTORY+x}${GIT_ALTERNATE_OBJECT_DIRECTORIES+x}${GIT_CONFIG_COUNT+x}${GIT_CONFIG_PARAMETERS+x}" ]; then
  printf 'STOP: inherited Git context settings exist; get setup support before continuing.\n'
else
  printf 'Git context is clear.\n'
fi
```

`${NAME+x}` checks presence without printing values. Continue only with `Git context is clear.` Otherwise Git could use a different database, index or working tree despite `pwd` or `-C`. Preserve organizational settings and ask for setup support; do not change global configuration. Repeat this preflight in a new terminal before resuming.

1. In **GRAPH**, run:

   ```bash
   git --version
   bash --version
   read -r -p "Paste the absolute path of your course app, then press Enter: " SOURCE_APP
   ```

   Paste the path **without surrounding quotes** at the prompt. `read -r` preserves backslashes, `-p` displays the prompt, and `SOURCE_APP` stores your answer for this terminal.

2. Inspect that directory without changing it:

   ```bash
   printf 'Source: %s\n' "$SOURCE_APP"
   test -f "$SOURCE_APP/.gitignore" && test -f "$SOURCE_APP/frontend/src/App.jsx" && test -f "$SOURCE_APP/backend/main.py" && echo "Course app paths found"
   ls -a "$SOURCE_APP"
   ```

   Double quotes preserve spaces; `test -f` checks for a file; `&&` runs the next check only after success. Continue only if the confirmation appears and this is your course app. If `.git` is a **file** (a linked worktree/submodule pointer) rather than a directory, STOP: use the ordinary standalone Week 2 copy or pristine starter.

3. If the source contains a `.git` **directory**, run these read-only checks:

   ```bash
   git -C "$SOURCE_APP" status --short
   git -C "$SOURCE_APP" symbolic-ref --short HEAD
   git -C "$SOURCE_APP" log -2 --oneline
   git -C "$SOURCE_APP" remote -v
   git -C "$SOURCE_APP" branch --list feature/health-contract
   ```

   `-C` runs Git in a named directory without moving your shell. Expect clean status (no lines), branch `main`, your existing Week 2 commits, **no remotes**, and no existing `feature/health-contract`. STOP on any mismatch; preserve the source. If the source has **no `.git` entry**, skip these Git checks: it is a fresh-source path, even if the outer course folder happens to be version-controlled.

### A2. Reserve three new destinations and copy

1. In **GRAPH**, set the paths:

   ```bash
   LAB_ROOT="$HOME/week3-gitgraph-lab1"
   MERGE_DIR="$HOME/week3-lab1-merge-case"
   REBASE_DIR="$HOME/week3-lab1-rebase-case"
   printf '%s\n' "$LAB_ROOT" "$MERGE_DIR" "$REBASE_DIR"
   ```

   `$HOME` is your home directory. Save all three printed absolute paths in the evidence file. Assignments are silent.

2. Check all destinations before creating anything:

   ```bash
   if [ -e "$LAB_ROOT" ] || [ -e "$MERGE_DIR" ] || [ -e "$REBASE_DIR" ]; then
     echo "STOP: a destination exists; preserve it and use the resume instructions"
   else
     echo "All three destinations are available"
   fi
   ```

   `||` means “or” between these tests. Continue only with the available message. Do not overwrite a previous attempt.

3. Copy and enter the lab:

   ```bash
   cp -R "$SOURCE_APP" "$LAB_ROOT"
   ```

   `-R` copies the entire directory, including inherited `.git` if present. Expect no output; STOP on errors.

   ```bash
   cd "$LAB_ROOT"
   pwd
   ls -a
   ```

   Continue only at the saved lab path. Copying does not authorize modifying the source.

### A3. Choose the matching baseline route

**Inherited route: copied `.git` directory exists.**

1. In **GRAPH** at `LAB_ROOT`, verify the copy has its **own** repository:

   ```bash
   git rev-parse --show-toplevel
   git status --short
   git symbolic-ref --short HEAD
   git log -2 --oneline
   ```

   Expect exactly `LAB_ROOT`, clean status, `main`, and the inherited commits. Do **not** initialize or create another baseline commit. If any check differs, STOP. Skip the fresh route below.

**Fresh route: the copied source has no `.git` entry.**

1. In **GRAPH** at `LAB_ROOT`, check whether a parent repository unexpectedly contains this directory:

   ```bash
   if git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
     echo "STOP: destination is inside another repository"
   else
     echo "Fresh lab directory is independent"
   fi
   ```

   The redirections silence the intentional yes/no probe. Continue only with the independent message. Then initialize:

   ```bash
   git init
   git config --local user.name "GitGraph Learner"
   git config --local user.email "gitgraph-learner@example.invalid"
   ```

   Initialization prints its path. Identity settings are local and usually silent. The example address is not a real account.

2. Inspect before staging:

   ```bash
   printf '\n.DS_Store\n' >> .git/info/exclude
   cat .gitignore
   git status --short --untracked-files=all
   if [ -f .dockerignore ]; then cat .dockerignore; fi
   if [ -f compose.yaml ]; then cat compose.yaml; fi
   if [ -d k8s ]; then cat k8s/*.yaml; fi
   if [ -f .github/workflows/ci.yml ]; then cat .github/workflows/ci.yml; fi
   ```

   The `printf` appends a rule for Finder's `.DS_Store` metadata to Git's supported **local-only** exclusion file; application source and global settings stay unchanged. `??` means untracked. STOP on credentials, plain `.env`, local overrides, generated dependencies or unknown files. The optional `.dockerignore`, `compose.yaml`, `k8s/` and `.github/workflows/ci.yml` are supplied later-week configuration: review their contents, but do not run containers, apply manifests or execute workflows here. Missing optional files/folders are valid and print nothing. Ignore rules are not a secret scanner.

3. Stage known paths, then **pause to inspect**:

   ```bash
   git add -- .gitignore README.md backend frontend
   if [ -f .dockerignore ]; then git add -- .dockerignore; fi
   if [ -f compose.yaml ]; then git add -- compose.yaml; fi
   if [ -d k8s ]; then git add -- k8s; fi
   if [ -f .github/workflows/ci.yml ]; then git add -- .github/workflows/ci.yml; fi
   git status --short
   git diff --cached --stat
   git diff --cached --check
   ```

   `--` separates paths from options; `--cached` selects the staging area; `--stat` summarizes; `--check` checks whitespace. Expect staged `A` entries and no whitespace-check output. STOP on an unexpected file or error.

4. Only after review, commit and name the initial branch:

   ```bash
   git commit -m "baseline: introduce React and FastAPI starter"
   git branch -M main
   ```

   `-m` supplies the message. `-M` renames this fresh initial branch to `main`; do not run it in an inherited repository as a repair.

**Both routes continue here.**

1. Set the copy's local identity (also required for inherited copies) and inspect the baseline tip:

   ```bash
   git config --local user.name "GitGraph Learner"
   git config --local user.email "gitgraph-learner@example.invalid"
   git rev-parse HEAD
   git rev-parse 'HEAD^{tree}'
   git show -s --format='commit=%H%nparents=%P%nsubject=%s' HEAD
   git status --short --branch
   ```

   `HEAD^{tree}` resolves the commit's snapshot. `show -s` hides patches; `%H` is full commit ID, `%P` parent IDs, `%s` subject, `%n` newline. The fresh root has no parent; an inherited Week 2 tip normally **does**. Both are valid. Status should show `## main` with no changed-file rows.
2. Save this baseline tip and tree. The baseline for today's divergence is this **current tip**, not necessarily the oldest commit.

## Part B — Create two lines of work (15 minutes)

**Prediction pause (within this part's time):** from today's saved baseline, sketch which name `HEAD` will follow when you switch to feature. Predict the parent of the feature commit and whether main will move. Revisit this sketch using the existing evidence after B3; do not add commands.

### B1. Add a document on a feature branch

1. In **GRAPH**, at `LAB_ROOT`:

   ```bash
   git switch -c feature/health-contract
   mkdir -p docs
   ```

   `switch -c` creates and selects a new branch at the current commit. `mkdir -p` creates the folder if missing. If branch creation fails, STOP. Before writing the intended document, check:

   ```bash
   if [ -e docs/health-contract.md ]; then
     echo "STOP: preserve the existing health-contract document"
   else
     echo "Ready to create the new document"
   fi
   ```

   Continue only with the Ready message.

2. Create the new document:

   ```bash
   cat > docs/health-contract.md <<'DOC'
   # Health contract (design note)

   - Liveness indicates whether the API process should continue running.
   - Readiness indicates whether the API is prepared to receive traffic.
   - A successful HTTP response is evidence for one request, not a complete production health proof.
   DOC
   ```

   `>` writes the file; `<<'DOC'` supplies literal lines through the closing `DOC`. Paste the entire block without extra indentation; no output is expected.

3. Review the file and staged snapshot:

   ```bash
   cat docs/health-contract.md
   git add -- docs/health-contract.md
   git diff --cached --stat
   git diff --cached --check
   ```

   Expect only the new document and a silent whitespace check. Then commit:

   ```bash
   git commit -m "docs: define the API health contract"
   ```

### B2. Change a different file on main

1. In **GRAPH**, still at `LAB_ROOT`:

   ```bash
   git switch main
   ```

   Expect a switch message. The feature document may disappear from the working tree because main does not contain that commit yet; that is expected.

2. Append the release section once:

   ```bash
   cat >> README.md <<'DOC'

   ## Release validation

   Before packaging, verify the frontend build, API tests, and one browser-to-API request.
   DOC
   ```

   `>>` appends rather than replaces. This text describes checks; it does not claim you executed them.

3. Inspect and stage:

   ```bash
   git diff -- README.md
   git add -- README.md
   git diff --cached --check
   ```

   Confirm only the intended section changed. Then record it:

   ```bash
   git commit -m "docs: record release validation checks"
   ```

### B3. Prove divergence

1. In **GRAPH**, same directory:

   ```bash
   git --no-pager log --graph --oneline --decorate --all
   git merge-base main feature/health-contract
   git rev-list --left-right --count main...feature/health-contract
   git status --short --branch
   ```

   `--no-pager` keeps output in the terminal. `--graph` draws ancestry, `--oneline` abbreviates commits, `--decorate` shows ref labels, and `--all` includes all refs. `merge-base` finds the shared ancestor. `main...feature/health-contract` means commits unique to either side; `--left-right --count` counts each side.
2. Expect **`1 1`**, the saved baseline tip as merge-base, and clean `main`. A simplified graph looks like:

   ```text
   * <ID> (main) docs: record release validation checks
   | * <ID> (feature/health-contract) docs: define the API health contract
   |/
   * <ID> baseline tip (possibly with inherited ancestors below)
   ```

   Order/spacing can differ. Save the actual graph. STOP if either branch's unique count is not one; do not reset blindly.

## Part C — Make the merge comparison (20 minutes)

**Predict before integration:** will moving main directly to the feature tip retain the README commit as an ancestor? Predict the merge's ordered parents and which ref stays unchanged. After the existing result inspection, explain any difference from your prediction.

1. In **GRAPH**, at `LAB_ROOT`, create an independent local clone:

   ```bash
   git clone --no-hardlinks "$LAB_ROOT" "$MERGE_DIR"
   cd "$MERGE_DIR"
   pwd
   ```

   `clone` copies Git history and checks out files; `--no-hardlinks` avoids sharing object files via filesystem hard links. Expect cloning output and the saved merge directory. This is local disk access, not a GitHub operation.

2. Configure this clone—cloning does **not** copy local identity settings:

   ```bash
   git config --local user.name "GitGraph Learner"
   git config --local user.email "gitgraph-learner@example.invalid"
   git status --short --branch
   git branch -a
   git remote -v
   ```

   Expect clean `main`, `origin/feature/health-contract`, and origin pointing to your local `LAB_ROOT`. `-a` includes remote-tracking names. STOP if origin is external or the feature ref is missing.

3. Integrate the feature into this clone's main:

   ```bash
   git merge --no-edit origin/feature/health-contract
   ```

   `--no-edit` accepts Git's default merge message without opening an editor. Separate paths should merge without conflict. If a conflict occurs, capture `git status` and STOP for investigation; do not apply LAB02's different conflict resolution to this one.

4. Save the result:

   ```bash
   git status --short --branch
   git --no-pager log --graph --oneline --decorate --all
   git show -s --format='merge_commit=%H%nparents=%P%nsubject=%s' HEAD
   git rev-parse 'main^{tree}'
   ```

   Expect two parent IDs on the merge commit and clean status. The snapshot includes both document changes.

## Part D — Make the rebase comparison (20 minutes)

**Prediction pause:** distinguish the original feature object, the local feature ref, and `origin/feature/health-contract`. Which will change after rebase? Which can still keep the old object reachable? Explain why the later fast-forward needs no additional commit.

1. In **GRAPH**, explicitly return to the **original divergent repository**, not the merged clone:

   ```bash
   cd "$LAB_ROOT"
   pwd
   git status --short --branch
   git rev-list --left-right --count main...feature/health-contract
   ```

   Expect clean main and `1 1` still. If not, STOP: this comparison needs the same starting graph.

2. Create and enter the other clone:

   ```bash
   git clone --no-hardlinks "$LAB_ROOT" "$REBASE_DIR"
   cd "$REBASE_DIR"
   pwd
   git config --local user.name "GitGraph Learner"
   git config --local user.email "gitgraph-learner@example.invalid"
   ```

   The identity here is essential: rebase creates new commits. Do not rely on global identity being installed on a learner's machine.

3. Create the local feature branch from its fetched counterpart:

   ```bash
   git switch -c feature/health-contract --track origin/feature/health-contract
   git rev-parse HEAD
   ```

   `--track` associates the local branch with the remote-tracking ref. Save this original feature ID.

4. Replay it onto main:

   ```bash
   git rebase main
   git rev-parse HEAD
   git --no-pager log --graph --oneline --decorate --all
   ```

   Expect successful rebase, a new feature ID, and the feature commit now descending from main. Its parent changed even though its document content did not. If rebase pauses, capture `git status` and STOP; this designed comparison is conflict-free.

5. Move main forward to the replayed feature:

   ```bash
   git switch main
   git merge --ff-only feature/health-contract
   ```

   `--ff-only` permits only a fast-forward (moving the pointer over existing descendants). Expect `Fast-forward`. Failure means the graph differs; do not remove the flag merely to force success.

6. Save the evidence:

   ```bash
   git --no-pager log --graph --oneline --decorate --all
   git show -s --format='tip=%H%nparents=%P%nsubject=%s' HEAD
   git rev-parse 'main^{tree}'
   git status --short --branch
   ```

   Main's new tip has **one** parent. `--all` also shows the old `origin/feature/health-contract` commit, because that separate ref still names the original feature tip. Main's ancestry is linear even though that old remote-tracking line remains visible.

## Part E — Compare final snapshots and histories (15 minutes)

**Reflection/transfer:** if a teammate had already created a commit with the original feature tip as its parent, would your rebase update that parent edge? Use the existing graphs to propose a safer shared-history integration. Equal final trees do not answer that ownership question or establish application testing.

1. In **GRAPH**, move back to the original lab root and resolve both result trees:

   ```bash
   cd "$LAB_ROOT"
   MERGE_TREE=$(git -C "$MERGE_DIR" rev-parse 'main^{tree}')
   REBASE_TREE=$(git -C "$REBASE_DIR" rev-parse 'main^{tree}')
   printf 'Merge tree:  %s\nRebase tree: %s\n' "$MERGE_TREE" "$REBASE_TREE"
   ```

   `$(...)` captures each full ID. If either lookup errors or prints no ID, STOP before the comparison.

2. Compare them:

   ```bash
   if [ -n "$MERGE_TREE" ] && [ -n "$REBASE_TREE" ] && [ "$MERGE_TREE" = "$REBASE_TREE" ]; then
     echo "PASS: final tree IDs match"
   else
     echo "STOP: missing or different trees; inspect both results"
   fi
   ```

   `-n` means nonempty; `=` compares values. Expect PASS. Two empty variables must not be mistaken for matching snapshots.
3. Submit the divergent graph, both final graphs, original/rebased feature IDs, parent listings, and tree comparison. Explain why equal trees do not imply equal history, then discuss a shared integration branch versus private unpublished work. Do not claim the application was built or tested merely because Git merged it.

## Part F — Resume and safe cleanup (5 minutes)

If GRAPH closes, the files/history remain but variables disappear.

1. Open a new Bash terminal and restore the recorded paths. With the default names:

   ```bash
   LAB_ROOT="$HOME/week3-gitgraph-lab1"
   MERGE_DIR="$HOME/week3-lab1-merge-case"
   REBASE_DIR="$HOME/week3-lab1-rebase-case"
   cd "$LAB_ROOT"
   pwd
   git status
   git --no-pager log --graph --oneline --decorate --all
   ```

   If you chose different names, use the exact paths in your notes instead. A missing directory means STOP, not rerun setup into a guessed location.
2. For an existing comparison directory, `cd` to its saved path and run `git status` and the graph command. If a merge/rebase is in progress, inspect that state before any switch/commit. Do not repeat appends, branch creation, cloning, merge or rebase simply because you lost your place. Use the last saved checkpoint to choose the next unfinished action.
3. `MERGE_TREE` and `REBASE_TREE` can be recalculated with Part E after both comparisons finish; they are observations, not unique state you must recreate. `SOURCE_APP` is no longer needed after the initial copy.

Keep all three directories and evidence for review. No server, remote account or cloud resource needs cleanup. Do not run `reset --hard`, delete `.git`, or recursively remove folders to restart; use an explicitly named new attempt if a full rerun is needed.

## Troubleshooting and completion

| Symptom | Inspect first | Safe response |
|---|---|---|
| Switch refuses due to local changes | `git status`, `git diff`, `git diff --cached` | Preserve and understand the change; do not discard it to switch |
| Feature remote-tracking ref missing | `git branch -a`, `git show-ref`, `git remote -v` | Confirm you cloned the divergent local source after both commits |
| Merge says already up to date | Branch and graph | Confirm main/feature tips; do not repeat commands blindly |
| Rebase identity error | Local `user.name`/`user.email`, `git status` | Set the specified local identity in this clone; inspect whether rebase is in progress before continuing |
| Different final trees | Each clone's `git show main:README.md` and `git show main:docs/health-contract.md` | Identify missing/extra content rather than claiming equivalence |

- [ ] Source copy untouched; inherited history preserved when used.
- [ ] Divergence is one unique commit on each side from today's saved baseline.
- [ ] Merge tip has two parents; rebased main tip has one.
- [ ] Final tree IDs match, or the deviation is explicitly reported as incomplete.
- [ ] All evidence reflects actual output and states what was not tested.

**Next:** [GRA-LAB02](GRA-LAB02-rejected-push-conflict-and-recovery.md) uses a local bare remote for collaboration and recovery.

## Validation disclosure and references

On 2026-11-08, a scripted author replay completed Parts A–F using the completed Week 2 repository on macOS arm64, Git 2.54.0 (Apple Git-157)/Bash 3.2.57. Session paths replaced the home-directory destinations; Git configuration was isolated and transports were restricted to local files. The source remained unchanged; divergence was `1 1`, merge/rebase tips had two/one parents, and final tree IDs matched. Resume inspection and the existing-destination guard passed. A separate fresh-baseline check reproduced the omitted cumulative `.github/workflows/ci.yml`; conditional review/staging now produces a clean baseline with the workflow retained. That supplemental check did not repeat the full fresh-route integration. No application build, learner observation or cross-OS approval is claimed.

Earlier Git 2.47.3/Bash 5.2.37 Linux checks covered merge/rebase mechanics; a later record covered both fresh and inherited Week 2 paths and identified missing clone identity as a defect. The subsequent rewrite retained those corrections but initially carried no new full execution claim; the dated checks here state the evidence added since then. Cross-OS and novice-observed validation remain outstanding.

Focused disposable-repository checks on 2026-10-19 used Git 2.50.1/Bash 3.2.57 on macOS arm64, with global/system Git configuration disabled. Both fresh and inherited-source routes passed: the inherited baseline was retained, divergence counted `1 1`, clones required their own local identity, merge/rebase tips had two/one parents, and final tree IDs matched within each comparison. These command checks include the optional cumulative-pack files and Finder exclusion; they do not establish a complete learner walkthrough or an application build.

- [Pro Git branching/merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) and [rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
- [Git merge](https://git-scm.com/docs/git-merge), [rebase](https://git-scm.com/docs/git-rebase), [log](https://git-scm.com/docs/git-log), [merge-base](https://git-scm.com/docs/git-merge-base)
