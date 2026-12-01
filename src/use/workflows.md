---
title: Put Misha to work
description: "Misha wraps your own Claude Code or OpenCode, so you ask it for work the way you ask those sessions: in plain words, naming your skills, commands and models."
prev:
  text: Make it yours
  link: /use/make-it-yours
next: false
---

# Put Misha to work

## Ask the way you ask your own sessions {#examples}

Write to your clone the way you'd type to Claude Code: the skills, `/commands` and models you name work the same way. Made-up requests in your self-DM (the direct message to yourself in Slack):

- "What does shop-backend do when the payment call times out?" The clone reads the folder you linked and answers, naming the files. One bounded read needs no worker.
- "Fix SHOP-142 with /fix-bug, open a pull request, then have GPT review it." A worker fixes it in a worktree of `shop-backend` following your own `/fix-bug` command, and a second worker on GPT reviews the change.
- "SHOP-150 needs the API change and the web change. Do both." The two parts don't depend on each other, so each gets its own worker and they run at the same time. A part that needs another's result waits for that worker's report.
- "Summarise yesterday's planning meeting into a Google Doc." No repository is involved, so the worker runs in a scratch folder of its own.
- "Tell Max I'm back from lunch." The clone can send that message itself as a DM to Max Becker, without a worker. It is instructed to say it is passing on your words and to report whether the message went out, waits for your OK, was refused, or may or may not have gone out. Repeating the send for the same turn and place sends nothing new ([the rule](/reference/tools#slack-send-text)). Files and images still go through a worker.

Workers use the model of the runtime the clone runs on (Claude on Claude Code, GPT on OpenCode) unless you or your [Routines](/use/make-it-yours#routines) name another model. GPT runs through your OpenCode signed in to OpenAI; add **GPT** from the **Catalogue** on Extensions and it checks that sign-in. A service the request needs, such as Jira or Google, has to be added on Extensions too ([Tools and services](/use/make-it-yours#connect-for-a-task)).

How work is done comes from your request and your Routines, just as in your own sessions: which tracker it uses, whether anything is reviewed and how far it goes. A new account's Routines start with [a default](/use/make-it-yours#routines) you can change or clear; Misha has no procedure beyond them.

## How a request ends {#request-to-outcome}

[![A request and its possible outcomes, from a Slack message through five paths to answers, changes, pull requests, waits, stops and your decisions, with your OK on Home before anything goes out or starts. The numbered list below describes it.](/diagrams/request-to-outcome.svg)](/diagrams/request-to-outcome.svg)

Select the diagram to open it full size. Teal ends with a result, orange waits, red stops or refuses, yellow is your decision, and a dashed outline applies only when its condition holds.

1. A Slack message reaches your clone.
2. The clone reads the thread and judges the request. While **Require my approval** is on, its reply, and any work it would start, waits on Home for your OK; declined, nothing goes out or starts.
3. Staging, production and a release are refused. A change to someone else's code or document needs their approval first.
4. **A question** one read settles gets a marked answer naming its source. If a request needs more and the asker may not ask for work, the clone answers every part a read settles and only the rest goes to you. What is yours alone (your time, a decision no source settles, a merge or a release) waits for you. [Talking with a clone](/understand/slack#your-messages) explains which messages call it.
5. **Your own change** to a Doc, Sheet, ticket or page is made by the clone, which says what changed. If anyone else asks, nothing changes and it goes to you.
6. **Research** goes to a worker, which reports with sources and doubts. A confirmed problem goes on as work.
7. **Work** goes to workers, one per independent part. It ends with an open pull request, a merge where workers may merge, or a result in the thread. It can also wait on something missing, stop (you paused, or it failed twice), have one part blocked by a missing sign-in while the independent parts go ahead, or ask you one short question.

## Follow the work and take it over {#follow-and-take-over}

The requester hears in the thread when the clone takes the work, needs an answer, and finishes or stops; when it is someone else, you also get a brief in your self-DM. A made-up exchange in `#shop-backend`, where `:misha:` is your clone's emoji:

> **Emma Lee:** @you the checkout total drops discount codes again, can you take a look?
>
> **You:** :misha: *On it, SHOP-142. I'll post here when the fix is ready for review.*

With approvals on, that reply and the work behind it first wait on Home under **Waiting for your OK**. Once they run, Home lists the workers under **Working on now**. To carry on yourself, open the branch and pull request the work made, or its worktree in `~/.misha/workers/worktrees`; work with no repository runs in `~/.misha/workers/scratch`.

To stop work, ask the clone in your self-DM to stop a worker, or [pause Misha](/operate/manage#pause). Workers you start from your own Claude Code or OpenCode sessions keep running. Nothing undoes a post, a merge or a deploy that already happened.

## What stays yours {#what-stays-yours}

Staging, production and releases are refused whoever asks, the limits in your settings change only by you, and someone else's work needs their own approval. [How Misha works](/understand/how-it-works#clone-turns) has who may do what.

Send colleagues [Talking with a clone](/understand/slack) so they know what they're talking to. [How Misha works](/understand/how-it-works) explains what runs on your Mac and what reaches Slack and your model provider, and [Control and maintain Misha](/operate/manage) covers pausing, Home and removing Misha.
