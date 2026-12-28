# DFW Nights Out

A map of nightlife spots in Dallas and Fort Worth, made for phones. Each place has notes, links and directions.

It's one web page. The places are in `locations.json`, so adding a spot means editing that file. The map is from Mapbox.

## Running it

1. Get a free access token from [Mapbox](https://www.mapbox.com/) and limit it to your own web address.
2. Put it in `index.html` in place of `YOUR_MAPBOX_TOKEN`.
3. Run `python3 -m http.server` in this folder and open http://localhost:8000.
