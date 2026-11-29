# Merges

- **Load when:** making or committing a merge between branches, or writing
  a merge commit message.
- **Parameters:** `$IDENTITY`, `$WIDTHS`
- **Depends on:** [core/git-safety](../core/git-safety.md),
  [patches/line-widths](../patches/line-widths.md),
  [maintain/branch-model](../maintain/branch-model.md)

Merges end to end: the cross-side check, resolving a merge's conflicts,
for-next and merge messages. Conflicts from a cherry-pick, an am or a
rebase are in [core/git-safety](../core/git-safety.md).

## Always-on rules
- [GATE] Before a merge where both sides have new commits: every commit on
  each side is cross-checked against the other side, conflicted or clean,
  because git merges code that the other side's changes made wrong without
  a marker
  ([checklist](#before-a-merge-where-both-sides-have-new-commits)).
- Never resolve a conflict on for-next. Abort, resolve in the devel branch
  and merge that into for-next, because for-next is rebuilt freely and must
  stay a plain union of the real branches.

## [GATE] Checklist
### Before a merge where both sides have new commits
- [ ] The cross-side check
      ([procedure](#cross-checking-both-sides-of-a-merge)) ran before the
      merge was made or any resolution proposed. A fast-forward, or a merge
      that only pulls commits a checked merge already brought together,
      such as a devel branch whose fixes merge was checked going into
      for-next, needs no check.
- [ ] Scope: per side, every commit since `git merge-base --all` that
      touches the affected code: the files either side changed, the
      headers and includes they share, and the files whose behavior the
      incoming code relies on. The target's merge commits count, because
      their resolutions carry intent. Each commit's message and diff were
      read in full. A subsystem module or an overlay can name the
      subsystem's scope.
- [ ] Inventory per commit: its intent, and every fact that can bear on
      the other side's code. Convention changes: renames, a reference split
      in two, new accessors or wrappers, changed locking or ordering rules,
      a flag or field whose meaning changed. Moved or new code: a function
      moved, logic consolidated or split, a new chunk copied from or added
      beside existing code. Changed contracts: preconditions, locking
      state, return values, arguments, caller expectations. New uses of
      shared state: fields, flags, helpers, call sites. Removals.
- [ ] Cross-check of every pair in both directions: each commit's added
      code, and the code it relies on, against every item of the other
      side's inventory. New code takes the other side's conventions. An
      update to a chunk the other side copied, moved or added a sibling of
      is carried to it. Code that relies on a changed contract, or calls a
      removed or redefined helper, is adapted.
- [ ] An adaptation the check finds is a conflict, in a clean merge too:
      the work stops and the user sees it before any resolution
      ([making a merge](#making-a-merge)). An incoming fix that git merged
      without a marker can still use a reference the target split in two,
      with nothing of it in the conflicted regions.
- [ ] The resolution keeps every commit's intent on every path and changes
      only what reconciles the two sides
      ([resolving](#resolving-a-merge-conflict)).
- [ ] No item rests on a clean auto-merge, a line count, or a byte match
      with an earlier adaptation of the same patches, which carries that
      adaptation's misses along.
- [ ] Every adaptation, marked by git or not, is a Conflicts bullet in the
      merge message ([message shapes](#message-shapes)). For a merge that
      keeps git's default message, the result was reported to the user
      instead.

## Procedure
### Making a merge
1. If the target has no commits the source lacks (`git log TARGET ^SOURCE`
   prints nothing), fast-forward the target to the source. Never force a
   merge commit there with `--no-ff`.
2. Run the cross-side check and present its result
   ([cross-checking](#cross-checking-both-sides-of-a-merge)).
3. An adaptation the check found, or a conflict git reports, stops the
   work, even in auto mode. Into for-next, follow
   [a conflict on for-next](#a-conflict-on-for-next). Elsewhere, present
   the conflicted files, each conflicting region and the check's result,
   then wait: no `git add` of a conflicted file, no edit and no commit
   until the user asks for a resolution
   ([core/git-safety](../core/git-safety.md)). If the user asks, run
   `git merge --abort`.
4. Merge with `git merge --no-commit` and resolve
   ([resolving](#resolving-a-merge-conflict)).
5. Draft the message ([merge messages](#merge-messages)), present it with
   the resolution and wait for the user's confirmation. The authorization
   for the merge doesn't approve its message.
6. Commit with `git commit -F <file>`.

A for-next merge with git's default message skips steps 4 to 6: plain
`git merge <branch>`, with no message confirmation.

### Cross-checking both sides of a merge
Mechanical aids find candidates. The full read of each commit decides.
1. Find the merge base with `git merge-base --all` and list each side's
   commits in scope, merge commits included.
2. Read each commit's message and diff in full and write down its
   inventory.
3. For convention changes, tally recurring old and new token pairs in
   `git log --no-merges -p --word-diff=porcelain <base>..<side> -- <scope>`,
   then grep the other side's added lines (`git diff <base>..<other> --
   <scope>`) for the old forms.
4. For a chunk one side changed, trace it per function with
   `git log -L '/^<function>(/,/^}/:<file>'`. The
   `git log -L :<function>:<file>` form can match the wrong definition and
   report nothing.
5. A large side can be split by commit range across read-only sub-agents,
   each inventorying its share and cross-checking it against the other
   side. Verify every hit before using it.
6. Present the result before any resolution: each adaptation with the
   commits on both sides, their intents and the proposed change, or that
   the check found none.

### Resolving a merge conflict
1. Start from the check's inventories, never from the 3-way diff alone:
   state what each commit intended and, for each pair, what of the other
   it breaks, invalidates or depends on.
2. For every incoming commit, find what the target did to the logic it
   changes since the merge base, and apply the incoming edit where the
   target moved the code. Git merges a moved copy without a marker and
   without the edit, and can show the old file as a one-sided conflict:
   taking the target's side there leaves the moved copy on the old code.
3. Resolve minimally. Take one side's code verbatim where possible and
   change only what reconciles the two: no restructuring, renames or
   cleanups, even provably equivalent ones. Note those as follow-up commits
   for after the merge.
4. Verify behavior, not lines: the merged code has each incoming behavior
   on every path, including where git merged without a marker. A target
   that consolidated duplicated logic into one place takes the incoming
   change once. A target that split multiplexed handling into several
   paths takes it on every path that carries the case.
5. Present the resolution commit by commit, with the merge message.

### A conflict on for-next
1. The cross-side check comes before a branch's merge into for-next too,
   because a fixes branch meets the devel branch's commits first there.
   When it finds an adaptation, don't make the merge. When the merge
   conflicts, run `git merge --abort` at once, without waiting to be asked.
2. Present the merge that resolves the conflict in the devel branch
   instead. When a fixes branch conflicts with the devel branch, that is
   the fixes branch merged into the devel branch
   ([maintain/branch-model](../maintain/branch-model.md#branch-lifecycle)),
   a branch-structural operation that needs the user's instruction
   ([core/git-safety](../core/git-safety.md#branch-structural-operations)).
3. On the user's go, make that merge ([making a merge](#making-a-merge)).
4. Merge the devel branch into for-next, which is then clean and already
   checked.

## Reference
### Merge messages
- Before writing one, read the user's recent merge commits in the tree for
  its current conventions: `git log --all --merges --author=<name>`, and
  `git log --merges -i --grep=conflict` for the conflict notes.
- The subject is `Merge branch 'SOURCE' into TARGET`, with the subsystem
  prefix where the tree's recent merges carry it:
  `subsys: Merge branch 'SOURCE' into TARGET`.
- The body states the merge's purpose and names only the commits that
  matter to it: the dependencies it pulls and the commits that conflicted,
  never every incoming commit. Resolving conflicts is part of the purpose
  and is stated with it, never buried further down.
- A back-merge into a devel branch always carries a Signed-off-by with
  $IDENTITY. A routine one with no conflicts may have an empty body.
- A for-next merge takes git's default message, with no body and no
  Signed-off-by.
- Fill prose and bullets to the patch description width in `$WIDTHS`
  ([patches/line-widths](../patches/line-widths.md#filling-prose)). Indented
  commit reference lines don't wrap. A quoted subject in prose may wrap.
- Use `[1]` and `[2]` references only when the text must refer back to the
  sides.

### Message shapes
```
subsys: Merge branch 'SOURCE' into TARGET

Pull to receive:

 <sha12> ("subject")
 <sha12> ("subject")

for <upcoming work> and to resolve the conflicts with <target-side work> on
TARGET.

Conflicts:

- <function or file>: <sha12> ("subject") <does X>, while <sha12>
  ("subject") on TARGET <did Y>. <The resolution in one sentence.>

Signed-off-by: $IDENTITY
```

- A single dependency goes inline:
  `Pull to receive <sha12> ("subject") as a dependency for <what needs it>.`
- A merge that pulls no dependency has only the Conflicts list as its body.
- The Conflicts list has one bullet per adaptation the cross-side check
  found, in commit order. Each opens with the function or file, names the
  commits on both sides and what each intended, and states how the
  resolution keeps both: "Kept both, the wait after the clear, so that
  ..." or "Dropped the old file's side and applied the rename at the new
  home." When no single commit stands for the target side, describe it in
  prose, such as "the code reorganization and API updates on TARGET".
- Continuation lines of a bullet are indented two spaces: fill the bullet
  as a paragraph with a two-space prefix, then turn the first line's indent
  into `- `.
