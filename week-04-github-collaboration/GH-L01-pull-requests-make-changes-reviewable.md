---
id: GH-L01
title: "Pull requests make changes reviewable"
module: "GitHub collaboration"
week: 4
estimated_time: "60 minutes"
status: draft
prerequisites:
  - "GIT-L01"
  - "GIT-L02"
  - "GRA-L01"
  - "GRA-L02"
---

# GH-L01 — Pull requests make changes reviewable

## Situation: two valid commits, one unanswered question

Mira proposes a README clarification: “A static diff check is not a browser test.” Her teammate Dev receives two valid commits and says, “It is in Git, so we can merge it.” They are changing a synthetic document, not the application. We will follow this one proposal through explanation, review, revision and acceptance. All short SHA labels below are illustrative identifiers, not captured repository output.

**Predict first:** Dev reads the proposal and comments “looks clear.” Mira then pushes another commit that changes the wording to “the browser works.” Is the old feedback evidence for the current proposal? Is it an approval? Would it stop or permit merging? Keep those three answers separate before continuing.

<details>
<summary>Compare the first attempted shortcut</summary>

The team tries to accept the change because the commits exist and a friendly comment is visible. That fails: Git records content and ancestry, not whether the claim is true. The comment concerned earlier wording and is not a submitted approval. Even a submitted approval only blocks or permits integration according to actual repository policy. A new revision needs inspection, not inherited confidence.

</details>

In Week 3 you learned that Git can tell you what objects exist, how commits relate, and whether branches diverge. It cannot infer whether the change meets the product requirement, whether a reviewer understood the intent, or whether a sensitive change deserves extra scrutiny. The missing piece is a **team-visible proposal and decision**.

**Central question:** What does a pull request add on top of ordinary Git history—and what does it still not guarantee?

By the end of this lesson, you should be able to explain the base/head relationship, review the proposed diff against intent, distinguish comments from formal review decisions, and state which guarantees require repository policy or automated checks.

## A familiar model: proposing an edited notice for signoff

Imagine proposing a revised safety notice for a shared workshop. The editor attaches the current notice, a marked-up replacement and a reason. A colleague can suggest wording or sign off the replacement. If the editor changes it after signoff, the signature on yesterday's text cannot tell us whether today's text was inspected. And signing “the machine works” does not run the machine.

| Familiar element | Pull-request counterpart | Useful prediction |
|---|---|---|
| Current notice being replaced | Base branch and its recorded revision | Changing the destination changes the comparison context |
| Marked-up proposed replacement | Head branch, current head SHA and full PR diff | A branch name alone does not identify fixed content |
| Reason and supporting notes | Intent and author evidence | A claim needs evidence of the right kind |
| Suggested wording versus submitted signoff | Comment versus submitted Approve review | Discussion is not automatically approval |
| Revised notice after signoff | New head commit after review | Reinspect the current diff; check stale-review policy |
| Office's acceptance rule | Repository policy and permissions | Signoff is enforced only by the actual rule |

**Mapping limit:** a PR is a hosted discussion about Git history, not a physical form or a new Git object. GitHub computes comparisons and applies configured rules; signatures are only an analogy for review decisions. Neither signoff nor policy proves build, browser or runtime correctness.

## Observe before naming the mechanism

Suppose branch `feature/add-status-description` contains two commits not yet on `main`. A comparison shows `main` as the base and the feature branch as the head. If the feature branch is selected as the base by mistake, the proposal can describe the inverse of what the author intended. If new commits are pushed after review, the reviewer may be looking at a different change from the one they approved.

The first-principles problem is not “How do I click New pull request?” It is: **How can people share the exact proposed delta, discuss its meaning, and keep the decision associated with the reviewed revision?**

```text
PROPOSAL BOUNDARY
head feature/add-status-description @ c3d4e5f
       -- proposes integration into --> base main @ a1b2c3d
       [intent + full diff + evidence + review]
                       |
                 policy decision
                       v
ACCEPTED SOURCE: main @ e5f6a7b (illustrative merge result)
RUNTIME: still untested by this proposal
```

## Derive the collaboration contract

A useful proposal needs five pieces of information:

1. **Intent:** What problem or requirement is being addressed, and why now?
2. **Scope:** Which base branch and source/head branch are being compared?
3. **Evidence:** Which commits and file changes make up the proposal? What did the author execute, and what remains untested?
4. **Review:** Who inspected the change, which questions were raised, and what decision did they submit?
5. **Integration outcome:** Was the change merged, closed without merge, or left unresolved? Which commit represents the accepted integration?

Derive these rather than memorize them: content alone cannot explain purpose, so add intent; a change is relative to a destination, so record scope; intent does not demonstrate behavior, so bound the evidence; authors can miss mistakes, so make review explicit; and branch names move, so record the accepted revision. Each piece repairs a different gap in the team's shortcut.

A pull request gathers this information into one shared discussion around proposed changes. GitHub displays its conversation, commits, and file diffs; configured integrations may also surface checks. The exact page layout can change, but the architecture is the same: a proposed branch is compared with a target branch, and humans and configured automation contribute evidence before integration. See GitHub's [pull-request overview](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) and [review workflow](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request) (accessed 2026-10-19).

### Read the direction correctly

- **Base** is the branch receiving the proposed change, often `main`.
- **Head/compare** is the branch carrying the proposed change, often a short-lived `feature/...` branch.
- **Commits** describe reachable history differences according to the platform's comparison; they are not a substitute for reading the final diff.
- **Diff** displays changed lines/files relative to the selected base. Review the whole intended delta, not only the last commit message.
- **Conversation** captures design questions, responses, review summaries, and the eventual outcome.
- **Review decision** is an explicit “Comment,” “Approve,” or “Request changes” action. These options communicate different intent; a line comment by itself is not automatically an approval.

A pull request is a **proposal to integrate a change**, not a new Git object type, not a guarantee that CI exists, and not proof that a deployed application works.

Cloning Git objects and refs does not preserve the complete hosted conversation, pending/submitted review state, permissions or policy history. Keep durable design rationale in an appropriate versioned document when future maintainers need it, and retain hosted decision evidence under the team's access and retention rules. A clone alone is not a complete collaboration audit backup.

**Comparison boundary:** GitHub's PR view is a three-dot comparison from the merge base to the head, not necessarily a subtraction of today's two branch-tip trees. A base-only change can be absent from the PR diff while still affecting the integrated result. Retargeting can change the merge base and proposed delta even when the head SHA stays fixed. Review the current comparison and integration context; do not infer them from unchanged branch names. Diff limits, collapsed/generated files and display filters can hide content from the current view, so “I read everything on screen” is not automatically “I inspected the entire proposed change.” See [GitHub branch comparisons](https://docs.github.com/en/pull-requests/reference/branches) (rechecked 2026-11-11).

The **merge base** is a best common ancestor used for the comparison, not necessarily the current base tip. Command notation also depends on the question: `git diff A..B` compares the endpoint trees, while `git log A..B` selects commits reachable from B but not A. Neither command by itself reproduces every hosted review/policy state. See [Git diff](https://git-scm.com/docs/git-diff) and [revision selection](https://git-scm.com/docs/gitrevisions).

## Follow one proposal through the system

The flow below is a reasoning model; it does not imply every organization uses the same branch naming or merge method.

```text
Author edits local files
        ↓
Author commits on a feature branch
        ↓ push
GitHub stores the branch and compares it with base `main`
        ↓
PR exposes intent + commits + diff + discussion
        ↓
Reviewer inspects evidence, leaves comments and submits a review
        ↓
Author responds with changes or explanation
        ↓
Policy and configured checks decide whether merge is allowed
        ↓
Accepted change becomes reachable from the target branch
```

**Walkthrough of the flow:** the author owns the first explanation and evidence. Git transports commits to the host. The pull request is the shared proposal. The reviewer does not just check spelling; they test the change against intent, correctness, compatibility, security, operational behavior, and the claim made in the PR. Repository policy determines which review/check conditions are enforced. Finally, the merge method creates the accepted relationship between the proposal and target branch; record the merge commit or resulting SHA so future steps have an exact input.

### Worked trace: one proposal, several revisions

Assume `main` stays at `a1b2c3d` until merge; the feature history is `a1b2c3d → b2c3d4e → c3d4e5f → d4e5f6a`. The PR proposes **head into base**, never the reverse. GitHub's PR diff uses a merge-base comparison; with this unchanged, ancestral base, the common ancestor is `a1b2c3d`. If the base advances, inspect the actual comparison rather than assuming a two-tip subtraction.

| Step | Base ← head | Intent, evidence and decision |
|---|---|---|
| Proposal revision 1 | `main@a1b2c3d ← feature@c3d4e5f` | `b2c3d4e` adds a checklist; `c3d4e5f` clarifies static-check limits. Mira describes both commits and the full README diff; no browser test is claimed |
| Comment, then review | `a1b2c3d ← c3d4e5f` | Dev's line comment is feedback. Only submitting Approve records an approval; whether it counts depends on Dev's eligibility and the rule |
| Predict before revision 2 | `a1b2c3d ← d4e5f6a` | Mira changes the sentence to “the browser works.” Does approval of `c3d4e5f` establish review of this new claim? |
| Inspect revision 2 | `a1b2c3d ← d4e5f6a` | No. Dev must inspect the full current diff and ask for evidence or correction. With applicable stale-approval dismissal, the changed diff dismisses the old approval; without it, policy may still count old approval |
| Accepted revision | `main@e5f6a7b` | Only after resolving the claim and obtaining the required current decision should integration proceed. This illustrative merge-commit result is recorded separately from head; squash/rebase may yield different identities |

The final row is a conditional outcome, not a claim that the unsupported sentence was accepted or any command ran.

```text
REVIEWED: base a1b2c3d ← head c3d4e5f -- Dev submits approval
                                      |
                                changed wording
                                      v
CURRENT:  base a1b2c3d ← head d4e5f6a -- old review is not new evidence
                                      |
                  applicable stale dismissal? yes: approval dismissed
                                              no: may still count
                                      |
                         inspect + resolve + fresh decision
```

## How to review without turning review into a ritual

Start with purpose, then inspect the complete changed surface. Ask:

- Does the description say what problem is solved and what is intentionally out of scope?
- Does the diff implement that claim, or are unrelated changes bundled in?
- Are error paths, input boundaries, authorization, configuration, and failure behavior considered where applicable?
- Are tests or manual observations linked, and do they prove the claim or only a narrower condition?
- Could the change break an interface used by the frontend, API, build, or later deployment?
- Are secrets, private data, or generated artifacts being committed?
- Can a future engineer understand why this change was made from the discussion and final diff?

GitHub recommends inspecting files individually, adding focused comments, and submitting a review summary. Line comments can remain pending until the review is submitted; don't confuse a draft review with feedback already published ([review documentation](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request), accessed 2026-10-19).

A good comment identifies evidence and consequence: “This branch accepts an empty value but the API contract says the field is required. Can we add a rejection test?” is more actionable than “This looks wrong.” Separate blocking correctness/security issues from preferences, and explain when a comment is advisory.

## What review decisions do—and do not—mean

- **Comment** provides feedback without declaring approval or requesting changes.
- **Approve** records a positive review decision for the proposed changes.
- **Request changes** records that the reviewer believes updates are needed.

These decisions are not equally enforced by default. GitHub's current documentation explicitly notes that a “Request changes” review will not prevent merging unless the relevant pull-request requirements are configured. Repository owners/admins can also bypass some requirements unless policy disables the bypass; a PR author cannot approve their own PR. If stale-review dismissal is configured, a code-modifying push after approval can invalidate the old approval and require another review ([GitHub review behavior](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request), accessed 2026-10-19).

**Currentness is about the reviewed change, not only a new head SHA.** With stale dismissal enabled, a changed diff or a merge base that introduces new changes can require fresh approval. Requiring approval of the **most recent reviewable push** by someone other than its pusher is a different setting: it need not dismiss every earlier approval. Inspect the selected policy rather than treating those settings as synonyms. The author cannot self-approve, and a visible review from an ineligible account does not necessarily meet a required-review count. See [protected-branch review settings](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) (rechecked 2026-11-11).

**Documented fact:** those are GitHub behaviors described in the linked documentation on the access date.  
**Engineering judgment:** require a second person to review changes to shared production code, and make review evidence proportional to risk.  
**Teaching simplification:** this lesson treats one approving review as a useful baseline; real organizations may need code-owner review, multiple teams, compliance evidence, or stronger separation of duties.

## A PR is one control in a larger delivery chain

For an application PR, the following handoff uses the accepted application revision. Our synthetic document proposal demonstrates the decision process; its SHA is not the application source input.

```text
Source revision → PR diff/review → configured policy/checks → merge commit/SHA
          ↑                                                            ↓
   author evidence                                          Week 5 builds this exact revision
```

The PR can make source changes reviewable. It cannot by itself show that `npm ci` is reproducible, that the React production build succeeds, that FastAPI is reachable from a browser, or that a container image is safe. Those claims require their own tests and evidence. This boundary matters because a successful GitHub UI operation should never be mistaken for end-to-end application validation.

**Counterexample:** all required reviewers approve a documentation change saying “the API is reachable,” but nobody makes a request. The review record can be genuine and the runtime claim unsupported. Improve the system by attaching bounded evidence to the current diff, applying explicit policy, and passing the actual accepted application revision to the build stage. The synthetic lab's README SHA is not starter-app provenance. CI is not introduced until Week 11.

**Accepted identity depends on integration method.** GitHub's merge-commit option preserves the feature commits and adds a merge point; squash integrates a combined change as one new commit; GitHub rebase-and-merge creates new commit identities without a merge commit and can drop originally empty commits. That hosted rebase behavior is not a promise that ordinary local rebase always rewrites an already-based commit. Save the actual accepted target SHA, chosen method, PR head and relevant evidence instead of assuming they are identical. A later branch tip can move again, so preserve the observation time too. See [pull request merges](https://docs.github.com/en/pull-requests/reference/pull-request-merges) (rechecked 2026-11-11).

A **Merged** badge alone does not reconstruct the route. GitHub can mark a PR merged indirectly when its commits become reachable through another integration, even if that particular PR's requirements were not satisfied. The labs require the independently recorded review, approved head, chosen merge route and accepted target observation, not a badge standing in for those facts. The same separation applies to checks: a displayed or policy-accepted status is not proof that every intended test executed. Week 11 will examine check identity, producer and tested candidate.

### Production pain patterns: beyond one review

These are conceptual extensions within the existing allocation, not additional lab operations.

**Composition breaks without a text conflict.** An API/provider change and a frontend/consumer change can each pass their own tests yet disagree when combined. A **candidate** is the exact proposed integrated revision; an **integration check** evaluates relevant combined behavior on that candidate. A clean merge only establishes that Git formed a result. Test provider/consumer contracts on the combined candidate, and record which inputs were checked. A merge queue coordinates candidate ordering and checks; it cannot invent a missing compatibility test or make an irrelevant check meaningful.

**Review capacity becomes a dependency.** Review capacity is the team's available attention and relevant expertise, not the count of people on a reviewer list. Large mixed-purpose diffs can take longer to inspect; waiting while the base changes can cause stale evidence and rework. Smaller coherent proposals, explicit urgency and risk-based specialist routing can improve the feedback loop, but measure actual waiting/rework rather than promising a fixed speedup. A **code owner** is a person/team designated for paths to help route review; enforcement still depends on repository configuration. If the needed reviewer is unavailable, use an accountable authorized alternative or defer the change, not an unexplained rubber stamp. See [code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) and [DORA small batches](https://dora.dev/capabilities/working-in-small-batches/).

**A reviewed name is not build provenance.** **Provenance** links an output to its actual source and production process. Record the accepted application commit as the build's actual checkout/input, then identify the resulting artifact; a branch name that moves or the synthetic lab's README SHA is not enough. Dependencies, toolchain, configuration and build environment can change the output even with the same source commit. Later build/artifact lessons provide those additional identities and verification steps; this week does not establish a reproducible build.

**Production can contain mixed versions.** During a rollout, replicas can run different revisions, cached clients may still call an older contract, and queued records may have been produced by older code. Review compatibility in both necessary directions, deployment order, data/schema assumptions and the recovery plan. A feature flag can control exposure but does not automatically make a schema or side effect reversible. Inspect consumers and retained data, not only the new source diff. The same base/head review model remains useful, but its runtime evidence must account for the actual mixed-version boundary.

## Common mistaken assumptions

| Assumption | Why it fails | Better question |
|---|---|---|
| “A PR is approved, therefore tests passed.” | A check is only present if a workflow/integration created it; approval is a review decision. | Which named checks ran, and what did they prove? |
| “Request changes blocks merge.” | Enforcement depends on repository rules and permissions. | Which exact rule makes this decision enforceable? |
| “The last commit is all I need to review.” | The proposal may contain multiple commits or a wider diff. | Have I inspected the full current diff against the correct base? |
| “An approval lasts forever.” | Configured stale-review rules can dismiss approvals when the change changes. | Does the policy re-evaluate the exact reviewed revision? |
| “Any reviewer can satisfy a required approval.” | A branch rule may require approval from a user with appropriate repository write permissions or a designated code owner. | Does this review count against the configured rule? |

## Engineering decision record

For your next team change, write down:

- Why is a PR the right collaboration boundary here?
- Which base branch and review roles are expected?
- What evidence is mandatory before merge, and which checks are not available yet?
- Which changes would require specialist review (security, API compatibility, deployment, data or cost)?
- How will the accepted commit SHA be recorded for the next stage?

## Deliberate simplifications ledger

This lesson uses one author branch, one target branch, one reviewer, and one required approval in a synthetic repo. It omits code-owner rules, signed commits, merge queues, environment deployment gates, compliance workflow, fork-based contribution and complex enterprise permissions. The central conclusions still hold: review must target an exact diff; review decisions and policy are different; and a PR alone is not runtime evidence. Later CI/CD lessons add automated checks and artifacts.

## Exit checks

**Unfamiliar transfer:** the head stays at `d4e5f6a`, the PR is retargeted from `main` to `release`, and Dev loses qualifying write access. Which earlier observations remain true, which comparison and permission checks must be repeated, and why is “same head” insufficient? Predict before opening the reasoning.

<details>
<summary>Compare the transfer reasoning</summary>

The head still names the same commit, and the historical discussion remains evidence of what was said. The destination and comparison context changed; read the actual full diff against `release`, inspect applicable rules and review eligibility, and obtain any required current review. Do not infer platform dismissal behavior from head identity alone. Even if integration is allowed, no build or runtime result follows.

</details>

1. Name the base and head of a proposal that merges a feature into `main`.
2. Explain one reason the full diff must be reviewed after new commits arrive.
3. Explain why a submitted “Request changes” decision does not necessarily stop a merge.
4. List two claims a PR does not prove about the running React/FastAPI application.
5. State which SHA Week 5 should use and why.

## Sources and further reading

- GitHub Docs, [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests), sections covering PR purpose and overview, accessed 2026-10-19.
- GitHub Docs, [Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request), “Submitting your review,” accessed 2026-10-19.
- GitHub Docs, [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), reviews and branch-policy behavior, accessed 2026-10-19.
