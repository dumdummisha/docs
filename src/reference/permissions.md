---
title: Browser permissions
description: "The few permissions the Misha Browser extension asks for, what each is used for, what it does in your Slack tab, and what Misha puts on your Mac for it."
prev: false
next: false
outline: [2, 3]
---

# Browser permissions

The Misha Browser extension does one job: it connects your signed-in Slack tab to the Misha app on your Mac. It asks for four browser permissions and access to two Slack addresses. It reads no other site, tab or request, and it needs no macOS permission.

What happens to messages once they reach the Misha app is in the [privacy policy](/privacy). This page covers the extension and the small helper Misha registers for it.

## What it does in your Slack tab {#purpose}

The extension works only on `app.slack.com`, the page where you use Slack in the browser. There it does three things:

- **Passes on new messages.** It watches Slack's own live connection and hands each new message the tab receives, in any conversation, to the Misha app. It keeps only the [fixed fields](#slack-transport-limits) the app reads, and it passes on no edits or deletions.
- **Makes Slack calls for the app.** When the app asks, it runs a call from a [fixed list](#slack-transport-limits) in your tab, with your signed-in session, as you. That is how Misha reads and posts in Slack without a Slack app of its own. So that Slack accepts these calls, the watcher also reads the addresses of Slack's own XHR requests from the page's resource timing and keeps the session fields of Slack's latest call for each workspace, never the full address, the call's arguments or a token. The watcher keeps those fields while the page is open, and the extension includes them in Misha's Slack calls, because Slack answers a call made from the page only when it carries them. Right before each call, the extension reads Slack's own activity-session entry from the page's storage.
- **Fetches files.** When the app asks for a file you can see in Slack, the extension downloads it from `files.slack.com` and hands it to the app.

It writes nothing to Slack's page, loads no code from the network, and runs only scripts shipped in its own package. It needs Chrome 140 or later, or Brave.

## Every permission {#summary}

These come from the manifest of the extension version the Misha app pins, `0.3.0` (`src/extension/manifest.json` in the public [browser-extension](https://github.com/dumdummisha/browser-extension) repository, commit [39191cf](https://github.com/dumdummisha/browser-extension/tree/39191cf17aa53f7861b9622cda6bcd34add3bab8)). The manifest asks for nothing else. You install the extension from its [Chrome Web Store listing](https://chromewebstore.google.com/detail/nhedacaoeaehebjdjbppfhfcofmmijbn).

| Permission | What it is used for |
| --- | --- |
| <a id="native-messaging"></a>`nativeMessaging` | Talks to the helper on your Mac, which is how the Misha app reaches the extension. |
| <a id="scripting"></a>`scripting` | Runs the extension's own scripts in your Slack tab, to read which account it is signed in as and to make the Slack calls the app asks for. |
| <a id="alarms"></a>`alarms` | Wakes the extension's background worker every 30 seconds, so it reconnects to the helper if the connection dropped. |
| <a id="unlimited-storage"></a>`unlimitedStorage` | Keeps the browser from deleting the extension's small queue of new messages before the app has them. |
| Access to `https://app.slack.com` | Lets the extension run in your Slack tab. |
| Access to `https://files.slack.com` | Lets it download the files you see in Slack. |
| <a id="observer-js"></a>Script `observer.js` on `app.slack.com` | Watches Slack's live connection for new messages. |
| <a id="relay-js"></a>Script `relay.js` on `app.slack.com` | Checks what the watcher sends and passes it to the extension's background worker. |

The two Slack addresses are where the extension runs and what it may read, not a list of everywhere its requests go: a download can follow redirects, and an upload goes to the address Slack names for it ([below](#where-slack-credentials-go)).

The manifest does not ask for `tabs`, `webRequest`, `webRequestBlocking`, `downloads`, `cookies`, `debugger`, `history`, `bookmarks` or access to all sites. The extension cannot read another site's page or see another site's requests.

## What Misha puts on your Mac for it {#native-host}

The extension reaches the Misha app through a small helper the browser starts, called a native host. The Misha app installs the helper itself each time it starts. Installing it touches your user folders only, so it asks for no administrator password.

| Where | What |
| --- | --- |
| `~/.misha/browser-bridge/native-host` | A small launcher file the browser runs to start the helper. |
| `~/.misha/browser-bridge/bridge.sock` | The socket the helper and the Misha app talk over. The folder is private to your Mac user (mode 700). |
| `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/misha.browser_bridge.json` | Tells Chrome to start the helper for this extension. Written only if Chrome's folder already exists. |
| `~/Library/Application Support/BraveSoftware/Brave-Browser/NativeMessagingHosts/misha.browser_bridge.json` | The same for Brave, only if Brave's folder already exists. |

The helper is registered under the name `misha.browser_bridge`, and the registration lets only this extension start it. Misha creates no browser profile and changes no browser setting. It does not install the extension: you add it yourself from the [Chrome Web Store listing](https://chromewebstore.google.com/detail/nhedacaoeaehebjdjbppfhfcofmmijbn). The helper only passes messages between the extension and the Misha app on your Mac, and writes none of them to disk.

Programs you run as yourself can connect to the socket and ask for Slack calls, and can read or post without having the tab. Other users of the Mac can't open it, and it is not a network port. To remove the helper and its registration, see [Remove the browser extension and the native host](/operate/manage#remove-extension).

## No macOS permissions {#macos-grants}

The extension and the helper need no macOS permission. The Misha app asks for no Accessibility, Screen Recording or Full Disk Access: it doesn't move your mouse, press keys or capture your screen, and the extension takes no screenshots.

## What it keeps and what it can pass on {#slack-transport-limits}

Messages saved in the browser queue survive a restart and stay there until the app acknowledges them. The queue holds at most 2,000 messages and has no age limit. When it is full, a new message is not stored and is counted as lost. The extension writes nothing else of yours to disk. The [privacy policy](/privacy#browser-storage) says more about what is stored and where.

These are the Slack Web API calls the extension makes when the app asks, and the message fields it keeps. It makes no other call, and the lists come from the extension's code.

- **Reads:** `auth.test`, `chat.getPermalink`, `conversations.history`, `conversations.info`, `conversations.list`, `conversations.open`, `conversations.replies`, `emoji.list`, `search.messages`, `users.info`, `users.list`.
- **Writes:** `chat.postMessage`, `chat.update`, `reactions.add`, `reactions.remove`, and for a file upload `files.getUploadURLExternal` and `files.completeUploadExternal`.
- **Fields a new message keeps:** `type`, `subtype`, `channel`, `channel_type`, `ts`, `user`, `bot_id`, `app_id`, `client_msg_id`, `text`, `thread_ts`, `parent_user_id`, and the id of each file it shares.

A message is new when it has no subtype or one of `thread_broadcast` and `file_share`. Message text goes on as written, so anything someone typed into a message goes with it.

## Where Slack's credentials go {#where-slack-credentials-go}

Your Slack session token stays in your Slack tab. Only the extension's script inside that page reads it. It adds the token to a call and sends the call only to your workspace's own address on Slack's domain. It never gives the token to the Misha app. A file download goes through the extension's background worker. Downloads start at `files.slack.com` and follow redirects with cookies eligible for each destination. The extension accepts file bytes only from `https://files.slack.com` and sends no session token. An upload works the other way round: its bytes go to the upload address Slack's answer names, the extension doesn't check that address's host, and it refuses redirects.

A credential someone wrote into a message or a file comes through like any other content. Scripts already running in your Slack page, such as Slack's own code or another extension's, already hold your session and are outside what this extension protects.

## Related {#related}

The [privacy policy](/privacy) covers where data goes and what Misha stores, and [Security](/security) covers what the clone and its workers can reach. [How Misha works](/understand/how-it-works#without-a-slack-app) explains why Misha needs no Slack app. The extension's own [security model](https://github.com/dumdummisha/browser-extension/blob/39191cf17aa53f7861b9622cda6bcd34add3bab8/docs/security.md) has the detail behind this page.
