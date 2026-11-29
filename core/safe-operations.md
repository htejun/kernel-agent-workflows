# Safe operations

- **Load when:** deleting, overwriting or forcing anything, running
  commands as root, working across repositories, writing working files, or
  touching a publication tree.
- **Parameters:** `$SCRATCH`, `$WORKTREE_ROOT`, `$PUBLICATION_TREES`,
  `$ROOT_OK_HOSTS`
- **Depends on:** [core/stop-and-ask](../core/stop-and-ask.md)

## Always-on rules
- [GATE] Before a destructive or forced operation: it discards state that
  can't be recovered
  ([checklist](#before-a-destructive-or-forced-operation)).
- Never re-run a state-changing command to inspect its result, because it
  acts again: a send sends again and a push pushes again. Inspect the
  resulting state instead.
- Never build, test or experiment in $PUBLICATION_TREES, because the user
  publishes from them and may be working in them live
  ([details](#publication-trees)).
- Ask before every command that runs as root, showing the exact command,
  even when the request implies it, except on $ROOT_OK_HOSTS.
- Keep working files under $SCRATCH, never in /tmp or a per-session
  directory, because a remount or the end of a session loses them.
- Edit a code or patch file with explicit replacements in that one file,
  never with sed, awk or perl run in place
  ([checklist](#before-editing-a-code-or-patch-file)).
- A shell command that targets a repository starts in that repository and
  touches no second one
  ([checklist](#before-a-shell-command-that-targets-a-repository)).
- Never edit a generated file by hand. Change its inputs or its generator,
  regenerate it, and check the generated diff for unrelated changes.
- Work the user and the agent do together happens in place. A task the
  user sends the agent off to do gets its own git worktree under
  $WORKTREE_ROOT.

## [GATE] Checklist
### Before a destructive or forced operation
- [ ] The normal operation was tried, and why it failed is understood.
- [ ] The target was resolved and inspected: its contents, and whether a
      setting redirects it to a location other repositories or users share.
      An installer once replaced the hooks of every repository, because a
      global setting pointed the hooks directory at a shared one.
- [ ] Anything that can't be regenerated is backed up under $SCRATCH.
- [ ] The user approved the operation, unless the task the user gave
      already names it
      ([core/stop-and-ask](../core/stop-and-ask.md#genuine-blockers)).

## Checklist
### Before editing a code or patch file
- [ ] The edit is an explicit replacement made with the editor tool, one
      file at a time. A rename across several files is one explicit edit
      per file.
- [ ] A replace-all covers only a pattern verified unambiguous in that one
      file.

### Before a shell command that targets a repository
- [ ] The command starts by changing to that repository's directory, or
      passes the directory with `git -C`.
- [ ] It chains no command for a second repository.
- [ ] If it changes directory, it runs alone, never in parallel with other
      calls, because parallel calls can share one shell and the last change
      of directory wins.
- [ ] After "pathspec did not match", "does not exist in index" or a reset
      working directory, the work stopped and the current directory was
      checked, because a command may have run in the wrong place.

## Reference
### Working files
- Create the topic's directory under $SCRATCH at the start of a task, and
  check each path before writing to it.

### Reporting where the work is
Every report on work done in a tree or a worktree names its full path: the
tree the user can read, and each review, build or posting worktree made
for the task. That holds for every status update and the final report, not
only when the tree is created, because the user opens the tree to check
the work.

### Publication trees
Publication trees are for reading code, looking up branches and commit IDs,
and preparing and sending patches and pull requests. No builds, config
changes, instrumentation, VM runs or test checkouts happen there. The builds
that are part of publishing do run there: the build of a patch just applied
to the tree, and the test merge and build of a pull request.

### Commands to treat with care
- Scripts don't run sudo themselves unless the user asks for it, so that
  elevation stays visible at the command the user approves.
- Commands that discard work without a prompt include `git reset --hard`,
  `git checkout -f`, `git clean -f`, and the force options of patch-stack
  tools.

## Customization
- An overlay can record worktree naming conventions and what the user has
  authorized on each test machine.
