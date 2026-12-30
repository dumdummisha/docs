---
title: Privacy
description: "See what goes to Slack and your AI provider, what stays on your Mac and how to delete Misha's records."
prev: false
next: false
outline: [2, 3]
---

# Privacy

<a id="privacy-policy"></a>

**Effective 30 December 2026.**

Misha runs on your Mac and works through your own Slack and AI app accounts. It has no Misha server, account or analytics, and nothing in the app or the extension sends data to its publisher.

What the clone and the workers read goes to the provider of the AI model your AI app uses, and Slack receives what Misha posts. Misha keeps its records on your Mac, and most stay until you delete them ([what is stored](#storage)). What a model provider does with the data is set by its own policy and your account with it.

Misha checks GitHub at launch and once a day, downloads a newer version if there is one, and installs it when Misha quits, or sooner when you choose **Restart to update**, which may first ask you to confirm when work is running or text is unsaved ([Updates](/operate/manage#updates)).

This page is the privacy policy for the Misha app for macOS, the Misha Browser extension and its native host, this documentation site and the landing page at [dumdummisha.ai](https://dumdummisha.ai). The [terms of use](/terms) govern using them. What Misha can reach and what limits it is on [Security](/security).

- [Which messages reach the AI provider?](#data-flows)
- [Who else receives data?](#recipients)
- [Where are my credentials?](#credentials)
- [How do I delete my data?](#deletion)

## What Misha changes on your Mac {#on-your-mac}

Very little. Misha is one app and one small helper for your browser, and it needs no administrator rights.

| What | What Misha does |
| --- | --- |
| The app | `Misha.app` is a single app that stays in the folder you put it in. There is no installer, no system service and no administrator password. |
| Its files | Its records are in `~/.misha/app`. The browser helper's launcher and socket are in `~/.misha/browser-bridge`. Short-lived working files go to macOS's temporary folder. If you turn on session catch-up, its summaries go to `~/.misha-coding`. |
| Chrome and Brave | Misha writes one small file, `misha.browser_bridge.json`, into the `NativeMessagingHosts` folder of each browser's profile folder that already exists, so the browser can start the helper. It creates no profile and changes no browser setting. Misha doesn't install the extension: you add it yourself from its Chrome Web Store listing. |
| Opening at login | Off. It turns on only if you tick **Open at login**, and it then uses macOS's own Login Items list, where you can remove it. Closing the window leaves Misha running in the menu bar until you quit it. |
| macOS permissions | Misha asks for no Accessibility, Screen Recording or Full Disk Access. Alerts are off until you turn them on. |
| Your AI apps | Misha writes nothing into their configuration. It reads your setup so a worker gets your instruction files and MCP servers. |
| Updates | At launch and once a day Misha asks GitHub, where its releases are, whether a newer version is out. If one is, it downloads it in the background to `~/Library/Caches/com.michaljarnot.misha.ShipIt`, and a helper inside Misha.app (Squirrel's ShipIt) puts it in place of Misha.app when Misha quits, or sooner when you choose **Restart to update**, which quits Misha and opens the new version (it asks first when work is running or text is unsaved). The check carries none of Misha's data: GitHub sees it as it sees any download, with your IP address. |
| Account, analytics | None. Misha has no account, and has no analytics or crash reporting. |

### What the extension can do

The extension is limited to Slack. Its manifest asks for access to `https://app.slack.com` and `https://files.slack.com` and to four permissions:

- `nativeMessaging`: talk to the helper on your Mac.
- `scripting`: run the extension's own bundled scripts in your Slack tab.
- `alarms`: wake its background worker every 30 seconds so it stays connected.
- `unlimitedStorage`: keep new Slack messages from being evicted before the app has them.

It reads no other site's tabs, sees no other site's requests and records no browsing. In your Slack tab it watches Slack's own live connection for new messages and passes them to the app, and it makes the Slack calls the app asks for, from a fixed list, with your signed-in session, as you. It writes nothing to Slack's page. [Browser permissions](/reference/permissions) goes through each permission.

## Where data goes {#data-flows}

1. **From Slack to Misha.** The extension reads new messages that arrive in your signed-in Slack tab (not edits or deletions), cuts each to the text, author, conversation, time, thread and the ids of attached files, and passes it through the native host to the app. The app saves a message only if it earns a turn under your settings. Others are dropped, and the native host writes nothing to disk.
2. **From Misha to your AI app.** For a message that earns a turn, the app gives your AI app the new messages with their authors and your settings for the project: personality traits, workflows, notes, channels, who may ask for work and linked folders. It also gives it what the clone kept for the project, and on a turn in your DM with yourself every project's workflows, people, channels and linked folders. The AI app sends the messages and those settings to the provider of one or more of the models **Your AI** lists for that app, depending on the message. Everything the clone reads (files, images, video frames, code and tool results) goes to the provider of the answering model. On OpenCode the listed models can be with different providers.
3. **What the clone can read.** The clone keeps one long session per project, so something it read in one conversation can inform a reply in another conversation of the same project. It can read code in any folder on your Mac, uncommitted work included. Linked folders tell it where to look, and Misha doesn't check which folder a read names. On a turn made up of your own messages, the clone can also read other Slack conversations by ID.
4. **From Misha to Slack.** The clone's reads, replies, reactions and uploads go through the extension to your Slack tab and reach Slack as you.
5. **Workers.** A request from you, or from a person you allowed to start work, can start workers: further sessions of the same AI app, one task each, subject to your OK while **Require my approval** is on. A worker sends its task, the code it reads and its tool results to the provider of its model, and loads your whole setup as a session you start yourself would: instruction files, skills, agents, commands, hooks, plugins and MCP servers. Through its shell it can also reach whatever your setup lets it, such as a git remote, a package registry or a cloud CLI. Misha doesn't see or limit those.

The programs Misha starts, your AI apps and what a worker runs in its shell, make their own network requests. This page covers them only as far as Misha causes them. If you use Antigravity, the clone itself can run a web search or fetch a page without asking you first.

### Who receives it {#recipients}

| Recipient | What it receives | Under |
| --- | --- | --- |
| The provider of each model that handles a message, among the ones **Your AI** lists | The message with the settings of step 2. The answering model's provider also receives what the clone reads and any session summaries catch-up returns | Your account with that provider and its terms |
| The provider of each worker's model | A worker's brief, the code it reads and its tool results | Your account with that provider and its terms |
| Slack | What the clone posts, edits, uploads and reacts with, and the reads Misha makes | Your Slack account |
| Your own services and sites, such as GitHub | What a worker sends them or asks of them. Misha adds none of its own | Your sign-in to each and their terms |
| The publisher of Dumdum Misha | Nothing from the app or the extension. Only an email you send and what you enter when you book a call | [The websites](#websites) |
| Vercel, GitHub, Google and Calendly | Web requests to this site and the landing page, a download from GitHub, the app's update checks and update downloads from GitHub, adding the extension from Google's Chrome Web Store (your IP address and the request, as with any download), a call booking | Their own terms |

Each recipient's own retention and training rules apply to what it receives. These docs haven't checked them and set none.

### Session catch-up {#session-catch-up}

Catch-up lets the clone summarise your own Claude Code and OpenCode sessions on this Mac. It is off until you turn on **Read my coding sessions** in Settings, under **This Mac**, and it works only on your own messages.

A model writes the summary of each session that is new or changed: Anthropic's Claude Haiku through your Claude Code, or OpenAI's GPT-6 Astra through your OpenCode. The text of a Claude Code session can therefore go to OpenAI, and the text of an OpenCode session to Anthropic.

Only your messages and the assistant's replies are sent, not tool calls or results, with known secret shapes filtered out. That filter is not a guarantee, and Misha runs no general secret scan. The summaries then go to the clone and its model provider.

Summaries are cached in `~/.misha-coding/sessions/summaries.db`, outside Misha's data folder. Turning the switch off blocks new catch-up calls but doesn't delete the cache, and neither does removing Misha. Temporary copies made while a summary is written are removed when it ends, and a killed process can leave one in macOS's temporary folder.

## Slack identity {#slack-identity}

Misha has no Slack app, bot user or token of its own. It posts from your account through your Slack tab, so in Slack its posts are yours. A clone reply starts with your chosen emoji and is set in italics, which is a label and not authentication, since anyone can type the same emoji. Stealth mode drops the label outside your self-DM. Whether Slack's terms or your organisation allow a personal agent to post this way is for you and your organisation to decide.

Misha stores the Slack account you chose: your workspace's name and id and your member id.

## Credentials {#credentials}

Misha doesn't ask for your Slack or AI app passwords and has no credential store of its own.

- **Slack.** Your session token and cookie stay in your browser. Only the extension's code inside your Slack tab uses the token, and it sends it only to your workspace's Slack address. It never gives the token to the app.
- **Your AI apps' sign-ins** stay with the apps, which use them when the clone or a worker runs.
- **Your MCP servers.** To give a worker your servers, Misha reads their definitions, keys included, from your AI app's configuration and passes them to the worker's launch through a pipe. They aren't written to the run folder. If an AI app echoes its configuration, other worker files can still hold a copy, so treat `~/.misha` as private.

Misha doesn't scan messages, files or tool results for secrets before they go to a provider or to Slack, so what the clone or a worker reads or writes can contain one. The clone is told not to paste secrets, which is an instruction, not a check.

## What is stored, and for how long {#storage}

Misha's records are in `~/.misha/app`. Its permissions let only your account open it. Your AI apps, Slack, the browser and your servers keep their own data elsewhere.

| In `~/.misha/app` | What it holds |
| --- | --- |
| `settings.db` | Your settings: the Slack account, AI app and model choices, personality traits, workflows, and each project's channels, people, linked folder paths and notes. The queue of messages that earned a turn, with their text and how each ended. A record of each Slack write and worker start made through the gate, with its arguments as sent. The ids of the threads you are in. What the clone kept for each project: a rule you gave it to follow from now on, or a piece of work that is still open. |
| `settings.db.before-schema-3`, `settings.db.before-schema-4` | When upgrading earlier settings, Misha keeps a local copy of the database as it was before the upgrade, including the messages and actions listed above. |
| `files/` | Slack files the clone or a worker fetched, and files workers write for the clone to post. |
| `clone/`, `work/` | The clone's working folder, and a worker's when its task has no repository. |
| `workers/` | The worker server's state for every run of a worker or the clone: status, prompt, progress log and error output, plus any worktrees a run asked for. |

The browser helper's launcher and socket are in `~/.misha/browser-bridge`. They hold no messages.

### Retention {#retention}

Nothing in `~/.misha/app` is deleted on a schedule or when a message or worker is done: the queue, the call records, `files/` and `workers/` stay until you delete them. The entries the clone keeps for a project are the exception: it replaces or drops them as the work moves on. The settings are replaced on each change, and deleting a project or a note leaves the queue and call records already made. Temporary working files are removed when each read ends, and a killed read can leave one behind.

**Start fresh** on a project makes the clone's next message start a new conversation in your AI app. The project's notes and settings stay in Misha, and the earlier conversation stays in the AI app. The entries the clone kept for that project are removed from `settings.db`. Earlier messages, call records and worker records stay.

### In the browser {#browser-storage}

<a id="store"></a>

The extension keeps new Slack messages in a queue in the browser until the app acknowledges them, then removes them. The queue holds at most 2,000 events, with no age limit. When it is full, a new event isn't stored and is counted as lost. If writes to the queue fail, the extension holds up to 2,000 more in memory, which a browser restart loses. A stored event holds the account it came to and the message cut down as in step 1. The extension writes nothing else of yours to disk.

While a Slack page is open, it also keeps in memory the address of the workspace's Slack API and the session fields of Slack's latest call, and sends those fields back with the calls the app asks for. The native host only relays: it passes messages between the extension and your Mac's programs and writes none to disk.

### Outside Misha's folders {#other-records}

Your AI apps keep the sessions the clone and the workers ran, as they keep your own, and those sessions can hold copies of what they read, files included, after you delete Misha's copy. Slack, the model providers and your servers keep their own records under their own rules. Session catch-up leaves its cache in `~/.misha-coding`.

## Deleting your data {#deletion}

There is no Misha account to close. What Misha keeps is on your Mac, and the rest sits in the accounts and apps it works through.

First stop Misha as [Remove the app](/operate/manage#remove) describes, and copy out any worker's uncommitted work from `work/` and the `workers/` worktrees, which the next step deletes.

- **Misha's records:** delete `~/.misha/app`. Moving it to the Trash doesn't erase it until you empty the Trash.
- **The browser side:** remove the extension, then `~/.misha/browser-bridge` and the registration files. The native host serves every program that uses the extension, so check that nothing else needs it ([Remove the browser extension and the native host](/operate/manage#remove-extension)).
- **Summary cache:** `~/.misha-coding/sessions`, which also holds summaries made for any other program that uses the same server.

Deleting Misha's folder undoes nothing a worker did outside it: files in other folders, branches in your repositories, pushes, pull requests and ticket edits stay. Your AI apps' transcripts, what Misha posted to Slack, and what providers and servers keep stay under their own rules, and these docs make no promise about what they erase.

## What Misha may do {#authority}

<a id="assessment"></a><a id="residual-risks"></a><a id="updates-and-audit"></a><a id="outgoing-check"></a>

Misha acts through your accounts and only as far as they allow. The clone writes into the conversation it is asked in, plus a text brief to your self-DM, and, when you ask for it in your self-DM, a message to another conversation or person, which always waits for your OK.

A permitted request can start a worker, subject to the worker model you chose and, while **Require my approval** is on, which it is for a new account, your OK. That switch holds the clone's Slack writes and worker starts. It doesn't hold reads or what a worker does after you approve its start.

Misha imposes no sandbox on workers: they run with your sign-ins and a shell. [How Misha works](/understand/how-it-works#clone-turns) sets out what each part may do, and [Security](/security) what limits it.

## The websites {#websites}

This documentation site and [dumdummisha.ai](https://dumdummisha.ai) are static pages with no sign-in, forms, cookies or analytics scripts. Both are hosted by Vercel, which receives each request (your IP address, the address you asked for and your browser's headers) as any web host does. If you download Misha from GitHub, GitHub receives your download request under its own terms, and if you add the extension from the Chrome Web Store, Google receives that request under its own.

Emails to [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai) reach the publisher's mailbox with your address and are used to answer you. The landing page's button to book a call opens the publisher's booking page on Calendly: what you enter there goes to Calendly under its own terms and reaches the publisher, to hold the call. This policy sets no deletion period for either.

## Commitments {#commitments}

The publisher does not sell your data, does not use it for advertising and does not use or transfer it for anything but providing Misha and answering you. Since the app and the extension send the publisher nothing, in practice this covers emails to the publisher and call bookings. Model providers and your own servers process your content under your own accounts and their terms, not the publisher's.

## Changes to this policy {#changes}

A change updates the effective date at the top. Every earlier version is in the public history of [this site's repository](https://github.com/dumdummisha/docs).

## Contact {#contact}

Email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai) with a question about privacy or anything else, or book a call on [dumdummisha.ai](https://dumdummisha.ai). No support response time is promised.
