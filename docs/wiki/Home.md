# STEVORA legacy iOS Wiki

**Current role:** legacy iOS source / STEVORA CI evidence, not the primary product repository.

- [Unsigned IPA and build history](Legacy-Build-and-IPA.md)
- [Migration, privacy and cross-repo policy](Migration-and-Security.md)
- [README](../../README.md)
- [Active private iOS](https://github.com/stefan1318/stevora-ios-private)
- [STEVORA OS](https://github.com/stefan1318/stevora-home-assistant-apps)

`main` is upstream-heavy. A device IPA that succeeds on a STEVORA feature branch is **not proof** that `main` contains the same app or that the file is correctly signed. PR [#7](https://github.com/stefan1318/HA_iOS/pull/7) builds upon a temporary CI branch for exact unsigned IPA provenance; its description explicitly says **do not merge to main** before reference comparison.
