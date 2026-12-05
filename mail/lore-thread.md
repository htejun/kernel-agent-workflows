# Reading mail threads

- **Load when:** reading the replies to a posting, or fetching a patchset
  or a thread from lore.
- **Parameters:** `$SENT_LOG`, `$SCRATCH`, `$KAW_DIR`
- **Depends on:** [core/evidence-discipline](../core/evidence-discipline.md),
  [mail/setup](../mail/setup.md)

## Procedure
1. Get the Message-ID: from $SENT_LOG for the user's own postings, and from
   the mail or its lore URL otherwise. Copy it, never reconstruct it.
2. When [mailbox/inbox](../mailbox/inbox.md) is enabled and the thread is
   in the local mailbox, read it there instead. Otherwise fetch the patches
   and the whole thread:

   ```
   b4 am -o $SCRATCH/<topic> <msgid> && b4 mbox -o $SCRATCH/<topic> <msgid>
   ```

   `b4 mbox` saves the thread as an mbox, the same content as
   `https://lore.kernel.org/all/<msgid>/t.mbox.gz`.
3. Read every message of the thread mbox in full before reporting on the
   thread, skipping only duplicate copies of a message. Never cut the list
   down with `head` or a sender pattern, because a bot's review counts like
   a person's. The `b4 am` output is not the thread: it keeps the patches
   and the trailers it recognized, and it can miss reviews, objections,
   NAKs, tags, newer versions and maintainer feedback.
4. Report a message or a reply as missing only after reading the relevant
   threads end to end, because a search that finds nothing says something
   about the search, not about the mail
   ([core/evidence-discipline](../core/evidence-discipline.md#what-counts-as-evidence)).

## Reference
- Message URLs: `https://lore.kernel.org/all/<msgid>/`. Prefer `/all/` over
  a list's own path such as `/lkml/`, because `/all/` finds the message
  whichever lists it went to. The short form
  `https://lore.kernel.org/r/<msgid>` redirects to the message.
- The thread view is `https://lore.kernel.org/all/<msgid>/T/#u`.
- `b4 am -c` checks whether newer revisions of the series exist.
- When a web fetch of a lore page returns a JavaScript challenge page
  instead of the content, fetch it with a headless browser that runs the
  challenge: `$KAW_DIR/tools/headless-fetch <url>`
  ([mail/setup](../mail/setup.md#procedure)).
- To find a thread without its Message-ID, such as an earlier fix for the
  same bug, search lore: `lei q` when lei is set up
  ([mail/setup](../mail/setup.md#reference)), otherwise the search page
  `https://lore.kernel.org/all/?q=<query>`, which takes the same fetch when
  it comes back as the challenge. Fetch it with `-m html`, because the text
  output drops the links that hold the Message-IDs.
