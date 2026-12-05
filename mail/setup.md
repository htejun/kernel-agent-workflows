# Mail reading and composing setup

- **Load when:** setting up b4, lei, git send-email or the headless page
  fetch, or a step needs one of them and it is missing.
- **Parameters:** `$IDENTITY`, `$KAW_DIR`
- **Depends on:** none

A reference setup for the default mail modules: b4 and lei fetch from lore,
tools/headless-fetch reads lore pages behind its JavaScript challenge, and
git send-email builds and dry-runs patch mail. Sending from the user's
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
4. For lore pages behind the JavaScript challenge, set up the optional
   `$KAW_DIR/tools/headless-fetch`. Install node, npm and Chromium or
   Chrome from the distribution's packages. Install the three npm packages
   the tool loads in a directory of their own outside this repository:

   ```
   npm install --prefix <dir> puppeteer-core puppeteer-extra puppeteer-extra-plugin-stealth
   ```

   puppeteer-core drives an installed browser and downloads none. Export
   `NODE_PATH=<dir>/node_modules` from the file that sets the environment
   of the agent's shell commands, such as the shell profile, so that later
   sessions have it. Set `CHROMIUM` to the browser's path the same way when
   the browser isn't in `PATH` under one of the names the tool tries. The
   tool keeps the browser's sandbox on, so run it as an ordinary user.
5. Check the fetch with a lore search page, which sits behind the challenge
   when lore serves one. This prints the list of matching messages:

   ```
   $KAW_DIR/tools/headless-fetch 'https://lore.kernel.org/all/?q=<word>'
   ```

## Reference
- [mail/lore-thread](../mail/lore-thread.md#procedure) shows how `b4 am`
  and `b4 mbox` are used and the lore URLs.
- lei keeps searches of lore in local mailboxes. `lei q` runs a query: `-I
  https://lore.kernel.org/all/` searches lore, `-o <dir>` writes the
  results, and `-t` adds every message of each matching thread. `lei up
  <dir>` updates a saved search. lei-q(1) describes the query syntax.
