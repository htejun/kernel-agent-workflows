# Upgrading

Changes that need action in a user's profile or overlays, newest first. Each
entry has a short heading naming the change, such as "New module
review/checkpatch", and says what to do. To see the entries added since your
last update, follow [Updating](INTEGRATION.md#updating).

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
