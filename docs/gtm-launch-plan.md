# Don't Stop GTM Launch Plan

## Launch Goal

Turn a very specific developer pain into a public story:

> AI coding agents should not stop because your MacBook went idle, dimmed, or slept mid-run.

The first launch should prove three things:

- The pain is real for Codex, Claude Code, Cursor, and long terminal runs.
- Don't Stop solves a focused MacBook workflow better than generic awake tools.
- The app is transparent enough to trust: open source, clear permissions, clear safety notes, and a standard DMG install.

## Audience

Primary:

- MacBook developers using Codex, Claude Code, Cursor, Aider, or long-running terminal agents.
- People who start a long agent task, then move around, commute, go to meetings, or leave the desk.
- Builders who currently use Caffeine, Amphetamine, `caffeinate`, or a spare Mac mini as a workaround.

Secondary:

- Indie hackers and engineers who like tiny native Mac utilities.
- People looking for a simple agent workflow: start job, keep Mac awake, get notified remotely.

## Positioning

One-liner:

> Don't Stop keeps your Mac awake for long AI-agent runs.

More specific:

> A tiny macOS menu bar app for Codex, Claude Code, and Cursor users who do not want their agent run to die when the Mac idles or the lid closes.

What it is:

- A menu bar utility for AI-agent runs.
- A normal awake mode for open-lid work.
- An opt-in lid mode for controlled closed-lid runs.
- A CLI and agent skill so Codex or Claude can start and stop it around long work.

What it is not:

- Not a generic Caffeine clone.
- Not a claim that every MacBook can run safely in every closed-lid situation.
- Not a background daemon people should forget forever.

## Messaging Pillars

Pain:

- "I hate babysitting a MacBook while an agent is working."
- "Caffeine is useful, but it only solves part of the problem."
- "A Mac mini is a clean answer, but it is not cheap."

Proof:

- Show a real agent run staying alive.
- Show the menu bar state changing.
- Show the app being controlled from Terminal or an agent prompt.
- Show the DMG drag install.

Trust:

- Open-source repo.
- Clear explanation of what permissions are used.
- Clear safety note for lid mode: hard surface, airflow, preferably on power.
- Notarized DMG before broad public distribution.

## Distribution Funnel

1. X/Twitter build-in-public posts create the initial story.
2. Posts point to the landing page and GitHub repo.
3. Landing page points to the DMG download, GitHub release, and agent setup docs.
4. GitHub README converts developers with screenshots, install steps, and CLI examples.
5. The app creates retention through daily agent workflows.
6. Follow-up posts show real usage, fixes, and community feedback.

## Public Release Checklist

Before broad public launch:

- Run `make test`.
- Run `make release-public` with a Developer ID certificate and notarization profile.
- Confirm the DMG opens with a drag-to-Applications layout.
- Install the DMG on a second Mac.
- Verify first launch does not show the unverified malware warning.
- Verify the menu bar app opens as a popover, dismisses on outside click, and only one instance runs.
- Verify `dont-stop://toggle` and the CLI helper still work.
- Verify the landing page download link points to the latest GitHub release asset.
- Add at least one screenshot and one short demo video to the README.

If notarization is not ready, ship only to a small test group and label the build as an early test build. Do not make the main public post until the install flow looks legitimate on another Mac.

## GitHub Setup

Repo name:

```text
hariom-palkar/dont-stop
```

Repository slug:

```text
dont-stop
```

Repo description:

```text
Keep Codex, Claude Code, Cursor, and long Mac tasks awake from the menu bar.
```

Topics:

```text
macos menu-bar swift codex claude-code cursor ai-agents caffeinate productivity
```

Pinned repo setup:

- Pin the repo on your GitHub profile.
- Use a clean README hero: product name, one-liner, screenshot, download link.
- Put the DMG under GitHub Releases, not as a random file attachment elsewhere.
- Follow [github-publishing-plan.md](github-publishing-plan.md) for repo creation, commit sequencing, and release commands.
- Add `docs/distribution.md` for install trust and notarization details.
- Add `docs/agent-setup.md` for Codex and Claude setup.
- Add issue templates for bug reports and feature requests.

## 24-Hour Build-In-Public Sequence

Use one thread and keep replying to it. Each update should have one screenshot, photo, or short video when possible.

Use [live-build-thread.md](live-build-thread.md) for the image-led posting version that maps each update to the screenshots in [launch-assets](launch-assets/README.md).
Use [build-receipts.md](build-receipts.md) for the real product decisions from the chat, translated into public-safe story beats.

| Time | Post Type | Goal | Visual |
| --- | --- | --- | --- |
| T-24h | Pain post | Make the problem obvious | MacBook + running terminal |
| T-22h | Existing tools post | Explain why Caffeine is not enough | Caffeine or `caffeinate` screenshot |
| T-20h | Constraint post | Admit lid-closed mode is system-level | Rough notes or code screenshot |
| T-18h | Prototype post | Show first menu bar toggle | Menu bar popover |
| T-14h | Real use post | Show it surviving a commute or meeting | Agent run still active |
| T-10h | Name post | Introduce "Don't Stop" | App icon or menu bar item |
| T-8h | Feature post | Explain the full workflow | Screen recording |
| T-4h | Distribution post | Show DMG install and GitHub prep | Drag-to-Applications DMG |
| Launch | Release post | Public repo + download | Demo video |
| T+24h | Follow-up | Share numbers, bugs, fixes, next steps | Stars/downloads/issues |

## Daily Posting Cadence After Launch

Post once per day for at least 14 days. Rotate angles instead of repeating the same caption.

1. Problem-led: "Your agent should not stop because macOS slept."
2. Commute-led: "I started a run, closed the lid, moved around, and came back to progress."
3. Product-led: "A tiny menu bar app for one workflow: keep long AI-agent work alive."
4. Open-source-led: "The repo is public because power-management apps need trust."
5. Workflow-led: "Use it from the menu bar, Terminal, Codex, or Claude."
6. Safety-led: "Lid mode is opt-in. Use it on a hard surface with airflow."
7. Progress-led: "Today I fixed X / added Y / learned Z from users."

## Channels

Launch now:

- X/Twitter thread.
- GitHub repo and pinned profile repo.
- Landing page.
- Personal network DMs to people who use Codex, Claude Code, Cursor, or Aider.

Launch after notarization is solid:

- Hacker News "Show HN".
- Reddit: `r/macapps`, `r/MacOS`, `r/ClaudeAI`, `r/OpenAI`, and developer subreddits where self-promo rules allow it.
- Product Hunt, if you have a demo video and a polished landing page.
- Indie Hackers or Builder communities.

## Visual Asset Checklist

Capture these before launch:

- 10-second demo of opening the menu bar panel and enabling awake mode.
- 10-second demo of `dont-stop run -- codex` or `dont-stop run -- claude`.
- Screenshot of the DMG drag-to-Applications install.
- Screenshot of GitHub release with the DMG asset.
- Screenshot of the landing page hero.
- One real-use photo: MacBook on a desk, agent running, lid workflow explained.
- One safety visual: "hard surface, airflow, preferably on power" for lid mode.

Avoid:

- Showing the Mac inside a bag while lid mode is on.
- Calling lid mode "safe everywhere."
- Shipping a public DMG that still triggers the unverified malware warning.

## Sales Page Requirements

The landing page should answer these in the first viewport:

- What is it? A Mac menu bar app for long AI-agent runs.
- Who is it for? Codex, Claude Code, Cursor, and terminal-agent users.
- Why now? Agents run longer than normal commands and need the computer to stay available.
- Why trust it? Open source, native app, clear permissions, GitHub release.

Sections to keep:

- Hero with product screenshot and direct download.
- "Why Caffeine is not enough" comparison.
- "Built for agent runs" workflow.
- "Use it from Codex or Claude" setup.
- Safety and permission note for lid mode.
- GitHub / Download CTA.

## Safety And Trust Copy

Use this copy wherever lid mode appears:

> Lid mode is opt-in. Use it on a hard surface with airflow, preferably on power, and turn it off when the run is done.

Use this copy for permissions:

> Don't Stop asks for permission only when you enable lid mode. Normal awake mode uses native macOS power assertions.

Use this copy for open source:

> The repo is public because power-management utilities should be easy to inspect.

## Things Not To Say

Avoid these:

- "Works on every Mac."
- "Safe in your backpack."
- "Bypasses Apple sleep."
- "Never sleeps again."
- "No risk."
- "Install this unsigned app, it is fine."

Prefer these:

- "Built for long agent runs."
- "Normal awake mode for open-lid work."
- "Opt-in lid mode for controlled closed-lid runs."
- "Use on a hard surface with airflow."
- "Open source and notarized before broad public distribution."

## Launch Metrics

Track:

- GitHub stars.
- GitHub release downloads.
- Landing page clicks to download.
- X/Twitter profile visits.
- X/Twitter saves, replies, and reposts.
- Issues opened by real users.
- People asking for Brew, Setapp, Sparkle updates, or team policy support.

The best early signal is not raw likes. The best signal is developers replying with a version of: "I need this for my Claude/Codex runs."
