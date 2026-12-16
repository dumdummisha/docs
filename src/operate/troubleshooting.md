---
title: Troubleshooting
description: "What to do when Misha can't start, can't hear Slack, can't answer, or holds a call you approved: each message as Misha words it, what causes it and what to do."
prev:
  text: Control and maintain Misha
  link: /operate/manage
next: false
---

# Troubleshooting

To stop replies or work right now, [pause Misha](/operate/manage#pause) first and diagnose afterwards.

Misha shows a problem in four places, and each heading below is the message as Misha words it:

- **The start screen**, "I couldn't start.", when Misha hasn't started.
- **Home's status**, the sentence at the top of [Home](/use/home#status), once it runs.
- **A card on Home** under **Waiting for your OK** or **Waiting for Slack**, for a call you approved or must decide.
- **A macOS notification**, if you turned them on.

Each entry gives what the message means, the one thing to do, and how you know it worked.

- [I couldn't start.](#couldnt-start)
- [Data saved by a newer Misha](#newer-data)
- [The window shows a notice with Retry](#core-stopped)
- [Which status Home shows](#which-card)
- [I can't reach my extension. / My extension is too old for this app.](#extension)
- [I can't hear Slack.](#slack-unheard)
- [I'm hearing the wrong Slack account.](#wrong-account)
- [Choose a model before I can answer.](#choose-model)
- [A message wasn't answered](#not-answered)
- [Trying again, try 2 of 3](#try-failed)
- [Starting a worker is refused until a worker model is chosen](#worker-model)
- [Approved. It goes out once Slack is back.](#waiting-for-slack)
- [Notifications and alerts](#alerts)
- [A change in Settings didn't save](#not-saved)
- [A project can't be deleted yet](#project-delete)
- [Asking for help](#asking-for-help)

## "I couldn't start." {#couldnt-start}

The start screen shows Misha's face, "I couldn't start.", a reason and **Retry**. Misha is made of the window and a background process called core, which holds your settings and runs the servers. The window opens first, so this screen means core didn't start. The reason is the words Misha's window or core gave, as they came. **Retry** starts core again. It worked when the window moves on to setup or Home.

| The reason says | What it means | Do this |
| --- | --- | --- |
| "Misha couldn't read PATH from /bin/zsh (exit code 1)", with your shell and how it ended, such as "(signal SIGKILL)" | The installed app reads `PATH` from your login shell, run as `-ilc`, so it can find your AI app. That shell failed, or ended without handing `PATH` over. A profile that exits early, fails, or closes the file descriptor Misha reads the answer from does this. | Fix what your shell's startup files do when the shell is interactive and logs in, then click **Retry**. |
| "This account has no login shell to read PATH from." | macOS has no login shell recorded for your account. | Give the account a login shell in macOS, then click **Retry**. |
| "Core exited with code 9" | Core ended without saying why. | Click **Retry**. If it comes back, [ask for help](#asking-for-help) with the words. |
| "Core failed: ..." | Core stopped and gave its own reason after the colon. | Read the reason. A line about the settings or the store is [a newer Misha's data](#newer-data) or a file Misha can't read, below. Otherwise click **Retry**, and if it comes back, [ask for help](#asking-for-help). |
| "The settings in ... can't be created: ..." or "... can't be read: ..." with a list of fields | Misha couldn't create its settings file, or the file doesn't match what Misha reads (for example, someone edited it). | Don't edit the file. [Ask for help](#asking-for-help) with the words. |

While the window says "Starting Misha…", Misha is reading `PATH` and starting core; nothing needs you.

## Data saved by a newer Misha {#newer-data}

Misha keeps its settings, queue and Recently in `settings.db` in `~/.misha/app`. Each Misha build reads one version of that file and refuses another, leaving the file as it was. The start screen then shows one of these after "Core failed:":

- "The settings in /Users/leo/.misha/app/settings.db can't be read: its settings are of schema version 3; this Misha reads 2."
- "The store in /Users/leo/.misha/app/settings.db can't be brought up to date: its tables are of version 8; this Misha knows 6."

A Misha that writes a different version saved the file, most often a newer build that you have since replaced with an older download. Open the newer build again: [get the latest](/start/get-started#download) and replace the app. It worked when Misha starts.

If you want the older build to run anyway, move `settings.db` out of `~/.misha/app` and keep it. The older Misha then creates a new file and runs setup again, and your settings, projects, queue and Recently stay only in the file you moved.

## The window shows a notice with Retry {#core-stopped}

If core stops after Misha has started, the top of the window (Home or Settings) shows its reason in a notice with **Retry**, and the menu bar's face asks a question. Nothing is answered while core is stopped. Click **Retry**; the reasons are the same as [above](#couldnt-start). While it starts again the notice says "Starting core…". It worked when the notice goes away.

## Which status Home shows {#which-card}

Home shows one sentence at a time, the first that applies in this order: "I'm paused.", a server that didn't start or stopped, a problem with the extension or Slack, "Choose a model for ... before I can answer.", the answer under way, the last message Misha couldn't answer, then "I'm listening in Slack." Fixing one problem can uncover the next. A pause you set stays until you resume it: fixing Slack or signing in again doesn't resume Misha.

| Home says | What it means | Do this |
| --- | --- | --- |
| "I'm paused." | You paused Misha. With workers running, it says "I'm still stopping ..." or "I couldn't confirm that ... stopped; it may still be running." | **Resume** when you want answers. For workers that didn't stop, see [Pause Misha](/operate/manage#pause). |
| "coding-mcp didn't start, so I can't answer." or "workers-mcp stopped, so I can't answer." (also slack-mcp) | One of Misha's three servers is down. The line gives its reason. | Quit Misha from the menu bar and open it again. If the reason comes back, [ask for help](#asking-for-help) with it. |
| "I'm connecting to Slack." | The extension is introducing itself. | Nothing. If the extension and Misha can't agree on a version, Home shows [that message](#extension) instead. |
| "I'm listening in Slack." | Nothing is wrong. | |

The other sentences have their own entries on this page. When a reason quotes what an AI app or a server said, Misha withholds secrets in it.

## "I can't reach my extension." and "My extension is too old for this app." {#extension}

The browser with Misha's extension isn't reachable or doesn't match. The second line says which:

| The line says | What it means | Do this |
| --- | --- | --- |
| "The browser with my extension isn't answering. Open that browser, then check again." | No browser is running the extension, or it is closed. | Open Chrome or Brave, whichever has the extension, then click **Check again**. |
| "I couldn't install the helper my extension reaches me through: Neither Chrome nor Brave keeps a profile here: ..." | Misha installs the helper (the native host) each time it starts, in the folders of Chrome and Brave. It found neither browser's folder. | Open Chrome or Brave once so it has a profile, then quit Misha and open it again. **Check again** doesn't redo the install. |
| "I couldn't install the helper my extension reaches me through: ..." with another reason | The installer failed for the reason it names. | Fix what it names, then quit Misha and open it again. If it comes back, [ask for help](#asking-for-help). |
| "The browser bridge between ... cannot be used: ..." | Misha, the helper and the extension speak different versions. The sentence ends with the step to take, such as updating Misha or restarting the browser. | Do the step the sentence gives, then click **Check again**. [Updates](/operate/manage#updates) says how a new version reaches you. |
| "My extension is too old for this app." | The extension is older than this Misha needs. | Load the current extension as the line says; [Get started](/start/get-started#browser) shows the steps. |

It worked when the sentence at the top of Home changes to "I'm connecting to Slack." and then to "I'm listening in Slack.", or to the next problem.

## "I can't hear Slack." {#slack-unheard}

The extension is connected but sees no Slack tab, so Misha hears nothing and answers nothing. The line says "My extension sees no Slack tab. Open Slack in the browser with my extension." Click **Open Slack** and sign in there. **Open Slack** opens your default browser, which may not be the one with the extension; if so, open Slack in the right one yourself. It worked when the sentence leaves Home.

Misha hears only what the extension captured. While no Slack tab was signed in as you, nothing was captured, and Misha doesn't go back for it. If Slack went unheard for a while, as the [recovery alert](#alerts) says, check Slack for requests that matter and ask again where the clone hasn't answered. [Keep it running](/start/get-started#keep-it-running) says what to leave open so it doesn't happen.

## "I'm hearing the wrong Slack account." {#wrong-account}

The Slack tab in the browser with the extension is signed in as someone other than the account you chose, and the line names both: "The Slack tab ... is signed in as Max Becker. Switch it to Leo Novak." Misha answers as one account and won't answer as another. Click **Open Slack** and switch the tab to the account the line names. It worked when the sentence leaves Home.

## "Choose a model for ... before I can answer." {#choose-model}

The line is "Choose a model for Claude Code before I can answer." with "Claude Code's model list names no default, so I don't know which model to run." The app has no default and you haven't chosen one. Click **Choose a model**, which opens **Settings › Your AI**, and choose one under **Answering**. It worked when the sentence leaves Home.

## A message wasn't answered {#not-answered}

When Misha can't answer a message, Home's status says why until a later turn answers, even one that posts nothing. The message also shows in Recently. Misha raises one alert per cause, not per message.

| Home says | What it means | Do this |
| --- | --- | --- |
| "Claude Code was signed out." | Your AI app's sign-in ended. The line adds "At 14:05 I couldn't answer Leo Novak in #shop-backend, and I won't try that message again." | Sign in to the app on this Mac, then Misha answers new messages. Ask again where the missed message matters. |
| "Claude Code ran out of usage." | The app's usage limit ran out. The line says "It said it resets at 14:05." or "It didn't say when it resets." | Wait for the reset, or choose another app in **Settings › Your AI**. Misha never switches app or model by itself. |
| "I couldn't answer Leo Novak in #shop-backend." | Every try failed. The line says "I tried 3 times at 14:05 and won't try that message again. Last try:" and the last reason. | Read the reason and fix what it names. Ask again in Slack. If it repeats, [ask for help](#asking-for-help) with the reason. |

Misha doesn't retry a message that failed because the app was signed out or out of usage. It makes up to three tries for any other failure. It worked when a later message gets an answer and the sentence leaves Home.

## "Trying again, try 2 of 3" {#try-failed}

While an answer is under way, Home's status reads "I'm answering Leo Novak in #shop-backend." If a try failed, the line under it says why: "Try 1 failed: ... One more try is left after this one." On the last try it says "This is my last try." Nothing is needed from you. If that try fails too, the status becomes [the failure above](#not-answered), with the last reason.

## Starting a worker is refused until a worker model is chosen {#worker-model}

Workers run on their own model and effort, set in **Settings › Your AI** under **Workers**. For each app Misha stores a default when the app's list offers one. When it offers none, no model is stored: the Workers choice shows "Choose the model workers run on." and Misha won't start a worker in that app, however the request is worded. It doesn't fall back to the model that answers.

What you see depends on when the choice went missing:

- **A new request for a worker.** The clone is refused ("Nothing was started: no model is chosen for workers in Claude Code yet.") and is told to say that Your AI in Settings asks you to choose. No card appears on Home, because nothing was proposed.
- **A card already held on Home.** **Start work** is refused with "Call 14 would start its worker in Claude Code, where no model is chosen for workers yet: choose one on Your AI, or decline it." The card stays held.

Choose a model under **Workers** in **Settings › Your AI**. Then ask the clone again, or click **Start work** on a held card, or **Decline** it. It worked when the worker appears under **Working now**.

While Misha is paused, **Start work** is disabled: the card says "Resume to start this worker; you can still decline it." [Home](/use/home#approval-off) covers paused cards.

## "Approved. It goes out once Slack is back." {#waiting-for-slack}

You approved a reply, brief, edit, file or reaction while Misha can't reach Slack (the extension has no signed-in tab for your account). The card moves from **Waiting for your OK** to **Waiting for Slack** and stays there; it keeps waiting through a restart. It has no button, so you can't cancel it from there. Fix the Slack status at the top of Home ([I can't hear Slack](#slack-unheard), [the extension](#extension), [the wrong account](#wrong-account)). When Misha hears Slack again it sends the call, after checking that it is still safe to send:

- The message a reply's thread hangs from is still there.
- Everyone the reply answers may still hear from that project there.
- A file is still the one that was checked.

A call that fails a check is not sent. It moves to Recently as **Failed** with the reason and "so it was not sent", for example "the thread 1733403900.000100 is gone, so it was not sent", and the clone is told why. Ask the clone again if it still matters. It worked when the card leaves **Waiting for Slack** and the row under Recently says **Sent**.

## Notifications and alerts {#alerts}

Alerts are off until you turn them on, in **Settings › This Mac** or from the offer on Home ([Notifications](/use/home#notifications)). Misha raises one alert for each cause, not for each message. No alert appears while Home is the window in front of you, because its status says it. Each alert's text names no person and quotes no message.

| The alert says | What it means | Do this |
| --- | --- | --- |
| "Your OK is needed." | A call went from none waiting to some. | Open Home and approve or decline. |
| "I couldn't answer: Claude Code was signed out." | See [A message wasn't answered](#not-answered). | Sign in to the app. |
| "I couldn't answer: Claude Code ran out of usage. It resets at 14:05." | The same. | Wait for the reset, or choose another app. |
| "I couldn't answer: all 3 tries failed." | The same. | Open Home for the reason. |
| "I haven't heard Slack for 2 minutes." followed by what to do | Slack has gone unheard for a minute. The second sentence is Home's: for example "My extension sees no Slack tab. Open Slack in the browser with my extension." | Do what the sentence says. |
| "I hear Slack again after 7 minutes without it." | Slack has been heard for 30 seconds in a row after an outage. The sentence adds "Messages sent in that time were not seen." when the extension was connected and saw no tab of your account the whole time. | Ask again where it matters, if the second sentence is there. |

An outage alert follows only while Misha is watching Slack: your account is saved, setup is done and Misha isn't paused. A pause or a resume forgets an outage, so it ends with no recovery alert. If core stops, nothing times the outage until the new core reports, and an alert already raised stays raised.

The outage alert can say something Home doesn't: "My extension sees your Slack tab but isn't taking in its messages. Reload the Slack tab." Reload the tab in the browser with the extension. If the recovery alert lacks "Messages sent in that time were not seen.", some messages may still arrive: the extension keeps what a signed-in tab captured while it couldn't reach Misha and hands it over once it can. Check Slack for requests that matter anyway.

If an alert never shows, check that notifications are on and that macOS lets Misha show them in System Settings › Notifications. Misha doesn't check macOS's permission, and says nothing when macOS blocks an alert.

## A change in Settings didn't save {#not-saved}

A page in Settings shows the reason under the control you changed:

| The line says | What it means | Do this |
| --- | --- | --- |
| "The settings in ... were not saved: ..." | Core refused or couldn't write the change. | Read the reason, fix what it names and make the change again. |
| "Core exited with code 9, so I don't know whether this was saved." or "Core restarted before this change showed, so I don't know whether this was saved." | Core stopped or was replaced before it answered, so Misha can't say whether the change landed. | Click **Retry** if the notice shows one, open the page again and look at the setting, and change it again if it didn't stick. |

## A project can't be deleted yet {#project-delete}

Deleting a project is refused while it has work under way: "Shop can't be deleted yet: 1 decision, 2 workers, 1 reply in progress. Decide them on Home and let the work finish." The dialog offers **Open Home**. Approve or decline the held calls, let the workers and the answer finish, then delete the project. **Delete Shop** appears once nothing is left.

## Asking for help {#asking-for-help}

There is no support desk or response-time promise. Email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai), or book a call on [dumdummisha.ai](https://dumdummisha.ai). Quote the message in Misha's own words, say what you did before it appeared, and describe a made-up example that reproduces it. Don't paste Slack conversations, sign-in output, Misha's `settings.db`, or unedited screenshots: they carry other people's messages and your accounts.
