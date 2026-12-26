---
title: Try it
description: "Try Misha on your Mac. See a Slack reply before it goes out, tell Misha what to change and decide whether to send it."
prev: false
next:
  text: Get started
  link: /start/get-started
---

# Try Misha on your Mac

When a colleague tags you in Slack, your AI clone can read the thread, check your code and draft an answer while you're busy. You get to read it first.

Misha is free. You use your own Claude Code, OpenCode, Codex or Antigravity account, so your usual AI costs and limits apply.

You'll need a Mac with Apple silicon and Slack in Chrome or Brave. You can download Misha directly or ask Michal about joining the pilot.

<div class="try-actions">
  <a href="mailto:michal@dumdummisha.ai?subject=Misha%20pilot">Ask Michal for an invite</a>
  <a href="/start/get-started">Download and set up</a>
</div>

## What would you send? {#what}

Start with a task you'd already feel comfortable handing to AI. Say Emma Wong asks in Slack, “Can I test the checkout fix yet?” Your clone drafts this reply on [Home](/use/home):

<figure class="shot try-draft">
  <img class="shot__image" src="/captures/v2-held-card.png" alt="Example reply awaiting approval: Not yet. It’s in review; I’ll post the staging link here when it’s green. The choices are Send reply, Decline and Add a note to my decline." width="1640" height="432" decoding="async">
  <figcaption class="try-draft__text">
    <strong>Reply in #shop-frontend</strong>
    <p><img class="chat-message__emoji" src="/favicon.svg" alt=":misha:" width="18" height="18"> <em>Not yet. It’s in review; I’ll post the staging link here when it’s green.</em></p>
    <a href="/captures/v2-held-card.png">See the approval card</a>
  </figcaption>
</figure>

The review is still open, but you know QA can already test on dev. Choose **Add a note to my decline** and write:

> Tell her she can test on dev now. Don’t promise a staging link.

Your note goes to Misha, not the thread. If Misha drafts another reply, you get to read that one too. Or just click **Decline** and answer her yourself.

## Your name is on the reply {#approvals}

Misha posts from your Slack account and can be wrong. That's why **Require my approval** starts on. You see each reply, edit, reaction and file before Misha sends it.

If a task needs a **worker** (a separate session of your AI app), you approve the job before it starts. The worker can then run commands with your tools and sign-ins without asking again. [See how work gets reviewed](/use/workflows).

Once you're comfortable with your setup and workflows, you can [turn off approvals](/use/home#approval-off) in **Settings › Approval and marking**. If you ask Misha in your own DM to message someone else, it still checks with you first.

You can [pause Misha](/operate/manage#pause) from the menu bar.

### Can my team tell it's Misha? {#marker}

Misha replies in English, with `:misha:` up front and the text in italics. [Stealth mode](/use/make-it-yours#marker) removes both cues outside your DM with yourself. Here's [what your colleagues see](/understand/slack).

## What needs to stay open? {#asks}

Keep your Mac awake, Misha running and Slack open in Chrome or Brave. [Add Misha Browser from the Chrome Web Store](https://chromewebstore.google.com/detail/misha-browser/nhedacaoeaehebjdjbppfhfcofmmijbn) in the browser you use for Slack. The Slack desktop app alone won't work.

<a id="ai-apps"></a>

Misha leaves your AI app's settings alone. Its workers use the skills, commands and tools you've set up there.

## Before you connect work Slack {#security}

There's no Slack app for a workspace admin to approve. IT may still need to allow [the extension and its helper](/reference/permissions). Check your company's policy: your AI provider can receive messages and code **before** you approve a reply. Here's the [assessment for your security team](/security).

## Who makes it {#publisher}

[Michal Jarnot](mailto:michal@dumdummisha.ai) built Misha and uses it every day with his team. If you're wondering how it would handle a particular Slack request, [book a call with Michal](https://calendly.com/michal-dumdummisha/30min) and walk him through it.

Once you're set up, [ask Misha what you missed in a Slack thread](/start/get-started#first-reply).
