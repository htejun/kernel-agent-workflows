# Patchset posting

- **Load when:** preparing or posting a patch or patchset, or collecting
  review tags from an earlier posting.
- **Parameters:** `$SUBJECT_STYLE`, `$TREES`, `$SENT_LOG`, `$SCRATCH`,
  `$WORKTREE_ROOT`, `$SEND_TOKEN`
- **Depends on:** [core/git-safety](../core/git-safety.md),
  [core/publishing](../core/publishing.md),
  [patches/patch-descriptions](../patches/patch-descriptions.md),
  [patches/comments-kerneldoc](../patches/comments-kerneldoc.md),
  [patches/cover-letters](../patches/cover-letters.md),
  [patches/commit-tags](../patches/commit-tags.md),
  [patches/line-widths](../patches/line-widths.md),
  [review/checkpatch](../review/checkpatch.md),
  [review/patchset-review](../review/patchset-review.md),
  [review/kernel-build](../review/kernel-build.md),
  [mail/lore-thread](../mail/lore-thread.md),
  [mail/mail-compose](../mail/mail-compose.md),
  [mail/thread-roots](../mail/thread-roots.md)

## Always-on rules
- [GATE] Before posting a patch or patchset: the checks ran and the
  recipients, the subjects and any prerequisite are right, because a posted
  patch can't be recalled ([checklist](#before-posting-a-patch-or-patchset)).

## [GATE] Checklist
### Before posting a patch or patchset
- [ ] checkpatch ran on every patch
      ([review/checkpatch](../review/checkpatch.md#procedure)).
- [ ] The patchset review ran on the commits being posted
      ([review/patchset-review](../review/patchset-review.md#running-a-milestone-review)),
      unless the user said "skip review".
- [ ] Every description passed the checklist in
      [patches/patch-descriptions](../patches/patch-descriptions.md#checking-a-draft),
      and every comment the patchset adds passed the one in
      [patches/comments-kerneldoc](../patches/comments-kerneldoc.md#checking-comments-in-a-patch).
- [ ] The width audit of
      [patches/line-widths](../patches/line-widths.md#auditing-a-patchset)
      ran over every patch, exported into a new, empty directory, and
      printed nothing or only findings it waives.
- [ ] The recipients come from MAINTAINERS and $TREES
      ([recipients](#recipients)).
- [ ] The subjects follow $SUBJECT_STYLE ([prefixes](#subject-prefixes)),
      and one generated Subject was read.
- [ ] If the patches need others that aren't in the target branch yet, the
      prerequisite went out first, sent by the agent under its own
      $SEND_TOKEN or by the user, who confirmed it, and the cover links it
      as `https://lore.kernel.org/r/<msgid>`
      ([dependent patchsets](#dependent-patchsets)).
- [ ] The mail files pass the gate in
      [mail/mail-compose](../mail/mail-compose.md#before-mail-files-leave-the-agent).
      When the agent sends, the send also passes the gates in
      [core/publishing](../core/publishing.md#before-publishing) and
      [mailbox/mail-send](../mailbox/mail-send.md#before-sending-mail).

## Procedure
### Posting a patchset
1. Find the base with `git log --oneline --graph`. The cover names the
   target branch. The commits may sit on prerequisites above it
   ([dependent patchsets](#dependent-patchsets)).
2. Build every stage
   ([review/kernel-build](../review/kernel-build.md#procedure)).
3. Generate the patches into a new, empty directory under $SCRATCH,
   `$SCRATCH/<topic>/post<N>/mails` for version N, so that no file from an
   earlier run gets sent and no mail file lands in the tree:

   ```
   git format-patch -v N --cover-letter -o <dir> <base>..HEAD  # standard, v2 on
   git format-patch -n -o <dir> <base>..HEAD                   # cover, never -v
   ```

4. Run the checks of the [gate](#before-posting-a-patch-or-patchset):
   checkpatch and the width audit on the patches, the review on the
   commits.
5. Write the cover letter
   ([patches/cover-letters](../patches/cover-letters.md#procedure)), with the
   [subject prefix](#subject-prefixes) and the [recipients](#recipients).
   With `standard`, fill in the generated cover. With `cover`, write it as
   its own mail file in the same directory.
6. If the cover names a branch in a public tree, push the branch before the
   mail goes out, so that the link works when the mail arrives. The push is
   publishing
   ([core/publishing](../core/publishing.md#what-counts-as-publishing)): it
   gets its own readiness summary and $SEND_TOKEN first, and the mail's
   summary comes after it. A second-factor prompt is handled as
   [core/publishing](../core/publishing.md#second-factor-tokens) describes.
7. Build one git send-email command for the cover and every patch
   ([mail/mail-compose](../mail/mail-compose.md#the-git-send-email-command)),
   and send it as [core/publishing](../core/publishing.md#who-sends-mail)
   describes.
8. When [mailbox/mail-send](../mailbox/mail-send.md#recording-a-posting) is
   enabled, record the posting in $SENT_LOG.

### Posting a new version
1. Look up the previous version in $SENT_LOG: its Message-ID, base, branch
   and patch count. Without $SENT_LOG or an entry there, find the posting
   on lore by its subject. Fetch its whole thread
   ([mail/lore-thread](../mail/lore-thread.md#procedure)) to confirm what
   was sent. The patch count may differ from the local branch.
2. Collect the review tags and the feedback
   ([collecting review tags](#collecting-review-tags)).
3. If the previous version depended on other patches, check whether they
   have merged ([dependent patchsets](#dependent-patchsets)).
4. Create the version's branch from the previous version's branch, in a
   new worktree under $WORKTREE_ROOT, so that the build and the posting
   stay out of the publication tree, and rebase it onto the base branch,
   named by its branch name, if the base moved:

   ```
   git -C <tree> worktree add -b <branch>-v2 $WORKTREE_ROOT/<topic>-post <branch>
   git rebase <base>                  # in the worktree
   ```

   A conflict in that rebase is handled as
   [core/git-safety](../core/git-safety.md#rebasing-the-agents-own-patches)
   describes. Never reset or reuse the previous version's branch, because
   the previous cover links it.
5. Make the changes, build, and run the tests the subsystem uses.
6. Compare each patch with its previous version
   ([comparing versions](#comparing-versions)). Only real changes go into
   the [vN notes](#vn-notes), one on every patch that changed, and into the
   cover's changelog.
7. Continue with step 3 of [posting a patchset](#posting-a-patchset). The
   cover reuses the previous version's body, with the changelog and the
   links to earlier versions on top
   ([patches/cover-letters](../patches/cover-letters.md#procedure)). A full
   new version starts a new thread
   ([mail/thread-roots](../mail/thread-roots.md#procedure)). Its $SENT_LOG
   record goes under the patchset's existing entry.

### Collecting review tags
1. Read the previous version's whole thread for tags and feedback
   ([mail/lore-thread](../mail/lore-thread.md#procedure)). To read the
   replies one by one, split the thread mbox into a directory, which must
   exist first:

   ```
   mkdir -p "$SCRATCH/<topic>/v2-mails" && git mailsplit -o"$SCRATCH/<topic>/v2-mails" <thread.mbox>
   ```

2. Add the tags to the new version's branch with `b4 trailers -u -F
   <msgid>`, where `<msgid>` is the previous version's cover. It rewrites
   the commits, so it waits for the commit gate in
   [core/git-safety](../core/git-safety.md#before-a-commit-or-amend).
   Outside a b4 prep branch, it updates only the single-parent commits at
   the tip whose committer address is git's `user.email`, above the newest
   commit by anyone else that `--since` reaches, `1.month` by default. A
   base older than that stops it with "could not find any commits": pass a
   longer `--since`, or `--since-commit <first commit>`. A commit made under
   another address ends the range without a message, and it and the commits
   below it get no tags.
3. Check the result against the replies: every Reviewed-by, Acked-by and
   Tested-by sits on the right patch, and none is missing. A reply's
   subject number, "Re: [PATCH 04/13]" for patch 4, counts in the previous
   version. Find that patch in the new branch by its subject, because
   patches added, dropped or moved since then change the numbers.
4. Order the tags and combine them with any Cc tag of the same person as
   [patches/commit-tags](../patches/commit-tags.md#reference) gives.

### Posting one patch
A single patch goes out without a cover letter, through the same gate.
1. Check the commit's author, subject, Signed-off-by and tags
   ([patches/commit-tags](../patches/commit-tags.md)). If the tree has
   uncommitted changes in the files the patch touches, ask the user what to
   do, because they may be edits meant for the patch.
2. Generate it with `git format-patch -1 -o <dir> <commit>`. With
   `$SUBJECT_STYLE` `standard`, add `-v N` for a new version
   ([versions](#versions)). With `cover`, add
   `--subject-prefix='PATCH tree/branch'`, with the version after PATCH for
   a new version.
3. Run the gate's checks, thread the patch as
   [mail/thread-roots](../mail/thread-roots.md#procedure) gives, and
   continue with steps 7 and 8 of [posting a patchset](#posting-a-patchset).

### Re-posting one patch of a patchset
An updated patch of a posted patchset, such as one with review fixes or a
bug fix, goes out as a reply to the patch it replaces.
1. Fetch the patchset's thread
   ([mail/lore-thread](../mail/lore-thread.md#procedure)) and take the
   patch's Message-ID from the mbox with a mail parser, such as Python's
   email module.
2. Collect the recipients: every To and Cc of the original patch and of
   the replies in its thread, plus anyone the change credits. Drop nobody.
3. Add a [vN note](#vn-notes) for the change.
4. Generate the patch with the original subject, changing only `PATCH` to
   `PATCH vN`. The `NN/MM` and the rest of the subject stay character for
   character, and no tree tag is added. Thread it as
   [mail/thread-roots](../mail/thread-roots.md#procedure) gives for a
   patch re-posted from a patchset:

   ```
   git format-patch -1 --subject-prefix='PATCH v2 04/13' --in-reply-to='<msgid>' -o <dir> <commit>
   ```

5. Run the gate's checks and continue with steps 7 and 8 of
   [posting a patchset](#posting-a-patchset).

### A patch a tree already applied
Post it as [one patch](#posting-one-patch), with `Applied to tree/branch.`
added to the generated file on its own line right after the `---` line,
before the diffstat. Text there shows in the mail and stays out of the
commit.

### Dependent patchsets
Keep pending and unposted patches on topic branches, never on a tree's
devel or fixes branch, because those branches change only when reviewed
patches are applied. A patchset that needs another one not yet in the
target branch is a topic branch on top of the prerequisite's.
1. Post the prerequisite first, wait until it has gone out, and take its
   [Message-ID](#message-ids).
2. The dependent cover links the prerequisite by its lore URL, never by
   title alone, so that reviewers can find it.
3. Generate the dependent patches with the target branch as `--base` and
   the prerequisite's tip as the start of the range. git format-patch then
   adds a `prerequisite-patch-id:` line for each prerequisite commit below
   the `base-commit:` line, so that tools can tell which patches must go in
   first:

   ```
   git format-patch <subject options> --base=<target base> -o <dir> <prerequisite tip>..HEAD
   ```

4. Before posting a new version, check whether each prerequisite has
   merged into the base branch:

   ```
   git log --oneline -F --grep='<prerequisite subject>' <base>
   ```

   If all of them have, base the new version on the base branch alone and
   drop the prerequisite links.

## Reference
### Subject prefixes
- With `$SUBJECT_STYLE` `cover`, the version and the target `tree/branch`
  go on the cover subject only: `[PATCHSET v2 tree/branch] subsys: Title`,
  and `[PATCHSET tree/branch]` for the first version. The patches come from
  `git format-patch -n` and keep `[PATCH i/M]`. A single patch is
  `[PATCH tree/branch]`.
- With `standard`, `git format-patch -v N --cover-letter` marks the cover
  `[PATCH vN 0/M]` and each patch `[PATCH vN i/M]`. A tree that wants its
  name in the subject gets it through `--subject-prefix`:
  `--subject-prefix='PATCH net-next' -v 2` gives `[PATCH net-next v2 i/M]`.
- `--subject-prefix`, `--rfc` and `-v` are git format-patch options. git
  send-email ignores `--subject-prefix` without an error, and the patches
  go out without the marker. When a prefix is wrong, regenerate the
  patches.
- A patchset marker, such as RFC or a custom tag, goes on the cover subject
  only, edited by hand, and the patches keep `[PATCH i/M]`. When the user
  wants every patch marked as a request for comments, `--rfc` gives `[RFC
  PATCH i/M]`. Never use `--subject-prefix=MARKER` for a marker, because it
  gives `[MARKER i/M]` and drops PATCH.
- A resend of an unchanged patch or patchset puts RESEND after PATCH:
  `[PATCH RESEND]` and `[PATCH v2 RESEND]`, or with `cover`, `[PATCH RESEND
  tree/branch]` and `[PATCHSET RESEND tree/branch]`. Never `[RESEND
  PATCH]`. A changed repost is a new version.

### Versions
A version number marks a repost of a patch that has not been applied. Once
a patch is applied, a follow-up change is a new patch with a Fixes tag
pointing at the applied commit, and it carries no version.

### vN notes
- A patch that changed since its previous posting gets a note at the end of
  its description, above the whole tag block, with a blank line on each
  side:

  ```
  <description>

  v2: Drop the static from foo_scratch and declare it in foo.h (Name).

  Signed-off-by: ...
  Reviewed-by: ...
  ---
  ```

- The note is one line naming the mechanical change. It gives no
  rationale. Several changes take `v2:` on its own line and one
  `- <change> (Name).` line each.
- Notes are numbered per patch, never by the patchset's version: they run
  contiguous from `v2:` and ascending, one paragraph each, so a patch first
  changed for the v3 posting gets `v2:`. Only the cover lists versions
  descending.
- A patch with no changes gets no note, only its new tags. A patch new in
  this version gets no note either. The cover's changelog records it.
- Credit a suggestion or a report by name in parentheses, `(Name)`, never
  with markers such as `(R)` or `(P)`. When a reviewer's report drove one
  change in a new version, not the whole patch, that credit replaces
  Reported-by, which credits reporting the original problem. Add a trailing
  `Cc:` tag for the reviewer and copy them on the mail, so that they see
  the result. A build fix from the kernel test robot is credited as
  [patches/commit-tags](../patches/commit-tags.md#attribution-tags)
  describes.
- Some maintainers want version notes below the `---` line, where they show
  in the mail and stay out of the commit. Check the target tree's
  convention before placing a note, and ask when unsure.

### Comparing versions
`git range-diff` pairs each patch of the new version with its previous
version and shows the difference between the two:

```
git range-diff <old-base>..<prev> <base>..<new>
```

A heavily changed patch can show up as an unpaired `<` and `>`, and a
higher `--creation-factor` pairs it again. A change in context lines alone
comes from a moved base and is not a change to the patch.

### Recipients
- The MAINTAINERS entries for the files a patchset touches name its
  maintainers, reviewers and lists, read directly or collected by
  `scripts/get_maintainer.pl`. Take addresses from MAINTAINERS, because
  people change them.
- Add the lists and people that $TREES names for the tree.
- A new version goes to the previous version's actual recipients, taken
  from its sent copy, or from its headers on lore when there is no sent
  copy, plus everyone who reviewed it and everyone a vN note credits.

### Message-IDs
The Message-ID of a posting comes from the send itself, which is the git
send-email output, or from the local sent copy, and from the user for a
mail the user sent. Lore is a source only once the message shows there,
because it can lag the send. Never reconstruct one.

## Customization
- A user who posts from a working tree of their own, not a publication
  tree, can create the version's branch there instead of in a worktree.
- For trees that want the base commit recorded, so that reviewers and CI
  know what the patches apply to, an overlay adds `--base=<base>` to git
  format-patch.
- An overlay usually names the cover's leading word for `cover`, the trees
  that want vN notes below `---`, and how topic branches are named.
