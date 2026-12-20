# XenoBox

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="banner-light.svg">
  <img src="banner-dark.svg" alt="XenoBox — Mac runners for GitHub Actions, built for AI coding agents">
</picture>

**Apple Silicon macOS GitHub Actions runners built for AI coding agents and iOS/macOS teams.** Your workflows stay as they are; your macOS jobs run on real Mac hardware with per-second billing, a persistent disk, and a shared cache.

[**Start with GitHub**](https://xenobox.dev) · [Docs](https://docs.xenobox.dev) · [Status](https://status.xenobox.dev) · [Pricing](https://xenobox.dev/#pricing)

---

## Why teams switch

AI coding agents open more PRs than people can review, and every one of them wants a macOS build. Queues fill, jobs wait, and every build starts on a clean machine.

XenoBox runs those jobs on Apple Silicon Macs with a $10 free credit for your first org, a sticky disk that survives between runs, and a 25GB Actions cache.

One line changes; the rest of your workflow stays.

| Feature | Details |
|---|---|
| **Runs on** | Apple Silicon M4 and M5 Pro, parallel |
| **Pricing** | $0.03/min, billed per second once pay-as-you-go is on (off by default; nothing is charged until you enable it) |
| **$10 free credit** | First GitHub org only, valid 1 month, billed per whole minute during the trial, 1 concurrent job; covers macOS builds and sticky disk over 10GB. Pay-as-you-go is OFF by default, so nothing is charged ($0.00) until you enable it. Enabling pay-as-you-go unlocks per-second billing and unlimited concurrency, billed monthly on the 1st (UTC) via Polar |
| **Sticky disk** | 10GB free per org, then $0.50/GB-month (no expiry on Pay-as-you-go; removed 24h after free trial ends without upgrading) |
| **Actions cache** | 25GB free per org (removed after 7d idle) |
| **Isolation** | Fork pull requests get read-only cache access |
| **Control** | Pay-as-you-go opt-in switch ($0.00 until enabled) and the `xenobox` CLI for sticky, cache, jobs and logs |

## Start in three lines

1. **Install the GitHub app** for your org at [xenobox.dev](https://xenobox.dev). Your first org gets a $10 free credit (1 month, whole-minute billing, 1 concurrent job) while pay-as-you-go stays off. Organizations only; personal repos work by creating a free org.
2. **Change one line** in the macOS job:

```yaml
jobs:
  build:
    runs-on: xenobox-macos-latest
```

3. **Push.** The job runs on XenoBox Mac. Logs, checks and artifacts stay in GitHub as usual.

Only the `runs-on` line changes. Steps, secrets, matrix and caching stay as they are, and Linux and Windows jobs are untouched.

## Made for agents and people

- **Coding agents:** point Claude Code, Codex, Cursor or any agent at [docs.xenobox.dev/start.md](https://docs.xenobox.dev/start.md); it installs the CLI, checks the app, migrates your workflows and starts the first build.
- **Humans:** `xenobox login`, `xenobox migrate`, `xenobox job list` from the terminal.
- **Signing and TestFlight:** on the roadmap. Check [docs](https://docs.xenobox.dev) before you plan a release pipeline around it.

## Links

- Website: [xenobox.dev](https://xenobox.dev)
- Documentation: [docs.xenobox.dev](https://docs.xenobox.dev)
- Status: [status.xenobox.dev](https://status.xenobox.dev)
- Support, refunds, security: [help@xenobox.dev](mailto:help@xenobox.dev)
