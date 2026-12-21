---
title: Browser permissions
description: "Check the four permissions and two Slack addresses Misha Browser requests, how it uses your Slack session and what it stores."
prev: false
next: false
outline: [2, 3]
---

# Browser permissions

Misha Browser can read and post in Slack as you. It asks for access to `app.slack.com` for conversations and `files.slack.com` for attachments. It can't read your other sites or browsing history.

The extension sees new messages arriving in your Slack tab **before** the Mac app checks your [project rules](/use/projects). An ignore list doesn't filter what reaches the browser.

## What it does in your Slack tab {#purpose}

The extension watches Slack's live connection and passes [selected fields](#slack-transport-limits) from new messages to Misha. It skips edits and deletions. When Misha requests a file you can access, the extension downloads it and passes it to the app.

For reads and posts, the extension runs a [fixed set of Slack calls](#slack-transport-limits) in your tab. It reads Slack's own request addresses from the page's resource timing and keeps session fields from the latest request per workspace in memory while the page is open. It doesn't keep the full request URL, arguments or token from those addresses.

Before each call it checks page storage for the ID Slack uses to group requests during a period of activity. It reuses that ID if present, without starting or extending the session or changing the page's storage. All scripts come with the extension.

## Every permission {#summary}

Install [Misha Browser from the Chrome Web Store](https://chromewebstore.google.com/detail/misha-browser/nhedacaoeaehebjdjbppfhfcofmmijbn) in Chrome 140 or later, or Brave. You can compare the prompts with the [0.3.0 manifest](https://github.com/dumdummisha/browser-extension/blob/39191cf17aa53f7861b9622cda6bcd34add3bab8/src/extension/manifest.json).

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

The host permissions don't list every possible destination for file transfers. [Downloads can redirect and Slack supplies the upload URL](#where-slack-credentials-go).

The manifest does not ask for `tabs`, `webRequest`, `webRequestBlocking`, `downloads`, `cookies`, `debugger`, `history`, `bookmarks` or access to all sites. The extension cannot read another site's page or see another site's requests.

## Files on your Mac {#native-host}

Chrome or Brave starts a helper called the native host. Misha registers it under your Mac account each time the app opens. It doesn't need an administrator password.

| Where | What |
| --- | --- |
| `~/.misha/browser-bridge/native-host` | A small launcher file the browser runs to start the helper. |
| `~/.misha/browser-bridge/bridge.sock` | The socket the helper and the Misha app talk over. The folder is private to your Mac user (mode 700). |
| `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/misha.browser_bridge.json` | Tells Chrome to start the helper for this extension. Written only if Chrome's folder already exists. |
| `~/Library/Application Support/BraveSoftware/Brave-Browser/NativeMessagingHosts/misha.browser_bridge.json` | The same for Brave, only if Brave's folder already exists. |

The browser registration for `misha.browser_bridge` names only this extension. Misha doesn't create browser profiles, change browser settings or install the extension for you. The helper doesn't save messages to disk.

The socket is local to your Mac account. Other programs running as you can connect to it and read or post through your signed-in Slack tab. [Remove the helper and its registration](/operate/manage#remove-extension)

## Accessibility, Screen Recording and Full Disk Access {#macos-grants}

The extension and the helper need no macOS permission. The Misha app asks for no Accessibility, Screen Recording or Full Disk Access: it doesn't move your mouse, press keys or capture your screen, and the extension takes no screenshots.

## What it keeps and what it can pass on {#slack-transport-limits}

The browser stores up to 2,000 new messages until the app acknowledges them. They survive a browser restart and don't expire. When the queue is full, the extension counts new arrivals as lost. If it can't write to disk, it can hold another 2,000 in memory. Those don't survive a restart. [Browser storage](/privacy#browser-storage)

The extension limits Slack Web API calls and incoming fields to these lists:

- **Reads:** `auth.test`, `chat.getPermalink`, `conversations.history`, `conversations.info`, `conversations.list`, `conversations.open`, `conversations.replies`, `emoji.list`, `search.messages`, `users.info`, `users.list`.
- **Writes:** `chat.postMessage`, `chat.update`, `reactions.add`, `reactions.remove`, and for a file upload `files.getUploadURLExternal` and `files.completeUploadExternal`.
- **Fields a new message keeps:** `type`, `subtype`, `channel`, `channel_type`, `ts`, `user`, `bot_id`, `app_id`, `client_msg_id`, `text`, `thread_ts`, `parent_user_id`, and the id of each file it shares.

A message is new when it has no subtype or one of `thread_broadcast` and `file_share`. Message text goes on as written, so anything someone typed into a message goes with it.

## Where Slack's credentials go {#where-slack-credentials-go}

The script in your tab uses your session token only for calls to your workspace's HTTPS address on Slack's domain. It never gives that token to the Mac app.

Downloads start at `files.slack.com`. The browser follows redirects with the cookies each destination is entitled to receive. The extension accepts file contents only if the final response comes from `https://files.slack.com`. It doesn't attach the Slack session token.

Uploads go to the URL Slack returns. The extension doesn't check the host of that URL, but it refuses redirects for the upload itself.

A credential someone wrote into a message or a file comes through like any other content. Scripts already running in your Slack page, such as Slack's own code or another extension's, already hold your session and are outside what this extension protects.

## Related {#related}

The [privacy policy](/privacy) covers where data goes and what Misha stores, and [Security](/security) covers what the clone and its workers can reach. [How Misha works](/understand/how-it-works#without-a-slack-app) explains why Misha needs no Slack app. The extension's own [security model](https://github.com/dumdummisha/browser-extension/blob/39191cf17aa53f7861b9622cda6bcd34add3bab8/docs/security.md) has the detail behind this page.
