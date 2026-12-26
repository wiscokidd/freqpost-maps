# freqpost-maps

Offline map files for the FreqPost app, cut per US state from the
[Protomaps](https://protomaps.com) OpenStreetMap basemap.

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright)
contributors, available under the Open Database License (ODbL).

This repo holds only map-building workflow and output — no FreqPost
app code lives here. Run the "Build state map files" workflow
(Actions tab) to cut new state files and publish them as a release;
the release's `manifest.json` lists each file's name, size and build
time for the app to read.