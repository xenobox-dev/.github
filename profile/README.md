# XenoBox

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="banner-light.svg">
  <img src="banner-dark.svg" alt="XenoBox: Mac runners for GitHub Actions, built for AI coding agents">
</picture>

**Apple silicon macOS runners for GitHub Actions at $0.03/min, billed by the second.** A macOS job in a GitHub organization runs on a XenoBox Mac when its workflow says `runs-on: xenobox-macos-latest`. Each new GitHub organization gets $10 of free credit, with no card. After that you add prepaid credit, and nothing is charged automatically.

[**Start**](https://docs.xenobox.dev/start) | [Website](https://xenobox.dev) | [Docs](https://docs.xenobox.dev) | [Pricing](https://docs.xenobox.dev/reference/pricing) | [Status](https://status.xenobox.dev)

```yaml
jobs:
  build:
    runs-on: xenobox-macos-latest
```

| | |
|---|---|
| **Price** | $0.03/min, billed by the second |
| **Free credit** | $10 once per new GitHub organization, no card. It pays for Mac time and sticky disk |
| **Paid use** | Prepaid credit, one-time purchases from $20. Credit you buy does not expire |
| **Macs** | Apple silicon, assigned automatically |
| **Builds** | Swift, SwiftUI, Flutter, React Native and Expo apps, with Xcode 27.2 or 26.6. iOS Simulator tests run with Xcode 27.2 |
| **Not supported** | tvOS, watchOS and visionOS simulators and tests, and builds for these platforms with Xcode 26.6. Building or archiving for them works with Xcode 27 |
| **Jobs at once** | No fixed limit. Each additional job needs at least $0.03 of credit, and a job waits only when no Mac is free |
| **When credit reaches $0** | Running jobs stop and new jobs do not start until an owner or admin adds credit |
| **Sticky disk** | $0.50 per GB-month, prorated: charged each hour on that hour's peak size, from your credit |
| **Actions cache** | 25GB per organization, no charge |

## Start

1. Install the [xenobox.dev GitHub app](https://github.com/apps/xenobox-dev/installations/new) on your GitHub organization. XenoBox is a business service for GitHub organizations only. Personal accounts are not supported, but [creating a GitHub organization](https://github.com/organizations/plan) is free and takes about 30 seconds.
2. Set `runs-on: xenobox-macos-latest` in one macOS job.
3. Push. Logs, checks and artifacts stay on GitHub.

No card is needed to start with the free credit. To keep going after it, an owner or admin adds credit in the [console](https://console.xenobox.dev/).

Using Claude Code, Codex, Cursor or another coding agent? Paste this from inside your repository:

```text
Read https://docs.xenobox.dev/start.md and get this repository building on XenoBox.
```

Questions: [support@xenobox.dev](mailto:support@xenobox.dev)
