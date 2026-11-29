# Git safety

- **Load when:** committing, staging, rewriting or force-pushing a branch,
  pulling, changing remotes, or a git operation stops on a conflict.
- **Parameters:** `$COMMIT_WORD`
- **Depends on:** [core/safe-operations](../core/safe-operations.md)

Merges, their cross-side check and their messages are in
[maintain/merges](../maintain/merges.md).

## Always-on rules
- [GATE] Before a commit or amend: the user decides what enters history
  ([checklist](#before-a-commit-or-amend)).
- [GATE] Before a branch-structural operation: it rewrites or mixes
  branches that other people and trees build on
  ([checklist](#before-a-branch-structural-operation)).
- [GATE] Before resolving a conflict: a resolution decides how two lines of
  work combine, so the user sees the conflict and asks for it first, even
  in auto mode ([checklist](#before-resolving-a-conflict)).
- Add files to the index by name or pattern after reading `git status`,
  never with `git add -A` or `git add .`.
- Never `git stash`, and never pull or merge into a tree with uncommitted
  changes. Stop and ask instead, because a stash keeps work outside any
  branch and an aborted merge can take uncommitted changes with it.

## [GATE] Checklist
### Before a commit or amend
- [ ] One of these authorizes it, and nothing else does: $COMMIT_WORD in
      the user's instruction for the task; an apply the user instructed, of
      which the commit is a step
      ([maintain/apply-patches](../maintain/apply-patches.md#applying)); a
      sync of a working branch after an apply that the user asked for; or a
      merge the user asked for, whose message the user confirmed or, for a
      merge into for-next, is git's default
      ([maintain/merges](../maintain/merges.md)).
- [ ] For a rework: an instruction that includes $COMMIT_WORD and asks for
      a rework of an unpublished branch covers the commits, amends and
      rebases of that rework.
- [ ] The commit doesn't apply patches to a publication tree. That needs an
      explicit apply instruction
      ([maintain/apply-patches](../maintain/apply-patches.md#always-on-rules)),
      never $COMMIT_WORD.

### Before a branch-structural operation
- [ ] The user instructed this specific operation
      ([the list](#branch-structural-operations)). A workflow step that
      seems to need it doesn't count, and neither does an instruction for
      the work around it ([what instructions mean](#what-instructions-mean)).
- [ ] For a rewrite, the branch was checked on the remote
      ([before rewriting a branch](#before-rewriting-a-branch)).

### Before resolving a conflict
- [ ] The conflicted files and a short summary of each conflicting region
      were presented, and the user asked for a resolution. Until then, no
      `git add` of a conflicted file, no edits to the markers and no
      commit. Aborting when the user asks is fine.
- [ ] A conflict in a merge also passes the checks of
      [maintain/merges](../maintain/merges.md), which never resolves one in
      a merge into for-next.
- [ ] The one exception is a conflict while rebasing the agent's own
      patches during a rework the user asked for: every added and removed
      line of every conflicting hunk is accounted for, and each hunk that
      touches prose the user wrote was shown to the user first
      ([rebasing the agent's own patches](#rebasing-the-agents-own-patches)).

## Procedure
### Before rewriting a branch
1. Before a rebase, reset or amend that a push will follow, run
   `git ls-remote <remote> <branch>` to see whether the branch is published.
2. If it is published, the rewrite is a branch-structural operation. Stop
   and present the alternatives: a merge, a cherry-pick or a new branch.
3. Before rebasing a patchset, keep the old branch under another name, so
   that the rebased patchset can be compared against it.

### When an apply hits a missing dependency
Stop when a patch to be applied depends on a commit the target branch
lacks, and present the gap and the options: a back-merge, a different
target branch, or deferring the patch. Never back-merge without an
instruction for it.

### When a conflict appears
1. A conflict from rebasing the agent's own patches during a rework the
   user asked for goes to
   [rebasing the agent's own patches](#rebasing-the-agents-own-patches).
2. Any other conflict, from `git merge`, `git cherry-pick`, `git am` or a
   rebase of anyone else's work, stops the work, even in auto mode. A
   merge conflict then follows [maintain/merges](../maintain/merges.md).
3. Present the conflicted files, each conflicting region, and where each
   conflict came from: the target commits that touch the conflicted code.
   Then wait. If the user asks, abort with the command's `--abort`.

### Resolving a conflict
These steps resolve a conflict from a cherry-pick, an am or a rebase. A
merge resolution starts from the cross-side check of
[maintain/merges](../maintain/merges.md) and follows the same rules.
1. Find the target commits since the patch's base that touch the
   conflicted code or the logic the incoming commits change, per function
   with `git log -L '/^<function>(/,/^}/:<file>'`, and read their diffs in
   full.
2. State what each commit intended, and for each pair, what of the other it
   breaks, invalidates or depends on.
3. For every incoming commit, state the behavior it changes and find what
   the target did to that logic since the base. Apply the incoming edit
   where the target moved the code: git leaves the moved copy without a
   marker and without the edit.
4. Resolve minimally. Take one side's code verbatim where possible and
   change only what reconciles the two. No restructuring, no renames and no
   cleanups, even provably equivalent ones. Note those as follow-up
   commits.
5. Verify behavior, not lines: a line count or a byte match with an
   earlier resolution proves nothing. A target that consolidated
   duplicated logic into one place takes the incoming change once. A
   target that split multiplexed handling into several paths takes it on
   every path that carries the case. Show that the result has each
   incoming behavior on every path, including where git applied a hunk
   without a marker.
6. Present the resolution commit by commit.

### Rebasing the agent's own patches
During a rework the user asked for, such as editing, reordering or
splitting an earlier commit, the agent resolves the conflicts of its later
commits in place.
1. Treat each conflicting hunk as a checklist. Account for every added and
   removed line: applied, dropped for a stated reason, or superseded. A
   hunk often spans several unrelated changes that happened to be
   adjacent, and applying only the part that comes to mind drops the rest.
2. Show the user each hunk that touches prose the user wrote before
   resolving it.

## Reference
### Branch-structural operations
- a back-merge between integration branches, such as a fixes branch into a
  devel branch
- `git push --force` or `--force-with-lease` to a published branch
- `git reset --hard` on a branch that was pushed
- a merge into a shared branch, other than the standard for-next merge of an
  apply the user instructed
- a rebase, amend or filter-branch of anything on a remote

Amending a commit that was not pushed yet, such as a tag fix-up during an
apply, is not a rewrite of published history, even on a branch that is
published, because nobody has fetched that commit.

### What instructions mean
- "Pull X into Y" means a merge or a fast-forward, never a rebase of X for
  a tidier graph.
- "Apply" never authorizes the branch work around the apply, such as a
  back-merge for a missing dependency.
- "Revert" leaves the mechanism to confirm: a force push or a revert
  commit.

### Forcing and overwriting
- `--force` on a push, reset or checkout, and overwriting a tag or a branch,
  need the user's explicit confirmation every time
  ([core/safe-operations](../core/safe-operations.md#before-a-destructive-or-forced-operation)).
- Published tags are permanent: never move or delete one, because others
  have already fetched it.

### Remotes, pulls and local state
- Never set upstream tracking (`-u`), add a remote (`git remote add`) or
  create a remote-tracking branch without permission.
- A branch that tracks mainline, such as master, only fast-forwards. Report
  a pull into it that would not fast-forward.
- Pulling into any other branch needs permission.
- Work is committed before switching branches, under the commit gate above,
  instead of being stashed.
- Rebase a branch only in the worktree that has it checked out, as
  `git rebase <upstream>` with no branch argument. Git refuses a rebase
  that names a branch another worktree holds ("already used by worktree")
  and leaves the current branch checked out, so the next amend lands on the
  wrong branch: check `git branch --show-current` after a refused rebase.
  `git reflog show <branch>` holds the earlier tip of a branch that took a
  stray amend, and a reset to it is a destructive operation
  ([core/safe-operations](../core/safe-operations.md#before-a-destructive-or-forced-operation)).

## Customization
- An overlay can narrow which tree and branch a commit lands on, and name a
  backup remote that commits get pushed to.
