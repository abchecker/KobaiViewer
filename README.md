# Kobai Viewer · House pilot

Join a house light show controlled by its Director. The pilot uses one plugin for Dalamud API 15. **Effects may include flashes.** Running the command starts the show if it is live.

## Install or update

1. Open `/xlsettings` → **Experimental → Custom Plugin Repositories**. If you already have the main Kobai Viewer repository, disable that entry for the test.
2. Add the following URL, enable it and save.

~~~text
https://raw.githubusercontent.com/abchecker/KobaiViewer/pilot/repo.json
~~~

3. Open **/xlplugins** and install or update **Kobai Viewer** to **1.2.7.0**. This is a third-party repository. Guests need no other lighting plugin.

## During the show

- Inside the venue, type **/kview** once. If the show has not started, **Waiting for DJ** appears. You can close the panel. The lights will start automatically when the Director goes live.
- Leave **Show 3D props** on to see the Director’s moving heads, laser projectors, fog machines and rotating mirror ball. The stage appears as soon as the Director turns on Props. It remains visible before and after live sets, including to new arrivals, until the Director turns Props off. Light delay applies to the show. These meshes are drawn locally. No minions, housing objects, Lightless or emotes are needed. Some models can overlap characters or scenery in this pilot.
- Listen to the DJ stream in your own browser or use the game audio. Your sound does not control the lights.
- If the lights arrive before the music, increase **Light delay** (0–12 seconds). A delayed stream or a buffering event can change timing.
- Use **Brightness** for local dimming. **White chase** is off by default. Tick it in /kview to allow alternating white flashes and optional white or RGB wall strips on fast drums for this visit. Motion 0.5.19 controls strip length, thickness and height. All together pulses all walls. Random chooses one shared wall for each pulse. Other effects may still flash. Motion 0.5.16 and Viewer 1.2.5 support moving CO2 plumes and synchronized **All together** and **Random** nozzle patterns. The Director controls base beam brightness and music boost separately. This version supports the extended beam range (width up to 10 and music, wave, bass, treble and wash gains up to 4). When a set ends the lights stop and the Viewer waits for the next set in the same room. Use **Leave** or **/kview off** to stop waiting. Leaving the house or logging out also disconnects you.

The Director sees how many Viewer sessions are connected in this house. During a live set the Viewer can send a one-byte status indicating recent on-screen beams or lasers. This status contains no names, camera data or audio. Closing the panel keeps the connection active. Use /kview off to leave.

Joining sends a fingerprint of the indoor house ID to the Kobai service. The service receives network connection information, including the client IP. The Viewer receives stage positions, lighting settings and effect timing. It sends no character name or audio. The room identifier is for routing and is not a private invitation. The service stores published equipment per house until the Director switches Props off. Saved show layouts are separate.

To leave the pilot, uninstall the pilot plugin and disable this repository. Re-enable the previous repository only if you want the older local preview.