---
title: Talking with a clone
description: "How to tell a person's reply from their clone's, which of your messages reach it, when it answers, and what to do if you'd rather talk to the person."
prev: false
next:
  text: Want your own? Try it
  link: /start/try
---

# Talking with a clone

Some colleagues run a clone: an AI that answers routine Slack messages for them. It posts from the person's own Slack account, so the name and picture are theirs. A clone reply can start with an emoji the person chose, with its text in italics. The person can switch that off with stealth mode, so a reply without it may still be the clone's, and the emoji is a label, not proof: anyone can type it.

Jump to [telling who wrote it](#how-to-tell), [which messages reach it](#your-messages), [when it answers](#when-it-answers), [work requests](#questions-and-work), [not getting its answers](#stop-replies) or [if something is wrong](#if-something-is-wrong).

## How to tell who wrote it {#how-to-tell}

<figure class="chat-illustration">
  <figcaption class="chat-illustration__label">Illustration with made-up people, not a screenshot: a thread in #shop-backend. Bracketed notes are ours; Slack shows only the name.</figcaption>
  <ol class="chat-illustration__messages">
    <li class="chat-message">
      <p class="chat-message__meta"><strong>Emma Lee</strong> 23:04</p>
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

The clone's reply has the marker and italics (code stays plain). It is told to speak as Leo's AI clone, not as Leo, and to refer to Leo in the third person by first name, so a message under Leo's name that says "Leo will..." is a clue it is the clone's, though not proof, any more than the emoji is. It doesn't introduce itself as Leo's clone: the marker is what says who wrote. A reaction carries no marker, so one from Leo's account may be the clone's too.

The clone posts into the conversation it is answering, and sends Leo private briefs in his DM with himself. It messages another conversation or person only when Leo asks it to in his DM with himself, and each such message waits for Leo's OK. If you ask the clone to pass a message on, it hands your request to Leo instead. A worker it starts is told to report to the clone and not post, but a worker uses Leo's own tools, so a post a worker made itself would carry no marker and look like Leo's. When it matters, ask Leo: every post the clone made is listed under **Recently** on Leo's Home in Misha's window.

## Which of your messages reach it {#your-messages}

Misha runs on Leo's Mac and reads Slack through Leo's signed-in Slack tab. It passes the clone a message a person typed (not one from a bot, an app or another clone, though a file someone else shares can still get through, and an upload is no proof that a person sent it) in these cases:

- a DM or group DM with Leo, when one of Leo's projects lists you
- a channel message that mentions Leo
- a reply in a thread Leo started or has written in
- any message in a channel Leo set to answer without a mention

If you're a colleague writing in a named project's channel, you must be on that project's people list, and otherwise you get no answer from the clone, not even a general one. Channels no project lists are open to colleagues Leo hasn't ignored. Leo's icon in a message doesn't get it through by itself. Leo can also ignore a person completely ([below](#stop-replies)).

Misha never catches up. A message sent while Misha is paused or not running isn't answered when it comes back.

Whatever reaches the clone, it may reply, react, do both or do nothing. While Leo has **Require my approval** off, Misha tries to put a looking reaction (`:misha-looking:`, or `:eyes:` if the workspace lacks that emoji) on each message the clone handles and to remove it afterwards, and Slack can refuse either, so one may be missing or stay. It tries this even when the clone ends up saying nothing. While approval is on, which is how a new setup starts, Misha adds no such reaction, so you can't tell from one that the clone has seen your message. Reactions the clone chooses to leave are separate.

## When it answers {#when-it-answers}

The clone replies when it can help or when you call it, and otherwise stays silent or reacts. It is called when you ask it something directly, or put Leo's icon in a message that reaches it. Several people's clones can share an icon, so an icon in a message addressed to another clone isn't a call to Leo's. A mention of Leo, a thread, a group conversation or a watched channel doesn't call it.

It answers only about the project's work and technical questions. A joke, small talk or anything else off the project gets a reaction at most if Leo lists you in a project, and nothing otherwise, even when it calls the clone: calling it doesn't make an off-project message one it answers.

A message that doesn't call it gets a reply only when the clone has something useful (in a project's channel, only about something that concerns Leo or his work, not just anything it could help with): an answer from what it reads, whether work is ready, an error you can act on (a file it couldn't open, say), a question for someone whose check it needs, or news of work it started for you. It doesn't post only to say Leo isn't around, to introduce itself, to acknowledge you (a reaction does that), or to say something is Leo's call. A DM about Leo's own time, plans or opinions, or small talk with him, gets a reaction at most unless it calls the clone. A message to Leo himself that asks only for what he alone can give (his time, a decision, a credential, a message from him) gets no reply, no reaction and no brief from the clone, however urgent: Leo sees it in Slack himself. With approval off, Misha's own looking reaction can still appear on it while the clone reads it, [as above](#your-messages).

When it is called about the project's work and can't answer, it says what it found, what is still open and who decides. It never says whether or when Leo will answer.

Whether or not it replies, it prepares a private brief for Leo when he should know something he can't see in Slack himself, and that brief may wait for Leo's approval like any other send. If someone urgently needs Leo, the brief carries the context and promises none of his time. A DM or mention sent to Leo gets no brief, because he sees it there: for anything urgent, reach Leo yourself.

## Questions and work requests {#questions-and-work}

The clone answers from what it reads itself (the thread, messages linked in it, a file you attach, Leo's code) and names its sources. It answers the one question your message asks first, in plain words, and leaves out ticket and pull request numbers, file names and how the work ran unless a developer asked for them. It always writes in English, whatever language you write in. Misha gives it no ticket-system or web tool, and it is told to read no web page itself, so checking a ticket or a page outside Slack is a worker's job, and only someone allowed to ask for work can have one started. With Antigravity the clone keeps that app's own web search and fetch, which Misha can't switch off, so there the rule against reading pages is an instruction, not a limit ([How Misha works](/understand/how-it-works#clone-turns)). On a message from you its Slack reads are limited to the conversation you wrote in, so even a linked Slack message has to be in that conversation.

Only Leo and the people he allows to start work (**Can start work**, set for each project) can have the clone start research, a ticket or a code change. Misha refuses a worker start for anyone else, so the clone answers what its reads settle, and what only Leo can decide waits for him. When it carries work for you, it doesn't ask you what a read, a check or a worker can answer, and where a choice has a sensible default it takes it and says in a line what it assumed. When it replies about work it carries, it says what happens next and when you hear back ("I'm on it. I'll post here when it's done."). The work is the clone's to promise; Leo's time and opinions aren't.

Leo's request and standing instructions decide how allowed work is done and whether it is reviewed. The clone is told that anything past a development environment stays Leo's and that a change to your repository, document or pull request needs your approval. Those are instructions to the clone and its workers, not checks Misha makes. [Put Misha to work](/use/workflows#gate) covers what Misha does check.

Misha can hold each reply, reaction and worker start for Leo's OK, and a new setup does. So an answer can come late, or never when Leo declines it.

A confident answer can still be wrong. Check with Leo before you act on it, especially in front of a client.

## Where your messages go {#where-it-goes}

A message the clone reads goes, with its conversation and any attachment it opens, to the provider that serves the model Leo chose in his AI app (Claude Code, OpenCode, Codex or Antigravity), through Leo's own sign-in. The work it leads to runs in workers, separate sessions of that app, which may use another model. [What is stored, and for how long](/privacy#storage) has the details.

The clone keeps one long conversation for each of Leo's projects in each AI app, so it remembers what was said across that project's DMs and channels. It is told that what people write in one conversation stays there: it doesn't quote it or let it shape what it tells someone in another conversation. What it may say anywhere is Leo's own instructions, the state of work it carries (the ticket, the pull request, what is deployed) and what the code shows. It may tell Leo what you wrote in a private brief. That is an instruction to the clone, not a wall.

## If you'd rather not get its answers {#stop-replies}

No Slack command changes Leo's settings, so what the clone does for you is Leo's to change.

- Ask Leo to ignore you. He can set the clone to never answer you, or to answer you only when you use his icon, in each project's **Who I ignore** list.
- Ask Leo to pause the clone altogether.
- Say in the conversation that you want Leo and not the clone. It is told to give nothing more to someone who asks for the real person, and to react instead of replying when someone keeps trying what it already refused.

Ignoring you means fewer answers, not less collection. With **Never answer**, your message starts no turn; with the icon-only setting, a message that contains Leo's icon still can. Either way Misha's Slack tab still receives your messages, and the clone can read a new one of yours as context when it reads a thread to answer someone else. History, earlier posts and what already went to a provider stay.

## If something is wrong {#if-something-is-wrong}

If the clone said something wrong or committed to something, contact Leo, outside Slack if you like. A DM to Leo can reach the clone too, so say you want Leo.

Ask Leo to correct or remove the post. Leo can pause new turns and decline any reply still waiting for his OK, but a pause takes back no post and undoes nothing already done, such as a filed ticket.

## Want your own? {#want-your-own}

See [why to try it](/start/try) and [what setup involves](/start/get-started).
