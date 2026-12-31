# Kobai Viewer · Venue pilot

Join a nearby light show controlled by its Director. The pilot uses one plugin for Dalamud API 15. **Flashing lights. White chase is now on by default.** Type **/kview** to join with full brightness, no added delay and 3D props enabled. There is no extra setup.

## Install or update

1. Open `/xlsettings` → **Experimental → Custom Plugin Repositories**. If you already have the main Kobai Viewer repository, disable that entry for the test.
2. Add the following URL, enable it and save.

~~~text
https://raw.githubusercontent.com/abchecker/KobaiViewer/pilot/repo.json
~~~

3. Open **/xlplugins** and install or update **Kobai Viewer** to **1.2.10.0**. This is a third-party repository. Guests need no other lighting plugin.

## During the show

- Type **/kview** once, even before you enter. Close the panel if you like. The Viewer follows venue changes until **Leave**, **/kview off** or logout. It waits for a live set when the DJ is offline.
- **Show 3D props** displays published equipment before and after live sets. Indoors, a rotating mirror ball can hang above the floor. Outdoors, fixtures sit on the ground and the ball stays off. The pilot supports one outdoor stage per world, territory, instance and housing district subdivision. You see it within the floor radius plus 18 m. Walking 4 m farther out hides it. Re-entering brings it back automatically.
- Open **Display options** to adjust your view. **Brightness** dims your view. Set **Light delay** from 0 to 12 seconds if your stream lags. Listen to the DJ separately. This plugin does not play audio.
- Use **/kview nochase** to join without white chase or wall strips. You can also uncheck **White chase** at any time. This choice lasts until the plugin reloads, even when you change venues. Other effects can still flash. **/kview off** stops the show on your screen.
- **Target Spot** follows a location picked by the Director and dims other show lights. The visible light pool can include people standing nearby. Props, beams and fog are drawn locally. Steam and nozzle masking approximates standing characters and may miss poses or costumes.
- **CO2 jets and mist** use local scenery collision to hide equipment and smoke behind furniture. Smoke above a low barrier stays visible. Thin objects and furniture without collision may still show some overlap. Numbered placement guides are visible only to the Director.
- Use **/kview off** to stop following venues. Uninstall this pilot and disable its repository to leave the test.

## Privacy

While enabled, Viewer connects to the Kobai service using a fingerprint of the house or world and zone. The service receives network connection information including your IP address. Your distance from the stage is checked locally. The Director sees connected sessions, which can include people farther away in the same zone, and anonymous recent light visibility counts. A one-byte visibility report contains no name, camera position, player location or audio.

The service stores published equipment until the Director turns Props off. Saved show layouts are separate. The live show sends light positions including the temporary spotlight location, without a target name or ID. Venue identifiers are for routing and do not restrict admission. No additional lighting plugin, minions or housing objects are needed.