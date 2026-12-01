---
title: Settings and commands
description: "Every Misha setting and Slack command: who can use it, where, and when a change takes effect."
prev: false
next: false
---

# Settings and commands

Most settings are in the Misha window, on **Settings**, with connectors and programs in the **Catalogue** on **Extensions**. Some also have an exact Slack command that you type in your self-DM (your direct message to yourself in Slack), and colleagues have two commands of their own. Every change the tables below list for the window, except where Misha answers, can also be made from the terminal: in your own Claude Code or OpenCode session on the Mac where Misha runs, ask in plain words and Misha makes the change with the same checks as the window (the **Setup tool** column). Apart from those exact commands, nothing you write to the clone in Slack changes a setting. To choose settings the first time, follow [Make it yours](/use/make-it-yours). The tables describe the desktop app at the version named in the footer.

## Common changes {#recipes}

Each row names the control in the Misha window, where the sidebar is the window's left column with its pages and Pause, then the Slack command with who sends it and where, then the [MCP tool](/reference/tools) your own Claude Code or OpenCode uses when you ask for the change in plain words.

| Change | In the window | In Slack | Setup tool |
| --- | --- | --- | --- |
| Pause Misha. | Sidebar › **Pause Misha**<br>Settings › What I think with › **Pause Misha** | `pause`<br>You, in your self-DM | `misha_pause` |
| Resume Misha. | Sidebar › **Resume Misha**<br>Settings › What I think with › **Resume Misha**<br>Home › I'm paused. › **Resume** | `resume`<br>You, in your self-DM | `misha_resume` |
| Let people ask the clone for work. | Settings › How I take work › Who may ask me for work › **Allow** (On someone Find someone in Slack found.) | `allow @Emma Lee @Max Becker`<br>You, in your self-DM | `misha_apply_setting` |
| Stop letting a person ask the clone for work. | Settings › How I take work › Who may ask me for work › **Stop allowing** | None | `misha_apply_setting` |
| Let workers merge pull requests in a linked folder's remote, or stop them. | Settings › Repositories › **May merge** | `allow merging /Volumes/Code/shop-backend`<br>You, in your self-DM<br>`stop merging /Volumes/Code/shop-backend`<br>You, in your self-DM | `misha_apply_setting` |
| Forget a note; the notes after it move up a number. | Settings › What I remember › **Forget** | None | `misha_apply_setting` |
| Keep the clone from answering others in a thread or a DM conversation. | None | `:misha: hands off`<br>You, with the icon, in the conversation or thread it is for, not your self-DM | None |
| A colleague has the clone answer them only when they call it. | None | `soft-ignore me`<br>A colleague, in a one-to-one DM with you | None |

**None** in the Slack column means no command exists: typing "stop allowing Emma" in your self-DM is ordinary conversation and changes nothing. The clone is instructed to answer such a request by saying that Misha makes the change when you ask in your own Claude Code or OpenCode session on the Mac where Misha runs, or in the window. For a change that has a command, it gives you the command first. [Control and maintain Misha](/operate/manage) explains what Pause stops and what it can't.

## Slack commands {#commands}

A command is the whole message, in any letter case. The clone's icon written on its own anywhere in it is left out, so a command may carry it. Anything else is ordinary conversation.

| Term | Meaning |
| --- | --- |
| Owner | The person whose clone it is. |
| Colleague | Anyone in the workspace but the owner. |
| Self-DM | The owner's direct message to themselves in Slack. |
| One-to-one DM with the owner | A colleague's one-to-one DM with the owner. |
| Any conversation, with the icon | Any conversation the clone hears, with the clone's icon in the message. |

A command counts only when the right person typed it in the right place. Posts by the clone, its workers, other clones, bots and apps never count, and the same words anywhere else are conversation for the clone to answer.

### Your commands {#owner-commands}

| Command | Where | What it does | Example |
| --- | --- | --- | --- |
| `hands off` | Any conversation, with the icon | For 14 days, or until hands on, the clone answers nobody else in one place: in a thread, that thread; in a channel's main conversation, the thread under your message; in a DM's main conversation, that conversation but not its threads. What others wrote there that waits for it is dropped. Your own messages with the clone's icon still reach it. Write the icon in the command, or the clone never sees it. Refused in your self-DM. | `:misha: hands off` |
| `hands on` | Any conversation, with the icon | The clone may answer others again in the place hands off named, the one this message is in: the same thread, or a DM's main conversation. Write the clone's icon in the command, or the clone never sees it. | `:misha: hands on` |
| `ignore <@person>` | Self-DM | The clone stops answering the person: their messages no longer reach it as something to answer, they can't call it, and what of theirs waits for it is dropped. It can still see their messages in a thread or conversation it reads to answer someone else, and nothing they wrote is deleted. | `ignore @Max Becker` |
| `soft-ignore <@person>` | Self-DM | The clone answers the person only when they call it with its icon. | `soft-ignore @Max Becker` |
| `stop ignoring <@person>` | Self-DM | The clone treats the person like everyone else again, whether it ignored or soft-ignored them. | `stop ignoring @Max Becker` |
| `allow <@person> [<@person> ...]` | Self-DM | The people named may ask the clone for work besides you: tickets, implementation and reviews. | `allow @Emma Lee @Max Becker` |
| `watch <#channel> [<#channel> ...]` | Self-DM | The clone reads every message in the channels named. It is told to answer what concerns you or your work; without a call, it stays silent or reacts when all it could say is that it can't help or that something is yours to decide. | `watch #shop-backend` |
| `allow merging <folder>` | Self-DM | Workers may merge pull requests in the linked folder's remote, the folder named by its full path. Refused for a folder your settings don't link, and for one with no remote. | `allow merging /Volumes/Code/shop-backend` |
| `stop merging <folder>` | Self-DM | Workers stop at an open pull request in the linked folder's remote, the folder named by its full path. Refused for a folder your settings don't link. | `stop merging /Volumes/Code/shop-backend` |
| `remember <text>` | Self-DM | The clone keeps your words as your next numbered note. | `remember Releases go out on Tuesdays.` |
| `set routines <text>` | Self-DM | Your words replace your routines whole: what the clone does with work, on top of its own way of working. They grant no access. | `set routines When someone asks for a fix, have a worker create or update its ticket with the steps and the affected service, fix it in its own worktree with a regression test, and open a pull request for my review.` |
| `start fresh` | Self-DM | The clone's next message starts a new session. The old session's transcript stays, and so do your settings and notes. | `start fresh` |
| `use claude code` | Self-DM | The clone runs on Claude Code from its next message, in a new session there, with the model your settings choose for it; your settings and notes stay. Refused, saying why, when the clone cannot run there as your settings stand. | `use claude code` |
| `use opencode` | Self-DM | The clone runs on OpenCode from its next message, in a new session there, with the model your settings choose for it; your settings and notes stay. Refused, saying why, when the clone cannot run there as your settings stand. | `use opencode` |
| `pause` | Self-DM | Misha pauses: until you resume, the clone answers only your commands in your self-DM, starts nothing new, and Misha tries to stop the clone's workers. Misha still receives Slack events. Ordinary messages it processes while paused aren't queued for later; one captured during the pause and processed after you resume can be answered, and requests queued before the pause continue after you resume. A worker it could not stop may still run: Home names it, and you stop it by hand. Your own Claude Code and OpenCode sessions, and the workers they start, keep working. | `pause` |
| `resume` | Self-DM | Misha resumes answering ordinary messages and continues the requests queued before the pause. | `resume` |
| `settings` | Self-DM | The clone answers with your settings: its icon, whether stealth mode is on, its personality, routines, who it ignores, who may ask for work, the channels it watches, where workers merge, whether it reads your coding sessions, the runtime and model it runs on, and your notes. | `settings` |

While Misha is paused it still takes your self-DM commands. A `hands off` sent elsewhere while paused doesn't count: send it again after you resume.

### Your colleagues' commands {#colleague-commands}

| Command | Where | What it does | Example |
| --- | --- | --- | --- |
| `soft-ignore me` | One-to-one DM with the owner | The clone answers you only when you call it with its icon. | `soft-ignore me` |
| `stop ignoring me` | One-to-one DM with the owner | The clone treats you like everyone else again. While it soft-ignores you, write the clone's icon in the message too, or the message never reaches it. | `:misha: stop ignoring me` |

These work only in a one-to-one DM with you, never in a group DM or channel. Someone you ignore, rather than soft-ignore, can't send `stop ignoring me`, because their messages no longer reach the clone: only you can lift it. Neither command deletes anything or stops Misha seeing their messages; [Talking with a clone](/understand/slack) explains this to colleagues.

## Every setting and where to change it {#settings}

### What each setting holds {#fields}

| Setting | What it holds | Default | Limits |
| --- | --- | --- | --- |
| `account` | The Slack account the clone answers as, and your self-DM there. Each Slack account Misha has answered as keeps settings of its own. | Chosen when an account's settings are first saved; no control changes it. |  |
| `icon` | The emoji every post of the clone starts with. Writing it in a message calls the clone. | :misha: | Format checked when saved |
| `isStealth` | Whether the clone's and its workers' posts outside your self-DM go without the marker: the icon in front and the clone's italics. In your self-DM they stay marked, and the icon still calls the clone. | Off, for a new account and for settings saved before it existed. |  |
| `personality` | Your words on how the clone sounds: tone and wording only, never what it may do. | A new account starts with Misha's default personality. Cleared, it stays empty, so the clone's own plain style. | Up to 2,000 characters |
| `routines` | Your standing instructions for work: when something happens, what the clone does and what it tells you. They grant no access. | A new account starts with Misha's [default Routines](/use/make-it-yours#routines). Cleared, they stay empty, so none. | Up to 2,000 characters |
| `notes` | What the clone remembers, in your exact words, numbered from 1. | None. | Up to 200 notes; 1,000 characters each |
| `rules` | Who the clone ignores or soft-ignores. | Nobody. | Names up to 80 characters; levels `ignore`, `soft-ignore` |
| `allowed` | Who besides you may ask the clone for work. | Nobody but you. | Names up to 80 characters |
| `watched` | The channels the clone reads in full. | None. | Names up to 80 characters; format checked when saved |
| `repositories` | Your own folders the clone reads as they are, each with the remote its pull requests go to, and where its workers may merge. | None. | Format checked when saved |
| `connectors` | The connectors you added from the Catalogue, which Misha loads everywhere while they are added and nowhere once removed. | Handoff compaction. | Each one of `atlassian`, `aws`, `browser`, `compaction`, `figma`, `fireflies`, `google` |
| `programs` | The programs you added from the Catalogue for Extensions to check: `opencode`, shown as GPT, and `github`, the GitHub CLI. Adding one grants nothing and withholds nothing. | None, except `opencode` when the window creates the settings on OpenCode signed in to OpenAI. | Each one of `opencode`, `github` |
| `requireApproval` | Whether everything Misha would do in Slack, and new work a message would start, waits for your OK on Home. | On for a new account. Settings saved before approvals existed got it off; settings saved with the two earlier switches got it on if either was on. |  |
| `shouldShowUncheckedRequests` | Whether Home shows Misha's checks with Slack: each kind of request Misha sends that's unlike your Slack page's, and each kind your Slack page hasn't sent yet. For whoever maintains Misha. | Off. |  |
| `isSessionCatchUpOn` | Whether Misha may read your own Claude Code and OpenCode sessions on this Mac and keep short summaries of them ([Your coding sessions](#coding-sessions)). Turning it off deletes Misha's summary cache, not what OpenCode keeps of its summary runs. | Off, for a new account and for settings saved before it existed. |  |
| `compactAtTokens` | How many tokens the clone's session grows to before it is compacted. On OpenCode it must be below the model's input limit. | Empty, so 750000 tokens on Claude Code, and OpenCode's own threshold there. | Whole number; at least 1 token |
| `runtime` | The runtime the clone runs on. Switching to the other one starts a new session there; the settings, notes and routines stay. | Claude Code. | One of Claude Code, OpenCode |
| `models` | For each runtime, the model and effort the clone thinks with there, from the models that runtime offers. A change takes effect on the next message, in the same session. | Empty for each, so claude-opus-5-5 at high on Claude Code and openai/gpt-6-astra at medium on OpenCode. |  |

An empty **Limits** cell means no limit is documented for that field. `compactAtTokens` takes a positive whole number of tokens, or nothing for the runtime's default, which the table gives for each runtime; the window refuses anything else. On OpenCode a number must be below the selected model's input limit. No control changes `account` after the first save: [Where I answer as you](#where-i-answer) switches which account's settings Misha uses.

### Where each change is made {#surfaces}

Every change, in the columns [Common changes](#recipes) explains. The window and the setup tool are you at your own Mac. For what workers do with these permissions, see [Put Misha to work](/use/workflows).

| Change | In the window | In Slack | Setup tool |
| --- | --- | --- | --- |
| Answer in another Slack account instead, with that account's own settings. | Settings › Where I answer as you › **Answer here instead** (Then Close and reopen in the dialog it opens. An account with no settings gets a new clone's.) | None | None |
| The first save of the whole settings, for an account that has none. | Get started › Let me hear Slack (Once Misha can think and hear Slack, click the Slack account it should answer as, even when only one is listed. Misha creates the settings from that click.) | None | `misha_apply_setting` |
| Ignore or soft-ignore a person. | Settings › Who I ignore › **Ignore** (On someone Find someone in Slack found.)<br>Settings › Who I ignore › **Soft-ignore** (On someone Find someone in Slack found.) | `ignore @Max Becker`<br>You, in your self-DM<br>`soft-ignore @Max Becker`<br>You, in your self-DM | `misha_apply_setting` |
| Stop ignoring or soft-ignoring a person. | Settings › Who I ignore › **Stop ignoring** | `stop ignoring @Max Becker`<br>You, in your self-DM | `misha_apply_setting` |
| Let people ask the clone for work. | Settings › How I take work › Who may ask me for work › **Allow** (On someone Find someone in Slack found.) | `allow @Emma Lee @Max Becker`<br>You, in your self-DM | `misha_apply_setting` |
| Stop letting a person ask the clone for work. | Settings › How I take work › Who may ask me for work › **Stop allowing** | None | `misha_apply_setting` |
| Have the clone read channels in full. | Settings › How I take work › Channels I watch › **Watch** (On a channel Find a channel in Slack found.) | `watch #shop-backend`<br>You, in your self-DM | `misha_apply_setting` |
| Stop the clone reading a channel in full. | Settings › How I take work › Channels I watch › **Stop watching** | None | `misha_apply_setting` |
| Let Misha read your coding sessions, or refuse new catch-up calls and delete its cached summaries. OpenCode's saved summary runs stay. | Settings › How I take work › Your coding sessions › **Read your coding sessions** | None | `misha_apply_setting` |
| Let workers merge pull requests in a linked folder's remote, or stop them. | Settings › Repositories › **May merge** | `allow merging /Volumes/Code/shop-backend`<br>You, in your self-DM<br>`stop merging /Volumes/Code/shop-backend`<br>You, in your self-DM | `misha_apply_setting` |
| Link a folder of yours for the clone to read, with the remote its pull requests go to. | Settings › Repositories › **Add** (After writing the folder's full path and its remote, or picking the folder with **Choose folder…**, which fills the remote from git.)<br>Get started › Show me your code › **Add** (Once the settings exist; the same form as Settings.) | None | `misha_apply_setting` |
| Unlink a folder: the clone stops reading it, and the folder stays as it is. | Settings › Repositories › **Remove** | None | `misha_apply_setting` |
| Keep your words as the next note. | Settings › What I remember › **Remember** (After writing the note.) | `remember Releases go out on Tuesdays.`<br>You, in your self-DM | `misha_apply_setting` |
| Forget a note; the notes after it move up a number. | Settings › What I remember › **Forget** | None | `misha_apply_setting` |
| Start the clone's next message in a new session. | Settings › My conversation › **Start fresh…** (Then Start fresh in the dialog it opens.) | `start fresh`<br>You, in your self-DM | `misha_apply_setting` |
| Change the clone's icon. | Settings › How I look and sound › **Save icon** | None | `misha_apply_setting` |
| Post without the marker outside your self-DM, or mark posts again. | Settings › How I look and sound › Stealth mode › **Post without my marker** | None | `misha_apply_setting` |
| Change the clone's personality. | Settings › How I look and sound › **Save personality** | None | `misha_apply_setting` |
| Change your routines. | Settings › How I take work › **Save routines** | `set routines When someone asks for a fix, have a worker create or update its ticket with the steps and the affected service, fix it in its own worktree with a regression test, and open a pull request for my review.`<br>You, in your self-DM | `misha_apply_setting` |
| Add or remove a connector. | Extensions › Catalogue › **Add** or **Remove** (On each connector's card.) | None | `misha_apply_setting` |
| Add or remove GPT or the GitHub CLI for Extensions to check. | Extensions › Catalogue › **Add** or **Remove** | None | `misha_apply_setting` |
| Turn the approval switch on or off. | Settings › **Require my approval** | None | `misha_apply_setting` |
| Show Misha's checks with Slack on Home, or stop. | Settings › For whoever maintains me › **Show my checks with Slack** | None | `misha_apply_setting` |
| Change when the clone's session is compacted, or go back to the default. | Settings › My conversation › When I tidy my conversation › **Save** | None | `misha_apply_setting` |
| Switch the runtime the clone runs on, which starts a new session there. | Settings › What I think with › What I run on › **OpenCode** or **Claude Code** (Then Switch to it in the dialog it opens.) | `use claude code`<br>You, in your self-DM<br>`use opencode`<br>You, in your self-DM | `misha_apply_setting` |
| Change the selected runtime's model and effort, or go back to its default. | Settings › What I think with › **Save** (After picking a model and its effort from those it offers, or Default.) | None | `misha_apply_setting` |
| Show the settings; changes nothing. | None | `settings`<br>You, in your self-DM | `misha_apply_setting` |
| A colleague has the clone answer them only when they call it. | None | `soft-ignore me`<br>A colleague, in a one-to-one DM with you | None |
| A colleague has the clone treat them like everyone else again. | None | `:misha: stop ignoring me`<br>A colleague, in a one-to-one DM with you | None |
| Keep the clone from answering others in a thread or a DM conversation. | None | `:misha: hands off`<br>You, with the icon, in the conversation or thread it is for, not your self-DM | None |
| Let the clone answer others again where hands off kept it out. | None | `:misha: hands on`<br>You, with the icon, in the conversation or thread it is for, not your self-DM | None |
| Pause Misha. | Sidebar › **Pause Misha**<br>Settings › What I think with › **Pause Misha** | `pause`<br>You, in your self-DM | `misha_pause` |
| Resume Misha. | Sidebar › **Resume Misha**<br>Settings › What I think with › **Resume Misha**<br>Home › I'm paused. › **Resume** | `resume`<br>You, in your self-DM | `misha_resume` |

### Where I answer as you {#where-i-answer}

**Where I answer as you**, the first card on **Settings**, names the Slack workspace the clone answers in, such as "In Slack, in Shop. I answer in one place at a time." Misha answers as one Slack account at a time. Each account it has answered as keeps its own settings, notes, approvals and conversation, and none of one account's is used in another.

Under it, the card lists every other Slack account the extension reports, each with "I kept my settings for it." or "It starts with fresh settings.", and **Answer here instead**. Sign in to another workspace in the browser with the extension and it shows there. **Answer here instead** asks first, in "Answer in {name} instead?", and **Close and reopen in {name}** closes Misha and opens it again answering there. A fresh account starts as a new clone does: the default personality and Routines, no notes or folders, and **Require my approval** on. In the account it leaves, Misha cancels the reply it is writing and tries to stop its workers. A message already handed over, or something you approved, may still go out before it closes; a worker it couldn't stop may keep running and acting as the old account after the switch. While Misha answers elsewhere, what reaches that account isn't answered, then or after you switch back. When Misha reopens, Home reports whether the switch worked and whether its workers stopped, naming individual runs when it can. There is no Slack command or setup tool for this.

### What I think with {#what-i-think-with}

**What I think with** keeps a model and effort for each runtime, Claude Code and OpenCode, and the table under [What each setting holds](#fields) gives the **Default** for each. A change of model or effort counts from the next message, in the same conversation. Switching runtime starts a new conversation, keeps your settings, notes and Routines, and finds the model you left on the other runtime when you switch back. The window and the setup tool accept only a model and effort the runtime lists, and refuse any other rather than substituting one. There is no self-DM command for the model, only the two commands that switch runtime, in the table just above. When the runtime can't list its models, the card says why and offers **Try again**. **Pause Misha** and **Resume Misha** sit on this card too, and while this Mac is set to sleep, a warning under them names its sleep setting: the clone is offline while the Mac sleeps.

### Require my approval {#approvals}

One switch, on for a new account, that holds things on Home under **Waiting for your OK** until you approve them: replies, reactions, files, edits, new DMs, the clone's notes to you (including the reaction that shows it's on something), messages the clone sends to another conversation, its workers' posts, and work a message would start. For work you see the worker's brief first; workers it starts after your OK don't ask again, and stopping it stops all of them.

Turning it on lets what is already on its way finish. Turning it off pre-approves new actions only: items already waiting still need your decision. Approving and declining happen on Home only; there is no Slack command for them. [How Misha works](/understand/how-it-works#approvals) explains how the app enforces them.

### Your coding sessions {#coding-sessions}

**Your coding sessions**, the last card under How I take work, has one switch, **Read your coding sessions**, and it is off until you turn it on. A catch-up call made while the switch is off, by the clone or one of your own Claude Code or OpenCode sessions, is refused before reading your sessions, with a message that says how to turn it on; the agent is told to pass that to you rather than turn it on itself. The clone can make that call only on your own turns and for questions you ask it with `misha_ask`, and workers can't make it at all.

With it on, Misha reads your Claude Code and OpenCode sessions on this Mac when a call asks what you've been working on. Each conversation that is new or changed since its last summary goes, with known token shapes and marked private-key blocks redacted but without a check against stored credential values, to a model run that writes a short summary: Claude Haiku through your Claude Code sign-in when the call comes from Claude Code, `openai/gpt-6-astra` through your OpenCode when it comes from OpenCode. Misha keeps the summaries on this Mac, readable only by your user account, so it doesn't summarise a session again until it changes. Misha's own sessions and its workers' are left out.

Turning it off refuses new catch-up calls and deletes Misha's summary cache; a call already running can continue reading and sending conversations, but can't add a summary to Misha's cache while the switch stays off. OpenCode keeps the conversations and summaries of its summary runs in its own session history, and they stay there. There is no Slack command for it. [Privacy and security](/privacy#session-catch-up) says what goes where and where the summaries are kept.

### Linked folders {#linked-folders}

A repository link is the full path to a real top-level git folder, not a symlink, a subfolder or a shallow clone. Its remote is `host/owner/name`, not a remote's name such as `origin`, and must match the fetch and push addresses of one of the folder's git remotes. Leave it empty only for a repository with no remote. A remote can be linked once, and **May merge** needs one. **Choose folder…** opens the Mac's folder dialog and reads the folder's remotes from git: one remote fills the field, several offer **Pick its remote**, and a folder with no remote or one that isn't a git repository says so. Misha's own data folder can't overlap a linked folder. Workers open pull requests with the GitHub CLI, so it needs to be installed and signed in; add it from the **Catalogue** and Extensions checks both for you.

## When a change takes effect {#when-changes-apply}

The icon, ignore, soft-ignore, watch and hands off decide which new Slack messages reach the clone from the moment they are saved. Watching doesn't reach back to earlier messages in the channel, while ignore, soft-ignore and hands off also drop what already waits, as their rows say.

The Settings page puts the timing in one line: most changes count from the clone's next message, the approval switch from the next thing it starts or sends, and a switch for Home as soon as it saves. The rest reaches the clone on its next turn. Stealth mode counts for what goes out next: anything already on its way or waiting for your OK goes out as it was. Session catch-up checks the switch at the start of each call and before saving a summary to Misha's cache: turning it off refuses new calls, and a call already running can continue reading and sending conversations, but can't add a summary to Misha's cache while the switch stays off. A change to what it is told about you (personality, Routines, notes, who it ignores, who may ask for work, watched channels, where workers merge, stealth mode, start fresh, switching runtime) also drops an answer it was writing, and the message is answered again under the new settings.

A change to who may ask for work or where workers merge doesn't reach into work already started. After **Stop allowing**, the clone's next turns can't start workers for that person, including a turn that handles a report on their earlier work. A turn already running when you save keeps the permissions it started with and may still start a worker, and a running worker keeps running. **May merge** is an instruction, not a lock: Misha tells the clone where merging is allowed on each turn, the clone passes it on when it briefs a worker, and nothing in the app blocks a merge. A worker briefed before you turned merging off isn't told again.

Connectors are different: removing one refuses its next tool call, even in work already running. A call already admitted is not undone. Restart open agent sessions for the full change to their tools, skills and hooks.

To stop new work at once, [pause Misha](/operate/manage): no worker starts on the clone's work while Misha is paused, and it tries to stop the running ones. Workers you start from your own agent sessions are not affected, and keep every Misha tool.

## Revision conflicts {#revision-conflicts}

The window and the setup tool make each change against the settings they last loaded. If a Slack command or the setup tool changed them in between, the change is refused and nothing is saved. The window says so, shows the current settings and keeps what you typed. This stops a change acting on something you didn't see, such as forgetting note 3 after an earlier note went and the rest moved up. Slack commands apply to the settings as they are when Misha handles them.

## Notes, history and starting fresh {#notes-history-start-fresh}

Notes are settings: your exact words, numbered, given to the clone as standing context. **Remember** or `remember` adds one; only **Forget** in the window, or the setup tool, removes one.

History is the clone's one session in the runtime you chose. Every conversation shares it, rather than each conversation or thread having its own, so the session remembers them all. Claude Code or OpenCode keeps its record on your Mac. At `compactAtTokens` the session is compacted and the clone is given your settings again. For each conversation and thread, Misha records the session it answers in and how far the clone has read there. With no reading record for a conversation, Misha requests one Slack page: up to 50 recent top-level messages, or up to 200 thread messages starting with the first. The clone sees up to 60 of the newest context messages after filtering, plus the messages it is answering ([what it reads](/privacy#data-flows)). That page can include messages from before this install. When cleanup removes the record, the clone next reads the conversation that way again, and the session and its transcript stay:

| Record | Deleted after |
| --- | --- |
| Which session a conversation continues, counted from its last use. The runtime's own record of the session is not part of this. | 14 days |

Start fresh replaces the shared session for every conversation at once, and so does switching to another runtime. Both keep your settings, notes and the old transcript, so they delete no history. [Privacy and security](/privacy) covers what is stored where.

## Hands off {#hands-off}

`hands off` applies to one conversation and thread, as its row says: there is no channel-wide or DM-wide version. It isn't a setting, so neither the window nor the `settings` answer lists it. It ends with `hands on` in the same place, or when Misha's regular cleanup removes it:

| Record | Deleted after |
| --- | --- |
| The threads and DMs you told the clone hands off, counted from when you said it. | 14 days |

## Setup command {#setup-command}

| Harness | Command |
| --- | --- |
| Claude Code | `/misha-core:misha-setup` |
| OpenCode | `/misha-core/misha-setup` |

It walks you through setup and can make any change with an [MCP tool](/reference/tools), as the [table above](#surfaces) shows. Claude Code and OpenCode can both run it, and it creates the settings with the runtime Misha found, asking which one when it found both. Choose the clone's runtime later on **Settings › What I think with**.

## What Extensions checks {#detection}

**Extensions** has two sections. **What I can't run without** ("Without these I answer no one.") is the same list Get started checks:

| Item | Ready shows | What Extensions says when ready | Actions |
| --- | --- | --- | --- |
| The runtime the clone runs on (before there are settings, the one Misha found or you picked on Get started, Claude Code when it found neither) | Signed in, or Ready when its model needs no sign-in of its own | Claude Code: "Signed in. I answer and run workers on your own Claude plan." OpenCode: "Signed in for the model I think with." With no sign-in needed: "Runs {model}, the model I think with, without a sign-in." Once there are settings, the card also says "You choose what I think with in Settings." | Sign in to Claude or Sign in to OpenCode<br>[Get Claude Code](https://claude.com/product/claude-code) or [Get OpenCode](https://opencode.ai/) |
| git | Found | "On this Mac. My workers commit as {name}, {email}." | None |
| Browser extension | Running | "Running in your browser. It reads Slack for me and posts what I write." | Show the extension<br>Install the helper, while the extension is silent and its helper is missing |
| Slack | Signed in | "Signed in to {workspace}. That's where I answer as you." | Open Slack |

**Added tools** ("What you added from the catalogue, and what I added while setting myself up. I check each one and tell you when it needs you.") has a card for each connector and program added, from the **Catalogue** or by Misha while it set itself up. Adding a program "only asks me to check it; it works either way."

| Item | What the Catalogue says | Ready shows | Actions |
| --- | --- | --- | --- |
| GPT | "GPT for my workers, through your OpenCode and its OpenAI sign-in." | Signed in: "OpenCode is signed in to OpenAI. My workers reach GPT through it." | Sign in to OpenAI<br>[Get OpenCode](https://opencode.ai/) |
| GitHub CLI | "I clone and open pull requests with it." | Signed in | Sign in to GitHub<br>[Get the GitHub CLI](https://cli.github.com/) |
| Jira and Confluence | "Your tickets and pages." | Works | Sign in to Jira and Confluence |
| Google Workspace | "Your Docs and Sheets." | Works | Sign in to Google Workspace |
| Figma | "Your design files, read only. Figma gives you a key, and you paste it into OpenCode, never into me." | Works | Connect Figma |
| Fireflies | "Your meeting notes. Fireflies gives you a key, and you paste it into OpenCode, never into me." | Works | Connect Fireflies |
| AWS | "Logs in your AWS accounts." | Works, also with no AWS session: "Nothing to sign in to yet: if AWS needs a sign-in the next time I work with it, I'll ask you then." | Sign in to AWS, while a session needs it<br>Get the AWS CLI |
| Browser control | "Your browser's tabs, and the Mac's mouse, keyboard and screen." | Works | None |
| Handoff compaction | "Writes a handoff when your Claude Code and OpenCode sessions compact, and resumes from it." | Works | None |

A connector's sign-in opens in your browser, and the page says "Opened {name}'s sign-in in your browser: approve it there." only once the browser has opened; a sign-in that can't start says why on the card you pressed. Extensions checks again every 3 seconds for two minutes after a sign-in starts. **Open at login** is the menu bar's checkbox, and the sleep warning is on Settings, under **Pause Misha**. When an item isn't ready, see [Troubleshooting](/operate/troubleshooting).

AWS signs in per session. While Misha holds no AWS session, before its first AWS work or after the last session ended, there is nothing to sign in to: the card shows **Works** with "Nothing to sign in to yet: if AWS needs a sign-in the next time I work with it, I'll ask you then." and no sign-in button. When that work needs a sign-in, the card and Home ask for it at Misha's next check. Without the AWS CLI the card shows **Not installed** and **Get the AWS CLI**.
