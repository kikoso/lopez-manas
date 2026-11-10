---
title: "Painting Munich, One Tile at a Time"
author: "Enrique López-Mañas"
date: 2026-11-10T12:00:00.000Z

description: "How I built an isometric, hand-painted looking map of Munich with OpenStreetMap, Google Photorealistic 3D Tiles, Gemini and OpenSeadragon, and what went wrong on the way."

subtitle: "Two attempts, one duplicated town hall and about two dollars of image generation."

image: "/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/cover.jpg"
images:
 - "/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/cover.jpg"
 - "/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/0.jpg"
 - "/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/1.jpg"
 - "/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/2.jpg"
 - "/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/3.jpg"
 - "/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/4.jpg"
 - "/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/5.jpg"

---

A few weeks ago I saw [isometric.nyc](https://cannoneyed.com/projects/isometric-nyc) by Andy Coenen, a giant isometric map of New York where every block looks like it was painted for a city-builder game. Shortly after, someone showed me Tiny València by [@13ug1mb](https://x.com/13ug1mb), the same idea applied to 112 km² of Valencia, with balconies, terracotta roofs and the Plaza Redonda perfectly recognisable. I live in Munich, so the obvious question was: how difficult would be to do the same for my city?

I spent an evening on it together with Claude Code. This article explains the whole process, including the two approaches I tried, the mistakes, and how much it did cost.

![image](/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/cover.jpg#layoutTextWidth)

_Marienplatz, the Frauenkirche and the Residenz, as they look in the final version._

#### Attempt one: OpenStreetMap and three.js

The first idea was to avoid AI completely. OpenStreetMap has a very good coverage of Munich, and many buildings in the city centre are tagged with their height, number of levels and even the shape of the roof. So I downloaded with the Overpass API everything inside a rectangle of roughly 4.8 by 4 km, from the Theresienwiese to the Englischer Garten: buildings, streets, tram lines, the Isar, parks and squares. A small Python script converts the 31 MB of raw JSON into a compact scene of 4.7 MB, with coordinates in metres around Marienplatz.

The viewer is a single page with three.js. An orthographic camera at the classic 2:1 pixel-art angle renders the scene into a low resolution render target, and a post-processing shader scales it up with nearest-neighbour filtering, draws one-pixel outlines where the depth changes and reduces the palette a little bit. Windows are not geometry: a shader draws them on every façade from the height and the position along the wall. Since I had the windows, adding a night mode where some of them light up was almost free. Trees are scattered randomly inside parks, and there is a list of places to fly to.

![image](/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/0.jpg#layoutTextWidth)

_The OpenStreetMap version: 16,611 buildings, extruded from their footprints._

It worked rather soon, with one funny bug. Two enormous blocks were towering over the Altstadt, more than three times the height of anything else. It turned out that St. Peter has a `height` of 91 metres in OpenStreetMap, which is the height of the tower, applied to the whole footprint of the church. The nave of the Frauenkirche had the same problem with its 60 metres. The fix was a heuristic: when a church has a height above 40 metres and a large footprint, the nave gets a sensible height and a separate tower with a spire is placed at one end.

The result is nice, but it is a diagram of Munich, not a painting. OpenStreetMap knows where a building is and how tall it is, but it does not know the colour of its façade, where the balconies are, or what is on the roof. No amount of shader tricks will get you to the Valencia level of detail from footprints alone.

#### Attempt two: Google Photorealistic 3D Tiles

Andy's write-up explains where the detail comes from. Google offers its photogrammetry of the world, the same mesh behind the 3D view of Google Earth, through the Map Tiles API as Photorealistic 3D Tiles. That gives you precise geometry and real textures in one go.

To render them I used [3d-tiles-renderer](https://github.com/NASA-AMMOS/3DTilesRendererJS), the library from NASA's AMMOS team, with three plugins: `GoogleCloudAuthPlugin` for the API key, `GLTFExtensionsPlugin` with a Draco decoder, because Google compresses the meshes, and `ReorientationPlugin`, which moves the whole planet so that Marienplatz sits at the origin with Y pointing up and Z pointing north. With that, the capture page is just an orthographic camera looking north at 35 degrees, rendering 1024 by 1024 pixel tiles at 0.3 metres per pixel. A Playwright script opens the page in headless Chrome, moves the camera tile by tile, waits until the renderer has nothing left to download and saves a PNG.

Each tile takes around 10 seconds. Because all of them come from the same projection, they fit together without any seam. For the pilot I captured a grid of 3 by 3 tiles around Marienplatz, about 920 metres on each side.

![image](/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/1.jpg#layoutTextWidth)

_The raw capture: nine tiles of Google 3D Tiles, from the Hofgarten at the top to Gärtnerplatz at the bottom._

#### Painting it with Gemini

The raw capture is a photo, with all the usual photogrammetry problems: melted edges, blurry trees and noise everywhere. The painting step is where the magic happens. Andy fine-tuned Qwen-Image-Edit with around 40 examples for this. For a pilot I wanted something faster, so I used Gemini 3 Pro Image (also known as Nano Banana Pro) through the Gemini API, with a long prompt describing the style and, more importantly, insisting that every building, street and tree must stay exactly where it is.

I tried two styles on the central tile. "Illustrated" asks for polished city-builder art, close to Tiny València. "Pixel" asks for 1990s pixel art, closer to the New York map.

![image](/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/2.jpg#layoutTextWidth)

_Left: Google capture. Centre: illustrated. Right: pixel._

The illustrated one won clearly. It is not perfect: the construction site next to the Neues Rathaus became an empty grey square, because the model decided that a building site does not belong in a nice picture. Everything else stayed in place, which for a general purpose model I find impressive. The pixel style looked more like a comic than like real pixel art, and would need a lot more work on the prompt.

#### The duplicated town hall

For the remaining eight tiles I did what looked reasonable: paint each one, and pass the already painted neighbours as a style reference so the colours match. The result looked great in every single tile. Put together, it was a disaster.

![image](/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/3.jpg#layoutTextWidth)

_The first mosaic. Count the town halls._

The model did not use the neighbours as a reference for the style. It used them as a reference for the content. The tile below Marienplatz contains a second Neues Rathaus, the two tiles at the top contain the Theatinerkirche twice, and the borders between tiles do not match at all. In retrospect it makes total sense: if you show an image model a picture and ask it for a picture, it will happily reuse whatever you gave it.

#### Infilling instead of referencing

The solution is the same trick Andy describes in his article: never show the model a separate reference, show it one single image where part of the content is already painted. I changed the pipeline to work with windows of 2 by 2 tiles, which is 2048 by 2048 pixels and a native output size for the model. Each window is a composite: painted pixels where they already exist, raw capture everywhere else. The prompt says that part of the image is already finished and the rest has to be painted in the same style, continuing across the boundary.

![image](/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/4.jpg#layoutTextWidth)

_Left: what the model receives, with the painted tile on the left and the raw capture on the right. Right: what it returns._

From the output I only keep the area that was not painted before, and I blend it 24 pixels into the existing painting to hide the join. The order matters: first the top left window, then top right and bottom left in parallel, because both can reuse the first result, and finally the bottom right window, which sees everything around it. Four calls of around 35 seconds each, instead of eight, and nothing to copy from.

![image](/articles/2026-11-10_painting-munich-one-tile-at-a-time/images/5.jpg#layoutTextWidth)

_The final mosaic, with every landmark exactly once._

The central tile, which was painted alone in the first round, is still slightly cleaner and more saturated than the ring around it. For the full map everything will be painted with infill from the beginning, so this should disappear.

#### Viewing it

A 3072 by 3072 pixel image is not something you want to send to a browser in one piece, and the full city will be much bigger. Same as isometric.nyc, the viewer uses [OpenSeadragon](https://openseadragon.github.io/). A small script cuts the mosaic into a Deep Zoom pyramid of 13 levels of 256 pixel tiles (6 MB in total for the pilot), and the browser only downloads the pieces you are looking at. A minimap, a few buttons and the mandatory "Imagery © Google" attribution complete the page.

#### How much did it cost

Less than a coffee in Munich:

- **Google Map Tiles API:** nothing, the pilot fits easily in the free monthly quota.
- **Gemini:** around 2 dollars in total, including the two style tests and the failed first mosaic. Each image of Nano Banana Pro costs around 13 cents.
- **The full city centre:** around 200 tiles. With windows of 2 by 2 tiles I estimate between 35 and 60 dollars, plus a few evenings of manually reviewing the water and the trees, which according to Andy were also his biggest pain.

One practical note: the Gemini API returned a 402 error the first time, because my AI Studio project was still on the old postpay billing and had zero prepaid credit. If you see "Your prepayment credits are depleted", you need to top up the project in AI Studio before anything works.

#### Lessons learned

- **OpenStreetMap is great for structure, not for texture.** The procedural version took an evening and it is fully reproducible, but it will always look like a diagram.
- **Do not give an image model anything you do not want to see in the output.** Style references are content references.
- **Infill solves consistency and seams at once.** A composite of painted and unpainted pixels is the most effective prompt I have written for this project.
- **Capture is cheap, painting is not.** Re-rendering Google tiles costs only time, so it is worth to get the camera, the angle and the scale right before spending a single cent on generation.
- **Read the terms.** Before publishing a map derived from Google's imagery, check the Map Tiles API terms of service. That is the next thing on my list, together with painting the rest of the city.

If you have liked this article, feel free to share it, 👏 it and/or leave a comment. This is the currency that fuels amateur writers.
