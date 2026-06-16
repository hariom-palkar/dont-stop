# GitHub Publishing Plan

This plan is based on the current local git state.

## Current Repo State

Current branch:

```text
main
```

Current committed history:

```text
8270f7c Polish Don't Stop app and agent workflow
70cd1c3 Initial clean menu bar app
```

Side branch:

```text
codex/control-center-experiment
6dac5e3 Add Control Center experiment
```

Remote configured locally:

```text
origin https://github.com/hariom-palkar/dont-stop.git
```

Important current finding:

- `gh auth status` is logged in as `hariom-palkar`.
- The public repo was created under `hariom-palkar/dont-stop`.

## Branch Strategy

Use `main` as the public release branch.

Keep this branch local or separate for now:

```text
codex/control-center-experiment
```

Reason:

- The Control Center experiment is useful research.
- It should not ship as part of the public launch because native third-party Control Center integration is not currently a supported product promise.
- We can reference the learning in docs, but not expose it as a launch feature.

## Recommended Commit Stack

The current dirty tree should become two commits.

### Commit 1: Product Polish

Message:

```text
fix: polish menu bar popover behavior
```

Files:

```text
Sources/DontStop/main.swift
```

What this commit says:

- Improve status item click behavior.
- Prevent immediate reopen after closing the popover.
- Keep the popover open when interacting with its menu bar anchor.
- Improve the agent setup nudge presentation.

Verification before commit:

```bash
make test
make build
```

Staging:

```bash
git add Sources/DontStop/main.swift
git commit -m "fix: polish menu bar popover behavior"
```

### Commit 2: Launch Plan And Assets

Message:

```text
docs: add launch asset pack and GitHub plan
```

Files:

```text
.gitignore
docs/build-receipts.md
docs/distribution.md
docs/github-publishing-plan.md
docs/gtm-launch-plan.md
docs/live-build-thread.md
docs/social-posts.md
docs/launch-assets/README.md
docs/launch-assets/build-research-loading.png
docs/launch-assets/look-away-overlay.png
docs/launch-assets/product-popover-dark.png
docs/launch-assets/reference-glass-menu.png
```

What this commit says:

- Add a GTM launch plan.
- Add ready-to-post social copy.
- Add an image-led live build thread.
- Add public-safe launch assets.
- Add build receipts from the product iteration.
- Add a GitHub creation, commit, and release plan.
- Keep private warning screenshots out of the public repo.

Verification before commit:

```bash
find docs/launch-assets -maxdepth 1 -type f | sort
git status --short --ignored docs/launch-assets
```

Staging:

```bash
git add .gitignore \
  docs/build-receipts.md \
  docs/distribution.md \
  docs/github-publishing-plan.md \
  docs/gtm-launch-plan.md \
  docs/live-build-thread.md \
  docs/social-posts.md \
  docs/launch-assets/README.md \
  docs/launch-assets/build-research-loading.png \
  docs/launch-assets/look-away-overlay.png \
  docs/launch-assets/product-popover-dark.png \
  docs/launch-assets/reference-glass-menu.png

git commit -m "docs: add launch asset pack and GitHub plan"
```

Do not stage:

```text
docs/launch-assets/private/
```

## GitHub Repo Creation

Target public repo:

```text
hariom-palkar/dont-stop
```

First verify access:

```bash
gh auth status
gh repo view hariom-palkar/dont-stop
```

If the repo already exists:

```bash
git remote set-url origin https://github.com/hariom-palkar/dont-stop.git
git push -u origin main
```

If the repo does not exist and the current GitHub auth can create it:

```bash
gh repo create hariom-palkar/dont-stop \
  --public \
  --description "Keep Codex, Claude Code, Cursor, and long Mac tasks awake from the menu bar."

git remote set-url origin https://github.com/hariom-palkar/dont-stop.git
git push -u origin main
```

## Public Repo Settings

Set the repo description:

```text
Keep Codex, Claude Code, Cursor, and long Mac tasks awake from the menu bar.
```

Set topics:

```text
macos
menu-bar
swift
codex
claude-code
cursor
ai-agents
caffeinate
productivity
```

Recommended toggles:

- Enable Issues.
- Enable Discussions only after launch traffic starts.
- Keep Wiki off.
- Add branch protection after the first public release, not before.

Profile:

- Pin `hariom-palkar/dont-stop`.
- Add a clean repo social preview image after the landing visuals are final.

## Release Strategy

Do not attach the unnotarized build to the broad public launch.

The malware warning on another Mac is expected until the app is distributed as a Developer ID signed, notarized, and stapled DMG. This machine currently has an `Apple Development` identity, but no `Developer ID Application` identity, so repo publishing can happen now while the public no-warning DMG waits for Apple Developer signing credentials.

Use this order:

1. Commit product polish.
2. Commit launch docs and public-safe assets.
3. Push `main`.
4. Build the notarized DMG.
5. Create GitHub release `v1.0.0`.
6. Update landing page download link.
7. Post the launch thread.

Public release command after notarization:

```bash
make test
make release-public \
  SIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)" \
  NOTARY_PROFILE="dont-stop-notary"

gh release create v1.0.0 "dist/Don't Stop-1.0.dmg" \
  --repo hariom-palkar/dont-stop \
  --title "Don't Stop 1.0.0" \
  --notes "Native macOS menu bar app for keeping Codex, Claude Code, Cursor, and long terminal runs awake."
```

If notarization is not ready, use a private/test DMG only:

```bash
make dmg
```

Then share manually with testers and make the public launch wait.

## README Launch Requirements

Before pushing public:

- Add a hero screenshot.
- Add a direct download link placeholder or release link.
- Add install steps.
- Add the safety note for lid mode.
- Add the Codex/Claude skill setup link.
- Add the CLI wrapper examples.
- Add an honest "notarized release required for public install trust" note until the DMG is notarized.

## What Not To Commit Publicly

Do not commit:

- `dist/`
- `build/`
- `.build/`
- private screenshots under `docs/launch-assets/private/`
- screenshots with local usernames, private repos, customer names, email, calendar, or work projects
- unsigned/unnotarized DMG as a repo file

Use GitHub Releases for the DMG.
