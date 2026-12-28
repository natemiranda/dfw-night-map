# DFW Nights Out

A phone-friendly map of nightlife spots in Dallas and Fort Worth, with notes, links and directions for each place.

## How it works

It is a single web page with no build step. The places are in `locations.json`, so adding one means editing one file. The map comes from Mapbox.

## Run it

1. Create a free access token at [mapbox.com](https://www.mapbox.com/) and limit it to your own web address.
2. In `index.html`, replace `YOUR_MAPBOX_TOKEN` with it.
3. In this folder, run `python3 -m http.server` and open http://localhost:8000.
