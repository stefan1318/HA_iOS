# Migration to the current iOS product & privacy

The [private STEVORA iOS repo](https://github.com/stefan1318/stevora-ios-private) is the authoritative current product development location. `HA_iOS` remains a compatibility and build-history reference. Do not open a second divergent feature/release line here without explicit decision.

## Cross-platform contract

Server-owned roles, permissions, installation/home scoped rooms, devices, capabilities and names, with native clients preserving platform-specific settings. Legacy Home Assistant OAuth/WebSocket paths may remain during tested migration; do not invent native OS API support.

Backlight requirements changed on 2026-12-03/04: attach to verified physical parent capability; no independent tile; uncertain links stay in diagnostics. Historical absolute bans in this fork are superseded, but runtime changes must be tested rather than asserted.

## Privacy and release safety

No private Apple provisioning materials, passwords, bearer tokens, Keychain dumps, home addresses or raw server logs in GitHub files. Validate TLS, user/role permissions, offline-safe controls, native audio consent and actual configured voice providers. Do not treat upstream Home Assistant App Store badges as STEVORA publication.

For issues supply redacted diagnostics, branch, IPA checksums, target device and installer method. Prefer new feature updates in the private repo and maintain exact migration/provenance evidence.
