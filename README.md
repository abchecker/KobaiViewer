# Kobai Viewer · House pilot

Join a house light show controlled by its Director. The pilot uses one plugin for Dalamud API 15. **Effects may include flashes.** Running the command starts the show if it is live.

## Install or update

1. Open `/xlsettings` → **Experimental → Custom Plugin Repositories**. If you already have the main Kobai Viewer repository, disable that entry for the test.
2. Add the following URL, enable it and save.

~~~text
https://raw.githubusercontent.com/abchecker/KobaiViewer/pilot/repo.json
~~~

3. Open **/xlplugins** and install or update **Kobai Viewer** to **1.1.0.0**. This is a third-party repository. Guests need no other lighting plugin.

## During the show

- Enter the same house. Once the Director goes live, type **/kview**. If you joined too early, use **Join house show** once the show starts.
- Listen to the DJ stream in your own browser or use the game audio. Your sound does not control the lights.
- If the lights arrive before the music, increase **Light delay** (0–12 seconds). A delayed stream or a buffering event can change timing.
- Use **Brightness** for local dimming. Closing the panel keeps the show running. Use **Leave** or **/kview off** to disconnect.

Joining sends a fingerprint of the indoor house ID to the Kobai service. The service receives network connection information, including the client IP. The Viewer receives stage positions, lighting settings and effect timing. It sends no character name or audio. The room identifier is for routing and is not a private invitation. The Director can retain a published layout between sessions.

To leave the pilot, uninstall the pilot plugin and disable this repository. Re-enable the previous repository only if you want the older local preview.