# Free Food Finder

Find free food near you in Massachusetts. Type a zip code or town and see the nearest food pantries, soup kitchens and mobile pantries on a map, closest first.

**Live site:** https://alvin-po.github.io/free-food-finder/

## How it works
- **Input:** listings from the Feed America data feed, plus the zip code or town you type.
- **Process:** turns your place into coordinates, measures the distance to every listing with the haversine formula, and sorts nearest first.
- **Output:** the 40 nearest places as pins on a map and a list with hours, phone and directions.

Listings are saved in your browser for 24 hours so the page loads faster next time.

## Built with
- Plain HTML, CSS and JavaScript
- Leaflet for the map
- CARTO Voyager map tiles (map data from OpenStreetMap contributors)

## Data
Listings come from the Feed America Food-Assistance Directory (feedam.org/research), licensed CC BY 4.0.
Hours can be out of date, so call before you go.

## What's next
- Show "open now" by turning messy hours text into structured hours
- Add community fridges and kids' meal sites
