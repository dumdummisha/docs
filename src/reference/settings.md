---
title: Settings
description: "Every field in Misha's Settings: its label, default, limits, whether it applies to every project or one, and when a change takes effect."
prev: false
next: false
---

# Settings

Every setting lives in the Misha window, on **Settings**. Nothing you write in Slack changes one, and no command or tool outside the window does either. This page lists each field with its label, default and limits. [Make it yours](/use/make-it-yours) explains what the choices mean, and [Projects](/use/projects) how a message finds its project.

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

**Pause** and **Resume** are not settings: they sit in the window's header on Home and Settings ([Control and maintain Misha](/operate/manage#pause)).

A switch or a choice saves when you change it. A text field has a save button beside it (**Save marker**, **Save personality**, **Save routines**, **Save effort**), and a list takes **Add**. A change Misha refuses says why and changes nothing.

## For every project

### Your AI {#your-ai}

**Your AI** chooses the AI app, then a model and an effort for each of two roles: **Answering**, the model that writes the clone's messages, and **Workers**, the model the workers it starts run on. Each AI app keeps its own pair for each role, so switching apps and back finds the choices you left.

| Field | Default | Limits |
| --- | --- | --- |
| **AI app** | None until you choose one in first run. | Claude Code, OpenCode, Codex or Antigravity. |
| **Answering, Model** (**Base model** on Antigravity) | The model the app's own list names as its default. On OpenCode, GPT-6 Astra at medium when OpenCode's list offers it. | A model in the app's list, which Misha asks the app for. |
| **Answering, Effort** (**Reasoning effort** on Codex, **Thinking level** on Antigravity) | The effort the list names as the model's default, saved with the model. Empty means the app's default for that model. | An effort the chosen model runs at. OpenCode takes it typed, checked against the same list. |
| **Workers, Model** | Claude Code and Antigravity: the newest Opus in the list. OpenCode: GPT-6 Astra. Codex: the model its list marks as default. The field says which until you choose. | A model in the app's list. |
| **Workers, Effort** | High where the default model runs at it, otherwise the app's own effort. On Codex, the effort its list marks as default. | An effort the chosen model runs at. |

How the choices behave:

- A new model keeps the current effort when it runs at it, and otherwise takes its own default effort.
- When an app's list names no default for a role, nothing is chosen for it. For **Answering** that means the clone has no model to run on, so choose one. For **Workers** it means a worker start is refused with "Choose the model workers run on.", and so is approving a held worker start, until you choose.
- When Misha can't get the app's list, the page says so and keeps your saved choice. You can keep it or clear its effort, but not pick something it can't check.
- The Workers model is a default: a request or a routine can name another model for one worker.
- A pick the list doesn't offer is refused (the page says the app doesn't offer that model, or that the model doesn't run at that effort).

### Approval and voice {#approvals}

| Field | Default | Limits |
| --- | --- | --- |
| **Require my approval** | On. | None. |
| **Marker** | `:misha:` | Can't be empty. |
| **Stealth: no marker, no italics** | Off. | None. |

**Require my approval** holds the clone's posts, reactions, files and starts of work as cards on Home until you decide ([Home](/use/home#approvals)). Turning it off lets new actions go out without asking, and what is already waiting still waits. Approving a start of work doesn't approve each command the worker then runs.

**Marker** starts every message the clone sends outside your conversation with yourself, in every project, and a message of yours that contains it calls the clone outside that conversation. **Stealth** sends the clone's messages outside your self-DM with neither the marker nor the italics. In your self-DM they stay marked.

### This Mac {#this-mac}

| Field | Default | Limits |
| --- | --- | --- |
| **Open at login** | Whatever macOS says: off until you turn it on. | macOS decides: it may ask you to allow Misha in System Settings › General › Login Items first, and the page says so. |
| **Notify me when a decision needs your OK or I couldn't answer** | Off. Home offers it once something is under Recently. | None. Alerts name no person or message. |
| **Read my coding sessions** | Off. | None. |

**Open at login** is macOS's own login item, so Misha reads it from macOS instead of keeping a copy, and the switch stays unavailable until it has. The menu bar has the same switch ([Home](/use/home#login)). **Read my coding sessions** lets the clone summarize your coding sessions stored on this Mac, with your AI, when you ask it to. [Privacy](/privacy) says what goes where.

## Projects

Settings lists General, each project you made, and **New project**. **New project** makes a project named "New project" (then "New project 2" and so on) and copies General's personality, routines, ignore list and notes into it once. Its channels, people and folders start empty, and later changes to General don't follow.

### Name {#name}

A project has a name, changed at the top of its page. General's can't be changed, and General can't be deleted.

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
| **Add a person** | None. | The person's exact Slack name, or their Slack username if two people share it. Not blank, and not already on this list. A person can be on several projects' lists. |
| **Can start work** | Off. | None. |

Names are compared ignoring case and a leading `@`. After you add or remove someone, the page says where their DMs go now ([Projects](/use/projects#routing)). General's list sets only **Can start work** there.

### Folders {#folders}

| Field | Default | Limits |
| --- | --- | --- |
| **Add folders** | None. | Drop folders on the zone, or choose several at once. Each must be a full path to a folder Misha can read. A folder already in the project is refused, and so is the same folder given twice. If any folder in one add is refused, none is added. |
| **May merge** | Off. | None. |

Misha keeps a folder under the path macOS spells for it, symlinks resolved. The same folder may be linked in more than one project. **Remove** unlinks it and leaves the folder as it is. **May merge** is an instruction to the project's workers, not a lock on merging.

### How I sound here {#personality}

| Field | Default | Limits |
| --- | --- | --- |
| **Personality** | General starts with a short starter text, which you can edit or clear. A new project copies General's. | None: any length, and empty is allowed. |

### Routines {#routines}

| Field | Default | Limits |
| --- | --- | --- |
| **What I do on my own** | General starts with a starter set of routines for code changes, bug reports and reviews, which you can edit or clear. A new project copies General's. | None: any length, and empty is allowed. |

Routines grant no access ([Make it yours](/use/make-it-yours#routines)).

### Who I ignore {#ignore}

| Field | Default | Limits |
| --- | --- | --- |
| **Add a person** | None. | The person's exact Slack name, or their Slack username if two people share it. Not blank, and not already on this list. |
| **When I answer** | **Never answer**. | **Never answer** or **Only when they use my emoji**. |

Each project has its own list. **Remove** lifts the restriction and nothing else.

### What I remember {#notes}

| Field | Default | Limits |
| --- | --- | --- |
| **Add a note** | None. | A note can't be empty, and Misha keeps it without the spaces around it. No limit on length or count. |

A note can be edited or forgotten. Notes are numbered on the page in the order they were added.

### Our conversation {#conversation}

**Start a fresh Shop conversation in Claude Code** (the project and AI app named in the button) forgets what you and the clone said in that project in the AI app that answers now. Notes, settings, Recently and other projects stay. With no AI app chosen there is nothing to start afresh. If the AI app changed since the page showed it, Misha refuses and leaves that app's conversation as it was.

### Delete project {#delete}

**Delete project** removes a project's folder links, personality, routines, ignore list, notes and conversations. Its channels then use General, and DMs go to the one project that still lists the sender, or to General. Your Slack messages, the folders on disk and Recently stay. While the project has decisions waiting, work running or a reply in progress, the dialog says so instead, and you decide them on Home first.

## When a change takes effect {#when-changes-apply}

| Setting | Counts from |
| --- | --- |
| Channels, people, **Answer without a mention**, **Who I ignore**, **Marker** (as the call) | The next message Misha hears. A message already waiting is routed again when its turn starts, under the lists as they are then. One that no longer gets a turn ends without an answer. |
| Model and effort, **AI app**, **Personality**, **Routines**, notes, **Can start work**, folders, **May merge**, **Marker** and **Stealth** (as the text of a message) | The next time the clone starts an attempt at a message. An attempt already under way keeps what it began with. Each project's conversation in each AI app is kept when you switch apps. |
| **Require my approval** | The next post, reaction, file or start of work, even within an attempt under way. Cards already waiting still wait. |
| **Workers, Model** and **Effort** | The next worker start. |
| **Read my coding sessions** | The next time the clone tries to read your sessions. |
| **Start a fresh conversation** | The next attempt in that project. |
| **Notify me…** | At once. |
| **Open at login** | At once, as macOS reports it. |
| **Delete project** | At once, once nothing is under way in it. |

A running worker keeps the brief it was started with, so a change to **May merge** or **Can start work** doesn't reach back to it.
