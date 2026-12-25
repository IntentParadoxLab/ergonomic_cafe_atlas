# Ergonomic Cafe Atlas

Ergonomic Cafe Atlas is an interactive map of Bengaluru cafes and their seating comfort. It plots cafe locations from a CSV data source and displays a Soft Seat Index (SSI), along with seat material, backrest, noise level, maximum stay time, and other available details.

This project is part of the Intent Paradox podcast and was built for Episode 3. You can listen to the episode [here](https://theintentparadox.substack.com/p/ep-3-a-real-pain-in-the-seat?r=9jl5sn&utm_campaign=post&utm_medium=web&showWelcomeOnShare=true).

## Data sources

All cafe information is crowdsourced, except for the first 10 cafes. Crowdsourced submissions are collected through [Google Form](https://forms.gle/GTBet1yS3KaDZvpc6)

The cafe data is synchronized periodically from Google Sheets and published through GitHub Pages.

## Features

- Interactive Leaflet map of cafe locations
- SSI scores and color-coded markers
- Cafe details in map popups
- Google Maps links for each listed cafe
- Automated weekly CSV synchronization

## Future work

- Calculate SSI scores and write them back to the CSV for existing cafes, instead of recalculating them on every page refresh
- Dynamically extract latitude and longitude instead of requesting it from users.
- Sync form and map (fix header issue)

## Contributing

Contributions and cafe submissions are welcome. Please use the crowdsourcing form once its link is available.
