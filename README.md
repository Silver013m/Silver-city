# SILVER CITY

A browser-based 3D isometric city-building game.

## Run
Open `index.html` through a local static server or enable GitHub Pages from **Settings → Pages → Deploy from a branch → main / root**.

Three.js is loaded from jsDelivr, so an internet connection is required to load the 3D engine.

## Current prototype
- 3D terrain, lighting, shadows and orbit camera
- Place roads, houses, shops, offices, parks, power plants and water towers
- Buildings and parks require an adjacent road; occupied tiles cannot be overwritten
- Road markings update dynamically as roads connect and form intersections
- Basic cash and population counters
- Utility simulation: power plants and water towers each provide 30 service units; homes, shops and offices consume capacity
- Buildings without both power and water are unserved; unserved homes do not add population and unserved businesses do not generate income
- Utility infrastructure has operating costs
- Shop/office income and building maintenance every 30 seconds
- Automatic local browser save during the economy tick
- Local browser save

## Planned
- Road connectivity and zoning
- Waste management and more advanced utility network routing
- Citizens, traffic, happiness and city services
- Day/night cycle and richer building assets
- Economy balancing and mobile UI polish
