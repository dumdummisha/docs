---
title: Privacy
description: "The Dumdum Misha privacy policy: what data goes where, who receives it, which credentials Misha touches, what it keeps on your Mac and for how long, and how to delete it."
prev: false
next: false
outline: [2, 3]
---

# Privacy

**Effective date: to be set when this version is published.** Misha has no server of its own, and the app makes no network request of its own. It runs on your Mac and works through your own accounts: the clone and the workers send what they read and write to the provider of the model your AI app runs on, and Slack receives what Misha posts. Misha keeps its own records on your Mac, and it deletes none of them on a schedule.

This page covers the Misha app for macOS, the Misha Browser extension and its native host, the AI app sessions Misha starts, this documentation site and the landing page at [dumdummisha.ai](https://dumdummisha.ai). It is the privacy policy for all of them, and the [terms of use](/terms) govern using them. What Misha can reach and what protects it is on [Security](/security).

## Where data goes {#data-flows}

[![Diagram: inside your Mac, your Slack tab with the Misha Browser extension, the native host, the Misha app with its records, the clone, workers and your coding sessions; outside it Slack, your model provider and your own accounts and servers. Numbered arrows match the list below.](/diagrams/where-data-goes.svg)](/diagrams/where-data-goes.svg)

Select the diagram to open it full size.

1. Slack sends new messages to your signed-in Slack tab over its own connection. The extension reads every new message that arrives in the tab, in any conversation of the account the tab is signed in as, cuts it down to fixed fields (the message text, its author, conversation, time and thread, and only the id of each attached file) and queues it in the browser. Edits and deletions are not forwarded.
2. The extension passes each message through the native host, a small program that connects the extension to the app on the same Mac, to the Misha app. The host writes none of them to disk. The app decides from your settings whether the message earns a turn: only then does it save the message, with its text, to wait for the clone. A message for another Slack account than the one you chose, one written before Misha began listening or while it was paused, and one that earns no turn are acknowledged and dropped. Apart from the conversation and thread ids of threads you wrote in, which Misha keeps to know which threads you are in, nothing of them is kept. To route a message the app asks Slack, through your tab, what kind of conversation it is and the author's names, and remembers the answers while it runs.
3. For a message that earns a turn, the app gives the clone, a session of your AI app, the new messages with their authors' names and Slack ids, and your settings for the project: personality, routines, notes, its channels, the names of the people you allow to ask for work and of those answered only with your emoji, linked folder paths, your marker, your Slack names and the model and effort.
4. The clone's AI app sends that, the conversation around it and everything the clone reads to the provider of the model it runs on: files and their text, images, a video's sampled frames, code from your linked folders, git history and session summaries when your own word asks for them, and every tool result. The clone keeps one long session per project in each AI app, stored by that app.
5. The clone's Slack reads and its replies, reactions, edits, uploads and briefs to you go through the app's gate, the Slack server the app runs, the native host and the extension to a function that runs inside your Slack tab. The calls reach Slack from that tab, as you. Right before each call the function reads Slack's own activity-session entry in the page and sends the id of the session your Slack client has active there, if any. A file upload's bytes go to the upload address Slack's answer names, whose host the extension does not check.
6. When you, or a person you gave **Can start work**, ask for work, the app starts workers: further sessions of the same AI app, each doing one task. A worker's brief carries the clone's description of the task and Misha's working rules. Each worker loads your whole setup as a session you start yourself would: your instruction files, skills, agents, commands, hooks, plugins and MCP servers.
7. A worker sends its task, the code it reads and its tool results to the provider of the model it runs on. Your own servers, such as a GitHub or Jira one, receive what the worker sends them and are under your account and their terms.
8. Only while **Read my coding sessions** is on, and only on your own word, session catch-up reads your Claude Code and OpenCode sessions on this Mac and sends their text to a model that writes the summaries ([below](#session-catch-up)).

The Misha app makes no network request of its own. It has no update check, analytics, crash reporting or account, and nothing in the app, the extension or the three servers it starts sends anything to its publisher. The window loads its page from the app's own files, and a link you click opens in your browser. Through the gate, the servers reach the outside only as described above: the Slack server through the extension, the worker server through your AI apps, and the code server through the model run of session catch-up.

Misha makes no promise about what the model providers do with what they receive ([who receives it](#recipients)).

### Session catch-up {#session-catch-up}

Session catch-up lets the clone summarise your own Claude Code and OpenCode sessions on this Mac when you ask it to in your own conversation. It is off until you turn on **Read my coding sessions** in Settings, under **This Mac**. While the switch is off, the gate refuses the call before any session is read. The clone can use it only on your own word, never while it answers someone else, and workers are told never to use it.

With the switch on, a call lists your sessions active since the time you ask about, newest first, each with its project, title and a short summary. For a session that is new or changed since its last summary, the code server sends the user and assistant text of the session, and OpenCode's earlier compaction summaries, to a model that writes the summary. Tool calls, tool results and reasoning are passed over. The model is fixed by the app that writes it: Anthropic's Claude Haiku through your Claude Code, or OpenAI's GPT-6 Astra through your OpenCode. On Claude Code and OpenCode the clone's own app writes the summaries; on Codex or Antigravity the clone names one of the two. So your session's text goes to Anthropic or OpenAI, which may not be the provider of the AI app answering Slack. For OpenCode, the server also writes the text to `conversation.txt`, a file only your user account can read, in a new `session-conversation-` folder under macOS's temporary folder, attaches it to the run and removes the folder when the run ends. A killed process or a failed removal can leave it behind, and nothing sweeps it. The summaries and session details come back to the clone and go to the clone's model provider.

The server keeps one summary per session in `~/.misha-coding/sessions/summaries.db`, a folder only your user account can open, so it doesn't summarise a session again until it changes. Misha has no cleanup for it: turning the switch off stops new calls and doesn't delete the cache, and neither does removing Misha.

## Who receives it {#recipients}

| Recipient | What it receives | Under |
| --- | --- | --- |
| The provider of the clone's model: Anthropic for Claude Code, otherwise the provider your OpenCode, Codex or Antigravity is signed in to | The clone's turns as in step 4 above, including your personality, routines and notes, the files, images and video frames it looks at and the code it reads, and the summaries session catch-up returns | Your account with that provider and its terms |
| The provider of each worker's model | A worker's brief, the code it reads, its tool results and what your setup adds, such as instruction files | Your account with that provider and its terms |
| Anthropic or OpenAI, for session catch-up | While **Read my coding sessions** is on, the text of your Claude Code or OpenCode sessions that need a new summary: Anthropic for Claude Code's, OpenAI for OpenCode's | Your Claude Code or OpenCode sign-in, and the provider's terms |
| Slack | Every post, edit, upload and reaction the clone makes, and the Web API reads it makes. With each call, the id of the activity session your Slack page has active, if any | Your Slack account, through your web session |
| Your own accounts and servers, such as GitHub | What a worker sends them or asks of them. Misha adds none of its own | Your sign-in to each |
| The publisher of Dumdum Misha | Nothing from the app or the extension. Only an email you send, and what you enter when you book a call | See [the websites](#websites) |
| Vercel, GitHub and Calendly | Web requests to the documentation site and the landing page, your downloads of Misha, and a call booking | Their own terms; see [the websites](#websites) |

Each recipient's own retention, training and administrator-access rules apply to what it receives. These docs have not checked them, and they set none.

The extension sends what it collects only to the native host on your Mac. The Slack Web API calls the app asks for run in your tab and go only to your workspace's address on Slack's domain, with redirects refused. Its file downloads fetch only an address on `files.slack.com` and follow redirects, and each destination receives only the cookies eligible for it, which can include non-Slack cookies of its own. [Browser permissions](/reference/permissions) explains what each permission lets the extension do.

## Slack identity {#slack-identity}

Misha has no Slack app, bot user or token of its own. It posts from your account through the Slack tab you are signed in to, so in Slack its posts are yours. A clone reply starts with your chosen emoji and is set in italics; that marker is the default, stealth mode drops it outside your self-DM, and it is a label, not authentication: anyone can type the same emoji. Whether Slack's terms or your organisation allow a personal agent to post this way is for you and your organisation to decide, and these docs don't establish it.

The extension writes nothing in your Slack page. Right before each call it reads Slack's activity-session entry for your workspace and sends the id of the session Slack's web client has active there. Slack's client keeps a session active for a minute after your last input in a focused Slack tab; outside that, the call carries no session id. So the clone's calls start and extend no session of their own. How Slack weighs a call with or without that id is not established here.

Misha stores the Slack account you chose: its name, your workspace's id and your member id, in its settings.

## Credentials {#credentials}

Misha keeps no password, token or key of yours in its own records, and it reads none from your AI apps' sign-ins or your keychain.

| Credential | Where it stays | What Misha does with it |
| --- | --- | --- |
| Slack session token and cookie | Slack's saved client state in your tab and the browser's cookie store | The extension's function inside the Slack page reads the token for each call the app asks for and sends it only to your workspace's address on Slack's domain. It never returns the token to the app. |
| Your AI apps' sign-ins | The AI app: Claude Code, OpenCode, Codex or Antigravity | Used by the app when the clone or a worker runs. Misha doesn't ask for or read them. |
| Your own servers' credentials | Wherever you keep them: your setup's files, OpenCode's store, the servers' own sign-in | Used by the servers a worker loads from your setup. To start them for a worker, the worker server reads your AI app's server configuration, which can hold keys. |
| `gh` and cloud CLI sign-ins | Those CLIs' own stores | Used when a worker, or the code server's `gh`, runs them. |

Misha doesn't scan messages, files or tool results for secrets before they go to a provider or to Slack: what the clone or a worker reads or writes can contain one. The clone is told not to paste secrets, which is an instruction, not a check. The gate does refuse a message that would notify a whole channel or group. The reason a failed call shows on Home has credential values and known secret shapes withheld.

## What is stored, and for how long {#storage}

Everything Misha's app owns is in `~/.misha/app`, a folder only you can open. Misha stores records of what you used it for, and it has no cleanup for any of them: a record stays until you delete it. "Never deleted" below means that. Claude Code, OpenCode, Codex, Antigravity and the browser keep their own data elsewhere.

| Path in `~/.misha/app` | What it holds |
| --- | --- |
| `settings.db` | One SQLite file. Your settings: the Slack account, your AI choices, the marker, approval and pause, and for each project its channels, people, linked folder paths, personality, routines, ignore list, notes and the conversation each AI app keeps for it. The queue: each message that earned a turn, with its text, author, conversation, thread and time, the project, how it ended and its attempts, and each worker report and note on a declined call. The calls: each Slack write and worker start made through the gate, with its arguments exactly as they went out, its state and the answer its server gave, which for a held call is the text you are asked to approve. The ids of the threads you are in. |
| `files/` | The Slack files the clone or a worker fetched, one folder per project and conversation. |
| `clone/` | The folder the clone's runs start in. |
| `work/` | The folder a worker uses when its task has no repository. |
| `workers/` | The worker server's state: `registry.db` with every run's status, outcome and session; for each run a folder with its spec, which holds the prompt, the events it streamed with its full reply and the CLI's error output; and worktrees a run asked for. |
| `gate.sock` | The socket the clone's tools reach the gate through. It holds no data and is made anew at each start. |
| Electron's own files | Chromium's working files for the window, such as caches and preferences. |

The native host lives outside that folder, in `~/.misha/browser-bridge`: its launcher and its socket, `bridge.sock`. Its registration is a file named `misha.browser_bridge.json` in the `NativeMessagingHosts` folder of Chrome's and of Brave's profile folder under `~/Library/Application Support`, for each that exists on this Mac. Both hold no messages. Misha writes no log file.

Moving or trashing `Misha.app` doesn't remove any of this. The temporary files below, and the summary cache of [session catch-up](#session-catch-up), are outside `~/.misha/app`.

### Retention {#retention}

Nothing in Misha deletes a record because it is old, and nothing deletes one because it is done.

| Store | Kept |
| --- | --- |
| Queue, calls and thread ids in `settings.db` | Never deleted. Deleting a project, a note or a person changes your settings and leaves the queue and call records already made |
| Fetched Slack files in `files/` | Never deleted |
| Worker records, prompts, replies and worktrees in `workers/` | Never deleted. A run folder is removed only when the run is refused before it starts |
| Slack image and video work files | A private folder in macOS's temporary folder, removed when the read ends. A killed read can leave it behind |
| Session catch-up conversation file | Removed when its run ends. A killed process can leave it behind |
| Session summary cache | Never deleted by Misha |
| The extension's queue in the browser | A message is removed when the app acknowledges it. At most 2,000 wait; the queue has no age limit (see [In the browser](#browser-storage)) |

Start fresh and deleting a project are not erasure. **Start fresh** on a project makes the clone's next message start a new conversation in the selected AI app; the earlier conversation stays in that app, as do your notes and everything above.

### In the browser {#browser-storage}

The extension keeps new Slack messages in an IndexedDB queue in the browser, until the app acknowledges them; the queue holds at most 2,000 events, and a stored event has no age limit. When it is full, a new event isn't stored and is counted as lost. While writes to the queue fail, the extension holds up to another 2,000 in memory and forwards them from there; a restart then loses those the app hasn't acknowledged, with no record. It writes nothing else of yours to disk: its reload record is one database holding the last folder version for which it reloaded itself. A file download passes through the service worker part by part and an upload's chunks stay in its memory until the app prepares the upload or the worker stops. It writes nothing in Slack's page. A stored event holds the account it came to and the message cut down to the fields in step 1.

The native host only relays: it passes messages between the extension and processes of the same user on the same Mac and writes none to disk.

### Outside Misha's folders {#other-records}

Your AI apps keep the clone's and the workers' sessions as they keep your own, with everything those read: Slack files included, even after you delete the copy Misha keeps. Slack, the model providers and your own servers keep their own records under their own rules. Session catch-up leaves its summary cache in `~/.misha-coding`. Files that Slack image and video reads and catch-up make in macOS's temporary folder are described above.

## Deleting your data {#deletion}

There is no Misha account to close: what Misha keeps is on your Mac, and the rest sits in the accounts it works through.

- **Misha's records:** quit Misha and delete `~/.misha/app`. That erases the settings and queue, the fetched files and the workers' records and worktrees, including unpushed work in them. [Remove Misha](/operate/manage#remove) lists the steps in order.
- **The browser side:** remove the extension, which also deletes its queue, then `~/.misha/browser-bridge` and the registration files. The native host serves every program that uses the extension, so check that nothing else needs it first ([Remove the browser extension and the native host](/operate/manage#remove-extension)).
- **Session summaries:** delete `~/.misha-coding/sessions` if you used catch-up, and any `session-conversation-` folder an interrupted run left in the temporary folder.

Deleting on your Mac erases nothing elsewhere. Your AI apps' transcripts, what Misha posted or uploaded to Slack, and what providers and servers keep stay under their own rules, and these docs make no promise about what they erase.

## What Misha may do {#authority}

Misha acts through your accounts and only as far as they allow. The clone writes only into the conversation it is asked in, and it can start workers only for you or a person you allow, and the app holds each Slack write and worker start for your OK while **Require my approval** is on, which it is for a new account. Workers run with your sign-ins and a shell, and there is no operating-system sandbox. [How Misha works](/understand/how-it-works#clone-turns) sets out what each part may do, and [Security](/security) what limits it.

## The websites {#websites}

This documentation site and [dumdummisha.ai](https://dumdummisha.ai) are static pages with no sign-in, forms or cookies of their own and no analytics scripts. The documentation site runs only its own JavaScript, for navigation. Both are hosted by Vercel, which receives each request (your IP address, the address you asked for and your browser's headers) as any web host does. What Vercel logs for them, and for how long, has not been checked.

Misha and its extension are downloaded from GitHub, which receives your download request under its own terms.

Questions and support emails sent to [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai) reach the publisher's mailbox with your address and are used to answer you. The landing page's button to book a call opens the publisher's booking page on Calendly in a new tab: what you enter there goes to Calendly under its own terms and reaches the publisher, to hold the call. This policy sets no deletion period for either.

## Commitments {#commitments}

The publisher does not sell your data, does not use it for advertising and does not use or transfer it for anything but providing Misha and answering you. Since the app and the extension send the publisher nothing, in practice this covers emails to the publisher and call bookings. Model providers and your own servers process your content under your own accounts and their terms, not the publisher's.

## Changes to this policy {#changes}

A change updates the effective date at the top. Every earlier version is in the public history of [this site's repository](https://github.com/dumdummisha/docs).

## Contact {#contact}

Email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai) with a question about privacy or anything else, or book a call on [dumdummisha.ai](https://dumdummisha.ai). No support response time is promised.
