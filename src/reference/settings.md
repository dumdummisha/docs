---
title: Settings
description: "Look up a setting by its name in Misha, check its default and find out when a change takes effect."
prev: false
next: false
outline: [2, 3]
---

# Settings

Open **Settings** in Misha's window. Switches and selections save immediately. For text, use the Save button beside the field. For a list, choose **Add**. If Misha refuses a change, it keeps the old value and tells you why.

Slack messages and terminal commands can't change these settings. The menu bar also offers **Open at login** and [Pause Misha](/operate/manage#pause).

**Contact my maker** opens a blank email addressed to Michal. Misha doesn't include Slack messages or send the email.

## For every project

### Your AI {#your-ai}

Choose one **AI app** during setup. **Answering** controls the clone's replies. **Workers** sets the default for jobs the clone starts. Each app remembers both choices when you switch.

| App | Answering default | Workers default |
| --- | --- | --- |
| Claude Code | App default | Newest versioned Opus, high effort if supported |
| OpenCode | GPT-6 Astra if listed (medium if supported), otherwise the app default | GPT-6 Astra at high if available |
| Codex | App default | App default |
| Antigravity | App default | Newest versioned Opus, high effort if supported |

Misha uses each role's own model list. If there's no matching default and you haven't saved a choice, pick one. **Workers** won't borrow the answering model. Even an existing [Start work card](/operate/troubleshooting#worker-model) needs a saved worker model. Once set, your request or a workflow can name a different model in that app for one job.

**Model** is called **Base model** on Antigravity. Pick from the list your app supplies. If the list is unavailable, you can keep your saved choice or clear its effort, but you can't select a new model.

**Effort** is called **Reasoning effort** on Codex and **Thinking level** on Antigravity. On OpenCode, type a supported effort and click **Save effort**. The field appears if the model offers effort levels or you've saved one.

Changing models keeps the current effort if the new model supports it. Otherwise Misha uses the new model's default. Leave effort blank to use the listed default. If there isn't one, Misha sends no effort and each continuing conversation keeps its previous level.

### Approval and marking {#approvals}

| Setting | Starts at | Effect |
| --- | --- | --- |
| Require my approval | On | Holds the clone's Slack posts, edits, reactions, files and worker starts on [Home](/use/home#approvals). Skips the automatic looking and asleep reactions. |
| Marker | `:misha:` | Starts clone messages and calls the clone when you include it outside your DM with yourself. Enter at least one non-space character and click **Save marker**. |
| Stealth: no marker, no italics | Off | Removes both from outgoing clone messages except in your DM with yourself. You still use the marker to call the clone. |

Approval doesn't cover reads or commands a worker runs after it starts. Turning approval off leaves existing cards in place. A message you ask the clone to send to another conversation from your DM with yourself always needs approval.

### This Mac {#this-mac}

| Setting | Starts at | Effect |
| --- | --- | --- |
| Open at login | Off on a new setup | Opens Misha when you log in. The switch reflects the login item state macOS reports. You may need to allow it in **System Settings › General › Login Items**. |
| Notify me when a decision needs your OK or I couldn't answer | Off | Enables [decision, failure and Slack connection alerts](/use/home#notifications). Home offers this once after the first result in Recently. |
| Read my coding sessions | Off | Lets the clone summarise Claude Code and OpenCode sessions on this Mac on your own requests. [Providers and summary cache](/privacy#session-catch-up) |

## How I work

Select a workflow or a trait version to preview it. Choose **Edit** to see the Markdown source. **Cancel** discards your edits and returns to the saved preview.

You can use Markdown in **What to do** and in the wording of a trait. The preview formats headings, lists, bold and italic text, inline code and code blocks. It shows link addresses as text you can copy. It doesn't load images or run HTML. **When** is plain text.

### Personality {#personality}

| Trait | Starting instructions |
| --- | --- |
| Tone | Warm and direct. Lead with the answer. |
| Humor | A dry joke when it fits, never at someone’s expense. |
| Celebrations | A little cheer for big wins. Keep everyday updates simple. |
| Writing style | Short replies and bullets for longer updates. |

You can edit these traits and add your own. Misha gives your saved wording priority over the starting instructions. A project uses one version of each trait: its assigned version if it has one, otherwise the default. A custom trait with no default applies only to the projects you select. Editing a shared version changes it for every project that uses it. [Example wording](/use/make-it-yours#personality)

### Workflows {#workflows}

New setups have no saved workflows. **Use this example** opens an editable draft. The diagram describes the original example and disappears if you change either field. **Start blank** opens an empty draft.

Enter the kind of request in **When** and your instructions in **What to do**. Both are required for new workflows. With only General, a new workflow belongs to General alone. After you add a project, edit the workflow and choose **All projects** under **Use in** to share it with current and future projects.

Misha uses [workflows](/use/workflows) as guidance. They don't grant access or enforce review, merge or deployment restrictions.

### Updating from an earlier version

Updating from 0.4.0, 0.4.1 or 0.4.2 to 0.4.3 keeps your saved instructions. On Claude Code, OpenCode and Antigravity it keeps your conversations too. On Codex, each project starts a new conversation once: Codex keeps the instructions a conversation began with, and this version changes the clone's.

If you're upgrading from 0.2 or 0.3, Misha starts fresh AI conversations once. Your notes stay. Each project's previous Personality text appears under **Earlier voice**. Its saved Routines text becomes one workflow for that project. You can leave **When** empty on that workflow to keep the instructions in effect for every request. Empty fields don't create entries.

## Projects

**New project** creates “New project”, then “New project 2” and so on. It copies General's ignore list and notes once. It uses default traits and all-project workflows. Channels, people and folders start empty. [How projects handle Slack messages](/use/projects)

### Project name {#name}

Click the title, edit it and choose **Save name** or **Cancel**. Misha trims spaces from the ends. Names must be nonempty and unique, ignoring case. General is reserved and can't be renamed.

### Channels {#channels}

**Add a channel** accepts a nonblank Slack channel name. Misha ignores case and a leading `#` when checking for duplicates. Each channel belongs to one project. Unlisted channels use General.

**Answer without a mention** starts off. Turning it on lets Misha consider messages outside mentions and threads you're in. The project's people and ignore lists still apply. Moving a channel keeps the switch as it was unless you change it in the move dialog.

### People {#people}

**Add a person** takes a Slack name. Blank names and duplicates within a list are refused. Misha matches usernames, real names and display names, ignoring case and a leading `@`. A name can match [more than one account](/security#residual-risks).

**Can start work** starts off. Turn it on separately in each project where that person may request workers. In a named project, adding or removing someone shows where their DMs go. General's list can make a DM eligible but doesn't decide [where it goes](/use/projects#routing).

### Folders {#folders}

**Add folders** accepts one or more readable folders. Drag them in or select them together. Misha needs absolute paths and resolves symlinks. If any entry is invalid, repeated or already in this project, it adds none. You can link the same folder in different projects. **Remove** only unlinks it.

**May merge** starts off. It tells workers where they may merge pull requests. It doesn't restrict Git or file access.

### Who I ignore {#ignore}

**Add a person** uses the same [name rules](#people) as People. General starts empty. **When I answer** defaults to **Never answer**. The alternative, **Only when they use my emoji**, requires your marker as well as an otherwise eligible message. **Remove** lifts only that restriction.

### What I remember {#notes}

**Add a note** trims surrounding spaces and refuses an empty note. There's no length or count limit. General starts empty. Notes appear in the order you added them. Edit a numbered note and choose **Save** or **Cancel**, or forget it.

### Our conversation {#conversation}

**Start a fresh Shop conversation in Claude Code** names the project and app you're using. It clears that conversation link and what the clone kept for the project, keeping settings, notes, Recently and the app's transcript. You need a selected app. If you switched apps while the page was open, Misha refuses the reset.

### Delete project {#delete}

**Delete project** removes its lists, folder links, instructions, notes and conversations. General can't be deleted. [Check who will get answers afterwards](/use/projects#manage). If there are [pending decisions or jobs](/operate/troubleshooting#project-delete), finish them first.

## When a change takes effect {#when-changes-apply}

| Setting | First affected action |
| --- | --- |
| Channels, People, Answer without a mention, Who I ignore, Marker as a trigger | The next incoming message. Misha also rechecks queued messages when their turn starts. |
| App, models, effort, personality, workflows, notes, Can start work, folders, May merge, outgoing marker and stealth | The next attempt, including a retry. A worker start already waiting keeps its original brief and model choices. |
| Require my approval | The next Slack write or worker start, even in the middle of a turn. |
| Read my coding sessions | The next request to read sessions. |
| Start a fresh conversation | The next attempt in that project. |
| Notifications, Open at login | Immediately, subject to macOS permissions. |
| Delete project | Immediately after a successful deletion. |

Changing permissions won't stop a running worker. To interrupt it, [pause Misha](/operate/manage#pause).
