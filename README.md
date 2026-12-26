# freqpost-maps

Offline map files for the FreqPost app, one for each US state and Washington, D.C., cut from the
[Protomaps](https://protomaps.com) OpenStreetMap basemap.

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the
Open Database License (ODbL).

The app downloads them from the [latest release](https://github.com/wiscokidd/freqpost-maps/releases/latest).
Its `manifest.json` lists each file's name, size, box and build time.

## Making new maps

1. `states.txt` has the box of each state.
2. Under Actions, run "Build state map files". It makes a trial release that the app doesn't see.
3. To offer it in the app, edit the release and choose "Set as the latest release".

"Measure state map files" works out the sizes without making any files.
