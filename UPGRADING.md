# Upgrading

Changes that need action in a user's profile or overlays, newest first. Each
entry has a short heading naming the change, such as "New module
review/checkpatch", and says what to do. To see the entries added since your
last update, follow [Updating](INTEGRATION.md#updating).

## New parameter $RETIRE_APPLIED

mailbox/inbox can remove the mail of an applied patch or patchset from
folders of the user's mailbox once its acknowledgment is confirmed sent.
Set `$RETIRE_APPLIED` in the profile to those folders to use it, and say
in the inbox overlay how a message leaves a folder while the archive keeps
it. Unset, nothing changes.

## Selftest patches never go to a fixes branch

Mainline takes no selftests in a fixes pull request. maintain/apply-patches
now sends every selftest patch to the devel branch, and the selftests that
come with a fix follow it there after the fixes branch is merged into the
devel branch. maintain/pull-request checks that a fixes pull request
changes no selftests. A `$TREES` entry's selftest branch policy is no
longer read: remove it from the profile.

## Streamlined modules and fewer always-on rules

Every module was shortened: each rule is stated once, general practice and
tool primers are gone, and CORE.md keeps only the gates on actions that
can't be undone or that reach other people, plus the rules that apply to
work no module is loaded for. The other checklists are still in their
modules, under "Checklist". Section headings moved, so check every overlay
item that names a module section and rebase the overlays as
[Updating](INTEGRATION.md#updating) describes.

- The single-patch and dependent-patchsets modules of submit/ are now
  sections of submit/patchset-posting. Move their overlays' items into the
  patchset-posting overlay and drop the two names from `$MODULES` and
  `$ALIASES`.
- The sent-log module of mailbox/ is now a section of mailbox/mail-send.
  Move its overlay's items into the mail-send overlay, drop the name from
  `$MODULES`, and point an alias for it at mailbox/mail-send.
- maintain/merges owns merges end to end, including the cross-side check
  that core/git-safety held. Move overlay items about that check from the
  git-safety overlay to the merges overlay.
- Long reference material moved to files under ref/, which modules link
  to: the trace ring and bpftrace templates of debug/event-tracing, and
  the tla-mctj manual of review/formal-model-check. Overlay items about
  them stay with the module's overlay.

## New parameter $MACHINE_LOCK

test/remote-testing can arbitrate shared test machines with a per-machine
lock. Set `$MACHINE_LOCK` in the profile to your lock command to use it,
and move a lock protocol kept in the remote-testing overlay onto the
module's. Unset, nothing changes.

## Originally-by replaces Original-patch-by

patches/commit-tags now credits the author of a diff a patch derives from
with `Originally-by:`, and makes the user the author of a patch written up
from a diff posted without a sign-off. Nothing to do unless an overlay
names the old tag.

## New parameter $MODEL_CHECKER, tla-mctj by default

review/formal-model-check now runs model checks on tla-mctj by default and
on TLC for what tla-mctj can't do. Install tla-mctj as
[Installation](review/formal-model-check.md#installation) describes, or set
`$MODEL_CHECKER` to `tlc` in the profile to keep TLC throughout.

## Initial version

Nothing to do. Follow INTEGRATION.md to set up.
