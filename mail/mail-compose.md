# Composing mail

- **Load when:** building the files and the send command for any mail,
  whether the agent or the user sends it.
- **Parameters:** none
- **Depends on:** [mail/thread-roots](../mail/thread-roots.md)

Who sends the result is in
[core/publishing](../core/publishing.md#who-sends-mail).

## Always-on rules
- [GATE] Before mail files leave the agent: a mail with a wrong header,
  thread or recipient can't be recalled, whoever sends it
  ([checklist](#before-mail-files-leave-the-agent)).
- Never edit a mail file once it is sent or its send status is unknown,
  because the file is the record of what went out. A follow-up goes in a
  new file.

## [GATE] Checklist
### Before mail files leave the agent
- [ ] The first line of every mail for a sendmail tool is a header
      ([Mail files](#mail-files)).
- [ ] Every path in the command is absolute, and every file is named
      ([Mail files](#mail-files)).
- [ ] Format-patch output and its hand-written cover letter go through git
      send-email, in one threaded invocation, with the recipients on the
      command line, `--confirm=never`, no Bcc header in the files and no
      `--suppress-cc`, and its dry run listed the full recipient set on
      every message ([git send-email](#the-git-send-email-command)).
- [ ] The thread root follows [mail/thread-roots](../mail/thread-roots.md),
      and In-Reply-To and References are set from it.
- [ ] A reply keeps every recipient of the message it answers in To or Cc
      ([Recipients](#recipients)).

## Procedure
### Building a mail file
Compose the complete mail file directly. Don't write per-message
generators, audit scripts, body intermediates or manifests, because each is
new code nobody reviewed. When a check is missing, extend the shared check
tool, such as this repository's tools/mail-audit.

### The git send-email command
git send-email is for format-patch output only: a single patch or a
patchset, with its hand-written cover letter when the patchset has one
([submit/patchset-posting](../submit/patchset-posting.md#posting-a-patchset)).
A hand-written reply file never goes through it, and format-patch output
never goes through a sendmail tool.

1. Put every recipient on the command line with `--to` and `--cc`, because
   git send-email takes recipients per message and a cover letter's To and
   Cc don't reach the patches. Who the recipients are is in
   [submit/patchset-posting](../submit/patchset-posting.md#recipients).
2. Add `--confirm=never`. git send-email adds Cc addresses from tag lines
   and then asks for confirmation. A non-interactive run doesn't wait
   there: with `sendemail.confirm` unset, end of input counts as a yes and
   the mail goes out, and with it set to `auto`, the run dies. The dry run
   skips the prompt, so it shows neither.
3. A blind copy goes on the command line as `--bcc`. git send-email keeps a
   Bcc header in a patch file as a visible header and doesn't deliver to
   it, so the files carry none.
4. Never pass any form of `--suppress-cc`, because it can drop addresses the
   files name.
5. Send a patchset in one invocation, the cover letter and every patch,
   threaded, because only that keeps the thread and the recipients
   consistent. Never `--no-thread`, a loop over the patches, or the cover
   and the patches as separate commands.
6. Run the command with `--dry-run` and stdin from /dev/null, and check
   that every message lists the full recipient set:

   ```
   git send-email --dry-run --confirm=never --to=<address> --cc=<address> --cc=<list> \
       /path/to/mails/0000-cover-letter.patch /path/to/mails/0001-first.patch \
       /path/to/mails/0002-second.patch </dev/null 2>&1
   ```

   The send command is the same without `--dry-run`.

## Reference
### Mail files
- The first line of a mail for a sendmail tool is a header: it matches
  `^[A-Za-z][-A-Za-z0-9]*:[ \t]`. Format-patch output starts with an mbox
  separator line, `From <commit-id> Mon Sep 17 00:00:00 2001`. git
  send-email strips it, but msmtp sends it as is, and the message goes out
  with no Subject, To or Cc.
- Every path in a send command is absolute and every file is named, or
  listed in an explicit brace list. Never a glob, and never `cd <dir> &&`
  followed by bare file names, because a stale file in the current
  directory or one that matches the glob silently replaces the intended
  one.
- To, Cc and Bcc each appear once, with comma-separated addresses.
- A header line stays within 998 columns, the hard limit of RFC 5322. The
  78-column limit is only a recommendation, so a longer Subject or body
  line is fine.
- A non-ASCII display name is RFC 2047 encoded, never transliterated or
  dropped: `=?UTF-8?Q?Ren=C3=A9_Example?= <rene@example.org>`.
- A follow-up to a sent file goes in a new numbered file: when `reply2`
  is sent, write `reply3`.

### Recipients
- A reply never drops a recipient of the message it answers from To or
  Cc. Moving an address to Bcc drops it. Adding is fine.
- In mail sent by a sendmail tool, the sending address never goes in To or
  Cc, even when the original message listed it there. The rule doesn't
  cover git send-email, which copies the From and Signed-off-by addresses
  of a patch by default.
