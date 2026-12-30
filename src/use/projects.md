---
title: Projects
description: "Choose who Misha answers in a channel, where DMs go and which colleagues can ask it to start work."
prev:
  text: Home
  link: /use/home
next:
  text: Make it yours
  link: /use/make-it-yours
---

# Projects

Say Emma should be able to ask about checkout in `#shop-backend`, but you'd like to be the one who asks for code changes. Create a project called Shop, add that channel and Emma, and leave **Can start work** off for her.

Now Emma can mention you there and get an answer from the code you link. If she asks for a fix, Misha won't start a worker for her.

## Set up a team {#holds}

Open **Settings › New project**, give it a name and choose **Save name**.

1. Add the team's **Channels**. Each channel belongs to one project. If another project already has it, Misha asks before moving it.
2. Add **People** by Slack name. Only you and the people on this list can get an answer in the project's channels. Someone left off the list won't get an answer there through General either.
3. Add the **Folders** with the team's code. These point Misha to the right repositories. They don't restrict which files it can read.

Check the project's [ignore list and notes](/use/make-it-yours#project). Misha copies these once from General. Conversations start empty. A new project uses default personality traits and workflows saved for all projects. Give it its own [voice and workflows](/use/make-it-yours#how-i-work) in Settings.

## What happens outside Shop? {#general}

Every setup has a project called General. It covers channels you haven't assigned anywhere else, even if you skipped the project step during setup.

In General's channels, anyone you haven't ignored can reach the clone by mentioning you or replying in a thread you're in. Adding people to General doesn't close those channels to everyone else. To limit a channel to a list of people, put it in a separate project.

General's People list lets someone reach Misha by DM and lets you give them permission to start work in General. Its Channels list lets you switch on **Answer without a mention** for specific channels.

## Where DMs go {#routing}

A colleague's DM or group DM reaches Misha only if at least one project lists the sender. To pick the project, count how many lists they're on **apart from General**.

| Where you listed the sender | Where Misha handles their DM |
| --- | --- |
| Shop | Shop |
| Shop and General | Shop |
| Shop and Support | General |
| General alone | General |
| Nowhere | Misha skips the message |

For example, Max can ask for work in Shop but lose that ability in a DM if you add him to Support too. The DM now goes to General. Misha checks **Can start work** there.

When you call your clone with your marker in a one-to-one DM, the other person's lists pick the project: the one named project that lists them, otherwise General. Your own message gets a turn even if no project lists them.

Your DM with yourself uses General. One exception: if Misha sent you a private brief, your replies in that thread go back to the project that sent it. If you've since deleted that project, they go to General.

## Messages that reach the clone {#who-gets-a-turn}

Misha calls each pass over a message or group of messages a *turn*. The clone can reply, react or say nothing.

- In your DM with yourself, type normally. Anywhere else, include your marker (`:misha:` by default) in your own message to call your clone.
- In a channel, colleagues can mention you, reply in a thread you started or reply where Misha has seen you or your clone participate. Their use of your marker alone isn't enough.
- Turn on **Answer without a mention** for a channel and Misha considers every eligible message there. It still checks the People and [ignore](/use/make-it-yours#ignore) lists, and it's told to stay out of conversations that don't concern you.

The clone is meant to answer colleagues' project and technical questions. [Talking with a clone](/understand/slack#when-it-answers) explains why it may leave a message alone. [Pause](/operate/manage#pause) stops turns across all projects.

## Who can start work? {#work}

You can. For anyone else, turn on **Can start work** beside their name in the project that will handle the message. If Misha groups several people's messages together, everyone in the group needs permission.

Misha recognises you by your Slack account ID. For colleagues, it matches a handle, display name or real name, ignoring case and a leading `@`. Someone who changes their display name to match a listed colleague can [gain that colleague's access](/security#residual-risks), including permission to start work.

For code changes, workers are told to use a separate Git worktree. **May merge** tells them which repositories they may merge in. It's an instruction, not a permission check. In your DM with yourself the clone can consult folders across projects, and the merge instructions include every folder with **May merge** on. [Follow a request through a worker](/use/workflows)

## When messages arrive together {#queue}

The clone takes one turn at a time across all projects. It starts with the oldest waiting message and can answer other waiting messages in the same project and conversation together. Separate threads get separate turns. So do two people in the same group DM whose messages belong to different projects. Workers can run in parallel while the clone answers.

## Change or delete a project {#manage}

Open the project in **Settings** to edit it. You can move a channel, list someone in several projects or unlink a folder without deleting its files. [Settings](/reference/settings#projects) lists the controls.

**Start a fresh conversation** if the clone keeps bringing up old work. In each AI app, the clone shares one conversation across a project's channels and DMs. Starting fresh resets that context for this project in the selected app. It keeps notes, settings, Recently and the transcripts in the AI app.

**Delete project** removes its lists, folder links, instructions, notes and conversation links. Its channels go back to General, where more people may now reach the clone. DMs follow the [remaining lists](#routing). Your files, Slack messages, AI app transcripts and Recently stay.

If [deletion is blocked](/operate/troubleshooting#project-delete), decide any waiting cards and let replies, approved sends and workers finish. You can't rename or delete General.
