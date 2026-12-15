# Reading the inbox

- **Load when:** reading the user's own mailbox.
- **Parameters:** `$RETIRE_APPLIED`
- **Depends on:** [core/evidence-discipline](../core/evidence-discipline.md),
  [mail/lore-thread](../mail/lore-thread.md),
  [mailbox/mail-send](../mailbox/mail-send.md)

The user's mailbox is a local setup, such as a synced maildir with a search
index. The overlay says how to search it and read a message.

## Procedure
### Reading mail
1. Read the mailbox afresh for every question about it, never from what an
   earlier listing in the session showed, because new mail arrives and old
   mail moves.
2. For a thread already in the local mailbox, read the local copy instead
   of fetching it from lore, every message in full, humans and bots alike,
   as [mail/lore-thread](../mail/lore-thread.md#procedure) requires.
3. Refer to a message by a stable identifier, its Message-ID or the
   mailbox's own stable reference, never by its position in a listing,
   because the listing changes.
4. To apply a patch from the inbox, take the raw message, the RFC 5322
   text as stored, not a mail reader's display of it. Remove anything a
   tool added in front of the headers and strip carriage returns before
   `git am`
   ([maintain/apply-patches](../maintain/apply-patches.md#mail-files)).

### Retiring an applied thread
`$RETIRE_APPLIED` names the folders that an applied thread leaves once its
acknowledgment is out, so that they hold only mail that still needs the
user. Which folders those are depends on how the user files mail. Unset,
nothing is retired and the user files the thread.
1. Wait until the acknowledgment counts as sent
   ([mailbox/mail-send](../mailbox/mail-send.md#before-reporting-a-mail-as-sent)).
   A thread whose acknowledgment failed or is unconfirmed stays where it
   is.
2. Then retire the thread without being asked: the parameter is the
   standing instruction.
3. In each folder of `$RETIRE_APPLIED`, find the messages of the thread:
   the posting, its replies, and an earlier version of the same patches
   that still sits there. Match them by Message-ID, In-Reply-To and
   References, never by subject, because a subject also matches unrelated
   threads and misses a reply that changed it.
4. Remove those messages from those folders only, in the way the overlay
   gives, which keeps the archive copy. When the mailbox has no archive
   that keeps a message removed from a folder, stop and tell the user,
   because the removal would then delete the mail.
5. Check that the folders no longer list the thread and that the archive
   still finds one of its messages by Message-ID.

## Reference
- The local copy can be incomplete: it can miss lists the user isn't
  subscribed to, copies of the user's own mail filed elsewhere, and mail
  older than what the server keeps. Before reporting a message as missing,
  check the thread on lore too
  ([mail/lore-thread](../mail/lore-thread.md#procedure)).
- A server-side subject search can split words differently from the
  subject text, so cross-check a search that finds nothing with a search
  by Message-ID or a listing of recent mail.

## Customization
- The overlay names the mailbox tools, the folders where the user's own
  sent mail lands, and their quirks.
- The overlay says how a message is removed from a folder of
  `$RETIRE_APPLIED` while the archive keeps it.
