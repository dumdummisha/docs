---
title: Try it
description: "Misha is a Mac app that answers in Slack as you while you're busy, runs on the AI app you already use, needs no Slack app, asks before it acts and starts workers for the work."
prev: false
next:
  text: Get started
  link: /start/get-started
---

**[Download Misha for Mac](https://github.com/dumdummisha/desktop-downloads/releases/latest)**

Misha is a clone of you in Slack. While you're busy it answers colleagues' questions in your voice, reads the threads, messages and code behind them, and hands real work to workers (separate AI sessions that each do one task). It runs on your Mac, on the AI app you already use.

## What it does {#what}

- **Answers in Slack as you.** In the channels and DMs you choose, it replies, reacts and sends files from your own account.
- **Keeps your work apart.** You group channels, people and code folders into projects. Each project has its own personality, routines and notes, and answers only the people you list ([Projects](/use/projects)).
- **Starts workers.** Ask it for a change, a review or an investigation, and it briefs workers on your repositories, then reports back in the thread ([Put Misha to work](/use/workflows)).
- **Shows you everything on Home.** What is waiting for your OK, what is running and what just finished are in Misha's window and, as a dot, in the menu bar ([Home](/use/home)).

## What it asks of you {#asks}

- A Mac, and one of the four AI apps below, signed in.
- Slack open in Chrome or Brave, signed in to your account. Misha reads and writes Slack through a small extension in that browser, with your own session, so there is no Slack app to approve ([how that works](/understand/how-it-works#without-a-slack-app)). Your organisation's policies on tools and personal agents still apply, and a managed Mac may need IT to allow the extension and its native host.
- Four setup steps: your AI, the browser, your Slack account and, if you want, a first project ([Get started](/start/get-started)).

## It asks before it acts {#approvals}

Misha starts with **Require my approval** on. Every reply, reaction and file the clone would send, and every piece of work it would start, waits as a card on Home until you approve or decline it. You turn the switch off when you trust how it works ([Home](/use/home), [Make it yours](/use/make-it-yours)).

Approving a start doesn't approve each command the worker then runs. The small "looking" reaction that shows Misha has picked a message up isn't held.

**Pause**, from the window, the menu bar or by typing `pause` in your Slack DM with yourself, stops the clone's replies and new work and tries to stop the workers it started. Home tells you if one can't be confirmed stopped. Your own AI sessions keep working.

## Marked by default, or stealth mode {#marker}

By default, what your clone posts starts with an icon you choose and is set in italics, so colleagues can tell it from what you type. Stealth mode drops the marker outside your own self-DM, so the clone's replies look like yours. [Talking with a clone](/understand/slack) is the page to send colleagues either way.

## Four AI apps, one behaviour {#ai-apps}

Choose Claude Code, OpenCode, Codex or Antigravity as your AI. Misha behaves the same on each: the same approval, the same limits on what the clone may do, the same projects. You also choose the model and effort the clone runs on. Workers use that model and effort unless your request or a routine names another, and parts of a request that don't depend on each other run at the same time.

Misha adds nothing to your AI app's own configuration. If you want to read and change Misha's settings from a terminal session, This Mac in Settings shows a snippet to paste yourself. Your own MCP servers stay available to the workers Misha starts, as they are to a session you start yourself.

## Who makes it {#publisher}

Misha is built and published by Michal Jarnot, a software engineer with a decade of experience building products for Silicon Valley companies. You reach him at [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai) or through [dumdummisha.ai](https://dumdummisha.ai).

## For your security team {#security}

Forward [the security page](/security). It covers what leaves the Mac, credentials, the approval gate, what each AI app can do, and the residual risks, which start with the main one: the clone posts as you and can be wrong.
