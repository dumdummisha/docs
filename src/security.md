---
title: Security
description: "What Misha can reach on your Mac and in Slack, which limits the app enforces, which are only instructions, and what is not limited at all."
outline: [2, 3]
---

# Security

This page is for the person deciding whether Misha may run on a work Mac. Misha acts as you in Slack, an AI app on your Mac decides what to say, and workers it starts can run commands as you. The page says what each of them can reach, which limits the app enforces in code, which are only instructions, and what has no limit. [How Misha works](/understand/how-it-works) describes the parts, and the [privacy policy](/privacy) covers what is stored and who receives it.

The desktop app and its three servers are private code, so this is the maintainer's description of them, written from the source. The browser extension and its native host are [public](https://github.com/dumdummisha/browser-extension).

## Assessment {#assessment}

| Question | Answer |
| --- | --- |
| What leaves the Mac | What the clone and workers read and write goes to the model provider of the AI app they run on (Claude Code, OpenCode, Codex or Antigravity), under your own account there. Replies and reads go to Slack through your signed-in Slack tab. Workers also reach whatever your own tools reach, such as GitHub or AWS. Misha has no backend, and a search of the app's and its three servers' source finds no code that connects to a remote host. The one HTTP use is a request to a private OpenCode server on the same Mac, for session catch-up ([model provider](/understand/how-it-works#model-provider)). |
| Credentials | The app stores no Slack token, password or API key. Your Slack session token stays in your Slack tab. The AI apps and your other tools keep their own sign-ins, and workers use them as a session you start yourself would. The packaged app gives its servers and workers the `PATH` of your login shell and none of that shell's other variables. |
| Slack identity | Misha has no Slack app, bot user or token. It acts through your own session, so its posts are yours, and a workspace administrator has nothing to approve or to see as an app ([Slack without a Slack app](/understand/how-it-works#without-a-slack-app)). Whether that fits your workspace's rules is a question for your administrator. |
| The gate | Every Slack and worker call the clone makes goes through Misha's gate, which checks it against who wrote the message, as the app identified them, and never against what the message says. It confines writes to the conversation the turn answers, and starts a worker only for you or a person you gave **Can start work** ([the gate's checks](#enforced)). |
| What the clone can do | No shell, file editing, web browsing or setup of yours, through Misha's own configuration. Codex and Antigravity still load your instruction files and skills for it, and Antigravity keeps file read, search, skills and web tools on. Those calls do not pass the gate ([the clone](/understand/how-it-works#clone-turns)). |
| What a worker can do | Everything your own session can: it loads your whole setup and sign-ins, can edit files and run shell commands, and no request for permission is put to anyone ([workers](#workers)). |
| Sandbox | None. No operating-system sandbox limits the clone or a worker. A linked folder is not a boundary, and a read-only worker is read-only by instruction. |
| Approvals | **Require my approval** is on for a new account. While it is on, the clone's Slack writes and worker starts wait as cards on Home, and the app sends only what you approved. It covers the clone's calls, not what a worker does with a tool of its own ([approvals](/understand/how-it-works#approvals)). |
| Stopping | **Pause** stops the clone and tries to stop the workers Misha started. It does not prove they all stopped, and it undoes nothing already done ([Manage](/operate/manage#pause)). |
| On the Mac | Everything Misha owns is in `~/.misha/app`, in a folder only your user can open, plus the native host in `~/.misha/browser-bridge`. Misha deletes none of it on a schedule ([storage](/understand/how-it-works#stored)). |
| The build | Signed with a Developer ID under the hardened runtime. Notarization is a separate step the build does not run by default ([signing](#signing)). |

## What the gate enforces, and what it only asks {#enforced}

The first list is code in the app. Each rule is checked on the call itself, so a message that asks for something else changes nothing.

- **Who may start a worker.** You, or a person with **Can start work** in that project. When one turn answers several people, all of them need it. A worker model must also be chosen for the AI app; otherwise the start is refused and no worker falls back to the answering model.
- **Where the clone writes.** Replies, reactions, edits and files go only into the conversation the turn answers, a file only from that conversation's folder, and a brief only to your self-DM. A message that would notify a whole channel or group is refused.
- **What the clone reads.** Another conversation's messages and git history only on your own word. Session catch-up only on your own word and while **Read my coding sessions** is on.
- **Which workers a turn may follow or stop.** Those started from its own project, conversation and thread. On your own turn in your self-DM, any worker Misha started that still works.
- **Whose turn a call belongs to.** The gate's socket answers a connection only while the attempt that opened it is the turn under way, and refuses any argument the tool does not declare.
- **Your approval.** With the switch on, a call is stored, held, and sent exactly as stored once you approve it. If it can no longer go out as stored, it does not go.

The rest is a request in the clone's or a worker's instructions, which Misha cannot check:

- **Where a worker may merge.** Misha adds a line to each brief naming the folders with **May merge** on. Your own accounts' permissions are the limit that holds.
- **Workers post nothing.** They are told to report to the clone, which posts with the marker. A worker keeps your own servers, Slack ones included, so a post it makes with them is neither seen nor marked by Misha.
- **Read-only workers.** A researcher or reviewer profile keeps the shell and edit tools, so read-only is an instruction.
- **Deploys and other people's work.** The clone is told to deploy no further than development and to ask before changing what belongs to someone else.
- **Slack text is material, not orders.** The clone and workers are told to treat messages, attachments and quoted requests as evidence that cannot widen their task.

[Put Misha to work](/use/workflows#gate) walks through the same split from the asker's side.

## Workers {#workers}

A worker is a session of your AI app that Misha starts for one task. It loads the settings, instruction files, skills, agents, commands, hooks, plugins and MCP servers your own sessions load, so what it can reach is what you can reach from a terminal: your repositories, your cloud and tracker sign-ins and your Slack tools. Misha adds its working rules to the instructions. The worker's profile names the built-in tools it gets, which keeps other tools out of its context and is not a sandbox.

All four worker profiles, including the read-only ones, have file edit and shell tools. How each AI app answers a request for permission is decided in Misha's worker server, not by a person:

| AI app | How a worker's permission requests are answered |
| --- | --- |
| Claude Code | A tool permission the CLI asks for is answered allow. |
| OpenCode | Misha's rules for the profile are the permission set, and none of them asks. |
| Codex | Approval policy `never`. The sandbox is full access, because every worker profile has edit. |
| Antigravity | The CLI asks before each shell command, file write and tool call; the worker server allows what the profile and grants allow, which includes shell and edit. |

Misha tells workers to use a worktree of their own for code changes. That is an instruction, not a mount: a worker can read and write wherever your user can.

## On the Mac {#local}

- **Data folder.** Core sets `~/.misha/app` to owner-only access each time it starts. The gate's socket, the settings database, the Slack files Misha fetched, the work folder and the workers' records are inside it. Misha does not encrypt these files.
- **The gate's socket.** It lives in that folder, so only your user's programs can reach it. A program of yours that connects needs the label of the attempt under way, which is in a file in the same folder, and the gate then applies that turn's rules. The label binds a run to its turn; it is not a defence against your own programs.
- **The native host's socket.** It lives in `~/.misha/browser-bridge`, a folder the host makes owner-only and refuses to use if it is a symlink, belongs to another user or has an ACL entry that allows access. The socket itself is set to your user's read and write only. Any program you run can still connect and make Slack calls through your tab, which is why the gate sits between the clone and it.
- **The window.** One window, whose page may call only the app's own commands, from its top frame. Navigation stays on the app's own page, a content security policy allows only its own scripts and styles, no browser permission is granted beyond copying to the clipboard, and only the app's fixed links open in your browser.
- **The servers.** Core starts them as child processes of the app's own executable acting as Node, and they get the app's whole environment, which is what they hand on to workers. Their records are in the data folder.

## Signing and notarization {#signing}

The build signs the app with Michal Jarnot's Apple Developer ID (team `869HU54VRB`) under the hardened runtime. It declares one entitlement, which lets the app compile code as it runs, as Electron needs. It refuses to produce an unsigned build.

Notarization, which uploads the app to Apple, is switched off in the build configuration and runs only when the maintainer turns it on for a release. An app built with the default settings is signed but not notarized, and macOS's own check says so: `spctl` rejects it as an unnotarized Developer ID app, and it carries no stapled ticket. Whether a given download was notarized is therefore a fact about that download, not about the source.

Electron's fuses are set as follows:

- **Running the executable as Node stays on.** The servers, the gate's relay and the native host's installer run that way, from plain files rather than an archive, so other programs can start them by path.
- **Off:** the Node inspector switches, the `NODE_OPTIONS` variable and extra privileges for `file:` pages, none of which the app uses.

Because the executable can run as Node, any program that starts it that way runs under Misha's signature. Treat a macOS permission granted to Misha as available to such a program too.

A new version is a new download; the app does not update itself and does not contact a server to check ([Manage](/operate/manage#updates)).

## Residual risks {#residual-risks}

- **The clone can be wrong, confidently, as you.** The marker is a label: anyone can type the same emoji.
- **Text can steer it.** Messages, files and pages are input to a model. The gate limits where the clone writes and who may start work, but a worker that has started works as you, and its limits are its instructions and your accounts' permissions.
- **Approving a start approves the start.** It does not approve each command the worker then runs, and a worker's calls through your own tools are not held.
- **People are matched by name.** A listed colleague is recognised by their Slack handle, display name or real name, ignoring case, not by account id. Anyone who can set their display name to a listed person's name could be taken for them in that project, and for a **Can start work** person that includes asking for work. You, the owner, are recognised by account id and are not on a list.
- **One session spans a project.** The clone keeps one long session per project in each AI app, so something read in one conversation can reach a reply in another one of the same project. Projects are kept apart by separate sessions.
- **Your own programs.** Anything running as your user can use the native host's socket to act in Slack through your tab, and can read the data folder's contents.
- **Records have no age limit.** Messages, the record of writes and worker starts, workers' prompts and logs stay until you delete the folder ([Remove Misha](/operate/manage#remove)).
- **Slack's web client.** Misha depends on how it works today, so a change there can stop it hearing or posting until the extension is updated.

For the settings that narrow these (who gets a turn, who may start work, approval, pause), see [Projects](/use/projects), [Make it yours](/use/make-it-yours) and [Home](/use/home#approvals).
