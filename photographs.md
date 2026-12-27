---
title: Photographs
layout: base
date: 2026-12-26
homepage: TRUE
position: 3
summary: I take a camera when I walk. Mostly I photograph ground, and what grows on it or crosses it.
thumbnail: assets/images/photographs/two-track.jpg
alt-text: "An old two-track road running down a dry valley toward a distant city, with granite boulders in the foreground"
header-image: /assets/images/photographs/panorama.jpg
header-tier: section
header-filter: photo
header-title: Photographs
header-position: center
photos:
  - /assets/images/photographs/city-from-the-rocks.jpg
  - /assets/images/photographs/red-flower.jpg
  - /assets/images/photographs/grass-and-cloud.jpg
  - /assets/images/photographs/purple-flowers.jpg
  - /assets/images/photographs/lake.jpg
  - /assets/images/photographs/ridge.jpg
photo-captions:
  - The city from the rocks, with a mountain on the horizon.
  - One red flower beside a cholla.
  - Dry grass under a heavy sky.
  - Purple flowers at the edge of the path.
  - Clouds on still water. No historical argument is intended.
  - A ridge of granite and scrub.
photo-descriptions:
  - A wide view over a city on a plain, framed by pale boulders and bare branches, with a single mountain on the far horizon
  - A single red flower on a thin stem beside a spiny cholla cactus
  - A slope of dry golden grass under dark clouds, with a city in the distance
  - A cluster of small purple flowers in sandy ground among sagebrush and cholla
  - Clouds reflected in a still lake, with low mesas on the far shore
  - A rocky ridge covered in scrub under a clear blue sky
---

## Walking

I take a camera when I walk. Mostly I photograph ground: what grows on it, what crosses it, and how far you can see from it. None of these pictures is evidence of anything. They are how I remember that the places on my maps are places.

{% include images/carousel.html
  images=page.photos
  captions=page.photo-captions
  alt-texts=page.photo-descriptions
%}

## Roads that are still there

{% capture road_text %}The photograph I go back to most is this one. An old two-track runs straight down the valley, well below the trail I was standing on. Nobody drives it now, and it is on none of the maps I own.

That is most of my dissertation in one picture. A road does not need a map to exist, and a map can be finished, engraved and bound without it.{% endcapture %}

{% include images/figure-wrap.html
  image-path="/assets/images/photographs/two-track.jpg"
  image-position="right"
  image-width="45%"
  alt-text="A faint two-track road running down a dry valley toward a distant city, with granite boulders in the foreground"
  caption="The two-track, from the trail above it."
  text=road_text
%}
