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

“Emma owns payments” is a fact. Save it in your project's **What I remember**. “Ask Emma before changing checkout” is an instruction. Put it in **Settings › Workflows**.

You can give one project its own instructions or share them across projects.

<details>
<summary>Where are these settings?</summary>
<figure class="shot"><img class="shot__image" src="/captures/v2-settings.png" alt="Settings with Personality and Workflows under How I work, above Projects." width="2200" height="1576" loading="lazy" decoding="async"></figure>
</details>

## What to tell Misha about your team {#project}

A new project copies General's ignore list and notes once. Edit them here without changing General. [Projects](/use/projects) covers channels, people and code folders.

### What I remember {#notes}

Choose **Add a note** for a fact you'd otherwise have to repeat:

> When we say “the shop”, we mean the website. The mobile app has its own checkout.

You can edit or forget a note later. Notes survive a fresh conversation. The clone is instructed to keep them private, but your model provider receives them. Leave passwords and tokens out.

### Who I ignore {#ignore}

Add a Slack name and choose **Never answer** or **Only when they use my emoji**. The second option still requires a message that would normally [reach the clone](/use/projects#who-gets-a-turn). If more than one entry matches, **Never answer** wins.

If a display name changes, update the entry. Misha may still know the person by their old name, so use their Slack username if it hasn't changed. Removing someone from this list only removes the restriction.

### Our conversation {#conversation}

**Start a fresh conversation** when the clone keeps bringing earlier exchanges into this project. It starts a new conversation in the selected AI app and removes the standing instructions and the record of open work the clone had saved for the project. Running workers keep going. Your notes stay, as do Misha's record of earlier messages and the app's [old transcripts](/privacy#other-records).

## How I work

Open a saved workflow or a version of a personality trait to read the full instructions and see which projects use them. Choose **Edit** to change the text. When you save, Misha shows the formatted preview again.

Write in plain text or Markdown. For longer instructions, try a heading like `## Before replying`. Start each list item with a dash and a space, and put `**` around words you want in bold. Your AI app receives the text you save, including the Markdown.

### Personality {#personality}

Open **Settings › Personality**. If the team likes jokes but wants bug reports kept serious, choose the wording under **Humor**, then **Edit**:

> Save the jokes for when the bug is fixed.

Edit the default if that goes for all your teams. If only Shop wants this, choose **Add a version for some projects** and select Shop. You can share that version with Mobile later. Editing it then changes both projects. Each keeps its own choices for the [other traits](/reference/settings#personality).

Misha still writes in English, speaks as your clone and leaves your decisions to you.

### Workflows {#workflows}

Open **Settings › Workflows**. On a new setup the list is empty. Choose **Use this example** to adapt a backend workflow for bug reports, code changes and release questions. It needs no custom skills or commands. A worker still needs access to the code to change it.

Or choose **Start blank** to write your own workflow, like this one for a team that uses a ticket tracker:

| Field | Example |
| --- | --- |
| When | Someone reports a checkout bug. |
| What to do | Look for an existing ticket first. If you find one, add the new steps there instead of opening a duplicate. Send me the link. |

With more than one project, choose where this applies. Save the workflow. Misha judges whether a request fits, even if the person uses different words. Saving a workflow never starts a job or schedules one.

The clone is instructed to keep workflows private, but [your model provider receives them](/privacy). Leave passwords and tokens out.

The ticket example needs a worker with access to your tracker. If you use a skill or `/command`, name it in **What to do**. Misha asks the worker to load it from your setup and report which step has to wait if it's missing. A simple request like “Summarise this thread and list the open questions” needs no skill.

Your own request comes first, then workflows for that project, then workflows for all projects. None can give someone permission to start work or grant access to a service. [Try a workflow](/use/workflows)

## Settings for every project {#your-ai}

**Your AI** lets you choose Claude Code, OpenCode, Codex or Antigravity. Pick a model and effort separately for **Answering** and **Workers**. For example, you can have one model answer Slack questions and another review code, as long as your app offers both.

Switching apps doesn't move the conversation. Switch back and each project picks up where it left off in that app. [Model defaults and effort levels](/reference/settings#your-ai)

### Approval and marking {#approvals}

Leave **Require my approval** on to see drafts and worker requests on [Home](/use/home#approvals). It's on by default. Before switching it off, check [which messages still need your OK](/use/home#approval-off).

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
