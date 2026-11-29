# Branch model

- **Load when:** choosing the branch a change goes to, working out the
  release cycle, or checking maintained trees for unsent fixes.
- **Parameters:** `$TREES`, `$TREE_STATUS`, `$TREE_STATE`
- **Depends on:** [core/safe-operations](../core/safe-operations.md)

## Always-on rules
- Take the release cycle from $TREE_STATE and branch names from the tree's
  own clone in $TREES, never from memory or from a same-named branch in a
  scratch tree or worktree, because the rc changes every week and a stale
  copy of a branch hides work that already landed.

## Procedure
### Finding the active branch
1. Read $TREE_STATE. If it is missing, or its `last_checked_at` is more
   than 24 hours old, run $TREE_STATUS to refresh it. Report its
   [anomalies](#anomalies).
2. Take `kernel.devel_cycle` as X.Y and pick the branch by `kernel.rc`
   ([branch lifecycle](#branch-lifecycle)). `trees.<name>.fixes_branch`
   names the tree's active fixes branch. A tree on another preset uses the
   branches its $TREES entry names ([presets](#presets)).
3. Confirm the branch with `git -C <tree> log --oneline -3 <branch>`. If
   the state disagrees with the tree, the tree wins: refresh the state and
   find out why the two differ.
4. Before basing work on the branch, compare its tip with the base the
   working tree claims, and search the tree's own clone for a mechanism
   before implementing it again.

### Checking for pending fixes
1. Update each tree's master from mainline. With a local mainline clone,
   pull it, then run `git -C <tree> fetch <mainline clone> master:master`.
2. List the fixes mainline doesn't have yet: `git -C <tree> log --oneline
   master..for-X.Y-fixes`. Never count against a master that wasn't
   fetched first, because during a merge window a stale master still sits
   at the release, and the count then includes the devel branch mainline
   already merged. `unsent_count` in $TREE_STATE is the cross-check.
3. Repeat for every maintained tree in $TREES that has a fixes branch for
   the cycle. Each tree's commands run in their own shell call
   ([core/safe-operations](../core/safe-operations.md#before-a-shell-command-that-targets-a-repository)).

## Reference
### Branch lifecycle
The default preset names branches after the kernel version they are for.
With `kernel.devel_cycle` at X.Y:
- While `kernel.rc` is 1 or more, fixes go to for-X.Y-fixes and development
  goes to for-X.(Y+1), which collects it for the next merge window.
- When `kernel.rc` is 0, X.Y is released, for-X.Y-fixes closed with it and
  the X.(Y+1) merge window is open. Until the for-X.(Y+1) pull request is
  sent, a fix goes to for-X.(Y+1) itself. Sending it closes that branch and
  opens for-X.(Y+1)-fixes from its tip, which collects fixes until X.(Y+1)
  is released.
- A version's devel branch and its fixes branch are never open at the same
  time.
- for-next merges the open branches for linux-next. It is an integration
  branch that never enters mainline.

### Presets
A tree's $TREES entry names its preset, and anything else that differs per
tree. It can also name a local mainline clone to fetch master from.
- `for-X.Y`: the lifecycle above. Pull request tags start with the tree's
  tag prefix, and $TREE_STATUS assumes this preset.
- `patch-queue`: patches move through a chain of staging branches before a
  pull request, as in the mm tree: mm-new, then mm-unstable, then mm-stable
  (Documentation/mm/damon/maintainer-profile.rst), with parallel branches
  for the non-mm patches the maintainer carries (mm-nonmm-unstable in
  MAINTAINERS) and for hotfixes. Pull requests come from date-stamped tags
  of the stable branches, `<branch>-YYYY-MM-DD-HH-MM`, as mainline's merges
  of `mm-stable-*`, `mm-nonmm-stable-*` and `mm-hotfixes-stable-*` show.
  The entry names the branch new patches enter, the branch fixes enter and
  the branches pull requests come from. $TREE_STATUS doesn't cover this
  preset.

### The state file
$TREE_STATUS writes $TREE_STATE.
- `kernel.devel_cycle` is the mainline version X.Y in development or just
  released. `kernel.rc` is its rc number, or 0 once X.Y is released and the
  next merge window is open.
- `last_checked_at` changes only on a full refresh. A run with `--no-net`,
  which reuses the cached release data, leaves it alone, and so does a run
  where kernel.org, a fetch or a query failed, which exits 1.
- `trees.<name>` holds each tree's `fixes_branch`, `baseline_tag` (its
  last pull request tag), `unsent_count` (fixes branch commits since that
  tag that mainline doesn't have) and `stale_count` (those committed more
  than a week ago, by default).

The repository's tools/kernel-tree-status takes its trees from its `--tree`
options or its config file, never from $TREES. List the maintained trees
there once, or wrap the options into $TREE_STATUS; without either, the tool
stops with "no trees given". It runs `git fetch --tags` in each tree unless
given `--no-fetch`. Its `--help` has the rest.

### Anomalies
Whenever $TREE_STATE is read, for any task, report each anomaly it shows in
one line, once per session, before going on, because nothing else tells the
user about unsent fixes late in the cycle. Otherwise say nothing about the
state.
- `stale_count` above 0: the tree, the count and the fixes branch.
- `kernel.rc` at 6 or later with any `unsent_count` above 0: the rc, the
  tree and the count.
- `last_checked_at` more than 48 hours old: say so, then run $TREE_STATUS.
