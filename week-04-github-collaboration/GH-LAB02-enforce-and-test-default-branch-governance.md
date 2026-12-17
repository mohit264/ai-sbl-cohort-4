---
id: GH-LAB02
title: "Enforce and test default-branch governance"
module: "GitHub collaboration"
week: 4
estimated_time: "75 minutes"
beginner_setup_time: "Allow an additional 20–40 minutes for account, permissions, policy UI and evidence setup; not learner-validated"
status: not-run
risk: medium
prerequisites:
  - "GH-L01"
  - "GH-L02"
  - "GH-LAB01"
environment:
  - "GitHub repository administrator or delegated edit-repository-rules permission"
  - "Independent collaborator with write access"
  - "Bash + Git 2.28 or later (inherited from GH-LAB01); course reference Git 2.47.3"
cost: "No cloud compute. Public repositories are internet-visible; private-repository protection depends on plan."
cleanup_required: true
---

# GH-LAB02 — Enforce and test default-branch governance

## What you are proving

A rule saying “use review” is different from a server that rejects changes without review. You will configure a review gate for the synthetic GH-LAB01 repository, try one ordinary direct push, preserve its rejection, then submit **that same local commit** through a reviewed PR.

**Starting state:** GH-LAB01 PR merged, remote `main` exists, an administrator can edit branch rules, and an independent write-access reviewer is available. **Target:** direct push denied by policy, PR blocked before approval, reviewed PR merged, accepted remote SHA recorded. The original 75-minute activity estimate is not newly measured; allow the additional setup time above and reviewer waiting time.

Use the [lab handbook](../../lab-handbook.md) and the [GH-LAB01 walkthrough](GH-LAB01-create-and-review-a-pull-request.md) for terminal and review basics. A student ZIP need not contain `.git`: this lab clones the remote repository you created, not the course repository.

## Safety and stop conditions

- Only the disposable GH-LAB01 repository is authorized. Confirm its exact **owner/name** before every settings change and push. Never use a workplace/production repository.
- The author and reviewer use different accounts; do not share credentials. Copy only credential-free HTTPS URLs. Redact tokens, emails, identities and unrelated tabs from shared evidence.
- Public means internet-visible; retain synthetic content only. Confirm [protection feature eligibility](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches): Free public repositories or an eligible private-repository plan. Do not pay for a plan or change visibility without the owner's decision.
- Never use force push, delete `main`, disable the gate to merge, or make more test commits after unexpected acceptance. No required CI checks yet: actual CI/check names arrive in Week 11.
- **STOP** means leave the current state intact and do not execute the next action. A rejection caused by authentication/network failure is **not** proof that protection works.
- Use an interactive Bash terminal without `set -e` (errexit). The expected failed push must leave the shell open long enough to capture its status. Do not paste this walkthrough into a strict-shell script; ask for setup help if your shell exits on failed commands.

Before any repository operation, check inherited Git settings:

```bash
if [ -n "${GIT_DIR+x}${GIT_WORK_TREE+x}${GIT_COMMON_DIR+x}${GIT_INDEX_FILE+x}${GIT_OBJECT_DIRECTORY+x}${GIT_ALTERNATE_OBJECT_DIRECTORIES+x}${GIT_CONFIG_COUNT+x}${GIT_CONFIG_PARAMETERS+x}" ]; then
  printf 'STOP: inherited Git context settings exist; get setup support before continuing.\n'
else
  printf 'Git context is clear.\n'
fi
```

`${NAME+x}` checks presence without printing values. Continue only with `Git context is clear.` Otherwise Git may use a different repository, index or working tree despite `pwd`, invalidating the destination checks. Preserve organizational settings and ask for help; do not change global configuration. Repeat this preflight in a new terminal before resuming.

## Part A — Prepare an independent working copy

### 1. Confirm people, access and the remote

**Where:** browser, GH-LAB01 repository → **Code**.

1. Check the displayed full name against your GH-LAB01 notes. The branch selector should show `main`, and README should contain your merged clarification.
2. Open **Settings**. If absent, ask the owner for the appropriate lab permission. Do not use someone else's login. Admin or explicitly delegated rule-edit permission is needed.
3. Confirm your partner accepted their collaborator invitation and can submit a qualifying write-access review. Keep that partner available for Part C.
4. Copy **Code → HTTPS** URL and save it privately.

**Where:** Bash terminal, any directory.

```bash
git --version
bash --version
LAB_ROOT="$HOME/track-ii-gh-lab02"
if [ -e "$LAB_ROOT" ]; then
  echo 'STOP: this lab folder already exists; inspect it or use the resume section.'
else
  mkdir "$LAB_ROOT"
fi
```

Expected: Git 2.28 or later (GH-LAB01's minimum), Bash version text and silent successful directory creation. The course reference remains Git 2.47.3/Bash 5.2.37/Linux x86_64; record your actual values. `[ -e ... ]` tests path existence. If Git is older, a command fails or STOP appears, do not continue; a fresh attempt needs a different path.

### 2. Create an evidence area and clone

**Where:** Bash. Enter your new folder first and verify `pwd` before any later command.

```bash
cd "$LAB_ROOT"
pwd
mkdir evidence
EVIDENCE="$LAB_ROOT/evidence"
REPO_URL='https://github.com/YOUR-USERNAME/track-ii-gh-collab-lab-UNIQUE-SUFFIX.git'
printf '%s\n' "$REPO_URL"
```

Replace the example URL with the copied URL. STOP if placeholders remain or owner/name is wrong. `mkdir` normally prints nothing. Evidence is outside the cloned repository so it will not be committed.

```bash
git clone "$REPO_URL" governed-repo
```

Expect download/progress text and a `governed-repo` folder. If cloning fails, STOP and resolve authentication/network/access; do not continue with `cd` into a missing folder.

```bash
cd "$LAB_ROOT/governed-repo"
pwd
git remote rename origin github
git config user.name "Track II Governance Learner"
git config user.email "track-ii-governance-learner@example.invalid"
git status --short --branch
git branch --show-current
git remote -v
git ls-remote --heads github main
```

`clone` downloads a separate working copy. `rename` changes its remote nickname from `origin` to `github`; it does not change the server. Local `config` sets synthetic commit author text, not login. These setup commands normally succeed silently. Expect clean branch `main`, correct remote, and a SHA next to `refs/heads/main`. If branch, destination or status differs, STOP.

**Evidence:** editor → new `notes.txt` in `$LAB_ROOT/evidence`. Record date, versions, exact local paths, credential-free URL, operator account/role (private), reviewer arrangement, and last completed action.

## Part B — Configure and test the gate

### 3. Inspect all existing policy before adding any

**Where:** browser, exact lab repository → **Settings**.

1. Under **Code and automation**, open **Branches** and inspect **Branch protection rules**.
2. Also inspect **Rules → Rulesets** where available. An empty classic-rule list does not prove no organization/repository ruleset applies.
3. Record current rules, branch patterns and exceptions. If unfamiliar policy already applies, STOP and ask the instructor/owner; do not delete it or layer a new rule blindly.

Expected: you can explain which rules currently affect `main` and whether you may edit them. If permissions/plan hide the controls, resolve that before proceeding. A README promising review is not a substitute.

### 4. Save a minimum classic branch-protection rule

**Predict before configuration:** which actor, exact branch and ordinary action will your rule constrain? Could a saved screenshot establish that an administrator is not exempt? Put your expected result in the existing evidence notes.

**Where:** browser, **Settings → Branches → Add classic branch protection rule** (sometimes **Add rule** within the classic protection section).

1. Enter **Branch name pattern: `main`**, exactly. This walkthrough assumes `main`; if your default branch differs, STOP and resolve the prerequisite rather than guessing.
2. Select **Require a pull request before merging**. Within it, enable required approvals and set **1**.
3. Enable **Dismiss stale pull request approvals when new commits are pushed** where available.
4. Enable **Require conversation resolution before merging** where available.
5. Select **Do not allow bypassing the above settings** (older UI may say **Include administrators**). Inspect any actors allowed to bypass required PRs; the account doing this test must not be exempt.
6. Leave **Allow force pushes** and **Allow deletions** unchecked. Do not add required status checks, code-owner requirements, deployments or other gates for this exercise.
7. Click **Create / Save changes** at the bottom. Complete your own account's reauthentication if GitHub asks; never record a password or code.
8. Reopen the saved rule. Confirm pattern, approval count, stale-review/conversation settings and bypass restriction persisted. Save a redacted screenshot and text summary in evidence.

If only rulesets are offered, STOP for the instructor to map the same requirements and effective bypass behavior in that UI; do not guess at a second policy mechanism. If the feature is unavailable on your plan, the owner chooses a supported synthetic/public or eligible private repository. No live policy test can be claimed until this prerequisite works.

**Checkpoint:** this screen proves intended configuration only, not enforcement. The next action deliberately tests enforcement using the same account, including when that account is admin.

### 5. Capture remote state and create one test commit

**Where:** Bash, `$LAB_ROOT/governed-repo`.

```bash
pwd
git status --short --branch
git branch --show-current
git remote -v
git ls-remote --heads github main > "$EVIDENCE/main-before.txt"
cat "$EVIDENCE/main-before.txt"
```

Expect clean `main`, the lab remote, and one SHA/ref line in the file. `>` saves/replaces output rather than showing it; `cat` displays the saved file. If empty, wrong, or an error occurs, STOP before editing. Never reuse this filename to conceal a previous attempt.

```bash
printf '\nDirect-push test marker: this commit must be integrated through review.\n' >> README.md
git diff --check
git diff -- README.md
```

`printf` prints text; `\n` is a newline; `>>` appends. Expect one added synthetic marker and silent whitespace checking. Do not repeat this append on resume.

```bash
git add README.md
git diff --cached --check
git commit -m "test: attempt direct update to protected main"
git rev-parse HEAD > "$EVIDENCE/attempted-commit.txt"
cat "$EVIDENCE/attempted-commit.txt"
```

`--cached` checks the staged change; `HEAD` means the current local commit. Expect a successful local commit and full SHA. A branch policy lives on GitHub and does not prevent local commits. STOP on commit failure.

### 6. Attempt the ordinary push once and preserve its result

**Predict before this one controlled action:** what combination of push output, exit status and remote SHA would distinguish policy denial from authentication/network failure? If the push is accepted, name the existing STOP condition—not another experiment.

**Where:** Bash, same clone. Copy the first three lines together so the status is captured before any other command changes it.

```bash
git push github main > "$EVIDENCE/direct-push.txt" 2>&1
PUSH_STATUS=$?
printf '%s\n' "$PUSH_STATUS" > "$EVIDENCE/direct-push-exit.txt"
cat "$EVIDENCE/direct-push.txt"
cat "$EVIDENCE/direct-push-exit.txt"
git ls-remote --heads github main > "$EVIDENCE/main-after-attempt.txt"
cat "$EVIDENCE/main-after-attempt.txt"
```

`2>&1` sends errors to the same evidence file as normal output. `$?` is the previous command's exit status; `0` means success, nonzero means failure. This deliberate failure does not close your terminal.

**Expected:** nonzero push status, a server message about protected-branch/repository-rule rejection, and remote SHA unchanged from `main-before.txt`. Error codes/wording vary. Save the actual message, not a sample from someone else.

**STOP decisions:**

- **Exit 0 or remote changed:** stop immediately. Record failed acceptance; inspect full repository name, active matching pattern, saved settings and bypass actors with the instructor. Do not force-reset remote history, add another commit, or continue Part C as though denial occurred.
- **Authentication, DNS/network or access-denied error:** the test is inconclusive. Resolve connectivity/access first; preserve this evidence. A corrected attempt needs new evidence filenames and instructor agreement.
- **Rule denial and unchanged SHA:** proceed. This proves the tested account/branch/update was denied now, not that every actor or branch is protected.

## Part C — Recover through the intended route

**Reflect before proceeding:** only after the rule-denial and unchanged-SHA condition above, compare the actual evidence with your prediction. State the narrow claim about this actor/branch/action. Do not generalize it to bypass actors or other branches.

### 7. Put the rejected commit on a feature branch

**Predict:** will naming a feature branch require a second commit, and which remote reference should remain unchanged? Use the evidence gathered by the existing commands below.

**Where:** Bash, same clone, only after the expected rule denial.

```bash
git switch -c feature/recover-direct-push
git log -1 --oneline
git status --short --branch
git push -u github feature/recover-direct-push
git ls-remote --heads github main feature/recover-direct-push
```

`switch -c` names a new branch at the existing commit; no change is lost and no duplicate commit is needed. `-u` saves the upstream for future pushes. Expect feature branch push success, its SHA equal to `attempted-commit.txt`, and unchanged remote `main`.

If the feature push is also denied, STOP and inspect whether a rule matches every branch or this account lacks write permission. Do not relax `main`'s protection or force-push.

### 8. Observe the merge gate before approval

**Predict before opening the PR:** the same commit now uses a different route. Why can a feature push succeed while merging its PR must still wait? Which missing evidence should the merge panel identify?

**Where:** author browser → repository → **Pull requests → New pull request**.

1. Choose **base: main**, **compare: feature/recover-direct-push**. Expect only the synthetic test marker in **Files changed**.
2. Create a non-draft PR titled `test: route protected-branch test through review`.
3. In its description, explain the intentional direct-push test, attempted commit SHA and policy-denial outcome. Include only redacted output; never attach credentials or private workstation details to a public PR.
4. On **Conversation**, inspect the merge panel **before requesting approval**. It should show a required review is missing and ordinary merging is blocked.
5. Save that observation privately. Do not click an administrator override/bypass control to test it.

If the PR can merge without review, STOP and inspect effective policy/actor permissions. A later approval cannot repair the missing negative-test evidence.

**Reflect on the blocked state:** distinguish “PR exists” from “qualifying approval exists.” Record what the host actually reported, not what the settings screen led you to expect.

### 9. Obtain independent review and merge

**Predict before approval:** which condition should a submitted qualifying approval satisfy? If a code-changing commit arrived afterward, would that decision necessarily cover it? Reason about the configured stale-review rule without adding an extra test commit.

**Where:** author browser, PR **Reviewers** selector: request the partner.

**Where:** partner's separate account, PR → **Files changed**: read the marker and description; **Review changes → Approve → Submit review** when satisfied. A comment or pending review is not approval. Resolve any addressed review threads using **Resolve conversation**; do not silently dismiss unanswered concerns.

**Where:** author browser, PR → **Conversation**: confirm approval applies to the current head and the missing-review condition clears. If new commits were added, obtain fresh review; do not reuse stale approval. All configured conditions must be satisfied before using the allowed merge action and confirmation.

Expected: **Merged** state after qualifying approval. Save PR URL, approved head SHA, reviewer decision and chosen merge method. If an unexpected CI check blocks merge, STOP and inspect which rule introduced it; Week 4 does not invent check names or fake a pass.

### 10. Verify remote postconditions

**Where:** Bash, clone.

```bash
git fetch github
git ls-remote --heads github main
git rev-parse github/main
git log github/main -3 --oneline
git show github/main:README.md
git status --short --branch
git status --porcelain
```

Expect remote `main` to advance, README on that branch to contain the marker, and `--porcelain` to be silent (no uncommitted changes). Compare full accepted SHA with GitHub **Code → main → latest commit**; save it in notes. Fetch updates `github/main`, not your local `main` or checked-out feature branch. Squash/rebase may produce a different accepted SHA; a local rejected commit can remain on a different history. Do not use `reset --hard` just to make it look tidy.

## Evidence and resume card

**Transfer reflection after the recorded postconditions:** would this evidence prove enforcement for an emergency maintainer, a different target branch or a revised head tomorrow? Identify the actor, matching policy and current-review observations you would need; do not alter the lab permissions or repeat the push for this hypothetical.

Retain `notes.txt`, both remote-SHA files, attempted commit SHA, push output **and exit status**, saved-rule screenshot, blocked-before-review screenshot, approved/merged PR URL and final SHA. Record who tested the rule/role privately and what was not proved. Screenshots should omit account menus, email, tokens and unrelated repos. The synthetic merge SHA is **not starter-app provenance**.

**Where:** a reopened Bash terminal; restore your actual folder, then inspect:

```bash
LAB_ROOT="$HOME/track-ii-gh-lab02"
EVIDENCE="$LAB_ROOT/evidence"
cd "$LAB_ROOT/governed-repo"
pwd
git status --short --branch
git remote -v
git log -3 --oneline
```

STOP if navigation or repository identity is wrong. Read notes and existing evidence and check the browser timeline before continuing. Do not repeat appends, overwrite rejection evidence, recreate the branch, or rerun the direct push casually. `PUSH_STATUS` can be recovered by **reading** `direct-push-exit.txt`; a new terminal's `$?` cannot recover an earlier command's result.

## Cleanup and acceptance

1. Keep evidence and the clone until graded; record whether the remote is retained. No destructive reset is required.
2. If retained, keep protection in place, remove temporary collaborators through **Settings → Collaborators/Manage access** only after review work ends, and agree future visibility/access with the owner.
3. If the owner chooses deletion, confirm exact full name in **Settings → General → Danger Zone → Delete this repository**, read the warnings and confirm no partner needs it. Deleting a remote does not delete local copies/evidence.
4. Optional local cleanup: after grading, use your file manager to remove only the verified disposable clone. Keep the evidence sibling. Do not use recursive wildcard cleanup.

Pass only when the rule matches `main`, requires a PR/one independent approval, records stale/conversation/bypass settings, disallows force/deletion, contains no nonexistent CI gate, **rejects the normal direct push**, and permits the reviewed PR with verified accepted SHA. A plan/permission problem or unexpected acceptance is a documented blocker, not success.

## Validation record and sources

**Author review, 2026-11-11:** isolated local preparation ran with Git 2.54.0/Bash 3.2.57 on macOS arm64 in SHA-1 and SHA-256 repositories. A new synthetic local fixture, explicitly **not an accepted GitHub revision**, supported the marker commit, same-SHA feature-branch creation, clean status, existing-path refusal and fresh-shell inspection. The inherited-Git-context preflight was tested separately. No remote, policy rejection, submitted review or merge was simulated. Both hosted labs remain **NOT RUN**; no learner completion or platform enforcement is inferred.

**Historical rewrite disclosure:** the earlier rewrite was documentation-only; no GitHub configuration, push, review, merge, account invitation or cleanup was executed. Hosted UI, account/plan differences, novice walkthrough, timing and owner approval remain unvalidated. Historical source review date: 2026-10-19.

**Bounded local review, 2026-11-08:** a synthetic local fixture verified marker commit creation and a feature branch preserving that same SHA; all 11 Bash blocks passed `bash -n`. No push rejection or policy enforcement was simulated or tested. Hosted steps remain **NOT RUN**.

- [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Managing a branch protection rule](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule)
- [Managing rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets)
- [Reviewing proposed changes](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request)
