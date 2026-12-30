# Caltrans camera wall

Watch up to 16 California highway cameras at once, live, in your browser.

**[Open the camera wall](https://rayyaan-mustafa.github.io/caltrans-cctv-dashboard/)**

It's free, with nothing to install and no account to create. It works on computers, tablets and phones.

This is an unofficial project. It isn't affiliated with or endorsed by Caltrans, NOAA, the National Weather Service or any ski resort.

## What you can do

- **See every camera on a map.** More than 3,600 Caltrans cameras, searchable by route, city or street.
- **Build your own wall.** Put cameras in 16 slots. Live video plays by itself where a camera has it, and the rest show the latest still image.
- **Check a drive before you leave.** Enter a start and an end, and the slots fill with working cameras along the way, in driving order.
- **Focus on one stretch.** Draw a loop around part of your route to use only the cameras inside it.
- **See rain and snow.** Turn on National Weather Service radar over the map.
- **Save your layouts.** Name the sets of cameras you check often and switch between them.
- **Start with a ski trip.** Ready-made layouts show the 10 nearest working cameras on the drive from San Francisco to Mammoth Mountain, Palisades Tahoe and Sierra at Tahoe.

## Getting started

1. Open the map and drag a dot onto a slot. On a phone, tap an empty slot, pick a camera, then tap **Add to slot**.
2. To fill the slots from a trip, open **Along a route**, enter your start and end, and press **Find cameras**. This usually takes 5 to 20 seconds, because each camera is tested first.
3. To keep what you have, press **Layouts** in the sidebar and save it.

Some other things to know:

- Click a slot to switch between live video and the still image.
- Press the full screen button on a camera to watch just that one. Press it again or Esc to go back. On iPhone, the camera fills the browser window instead.
- Drag one slot onto another to swap them.
- The link button copies a link to your current cameras, so you can open them on another device or share them.

On the map, amber dots have live video, blue dots have still images only, and hollow dots are listed as out of service. A number on a dot means several cameras share that spot.

## Before you rely on it

- **Don't use it while driving.** Check your route before you leave, or have a passenger look.
- **It isn't an official source.** For closures, chain controls and emergencies, use [Caltrans QuickMap](https://quickmap.dot.ca.gov) or follow official instructions.
- **"Live" is slightly behind.** Video usually runs 20 to 30 seconds late. Still images update every 1 to 60 minutes, depending on the camera.
- **Cameras go down often.** If a stream doesn't respond, the slot shows the still image and keeps trying.
- **Radar has blind spots.** It can miss light rain and snow, especially behind mountains.
- **Video uses data.** A full wall of live video can use a lot of a mobile plan.
- **Video pauses when you step away.** After 5 minutes with no mouse, keyboard or touch activity, live video stops and the still images keep updating. Move the mouse or tap to bring it back. A camera you have in full screen keeps playing.

## Privacy

- There are no accounts, ads or analytics.
- Your cameras, saved layouts and map position are stored only in your browser.
- Places you type are sent to Photon to look them up, and the start and end points are sent to a routing server to find the drive. This page doesn't save them, and they aren't included in layout links.
- Your browser loads cameras, maps, radar, fonts and code directly from the services below, so they can see your IP address, as with any website.

## How it works

The whole app is one file, `index.html`, with no server behind it. To run your own copy, download that file and open it in a browser.

It reads the public Caltrans camera lists, checks each still image only when its next update is due, and pauses slots that are off screen or in a background tab. Live video also pauses after 5 minutes with no activity, to go easy on Caltrans's video servers.

## Credits

- Cameras: [Caltrans CCTV data](https://cwwp2.dot.ca.gov/documentation/cctv/cctv.htm)
- Radar: [NOAA/National Weather Service](https://opengeo.ncep.noaa.gov/)
- Map: [OpenFreeMap](https://openfreemap.org), © [OpenMapTiles](https://www.openmaptiles.org/), data from [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors
- Place search: [Photon](https://photon.komoot.io) by komoot
- Driving routes: [FOSSGIS](https://routing.openstreetmap.de/about.html), using [OSRM](https://project-osrm.org)
- Code libraries: [MapLibre GL JS](https://maplibre.org) and [hls.js](https://github.com/video-dev/hls.js)
- Font: [Overpass](https://fonts.google.com/specimen/Overpass)

Place search and routing are free community services with limited capacity. If you build something busier from this code, please use your own.

Spotted a mistake on the map itself? You can [report or fix it on OpenStreetMap](https://www.openstreetmap.org/fixthemap).
