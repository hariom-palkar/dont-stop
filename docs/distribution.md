# Distribution

Don't Stop can be shared for internal testing with an ad-hoc signed DMG, but public distribution needs Apple Developer ID signing and notarization. Without notarization, another Mac can show: "Apple could not verify Don't Stop is free of malware."

## Internal Test DMG

Creates a DMG with a standard drag-to-Applications layout:

```bash
make dmg
```

## Public DMG

Prerequisites:

1. Apple Developer Program membership.
2. A `Developer ID Application` certificate installed in Keychain.
3. A notarytool keychain profile:

```bash
xcrun notarytool store-credentials dont-stop-notary \
  --apple-id "you@example.com" \
  --team-id "TEAMID" \
  --password "app-specific-password"
```

Then build, sign, notarize, staple, and verify:

```bash
make release-public \
  SIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)" \
  NOTARY_PROFILE="dont-stop-notary"
```

After that, distribute `dist/Don't Stop-1.0.dmg`.

## Why The Malware Warning Appears

The warning shown on another Mac means the app was not distributed as a Developer ID signed and notarized build. Ad-hoc signing and local Apple Development signing are useful for testing, but they do not create a public download that Gatekeeper can verify.

Current local signing check:

```bash
security find-identity -v -p codesigning
```

This Mac currently has an `Apple Development` identity, but no `Developer ID Application` identity. Public no-warning distribution needs a Developer ID certificate from the Apple Developer Program plus a notarytool profile.

Official Apple references:

- [Notarizing macOS software before distribution](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)
- [Customizing the notarization workflow](https://developer.apple.com/documentation/security/customizing-the-notarization-workflow)
- [Resolving common notarization issues](https://developer.apple.com/documentation/security/resolving-common-notarization-issues)

## Public Launch

GitHub publishing should target `hariom-palkar/dont-stop`.

This local checkout already has `origin` set to:

```text
https://github.com/hariom-palkar/dont-stop.git
```

Before pushing, verify the repo exists and the current GitHub auth can access it:

```bash
gh auth status
gh repo view hariom-palkar/dont-stop
```

If it does not exist, create it under the same owner:

```bash
gh repo create hariom-palkar/dont-stop \
  --public \
  --description "Keep Codex, Claude Code, Cursor, and long Mac tasks awake from the menu bar."

git remote set-url origin https://github.com/hariom-palkar/dont-stop.git
git push -u origin main
```

After the notarized DMG exists, create the release:

```bash
gh release create v1.0 "dist/Don't Stop-1.0.dmg" \
  --repo hariom-palkar/dont-stop \
  --title "Don't Stop 1.0" \
  --notes "Native macOS menu bar app for keeping Codex, Claude Code, Cursor, and long terminal runs awake."
```

Use these docs when the notarized DMG is ready:

- [GTM launch plan](gtm-launch-plan.md)
- [Social post bank](social-posts.md)
- [GitHub publishing plan](github-publishing-plan.md)
- [Live build thread](live-build-thread.md)
- [Build receipts](build-receipts.md)
- [Launch asset manifest](launch-assets/README.md)
