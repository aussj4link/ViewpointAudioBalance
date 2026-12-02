# Build 42.22 compatibility review

Reviewed 2026-12-01 against repository `aussj4link/ViewpointAudioBalance`, base commit `af587ccde74546cc24d563dc1c329c87fe602fb1`.

## Decision before editing

The confirmed blocker is the package's `versionMax=42.21`. No required runtime code change was established by the API review. The first candidate therefore changes compatibility metadata and documentation only, keeping the released Java JAR and Lua file byte-for-byte identical. This isolates the version gate from possible runtime regressions.

**Package version:** 0.1.1. **Reviewed test targets:** stable Project Zomboid 42.22.2, Project Viewpoint alpha 0.1.7 and released ZombieBuddy agent 2.3.4. Game range: 42.21–42.22. Build 42.23 is currently a prerelease and is outside this candidate's declared range.

The initial metadata-only candidate passed owner-reported in-game testing on 2026-12-02. The owner confirmed completion of all testing and successful operation. No fresh log or exact installed version inventory accompanied that confirmation; the versions above remain the review/test targets. The updated game and Viewpoint JARs are not installed in this workspace. Public API inspection and the owner's gameplay report are separate forms of evidence.

## Findings

| Component | Evidence relevant to this mod | Decision |
| --- | --- | --- |
| Package | Repository pins both game limits to 42.21. | Raise only maximum to 42.22; retain the lower limit. |
| Game audio | Current official reference still lists GameSoundClip.getEffectiveVolume() returning float, its gameSound field, GameSound.getCategory(), the master field, and Ambient/Music routing constants. | Retain the existing gain hook and classification; test actual playback on 42.22.2. |
| Local player | Official IsoPlayer reference retains static getInstance(). | Keep the existing no-player bypass. |
| Viewpoint | The alpha-0.1.7 internals list retains viewpoint.core.View.enabled. It is an Amber internal member for direct use, not a stable API guarantee. | No demonstrated field-removal fix is needed; verify first/third/isometric switching in-game. |
| New Viewpoint addon API | Managed addons and a public API are now available. The migration guide still describes existing javaJarFile mods as Unmanaged, rather than universally unsupported. | A loader/API migration is optional modernization, not required for this narrow compatibility candidate. |
| ZombieBuddy | Official release assets still identify 2.3.4 as the released agent. Windows installer 4.4 is a separate product version. The downloaded 2.3.4 JAR retains the legacy Patch, Return.readOnly and Exposer.LuaClass.name signatures we use. | Keep the existing agent range 2.3.0–2.3.4. Do not migrate to unreleased master-branch APIs or loosen the upper limit without evidence. |
| Native Mod Options | The existing Lua lifecycle/API tests pass; no installed 42.22 Lua tree was available for comparison. | Leave Lua unchanged and verify settings UI, application and persistence during integration testing. |

## Functionality preserved

The candidate keeps the two independent gains, all eleven choices from mute through 16x, 2x defaults, live enable/disable, first-/third-person behavior, isometric/no-player bypass, music/UI exclusions, native volume preferences and local persistence keys. No distance settings, listener changes, new update loop or save migrations are introduced.

Identity stays `ViewpointAudioBalance`, Lua global `ViewpointAudioBalance`, package `com.memesnjunk.viewpointaudio`, and Workshop item **3823974655**. Existing saved gain selections should continue using the same keys and ordering. Update the existing listing after testing; do not create another Workshop item.

## Verification performed

- Reviewed every production Java source, Lua options file, mod.info and the repository's release/test notes. The repository records 12/12 manual checks passing for v0.1.0 on 42.21; this historical result is preserved.
- Downloaded the official ZombieBuddy 2.3.4 release JAR and inspected the actual annotations used by the mod. Dependency binaries are research inputs, not part of the distribution.
- Existing Java logic suite: PASS, 134 checks using API stand-ins (many cover repeated calls). Existing Lua suite: PASS using Lua 5.4 and options/bridge stand-ins.
- Workspace JRE 21 lacks the --release 17 signature archive. The unmodified Java test runner was run with a temporary compiler shim using -source 17 -target 17 instead. This confirms local logic, not full JDK-17 library compatibility or game/agent integration. No test output replaced the released JAR.
- Candidate packaging verifies the runtime JAR, Lua file and all production Java sources against the base commit. Their hashes match the base commit. Runtime JAR SHA-256: `d59451a80aa2ab6d8c096491bb17aa8ddfe6e7a42b6c99d7b67b3ee67e36a3ae`. The JAR deliberately retains its original 0.1.0 diagnostic label while package metadata advances to 0.1.1.

## Integration outcome and future regression procedure

The owner reported all planned in-game testing successful on 2026-12-02; see TESTING.md. No runtime change was needed. Workshop upload remains owner-managed.

For future regression investigations, record exact installed game, Viewpoint and agent versions. Verify discovery, hook installation and Lua exposure in console.txt, then run the regression procedures in TESTING.md. In particular, compare effects and ambience independently, live checkbox changes, isometric restoration with an active loop, UI/music exclusion, save/restart persistence and native mute. Also listen for directional, distance and indoor/outdoor changes. Treat the 42.22 results separately from the historical 42.21 pass.

If the candidate is not discovered, inspect the mod/dependency version gates and loader log first. If the bridge or hook fails, capture the exact error before changing code. If the mode flag fails, assess the installed Viewpoint API/field and consider its public view API. If the hook no longer affects all audio, inspect the installed GameSoundClip/emitter paths and categories. Do not rewrite the gain logic based solely on a new game version number.

## Sources checked

- https://steamcommunity.com/games/108600/announcements — stable 42.22.2 release announcement.
- https://projectzomboid.com/blog/status-and-build-history/ — stable versus prerelease lines.
- https://steamcommunity.com/sharedfiles/filedetails/changelog/3809306528 — Viewpoint alpha-0.1.7 release and subsequent signing note.
- https://docs.projectviewpoint.org/reference/viewpoint-internals/ — retained View.enabled member.
- https://docs.projectviewpoint.org/patching/migrating-from-zombiebuddy/ — managed-addon migration versus existing unmanaged loading.
- https://projectzomboid.com/modding/zombie/audio/GameSoundClip.html
- https://projectzomboid.com/modding/zombie/audio/GameSound.html
- https://projectzomboid.com/modding/zombie/audio/GameSound.MasterVolume.html
- https://projectzomboid.com/modding/zombie/characters/IsoPlayer.html
- https://github.com/zed-0xff/ZombieBuddy/releases — release assets, including agent v2.3.4 and installer 4.4.

The review was completed before runtime changes were considered. Following the successful owner test report, 0.1.1 is ready for the existing Workshop listing update. This document does not assert that the Workshop upload has occurred.
