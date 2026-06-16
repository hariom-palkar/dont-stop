# Live Build Thread

This is the image-led version of the launch thread. It is designed to look like a real few-hour build because it follows the actual product path from the chat:

1. Pain: agents stop when the Mac sleeps.
2. Research: existing awake tools solve only part of it.
3. Prototype: compact menu bar app.
4. Product detail: glass-style UI, toggles, look-away break.
5. Trust work: DMG, notarization, GitHub release.
6. Launch: public repo and download.

Use this as a posting script. Replace placeholders before posting.

```text
[GITHUB_URL]
[DOWNLOAD_URL]
[LANDING_URL]
[DEMO_VIDEO]
```

## Post 1: Pain

Text:

> I hate that a real Codex or Claude Code session still makes me babysit my MacBook.
>
> The agent is doing real work, but I still need to keep the lid open, keep the Mac awake, and hope macOS does not sleep mid-run.
>
> Going to try building the tiny Mac utility I want today.

Image:

- Recapture a clean Codex or Claude screen with no private project names.
- Do not use the existing desktop Codex screenshots because they show personal workspace/project details.

## Post 2: Why Existing Tools Feel Incomplete

Text:

> Caffeine and `caffeinate` are useful, but they were built for a different era.
>
> AI agents run for longer, branch into multiple steps, and often need the Mac to stay available while I am not sitting there.
>
> The job is simple: do not stop until I say stop.

Image:

- Optional: terminal with `caffeinate` and a short note.
- Better: no image, keep this as a text reply under Post 1.

## Post 3: Researching The UX

Text:

> Spending time on the UI because this cannot feel like a random power script.
>
> It should feel like a small Mac control: menu bar first, compact, fast, and obvious.

Image:

![Build research loading](launch-assets/build-research-loading.png)

Internal reference:

- `launch-assets/reference-glass-menu.png` was the visual direction.
- Do not post it as product proof.

## Post 4: First Working Control Panel

Text:

> First working version:
>
> - Mac stays awake
> - screen can sleep or stay on
> - auto-stop timer
> - optional lid mode for long runs
>
> This is already closer to the workflow I wanted than a generic keep-awake toggle.

Image:

![Product popover](launch-assets/product-popover-dark.png)

## Post 5: Naming

Text:

> Calling it Don't Stop.
>
> Tiny Mac menu bar app for long Codex, Claude Code, Cursor, and terminal-agent runs.
>
> It has one job: keep the run alive until you tell it to stop.

Image:

- Use the product popover again if you do not have a better menu bar/status screenshot yet.
- Better: capture the menu bar icon with status text.

## Post 6: Lid Mode Honesty

Text:

> The lid-closed part is the hard bit.
>
> Normal awake mode is a native macOS power assertion. Lid mode is deeper, so I am keeping it opt-in with clear safety copy.
>
> Hard surface. Airflow. Preferably power. Turn it off when done.

Image:

- Use the product popover if lid mode is visible.
- Do not use `private/internal-admin-permission.png` publicly.

## Post 7: Look-Away Reminder

Text:

> Added a small feature for the way I actually work:
>
> If an agent is running for a while, Don't Stop can show a full-screen look-away break.
>
> The Mac keeps working. I stop staring at the run.

Image:

![Look-away overlay](launch-assets/look-away-overlay.png)

Better:

- Recapture this as a short video so the eyes move.

## Post 8: Agent Integration

Text:

> Added Codex and Claude support.
>
> Instead of remembering to click a utility, the agent can start Don't Stop before a long command and release it when the job ends.
>
> This is the part that makes it feel built for agents, not just another Mac awake app.

Image:

- Capture a clean terminal:

```bash
dont-stop run -- codex
dont-stop run -- claude
```

- Or show `docs/agent-setup.md`.

## Post 9: Install Trust

Text:

> Packaging matters.
>
> I want this to install like a real Mac app:
>
> - GitHub release
> - DMG
> - drag to Applications
> - notarized before broad public launch
>
> Power-management tools need trust.

Image:

- Capture the DMG drag-to-Applications window.
- Do not use `private/internal-gatekeeper-warning.png` as launch media. It is a reminder to fix notarization.

## Post 10: Launch

Text:

> I built Don't Stop.
>
> Tiny Mac menu bar app that keeps Codex, Claude Code, Cursor, and long terminal runs awake until you tell them to stop.
>
> GitHub: [GITHUB_URL]
> Download: [DOWNLOAD_URL]
> Demo: [DEMO_VIDEO]
>
> If you run AI agents on a MacBook, I would love feedback.

Image:

- Use a short demo video as the main launch asset.
- Fallback: product popover plus GitHub release screenshot.

## Post 11: Follow-Up After 24 Hours

Text:

> 24h update on Don't Stop:
>
> - [X] downloads
> - [Y] GitHub stars
> - [Z] bugs found
> - fixed [BUG]
> - next: [NEXT_FEATURE]
>
> Best feedback so far: people do not want another utility. They want agent runs to finish.

Image:

- GitHub stars/downloads screenshot.
- Issue list or changelog screenshot.

## What To Capture In The Next 2 Hours

Highest priority:

1. Clean menu bar status screenshot.
2. Clean app popover screenshot after final UI polish.
3. DMG drag-to-Applications screenshot.
4. Clean terminal wrapper screenshot.
5. 15-second launch demo video.

Nice to have:

1. Photo of MacBook on desk while a run continues.
2. GitHub release screenshot.
3. Landing page hero screenshot.
4. Short clip of look-away eyes moving.

## Authenticity Rules

- Show actual build progress, but do not post scary install warnings as the main story.
- Do not pretend the reference glass UI is the app.
- Do not show private repos, customer names, email, or personal calendar items.
- Do not oversell lid mode as universally safe.
- Keep captions in first person. The story is stronger as "I had this pain, built the tool, here is the proof."
