# Launch Assets

This folder contains screenshots pulled from the build conversation and local machine. Use the `public-safe` assets in posts. Treat `private/` assets as local-only context for what to fix or explain, not as launch media.

## Public-Safe Assets

### `product-popover-dark.png`

![Product popover](product-popover-dark.png)

Use for:

- "First working version" post.
- Feature post about the compact menu bar UI.
- Launch page screenshot slot.

Notes:

- This is the best current product proof shot.
- It shows the actual app UI and the core toggles.

### `look-away-overlay.png`

![Look-away overlay](look-away-overlay.png)

Use for:

- Feature post about the look-away reminder.
- "Small details I added while building live" update.
- GIF/video capture prompt.

Notes:

- This is visually strong and feels like real product progress.
- If possible, recapture as a short screen recording with the eyes moving.

### `build-research-loading.png`

![Build research loading](build-research-loading.png)

Use for:

- "Researching the right UI patterns" post.
- Behind-the-scenes process update.

Notes:

- Safe because it does not reveal private project details.
- Works better as a supporting image than a launch hero.

## Inspiration Only

### `reference-glass-menu.png`

![Reference glass menu](reference-glass-menu.png)

Use for:

- Internal product direction only.

Do not use for:

- Launch proof.
- Product screenshots.
- Anything that implies this is Don't Stop.

Notes:

- This is a reference image for the glass menu style.
- It is not part of the app.

## Private Local Assets

Private screenshots live in `private/`, which is ignored by git.

### `private/internal-gatekeeper-warning.png`

Use for:

- Internal distribution planning.
- "Why notarization matters" context.

Do not post publicly unless the caption is explicitly about fixing the install flow.

Notes:

- This screenshot makes the app look untrusted.
- It should be replaced by a notarized DMG install screenshot before launch.

### `private/internal-admin-permission.png`

Use for:

- Internal permission copy decisions.

Do not post publicly.

Notes:

- It includes a local user name.
- It is scary copy from macOS and will hurt conversion if used as launch media.

## Missing Assets To Capture

Capture these before posting the launch thread:

- Clean Codex or Claude Code run with no private project names visible.
- Menu bar icon showing `Ready`, `Awake`, or `Lid`.
- DMG drag-to-Applications window after `make dmg`.
- GitHub release page with the DMG asset.
- Landing page hero in a browser.
- Short video: click menu bar icon, enable awake, start look-away break, quit.
- Short video: `dont-stop run -- codex` or `dont-stop run -- claude`.

## File Hygiene

- Keep public launch images in this folder.
- Keep private screenshots under `private/`.
- Prefix third-party inspiration with `reference-`.
- Do not post anything with private repo names, usernames, customer names, or work project names.
