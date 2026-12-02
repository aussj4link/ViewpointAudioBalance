# Listening and integration test

## Release validation — v0.1.1 (2026-12-02)

**Result: PASS — owner-reported completion of all in-game testing.** The owner reported: “just got done with all the testing and it's working great.”

The test package was **0.1.1**, targeting stable game **42.22.2**, **Project Viewpoint alpha 0.1.7** and **ZombieBuddy agent 2.3.4**. Those are the supplied test targets; the completion report did not include a fresh console log or exact installed version inventory. The results below record the owner's overall confirmation, not independently inspected logs or separate per-check observations. The installer version is separate from the agent version. The unchanged Java JAR still identifies itself as 0.1.0 in diagnostics. Earlier 42.21 results below remain historical.

Use only one installation of ViewpointAudioBalance during the test. An older local copy may shadow the Workshop copy. Preserve your existing saved gain choices; verify they appear without reconfiguration. Fully restart after replacing the mod so the Java hook can load.

| Current-version check | Result |
| --- | --- |
| Mod discovered; Java hook and Lua bridge installed without error | PASS (owner report) |
| Existing preferences retained; settings page present | PASS (owner report) |
| Effects and ambience respond independently across all gain choices | PASS (owner report) |
| 1x, mute and live enable/disable work | PASS (owner report) |
| First person and third person respond | PASS (owner report) |
| Isometric restores baseline, including already-playing loops | PASS (owner report) |
| UI/music and native mute behave as before | PASS (owner report) |
| Direction, distance behavior and building muffling remain correct | PASS (owner report) |
| Save reload and full restart preserve settings | PASS (owner report) |
| No relevant errors or performance regression with the tested mod set | PASS (owner report) |

The successful owner report clears the planned in-game testing step for this metadata-only update. The owner will update **Workshop item 3823974655** separately. This pass covers the tested configuration, not every multiplayer or mod combination. For future regressions, retain console.txt, exact versions/gain values and reproduction details before changing runtime code.

## Repeatable procedures

Use a disposable save. Lower Windows/headphone output before testing the new gain. Keep music at your preferred setting; this companion should not affect it. Record both gain choices and the camera mode with each observation.

1. Fully restart with this companion enabled. Check for `[VAB]` loading, page registration and selected-gain messages. Confirm a ZombieBuddy patch message for `GameSoundClip.getEffectiveVolume` and no patch/exposure error.
2. In Options → Mods → Viewpoint - Audio Balance, choose 1x for both and Apply. Compare with the companion's Enable checkbox off; it should sound the same.
3. In first person, set effects to 2x, ambience to 1x. Test footsteps, a door and combat, then zombie voices. Raise effects to 4x or 6x if still too quiet. Observe actual output; linear amplitude multipliers do not translate directly to perceived loudness multipliers.
4. Set effects to 1x and change ambience between 0, 1x and 2x while stationary outside at night. The combined ambient bed should respond independently. Keep the test's weather consistent. A separate owl/meta event may follow world-effects routing rather than the combined bed.
5. Try third person, then isometric. Isometric should return to the original mix despite the selected boosts. Repeat first → third → iso → first with an already-playing ambient loop.
6. Check UI clicks, music and sound previews. They should not follow these gains. If they do, identify the sound and other active mods.
7. Turn the camera with a zombie to one side; check panning. Step into a building and out again to check muffling. Recheck close/distant groans with the original distance mod if you use it.
8. Apply a lower or muted native Sound Volume setting, then restore it. The companion should respect the native mute and multiply the new baseline.
9. Reload the save and fully restart to check persistence. To remove the Java hook, disable this companion and fully restart; a save reload alone does not unload an instrumented method. The original Spatial Zombie Audio mod remains separate.

Send console.txt and report: camera mode; effects/ambience choices; exact sounds that respond or do not; any distortion; and whether isometric, menus/music or directional/muffled audio changed. The code's mode/category tests are not a substitute for these in-game comparisons.

## Release validation — v0.1.0 (2026-10-21)

**Game:** Project Zomboid Build 42.21  
**Distribution:** Steam Workshop  
**Workshop ID:** 3823974655  
**Required mods:** Project Viewpoint and ZombieBuddy  
**Result:** PASS — 12/12 manual Workshop regression checks

### Validation summary

The Workshop-installed version was tested in single-player gameplay after removing the local development copy.

All 12 checks in the release regression checklist were reported as passing, covering:

- Workshop loading and settings availability
- World-effects and background-ambience gain controls
- Independent adjustment, neutral gain, muting and boosting
- First-person, third-person and isometric behavior
- Music and UI sound isolation
- Settings persistence and stability

### Observed configuration

- World effects gain: 6x
- Background ambience gain: 3x

The tester reported improved audibility of footsteps, doors and environmental sounds while retaining comfortable music volume.

### Scope and limitations

This is a successful manual validation of the tested Workshop configuration, not a guarantee of compatibility with all mod combinations.

The nine detailed procedures above remain the reference for future integration and regression testing. Their individual results should be documented separately when available.
