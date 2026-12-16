---
title: Control and maintain Misha
description: "Pause Misha, know what closing the window and quitting do, how it updates itself, and remove it: the app, the browser extension and its native host, and what removal can't erase."
prev: false
next:
  text: Troubleshooting
  link: /operate/troubleshooting
---

# Control and maintain Misha

Misha answers while it runs. This page covers stopping it, what each way of stopping does to the clone and its workers, getting a new version and removing it. Approving what goes out is on [Home](/use/home), and what to do about a problem Misha shows is in [Troubleshooting](/operate/troubleshooting).

## Pause Misha {#pause}

Pause is the brake: it stops the clone and tries to stop its workers until you resume. Click **Pause** in the header of Home or Settings, or choose **Pause Misha** in the menu bar's Misha menu. Both change to **Resume** and **Resume Misha** while paused. Nothing in Slack pauses Misha; a message in your self-DM saying "pause" is an ordinary message to the clone.

While Misha is paused:

- The clone cancels the answer it is writing, and every message that was waiting ends as not answered ([Recently](/use/home#recently) says "Not answered: paused"). No message gets a turn, yours in your self-DM included.
- No worker starts on the clone's work, and Misha tries to stop the running ones, including the workers they started. It tries only for workers Misha started for the clone: the Claude Code, OpenCode, Codex and Antigravity sessions you run yourself, and their workers, keep running.
- Misha keeps no backlog. A message written while it is paused is dropped, and after you resume it answers new messages only, so ask again where one matters.
- A stopped worker isn't restarted, and its report reaches nobody, so whoever asked hears nothing unless you tell them. What the worker had already changed stays as it is.
- Cards still waiting for your OK stay on Home. **Send reply** and the other sends and plain **Decline** still work; **Start work** and **Add a note to my decline** are disabled until you resume ([Home](/use/home#approval-off)). Pausing doesn't cancel a call you already approved: one under **Waiting for Slack** may still go out: Misha checks it again when Slack can be reached and doesn't send it if the check fails ([what it waits for](/operate/troubleshooting#waiting-for-slack)). A call already on its way to Slack may still arrive.
- The pause survives quitting: Misha opens paused, and tries again to stop any worker an earlier run left.

Pause is all or nothing. To stop one worker, ask the clone in your self-DM. Who gets an answer from the clone, and when, is set per project: see [Projects](/use/projects).

Home's top card says "I'm paused." and how the stop is going:

| The line under it says | What it means | What to do |
| --- | --- | --- |
| "I'm still stopping *the worker's name*." | Misha asked the worker to stop and is waiting for it to end. | Wait. |
| "I couldn't confirm that *the worker's name* stopped; it may still be running." | The stop didn't confirm, so the worker may still be running. | Stay paused, then quit and open Misha again: every start tries again to stop the workers an earlier run left. If the top card still can't confirm, [ask for help](/operate/troubleshooting#asking-for-help). |
| "I stopped my workers and won't answer the messages that were waiting." | Misha confirmed that every worker on the clone's work has stopped. | Nothing. |

Each line ends with "A message already sent to Slack may still arrive. When you resume, I'll answer new messages only." Wait for the top card to say "I stopped my workers…". An empty **Working now** doesn't confirm it, and "I won't answer the messages that were waiting" alone, shown before Home has read the stops, is not a confirmation either. Don't delete Misha's worker records on the strength of an empty list.

Pause can't undo what has left your Mac: a posted message, merged pull request, edited ticket or deploy stays, and a build or CI run may still finish. To correct something in public, write there yourself.

### Pause, close, quit or disconnect {#pause-close-quit}

| You | The clone | Workers Misha started | Slack messages |
| --- | --- | --- | --- |
| Pause | Answers nothing | Misha tries to stop them (check Home's top card) | Received, dropped, never answered later |
| Close the window | Keeps answering from the menu bar | Keep running | Taken in as usual |
| Quit Misha | Stops | Misha tries to stop them as it quits; the next start tries again for any left | Not taken in, and not answered when Misha returns |
| Close Slack or the browser | Hears nothing | Keep running | Not heard; see [Troubleshooting](/operate/troubleshooting#slack-unheard) |

Closing the window only hides it. Misha keeps running, and its face stays in the menu bar. **Open Misha** in the menu, a click on one of its notifications, its Dock icon or opening Misha again brings the window back. When macOS opens Misha at login, the window stays hidden and only the menu bar icon shows, unless first run isn't finished: Misha can't answer before that, so it opens the window.

**Quit Misha** in the menu bar's Misha menu (or Cmd-Q, or logging out of macOS) stops it. Misha tries to stop the workers it started before it exits, which isn't a guarantee, and quitting and opening Misha again is how you retry a stop that didn't confirm. To keep Misha out of the way without stopping it, close the window; to stop it from answering, pause.

## Updates {#updates}

Misha updates itself. At launch and once a day it checks [its releases on GitHub](https://github.com/dumdummisha/desktop-downloads) for a newer version, downloads it in the background, and installs it the next time Misha quits. There is nothing to turn on or off.

The menu bar's Misha menu shows where an update stands, such as **Misha is up to date**, and has **Check for updates**. Once a new version is downloaded, the menu says so and offers **Restart to update**, and Home and Settings show "Misha 0.2.1 is ready. It installs when Misha restarts." with a **Restart** button. Restarting quits Misha, installs the new version and opens it. Quitting tries to stop the workers Misha started, so restart when none is running.

If a check or a download fails, the menu says so (**Couldn’t check for updates**), and Misha tries again at the next check. Misha installs only a version newer than the one it runs, signed like it, and replaces Misha.app where it is.

Your data in `~/.misha/app` stays, and a newer Misha may migrate it. An older build refuses a data format it can't read and shows "I couldn't start" with the reason ([Data saved by a newer Misha](/operate/troubleshooting#newer-data)).

Each start also installs Misha's native host again, naming the app where it now is, so moving Misha.app needs no extra step. If Home then says "My extension is too old for this app.", see [Troubleshooting](/operate/troubleshooting#extension).

## Remove Misha {#remove}

Removing Misha is three separate jobs. Do the first alone to stop using it; do the others only if you also want the browser setup gone.

### Remove the app

A worker's unpushed or uncommitted changes can sit in Misha's folders, not in your repository: its work folder `~/.misha/app/work` and its worktrees in `~/.misha/app/workers/worktrees`. Trashing `~/.misha/app` deletes them, so quit Misha and copy out what you want before you trash anything.

1. If **Open at login** is ticked in the menu bar's Misha menu, untick it. If Misha is still listed afterwards, remove it in System Settings › General › Login Items.
2. Stop Misha. Once setup is finished, choose **Pause Misha** unless Misha is already paused, wait for the top card on Home to say "I stopped my workers…", then choose **Quit Misha**. Stopping is a try: if the card says a worker may still be running, don't go on. While setup is unfinished the menu has no **Pause Misha**; choose **Quit Misha** directly.
3. Copy out the changes you want from `~/.misha/app/work` and `~/.misha/app/workers/worktrees`.
4. Programs that share Misha's browser helper can lose Slack access once the app is gone: read [the next section](#remove-extension) first. Then move Misha.app to the Trash.
5. Move `~/.misha/app` to the Trash. This is everything the app owns: your settings and notes, the record of what Misha did (Recently), Slack files it fetched, its work folder, the clone's folder and its records and worktrees of workers. Trashing the app alone doesn't erase them. If you turned on session catch-up, its summary cache in `~/.misha-coding` stays too ([what it holds](/privacy#session-catch-up)).
6. If `~/Library/Caches/com.michaljarnot.misha.ShipIt` exists, move it to the Trash too. It holds an update Misha downloaded and hadn't installed yet.

### Remove the browser extension and the native host {#remove-extension}

Misha's helper for the browser, the native host, is the only thing it installs outside `~/.misha/app`. It serves every program that uses the extension, and its launcher points at the executable inside Misha.app. Once the app is gone, those programs can lose their Slack access even if you leave the extension and the registration installed, so decide about them before you trash the app. Misha installs the host again each time it starts, so remove it after Misha is gone.

1. Remove the extension on the browser's Extensions page (`chrome://extensions` or `brave://extensions`). If you copied the unpacked extension folder somewhere, delete that copy yourself.
2. Move `~/.misha/browser-bridge` to the Trash. It holds the launcher.
3. Delete `misha.browser_bridge.json` from `NativeMessagingHosts` in each browser's profile folder under `~/Library/Application Support`: `Google/Chrome` and `BraveSoftware/Brave-Browser`. Only a browser that has a profile on this Mac has one.

### What removal can't erase

- **Your AI apps' sessions.** Claude Code, OpenCode, Codex and Antigravity keep the clone's and workers' conversations in their own data, under your accounts. Delete them there.
- **Slack's copies.** What the clone posted, edited and reacted to stays in Slack; delete it there.
- **What workers made outside Misha's folders.** Pushed branches, pull requests, ticket edits and files stay where they were made.
- **A terminal workers store.** If you run `workers-mcp` yourself, it keeps its own records, by default in `~/.misha/workers`, which removing Misha doesn't touch.

[Privacy](/privacy) says where your data goes and what each party keeps.
