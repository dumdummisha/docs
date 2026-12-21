---
title: Make it yours
description: "Teach Misha how your team works, give it a voice and choose which decisions you want to make yourself."
prev:
  text: Projects
  link: /use/projects
next:
  text: Put Misha to work
  link: /use/workflows
---

# Make it yours

“Emma owns payments” is something Misha should remember. “Ask Emma before changing checkout” is something it should do. Put the first in **What I remember** and the second in **Routines**.

Both belong to a project. Open **Settings** and choose the project where that advice applies.

<details>
<summary>Where do I find my project?</summary>
<figure class="shot"><img class="shot__image" src="/captures/v2-settings.png" alt="Settings with General, Shop, Mobile and New project below the three tiles for every project." width="2200" height="1532" loading="lazy" decoding="async"></figure>
</details>

## What to tell Misha about your team {#project}

A new project starts with a copy of General's personality, routines, ignore list and notes. Edit them here without changing General. [Projects](/use/projects) covers channels, people and code folders.

### What I remember {#notes}

Choose **Add a note** for a fact you'd otherwise have to repeat:

> When we say “the shop”, we mean the website. The mobile app has its own checkout.

You can edit or forget a note later. Notes survive a fresh conversation. The clone is instructed to keep them private, but your model provider receives them. Leave passwords and tokens out.

### Personality {#personality}

Under **How I sound here**, describe the kind of reply you'd like to read.

> Give QA the steps to reproduce it. Save the jokes for when the bug is fixed.

Click **Save personality**. You can change tone, wording and formatting. The clone still has instructions to write in English, speak as your clone and leave your decisions to you.

### Routines {#routines}

Write a workflow in **What I do on my own**. Say when to use it, what to do and where to stop. For example:

> When someone reports a checkout bug, look for an existing ticket first. If you find one, add the new steps there instead of opening a duplicate. Send me the link.

Check the [starting routines](/reference/settings#routines) before you edit them. You can add to them, replace them or clear the field. Choose **Save routines**.

Routines apply when Misha handles a matching message. They don't run on a schedule. Your request for this particular job comes first, then the project's routines, then the clone's usual instructions. A Slack message can't rewrite the field.

The example needs a worker with access to your tracker. Writing a routine doesn't give anyone permission to start work or grant access to a service. If you name a skill or `/command`, Misha tells the worker to use it and report back if it's missing. [Try a workflow](/use/workflows)

### Who I ignore {#ignore}

Add a Slack name and choose **Never answer** or **Only when they use my emoji**. The second option still requires a message that would normally [reach the clone](/use/projects#who-gets-a-turn). If more than one entry matches, **Never answer** wins.

Misha checks Slack names, which can change. If a display name stops matching, update the entry. Misha may still have the previous name. Removing someone from this list only removes the restriction.

### Our conversation {#conversation}

**Start a fresh conversation** when you want the clone to stop using earlier exchanges in this project. It starts over in the selected AI app. Your notes stay, as do the app's [old transcripts](/privacy#other-records).

## Settings for everyone {#your-ai}

The three tiles at the top of Settings apply to every project.

**Your AI** lets you choose Claude Code, OpenCode, Codex or Antigravity. Pick a model and effort separately for **Answering** and **Workers**. For example, you can have one model answer Slack questions and another review code, as long as your app offers both.

Switching apps doesn't move the conversation. Switch back and each project picks up where it left off in that app. [Model defaults and effort levels](/reference/settings#your-ai)

### Approval and voice {#approvals}

Leave **Require my approval** on to see drafts and worker requests on [Home](/use/home#approvals). It starts on. A worker you start can run commands without asking again.

Turn it off and the next reply, edit, file, reaction or permitted worker start can go ahead automatically. Existing cards still wait. If you ask Misha in your DM with yourself to message someone else, you'll always get a card for that send.

### Marker and stealth {#marker}

By default, the clone puts `:misha:` before its messages and writes in italics. To use a different emoji, change **Marker** and click **Save marker**.

Use the same marker in your own messages outside your DM with yourself when you want Misha to answer. Changing it also changes what someone on your emoji-only ignore list needs to type.

**Stealth: no marker, no italics** removes both cues everywhere except your DM with yourself. Your marker still calls the clone, but a colleague looking at a reply under your name may think you wrote it. Share [Talking with a clone](/understand/slack) with them.

### This Mac {#this-mac}

Turn on **Open at login** to start Misha with your Mac account, or [notifications](/use/home#notifications) to hear when a card needs you, an answer fails or Slack disconnects.

**Read my coding sessions** lets you ask what you worked on in Claude Code and OpenCode on this Mac. It's off by default and only works on your own requests. The model writing a summary may be with a different provider than the one answering Slack. [What gets sent and cached](/privacy#session-catch-up)

## When do changes take effect? {#when-a-change-counts}

Suppose Misha is halfway through a reply. A new personality applies on its next attempt, including a retry. Turning off approval can let **this reply** go straight to Slack if Misha hasn't already put it on Home.

See [when each setting takes effect](/reference/settings#when-changes-apply) for the other controls.
