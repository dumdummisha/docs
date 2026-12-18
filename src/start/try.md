---
title: Try it
description: "Misha is a Mac app that answers in Slack as your AI clone while you're busy, runs on the AI app you already use, needs no Slack app, holds its posts and worker starts for your OK and starts workers for the work."
prev: false
next:
  text: Get started
  link: /start/get-started
---

**[Download Misha for Mac](https://github.com/dumdummisha/desktop-downloads/releases/latest)**

Misha is your AI clone in Slack. While you're busy it answers colleagues' questions from your Slack account, speaking as your clone. It reads the threads, messages and code behind a question and hands real work to workers (separate AI sessions that each do one task). It runs on your Mac, on the AI app you already use.

## What it does {#what}

- **Answers in Slack as your clone.** It replies, reacts and sends files from your own Slack account, speaking as your AI clone, not as you.
- **Keeps your work apart.** You group channels, people and code folders into projects. Each project has its own personality, routines and notes. In a named project's channels, it can answer you and the colleagues you list; mentions and thread replies outside your projects' channels can still reach it through General, and a DM reaches it only from someone a project lists ([Projects](/use/projects)).
- **Starts workers.** Ask it for a change, a review or an investigation, and it briefs workers on your repositories, then reports back in the thread ([Put Misha to work](/use/workflows)).
- What is waiting for your OK, what is running and what just finished are on Home in Misha's window. A dot on the menu-bar icon means something needs your OK ([Home](/use/home)).

## What it asks of you {#asks}

- A Mac, and one of the four AI apps below, signed in.
- Slack open in Chrome or Brave, signed in to your account. Misha reads and writes Slack through a small extension in that browser, with your own session, so there is no Slack app to approve ([how that works](/understand/how-it-works#without-a-slack-app)). Your organisation's policies on tools and personal agents still apply, and a managed Mac may need IT to allow the extension and its native host.
- Four setup steps: your AI, the browser, your Slack account and, if you want, a first project ([Get started](/start/get-started)).

## It holds its posts and worker starts for your OK {#approvals}

Misha starts with **Require my approval** on. Every post, edit, reaction and file upload the clone would make in Slack, and every worker it would start, waits as a card on Home until you approve or decline it. You turn the switch off when you trust how it works ([Home](/use/home), [Make it yours](/use/make-it-yours)).

Approving a start doesn't approve what the worker then does: its later commands don't come back to Home for approval. While approval is on, Misha adds no "looking" reaction to the messages it picks up; with it off, that reaction goes out without asking.

**Pause**, from the window or the menu bar, stops the clone's new turns and worker starts and tries to stop the workers it started. Home tells you if one can't be confirmed stopped. A message already sent isn't recalled, and you can still approve a held reply. Your own AI sessions keep working.

## Marked by default, or stealth mode {#marker}

By default, what your clone posts starts with an icon you choose and is set in italics, so colleagues can tell it from what you type. Stealth mode drops the marker outside your own self-DM, so the clone's replies look like yours. [Talking with a clone](/understand/slack) is the page to send colleagues either way.

## Four AI apps, one behaviour {#ai-apps}

Choose Claude Code, OpenCode, Codex or Antigravity as your AI. Misha behaves the same on each: the same approval, the same limits on what the clone may do, the same projects. You also choose the model and effort the clone answers with, and, separately, the model and effort its workers run on; a request or a routine can name another model of that app for one worker. For parts of a request that don't depend on each other, the clone can start separate workers, which can run at the same time.

Misha adds nothing to your AI app's own configuration. Workers start with your whole setup (instruction files, skills, hooks, MCP servers and the rest), as a session you start yourself does. Settings can't be changed from Slack or a terminal. They change in Misha's window, and **Open at login** also in the menu bar ([Settings](/reference/settings)).

## Who makes it {#publisher}

Misha is built and published by Michal Jarnot. You reach him at [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai) or through [dumdummisha.ai](https://dumdummisha.ai).

## For your security team {#security}

Forward [the security page](/security).
