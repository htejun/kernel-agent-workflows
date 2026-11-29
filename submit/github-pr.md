# GitHub pull requests

- **Load when:** opening, updating, commenting on or reviewing a GitHub
  pull request.
- **Parameters:** none
- **Depends on:** [core/git-safety](../core/git-safety.md),
  [core/publishing](../core/publishing.md),
  [review/patchset-review](../review/patchset-review.md),
  [mail/mail-replies](../mail/mail-replies.md)

## Always-on rules
- [GATE] Before opening a GitHub pull request: the branch is built and
  reviewed and the user saw the title and body, because CI and reviewers
  act on the first push
  ([checklist](#before-opening-a-github-pull-request)).

## [GATE] Checklist
### Before opening a GitHub pull request
- [ ] The branch builds, and the repository's formatter and lock files are
      current.
- [ ] The patchset review ran
      ([review/patchset-review](../review/patchset-review.md#running-a-milestone-review)),
      unless the user said "skip review".
- [ ] The title and body were shown to the user together with the push and
      create commands, under the gate in
      [core/publishing](../core/publishing.md#before-publishing).

## Procedure
### Opening or updating a pull request
1. Put the commits on a pull request branch based on the upstream branch.
   Development and backup branches never go to the upstream repository.
2. Fold a fix to an earlier commit of the branch, such as a lock file
   update, into that commit. The fixup commit needs the commit gate in
   [core/git-safety](../core/git-safety.md#before-a-commit-or-amend).
   `git rebase --autosquash` runs without `-i` from git 2.44 on:

   ```
   git commit --fixup=<commit> <files>
   git rebase --autosquash <base>
   ```

3. Write the title and the [body](#pull-request-bodies).
4. Prepare the push. A new branch goes up with `git push <remote> <branch>`,
   to the upstream repository when the user can push there, or to the
   user's fork. An update that rewrites the branch is a force-push
   ([core/git-safety](../core/git-safety.md#branch-structural-operations)) and
   uses `--force-with-lease=<branch>:<old tip>`, so that the push fails if
   anyone else pushed in between.
5. Prepare `gh pr create` with the title and body. From a fork, name the
   upstream repository and the fork's branch:
   `gh pr create --repo <upstream> --head <owner>:<branch>`.
6. Present both commands with the title and body. The gate in
   [core/publishing](../core/publishing.md#before-publishing) covers every
   post here: the push, the pull request, comments, reviews and approvals.

### Reviewing and approving
Approve with `gh pr review <number> --approve` and no body. Add text only
for a substantive point, written as [review comments](#review-comments)
describes.

## Reference
### Pull request bodies
A pull request body is read on a web page, not in a mail client, and a
dense one gets skipped.
- A short summary in short paragraphs, then the commits or changes as an
  itemized list, one item each, never a paragraph that walks through them.
  No "Test plan" checkboxes.
- High level and in the imperative, like a commit subject expanded: "Add a
  NUMA-aware mode to the scheduler." Say what the change gives the user and
  what it depends on, never the mechanism, such as which lock or which path.
  No follow-up or future work.
- No Testing section unless the user asks for it or the pull request exists
  to report a result. When testing belongs, it is a short public-facing
  statement of what was covered, with nothing local in it
  ([patches/cover-letters](../patches/cover-letters.md#testing-summary)).

### Review comments
Tone and length follow
[mail/mail-replies](../mail/mail-replies.md#replies). On a pull request:
- A comment opens with the substance, with no greeting.
- Wrap every `@name`, such as a kerneldoc-style field or parameter
  reference, in backticks, because GitHub turns a bare one into a mention
  and notifies the account of that name.
- Match the scope the user asked for. When asked only to note problems,
  report observations without adding requests, fixes or CI requirements.
- No list of what is good, no cost and benefit case for a nit, no answers
  to counter-arguments nobody made, and no long style rationale.
- A review the user wants marked as AI-generated takes the form in
  [mail/mail-replies](../mail/mail-replies.md#drafts-under-the-users-name).

## Customization
- An overlay usually names each repository's upstream and backup remotes,
  its formatter and lock-file commands, and any local hook a force-push
  must satisfy.
