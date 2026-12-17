---
id: GH-L02
title: "Branch protection and integration governance"
module: "GitHub collaboration"
week: 4
estimated_time: "60 minutes"
status: draft
prerequisites:
  - "GH-L01"
  - "GRA-L01"
  - "GRA-L02"
---

# GH-L02 — Branch protection and integration governance

## Situation: the team agreed to review, but a direct push still works

Mira and Dev now have a reviewable proposal, but their team document is the only rule saying, “Never push unreviewed work to `main`.”

**Predict first:** Mira has write access and attempts a direct push. Does the written agreement itself give the server a reason to reject it? Would making Mira an administrator make that test stronger? State the actor, branch and action before reading the result.

<details>
<summary>Reveal the social-rule failure</summary>

A contributor accidentally pushes directly to the branch. The server accepts it. Repeating the agreement more firmly does not install a server-side gate. The team had a **social expectation**, not an enforced integration rule. Administrator status can introduce an exception rather than make the test stronger.

</details>

**Central question:** How do we turn the minimum rules for a shared branch into controls the hosting platform actually enforces—and how do we know those controls are effective?

By the end of this lesson, you should be able to distinguish team convention from repository enforcement, select a proportionate starting policy, test the direct-push boundary, and reason about the costs of different integration strategies.

## A familiar model: a checkpoint with an explicit rule

A workshop asks everyone to get a work order signed before collecting shared equipment. A sign on the wall is not a staffed checkpoint. A checkpoint needs to know which equipment is covered, who is collecting it, which signed version is current, and whether anyone has an exception. Testing one visitor's refusal does not establish what happens to a supervisor with a bypass badge.

| Familiar element | Repository counterpart | Prediction it supports |
|---|---|---|
| Sign asking for signoff | Team convention | A request is not enforcement |
| Covered equipment counter | Matching branch rule for `main` | A rule for another branch cannot establish this boundary |
| Visitor and exception badge | Actor permissions and bypass scope | The same action can differ by actor |
| Current signed work order | PR and qualifying current approval | Changed work may require fresh review |
| Checkpoint decision | Host policy evaluation | Missing requirements can block an update |
| Safe refusal and permitted collection | Negative push test and positive PR control | Both denial and an intended working route need evidence |

**Mapping limit:** GitHub evaluates configured software rules, not a human guard's judgment. A bypass is scoped to the applicable mechanism and actor, not a universal master key. A passed checkpoint proves neither equipment safety nor application correctness; policy cannot supply missing runtime evidence.

## Derive the need for enforcement

Git allows local branches and commits to be created independently. Pushing shares reachable commits with another repository, but the success or rejection depends on the receiver's rules and permissions. A branch named `main` does not become safe because of its name. A team needs a contract specifying what evidence must exist before the shared reference can advance.

Derive the gate from the failure: because local commits are independent, enforcement belongs at the receiving host; because not every reference has the same risk, identify the matching branch; because users have different authority, evaluate the actor and exceptions; because review can precede edits, evaluate current evidence; because saved settings can be ineffective, test the boundary and the permitted route.

Start with a few questions:

- **Who may change the default branch?** A broad write permission can be convenient but may allow accidental direct updates.
- **Which review is required?** A second person should inspect the proposed change; a PR author cannot approve their own PR.
- **What happens after review if new changes arrive?** The previously approved diff may no longer be the current diff.
- **Which checks exist now?** A required status check must correspond to a real check emitted by configured automation. Do not require a CI check before the course has introduced CI in Week 11.
- **Can a privileged actor bypass the rule?** Administrators, repository roles, rulesets and classic branch protection options affect enforcement. The effective policy—not the intention written in a wiki—is what matters.

## A minimum enforceable contract

For the Week 4 synthetic repository, use the following baseline as an exercise, not a universal production policy:

1. Proposals to update `main` must use a pull request.
2. One approving review from another authorized collaborator is required.
3. Dismiss stale approvals when new commits change the proposed code, so approval is associated with the current diff.
4. Resolve review conversations before merging, if available in the selected policy UI.
5. Keep force pushes and branch deletion disallowed for `main`.
6. Close or eliminate administrator/bypass exceptions for this lab so the direct-push test is meaningful.
7. Do **not** require status checks that do not yet exist. After Week 11 introduces CI, the team can select actual checks by their published names and test that failure blocks merge.

GitHub's protected branch features include requirements for pull requests/reviews, status checks, conversation resolution, linear history, merge queues, deployments and push/deletion controls. Availability depends on repository visibility and plan: GitHub currently documents protected branches in public repositories on Free, and public/private repositories on Pro, Team and Enterprise plans. Check the current plan matrix before choosing a private-repo path ([protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), [managing a branch protection rule](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule), accessed 2026-10-19).

## Policy as an executable specification

Think of the branch policy as a condition for a state transition:

```text
Proposed commit(s) + PR + current review evidence
                       ↓
           Evaluate the configured policy
             ↙                  ↘
  Requirements satisfied    Requirement missing
           ↓                     ↓
   Merge may proceed       Merge/push is blocked
```

“May proceed” is deliberate wording. A required approval may be present while another condition—such as a required status check, conversation resolution or deployment—still blocks the merge. Conversely, a protection rule may be bypassable by a role that holds elevated privileges. Always inspect the effective settings and perform a safe negative test.

Classic branch protection rules and rulesets are related but different configuration mechanisms. GitHub documents rulesets as allowing multiple rulesets to apply to a branch at once and making the applicable rules visible to readers, whereas only one classic branch-protection rule applies at a time to a given branch (subject to pattern matching and product behavior). Do not combine two mechanisms casually without first identifying which one is active and how exceptions work ([rulesets overview](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets), [converting branch protections to rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/converting-branch-protections-to-rulesets), accessed 2026-10-19).

**Selection is not layering.** Among classic rules, exact branch names take priority over patterns; creation order resolves documented ties. Multiple applicable rulesets instead combine with each other and the selected classic rule; for overlapping versions of a requirement, the more restrictive version applies. A ruleset must be active to enforce its requirements; a disabled configuration is not a denial boundary. Read access to active rules does not grant permission to edit them or bypass them. Inspect organization-level rules too, rather than assuming an empty repository-local classic list means no policy. Sources: [managing protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule) and [ruleset layering/status](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets), rechecked 2026-11-11.

**Review and automation controls answer different questions.** Stale-dismissal follows the reviewed diff and can be affected by merge-base changes; requiring approval of the latest reviewable push is a distinct setting. Neither certifies runtime behavior. Required checks can accept `successful`, `skipped`, or `neutral` outcomes under documented GitHub rules; an accepted gate is not proof that each intended test ran. Check identity, expected producer and tested candidate need separate evidence when CI is introduced. Do not configure those later-week controls in this synthetic lab merely to make a banner green.

### Worked trace: hold the commit steady, change the route

Illustrative only: remote `main` begins at `a1b2c3d`; Mira's local attempted commit is `b2c3d4e`. Assume an active matching rule requiring a PR, one eligible independent approval, stale dismissal and no bypass for Mira. Conversation requirements must also be satisfied; no CI is required this week.

| Actor | Branch / revision | Action and policy evidence | Expected result, not captured output |
|---|---|---|---|
| Mira, write access, no bypass | Local `main@b2c3d4e` | Create a local commit | Allowed locally; host rule has not been evaluated |
| Mira, same account | Remote `main@a1b2c3d` | Ordinary direct push of `b2c3d4e`; PR required | Rejected by rule; remote SHA stays `a1b2c3d` |
| Mira, same account | `feature/recover@b2c3d4e` | Push same commit to an unmatched feature branch | May succeed; protected `main` remains unchanged |
| Mira, same account | PR into `main`, head `b2c3d4e` | Attempt ordinary merge before independent approval | Blocked by missing required review |
| Dev, eligible independent reviewer | Same PR/head | Submit Approve, resolve addressed threads | Review requirement satisfied; merge may proceed if all other conditions hold |
| Mira, no bypass | Head changes to `c3d4e5f` | Push a change after approval; stale dismissal applies | Previous approval dismissed; merge blocked pending fresh review |
| Dev, then Mira | Current head `c3d4e5f` | Reinspect full diff, submit fresh approval, satisfy remaining rules, merge | Accepted result might be `main@d4e5f6a`; record actual method/SHA |
| Exception actor | Same protected branch | Direct push with a bypass that covers this rule/action | This gate may be skipped; other applicable rules can still block |

**Predict the counterexample:** would Mira's rejected push prove that the exception actor is blocked? No: it proves only Mira's tested operation at that moment. Would turning stale dismissal off make the changed diff reviewed? No: an older approval may count without being evidence that the new text was read.

```text
[actor + branch + action]
          |
          v
[matching active policy?] -- inspect --> [exceptions for THIS actor/action]
          |
          v
[current PR/review requirements] -- missing --> [blocked]
          |
        satisfied
          v
[may proceed under this gate] -- other rules may still block
```

The interactive simulator models PR presence, independent approval, changed commits, stale dismissal and bypass of one gate. It does not model every conversation/check requirement, branch-pattern combination, code-owner rule, merge conflict or permission. Changing its inputs is a prediction exercise, not GitHub execution; a completed checklist is a **plan complete / enforcement unverified** state.

## Test the contract instead of trusting the settings screen

A settings screenshot shows configuration, not necessarily its operational outcome. A good validation contains both a positive and negative test:

- **Negative test:** from a disposable clone, create a commit on local `main` and attempt a normal, non-force push. Expected: the host rejects the protected branch update and reports which policy prevented it. Record the actual message rather than hard-coding a particular error string.
- **Positive control:** create a feature branch from the attempted commit, push that branch, open a PR to `main`, obtain an independent approval, resolve review comments, and merge through the host.
- **Postcondition:** the merge is present on remote `main`, direct push remains disallowed, and no force push was used.

Use a clean disposable clone and synthetic content. Never test protection against a production repository or by forcing a push. If a direct push unexpectedly succeeds, stop immediately: preserve the output, do not make more changes, and inspect whether the rule matches `main`, whether it is active, and whether your role can bypass it. Do not create more commits to “see what happens.”

```text
[one synthetic commit + remote SHA before]
                    |
            ordinary direct push
                    v
[rule denial + nonzero exit + unchanged remote SHA]
                    |
         same commit on feature branch
                    v
[PR blocked before review] -> [current independent approval]
                    |
          permitted merge + fetch
                    v
[accepted remote SHA + saved evidence]

unexpected acceptance -> STOP; preserve evidence; inspect policy/actor
authentication/network error -> inconclusive, not policy proof
```

The improved system combines explicit matching policy, bounded exceptions, current review evidence and these paired observations. It does not replace judgment with a row of checked boxes.

**Bound the negative test precisely.** The attempt is a new, unreviewed synthetic commit. Its denial is not a theorem that every possible `git push` transport is forbidden. GitHub documents conditions under which a manually created merge matching its approved PR merge content can be accepted; other active rules still apply. The lab uses the normal hosted PR path and never asks you to construct that alternative. Likewise, a successful feature-branch push proves neither that the target may advance nor that a PR was approved. Preserve the actor, action, ref, proposed SHA, actual reason, time and before/after target observations. A network failure or unrelated actor moving the target makes the attempted inference inconclusive, not successful enforcement. See [protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) (rechecked 2026-11-11).

## Permissions and least privilege

There are two separate permission questions:

1. **Who can change the policy?** Repository admin or an appropriately delegated role controls the policy setup.
2. **Who can submit a qualifying review or merge?** Required reviews may need to come from a collaborator with write access or a code owner, depending on the configured rule. A comment from an account whose approval does not count is not evidence that the rule is satisfied.

Use a reviewer who is genuinely different from the PR author. Invite only the lab partner/instructor account needed for the exercise, remove temporary access when the repository is retained, and do not paste credentials into terminal commands. Public repository visibility is not a permission substitute; public code is available for anyone to inspect ([GitHub repository visibility](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-repository-visibility), accessed 2026-10-19).

## Engineering judgment: policy strength has a cost

More rules can reduce certain classes of accidental change, but they may also delay urgent fixes or encourage people to split changes into artificial commits, seek rubber-stamp approvals, or bypass controls. Start from a clear risk model. A one-person toy repository may need a lighter process than software that handles sensitive data or supports a critical production service. For a production repo, also consider code-owner coverage, automated tests, dependency/security checks, signed commits, deployment environment approval and an emergency-change process. Those controls are deliberately outside this week's minimum lab scope.

The purpose is not to maximize the number of boxes checked. It is to ensure that the evidence required for a safe change is collected, evaluated, and hard to bypass accidentally.

## Integration strategy: branches are a choice, not a virtue signal

The student note [EC-003](../../engineering-curiosities/EC-003-trunk-based-and-feature-branch-tradeoffs.md) compares trunk-based development and feature branches. There is no single answer for every team:

- Longer-lived feature branches can support isolation and review for larger changes, but increase how long divergence accumulates and may increase integration/review batch size.
- Trunk-based practices emphasize small batches and frequent integration; they reduce long-lived divergent lines but require effective tests, fast feedback, feature-flag discipline where relevant, and a review process that does not create a long queue.
- Pull requests and trunk-based development are not mutually exclusive. Teams can use PRs as quick, lightweight review boundaries with short-lived branches.

DORA's trunk-based-development guidance describes frequent small integrations as a practice and warns that overly heavy review processes can undermine the flow. Treat this as an engineering-practice model supported by the cited research context, not a guarantee that adopting a named branching strategy will automatically improve every outcome ([DORA: Trunk-based development](https://dora.dev/capabilities/trunk-based-development/), accessed 2026-10-19).

### Production pain patterns: keep the effective contract current

These are conceptual extensions within the existing allocation, not instructions to install more controls in the Week 4 lab.

**Policy drift:** the effective controls diverge from the intended contract as branches, repositories, roles or organization rules change. Copying a settings screenshot does not prove that a new branch name matches, an inherited rule remains active, or an automation identity lacks bypass rights. Inventory intended scopes and owners, then revalidate applicable organization/repository policy and authorized actor/action tests after changes. Keep authority to administer policy separate from the ability to submit routine changes where feasible. A human contributor's denial is not proof of a bot or app's permissions; scope automation credentials and exceptions to their actual responsibilities.

**Check-producer dependency:** a **check producer** is the workflow, app or service that emits the result a gate expects. A required name with no matching producer can block integration indefinitely. Renamed or disabled workflows, missing triggers, unavailable runners and failing integrations require different repairs from a genuinely failing test. Distinguish missing evidence, failing evidence and evidence for the wrong **candidate identity** (the exact proposed revision). Identify the producer's owner and restore the intended signal through an authorized change; do not fabricate success or casually remove a protection to clear the queue. **Fail closed** means an unmet required condition blocks the action, not that the whole delivery system is healthy. Availability and recoverability of the evidence producer are part of the design.

**Queue candidates differ from isolated PR heads.** A merge queue can test a temporary combination of the latest target with queued predecessors and the proposed change. Passing on the original PR head is not necessarily passing on that combined candidate. When using required GitHub Actions checks with a merge queue, workflows need the `merge_group` trigger to report on queue candidates; a third-party producer needs appropriate queue support too. Queue capacity, runner capacity and relevant tests remain dependencies. Week 4 introduces this boundary conceptually; configuring or executing a queue belongs to later authorized work. See [managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue).

**Roll out policy with a working permitted route.** A deny-all policy passes every negative test while preventing useful work. Stage authorized tests in a disposable setting: confirm the intended denial, missing-evidence block, and permitted reviewed action, plus how to restore a mistaken configuration without losing the audit record. Non-enforcing evaluation, where the particular feature/plan provides it, reports hypothetical outcomes; it is not proof that the production action was blocked. A saved rule, an evaluation result and a real enforced rejection are three different observations.

**Emergency change is an explicit exception, not unrecorded administration.** An emergency change is a separately authorized response to urgent operational risk. Define the actor, smallest necessary scope, reason, duration and evidence to retain; preserve the decision trail and independently check restoration afterward. One emergency actor's permission must not silently become every contributor's normal route. Restoring a repository rule is not proof that the service recovered: deployed artifacts, data, external effects and monitoring need their own verification. Do not practise emergency bypasses against real resources to complete this lesson.

## What this guarantees—and what remains unknown

- A correctly matching active branch rule can block operations that violate the selected requirements.
- A direct-push rejection proves the tested actor/branch/operation was blocked at that moment; it does not prove every other actor, bypass path, branch pattern, merge method or repository has the same policy.
- An approving review proves that an authorized review decision was recorded; it does not prove the app builds, tests pass, no vulnerabilities exist, or users can reach the API.
- A merged SHA provides traceability for Week 5; it does not establish dependency reproducibility or validate the entire React/FastAPI run path. Historical lockfile evidence concerns the revision tested then, not a claim about the current supplied revision. A synthetic document SHA is not the application build input.

## Exit checks

**Unfamiliar transfer:** an ordinary contributor's direct push to `main` was rejected yesterday. Today an emergency maintainer proposes merging a newly revised PR into `release`. Can yesterday's evidence authorize it? Identify what changed before revealing the reasoning.

<details>
<summary>Compare the transfer reasoning</summary>

Actor, branch, revision and action changed. Inspect the active policy matching `release`, that actor's scoped exceptions, eligibility/currentness of approval and all other applicable requirements. Plan authorized tests in a disposable setting; do not experiment with production or disable protections. Yesterday's rejection remains historical evidence, not proof of today's gate or the application's behavior.

</details>

1. Explain the difference between a team convention and an enforced branch rule.
2. Why does the lab avoid a required CI status check in Week 4?
3. Describe the positive and negative tests for a protected `main` branch.
4. What is the risk of leaving administrator bypasses unspecified?
5. State one situation where a longer-lived feature branch helps and one where it creates avoidable integration pressure.

## Deliberate simplifications ledger

The exercise uses one default branch, one feature branch, one required review, one repository and synthetic Markdown. It omits enterprise-scale code-owner routing, multiple simultaneous rulesets, required CI, release environments, merge queues, signed commits, fork permissions, incident exceptions and audit integrations. The valid conclusion is narrow: effective governance requires matching configuration, appropriate permissions and a behavior test—not merely a written policy or a screenshot.

## Sources and further reading

- GitHub Docs, [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), “About branch protection settings” and “Require pull request reviews,” accessed 2026-10-19.
- GitHub Docs, [Managing a branch protection rule](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule), supported options/permissions, accessed 2026-10-19.
- GitHub Docs, [Managing rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets), access/combination behavior, accessed 2026-10-19.
- DORA, [Trunk-based development](https://dora.dev/capabilities/trunk-based-development/), principles and common pitfalls, accessed 2026-10-19.
