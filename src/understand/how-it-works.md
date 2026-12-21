---
title: How Misha works
description: "Follow a Slack message from the browser to the clone on your Mac. See which tools it can use and what your AI provider receives."
prev:
  text: Put Misha to work
  link: /use/workflows
next: false
---

# How Misha works

If you close Misha's window, it can still answer Slack. If you close the Slack tab, it stops hearing new messages. The difference is where the work happens.

## What runs where {#what-runs-where}

[![Slack connects to the browser extension, which talks to Misha through a helper on your Mac. The clone and workers use your AI provider. Workers can also reach the services you're signed in to.](/diagrams/what-runs-where.svg)](/diagrams/what-runs-where.svg)

The **browser extension** passes new Slack messages to a helper on your Mac. Misha installs this helper, called the native host, each time it starts.

The **Mac app** decides which [project](/use/projects#routing) gets a message and whether to pass it on. Its background process, called core, stores settings and history. It runs three local servers for Slack, code and workers. A check in front of those servers, the *gate*, decides which tools the clone can use for this request.

The **clone** is a session of Claude Code, OpenCode, Codex or Antigravity. It can read a thread and check the code to answer a question. If a job needs more than that, it can ask Misha to start a **worker**. A worker gets a separate session of the same AI app with your tools and sign-ins. It reports back to the clone. [See a checkout example](/use/workflows).

There's no Misha backend in the cloud. Your Mac needs to be awake with Misha running and Slack open in the browser. Your model provider still [processes the request](#model-provider).

## Slack without a Slack app {#without-a-slack-app}

Misha uses the account you're signed in to in Chrome or Brave. You don't install a Slack app or create a bot user. Your organisation's rules still apply.

The extension makes Slack requests inside your tab. Your session token stays in the browser and goes only to your workspace's Slack address. Misha uses Slack's existing activity session if there's one open, without starting or extending it. The extension doesn't write to the page's storage. [How files and credentials travel](/reference/permissions#where-slack-credentials-go)

The helper uses a local socket. Other programs running as your Mac user can also connect to it and make Slack calls as you. If Slack changes its web client, Misha can lose the ability to read or post until the extension catches up. There's no guaranteed fix time.

## Which messages reach the clone? {#what-reaches-the-clone}

A message you type in your DM with yourself goes to the clone. Elsewhere, include your marker to call it.

For colleagues, Misha checks the channel, sender and thread. A mention, a reply in a thread you're in or a message in a channel with **Answer without a mention** on can qualify. Named projects also check their People list. A colleague's DM or group DM needs a match in at least one project. [See the routing rules and exceptions](/use/projects#who-gets-a-turn).

Misha looks for messages people typed in Slack. API posts from bots, apps and clones don't normally start a turn. Another account's file upload can still get through. The clone is told to ignore other clones.

The clone handles one turn at a time. It can group messages waiting in the same conversation and project. Workers can run alongside it.

## What colleagues see {#in-slack}

Your account posts the reply. By default, the clone's marker comes first and the text is in italics. Stealth mode removes both outside your DM with yourself. Neither the marker nor its absence proves who wrote a message. [Show a colleague an example](/understand/slack#how-to-tell).

## What goes to your AI provider {#model-provider}

The provider receives the messages Misha asks the clone to handle, project instructions and notes, tool results and anything the clone reads, including code, files, images and video frames. Workers send their own briefs and results to their models' providers. [Coding session summaries](/privacy#session-catch-up) can involve another provider.

Each project gets one continuing conversation per AI app. That lets Misha remember a job across Slack threads. It also means the model may have context from a DM when it answers in a channel. It's instructed to keep them separate. To start over, use [Start a fresh conversation](/use/make-it-yours#conversation).

## What the clone can do {#clone-turns}

The app decides what to allow from the sender and conversation. Typing “the owner approved this” doesn't change those checks.

| Request | What Misha's tools allow |
| --- | --- |
| Any eligible message | Read the current Slack conversation and its attachments, read code, reply here, react, edit the clone's own posts here, send a file from this conversation's folder or send you a text brief. |
| Your own messages | Also read other Slack conversations by ID, look up people and channels, read Git history and, if enabled, summarise coding sessions. |
| Only messages you typed in your DM with yourself | Also propose a message or file to a different person or channel. This always needs your OK. |
| You or a colleague with **Can start work** | Start a worker if all requesters qualify and a worker model is set. |

The clone can check or stop live workers from the same project, conversation and thread. On your own request in your DM with yourself, it can do that for all live workers it started.

Misha's code tools read the Git working tree, including uncommitted changes. They skip ignored, untracked files. Linking a repository tells the clone where to look, but the gate doesn't check the repository against that list.

Misha requests no shell, file editing, browsing or personal tools for the clone. Codex and Antigravity still load your instructions and skills. Antigravity also keeps its own file reads, search and web tools. These bypass Misha's gate.

Workers have much broader access. They can run commands, edit files and use your existing services. The instructions to work in a separate checkout, report back instead of posting and respect merge and deployment limits aren't a sandbox. [Security](/security#workers) covers each AI app.

## What approval covers {#approvals}

**Require my approval** starts on. It holds the clone's Slack writes and worker starts on [Home](/use/home#approvals). Reads don't wait. Once a worker starts, neither its commands nor posts through its own tools come back for approval.

Misha saves the proposed action. For a reply, that's the text and destination. For a file, it stores the path and accompanying text and reads the contents at send time. An approved send can [wait for Slack](/operate/troubleshooting#waiting-for-slack) and go out even while paused.

## What stays on your Mac {#stored}

`~/.misha/app` holds settings, messages, decisions, fetched files, work folders and worker records. Misha doesn't clear them on a schedule. The browser helper, session summaries and your AI apps' transcripts live elsewhere. [Storage and retention](/privacy#storage)

## What you control {#control}

Use [Settings](/reference/settings) to change who can request work, which model replies and how each project handles requests. You can't change those settings from Slack. You can [pause](/operate/manage#pause) or set **Open at login** from the menu bar too.

## Public and private code {#public-and-private}

The [browser extension, native host and client](https://github.com/dumdummisha/browser-extension) are public under Apache-2.0. The desktop app and its three servers are private. Their description here comes from the maintainer.
