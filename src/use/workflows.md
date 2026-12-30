---
title: Put Misha to work
description: "Ask a question about checkout, get a bug investigated or have a change reviewed. See where a worker starts and where you take over."
prev:
  text: Make it yours
  link: /use/make-it-yours
next:
  text: How Misha works
  link: /understand/how-it-works
---

# Put Misha to work

Try asking about the same piece of code two different ways. In these examples you've linked the Shop repository and you're writing to yourself in Slack.

## A question, then a job {#examples}

> When a gift card only covers part of an order, when do we show the credit card form?

The clone can read the checkout code and point you to the condition that controls the form. It can do that without starting a worker.

> I tried a $20 gift card on a $35 order as a guest. The card form disappeared. Find out why. Don't change anything yet.

Now you're asking what happened to a particular order. The code alone can't tell you. Misha can start a **worker**, a separate session of your AI app, to reproduce the bug or check logs it has access to.

With approvals on, look for **Start work** on [Home](/use/home#approvals). If the instructions say to fix the bug when you only wanted a diagnosis, decline with a note. If no card appears, [check the worker model](/operate/troubleshooting#worker-model).

## What happens if you ask for a fix? {#request-to-outcome}

> Fix SHOP-142. Add a test for the $15 balance and send me the pull request. Leave the merge to me.

For this example, [save a workflow](/use/make-it-yours#workflows) for the project the work belongs to: Shop if you made that project, otherwise **General**. In your DM with yourself the clone uses the workflows of the project a request is about. In **What to do**, ask for a bug check, a plan review and an independent review of the fix. With approvals on, each worker the clone requests waits for you on Home. With tracker and repository access, the work might go like this:

1. A worker checks the evidence for the bug. If it can't see the logs or reproduce the problem, it reports what's missing.
2. A coordinating worker gets the plan reviewed before anyone changes code. Code work happens in a separate Git checkout called a worktree.
3. An implementer fixes checkout and adds the test. A separate reviewer checks the pull request, including any fixes made after review.
4. You asked to handle the merge. The pull request stays open. Look for the link in your DM and check the test before you merge.

If you want the team to get the update in a channel instead, make the request there with your marker, for example `:misha:`. A reply to a channel message goes in its thread. With approvals on, you decide separately whether to send that reply.

You can [change the workflow](/reference/settings#workflows). For example, ask the worker to verify a development deployment after a merge where you've enabled **May merge**. Releases and deployments beyond development stay with you. The clone is told to start one only on your own word: a message of yours that asks for the act and names it and the environment, or your go-ahead for one act of a brief the clone sent you that names both. A question about readiness isn't a go. Short of production, a workflow can also hold your standing decision: a line that says which act, in which environment and at whose request (a person you name, or the people allowed to start work). It counts only when such a person asks for that act themselves, and naming a colleague there doesn't give them **Can start work**. Review and deployment rules are instructions, not checks the app enforces.

<details>
<summary>Follow a message through the app</summary>

[![A Slack request can end in silence, a reply or a worker start. Home can hold replies and starts. Misha checks the audience again before returning the worker's report to the clone.](/diagrams/request-to-outcome.svg)](/diagrams/request-to-outcome.svg)

Open the diagram to zoom in. Orange means a decision is waiting for you. Red marks a refusal or stop.

Before passing a report back to the clone, Misha checks that the conversation still belongs to the project and that the original requesters can still hear from it. Moving a channel, removing someone from a named project or choosing **Never answer** can stop the report. Otherwise the clone can use it to answer, start the next task or leave the thread alone.

</details>

## Other things to try

| Ask | What it takes |
| --- | --- |
| “Check the API and the website for other places that hide the card form.” | Independent checks can run in parallel. Work that needs an earlier result waits for it. |
| “Show me checkout with a discount code applied.” | A worker needs access to the page and a way to take a screenshot. The clone can then offer a **Send file** card. |
| “Put yesterday's planning decisions in a Google Doc.” | A worker needs the meeting notes and a connected Google tool. Without a repository, it works in Misha's own folder. |
| “Tell Max I'm back from lunch.” | Type this in your DM with yourself. Check the recipient on **Send message**. This always needs your approval. |

If a decision is yours, the clone can send you a private brief instead. Reply in that thread to [keep the same project](/use/projects#routing).

## What you're approving {#gate}

You and [colleagues with permission](/use/projects#work) can ask for workers. Other colleagues can still ask questions the clone can answer itself.

Each worker the clone starts needs its own OK while approval is on. **That approval covers the start, not the commands that follow.** A coordinating worker can start other workers itself. Those starts don't come back to Home.

Workers use the AI app you picked and the [Workers model and effort](/reference/settings#your-ai), unless you or a workflow name another model in that app. They load your instructions, skills, commands, hooks, plugins and connected tools. For example, the clone can read an attachment in Slack, but a worker that needs the original must have its own Slack access.

Workers are told to report back to the clone, keep read-only tasks read-only and ask before changing someone else's work. They still have shell access and your sign-ins. If a worker posts through its own Slack tool, Misha won't hold or mark the post. [See exactly what Misha enforces](/security#enforced).

## Follow the work or take over {#follow-and-take-over}

Look under **Working now** on Home for a running job and **Recently** for its outcome. To take over, ask Misha in your DM with yourself to stop that worker, then open its worktree, branch or pull request. In another conversation the clone can only check or stop workers it started in that same project, conversation and thread.

[Pause Misha](/operate/manage#pause) to stop new turns and try to stop all of its workers. Check Home for any it couldn't confirm stopped. A pause doesn't send a progress update to the requester or undo a change already made.
