# Bucharest Metro in 3D

I built the portfolio’s MapLibre viewer and wrote two Python generators for my GeoLibre fork. The viewer lets you filter the five metro lines, inspect stations, and turn on lift markers from the operator’s map. The generators let you open separate projects from a local static GTFS archive.

![Bucharest metro route layers and station columns in a tilted GeoLibre map](https://iliutastoica.github.io/images/case-evidence/geolibre-bucharest-map.webp)

## From timetable to map

```mermaid
flowchart LR
    feed["Local TPBI static GTFS archive"] --> routes["Python route generator"]
    feed --> timeline["Python timeline generator"]
    routes --> map["GeoLibre project with MapLibre route layers"]
    timeline --> animation["GeoLibre project with simulated Cesium playback"]
```

The route generator groups stop records into stations, sorts shape coordinates by sequence, and sizes station columns by the number of lines serving each station. The timeline generator adds sample departures along the same route geometry. Train positions and times are simulated.

I checked that hiding M1–M4 left both M5 branches and the station layer visible. The GeoLibre guide records the timeline checks and the Cesium rendering limitation seen in headless Chromium.

The static feed is credited to ADTPBI, FlashWeb IT, and Metrorex. The GeoLibre capture uses OpenFreeMap and OpenStreetMap data.

[Open interactive map](https://iliutastoica.github.io/work/bucharest-metro-3d/) · [GeoLibre fork](https://github.com/iliutastoica/GeoLibre-gis-platform) · [Generator setup, screenshots and tests](https://github.com/iliutastoica/GeoLibre-gis-platform/tree/main/docs/examples/bucharest-metro)

The separate [MetroSense release](https://github.com/iliutastoica/metrosense-release) contains GTFS-Realtime decoders and synthetic tests.
