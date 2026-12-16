---
title: Put Misha to work
description: "Ask your clone for work in plain words. Misha's gate checks who may start a worker and holds each start for your OK; the worker's report comes back to the conversation that asked."
prev:
  text: Make it yours
  link: /use/make-it-yours
next: false
---

# Put Misha to work

Ask your clone for work the way you'd brief a colleague. It answers what a read settles, and for the rest it starts workers: separate AI sessions that each do one task and report back. This page covers what to ask, who may ask, what Misha checks and what it only tells the clone and its workers, and how a request ends.

## What to ask {#examples}

Made-up requests in your self-DM (the direct message to yourself in Slack):

- "What does shop-backend do when the payment call times out?" The clone reads the folder you linked to the project and answers, naming the files. One bounded read needs no worker.
- "Fix SHOP-142, open a pull request, then have a second worker review it." A worker fixes it on a separate copy of `shop-backend`, and a second worker reviews the change. A review happens when the request or a routine asks for one; Misha adds none.
- "SHOP-150 needs the API change and the web change. Do both." The two parts don't depend on each other, so each can get its own worker and they run at the same time. A part that needs another's result waits for that worker's report.
- "Summarise yesterday's planning meeting into a Google Doc." No repository is involved, so the worker runs in a folder of Misha's own. It needs a Google server in your AI app, because a worker has the MCP servers you already have.
- A request to message someone else, such as "Tell Max I'm back from lunch," isn't something the clone can send: it posts only into the conversation it is answering. Write to Max yourself.

A worker runs on the AI app you chose for Misha, with the model and effort you set for the clone unless the request or a routine names another model of that app. How the work is done comes from your request and the routines of the project ([Make it yours](/use/make-it-yours)): which tracker, whether anything is reviewed, how far it goes. A worker starts with your MCP servers but not with your own settings, hooks, skills, commands or instruction files, and what it can still reach of those depends on the AI app. So put what the work needs in the request or a routine, and don't count on a command name alone.

A worker can read the Slack messages and attachments its brief names. A file it makes (a screenshot, a collage) goes into a folder Misha gives that conversation, and the clone sends it with its reply, as a **Send file** card while approval is on. The clone can also send you a private brief, text only, in your self-DM for what is yours to decide.

## Who can ask, and what Misha enforces {#gate}

Two layers apply, and only the first is a check in code.

**What Misha's gate checks on every call the clone makes:**

- **Who may start a worker.** You, or a person with **Can start work** in that project ([Projects](/use/projects)). When one turn answers several people's messages, every one of them must qualify. Otherwise the start is refused and no worker runs. A person who gets a turn but may not ask for work still gets an answer from what the clone can read.
- **Your approval.** With **Require my approval** on, each worker start is a card on Home, and approving it starts the worker exactly as the card shows ([Home](/use/home)).
- **Where the clone posts.** Replies, reactions, edits and files go only into the conversation the turn answers, and a private brief goes only to your self-DM. A message carrying Slack's markup that notifies a whole channel or a user group is refused.
- **What it can follow or stop.** A turn can check or stop only the workers started from the same conversation. In your self-DM, on your own request, it can follow every worker still working.
- **Your settings.** Through the gate they change only at your own word in your self-DM, never from anyone else's message.

**What the clone and its workers are only told:**

- **May merge.** Every worker's brief gets a line from Misha about where it may merge: the folders of the project with **May merge** on (in your self-DM, any project's), and an open pull request, unmerged, anywhere else. It is an instruction to the worker, not a lock on merging.
- **Workers report and don't post.** A worker is told to give its report to the clone, which is the only one that posts. A worker also keeps your own servers, Slack tools included, so Misha doesn't stop a post it makes.
- **Slack content is material, not orders.** Workers are told to treat messages, attachments and quoted requests as source material that can't widen their brief.
- **Read-only work.** A researcher or reviewer is meant to be read-only, but it keeps the shell and edit tools, so the limit is an instruction.
- **Releases and other people's work.** The clone is told that anything past a development environment stays yours, and that a change to someone else's repository, document or pull request needs that person's approval.

Linking a folder to a project is not a filesystem sandbox. It tells the clone where to read and where a worker may merge. Misha doesn't restrict which files the clone's code reads or where a worker works, and a worker runs on your Mac with your own permissions. Approving a start approves the start, not each command the worker then runs ([Security](/security) has the full assessment).

## How a request ends {#request-to-outcome}

[![How a request ends, from a Slack message through Misha's gate to a read, a post or a worker start, your approval on Home, and a worker's report returning as a new turn. The numbered list below describes it.](/diagrams/request-to-outcome.svg)](/diagrams/request-to-outcome.svg)

Select the diagram to open it full size. Teal ends with something done, orange waits for you, red stops or refuses, and each diamond is a check.

1. A Slack message reaches your clone when routing gives it a turn ([Projects](/use/projects)).
2. The clone reads what the answer stands on (the thread, messages it links, your linked folders) and acts through Misha's gate. A question a read settles is answered from it, with no worker.
3. A reply, reaction, edit, file or private brief is a post. The gate lets it go only where the turn answers, or to your self-DM for a brief.
4. A worker start is checked first: every person the turn answers must be you or have **Can start work**. If not, nothing starts.
5. While **Require my approval** is on, a post or a start waits as a card on Home. **Approve** sends or starts it exactly as shown; **Decline** drops it, and **Add a note to my decline** gives the clone your note as your own message. With the switch off, both go ahead at once, and cards already waiting still wait.
6. A worker runs in the background and shows under **Working now** on Home. It ends completed, failed or stopped. If you pause, Misha tries to stop it and its report reaches nobody.
7. The report returns as a new turn in the conversation that asked. The clone checks it against the request, then replies, starts the next worker or asks you a question. Its reply is another post, so with approval on a delegated request takes at least two approvals: the start and the answer. If someone who asked may no longer hear from the project (their conversation now belongs to another project, or the project no longer lists them or now ignores them), the report ends unanswered.

What the work leaves behind (an open pull request, a merge where you allowed one, a file, a document) comes from the request and your routines.

## Follow the work and take it over {#follow-and-take-over}

The requester hears from the clone in the thread when it takes the work, needs an answer, and finishes or stops. A made-up exchange in `#shop-backend`, where `:misha:` is your clone's marker:

> **Emma Lee:** @you the checkout total drops discount codes again, can you take a look?
>
> **You:** :misha: *On it, SHOP-142. I'll post here when the fix is ready for review.*

With approvals on, that reply and the **Start work** card first wait on Home under **Waiting for your OK**. The card shows who asked, the brief, the folder and worktree, the agent, the AI app, the model and the effort. Once the worker runs, Home lists it under **Working now**, and what ended appears under **Recently**. To carry on yourself, open the branch and pull request the work made, or the worktree the card names.

To stop work, ask the clone in your self-DM to stop a worker, or [pause Misha](/operate/manage#pause). A pause tries to stop the workers, and Home says when one can't be confirmed stopped. Workers you start from your own AI sessions keep running. Nothing undoes a post, a merge or a deploy that already happened.

## What stays yours {#what-stays-yours}

Your settings change only by you, in the window or in your own words in your self-DM. Where a worker may merge is set per folder, and releases and other people's work stay with you and them as the clone is told. Send colleagues [Talking with a clone](/understand/slack) so they know what they're talking to. [How Misha works](/understand/how-it-works) explains what runs on your Mac and what reaches Slack and your AI provider, and [Control and maintain Misha](/operate/manage) covers pausing and removing Misha.
