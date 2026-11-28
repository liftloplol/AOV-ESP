# AOV Hack — SwiftUI prototype

Dark-themed, standalone iOS interface prototype for iOS 18+. The map markers are illustrative placeholders and the zoom slider changes only the preview in this app. This project does **not** inspect or modify Arena of Valor, read game memory, reveal live opponent positions, or change the game's camera.

## Build on GitHub Actions

1. Upload this repository's contents to your GitHub repository (keep the `.github/workflows/build.yml` path).
2. Open **Actions** → **Build AOV Hack iOS** → **Run workflow**.
3. Without signing credentials, the workflow builds and uploads an unsigned iOS Simulator `.app` artifact. This is not installable on a physical iPhone.
4. To produce an installable `.ipa`, configure the signing secrets below.

## Required GitHub Actions secrets for device IPA

Create a valid Apple Development signing identity and a provisioning profile for bundle ID `com.liftloplol.aovhack`. The profile must include the devices you intend to install on.

In repository **Settings → Secrets and variables → Actions**, add:

- `IOS_P12_BASE64`: base64-encoded `.p12` certificate file.
- `IOS_P12_PASSWORD`: password used when exporting the `.p12`.
- `IOS_PROFILE_BASE64`: base64-encoded `.mobileprovision` profile.
- `APPLE_TEAM_ID`: your Apple Developer Team ID.
- `IOS_PROFILE_NAME`: the provisioning profile name as it appears in the profile.

Example base64 encoding on macOS/Linux:

```sh
base64 -i certificate.p12 | tr -d '\n'
base64 -i profile.mobileprovision | tr -d '\n'
```

Treat signing files and passwords as private credentials. Never commit them to the repository. An Apple Developer membership is generally required for the standard development signing workflow.

## Project generation

This repository uses XcodeGen. GitHub Actions installs it and generates `AOVHack.xcodeproj` from `project.yml`, then builds using Xcode on a macOS runner.

To change the app's bundle identifier, update `PRODUCT_BUNDLE_IDENTIFIER` in `project.yml` and the matching provisioning-profile mapping in the workflow.
