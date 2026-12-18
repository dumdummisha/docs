---
title: Projects
description: "General and your projects: which project a Slack message belongs to, who your clone answers there, and what a project keeps apart."
prev:
  text: Home
  link: /use/home
next:
  text: Make it yours
  link: /use/make-it-yours
---

# Projects

A project is one team or area of your work: the Slack channels it covers, the colleagues who may ask your clone for things there, the code folders, and the way your clone sounds and behaves for it. Misha always has one project called General, and you can add as many others as you like.

Projects keep colleagues apart. In the channels of a named project (any project but General) your clone answers only you and the people you list for that project. Someone who asks about the project's work without being on its list gets no answer.

## What a project holds {#holds}

You set all of this on the project's page in Settings.

| Part | What it does |
| --- | --- |
| Channels | The channels that belong to the project. Each has an **Answer without a mention** switch (off by default). Off: the clone looks at a message from a listed colleague only when it mentions you or is in a thread you started or have replied in. On: it looks at every message there from them. It still decides for itself whether anything is for you, and the switch doesn't bypass the People or ignore lists. |
| People | The colleagues the clone answers in the project's channels, and whose DMs go to the project when no other named project lists them. Each has a **Can start work** switch (off by default). |
| Folders | Code folders the clone can read and start workers in for this project. Each has a **May merge** switch. |
| Personality, Routines | How the clone writes in this project, and what it does on its own when a message matches. |
| Who I ignore | People the clone never answers, or answers only when they use your marker. |
| What I remember | Notes the clone keeps between conversations. |

A channel belongs to one project. Adding a channel that another project lists asks whether to move it, and you can change its **Answer without a mention** switch before you do. A person can be on several projects' lists, which matters for DMs (below). A project's name can't repeat another's or be General's.

## General {#general}

General is the default. It always exists and can't be renamed or deleted. Any channel no project lists, and any DM from someone who isn't listed in exactly one other project, uses General.

In General's channels nobody needs to be on a list: a person can get a turn there by the same triggers as anywhere else (below), unless General ignores them. A DM is different: it gets a turn only when its sender is on some project's People list, General's included. So General's People list sets who has **Can start work** there and lets the people on it reach the clone by DM; it doesn't decide where their DMs go. Its Channels list is for channels where you want a different **Answer without a mention** setting than the default.

## Where a message goes {#routing}

Each message goes to one project.

- **A message in a channel** goes to the project that lists the channel, or to General when none does.
- **A DM or group DM** goes to the one project other than General that lists its sender. If no such project lists them, or several do, it goes to General. Being on General's list changes nothing here, so a person on General's list and on one named project's list still goes to the named project.
- **Your DM with yourself** goes to General, except a thread that starts with a brief the clone sent you: your answers there go to the project whose turn sent the brief, or to General once that project is gone.

A person is matched by their Slack name: the handle, the display name or the real name, ignoring upper and lower case and a leading `@`. Slack lets anyone change their own display name, so the list identifies a name, not an account. [Security](/security) covers the consequence.

A short example. You have General, Shop and Support:

- Shop lists the channel `#shop-backend`, and Emma Lee and Max Becker.
- Support lists the channel `#support`, and Max Becker.
- General lists Emma Lee, with Can start work.

| Message | Project | Turn? | Why |
| --- | --- | --- | --- |
| Emma Lee DMs you | Shop | Yes | General doesn't count, and Shop is the only named project that lists her. |
| Max Becker DMs you | General | Yes | Two named projects list him. |
| Leo Novak DMs you | General | No | No project lists him, General included. |
| Emma Lee mentions you in `#shop-backend` | Shop | Yes | The channel is Shop's, and she is on Shop's list. |
| Leo Novak mentions you in `#shop-backend` | Shop | No | The channel is Shop's, and he isn't on its list. General doesn't take over. |
| Leo Novak mentions you in `#watercooler` | General | Yes | No project lists the channel, and General needs no list. |

## Who gets a turn {#who-gets-a-turn}

Routing decides the project. Whether the clone then looks at the message, which Misha calls a turn, depends on who wrote it:

- **You** get a turn for every message in your own DM with yourself. Anywhere else your message gets one only when it contains your marker (`:misha:` unless you changed it). Misha recognises you by your Slack account, so you don't need to list yourself.
- **Anyone else** gets a turn for a DM or group DM only when some project lists them, General included. In a channel they get one only when the message mentions you, is in a thread you started or one Misha has seen you or your clone reply in, or is in a channel with **Answer without a mention** on. In a named project's channel they must also be on its People list. Someone else's marker alone starts nothing.
- **A person you ignore** gets none, or, if you chose "Only when they use my emoji", gets one only when their message contains your marker and would otherwise qualify. Each project has its own ignore list.

A turn doesn't always end in a reply. The clone may react or send nothing, for instance when colleagues talk among themselves in a channel in a way that isn't for you. It answers colleagues only on the project's work and technical questions: a joke, small talk or anything else off the project gets a reaction at most from someone a project lists, and nothing from anyone else. When a message calls the clone about the project's work and it can't do what is asked, it says so briefly; calling it doesn't earn an off-project message a reply. It is told to reply to every message you write in your self-DM, though [approval](/use/home) can still hold the send. While Misha is paused no message gets a turn. Pause and resume it with **Pause** and **Resume** in the window or **Pause Misha** and **Resume Misha** in the menu bar ([Manage](/operate/manage#pause)).

## Work in a project {#work}

Whether a request may start a worker depends on who made it. The clone starts work for you, and for a person only when their **Can start work** switch is on in the project the message went to. When one turn answers several people at once, all of them need it. [Put Misha to work](/use/workflows) covers what asking for work looks like and [Home](/use/home) where you approve the start.

For work on a project's code, the clone's instructions have the worker use its own worktree of one of the project's folders; work with no repository gets a work folder instead. **May merge** adds a line to the worker's brief saying it may merge its own pull request. It is an instruction to the worker, not a lock on merging. In your self-DM the clone may read every project's folders, and workers may merge in any folder that has May merge on.

## One turn at a time {#queue}

The clone answers one turn at a time across all projects. Messages that arrive while it is busy wait in order, and the messages waiting in one conversation (a DM's main conversation, or one thread) that belong to the same project are answered together in one turn. Two colleagues who write in the same group DM can belong to different projects, and then they get separate turns. Workers aren't held up by this: they run in parallel.

## Create, change and delete {#manage}

**Create** a project from Settings, under Projects, with **New project**. First run's last step lets you create one or skip it. A new project starts with a one-time copy of General's personality, routines, ignore list and notes, so General's notes are visible to its clone from the start. Later changes to either don't follow, and its people, channels and folders aren't copied from General, and its conversations start empty. A project made in first run also gets the people, channels and folders you entered there. **Change** its lists and texts on its page.

**Start fresh** is a button on a project's page, named "Start a fresh Shop conversation in Claude Code" with your project and AI app. Your clone keeps one running conversation per project on each AI app, so it remembers what it said across the project's channels and DMs. Start fresh begins a new one on the chosen app and forgets what you and the clone said in that project there. The notes, settings, Recently and other projects stay.

**Delete** a project with the button at the bottom of its page. Its channels then use General, Misha removes its folder links, personality, routines, ignore list and notes and forgets its conversations (it doesn't delete the AI app's own session records), and DMs go to the single project that still lists their sender, or to General. Your Slack messages, the folders on disk and Recently stay. Misha refuses while the project has held decisions, pending or running workers, or queued or running replies, and says which; decide them on Home, let the work finish, then delete it. General can't be deleted.

[Make it yours](/use/make-it-yours) covers a project's personality, routines, ignore list and notes, and [Settings](/reference/settings) every field.
