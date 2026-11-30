---
title: Make it yours
description: "Decide what your clone listens to, who may ask it for work, which code it reads and how it carries out work with your own skills and tools, then when it asks for your OK, how to pause it and how it sounds."
prev:
  text: Get started
  link: /start/get-started
next:
  text: Put Misha to work
  link: /use/workflows
---

# Make it yours

Misha exists to give you back the time routine work takes: the questions only you can answer, the small fixes, the lookups. You decide what it takes on and how. It's your automation, built from the tools you already use, and you can switch any of it off.

Your clone runs on your own Claude Code or OpenCode, and its workers are ordinary sessions of them on your Mac. So the skills, commands and tools you've set up there are the ones your workers can use. Tell Misha about them the way you'd tell a colleague: name a skill or a `/command` in a request or in your [Routines](#routines), and the worker is told to load it, and to say so if it can't find it. Your user-level skills and commands are always there. A repository's own skills and commands reach a worker only when they are committed on the default branch of its remote, because workers work in a fresh worktree of it.

Everything below is in Misha's window, on **Settings** and **Extensions**. Each category on Settings opens with **Open**, and **All settings** takes you back.

Every setting below can also be changed from the terminal, and that's the place to ask for one: in your own Claude Code or OpenCode session on the Mac where Misha runs, ask in plain words, such as "link the folder /Volumes/Code/shop-backend for Misha", and Misha makes the change with the same checks as the window. There are two exceptions: hands off and hands on work only in the conversation or thread they are for, and [where the clone answers](#where-it-answers) changes only in the window. The setup command, `/misha-core:misha-setup` in Claude Code or `/misha-core/misha-setup` in OpenCode, runs there too. The clone in Slack doesn't change its settings. Ask it in your self-DM and it gives you the self-DM command when there is one, then tells you to ask in your Claude Code or OpenCode session, with the window as the other way ([Settings and commands](/reference/settings) lists every way to make each change).

## What it listens to {#listens}

By default your clone answers only DMs to you, mentions of you and threads you're in. **Settings › How I take work › Channels I watch** adds channels it reads in full: it reads every message there and answers what asks something of you or your work.

**Settings › Who I ignore** keeps it away from people. **Soft-ignore** someone and the clone answers them only when they call it with its emoji; **Ignore** them and it never answers them. Watching and ignoring count for new messages as soon as you save.

There is no switch that keeps the clone out of a whole channel: a mention of you reaches it wherever it is. In a channel shared with a client, **Ignore** or **Soft-ignore** the client's people, send `:misha: hands off` in a thread to keep the clone out of that thread for 14 days ([Hands off](/reference/settings#hands-off)), and keep **Require my approval** on so nothing goes out without your OK.

## Who may ask it for work {#who-may-ask}

Anyone the clone answers gets answers from what it can read: the thread, messages it links to, your linked folders and the services you added. Starting work (research, a ticket, a change and its review) is yours alone until you add people on **Settings › How I take work › Who may ask me for work**: find them with **Find someone in Slack** and click **Allow**, or send `allow @name` in your self-DM. When anyone else asks for work, the clone answers what it can and passes the rest to you. People you allow can start workers, but they don't get your direct changes in Jira, Google and the other services, and nothing they write widens what their workers may do.

<figure class="shot"><img class="shot__image" src="/captures/settings-allowed.png" alt="Who may ask for work besides Leo: Emma Lee and Max Becker." width="1544" height="688" loading="lazy" decoding="async"><figcaption class="shot__caption">Emma Lee and Max Becker may ask Leo's clone for work, each with Stop allowing. Made-up example.</figcaption></figure>

**Stop allowing** counts from the clone's next turn and doesn't stop workers already running. When colleagues ask what's answering them, send them [Talking with a clone](/understand/slack).

## Repositories {#repositories}

If your clone should read code, link each repository on **Settings › Repositories**. Click **Choose folder…** and pick the repository's top-level folder. Misha reads its git remotes and fills in the remote its pull requests go to:

- One remote: it's filled in.
- Several: **Pick its remote** lists them, with the current branch's remote picked.
- None: the field stays empty and the card says "It has no remote, so none."
- A remote Misha can't read as `host/owner/name`: "The remote origin isn't host/owner/name. Write it yourself."
- Not a repository: "That folder isn't a git repository."

Then click **Add**. You can also type the full path and the remote yourself.

The clone reads a linked folder as it is, uncommitted and ignored files included, so link only folders you're willing to have it read. It writes nothing there: workers get git worktrees of their own outside it.

For a folder with a remote, **May merge** starts off, so pull requests stay open for someone to merge. Turn it on to let workers merge in that remote; your request and Routines decide when. It's an instruction to the clone, not a lock.

## Routines {#routines}

**Settings › How I take work › Routines** is how you automate your own way of working: up to 2000 characters of standing instructions, one per line, when something happens, what to do, then whether to tell you or ask you. Name your skills and `/commands` here and workers follow them.

A new account starts with default Routines, shown here as ordinary text you can edit:

- A code change someone allowed asks for in a linked folder goes to a worker that has its plan reviewed before writing code, then opens a pull request that is reviewed until approved. Where **May merge** is off it stops there, and the merge is yours. Where it is on, it merges after the checks pass, and checks the change on your development environment when the merge deploys there and the worker has access.
- A bug report is first investigated by a read-only researcher from runtime evidence; a misunderstanding gets an answer.
- Dependency updates go one pull request at a time, and a risky one waits for you.
- Every review runs in a separate session, on the other provider when both Claude Code and OpenCode are set up for workers. After a usage limit, work resumes only when someone asks after the reset.
- A merge that would deploy to staging or production stops unmerged. Staging, production and releases stay yours.
- A change someone else's repository needs becomes a short ticket for them, and their code change needs their approval.

Accounts created before this default existed keep their Routines as they were.

<figure class="shot"><img class="shot__image" src="/captures/settings-routines.png" alt="The routines card with Leo's standing instruction for a fix: a worker updates its ticket, fixes it in its own worktree with a regression test, and opens a pull request for review." width="1544" height="912" loading="lazy" decoding="async"><figcaption class="shot__caption">Leo Novak's routine for a fix: a worker updates its ticket, fixes it in its own worktree and opens a pull request for review. Made-up example.</figcaption></figure>

Your own request in the moment comes first, then your Routines. Routines grant no access, a colleague's message can't change them, and they shouldn't hold passwords or tokens. Clear the field and the clone works its usual way: a cleared field stays empty, and Misha never puts the default back. In your self-DM, `set routines <text>` replaces them whole.

Routines cover work anyone allowed asks for, not only yours. They react to messages: Misha runs nothing on a timer, so "every Friday" means you ask on Friday.

**Settings › What I remember** holds notes the clone keeps in mind, in your exact words: up to 200, of 1000 characters each. Add one with **Remember**, or write `remember` and the note in your self-DM. A good first note is one a colleague would otherwise ask you, such as "Emma owns payments. Ask Emma before touching the checkout."

## Tools and services {#connect-for-a-task}

Slack and GitHub are built in. To let the clone and its workers use Jira, Google, AWS, Figma or Fireflies, open **Extensions**, click **Open the catalogue** and **Add** the service. It then shows under **Added tools** on Extensions, with its sign-in button until it works. Add **GPT** there too if you want workers to use OpenAI's models through your OpenCode. A Claude Code or OpenCode session already open sees a change only after you restart it.

**Settings › How I take work › Your coding sessions** lets the clone and your own sessions catch up on what you've been working on. It is off until you turn on **Read your coding sessions**. With it on, Misha reads your Claude Code and OpenCode sessions on this Mac and has a summary model selected for the calling harness summarise them, Claude Haiku on Claude Code or GPT on OpenCode, keeping the summaries on this Mac. Turning it off deletes Misha's summaries, while OpenCode keeps those of its own summary runs in its session history. [Your coding sessions](/reference/settings#coding-sessions) has the details.

### Google Workspace and Jira need an OAuth client of your own {#oauth-client}

Signing in to Google Workspace, or to Jira and Confluence, needs an OAuth client that you create in your own Google or Atlassian account: Misha comes with none. The connector's card in the **Catalogue** says so before you add it, and so do its card under **Extensions › Added tools** and Home's card while it needs a sign-in: "To sign in, I need an OAuth client you make in your own Google Cloud project." (for Atlassian, "To sign in, I need an OAuth app you make in Atlassian's developer console."), with a **How to set it up** link to this section. Until the file is there, the sign-in says "I can't open Google's sign-in: it needs an OAuth client of your own, saved in ~/.config/opencode/google-workspace-credentials.json, and that file isn't there. Add it, then try again." (for Atlassian, "an OAuth app of your own, saved in ~/.config/opencode/atlassian-credentials.json").

| Connector | The file Misha reads | The client it must be |
| --- | --- | --- |
| Google Workspace | `~/.config/opencode/google-workspace-credentials.json` | A Desktop app OAuth client in a Google Cloud project of yours, with the Google Docs, Google Sheets and Google Drive APIs enabled. The sign-in asks for `openid`, `email`, `https://www.googleapis.com/auth/documents`, `https://www.googleapis.com/auth/spreadsheets` and `https://www.googleapis.com/auth/drive.file`. Google's guide: [Create a Desktop app client](https://developers.google.com/workspace/guides/create-credentials#desktop-app). |
| Jira and Confluence | `~/.config/opencode/atlassian-credentials.json` | An OAuth 2.0 (3LO) app in Atlassian's developer console with the callback URL `http://localhost:8976/callback`, which Misha listens on during the sign-in, and the permissions listed below. Atlassian's guide: [OAuth 2.0 (3LO) apps](https://developer.atlassian.com/cloud/jira/platform/oauth-2-3lo-apps/). |

Create the file at the path above with permissions `600` (only your macOS user can read and write it) before adding the secret. Keep it outside repositories and shared folders, and put the credentials directly in the file, not in a terminal command, chat or support email. It must contain:

```json
{ "clientId": "...", "clientSecret": "..." }
```

Then click the sign-in button on the connector's card again. A file Misha can't read as this shape stops the sign-in, and the card says which file to check: "I can't open Google's sign-in: I can't read the OAuth client in ~/.config/opencode/google-workspace-credentials.json. Check that it's JSON with a clientId and a clientSecret, and that you can open it, then try again." (for Atlassian, "the OAuth app in ~/.config/opencode/atlassian-credentials.json").

::: details The permissions the Jira and Confluence sign-in asks for
Jira: `read:jira-work`, `write:jira-work`, `read:jira-user`, `manage:jira-project`, `manage:jira-configuration`, `read:board-scope:jira-software`, `write:board-scope:jira-software`, `read:board-scope.admin:jira-software`, `write:board-scope.admin:jira-software`, `read:sprint:jira-software`, `write:sprint:jira-software`, `read:epic:jira-software`, `write:epic:jira-software`, `read:issue:jira-software`, `write:issue:jira-software`, `read:issue:jira`, `write:issue:jira`, `delete:issue:jira`, `read:issue-link:jira`, `write:issue-link:jira`, `delete:issue-link:jira`, `read:comment:jira`, `write:comment:jira`, `read:project:jira`, `read:user:jira`.

Confluence: `read:space:confluence`, `read:page:confluence`, `write:page:confluence`, `delete:page:confluence`, `read:comment:confluence`, `write:comment:confluence`, `delete:comment:confluence`, `read:user:confluence`.

And `offline_access`, so the sign-in lasts.
:::

## When it asks for your OK {#approvals}

**Settings › Require my approval** is one switch, and a new clone has it on. While it is on, replies, reactions, files, edits, new DMs, the clone's notes to you and its workers' posts wait for your OK, and so does any work a message would start: Home shows you the work first. Workers it starts after that don't ask again.

What waits shows on Home under **Waiting for your OK**, with the exact words that would go out. **Approve** lets it go and **Decline** drops it. On something the clone wrote, such as a reply, **Ask for changes** sends it your note to write it again. The menu bar shows "Waiting for your OK" with a count.

Turn it off once you trust how the clone works. Turning it off pre-approves new actions only; anything already waiting still needs your decision.

## Pause {#pause}

**Pause Misha** is in the window's sidebar, on **Settings › What I think with** and in the menu bar's Misha menu, and `pause` works in your self-DM. Pausing stops the clone's replies, reactions and new work, except answers to your self-DM commands, and tries to stop the workers it started; Home reports any failure. Ordinary messages it processes while paused aren't kept for later; requests it had already queued continue when you **Resume**. Your own Claude Code and OpenCode sessions keep working. [Pause Misha](/operate/manage#pause) has the details.

## What it runs on {#thinking}

**Settings › What I think with** chooses whether the clone runs on Claude Code or OpenCode, and its model and effort. A new clone runs on the runtime Misha found, or the one you picked on Get started when it found both, at that runtime's default model. Workers the clone starts use the runtime it runs on unless a request or a Routine names another model. Switching runtime starts a new conversation with the same settings and notes; changing only the model counts from the next message.

## Where it answers {#where-it-answers}

Your clone answers in one Slack account at a time, the one you picked on Get started. **Settings › Where I answer as you** names it and lists the other Slack accounts your browser extension reports; sign in to another workspace in that browser and it shows there. **Answer here instead** asks first, then closes Misha and opens it again answering in that account. Each account keeps its own settings, notes, approvals and conversation: one you answered in before gets back what it had, and a new one starts as a fresh clone, with **Require my approval** on. While the clone answers elsewhere, nothing that reaches the other account is answered, then or after you switch back. [Where I answer as you](/reference/settings#where-i-answer) has the details.

## Personality and look {#voice-and-marker}

By default, your clone's posts start with its emoji and are set in italics, so people can tell them from what you type; stealth mode drops the marker. **Settings › How I look and sound › Icon** chooses the emoji, with a preview of how a post starts. Your emoji in any message you write also calls the clone.

<figure class="shot"><img class="shot__image" src="/captures/settings-icon.png" alt="The icon card: the emoji every post starts with, and a preview of a post by Leo Novak." width="1544" height="960" loading="lazy" decoding="async"><figcaption class="shot__caption">The icon card, with a preview of how a post by Leo Novak's clone starts. Made-up example.</figcaption></figure>

**Personality**, in the same category, is how the clone should sound, in your own words, up to 2000 characters. It shapes tone, language and formatting, not what the clone may do. A new account starts with a default: light sass for pure bait (one short dry joke about the situation or the clone, never about the person) and patient help for anyone who needs it. Change it or clear it; a cleared field stays empty. For example:

> Reply in English, in two or three sentences. Link the ticket or file you read. Keep the humour to a minimum.

Next, [put Misha to work](/use/workflows) with one real request.
