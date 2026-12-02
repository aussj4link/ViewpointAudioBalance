# Updating the existing Workshop listing

**Title:** Viewpoint - Audio Balance
**Workshop ID:** 3823974655
**Runtime mod ID:** ViewpointAudioBalance
**Package version:** 0.1.1 — metadata-only Build 42.22 compatibility update.

The owner reported completing all in-game testing successfully on 2026-12-02. Review targets were stable 42.22.2, Viewpoint alpha 0.1.7 and ZombieBuddy agent 2.3.4; see TESTING.md for the scope of the report. The original Java JAR and Lua code are unchanged. The game range permits 42.21–42.22.

## Owner upload steps

1. Fully exit Project Zomboid.
2. Open the existing Workshop uploader project whose published item ID is **3823974655**. Keep its current workshop metadata and artwork. Do not create a new listing or clear its published ID.
3. Replace its Contents/mods/ViewpointAudioBalance folder with the 0.1.1 package. Confirm Contents/mods/ViewpointAudioBalance/42/mod.info declares modversion=0.1.1 and versionMax=42.22. Keep the empty common directory.
4. Preserve the existing item title, required items and listing identity. Required items remain Project Viewpoint (3809306528) and ZombieBuddy (3619862853). No separate Mod Options dependency is needed.
5. Use WORKSHOP_DESCRIPTION.txt for the updated listing description. It records completed owner testing and preserves the feature details. Avoid claiming support for 42.23 or arbitrary future agent versions.
6. Use WORKSHOP_CHANGE_NOTE.txt for the update's change note.
7. Upload to the existing item. Fully restart and check the Workshop-installed copy after the update; avoid simultaneously enabling a local development copy.

The Java startup label still reads 0.1.0 because the tested binary is retained; package metadata identifies this update as 0.1.1. Existing saved gain choices use the same keys.

Do not bundle the game or dependency JARs, console logs or the local research/test environment. Include this mod's compiled client JAR, Lua file, source, license and documentation. Nothing in these instructions performs a Steam upload.

## Credits

Development assistance: **ChatGPT (OpenAI)**. Thanks to the separate Project Viewpoint and ZombieBuddy projects. You remain the publisher and maintainer of this independent addon.
