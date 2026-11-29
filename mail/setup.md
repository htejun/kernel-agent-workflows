# Mail reading and composing setup

- **Load when:** setting up b4, lei or git send-email, or a step needs one
  of them and it is missing.
- **Parameters:** `$IDENTITY`
- **Depends on:** none

A reference setup for the default mail modules: b4 and lei fetch from lore,
and git send-email builds and dry-runs patch mail. Sending from the user's
account ([mailbox/mail-send](../mailbox/mail-send.md), set up by
[mailbox/send-setup](../mailbox/send-setup.md)) and reading the user's own
mailbox ([mailbox/inbox](../mailbox/inbox.md)) are opt-in.

## Procedure
1. Install b4 and git send-email from the distribution's packages. Some
   distributions ship git send-email in a separate package. lei comes with
   public-inbox and is optional.
2. Set the identity git send-email puts in From:

   ```
   git config --global sendemail.from "$IDENTITY"
   ```

3. Check that `git send-email --dry-run` on a generated patch prints the
   message and its recipients. A dry run sends nothing.

## Reference
- [mail/lore-thread](../mail/lore-thread.md#procedure) shows how `b4 am`
  and `b4 mbox` are used and the lore URLs.
- lei keeps searches of lore in local mailboxes. `lei q` runs a query: `-I
  https://lore.kernel.org/all/` searches lore, `-o <dir>` writes the
  results, and `-t` adds every message of each matching thread. `lei up
  <dir>` updates a saved search. lei-q(1) describes the query syntax.
