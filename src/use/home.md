---
title: Home
description: "What Misha is doing, what waits for your OK, and what it did: the status, approving or declining held calls, working now, recently, alerts, notifications and the menu bar."
prev:
  text: Get started
  link: /start/get-started
next:
  text: Projects
  link: /use/projects
---

# Home

Home shows three things in order: is Misha working, what needs your OK, and what did it do. The header shows your Slack account and has **Settings** and **Pause** (**Resume** while paused).

<figure class="shot"><img class="shot__image" src="/captures/v2-home.png" alt="Home while Misha answers Emma Lee in #shop-backend: the status with two more messages waiting, two held cards under Waiting for your OK (a worker start and a reply), two workers under Working now, and Recently rows with outcomes such as Reacted, No reply, Sent, Finished, Declined, Failed and Outcome not known." width="2200" height="3296" loading="lazy" decoding="async"><figcaption class="shot__caption">Home with made-up data: a turn under way, two cards waiting, two workers running and a mix of outcomes under Recently.</figcaption></figure>

## The status {#status}

The top of Home is one sentence with a line under it saying what that means for you. When several things are true, Home shows the most pressing, in this order:

| You read | It means | What to do |
| --- | --- | --- |
| "I'm paused." | You paused Misha. The line says whether it is still stopping workers and that a message already sent to Slack may still arrive. | **Resume**, or leave it ([Pause](/operate/manage#pause)). |
| "*Name* didn't start, so I can't answer." or "*Name* stopped, so I can't answer." | One of Misha's own servers is down. The line gives its reason. | Quit Misha and open it again. |
| "I'm connecting to Slack." | The extension is reaching your Slack tab. | Nothing. |
| "I can't reach my extension." | The browser with the extension isn't answering, or the connection failed. The line says which. | Open that browser, then **Check again**. |
| "My extension is too old for this app." | The extension is older than the app needs, so the two can't work together. The line says to download the new version, unzip it and reload it, and **Get the extension** opens the extension's source on GitHub. | If you added the extension from its [Chrome Web Store listing](https://chromewebstore.google.com/detail/nhedacaoeaehebjdjbppfhfcofmmijbn), your browser updates it by itself; to check for an update now, open `chrome://extensions` or `brave://extensions`, turn on **Developer mode** and click **Update**; if the old version stays active, restart the browser. If you loaded a copy by hand, rebuild it from source as the extension's GitHub page describes under Install from source, then reload it in `chrome://extensions` or `brave://extensions`. |
| "I can't hear Slack." | The extension sees no Slack tab. | **Open Slack** in the browser with the extension. |
| "I'm hearing the wrong Slack account." | The Slack tab is signed in as someone other than the account you chose. | Switch the tab to that account. |
| "Choose a model for *app* before I can answer." | The app lists no default model and you haven't chosen one. | **Choose a model**. |
| "I'm answering Leo Novak in #shop-backend." | A turn is under way. The line says how many more messages wait, and "Trying again, try 2 of 3" shows after a failed attempt. | Nothing. |
| "Claude Code was signed out.", "Claude Code ran out of usage." or "I couldn't answer Leo Novak in #shop-backend." | The last message could not be answered. The line says when, and that Misha won't try that message again. | Sign in again, wait for the reset time if the app gave one, or read the reason. The status clears when a later turn succeeds, even one that posts nothing. |
| "I'm listening in Slack." | No problem on this list applies. It doesn't by itself show that Slack's messages are being captured; an [outage alert](/operate/troubleshooting#alerts) says when they aren't. | |

For other turn failures, Misha makes up to three attempts in total. It doesn't retry a message it missed because the AI app was signed out or out of usage. [Troubleshooting](/operate/troubleshooting) explains each cause in more detail.

The line under "I'm listening in Slack." and "I'm answering…" also tells you where approval stands. With **Require my approval** on it says "I ask before I post, react, send a file or start work." With it off it says "Approval is off: I post, react, send files and start allowed work without asking."

Before anything has happened, the line under "I'm listening in Slack." starts with "Nothing needs you."

## Waiting for your OK {#approvals}

Under **Waiting for your OK**, with the count beside it, each action waiting for approval is a card, oldest first. With **Require my approval** on, which is how Misha starts, these calls wait here:

- a reply or an edit of Misha's own message in Slack
- a file sent to Slack
- a reaction the clone chooses to add
- a brief the clone sends to you in your self-DM
- a worker the clone wants to start

A message to another conversation or person, with or without a file, which the clone sends only when you ask for it in your self-DM, waits here too, whether approval is on or off.

While approval is on, Misha adds no automatic `:misha-looking:` reaction to the messages it picks up. With approval off it adds that reaction (`:eyes:` where the workspace lacks it) without asking.

A card shows what would happen, exactly: the title (for example "Reply in #shop-backend, in the thread started 14:05"), who asked and when the call was held, and the evidence below it. A reply, brief, message or edit shows its text in italics under the marker, or as written when it would go out unmarked. A message to another conversation, titled for example "Message in #shop-frontend", also says where you asked for it and the Slack ID it goes to; with a file, it is titled "Send a file in #shop-frontend" and its button is **Send file**. A file shows its file name and the message sent with it, a reaction shows the emoji and which message it is on, and a worker shows the first line of its brief as its name, the rest of the brief and where it would run: the folder, then the worktree, agent, AI app, model and effort when they are specified, and whether it starts a new session. Once you have more than one project, each card names its project.

<figure class="shot"><img class="shot__image" src="/captures/v2-held-card.png" alt="A held reply card titled Reply in #shop-frontend, in the thread started 13:40, with the Shop project label, who asked and when it was held, the reply text in italics under Misha's marker, and the buttons Send reply, Decline and Add a note to my decline." width="1644" height="432" loading="lazy" decoding="async"><figcaption class="shot__caption">A held reply: the text is exactly what would be posted, under the marker.</figcaption></figure>

The first button does the call, and its label says which: **Send reply**, **Send brief**, **Send message**, **Save edit**, **Send file**, **Add reaction** or **Start work**. Approving does it exactly as the card shows. If Misha can't send it as stored, for example because a file's folder changed since, it refuses before sending, the reason appears under the card and you can still decline. A call that fails after you approved it moves to Recently as Failed, with the reason.

**Decline** drops the call, and the clone isn't asked to try again. **Add a note to my decline** opens a field; **Decline with note** drops the call and gives the clone your note as a message from you in the same place, so it can try again with it. With approval on, its new attempt is a new card. The note asks for another try; it doesn't edit the draft.

Approving a worker's start approves that start. It does not approve each command the worker then runs, and those commands don't come back to Home. The worker reports back to the clone. If the clone proposes a Slack reply while approval is on, that reply needs its own OK ([Put Misha to work](/use/workflows)).

### Turning approval off, and pausing {#approval-off}

Turning **Require my approval** off in **Settings › Approval and voice** changes new calls only, and a message to another conversation still waits for your OK. Cards already on Home stay and still need your answer; while Misha is listening or answering, the status line says so.

While Misha is paused, **Start work** is disabled and **Add a note to my decline** is disabled. **Send reply** and the other sends, and plain **Decline**, still work. Resume to start a worker or to decline with a note.

## Working now {#working}

Each worker the clone started and that hasn't ended is a row: the first line of its brief, who it is for, its folder (left out for Misha's own work folder), the place it was asked in and when it started. A worker stays here until it finishes, fails or is stopped, and then it moves to Recently.

## Recently {#recently}

Recently lists the latest 30 things that ended, newest first, each with its time, what it was and how it ended. It lists what Misha did outward (a reply, a brief, a file, an edit, a reaction, a worker, and a message to another conversation, shown as "Message in" that place with its Slack ID in brackets, file or not) and the messages it handled without doing any. **Load more** under the list adds the 30 before the last one shown, and goes away when none are left. A row for a reply, an edit or a reaction that went out, or for a message Misha handled, has **Open in Slack**: Misha asks Slack for that message's link and opens it in your default browser, and says under the row if it couldn't. Briefs, files, messages to another conversation and workers have none.

| Outcome | Meaning |
| --- | --- |
| Sent, Reacted, Edited | The call went out. |
| Finished | The worker completed. |
| Declined | You declined the card. |
| Stopped | The worker was stopped. A pause tries to stop workers, and Home says when it couldn't confirm one stopped. |
| No reply | The clone read the message and chose to say nothing. |
| Not answered: paused, no longer routed, Misha restarted | The message wasn't answered for that reason. |
| Not answered: signed out, out of usage | Your AI app was signed out or out of usage. |
| Failed: *reason* | The call or the turn failed, with the reason it gave. |
| Outcome not known | Misha didn't record a result, so the call may have gone out. Check Slack before sending again. |

## One alert per cause {#alerts}

A message Misha couldn't answer because your AI app was signed out, was out of usage, or failed all three tries appears in Recently and can appear in the status. The alert is not per message. Misha alerts once for each cause, which is the kind of failure together with the AI app, so ten messages that arrive while Claude Code is signed out raise one alert. It alerts for that cause again only after a later turn has succeeded, even one that posted nothing.

## Notifications {#notifications}

Notifications are off until you turn them on. After your first row appears under Recently, Home offers them once: "Want a notification when a decision needs your OK, or when I couldn't answer? It never names a person or quotes a message." **Turn on** enables them; **No thanks** closes the offer for good. **Settings › This Mac** has the same switch.

With them on, macOS shows an alert titled Misha in three cases, which [Troubleshooting](/operate/troubleshooting#alerts) lists in full:

- "Your OK is needed." when the held calls go from none to some, not for each further one.
- "I couldn't answer: Claude Code was signed out.", "I couldn't answer: Claude Code ran out of usage. It resets at 14:05." or "I couldn't answer: all 3 tries failed." once per cause.
- "I haven't heard Slack for 1 minute." followed by what to do, and "I hear Slack again after 7 minutes without it." when Slack comes back.

The first two kinds of alert name no person and quote no message; an outage alert ends with Home's line for its cause, which can name your Slack workspaces. Whether macOS shows that text on a locked screen is macOS's setting. No alert appears while Home is the window in front of you, because the status already says it. Misha alerts nothing for what it found waiting when it started. Clicking an alert brings the window forward on Home.

Misha doesn't check macOS's permission for its notifications. If macOS blocks them, no alert appears and Misha doesn't say so; allow Misha in System Settings › Notifications.

## The menu bar {#menu-bar}

Misha puts its face in the macOS menu bar. The face looks awake when Misha is listening, asleep when it is paused, and questioning when something needs you (a problem from the status table above, such as a server down or Slack out of hearing). A dot on the icon means at least one call waits for your OK.

Closing the window hides it, and Misha keeps running in the menu bar. Click the icon for a menu:

- Your Slack account's name, then a line that usually repeats Home's status without its full stop, and "· 2 waiting" when calls wait, for example "I'm listening in Slack · 2 waiting".
- **Open Misha**, which brings the window forward, on Home once setup is done and core is connected.
- **Pause Misha**, or **Resume Misha** while paused.
- **Open at login**, a checkbox.
- **Quit Misha**, which stops Misha. It answers only while it runs, and closing the window doesn't stop it.

You can't approve from the menu; approvals are cards on Home. Until setup is finished the menu says "Not answering yet" and offers no pause, and while it is connecting to core it says "Starting core…".

## Open at login {#login}

**Open at login**, in **Settings › This Mac** and in the menu, asks macOS to open Misha when you log in. Misha reads back what macOS then says, so the switch shows what macOS did. If macOS needs your OK first, the switch says to allow Misha in System Settings › General › Login Items.

## Next {#next}

[Projects](/use/projects) explains how a message finds its project, and [Make it yours](/use/make-it-yours) covers the settings behind what you see here.
