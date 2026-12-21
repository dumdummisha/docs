---
title: Control and maintain Misha
description: "Pause replies, check that workers stopped, install an update or remove Misha without losing unfinished work."
prev: false
next:
  text: Troubleshooting
  link: /operate/troubleshooting
---

# Control and maintain Misha

Closing the window leaves Misha running. To stop new answers, click Misha's face in the menu bar and choose **Pause Misha**.

## Pause Misha {#pause}

You can also click **Pause** at the top of Home or Settings. Typing “pause” in Slack won't do it.

Misha cancels the answer in progress, drops waiting messages and tries to stop its workers, including any workers they started. It leaves your own AI sessions alone.

**Check the top of Home before you walk away.** An empty **Working now** list isn't confirmation.

| What Home says | What to do |
| --- | --- |
| “I'm still stopping…” | Wait for the worker to stop. |
| “I couldn't confirm that … stopped” | Stay paused. Quit and reopen Misha to retry the stop. If the warning returns, follow [the steps below](#unconfirmed). |
| “I stopped my workers and won't answer the messages that were waiting.” | Misha confirmed the stops. The shorter “I won't answer the messages that were waiting” alone doesn't confirm them. |

<a id="unconfirmed"></a>

If Misha still can't confirm a stop, treat the worker as running. Keep `~/.misha/app/workers` so Misha can find the run again. Check the repository or service named in the job for changes. If you need to stop a separate build or deployment, cancel it in that service. [Contact Michal](/operate/troubleshooting#asking-for-help) with the warning before removing Misha.

You can still approve a draft or decline a card while paused. Starting work or declining with a note requires you to resume. Anything you already approved can [go out when Slack reconnects](/operate/troubleshooting#waiting-for-slack).

Pausing doesn't reverse a merge, cancel a build or recall a message. Stopped workers don't restart or send a report. If someone is expecting an update, tell them yourself.

Click **Resume** or **Resume Misha** to answer new messages. Misha remembers a pause across restarts and won't answer messages from the pause later. To stop just one worker instead, [ask in your DM with yourself](/use/workflows#follow-and-take-over).

### Close, quit or disconnect? {#pause-close-quit}

| Action | New Slack messages | Running workers |
| --- | --- | --- |
| Close Misha's window | Misha keeps answering | Keep running |
| Pause Misha | Skipped | Misha tries to stop them |
| Quit Misha | No answers until you reopen it | Misha tries to stop them and checks again next launch |
| Close the browser or Slack tab | Misha can't hear them | Keep running |

To bring the window back, choose **Open Misha** in the menu bar, click the Dock icon or open a Misha notification. [Open at login](/use/home#login) starts Misha with the window hidden unless you still need to finish setup.

Choose **Quit Misha** in the menu bar or press `Cmd-Q` to exit. Logging out of macOS quits Misha too.

## Updates {#updates}

Misha checks GitHub when it starts and once a day. You can also choose **Check for updates** in the menu bar. Both check the release marked **Latest**.

If you're in the pilot, “Misha is up to date” can still mean there's a newer prerelease. Check [all releases](https://github.com/dumdummisha/desktop-downloads/releases) and read the notes for the build you want. To install a newer 0.2 prerelease, wait for work to finish, quit Misha and replace `Misha.app` with the copy from that release's ZIP. Leave `~/.misha/app` in place.

When a newer version finishes downloading, you can:

- Keep working. Misha installs the update when you quit.
- Choose **Restart to update** in the menu, or **Restart** on Home or Settings. Misha asks first if restarting would discard unsaved changes or interrupt work.

The menu shows the result of the check. If a check or download fails, Misha tries again at the next check. It replaces the app in place and requires a newer version with [the same signing identity](/security#signing).

Your data stays in `~/.misha/app`. A newer version can upgrade it. [An older build may refuse to open it](/operate/troubleshooting#newer-data). Each launch registers the browser helper again, even if you've moved the app. If the extension no longer connects, [check its version](/operate/troubleshooting#extension).

## Remove Misha {#remove}

**Save unfinished work before you delete the data folder.** Workers can leave changes in their own checkouts that you've never pushed or copied into your repository.

### Remove the app

1. Turn off **Open at login**. If Misha still appears under **System Settings › General › Login Items**, remove it there.
2. Pause Misha and wait for Home to confirm “I stopped my workers…” [If it can't confirm, stop here](#pause). Choose **Quit Misha**. If you haven't finished setup, you can quit directly.
3. Copy anything you want to keep from `~/.misha/app/work` and `~/.misha/app/workers/worktrees`. In Finder, press `Cmd-Shift-G` to open a folder by path.
4. If you use Misha Browser with another program, check how that program starts the [browser helper](#remove-extension). Misha's launcher points inside `Misha.app`, so deleting the app can break that program's Slack connection.
5. Move `Misha.app` to the Trash. To remove local settings, history, fetched Slack files and worker checkouts too, trash `~/.misha/app`. The files remain in the Trash until you empty it.
6. If `~/Library/Caches/com.michaljarnot.misha.ShipIt` exists, trash it to remove any pending update.

### Remove the browser extension and the native host {#remove-extension}

If you're done with the helper, remove it **after** the app. Otherwise Misha registers it again the next time it starts.

1. Remove Misha Browser at `chrome://extensions` or `brave://extensions`. Delete any unpacked copies you made.
2. Move `~/.misha/browser-bridge` to the Trash.
3. Remove `misha.browser_bridge.json` from each browser's `NativeMessagingHosts` folder. [See the exact paths](/reference/permissions#native-host).

### What removal can't erase

Slack posts, AI app transcripts, pushed branches, tickets and files outside Misha's folders stay where they are. If you run `workers-mcp` separately, its records in `~/.misha/workers` stay too.

Session summaries live separately in `~/.misha-coding`. [See how to delete your data](/privacy#deletion), including the shared summary cache.
