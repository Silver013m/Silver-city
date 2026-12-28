# SILVER CITY

A browser-based 3D isometric city-building game.

## Run
Open `index.html` through a local static server or enable GitHub Pages from **Settings → Pages → Deploy from a branch → main / root**.

Three.js is loaded from jsDelivr, so an internet connection is required to load the 3D engine.

## Current prototype
- 3D terrain, lighting, shadows and orbit camera
- Place roads, houses, shops, offices and parks
- Buildings and parks require an adjacent road; occupied tiles cannot be overwritten
- Road markings update dynamically as roads connect and form intersections
- Basic cash and population counters
- Shop/office income and building maintenance every 30 seconds
- Automatic local browser save during the economy tick
- Local browser save

## Planned
- Road connectivity and zoning
- Utility networks (water, electricity, waste)
- Citizens, traffic, happiness and city services
- Day/night cycle and richer building assets
- Economy balancing and mobile UI polish
