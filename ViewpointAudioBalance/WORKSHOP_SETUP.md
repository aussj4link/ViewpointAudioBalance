# Updating the existing Workshop listing

**Title:** Viewpoint - Audio Balance

**Workshop ID:** 3823974655

**Runtime mod ID:** ViewpointAudioBalance

**Candidate package version:** 0.1.1 — metadata-only Build 42.22 compatibility candidate.

The original Java JAR and Lua code are unchanged. The game range now permits 42.21–42.22. New-version validation targets stable 42.22.2, Viewpoint alpha 0.1.7 and released ZombieBuddy agent 2.3.4. See COMPATIBILITY_REVIEW.md and TESTING.md.

## Local testing first

1. Fully exit Project Zomboid.
2. Use one copy of ViewpointAudioBalance for testing; an older local or Workshop copy can shadow the candidate. Preserve your saved local Mod Options preferences.
3. Stage this candidate in your existing development/upload workflow and run the current-version regression checklist. Capture exact versions and console.txt. The Java startup label still reads 0.1.0 because the tested binary is retained.
4. Record 42.22 results separately from the historical 42.21 validation. Address a failed check before claiming compatibility or publishing.

## Update after the tests pass

1. Open the **existing** Workshop uploader project whose published item ID is **3823974655**. Keep its current workshop metadata and artwork. Do not create a new listing or clear its published ID.
2. Update its Contents/mods/ViewpointAudioBalance folder with the candidate files. Confirm Contents/mods/ViewpointAudioBalance/42/mod.info declares modversion=0.1.1 and versionMax=42.22.
3. Preserve the existing item title, required items and listing identity. Required items remain Project Viewpoint (3809306528) and ZombieBuddy (3619862853). No separate Mod Options dependency is needed.
4. Once integration results are recorded, replace the candidate-testing notice in WORKSHOP_DESCRIPTION.txt with the actual tested versions/results and use that description on the existing listing. Avoid claiming support for 42.23 or arbitrary future agent versions.
5. Suggested change note after a pass: "Build 42.22 compatibility update. Updated game-version metadata; retained the existing audio implementation, independent gain controls and saved preferences."
6. The project owner performs the existing-item upload after testing. Nothing has been published by this candidate preparation.

Do not bundle the game or dependency JARs, console logs or the local research/test environment. Include this mod's compiled client JAR, Lua file, source, license and documentation. Keep the B42 common directory in the packaged folder, even though an empty directory is not stored by Git.

## Credits

Development assistance: **ChatGPT (OpenAI)**. Thanks to the separate Project Viewpoint and ZombieBuddy projects. You remain the publisher and maintainer of this independent addon.
