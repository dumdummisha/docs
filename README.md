Dumdum Misha: your Slack clone, on your Mac. Documentation site.

<img src="src/public/logo.svg" alt="The Dumdum Misha mascot" width="96" height="96">

This repository is the source of [docs.dumdummisha.ai](https://docs.dumdummisha.ai).

Misha is a Mac app that answers routine Slack questions through your own Slack account, as a clone.

- **Got a reply from someone's clone?** Read [Talking with a clone](https://docs.dumdummisha.ai/understand/slack).
- **Deciding whether to try it?** Start at [Try it](https://docs.dumdummisha.ai/start/try).
- **Setting up your own?** Follow [Get started](https://docs.dumdummisha.ai/start/get-started), then [Make it yours](https://docs.dumdummisha.ai/use/make-it-yours) and [Put Misha to work](https://docs.dumdummisha.ai/use/workflows).
- **Checking how it works?** Read [How Misha works](https://docs.dumdummisha.ai/understand/how-it-works), [Privacy](https://docs.dumdummisha.ai/privacy), [Security](https://docs.dumdummisha.ai/security) and the [Terms of use](https://docs.dumdummisha.ai/terms).
- **Fixing or adding to the docs?** See [Contributing](#contributing).

**Download:** [Get the Mac build these docs describe](https://docs.dumdummisha.ai/start/get-started#download). More about Misha is on [dumdummisha.ai](https://dumdummisha.ai).

**Chrome or Brave:** [Install Misha Browser](https://chromewebstore.google.com/detail/misha-browser/nhedacaoeaehebjdjbppfhfcofmmijbn), then reload Slack.

<img src="https://docs.dumdummisha.ai/captures/v2-home.png" alt="Misha's Home window while it answers Emma Wong in #shop-backend: the status, two held cards under Waiting for your OK, two workers under Working now and Recently rows with their outcomes." width="640">

*Home, with made-up people.*

## Run and build

The site is VitePress at the repository root. It needs Node 24 and pnpm 11.

| Script | What it does |
| --- | --- |
| `pnpm dev` | Serves the site locally with live reload. |
| `pnpm build` | Builds the static site into `.vitepress/dist`. Vercel and CI run this, so a failing build fails the deployment. |
| `pnpm preview` | Serves the built site. |
| `pnpm typecheck` | Type-checks the VitePress config and theme. CI runs it before the build. |

## How content is organised

| Path | What lives there |
| --- | --- |
| `src/` | The pages, one Markdown file each. |
| `.vitepress/config.mts` | The sidebar that lists the pages, and the footer. |
| `.vitepress/theme/` | The theme and its styling. |
| `src/public/` | Files served as they are: screenshots in `captures/`, diagrams in `diagrams/`, fonts and icons. |
| `diagrams/` | The Mermaid sources of the diagrams. |

The first line of this README is also the site's description, so it stays one sentence with no heading above it.

## Where facts come from

Commands, paths, limits and other values from the desktop app and the browser extension are plain text in the pages. When updating the documented version, check the release links in Get started and Security and update the footer too. GitHub's Latest link skips prereleases.

## Contributing

Found something wrong? Every page has a **Suggest a change to this page** link that opens its source here. Propose the fix as a pull request.

[CONTRIBUTING.md](CONTRIBUTING.md) covers adding a screenshot, rendering a diagram and what to check after a VitePress upgrade. Everything here is public, so examples use made-up people only, and nothing private goes into a commit.

## Repositories

| Repository | What it holds | Source |
| --- | --- | --- |
| [dumdummisha/docs](https://github.com/dumdummisha/docs) (this one) | The docs site: its pages, theme, screenshots and diagrams. | Public, Apache-2.0 except the fonts and brand artwork |
| [dumdummisha/browser-extension](https://github.com/dumdummisha/browser-extension) | The Misha Browser extension that carries Slack to the app, and its native host. | Public, Apache-2.0 |
| [dumdummisha/desktop-downloads](https://github.com/dumdummisha/desktop-downloads) | Signed desktop builds as GitHub Releases, which the app also updates itself from. | Public |
| The Misha desktop app | The Mac app and its three servers (Slack, workers and code). | Private |

## Licence

Code and prose are under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for the fonts and the brand artwork.
