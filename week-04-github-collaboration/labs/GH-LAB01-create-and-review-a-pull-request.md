---
id: GH-LAB01
title: "Create and review a pull request"
module: "GitHub collaboration"
week: 4
estimated_time: "75 minutes"
beginner_setup_time: "Allow an additional 30–60 minutes for accounts, authentication, partner access and terminal orientation; not learner-validated"
status: not-run
risk: medium
prerequisites:
  - "GH-L01"
environment:
  - "Bash on Linux/macOS or Ubuntu on WSL2; Git 2.28 or later (2.47.3 is the course reference version)"
  - "GitHub web account and an independent reviewer with write access to the lab repo"
cost: "No cloud compute; public repository is visible to everyone. Use only synthetic content."
cleanup_required: true
---

# GH-LAB01 — Create and review a pull request

## What you are doing

You and a partner will publish a tiny, invented text document, discuss a proposed change, improve it, and accept it. A **commit** is a saved version; a **branch** names a line of work; a **pull request (PR)** asks people to review one branch before bringing it into another.

Starting state: Git is installed, you have an account, and no repository has been created for this exercise. Finishing state: a merged PR with a submitted review, comment, reply, follow-up commit and recorded accepted commit identifier (**SHA**). This does not test the course application.

Read the [lab handbook](../../lab-handbook.md) for opening Bash, navigating folders, copying commands, and saving evidence. The original 75-minute activity estimate is retained, not newly measured. Add the setup allowance above and time waiting for your partner.

## Before touching the keyboard

1. **Browser, github.com:** sign in to your own account. Arrange a different person/account as reviewer; the author cannot approve their own PR. Never share a password or session.
2. **With your instructor:** agree whether the disposable repository may be public. Public means anyone can read it. Private repository protection in the next lab needs an eligible plan; GitHub documents Free public-repository protection and paid-plan private-repository protection. Check the current [plan and protected-branch guidance](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) before choosing.
3. **On your computer:** use Git's approved browser/credential-manager authentication. Never paste a token into commands, screenshots, a remote URL or README. See [HTTPS authentication](https://docs.github.com/en/get-started/git-basics/why-is-git-always-asking-for-my-credentials). If authentication is unavailable, STOP and ask for setup help rather than creating a token in this walkthrough.
4. Use only the invented text below. Do not upload the starter app, course ZIP, workplace material, private URLs, `.env` files or credentials. This lab creates its own Git repository; it works even if your student ZIP has no `.git` folder.

**STOP means do not run the next action.** Keep the terminal open, copy the error into private notes, and use the relevant recovery instruction. Commands are individual actions, not a script to paste all at once.

## Part A — Make the local document

### 1. Check your terminal

**Where:** Terminal on macOS/Linux, or Ubuntu terminal on WSL2. Enter `bash` if your current shell is not Bash. This is not the browser console.

```bash
git --version
bash --version
pwd
```

**Look for:** Git 2.28 or later, Bash version text and your current folder. `--version` asks a tool to identify itself; `pwd` prints your location. Git 2.28 is the minimum for `git init -b main`; the historical reference is Git 2.47.3/Bash 5.2.37 on Linux x86_64, not a requirement that your output be identical. If Git is older or a command says “not found,” STOP for the instructor's installation process; do not install globally here.

Before any repository operation, check inherited Git settings:

```bash
if [ -n "${GIT_DIR+x}${GIT_WORK_TREE+x}${GIT_COMMON_DIR+x}${GIT_INDEX_FILE+x}${GIT_OBJECT_DIRECTORY+x}${GIT_ALTERNATE_OBJECT_DIRECTORIES+x}${GIT_CONFIG_COUNT+x}${GIT_CONFIG_PARAMETERS+x}" ]; then
  printf 'STOP: inherited Git context settings exist; get setup support before continuing.\n'
else
  printf 'Git context is clear.\n'
fi
```

`${NAME+x}` checks presence without printing values. Continue only with `Git context is clear.` Otherwise Git may use a different repository, index or working tree despite `pwd`, including when writing local identity or publishing. Preserve organizational settings and ask for help; do not change global configuration. Repeat this preflight in a new terminal before resuming.

### 2. Reserve a new folder and a separate evidence folder

**Where:** the same Bash terminal; no particular starting directory required.

```bash
LAB_ROOT="$HOME/track-ii-gh-lab01"
EVIDENCE="$HOME/track-ii-gh-lab01-evidence"
if [ -e "$LAB_ROOT" ] || [ -e "$EVIDENCE" ]; then
  echo 'STOP: a lab/evidence path already exists. Inspect it; do not overwrite it.'
else
  mkdir "$LAB_ROOT" "$EVIDENCE"
fi
```

`$HOME` is your home directory. `NAME=value` stores a value for this terminal, and `"$NAME"` uses it safely even if the path contains spaces. `[ -e ... ]` tests whether a path exists; `||` means “or.” Successful `mkdir` normally prints nothing. If you see STOP or any error, **do not run the next block**. For a new attempt, choose new folder names in both assignments; for a resumed attempt, use the resume section instead.

```bash
cd "$LAB_ROOT"
pwd
```

**Look for:** the exact path ending in `track-ii-gh-lab01` (or your chosen name). If `cd` fails, STOP; all later file writes would otherwise happen in the wrong directory.

**Evidence:** open a new plain-text note in your editor, save it as `notes.txt` in the evidence folder printed by `printf '%s\n' "$EVIDENCE"`. Record the lab path, versions, date, last completed action and partner arrangement. Keep evidence outside the Git repository so it is not accidentally published.

### 3. Create a Git repository and identify its local author

**Where:** Bash, inside the verified lab folder.

```bash
git init -b main
git config user.name "Track II Learner"
git config user.email "track-ii-learner@example.invalid"
git rev-parse --show-toplevel
```

`init -b main` creates Git's hidden history folder and an initial branch named `main`. The two `config` commands affect **this repository only** (there is no `--global`); they usually succeed silently. The synthetic email is deliberate; these settings do not sign you into GitHub. The last command must print your lab folder. If it prints another folder or initialization fails, STOP.

### 4. Write the invented document

**Where:** Bash, lab folder. Copy this entire block, including the last `EOF` on a line by itself.

```bash
cat > README.md <<'EOF'
# Synthetic review exercise

This repository contains only teaching text created for the Track II collaboration lab.

## Current contract

- The status endpoint returns the documented response.
- This statement is a synthetic example for reviewer discussion, not a claim about a running service.
EOF
cat README.md
```

`cat` displays text. Here `>` writes/replaces a file, and `<<'EOF'` supplies the literal lines until `EOF`; no output during the write is normal. The last command should display exactly the document above. If the prompt stays at `>`, the shell is waiting for the closing `EOF`: finish it, or press Ctrl+C and repeat the block only in this new lab folder.

### 5. Review and save the baseline

**Where:** Bash, lab folder. Run this inspection first:

```bash
git add README.md
git diff --cached --check
git diff --cached --stat
git diff --cached
```

`add` selects content for the next commit. `--cached` inspects that selected content; `--check` reports whitespace errors and is **silent on success**; `--stat` summarizes changed files. Expect only the synthetic README. If a pager opens, press `q` to return. If private or unexpected text appears, STOP before committing.

```bash
git commit -m "docs: add synthetic review exercise"
git status --short --branch
git log -1 --oneline
```

`-m` supplies the commit message; `--short --branch` gives compact status including the branch; `-1 --oneline` shows the latest commit in one line. Expect a commit summary and `## main` without changed-file lines. If commit fails, inspect the message and `git status`; do not rerun initialization.

## Part B — Publish only this repository

### 6. Create an empty repository

**Where:** GitHub browser, signed in as the author.

1. Use the top-right **+** menu → **New repository** (or your profile → **Repositories** → **New**).
2. Confirm **Owner** is your approved lab account. Enter `track-ii-gh-collab-lab-` followed by a unique short suffix.
3. Choose the agreed visibility. Leave **Add a README**, **.gitignore**, and **license** off/None; do not choose a template.
4. Click **Create repository**. The empty repository should show **Quick setup** or “push an existing repository” instructions, not a file list with a commit.
5. Select **HTTPS** and copy its URL. Record the exact `owner/repository` in private notes.

If it contains an unexpected commit, STOP and create a different empty exercise repository. Do not force-push to replace existing history.

### 7. Check the destination, then push

**Where:** Bash, lab folder. Replace the sample URL below with the copied HTTPS URL; keep the quotes. Never include credentials.

```bash
REPO_URL='https://github.com/YOUR-USERNAME/track-ii-gh-collab-lab-UNIQUE-SUFFIX.git'
printf '%s\n' "$REPO_URL"
```

**STOP check:** if the output still contains `YOUR-USERNAME` or `UNIQUE-SUFFIX`, or differs from the browser's lab repository, fix the assignment before continuing.

```bash
git remote add github "$REPO_URL"
git remote -v
```

A **remote** is a saved destination; `github` is the name we chose, not an authentication method. `add` normally succeeds silently; `-v` displays fetch/push URLs. Confirm both are the intended lab repository. If it says the remote already exists, inspect it and use the resume instructions; do not replace an unknown destination.

```bash
git push -u github main
git ls-remote --heads github main
```

`push` sends commits; `-u` remembers this branch's upstream destination for later plain `git push`. `ls-remote --heads` reads branch pointers on the server. Expect `main` to be created and a SHA followed by `refs/heads/main`. Refresh the browser; README should appear.

If authentication is denied, verify the signed-in account/access with your instructor. If “non-fast-forward” appears, the remote has conflicting history: STOP, inspect the URL/history, and never add `--force`.

### 8. Invite your partner before relying on review

**Where:** browser, lab repository → **Settings** → **Collaborators** (personal repo), or **Collaborators and teams / Manage access** (organization).

1. Confirm the repository full name again. Choose **Add people**, find your agreed partner's exact account and invite only that person.
2. Where a role selector exists, choose **Write**, not Admin. Personal-repository collaborator access may already grant write; verify the access shown.
3. Partner: sign in to **your own account**, accept the invitation from GitHub notifications/email, and open this repository.
4. Author: check the access screen shows accepted access, not only a pending invitation.

Missing Settings means you may lack permission or be in the wrong repository. STOP and ask the owner. Never grant broad organization access just to finish this exercise.

## Part C — Propose, discuss and accept a change

### 9. Make a branch and a small proposal

**Where:** Bash, lab folder. First run `git status --short --branch`: it must show clean `main`.

```bash
git switch -c feature/review-contract
cat >> README.md <<'EOF'

## Review checklist

- Check that descriptions distinguish examples from measured behavior.
- Ask for evidence when a statement implies a running system was tested.
- Record unresolved questions rather than silently assuming success.
EOF
git diff --check
git diff -- README.md
```

`switch -c` creates and selects a branch; `>>` appends rather than replaces. `--` separates Git options from the file name. Expect only the added checklist; `--check` should print nothing. If the branch already exists, STOP: you may be resuming. Do not append the checklist twice.

```bash
git add README.md
git diff --cached --check
git commit -m "docs: add review checklist"
git push -u github feature/review-contract
git status --short --branch
```

Expect the feature branch on GitHub and no uncommitted file entries. A successful push has not changed `main` or opened a PR.

### 10. Open the proposal in the browser

**Predict before opening:** which branch receives the change and which carries it? If the feature push succeeded, what evidence would still be missing for an integration decision? Keep the prediction in your existing notes; do not perform an extra action.

**Where:** repository → **Pull requests** → **New pull request**.

1. Choose **base: main** (destination) and **compare: feature/review-contract** (proposal). Read the diff before clicking **Create pull request**.
2. Title: `docs: add a review checklist`. Description: explain the purpose and README-only scope; state that `git diff --check` and local status were checked, but no application/browser test ran. Ask: “Does this checklist ask for evidence without claiming a service was tested?”
3. Click **Create pull request**, not a draft PR. On its **Files changed** tab, verify only the checklist addition appears.
4. On **Conversation**, use **Reviewers** → selector/gear to request your partner. Copy the PR URL to private notes. In **Commits**, open the latest commit and copy its SHA.

If the diff is empty/backwards or contains unrelated files, STOP. Check base/head and local branch before requesting approval. Do not merge just to see what happens.

### 11. Observe the difference between pending and submitted feedback

**Predict before the controlled pause:** will the author see a pending line review as a submitted decision? Would a visible comment alone establish approval or an enforceable merge block?

**Where:** partner's browser/account, PR → **Files changed**.

1. Partner reads the full diff, hovers beside an added checklist line, clicks the **+** line-comment control, and writes: “Please make explicit that a static diff check is not a browser test.”
2. Choose **Start a review**. **Pause here deliberately.** Ask the author to refresh their PR page: an unsubmitted/pending review is not a published review decision. Record this procedural failure in notes; do not call it approval.
3. Partner clicks **Review changes** (or **Finish your review**), chooses **Comment** or **Request changes** with a short explanation, and clicks **Submit review**.
4. Author refreshes **Conversation**. Expect a visible submitted review event and line-comment thread. Reply: “I will state the limit of the static check explicitly.”

If the review is still “Pending,” the reviewer must finish submitting it. If the author cannot see the thread, verify the partner's account and exact PR URL. No one should share login sessions.

**Reflect on the evidence:** compare your prediction with the pending/submitted states you actually observed. Record separately what was written, what was submitted, and what policy was configured. Do not infer enforcement from the conversation alone.

### 12. Improve the proposal and get a fresh decision

**Predict before editing:** the head SHA will change while the base/head branch names remain the same. Which review evidence still describes the old revision? What must the reviewer inspect before giving the fresh decision below?

**Where:** editor, open **the lab folder's** `README.md`. Under `## Review checklist`, add this sentence, then save:

> A static diff check does not establish that a browser request succeeded.

**Where:** Bash, lab folder, still on `feature/review-contract`.

```bash
git diff -- README.md
git add README.md
git diff --cached --check
git commit -m "docs: clarify validation evidence"
git push
```

Check the diff before committing: only that sentence should be new. In the browser, the PR should now show another commit. Record its new head SHA. Partner rereads **Files changed**, checks the reply/change, then **Review changes → Approve → Submit review**. Resolve the addressed conversation using **Resolve conversation** when available.

Expect approval by a person other than the author, after the latest change. If approval is unavailable, check account and write access. Without branch policy this decision may be advisory; GH-LAB02 tests enforcement.

**Reflect after the new-head evidence:** compare the two recorded head SHAs and the full diff. Explain why the branch name alone would not have identified the reviewed content. A fresh decision is review evidence, not a browser-test result.

### 13. Merge and verify the accepted revision

**Predict before merging:** must the accepted `main` SHA equal the feature head under every allowed merge method? Which actual observation will identify the accepted revision rather than merely the proposed one?

**Where:** author browser, PR → **Conversation**.

1. Check the final diff and current submitted approval. If any concern remains, STOP and resolve it with the reviewer.
2. Use an allowed merge option (**Merge pull request**, **Squash and merge**, or **Rebase and merge**) and its confirmation button. Record the chosen method. Do not alter repository-wide settings to make a button available.
3. Expect a **Merged** PR state. Keep the repository for GH-LAB02; do not delete it yet.

**Where:** Bash, lab folder.

```bash
git fetch github
git ls-remote --heads github main
git log github/main -1 --oneline
git rev-parse github/main
git status --short --branch
```

`fetch` updates your local knowledge of remote history; it does not switch your checked-out branch. Expect remote `main` to advance and the working tree to remain clean. Save the full `github/main` SHA and PR URL in notes; compare it with GitHub **Code → main → latest commit**. Squash/rebase can produce an accepted SHA different from the feature head. If they disagree, STOP and check fetch/merge status, not force-push.

**Handoff:** this SHA identifies the accepted **synthetic document**, not the starter application's source. Later application provenance must come from the actual supplied/reviewed app revision. A merge is not evidence that an application built or ran.

**Transfer reflection after evidence:** suppose the same head were proposed against a different base, or the reviewer no longer had qualifying access. Which comparison and policy questions would you reopen? Answer from the saved evidence; do not change another branch or account to test the hypothetical.

## Save evidence, pause and resume

**Where:** private `notes.txt` and evidence folder. Record repository name/URL, base/head, PR URL, initial/latest head SHA, comment/reply, submitted reviewer decision, merge method and accepted `main` SHA. Save screenshots of the diff/review/merged state without account menus, email addresses, credentials or unrelated tabs; redact identities if sharing outside the cohort. Preserve unredacted evidence only under approved access.

If the terminal closes, reopen Bash and restore **your actual paths**, then inspect before acting:

```bash
LAB_ROOT="$HOME/track-ii-gh-lab01"
EVIDENCE="$HOME/track-ii-gh-lab01-evidence"
cd "$LAB_ROOT"
pwd
git status --short --branch
git remote -v
git log -3 --oneline
```

STOP if `cd`/repository checks fail. Set `REPO_URL` from your saved URL only if still needed. Variables disappear with the terminal, but commits, files and GitHub discussions remain. Read your last-completed-action note and GitHub timeline; do **not** repeat creation, appends or invitations. A failed push after a successful commit needs investigation of the push, not a duplicate commit.

## Cleanup and completion

1. Keep this repository, collaborator and notes until GH-LAB02 is complete. Record “retained for GH-LAB02.”
2. If not proceeding, agree retention with your partner/instructor. Remove temporary collaborator access via **Settings → Collaborators/Manage access** only when no longer needed.
3. If the owner elects deletion after grading: **Settings → General → Danger Zone → Delete this repository**. Read the exact full name and warnings; never delete someone else's repository. Confirm deletion in the browser. Local folders and saved evidence are separate and remain.
4. Local removal is optional: inspect the exact lab folder and clean status, then use your file manager to remove only that disposable folder after evidence is saved. Do not use wildcard/recursive terminal cleanup.

Completion requires synthetic-only content, correct base/head, a submitted line review and author response/new commit, fresh independent approval, merged state, accepted SHA, and a documented retention decision. Pending review, authentication failure or missing partner means **blocked**, not passed.

## Validation record and sources

**Author review, 2026-11-11:** isolated local preparation ran with Git 2.54.0/Bash 3.2.57 on macOS arm64 in SHA-1 and SHA-256 repositories. Baseline, proposal, documented editor change and follow-up commit, unchanged local main, clean README-only worktree, existing-path refusal and fresh-shell inspection were checked. The inherited-Git-context preflight was tested separately. No remote was configured: all publication, account, review, approval, merge and hosted cleanup steps remain **NOT RUN**. These checks do not establish an accepted GitHub revision or learner completion.

**Historical rewrite disclosure:** the earlier rewrite was documentation-only. No live GitHub creation, authentication, invitation, push, review, merge or deletion was performed; no novice timing/walkthrough is claimed. GitHub UI labels and plan eligibility can change. Historical source review date: 2026-10-19.

**Bounded local review, 2026-11-08:** synthetic baseline, proposal and follow-up commits replayed in a disposable local repository; clean worktree and two feature commits verified. All 15 Bash blocks passed `bash -n`. Git 2.28 minimum clarified. Hosted steps remain **NOT RUN**; local preparation does not prove a submitted review or accepted hosted revision.

- [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [Reviewing proposed changes](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- [Inviting collaborators](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)
