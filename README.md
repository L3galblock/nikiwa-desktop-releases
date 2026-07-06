# Nikiwa Desktop — Releases

Signed installers for **Nikiwa Desktop** (macOS, Windows, Linux) and the auto-update feed.

Builds are produced automatically by CI from the private source repository and published
here. This repository hosts **only** release artifacts — there is no source code.

## Download

Grab the latest installer from the [**Releases**](../../releases/latest) page:

| Platform | File |
|----------|------|
| macOS (Apple Silicon) | `Nikiwa-<version>-arm64.dmg` |
| macOS (Intel) | `Nikiwa-<version>.dmg` |
| Windows | `Nikiwa Setup <version>.exe` |
| Linux | `Nikiwa-<version>.AppImage` / `.deb` |

## Auto-update

The app checks this repository on launch and updates itself in the background. The
`latest*.yml` manifests and `update-policy.json` attached to each release drive that flow.
