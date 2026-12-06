# Week 3 — GitGraph: Branches, Integration, and Recovery

**Teaching time:** 150 minutes (2 × 75 minutes)  
**Separate lab time:** 180 minutes (2 × 90 minutes)  
**Status:** Draft; author review and bounded local validation recorded 2026-11-11; independent human/learner review and release approval remain pending.

## Why this week follows Week 2

Week 2 established Git's objects, trees, commits, references, and `HEAD`. Week 3 uses those foundations to investigate what happens when a branch name moves, two commit histories diverge, and Git must integrate independent work. We will not memorize merge/rebase commands in isolation; we'll predict the graph transformation, execute it in disposable repositories, and inspect the resulting graph.

The continuing illustrative story follows two engineers from divergent documentation changes to rejected publication, conflicting release evidence, and a displaced reference. Predict first, explain why the simple repair fails, map the bounded notebook/shift-report models to Git, then trace refs, parents and content. Finish by changing the ownership condition: a private-history technique is not automatically safe after someone else depends on that history. Interactive figures remain readable without scripts; simulator output is a model, not execution evidence.

## Learning outcomes

By the end of this week, you should be able to:

- Explain that a branch is a reference to a commit and show a directed acyclic commit graph.
- Find a common ancestor and distinguish fast-forward from three-way merge.
- Compare merge and rebase by observing parent relationships, commit identities, and final tree IDs.
- Inspect a conflict, preserve both contributors' intent, and prove the resolved result.
- Diagnose a non-fast-forward push rejection without force-pushing as a reflex.
- Use the local reflog as a recovery aid while understanding its limits.

## Lessons

1. [GRA-L01 — Branches Are Pointers; History Is a Graph](lessons/GRA-L01-branches-are-pointers-and-graphs.md) — 75 minutes.
2. [GRA-L02 — Conflicts, Rejected Pushes, and Safe Recovery](lessons/GRA-L02-merge-rebase-conflicts-and-recovery.md) — 75 minutes.

## Labs

1. [GRA-LAB01 — Explore Divergent History, Merge, and Rebase](labs/GRA-LAB01-explore-divergent-history-merge-rebase.md) — 90 minutes.
2. [GRA-LAB02 — Diagnose a Rejected Push, Resolve a Conflict, Recover a Reference](labs/GRA-LAB02-rejected-push-conflict-and-recovery.md) — 90 minutes.

## Environment and safe starting point

Use Bash on Linux/macOS or Ubuntu on WSL2. PowerShell syntax is not interchangeable with the commands in these guides. The labs use disposable copies of the shared React + FastAPI starter app and local repositories only; they do not require GitHub credentials or a remote network.

Use the pristine `students/starter-app/` under the course root, or your clean standalone Week 2 copy at `~/week2-gitcore-app-lab/starter-app`. The labs prompt for its absolute path; no particular outer folder name or starting directory is required. Never initialize or modify `.git` in the supplied starter. The labs copy it first, retain inherited history when present, check for inherited Git context settings, and stop when a target lab directory already exists. Keep lab output until your evidence is reviewed; don't use wildcard cleanup commands.

## Assessment evidence

Submit the before/after commit graphs, merge and rebase parent relationships, matching tree IDs from Lab 1, the actual non-fast-forward rejection from Lab 2, conflict-stage evidence, the resolved file, the verified bare-remote state, and the reflog recovery transcript. Explain why the chosen recovery preserves both contributors' work.

## Engineering Curiosity

Read [EC-002 — Merge vs Rebase: Which History Are You Optimizing For?](../engineering-curiosities/EC-002-merge-vs-rebase-history-safety.md). It asks you to compare the previous approach, the alternative mechanism, the actual value, and the trade-offs without declaring one command universally superior.

## Exit condition and handoff to Week 4

You should be able to make an evidence-based decision about local branch integration and recover from the lab's known failure conditions. Week 4 will add the collaboration contract around those operations: pull requests, reviews, branch protection, checks, and shared-team governance.

## Technical validation disclosure

On 2026-11-11, both labs passed scripted replay on macOS 27.2 arm64 with Git 2.54.0/Bash 3.2.57: fresh and inherited Week 2 source, SHA-1/SHA-256 and cumulative-workflow variants, expected failures, graph/content/ref checks, guarded recovery and fresh-shell reconstruction. Chromium presentation/model/keyboard and script-free reading checks were recorded separately. These are bounded author checks, not a beginner walkthrough, application test, alternate-platform certification or released-package audit. A written expected output is a prediction, not a claim of execution. This draft remains unapproved for release.

## Primary references

- [Pro Git — Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Pro Git — Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
- [Pro Git — Advanced Merging](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging)
- [`git push`](https://git-scm.com/docs/git-push), [`git reflog`](https://git-scm.com/docs/git-reflog), [`git reset`](https://git-scm.com/docs/git-reset)
