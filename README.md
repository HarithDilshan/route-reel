# Route Reel

Animated travel route maps for vlogs. Add stops, pick how you travel each leg, press play, export an MP4.

Open the app: `live/index.html` (hosted on GitHub Pages).

- Street map: MapLibre GL with OpenFreeMap tiles (© OpenStreetMap contributors)
- Routing: OSRM (car) and FOSSGIS (bike, foot); trains use Natural Earth railways in `data/net`
- Search: built-in town list plus Photon by komoot
- Video: rendered frame by frame with WebCodecs and mp4-muxer, with your music and synthesized travel sounds mixed in

Run locally: `python3 -m http.server 8766` in this folder, then open http://localhost:8766/live/
