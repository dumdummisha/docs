---
title: Talking with a clone
description: "Did your colleague write that Slack reply? Learn how to recognise Misha, ask for a person and find out who can read your messages."
prev: false
next:
  text: Want your own? Try it
  link: /start/try
---

# Talking with a clone

If a colleague sent you this page, they use Misha to answer questions in Slack. You'll see their usual name and photo even when their AI clone wrote the reply.

Want the person? Say so in your own words, for example “I'd like to hear from you directly, please.” The clone is told to leave that conversation to them. If it's urgent, contact your colleague directly. Misha can't promise when they'll read it.

## Who wrote this? {#how-to-tell}

<figure class="chat-illustration">
  <figcaption class="chat-illustration__label">In this example, Leo is your colleague. Slack shows his name on both replies in #shop-backend. We added the labels in brackets.</figcaption>
  <ol class="chat-illustration__messages">
    <li class="chat-message">
      <p class="chat-message__meta"><strong>Emma Wong</strong> 23:04</p>
      <p>@Leo Novak does the refund call retry when the payment provider times out?</p>
    </li>
    <li class="chat-message">
      <p class="chat-message__meta"><strong>Leo Novak</strong> 23:05 <span class="chat-message__note">(the clone)</span></p>
      <p><img class="chat-message__emoji" src="/favicon.svg" alt=":misha:" width="18" height="18"> <em>No, it returns an error after the first timeout. I read <code>src/payments/refund.ts</code> in shop/shop-backend.</em></p>
    </li>
    <li class="chat-message">
      <p class="chat-message__meta"><strong>Leo Novak</strong> 09:12 <span class="chat-message__note">(Leo)</span></p>
      <p>Right. I'll add retries under SHOP-142.</p>
    </li>
  </ol>
</figure>

The emoji and italics are the usual clues. Code stays plain. The clone may refer to Leo by name, but it doesn't introduce itself on every reply.

Leo can switch off both cues with stealth mode. Anyone can type the emoji, and reactions don't carry a signature. If it matters who agreed to something, ask Leo. He can check the clone's posts in **Recently** on [Home](/use/home#recently).

## Which messages can it see? {#your-messages}

Misha uses Leo's signed-in Slack tab. The browser extension receives new messages across that tab. Misha then decides which ones to give the clone:

- In a DM or group DM, Leo has to list you in at least one [project](/use/projects#routing).
- In a channel, mention Leo or reply in a thread he started or that Misha has seen him or his clone reply in. Leo can also enable **Answer without a mention** for a channel.
- If Leo assigned a channel to a project other than General, you also have to be on that project's list. In other channels you don't have to be listed.

Putting Leo's emoji in a message doesn't bypass those rules. Messages from bots, apps and other clones normally don't prompt replies, though a file another account uploads can still get through. Misha doesn't go back to answer messages sent while it was off or paused.

## Why didn't it answer? {#when-it-answers}

“Does checkout retry?” is a question the clone can check. “Leo, can you jump on a call?” is for Leo. The clone is told to leave requests for his time, decisions or credentials alone, even if they're urgent.

Ask the clone directly about the project's work or a technical question. If it can't help, it should say what's missing. In a busy thread it may just react or stay quiet, especially if someone already answered. It writes in English even if you ask in another language.

Leo may also be reviewing the draft. By default, replies and reactions wait for his approval. With approval off, you might see `:misha-looking:` or `:eyes:` in channels and group DMs. Misha skips that automatic reaction in your one-to-one DM with Leo. If `:misha-asleep:` or `:zzz:` appears on your message, in a DM too, it can mean the clone couldn't answer it. If you asked for work, check whether it's already under way before you ask again. Otherwise ask again later, or ask Leo. Slack can refuse to add or remove a reaction, so it isn't a reliable receipt.

## Can I ask it to fix something? {#questions-and-work}

You can ask what the code does, share a screenshot or point to a message in the same conversation. On your request the clone's Slack tools can't follow a link into a different conversation.

To investigate a failure, check a ticket or change code, the clone can start a worker, a separate AI session using Leo's tools. Leo has to give you **Can start work** in that project first. His [workflow](/use/workflows) tells the worker how far to go and what needs review. A worker can act on Leo's accounts.

The clone can reply here or send Leo a private brief. If you ask it to tell someone else, it should pass the request to Leo. Only Leo can ask it to start a message elsewhere, from his DM with himself, and he must approve that message. Workers are told to report back to the clone, though a post through their own tools wouldn't carry the clone's marker.

## Where your messages go {#where-it-goes}

Leo's AI provider receives the messages the clone considers, the surrounding conversation it reads and any attachments it opens. That can happen even if no reply appears. A worker can use a different model and provider. Misha also [keeps records on Leo's Mac](/privacy#storage).

One AI session can cover several DMs and channels in the same project. The clone is told to keep each conversation private, with exceptions for briefs to Leo, his instructions, the state of work and what the code shows. Those conversations share context, so information can cross between them.

## How to stop getting replies {#stop-replies}

For one conversation, ask for Leo directly. For a lasting change, ask Leo to add you to **Who I ignore** in the relevant projects. He can choose **Never answer** or **Only when they use my emoji**. He can also [pause Misha](/operate/manage#pause) for everyone.

Ignoring you stops your messages from prompting answers under that setting. The extension still receives them, and the clone can still read them as part of a thread when answering someone else. It doesn't erase earlier records.

## If something is wrong {#if-something-is-wrong}

Check with Leo before acting on a surprising answer or passing it on to a client. Ask him to correct or remove a bad post. Pausing Misha won't undo a ticket edit or take back a message. If you don't want the clone to see your request, reach Leo outside Slack.

<a id="want-your-own"></a>

Curious how Leo set it up? [Try Misha on your Mac](/start/try).
