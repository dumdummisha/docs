---
title: Settings
description: "Every field in Misha's Settings: its label, default, limits, whether it applies to every project or one, and when a change takes effect."
prev: false
next: false
---

# Settings

Every setting lives in the Misha window, on **Settings**; the menu bar also has **Open at login**. There are no Slack or terminal commands that change a setting, and nothing you write in Slack does. This page lists each field with its label, default and limits. [Make it yours](/use/make-it-yours) explains what the choices mean, and [Projects](/use/projects) how a message finds its project.

Settings has two parts:

```text
Settings
├── For every project
│   ├── Your AI
│   ├── Approval and voice
│   └── This Mac
└── Projects
    ├── General
    ├── <each project you made>
    └── New project
```

The three tiles under **For every project** apply to all projects. Each project has a page of its own for its lists and texts. After first run, Settings opens once with a banner, "Setup is done: your configuration is ready." **Go to Home** leaves Settings, **Stay and explore** keeps you here, and either one ends the banner for good.

**Pause** and **Resume** are not settings: they sit in the window's header on Home and Settings, and in the menu bar as **Pause Misha** and **Resume Misha** ([Control and maintain Misha](/operate/manage#pause)).

A switch or a choice saves when you change it. A text field has a save button beside it (**Save marker**, **Save personality**, **Save routines**, **Save effort**), and a list takes **Add**. A change Misha refuses says why and changes nothing.

## For every project

### Your AI {#your-ai}

**Your AI** chooses the AI app, then a model and an effort for each of two roles: **Answering**, the model that writes the clone's messages, and **Workers**, the model the workers it starts run on. Each AI app keeps its own pair for each role, so switching apps and back finds the choices you left.

| Field | Default | Limits |
| --- | --- | --- |
| **AI app** | None until you choose one in first run. | Claude Code, OpenCode, Codex or Antigravity. |
| **Answering, Model** | The model the app's own list names as its default. On OpenCode, GPT-6 Astra at medium when OpenCode's list offers it. | A model in the app's list, which Misha asks the app for. |
| **Answering, Effort** | The effort the list names as the model's default, saved with the model. | An effort the chosen model runs at. OpenCode takes it typed, checked against the same list. |
| **Workers, Model** | Claude Code and Antigravity: the newest Opus in the list that has a version in its ID. OpenCode: GPT-6 Astra, and only where the list offers it at high. Codex: the model its list marks as default. With no such model nothing is chosen. The field says which applies until you choose. | A model in the app's list. |
| **Workers, Effort** | Claude Code and Antigravity: high where that Opus runs at it, otherwise the app's own effort. OpenCode: high. Codex: the effort its list marks as default. | An effort the chosen model runs at. OpenCode takes it typed. |

Both roles use the same fields, named for the app: the model field is **Base model** on Antigravity, and the effort field is **Reasoning effort** on Codex and **Thinking level** on Antigravity (its own setting, separate from the model). The effort field shows only when the chosen model offers an effort or one is saved.

How the choices behave:

- A new model keeps the current effort when it runs at it, and otherwise takes its own default effort.
- Empty effort means the model runs at the app's default for it when the list names one. When it names none, Misha sends no effort, a continued conversation keeps the effort it had, and the field says "None: each conversation keeps its own".
- When the list names no default for **Answering**, nothing is chosen and the clone has no model to run on, so choose one. **Workers** never take the Answering model in its place, even when the app lists another default: with no default and no saved choice, a worker start is refused with "Choose the model workers run on.", and so is approving a held worker start, until you choose.
- When Misha can't get the app's list, the page says so and keeps your saved choice. You can keep it or clear its effort, but not pick something it can't check.
- The Workers model is a default: a request or a routine can name another model for one worker.
- A pick the list doesn't offer is refused (the page says the app doesn't offer that model, or that the model doesn't run at that effort).

### Approval and voice {#approvals}

| Field | Default | Limits |
| --- | --- | --- |
| **Require my approval** | On. | None. |
| **Marker** | `:misha:` | Needs at least one character that isn't a space. |
| **Stealth: no marker, no italics** | Off. | None. |

**Require my approval** holds the clone's posts, edits to a message it sent, reactions it is asked to make, files and starts of work as cards on Home until you decide ([Home](/use/home#approvals)). The automatic looking reaction isn't held: Misha leaves it off while approval is on. Turning approval off lets new actions go out without asking, and what is already waiting still waits. A message to another conversation, which you ask for in your self-DM, waits for your OK whether approval is on or off. Approving a start of work doesn't approve each command the worker then runs.

**Marker** starts every message the clone sends outside your conversation with yourself, in every project, and a message of yours that contains it calls the clone outside that conversation. **Stealth** sends the clone's messages outside your self-DM with neither the marker nor the italics. In your self-DM they stay marked.

### This Mac {#this-mac}

| Field | Default | Limits |
| --- | --- | --- |
| **Open at login** | Whatever macOS reports. | macOS decides: it may ask you to allow Misha in System Settings › General › Login Items first, and the page says so. |
| **Notify me when a decision needs your OK or I couldn't answer** | Off. Home offers it once something is under Recently. | None. Alerts name no person or message. |
| **Read my coding sessions** | Off. | None. |

**Open at login** is macOS's own login item, so Misha reads it from macOS instead of keeping a copy, and the switch stays unavailable until it has. The menu bar has the same switch ([Home](/use/home#login)). **Read my coding sessions** lets the clone summarize your coding sessions stored on this Mac, with your AI, when you ask it to. [Privacy](/privacy) says what goes where.

## Projects

Settings lists General, each project you made, and **New project**. **New project** makes a project named "New project" (then "New project 2" and so on) and copies General's personality, routines, ignore list and notes into it once. Its channels, people and folders start empty, and later changes to General don't follow.

### Project name {#name}

Click a project's title, edit it and choose **Save name** (**Cancel** keeps the old one). A new project's page opens with the field ready. The name counts from the moment it saves, without the spaces around it. General's can't be changed, and General can't be deleted.

| Limits |
| --- |
| Not empty. Not General. Different from every other project's name, ignoring case. |

### Channels {#channels}

| Field | Default | Limits |
| --- | --- | --- |
| **Add a channel** | None. In General, an unlisted channel uses General. | A channel belongs to one project. Adding one another project lists asks "Move #shop-qa from Support to Shop?" first (the names are an example). A name can't be blank, and a name already on the list is refused. |
| **Answer without a mention** | Off. | None. A move keeps the source project's value until you change it in the question. |

Names are compared ignoring case and a leading `#`.

### People {#people}

| Field | Default | Limits |
| --- | --- | --- |
| **Add a person** | None in General. A new project's list starts empty. | The person's exact Slack name, or their Slack username if two people share it. Not blank, and not already on this list. A person can be on several projects' lists. |
| **Can start work** | Off. | None. |

Names are compared ignoring case and a leading `@`. After you add or remove someone in a named project, the page says where their DMs go now ([Projects](/use/projects#routing)). General shows no such message: its list doesn't decide where a DM goes. It sets **Can start work** there, and, like every project's list, lets the people on it reach the clone by DM: a DM from someone no project lists gets no turn ([Projects](/use/projects#who-gets-a-turn)).

### Folders {#folders}

| Field | Default | Limits |
| --- | --- | --- |
| **Add folders** | None. | Drop folders on the zone, or choose several at once. Each must be a full path to a folder Misha can read. A folder already in the project is refused, and so is the same folder given twice. If any folder in one add is refused, none is added. |
| **May merge** | Off. | None. |

Misha keeps a folder under the path macOS spells for it, symlinks resolved. The same folder may be linked in more than one project. **Remove** unlinks it and leaves the folder as it is. **May merge** is an instruction to the project's workers, not a lock on merging.

### How I sound here {#personality}

| Field | Default | Limits |
| --- | --- | --- |
| **Personality** | General starts with a text that allows one short, dry joke about the situation or the clone itself, never about a person, and only when a message is pure bait and a reply is called for. Anyone who needs help gets it patiently and in full, and frustration is not bait. A new project copies General's. | None: any length, and empty is allowed. |

### Routines {#routines}

| Field | Default | Limits |
| --- | --- | --- |
| **What I do on my own** | General starts with the set of routines below. A new project copies General's. | None: any length, and empty is allowed. |

The starting routines tell the clone to:

- take a code change asked for by someone allowed, in a linked repository, through an orchestrator: analysis, a plan reviewed before code, and a pull request reviewed until its final head is approved. Where **May merge** is off it stops there and leaves the merge to you. Where it is on, it merges after checks pass and, if that deploys to development, verifies the deployed change with the access available, establishing the destination and access first and reporting missing access as a blocker;
- diagnose a bug report from runtime evidence, without changes, before any fix;
- take dependency updates one at a time, reviewing each and merging only where allowed with checks passing, and leave an update the review finds could break what the code relies on for you, with what it found;
- give every review its own reviewer, on another provider's model when the AI app offers one, and wait out a usage limit instead of switching models, telling the requester and briefing you with the reset time, or that it is unknown, and resuming that review only when asked after the reset;
- stop at a reviewed, unmerged pull request for any merge that deploys to staging or production, because staging, production and releases are yours;
- file a short ticket for work in someone else's repository, and leave their code change to their own approval.

You can edit or clear them. Routines are instructions the clone follows and grant no access: who may ask for work and where workers merge are set by **Can start work** and **May merge** ([Make it yours](/use/make-it-yours#routines)).

### Who I ignore {#ignore}

| Field | Default | Limits |
| --- | --- | --- |
| **Add a person** | None in General. A new project starts with a copy of General's list. | The person's exact Slack name, or their Slack username if two people share it. Not blank, and not already on this list. |
| **When I answer** (named for the person) | **Never answer**. | **Never answer** or **Only when they use my emoji**. |

Each project has its own list. **Remove** lifts the restriction and nothing else.

### What I remember {#notes}

| Field | Default | Limits |
| --- | --- | --- |
| **Add a note** | None in General. A new project starts with a copy of General's notes. | A note can't be empty, and Misha keeps it without the spaces around it. No limit on length or count. |

Notes are numbered on the page in the order they were added. A note can be forgotten, or edited in its **Note 1** field (the number is the note's), with **Save** or **Cancel**.

### Our conversation {#conversation}

**Start a fresh Shop conversation in Claude Code** (the project and AI app named in the button) forgets what you and the clone said in that project in the AI app that answers now. Notes, settings, Recently and other projects stay. With no AI app chosen there is nothing to start afresh. If the AI app changed since the page showed it, Misha refuses and leaves that app's conversation as it was.

### Delete project {#delete}

**Delete project** removes a project's folder links, personality, routines, ignore list, notes and conversations. Its channels then use General, and DMs go to the one project that still lists the sender, or to General. Your Slack messages, the folders on disk and Recently stay. While the project has decisions waiting, workers running, replies in progress or approved Slack sends still going out, the dialog says so instead. Decide the decisions on Home and let the rest finish first.

## When a change takes effect {#when-changes-apply}

| Setting | Counts from |
| --- | --- |
| Channels, people, **Answer without a mention**, **Who I ignore**, **Marker** (as the call) | The next message Misha hears. A message already waiting is routed again when its turn starts, under the lists as they are then. One that no longer gets a turn ends without an answer. |
| Answering and Workers model and effort, **AI app**, **Personality**, **Routines**, notes, **Can start work**, folders, **May merge**, **Marker** and **Stealth** (as the text of a message) | The next time the clone starts an attempt at a message. An attempt already under way keeps what it began with, and so does a worker start already waiting for your approval: it launches with the model and effort it was requested with. Each project's conversation in each AI app is kept when you switch apps. |
| **Require my approval** | The next post, edit, reaction, file or start of work, even within an attempt under way. Cards already waiting still wait. |
| **Read my coding sessions** | The next time the clone tries to read your sessions. |
| **Start a fresh conversation** | The next attempt in that project. |
| **Notify me…** | At once. |
| **Open at login** | At once, as macOS reports it. |
| **Delete project** | At once, once nothing is under way in it. |

A running worker keeps the brief it was started with, so a change to **May merge** or **Can start work** doesn't reach back to it.
