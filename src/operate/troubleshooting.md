---
title: Troubleshooting
description: "Find a missing Slack reply, reconnect Misha Browser or check a worker that didn't start."
prev:
  text: Control and maintain Misha
  link: /operate/manage
next: false
outline: [2, 3]
---

# Troubleshooting

If you need to stop Misha now, [pause it in the menu bar](/operate/manage#pause). Check Home for workers that may still be running. A send you already approved can still go out.

| What's wrong? | Start here |
| --- | --- |
| Misha posted the wrong answer | [Correct the post](#wrong-answer) |
| I asked a question and nothing happened | [Find the message](#not-answered) |
| Misha won't open | [Check the startup error](#couldnt-start) |
| I can't get past Browser | [Connect the extension](#extension) |
| Misha answers but won't start work | [Choose a worker model](#worker-model) |
| I clicked Send but there's no reply in Slack | [Check Waiting for Slack](#waiting-for-slack) |

## Correct a wrong answer {#wrong-answer}

Pause Misha, then edit or delete the post yourself in Slack if your workspace allows it. If someone may have acted on the answer, post a correction in the same thread.

Before resuming, check for other drafts on Home. If the clone was missing a fact, [add a project note](/use/make-it-yours#notes). If it shouldn't have answered that person, check [Who I ignore](/use/make-it-yours#ignore).

## Find a missing reply {#not-answered}

1. Open **Home › Waiting for your OK**. On a new setup, Misha shows drafts here. Slack won't show a reply or even a looking reaction while you decide.
2. Check **Recently**. **No reply** means the clone handled the message without posting. **Not answered** or **Failed** gives a reason. **Outcome not known** means check Slack before you send anything again.
3. If there's no row or draft, check the [status](#which-card). Reload the signed-in Slack tab in the browser with Misha Browser, then [send a new question to yourself](/start/get-started#first-reply). Don't rely on a message from before setup or while paused.
4. If that works but a colleague's message doesn't, check [who Misha answers](/use/projects#who-gets-a-turn). In particular, a colleague's DM won't reach the clone unless a project lists them.

| Home says | What to do |
| --- | --- |
| “Claude Code was signed out.” | Sign back in to the named AI app on this Mac, then ask again. |
| “Claude Code ran out of usage.” | Wait for the provider's limit to reset. Home shows the time if the app supplied it. Ask again afterwards. |
| “I couldn't answer Leo Novak in #shop-backend.” | Read the reason after “Last try”. Fix the problem and ask again. [Get help](#asking-for-help) if it repeats. |

### “Trying again, try 2 of 3” {#try-failed}

Wait while Misha tries again. It makes up to three attempts in total, except when the app is signed out or out of usage. In those cases it stops immediately. The failure clears after a successful turn, even if the clone chose to stay quiet.

## Starting and setup

### “I couldn't start.” {#couldnt-start}

Open Misha from the menu bar if you can't see the window. While it says “Starting Misha…”, wait. If startup fails, look at the reason above **Retry**. “Core” is Misha's background process.

| Reason | What to do |
| --- | --- |
| “Misha couldn't read PATH from /bin/zsh” | Misha needs your login shell's `PATH` to find the AI app. Click **Retry** to read it again. If it fails, [send the error](#asking-for-help), including the shell and any exit code or signal. |
| “This account has no login shell to read PATH from” | [Ask for help](#asking-for-help) with your Mac account's shell setup. |
| “Core exited with code 9” or another exit code | Misha's background process stopped without giving a reason. Click **Retry**. If it happens again, include the code when you ask for help. |
| “Core failed: …” | Read the rest of the line. For a schema or table version, [check the data version](#newer-data). Otherwise try **Retry**. |
| “The settings in … can't be created” or “can't be read” | Keep the file and [report the reason](#asking-for-help). |

If the background process stops after setup, the same **Retry** option appears on Home or Settings. The notice disappears when it starts again.

### Misha can't read the data version {#newer-data}

If the error mentions a *schema version* or *tables of version*, keep `~/.misha/app/settings.db`. It holds your settings, queue and history. **Retry** won't change the file format.

Misha 0.4.3 reads settings schema 4 and upgrades valid schema 1, 2 and 3 settings. It keeps a copy of the previous database beside it as `settings.db.before-schema-4`. An older build refuses newer settings without overwriting them. If you went back to an older build, reinstall the version that last opened your settings.

If the upgrade stops, keep `settings.db` and its backup if present. [Send the full error](#asking-for-help), including both version numbers, with private paths removed.

### “I can't reach my extension.” {#extension}

Open the Chrome or Brave profile you use for Slack. If Misha Browser is missing, [install it from the Chrome Web Store](https://chromewebstore.google.com/detail/misha-browser/nhedacaoeaehebjdjbppfhfcofmmijbn). The extension is unlisted, so it won't appear in search. Reload Slack and click **Check again** on Home.

If you installed a copy manually for Misha 0.2, remove that copy at `chrome://extensions` or `brave://extensions` before installing the store version. Reload your Slack tabs afterwards.

- **“I couldn't install the helper…”** If neither browser has a profile, open one and create a profile first. Fix the problem named in the error, then quit and reopen Misha. A restart installs the helper again. **Check again** only checks the connection.
- **“The browser bridge between … cannot be used”** means the app, helper or extension couldn't communicate. Follow the instruction in the message, then click **Check again**.
- **“My extension is too old for this app.”** Chrome and Brave update store extensions automatically. To check now, open `chrome://extensions` or `brave://extensions`, turn on **Developer mode** and click **Update**. Restart the browser if the old version stays active.

### “I'm connecting to Slack.” {#connecting}

Misha is waiting for the extension to connect. Let it finish. If it can't connect, Home shows an [extension error](#extension).

## Home and alerts

### Which status Home shows {#which-card}

Home shows the first condition that applies: paused, server failure, Slack or extension problem, missing model, reply in progress, last missed message, then listening. Fixing one problem can uncover another.

“I'm paused” stays until you click **Resume**. If `coding-mcp`, `workers-mcp` or `slack-mcp` didn't start or stopped, quit Misha and open it again. [Ask for help](#asking-for-help) if it happens again.

“I'm listening in Slack” can appear even if the extension sees the tab but isn't receiving new messages. [Check for an outage alert](#alerts).

### “I can't hear Slack.” {#slack-unheard}

Misha can reach the extension, but it can't find the Slack tab. Click **Open Slack** and sign in. If that opens the wrong browser, open Slack in the one with the extension. Send a new message once the warning clears. Misha won't retrieve messages it missed while the tab was closed.

### “I'm hearing the wrong Slack account.” {#wrong-account}

Switch the tab to the account you chose during setup. Home names the workspaces, but Misha checks both the workspace and your member ID. [Compare the IDs](/start/get-started#slack) if two workspaces have the same name.

### “Choose a model for … before I can answer.” {#choose-model}

Click **Choose a model** and pick one under **Settings › Your AI › Answering**. Misha couldn't find a default. Once the warning clears, ask again.

### The worker won't start {#worker-model}

If the message says “Choose the model workers run on”, open **Settings › Your AI › Workers** for the app it names. Pick a model there, even if your request names one. The **Answering** choice doesn't count.

For a new request, ask again. If there's already a card, click **Start work** on it. If that button is disabled, resume Misha first. Look under **Working now** or **Recently** for the run.

If no model error appeared, check the requester's [Can start work](/use/projects#work) setting in the project that received the request.

### “Approved. It goes out once Slack is back.” {#waiting-for-slack}

The card has moved to **Waiting for Slack**. Don't resend it. It survives a restart and you can't cancel it by pausing. Check [the extension](#extension), [Slack tab](#slack-unheard) and [account](#wrong-account).

When Slack reconnects, Misha checks the destination, the original thread if applicable, whether the people who asked may still get the answer and any file path. If a check fails, it skips the send and records **Failed** with the reason. While paused, the clone won't get that report.

Look in **Recently** for **Sent**, **Edited** or **Reacted**. **Outcome not known** means Misha couldn't confirm the result. Check Slack yourself before trying again.

### Notifications and alerts {#alerts}

Enable notifications in **Settings › This Mac** and allow Misha in macOS **System Settings › Notifications**. Misha can't tell if macOS blocks them. It skips alerts while Home is in front and doesn't notify you about existing cards on startup.

| Alert | What to do |
| --- | --- |
| “Your OK is needed.” | Open Home. Several cards can be waiting. |
| “I couldn't answer…” | [Check the reason](#not-answered). You get one alert per cause and AI app until a later turn succeeds. |
| “I haven't heard Slack for 1 minute.” | Follow the rest of the alert. If the extension sees your tab but isn't taking in messages, reload it. |
| “I hear Slack again…” | The connection has held for 30 seconds. Check Slack for missed requests. |

“Messages sent in that time were not seen” means the extension stayed connected but couldn't see your account's tab throughout the outage. Without that sentence, some messages may still arrive from the [browser queue](/privacy#browser-storage).

Misha only tracks outages after setup while unpaused. Pausing or resuming clears the current outage. If the background process stops, timing waits for it to reconnect.

### A change in Settings didn't save {#not-saved}

Read the line under the setting. If Misha refused the value or couldn't write it, fix the reason and try again. If it says core stopped or restarted before it could confirm the save, [reconnect core](#couldnt-start), then reopen Settings. Check the value before changing it again.

### A project can't be deleted yet {#project-delete}

Choose **Open Home** in the dialog. Approve or decline waiting cards and let workers and replies finish. An approved send [waiting for Slack](#waiting-for-slack) still counts, even if **Working now** is empty.

## Asking for help {#asking-for-help}

Email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai) or [book a call](https://calendly.com/michal-dumdummisha/30min). Include the error, what you did just before it appeared and a made-up example that reproduces it. There's no guaranteed response time.

Use **Contact my maker** in Settings to open a blank email. Remove names, private paths and secrets from errors and screenshots. Don't send Slack conversations, sign-in output, `settings.db` or its backup.
