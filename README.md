# Kobai Viewer

A standalone local light show for FFXIV houses. Six moving beams, two laser fans and soft pools of color follow a shared 96-second loop. Only players who start the preview see it.

## Install once

1. Open `/xlsettings` and go to **Experimental → Custom Plugin Repositories**.
2. Add the following URL, enable the entry and save.

~~~text
https://raw.githubusercontent.com/abchecker/KobaiViewer/main/repo.json
~~~

3. In **/xlplugins**, find **Kobai Viewer** under available plugins and install it. This is a third-party repository for Dalamud API 15.

## Try it together

**Quick start** — Have one person stand still at the center of the floor. Everyone with Viewer can select that person and type **/kview target**. It takes a snapshot of position and facing. The lights stay in place when the person moves.

**Exact placement** — The host can run **/kview here** and click **Copy guest command**. Share the command privately. Guests within 30 units in the same room paste it into their game command line. It contains only local coordinates and orientation. Anyone with the command can replay that placement.

**/kview** opens brightness and laser controls. Close the window to keep watching. Use **/kview off** to stop. The preview also stops on territory change, logout or walking more than 35 units away.

## What to expect

- Includes moving light effects. Start at low brightness if sensitive to motion. You can switch lasers off.
- Each viewer uses the computer clock. Keep clocks synchronized for matching movement. No live DJ control, music, server, tunnel or extra plugin is required.
- These are camera-projected overlays. They can appear through objects and do not cast real light on characters or walls.
- No player names, network connections, chat sending, venue files or account setup in the viewer. Clipboard copying only happens when requested.
- To uninstall, stop the show and remove Kobai Viewer through **/xlplugins**.