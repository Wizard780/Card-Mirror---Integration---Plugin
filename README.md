# Debate Uploader

CardMirror commands that upload docs to SpeechDrop and open docs from it, through a small local helper.

## Install

Debate Uploader has two parts: a **CardMirror plugin** (the commands and dialogs) and a small **local helper**
(does the network work, since CardMirror plugins can't). macOS only for now.

**1. The helper** (once):

```bash
git clone https://github.com/Wizard780/Card-Mirror---Integration---Plugin.git ~/debate-uploader
cd ~/debate-uploader && ./install.sh
```

It starts at login and restarts itself if it crashes. Log: `~/Library/Logs/debate-uploader.log`.

**2. The plugin** (from GitHub, survives relaunches):
1. CardMirror → Settings → Plugins → turn on **Enable plugins**, then relaunch CardMirror.
2. **Required: allow community plugins.** CardMirror only installs plugins from its own curated list, so without
   this step the install fails with *"This repository is not on the curated plugin list."* Open the developer
   console (**View → Toggle Developer Tools → Console**, or Cmd+Option+I) and run:

   ```js
   __plugins('community-on')
   ```

   It answers "community plugin installs ENABLED…" and is remembered. (It allows installs from any GitHub repo;
   check with `__plugins('status')`, turn it off again with `__plugins('community-off')` after installing.)
3. Settings → Plugins → paste `Wizard780/Card-Mirror---Integration---Plugin` (or the full GitHub URL) into the
   install field → **Install** → accept the consent prompt → turn the plugin on.
4. Optional: bind your favorite commands under Settings → Keyboard.

If you previously used **Load plugin from file…**, relaunch CardMirror before installing so the two copies don't clash.

For development you can instead use **Load plugin from file…** → `plugin/plugin.js` (session only).

## Commands

- **Upload newest send doc to SpeechDrop**: uploads the newest `.docx` in your send doc folder.
- **Upload file to SpeechDrop…**: pick any file (`.docx .doc .pdf .txt .rtf .odt`, 10 MB max).
- **Set send doc folder for SpeechDrop…**: change the folder.
- **Browse SpeechDrop room…**: lists a room's files, newest first. ↑↓ + Enter (or click) downloads one to
  `~/Downloads/SpeechDrop/<room>/` and opens it: `.docx`/`.cmir` in CardMirror, anything else in its default app.
  The list stays open so you can open several and **updates live**: new uploads appear within about half a second,
  on top and marked "new" (an empty room shows "Waiting for uploads…"). If the live connection can't be made, the
  hint says "Refreshing every 5 s" and it checks every 5 s instead. Esc closes it.
  file with the same name is saved as `name (2).docx`, so nothing you have open is overwritten.

Both upload commands ask for the room code (pre-filled with the last one). Pasting the whole room URL works too.
Uploads are never retried automatically. If a toast says to check the room, look before uploading again.

## Watch a room for drops

- **Watch SpeechDrop room…**: asks for the room code (pre-filled with the last one) and keeps watching it in the
  background, even with no dialog open, until you stop it or quit CardMirror. A small **Watching room ab12** item in
  CardMirror's status bar shows which room; it says "every 5 s" when the live connection isn't up and
  "reconnecting…" if the helper restarts or the connection drops (it keeps retrying on its own). Click it to browse
  the room. Running the command with another code switches rooms.
- When someone uploads a file, a card in the bottom right says **Smith R2 1NC.docx dropped in room ab12** with an
  **Open** button. Files already in the room when you started, and files you upload with this plugin, don't count.
  Several files at once share one card (up to three listed, then "Browse room"). It never takes the keyboard from
  your document and fades after 20 s (it stays while the mouse is on it).
- **Open newest SpeechDrop drop**: opens the newest drop you haven't opened, even after the card faded. Give it a
  shortcut in CardMirror's keyboard settings for a no-mouse path.
- **Turn auto-open of SpeechDrop drops on or off** (off at first, remembered): new `.docx`/`.cmir` drops open by
  themselves. With CardMirror's **Three-pane workspace** on (Settings → General → Workspace), CardMirror asks which
  pane to open a file into; the plugin answers with the pane next to the one you're in (right of pane 1, otherwise
  the one to its left). In a normal single-document window CardMirror opens it in a new window, and plugins can't
  change that. Other file types (PDFs and so on) still get the card instead of opening.
- **Stop watching SpeechDrop room**: stops and removes the status item.

## Tabroom

- **Log in to Tabroom…**: email, then password (hidden). The helper trades them for a session token and keeps
  only the token in macOS Keychain (service `debate-uploader`). The password is never saved or logged.
- **Show my Tabroom rounds**: current rounds (or your last 10 if no tournament is live): tournament, round,
  side, opponent, judge, start time. **Enter** (or click) on a round opens each judge's paradigm search on
  tabroom.com in your browser. Tabroom only shows paradigms when you're logged in there, and it only gives
  judges' last names, so pick the right person from the search.
- **Log out of Tabroom**: deletes the stored token.

If the list is always empty, link your Tabroom account to your student record on tabroom.com.
If a toast says Keychain is locked, unlock your login keychain (Keychain Access) and run the command again.

## Caselist

- **Upload to Caselist…**: the first time, pick your caselist, school and team (type to filter); it's remembered.
  Then a form opens: tournament, side, round, opponent, judge, optional report, and the file (newest send doc
  or pick one). **Fill from Tabroom** auto-fills the fields from a current or recent round, or **General
  disclosure (all tournaments)**; every field stays editable. Nothing is sent until you press **Upload**.
- **Change caselist team…**: pick a different caselist, school or team.

**Round report** is drafted for you: the plugin reads the round's docs in your last SpeechDrop room (both teams',
uploaded in the last 4 hours) plus your newest send doc, finds the speech each heading belongs to ("1AC---Grid",
"AT: Offshoring---2NC", or a speech named on a parent heading or in the file name) and writes
"1AC -- Grid, Econ" lines in speech order. A note under the box names the docs it used. Edit it before uploading;
the result line ([W]/[L]) is yours to add.

Uploads are public and never retried automatically. If a toast says to check the caselist page, look there
before uploading again. Requires **Log in to Tabroom…** first.

## Scouting

- **Scout next opponent…**: takes your current Tabroom round's opponent (or pick a round) and finds their page by
  the **debater pair**, with no event picker (your caselist if known, otherwise every open caselist is tried): Tabroom's "Cranbrook FZ" matches the Cranbrook team whose debaters' last names
  start with F and Z, in either order, even when school names differ a little. If two schools have a matching pair,
  the one closer to Tabroom's school name wins; if it's still unclear you pick (debater names shown).
- **Search the caselist…**: pick a caselist (yours first; past years back to 2014 follow the open ones), then a school and a team from type-to-filter lists.
- **Search the caselist for cards…**: type an author, tag or line of card text, then pick where to look (type to
  filter, e.g. `2024`): your event across every year, any single year, this year's caselists, another event across
  every year, or every caselist. It's searched as an exact phrase; put your own quotes in to search words separately
  (`"Starr" nuclear`). One search covers the whole scope and returns its 100 most relevant hits in about a second, so a
  specific search ("Fang 26" across all 60 caselists) is complete right away. When there are more than 100 matches, the
  plugin splits the scope by where the hits came from and searches again; openCaselist allows 4 searches a minute per
  account, so a very common card takes about a minute more (all 580 "Starr 15" cards across every PF year: 62 s, most
  within 2 s). A year with over 100 matches of its own shows the 100 most relevant (openCaselist's maximum). Results are
  remembered for 30 minutes. The same card read in many rounds is one row (+N more). **Enter** on a doc hit downloads
  and opens that round's doc; a cite hit opens the team page. Caselists that failed get a Retry row. Closing the list
  stops the search.

The team page opens on **Summary** ("what they run") when their round reports can be read: for each side, the
arguments in their first constructive (1AC / 1NC) and what they went for in their last speech (2AR / 2NR), with how
many rounds each appeared in and the record in those rounds. It follows the tournament and side filters, so pick a
tournament to see what they ran there. It's built from free-text reports, so it says how many rounds had a
readable one; teams that write "All" or nothing show less. Scouting from Tabroom also shows your pairing above the
tabs (round, your side, time) with each judge's name linking to their paradigm.

The team page also lists their **Rounds** (newest first; rounds with only cites are greyed) and **Cites**. Selecting a
round shows its tournament, round, side, opponent, judge, upload date, file, the full round report and that round's
cites. Filter by **tournament** (dropdown) and **side** (All / Pro / Con) above the list; both tabs follow the filters
and show "x of y" counts. **Enter** or **Open doc** downloads the doc to `~/Downloads/Caselist/<caselist>/<school>-<team>/` and opens it
in CardMirror; **Copy report** / **Copy cites** copy text; ←→ switches tabs; Esc closes. Requires **Log in to Tabroom…**.

## Mark cards

- **Mark cards…**: lists every card in the open document under its block heading. Check the ones to mark
  (click, or ↑↓ and **Enter**; type to filter; **Check shown** does a whole filtered list) and press **Apply**
  (**⌘Enter**). Checked cards turn red, the same red (`FF0000`) CardMirror's own reading marker and marked-card
  tools use. Cards that are already all red start checked; uncheck them to remove that red (other colors stay).
  "Partly red" cards are left alone unless you check them. It's one edit, so **⌘Z** undoes the whole batch.

The plugin API can't edit documents, so this reaches CardMirror's editor through ProseMirror internals. If a
CardMirror update changes those, the command says it couldn't reach the editor instead of doing anything.

## Emphasis in other programs

CardMirror saves its **Emphasis** style with bold switched off, forced to Times New Roman, with complex-script
italics, so in Word, Google Docs and Pages emphasized words look like serif (sometimes italic) underlining. The
plugin fixes this on the way out: every .docx it sends (SpeechDrop, caselist, email chain) goes with Emphasis set to
bold, in the document's own font, not italic, keeping its underline and box. Nothing else in the file changes, and
CardMirror still reads it as emphasis.

- **Make emphasis bold in newest send doc**: fixes the newest send doc in place, for sharing it any other way
  (flash drive, share.tabroom.com in a browser, AirDrop).
- **Copy and paste**: copying from CardMirror into Google Docs or Word keeps cites and emphasis bold. The plugin adds
  bold to those two in what you copy; when you paste the same text back into CardMirror it takes that bold out again,
  so cards pasted within CardMirror are exactly as before. No command needed.

## Email chain (Gmail)

- **Set up Gmail for email chains…** (once): your Gmail address, then a Google **app password**. Make one at
  myaccount.google.com/apppasswords (it needs 2-Step Verification on). The helper checks it with Gmail before
  saving it in macOS Keychain (item `debate-uploader` / `gmail`); it's never logged. An app password can read and
  send mail on your account, so treat it like a password; **Forget Gmail login** deletes it.
- **Email newest send doc to the chain…**: your newest send doc attached, then:
  - **Reply all to**: pick a recent email (last 3 days, newest first) to reply-all into a chain someone else
    started. To fills with everyone on it (sender, To and Cc, minus you) and the reply joins that thread for everyone.
    The helper reads only email headers (sender, recipients, subject, date) over IMAP, read-only; nothing is marked
    read and no message bodies are fetched.
  - **New email**: To (the last chain's addresses filled in) and Subject (from your Tabroom pairing, e.g.
    "Glenbrooks · Round 3 · University AS vs Cranbrook FZ"). Sending again with the same subject replies in your
    own thread.
  - **Message**: the email's text, editable; your last message is remembered.
  **Send** (or ⌘Enter) emails it right away from your Gmail.
- Never retried automatically. If a toast says Gmail didn't confirm, check your Sent folder before sending again.

## Compare text

- **Compare text…**: select text in your document and run it; the selection becomes **Text 1**. For **Text 2**, paste
  it, or press **Use selection**: the dialog steps aside, you select the other passage, and press **Use selection** on
  the bar at the bottom (Esc cancels). **Compare** (⌘Enter) shows both side by side: red is only in Text 1, green only in
  Text 2, and a thin bar marks where the other side has text. ↑↓ (or the arrows, or a click) steps through the
  differences and scrolls both sides to it; **Edit** goes back to the texts, **Swap** flips them.
- **Words** (default) compares word by word. **Characters** marks the exact characters, so a curly vs straight
  apostrophe or "colour" vs "color" shows the one byte; a swapped word ("nearly" / "almost") stays marked whole.
  Unmarked text is identical byte for byte. A changed line break shows as ↵.
- **Ignore case** and **Ignore spacing** (extra spaces, line breaks) are off unless you turn them on. If the texts
  differ only in those, the footer says "No differences (ignoring …)" instead of "Identical, byte for byte".
- Text only: highlighting, underlining and other formatting aren't compared. Text 2 is kept until CardMirror quits, so
  one pasted source can be checked against several cards. Works without the helper.

## Card Check

- **Card Check this document…**: checks every card in the open document against the page its cite links to.
  Results fill in as sources load (4 at a time); select one for details, **Enter** / **Go to card** jumps to it,
  **Open source** opens the page. **Show last Card Check results** reopens the list.
- What it looks at:
  - text in the card that isn't on the page (CardMirror's condense notes, `[bracketed]` insertions and your own
    `---` note lines are ignored);
  - text joined from far-apart or out-of-order places in the source;
  - the cite's author not named on the page, or a year that differs from the page's date;
  - highlighting that skips a qualifier ("not", "may", "could", "unless", …) between read words. This one only
    needs the doc, so it works even without a link.
- Results: **Matches source** · **Differences found** · **Couldn't verify** (the page doesn't contain the card:
  paywall, a different version, a landing page, or the wrong link) · **Couldn't reach the source** · **No link in
  cite**. It reports differences; it doesn't decide that a card is fake. Read the source before accusing anyone.
- Dead or blocked links fall back to the Wayback Machine's copy. PDFs need PyMuPDF (`pip install pymupdf`) or
  `pdftotext` (`brew install poppler`); without them PDF sources show as couldn't reach.
- Links come from other people's docs, so the helper only fetches public web addresses (never your own Mac or
  local network), caps each page at 8 MB and 15 s, and keeps nothing.

## Search my files

- **Set evidence folders…**: the folders to search, separated by `;` (e.g. `~/Downloads/Ryan Files; ~/Downloads/Caselist`).
  The first **Search my files…** asks for them. Subfolders are included; hidden folders, Word lock files (`~$…`) and
  symlinks are skipped.
- **Search my files…**: type words from a card's **tag, cite (author, year, source), block heading or file name**;
  every word must match. Whole-word matches rank first, real cards beat analytics, and the same card saved in several
  files shows once (with a copy count; the newest copy opens). ↑↓ moves, **Enter** opens the file in CardMirror and
  tries to jump to the card (if it can't, the toast names the card to look for). **⌘Enter** / **Open card only**
  saves just that card, formatting kept, to `~/Downloads/Cards/` and opens it, ready to copy into a speech doc.

The helper indexes in the background (about 13 s for 2,500 files the first time; later only changed files are read)
and search works while it runs. The index lives in `~/Library/Application Support/debate-uploader/evidence-index.json`
and leaves the helper's memory after 10 minutes without a search; the next search reads it back.
Tags are paragraphs in a Heading 4 style (including custom styles based on it). Tags typed as bold Normal text
aren't found.

## Updating

- Plugin: Settings → Plugins → **Update** on Debate Uploader (needs `__plugins('community-on')` still on).
- Helper: `cd ~/debate-uploader && git pull && launchctl kickstart -k gui/$(id -u)/debate-uploader`

## Home screen favorites

Hover a file under **Recent** on CardMirror's home screen and click the star to add it to **Favorites**, a list just
above Recent. Click a favorite to open it; click its star to remove it. Favorites stay after a file drops off Recent
(CardMirror keeps only the last 10). Opening one puts it back at the top of Recent and goes through CardMirror's
own open, so a moved or deleted file gets CardMirror's usual message. Favorites live in CardMirror's local storage
(`du-home-favorites`) and show in every CardMirror window. Only files under Recent can be starred, so open a file
once to add it. This is unofficial: CardMirror has no home-screen API, so a CardMirror update that reshapes the home
screen can hide the list until the plugin is updated. Your favorites stay saved.

## Quick switcher (⌘P)

**⌘P** (Ctrl+P on Windows), or **Quick switcher…** in the command palette (⌘⇧P), opens one search box over the
docs already open in this window. It only switches; it never opens a file (use Search my files or the home screen
for that).

- **Docs**: every doc open in the multi-doc workspace's slots, including ones stacked behind another doc in the
  same slot. Enter brings the doc up in its slot and puts you in it, the same as picking it from the slot's
  document menu.
- **Headings** in those docs: pockets, hats, blocks and card tags. Enter switches to that doc if it isn't the one
  you're in, puts the caret in the heading and scrolls to it.

A heading's doc name counts toward the match, so **main jainism** finds the Main hat in the Jainism file. Every word
you type has to match, and a heading needs at least one word of its own (typing just a doc's name lists that doc,
not every heading in it). Matches at the start of a word, and the whole phrase, rank first; on a tie this doc's
pockets, hats and blocks come first, then docs, then other docs' headings, then card tags. Each row shows its kind
and doc on the right. An empty box lists the open docs (this one first, then most recently used) and this doc's
outline. ↑↓ moves, Enter goes, Esc closes.

A doc that was already open when the plugin loaded (say, right after a plugin update) and has stayed behind another
doc since is listed by name; its headings show up once it has been on screen.

CardMirror binds ⌘P to **Insert Received Card (At Cursor)**, and a plugin's own shortcut can never take a key
CardMirror already uses. So the plugin catches ⌘P before CardMirror does. That card is still one keystroke away
with ⌘⌥P (at the end of the doc), the receive pill or the command palette. To give ⌘P back, turn off
**Open the quick switcher with ⌘P** in the plugin's settings; the switcher stays on ⌘⇧P. ⌘P typed in one of CardMirror's own text fields or dialogs (Settings, the shortcut recorder) is left to CardMirror. If ⌘P is pressed before any
plugin command has run since CardMirror started, the plugin presses ⌘⇧P for you so CardMirror connects it to the
helper. If you rebind the switcher in Settings → Keyboard shortcuts, that first ⌘P still opens it.

## Settings

- **Interface theme** (Settings → Plugins → Debate Uploader) changes the look of every plugin dialog:
  - **Standard** matches CardMirror.
  - **Sleek** is compact and monochrome, with hairline borders, a blurred backdrop, pill-style toggles and a
    black-or-white main button. It follows CardMirror's light and dark themes.
  - **Liquid** uses Lynx Theme Pro's LIQUID look: frosted glass panels, a bright top edge, the Tokyo Night colors
    and a glowing blue main button. It's always dark.

  Changing it restyles any open dialog right away.
- **Apply the theme to all of CardMirror** (off by default) extends Sleek or Liquid to CardMirror itself: the
  home screen (its tiles, file rows and file-type chips; Liquid's glass background), the ribbon (idle buttons go
  borderless, pressed ones keep their state), the sidebar, the status bar, scrollbars, and
  CardMirror's own menus and Settings window. Your document page keeps CardMirror's normal paper and ink. It applies
  as CardMirror starts and follows Settings changes within a second. This is unofficial: it restyles CardMirror's
  color variables and a few elements (`#ribbon`, `#status-bar`, `.pmd-nav-panel`, and since 0.11.1 its dialogs (Settings and the rest), their backdrops, menus, popovers and toasts, found from CardMirror's own styles), so a CardMirror update may
  undo parts of it until the plugin catches up. Turn it off, or set the theme to Standard, to undo it at once. (0.7.0's "Sleek interface" switch is now this dropdown; pick
  Sleek again if you had it on.)
- **Focus blur** (Ambient by default; Off, Ambient or Deep), after [Monocle](https://trymonocle.app/). Plugin
  dialogs and CardMirror's own dialogs blur what's behind them, with a faint grain, instead of only dimming it.
  Docs side by side are never blurred (since 0.15.0; 0.14.0 frosted the panes you weren't in). Ambient is a light
  blur (3.5 px) that keeps the shape of the page; Deep is Monocle's look (12.5 px, a little more saturation,
  slightly dimmed in dark mode).
- **Motion** (always on, off under the system's or CardMirror's reduce-motion setting): dialogs and their blur fade
  and rise in instead of appearing in one frame, menus and popovers drop in, and plugin dialogs fade out when they
  close. Jumping to a heading (a click or Enter / ↑↓ in the outline, a heading in the quick switcher, Go to card in
  Card Check) glides the last half screen instead of snapping. The scroll still lands exactly where CardMirror puts
  it; only the drawn page slides home, and any wheel, click or key ends the slide at once.
- **Open the quick switcher with ⌘P** (on by default): see [Quick switcher](#quick-switcher-p). Off gives ⌘P
  back to CardMirror's Insert Received Card (At Cursor).
- **Open big files faster** (on by default): the first open of a `.docx` (nothing cached) parses with a faster XML
  reader and shows the first pages while CardMirror lays out the rest. Measured on real files (median of 5, headless
  Chrome, CardMirror 1.16.0): first card on screen for 30 MB of document text 1.70 s → 0.55 s, 20 MB 1.13 s → 0.45 s,
  small files 9-13% sooner. The document is fully editable a quarter sooner (1.71 s → 1.26 s on the 30 MB file).
  The reader builds exactly what CardMirror's own parser builds: checked on all 49,198 XML parts of 3,013 debate
  files, and saves of a fast-opened file match a normal open part for part. Anything it doesn't recognize goes to
  CardMirror's parser. How it works: the plugin runs a copy of CardMirror's own parser worker with the faster
  reader added. If a CardMirror update changes that worker, the feature turns itself off until the plugin is updated.
  The desktop app may not let the plugin read the worker script directly, so the helper reads it from inside
  `cardmirror.app` (nothing else). Saving takes as long as before: CardMirror does it in code a plugin can't reach.
- **Reopen big files faster** (on by default): CardMirror parses a `.docx` every time you open it, about 1 second
  for a 30 MB file. The plugin keeps the parsed result of the last 10 files over 512 KB, so reopening an unchanged
  file skips that parse. Measured on real files: 30 MB of document text 1.72 s → 0.75 s, 20 MB 1.14 s → 0.49 s,
  2 MB 0.41 s → 0.13 s. It survives restarts. The first open of a file, and saving, take as long as before. A
  changed file (or a new CardMirror version) is parsed fresh, and the result is identical to a normal open.
  **Clear the reopen-faster cache** empties it. Unofficial: it wraps how CardMirror talks to its parser worker.


CardMirror clears a plugin's saved settings at every launch when it was loaded from a file, so the helper keeps a
copy in `~/Library/Application Support/debate-uploader/prefs.json` (send doc folder, last room, caselist team,
Tabroom email; never passwords) and the plugin restores it before each command.

## Troubleshooting

- "Uploader helper isn't running" → `launchctl kickstart gui/$(id -u)/debate-uploader`
- Uninstall the helper: `launchctl bootout gui/$(id -u)/debate-uploader && rm ~/Library/LaunchAgents/com.debate-uploader.plist`
- Run the tests: `node --test`

## For the maintainer: how many people use it

```bash
npm run stats
```

Shows how many times each release's `plugin.js` was downloaded. CardMirror downloads it on every install and
update, so this counts installs + updates, not people. The plugin and helper send nothing anywhere to be counted.
