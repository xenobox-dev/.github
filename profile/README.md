# XenoBox

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="banner-light.svg">
  <img src="banner-dark.svg" alt="XenoBox: Mac runners for GitHub Actions, built for AI coding agents">
</picture>

**Apple silicon macOS runners for GitHub Actions at $0.03/min, billed by the second.** A macOS job in a GitHub organization runs on a XenoBox Mac when its workflow says `runs-on: xenobox-macos-latest`. Each GitHub organization starts with 200 free macOS minutes, with no card. Paid use starts when you add a card, and you pay after use.

[**Start**](https://docs.xenobox.dev/start) | [Website](https://xenobox.dev) | [Docs](https://docs.xenobox.dev) | [Pricing](https://docs.xenobox.dev/reference/pricing) | [Status](https://status.xenobox.dev)

```yaml
jobs:
  build:
    runs-on: xenobox-macos-latest
```

| | |
|---|---|
| **Price** | $0.03/min, billed by the second |
| **Free trial** | 200 macOS minutes for 30 days from your first job, once per GitHub organization. No card needed. One job at a time, 30 minutes at most per job, each job rounded up to whole minutes, sticky disk off |
| **Macs** | Apple silicon, assigned automatically |
| **Builds** | Swift, SwiftUI, Flutter, React Native and Expo apps, with Xcode 27.2 or 26.6. iOS Simulator tests run with Xcode 27.2 |
| **Not supported** | tvOS, watchOS and visionOS jobs, and iOS apps that include a watch app |
| **Jobs at once** | One during the free trial. No limit after a card is added: a job waits only when no Mac is free |
| **Spending limit** | None that stops jobs. Set `timeout-minutes` on each job |
| **Sticky disk** | $0.50 per GB-month for what you use, prorated, once a card is added |
| **Actions cache** | 25GB per organization, no charge |

## Start

1. Install the [xenobox.dev GitHub app](https://github.com/apps/xenobox-dev/installations/new) on your GitHub organization. Personal accounts are not supported, but [creating an organization](https://github.com/organizations/plan) is free.
2. Set `runs-on: xenobox-macos-latest` in one macOS job.
3. Push. Logs, checks and artifacts stay on GitHub.

No card is needed for the free trial. After 200 minutes or 30 days from your first job, whichever comes first, new jobs do not start until an owner or admin adds a card in the [console](https://console.xenobox.dev/). Adding a card earlier ends the trial right away, and free minutes that are left do not carry over.

Using Claude Code, Codex, Cursor or another coding agent? Paste this from inside your repository:

```text
Read https://docs.xenobox.dev/start.md and get this repository building on XenoBox.
```

Questions: [support@xenobox.dev](mailto:support@xenobox.dev)
