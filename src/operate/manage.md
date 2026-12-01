---
title: Control and maintain Misha
description: "Pause Misha, approve what it would send or start, change what it may do, check what it has done, and update or remove it."
prev: false
next:
  text: Troubleshooting
  link: /operate/troubleshooting
---

# Control and maintain Misha

Pause is the brake: it stops the clone until you resume. Approvals are the everyday control: what the clone would send or start waits on Home for your OK. For a problem Misha shows you, see [Troubleshooting](/operate/troubleshooting).

## Pause Misha {#pause}

The window's sidebar, **Settings › What I think with**, the menu bar's Misha menu and your self-DM all set the same pause:

| Change | In the window | In Slack | Setup tool |
| --- | --- | --- | --- |
| Pause Misha. | Sidebar › **Pause Misha**<br>Settings › What I think with › **Pause Misha** | `pause`<br>You, in your self-DM | `misha_pause` |
| Resume Misha. | Sidebar › **Resume Misha**<br>Settings › What I think with › **Resume Misha**<br>Home › I'm paused. › **Resume** | `resume`<br>You, in your self-DM | `misha_resume` |

While Misha is paused:

- The clone cancels the answer it is writing and answers only your self-DM commands, such as `settings` and `resume`. Neither it nor its workers post anything else.
- No worker starts on the clone's work, and Misha tries to stop those running, including the workers they started.
- Slack events are still received, but a message Misha processes during the pause isn't kept for later; one it processes after you resume can be answered, and requests queued before the pause continue. A `hands off` sent during the pause doesn't count; send it again after you resume.
- A stopped worker doesn't restart: the clone tells whoever asked, and they ask again. Its changes stay in `~/.misha/workers/worktrees`.
- Your own Claude Code and OpenCode sessions and their workers keep every Misha tool and keep posting.
- What you approved on Home goes out on resume. A message already on its way to Slack may still land.
- The pause survives quitting: Misha starts paused and tries the stop again.

Pause is all or nothing. To keep the clone out of one channel or thread, see [What it listens to](/use/make-it-yours#listens).

Home's card says "I'm paused." and how the stop is going:

| Home says | What it means | What to do |
| --- | --- | --- |
| "I'm stopping my workers and start no new ones." | The workers stay under **Working on now** until they end. | Wait. |
| "I stopped my workers." | Every worker on the clone's work has ended. | Nothing. |
| "I couldn't stop one of my workers (...)" | Misha couldn't confirm it stopped. The card and a desktop notification name its run id. | Keep Misha paused and [ask for help](/operate/troubleshooting#asking-for-help) with the run id. Don't quit a process that only looks like the worker. |
| "I couldn't stop my workers, so they may still run; my log says why." | The whole stop failed. | Keep Misha paused, then quit and reopen it to retry. If **Working on now** still lists workers, [ask for help](/operate/troubleshooting#asking-for-help). |

"Something's wrong on my side." and "I can't hear Slack." replace this card without lifting the pause ([which card Home shows](/operate/troubleshooting#which-card)). Either way, once **Working on now** lists no worker, none of the clone's workers is running.

Pause can't undo what has left your Mac: a posted message, merged pull request, edited ticket or dev deploy stays, and a build or CI run may still finish. To correct something in public, write there yourself.

### Pause, close, quit or disconnect {#pause-close-quit}

| You | The clone | Workers | Slack messages |
| --- | --- | --- | --- |
| Pause | Answers only your self-DM commands | Misha tries to stop the clone's (check Home); your own sessions' keep running | Received, not queued for the clone |
| Close the window | Keeps answering from the menu bar | Keep running | Taken in as usual |
| Quit Misha | Stops | Keep running as separate processes | Not taken in. While the browser runs, the extension queues up to 2,000 until Misha takes them in again |
| Close Slack or the browser | Hears and answers nothing | Keep running; their Slack posts fail | Not captured; see [Troubleshooting](/operate/troubleshooting#slack-unheard) |

To stop the clone's work, pause and wait until **Working on now** lists none of its workers. Quitting alone leaves them running.

## Approve what goes out {#approvals}

While **Settings › Require my approval** holds them ([Make it yours](/use/make-it-yours#approvals)), the clone's replies, reactions, files, edits, notes to you and messages it sends to another conversation, and the work it would start, wait on Home under **Waiting for your OK**. There is no notification: the menu bar's Misha menu shows "Waiting for your OK" with a count.

Each card asks a question, such as "Reply to Emma Lee in #shop-backend?", "Start work for Emma Lee in #shop-backend?", "Post my message in #shop-backend?" or, when the DM doesn't exist yet, "Open a DM with Emma Lee and post my message there?", and shows word for word what would go out, or the worker's brief. Above it, the message it answers has **Open in Slack** and its text (credentials shown as "[redacted]"), or **Show message** when Misha no longer holds it. A reply in your self-DM is headed "You wrote in your self-DM", with the answer under **My reply**. **Thread moved on** means someone wrote in the thread after the clone read it.

- **Approve** lets it go. Approved work starts its workers without asking again; stopping that work stops them all.
- **Decline** drops it, and the clone learns you declined. For Misha's own reaction that shows it's on something, or its removal, the clone hears only a note you add.
- **Ask for changes**, on something the clone wrote, sends your note and the clone rewrites it.
- **Decline all** declines everything waiting, after asking.
- **Dismiss** clears a card that has ended, such as "Not everything went out."

If what the clone would send changes after it asked, Approve is disabled; decline or ask for changes.

## Change what Misha may do {#scope}

**Settings** holds **Channels I watch**, **Who may ask me for work**, **Who I ignore**, **Repositories** with **May merge**, and **Require my approval**. The **Catalogue** on **Extensions** adds and removes services. [Make it yours](/use/make-it-yours) walks through them and [Settings and commands](/reference/settings) lists every surface.

After **Stop allowing**, a worker already running for that person keeps running, and **May merge** is an instruction, not a lock ([when a change takes effect](/reference/settings#when-changes-apply)). To halt work under way, pause.

A connector counts for the clone, its workers and your own Claude Code and OpenCode sessions, wherever Misha supplies it. Removing one refuses its next tool call, even in a running session, and undoes nothing already done. Restart open sessions to drop its tools, skills and hooks.

## See what Misha has done {#activity}

Home shows, top to bottom:

- **The status card**: "I'm listening in Slack.", "I'm connecting to Slack." or the problem that stops the clone ([Troubleshooting](/operate/troubleshooting)).
- **Needs you**, only when something does: a connector to sign in to, a setup Misha couldn't finish in Claude Code or OpenCode, or work folders and paths it left.
- **Waiting for your OK** ([above](#approvals)).
- **Working on now**: each answer being written and each worker, with who asked, where and for how long, and failed attempts to answer ([what they say](/operate/troubleshooting#attempt-failed)).
- **Recently**, newest first: what Misha posted, edited, shared and reacted to in Slack, and what it decided without posting, such as "Let a message in #shop-backend be."

"I left a work folder in place" lists each folder and why under **Which folders, and why**. Misha removes only a worktree exactly as it made it and an empty scratch folder; changed or ignored files and commits keep a worktree, even after a push. Keep what you need, then remove the folder yourself.

A post Slack hasn't confirmed shows **Sending**, **Not confirmed** or **Didn't go out** ([what to do](/operate/troubleshooting#send-not-confirmed)). Recently comes from two local records:

| Record | Deleted after |
| --- | --- |
| How the clone closed each message it considered: replied, reacted, let it be, stayed out or failed. | 30 days |
| Every post, edit, upload and reaction the clone and its workers made in Slack. | No age limit |

The post record covers Slack only: check commands, pushes and ticket edits in GitHub, Jira and other services, and in worker logs in `~/.misha/workers/logs`. It is an editable local database, not a tamper-proof audit log ([Privacy and security](/privacy)).

The app logs to `~/.misha/logs`, one file per start, newest last; a worker's output is in that worker's log. Misha deletes files named like its logs (such as `app-2026-11-29T08-15-02-123Z.log`) after 7 days without writes. The log stays on your Mac but can hold excerpts of your messages, so read it before sharing.

## Updates {#updates}

Misha updates itself from its [GitHub releases](https://github.com/dumdummisha/desktop-downloads/releases). Only at start and on wake from sleep, it reads a small update file on dumdummisha.ai that names the current release. A newer release downloads in the background, then the menu bar's Misha menu shows **Restart to update Misha** with the release. Click it to restart on the new version, or carry on: the update installs when Misha quits.

A failed check changes nothing. Each update replaces the whole app; versions can't be pinned or rolled back. Your data in `~/.misha` stays.

An already open Claude Code or OpenCode session then says "Misha was updated. Restart this Claude Code or OpenCode session." Restart it. If the app on disk changes while Misha runs, Misha says "Misha was updated. Quit Misha and open it again." ([Troubleshooting](/operate/troubleshooting#updated)).

A newer build brings misha-core, the bundled Misha extension and your connectors into line in each installed runtime, moving anything it would overwrite, such as your own edit, into `~/.misha/overwritten` (newest 10 batches kept). Database changes go forward only: an older build then says "Your Misha data was saved by a newer Misha. Install the latest Misha, then open it again."

Misha Browser comes with the app and is loaded unpacked, not from the Chrome Web Store, so an update that changes it reaches your browser when the extension reloads. The reload button on Misha Browser's card on `chrome://extensions` or `brave://extensions` does that at once. Until then Slack can stay disconnected, and Misha's **Extensions** says what to do ([Misha Browser and Misha can't talk](/operate/troubleshooting#bridge-versions)). Updating to 0.1.2 from 0.1.0 or 0.1.1 needs this reload once ([after updating to Misha 0.1.2](/operate/troubleshooting#to-0-1-2)).

## Remove Misha {#remove}

Choose **Uninstall Misha…** in the menu bar's Misha menu or at the end of **Settings**. You don't need to quit sessions, close the browser or stop workers first. Copy out what you want before you start: unpushed work in `~/.misha/workers/worktrees`, files in `~/.misha/workers/scratch`, and the post record in `~/.misha/misha.db`.

1. **Confirm.** "Uninstall Misha?" lists what will go. Tick **Keep Misha's database** to keep `misha.db`. Nothing changes until you click **Uninstall**.
2. **Misha checks that it can go through.** It pauses and stops every running worker it can verify, yours included. If something blocks it, "Misha isn't uninstalled" says what to do and nothing is removed (table below). When it has paused Misha, the dialog offers **Resume Misha**; the uninstall never resumes it by itself.
3. **Misha removes itself:** what it added to Claude Code, OpenCode, the shared skills folder and Misha Browser's helper that you haven't changed, **Open at login**, a downloaded update, the permissions you gave it in macOS, its running programs, untouched work folders, the files in `~/.misha` it recognises and the database unless kept. Misha.app goes to the Trash; anything else in `~/.misha` stays and is listed.
4. **Read the last window.** "Misha is uninstalled" lists what's left for you, such as "Restart the Claude Code or OpenCode sessions you have open.", or says "Nothing is left for you to do." **Show the full list** opens a text file of everything removed, stopped and kept. Then Misha quits and removes its Library folders and preferences. Reinstalling before that finishes can lose the new install's Library data.

| "Misha isn't uninstalled" says | Do this |
| --- | --- |
| "Misha is checking for or downloading an update, so it hasn't changed anything. Try again in a few minutes." | Wait, then uninstall again. |
| A path, then that it is a link, a file where a folder belongs, not a plain file, outside the folders Misha can safely check, or couldn't be checked | Fix it, then uninstall again. |
| "Misha can't confirm that its worker ... has stopped." or "Misha can't read its list of workers." | Restart your Mac and uninstall again, first moving `~/.misha/workers/runs.json` to the Trash if the line asks. |
| "Misha couldn't stop its worker ..." | Restart your Mac, then uninstall again. |
| "Misha couldn't pause." or "Misha couldn't check which of its programs are running." | Uninstall again. If it repeats, see the log in `~/.misha/logs`. |

Misha Browser stays in each browser until you remove it on that browser's Extensions page, which also deletes its queue of undelivered messages.

The full list groups what Misha kept:

| Group | Why it stays |
| --- | --- |
| Additions it kept | You changed it, it is still needed, or its runtime isn't on this Mac. |
| Its notes of what it added | A folder on the way was unsafe, the shared skills couldn't be checked, or notes remained. |
| Native host files: delete them if you no longer use Misha Browser | They don't match what the helper's installer writes. |
| Work folders: save the work, then `git worktree remove <path>` | Changed or ignored files or commits, files in scratch, or git or Misha's settings unreadable. |
| Misha couldn't identify these | Unrecognised items in `~/.misha`, or a folder it couldn't list. |
| Misha's list of workers, kept since a record in it is not as Misha writes it | A record is invalid or points outside Misha's worker folders, so none of its files are removed. |
| Misha's invite and its pause, kept since the invite could not be removed | A reopened Misha would start paused. |
| Your database stays | You ticked **Keep Misha's database**. |
| Misha's copies of files it replaced: manifest.json names each original location; restore by hand | `~/.misha/overwritten`: your files the installers moved aside. |

Your Claude Code and OpenCode sessions (Misha's included), your session summaries and what Misha posted in Slack stay, and so do your connector sign-ins: revoke Misha's access in those accounts if you no longer want it.

If the uninstall stops partway, "Misha couldn't finish uninstalling" names the failed step. Open Misha (put it back from the Trash if needed) and choose **Uninstall Misha…** again, restarting your Mac first if the window says so. "Misha's uninstall failed" means nothing was removed: try again, then check the log.

Claude Code and OpenCode keep the clone's and workers' sessions in their own data, services keep what was done in them, and model providers keep records under your accounts ([Privacy and security](/privacy)). The uninstall doesn't revoke the OAuth grants you gave each service.
