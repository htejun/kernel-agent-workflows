# Mail replies

- **Load when:** drafting any mail or public comment under the user's name.
- **Parameters:** `$IDENTITY`
- **Depends on:** [mail/mail-compose](../mail/mail-compose.md),
  [mail/thread-roots](../mail/thread-roots.md)

A finished draft becomes a mail file as
[mail/mail-compose](../mail/mail-compose.md) describes, and goes out as
[core/publishing](../core/publishing.md#who-sends-mail) describes.

## Always-on rules
- A draft under the user's name carries only points the user raised or
  confirmed, and stays neutral about the user's stance, because the mail
  speaks for the user ([details](#drafts-under-the-users-name)).
- Keep replies short: the point or the ask first, then only what supports
  it, with no recap, offer or pleasantry ([details](#replies)).
- Review replies to contributors ask and suggest instead of ordering, and
  ask for tests only when the user wants that
  ([details](#review-replies-to-contributors)).

## Reference
### Replies
- Lead with the technical point or the ask. Show a code snippet when that
  is the clearest way to say it. Length follows content. When the user asks
  for a shorter version, cut padding, never the ask.
- One greeting line and one closing line, in the user's form, and nothing
  else ceremonial.
- Leave out:
  - the author's prose quoted back to agree with it;
  - a code comment quoted only to react to it;
  - editorial remarks about smells or design philosophy;
  - a restatement of what a shown snippet does;
  - an explanation of a cause the recipient can diagnose. "Patch 3 doesn't
    apply, please rebase and resend." is the whole message;
  - pros-and-cons lists, a recap at the end, labeled mini-sections such as
    "Background:" or "TL;DR:", and closing offers such as "happy to spell
    that out".
- Don't restate what the recipient knows better: their product, device,
  workload, setup or reproduction steps. An ask to test is "Can you give it
  a test and let me know how it goes?", not a named test suite or
  configuration on their own setup.
- State a clarification directly, instead of opening with an agreement that
  hides the distinction.
- When a reply discusses a setting, such as a sysfs knob or a boot
  parameter, say separately when it can be changed and when a change takes
  effect, because a reader who conflates the two expects the wrong
  behavior.
- A claim that rests on reading the code, not on a run or on its owners'
  confirmation, carries the user's hedge, such as "AFAICS", from the first
  draft and on the user's own code too. One hedge covers a point: a
  paragraph that opens with it doesn't also close by saying that it comes
  from reading.
- Present design sketches as suggestions, leaving room for a better
  solution found while implementing.
- Define every shorthand symbol before using it in a formula. Introduce a
  label taken from the code, such as a numbered case in a comment, with the
  function it belongs to and what it does before using it.
- Code in a mail body, such as a reproducer or a snippet, is indented by two
  spaces, like quoted log lines. Check that it still runs once the indent is
  stripped.
- A tag in a reply, such as Tested-by or Acked-by, goes right after the text
  it rests on, never below a long reproducer or log, where it gets missed.

### Technical replies on mailing lists
- Quote inline with `> ` and answer after each quoted block. Put
  `On <date>, <Name> wrote:` above the first quote only.
- No section headers and no "Sketch:" style introductions.
- Write a scenario as a plain numbered list. When quoting the recipient's
  scenario, follow their format.
- Lead with the cause, not the effect. Cut downstream detail that doesn't
  change the conclusion.

### Review replies to contributors
- Questions and suggestions, never orders: "Maybe add an enum with all the
  valid bits?", "Can you add a blank line between the paragraphs?", "Just
  noting the version it was added in is enough." Never a bare imperative
  tail such as "Drop the rest." Soften the tone, not the technical point.
- Never ask for tests unless the user asks for that, because the user
  decides what to ask of a contributor.
- Leave out standards or portability objections that have no concrete
  consequence for the implementation and interface under review. For
  example code, documenting its capacity limits can be enough. Keep review
  requests proportional to the purpose of the code.
- When a contributor's description misstates prior behavior but the intent
  is clear, such as "previously silently ignored" meaning that no error was
  raised, don't push back on it.
- Don't raise a kerneldoc-style `@name` on a local variable in a
  contributor's comment as a nit.
- A point about code structure or design states the concern and the
  direction. A mechanism may come along as one option among others ("one
  way could be ...", "e.g."), never as the required shape, and with no
  replacement code unless the user gave it. When several fixes work, list
  them as options. A point that follows necessarily from the rest of the
  proposal is the exception: state it as a consequence ("It has to ..."),
  because suggestion phrasing is for points where the implementer has a
  choice.
- Say when a problem happens as the condition and one concrete example, not
  as a list of every path that reaches it.
- An objection to an interface rests on its concrete consequence, such as
  what a per-CPU listing does on a machine with a thousand CPUs, not on a
  judgment followed by an ask.
- End at the finding. No verdict line telling the contributor to drop the
  patch, no closing question that names their mistake, and no closing
  paragraph that judges their work. A point that states a mismatch between
  the code and its own documentation ends at the mismatch, with no closing
  ask to fix it, because the finding is the ask. When the user wants a
  review to push for better quality, the inline points carry that.
- A bug found in existing code while vetting a patch is pointed out
  briefly, as a separate issue. Never fold it into the patch as a requested
  change, and propose no fix unless the user gives one.

### Stance toward other maintainers
- A point that reaches into a field where the recipients are the experts
  goes out as a question or a suggestion with the user's hedge about
  familiarity, from the first draft, never as a stated rule.
- A reply that asks a co-maintainer to fix a problem in their own patch
  ends at the ask. Unlike a
  [review point to a contributor](#review-replies-to-contributors), it
  suggests no mechanism, not even as one option, unless the user gave one,
  because the author knows the code and picks the fix.
- A judgment on someone's design opens as a question or a concern ("I
  wonder whether ..."), a wish that a mechanism go away later is a hope, and
  a suggestion nobody has argued against is put plainly ("Maybe X should
  ...?"). "Wouldn't it be better to ..." implies that the recipient proposed
  something else.
- Accepting a proposal is a plain acceptance, such as "Yeah, that works.",
  not a ranking against the user's own earlier one.
- A reply that proposes a direction the maintainer just called unappealing
  acknowledges the concern without arguing it, states the user's view with
  the user's hedge, and invites a look at the patch instead of presenting
  it as the answer.
- Once a reply proposes a shape, it doesn't list the alternatives the user
  dislikes, because the proposal already rules them out. A reply that says
  why an alternative doesn't fit states the obstacles in one short paragraph
  and doesn't walk back through how the posted patches cover each case.
- A reply that steps back from reviewing a series backs the user's reason
  with concrete points from the series, leads with the user's own
  objection, and phrases the points as observations, not accusations.
- A note telling other maintainers that their code is affected states the
  requirement the code has to meet and gives a fix as an example, not as
  the one remedy.
- When the user calls a point soft, the first draft is soft ("I think",
  "I'd say"), however blunt the user's notes are.

### Bug reports and other short mail
- A bug report says what happens, the mechanism and the reproducer with its
  output, at the level a maintainer needs to find the spot: what goes wrong
  in each case in a sentence or two, and how it reproduces in words, such as
  "reliably" or "rarely, with a widened window". No per-run counts, no walk
  through the mechanism, and nothing that wasn't verified, such as a "since
  <commit>" line that rests on reading the code.
- A retest reply is one sentence saying that the issues are fixed, then the
  Tested-by. It doesn't list the issues again or say how they were tested.
- A heads-up on someone else's patches, such as another affected user or a
  routing ask, is one short paragraph per point: the affected path in a
  clause, and the ask.
- A design pushback states each of the user's points in a sentence or two:
  the objection, the direction, the contrast and the pointer, without
  supporting call paths or history unless the user asks for them.
- A poke that asks a maintainer to route a patch asks them to take it, not
  to look at it.
- A note on a thread about a fix-up to an applied commit is a sentence or
  two in a casual register, with no greeting, link or quoted tag.

### Acknowledgments of applied patches
- The body is one sentence, `Applied to <tree>/<branch>.`, then the user's
  closing and signature. No greeting.
- A single-patch acknowledgment quotes nothing from the patch. A patchset
  acknowledgment quotes the cover letter's shortlog, with no
  `On <date>, <Name> wrote:` line above it, and says
  `Applied 1-N to <tree>/<branch>.`
- Changes made while applying:
  - Tags only: when the applied commits carry tags collected from the
    thread, such as Reviewed-by, Acked-by or Tested-by, the applied line
    says so, `Applied to <tree>/<branch> with the following tags added:`,
    then the tags, indented. A patchset acknowledgment adds the same clause
    to `Applied 1-N to <tree>/<branch>`.
  - A trivial fix-up: one clause in the applied line, such as "with an
    unnecessary line break removed", and no diff.
  - A dropped tag, such as the Fixes tag stripped from a selftest patch
    ([patches/commit-tags](../patches/commit-tags.md#selftest-patches)): one
    clause in the applied line, such as "with the Fixes tag dropped".
  - Code changes: `Applied to <tree>/<branch> with the following
    changes:`, then the changes as `- ` bullets, with the diff.
  - Changes too big for that: post a new version as a reply instead.
  - A fix-up is named by its effect, such as "the code refilled to avoid
    unnecessary line breaks", never by a local setting such as a column
    limit.
- An acknowledgment says what the apply did when it did more than add the
  patch. One that replaced a commit already on the branch names the replaced
  commit.
- A partial apply, patches 1 to k of a larger patchset, says `Applied 1-k to
  <tree>/<branch>.` and threads as
  [mail/thread-roots](../mail/thread-roots.md#procedure) describes.
- An issue noted for a follow-up is one line that names the gap, with no
  trigger sequence, no prescribed fix and no request to send patches. Keep
  the list short.
- Write narrative only for a concrete addition, such as a real follow-up
  bug, a tag change or a new version.
- No second-person reference to a reviewer's reply, such as "with your
  Reviewed-by tag". The acknowledgment threads on the original posting,
  where "your" has no antecedent, and the added tags show in the commit.

### Review acks
- Acking a posted series: reply to the cover letter. Quote its opening
  paragraph under `On <date>, <Name> wrote:`. Put any nits as per-patch
  questions (`- 2/5: ...`). Then `For the series,` or `The patchset looks
  good to me.`, a blank line, `Acked-by: $IDENTITY`, the closing and the
  signature.
- Acking each patch, when the user asks for a reply to each: reply to the
  patch itself ([mail/thread-roots](../mail/thread-roots.md#procedure)),
  with References: naming the cover letter and then the patch, and with no
  greeting. Quote the whole description through its tag block under
  `On <date>, <Name> wrote:`, then `Acked-by: $IDENTITY`, the closing and
  the signature.
- A bare "ack" from the user after a review means this plain ack, even when
  the review listed points for a reply. Nits go in only when the user names
  them.

### Drafts under the user's name
- No speculative questions, alternative designs or framings added while
  drafting. If one seems worth raising, ask the user first.
- Neutral about the user's stance. No eagerness ("I definitely want to do
  this") and no decisions ("I'll decide") for steps the user only mentioned
  or defers to an expert on. "I'll proceed as advised" is the shape.
- Keep the user's qualifications about recalled behavior and its precision,
  such as "IIRC" or "roughly". A sweeping claim keeps the qualifier that
  makes it true: "the only material difference", not "the only difference".
- The user's notes for a reply are its content, not its wording, order or
  tone. Write a reply that reads well and keeps every point, never one
  paragraph per note in the user's phrasing. A remark from the user about
  the tone to hit is a direction too, not text to paste.
- A suggestion the user gave as a bare ask goes out as the ask, with no
  sentence added to justify it.
- When the user wonders aloud what became of something, the draft states
  what the agent found, not a question put to the people involved.
- Vet the user's technical points against the code before drafting, asked
  or not, report the result and wait for the go. A point that can't work as
  stated goes back to the user, never into the draft with a caveat.
- Before analyzing a review finding on a new version, a bot's included,
  check the answers given on earlier versions and the decisions standing in
  the thread. A finding answered before gets that answer again, not a new
  analysis. Before flagging wording in someone's patch, check where it came
  from, because it may be the user's own from an earlier review.
- State the user's judgment in the user's terms, and attach no consequence
  the user didn't give. When the user calls duplicated code brittle, the
  draft says brittle, not that the copy will go stale when the original
  changes, because the user may not expect the original to change.
- An answer to a reviewer's question states the user's answer in the user's
  terms, without restating the question's premise or adding qualifiers.
- A draft in another language is written natively in that language, not
  translated point by point from the user's English.
- When the user's edits narrow a reply, keep that scope in later drafts.
  Don't bring back removed findings about companion patches or nearby API
  policy unless asked.
- Mark a review as AI-generated only when the user asks, which the user
  does when they haven't checked every point themselves. A review the user
  went through goes out as the user's own. The mark always says both
  things, that the review is AI-generated and that the user hasn't gone
  over its points, whether or not the user spelled out the second.
  - On a pull request comment, open with a line such as `AI-generated
    review, not vetted. Suggestions:`, then a numbered list, one unwrapped
    paragraph per item.
  - In a mail reply, put a line of its own after the greeting, such as
    `The following is an AI-generated review. I haven't vetted the
    points.`, then the usual inline-quoted reply.
  - Below the mark, a marked review has no first person, because its
    findings are not the user's: "Two issues found", "neither has been
    reproduced", not "I noticed".

## Customization
- An overlay holds the user's greeting, closing and signature, and the
  exact wording the user wants on an AI-generated review.
