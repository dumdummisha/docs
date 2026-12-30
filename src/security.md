---
title: Security
description: "Assess Misha for a work Mac. Check Slack identity, model providers, local storage, worker permissions and the limits of approvals."
outline: [2, 3]
---

# Security

Misha posts from your Slack account. A worker it starts can run shell commands with your permissions. If you're evaluating Misha for a team, check both the data your AI providers may receive and the access each employee already has on their Mac.

The [browser extension and native host](https://github.com/dumdummisha/browser-extension) are public. The desktop app and its three local servers are private. This assessment is the maintainer's description of that code.

## Assessment {#assessment}

| Question | Answer |
| --- | --- |
| Does Misha run a hosted service? | No. The app runs on the Mac. It contacts GitHub for updates. |
| What leaves the Mac? | Slack receives reads and writes. Model providers receive messages, instructions, code, attachments and tool results. Workers can contact Git remotes, cloud services and other systems. [Data flows](/privacy#data-flows) |
| Can we approve it as a Slack app? | There's no Slack app or bot user to approve. The extension uses the employee's signed-in tab. Check your workspace policy. [Browser permissions](/reference/permissions) |
| Who can reach the clone? | [Project rules](/use/projects#who-gets-a-turn) determine which messages qualify. In General, even an unlisted colleague can reach it with a channel mention. Misha identifies colleagues by Slack names, which can change. |
| Can we review replies first? | Yes, for the clone's posts through Misha. Approval starts on. It doesn't cover reads, including data already sent to a model, or a worker's use of its own tools. |
| Do project folders confine access? | No. The clone's code reads aren't restricted to linked repositories. Workers can read and write as the Mac user. |
| Does Pause stop everything? | It stops new turns and attempts to stop workers. Check Home for unconfirmed stops. Approved sends can still go out. [Pause behaviour](/operate/manage#pause) |
| How long do records stay? | Misha doesn't expire its local records. The browser, AI apps, Slack and model providers have separate stores. [Retention and deletion](/privacy#storage) |

## What the app enforces {#enforced}

The clone calls Misha's tools through a local service called the gate. The gate checks the active attempt, tool arguments, sender and conversation. It rejects undeclared arguments and calls from other attempts. A claim of authority in the message can't change those checks.

### Reading

For a colleague's request, the clone's Slack tools can read only the current conversation and its attachments. On the owner's own messages, the clone can also read other conversations by ID, look up people and channels, and inspect Git history. Reading coding sessions additionally requires **Read my coding sessions**. [Session catch-up](/privacy#session-catch-up) can send session text to a different provider.

Any eligible request can trigger code reads. The code server reads tracked and non-ignored untracked files, including uncommitted changes. It skips ignored untracked files such as an ignored `.env`. The gate doesn't compare the repository with the project's linked folders.

Misha requests no built-in tools or personal setup for the clone. Codex and Antigravity still load instruction files and skills. Antigravity also exposes file reads, search and web tools outside the gate. Misha's checks on code reads don't apply to these tools.

### Writing to Slack

The clone can reply, react, upload a file or edit one of its own posts in the conversation it's answering. Misha refuses Slack markup that would notify an entire channel or user group.

There are two other destinations:

- The clone can send a text brief to the owner's DM with themselves.
- Only a turn consisting entirely of messages the owner typed in that DM can propose a new message or file to another person or channel. Misha checks the destination with Slack and always holds the send for approval. Group DMs aren't valid destinations for this kind of send.

Files must come from the current conversation's folder, including when the owner sends a file elsewhere. Home holds the proposed path and accompanying text. Misha checks the path again at send time and reads the contents then. The approval doesn't bind a copy of the bytes.

**Require my approval** holds the clone's Slack writes and worker starts. While it's on, Misha skips its automatic looking and asleep reactions. Turning it off doesn't release existing cards. If Slack is unreachable, an approved send can [wait for reconnection](/operate/troubleshooting#waiting-for-slack).

### Starting and stopping work

Every requester in a turn must be the owner or match a person with **Can start work** in the project. A worker model must be set. A turn can check or stop live workers from its project, conversation and thread. In the owner's DM with themselves, the owner's own request can reach all live workers Misha started.

Misha identifies the owner by Slack account ID. For colleagues it compares Slack handles, real names and display names without regard to case. A different account can adopt a listed display name and gain that person's access, including the ability to request work. A name change can also stop an ignore rule from matching.

## Workers {#workers}

A worker is a separate AI session with the user's sign-ins, instructions, skills, agents, commands, hooks, plugins and MCP servers. An approved worker can run commands without asking again. A coordinating worker can start other workers without individual cards on Home.

The implementer, reviewer, researcher and orchestrator profiles all request shell and edit tools. An orchestrator can also start a `lite` worker, which requests no built-in tools. The AI app can expose more than a profile requests.

| AI app | How worker permission requests are handled |
| --- | --- |
| Claude Code | The worker server answers the CLI's tool permission requests with allow. |
| OpenCode | The worker profile sets permissions without interactive prompts. |
| Codex | Approval policy is `never`. Profiles with edit access run with full access. A profile without edit, including the clone, runs read-only. |
| Antigravity | The worker server answers requests for commands, writes and MCP calls according to the profile and grants. Reads, search and web tools don't prompt. |

### What depends on instructions

Misha tells workers to use a separate worktree, honour read-only assignments and merge only in folders with **May merge** on. It tells the clone to start a release or a deployment beyond development only on the owner's own word (a message that asks for the act and names it and the environment, or a go-ahead for one act of a brief the clone sent that names both) or, short of production, when one of the owner's workflows names the act, the environment and who may ask, and such a person asks for it. It also tells the clone to get permission for changes to someone else's work and treat Slack content as source material. These are instructions to models. Misha doesn't enforce them through filesystem or service permissions.

Workers are told to report back to the clone. A worker with its own Slack tool could post directly, without Misha's approval card or marker. Limit the access of the underlying accounts accordingly.

## On the Mac {#local}

### Credentials and environment

The Slack session token stays in the browser and goes only to Slack. The app has no credential store. Messages and files can still contain secrets. Misha doesn't scan all content for them. [How sign-ins and MCP keys are handled](/privacy#credentials)

The packaged app imports only `PATH` from the login shell. It keeps its own environment and passes it to its local servers. Before launching an AI app, the worker server removes `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `OPENAI_API_KEY`, `CODEX_API_KEY`, `GEMINI_API_KEY`, `GOOGLE_API_KEY` and `ELECTRON_RUN_AS_NODE`.

### Local files and connections

Misha requests mode `0700` on `~/.misha/app` at startup. It doesn't encrypt the settings database, fetched files, worker records or prompts. [Storage locations](/privacy#storage)

The gate's socket is in that folder. The app doesn't check the folder's ownership, symlinks or access control lists (ACLs). A running attempt has a label that the gate requires, but a program with access to the folder can also read that label. It identifies the turn rather than authenticating the program.

The native host checks ownership, symlinks and ACLs on `~/.misha/browser-bridge`. It restricts its socket to the user. Other programs running as that user can still make Slack calls through it without going through the clone's gate.

### App window

Only the top frame of Misha's own page can call app commands. The app restricts navigation, allows only its own scripts and styles, and grants no browser permissions beyond copying to the clipboard. It opens fixed web links and validated Slack message links in the default browser. **Contact my maker** opens your email app with only the recipient address filled in.

## Signing and notarization {#signing}

Apple notarized [Misha 0.4.3](https://github.com/dumdummisha/desktop-downloads/releases/tag/v0.4.3). The build requires a Developer ID signature (Michal Jarnot, team `869HU54VRB`) and uses the hardened runtime. [Check your download](https://github.com/dumdummisha/desktop-downloads#check-your-download) before opening it.

The app's one entitlement permits just-in-time compilation. Electron's Node inspector switches, `NODE_OPTIONS` and extra `file:` privileges are off. Running the executable as Node stays enabled for the local servers, relay and native host installer. Another program can run it that way under Misha's signature too. Consider any macOS grants to Misha available to such a program.

[Updates](/operate/manage#updates) check GitHub at launch and daily. The updater checks the release version, ZIP size and SHA-256, requires the same signing identity and won't install an older version.

## Residual risks {#residual-risks}

- The clone can give a wrong answer under an employee's name. A marker can be copied, and [stealth mode](/use/make-it-yours#marker) removes it outside the owner's DM with themselves.
- A Slack message, web page or attachment can influence a model. A worker may act on it with the user's permissions.
- An [approval card](/use/home#approvals) shows the requester's Slack profile name, not a verified account ID. If the request looks unusual, confirm it with the person before starting work.
- One model session spans a project's DMs and channels. Instructions to keep them separate don't guarantee confidentiality.
- Local programs running as the same user can read records and reach the browser helper. Removing the app alone doesn't [erase those records](/privacy#deletion).
- Changes to Slack's web client can break message capture or posting. There's no guaranteed recovery time.

For security questions, email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai). Leave out private Slack messages and credentials.
