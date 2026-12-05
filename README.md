# STEVORA iOS — legacy / compatibility & CI repository

> **Repository role snapshot: 2026-12-06.** This is the earlier Home Assistant iOS fork carrying STEVORA device and CI experiments. **Current private STEVORA product development is in [stevora-ios-private](https://github.com/stefan1318/stevora-ios-private).**

## What to use this repository for

- Audit the earlier `feature/stevora-os-dev4-ios-sync` integration and the legacy `feature/stevora-ios` product work.
- Preserve the original AltServer/AltStore install baseline and the unsigned Mac device IPA build/provenance work.
- Review [CI isolation PR #5](https://github.com/stefan1318/HA_iOS/pull/5) and [unsigned IPA provenance PR #7](https://github.com/stefan1318/HA_iOS/pull/7), both under review rather than shipped by default.
- Do **not** mistake upstream `main` (Home Assistant for Apple Platforms) for a finished STEVORA IPA, or upstream App Store/TestFlight badges for STEVORA distribution.

## Current development direction

**STEVORA Ecosystem has three user-facing products:** OS, Android and iOS. The OS is the future source of truth for capability discovery, rooms/devices, roles, names and permissions. This older iOS worktree is a compatibility/migration and release-evidence source, **not an independent second iOS product roadmap**. For new UI work and native app changes see [private iOS](https://github.com/stefan1318/stevora-ios-private/pulls).

## Documentation / Wiki

[Wiki home](docs/wiki/Home.md) · [Legacy build and IPA evidence](docs/wiki/Legacy-Build-and-IPA.md) · [Migration and security](docs/wiki/Migration-and-Security.md) · [STEVORA agent supplement](STEVORA_AGENTS.md).

These are versioned source files ready for GitHub Wiki publication. The separate native Wiki has **not** been written by these commits.

## Build and installation caution

This codebase uses `HomeAssistant.xcodeproj`, Swift Packages and Bundler. Find actual schemes with `xcodebuild -list -project HomeAssistant.xcodeproj`. Use a branch-specific workflow to create and inspect an **unsigned `iphoneos` IPA**; no production signing, automatic AltStore install or App Store upload is implied. Check binary architecture, bundle ID, entitlements, checksum and provenance before a physical-device test.

**Current OS backlight design (approved 2026-12-03/04):** a verified parent-device capability, not a standalone UI tile. Older absolute bans in historic policy files are superseded in the active OS specification. Do not claim legacy clients implement the new behavior without testing.

## Related repositories

[STEVORA OS](https://github.com/stefan1318/stevora-home-assistant-apps) · [current private iOS product](https://github.com/stefan1318/stevora-ios-private) · [Android](https://github.com/stefan1318/Ha_android).

**English:** Keep this repository for historical Apple-client integration, reproducible unsigned IPA provenance and compatibility; implement future unified native iOS features in the private STEVORA product repository.

---

## Original upstream Home Assistant README (reference only)

The upstream Apple app documentation and App Store badges below do **not** describe STEVORA product availability.

Home Assistant for Apple Platforms
=================

[![TestFlight Beta invite](https://img.shields.io/badge/TestFlight-Beta-blue.svg)](https://www.home-assistant.io/ios/beta/)
[![Download on the App Store](https://img.shields.io/itunes/v/1099568401.svg)](https://itunes.apple.com/app/home-assistant-open-source-home-automation/id1099568401)
[![GitHub issues](https://img.shields.io/github/issues/home-assistant/iOS.svg?style=flat)](https://github.com/home-assistant/iOS/issues)
[![License Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-green.svg?style=flat)](https://github.com/home-assistant/iOS/blob/master/LICENSE)

## Getting Started

Home Assistant uses Bundler, Homebrew, and SPM to manage build dependencies. You'll need Xcode 27.0 (or later), currently a beta, which you can download from [Apple Developer Downloads](https://developer.apple.com/download/). You can get the app running using the following commands:

```bash
git clone https://github.com/home-assistant/iOS.git
cd iOS

# Install the Ruby tooling (Fastlane) using one of the following.
# Swift Package Manager dependencies are resolved automatically by Xcode.

## install ruby via homebrew, use that
brew install ruby@3.1
$(brew --prefix)/opt/ruby@3.1/bin/bundle install

## install ruby via rbenv, use that
brew install rbenv ruby-build
rbenv install
bundle install

## install ruby via mise, use that
brew install mise
mise install
bundle install
```

Once this completes, you can launch  `HomeAssistant.xcodeproj` and run the `App-Debug` scheme onto your simulator or iOS device.

## Testing just the frontend

To just test the [frontend](https://github.com/home-assistant/frontend), you can use a simulator version built by our GitHub actions.

1. Install Xcode from the [App Store](https://developer.apple.com/download/) making sure it's at least the version noted above. You do not need to install or run anything else.
2. Launch the simulator at `/Applications/Xcode.app/Contents/Developer/Applications/Simulator.app` or in Xcode under the Xcode menu > Open Developer Tool.
3. Open a simulator under File > Open Simulator. You can install older versions of iOS in Xcode's Components preferences.
4. Download a simulator build from the [the GitHub action](https://github.com/home-assistant/iOS/actions/workflows/ci.yml?query=branch%3Amaster) under "Artifacts."
5. Drag the result `.app` on drop it on top of the simulator.
6. Locate the app on the home screen and click it to launch.

The simulator behaves different than you might expect:

| Action | Effect |
| -- | -- |
| Click | Tap |
| Click & drag | Scroll |
| Hold ⌥ | Add a second touch point |
| Hold ⇧⌥ | Move both touch points |
| ⌘←, ⌘→ | Rotate |
| ⌘S | Take screenshot |
| ⌘R | Record video |
| ⌘K | Toggle software keyboard |

You can now debug the WebView in this simulator build using Safari's Web Inspector:

1. Make sure "Show Develop menu in menu bar" is enabled in Safari's Advanced preferences.
2. Under the Develop menu, expand the "Simulator" menu for the simulator you've opened.
3. Choose the WebView you want to inspect. A new window will open.

## Code Signing

Although the app is set up to use Automatic provisioning for Debug builds, you'll need to customize a few of the options. This is because the app makes heavy use of entitlements that require code signing, even for simulator builds.

Edit the file `Configuration/HomeAssistant.overrides.xcconfig` (which will not exist by default and is ignored by git) and add the following:

```bash
DEVELOPMENT_TEAM = YourTeamID
BUNDLE_ID_PREFIX = some.bundle.prefix
```

Xcode should generate provisioning profiles in your Team ID and our configuration will disable features your team doesn't have like Critical Alerts. You can find your Team ID on Apple's [developer portal](https://developer.apple.com/account); it looks something like `ABCDEFG123`.

## Code style

Linters run as part of Pull Request checks. Additionally, some linting requirements can be autocorrected.

```bash
# checks for linting problems, doesn't fix
bundle exec fastlane lint
# checks for linting problems and fixes them
bundle exec fastlane autocorrect
```

To run `autocorrect` automatically before each commit, install the git pre-commit hook once:

```bash
bundle exec fastlane install_git_hooks
```

In the Xcode project, the autocorrectable linters will not modify your source code but will provide warnings. This project uses several linters:

- [SwiftFormat](https://github.com/nicklockwood/SwiftFormat)
- [SwiftLint](https://github.com/realm/swiftlint) (for things SwiftFormat doesn't automate)
- [Rubocop](https://rubocop.org) (largely for Fastlane)
- [YamlLint](https://yamllint.readthedocs.io/en/stable/index.html) (largely for GitHub Actions)

## Continuous Integration

We use [Github Actions](https://github.com/home-assistant/iOS/actions) alongside [Fastlane](https://fastlane.tools/) to perform continuous integration both by unit testing and deploying to [App Store Connect](https://appstoreconnect.apple.com). Mac Developer ID builds are available as an artifact on every build of master.

### Environment variables

Fastlane scripts read from the environment or `.env` file for configuration like team IDs. See [`.env.sample`](https://github.com/home-assistant/iOS/blob/master/.env.sample) for available values.

### Deployment

Although all the deployment is done through Github Actions, you can do it manually through [Fastlane](https://github.com/home-assistant/iOS/blob/master/fastlane/README.md):

### Deployment to App Store Connect

```bash
# creates the builds and uploads to the app store
# each save their artifacts to build/
bundle exec fastlane mac build
bundle exec fastlane ios build
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

## LICENSE

Apache-2.0

## Credits

The format and some content of this README.md comes from the [SwipeIt](https://github.com/ivanbruel/SwipeIt) project.

[![Home Assistant - A project from the Open Home Foundation](https://www.openhomefoundation.org/badges/home-assistant.png)](https://www.openhomefoundation.org/)
