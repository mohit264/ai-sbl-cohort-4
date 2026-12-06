# GRA-L02 — Conflicts, Rejected Pushes, and Safe Recovery

**Track:** II — DevOps and Cloud Production Engineering  
**Week:** 3 of 18  
**Prerequisites:** GRA-L01 and Week 2 GitCore.  
**Primary question:** When Git stops an integration, what evidence tells us what happened, what choices are safe, and how can we prove that both sides' work survived?  
**Exit evidence:** A learner can investigate a conflict, resolve it semantically, recover from a non-fast-forward push rejection using the correct history, and use the reflog as a recovery aid without treating it as a backup.
**Planned teaching time:** 75 minutes. All letter-labelled histories, status records and predicted observations below are illustrative, not claims of executed tests.

## 1. The production-style failure

A developer finishes a feature locally and attempts to push it. Git refuses the update. Another developer's commit is already on the remote branch. A common but dangerous instinct is to make the error disappear by force-pushing.

Continue the same engineers' release work from GRA-L01. For this new episode call the shared baseline `X`, Alice's published API evidence commit `A`, and Bob's private frontend evidence commit `B`. Both `A` and `B` have parent `X`. The remote's `refs/heads/main` names `A`; Bob's local `refs/heads/main` names `B`, `HEAD → refs/heads/main`, and his stale `refs/remotes/origin/main` still names `X`.

**Predict first:** does retrying the same push make `A` an ancestor of `B`? Does fetching change Bob's file? What evidence would distinguish stale tracking information from integrated history?

<details>
<summary>Why repeating the command is not a repair</summary>

Retrying unchanged `B` still proposes moving the remote from `A` to `B`. Following `B → X` never reaches `A`. Fetch updates Bob's remote-tracking ref to `A`, not his local `main` at `B`; it supplies evidence for the next decision, not a combined result.

</details>

### A familiar model: two shift reports and a handover bookmark

Two shift workers submit reports based on the same handover. The shared bookmark points to Alice's latest report; Bob's desk copy of that bookmark is stale. Picking one report discards the other's observations. A supervisor must retain both reports' evidence without claiming a joint inspection that never occurred.

| Familiar element | Git counterpart | Useful prediction |
|---|---|---|
| Shared handover bookmark | Remote branch ref | Publication changes a shared name, not everyone's files |
| Desk copy of the bookmark | `origin/main` remote-tracking ref | It may be stale until fetch or a successful push updates it |
| Reports and their predecessor references | Commits and parent IDs | A newer timestamp alone does not establish ancestry |
| Combining the observations | Semantic conflict resolution | Keep both reported facts; do not invent a combined test |
| Local bookmark movement notes | Reflog | Can locate a retained old commit, not recreate missing evidence |

**Model limit:** reports do not model Git's object storage, index stages or replay algorithm. Git can combine non-overlapping text without a supervisor but cannot certify its meaning. A reflog is local and expiring, not a shared audit archive or backup. Use the actual graph, operation state and file content to decide.

Pause before the next command. The push rejection is a safety signal, not proof that your local work is broken. Git's default branch-update rule permits fast-forward updates and rejects non-fast-forward updates because overwriting the remote tip can make the other line of work unreachable from that branch. The official [`git push` manual](https://git-scm.com/docs/git-push#_note_about_fast_forwards) explains this case and shows why integration must include both lines of work.

The operational objective is **not “get the push to succeed at any cost.”** It is “understand the local and remote histories, construct a history that preserves required work, validate it, and only then publish it.”

## 2. Conflict is a pause for a decision, not a diagnosis

Git can often combine text changes automatically. A conflict occurs when the merge/replay mechanism cannot determine a safe combined result under the configured merge rules. This is a mechanical statement, not a semantic diagnosis.

For example, two contributors change the same configuration line:

Base:

```ini
release_status=baseline
```

Contributor A:

```ini
release_status=api-smoke-tested
```

Contributor B:

```ini
release_status=frontend-smoke-tested
```

Neither line is necessarily nonsense. The problem is that replacing a single line with either value cannot represent both facts. The correct resolution needs to preserve two separate evidence items and introduce a status that does not overstate them. The answer must be derived from the meaning of the data, not from choosing whichever conflict side feels familiar.

A content conflict can appear as conflict markers such as:

```text
<<<<<<< HEAD
release_status=frontend-smoke-tested
=======
release_status=api-smoke-tested
>>>>>>> origin/main
```

The labels depend on the operation. During a rebase, “ours” and “theirs” can be counterintuitive because Git is replaying your local commit onto a new base; never accept a whole side blindly without checking the file and operation. Use `git status`, `git diff`, the base version, and the two stage versions to understand the conflict. See [Pro Git: Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) and [Advanced Merging](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging).

## 3. The conflict investigation sequence

Do not edit first. Inspect first.

```bash
git status
git diff --name-only --diff-filter=U
git diff --cc
```

- `git status` tells you whether a merge or rebase is in progress and lists paths Git considers unmerged.
- `git diff --name-only --diff-filter=U` lists paths with unresolved index entries in typical conflict states.
- `git diff --cc` shows combined conflict differences, where available.

For a conflicted file such as `ops/release-status.txt`, inspect the conflict markers in the work-tree file. You can also inspect the index's stages:

```bash
git show :1:ops/release-status.txt
git show :2:ops/release-status.txt
git show :3:ops/release-status.txt
```

For an ordinary content conflict, stage 1 usually represents the merge base, stage 2 the current side, and stage 3 the other side. Confirm the operation and file state before interpreting these labels, especially during rebase. A missing stage is possible in add/delete conflicts; do not assume all three commands always succeed.

Then answer four questions before editing:

1. What was the shared/base state?
2. What did the current branch intend to change?
3. What did the other line of history intend to change?
4. What final state preserves the required behavior and evidence?

A conflict resolution is a code/data change. Treat it like any other change: inspect the diff, run relevant tests, and verify the result. Removing `<<<<<<<`, `=======`, and `>>>>>>>` is necessary but not sufficient.

### Worked semantic resolution: before, base, sides, result

For the ordinary merge shown above, Bob is merging `origin/main` into local `main`. Stage 1 is the baseline; stage 2 is Bob's frontend value; stage 3 is Alice's API value. In LAB02's rebase, stage 2 is instead Alice's target state and stage 3 is Bob's replayed change. This is why the operation matters more than the words “ours” and “theirs.”

**Predict before opening the result:** does `release_status=all-tests-passed` follow from these two reports? What must remain explicitly unknown?

<details>
<summary>Compare the complete resolved file</summary>

```ini
release_status=integration-pending-verification
evidence=api-smoke-tested
evidence=frontend-smoke-tested
```

The two `evidence` entries are repeatable records in this illustrative plain-text exercise, not a promise that an arbitrary INI parser accepts duplicate keys. If a real consumer expects unique keys or a fixed enum, agree and test a compatible schema instead of silently changing its contract. Here each evidence value preserves a contributor's report; neither proves the combined application was tested. LAB02 deliberately uses the even more explicit `*-smoke-check-recorded` wording for synthetic evidence.

</details>

Derive the mechanism: a commit needs one resulting tree; the unresolved index records alternative versions, not a final decision. Editing supplies the intended work-tree content. Staging replaces the unmerged entries for that path with the chosen result. Continuing then records a merge commit or completes the replayed commit. None of these steps executes an application test.

| Checkpoint in this illustrative merge | Expected observation to verify, not captured output | What it does not establish |
|---|---|---|
| Inspect stages 1 / 2 / 3 | Baseline / frontend report / API report | Which final schema is valid for a real consumer |
| Read resolved work-tree file | Exactly the three lines above; both evidence records retained | Integrated end-to-end testing |
| `git diff --check` and file diff | No marker/whitespace error; meaningful intended result | Runtime or release readiness |
| After `git add`, inspect status, cached diff and unmerged paths | Chosen file staged; no unresolved path remains; merge still in progress | That continuation already happened |
| After `git merge --continue`, inspect graph and committed file | New merge commit has ordered parents `B`, `A`; both reports in its tree | That every behavior is correct |

For the alternative private rebase, the completed tip is `B'` with parent `A`; original `B` is not an ancestor of `B'`. Verify preserved content as well as the new ancestry. Use the following continuation trace only in the matching in-progress operation.

**Changed condition — editing after staging.** `git add` records the chosen content in the index at that moment. If you then edit the file again, the working file and staged result can disagree: `git diff` shows unstaged changes, while `git diff --cached` shows the staged candidate relative to HEAD. Re-read both and stage the intended final content before continuing. Otherwise the file you inspected in the editor may not be the file recorded by the continued operation. Clearing unmerged entries establishes a chosen index result, not that later working edits were included.

## 4. Resolving or aborting an integration safely

For a merge in progress, after resolving the file and checking it:

```bash
git diff --check
git diff -- ops/release-status.txt
git status
git add ops/release-status.txt
git status
git diff --cached
git diff --name-only --diff-filter=U
git merge --continue
git show -s --format='commit=%H%nparents=%P' HEAD
git show HEAD:ops/release-status.txt
git status --short --branch
```

For a rebase in progress, the corresponding completion command is:

```bash
git rebase --continue
```

Git may launch an editor when creating the resulting commit. Do not bypass that interaction in a real repository just to silence it; inspect the message and confirm it accurately describes the change. In a controlled lab, the instructions may explicitly set `GIT_EDITOR=true` only where the commit message has already been deliberately supplied and the behavior is explained.

If the merge's direction or state is wrong and the student has not made new unrelated edits, `git merge --abort` can attempt to restore the pre-merge state. During a rebase, `git rebase --abort` returns to the state before the rebase. The manuals warn that merge abort may not reconstruct pre-merge uncommitted changes perfectly in every case; this is why starting with a clean work tree is safer. Read the relevant [`git merge`](https://git-scm.com/docs/git-merge) and [`git rebase`](https://git-scm.com/docs/git-rebase) documentation before aborting a non-trivial real operation.

**Do not run `git reset --hard` as a generic conflict-resolution command.** It can discard working-tree and index changes. First understand whether Git is merging or rebasing, determine the desired result, and choose the operation-specific continuation or abort command.

## 5. Why a push is rejected

A non-fast-forward rejection typically means the remote branch tip is not an ancestor of the commit you are trying to push. Two histories have diverged:

```text
          B  your local branch
         /
X-------
         \
          A  remote branch tip
```

If a push moved the remote from its current tip `A` directly to `B`, commit `A` would no longer be reachable from that remote branch in this graph. `X` is the shared ancestor, not the current remote tip. Git refuses this update by default to prevent this type of accidental history loss. The rule is documented in [`git push` — push rules and fast-forward notes](https://git-scm.com/docs/git-push#_note_about_fast_forwards).

Locate the refusal too: `[rejected]` normally means the sending Git did not attempt that ref update, often because it was not a fast-forward. `[remote rejected]` means the receiving end refused it, for example through a hook or policy. Neither wording alone proves the specific cause; keep the reason and inspect ancestry. The lab expects the ordinary non-fast-forward rejection, not a hosted authorization experiment.

Start by inspecting:

```bash
git status --short --branch
git branch -vv
git remote -v
git fetch origin
git log --graph --oneline --decorate --all
```

`git fetch` obtains remote objects and updates remote-tracking references; it does not by itself merge those changes into the currently checked-out local branch. After fetching, compare the local branch and `origin/main` graph. The next integration decision depends on branch policy and whether local commits have been published or shared.

For an unshared local feature branch, rebasing on the updated target may be appropriate:

```bash
git rebase origin/main
# If Git pauses, investigate and resolve the conflict. Do not skip inspection.
git status
git log --graph --oneline --decorate --all
```

For a workflow that preserves merge topology, a merge of `origin/main` can instead join both histories. On a shared protected `main` branch, the normal path is usually to push a feature branch and open a review/pull request, not to rewrite `main` or bypass its controls. Week 4 covers the hosted collaboration and branch-governance layer.

After integration, the publication condition is more than “rebase exited zero.” Inspect the final graph and diff; run the project's relevant tests; then push the intended branch. If push is still rejected, fetch and inspect again. Another update may have arrived while you were working.

```text
Before fetch: HEAD -> main -> B -> X
              origin/main -> X; remote main -> A -> X
After fetch:  HEAD -> main -> B -> X
              origin/main -> A; remote main -> A -> X
Merge route:  HEAD -> main -> C; parents(C) = [B, A]
Rebase route: HEAD -> main -> B'; parents(B') = [A]
After accepted push on either route:
              remote main and origin/main name the new local tip
```

These are alternative illustrative routes. `A` is an ancestor of both `C` and `B'`, so an unchanged remote at `A` can fast-forward to either. Merge preserves original `B` as ancestry; rebase preserves its intended change through a new identity, which must be checked in the resulting file. A protected branch or hook may still reject an ancestor-safe update.

## 6. Why force-push is not the default fix

`git push --force` tells Git to override the usual non-fast-forward safety condition for an eligible ref update. It can make commits that were reachable from the remote branch tip no longer reachable from that branch. Those commits may still exist in other clones or local reflogs, but you must not rely on every collaborator having such a copy.

`git push --force-with-lease` adds a check that the remote ref still matches the value Git expects, which can protect against some concurrent-update mistakes. It is not a universal safety net: the exact expectation and the team context matter, and rewriting shared history can still disrupt others. This course does not use force-push to resolve the lab's rejection. First integrate histories; use history replacement only under an explicit, communicated team procedure and with a recoverability plan.

This is an important difference between two questions:

- **Can I force the reference to move?** Git may allow it.
- **Should I make that reference move in this repository?** That depends on ownership, protection policy, published history, and collaborators' dependencies.

## 7. Recovering a moved reference with the reflog

A developer rebases, resets, amends, or switches branches and can no longer find the commit they expected. Before recreating work from memory, inspect the local reflog:

```bash
git reflog --date=local -n 15
```

A reflog records recent movements of local references, including where `HEAD` pointed as branches were switched. It can help find a commit that became unreachable from the current branch after a reset or rebase. See the [official `git reflog` manual](https://git-scm.com/docs/git-reflog).

A safe recovery pattern is:

1. Stop making additional history changes. Avoid garbage collection or cleanup commands while investigating.
2. Inspect `git status` and `git reflog`; identify the exact prior commit by message, action, and graph context.
3. Inspect the candidate before moving anything: `git show --stat <candidate>` and `git log --graph --oneline --decorate --all`.
4. Preserve it with a new rescue reference: `git branch rescue/recovered-work <candidate>`.
5. Compare it to the current state: `git diff HEAD rescue/recovered-work` or `git log --oneline HEAD..rescue/recovered-work`.
6. Decide how to restore or cherry-pick the work based on branch policy; verify tests and history afterward.

A reflog is **not a permanent backup**. Reflog entries expire according to configuration, and unreachable objects can eventually be pruned. Remote repositories and other clones have their own state; your local reflog cannot recover a commit that was never created or an uncommitted edit that has been overwritten and is not otherwise recoverable.

For a lab-only demonstration, we will intentionally move a disposable branch back one commit with a clean work tree, locate the old commit in the reflog, make a rescue branch, and restore it. Do not run the same destructive reset in a real repository simply to “see what happens.”

**Illustrative recovery trace:** a disposable `recovery-demo` previously named note commit `N` with parent `B'`; it now names `B'`. Inspect the reflog entry for `N` and its file, then create `rescue/recovered-work → N`. This adds a ref; it does not move `HEAD`, restore working files, or change the remote. Decide separately how to reintroduce the note. If `N` was pruned or never committed, this method cannot manufacture it.

## 8. Reset, revert, and abort solve different problems

| Operation | Changes | Common intent | Operational caution |
|---|---|---|---|
| `git merge --abort` | Attempts to abandon an in-progress merge | Return to the pre-merge state | Existing uncommitted changes complicate restoration |
| `git rebase --abort` | Abandons an in-progress rebase | Return to the pre-rebase state | Inspect the current operation before running it |
| `git reset [mode] <commit>` / `git reset -- <path>` | Commit form moves HEAD/current branch and may update index/work tree; path form updates only the index | Reposition local history or unstage changes | `--hard` can discard uncommitted changes and overwrite obstructing untracked paths; path form does not move HEAD |
| `git revert <commit>` | Creates a new commit that reverses the selected commit's changes | Correct a published change while preserving published ancestry | Revert itself may conflict and requires testing |
| `git reflog` | Reads local reference movement records | Locate a recent prior ref target | Not a backup or guarantee of indefinite retention |

A widely useful rule is: **when a problematic change is already shared, prefer a new corrective commit over silently rewriting shared history**, unless the repository's explicit policy says otherwise. A revert is often the right primitive for a published change, while reset is primarily a local history/index/work-tree operation. Neither rule removes the need to inspect state first.

**Choose the reset form by the state you mean to change.** In the commit form, `--soft` moves HEAD/current branch but leaves the index and working files alone; the default `--mixed` also resets the index while leaving working files; `--hard` also replaces working files and can overwrite obstructing untracked paths. Path-form reset changes only selected index entries, without moving HEAD or updating working files. None is a generic instruction to abandon a conflict or repair a published branch. A dirty state is evidence to preserve, not an inconvenience to erase. See [reset](https://git-scm.com/docs/git-reset).

Reverting a **merge commit** requires an additional choice: the `-m` mainline parent defines which parent-relative change is reversed. It does not mean “pick the changes I like,” and it does not remove the merge's ancestry. Future merges can therefore behave differently from a history in which that merge never happened. Inspect ordered parents, intended effect and future integration before proposing a merge revert; test the corrective result. This is an extension caution, not an additional beginner lab command. See [revert](https://git-scm.com/docs/git-revert).

**Production pain patterns — extension reading within the existing allocation.** Suppose a team constructs and tests candidate `C` on remote tip `A`, but another writer publishes `D` before `C` is pushed. If `D` is not an ancestor of `C`, the normal update is no longer a fast-forward. Fetch and inspect, construct the new candidate under policy, and rerun checks affected by its changed inputs. Passing tests on `C` does not certify a different candidate. A lease checks an expected ref value, not preservation of intent: even a matching expectation can authorize a replacement that drops required ancestry unless the operator's plan preserves it. Background fetch can refresh a default lease expectation without integrating code. See [push](https://git-scm.com/docs/git-push).

The resolved status file poses the same evidence problem at a data boundary. Keeping both synthetic observations is appropriate for this exercise's repeatable records, but a real consumer may reject duplicate keys or a new status value. Agree a compatible schema, validate it with the consumer, and distinguish component-level reports from integrated checks on the exact candidate. Neither a conflict-free merge nor `git diff --check` substitutes for those checks.

A lost connection after publication creates another uncertainty: lack of a success acknowledgement does not prove that the server left its ref unchanged. Observe the remote, compare the proposed commit and current ancestry, and account for intervening writers before retrying or claiming rollback. Updating multiple refs is not automatically all-or-nothing. `git push --atomic` requests an atomic ref update and fails if the server does not support it; even when supported, that atomicity covers the requested refs, not deployments, databases or external hooks' effects. These are source-control boundaries, not distributed application transactions.

Recovery also depends on where evidence lives. An ephemeral build clone may be deleted with its local reflog; a fresh clone does not inherit another clone's reflog history. A rescue ref helps only when the relevant object is still available. Keep required commits in an intentionally retained repository and test recovery rather than relying on eventual garbage-collection timing. Finally, a source revert creates a corrective snapshot; it does not redeploy an older artifact, reverse a database migration, undo external API calls or restore deleted production data. Deployment rollback, data recovery and Git history repair require separate plans and evidence. See [reflog](https://git-scm.com/docs/git-reflog) and [revert](https://git-scm.com/docs/git-revert).

## 9. The investigation loop for source-control incidents

Use the same loop introduced in GroundOps:

`Symptom → Locate → Observe → Form hypothesis → Test → Root cause → Fix → Verify → Prevent regression`

Example for a rejected push:

- **Symptom:** `git push` reports a rejected non-fast-forward update.
- **Locate:** identify the current branch, its upstream, and the remote.
- **Observe:** fetch, inspect status and graph, find the divergence.
- **Hypothesis:** the remote has a commit the local branch does not contain.
- **Test:** compare `HEAD`, `origin/main`, ancestry, and log output.
- **Root cause:** the local and remote refs point to divergent histories.
- **Fix:** integrate the remote change with the branch's approved merge/rebase workflow and resolve conflicts based on file meaning.
- **Verify:** inspect graph and diff, test affected application behavior, then push.
- **Prevent:** improve branch/review practices, make remote updates visible earlier, and avoid force-push as a reflex.

## 10. Exit checks

**Transfer — the ownership condition changes:** Bob's problematic result has now been published and a teammate's `D` descends from it. Another uncommitted edit exists in Bob's working tree. Explain why the disposable reset demonstration is not the repair plan. Preserve the edit, inspect the published graph, propose a reviewed revert or corrective commit, and test the resulting behavior. A rescue ref may preserve a retained old commit; it cannot abort a completed publication or prove an overwritten uncommitted edit recoverable.

1. A conflict has appeared. Which commands tell you whether a merge or rebase is in progress and which paths remain unresolved?
2. Why is “take ours everywhere” not a sound general resolution strategy?
3. What does a non-fast-forward rejection protect? How can you prove whether both local and remote commits will remain in the resulting history?
4. What can a reflog recover, and what can it not guarantee?
5. A bad commit is already on a shared production branch. Explain when `git revert` is safer than resetting the shared branch.

## 11. Sources

- Scott Chacon and Ben Straub, *Pro Git*, [Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging), [Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing), and [Advanced Merging](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging).
- Official Git manuals: [`git merge`](https://git-scm.com/docs/git-merge), [`git rebase`](https://git-scm.com/docs/git-rebase), [`git push`](https://git-scm.com/docs/git-push), [`git reflog`](https://git-scm.com/docs/git-reflog), [`git reset`](https://git-scm.com/docs/git-reset), and [`git revert`](https://git-scm.com/docs/git-revert).

**Bridge to Week 4:** We can now reason about local branch graphs, integration, and recovery. Week 4 adds the shared collaboration system: pull requests, review, branch protection, status checks, and governance that coordinates these decisions across people and automation.
