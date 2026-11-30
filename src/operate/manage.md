---
title: Control and maintain Misha
description: "Pause Misha, approve what it would send or start, change what it may do, check what it has done, and update or remove it."
prev: false
next:
  text: Troubleshooting
  link: /operate/troubleshooting
---

# Control and maintain Misha

Pause is the brake: until you resume, the clone stops replies, reactions and new work, except answers to your self-DM commands, and Misha tries to stop the workers it started. Misha still receives Slack events. Approvals are the everyday control: what the clone would send or start waits on Home for your OK. For a problem Misha shows you, see [Troubleshooting](/operate/troubleshooting).

## Pause Misha {#pause}

The window's sidebar, **Settings › What I think with**, the menu bar's Misha menu and your self-DM all set the same pause:

| Change | In the window | In Slack | Setup tool |
| --- | --- | --- | --- |
| Pause Misha. | Sidebar › **Pause Misha**<br>Settings › What I think with › **Pause Misha** | `pause`<br>You, in your self-DM | `misha_pause` |
| Resume Misha. | Sidebar › **Resume Misha**<br>Settings › What I think with › **Resume Misha**<br>Home › I'm paused. › **Resume** | `resume`<br>You, in your self-DM | `misha_resume` |

While Misha is paused:

- The answer being written is cancelled. The clone answers only your self-DM commands, such as `settings` and `resume`, and posts nothing else in Slack. Workers of the clone's work can't post.
- No new worker starts on the clone's work, and Misha tries to stop every worker on that work that still runs, including the workers those started. Home says how that went.
- Misha still receives and records Slack events, but an ordinary message it processes while paused isn't queued for the clone to catch up on; one captured during the pause and processed after you resume can be answered. A `hands off` you send in a thread while paused doesn't count, so send it again after you resume. Requests already queued before the pause continue once you resume.
- A worker the pause stopped doesn't start again on resume: the clone tells whoever asked, and you ask again to continue. What it changed stays in its worktree in `~/.misha/workers/worktrees`.
- Your own Claude Code and OpenCode sessions, and the workers they start, keep every Misha tool and keep posting.
- Something you already approved on Home waits and goes out when you resume. A message already on its way to Slack may still land.
- The pause survives quitting: Misha starts paused and, once it runs, tries again to stop any worker on the clone's work still running.

Pause is all or nothing. To keep the clone out of one channel or thread, see [What it listens to](/use/make-it-yours#listens).

Home's card says "I'm paused." and how the stop is going:

| Home says | What it means | What to do |
| --- | --- | --- |
| "I'm stopping my workers and start no new ones." | The stop is under way. The workers show under **Working on now** until they end. | Wait. |
| "I stopped my workers." | Every worker on the clone's work has ended: Misha counts one as stopped only once its processes are gone. | Nothing. |
| "I couldn't stop one of my workers (...)" | Misha couldn't confirm that this worker stopped. The card and a desktop notification name the run by its id. | Keep Misha paused. The window doesn't show which process belongs to the run, so [ask for help](/operate/troubleshooting#asking-for-help) with the run id rather than quitting a process that only looks like it. |
| "I couldn't stop my workers, so they may still run; my log says why." | The stop failed as a whole. | Keep Misha paused. Quit and open Misha again, which starts paused and tries the stop again. If workers are still listed under **Working on now**, [ask for help](/operate/troubleshooting#asking-for-help). |

These lines show only while the paused card is the one on top. "Something's wrong on my side." and "I can't hear Slack." take its place, and the pause stays in force under them ([which card Home shows](/operate/troubleshooting#which-card)). Either way **Working on now** is the check: once it lists no worker, none of the clone's workers is running.

Pause can't reach what has left your Mac. A posted message, a merged pull request, an edited ticket or a dev deploy stays as it is, and a build or CI run a worker started may still finish. To correct something in public, write there yourself.

### Pause, close, quit or disconnect {#pause-close-quit}

| You | The clone | Workers | Slack messages |
| --- | --- | --- | --- |
| Pause | Answers only your self-DM commands | Misha tries to stop the clone's (check Home); none start on its work. Your own sessions' workers keep running | Received, but one processed while paused isn't queued for the clone; requests queued before the pause continue on resume |
| Close the window | Keeps answering: Misha stays in the menu bar | Keep running | Taken in as usual |
| Quit Misha | Stops | Keep running: they are separate processes | Not taken in. While the browser runs, the extension queues up to 2,000 until Misha takes them in again |
| Close Slack or the browser | Hears nothing and answers nothing | Keep running; their Slack posts fail | Not captured; see [Troubleshooting](/operate/troubleshooting#slack-unheard) |

To stop the clone's work, pause and wait until none of its workers is listed under **Working on now**. Quit after that, not instead: quitting alone leaves the workers running.

## Approve what goes out {#approvals}

While **Settings › Require my approval** holds them ([Make it yours](/use/make-it-yours#approvals)), the clone's replies, reactions, files, edits and notes to you, and the work it would start, wait on Home under **Waiting for your OK** ("Nothing here happens until you say so."). Misha shows no notification for these: the menu bar's Misha menu shows "Waiting for your OK" with a count, and clicking it opens Home.

Each card asks a question, such as "Reply to Emma Lee in #shop-backend?" or "Start work for Emma Lee in #shop-backend?", and shows what would go out, word for word, or the brief the worker would get, as written. In what would go out, the card draws code spans and blocks, lines in italics, mentions of people it knows by name, and the links Misha writes, with a link's address beside its label. The clone's marker at the start of a text, such as `:misha:`, shows as its icon when it is one of the icons **Settings** offers, and as its emoji code otherwise. Other emoji codes, bold and channel mentions show as written. A text that goes as plain text is marked "As plain text" and shows as written. Above it, each message the card answers has **Open in Slack**. While Misha still holds the message, the card shows its text: under "Max Becker wrote" when someone other than the person the card names wrote it, followed by a line such as "and one file" when it shares files, and with a credential Misha recognises shown as "[redacted]". For a message Misha no longer holds, or one with no text, such as files alone, **Show message** reads it from Slack instead. A reply to your own message in your self-DM has no question: the card is headed "You wrote in your self-DM" and shows the clone's answer under **My reply**. A **Thread moved on** pill means someone wrote in the thread after the clone read it.

- **Approve** lets it go. Approved work starts its workers, which don't ask again; stopping that work stops all of them.
- **Decline** drops it: nothing goes out and no work starts. The clone learns you declined, except for Misha's own reaction that shows it's on something, or its removal: the clone hears of that decision only with a note you add.
- **Ask for changes**, on something the clone wrote, sends your note and the clone writes it again.
- **Decline all** declines everything waiting at that moment, after asking first.
- **Dismiss** clears a card that has ended, such as one that says "Not everything went out."

What a card shows is what the click approves. If what the clone would send changed after it asked you, Approve is disabled and the card says so; decline it or ask for changes.

## Change what Misha may do {#scope}

**Channels I watch**, **Who may ask me for work**, **Who I ignore**, **Repositories** with **May merge** and **Require my approval** are on **Settings**; the services the clone and workers may use are added and removed in the **Catalogue** on **Extensions**. [Make it yours](/use/make-it-yours) walks through them and [Settings and commands](/reference/settings) lists every surface.

Changing who may ask for work or where workers may merge doesn't stop workers already running: after **Stop allowing**, a worker already running for that person keeps running, and **May merge** is an instruction the clone passes on, not a lock ([when a change takes effect](/reference/settings#when-changes-apply)). To halt work under way, pause.

A connector you add or remove counts for the clone, its workers and your own Claude Code and OpenCode sessions, wherever Misha supplies it. Removing one refuses its next tool call, even in a session already running, and undoes nothing already done. Restart open agent sessions to drop its tools, skills and hooks from them.

## See what Misha has done {#activity}

Home shows, top to bottom:

- **The status card**: "I'm listening in Slack.", "I'm connecting to Slack." while Misha connects, or the problem that stops the clone ([Troubleshooting](/operate/troubleshooting)).
- **Needs you**, only when something does: a connector that needs you to sign in, or to sign in again (with its sign-in button or **Open Extensions**), a setup Misha couldn't finish in Claude Code or OpenCode, work folders Misha left in place, and paths its last cleanup left.
- **Waiting for your OK**, while anything waits ([above](#approvals)).
- **Working on now**: each answer being written and each worker, with who asked, where and for how long, and each attempt to answer a message that failed ([what a failed attempt says](/operate/troubleshooting#attempt-failed)).
- **Recently**: newest first, what Misha posted, edited, shared and reacted to in Slack, and what it decided without posting, such as "Let a message in #shop-backend be." **Open in Slack** opens a row's message in your browser, **Show message** reads it from Slack, and **Load more** shows older rows.

"I left a work folder in place" lists, under **Which folders, and why**, a work folder's full path and why Misha kept it. Misha removes only a worktree that is exactly as it made it and a scratch folder that is empty, once no worker may still be using them. Changed files, ignored files and commits keep a worktree, even after a push. Keep what you need, then remove the folder yourself.

A post Slack hasn't confirmed carries a pill: **Sending**, **Not confirmed** when Misha can't tell whether it arrived, or **Didn't go out** ([what to do](/operate/troubleshooting#send-not-confirmed)). Recently comes from two records in Misha's database:

| Record | Deleted after |
| --- | --- |
| How the clone closed each message it considered: replied, reacted, let it be, stayed out or failed. | 30 days |
| The record of every post, edit, upload and reaction the clone and its workers made in Slack. | No age limit |

The post record covers Slack only. Commands, pushes and ticket edits aren't in it: check those in GitHub, Jira and the other services, and in the workers' logs in `~/.misha/workers/logs`. It is a provenance record in a local database you can change, not a tamper-proof audit log. [Privacy and security](/privacy) covers what is stored where.

When something goes wrong, Misha's app keeps a log in `~/.misha/logs`, one file per start, named after the time it started, so the newest sorts last. Each file holds what the app printed while it ran, errors and their details included. At each start, Misha tries to delete its log files last written more than 7 days ago. It deletes only a plain file whose name matches its log names, such as `app-2026-11-29T08-15-02-123Z.log`, so a log you renamed to another such name can go too. A link or a file with any other name stays, and so does a file it can't delete, with the reason in the new log. Nothing limits a file's size. Claude Code's own output is not in it, and a worker's output is in that worker's log instead. The log stays on your Mac and Misha sends it nowhere. It can hold excerpts of your messages and of what a program printed, so read it before you share it.

## Updates {#updates}

Misha updates itself from its [GitHub releases](https://github.com/dumdummisha/desktop-downloads/releases). When it starts and each time the Mac wakes from sleep, with no other schedule, it reads a small update file on dumdummisha.ai that names the current release. A newer release downloads in the background, and once it's ready the menu bar's Misha menu shows one line, **Restart to update Misha**, followed by the release in parentheses. The line shows whatever else the menu says, even before you've activated an invite.

- Click **Restart to update Misha** to restart once, on the new version.
- Or carry on. **Quit Misha** quits and doesn't open Misha again; the downloaded update installs after Misha quits, ready for the next time you open it.

A check that fails changes nothing, and Misha checks again at its next start or wake. Each update replaces the whole app. There are no update channels, and a version can't be pinned or rolled back. Your data in `~/.misha` stays.

After an update, a Claude Code or OpenCode session that was already open says "Misha was updated. Restart this Claude Code or OpenCode session." Restart that session so it loads the new version. If the app on disk changes while Misha runs, Misha says "Misha was updated. Quit Misha and open it again." ([Troubleshooting](/operate/troubleshooting#updated)).

When a newer build starts, it brings misha-core, the bundled Misha extension and the connectors you added into line in each installed runtime, even when their version hasn't changed; adding or removing a connector does the same. Anything already where it writes, such as an agent file or your own edit of an earlier version, is first moved into `~/.misha/overwritten`, which keeps the newest 10 batches. Its database changes go forward only: an older build refuses a database a newer build has upgraded and says "Your Misha data was saved by a newer Misha. Install the latest Misha, then open it again.", so going back to an older build with the same data doesn't work.

Misha Browser comes with the app and is loaded unpacked from the folder Misha shows, with no Chrome Web Store listing. If the extension and the app disagree after an update, Misha says which parts can't connect and what to do ([The browser bridge cannot be used](/operate/troubleshooting#bridge-versions)).

## Remove Misha {#remove}

Choose **Uninstall Misha…** in the menu bar's Misha menu, or at the end of **Settings** in Misha's window ("Removes me and what I added to this Mac. I ask first and show what I'll remove."). Both start the same uninstall with the same dialogs, and choosing it again while one runs only brings Misha forward. The menu bar item is there before you've activated an invite too. You don't need to quit your Claude Code or OpenCode sessions, close the browser or stop workers first: Misha stops its own programs and workers itself, and the refusal table and the paragraph on a stop partway, below, say what to do in the rare case it can't.

Before you start, keep what you want. Workers change code in `~/.misha/workers/worktrees`, which may hold work you haven't pushed, and work without a repository leaves its files in `~/.misha/workers/scratch`. The uninstall keeps a work folder that may hold unsaved work, but copy out what you want first. The post record is in `~/.misha/misha.db`.

1. **Confirm.** "Uninstall Misha?" says that Misha stops all its work, your workers included, removes what it added to Claude Code, OpenCode and your browsers (those it finds on this Mac), deletes its files and moves Misha.app to the Trash, and that what it added that you changed since, and work you haven't saved, stay. Tick **Keep Misha's database** to keep `misha.db`. Nothing changes until you click **Uninstall**.
2. **Misha checks that it can go through.** It pauses and stops every worker that is still running, yours included, when it can verify the worker. If something stops it, "Misha isn't uninstalled" says what to do, one line per reason, and nothing Misha installed has been removed. Do what it says, then choose **Uninstall Misha…** again (the table below). The uninstall never resumes Misha by itself: when it has paused Misha, the dialog says "Misha is paused." and offers **Resume Misha** beside **OK**.
3. **Misha removes itself.** It removes what it added to Claude Code, OpenCode and the shared skills folder where you haven't changed it, the Misha Browser helper's files when they are exactly as its installer wrote them, and turns **Open at login** off. It removes a downloaded update, asks macOS to forget the permissions you gave it and moves Misha.app to the Trash. Then it ends its own programs that are still running, such as the tool server an open Claude Code or OpenCode session started and Misha Browser's helper, and deletes the work folders nobody changed, the files in `~/.misha` it recognises by name, its logs included, and the database unless you kept it. Anything else left in `~/.misha` stays and is listed.
4. **Read the last window.** "Misha is uninstalled" lists only what is left for you to do, such as "Restart the Claude Code or OpenCode sessions you have open.", "If Misha Browser is still in a browser, remove it on that browser's Extensions page.", the work folders it left and the items that stayed. With nothing left, it says "Nothing is left for you to do." **Show the full list** opens a text file with everything removed, stopped and kept, which stays after Misha quits. Then Misha quits.

After an uninstall that finishes, once Misha has quit, it removes its folders in your Library folder (its support folder, caches and web storage) and its preferences. That step runs after the last window, so no window shows how it went; the full list names what it scheduled. If you reinstall Misha before it has run, the new install can lose its Library data.

| "Misha isn't uninstalled" says | Do this |
| --- | --- |
| "Misha is checking for or downloading an update, so it hasn't changed anything. Try again in a few minutes." | Wait a few minutes, then uninstall again. |
| A path, then that it is a link, a file where a folder belongs, not a plain file, outside the folders Misha can safely check, or couldn't be checked | Fix what it names, then uninstall again. |
| "Misha can't confirm that its worker ... has stopped." or "Misha can't read its list of workers." | Restart your Mac and uninstall again, moving `~/.misha/workers/runs.json` to the Trash first when the line asks you to. |
| "Misha couldn't stop its worker ..." | Restart your Mac, then uninstall again. |
| "Misha couldn't pause." or "Misha couldn't check which of its programs are running." | Uninstall again. If it says this again, Misha's log in `~/.misha/logs` says why. |

A browser still running Misha Browser, open sessions and running workers Misha can verify don't stop the uninstall. Misha Browser itself stays in each browser until you remove it on that browser's Extensions page; removing it there also deletes its queue of messages not yet handed to Misha.

The full list groups what Misha kept, each group with what to do:

| Group | Why it stays |
| --- | --- |
| Additions it kept | You changed a file or setting after Misha added it, it is still needed, or Claude Code or OpenCode isn't on this Mac. |
| Its notes of what it added | A folder Misha would have to work through is a link or otherwise unsafe, the shared skills couldn't be checked, or some notes were left once the rest was removed. |
| Native host files: delete them if you no longer use Misha Browser | The files aren't the ones the helper's installer writes for this installation. |
| Work folders: save the work, then `git worktree remove <path>` | A worktree with changed or ignored files or commits, a scratch folder with files in it, or any work folder while git isn't found or Misha couldn't read its settings. |
| Misha couldn't identify these | Something in `~/.misha` that Misha doesn't recognise, or a folder Misha couldn't list. |
| Misha's list of workers, kept since a record in it is not as Misha writes it | A record in it has an invalid run id or log path, or names a place outside Misha's worker folders, so Misha removes none of the files that record names. |
| Misha's invite and its pause, kept since the invite could not be removed | A reopened Misha would start paused. |
| Your database stays | You ticked **Keep Misha's database**. |
| Misha's copies of files it replaced: manifest.json names each original location; restore by hand | `~/.misha/overwritten`, your own files that the installers moved aside. |

The full list also says whether Misha asked macOS to forget its permissions, and names what it leaves in place because it is yours: your Claude Code sessions, Misha's included, OpenCode's session history, your connector sign-ins (revoke Misha's access in those accounts if you no longer want it) and the summaries of your sessions. What Misha posted in Slack stays.

If the uninstall stops partway, the window says "Misha couldn't finish uninstalling", names the step that didn't work and what to do. While Misha.app is still in place, open Misha and choose **Uninstall Misha…** again. Once it is in the Trash, put Misha back from the Trash, open it and choose **Uninstall Misha…** in its menu; restart your Mac first when the window says so. A failure before Misha starts removing anything says "Misha's uninstall failed": choose **Uninstall Misha…** again, and if it fails again, Misha's log in `~/.misha/logs` says why.

Some records live outside Misha and need their own clean-up. Claude Code and OpenCode keep the sessions they ran for the clone and its workers in their own data on your Mac, and switching the clone's runtime doesn't erase its earlier sessions. What the clone and its workers did in Slack, GitHub, Jira and other services stays there, and model providers keep records under your own accounts as [Privacy and security](/privacy) describes. The uninstall also doesn't revoke the OAuth grants you gave each service.
