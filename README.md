# Caltrans camera wall

A personal dashboard for Caltrans highway cameras: a pull-out map of every camera, and 16 slots to drop them into.

## Run it

Open `index.html` in a browser. There is nothing to install or build. It needs an internet connection.

## Use it

- **Add a camera:** drag a dot from the map to a slot. Or click a dot and use **Add to slot**.
- **Rearrange:** drag one slot onto another to swap them.
- **Live video:** plays automatically where a camera has it. Click a slot to switch to the still image, and click again to go back to live. If a stream doesn't respond, the still stays up and the page keeps retrying.
- **Phone:** tap a slot number, pick a camera, then tap **Add to slot**. Tap a filled slot to switch between live and still. Live video can use a lot of mobile data.
- **Map colors:** amber dots have live video, blue dots have still images only, hollow dots are listed as out of service. A number on a dot means several cameras share that spot.
- **Along a route:** open the **Along a route** tab, enter a start and an end, and press **Find cameras**. The slots fill with working cameras in driving order. When there are more than 16, live video comes first, then the most even spacing along the drive.
- **Just part of the route:** once both places are in, press **Draw an area**, then hold and draw a loop on the map. Only cameras along the route inside the loop are used. **Remove area** goes back to the whole route.
- **Saved layouts:** press **Layouts** in the sidebar to name and save the cameras you have now, or to load, rename, update or delete ones you saved. They are kept in that browser only.
- **Rain and snow:** turn on the radar from the button on the map. **How heavy** shows intensity and **What kind** separates rain from snow.

The page remembers your current cameras by itself. **Copy layout link** carries them to another device once the page is hosted.

## Host it on GitHub Pages

1. Put `index.html` in the root of a repository.
2. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, and pick your main branch and the root folder.

## How it works

- Camera lists come from the [Caltrans CCTV data feeds](https://cwwp2.dot.ca.gov/documentation/cctv/cctv.htm), one file per district. They are cached for 12 hours.
- Each still is checked again when its next update is due: the time Caltrans last changed the file, plus that camera's stated interval, plus 8 seconds.
- Slots stop updating and streaming while the tab is hidden or the slot is scrolled out of view.
- Live video runs about 20 to 30 seconds behind.
- Place search uses [Photon](https://photon.komoot.io) and driving routes use the [FOSSGIS OSRM server](https://routing.openstreetmap.de/about.html). Both are free, shared community services built on OpenStreetMap, so keep use light. The places you type are sent to them. They are not saved by this page or included in layout links.
- Before filling slots from a route, the page checks each pick and skips cameras that show Caltrans's "Temporarily Unavailable" card, have an image more than a day old, or have a stream that doesn't respond.
- Radar comes straight from [NOAA/National Weather Service map services](https://opengeo.ncep.noaa.gov/), which are public domain and free. A new frame arrives about every 2 minutes. Radar can miss light rain and snow, especially behind mountains.
- Map: [MapLibre GL JS](https://maplibre.org) with [OpenFreeMap](https://openfreemap.org) tiles. Video: [hls.js](https://github.com/video-dev/hls.js).

Not affiliated with Caltrans, NOAA or the National Weather Service.
