# Legacy STEVORA iOS build & IPA evidence

## Purpose

This workstream retains the last proven AltServer/AltStore installation path and unsigned IPA compilation for controlled iPhone testing. Product features are being developed in [stevora-ios-private](https://github.com/stefan1318/stevora-ios-private).

## Local tools

- Mac with Xcode and compatible SDK; check `xcodebuild -list -project HomeAssistant.xcodeproj`.
- Bundler / Swift Package Manager for dependencies as described in the inherited upstream README.
- Only use **known STEVORA feature branch and scheme**, not the upstream defaults.
- The [PR #7](https://github.com/stefan1318/HA_iOS/pull/7) workflow was written to use the current Dev4 sync commit, check the unsigned device `Payload/*.app` identity and produce SHA256 + provenance JSON.

## Evidence required per artifact

Commit SHA, GitHub Actions run and trusted self-hosted Mac runner, selected branch, `iphoneos` rather than simulator, `Info.plist` bundle identifier, signing status, checksum, architecture, provenance, AltStore re-signing result and *real device* launch/login/control acceptance.

An unsigned IPA is a **build output**, not an installable signed production artifact. Do not remove capabilities, silently change bundle identifiers or replace the proven signing path merely to make CI green.

## Rollback

Preserve the known working installed package and exact source/artifact references; do not overwrite working app credentials or assume in-place upgrade without verified same signing identity.
