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

## For every project

### Your AI {#your-ai}

Choose one **AI app** during setup. **Answering** controls the clone's replies. **Workers** sets the default for jobs the clone starts. Each app remembers both choices when you switch.

| App | Answering default | Workers default |
| --- | --- | --- |
| Claude Code | App default | Newest versioned Opus, high effort if supported |
| OpenCode | GPT-6 Astra if listed (medium if supported), otherwise the app default | GPT-6 Astra at high if available |
| Codex | App default | App default |
| Antigravity | App default | Newest versioned Opus, high effort if supported |

Misha uses each role's own model list. If there's no matching default and you haven't saved a choice, pick one. **Workers** won't borrow the answering model. Even an existing [Start work card](/operate/troubleshooting#worker-model) needs a saved worker model. Once set, your request or a routine can name a different model in that app for one job.

**Model** is called **Base model** on Antigravity. Pick from the list your app supplies. If the list is unavailable, you can keep your saved choice or clear its effort, but you can't select a new model.

**Effort** is called **Reasoning effort** on Codex and **Thinking level** on Antigravity. On OpenCode, type a supported effort and click **Save effort**. The field appears if the model offers effort levels or you've saved one.

Changing models keeps the current effort if the new model supports it. Otherwise Misha uses the new model's default. Leave effort blank to use the listed default. If there isn't one, Misha sends no effort and each continuing conversation keeps its previous level.

### Approval and voice {#approvals}

| Setting | Starts at | Effect |
| --- | --- | --- |
| Require my approval | On | Holds the clone's Slack posts, edits, reactions, files and worker starts on [Home](/use/home#approvals). Skips the automatic looking reaction. |
| Marker | `:misha:` | Starts clone messages and calls the clone when you include it outside your DM with yourself. Enter at least one non-space character and click **Save marker**. |
| Stealth: no marker, no italics | Off | Removes both from outgoing clone messages except in your DM with yourself. You still use the marker to call the clone. |

Approval doesn't cover reads or commands a worker runs after it starts. Turning approval off leaves existing cards in place. A message you ask the clone to send to another conversation from your DM with yourself always needs approval.

### This Mac {#this-mac}

| Setting | Starts at | Effect |
| --- | --- | --- |
| Open at login | Off on a new setup | Opens Misha when you log in. The switch reflects the login item state macOS reports. You may need to allow it in **System Settings › General › Login Items**. |
| Notify me when a decision needs your OK or I couldn't answer | Off | Enables [decision, failure and Slack connection alerts](/use/home#notifications). Home offers this once after the first result in Recently. |
| Read my coding sessions | Off | Lets the clone summarise Claude Code and OpenCode sessions on this Mac on your own requests. [Providers and summary cache](/privacy#session-catch-up) |

## Projects

**New project** creates “New project”, then “New project 2” and so on. It copies General's personality, routines, ignore list and notes once. Channels, people and folders start empty. [How projects handle Slack messages](/use/projects)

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

### How I sound here {#personality}

**Personality** accepts text of any length, including an empty field. Choose **Save personality**. General initially allows a short, dry joke about the situation or the clone itself when someone is teasing it. It asks for patient replies when someone needs help. [Example wording](/use/make-it-yours#personality)

### Routines {#routines}

**What I do on my own** accepts text of any length. Edit or clear it and click **Save routines**. General starts with these instructions:

- For an authorised code change in a linked repository, have a coordinating worker analyse the request, get the plan reviewed before coding and keep reviewing the pull request until a reviewer approves the final revision.
- For a bug report, have a researcher check runtime evidence without changing anything. Fix confirmed problems through that workflow and answer misunderstandings directly.
- Leave pull requests open unless **May merge** allows the merge and checks pass. If merging deploys to development, establish the destination and access, then verify the result. Report missing access. Leave merges that deploy to staging or production, and all releases, to the owner.
- Review dependency updates one at a time, including Dependabot, Renovate and security updates. Merge only where allowed and after checks pass. If an update could break something the code relies on, leave the decision to the owner.
- Give each review its own reviewer, using another provider's model when available in the same app. If the reviewer hits a usage limit, tell the requester and brief the owner about the reset time if known. Wait for a request to resume after the reset instead of switching models.
- For another person's repository, file a short ticket linked to the work and assign it to a known owner. Report the link or missing access. Get the other person's approval before changing their code.

Routines describe a [workflow](/use/workflows). They don't grant access or enforce review, merge or deployment restrictions.

### Who I ignore {#ignore}

**Add a person** uses the same [name rules](#people) as People. General starts empty. **When I answer** defaults to **Never answer**. The alternative, **Only when they use my emoji**, requires your marker as well as an otherwise eligible message. **Remove** lifts only that restriction.

### What I remember {#notes}

**Add a note** trims surrounding spaces and refuses an empty note. There's no length or count limit. General starts empty. Notes appear in the order you added them. Edit a numbered note and choose **Save** or **Cancel**, or forget it.

### Our conversation {#conversation}

**Start a fresh Shop conversation in Claude Code** names the project and app you're using. It clears that conversation link, keeping settings, notes, Recently and the app's transcript. You need a selected app. If you switched apps while the page was open, Misha refuses the reset.

### Delete project {#delete}

**Delete project** removes its lists, folder links, instructions, notes and conversations. General can't be deleted. [Check who will get answers afterwards](/use/projects#manage). If there are [pending decisions or jobs](/operate/troubleshooting#project-delete), finish them first.

## When a change takes effect {#when-changes-apply}

| Setting | First affected action |
| --- | --- |
| Channels, People, Answer without a mention, Who I ignore, Marker as a trigger | The next incoming message. Misha also rechecks queued messages when their turn starts. |
| App, models, effort, personality, routines, notes, Can start work, folders, May merge, outgoing marker and stealth | The next attempt, including a retry. A worker start already waiting keeps its original brief and model choices. |
| Require my approval | The next Slack write or worker start, even in the middle of a turn. |
| Read my coding sessions | The next request to read sessions. |
| Start a fresh conversation | The next attempt in that project. |
| Notifications, Open at login | Immediately, subject to macOS permissions. |
| Delete project | Immediately after a successful deletion. |

Changing permissions won't stop a running worker. To interrupt it, [pause Misha](/operate/manage#pause).
