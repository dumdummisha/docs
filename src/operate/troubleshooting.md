---
title: Troubleshooting
description: "What to do when Misha stops hearing Slack, Claude Code or OpenCode is signed out or out of usage, or something else goes wrong."
prev:
  text: Control and maintain Misha
  link: /operate/manage
next: false
---

# Troubleshooting

To stop replies or work right now, [pause Misha](/operate/manage#pause) first and diagnose afterwards.

Each heading is a problem as Misha words it, mostly on Home's status card, with what it means, the one thing to do, how you know it worked and what may have been missed.

- [Misha asks for an invite key](#invite)
- [A session says Misha needs an invite](#invite-session)
- [Which card Home shows](#which-card)
- [I can't hear Slack](#slack-unheard)
- [Missed messages while the Mac slept](#mac-slept)
- [I'm paused](#paused)
- [Claude Code or OpenCode is signed out](#claude-signed-out)
- [Misha couldn't check the sign-in](#sign-in-check-failed)
- [The runtime can't run the model](#model-unavailable)
- [Out of Claude or OpenCode usage](#claude-usage)
- [An attempt to answer failed](#attempt-failed)
- [Something's wrong on my side](#something-wrong)
- [My settings were saved, but I couldn't start](#couldnt-start)
- [Slack's tab needs a reload](#slack-reload)
- [A program is missing, or Misha needs a restart](#program-missing)
- [Misha was updated](#updated)
- [Your data was saved by a newer Misha](#newer-data)
- [Misha Browser and Misha can't talk](#bridge-versions)
- [A linked folder is unavailable](#linked-folder)
- [A connector needs you to sign in](#integration-sign-in)
- [A tool isn't available](#tool-not-available)
- [A review you asked for is waiting for GPT](#gpt-review-waiting)
- [What I think with can't list models or refuses a choice](#model-choice)
- [Your settings changed since you loaded them](#settings-changed)
- [I couldn't set myself up in Claude Code or OpenCode](#install-refused)
- [Something waiting for your OK didn't go as approved](#approvals)
- [A post is Not confirmed or Didn't go out](#send-not-confirmed)
- [Pills and cards that need nothing from you](#nothing-to-do)
- [Asking for help](#asking-for-help)

## "Enter your invite key to use Misha." {#invite}

Misha runs nothing until an invite key is verified on this Mac, and it checks the saved key again each time it starts. The window shows **Get started** with **Paste your invite key** and one of three lines:

| The window says | Do this |
| --- | --- |
| "Enter your invite key to use Misha." | No key is saved yet. Paste the key from your invitation and click **Activate**. |
| "This invite key isn't valid. Paste the key from your invitation, or ask the person who invited you for a new one." | The key doesn't verify. Copy the whole key again and paste it; if it still isn't valid, ask whoever invited you for a new one. An invalid key saves nothing. |
| "Misha couldn't read your invite at ...", with the file's path and a reason | A saved key exists, but its file can't be read. Fix what the reason names, such as the file's permissions, or delete the file it names and paste your key again. |

It worked when the window shows "Invited as" with your invite's email and Misha starts. [Activate your invite](/start/get-started#invite) walks through the first activation.

## "Misha needs an invite. Open Misha and paste your invite key." {#invite-session}

A Claude Code or OpenCode session says this when it calls Misha's tools while Misha has no verified invite, so none of them work. Open Misha from the menu bar and activate your key as [above](#invite). It worked when the session's next call to a Misha tool answers.

## Which card Home shows {#which-card}

Home shows one status card at a time, the first that applies in this order: "Something's wrong on my side.", "I can't hear Slack.", "I'm paused.", "I'm connecting to Slack.", "I can't think: Claude Code is signed out.", "I couldn't check whether Claude Code is signed in.", "I can't think: Claude Code can't run ...", with the model, and "I'm out of Claude usage until...", the last four naming OpenCode when that is the runtime your clone uses. Fixing one problem can uncover the next. A pause you set stays until you resume it: signing in again, getting Slack back or waiting out a usage limit doesn't resume Misha. "I'm listening in Slack." comes back only once none of these is left.

## "I can't hear Slack." {#slack-unheard}

Home's card says **Not hearing Slack** and gives one of four reasons. While it shows, the clone answers nothing. Misha also shows a desktop notification, "Misha can't hear Slack", and, when it can still post, a notice in your self-DM. The card waits out a short grace period, so starting Misha or reloading Slack doesn't raise it. Until then Home says "I'm connecting to Slack." and "Nothing anyone writes in Slack reaches me until I'm connected.", and the window's sidebar and the menu bar's Misha menu say "connecting to Slack"; there is nothing to do yet.

| The card says | Do this |
| --- | --- |
| "No Slack tab is open and signed in to Shop..." | Click **Open Slack** (or **Open Slack in Chrome** or **in Brave**) and sign in. |
| "Slack is open, but I lost my hold on its tab..." | Open a fresh Slack tab, or reload the one you have. The same words show when the extension's own storage is failing, so if the card stays, [ask for help](#asking-for-help). |
| "Your browser isn't running, or my extension in it isn't..." | Open Slack in the browser that has the Misha Browser extension. |
| "Slack in your browser is signed in as someone else, so I stopped rather than answer as them." | Sign in to Slack as yourself again. Misha answers as one Slack account at a time, the one **Settings › Where I answer as you** names, and won't answer as anyone else. |

When Misha Browser and Misha can't talk, for example right after an update, the card gives Misha's sentence for that instead of a reason, with **Open Extensions**: see [Misha Browser and Misha can't talk](#bridge-versions).

It worked when the Slack card leaves Home and a notification says "Misha hears Slack again", with how long the outage lasted.

Only messages the extension captured can reach Misha later. While no Slack tab was signed in as you, the browser was closed or a tab's capture was lost, the extension captured nothing, and Misha doesn't go back for those messages: it sees them only when it reads that conversation to answer something new there. When the extension kept capturing but couldn't hand messages over, or its storage was failing, it holds what it captured and hands it over once Misha hears it again, though a browser restart while its storage fails can lose some. The card can't tell you which messages were kept, so after an outage check Slack for requests that matter and ask again where the clone hasn't answered. Quitting Misha with the browser still open is different: the extension keeps up to 2,000 messages until Misha takes them in.

## Missed messages while the Mac slept {#mac-slept}

While the Mac sleeps, the browser captures nothing and the clone answers nothing, and Misha doesn't go back for those messages after it wakes. No card says so. Answer them yourself or ask again. To stay covered, see [Keep it running](/start/get-started#keep-it-running).

## "I'm paused." {#paused}

The clone answers only your self-DM commands, starts no workers and tries to stop the ones it started. The window, the menu bar, `pause` in your self-DM and Misha's setup tool in Claude Code or OpenCode can all pause it. Click **Resume** on Home, or send `resume`. It worked when the paused card leaves Home: it shows "I'm listening in Slack." or the next problem in [the order above](#which-card). Requests queued before the pause continue now; an ordinary message processed while it was paused wasn't kept, so ask again where one matters. If the card says a worker couldn't be stopped, see [Pause Misha](/operate/manage#pause).

## "I can't think: Claude Code is signed out." {#claude-signed-out}

The card names the runtime your clone uses, Claude Code or OpenCode, and this section reads the same for both. The clone runs on your own sign-in to it, and that sign-in on this Mac ended, so the clone can't answer. Click **Sign in to Claude** or **Sign in to OpenCode**, which opens Terminal with `claude auth login` or `opencode auth login`, and finish signing in there. On OpenCode, reconnect the provider of the model chosen on **Settings › What I think with**.

It worked when **Extensions › What I can't run without** shows your clone's runtime as **Signed in** and the card leaves Home. Messages queued while the runtime was signed out are answered once the clone can think again, after you resume if you paused it. An ordinary message Misha processed while paused wasn't queued, so ask again where one matters.

## "I couldn't check whether Claude Code is signed in." {#sign-in-check-failed}

The card shows **Couldn't check Claude Code** or **Couldn't check OpenCode**, with the error that kept the check from answering, such as OpenCode not answering in time, or OpenCode offering the model's provider from its configuration without saying whether it has a key. It doesn't mean you are signed out. Misha checks again by itself every few minutes. Fix what the error names, then click **Check again**. When OpenCode offers the provider but can't say whether it has a key, restore that provider's sign-in with `opencode auth login`, or pick another offered model on **Settings › What I think with**, and then check again. Don't put a key into the provider's configuration for this: the clone runs on a configuration of its own, which never takes your keys. It worked when the card leaves Home. If the same error comes back, [ask for help](#asking-for-help) with its wording.

## "I can't think: Claude Code can't run ..." {#model-unavailable}

The card names the runtime your clone uses and the model chosen on **Settings › What I think with**, with the reason the runtime doesn't offer that model now: OpenCode doesn't know the model's provider, its configuration turns the provider off, or it offers no way to sign in to it. The clone can't answer until it can. Click **Open Settings** and choose another model, or fix what the reason names and check again. It worked when the card leaves Home. Messages that arrived meanwhile waited and are answered once the clone can think again.

## "I'm out of Claude usage until..." {#claude-usage}

Your Claude plan's usage limit ran out, or on OpenCode your provider's, and the card shows when it resets. Misha still hears Slack, keeps what arrives, and tells you in your self-DM. It never switches runtime or model by itself. You can wait for the reset, or choose another working runtime on **Settings**, or send `use claude code` or `use opencode` in your self-DM; either starts a fresh conversation, and your settings commands still work while usage is limited. Changing only the model keeps that runtime's pause.

It worked when the reset time passes and the card leaves Home. The messages that waited are answered then, possibly hours after they were written, or after you resume if you paused Misha meanwhile.

## "Attempt failed in ..." {#attempt-failed}

Under **Working on now**, a row says an attempt to answer a message failed, with where, what kind of message it was and who wrote it, and Misha's own short words for what went wrong. The full error is in Misha's log, in `~/.misha/logs` ([where to find it](/operate/manage#activity)). "Attempt failed in ..." with a pill such as "Attempt 1 of 3 failed" means another attempt remains: Misha tries again by itself once it is running, not paused and able to use its runtime. "Last attempt failed in ..." means no attempts remain and Misha won't try it again. Misha then queues a notice about it for your self-DM, unless what failed was itself a notice for you. If the message still needs an answer, answer it yourself or ask the clone again. If attempts keep failing, [ask for help](#asking-for-help) with the words the row shows.

## "Something's wrong on my side." {#something-wrong}

The card shows **Not running** and a plain error: Misha couldn't read its settings or its runtime failed. Click **Restart Misha**. It worked when the card shows any other state. If the same error comes back, Misha can't serve until its cause is fixed; [ask for help](#asking-for-help) with the error's wording.

## "My settings were saved, but I couldn't start." {#couldnt-start}

Get started says this on **Let me hear Slack**, with the reason, when Misha saved its settings for your Slack account but couldn't start answering as it. The lead line above the steps says "I couldn't start. Restart me to try again.", the step offers **Restart Misha** instead of **Go to Home**, and Home shows the same problem as ["Something's wrong on my side."](#something-wrong) Click **Restart Misha**. After restarting, open Misha from the menu bar. It worked when Home no longer shows "Something's wrong on my side." If Home shows another status card, follow its section on this page. If the same reason comes back, [ask for help](#asking-for-help) with its wording.

## "Slack's tab needs a reload before I can use it." {#slack-reload}

Get started shows this while Misha sets itself up, when the Slack tab was opened before the Misha Browser extension could watch it. Click **Reload Slack**, which opens Slack again in the browser with the extension, wait for Slack to load, then click **Check again**. It worked when Let me hear Slack shows **Done**.

## A program is missing, or Misha needs a restart {#program-missing}

**Extensions › What I can't run without** marks what Misha can't run without (the runtime the clone runs on, Claude Code or OpenCode, git, the browser extension with its helper, and Slack) as **Missing** when it isn't found. A program you added from the Catalogue, such as the GitHub CLI, shows **Not installed** under **Added tools**. Each card offers its next step, such as **Get Claude Code**, **Get OpenCode**, **Get the GitHub CLI**, **Show the extension** or **Install the helper**. The menu bar's **Programs** list says where Misha found each program it uses, or where it looked; a connector's program, such as `aws`, shows only while that connector is on.

Misha runs the programs it found when it started. When the runtime the clone runs on was missing, Misha looks for it every few seconds while Get started or Extensions is on screen, and once it finds it the card says "I found it, but I started before it was installed. Restart me to use it." For any other program you install while Misha runs, click **Check again** on Extensions. Click **Restart Misha** when the card offers it. It worked when the card shows its ready word, such as **Signed in** or **Found**. [What Extensions checks](/reference/settings#detection) lists every item.

## "Misha was updated." {#updated}

| The message says | Where | Do this |
| --- | --- | --- |
| "Misha was updated. Restart this Claude Code or OpenCode session." | A Claude Code or OpenCode session that was open before the update | Restart that session. It loads the new version as it starts. |
| "Misha was updated. Quit Misha and open it again." | Misha itself, when the app on disk is no longer the copy that is running | Click **Quit Misha** in the menu bar's Misha menu, then open Misha again. |

It worked when the message doesn't come back. [Updates](/operate/manage#updates) says how Misha updates.

## "Your Misha data was saved by a newer Misha. Install the latest Misha, then open it again." {#newer-data}

The menu bar shows this after "Misha could not start:" when you open an older build than the one that last used your data: a newer build upgraded `~/.misha/misha.db`, and its changes go forward only. Download [the latest release](https://github.com/dumdummisha/desktop-downloads/releases/latest), replace the app with it as in [Download and install](/start/get-started#download), and open it. It worked when Misha starts.

## "Misha Browser is older than Misha, so they can't talk." {#bridge-versions}

Misha Browser, its helper and Misha check that they speak the same version when they connect. Misha Browser comes with Misha and is loaded unpacked from inside the app, so an update of Misha reaches your browser only once the running extension is reloaded, and sometimes its helper restarted. When they don't match, Misha says which side is behind and what to do. The sentence shows on Home's "I can't hear Slack." card in place of the reason, with **Open Extensions**; on Misha Browser's card on **Extensions**, marked **Can't connect**; and in the "Misha can't hear Slack" notification and self-DM notice. Its steps name the extensions page of each browser that has the helper:

| The message starts | What it means | Do this |
| --- | --- | --- |
| "Misha Browser is older than Misha, so they can't talk.", or with one browser "Misha Browser in Chrome is older than Misha" | The extension running in your browser is the old one. | Click the reload button on Misha Browser's card on `chrome://extensions` or `brave://extensions`, in the browser you use for Slack. That is the whole fix. |
| "The helper that connects Misha Browser to Misha is still running an older version, so it can't talk to Misha." | The browser still runs the old helper. | Quit the browser and open it again so its new helper starts, then click the reload button. When both Chrome and Brave have the helper, quit both completely, then reopen the one you use for Slack and reload there: an old helper in the other browser keeps the connection from the new one. |
| "Misha is older than Misha Browser, so they can't talk." | The Misha that runs is behind the extension. | Open the current Misha, updating it first if it isn't current. Then quit and reopen the browser, both browsers by the rule above, and click the reload button. |
| "Misha is older than the helper that connects Misha Browser to it, so they can't talk." | The running Misha is older than the helper installed for it. | Quit Misha and open it again. Update Misha only if the message comes back. |
| "Misha, Misha Browser and its helper couldn't check that they speak the same version, so they can't talk." | The versions couldn't be compared. | Quit and reopen the browser, both browsers by the rule above, then click the reload button. If they still can't talk, open the current Misha, updating it first if it isn't current, and do both steps again. |

When no browser has the helper, the message includes "Click Install the helper on Extensions in Misha.", preceded by "Open the current Misha first, updating it if it isn't current." when Misha is the side behind. Click **Install the helper**, and the message then shows the next step for the browsers the install registered.

The reload button on Misha Browser's card loads the extension's new code at once. Reloading a Slack tab doesn't. Misha doesn't offer a browser restart in its place, because whether a restart loads the new code depends on the extension version you had and on a check the extension makes when it starts. Don't load the extension again or copy its folder out of the app: **Show the extension** shows the current folder, and its steps start with the reload for someone who has just updated. The title of the extension's own toolbar button can give other steps, such as waiting for a store update; follow Misha's sentence instead.

It worked when **Extensions › What I can't run without** shows the browser extension as **Running** and Home no longer says "I can't hear Slack." Signing in again doesn't help here. If the message stays after its steps, [ask for help](#asking-for-help) with its wording.

### After updating to Misha 0.1.2 {#to-0-1-2}

The Misha Browser that comes with Misha 0.1.2 speaks a newer version of the bridge than the one earlier versions of Misha brought, so after updating from 0.1.0 or 0.1.1 Slack stays disconnected until the extension has been reloaded once. Open Misha's **Extensions** and follow the sentence on Misha Browser's card. If it says the helper is older, quit the browser completely first, or both Chrome and Brave when both have the helper, and reopen the one you use for Slack. Then click the reload button on Misha Browser's card in that browser.

From this version on, each time the extension starts it checks whether its folder holds a different version, and it can reload itself once for that version. The reload button still loads the new code at once, also when that check or its reload didn't finish.

## A linked folder is unavailable {#linked-folder}

Misha refuses to link a folder, or can't read one you linked, when a check fails, and its message names the check. Link the repository's real top-level folder by its full path, not a symlink, a subfolder or a shallow clone. Give its remote as `host/owner/name`, matching the fetch and push addresses of one of its git remotes, or leave the remote empty only if the repository has none. A folder that overlaps Misha's own data folder can't be linked. **Choose folder…** says what it found: "That folder isn't a git repository." (pick the repository's top-level folder), "It has no remote, so none." (fine for local work), or "The remote origin isn't host/owner/name. Write it yourself." (type the remote). If the folder moved, remove its old entry on **Settings › Repositories**, then add its new full path and remote; removing an entry leaves the folder itself alone. If a folder was replaced at the same path, correct the check the message names instead. If a worker can't reach the remote to start its worktree, restore that access and ask again; Misha doesn't start a worker from an older local branch instead. [Settings and commands](/reference/settings#linked-folders) lists the rules.

## A connector needs you to sign in {#integration-sign-in}

Home's **Needs you** lists, for example, "Jira needs you to sign in" with "I can't use Jira until you do.", and its card under **Extensions › Added tools** shows **Needs sign-in** with "Jira is not signed in". When a sign-in you had stopped working, Home says "Jira needs you to sign in again" and the card says "Jira's sign-in no longer works". AWS says "again" only when the AWS CLI reports that its sign-in expired or was refused; with no saved sign-in it is a first one. While Misha holds no AWS session there is nothing to sign in to, so the AWS card offers no sign-in; it asks once AWS work needs one. A connector you haven't added has no card: add it from the **Catalogue** first. Fill in any field on the card, such as Jira's site, then click its sign-in button, such as **Sign in to Jira**, or **Open Extensions** on Home's card. The sign-in happens in that service's own program or browser page, never in Misha.

Once the browser has opened, the page says so, for example "Opened Google's sign-in in your browser: approve it there." If it couldn't start, the card says why, such as "I couldn't open Jira's sign-in: it failed with ..."; try again, and if it keeps failing, [ask for help](#asking-for-help). When it says the sign-in needs an OAuth client or app of your own and its file isn't there, or that it can't read that file, create or correct it as [Make it yours](/use/make-it-yours#oauth-client) describes; the card's **How to set it up** link opens that section. Extensions checks again every 3 seconds for two minutes after a sign-in starts, and when you click **Check again**. It worked when the card shows **Works** and the item leaves Home. Requests that needed the service meanwhile may have been answered without it; ask again.

If a connector's card shows **Can't tell** with "...'s check failed with an invalid result", naming the connector, Misha couldn't read the result of that connector's check. That doesn't mean you are signed out, and the card keeps its sign-in button. Click **Check again**, and if it repeats, [ask for help](#asking-for-help) with that wording.

## A tool isn't available {#tool-not-available}

When the clone or a worker reports it doesn't have a tool while **Extensions** shows the service ready, signing in again won't help: the tool isn't offered to that agent. The connector may not be added in the **Catalogue**, the tool may not be served to workers or to that worker's profile, or it isn't among the clone's own tools. After you add a connector, restart an agent session that still lists its old tools; removing one refuses further calls even in a session that still lists them. **Browser control** serves your own agent sessions and workers you start there, never the Slack clone or the workers it starts. An expired sign-in shows on Home instead, as [above](#integration-sign-in).

## A review you asked for is waiting for GPT {#gpt-review-waiting}

A new account's default Routines ask for a review in a separate session, on the other provider when both Claude Code and OpenCode are set up for workers. A review on a GPT model, whether those Routines or your request ask for it, needs OpenCode signed in to that model's provider, with usage left. When it isn't, the review waits, there's no Home card for the wait, and you learn of it from what the clone reports.

Add **GPT** from the **Catalogue** on Extensions, and check its card under **Added tools**: it shows **Signed in** once OpenCode is signed in to OpenAI. Sign in with **Sign in to OpenAI** if it says so, or wait for the reset the worker reports. Whether the waiting review then starts by itself isn't established, so if nothing moves once the model works again, ask the clone in the same thread to continue.

## What I think with can't list models or refuses a choice {#model-choice}

If the card can't list models, restore the runtime or the provider connection and click **Try again**. Choose a model and effort the list offers. A refused switch names what failed: the runtime or model may be unavailable, the effort may not be offered, a linked path may contain `*`, `?` or `\`, or the compaction limit may be too high. Correct what the message names and try again; Misha doesn't substitute another model.

## "Your settings changed since you loaded them. Nothing was saved." {#settings-changed}

A Slack command or the setup command changed your settings after the window loaded them, so your change was refused rather than applied to settings you hadn't seen. The window now shows the current settings and keeps what you typed: check them and save again. It worked when the save goes through without the message. [Revision conflicts](/reference/settings#revision-conflicts) explains why.

## "I couldn't set myself up in Claude Code or OpenCode" {#install-refused}

Each time Misha starts, it brings misha-core, its bundled extension, and the connectors you added into line in Claude Code and OpenCode: installed where they aren't yet, updated where they are, whatever their version. Adding or removing a connector does the same. Home and the menu bar show what failed in that start. The message's wording says which case you're in:

| The message says | What it means | What to do |
| --- | --- | --- |
| "misha-core ... was not installed and ... stays, because you changed the folder ..." | The update was refused because you replaced a folder of the installed version with a symlink or a file, and Misha doesn't write through your replacement. The installed version stays in place and recorded; Misha doesn't check that it still works with your replacement. | Move your own files out of the way, put the named folder back as a real folder, then quit and reopen Misha, which tries the update again as it starts. It worked when the message doesn't come back. |
| "...'s agents keep their earlier tools, because you changed ..." or "...'s agents were not re-rendered: ..." | misha-core installed or updated, but another Misha extension's agents weren't brought up to date with it. | Fix the file or folder the message names, then quit and reopen Misha, which tries again as it starts. If the message comes back, [ask for help](#asking-for-help) with its wording. |
| Anything else | The installer's own error, on a first install or an update. | Quit and reopen Misha, which tries again as it starts. If the message comes back, [ask for help](#asking-for-help) with its wording. |

## Something waiting for your OK didn't go as approved {#approvals}

A card under Home's **Waiting for your OK** says what happened to what you approved:

| The card says | What it means | What to do |
| --- | --- | --- |
| "What I'd send changed after I asked you, so you can't approve it as it is." | What would go out now isn't what the card showed when the clone asked. | **Decline** it, or **Ask for changes**. |
| "What I'd send changed after you approved it, so I didn't send it." | It changed between your **Approve** and the send, so nothing went out. | Ask the clone again if it still matters. |
| "Approved. It goes out when you resume me." | Misha is paused. | **Resume** when you want it sent. |
| "Approved. It goes out once Slack is back." | Misha can't hear Slack. | See [I can't hear Slack](#slack-unheard). |
| "Not everything went out." | Part of it was sent and part wasn't. | Check the conversation in Slack and say the rest yourself, then **Dismiss**. |
| "Approved, but it didn't start: ..." or "Approved, but I can't tell whether it started." | Approved work didn't start, or Misha can't tell. | Check **Working on now**; ask the clone again if the work isn't there, then **Dismiss**. |

## A post is Not confirmed or Didn't go out {#send-not-confirmed}

In Home's **Recently**, a post marked **Not confirmed** went out without a reply from Slack that proves it arrived, or Misha stopped while sending it. Misha never sends it again by itself. Open the conversation in Slack and look. If the message is there, it arrived, whatever the mark says; if not, say it yourself or ask the clone again. **Didn't go out** means Slack refused the post, or no Slack tab was signed in to send it, so nothing was posted. "Couldn't answer Emma Lee in #shop-backend" means the clone gave up on a message. In both cases, the person is still waiting for an answer.

## Pills and cards that need nothing from you {#nothing-to-do}

- **"... unlike your Slack"** and **"... not checked yet"** pills on Home's status card, with **What my checks with Slack mean** under them, show only while **Settings › For whoever maintains me › Show my checks with Slack** is on. They are for whoever maintains Misha; nothing in them is yours to do. "... unlike your Slack" names a kind of request Misha sends to Slack that isn't quite like the one your Slack page sends, and the pill goes once your Slack page sends one like Misha's. "... not checked yet" names a kind your Slack page hasn't sent since the extension started.
- **"My last cleanup left something in place"** in **Needs you** lists, under **What, and why**, paths Misha's cleanup didn't delete and why. It looks at them again at its next cleanup, and they don't stop the clone from answering.
- **Sleep setting** with the minutes, under **Pause Misha** on **Settings**, means the Mac is set to sleep and the clone is offline while it sleeps. If `caffeinate` or another app keeps the Mac awake, ignore it; otherwise change the sleep setting as [Keep it running](/start/get-started#keep-it-running) says.

## Asking for help {#asking-for-help}

There is no support desk or response-time promise. Email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai), or use **Book a call with Michal** on the [Dumdum Misha website](https://dumdummisha.ai). Describe the state in Misha's own words, the steps you took, and a made-up example that reproduces it. The full error is often in Misha's log in `~/.misha/logs`; quote only the lines that matter. Don't paste Slack conversations, sign-in output, Misha's database, whole log files or unedited screenshots, because they carry other people's messages and your accounts.
