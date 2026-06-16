# Don't Stop Social Copy

Use this as a ready-to-post bank for X/Twitter. Keep replying to the first post during the 24-hour build sequence so the story compounds.

For the image-led version, use [live-build-thread.md](live-build-thread.md). It maps each post to the screenshots in [launch-assets](launch-assets/README.md) and marks internal-only images that should not be posted publicly.

Replace placeholders before launch:

```text
[GITHUB_URL]
[DOWNLOAD_URL]
[LANDING_URL]
[DEMO_VIDEO]
```

## 24-Hour Build Thread

1.

I hate that a serious Codex or Claude Code session still makes me babysit my MacBook.

The agent is doing real work, but I still need to keep the lid open, keep the Mac awake, and hope macOS does not decide the run is done.

2.

Caffeine and `caffeinate` are great, but they only solve half the problem.

They help with idle sleep. They do not make the whole "start an agent run, close the laptop, move around, come back later" workflow feel reliable.

3.

The expensive answer is a Mac mini sitting somewhere, always on.

I want the cheaper answer: my MacBook should keep running the agent until I tell it to stop.

4.

I found a way to make this work.

It is deeper than a normal "keep awake" toggle, so I am solving it for myself first, then I will decide how much of it is safe enough to ship publicly.

5.

First prototype works:

- menu bar app
- one toggle to keep the Mac awake
- optional screen behavior
- timer
- agent-friendly CLI

Now testing the lid workflow.

Visual: menu bar popover screenshot.

6.

Wild moment: I started an agent run, left the desk, and it kept going.

This is the first time my laptop felt less like a machine I had to babysit and more like a worker I could leave with a task.

Visual: terminal with an agent run still active.

7.

I am calling it Don't Stop.

Tiny Mac menu bar app for long Codex, Claude Code, Cursor, and terminal-agent runs.

The whole job is simple: keep the run alive until you tell it to stop.

Visual: app icon or menu bar item.

8.

Adding the bits that make it feel like an actual product:

- compact menu bar UI
- normal awake mode
- opt-in lid mode
- display can sleep or stay on
- timer
- Codex and Claude skill
- look-away reminder for long sessions

9.

The Codex/Claude skill part is the one I am most excited about.

Instead of remembering to click a utility before every long run, the agent can start Don't Stop, run the job, then release it when done.

10.

I am packaging it properly now:

- public repo
- release DMG
- drag to Applications install
- landing page
- docs for Codex and Claude setup

I want the install to feel like a real Mac app, not a random script.

Visual: DMG install screenshot.

11.

Would you use this?

Don't Stop keeps long AI-agent runs alive on your Mac.

GitHub: [GITHUB_URL]
Download: [DOWNLOAD_URL]
Demo: [DEMO_VIDEO]

Reply with the agent you use most: Codex, Claude Code, Cursor, Aider, or something else.

## Feature Posts

### Menu Bar Workflow

Don't Stop lives in the menu bar because this should not become another app you manage.

One small status:

- Ready
- Awake
- Lid

Click, choose the mode, get back to the agent run.

Visual: menu bar item and popover.

### Lid Mode

The feature I wanted most:

Start a long agent run, enable lid mode, and let the Mac keep working while closed.

It is opt-in for a reason. Use it on a hard surface with airflow, preferably on power.

Visual: lid mode toggle plus safety note.

### Codex And Claude Skill

I added a Don't Stop skill for Codex and Claude Code.

Prompt:

> Use Don't Stop while this task runs. Keep the Mac awake and release it when the command finishes.

The utility should fit the agent workflow, not create another checklist.

Visual: `docs/agent-setup.md` or terminal install.

### Look-Away Reminder

Small feature for long runs:

Every 25 minutes, Don't Stop can throw a full-screen look-away reminder with animated eyes and a 30-second timer.

The Mac keeps working. You stop staring at the run.

Visual: look-away screen recording.

### Install Trust

I am making the release flow feel like a normal Mac app:

- public GitHub repo
- GitHub Releases
- DMG with drag to Applications
- notarized build before broad public launch

Power-management tools need trust.

Visual: GitHub release and DMG.

## Daily Caption Variants

### Problem-Led

I built a tiny Mac app because my AI agents kept losing time to sleep.

Don't Stop keeps Codex, Claude Code, Cursor, and terminal runs awake until you tell them to stop.

[LANDING_URL]

### Commute-Led

Started an agent run before leaving.

Closed the Mac.

Came back and it was still working.

This is the workflow I wanted from day one of using AI coding agents.

[LANDING_URL]

### Caffeine-Led

Caffeine is great for idle sleep.

Don't Stop is for the AI-agent era: menu bar control, optional lid mode, CLI, and Codex/Claude skill support.

[LANDING_URL]

### Mac Mini-Led

I wanted a Mac mini just to keep AI agents running.

Instead I built a tiny Mac menu bar app.

Don't Stop keeps long agent runs alive from your MacBook.

[LANDING_URL]

### Open-Source-Led

I made Don't Stop open source because a Mac power utility should be inspectable.

If you run Codex, Claude Code, or Cursor on a MacBook, I would love feedback.

[GITHUB_URL]

### Workflow-Led

My new agent workflow:

1. Start Codex or Claude.
2. Tell it to use Don't Stop.
3. Let the run continue.
4. Come back to progress instead of a sleeping Mac.

[LANDING_URL]

### Safety-Led

Don't Stop has normal awake mode for open-lid work and opt-in lid mode for controlled closed-lid runs.

Lid mode is not for backpacks or blocked airflow. Use a hard surface, ideally on power.

[LANDING_URL]

## Launch-Day Post

I built Don't Stop.

It is a tiny Mac menu bar app that keeps Codex, Claude Code, Cursor, and long terminal runs awake until you tell them to stop.

Why:

- I was tired of babysitting my MacBook during agent runs
- Caffeine only solved part of the workflow
- a Mac mini felt too expensive for this one job

What it does:

- keep-awake toggle
- optional display behavior
- timer
- opt-in lid mode
- CLI helper
- Codex and Claude skill
- look-away reminder

GitHub: [GITHUB_URL]
Download: [DOWNLOAD_URL]
Demo: [DEMO_VIDEO]

Would love feedback from anyone running agents on a MacBook.

## Short Replies To Use

When someone asks "How is this different from Caffeine?":

> Caffeine is great for idle sleep. Don't Stop is focused on AI-agent runs: menu bar state, CLI wrapper, Codex/Claude skill, timer, and opt-in lid mode.

When someone asks "Is lid mode safe?":

> It is opt-in and should be used on a hard surface with airflow, preferably on power. I am being careful with the copy because I do not want people using it in a bag or anywhere heat can build up.

When someone asks "Why not just use a Mac mini?":

> That works, but it is expensive if the only job is "keep agent runs alive." This is for people who want the MacBook they already use to handle that workflow.

When someone asks "Can Codex or Claude start it?":

> Yes. The repo includes a small skill and CLI helper so an agent can start Don't Stop before a long command and release it afterward.

When someone asks "Is it open source?":

> Yes. Power-management utilities need trust, so the repo is public and the release is distributed through GitHub.

## Post Ideas For Updates

- "I fixed the app running twice. macOS menu bar apps need single-instance protection."
- "I added outside-click dismissal because a menu bar utility should disappear like a menu."
- "I added a drag-to-Applications DMG because install trust matters."
- "I added a Codex/Claude skill because the app should fit the agent workflow."
- "I added look-away reminders because long runs make you stare at progress bars for no reason."
- "I am holding broad distribution until the DMG is notarized. The app can work before that, but trust matters."
