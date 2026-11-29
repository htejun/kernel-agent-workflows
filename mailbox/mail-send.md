# Sending mail

- **Load when:** sending mail from the user's account, or recording or
  looking up a posting in `$SENT_LOG`.
- **Parameters:** `$SEND_TOKEN`, `$SENDMAIL`, `$MAIL_ACCOUNTS`, `$SELF_COPY`,
  `$MAIL_AUDIT`, `$SENT_LOG`
- **Depends on:** [core/publishing](../core/publishing.md),
  [mail/mail-compose](../mail/mail-compose.md)

## Always-on rules
- [GATE] Before sending mail: a mail sent wrong can't be recalled
  ([checklist](#before-sending-mail)).

## [GATE] Checklist
### Before sending mail
- [ ] The publishing gate passed
      ([core/publishing](../core/publishing.md#before-publishing)).
- [ ] The files and the command passed the composing gate
      ([mail/mail-compose](../mail/mail-compose.md#before-mail-files-leave-the-agent)).
- [ ] The account matches each file's From, and the self-copy is in the
      file's Bcc header for $SENDMAIL or in `--bcc` for git send-email
      ([Accounts and the self-copy](#accounts-and-the-self-copy)).
- [ ] The command runs $MAIL_AUDIT on every file and chains the send with
      `&&` ([Audits](#audits)).

## Checklist
### Before reporting a mail as sent
- [ ] Every intended recipient is among the envelope recipients of the
      send ([Audits](#audits)). Exit status 0 with a missing recipient is a
      failed send.

## Procedure
### The send flow
1. Build the files and the command by
   [mail/mail-compose](../mail/mail-compose.md). For a pull request, the
   request-pull output goes in the file first
   ([maintain/pull-request](../maintain/pull-request.md#creating-and-sending)).
2. Add the account and the self-copy, and run $MAIL_AUDIT on every file.
   Fix every finding before showing anything.
3. Present the readiness summary with the
   [mail details](#the-readiness-summary-for-mail) and wait, as
   [core/publishing](../core/publishing.md#procedure) describes.
4. After $SEND_TOKEN, run the presented command: $MAIL_AUDIT, then `&&`
   and the send.
5. Check the envelope recipients
   ([checklist](#before-reporting-a-mail-as-sent)). Only then report the
   mail as sent.
6. [Record](#recording-a-posting) a posted patch, patchset or pull request.

### Sending patches with git send-email
Present one shell call that audits and sends the command
[mail/mail-compose](../mail/mail-compose.md#the-git-send-email-command)
built, with `--bcc=$SELF_COPY` added when $SELF_COPY is set:

```
$MAIL_AUDIT --format-patch --from-account <address>=<account> --account <account> \
    --subject '<exact subject of the first file>' /path/to/mails/0000-cover-letter.patch \
    /path/to/mails/0001-first.patch /path/to/mails/0002-second.patch \
&& git send-email --confirm=never --to=<address> --cc=<address> --cc=<list> \
    --bcc=$SELF_COPY /path/to/mails/0000-cover-letter.patch \
    /path/to/mails/0001-first.patch /path/to/mails/0002-second.patch
```

### Sending other mail with the sendmail tool
1. Send every mail that is not format-patch output with $SENDMAIL: replies,
   acknowledgments, discussion, forwards, pings and pull requests.
2. Pick the account from $MAIL_ACCOUNTS by the file's From. Put the
   self-copy in a `Bcc:` header, which msmtp delivers to and removes from
   the message.
3. Present one shell call that audits and sends. With msmtp, the default
   $SENDMAIL:

   ```
   $MAIL_AUDIT --from-account <address>=<account> --from-account <address>=<account> \
       --account <account> --self-copy $SELF_COPY --subject '<exact subject>' \
       [--reply-to /path/to/original.eml] /path/to/mail.txt \
   && $SENDMAIL -a <account> --read-recipients < /path/to/mail.txt
   ```

   A reply or an acknowledgment passes `--reply-to` with the original
   message file, so that the audit checks In-Reply-To against the
   original's Message-ID and finds every recipient of the original kept.
   In both audit commands, pass one `--from-account` for every entry of
   $MAIL_ACCOUNTS, so that a From that belongs to another account fails.
   Leave out `--self-copy` when $SELF_COPY is unset. Another sendmail tool
   takes its own options for the account and for reading recipients from
   headers.

### Recording a posting
$SENT_LOG, when set, is the record of what the user posted: the place to
find a previous version's Message-ID and base before posting the next one.

1. Once the mail counts as sent, record each posted patch, patchset and
   pull request in $SENT_LOG, in the
   [entry formats](#sent-log-entry-formats).
2. Take the Message-ID from the send itself, which for git send-email is
   its output, or from the local sent copy. Lore serves only once the
   message shows there, which can lag the send. Never reconstruct a
   Message-ID.
3. A new version goes under the patchset's existing entry, never in a
   second entry for the same patchset. A pull request gets its own entry.

## Reference
### The readiness summary for mail
Besides what
[core/publishing](../core/publishing.md#the-readiness-summary) requires, it
states:
- the recipients: To, Cc and Bcc;
- the exact Subject;
- the threading: enabled for a patchset, what any In-Reply-To points at,
  and the thread-root question when
  [mail/thread-roots](../mail/thread-roots.md#procedure) leaves the choice
  to the user;
- the send tool and the account, matching the file's From;
- the first line of each file, quoted.

### Accounts and the self-copy
- The sendmail account matches the file's From, per $MAIL_ACCOUNTS. Mail
  with a From in one domain sent through another domain's server fails
  DMARC alignment: recipients' providers file it as spam, and no copy
  reaches the From address's sent folder.
- Every outgoing mail copies $SELF_COPY when it is set, patches and other
  mail alike. A send that omits it is incomplete even when it reached the
  lists. The self-copy is the sender's copy, so the sending address stays
  out of To and Cc.

### Audits
- $MAIL_AUDIT checks the files before they are presented and again at the
  head of the send command, where `&&` makes a finding stop the send. Its
  `--help` lists the checks. Its output puts each file's first line,
  Subject, path and modification time next to the result of the send.
- The check after the send compares the intended recipients with the
  envelope recipients, with a mail library, never by eye. The intended
  recipients are the To, Cc and Bcc headers of the files plus the `--to`,
  `--cc` and `--bcc` addresses of the command. The envelope recipients
  come from the send:
  - git send-email prints them for each message: the `Sendmail:` command
    line, or `RCPT TO` lines when it talks SMTP itself.
  - $SENDMAIL prints nothing on success, so read them from the sendmail
    log. msmtp's log line for the mail has them in `recipients=`, and
    `exitcode=EX_OK` on success
    ([mailbox/send-setup](../mailbox/send-setup.md#msmtp-configuration)).
    The $MAIL_AUDIT output and exit status 0 don't show them. Without
    such a log, the recipients are unconfirmed, and the report says so.

### msmtp has no dry run
`msmtp -d` is the debug output of a real send, and `msmtp -P`
(`--pretend`) only prints the configuration it would use. Neither tests
delivery, and msmtp has no dry run of a send.

### Sent log entry formats
A patch or patchset:

```
### "<title>"
- **v<N>** (<date>)
  - Message-ID: <msgid>
  - Link: https://lore.kernel.org/r/<msgid>
  - Base: <tree>/<branch> (<sha12>)
  - Branch: <branch the patchset was posted from>
  - Patches: <count>
  - Git tree: <URL and branch, when published>
```

A pull request:

```
### <subject of the pull request>
- **Tag**: <signed tag>
- **Tree**: <URL of the tree>
- **Branch**: <branch>
- **Date**: <date>
- **Patches**: <count>
```

## Customization
- An overlay records where the sendmail log is and the flags the user's
  $MAIL_AUDIT takes when it isn't this repository's tool. It can also
  split $SENT_LOG into separate files for patchsets and pull requests, or
  add fields.
