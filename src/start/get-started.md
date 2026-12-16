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
- One of four AI apps, installed and signed in on this Mac: [Claude Code](https://claude.com/product/claude-code), [OpenCode](https://opencode.ai/), [Codex](https://developers.openai.com/codex) or [Antigravity](https://antigravity.google/). The clone and its workers run on the one you pick. Misha doesn't check that it is installed or signed in during setup; when an answer can't run, Home says why.

## No invite key {#invite}

Misha has no invite key, account or licence check. Download it, open it, and the window opens on the first step. A new version is a new download.

## Download and install {#download}

Download Misha from [the downloads page](https://github.com/dumdummisha/desktop-downloads), then open `Misha.app`. Its window opens on the first step of setup, and a Misha icon appears in the menu bar.

Misha keeps what it owns in `~/.misha/app`: its settings, conversations and the records of its workers. It installs one thing outside that folder, the helper the browser extension uses to reach Misha (the native host). That helper is a launcher in `~/.misha/browser-bridge` and a registration file in each of Chrome's and Brave's `NativeMessagingHosts` folders, for each of them that has a profile on this Mac. Misha writes nothing into Claude Code's or OpenCode's own configuration. [Remove Misha](/operate/manage#remove) lists what deleting it takes with it, and [Privacy](/privacy) says where your data goes.

While Misha starts, the window says "Starting core…". If it can't start, the window says why and offers **Retry**; [Troubleshooting](/operate/troubleshooting) explains each message.

## The four steps {#first-run}

First run shows one step at a time, with no Back or Next. It can't be left unfinished: the window shows the step you reached until you finish the last one, and closing Misha and opening it again returns to that step. Browser and Slack move on by themselves once they are done.

### 1. Your AI {#your-ai}

The window asks "Which AI should answer in Slack?" and shows a card for each of Claude Code, OpenCode, Codex and Antigravity. Click **Use** on the one you want; **Install guide** opens that app's own page. The chosen card says "Chosen", and **Continue** moves on once one is chosen.

Until you choose a model, Misha runs the app's default one. **Settings › Your AI** changes the app, the model and the effort later, and every app behaves the same way.

### 2. Browser {#browser}

The window asks you to add Misha's extension to your browser. Misha has already installed the helper the extension talks to, so what is left is loading the extension in Chrome or Brave. The step moves on by itself when the extension connects.

#### Load the extension {#hear-slack}

<!-- Written once the extension's download is published. -->

If the helper couldn't be installed, the step shows "I couldn't install the helper my extension reaches me through:" and the reason. Fix what the reason names and open Misha again; [Troubleshooting](/operate/troubleshooting) has the causes.

### 3. Slack {#slack}

With the extension connected, the window asks you to open Slack in the browser that has it and sign in to your workspace. **Open Slack** opens it. The step moves on when Misha sees your signed-in Slack tab.

When the extension sees one Slack account, Misha chooses it. When it sees several, the window asks "Which Slack account should I answer as?" and lists them: click **Use this account** on yours. Two accounts with the same name also show their Workspace ID and Member ID, so you can tell them apart. The Workspace ID is the part after `app.slack.com/client/` in the browser's address; your Member ID is under your profile picture › Profile › ⋮ › Copy member ID.

Misha answers as one Slack account. Messages to any other account the browser is signed in to are not answered.

### 4. Project {#project}

The last step asks "Want a project for one team or area?" It is optional. A project has its own channels, people and folders, and in its channels Misha answers only its people and you; everything else uses General. [Projects](/use/projects) explains how a message finds its project.

To create one, give it a name such as Shop and add what you know now under **Channels**, **People** and **Folders**. Click **Create Shop and start**, with the name you typed. To go without one, click **Skip and start**. Either button finishes setup, and you can add projects any time in Settings.

The step also states the starting settings: Misha listens as your Slack account, asks before it posts, reacts, sends a file or starts work, puts the `:misha:` marker on its messages, lets only you start work, and answers your DMs and mentions without watching extra channels. All of it changes in Settings ([Make it yours](/use/make-it-yours)).

### The Settings welcome {#welcome}

After setup, Settings opens once with the banner "Setup is done: your configuration is ready." **Go to Home** opens Home; **Stay and explore** keeps you on Settings. Leaving the page any other way also ends the banner, and it doesn't return.

Settings has three tiles for every project (**Your AI**, **Approval and voice** and **This Mac**) and one tile per project, General included, plus **New project**.

## Your first request {#first-reply}

**Require my approval** starts on, so the clone's first reply waits for you on Home instead of posting by itself.

1. Open Home and check that the status says "I'm listening in Slack." Misha doesn't answer a message written before it began listening, so write after that.
2. In Slack, in the browser with the extension, open your direct message to yourself and write a request that needs an answer, such as "Reply to me here with one line so I know you're listening."
3. Misha reacts to your message with a looking reaction while it works (`:misha-looking:`, or 👀 where your workspace has no such emoji). The reaction isn't held; only what the clone writes is.
4. Open Home. Under **Waiting for your OK · 1** a card titled "Reply in your DM with yourself" shows the text exactly as it would be posted, under the marker. Click **Send reply**.

The reply arrives in your self-DM, in italics after the marker. That is your clone working. **Decline** drops the reply, and **Add a note to my decline** asks the clone to try again with your note. [Home](/use/home) covers approvals in full, including what an approval covers and the notification Home offers the first time.

If no card appears, Home's status block says what is wrong, such as "I can't hear Slack." or "I'm paused." [Troubleshooting](/operate/troubleshooting) explains each.

## Keep it running {#keep-it-running}

- **Keep Misha open.** It answers only while it runs. Closing its window quits it, and so does **Quit Misha** in the menu bar. **Open at login**, in **Settings › This Mac** and in the menu bar's Misha menu, opens Misha when you log in.
- **Keep the browser open with Slack signed in.** Without the extension or a signed-in Slack tab, Home says "I can't hear Slack."
- **Expect no catching up.** Misha doesn't answer messages written before it began listening or while it was paused, and it keeps no queue of them. Answer those yourself or ask again.
- **Pause when you need quiet.** Click Pause in the window or the menu bar, or type `pause` by itself in your self-DM and `resume` to start again ([Control and maintain Misha](/operate/manage#pause)).

## If you used Misha 0.1 {#from-misha-0-1}

This is a new app, and it doesn't read, convert or clean up what 0.1 left on your Mac. Set it up again from the first step. What 0.1 had is gone: invite keys, automatic updates, the bundled connectors and Extensions page, and the **Uninstall Misha…** command. Misha now adds nothing to Claude Code or OpenCode, and your workers use the MCP servers you already have.

If 0.1 is still installed, run its own **Uninstall Misha…** first, so it removes what it added to Claude Code and OpenCode. Two Mishas can't both hear Slack on one Mac, so only one should run.

## Next {#next}

[Home](/use/home) is where you spend most of your time with Misha: what waits for your OK, what is running and what just happened. [Make it yours](/use/make-it-yours) covers the settings.
