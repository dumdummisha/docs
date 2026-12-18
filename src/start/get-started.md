---
title: Get started
description: "From a download to your clone's first reply in your self-DM: what you need, the four steps in Misha's window, your first request and the approval on Home, and what to keep running."
prev:
  text: Try it
  link: /start/try
next:
  text: Home
  link: /use/home
---

# Get started

Setting up takes four steps in Misha's window: your AI app, your browser, your Slack account and, if you want one, a project. Then you write a first request to yourself in Slack and approve the reply on Home.

## What you need {#requirements}

- A Mac.
- Chrome or Brave, with Slack signed in there. Misha reads and writes Slack through an extension in that browser.
- One of four AI apps, installed and signed in on this Mac: [Claude Code](https://claude.com/product/claude-code), [OpenCode](https://opencode.ai/), [Codex](https://developers.openai.com/codex) or [Antigravity](https://antigravity.google/). Your clone runs on the app you pick. Misha doesn't check that it is installed or signed in during setup; when an answer can't run, Home says why.

## Download and install {#download}

If you used Misha 0.1, [uninstall it first](#from-misha-0-1).

Download Misha from [the downloads page](https://github.com/dumdummisha/desktop-downloads), then open `Misha.app`. Its window opens on the first step of setup, and a Misha icon appears in the menu bar.

Misha keeps what it owns in `~/.misha/app`: its settings, conversations and the records of its workers. It installs one thing outside that folder, the helper the browser extension uses to reach Misha (the native host). That helper is a launcher in `~/.misha/browser-bridge` and a registration file in each of Chrome's and Brave's `NativeMessagingHosts` folders, for each of them that has a profile on this Mac. Misha writes nothing into the configuration of any of the four AI apps. [Remove Misha](/operate/manage#remove) lists what deleting it takes with it, and [Privacy](/privacy) says where your data goes.

While Misha starts, the window says "Starting Misha…". If it can't start, the window says why and offers **Retry**; [Troubleshooting](/operate/troubleshooting) explains each message.

## The four steps {#first-run}

First run shows one step at a time, with no Back or Next. If you quit during setup, Misha returns to the step you reached. Browser and Slack move on by themselves once they are done.

### 1. Your AI {#your-ai}

The window asks "Which AI should answer in Slack?" and shows a card for each of Claude Code, OpenCode, Codex and Antigravity. Click **Use Claude Code**, **Use OpenCode**, **Use Codex** or **Use Antigravity** on the one you want; **Install guide** opens that app's own page. The chosen card says "Chosen", and **Continue** moves on once one is chosen.

<figure class="shot"><img class="shot__image" src="/captures/v2-first-run-your-ai.png" alt="The Your AI step with four cards for Claude Code, OpenCode, Codex and Antigravity; Claude Code is chosen and a Continue button follows." width="2200" height="1320" loading="lazy" decoding="async"><figcaption class="shot__caption">The Your AI step, with Claude Code chosen as an example.</figcaption></figure>

Misha selects a model for the app when it can. If Home later says "Choose a model for" your app, choose one under **Settings › Your AI** before you send your first request. The same page changes the app, the model and the effort later.

### 2. Browser {#browser}

The window asks you to add Misha's extension to your browser. Misha has already installed the helper the extension talks to, so what is left is adding the extension to Chrome or Brave. The step moves on by itself when the extension connects.

<figure class="shot"><img class="shot__image" src="/captures/v2-first-run-browser.png" alt="The Browser step, which waits for the extension to connect and shows how to get and load it." width="2200" height="1132" loading="lazy" decoding="async"><figcaption class="shot__caption">The Browser step, which moves on by itself when the extension connects.</figcaption></figure>

#### Add the extension {#hear-slack}

In Chrome or Brave, whichever has Slack signed in, open the [Misha Browser listing in the Chrome Web Store](https://chromewebstore.google.com/detail/nhedacaoeaehebjdjbppfhfcofmmijbn) and add it from there. [Browser permissions](/reference/permissions) lists what the extension asks for. If a Slack tab was already open in that browser, reload it once: until it reloads, it shows as signed in but Misha doesn't hear its messages.

The step's own **Get the extension** button opens the extension's source on GitHub, with steps to load a copy by hand. You don't need them when you add the extension from the store.

If the helper couldn't be installed, the step shows "I couldn't install the helper my extension reaches me through:" and the reason. Fix what the reason names, then quit Misha and open it again; [Troubleshooting](/operate/troubleshooting) has the causes.

### 3. Slack {#slack}

With the extension connected, the window asks you to open Slack in the browser that has it and sign in to your workspace. **Open Slack** opens Slack through macOS, in your default browser; if that isn't the browser with the extension, open Slack there yourself.

<figure class="shot"><img class="shot__image" src="/captures/v2-first-run-slack.png" alt="The Slack step asking you to open Slack in the browser with the extension, with an Open Slack button." width="2200" height="744" loading="lazy" decoding="async"><figcaption class="shot__caption">The Slack step before a signed-in Slack tab has been found.</figcaption></figure>

When the extension sees exactly one Slack account, Misha chooses it and the step moves on by itself. When it sees several, the window asks "Which Slack account should I answer as?" and lists them by workspace name: click **Use this account** on yours. Accounts in workspaces with the same name also show their Workspace ID and Member ID, so you can tell them apart. The Workspace ID is the part after `app.slack.com/client/` in the browser's address; your Member ID is under your profile picture › Profile › ⋮ › Copy member ID.

<figure class="shot"><img class="shot__image" src="/captures/v2-first-run-slack-accounts.png" alt="The Slack step asking which account to answer as, with two Acme workspaces told apart by their IDs and a Use this account button on each." width="2200" height="1092" loading="lazy" decoding="async"><figcaption class="shot__caption">The Slack step when the extension sees several accounts. Both are named Acme, so their IDs tell them apart.</figcaption></figure>

Misha answers as one Slack account. Messages to any other account the browser is signed in to are not answered.

### 4. Project {#project}

The last step asks "Want a project for one team or area?" It is optional. A project has its own channels, people and folders, and in its channels Misha answers only its people and you. [Projects](/use/projects) explains how a message finds its project.

To create one, give it a name such as Shop and add what you know now under **Channels**, **People** and **Folders**. Click **Create Shop and start**, with the name you typed. To go without one, click **Skip and start**. Either button finishes setup, and you can add projects any time in Settings.

The step also states the starting settings. Misha asks before posting, reacting, sending a file or starting work. Its messages carry `:misha:`. Unless you changed the channel or people switches here, only you can start work and Misha doesn't watch extra channels. [Make it yours](/use/make-it-yours) changes these in Settings. The Slack account you chose stays as chosen.

<!-- Retake this capture after the app's ProjectStep copy fix: its text says everything else uses General. -->
<figure class="shot"><img class="shot__image" src="/captures/v2-first-run-project.png" alt="The Project step with the name Shop, two channels, two people and two folders, and the buttons Create Shop and start and Skip and start." width="2200" height="3774" loading="lazy" decoding="async"><figcaption class="shot__caption">The Project step with a made-up Shop draft. The switches for answering without a mention and for starting work are off. This screenshot's line "everything else uses General" leaves out DMs: a DM from someone listed in exactly one named project goes to that project.</figcaption></figure>

### The Settings welcome {#welcome}

After setup, Settings opens once with the banner "Setup is done: your configuration is ready." **Go to Home** opens Home; **Stay and explore** keeps you on Settings. The banner stays until you dismiss it or move to another page in Misha, and then it doesn't return.

<figure class="shot"><img class="shot__image" src="/captures/v2-settings-welcome.png" alt="Settings right after setup, with the banner Setup is done and the buttons Go to Home and Stay and explore." width="2200" height="1864" loading="lazy" decoding="async"><figcaption class="shot__caption">Settings right after setup, with the one-time banner.</figcaption></figure>

Settings has three tiles that apply to every project (**Your AI**, **Approval and voice** and **This Mac**), then one tile per project, General included, and **New project**.

<figure class="shot"><img class="shot__image" src="/captures/v2-settings.png" alt="Settings later on, with the tiles Your AI, Approval and voice and This Mac, and the projects General, Shop and Mobile." width="2200" height="1532" loading="lazy" decoding="async"><figcaption class="shot__caption">A later example of Settings, with more projects and different settings than right after setup.</figcaption></figure>

## Your first request {#first-reply}

**Require my approval** starts on, so the clone's first reply waits for you on Home instead of posting by itself.

1. Open Home and check that the status says "I'm listening in Slack." Misha doesn't answer a message written before it began listening, so write after that.
2. In Slack, in the browser with the extension, open your direct message to yourself and write a request that needs an answer, such as "Reply to me here with one line so I know you're listening."
3. Misha adds no `:misha-looking:` reaction while **Require my approval** is on, so nothing shows in Slack yet.
4. Open Home. Under **Waiting for your OK**, find the card titled "Reply in your DM with yourself". It shows the text exactly as it would be posted, under the marker. Click **Send reply**.

The reply arrives in your self-DM, in italics after the marker. That is your clone working. **Decline** drops the reply. **Add a note to my decline** opens a field, and **Decline with note** sends it and asks the clone to try again with it. [Home](/use/home) covers approvals in full, including what an approval covers and the notification offer Home shows once it has something under Recently.

If no card appears, check the status block at the top of Home, and see [Troubleshooting](/operate/troubleshooting).

## Keep it running {#keep-it-running}

- **Keep Misha running.** It answers only while it runs. **Quit Misha** in the menu bar stops it. **Open at login**, in **Settings › This Mac** and in the menu bar's Misha menu, opens Misha when you log in.
- **Keep the browser with the extension open, with a Slack tab signed in to the account you chose.**
- **Expect no catching up.** Misha doesn't answer messages written before it began listening or while it was paused, and it keeps no queue of them. Answer those yourself or ask again.
- **Pause when you need quiet.** Click **Pause** in the window or **Pause Misha** in the menu bar, and **Resume** or **Resume Misha** to start again ([Control and maintain Misha](/operate/manage#pause)).

## If you used Misha 0.1 {#from-misha-0-1}

Misha doesn't read or convert 0.1's settings or data, so you set up again from the first step. Uninstall 0.1 before you replace it:

1. In 0.1, choose **Uninstall Misha…** from the menu bar's Misha menu or at the end of **Settings**.
2. The box **Keep Misha's database** starts unticked, so the uninstall deletes 0.1's database. Tick it only if you want the file kept; this version doesn't import it.
3. Read the final list of what stayed. 0.1 leaves what you changed after it added it, such as edited files in Claude Code and OpenCode.

If 0.1 removes the shared browser helper, other programs that use it lose their Slack connection until Misha installs the helper again.

What 0.1 had is gone: invite keys, the bundled connectors and Extensions page, and the **Uninstall Misha…** command. Misha still updates itself ([Updates](/operate/manage#updates)). Misha adds nothing to Claude Code or OpenCode, and your workers use the MCP servers you already have. Two Mishas can't both hear Slack on one Mac, so run only one.

## Next {#next}

[Home](/use/home) is where you spend most of your time with Misha: what waits for your OK, what is running and what just happened. [Make it yours](/use/make-it-yours) covers the settings.
