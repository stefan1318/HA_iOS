# STEVORA Ecosystem — Platform Agent Supplement

This repository is part of STEVORA Ecosystem. Read the existing root AGENTS.md and its platform-specific skills first. These upstream rules remain in force; this supplement adds STEVORA product requirements and does not override the Open Home Foundation AI Policy.

## Shared contract

The owner-approved 2026-12-04 clarification supersedes all earlier STEVORA backlight bans and any instruction to present backlight entities as independent physical devices. Review and remove obsolete client filters in a separate implementation task; updating this document does not mean app behavior has changed.
- Keep Home Assistant independent-server onboarding; never hardcode Dunav, URLs, credentials, rooms, or entity IDs.
- Preserve BG/EN localization and user-defined names; never overwrite manual room/device mapping silently.
- Distinguish disabled, unavailable, unsupported, hidden and included entities in diagnostics.
- Maintain the STEVORA premium UI and responsive, accessible layouts, where STEVORA UI is actually implemented.
- Backlight entities are **sub-capabilities of the parent physical device**, not independent Home/Rooms cards. Even if HA exposes a separate light/switch entity, associate it using a confirmed HA device/entity registry link or persisted explicit admin mapping; never infer a parent from names alone. Render supported on/off, brightness, color, color temperature and effects within the **parent's detailed device controls** and honor availability, permissions and HA action support. If parent mapping is unknown, show a diagnostic/unassigned entry in Device & Room Manager (admin-only), without inventing a device card. Standalone physical lights remain standalone devices. Owner clarification: 2026-12-04.
- Require HA authentication, backend authorization, TLS verification, secure secret handling, and safe failure paths.
- Avoid breaking changes to Home Panel / Home Hub / Universal Integration contracts; document schema and API changes with compatibility tests.
- Never assert a feature or build passed without evidence. Report PASS, FAIL or NOT RUN, with exact commands and limitations.
- Protect existing configurations, permissions and settings across upgrades; separate beta from stable releases.
- Do not deploy to Dunav, merge into main, or publish releases without explicit human approval.

## Collaboration
Use a focused branch, small changes, test evidence, and human review. Respect the repository's AI_POLICY.md: do not autonomously submit issues, PRs or comments without the user's review. Coordinate contract changes with the central STEVORA rules in stefan1318/stevora-home-assistant-apps/AGENTS.md (main).

## Release report
Include changed files, test results, compatibility impact, rollback instructions and any unresolved risks.

## Platform-specific requirements
iOS: Swift/Xcode conventions and .agents skills remain authoritative. Test independent-server OAuth, permissions, microphone/voice behavior where changed, BG/EN and actual device signing separately from CI.
