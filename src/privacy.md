---
title: Privacy
description: "The Dumdum Misha privacy policy: what data goes where, who receives it, which credentials Misha touches, what it keeps on your Mac and for how long, and how to delete it."
prev: false
next: false
outline: [2, 3]
---

# Privacy

<a id="privacy-policy"></a>

**Effective date: to be set when this version is published.** Misha has no Misha-hosted backend, account, update check or built-in analytics. It runs on your Mac and works through your own accounts and AI apps: what the clone and the workers read and write goes to the provider of the model your AI app runs, and Slack receives what Misha posts. Misha keeps records on your Mac, and most of them have no scheduled purge ([what is stored](#storage)). This page describes what Misha does with data. What the model providers do with what they receive is under their own policies and your accounts, which these docs have not checked.

This page covers the Misha app for macOS, the Misha Browser extension and its native host, the AI app sessions Misha starts, this documentation site and the landing page at [dumdummisha.ai](https://dumdummisha.ai). It is the privacy policy for all of them, and the [terms of use](/terms) govern using them. What Misha can reach and what protects it is on [Security](/security).

## Where data goes {#data-flows}

[![Diagram: inside your Mac, your Slack tab with the Misha Browser extension, the native host, the Misha app with its records, the clone, workers and your coding sessions; outside it Slack, the model providers of the clone, the workers and the summary model, your own accounts and servers, and other destinations a worker or AI app reaches. Numbered arrows match the list below.](/diagrams/where-data-goes.svg)](/diagrams/where-data-goes.svg)

Select the diagram to open it full size.

1. Slack sends new messages to your signed-in Slack tab over its own connection. For an account it recognises, the extension reads the new messages that arrive in the tab (messages with no subtype, thread broadcasts and file shares; never edits or deletions), in any conversation of that account. It cuts each to fixed fields: the text, its author, conversation, time and thread, the parent message's author, the client message id, bot and app ids, and only the id of each attached file. It queues the result in the browser until the app acknowledges it. The extension also reads the addresses of Slack's own XHR requests from the page's resource timing. It keeps only the workspace API's origin, selected session fields of the Slack client's latest Web API call and the start time in the page's memory, for as long as the page is open.
2. The extension passes each message through the native host, a small program that connects the extension to the app on the same Mac, to the Misha app. The host writes none of them to disk. The app decides from your settings whether the message earns a turn: only then does it save the message, with its text, to wait for the clone. A message for another Slack account than the one you chose, one written before Misha began listening or while it was paused, and one that earns no turn are acknowledged and dropped, and no message body of those is saved in the app. Misha keeps the conversation and thread ids of threads you wrote in, to know which threads you are in. To route a message the app asks Slack, through your tab, what kind of conversation it is and the author's names, and keeps the answers in memory while it runs.
3. For a message that earns a turn, the app gives the clone, a session of your AI app, the new messages with their authors' names and Slack ids, and your settings for the project: personality, routines, notes, its channels, the names of the people you allow to ask for work and of those who get an answer only when their message contains your emoji, linked folder paths, your marker, your Slack names and the model and effort.
4. The clone's AI app sends that, the conversation around it and everything the clone reads to the provider of the model it runs on: files and their text, images, a video's sampled frames, code, and every tool result. The clone keeps one long session per project in each AI app, shared by that project's conversations, so something read in one conversation can inform a reply in another conversation of the same project. Misha keeps them apart by instruction, not by separate sessions. Every turn can read code as git shows it, uncommitted work included, in any folder: linked folders tell the clone where to look, and Misha doesn't check which folder a read names. In your self-DM a turn is given every project's linked folders. A turn made of your own messages can also read other Slack conversations by id, git history and, with the switch on, your coding sessions. Your AI app may keep tools of its own outside Misha's gate; Antigravity's web fetch and search stay on, so a request they make goes to a site that is neither your provider nor a service you connected.
5. The clone's Slack reads and its replies, reactions, edits, uploads and briefs go through the app's gate, the Slack server the app runs, the native host and the extension to a function that runs inside your Slack tab, and reach Slack from there, as you. A brief is a text message to your self-DM, which the clone can send from any conversation. The app itself also adds and removes the looking reaction on each message the clone handles, and asks Slack for a permalink when you click Open in Slack, without a gate approval. A Web API call carries Slack's workspace token, read in the page, and the id of the session your Slack client has active there only if one is active at that moment. A file upload's bytes go to the upload address Slack's answer names, which need not be a Slack host, and redirects are refused. A file download is fetched by the extension's service worker from `files.slack.com` with the browser's cookies but without the token or the session id. It follows redirects, and each destination receives only the cookies the browser holds eligible for it, which for an outside host can be its own non-Slack cookies, even when the response is then refused; only a final response from `https://files.slack.com` is used.
6. A request from you, or from a person you gave **Can start work**, can start workers, subject to the worker model you chose and to your OK while **Require my approval** is on. Workers are further sessions of the same AI app, each doing one task. A worker's brief carries the clone's description of the task and Misha's working rules. Each worker loads your whole setup as a session you start yourself would: your instruction files, skills, agents, commands, hooks, plugins and MCP servers. Only when a run asks for a new worktree, and only in a repository with one remote, the worker server asks that remote for its default branch and fetches the commit before the worker starts.
7. A worker sends its task, the code it reads and its tool results to the provider of the model it runs on. Your own servers, such as a GitHub or Jira one, receive what the worker sends them and are under your account and their terms. Through its shell a worker can also reach whatever sites and services your setup lets it, such as a git remote, a package registry or a cloud CLI. Those are neither a provider nor an account you connected to Misha, and Misha doesn't see or limit them.
8. Only when **Read my coding sessions** is on, the gate admits a session catch-up call, which reads your Claude Code and OpenCode sessions on this Mac and sends the text of a session that needs a new summary to the model that writes it. Turning the switch off blocks new calls; a call already admitted can still send session text ([below](#session-catch-up)).

Misha has no hosted backend, account, update check or built-in analytics, and nothing in the app, the extension or the three servers it starts sends anything to its publisher. The window loads its page from the app's own files, and a link you click opens in your browser. The programs Misha starts, your AI apps and what a worker runs in its shell, make their own network requests, which this page describes only as far as Misha's code causes them.

### Session catch-up {#session-catch-up}

Session catch-up lets the clone summarise your own Claude Code and OpenCode sessions on this Mac. It is off until you turn on **Read my coding sessions** in Settings, under **This Mac**. The gate allows the call only on a turn made of your own messages, and only while the switch is on; it doesn't check whether you asked for catch-up in so many words. Turning the switch off refuses new catch-up calls through the gate. It doesn't stop a transfer already underway, or the server used outside the gate. Workers are told never to use it, which is an instruction.

A call lists your sessions active since the time asked about, newest first, each with its project, title and a short summary. A session can be read from either source, Claude Code or OpenCode, and the summary can be written by either: by Anthropic's Claude Haiku through your Claude Code, or by OpenAI's GPT-6 Astra through your OpenCode. The model that writes it is the one of the app answering Slack when that is Claude Code or OpenCode, and one the clone names when it is Codex or Antigravity. So the text of a Claude Code session can go to OpenAI, and the text of an OpenCode session to Anthropic.

For a session that is new or changed since its last summary, the code server sends the user and assistant text, and OpenCode's earlier compaction summaries; tool calls, tool results and reasoning are passed over. It filters known secret shapes out of the text and trims long input before building the prompt, and it filters the summary before caching it. No such filter guarantees text free of secrets, and Misha runs no general secret scan. A session whose summary is cached and unchanged needs no new model call. The summaries and session details come back to the clone and go to the clone's model provider.

A helper run keeps no copy of your text by design, with limits: Claude's run is started with session persistence off, and for OpenCode the server removes the helper session when the run ends and logs a failure when it can't, which can leave a copy. For OpenCode the server also writes the text to `conversation.txt`, a file only your user account can read, in a new `session-conversation-` folder under macOS's temporary folder, and removes the folder when the run ends; a killed process or failed removal can leave it. Neither step deletes your source session.

The server keeps one summary row per session in `~/.misha-coding/sessions/summaries.db`, a SQLite file in a folder only your user account can open, replaced when the session's input changes. The cache is separate from Misha's data folder and from the switch: turning the switch off doesn't delete it, and removing Misha doesn't either.

## Who receives it {#recipients}

| Recipient | What it receives | Under |
| --- | --- | --- |
| The provider of the clone's model: Anthropic for Claude Code, otherwise the provider your OpenCode, Codex or Antigravity is signed in to | The clone's turns as in step 4, including your personality, routines and notes, the files, images and video frames it looks at, the code it reads, and the summaries catch-up returns | Your account with that provider and its terms |
| The provider of each worker's model | A worker's brief, the code it reads, its tool results and what your setup adds, such as instruction files | Your account with that provider and its terms |
| The provider of the summary model, Anthropic or OpenAI | The text of a session that needs a new summary, from either source, by the app that writes it, for a catch-up call admitted while **Read my coding sessions** is on; turning the switch off blocks new calls, and an admitted call can still send | Your Claude Code or OpenCode sign-in and the provider's terms |
| Slack | Every post, edit, upload and reaction the clone makes, the looking reaction, and the reads and lookups the app makes. A Web API call carries the workspace token and, only when one is active, the activity-session id; a file download from `files.slack.com` carries neither, and a redirect can receive the cookies eligible for its destination. An upload's bytes go to the address Slack's answer names | Your Slack account, through your web session |
| Your own accounts and servers, such as GitHub | What a worker sends them or asks of them. Misha adds none of its own | Your sign-in to each |
| Other destinations a worker or AI app reaches | The remote of a repository, to fetch a new worktree's base commit, only when a run asks for one; whatever a worker's shell contacts; Antigravity's web fetch and search for the clone | Those sites' and services' own terms; Misha neither sees nor limits them |
| The publisher of Dumdum Misha | Nothing from the app or the extension. Only an email you send, and what you enter when you book a call | See [the websites](#websites) |
| Vercel, GitHub and Calendly | Web requests to the documentation site and the landing page, a download you make from GitHub, and a call booking | Their own terms; see [the websites](#websites) |

Each recipient's own retention, training and administrator-access rules apply to what it receives. These docs have not checked them, and they set none. [Browser permissions](/reference/permissions) explains what each extension permission lets it do.

## Slack identity {#slack-identity}

Misha has no Slack app, bot user or token of its own. It posts from your account through the Slack tab you are signed in to, so in Slack its posts are yours. A clone reply starts with your chosen emoji and is set in italics; that marker is the default, stealth mode drops it outside your self-DM, and it is a label, not authentication: anyone can type the same emoji. Whether Slack's terms or your organisation allow a personal agent to post this way is for you and your organisation to decide, and these docs don't establish it.

The extension writes nothing to your Slack page's storage. Right before each Web API call it reads Slack's activity-session entry for your workspace and sends the id of the session Slack's web client has active there. Slack's client keeps a session active for a minute after your last input in a focused Slack tab; outside that, the call carries no session id. So the clone's calls start and extend no session of their own. How Slack weighs a call with or without that id is not established here.

Misha stores the Slack account you chose: your workspace's name and id, and your member id, in its settings.

## Credentials {#credentials}

<a id="outgoing-check"></a>

Misha doesn't ask you to enter your Slack or AI app passwords, and it has no credential store of its own. It can still hold copies of credentials that sit in places it reads, as below.

| Credential | Where it stays | What Misha does with it |
| --- | --- | --- |
| Slack session token and cookie | Slack's saved client state in your tab and the browser's cookie store | The extension's function inside the Slack page reads the token for each Web API call the app asks for and sends it only to your workspace's address on Slack's domain. It never returns the token to the app. |
| Your AI apps' sign-ins | The AI app: Claude Code, OpenCode, Codex or Antigravity | Used by the app when the clone or a worker runs. Misha doesn't ask for or read them. |
| Your own MCP servers' definitions and credentials | Wherever you keep them: your AI app's configuration, your setup's files, the servers' own sign-in | To give a worker your servers, the worker server reads their definitions from your AI app's configuration, including any keys or environment values written there, and puts them into the worker's launch arguments or inline configuration. The launch is passed to the run host over a pipe and never written to the run folder. See below. |
| Your worker tools' sign-ins, such as `gh` and cloud CLIs | Those tools' own stores | Used when a worker runs them. |

The worker server hands the AI app's launch, which can carry your MCP servers' credentials, to the run host over a pipe. It never writes it to `workers/runs/<id>/spec.json` or another file in the run folder. Runs made by an earlier version stored the launch there; at each server start the server attempts to remove it from those runs once they have ended, and a run still running keeps it until a later start. A `spec.json` the server can't read or rewrite keeps it, and is named on the server's error output. Copies can remain elsewhere. `spec.json` still holds `machine.json`'s own server definitions with their environments, and a run's structured result is stored as the AI app returned it. What the AI app itself writes is redacted on a best-effort basis only, so if an AI app echoes its configuration, other worker files can hold a copy: `agent.stderr`, `events.jsonl` and the registry's error text, and for Antigravity `agy.log`, which is outside that redaction. The server also removes six named provider API-key variables from the environment of a worker's AI app; it doesn't remove other secrets from configurations or stored content.

Misha doesn't scan messages, files or tool results for secrets before they go to a provider or to Slack, so what the clone or a worker reads or writes can contain one. The clone is told not to paste secrets, which is an instruction, not a check. The gate refuses a message that would notify a whole channel or group. A failure reason shown on Home has credential values and known secret shapes withheld.

## What is stored, and for how long {#storage}

The packaged app's records listed below are in `~/.misha/app`. Misha sets the folder to mode 700, so only your account can open it by its permission bits; it doesn't check macOS access-control entries on it. Your AI apps, Slack, the browser and your servers keep their own data elsewhere.

| Path in `~/.misha/app` | What it holds |
| --- | --- |
| `settings.db` | One SQLite file. **Settings**, replaced on each change: the Slack account (workspace name and id, your member id), your AI app, model and effort choices, the marker, the approval, stealth and pause switches, the This Mac switches, and for each project its channels, people, linked folder paths, personality, routines, ignore list, notes and the id of the conversation each AI app keeps for it (an id, not a transcript). **The queue**: each message that earned a turn, with its text, author, conversation, thread and time, the project, how it ended and its attempts, and each worker report and note on a declined call. **The calls**: each Slack write and worker start made through the gate, with its arguments exactly as they went out, its state and the answer its server gave; a held call has its stored arguments and no answer yet. **Thread ids**: the threads you are in. |
| `files/` | The Slack files the clone or a worker fetched, one folder per project and conversation: the original bytes, reading copies made for a model, and files workers write there for the clone to post. A file read returns where the file is, not its text; only the text or frames a tool then returns reach a model. |
| `clone/`, `work/` | The folder the clone's runs start in, and the folder a worker uses when its task has no repository. |
| `workers/` | The worker server's state, for every run of a worker and of the clone: `registry.db` with each run's status, outcome and session; and per run a folder with `spec.json` (the run specification and its prompt, which for a clone turn is the turn's messages and your settings, without the AI app's launch; see [Credentials](#credentials) for what can still remain; an AI app that echoes its configuration can leave a copy in other files of the run, such as `agy.log` for Antigravity or the registry's error text), `events.jsonl` (progress and the full reply), and `agent.stderr` and `host.stderr` (the AI app's and the run host's error output), plus any worktrees a run asked for. |
| `gate.sock` | The socket the clone's tools reach the gate through. It holds no data and is made anew at each start. |
| Electron's own files | Chromium's working files for the window, such as caches and preferences. |

The native host lives outside that folder, in `~/.misha/browser-bridge`: its launcher and its socket, `bridge.sock`, which hold no messages. Its registration is a file named `misha.browser_bridge.json` in the `NativeMessagingHosts` folder of Chrome's and of Brave's profile folder under `~/Library/Application Support`, for each that exists on this Mac. The host doesn't log the messages it relays.

Moving or trashing `Misha.app` doesn't remove any of this. The temporary files and the summary cache of [session catch-up](#session-catch-up), and the Slack media working files below, are outside `~/.misha/app`.

### Retention {#retention}

These durable records have no scheduled purge and no purge when a message or worker is done: the queue, the calls and the thread ids in `settings.db`, everything in `files/`, and everything in `workers/`, which includes the clone's runs, their prompts and replies and the worktrees. The summary cache in `~/.misha-coding` has none either, except that a row is replaced when its session's input changes. Records stay until you delete them. Others are replaced or cleaned up:

| Store | What happens to it |
| --- | --- |
| The settings document in `settings.db` | Replaced on each change. Deleting a project, a note or a person changes the settings and leaves the queue and call records already made |
| A worker run's folder | Removed only when the run is refused before it starts |
| Slack image and video working files | A private `slack-media-` folder in macOS's temporary folder, removed when the read ends. A killed read can leave it behind |
| Catch-up helper copies | The `session-conversation-` folder and the helper session described [above](#session-catch-up), cleaned when the run ends. A failed cleanup can leave a copy |
| The extension's pending queue in the browser | An event is removed when the app acknowledges it. At most 2,000 are stored and there is no age limit; see [In the browser](#browser-storage) |

**Start fresh** on a project makes the clone's next message start a new conversation in the selected AI app. The project's notes and settings stay in Misha, and the earlier conversation stays in that AI app.

### In the browser {#browser-storage}

<a id="store"></a>

The extension keeps new Slack messages in an IndexedDB queue in the browser until the app acknowledges them. The queue holds at most 2,000 events and a stored event has no age limit. When it is full, a new event isn't stored and is counted as lost. While writes to the queue fail, the extension holds up to another 2,000 in the service worker's memory and forwards them from there; a restart then loses those the app hasn't acknowledged, with no record. A stored event holds the account it came to and the message cut down to the fields in step 1. The extension writes nothing else of yours to disk: its reload record is one database holding the last folder version for which it reloaded itself.

In memory, the page holds up to 50 projected messages that no relay has taken yet, such as those that arrive while the extension reloads, and drops the oldest past that. It also holds the workspace API's origin, the selected session fields of the client's latest Web API call and their start time for as long as the page is open, across extension and service worker restarts; the session fields go back to Slack with the calls the app asks for. The service worker holds a file download part by part while it runs, and an upload's chunks until the app prepares the upload or the worker stops. The extension writes nothing to Slack's page storage.

The native host only relays: it passes messages between the extension and processes of the same user on the same Mac and writes none to disk.

### Outside Misha's folders {#other-records}

Your AI apps keep the sessions the clone and the workers ran, as they keep your own, and those sessions can hold copies of what they read, files included, after you delete the copy Misha keeps. Claude Code may keep a large tool output of a turn in its own project folder. Slack, the model providers and your servers keep their own records under their own rules. Session catch-up leaves its summary cache in `~/.misha-coding`.

## Deleting your data {#deletion}

There is no Misha account to close: what Misha keeps is on your Mac, and the rest sits in the accounts and apps it works through.

**Before you delete anything,** stop Misha the way [Remove the app](/operate/manage#remove) describes: pausing and quitting try to stop the workers and don't prove they stopped. A worker's uncommitted work lives in `work/` and in `workers/` worktrees inside the folder you would delete, so copy out what you want first.

- **Misha's records:** delete `~/.misha/app`; moving it to the Trash doesn't erase it until the Trash is emptied. That removes the settings, queue and calls, fetched files, and the packaged app's worker registry, run files and worktree directories.
- **A terminal workers store:** if you also run the worker server yourself, it keeps its own records in `~/.misha/workers` by default. Deleting Misha's folder doesn't touch them.
- **The browser side:** remove the extension, which also deletes its queue, then `~/.misha/browser-bridge` and the registration files. The native host serves every program that uses the extension, so check that nothing else needs it first ([Remove the browser extension and the native host](/operate/manage#remove-extension)).
- **Temporary and shared files:** any `slack-media-` or `session-conversation-` folder in macOS's temporary folder that an interrupted read left, and the summary cache `~/.misha-coding/sessions`, which also holds summaries made for any other program that uses the same server.

Deleting Misha's folder undoes nothing a worker did outside it: files on this Mac in other folders, objects and branches in your own repositories, pushes, pull requests and ticket edits stay. Your AI apps' transcripts, what Misha posted or uploaded to Slack, and what providers and servers keep stay under their own rules, and these docs make no promise about what they erase.

## What Misha may do {#authority}

<a id="assessment"></a><a id="residual-risks"></a><a id="updates-and-audit"></a>

Misha acts through your accounts and only as far as they allow. The clone writes into the conversation it is asked in, plus a text brief to your self-DM from any conversation. A permitted request can start a worker, subject to the worker model you chose and, while **Require my approval** is on, which it is for a new account, your OK. That switch holds the clone's Slack writes and worker starts. It doesn't hold reads, the looking reaction, what a worker does after you approve its start, or a worker's use of its own Slack server. An approved upload names a file by path and the file is read when it is sent, so approval doesn't freeze its bytes.

Misha imposes no common filesystem sandbox. The implementer, reviewer, researcher and orchestrator profiles have a shell and file edits, the researcher also web fetch and search; the lite profile has neither; a Codex worker without edit runs in a read-only sandbox. [How Misha works](/understand/how-it-works#clone-turns) sets out what each part may do, and [Security](/security) what limits it.

## The websites {#websites}

This documentation site and [dumdummisha.ai](https://dumdummisha.ai) are static pages with no sign-in, forms or cookies of their own and no analytics scripts. The documentation site runs only its own JavaScript, served from the site itself, for navigation. Both are hosted by Vercel, which receives each request (your IP address, the address you asked for and your browser's headers) as any web host does. What Vercel logs for them, and for how long, has not been checked.

If you download Misha or its extension from GitHub, GitHub receives your download request under its own terms.

Questions and support emails sent to [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai) reach the publisher's mailbox with your address and are used to answer you. The landing page's button to book a call opens the publisher's booking page on Calendly in a new tab: what you enter there goes to Calendly under its own terms and reaches the publisher, to hold the call. This policy sets no deletion period for either.

## Commitments {#commitments}

The publisher does not sell your data, does not use it for advertising and does not use or transfer it for anything but providing Misha and answering you. Since the app and the extension send the publisher nothing, in practice this covers emails to the publisher and call bookings. Model providers and your own servers process your content under your own accounts and their terms, not the publisher's.

## Changes to this policy {#changes}

A change updates the effective date at the top. Every earlier version is in the public history of [this site's repository](https://github.com/dumdummisha/docs).

## Contact {#contact}

Email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai) with a question about privacy or anything else, or book a call on [dumdummisha.ai](https://dumdummisha.ai). No support response time is promised.
