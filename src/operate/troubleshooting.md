---
title: Troubleshooting
description: "What to do when Misha can't start, can't hear Slack, can't answer, or holds a call you approved: each message as Misha words it, what causes it and what to do."
prev:
  text: Control and maintain Misha
  link: /operate/manage
next: false
---

# Troubleshooting

To stop new answers and try to stop workers right now, [pause Misha](/operate/manage#pause) first and diagnose afterwards. A pause doesn't cancel a send you already approved, and it doesn't prove every worker stopped.

Each heading is a message or a situation as Misha words it. The first group is about Misha starting and setting up; the second is about what Home, its cards and its alerts say once Misha runs. Each entry gives what the message means, what to do and how you know it worked.

## Starting and setup

### "I couldn't start." {#couldnt-start}

The start screen shows Misha's face, "I couldn't start.", a reason and **Retry**. Misha is made of the window and a background process called core, which holds your settings and runs the servers. The screen means core didn't start, and it comes back if core stops before first-run setup is finished. The reason is the words the window or core gave, as they came. **Retry** starts core again; the installed app reads `PATH` from your login shell again on each start. It worked when the start screen goes away.

If Misha opened at login and only the menu bar icon shows, choose **Open Misha** in its menu to see the reason.

| The reason says | What it means | Do this |
| --- | --- | --- |
| "Misha couldn't read PATH from /bin/zsh (exit code 1)", or ending "(signal SIGKILL)", or with nothing in brackets | The installed app reads `PATH` from your login shell when it starts core, so it can find your AI app. The reason names the shell and, when it can, how it ended. | Click **Retry**. If it comes back, [ask for help](#asking-for-help) with the words. |
| "This account has no login shell to read PATH from" | The same read found no login shell for your macOS account. | [Ask for help](#asking-for-help) with the words. |
| "Core exited with code 9" | Core ended without saying why. | Click **Retry**. If it comes back, [ask for help](#asking-for-help) with the words. |
| "Core failed: ..." | Core stopped and gave its own reason after the colon. | Read the reason. A settings or store line may be [a version Misha doesn't read](#newer-data). Otherwise click **Retry**, and if it comes back, [ask for help](#asking-for-help). |
| "The settings in ... can't be created: ..." or "... can't be read: ..." with another reason | Misha couldn't create its settings file, or the file didn't read as the settings Misha expects. | [Ask for help](#asking-for-help) with the words. |

While the window says "Starting Misha…", Misha is reading `PATH` and starting core; nothing needs you.

After setup is done, a stop of core shows differently: the top of Home or Settings has a notice with the reason and **Retry**, and the menu bar's face asks a question. Click **Retry**; while core starts again the notice says "Starting core…". It worked when the notice goes away.

### Settings or store of a version this Misha doesn't read {#newer-data}

Misha keeps its settings, queue and Recently in `settings.db` in `~/.misha/app`. This Misha reads settings of schema version 2, brings valid version 1 up to it, and applies the table changes it lacks. Any other version it refuses, leaving the file as it was. The start screen then shows one of these after "Core failed:", with your path and the versions:

- "The settings in /Users/leo/.misha/app/settings.db can't be read: its settings are of schema version 3; this Misha reads 2"
- "The store in /Users/leo/.misha/app/settings.db can't be brought up to date: its tables are of version 9; this Misha knows 8"

Misha doesn't change the file, so Retry gives the same answer. [Ask for help](#asking-for-help) with the whole line. A settings or store error that doesn't say "schema version" or "version" is not this refusal.

### "I can't reach my extension." and "My extension is too old for this app." {#extension}

Home's status says this when Misha can't talk to the extension in your browser. The line under the sentence says why:

| The line says | What it means | Do this |
| --- | --- | --- |
| "The browser with my extension isn't answering. Open that browser, then check again." | Misha has no connection to the extension. | Open Chrome or Brave, whichever has the extension, then click **Check again**. |
| "I couldn't install the helper my extension reaches me through: ..." with a reason, such as "Neither Chrome nor Brave keeps a profile here: ..." | Misha installs the helper (the native host) each time it starts, and the install failed for the reason it names. The first-run **Browser** step shows the same line. | Fix what the reason names, then quit Misha and open it again, which installs the helper again. **Check again** only reads the browser's state. |
| "The browser bridge between ... cannot be used: ..." | Misha, the helper and the extension don't agree. The sentence says which two ends and why (different protocol revisions, a hello that didn't arrive in time or can't be read, or an unexpected message), then gives the step to take. | Do the step the sentence gives, then click **Check again**. [Updates](/operate/manage#updates) says how a new version reaches you. |
| "My extension is too old for this app." | The extension is older than this Misha needs. | If you added the extension from the Chrome Web Store, your browser updates it by itself; to check for an update now, open `chrome://extensions` or `brave://extensions`, turn on **Developer mode** and click **Update**; if the old version stays active, restart the browser. The line's steps (download, unzip, reload) are for a copy loaded by hand ([Home](/use/home#status)). |

It worked when the extension sentence leaves Home's status.

### "I'm connecting to Slack." {#connecting}

Home says this while the extension is introducing itself. Nothing is needed from you; it goes away once the extension connects. If the extension and Misha can't agree, Home shows [that message](#extension) instead.

## Home and alerts

### Which status Home shows {#which-card}

Home shows one sentence at a time, the first that applies in this order: "I'm paused.", a server that didn't start or stopped, a problem with the extension or Slack, "Choose a model for ... before I can answer.", the answer under way, the last message Misha couldn't answer, then "I'm listening in Slack." Fixing one problem can uncover the next. A pause you set stays until you resume it: fixing Slack or signing in again doesn't resume Misha.

| Home says | What it means | Do this |
| --- | --- | --- |
| "I'm paused." | You paused Misha. With workers running, it says "I'm still stopping ..." or "I couldn't confirm that ... stopped; it may still be running." | **Resume** when you want answers. For workers that didn't stop, see [Pause Misha](/operate/manage#pause). |
| "coding-mcp didn't start, so I can't answer." or "workers-mcp stopped, so I can't answer." (also slack-mcp) | One of Misha's three servers is down. The line gives its reason. | Quit Misha from the menu bar and open it again. If the reason comes back, [ask for help](#asking-for-help) with it. |
| "I'm listening in Slack." | No problem Home knows of ranks above it. It doesn't by itself show that Slack's capture is healthy; the [outage alert](#alerts) says when it isn't. | |

The other sentences have their own entries. When a reason quotes what an AI app or a server said, Misha withholds the secrets it recognises, so check a reason for private details before you copy it anywhere.

### "I can't hear Slack." {#slack-unheard}

The extension is connected but reports no Slack tab, so Misha hears no new messages. The line says "My extension sees no Slack tab. Open Slack in the browser with my extension." Click **Open Slack** and sign in there. **Open Slack** opens your default browser, which may not be the one with the extension; if so, open Slack in the right one yourself. It worked when the sentence leaves Home.

Misha hears only what the extension captured. While no Slack tab was signed in as you, nothing was captured, and Misha doesn't go back for it. If Slack went unheard for a while, as the [recovery alert](#alerts) says, check Slack for requests that matter and ask again where the clone hasn't answered. [Keep it running](/start/get-started#keep-it-running) says what to leave open so it doesn't happen.

### "I'm hearing the wrong Slack account." {#wrong-account}

The Slack tab in the browser with the extension is signed in to a different account than the one you chose. The line names workspaces, not people: "The Slack tab in the browser with my extension is signed in as *workspace*. Switch it to *workspace*." Misha matches the workspace and your member ID, so a tab in a workspace with the same name can still be another account. Click **Open Slack** and switch the tab to the account you chose. It worked when the sentence leaves Home.

### "Choose a model for ... before I can answer." {#choose-model}

The line is "Choose a model for Claude Code before I can answer." with "Claude Code's model list names no default, so I don't know which model to run." The app has no default and you haven't chosen one. Click **Choose a model**, which opens **Settings › Your AI**, and choose one under **Answering**. It worked when the sentence leaves Home.

### A message wasn't answered {#not-answered}

When Misha can't answer a message, Home's status says why, if no higher status applies, until a later turn answers, even one that posts nothing. The message also shows in Recently. Misha raises one alert per cause, not per message.

| Home says | What it means | Do this |
| --- | --- | --- |
| "Claude Code was signed out." | Your AI app's sign-in ended. The line adds "At 14:05 I couldn't answer Leo Novak in #shop-backend, and I won't try that message again." | Sign in to the app on this Mac, then Misha answers new messages. Ask again where the missed message matters. |
| "Claude Code ran out of usage." | The app's usage limit ran out. The line says "It said it resets at 14:05." or "It didn't say when it resets." | Wait for the app's usage to reset. Ask again where the missed message matters. |
| "I couldn't answer Leo Novak in #shop-backend." | Every try failed. The line says "I tried 3 times at 14:05 and won't try that message again. Last try:" and the last reason. | Read the reason and fix what it names. Ask again in Slack. If it repeats, [ask for help](#asking-for-help) with the reason. |

Misha doesn't retry a message that failed because the app was signed out or out of usage. It makes up to three tries for any other failure. It worked when a later message gets an answer and the sentence leaves Home.

### "Trying again, try 2 of 3" {#try-failed}

While an answer is under way, Home's status reads "I'm answering Leo Novak in #shop-backend." If a try failed, the line under it says why: "Try 1 failed: ... One more try is left after this one." On the last try it says "This is my last try." Nothing is needed from you. If that try fails too, the status becomes [the failure above](#not-answered), with the last reason.

### Starting a worker is refused until a worker model is chosen {#worker-model}

Workers run on their own model and effort, set in **Settings › Your AI** under **Workers**, apart from **Answering**. With no worker model stored for an app, the Workers choice shows "Choose the model workers run on." and Misha won't start a worker in that app, even for a request that names a model. It doesn't fall back to the model that answers.

What you see depends on when the choice went missing:

- **A new request for a worker.** The clone is refused ("Nothing was started: no model is chosen for workers in Claude Code yet.") and is told that Your AI in Settings asks you to choose. No card appears on Home, because nothing was proposed.
- **A card already held on Home.** **Start work** is refused with "Call 14 would start its worker in Claude Code, where no model is chosen for workers yet: choose one on Your AI, or decline it." The card stays held.

Choose a model under **Workers** in **Settings › Your AI** for the app the refusal names. Then ask the clone again, or click **Start work** on the held card. **Decline** clears the card and starts nothing. It worked when the worker appears under **Working now**.

While Misha is paused, **Start work** is disabled: the card says "Resume to start this worker; you can still decline it." [Home](/use/home#approval-off) covers paused cards.

### "Approved. It goes out once Slack is back." {#waiting-for-slack}

You approved a reply, brief, edit, file or reaction while Misha can't reach Slack. Home's status says why, unless a pause or a server failure takes precedence ([which status Home shows](#which-card)). The causes are in [I can't hear Slack](#slack-unheard), [the extension](#extension) and [the wrong account](#wrong-account). The card moves from **Waiting for your OK** to **Waiting for Slack** and stays there, also through a restart. It has no button, so you can't cancel it from there, and a pause doesn't cancel it either: it goes out when Slack is reachable, even while Misha is paused.

When Misha reaches Slack again it checks first that the call is still fine to send:

- The message a reply's thread hangs from is still there.
- Everyone the reply answers may still hear from that project there.
- A file is still the one that was checked.

A call that fails a check is not sent. Recently records it as **Failed** with the reason and "so it was not sent", for example "the thread 1733403900.000100 is gone, so it was not sent". While Misha is paused the clone doesn't hear about it, so ask again if it still matters.

A call that may or may not have gone out, because Misha couldn't confirm the result, shows **Outcome not known** in Recently: look in Slack before sending it again. It worked when the card leaves **Waiting for Slack** and Recently shows **Sent** for a reply, brief or file, **Edited** for an edit or **Reacted** for a reaction.

### Notifications and alerts {#alerts}

Alerts are off until you turn them on, in **Settings › This Mac** or from the offer on Home ([Notifications](/use/home#notifications)). Misha raises one alert for each cause, not for each message, and none while Home is the window in front of you, because its status says it. It alerts nothing for what it already held when it started.

| The alert says | What it means | Do this |
| --- | --- | --- |
| "Your OK is needed." | A call went from none waiting to some. | Open Home and approve or decline. |
| "I couldn't answer: Claude Code was signed out." | See [A message wasn't answered](#not-answered). | Sign in to the app. |
| "I couldn't answer: Claude Code ran out of usage. It resets at 14:05." | The same. | Wait for the reset. |
| "I couldn't answer: all 3 tries failed." | The same. | Open Home for the reason. |
| "I haven't heard Slack for 1 minute." followed by what to do | Slack went unheard for a minute. The second part is Home's line for the cause, for example "My extension sees no Slack tab. Open Slack in the browser with my extension." | Do what it says. |
| "I hear Slack again after 7 minutes without it." | Slack was heard for 30 seconds in a row after an outage. It adds "Messages sent in that time were not seen." when the extension was connected and saw no tab of your account the whole time. | Ask again where it matters, if that sentence is there. |

The decision and missed-answer alerts name no person and quote no message. The outage alert ends with Home's line for its cause, which can name your Slack workspaces or, for a helper problem, a folder on your Mac.

An outage alert follows only while Misha is watching Slack: your account is saved, setup is done and Misha isn't paused. A pause or a resume forgets an outage, so it ends with no recovery alert. If core stops, nothing times the outage until the new core reports, and an alert already raised stays raised.

The outage alert can say something Home doesn't: "My extension sees your Slack tab but isn't taking in its messages. Reload the Slack tab." Reload the tab in the browser with the extension. If the recovery alert lacks "Messages sent in that time were not seen.", some messages may still arrive: the extension keeps what a signed-in tab captured while it couldn't reach Misha and hands it over once it can. Check Slack for requests that matter anyway.

If an alert never shows, check the notifications switch in **Settings › This Mac**. Misha doesn't check macOS's permission for its notifications, so it can't tell you if macOS blocks them.

### A change in Settings didn't save {#not-saved}

A page in Settings shows the reason under the control you changed:

| The line says | What it means | Do this |
| --- | --- | --- |
| "The settings in ... were not saved: ..." | Core couldn't write the change. | Read the reason, fix what it names and make the change again. |
| Another reason, such as a model the list doesn't offer | Core refused the change and says why. | Fix what it names and make the change again. |
| "Core stopped before it replied, so I don't know whether this was saved." | Core stopped before it answered, so Misha can't say whether the change landed. | Get core running again (see [the notice with Retry](#couldnt-start)), open the page and look at the setting, and change it again if it didn't stick. |
| "Core restarted before this change showed, so I don't know whether this was saved." | A new core replaced the one you changed. | Look at the current setting, and change it again if it isn't what you chose. |

### A project can't be deleted yet {#project-delete}

Deleting a project is refused while it has work under way. The dialog is titled "Shop can't be deleted yet" and says "1 decision, 2 workers and my reply in progress in Shop. Decide them on Home and let the work finish; then Delete Shop appears here." Its **Open Home** button takes you to Home. Decide the held calls, let the workers and answers finish, and then delete the project. The replies counted include approved sends still [waiting for Slack](#waiting-for-slack), so a project can stay blocked after its last worker finishes.

## Asking for help {#asking-for-help}

Email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai), or book a call on [dumdummisha.ai](https://dumdummisha.ai). No response time is promised. Quote the message in Misha's own words, say what you did before it appeared, and describe a made-up example that reproduces it. Remove private details from the message itself first. Don't paste Slack conversations, sign-in output, Misha's `settings.db`, or unedited screenshots: they carry other people's messages and your accounts.
