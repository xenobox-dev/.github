# XenoBox

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="banner-light.svg">
  <img src="banner-dark.svg" alt="XenoBox: Mac runners for GitHub Actions, built for AI coding agents">
</picture>

**Apple silicon macOS runners for GitHub Actions at $0.03/min, billed by the second.** Change one line and your macOS jobs run on XenoBox Macs. The rest of your workflow stays as it is.

[**Start**](https://docs.xenobox.dev/start) · [Website](https://xenobox.dev) · [Docs](https://docs.xenobox.dev) · [Pricing](https://docs.xenobox.dev/reference/pricing) · [Status](https://status.xenobox.dev)

```yaml
jobs:
  build:
    runs-on: xenobox-macos-latest
```

| | |
|---|---|
| **Price** | $0.03/min, billed by the second |
| **Macs** | Apple M4 or M5 Pro, assigned automatically |
| **Jobs at once** | No limit. A job waits only when no Mac is free |
| **Sticky disk** | 10GB free per organization, then $0.50 per GB-month |
| **Actions cache** | 25GB free per organization |

## Start

1. Install the [xenobox.dev GitHub app](https://github.com/apps/xenobox-dev/installations/new) on your GitHub organization.
2. Set up billing in the [console](https://console.xenobox.dev/).
3. Set `runs-on: xenobox-macos-latest` in your macOS jobs and push. Logs, checks and artifacts stay on GitHub.

Using Claude Code, Codex, Cursor or another coding agent? Paste this from inside your repository:

```text
Read https://docs.xenobox.dev/start.md and get this repository building on XenoBox.
```

Questions: [support@xenobox.dev](mailto:support@xenobox.dev)
