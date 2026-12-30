---
title: Home
description: "Read a draft, send it back with a correction or let a worker start. Find out what happened if a reply never arrived."
prev:
  text: Get started
  link: /start/get-started
next:
  text: Projects
  link: /use/projects
---

# Home

A dot on Misha's face in the menu bar means you have a decision to make. Click the face and choose **Open Misha**. Check the Slack account at the top of Home, then look under **Waiting for your OK**.

<details>
<summary>See the whole window</summary>
<figure class="shot"><img class="shot__image" src="/captures/v2-home.png" alt="Example Home window. Misha is answering Emma Wong in #shop-backend. A worker start and a reply need approval, two workers are running and Recently shows earlier results." width="2200" height="3500" loading="lazy" decoding="async"></figure>
</details>

## Waiting for your OK {#approvals}

<figure class="shot"><img class="shot__image" src="/captures/v2-held-card.png" alt="A draft reply to Emma Wong in #shop-frontend, with the thread time and three buttons." width="1640" height="432" loading="lazy" decoding="async"></figure>

Choose **Send reply** to post the text on the card or **Decline** to drop it. To explain why, choose **Add a note to my decline**, write your correction and click **Decline with note**.

For example, “QA can test on dev now. Leave out the staging link.” Misha treats your note as feedback on this draft and doesn't post the note in Slack. With approval on, any new draft gets its own card. If you need a new reply and none appears, ask again in Slack.

Cards appear oldest first. Each shows who asked and when. If you have several projects, check the project name too.

| Button | What to check before you click |
| --- | --- |
| Send reply, Save edit | The conversation, thread and exact text. The clone can edit its own posts. |
| Send brief | A private update for you in your DM with yourself. |
| Send message | The destination and Slack ID. Only a request you type in your DM with yourself can send a message elsewhere. |
| Send file | The file name, destination and accompanying text. Misha checks the path again and reads the file when it sends it. You're not approving a frozen copy of its contents. |
| Add reaction | The emoji and which message will get it. |
| Start work | The task, folder and whether this starts a new session. Check the worktree, agent, app, model and effort if shown. |

**Start work** lets a worker run commands using your tools and sign-ins. You won't see a card for each command. A reply the clone drafts afterwards is a separate decision. [What a worker can do](/security#workers)

If Misha refuses an action before it starts, the card shows why and you can still decline. If Slack is unavailable, an approved send moves to [Waiting for Slack](/operate/troubleshooting#waiting-for-slack). Check **Recently** for the result.

### If you turn approval off or pause {#approval-off}

[Require my approval](/use/make-it-yours#approvals) starts on. Turn it off and the clone can send new replies, edits, reactions and files and start permitted work automatically. Two things still need your OK: cards already waiting and messages you ask it to send to another conversation, including files.

With approval off, Misha tries to add `:misha-looking:` (or `:eyes:`) while it reads a message, except in one-to-one DMs with colleagues.

If the clone couldn't answer because the AI app was signed out or out of usage, or every try failed, Misha tries to leave `:misha-asleep:` (or `:zzz:`) on the message, so the person who wrote it can see that in Slack. It does this for a DM, a mention, your own message to the clone and the request a worker's update or report belonged to. A message that reached the clone only because it's in a thread you're in, or only because its channel has **Answer without a mention** on, gets no mark when its own turn fails. If it started work, a failed turn on that worker's update or report can still mark it. Slack can refuse the reaction.

With approval on it skips both reactions everywhere.

While [paused](/operate/manage#pause), you can send a draft or decline a card. You can't start work or add a decline note. Pausing won't cancel an approved send.

## Working now {#working}

Each running worker has a row with the first line of its instructions, who asked, where they asked and when it started. You'll see its folder unless it's Misha's own work folder. When the run ends, look in **Recently**.

## Recently {#recently}

If you aren't sure a reply went out, check here before sending it yourself. Home shows the latest 30 results, newest first. **Load more** brings up the previous 30.

| Result | What happened |
| --- | --- |
| Sent, Reacted, Edited | Slack accepted the action. |
| Finished | A worker finished its run. Check its report before assuming the job succeeded. |
| Declined | You declined the card. |
| Stopped | The worker stopped. For a pause, check the [status at the top of Home](/operate/manage#pause) for any workers Misha couldn't confirm stopped. |
| No reply | Misha posted nothing for the message. On its own this doesn't show that an earlier failure has cleared. |
| Not answered: paused, no longer routed, Misha restarted | Resume Misha, check the project rules or wait for the restart, then ask again. |
| Not answered: signed out, out of usage | Sign in again or wait for your AI usage to reset, then ask again. |
| Failed | Read the reason on the row. |
| Outcome not known | Misha lost confirmation. The action may have succeeded. Check Slack before trying again. |

**Open in Slack** opens the message in your default browser. It's available for messages Misha handled and replies, edits and reactions it sent. Briefs, files, messages to another conversation and workers don't have this link. If Slack can't supply a link, the reason appears under the row.

## The status at the top {#status}

“I'm listening in Slack” means Misha knows of no problem that would stop it answering. If a new message doesn't show up, [reload your Slack tab](/operate/troubleshooting#alerts). Misha can see the tab even when the extension isn't picking up messages.

While Misha answers, you can see who asked, how many messages are waiting and whether it's retrying. The line underneath tells you if approval is on. A [connection or sign-in problem](/operate/troubleshooting#which-card) can hide a less urgent status.

## Notifications {#notifications}

After the first result appears in Recently, Home offers notifications once. Choose **Turn on** or **No thanks**, or decide later in **Settings › This Mac**. If notifications never appear, check **System Settings › Notifications** too, since Misha can't tell if macOS blocked them.

Click an alert to open Home. Misha skips alerts while Home is in front and for decisions or failures it found at startup. Decision and failure alerts don't name people or quote messages. A [Slack outage alert](/operate/troubleshooting#alerts) can include workspace names or a folder path. Your Mac controls what shows on the lock screen.

### Why only one alert? {#alerts}

“Your OK is needed” means the first card arrived on an empty list. More cards can follow without another alert.

If Claude Code signs out and ten messages fail, you get one alert. Misha groups failures by AI app and cause until it successfully handles another message, even if it decides to stay quiet.

## The menu bar {#menu-bar}

Closing the window leaves Misha running. Its face looks asleep when paused and puzzled when something needs attention. Click it for your account, status and waiting count. Decisions happen in the window.

Choose **Pause Misha** to stop new answers, **Resume Misha** to take new messages again, or **Quit Misha** to exit. You can't pause during setup. [What happens to work in progress](/operate/manage#pause-close-quit)

### Open at login {#login}

Turn on **Open at login** here or in **Settings › This Mac**. The switch reflects what macOS reports. If prompted, allow Misha in **System Settings › General › Login Items**.

<a id="next"></a>

To change who can ask for work, open [Projects](/use/projects#work).
