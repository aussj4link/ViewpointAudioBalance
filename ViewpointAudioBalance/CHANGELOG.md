# Changelog

## 0.1.1 — Build 42.22 compatibility update, 2026-12-02

- Raised the game-version maximum from 42.21 to 42.22, retaining support for the previously validated 42.21 line.
- Reviewed current stable 42.22.2, Viewpoint alpha 0.1.7 and released ZombieBuddy agent 2.3.4 APIs before making changes.
- Kept the production Java sources, runtime JAR, Lua options code, gain choices/defaults and saved keys unchanged. No code change was demonstrated necessary.
- Kept the existing ZombieBuddy version range; installer and unreleased source-branch versions are not treated as new agent releases.
- Added compatibility evidence and regression procedures. On 2026-12-02 the owner reported completing all in-game testing successfully on the Build 42.22 test package.
- Preserved Workshop item 3823974655 and mod ID ViewpointAudioBalance. Workshop publication remains a separate owner-managed step.

## 0.1.0 — first Workshop candidate, 2026-10-21

- Chosen public name: **Viewpoint - Audio Balance**.
- Confirmed Java loading, patch application, Lua exposure and options registration in the owner's game log.
- Owner reported successful first-/third-person gain testing, useful 6x levels and working live enable/disable.
- Polished display names, documentation and Steam-ready BBCode description.
- Kept the tested audio JAR, gain defaults, mod ID and option keys unchanged.

### Initial implementation

- Added a Viewpoint-only playback gain hook with separate effects and Ambient-group multipliers.
- Added native local Mod Options controls, defaults 2x/2x, range muted through 16x.
- Added explicit isometric, no-player, Music and UI bypasses.
- Added source, rebuild instructions, logic tests and an in-game listening matrix.
- Kept Spatial Zombie Audio as a separate optional companion; no distance settings are included here.
- Initial agent integration and audibility have now been tested by the owner; remaining checks are recorded in VALIDATION.md.
