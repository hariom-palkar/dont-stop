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

## Public Launch

Use these docs when the notarized DMG is ready:

- [GTM launch plan](gtm-launch-plan.md)
- [Social post bank](social-posts.md)
