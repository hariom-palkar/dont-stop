# Build Receipts

Use this as the source of truth for "building this live" posts. These are the real product beats from the chat, translated into public-safe story moments.

## 1. The Original Pain

What happened:

- Normal app sleep assertions cannot reliably keep a MacBook awake after lid close.
- The need was still real: Codex, Claude Code, and Cursor runs should not die because the laptop sleeps.
- The first position was not "generic awake app." It was "keep my AI agents running until I tell them to stop."

Public post angle:

> I do not want to babysit a MacBook while an AI agent works. If I start a serious Codex or Claude run, it should keep going until I stop it.

Asset:

- Capture a clean Codex or Claude run with no private project names.

## 2. Learning From StayAwake

What happened:

- StayAwake proved the lid-closed workflow was possible with a system-level power setting.
- That changed the product from "maybe impossible" to "possible, but needs trust and safety."
- The app adopted normal awake assertions for open-lid work and opt-in lid mode for closed-lid work.

Public post angle:

> I found the line between a normal keep-awake utility and the AI-agent workflow. Idle sleep is one problem. Lid-closed runs are a different problem.

Asset:

- No third-party screenshot needed.
- Use the product popover once lid mode is visible.

## 3. UI Direction Shift

What happened:

- The first UI was too large, too heavy, and not enough like a Mac menu bar control.
- The target shifted toward a compact glass-style popover with native-feeling switches, smaller text, and no big title area.
- The top "Don't Stop" header and extra status labels were removed because they wasted space.

Public post angle:

> Spent more time on the menu bar UI than expected. This should feel like a control, not a settings app.

Assets:

- Public-safe: `launch-assets/product-popover-dark.png`.
- Inspiration only: `launch-assets/reference-glass-menu.png`.

## 4. Naming And Copy Got Simpler

What happened:

- Labels like "Keep Mac awake" and "Lid closed mode" were confusing.
- Copy moved toward direct user outcomes:
  - `Mac stays awake`
  - `Screen`
  - `Auto stop`
  - `Run with lid closed`
- Safety copy became short and visible: heat risk, power recommended.

Public post angle:

> Naming took longer than code. The user should know exactly what happens before touching a power-management toggle.

Asset:

- Product popover screenshot.

## 5. Permission Friction

What happened:

- Lid mode was asking for admin permission repeatedly.
- The product direction became: ask once, remember permission, do not interrupt every toggle.
- Internal permission screenshots are scary and should not be part of launch marketing.

Public post angle:

> Power tools need trust. I am making the permission flow explicit, scoped, and boring.

Assets:

- Local private only: `launch-assets/private/internal-admin-permission.png`.
- Do not post publicly.

## 6. Menu Bar Behavior

What happened:

- The app needed to open from the menu bar, not as a normal window.
- It also needed to disappear when clicking outside, because that is how real menu bar controls behave.
- A quit button came back after testing, and look-away controls were placed beside it.

Public post angle:

> Tiny detail, big feel: the popover now behaves like a menu. Click outside and it gets out of the way.

Asset:

- Capture a short screen recording of open, click outside, reopen.

## 7. Look-Away Reminder

What happened:

- The reminder was added for long agent runs.
- It became more visual with eyes above "Look away" and a countdown.
- This is one of the strongest social visuals because it is easy to understand instantly.

Public post angle:

> The Mac keeps working. I stop staring at progress bars.

Asset:

- Public-safe: `launch-assets/look-away-overlay.png`.
- Better: recapture as video with moving eyes.

## 8. Agent Skill

What happened:

- Don't Stop gained a Codex/Claude skill so agents can start and stop awake sessions around long commands.
- This made the app feel built for AI-agent workflows, not just humans clicking a utility.

Public post angle:

> The best version is when the agent starts the keep-awake session itself and cleans up after the run.

Asset:

- Capture clean terminal or docs:

```bash
dont-stop run -- codex
dont-stop run -- claude
```

## 9. Control Center Reality

What happened:

- A native third-party Control Center tile was investigated.
- The supported path is Shortcuts/URL commands, not direct Control Center integration.
- This should not be a launch promise.

Public post angle:

> macOS does not expose every integration I wanted, so I am keeping the supported path simple: menu bar, URL commands, CLI, and Shortcuts.

Asset:

- Optional: Shortcuts setup screenshot after creating a clean one.

## 10. Distribution Trust

What happened:

- A DMG was added so install can look like a real Mac app.
- A second Mac showed the Gatekeeper "could not verify" warning.
- That made notarization a launch blocker for broad distribution.

Public post angle:

> The app can work and still not be launch-ready. For a Mac power utility, the install flow has to feel trustworthy too.

Assets:

- Local private only: `launch-assets/private/internal-gatekeeper-warning.png`.
- Public replacement needed: notarized DMG drag-to-Applications screenshot.

## 11. Landing Page

What happened:

- A sales landing page was added.
- The positioning shifted from "technical workaround" to "Mac utility for AI-agent runs."
- The page should avoid implementation details and focus on outcome, trust, and workflow.

Public post angle:

> The landing page is not selling a power setting. It is selling one feeling: start the agent, leave it running, come back to progress.

Asset:

- Capture current landing page hero.

## Public Story Arc

Use this order:

1. Pain.
2. Existing tools only solve half.
3. Research and constraints.
4. First working UI.
5. Lid mode honesty.
6. Look-away detail.
7. Agent skill.
8. Install trust.
9. Launch.
10. 24h update.

## Public-Safe Claims

Safe:

- "Keeps long AI-agent runs awake."
- "Normal awake mode uses native macOS power assertions."
- "Lid mode is opt-in."
- "Use lid mode on a hard surface with airflow, preferably on power."
- "Open source."
- "Built for Codex, Claude Code, Cursor, and terminal-agent runs."

Avoid:

- "Safe in a bag."
- "Works on every Mac."
- "Bypasses Apple."
- "No risk."
- "Never sleeps."
- "No permissions needed."
