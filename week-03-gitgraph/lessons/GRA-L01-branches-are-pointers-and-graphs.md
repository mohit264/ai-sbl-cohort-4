# GRA-L01 — Branches Are Pointers; History Is a Graph

**Track:** II — DevOps and Cloud Production Engineering  
**Week:** 3 of 18  
**Prerequisites:** Week 2 GitCore lessons and labs: Git objects, trees, commits, references, `HEAD`, and `git cat-file`.  
**Primary question:** If a branch is only a name that moves, what does it mean for two developers' histories to diverge?  
**Exit evidence:** A learner can explain a commit graph, locate the common ancestor, distinguish a fast-forward from a three-way merge, and predict what rebase changes before executing it.
**Planned teaching time:** 75 minutes. Examples and letter-labelled graphs are illustrative, not captured runtime evidence.

## 1. Start with a production-shaped mystery

Two engineers start from the same version of the React + FastAPI application.

- Engineer A adds a document describing the API health contract.
- Engineer B adds a release-validation section to the project README.
- Each engineer commits their work.
- Neither commit contains the other engineer's work yet.

Both engineers have a valid commit. Neither has necessarily made a mistake. But there is no single branch tip that includes both commits.

**Question:** What information does Git need to bring the two lines of work together without silently losing either one?

Call their shared baseline `A`, the health-contract commit `F`, and the README commit `M`. In the integration copy, `refs/heads/main` names `M`, `refs/heads/feature/health-contract` names `F`, and `HEAD` symbolically names `refs/heads/main`. Both `F` and `M` have parent `A`; neither contains the other commit.

**Predict before revealing a transformation:** if we simply move `main` from `M` to `F`, can following parents from `main` still find the README commit? Which object or reference must change to preserve both lines? Keep this prediction for the merge and rebase comparison.

<details>
<summary>Why the simplest approach fails</summary>

Renaming the destination does not combine snapshots or create parent edges. Moving `main` to `F` leaves the chain `F → A`; it does not make `M` an ancestor. Copying both files manually might produce the desired tree but still does not record both histories. We need to distinguish the content we want from the ancestry we want to retain.

</details>

### A familiar model: bookmarks in a versioned notebook

Imagine numbered, sealed notebook pages. Each page records a complete revision and the page number(s) it came from. Movable bookmarks mark where each reader is working. Turning to a bookmark is not photocopying the notebook; moving a bookmark does not alter a sealed page.

| Familiar element | Git counterpart | Prediction it supports |
|---|---|---|
| Sealed revision page | Commit object naming a tree and parents | Moving a name cannot change recorded ancestry |
| Movable named bookmark | Branch ref such as `refs/heads/main` | Two names can point to the same commit |
| Note saying which bookmark you are using | Symbolic `HEAD` | A normal new commit advances the checked-out branch |
| Page numbers recorded on a revision | Parent IDs | Following parents determines reachability |
| New revision combining two lines | Merge commit with two parents | Old commits keep their identities |

**Model limit:** Git stores content-addressed objects, not physical pages or copied books. A commit names a tree rather than embedding a printed snapshot; its ID depends on metadata as well as tree and parents. Rebase creates new objects, not an eraser changing a sealed page. Detached `HEAD` names a commit directly instead of a branch. The model predicts ref movement, not conflict resolution or application correctness.

Do not begin by memorizing `git merge` or `git rebase`. First reconstruct what the repository contains. Week 2 established that a commit refers to a root tree and zero or more parent commits; a root commit has no parent. A branch name is a reference to a commit; it is not a directory containing a copy of every branch's files. `HEAD` identifies the current checkout—usually through a symbolic reference to the current branch. See the Git book's explanations of [branches in a nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell) and [references](https://git-scm.com/book/en/v2/Git-Internals-Git-References).

## 2. Reconstruct the graph before naming the operation

Assume commit `A` is the starting point. Engineer A creates `F`; Engineer B creates `M` from `A` too.

```text
          F  feature/health-contract
         /
A -------
         \
          M  main
```

The ASCII picture is schematic: the parent direction is from each newer commit back to its parent. Git history is a directed acyclic graph (DAG): each commit points to its parent commit(s), and following parents must eventually reach older history. A normal commit has one parent; a root commit has none; a merge commit commonly has two parents. A commit ID identifies a particular commit object, so changing its parent changes the commit object and therefore its ID.

The graph answers questions that a command transcript alone cannot:

- **Shared ancestry:** `A` is the common ancestor of `F` and `M` in this small example.
- **Independent progress:** `F` and `M` each contain a change after `A`, but neither is an ancestor of the other.
- **Different tips:** `main` names `M`; `feature/health-contract` names `F`.
- **Different working states:** whichever branch is checked out controls the files presented in the working tree, subject to staged and unstaged changes.

A branch can move when a commit is created on it. Creating a branch is normally cheap because Git writes a reference to an existing commit rather than duplicating all files. This does not mean a branch is a separate folder, nor does it mean its history is immutable. The exact storage implementation can vary with repository format and maintenance, but the user-facing model remains that refs name objects and commits link to parents.

**Look below the model without confusing it with one storage layout.** With the files reference backend, a loose branch ref can be stored under `refs/heads/`; maintenance may instead place its value in `packed-refs`. A loose ref can override a packed entry. Linked worktrees also separate some per-worktree metadata from shared repository data. Repositories using [reftable](https://git-scm.com/docs/reftable) store refs differently. Use Git's inspection commands rather than assuming every branch is a loose file or editing metadata yourself. A SHA-1 ref value has 40 hexadecimal digits; SHA-256 uses 64. File sizes and constant-time creation claims are not universal properties of a branch.

The immutable object store and the mutable reference store have different responsibilities. A ref update can check an **expected old ID** before installing a new one: if another writer moved the ref in between, that comparison can reject the stale proposal. [`git update-ref`](https://git-scm.com/docs/git-update-ref) supports this optional old-value check; without supplying it, do not claim that your particular old-value expectation was checked. The files backend uses locks and configurable retry behavior, not a universal “always fail immediately” rule. This is a conceptual state transition, not a promised sequence of filesystem writes.

Symbolic `HEAD` names a branch; detached `HEAD` names a commit directly, so a detached commit does not automatically advance a branch. Reflogs separately record local reference movement when enabled. An old object may be retained by another ref or a reflog, but `log --all` is not a request to traverse every reflog entry. Explicit reflog traversal and garbage-collection retention are different from ordinary branch-history inspection. See [Git references](https://git-scm.com/book/en/v2/Git-Internals-Git-References), [reflog](https://git-scm.com/docs/git-reflog), and [gc](https://git-scm.com/docs/git-gc).

### Inspect rather than infer

From a repository with at least two commits, run:

```bash
git status --short --branch
git branch --verbose --verbose
git log --graph --oneline --decorate --all
git show -s --format='commit: %H%nparents: %P%nsubject: %s' HEAD
git symbolic-ref -q HEAD || git rev-parse --short HEAD
```

Interpret the results:

- `git status --short --branch` describes the current branch and work-tree/index changes. It does not prove a remote has the same history.
- `git branch -vv` lists local branches and their current tips, and may show upstream tracking information. It is not a full graph.
- `git log --graph --oneline --decorate --all` displays reachable commit history from the selected refs in a compact graph. `--all` does not mean every object still physically present in the object database.
- `git show -s --format=... HEAD` prints the current commit ID, its parent IDs, and subject. A root commit has an empty parent field.
- `git symbolic-ref -q HEAD` commonly prints `refs/heads/main` when `HEAD` symbolically points to the current branch. In a detached-HEAD state, it exits unsuccessfully; the fallback prints the commit ID instead.

Do not copy expected hashes from a screenshot. IDs are content-derived and depend on each learner's actual commits and metadata.

**Four levels of evidence:** an object lookup proves an object is available locally, not that a branch contains it. A local ancestry check proves a relationship between the selected commits. An ancestry check against `origin/main` uses a local cached observation of the remote. An observation of the server ref establishes its value only at that observation, not that it cannot move before publication. State which level supports the claim; none alone proves the application passed tests.

Consider a stale-publication incident: the server advances to Alice's `A`, Bob's branch still names unrelated `B`, and a background fetch refreshes Bob's `origin/main` to `A`. Fetch supplied objects and updated the cached ref; it did not integrate `A` into `B`. A default `--force-with-lease` expectation may now be `A`. If the server still names `A`, the lease comparison may permit replacing it with `B`, even though that loses Alice's ancestry from the branch. This does **not** make a lease identical to plain force: a subsequent server change to `D` can still fail the expected-value check. An explicit expected ID pins the expectation but still does not prove that replacing the history preserves required work or is authorized. This is a paper diagnosis, not an instruction to force-push. See [push lease semantics](https://git-scm.com/docs/git-push).

## 3. A branch name is not the commit graph

Suppose `main` points to `M` and `feature/health-contract` points to `F`. The names are movable references. The commits they identify and the parent relationships between those commits form the history graph.

```text
A---M  main
 \
  F    feature/health-contract
```

If a student runs `git switch feature/health-contract`, Git updates `HEAD` to that branch and updates the work tree/index to match the checked-out commit, subject to safeguards around local changes. It does not copy `F` into a new `feature/health-contract/` directory.

If the student then creates commit `F2`, the feature branch ref advances:

```text
A---M  main
 \
  F---F2  feature/health-contract
```

`main` does not move just because a commit was made on the feature branch. This separation of commit objects from mutable references is central to understanding branch operations.

Useful inspection commands:

```bash
git branch --list
git show-ref --heads
git rev-parse main
git rev-parse feature/health-contract
git merge-base main feature/health-contract
git log --graph --oneline --decorate --all
```

`git merge-base` asks Git for a best common ancestor for the histories. In uncomplicated two-branch exercises, this is the base commit from which the two branches diverged. More complex histories can have multiple best merge bases; do not assume every repository history has the simplest possible shape. See the [official `git merge-base` documentation](https://git-scm.com/docs/git-merge-base).

## 4. Integration path one: fast-forward

Consider a different graph. Before looking at the result, predict whether any parent edge needs to change when `main` at `B` integrates `feature` at `D`.

```text
A---B  main
     \
      C---D  feature
```

If `main` is currently at `B` and the branch being integrated points to `D`, then `B` is an ancestor of `D`. Git can advance the `main` reference from `B` to `D` without creating a new commit. This is called a **fast-forward**.

```text
A---B---C---D  main, feature (after fast-forward)
```

The commit objects `C` and `D` already existed. The integration operation moves a name; it does not rewrite those commits. The fast-forward is valid because the destination branch's old tip is an ancestor of the new tip. The Git push documentation uses the same ancestor-based meaning of fast-forward updates to explain its safety rule: [git-push — note about fast-forwards](https://git-scm.com/docs/git-push#_note_about_fast_forwards).

A fast-forward says nothing about the quality of the change. Tests, reviews, runtime checks, and release controls remain separate responsibilities. A graph can be structurally safe to advance while the code itself is wrong.

## 5. Integration path two: three-way merge

Return to divergent tips. Predict the destination ref, number of new commits and ordered parents before revealing the result of merging feature into checked-out `main`.

```text
A---M  main
 \
  F    feature
```

The two tips do not descend from one another. Git identifies the common ancestor and combines changes from the two sides. If it can form the result, a merge commit commonly records the resulting tree and both parent commits:

```text
A---M---X  main
 \     /
  F---/    feature
```

A merge commit's multiple parents preserve the fact that two lines of history came together. Git does not merely “paste one branch on top of the other”; the resulting merge commit names both parents. For a conceptual introduction and conflict explanation, see [Pro Git: Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) and the [`git merge` manual](https://git-scm.com/docs/git-merge).

In a classroom repository, the sequence is typically:

```bash
git switch main
git merge feature/health-contract
git log --graph --oneline --decorate --all
```

The first command establishes which branch should receive the integration. The second integrates the named branch into the checked-out branch. The third reveals the resulting graph. Always verify the destination before merging; merging does not automatically mean “merge current branch into the one I had in mind.”

Git may complete the merge without a conflict, pause for human conflict resolution, or stop for another condition such as unresolved local changes. A clean merge is a statement about Git being able to combine file changes under its merge rules, not proof of semantic correctness. For example, two changes to separate files may merge cleanly even if the combined application behavior violates an API contract.

## 6. Integration path three: rebase

Rebase solves the same broad integration need through a different history transformation. Instead of recording a merge commit joining the two existing tips, Git identifies commits on the current branch that are not on the new base and replays their changes onto that base.

Predict first: after switching to feature and rebasing it onto `main`, will `main` move? Will the feature commit keep its ID? Before:

```text
A---M  main
 \
  F    feature
```

After rebasing the feature work onto `main`:

```text
A---M---F'  feature
    main

Old object: F -> A (not rewritten into F')
```

`F'` is not the original commit `F`. Replaying the change creates a new commit whose parent is `M`; because the parent is part of commit identity, the new commit ID differs. If more than one local commit is replayed, Git can create a new version of each one. The patch-level intent may be equivalent, but history identity and ancestry are different. See [Pro Git: Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing) and the [`git rebase` manual](https://git-scm.com/docs/git-rebase).

After the rebase, switching to `main` and merging the feature branch may permit a fast-forward:

```bash
git switch feature/health-contract
git rebase main
# inspect the new graph before proceeding
git log --graph --oneline --decorate --all
git switch main
git merge --ff-only feature/health-contract
```

This sequence is a demonstration, not a universal team workflow. A rebase is not “a better merge” in all cases. It is a choice about how to represent the integration in history.

### Worked trace: names, HEAD and parent edges

These are independent illustrative runs from the stated starting graph, not consecutive operations in one repository. `feature` below abbreviates `refs/heads/feature/health-contract`; `main` abbreviates `refs/heads/main`. Arrows in the parent column point from child to parent.

| State/action | `HEAD` | Branch refs after action | Parent edges / object change |
|---|---|---|---|
| Divergent start | `HEAD → main → M` | `main=M`, `feature=F` | `M → A`, `F → A`; older ancestry omitted |
| Switch to feature; commit `F2` | `HEAD → feature → F2` | `main=M`, `feature=F2` | New `F2 → F`; `F → A` and `M → A` unchanged |
| Independent merge run: start again at `M/F`, merge feature into main | `HEAD → main → X` | `main=X`, `feature=F` | New `X → M` (first parent), `X → F` (second); old edges unchanged |
| Independent rebase run: start again at `M/F`, switch feature, rebase main | `HEAD → feature → F'` after completion | `main=M`, `feature=F'` | New `F' → M`; old `F → A` still exists while retained |
| Then switch main; fast-forward feature | `HEAD → main → F'` | `main=F'`, `feature=F'` | No new object; all parent edges unchanged |
| Independent fast-forward run: start at `B/D`, merge feature into main | `HEAD → main → D` | `main=D`, `feature=D` | Existing `D → C → B → A`; no new object |

During rebase, Git may use a detached `HEAD` while replaying; the table records the completed state, not every internal transition. In the small simulator no extra ref retains `F`; in LAB01 the separate `origin/feature/health-contract` still names it. “Not on this branch” is not “deleted from the object database.”

**The object-to-reference boundary:** conceptually, `git write-tree` records the index as a tree; `git commit-tree` can create a commit naming that tree and explicitly supplied parent(s); a guarded `git update-ref <ref> <new> <old>` can then publish the new local name if the old value still matches. Creating the commit object alone does not move a branch. A failed ref update need not mean the new object was never written. Updating a ref is not itself a checkout of working files. These plumbing responsibilities explain ordinary porcelain commands; they are not extra lab actions or a captured command run. The [write-tree](https://git-scm.com/docs/git-write-tree), [commit-tree](https://git-scm.com/docs/git-commit-tree), and [update-ref](https://git-scm.com/docs/git-update-ref) manuals define each boundary.

### What rebase preserves—and what it does not

Rebase attempts to preserve the changes represented by the commits being replayed, not the original commit identities or original ancestry. Conflicts can occur while replaying changes. A rebase can also expose assumptions that no longer hold when a change is applied to newer code.

The one-commit example deliberately changes the parent and retains a nonempty change. Rebase is not a promise of one new commit per old commit: it can do nothing when already up to date, skip patch-equivalent changes already upstream, or drop changes that become empty, depending on options. Ordinary rebase also does not preserve merge topology; `--rebase-merges` is a separate workflow. Inspect the selected commits and resulting graph rather than inferring them from a success message.

Do not equate a linear-looking graph with superior software. A linear graph can make a sequence easier to scan, while a merge commit can preserve the topology of parallel work. The best choice depends on how the team values review, traceability, merge context, and publication of history.

## 7. Reading the graph is an operational skill

Use graph inspection to answer a concrete question before choosing the next command:

```bash
git status --short --branch
git log --graph --oneline --decorate --all
git merge-base main feature/health-contract
git diff main...feature/health-contract
git diff main feature/health-contract
```

These two `git diff` expressions answer different questions:

- `git diff main...feature/health-contract` compares the merge base of `main` and `feature/health-contract` to the feature tip. This is useful for examining what the feature introduces relative to common ancestry.
- `git diff main feature/health-contract` compares the two named endpoint trees. It shows how their current snapshots differ, which is not identical to “what this feature added since it branched.”

For the original `M/F` story, the three-dot comparison is tree `A` versus tree `F`: the added health-contract document. The endpoint comparison is tree `M` versus tree `F`: it also shows the README release section as absent on feature. That absence is not evidence that the feature author deleted it; `M` added it on the other line after the shared base.

Always state the comparison question aloud before selecting the command. A correct command used to answer the wrong question can mislead an incident investigation or review.

Do not transfer `diff` notation mechanically to a history query. `git log A..B` selects commits reachable from `B` but not `A`; `git log A...B` selects the symmetric difference, excluding history reachable from both. In contrast, the three-dot **diff** above compares two trees using a merge base. See [Git revision selection](https://git-scm.com/docs/gitrevisions). Ancestry and patch equivalence also differ: a cherry-picked change can have a different commit ID, and a later revert can negate behavior while the original commit remains an ancestor. Options such as `--cherry-pick` can filter equivalent patches in appropriate log comparisons; they do not prove semantic equivalence under a new surrounding program. Diagnose the question first: missing object, missing ancestry, equivalent change, or incorrect behavior.

A useful graph checklist is:

1. What commit does the current branch name point to?
2. What commit does the intended target branch point to?
3. Is one tip an ancestor of the other?
4. What is their merge base?
5. Do I need to preserve the fact that parallel development happened, or intentionally rewrite my private branch's ancestry?
6. Is this history only local, or have other people already based work on the commits that would change?

The last question is a people-and-system boundary. Once a commit has been published and others may depend on it, rewriting it changes more than your local repository; it can force collaborators to repair their own history.

## 8. Worked decision: merge or rebase?

**Situation A: an integration branch joins reviewed feature work.** A merge commit may be helpful because it records where parallel work was integrated. If branch topology matters to the team, preserving it can make future investigation clearer.

**Situation B: one engineer has several local commits on a private feature branch and the base branch advanced.** Rebasing that unshared work onto the new base may make the eventual review easier to read. It changes commit identities; confirm that no other person or shared automation depends on the old commits.

**Situation C: a shared release branch contains commits others may have fetched.** Do not casually rebase or force-push the shared branch. Prefer the repository's governed integration path—often a pull request and merge, or a new corrective commit. The team's branch protection and review rules matter as much as the local command.

There is no source-backed universal claim that merge or rebase is always best. The official Git book teaches both because they make different trade-offs. The engineering task is to predict the graph change, understand who relies on the history, and choose deliberately.

**Improved approach for our two engineers:** record the refs and merge base, predict the operation, establish who relies on the old commits, integrate using the agreed policy, then compare the resulting tree and parent edges. The health-contract document and README can coexist while disagreeing about the API's actual readiness behavior. A conflict-free graph and equal trees are not application tests.

**Transfer — changed graph and ownership:** a release branch now points to `R`, with parent `M`, while a teammate has created `T` with parent `F`. Your feature is no longer private. Predict why moving release from `R` to `F` is not a fast-forward and why rebasing your feature does not update the teammate's `T → F` edge. Propose a topology-preserving, reviewed integration into release and state which behavior still needs checking. Do this as a paper exercise, not a rewrite of shared history.

**Production pain patterns — extension reading within the existing allocation.** A successful local integration does not make a shared branch stop moving. Several writers can prepare against the same target: accepting one update may invalidate another proposal. Repeated fetch/integrate/test/push loops can waste work, but there is no universal number of retries or fixed throughput law. A governed integration queue can serialize or batch candidates and rerun required checks against the candidate that will land; queue concurrency and policy determine the result. See [GitHub merge queues](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue). This is a later collaboration control, not a feature exercised by the local labs.

Tie test evidence to the exact candidate and its inputs. Tests of `F` alone do not automatically cover a new merge or replay on `M`. Equal Git trees establish equal tracked snapshot identity in the same object format, not equal toolchains, dependencies, secrets, external services or runtime behavior. Background fetch can refresh tracking evidence while leaving local intent unintegrated, as the lease incident showed.

Long-lived divergence and many abandoned branches increase the states people must inspect and the opportunities for incompatible assumptions. Shorter-lived work and explicit ownership can reduce that coordination burden, but “fewer branches” is not an application benchmark or a universal workflow prescription. A shallow, partial or incompletely synchronized clone is not automatically a complete recovery copy. Fetch negotiation and retention policy affect what objects a mirror actually has; pruning eligibility is not a promise that an object disappears immediately. Preserve needed objects and refs deliberately, verify recovery, and distinguish a managed backup from a cache or an expiring local reflog. These controls address the pain of stale evidence and lost context, not merely an untidy graph.

## 9. Deliberate simplifications ledger

| Teaching simplification | What is simplified | What remains true | Where to deepen the model |
|---|---|---|---|
| Draw commits as letters and branch names as labels | Actual object IDs, timestamps, author/committer metadata, and tree objects are omitted | Parent links and refs still describe the key graph relationships | Week 2 GitCore and the Git object/ref manuals |
| Show one common ancestor | Real histories can have criss-cross merges and multiple best merge bases | Git computes merge bases; the simple lab intentionally avoids complex merge ancestry | `git merge-base` documentation and advanced merge material |
| Treat rebase as replaying commits | Git can perform interactive, preserving-merges-related, autosquash, and other workflows; exact implementation behavior depends on options/version | Rebase can create new commits with different ancestry/identity | `git rebase` manual |
| Use text files to simulate application changes | Text conflicts do not capture all program semantics | A clean merge does not prove application correctness | Later testing, build, and production-failure modules |
| Use a single feature branch and main | Enterprise workflows can use release, maintenance, and integration branches | Each branch is a ref to a commit | Week 4 collaboration and branching strategy |

## 10. Exit checks

Answer without opening the command reference. Then verify your answer by inspecting a disposable repository.

1. When a new commit is created on a checked-out feature branch, which reference moves, and why does `main` normally stay where it is?
2. Given two branch tips, what graph fact makes a fast-forward possible?
3. Why can a merge preserve existing commit IDs while a rebase creates new IDs for replayed commits?
4. A rebase completed and the code builds. What does that prove, and what does it not prove?
5. What additional question should you ask before rewriting a feature branch: “Can Git do this?” or “Who may already rely on these commit IDs?” Explain.

## 11. Sources

- Scott Chacon and Ben Straub, *Pro Git*, [3.1 Branches in a Nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell), [3.2 Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging), [3.6 Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing), and [10.3 Git References](https://git-scm.com/book/en/v2/Git-Internals-Git-References).
- Official Git manual: [`git merge`](https://git-scm.com/docs/git-merge), [`git rebase`](https://git-scm.com/docs/git-rebase), [`git merge-base`](https://git-scm.com/docs/git-merge-base), and [`git push`](https://git-scm.com/docs/git-push).

**Bridge to GRA-L02:** A graph explains what histories exist. The next lesson asks what to do when the histories cannot be integrated automatically or a remote refuses to accept your push—and how to recover without losing collaborators' work.
