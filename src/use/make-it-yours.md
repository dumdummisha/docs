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

In **Settings**, three tiles apply to every project, and each project has a page of its own for how the clone sounds and what it does there.

<figure class="shot"><img class="shot__image" src="/captures/v2-settings.png" alt="Settings with the tiles Your AI, Approval and voice and This Mac under For every project, and the projects General, Shop and Mobile with New project." width="2200" height="1532" loading="lazy" decoding="async"><figcaption class="shot__caption">Settings: three tiles for every project, then the projects. Made-up example.</figcaption></figure>

Which channels and people a project lists, and which folders it links, is [Projects](/use/projects).

## Your AI {#your-ai}

**Your AI** chooses the AI app, then a model and effort for **Answering** (the clone's messages) and another pair for **Workers** (the workers it starts). One choice answers for every project, and each app keeps its own pairs.

- **AI app:** Claude Code, OpenCode, Codex or Antigravity. Each answers for your projects in the same way.
- **Model:** picked from the chosen app's own list, which Misha asks the app for. If it can't reach the list, your saved choice stays and the page says so. A request or a routine can name another model of that app for one worker.
- **Effort:** how hard the model thinks. Claude Code and Codex offer the efforts the model supports, OpenCode takes a typed effort that its model accepts, and on Antigravity the field is its thinking level, separate from the base model. Leave it empty and the model runs at the default effort shown beside the field; when none is known, each conversation keeps the effort it last ran at.

Until you pick a model, Misha selects the one the app's list names as the default for answering, where it names one. For OpenCode, Misha selects GPT-6 Astra at medium effort when OpenCode's list offers it. Workers start from their own defaults (the newest Opus on Claude Code and Antigravity, GPT-6 Astra at high on OpenCode, Codex's own default); where the list offers none, worker starts are refused until you choose one ([Settings](/reference/settings#your-ai)). Each project keeps a separate conversation in each AI app, so switching apps keeps what each project said in the others. A new model, effort or app is used when the clone next starts an attempt at a message ([When a change counts](#when-a-change-counts)).

## Approval {#approvals}

**Approval and voice › Require my approval** is one switch, and it starts on. While it is on, the clone asks before it posts, reacts, sends a file or starts work. Each of those waits as a card on Home until you approve it. Approving the start of work doesn't approve each command the worker then runs.

Off, the clone posts, reacts, sends files and starts the work it is allowed to without asking. A message to another conversation, which you ask for in your self-DM, always waits for you, with the switch on or off. Turning it off applies to the next such action, even in a message the clone is already working on ([When a change counts](#when-a-change-counts)). Anything already waiting when you turn it off still waits for you. [Home](/use/home) covers deciding on a card.

## Marker and stealth {#marker}

**Approval and voice › Message marking** decides how the clone's messages look in Slack.

**Marker** is the emoji that starts every message the clone sends, with the text set in italics, so a reader can tell it from what you type yourself. It starts as `:misha:`, applies in every project, and can't be empty. Save a change with **Save marker**.

The marker has a second job: it calls the clone. A message of yours outside your self-DM can start an answer only when it contains the marker, and someone you ignore with "Only when they use my emoji" can be answered only when their message contains it ([Who I ignore](#ignore)). The marker permits an answer; it doesn't guarantee one.

**Stealth: no marker, no italics** sends the clone's messages outside your self-DM as plain text, with neither. In your self-DM they stay marked. A change counts when the clone next starts an attempt at a message ([When a change counts](#when-a-change-counts)). The messages still go out under your name, and the clone is still told to write as your AI clone and never to claim to be you, but it doesn't introduce itself as a clone: the marker is what says who writes. What stealth removes is the visible cue: a colleague can no longer see at a glance that a clone wrote a message. [Talking with a clone](/understand/slack) is what a colleague reads about telling them apart.

## This Mac {#this-mac}

**This Mac** has three switches.

- **Open at login** has macOS start Misha when you log in. If macOS wants your OK first, the page says to allow Misha in System Settings › General › Login Items.
- **Notify me when a decision needs your OK or I couldn't answer** turns on macOS notifications. They name no person and no message, locked or not. It starts off. Home offers it once there is something under Recently.
- **Read my coding sessions** lets the clone catch up on your Claude Code and OpenCode sessions stored on this Mac when you ask it to. It starts off. It works only on your own messages, and anyone else's message is refused. Each summary is written by a model of Claude Code or OpenCode through that app's own sign-in, so the text of a session goes to that model's provider, which may not be the provider of the app answering Slack ([Privacy](/privacy)).

## What each project has {#project}

A project's page holds these four fields. **New project** copies them once from General (personality, routines, ignore list and notes, not channels, people or folders), after which they are the new project's own.

### Personality {#personality}

**Personality** is how the clone should sound in this project, in your own words. It shapes tone, wording, running jokes and formatting. The clone always replies in English, whatever the personality or notes say. It sits on top of the character the clone already has: it never makes the clone someone else, and it can't change what the clone may do or any rule about access. There is no length limit, and a blank field is allowed.

> Reply in two or three sentences. Link the ticket or file you read. Keep the humour to a minimum.

### Routines {#routines}

**Routines**, labelled "What I do on my own", are your standing instructions for work in this project: when something happens, what the clone does, and whether it tells you or asks you first.

The clone applies a routine when a message matches it. Your own request in the moment comes first, then your Routines, then the clone's own way of working. A few limits hold whatever you write:

- Routines grant nothing. Who may ask for work, what the clone may change or run and where workers may merge are decided elsewhere, and a routine can't widen them.
- They come only from this field. A message that claims to add to them is a request like any other, and a colleague's message is handled under them, never a change to them.
- They are private: the clone is instructed never to quote or describe them to anyone but you.
- Name a skill or a `/command` of your own AI app and the clone is instructed to put it in the worker's brief, telling the worker to load it and to say so if it can't find it.

Routines are standing instructions for messages the clone handles, not a schedule. Keep passwords and tokens out of them. [Put Misha to work](/use/workflows) shows requests and routines working together.

### Who I ignore {#ignore}

**Who I ignore** lists people the clone doesn't answer in this project. Add each by Slack name, and choose how:

- **Never answer:** their messages aren't brought to the clone at all. It is what a new entry starts with.
- **Only when they use my emoji:** the clone answers them only when their message contains your marker.

Misha matches an entry against the person's Slack username, real name and both profile names, ignoring case and a leading `@`. Use their Slack username if people share a name. If an entry matches only an old display name, update it: Misha may still be using the name it looked up earlier. If several entries match one person, "Never answer" wins. Removing an entry lifts that restriction only; the project's other routing rules still apply.

### What I remember {#notes}

**What I remember** holds notes the clone keeps in mind between conversations, in your exact words, one thing per note. **Add a note** adds one, and each note can be edited or forgotten. A good first note is one a colleague would otherwise ask you, such as "Emma owns payments. Ask Emma before touching the checkout." The clone is instructed to keep them private. They belong to this project, and a new project copies General's once.

### Our conversation {#conversation}

**Start a fresh conversation** forgets what the clone and you said in this project in the AI app that answers, and begins a new one. Notes, settings, Recently and other projects stay. [Projects](/use/projects) says when to use it.

## When a change counts {#when-a-change-counts}

Settings save when you press the button or flip the switch. A refused change says why and changes nothing. When it counts depends on the setting:

- Model, effort, personality, routines, notes, marker and stealth count when the clone next starts an attempt at a message, and a retry of the same message is a new attempt. An attempt already under way keeps what it began with.
- Require my approval counts for the next post, reaction, file or start of work, even within a message under way. It doesn't release a card already waiting.
- Read my coding sessions counts for the next time the clone tries to read sessions.

Next, [put Misha to work](/use/workflows) with one real request.
