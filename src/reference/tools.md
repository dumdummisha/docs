---
title: MCP tools
description: "The tools Misha gives your own Claude Code and OpenCode sessions to check, configure and pause it: what each takes and answers, every settings change and the revision rule."
prev: false
next: false
---

# MCP tools

Misha registers one MCP server, `misha`, in your own Claude Code (user scope) and OpenCode. Its tools let you, or an agent in one of your sessions, check Misha, change its settings and pause it without opening the window. Every tool talks to the running Misha app, so a change made here has the same effect as the same change in the window or your self-DM, and each tool says so when the app isn't running. A Claude Code or OpenCode session started before Misha first ran lists the tools only after you restart it.

In Claude Code the tools are named `mcp__misha__<tool>`, in OpenCode just `<tool>`. The setup command, `/misha-core:misha-setup` in Claude Code and `/misha-core/misha-setup` in OpenCode, walks through setup with these same tools. No clone turn lists them and no worker profile grants them: they are for your own sessions.

The `misha` server also serves your Slack tools, worker tools, `sessions_catch_up` for [session catch-up](/privacy#session-catch-up) and the connectors you added. This page covers the tools that check and configure Misha, and the Slack tools that [read a message's attachments](#slack-attachments) and [send the clone's own message](#slack-send-text).

## The tools {#tools}

| Tool | What it does | Input |
| --- | --- | --- |
| `misha_status` | Misha's state: version, whether it is paused, open at login, the runtime the clone runs on with its model and sign-in, why the clone isn't running, the programs it found, the harnesses misha-core is installed in, the Slack accounts the browser extension reports (each with its `accountId`) and whether each account hears Slack. | None |
| `misha_read_settings` | Your settings, the fields [Settings and commands](/reference/settings#fields) describes, with the `revision` a change is made against. | None |
| `misha_apply_setting` | Makes one settings change, or creates the settings once. Answers the settings before and after, or why the change was refused. | `mutation`, `expectedRevision` ([below](#apply-setting)) |
| `misha_read_self_conversation` | The id of your self-DM for one signed-in Slack account, which creating the settings needs. | `accountId`, as `misha_status` names it: `slack:<team>:<user>` |
| `misha_setup_probe` | What this Mac has, per capability: `ready`, `action-needed` or `undetermined`, each with a detail. It reads status only, never a credential. | `capabilities`: one or more of `claude-code`, `opencode`, `git`, `github`, `browser-extension`, `native-host`, `slack`, `clone-settings`, `always-on`, `connectors`, each once |
| `misha_activity` | What the clone is answering now, the workers still running (without their prompts), its latest 30 posts and outcomes, and whether Claude is out of usage or signed out. | None |
| `misha_pause` | Pauses Misha: the clone stops replies, reactions and new work except answers to your self-DM commands, ordinary messages it processes meanwhile aren't queued for later, and Misha tries to stop the clone's workers. Your own sessions and their workers keep going. | None |
| `misha_resume` | Resumes Misha: it answers ordinary messages again and continues what was queued before the pause. | None |
| `misha_set_open_at_login` | Turns opening the Misha app at login on or off. | `isOn` |
| `misha_ask` | Asks the clone a question, such as what it did today. The clone answers from its own memory with tools that only look, and starts no work: ask for work in your self-DM. It can take minutes. | `question`, up to 4,000 characters |

[Control and maintain Misha](/operate/manage#pause) explains what a pause stops.

## Changing settings {#apply-setting}

`misha_apply_setting` takes one `mutation`, named by its `type`, and `expectedRevision`: the `revision` of the settings you last read, from `misha_read_settings` or from the settings the last change answered with. When the settings changed since (you changed them in the window or your self-DM), the change is refused with the settings as they are now, so you can check the change still fits and send it again with the new revision. This stops a change acting on something you didn't see, such as forgetting note 3 after the notes moved up. `expectedRevision` is `null` only for `create`.

A change takes effect as the same change in the window does ([When a change takes effect](/reference/settings#when-changes-apply)). A change the settings can't hold, such as a folder that fails its check, is refused whole and nothing is saved.

| `type` | Fields | What it changes |
| --- | --- | --- |
| `create` | `document`: the whole settings | Creates the settings for an account that has none. Get started does this for you. |
| `set-icon` | `icon` | The clone's emoji. |
| `set-personality` | `personality` | How the clone sounds. |
| `set-routines` | `routines` | Your routines, replaced whole. |
| `allow` | `people`: each `personId` and `name` | Lets people ask the clone for work. |
| `disallow` | `personId` | Stops letting a person ask for work. |
| `watch` | `channels`: each `conversation` and `name` (or `null`) | Has the clone read channels in full. |
| `unwatch` | `conversation` | Stops the clone reading a channel in full. |
| `set-rule` | `personId`, `name`, `level`: `ignore` or `soft-ignore` | Ignores or soft-ignores a person. |
| `remove-rule` | `personId` | Stops ignoring or soft-ignoring a person. |
| `add-repository` | `path`, `remote` (`host/owner/name`, or `null` for none), `canMerge` | Links a folder of yours. Misha checks the folder and its remote first ([Linked folders](/reference/settings#linked-folders)). |
| `remove-repository` | `path` | Unlinks a folder; the folder stays as it is. |
| `set-merging` | `path`, `canMerge` | Lets workers merge pull requests in a linked folder's remote, or tells them not to. An instruction to the clone, not a lock ([When a change takes effect](/reference/settings#when-changes-apply)). |
| `remember` | `text` | Keeps your words as the next note. |
| `forget` | `number` | Forgets a note; the notes after it move up a number. |
| `start-fresh` | None | The clone's next message starts a new session. |
| `set-runtime` | `runtime`: `claude-code` or `opencode` | Switches the runtime the clone runs on, which starts a new session there. |
| `set-model` | `runtime`, `choice`: `model` and `effort` (or `null`), or `null` for the default | The model and effort the clone thinks with on that runtime. |
| `set-compact-at-tokens` | `compactAtTokens`, or `null` for the default | When the clone's session is compacted. |
| `set-approval` | `isRequired` | Turns **Require my approval** on or off. It counts from the next thing Misha starts or sends. |
| `set-connector` | `connector`, `isOn` | Adds or removes a connector, as **Add** and **Remove** in the Catalogue do. |
| `set-program` | `program`: `opencode` (GPT) or `github`, `isOn` | Adds or removes a program for Extensions to check. It grants nothing. |
| `set-unchecked-requests` | `isShown` | Whether Home shows Misha's checks with Slack, **Show my checks with Slack** in the window. |
| `set-stealth` | `isOn` | Whether the clone's and its workers' posts outside your self-DM go without the marker, **Post without my marker** in the window. |
| `set-session-catch-up` | `isOn` | Whether Misha may read your own Claude Code and OpenCode sessions and keep summaries of them, **Read your coding sessions** in the window ([Your coding sessions](/reference/settings#coding-sessions)). Turning it off deletes Misha's summary cache, not what OpenCode keeps of its summary runs. |
| `describe` | None | Changes nothing. |

People and channels are named by their Slack ids, which your Slack tools in the same session can find. The colleagues' commands, `hands off`, `hands on`, `pause` and `resume` aren't settings changes here: pause with `misha_pause` and `misha_resume`, and send the others in Slack.

## Examples {#examples}

Each example is a made-up call an agent in your own Claude Code makes after reading the settings at revision 41. In practice you ask in plain words, such as "link my shop-backend folder for Misha", and the agent makes the call.

Link a folder, with the remote its pull requests go to:

```json
{
  "mutation": {
    "type": "add-repository",
    "path": "/Volumes/Code/shop-backend",
    "remote": "github.com/shop/shop-backend",
    "canMerge": false
  },
  "expectedRevision": 41
}
```

Have the clone read #shop-backend in full:

```json
{
  "mutation": { "type": "watch", "channels": [{ "conversation": "CSHOPBACKEND", "name": "shop-backend" }] },
  "expectedRevision": 41
}
```

Switch the clone to OpenCode:

```json
{ "mutation": { "type": "set-runtime", "runtime": "opencode" }, "expectedRevision": 41 }
```

Pause Misha: call `misha_pause` with no input. It answers "Misha is paused: until it resumes, the clone only answers the owner's self-DM commands, and Misha tries to stop its workers; your own sessions' Misha tools and workers keep working."

## Reading a Slack message's attachments {#slack-attachments}

Three Slack tools read what is attached to a message, through your Slack tab and with your Slack account's reach: a read names the conversation and the message, and nothing checks that whoever asked belongs to that conversation. A listing of a message names, for each attachment, the tool that reads it.

| Tool | What it does |
| --- | --- |
| `slack_read_message_image` | Reads an image: a separate model call answers a question about it ([what that call sends where](/privacy#data-flows)). |
| `slack_read_message_video` | Reads a video, such as a screen recording: it samples up to 100 frames across it and has a vision model describe them in one call. It reads no audio, refuses a video longer than 100 seconds, and needs `ffmpeg` and `ffprobe` on the Mac. It refuses any file that isn't a video before downloading it. |
| `slack_read_message_file` | Fetches any other file, such as a PDF, text, code or an archive, into a folder, and answers with its path, name, type and size, never its text: the agent opens the path with its own file tools. Before downloading, it refuses every video and an image of a type the image read takes. The file is named by its Slack id, never by the name Slack shows. |

Every attachment read downloads through Misha Browser, which stops a download at 262,144,000 bytes (250 MiB). A file Slack states as larger is refused before its download starts, with both sizes in the refusal. One that turns out larger while it downloads is stopped at the limit, also with both numbers, and no partial file is returned.

When a fetched file is UTF-8 text with a line longer than 2,000 characters, `slack_read_message_file` also writes a reading copy beside it: the same text with its long lines broken, because file readers cut long lines. The answer names both paths. A line break in the copy may not be in the file.

Where a fetched file goes, and who removes it:

- **On a clone turn that answers Slack**, into a folder of that answering attempt under `~/.misha/clone/scratch/slack-files`, which only that attempt's turns may read and attach from. Misha tries to remove the folder when the attempt ends, whether it succeeded or failed, and a retry gets a new folder. A killed run or a failed removal can leave the folder behind; the next clone run tries to clear the scratch folder before it answers again, and again when it ends.
- **On a `misha_ask` turn** the file read refuses: "slack_read_message_file reads no file on this turn: it has no folder for one. Images (slack_read_message_image) and videos (slack_read_message_video) still read here."
- **For a worker or your own session**, into the folder its `outDir` names, relative to its working folder or absolute. Workers are instructed to use their own work area, but the tool doesn't enforce that. Misha doesn't schedule these files for deletion: they are the worker's or yours to clean up.

Each read makes a folder of its own inside that folder, so reading the same file again gives a new copy, and a read never replaces or removes a file it didn't write. A failure, or a stop the read sees before it publishes its files, makes the read try to remove its folder; a stop that comes after that check doesn't undo the read. A killed read or a failed removal can leave the folder empty, with incomplete files named `.<name>.partial`, with completed files, or with both, so a completed file name alone doesn't prove the tool returned an answer.

Removing the files removes their bytes, not what was read from them: what a clone turn read stays in the clone's session with its runtime, as everything a turn reads does ([what is stored](/privacy#other-records)). Claude Code may also keep a large tool output of a turn in its own project folder, which Misha doesn't remove.

Who can use them:

| Agent | Slack tools |
| --- | --- |
| The clone | Slack's reads, these three included, on every turn, except that the file read refuses on a `misha_ask` turn. On a turn from you or someone you allow to ask for work, also `slack_send_text` ([below](#slack-send-text)). |
| Workers with the researcher, implementer or reviewer profile | `slack_get_message_context`, `slack_get_thread` and the three attachment reads, so a worker can read its source message and that message's attachments itself. They have no send, and can't open a DM from a person's member id. |
| Workers with the orchestrator profile | Every Slack tool, including the send a worker posts with. |
| Your own Claude Code and OpenCode sessions | Every Slack tool the `misha` server serves. |

When a read refuses an attachment, the clone is told to tell whoever asked that it couldn't read it, with a reason they can use that gives nothing away, such as that it is too large or of a kind it can't read, and never a tool, an account or a path. When the reason is access, such as a sign-in or a permission, it says only that it can't get the needed access right now, and gives you the detail.

## The clone's own Slack message {#slack-send-text}

On a work turn for you or someone you allow to ask for work, `slack_send_text` lets the clone send one text message per destination and thread, including a DM it opens for the send, but never to the conversation and thread that turn's reply answers. The message is marked and rendered like the clone's replies, and waits for your OK while **Require my approval** is on. It carries no file or image; those go through a worker.

A second send to the same place, including the same send of a turn that runs again, answers with the earlier outcome and sends nothing new. If that leaves another request for a message there unsent, the clone is instructed to say so and that it needs asking again once the current messages are answered. It is also instructed to say whose words it passes on, and to report exactly what the tool answered: sent, waiting for your OK, refused and why, or that it may or may not have gone out.
