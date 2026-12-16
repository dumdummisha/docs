---
title: How Misha works
description: "What runs on your Mac, how Misha reads and posts in Slack without a Slack app, what goes to your model provider, what the clone and workers may do, what Misha keeps and what you control."
prev:
  text: Put Misha to work
  link: /use/workflows
next: false
---

# How Misha works

Misha is an app on your Mac. It reads and posts in Slack through your signed-in Slack tab, as your account, without a Slack app. A clone, a session of your own AI app, decides what to answer, and workers on the same Mac take on longer jobs. Nothing runs on a Misha server.

## What runs where {#what-runs-where}

[![Slack talks to your Slack tab with the Misha Browser extension; on your Mac the extension reaches the Misha app through a native host; the app gives messages to the clone, which makes every call through the app's gate and can start workers; outside the Mac the clone and workers reach your model provider, and workers reach your own accounts and servers.](/diagrams/what-runs-where.svg)](/diagrams/what-runs-where.svg)

- **The Misha Browser extension**, in Chrome or Brave, hears new messages in your Slack tab and makes the Slack calls Misha asks for. It reaches the app through the **native host**, a small helper Misha installs again at each start.
- **The Misha app** is the window and menu bar you see and a background part, core, that does the work: it routes each message to a project, keeps your settings and records, runs the gate and holds what waits for your OK on Home. It starts three servers of its own: one that talks to Slack through the extension, one that starts and follows workers, and one that reads code.
- **The clone** is one session of your AI app (Claude Code, OpenCode, Codex or Antigravity) that answers in Slack. Its only tool is the gate, so every read, post and worker start goes through Misha's checks ([what the gate allows](#clone-turns)).
- **Workers** are separate sessions of the same AI app, each doing one task. They run only for work you, or people you allow, ask for. A worker loads your whole setup, as a session you start yourself would: your instruction files, skills, agents, commands, hooks, plugins and MCP servers, along with your sign-ins. Misha adds its working rules to every worker: no fallbacks, no compatibility shims, no targeted fixes, every number with its source, verification in proportion, when to ask and when to decide, and no em dash. These are instructions, not locks: a brief may narrow them (read-only work, no merge) and never loosens them, and where your own instructions conflict with them, Misha's win.

The Mac has to be awake, with the browser open and Slack signed in. Misha answers only what it hears while it listens: a message written before it began listening, or while it was paused, is never answered later ([Keep it running](/start/get-started#keep-it-running)).

## Slack without a Slack app {#without-a-slack-app}

Misha has no Slack app, bot user or token of its own, so there is nothing for a workspace admin to approve, and in Slack its posts are yours. Your Slack session token stays in your Slack tab: only the extension's code inside that page uses it, sends it only to Slack's own address for that workspace and never passes it to the app ([where Slack's credentials go](/reference/permissions#where-slack-credentials-go)). The clone's calls carry the Slack activity session your own use of the tab has open, if any, and start or extend none of their own: the extension writes nothing to your Slack page's storage ([Slack identity](/privacy#slack-identity)).

The native host's socket sits in a folder only you can open, but any program you run on the Mac can connect to it and make the extension's Slack calls through your tab. That is why Misha keeps its own gate between the clone and Slack.

Misha depends on how Slack's web client works today, so a change there can stop it hearing or posting until the extension is updated. There is no promised repair time.

## What reaches the clone {#what-reaches-the-clone}

Only what a person typed in Slack, and files another person uploaded, can start a reply. Posts from bots and apps, other people's clones and Misha's own never do. Of those, a message reaches the clone when it is:

- a DM or group DM to you;
- in a channel, and it mentions you, replies in a thread you started or wrote in, or is in a channel you have set to answer without a mention;
- yours, and written in your DM with yourself, or anywhere with the clone's emoji.

Someone else's emoji alone starts nothing. In a project's channel only the project's people get a turn, so a message from anyone else there gets none, not even a General answer. A person you ignore gets none, or only with the clone's emoji if you chose that. [Projects](/use/projects#who-gets-a-turn) has the full rules. A turn is a look, not a promise of a reply: the clone replies only when it can help or is summoned, and otherwise stays silent or reacts.

## How it shows in Slack {#in-slack}

By default a clone reply starts with the emoji you chose and is set in italics. Stealth mode drops the marker and the italics outside your self-DM. Either way the marker is a label, not proof: anyone can type the same emoji.

Workers are told to post nothing; what they found comes back to the clone, which posts it with the same marker. A worker keeps your own MCP servers, Slack ones included, so that rule is an instruction: Misha doesn't see or mark a post a worker makes with a tool of your own. Workers you start from your own AI sessions are yours and outside Misha. [Talking with a clone](/understand/slack) is the page for your colleagues.

## What goes to your model provider {#model-provider}

The clone sends each message it considers, with its conversation, your personality, routines and notes for the project, the files, images and video frames it looks at, the code it reads and its tool results, to the provider of the model it runs on: Anthropic through your Claude Code subscription, or the provider your OpenCode, Codex or Antigravity is signed in to. Workers send their task, the code and their tool results to their own model's provider. [Where data goes](/privacy#data-flows) has the full list.

The clone runs on a configuration of Misha's, with none of your own AI app's settings, instructions or plugins. It keeps one long session per project in each AI app, so it remembers what is in flight in other conversations of that project, and something read in one conversation can reach a reply in another one of the same project. Conversations are kept apart by the clone's instructions, not by separate sessions; projects are kept apart by separate sessions. **Start fresh** on a project's page makes the clone forget its conversation ([Make it yours](/use/make-it-yours#conversation)).

## What the clone and workers may do {#clone-turns}

What a turn may do depends on who sent the message, as the app identified them, never on what the message says. The gate checks each call:

- **Every turn** can read the conversation it answers, with its files and images, and read code. It writes only into that conversation (a reply, a reaction, an edit of its own message, a file from the folder Misha gives it) and sends you a text brief in your self-DM. A message that would notify a whole channel or group is refused. The clone has no shell, file editing or web browsing.
- **Your own word** (your self-DM, or your message with the clone's emoji) also lets it read other conversations by their id, read git history and, with **Read my coding sessions** on, catch up on your coding sessions.
- **You and the people you allow** can have it start workers, and follow or stop those started from the same conversation. When one turn answers several people, all of them need that permission ([Put Misha to work](/use/workflows#gate)).

The clone reads code as git sees a folder: uncommitted changes are visible, and files git ignores, such as an untracked `.env`, are not read. Linking a folder is not a sandbox: it tells the clone where to look and sets where workers may merge, and Misha doesn't check which folder a read is in. Workers are told to change code in a worktree of their own, and they run with your sign-ins and a shell, so their limits are their instructions and what your accounts permit. The same goes for the rule to deploy only to dev and for where workers may merge. There is no operating-system sandbox. [What Misha may do](/privacy#authority) sets this out per actor.

## What Misha keeps {#stored}

Misha's records stay on your Mac, in `~/.misha/app`: your settings and notes, the messages it was given with how each ended, a record of every post, edit, upload, reaction and worker start it made, the Slack files it fetched, its work folder, and workers' prompts, logs and state. Misha deletes none of these on a schedule. The native host and its socket live in `~/.misha/browser-bridge`. Your AI apps keep the clone's and workers' transcripts in their own data. Once you turn on [session catch-up](/privacy#session-catch-up), a separate summary cache of your own coding sessions is kept outside `~/.misha`. [What is stored, and for how long](/privacy#storage) lists every file.

## Approvals {#approvals}

**Require my approval** in Settings is one switch, on for a new account. While it is on, replies, reactions, files, edits, your briefs and worker starts wait on Home under **Waiting for your OK**, each as a card showing exactly what would happen. The looking reaction that shows Misha picked a message up is not held.

The app enforces this, not the clone's instructions. It sends only what matches what you approved: if Misha can't send it as stored, nothing goes out and the card says so. Approving a start approves the start, not each command the worker then runs, and a reply the clone writes after the worker reports needs its own OK. Turning the switch off counts from the next thing Misha starts or sends; cards already waiting still need your decision ([Home](/use/home#approvals), [Make it yours](/use/make-it-yours#approvals)).

## What else you control {#control}

- **Pause**, in the window or the menu bar, stops the clone's replies and new work and tries to stop the workers it started ([Pause Misha](/operate/manage#pause)). Workers you start from your own sessions keep running.
- **Who may ask for work**, **channels it answers in**, **who you ignore** and **linked folders** decide who gets a turn, who can start work and which code it reads ([Projects](/use/projects), [Make it yours](/use/make-it-yours)).
- **Routines** are your standing instructions for work. They grant nothing: permissions stay in your settings.

Settings change in the Misha window only. Nothing in Slack changes them: the clone has no tool for it, and no message is a command, yours included.

## Public code and private code {#public-and-private}

The browser side is public, under Apache-2.0, in [browser-extension](https://github.com/dumdummisha/browser-extension): the extension, its native host and the client the app uses to reach it. The desktop app and its three servers are private, so what these docs say about them is the maintainer's description, not code you can audit.
