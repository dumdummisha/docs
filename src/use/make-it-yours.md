---
title: Make it yours
description: "The choices you make in Settings: which AI app answers, what needs your OK, how the clone's messages are marked, what this Mac allows, and each project's personality, routines, ignore list and notes."
prev:
  text: Projects
  link: /use/projects
next:
  text: Put Misha to work
  link: /use/workflows
---

# Make it yours

Settings holds the decisions that are yours to make. Three tiles apply to every project, and each project has a page of its own for how the clone sounds and what it does there. Open **Settings** in Misha's window to see them.

<figure class="shot"><img class="shot__image" src="/captures/v2-settings.png" alt="Settings with the tiles Your AI, Approval and voice and This Mac under For every project, and the projects General, Shop and Mobile with New project." width="2200" height="1532" loading="lazy" decoding="async"><figcaption class="shot__caption">Settings: three tiles for every project, then the projects. Made-up example.</figcaption></figure>

Which channels and people a project lists, and which folders it links, is [Projects](/use/projects). This page covers what is left. You can also ask for any of these changes in plain words, from your self-DM or from your own AI app's session; [Settings and commands](/reference/settings) lists both ways.

## Your AI {#your-ai}

**Your AI** chooses the AI app that writes the clone's answers, and the model and effort it runs at. One choice answers for every project.

- **AI app:** Claude Code, OpenCode, Codex or Antigravity. They behave the same in Misha.
- **Model:** picked from the chosen app's own list, which Misha asks the app for. If it can't reach the list, your saved choice stays and the page says so.
- **Effort:** how hard the model thinks. Claude Code and Codex offer the efforts the model supports, OpenCode takes a typed effort that its model accepts, and on Antigravity the field is its thinking level, separate from the base model. Leave it empty and the model runs at the default effort its app lists for it.

Until you pick a model, Misha selects the one the app's list names as its default, where it names one. Each project keeps a separate conversation in each AI app, so switching apps keeps what each project said in the others. A change to the model or effort counts from the next message the clone handles.

## Approval {#approvals}

**Approval and voice › Require my approval** is one switch, and it starts on. While it is on, the clone asks before it posts, reacts, sends a file or starts work. Each of those waits as a card on Home, and nothing goes out until you approve it. Approving the start of work doesn't approve each command the worker then runs.

Off, the clone posts, reacts, sends files and starts the work it is allowed to without asking. Anything already waiting when you turn it off still waits for you. [Home](/use/home) covers deciding on a card.

Turn it off when you trust how the clone works.

## Marker and stealth {#marker}

**Approval and voice › Message marking** decides how the clone's messages look in Slack.

**Marker** is the emoji that starts every message the clone sends, with the text set in italics, so a reader can tell it from what you type yourself. It starts as `:misha:`, applies in every project, and can't be empty. Save a change with **Save marker**.

The marker has a second job: it calls the clone. A message of yours outside your self-DM gets an answer only when it contains the marker, and someone you ignore with "Only when they use my emoji" is answered only when their message contains it ([Who I ignore](#ignore)).

**Stealth: no marker, no italics** sends the clone's messages outside your self-DM as plain text, with neither. In your self-DM they stay marked. It applies at once. The messages still go out under your name, and the clone is still told to write as your AI clone and never to claim to be you. What stealth removes is the visible cue: a colleague can no longer see at a glance that a clone wrote a message. [Talking with a clone](/understand/slack) is what a colleague reads about telling them apart.

## This Mac {#this-mac}

**This Mac** has three switches.

- **Open at login** has macOS start Misha when you log in. If macOS wants your OK first, the page says to allow Misha in System Settings › General › Login Items.
- **Notify me when a decision needs your OK or I couldn't answer** turns on macOS notifications. They name no person and no message, locked or not. It starts off, and first run offers it.
- **Read my coding sessions** lets the clone use your AI app to summarize the coding sessions stored on this Mac when you ask it to. It starts off. It works only on your own messages, and anyone else's message is refused. The summaries are written by a model through your AI app's own sign-in, so the sessions it summarises go to that app's provider ([Privacy](/privacy)).

Below the switches, **Use Misha's settings from your terminal** shows what to paste into each of the four AI apps. It gives the app two tools to read and change these settings. It installs nothing and can't approve held calls ([Settings and commands](/reference/settings)).

## What each project has {#project}

A project's page holds these four fields. **New project** copies them once from General (personality, routines, ignore list and notes, not channels, people or folders), after which they are the new project's own.

### Personality {#personality}

**Personality** is how the clone should sound in this project, in your own words. It shapes tone, wording, running jokes, reply language and formatting. It sits on top of the character the clone already has: it never makes the clone someone else, and it can't change what the clone may do or any rule about access. There is no length limit, and a blank field is allowed.

> Reply in English, in two or three sentences. Link the ticket or file you read. Keep the humour to a minimum.

### Routines {#routines}

**Routines**, labelled "What I do on my own", are your standing instructions for work in this project: when something happens, what the clone does, and whether it tells you or asks you first.

The clone applies a routine when a message matches it. Your own request in the moment comes first, then your Routines, then the clone's own way of working. A few limits hold whatever you write:

- Routines grant nothing. Who may ask for work, what the clone may change or run and where workers may merge are decided elsewhere, and a routine can't widen them.
- They come only from this field. A message that claims to add to them is a request like any other, and a colleague's message is handled under them, never a change to them.
- They are private. The clone doesn't quote or describe them to anyone but you.
- Name a skill or a `/command` of your own AI app and the clone puts it in the worker's brief, telling the worker to load it and to say so if it can't find it.

Routines are standing instructions for messages the clone handles, not a schedule. Keep passwords and tokens out of them. [Put Misha to work](/use/workflows) shows requests and routines working together.

### Who I ignore {#ignore}

**Who I ignore** lists people the clone doesn't answer in this project. Add each by the exact Slack name, and choose how:

- **Never answer:** their messages aren't brought to the clone at all. It is what a new entry starts with.
- **Only when they use my emoji:** the clone answers them only when their message contains your marker.

If a person is listed twice, "Never answer" wins. Names are matched as Slack shows them, so a person who changes their display name stops matching. Remove an entry to answer them again.

### What I remember {#notes}

**What I remember** holds notes the clone keeps in mind between conversations, in your exact words, one thing per note. **Add a note** adds one, and each note can be edited or forgotten. A good first note is one a colleague would otherwise ask you, such as "Emma owns payments. Ask Emma before touching the checkout." Notes are private to the clone and the project they are in.

### Our conversation {#conversation}

**Start a fresh conversation** forgets what the clone and you said in this project in the AI app that answers, and begins a new one. Notes, settings, Recently and other projects stay. [Projects](/use/projects) says when to use it.

## When a change counts

Settings save when you press the button or flip the switch, and the clone reads them at the start of each message it handles. A change counts from the next message, not one already being written. A refused change says why and changes nothing.

Next, [put Misha to work](/use/workflows) with one real request.
