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

Your layout is saved in the browser. **Copy layout link** carries it to another device once the page is hosted.

## Host it on GitHub Pages

1. Put `index.html` in the root of a repository.
2. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, and pick your main branch and the root folder.

## How it works

- Camera lists come from the [Caltrans CCTV data feeds](https://cwwp2.dot.ca.gov/documentation/cctv/cctv.htm), one file per district. They are cached for 12 hours.
- Each still is checked again when its next update is due: the time Caltrans last changed the file, plus that camera's stated interval, plus 8 seconds.
- Slots stop updating and streaming while the tab is hidden or the slot is scrolled out of view.
- Live video runs about 20 to 30 seconds behind.
- Map: [MapLibre GL JS](https://maplibre.org) with [OpenFreeMap](https://openfreemap.org) tiles. Video: [hls.js](https://github.com/video-dev/hls.js).

Not affiliated with Caltrans.
