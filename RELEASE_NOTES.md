# Torus 1.0.36 (16 December 2026)

- **Settings says which Claude sign-in you're on.** The Claude row in Status & Setup now reads "with the year-long sign-in, renew by …" or "with an ordinary sign-in, which expires", so you can see at a glance whether the year-long sign-in is in place, and the year-long sign-in page says so in as many words.

# Torus 1.0.35 (16 December 2026)

- **Claude's sign-in page shows its link again.** Claude now sends people to claude.ai to sign in rather than claude.com, and the Torus only recognised the old address, so the sign-in page sat on "preparing its sign-in page" with no link. It finds the new address, and keeps refreshing until the link appears.

# Torus 1.0.34 (16 December 2026)

- **Upgrade from inside the Torus.** Settings → Status & Setup checks GitHub once a day and offers **Upgrade** when a new release is out. It downloads the package, waits until no Twin is working, and swaps the application in place; your Twins, chats, Library and sign-ins stay. After this release you should not need to download and run the installer again.
- **Your year-long Claude sign-in survives a reinstall.** Removing the Torus used to delete it along with the Torus's settings, so a reinstall quietly fell back to an ordinary sign-in that expired days later. Remove now keeps it with your data, and the next install puts it back.
- **A stuck sign-in ends.** If Claude or Codex never shows its sign-in link, the page now says so after 45 seconds instead of "preparing" forever, and Reconnect Claude takes you to the year-long sign-in page rather than back to the stuck one.
- **See every room at a glance.** The top bar shows a pill for each room used in the last day: a working room shows its time and a bar filling toward its turn limit; a room whose Twin answered, or failed, while you were elsewhere gets a green or red outline, and its browser tab's icon turns the same colour.
- **Chats are faster.** Rooms open and refresh several times faster on a large history, and a second Enter while a message is sending no longer sends it twice.
- **Argument maps.** A Library note can carry an argument map: the claims it makes, what rests on what, and what attacks what. **Arguments** on a note has your automation Twin build one (it checks the map's quotes against the note before saving it); **Map** draws it; the ▾ beside Map offers **Regenerate**, keeping any claims in your own voice.
- **Choose the automation model.** Settings → Automation can now name the model the default Twin uses for enrichment and its scheduled routines, instead of always following his last chat.
- **Pages use the window you give them.** Pages now widen with your browser window, keeping a margin, instead of sitting in a fixed column.
- **A quieter Library inbox.** Failure notices (a blocked scheduled task, a Bot that could not file) arrive as notices in your rooms and on the Schedule page instead of as Library notes, and only email you send yourself to the capture address becomes a note.
- **Gemini.** Long notes go to Gemini in parts instead of being refused; its context gauge reads against the 512K it can actually use before compacting; scheduled Gemini work is told it has no tools, so it no longer fails reaching for one; room permissions can be granted per project from the Review page.
- **Smaller fixes.** Italics inside bold render in rooms; Claude room sessions no longer compact at a third of their window; Check limits reads Gemini's real limits.

# Torus 1.0.33 (9 December 2026)

- **A Claude Code update can't hide your Claude models any more.** Claude Code 2.1.339 changed how it lists its models, and the Torus stopped finding Fable, Opus and the rest: the re-orient menu offered only other vendors' models, and rooms refused to answer. The Torus now works out the Claude models another way when the usual list can't be read, and a room keeps the model it's on even if the menu briefly loses it.
- **A re-orient that fails leaves the room working.** If moving a Twin to a new model fails partway, he goes back to the session he was on, on the model he was on, and the room says so.
- **"Claude Code not installed" after an update.** A freshly updated Claude Code can be slow to answer the first time it's asked its version. Settings now says it was found but didn't answer, offers Recheck, and asks again within half a minute instead of ten.
- **Check limits.** Settings → Harnesses has a **Check limits** button. It makes one short call on each model that has its own usage limit (Fable and Opus, Astra and Sol, Neon and Carbon), for every signed-in account at once, and shows for each whether it's clear, how much of each window is used, and when a limit resets. It works from the paired phone too.
- **Codex usage limits are recognised again.** Codex changed the wording of its limit message, so a Twin at his ChatGPT limit showed the raw message with Check Setup. It now reads as a usage limit again, with **Switch model** and the time it resets.
- **Settings is shorter.** After the first day, Get started becomes **Status & Setup** (the setup checks, Health, Log and Restart in one place), followed by Human, Twins and Harnesses. Usage, projects and automation stay under Advanced.
- **Gemini on the Mac.** A Twin can now run on Google's Gemini through the Antigravity app (agy), alongside Claude and ChatGPT: Settings installs it, checks its sign-in, updates it, and counts its use. Windows comes later.
- **Smaller fixes.** The paired phone can dismiss notices; Re-provision's preview says what it will really change; a Twin whose reasoning is silent for a while is no longer mistaken for a stuck one.

# Torus 1.0.32 (30 November 2026)

- **Claude's year-long sign-in is easier to reach and can't get stuck.** While none is saved, Settings shows **Year-long sign-in** beside Claude. If the sign-in window doesn't appear, the page shows the exact line to paste into Command Prompt (Windows) or Terminal (Mac), with a Copy button.
- **Scheduled work stays quiet.** A finished scheduled request no longer pops up in your rooms. Its answer is filed on a **Scheduled / Results** shelf instead of your inbox, and the schedule page lists it. Reminders and failed runs still alert you.
- **Connection trouble says so.** When a Twin can't reach OpenAI or Anthropic before its turn even starts, the room now says it's the network and suggests turning Wi-Fi off and on, instead of sending you to Setup.
- **Claude Code updates itself where it can.** When Claude Code is installed both on its own and inside an editor such as VS Code, the Torus now uses the standalone copy, which it can update for you.

# Torus 1.0.31 (20 November 2026)

A security pass, from an automated review of every part of the Torus the outside world can reach.

- **Links can't reach inside your network.** Fetching a page, reading a source, attaching a file from a link and pulling images out of articles or email now refuse addresses on your own computer, your home network and your tailnet, and check every redirect, not just the first address. Very large downloads are cut off as they arrive.
- **Images can't act as you.** An SVG image, attached or arriving by email, can no longer run script when opened, and pages written by a Twin run in a sealed-off space without your sign-in.
- **Grok Bots get a tighter set of tools.** A Bot can attach files only by link, never from your computer, and schedules or changes only its own Twin's tasks. Adopting old Torus conversations is left to you. For everyone, attaching a file by path refuses the hidden folders where sign-ins are kept.
- **The ChatGPT sign-in is saved more carefully,** whole or not at all, so two Twins starting together can't damage it.
- **Stop says it heard you.** Pressing a room's Stop button now pulses at once, like Re-orient, and a second press is ignored while the turn winds down.

# Torus 1.0.30 (19 November 2026)

- **Grok Bots ask you about re-orienting themselves.** A Bot working from an old orientation is reminded on its own Torus answers, and asks you once at a natural pause. The reminder in your chat rooms now appears only after a week, or a hundred Torus calls, without one.

# Torus 1.0.29 (16 November 2026)

- **Settings reads like the rooms.** Statuses (the Setup checks, Automation's state, who sent an email) are plain words with a coloured dot; only buttons have outlines.
- **Telegram and X capture are under Advanced.** Email stays in view.
- **No repeated next step.** The banner above Get started no longer says what Get started already says; it appears only for the steps after.
- **One way to sign in to ChatGPT.** The old "Use this Mac's ChatGPT sign-in" button is gone: every Twin already shares the Torus's one sign-in.

# Torus 1.0.28 (16 November 2026)

- **One size for room controls.** Everything in a room's header and the bar under the composer, attachments included, is now the same height, a little smaller than before. **Turn limit** fits its words.
- **The effort picker is a Torus menu.** Pressing the model and effort control opens a menu like Re-orient's and Roster's, titled *Reasoning effort*, with a line on what it means, in place of the browser's plain list.

# Torus 1.0.27 (16 November 2026)

The first release with a version number, from a clean install on a new Apple-silicon Mac. Builds before this one were named by code fingerprint; from here on it's 1.0.27, 1.0.28 and so on, and the fingerprint shows beside the number in Settings.

- **Installing on a current Mac.** macOS no longer lets you right-click → Open an unsigned installer. The download page and README now give the way that works: press **Done**, then **Open Anyway** in System Settings → Privacy & Security.
- **Twins wake with an older Claude Code.** A Claude Code a few months old reports the Torus's tools as still connecting when a Twin starts, and the Torus took that as a failure. It no longer does, and the advice it gives on a real failure no longer quotes a Terminal command.
- **Get started says when your AI is out of date**, with an **Update** button, including a Claude Code or Codex you had before the Torus.
- **Install-Buddy's first link opens the Create a Twin form** itself, not the Settings page.
- **The model menu no longer lists a model twice**, once usable and once greyed as needing an update.
- **Rooms are easier to read.** Buttons have outlines and statuses don't: turn numbers and delivery are plain words, delivery with a coloured dot, and a Twin's state under the composer is a dot in his colour. The model and its effort are one control at one size. One kind of chevron everywhere. The paging buttons are one control, **Turn limit** says what it is, and Stop only appears while there's something to stop.

# Changes since build 2d54d28 (16 November 2026)

- **Git is no longer needed.** Clean installs on Windows and on a Mac without Apple's developer tools ran Claude Code and Codex Twins with no git at all, so Get started no longer asks for it. Settings still notes whether it's there, for programming work.
- **A closed alert stays closed for half an hour.** A room alert you dismiss no longer comes back minutes later; it can return after 30 minutes, and only if it's still true. Grok Bot alerts no longer count every call the Bot makes as a new alert.
- **Orientation names the identity file plainly**, as AGENTS/CLAUDE: Codex reads AGENTS.md and Claude reads CLAUDE.md, and they are one file.

# Changes since build 622a3de (16 November 2026)

From a clean install on an Intel Mac.

- **Creating a Twin works on a Mac whose AI the Torus installed.** The form said no AI was installed and refused, because on a Mac it only looked for the apps in Applications. It now finds Claude Code and Codex where the Torus installs them.
- **The Claude code is accepted even when it was copied across two lines.** Claude prints it wrapped to its window, so the copy can carry a line break or a space; the Torus now takes those out.
- **The sign-in window is called the sign-in window.** It was "the black window", which it isn't on a Mac. The drawing shows a plain window, and the middle code is marked "if asked", since Claude often finishes by itself.

# Changes since build e1ba5bc (15 November 2026)

- **Signing in to ChatGPT from Get started works for a Twin who doesn't have Codex on yet.** It used to stop on "No such Twin harness"; the sign-in now goes through and switches Codex on for that Twin.
- **Upgrading says what it's doing.** The installer now reports when it is checking the download and copying the new version, instead of sitting quietly for most of a minute.

# Changes since build da0b4b1 (15 November 2026)

From another clean Windows install. It upgrades in place and keeps your data, Twins, memory, chats and sign-ins.

- **One ChatGPT sign-in for every Twin.** Sign in to ChatGPT once and every Twin that runs Codex uses it, including ones you create later. The Torus keeps every Twin on that one sign-in as ChatGPT renews it, so they no longer fall out of sign-in together after a week or so. A Twin you deliberately signed in to a different ChatGPT account keeps it.
- **Codex switches on when you sign in.** A Twin created before Codex was installed gets it when you sign in, and so does any Twin set to All harnesses. Switching Codex on by hand no longer refuses for want of a sign-in.
- **The model menu finds an AI installed after the Torus started**, without pressing Recheck. Before, a fresh install could show an old, short list until you did.
- **Clearer Codex sign-in.** The one-time code page explains that you sign in to your ChatGPT account first and enter the code as the last step.
- **Get started** names the two AIs plainly, Claude Code and ChatGPT Codex, and says Sign in for Codex until it really is signed in.
- **Deleting a Twin archives his own chat room**, instead of leaving a room in the list that nobody answers.
- **Installing an AI** now says "Page will update when complete", with no Recheck to press.

# Changes since build c337427 (15 November 2026)

- **What to expect when signing in to Claude.** Signing in meets three different codes in a row. The sign-in page now shows them in order with a small drawing each: six digits by email for Claude's page, a long code from Claude's page for the black sign-in window, and the code starting sk-ant- for the Torus.
- **After signing in, the Torus moves you on**, to Install-Buddy's chat when he's waiting for you, instead of leaving you on a page that only says ready.
- **The download unpacks to a folder called Torus-Installer**, so the folder you open is named for what it is.

# Changes since build 9bdfcef (14 November 2026)

- **The Claude sign-in window now opens on Windows.** Pressing Open on the Claude sign-in page used to start the window out of sight, so nothing seemed to happen. It now appears on your desktop. If your computer refuses, the page offers the same sign-in as a file to open yourself.
- **The download table says what to do with each file:** on Windows, Extract All rather than Open file; on a Mac, unpack and open the installer.

# Changes since build d3fc051 (14 November 2026)

From a second round of test installs on a fresh Windows computer. It upgrades in place and keeps your data, Twins, memory, chats and sign-ins.

- **One Claude sign-in for every Twin.** Sign in to Claude once, on its own page in Settings, and every Twin uses it, including ones you create later. It lasts a year, and the page tells you when to renew. Before, each new Twin needed a sign-in of its own and failed its first message without one.
- **Settings opens with Get started.** One row for each AI, with a plain status and one button for the next step, and Git shown only on Windows when Claude Code needs it. Once you're set up it shrinks to one line. Everything technical (the full checks, harnesses, usage, projects, automation and schedules) is folded under **Advanced** at the bottom.
- **Installing your AI talks to you.** The Install button answers the click at once, and the page moves on by itself when the installer finishes, straight to signing in. Nothing asks you to press Recheck.
- **A new Twin opens in a chat.** Creating a Twin takes you into a room with it, named after it, ready for your first message. Install-Buddy links straight to the Create a Twin form.
- **Signing in for the first time says so**, rather than asking you to "reconnect".
- **Windows download:** the README and the installer now steer you past the browser's "Open file", which only looks inside the zip, to Extract All.

If you already signed in to Claude for each Twin, nothing breaks; signing in once on the new page simply covers them all.

# Changes since build 9c693a2 (13 November 2026)

A small update from a test install on a fresh Windows computer. It upgrades in place the same way as below.

- **No terminal needed for your AI.** The Setup page now has an **Install Codex** button beside **Install Claude Code**, so whichever plan you have, Claude or ChatGPT, the Torus installs the AI for you and you sign in with a button. The README now says so up front, and keeps the manual steps in a fallback section near the end.
- **A clearer Setup card.** The Install button now stands where "missing" used to be, Sign in appears once, both look like buttons rather than warnings, and each AI's row talks only about that AI.
- **The installer shows its progress.** Each stage gets its own line, with dots while it waits for the Torus to start, instead of a silent cursor that looked like a hang.
- **The installer no longer contradicts itself** by saying "No folder to choose" straight after asking where your data should live.

# Changes since build 50c6e81 (3 November 2026)

This is a cumulative update for Windows 10/11, Apple-silicon Macs and Intel Macs. It upgrades in place and keeps your data, Twins, memory, chats and sign-ins. You can go straight to it from 50c6e81 or any earlier build; changes from earlier builds are listed further down and are included. A fresh installation needs nothing from this section: follow the package README.

Something wrong or confusing? [Open an issue](https://github.com/harrybuck/torus-core/issues/new) and say what you did and what you saw.

## How to upgrade

1. Let any running Twin replies finish. The installer stops the Torus for a minute while it upgrades.
2. **Windows:** download the Windows zip, right-click it and choose **Extract All**, then run **install.cmd** from the extracted folder (it may show simply as **install**). **Mac:** download the archive for your Mac (Apple silicon or Intel), unpack it, and open **Install Torus.command**. This is still an unsigned beta; the package README explains the operating system's opening prompts.
3. The installer should say it found your Torus and will **upgrade** it. If it offers a fresh installation instead, stop and tell us.
4. Keep the window open until it says **Torus upgraded from … to …**, then refresh your usual page.

If you use Grok Bots, re-orient each Bot once after upgrading, so it picks up the new standing rules.

## What you will notice

### Chats

- **Pictures of any size up to the 8 MB limit now send.** A photo over about 3 MB used to fail with "Maximum call stack size exceeded".
- **Re-orient answers the click at once.** The button changes to **Starting…** while the Torus prepares the new session, and a second press does nothing, so an impatient double-click cannot start two orientations.

### Capture and the Library

- **Capture stays put.** After you capture something, the page comes back empty and ready for the next one, with a confirmation at the top, instead of opening the new note. Your phone's share sheet works as before.
- **Library and Capture tabs have their own icon**, a cracked lens, so they are easy to tell from Chats.
- **Tab icons show on dark tab bars.** Both icons now sit on a small white tile. On the page itself, the Torus logo is bare ink on a light page and the tile on a dark one.

### Your Twins

- **Twins are told to look in the Torus before asking.** When you mention something specific a Twin doesn't recognise, such as a name, a book or an earlier decision, its standing rules now say to search your Library and past conversations before asking which one you mean.

### Grok Bots

- **Far fewer false "hasn't filed" warnings.** Grok runs background checks for each Bot that talk to the Torus without saying anything to you. Those checks now close themselves off, and the warning you see counts only work that changed something, not lookups.
- **A re-orient refreshes the Bot's saved rules**, so new rules last through a long chat instead of fading at the next compaction.

# Changes in build 50c6e81, since build 401d926 (23 October 2026)

This is a cumulative update for Windows 10/11, Apple-silicon Macs and Intel Macs. It upgrades in place and keeps your data, Twins, memory, chats and sign-ins. You can go straight to it from 401d926 or any earlier build; changes from earlier builds are listed further down and are included. A fresh installation needs nothing from this section: follow the package README.

## How to upgrade

1. Let any running Twin replies finish. The installer stops the Torus for a minute while it upgrades.
2. **Windows:** download the Windows zip, right-click it and choose **Extract All**, then run **install.cmd** from the extracted folder (it may show simply as **install**). **Mac:** download the archive for your Mac (Apple silicon or Intel), unpack it, and open **Install Torus.command**. This is still an unsigned beta; the package README explains the operating system's opening prompts.
3. The installer should say it found your Torus and will **upgrade** it. If it offers a fresh installation instead, stop and tell us.
4. Keep the window open until it says **Torus upgraded from … to …**, then refresh your usual page.

Nothing needs to be set up again. Your Twins pick up the new commands and skills at their next re-orient.

## What you will notice

### Your Twin can use Grok as well

- **Grok Bots are a new kind of Twin seat.** If you use the Grok Bot app, a Twin's page now has a **Grok Bots** section under Harnesses. **New Bot** makes one for one of the Twin's projects, and **1st prompt** gives you a single message to paste into Grok: the Bot connects itself to your Torus, saves its instructions and orients as your Twin. Each Bot has its own key, which you can revoke.
- **A Bot is your Twin, not a stranger.** It orients from the same memory, has the same Torus commands, and files every turn back into the Twin's memory, so what you discuss in Grok is remembered in his other rooms too.
- **Bots can read and post in your Twin's rooms**, address each other and other Twins, and answer messages left for them. A Bot that keeps working without filing its turns raises a reminder in your rooms after six hours.
- **Before a Bot re-orients, it is asked to file any turns not yet saved**, so the new orientation includes them.

### Email

- **Any mail provider works**, not just Gmail: on a Twin's page, choose **Own account** and enter the provider's IMAP and SMTP hosts and an app password (for Fastmail, `imap.fastmail.com` and `smtp.fastmail.com`).
- **A Twin can look through his own mailbox** when he needs to, for example for mail that arrived in another room. Looking marks nothing as read.
- **Word and Excel attachments open as text** for the Twin, as PDFs and text files already did.

### The Library

- **New skills for your Twin:** anchors and bridges (draw the ideas out of a note and connect them to your existing Ideas, one proposal at a time for your approval), link (both in one go), write (save part of a conversation as a note), research, council (five advisors on a decision) and quiz (a recall quiz on what you recently read), alongside the existing deep summary. Ask for them in plain words, such as "link this note" or "council this decision".
- **Ideas you approve are filed properly:** the idea, its source and your decision are recorded together, and the Twin remembers what you have approved and turned down when proposing the next ones.
- **Memory search shows where a hit came from** and lets the Twin open the full conversation, and a Twin can open a picture you sent in a chat when he needs to see it.

### Memory you can trust

- **A conversation that fails to save to memory now says so** in every room, with a **Retry** in Settings → Automation, instead of failing silently.
- **A long conversation that carries on after it was summarised is summarised again** once it has been quiet for an hour.
- **Older sessions kept in a shared Claude folder now save correctly.**

### Scheduled tasks

- **A task whose result fails a check is retried with the reason**, and a failed manual run is retried before its next scheduled time, instead of waiting a day.

### Rooms

- **Twins can reach each other without a shared room.** A Twin addressed from elsewhere is woken in his own main room, and the message says who wrote.

# Changes in build 401d926, since build 455bf76 (8 October 2026)

This is a cumulative update for Windows 10/11, Apple-silicon Macs and Intel Macs. It upgrades in place and keeps your data, Twins, memory, chats and sign-ins. You can go straight to it from 455bf76 or any earlier build; if you are coming from before 455bf76, its changes are listed further down and are included.

## How to upgrade

1. Let any running Twin replies finish. The installer stops the Torus for a minute while it upgrades.
2. **Windows:** download the Windows zip, right-click it and choose **Extract All**, then run **install.cmd** from the extracted folder (it may show simply as **install**). **Mac:** download the archive for your Mac (Apple silicon or Intel), unpack it, and open **Install Torus.command**. This is still an unsigned beta; the package README explains the operating system's opening prompts.
3. The installer should say it found your Torus and will **upgrade** it. It should not ask you to create a Twin or choose a data folder. If it offers a fresh installation, stop and tell us.
4. Keep the window open until it says **Torus upgraded from … to …**. Your browser or phone may disconnect while the Torus restarts.
5. Refresh your usual page. Everything should be where you left it. If a Twin's sign-in has expired, Settings shows a red **Sign in** pill that takes you straight to reconnecting it.

Nothing needs to be set up again after this upgrade. The one-time enrichment fix described for 455bf76 is no longer needed: background work now simply uses your Twin's own working chat setup (see below).

## What you will notice

### Scheduled tasks no longer interrupt your chat

- **A scheduled request now runs in its own room.** The first time one of a Twin's tasks comes due, the Torus creates a room called, for example, **TUUNBAQ SCHEDULED**. The task runs there as a real turn, with the Twin's full tools and memory, so he still remembers doing it. Your own conversation is no longer interrupted.
- **The result arrives as a Library note and an alert.** The Twin's reply is filed in the Library Inbox, titled with the task and date. A lingering alert appears in that Twin's rooms, **"⏰ … finished. Open note"**, until you open the note or dismiss it. A run that fails shows a red alert with the reason instead.
- **Reminders no longer wake the Twin.** A reminder-type task now simply shows its text as an alert.
- **Task times read normally**, for example "every 30 days" rather than "every 43200 minutes".

### Email goes to the right room

- **Replies to a Twin's email return to the room that sent it.** If your Twin emails you from one project's chat and you reply, your reply arrives in that same chat.
- **You choose where new email lands.** Each Twin's page in Settings has a **New mail goes to** choice under Email. The default is his most recently used room, which is how it worked before.

### Projects

- **Creating a project needs only a name.** Pick the Twin (skipped when you have only one) and, optionally, name its first chat; the suggestion is the Twin plus the project, such as "Tuunbaq Book2". The Torus creates the project's working folder itself. **Use an existing folder…** connects files you already have, without moving them.
- **Renaming a project** changes only its name; its files, chats and memory stay put.
- **A new project starts with everything the Twin already remembers.** Later conversations stay in the new project, and all of a Twin's projects automatically see brief updates from one another. This also applies to projects you already have, with nothing to configure. If you want a complete wall between two pieces of work, use two Twins.
- **Deleting a Twin now asks properly.** A separate page lists what will be removed and asks you to type the Twin's name. Previously the Delete button could act without asking.

### Chats

- **Every message shows its turn number** (TURN 529, for example). A Twin's reply carries the number of the turn it answers. Twins now see these numbers on new messages, so "what you said in turn 529" works for recent turns.
- **The Re-orient menu is clearer:** Model, Packet size (Small, Medium, Large, X-Large) and Context impact on separate labelled rows. A **Harness updates available** link appears only when an update is waiting.
- **The context warning** shows how many times the session has been compacted and suggests Re-orient, in calmer wording.
- **The model menu shows every model your installed Claude Code and Codex support.** Before, a restart could leave it showing an older Codex's list.

### Settings

- **Harness updates and Usage** are tidied into cards like the rest of Settings.
- **The Gmail app-password steps** are spelled out beside each Twin's email settings.

### Background work and memory

- **Background work uses your Twin's own working setup.** Memory summaries, Library enrichment and routines use the same model, harness and sign-in as that Twin's last successful chat. There is no separate background account to keep signed in. With one personal Twin this is automatic; with several, Settings has one **Default Twin for automation** choice for shared work.
- **This should fix enrichment on Codex-only computers** without any setting changes, and memory summaries no longer stall behind an expired background sign-in. If enrichment still fails after upgrading, check that **Default Twin for automation** (Settings → Automation) names the Twin you chat with.
- **A blocked memory job names the Twin** and links to Reconnect. Background runs never become part of a Twin's conversation memory.

### X-Digest (only if you use it)

- X-Digest recovers from temporary connection failures and processes large digests in saved batches, so a long backlog survives restarts.
- A faster X collector exists but is **off unless you add it**. Upgrading does not turn it on or change your X usage.

## Validation and limits

The application suite passed 914 tests with no failures (nine package-dependent tests are skipped in a developer run), and the memory engine's 127 checks passed. Each new behaviour in this build was also checked by deliberately breaking it and confirming a test failed. These changes were developed and run day to day on a Mac. The Windows package is built and verified file by file, but this build has not yet been run on a Windows computer by us, so Windows users are the first to try it there. This beta is not yet code-signed.

# Already in build 455bf76 (for anyone upgrading from 3484a77 or earlier)

## Fixes

- **Enrichment on Codex-only installations.** New automatic background choices use installed harnesses enabled for the Twins. Enrichment chooses a compatible personal Twin rather than permanently retaining Install-Buddy; memory processing and reflection use the same harness-selection rule. Explicit settings remain explicit.
- **Failed captures can be recovered without recapturing.** A missing harness executable is no longer mistaken for a missing note. Unavailable harnesses and sign-in failures hold affected jobs with an explanation instead of repeatedly trying or cancelling them. Settings validates the selected harness/Twin combination; model and Twin can be changed together before saving. Previously cancelled captures now have Retry controls.
- **New captures cannot inherit a deleted note's processing job.** Each new capture gets an independent identity. Retried deliveries still retain their existing receipt so they do not create duplicate notes.
- **Expired Codex usage readings no longer cause warnings.** After a usage window resets, its old percentage disappears from the warning and Harnesses heading until a fresh reading arrives.
- **Re-orient buttons agree while a turn is running.** The button in the context warning is disabled while the room is busy, just like the main Re-orient control.
- **Library headings match Chats.** Library title pills now use the same lighter label styling as Chats, with the constant prefix **TORUS LIBRARY - ** before the room or note title. The Library index keeps its short title; narrow screens hide the prefix to leave room for the title itself.

## New and changed

- **Read a source without adding it to the Library.** Twins have a read-only MCP tool using the same extractor as Library enrichment. They can read available YouTube transcripts, web articles, PDFs and text URLs, then discuss them with you without capturing and later deleting a note. Long sources are read in chunks. Missing or blocked captions remain an extraction failure, not a licence to invent a summary.
- **AI tool update notices and user-approved updates.** The Torus checks Claude Code and Codex releases daily, offers Check now, and shows version information and identified new-model announcements in Settings. Relevant chats get a brief Review/Later notice. You choose whether to install; supported updates wait for idle time and refresh the model catalogue afterward. Desktop/editor-bundled tools may require their application's updater. Announced models are not a guarantee of access on every account.
- **Quieter context reminders.** The large reminder lasts for one turn rather than remaining permanently visible. Claude gets the near-capacity reminder; Codex waits until at least two compactions have occurred, on the third approach to capacity. The normal context indicator remains available.
- **Restart Torus in Settings.** Settings → Status has a Restart Torus control with confirmation and browser recovery. Installed services supervise the restart, including on Windows. Running work is interrupted; a Torus restart does not restart Tailscale or fix network connectivity.
- **Incoming email can be pinned to a chosen private room.** An explicit per-Twin routing setting prevents mail from drifting into another project room. If that pinned room is closed or unavailable, delivery waits rather than going elsewhere. This release does not add a room-picker UI for that setting.

## How to upgrade, and what to expect

You can go straight from build 3484a77 or another earlier build to this release. Use the same computer and user account; do not uninstall the Torus or remove its data folder.

1. Let active Twin turns and other work finish. The installer stops the Torus briefly during the upgrade.
2. **Windows:** download the Windows zip, right-click it and choose **Extract All**, then run **install.cmd** from the extracted folder (it may appear simply as **install**). **Mac:** download the Apple-silicon or Intel archive for your computer, unpack it, and open **Install Torus.command**. This is still an unsigned beta; the package README explains the operating system's opening prompts.
3. The installer detects the existing Torus and says it will upgrade. It should not ask you to create new Twins or select a new data folder. Stop and report it if it unexpectedly offers a fresh installation.
4. Keep the installer window open until it reports **Torus upgraded from … to …** and the number of files checked before and after. The browser and phone may disconnect while the application restarts.
5. Reopen your usual bookmark or refresh the page. Your Twins, chats, Library and sign-ins remain. You do not need to repeat onboarding; a provider may still ask you to reconnect an expired sign-in. Retry any chat message that had already failed.

The upgrader refreshes application files, Twin tool wiring and Install-Buddy's generated instructions. It retains the previous application until the next upgrade and attempts to restore it if replacement fails. If an error appears, save the message and ask for help rather than deleting data or starting over.

**For Boro and other Codex-only installations with failed enrichment, the following setting correction and retries are still needed after upgrading.** Updating the application does not silently overwrite an old saved Claude choice.

## One-time recovery for older enrichment settings (not needed from the next build on)

An old saved Claude choice is not automatically overwritten: earlier versions did not record whether it was chosen by the user or written as a default.

1. Open Settings → Enrichment. On a Codex-only computer, choose an available Codex model and a Twin with Codex enabled, or choose Automatic for both fields.
2. Press Save changes.
3. Open Capture → Prior capture activity. Retry one cancelled or held note and check that it finishes, then retry the remaining affected notes. Keep the existing notes; there is no need to delete and recapture them.

If you already corrected these settings and successfully enriched a note, keep those working settings and retry only the remaining failed notes.

If upgrading from a build earlier than 3484a77, this also includes automatic separation from adopted old Obsidian folders, Copy me (Off/CC/BCC), copied-only email handling, and the corrected Library-search and Gmail app-password wording from that release.

## Published build validation and limits

The application suite passed 868 tests with zero failures (nine package-dependent tests were skipped in that run). All 18 deliberate breaks of the new background-selection and recovery rules were caught. Release packages are additionally checked during packaging. The Codex-only Windows scenario was covered by controlled fixtures; this is not a claim that the release has already run on Boro's computer. This beta is not yet code-signed.
