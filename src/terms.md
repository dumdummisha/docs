---
title: Terms of use
description: "Terms for using Misha at work or on your own Mac, including your responsibility for Slack posts and worker actions."
prev: false
next: false
outline: [2, 3]
---

# Terms of use

**Effective 18 December 2026.**

Using Misha at work? Check [who may use it](#eligibility), [what you're responsible for](#your-responsibility) and [which other terms apply](#other-services). For the cost of Misha and your AI provider, see [pricing](#cost).

These terms cover the Misha app for macOS, the Misha Browser extension and its native host, this documentation site and the landing page at [dumdummisha.ai](https://dumdummisha.ai). By installing or using Misha, you agree to them.

What happens to your data is in the [privacy policy](/privacy), and what Misha can reach is on [Security](/security).

## Who offers Misha {#publisher}

Misha is offered by the publisher of Dumdum Misha, named under [Who makes it](/start/try#publisher) and called "the publisher" here. You reach the publisher at [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai). Misha has no server, account or sign-up of its own: it runs on your Mac and works through your own accounts.

## What Misha changes on your Mac {#on-your-mac}

Misha does little to your Mac, and it needs no administrator rights.

- **The app** is Misha.app, wherever you put it. It keeps its data in `~/.misha/app`. It updates itself from its GitHub releases: it checks at launch and once a day, downloads a newer version in the background and installs it when it quits, or sooner when you choose **Restart to update**, which may first ask you to confirm when work is running or text is unsaved ([Updates](/operate/manage#updates)). It sends no analytics. It opens at login only if you turn that on.
- **The browser helper** is a small launcher in `~/.misha/browser-bridge` and one registration file in the `NativeMessagingHosts` folder of Chrome and of Brave, written only for a browser that is already on your Mac. Misha writes it again each time it starts. Like other apps on your Mac, the helper trusts programs running under your account: while the extension is connected, they can use it to read and post in Slack as you.
- **The extension** is the one you add to Chrome or Brave yourself, from the Chrome Web Store. It asks for access to `app.slack.com` and `files.slack.com` and to nothing else, and it reads no other tab. In your signed-in Slack tab it watches for new messages and makes the Slack calls the app asks for, as you. Its four browser permissions let it talk to the app, run its own scripts in that tab, keep its connection alive and hold messages until the app has them.

Misha doesn't change your AI apps' own settings. [Remove Misha](/operate/manage#remove) lists everything to delete.

## Who may use it {#eligibility}

If you use Misha for work, make sure your employer or client allows it before you connect their Slack, code or services.

## Your clone acts as you {#your-responsibility}

Misha posts, edits, uploads and reacts in Slack through your own signed-in account, so in Slack its posts are yours. Its workers run your chosen AI app (Claude Code, OpenCode, Codex or Antigravity) on your Mac with your sign-ins, and can change code, tickets, pages and other things in the services you connect, as far as your accounts allow.

You are responsible for everything your clone and its workers do, as if you had done it yourself. That includes work you approved, work started by people you allowed to ask for it, and anything that happens after you turn off **Require my approval**, turn on **May merge** or use stealth mode. [What Misha may do](/privacy#authority) lists what each part can do and what limits it.

## Other services and their terms {#other-services}

Misha works through accounts you hold with other companies, and their terms apply to everything Misha does there. You are responsible for following them: Slack and your workspace's rules (Misha acts through your signed-in web session, not as a Slack app), Anthropic, OpenAI, Google and any other provider your AI apps use, and your employer's or client's policies on AI tools and data.

### Cost {#cost}

The publisher doesn't run these services, and their availability, limits and prices are theirs.

Misha itself is free, and your AI provider may charge you. The publisher may charge for Misha later, by changing these terms.

### Trademarks

Dumdum Misha is not affiliated with or endorsed by Slack, Anthropic, OpenAI, Google or the makers of OpenCode. Their names and the other product names on this site are their owners' trademarks.

## Acceptable use {#acceptable-use}

Don't use Misha to:

- break the law or the terms of a service it works through, or infringe someone else's rights;
- reach data, accounts or systems you aren't allowed to reach;
- harass or spam people, or pass yourself off as anyone but yourself;
- deceive people about who wrote a message in a way that harms them.

## Licences {#licences}

You may install and use the Misha app for yourself, personally and for your own work, including work for an employer. You may not redistribute, sell or resell it, or reverse engineer or decompile it, except where the law gives you that right regardless of these terms.

The Misha Browser extension and this site's code and prose are open source under the Apache License 2.0, which governs them. The Dumdum Misha name, mascot and app icon are brand artwork and are not licensed for reuse.

Electron's and Chromium's licence files are in `Misha.app/Contents/Resources`.

## The AI can be wrong {#ai-mistakes}

Misha runs on AI models. Its replies and work can be wrong or incomplete, in public, as you, and text in messages, tickets, pages and files can try to steer it. Check what it does, keep approvals on until you trust it, and correct its mistakes yourself. The clone's emoji marker is a label, not proof of who wrote a post.

## No warranty {#no-warranty}

Misha is an early release, provided "as is" and "as available", without warranties of any kind, express or implied, including merchantability, fitness for a particular purpose and non-infringement, to the extent the law allows. The publisher doesn't promise that Misha works without errors or interruptions, keeps your data or stays available, and promises no support response time.

## Limitation of liability {#liability}

To the extent the law allows, the publisher is not liable for indirect, incidental, special, consequential or punitive damages, or for lost data, profits, revenue or business, arising from Misha or from what your clone or its workers post, change, merge, deploy or delete. To the same extent, the publisher's total liability for any claim about Misha is limited to what you paid the publisher for it. Nothing in these terms limits liability that the law doesn't allow to be limited.

## Ending use {#termination}

You can stop at any time: pause Misha, or remove it ([Remove Misha](/operate/manage#remove)). The publisher may end your right to use Misha at any time, for example if you break these terms, and may stop offering Misha. When your right ends, stop using Misha and uninstall it. The sections on your responsibility, no warranty and limitation of liability still apply afterwards.

## Changes to these terms {#changes}

A change updates the effective date at the top, and every earlier version is in the public history of [this site's repository](https://github.com/dumdummisha/docs). Using Misha after a change means you accept the changed terms.

## Contact {#contact}

Email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai), or book a call on [dumdummisha.ai](https://dumdummisha.ai).
