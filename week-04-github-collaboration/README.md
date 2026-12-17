# Week 4 — GitHub collaboration: make integration a team contract

**Status:** `draft` — author review/local preparation and presentation checks recorded 2026-11-11; hosted labs not-run; not approved for release

**Planned teaching time:** 120 minutes (2 × 60 minutes)  
**Planned lab time:** 150 minutes (2 × 75 minutes; excluded from teaching time)  
**Prerequisites:** Week 2 GitCore and Week 3 GitGraph lessons; a local Git installation; a GitHub account; for the protected-branch lab, repository-admin access and one independent reviewer.

## The engineering question

Week 3 established that two branches can diverge, that merge and rebase produce different histories, and that a rejected push is a useful safety signal. But a technically valid commit graph does not tell a team whether a change is understandable, reviewed, authorized, or safe to integrate.

This week asks: **How do we turn a local change into a reviewable proposal, and how do we make the shared default branch enforce the team's minimum integration contract?**

## What you inherit

- A versioned source revision and the Git object/reference model from Week 2.
- A commit DAG, conflict-resolution experience, and safe recovery vocabulary from Week 3.
- The evidence-first rule: inspect before changing state; verify the result instead of trusting a green command alone.

## What changes this week

GitHub adds a shared collaboration boundary. A pull request (PR) presents a proposed change against a base branch, exposes commits and a diff, gathers discussion/review, and can display checks when integrations are configured. A PR is not itself a test suite, a security review, a deployment, or proof that the whole application works. Required policy is a separate mechanism: an unprotected default branch may still accept changes that the team hoped would be reviewed.

## Learning route

1. [GH-L01 — Pull requests make changes reviewable](lessons/GH-L01-pull-requests-make-changes-reviewable.md)
2. [GH-L02 — Branch protection and integration governance](lessons/GH-L02-branch-protection-and-integration-governance.md)
3. [GH-LAB01 — Create and review a pull request](labs/GH-LAB01-create-and-review-a-pull-request.md)
4. [GH-LAB02 — Enforce and test default-branch governance](labs/GH-LAB02-enforce-and-test-default-branch-governance.md)
5. [EC-003 — Trunk-based development and feature-branch trade-offs](../engineering-curiosities/EC-003-trunk-based-and-feature-branch-tradeoffs.md)

The labs use a small synthetic repository rather than pushing this course's starter application to a public host. The repository is disposable; the review roles should be played by two distinct accounts or by a learner and an assigned instructor/partner.

**Optional interactive versions of the lessons** (open in a browser; same content, with click-to-reveal checks and a branch-policy simulator): [GH-L01](../interactive/week-04-github-collaboration/GH-L01-pull-requests-make-changes-reviewable.html) and [GH-L02](../interactive/week-04-github-collaboration/GH-L02-branch-protection-and-integration-governance.html). The Markdown lessons remain the source of record.

## Exit evidence

Produce a PR URL and merged commit SHA; one meaningful line-level review comment and a recorded author response; a screenshot or text capture of the applicable branch rule; evidence that a direct push to protected `main` is rejected; and a short decision note comparing trunk-based development with longer-lived feature branches in the context of your team's change size, review latency, test confidence, and release risk.

## Safety and truth boundaries

- Public repositories are visible on the internet. If using a public repository, include only synthetic lab text—never company code, customer data, credentials, tokens, or private URLs. GitHub documents the exposure implications of public repositories ([About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-repository-visibility), accessed 2026-10-19).
- Do not paste an access token into a command, URL, source file, or screenshot. Use the supported browser/credential-manager flow.
- Branch rules only enforce the settings actually enabled, and administrators/bypass actors can be exceptions unless governance closes that path. Verify effective settings and test the behavior.
- Do not configure a required status check that does not exist yet. CI is introduced in Week 11.
- Week 1–3 remain drafts. Their open validation/review blockers are not waived by completing these Week 4 activities.

**Validation disclosure (2026-11-11):** author checks covered local synthetic Git preparation in SHA-1/SHA-256, inherited-context guards and fresh-shell inspection, plus Chromium presentation/model/keyboard and script-free reading. No GitHub repository, credential flow, review, branch policy, hosted push/denial or merge was executed. Local object-format checks do not certify hosted-provider compatibility. Both hosted labs remain **not-run**; beginner timing, independent approval and released-package validation remain open.

## Handoff to Week 5

The reviewed and merged application source revision is the governed input for Week 5's container image exercise—not an unexplained working-tree snapshot. The labs here record a synthetic document SHA, which is not starter-app provenance: Week 5 must identify its actual supplied/reviewed application revision separately. The PR proves a collaboration decision was recorded; it does not prove the React/FastAPI application builds or runs. Historical Week 1 reproducibility observations belong to the revision tested then; they do not establish the state of the current supplied revision.

## Sources and further reading

- GitHub Docs, [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests), accessed 2026-10-19.
- GitHub Docs, [Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request), accessed 2026-10-19.
- GitHub Docs, [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), accessed 2026-10-19.
- DORA, [Trunk-based development](https://dora.dev/capabilities/trunk-based-development/), accessed 2026-10-19.
