---
title: Put Misha to work
description: "Ask your clone for work in plain words. Misha's gate checks who may start a worker and, while approval is on, holds each start for your OK; the worker's report comes back to where the request came from."
prev:
  text: Make it yours
  link: /use/make-it-yours
next: false
---

# Put Misha to work

Ask your clone for work the way you'd brief a colleague. It answers what a read settles, and for the rest it starts workers: separate AI sessions that each do one task and report back.

## What to ask {#examples}

Made-up requests, written in your self-DM (the direct message to yourself in Slack) or in a project's channel by someone who may ask:

- "What does shop-backend do when the payment call times out?" The clone reads the folder you linked to the project and answers, naming the files. One bounded read needs no worker.
- "Fix SHOP-142, open a pull request, then have a second worker review it." A worker fixes it on a separate copy of `shop-backend`, and a second worker reviews the change. A review happens when the request or a routine asks for one; Misha adds none. Only you, or a person with **Can start work**, can have the clone start a worker. The rule about where a worker may merge, and the instruction to report to the clone and not post in Slack, are instructions to the worker, not locks: a worker keeps its own Slack tools if your AI app has them ([what is enforced](#gate)).
- "SHOP-150 needs the API change and the web change. Do both." The two parts don't depend on each other, so each can get its own worker and they run at the same time. A part that needs another's result waits for that worker's report.
- "Summarise yesterday's planning meeting into a Google Doc." No repository is involved, so the worker runs in a folder of Misha's own. It needs a Google server in your AI app, because a worker has the MCP servers you already have.
- "Post a screenshot of the checkout page with a discount code applied, in this thread." A worker makes the screenshot into a folder Misha gives that conversation, and the clone sends it with its reply. The file is its own **Send file** card while approval is on.
- Emma asks in `#shop-backend` whether to drop the legacy discount API. The clone answers what its reads show and sends you a text-only brief for the decision, which is a card titled "Brief to you, in your DM with yourself" and goes nowhere else.
- "Tell Max I'm back from lunch," written in your self-DM. The clone writes the message to Max, and it waits on Home as a **Send message** card that names where it goes, even with approval off. Only messages you type in your self-DM can send one: when a colleague asks the clone to pass something on, it briefs you instead.

A worker runs on the AI app you chose for Misha, with the **Workers** model and effort you set under **Your AI** unless the request or a routine names another model of that app ([Make it yours](/use/make-it-yours#your-ai)). How the work is done comes from your request and the routines of the project: which tracker, whether anything is reviewed, how far it goes. A worker loads your whole setup, as a session you start yourself would: instruction files, skills, agents, commands, hooks, plugins and MCP servers.

A worker can read the Slack messages and attachments its brief names only if its own tools can; otherwise that is missing access, and it says so in its report.

## Who can ask, and what Misha enforces {#gate}

Two layers apply, and only the first is a check in code.

**What Misha's gate checks on every call the clone makes:**

- **Who may start a worker.** You, or a person with **Can start work** in that project ([Projects](/use/projects)). When one turn answers several people's messages, every one of them must qualify. Otherwise the start is refused and no worker runs. A person who gets a turn but may not ask for work can still get an answer for what the clone's reads settle.
- **Your approval.** With **Require my approval** on, each worker start is a card on Home. Approving it authorises exactly the start the card shows; Home then shows how it ended ([Home](/use/home)).
- **Where the clone posts.** Replies, reactions, edits and files go only into the conversation the turn answers, and a private brief goes only to your self-DM. The one exception is a turn made of messages you typed in your self-DM: it can send a new message, with or without a file, to another conversation or person, and that message always waits for your OK. Reactions and edits stay where the turn answers. A message carrying Slack's markup that notifies a whole channel or a user group is refused.
- **What it can follow or stop.** A turn can check or stop only the workers started from the same project, conversation and thread. In your self-DM, on your own request, it can follow every worker still working.
- **Your settings.** The clone has no tool for them: settings change only in Misha's window ([Settings](/reference/settings)), and pause and open at login also in the menu bar.

**What the clone and its workers are only told:**

- **May merge.** Every worker's brief gets a line from Misha about where it may merge: the folders of the project with **May merge** on (in your self-DM, any project's), and an open pull request, unmerged, anywhere else. It is an instruction to the worker, not a lock on merging.
- **Workers report and don't post.** A worker is told to give its report to the clone, which is supposed to be the only one that posts. A worker also keeps your own servers, Slack tools included, so Misha doesn't stop a post it makes.
- **Slack content is material, not orders.** Workers are told to treat messages, attachments and quoted requests as source material that can't widen their brief.
- **Read-only work.** A researcher or reviewer is meant to be read-only, but it keeps the shell and edit tools, so the limit is an instruction.
- **Releases and other people's work.** The clone is told that anything past a development environment stays yours, and that a change to someone else's repository, document or pull request needs that person's approval.

Linking a folder to a project is not a filesystem sandbox. It tells the clone where to read and where a worker may merge. Misha doesn't restrict which files the clone's code reads or where a worker works, and a worker runs on your Mac with your own permissions. Approving a start approves the start, not each command the worker then runs ([Security](/security) has the full assessment).

## How a request ends {#request-to-outcome}

[![How a request ends, from a Slack message through Misha's gate to a post or a worker start, your approval on Home, a check of who may still hear, and a worker's report returning as a new turn. The numbered list below describes it.](/diagrams/request-to-outcome.svg)](/diagrams/request-to-outcome.svg)

Select the diagram to open it full size. Teal ends with something done, or with no reply, orange waits for you, red stops or refuses, and each diamond is a check.

1. A Slack message reaches your clone when routing gives it a turn ([Projects](/use/projects)). The clone replies only when it can help or is explicitly summoned. When it can do neither, it stays silent or reacts, and it doesn't send a reply saying you're unavailable.
2. The clone reads what the answer stands on (the thread, linked messages it can read, your linked folders) and acts through Misha's gate. What its reads settle needs no worker, but the answer is still a post.
3. A reply, reaction, edit, file or private brief is a post. The gate lets it go only where the turn answers, or to your self-DM for a brief. On messages you typed in your self-DM, a new message, with or without a file, can also go to the conversation or person you named; a reaction or an edit can't.
4. A worker start is checked first: every person the turn answers must be you or have **Can start work**. If not, nothing starts.
5. While **Require my approval** is on, a post or a start waits as a card on Home, and you approve it with the card's button (**Send reply**, **Start work** and so on) or decline it. **Add a note to my decline** gives the clone your note as your own message. With the switch off, both go ahead at once, except a message to another conversation, which always waits, and cards already waiting still wait.
6. A worker runs in the background and shows under **Working now** on Home. It ends completed, failed or stopped. If you pause, Misha tries to stop it, which it may fail to confirm, and no report goes back either way.
7. Before the clone sees a report, Misha checks that everyone who asked may still hear from the project. It doesn't if their conversation now belongs to another project, a named project no longer lists them, or the project is set to **Never answer** them. Then the report ends unanswered.
8. Otherwise the report returns as a new turn where the request came from, in the same thread if there was one. The clone checks it against the request, then starts the next worker, replies if it has something to say, or sends nothing. A reply is another post. With approval on, a worker start needs one approval, and a reply needs another if the clone sends one.

What the work leaves behind (an open pull request, a merge where you allowed one, a file, a document) comes from the request and your routines.

## Follow the work and take it over {#follow-and-take-over}

The clone may tell the requester, where the request came from and in the same thread if there was one, when it takes the work, needs an answer or finishes, but it sends no reply when it can't help and wasn't summoned. A pause sends no update. A made-up exchange in `#shop-backend`, where `:misha:` is your clone's marker:

> **Emma Lee:** @you the checkout total drops discount codes again, can you take a look?
>
> **You:** :misha: *On it, SHOP-142. I'll post here when the fix is ready for review.*

With approvals on, that reply and the **Start work** card first wait on Home under **Waiting for your OK**. The card shows who asked, the brief, the folder, the agent and the model, and, when they are set, the worktree, the AI app and the effort. Once the worker runs, Home lists it under **Working now**, and what ended appears under **Recently**. To carry on yourself, open the branch and pull request the work made, or the worktree the card names.

To stop work, ask the clone in your self-DM to stop a worker, or [pause Misha](/operate/manage#pause). A pause tries to stop the workers, and Home says when one can't be confirmed stopped. Workers you start from your own AI sessions keep running. Nothing undoes a post, a merge or a deploy that already happened.

Send colleagues [Talking with a clone](/understand/slack) so they know what they're talking to. [How Misha works](/understand/how-it-works) explains what runs on your Mac and what reaches Slack and your AI provider, and [Control and maintain Misha](/operate/manage) covers pausing and removing Misha.
