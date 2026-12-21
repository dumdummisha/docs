---
title: Get started
description: "Install Misha, connect Slack and try a question in your DM with yourself. Read the draft on Home before you send it."
prev:
  text: Try it
  link: /start/try
next:
  text: Home
  link: /use/home
---

# Get started

You can try the first reply entirely in your Slack DM with yourself. Leave approvals on and skip the optional project. You won't need a code repository or a colleague to help you test.

## What you need {#requirements}

- A Mac with Apple silicon and an [invitation to the pilot](/start/try).
- Slack signed in on the web in Chrome 140 or later, or Brave. The Slack desktop app alone won't work.
- One AI app installed and signed in on this Mac: [Claude Code](https://claude.com/product/claude-code), [OpenCode](https://opencode.ai/), [Codex](https://developers.openai.com/codex) or [Antigravity](https://antigravity.google/). Check that you can run its command-line tool. Misha lets you finish setup even if you aren't signed in.

Using a work account? Check your company's rules first. Once setup finishes, [mentions and thread replies](/use/projects#general) can reach your AI provider even if you skip the project. Approvals control what Misha sends and starts, not what it reads.

## Download and install {#download}

If you used Misha 0.1, [uninstall it first](#from-misha-0-1).

1. Open the [Misha 0.2.1 prerelease](https://github.com/dumdummisha/desktop-downloads/releases/tag/v0.2.1). Under **Assets**, download `Misha-0.2.1-darwin-arm64.zip`. GitHub's **Latest** link skips prereleases.
2. Unzip it, move `Misha.app` to Applications and open it. This version doesn't ask for an invite key.
3. Look for Misha's face in the menu bar and **Your AI** in the window. If you see “I couldn't start”, [check the reason](/operate/troubleshooting#couldnt-start).

<details>
<summary>What does this install?</summary>

Misha keeps its settings, messages and worker records in `~/.misha/app`. It installs a browser helper in `~/.misha/browser-bridge` and registers it in the `NativeMessagingHosts` folder of each supported browser with a profile on this Mac. You add the extension yourself. Misha doesn't edit your AI app's configuration.

[See the files and permissions](/reference/permissions#native-host) or [remove Misha](/operate/manage#remove).

</details>

## Connect your accounts {#first-run}

If you quit halfway through, Misha remembers which step you reached.

### 1. Your AI {#your-ai}

Choose the app you just signed in to, for example **Use Claude Code**, then click **Continue**. You can switch later in **Settings › Your AI**.

<details>
<summary>See the four choices</summary>
<figure class="shot"><img class="shot__image" src="/captures/v2-first-run-your-ai.png" alt="Your AI with Claude Code chosen. Each app has an Install guide below its name." width="2200" height="1320" loading="lazy" decoding="async"></figure>
</details>

### 2. Browser {#browser}

<a id="hear-slack"></a>

In the browser you use for Slack, add [Misha Browser from the Chrome Web Store](https://chromewebstore.google.com/detail/nhedacaoeaehebjdjbppfhfcofmmijbn). The **Get the extension** button in this build opens the source on GitHub. You can skip the manual instructions there.

**Reload any Slack tabs you already had open.** Otherwise Misha can see your account but miss new messages. The Browser step closes automatically when the extension connects.

<details>
<summary>Stuck on Browser?</summary>
<figure class="shot"><img class="shot__image" src="/captures/v2-first-run-browser.png" alt="The Browser step waiting for Misha Browser to connect." width="2200" height="1132" loading="lazy" decoding="async"></figure>

If the window says it couldn't install the helper, fix the [helper problem](/operate/troubleshooting#extension), then quit and reopen Misha.

</details>

### 3. Slack {#slack}

Open your workspace in that browser. **Open Slack** uses your Mac's default browser, so open Slack yourself if you installed the extension in a different one.

Misha answers for one account. If it sees only one, it selects it automatically. If it sees several, click **Use this account** beside the one you want.

<details>
<summary>Two workspaces with the same name?</summary>

Compare the Workspace ID with the part after `app.slack.com/client/` in your browser. For the Member ID, open your Slack profile picture, then **Profile › ⋮ › Copy member ID**.

<figure class="shot"><img class="shot__image" src="/captures/v2-first-run-slack.png" alt="Open Slack appears while Misha waits for a signed-in tab." width="2200" height="744" loading="lazy" decoding="async"></figure>
<figure class="shot"><img class="shot__image" src="/captures/v2-first-run-slack-accounts.png" alt="Two Acme accounts distinguished by Workspace ID and Member ID." width="2200" height="1092" loading="lazy" decoding="async"></figure>
</details>

### 4. Project {#project}

Click **Skip and start** to use General. Only you can start work by default.

If you'd like to start with one team's channels, give the project a name like Shop, add its channels, people and folders, then click **Create Shop and start**. In those channels, only you and the people you list can get an answer. Other channels still use [General](/use/projects#general).

<details>
<summary>See an example project</summary>
<figure class="shot"><img class="shot__image" src="/captures/v2-first-run-project.png" alt="Shop with two channels, two people and two folders. Answer without a mention and Can start work are off." width="2200" height="3774" loading="lazy" decoding="async"><figcaption class="shot__caption">One exception to “everything else uses General”: a colleague's DM only reaches Misha if you list them. If Shop is their only named project, the DM goes to Shop.</figcaption></figure>
</details>

### Open Home {#welcome}

When Settings says “Setup is done”, click **Go to Home**. If you chose **Stay and explore**, use the Home button instead. The welcome appears only once.

<details>
<summary>Find the welcome in Settings</summary>
<figure class="shot"><img class="shot__image" src="/captures/v2-settings-welcome.png" alt="Settings immediately after setup, with Go to Home and Stay and explore." width="2200" height="1864" loading="lazy" decoding="async"></figure>
</details>

## Send yourself a question {#first-reply}

Wait for Home to say “I'm listening in Slack.” If it asks you to **Choose a model**, pick one under [Answering](/reference/settings#your-ai) first.

Open your direct message to yourself in Slack and type:

> I'm testing guest checkout. The order is $35 and I have a $20 gift card. How much should I pay by card?

Slack stays quiet. Switch to Misha and look under **Waiting for your OK** for “Reply in your DM with yourself”. Check the maths ($15), then click **Send reply**. Look back in Slack for `:misha:` followed by the answer in italics.

Try **Decline** if you'd rather throw the draft away. Or choose **Add a note to my decline**, type “Just the amount, please” and click **Decline with note**. Your note goes to the clone, and any revised reply needs your OK again.

[No draft on Home?](/operate/troubleshooting#not-answered)

## What to leave open {#keep-it-running}

Keep your Mac awake, Misha running and the signed-in Slack tab open. You can close Misha's window. Its face stays in the menu bar, with a dot when a decision needs you.

**Pause Misha** stops new answers. **Quit Misha** closes the app. Neither gives you a backlog to catch up on, so ask again after you resume or reopen it. To start Misha when you log in, turn on [Open at login](/use/home#login).

## If you used Misha 0.1 {#from-misha-0-1}

Version 0.2 doesn't import 0.1's data. You'll set it up from scratch.

1. In 0.1 choose **Uninstall Misha…** from the menu bar or at the bottom of Settings.
2. Tick **Keep Misha's database** if you want to keep the old file. The uninstaller deletes it by default.
3. Check the list of files left behind. These can include files you edited in Claude Code or OpenCode. If the uninstaller removes the shared browser helper, other programs that use it lose Slack access until you open the new Misha.

Run only one copy. Version 0.2 uses your AI app's own tools instead of bundled connectors. It has no Extensions page or uninstall button. See [updates](/operate/manage#updates) and [removal](/operate/manage#remove).

## Next {#next}

[Give Misha a project](/use/projects) or [try a request that needs a worker](/use/workflows).
