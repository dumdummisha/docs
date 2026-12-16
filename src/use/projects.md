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

Projects keep colleagues apart. In a project's channels your clone answers only you and the people you list for that project. Someone who asks about the project's work without being on its list gets no answer.

## What a project holds {#holds}

You set all of this on the project's page in Settings.

| Part | What it does |
| --- | --- |
| Channels | The channels that belong to the project. Each has an **Answer without a mention** switch (off by default). Off: the clone answers when you are mentioned and in threads it is already in. On: it reads every message there and answers when something is for you. |
| People | The colleagues the clone answers in the project's channels and whose DMs go to the project. Each has a **Can start work** switch (off by default). |
| Folders | Code folders the clone can read and start workers in for this project. Each has a **May merge** switch. |
| Personality, Routines | How the clone writes in this project, and what it does on its own when a message matches. |
| Who I ignore | People the clone never answers, or answers only when they use your marker. |
| What I remember | Notes the clone keeps between conversations. |

A channel belongs to one project. Adding a channel that another project lists asks whether to move it, and you can change its **Answer without a mention** switch before you do. A person can be on several projects' lists, which matters for DMs (below). A project's name can't repeat another's or be General's, because you also name projects when you ask for a change in Slack, such as "In Shop, add Emma Lee."

## General {#general}

General is the default. It always exists and can't be renamed or deleted. Any channel no project lists, and any DM from someone who isn't listed in exactly one other project, uses General.

General answers everyone. Its People list therefore decides nothing about who gets an answer; it only sets who has **Can start work** there. Its Channels list is for channels where you want a different **Answer without a mention** setting than the default.

## Where a message goes {#routing}

Each message goes to one project.

- **A message in a channel** goes to the project that lists the channel, or to General when none does.
- **A DM or group DM** goes to the one project other than General that lists its sender. If no such project lists them, or several do, it goes to General. Being on General's list changes nothing here, so a person on General's list and on one named project's list still goes to the named project.

A person is matched by their Slack name: the handle, the display name or the real name, ignoring upper and lower case and a leading `@`. Slack lets anyone change their own display name, so the list identifies a name, not an account. [Security](/security) covers the consequence.

A short example. You have General, Shop and Support:

- Shop lists the channel `#shop-backend`, and Emma Lee and Max Becker.
- Support lists the channel `#support`, and Max Becker.
- General lists Emma Lee, with Can start work.

| Message | Goes to | Why |
| --- | --- | --- |
| Emma Lee DMs you | Shop | General doesn't count, and Shop is the only named project that lists her. |
| Max Becker DMs you | General | Two named projects list him. |
| Leo Novak DMs you | General | No project lists him. |
| Emma Lee mentions you in `#shop-backend` | Shop | The channel is Shop's, and she is on Shop's list. |
| Leo Novak mentions you in `#shop-backend` | Nobody | The channel is Shop's, and he isn't on its list. General doesn't answer in his place. |
| Leo Novak mentions you in `#watercooler` | General | No project lists the channel, and General answers everyone. |

## Who gets an answer {#who-gets-a-turn}

Routing decides the project. A message then gets an answer, which Misha calls a turn, only when all of these hold:

- **You** always get one in your own DM with yourself. Anywhere else your message gets one only when it contains your marker (`:misha:` unless you changed it). Misha recognises you by your Slack account, so you are on no list.
- **Anyone else** gets one in a DM, and in a channel only when the message mentions you, is in a thread you started or one the clone is already in, or is in a channel with **Answer without a mention** on. In a named project's channel they must also be on its People list. Someone else's marker alone starts nothing.
- **A person you ignore** never gets one, or, if you chose "Only when they use my emoji", gets one only when their message contains your marker and would otherwise qualify. Each project has its own ignore list.

A message that gets a turn can still end without a reply. When it needs nothing from you, isn't for you, or all the clone could say is that it can't help, the clone sends nothing. Your own messages in your self-DM always get a reply.

## Work in a project {#work}

Whether a request may start a worker depends on who made it. The clone starts work for you, and for a person only when their **Can start work** switch is on in the project the message went to. When one turn answers several people at once, all of them need it. [Put Misha to work](/use/workflows) covers what asking for work looks like and [Home](/use/home) where you approve the start.

A worker for a project starts on a separate copy of one of its folders. **May merge** adds a line to the worker's brief saying it may merge its own pull request. It is an instruction to the worker, not a lock on merging. In your self-DM the clone may read every project's folders, and workers may merge in any folder that has May merge on.

## One turn at a time {#queue}

The clone answers one turn at a time across all projects. Messages that arrive while it is busy wait in order, and the messages waiting in one conversation (a DM's main conversation, or one thread) are answered together in one turn. Workers aren't held up by this: they run in parallel.

## Create, change and delete {#manage}

**Create** a project from Settings, under Projects, with **New project**. First run's last step creates one too. **Change** its lists and texts on its page, or ask in your self-DM: "In Shop, add Emma Lee." A request that names no project changes General, and when it is unclear which project you mean, the clone asks.

**Start fresh** is a button on a project's page, named "Start a fresh Shop conversation in Claude Code" with your project and AI app. Your clone keeps one running conversation per project on each AI app, so it remembers what it said across the project's channels and DMs. Start fresh begins a new one on the chosen app and forgets what you and the clone said in that project there. The notes, settings, Recently and other projects stay.

**Delete** a project with the button at the bottom of its page. Its channels then use General, its folder links, personality, routines, ignore list, notes and conversations are deleted, and DMs go to the single project that still lists their sender, or to General. Your Slack messages, the folders on disk and Recently stay. Misha refuses while the project has decisions waiting, workers running or a reply in progress, and says which; decide them on Home, let the work finish, then delete it. General can't be deleted.

[Make it yours](/use/make-it-yours) covers a project's personality, routines, ignore list and notes, and [Settings](/reference/settings) every field.
