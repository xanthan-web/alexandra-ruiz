---
title: Research
layout: base
date: 2026-12-26
homepage: TRUE
position: 1
summary: The roads that crossed the Southwest before the railroad, and the government maps that left them out.
thumbnail: assets/images/maps/whipple-1854.webp
alt-text: "A detail of an 1854 survey map, with mountain ranges drawn in fine hachure"
header-image: /assets/images/maps/whipple-1854.webp
header-tier: section
header-filter: woodcut
header-title: Research
header-position: center
method:
  - title: Pin the sheet
    text: "I match points on the scan to the same points on a modern map: a river bend, a peak, a pueblo. The software stretches the sheet to fit. Where it has to stretch hardest, the surveyor was guessing."
  - title: Draw the roads
    text: "Over the top go the routes we know from diaries, trade records and National Park Service data. Each line carries a note saying how sure anyone is about it."
  - title: Read the gaps
    text: "Where a road crosses blank paper, I go back to the party's report and ask what they were doing that week. Usually they were somewhere else, looking for a grade a locomotive could climb."
in-progress:
  - title: Beale's wagon road
    text: "In 1857 Edward Beale laid out a wagon road along the 35th parallel, close to Whipple's line, and tried camels on it. I am pinning the map from his report to the same ground, to see how much of the survey became a road and how much stayed a drawing."
  - title: A gazetteer of springs
    text: "Every route across the Mojave was a list of springs, and the names changed with whoever was writing them down. I keep a table of each spring's names in Spanish, English and Southern Paiute sources, with coordinates where I can find them. It is the least glamorous thing I do, and the one other researchers ask for."
---

## What I work on
{: .kicker}

The railroad surveys of the 1850s mapped a country that already had roads, and left most of them off. I put them back.
{: .statement}

In 1853 the War Department sent survey parties across the West to find a route for a railroad to the Pacific. The maps they brought back are careful and handsome. They also leave out a good deal of what was already there: trade roads, wagon traces and Indigenous trails that had carried people and goods for generations.

My dissertation, *Off the Sheet: Roads the Railroad Surveys Left Out*, puts some of those roads back. I pin each survey sheet to its place on a modern map, draw the known routes over it, and look at where the two disagree. The disagreements are the interesting part.

{% include typography/pullquote.html text="A survey shows what its party was looking for, and what it could afford not to see." %}

## How it works

Each sheet goes through the same three jobs, in this order.

{% include layout/feature-grid.html features=page.method columns=3 %}

## The Old Spanish Trail on Whipple's map

This is the first sheet I finished. The scan is Lieutenant A. W. Whipple's 1854 survey near the 35th parallel. The lines are the routes of the Old Spanish Trail, from National Park Service data. Drag the map to move around it, and click a marker to read about the place.

{% include maps/figure-map.html
   overlay-image="/assets/images/maps/whipple-1854.webp"
   overlay-bounds="32.45416, -119.73999, 37.10777, -106.34216"
   overlay-alt="Whipple's 1854 survey map with the routes of the Old Spanish Trail drawn over it"
   geojson="/assets/data/old-spanish-trail.geojson"
   basemap="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
   basemap-attribution="&copy; OpenStreetMap contributors"
   center="35.9, -112.9"
   zoom="6"
   height="34rem"
   caption="Whipple's 1854 survey, with the routes of the Old Spanish Trail drawn over it. Trail data: National Park Service."
   attribution="Trail data: National Park Service. Historic map: Whipple survey, 1854." %}

The main route runs off the top of the sheet. Whipple was surveying for a railroad along one line of latitude, and the caravans went well north of it to find water. Nothing is wrong with the scan. The trail and the survey wanted different things from the same country.

[Read the story map](projects/old-spanish-trail/){: .btn-primary}

{% include layout/section.html style="alt" %}

## Also in progress

{% include layout/feature-grid.html features=page.in-progress columns=2 style="panels" %}

{% include layout/section-end.html %}

## The sheets

Five surveys, in the order I mean to get through them. Scanned means I have an image good enough to work from. Pinned means it is sitting on a modern map. Traced means the roads are on it too.

| Survey | Years | Line | Where it stands |
|---|---|---|---|
| Whipple | 1853–54 | 35th parallel | Traced. It is the map on this page. |
| Beale's wagon road | 1857–58 | 35th parallel | Pinned. The tracing is half done. |
| Gunnison and Beckwith | 1853–54 | 38th and 39th parallels | Scanned. |
| Williamson | 1853 | The California passes | Scanned. |
| Parke | 1854–55 | 32nd parallel | Not started. |

## Writing

- "Off the Sheet: What a Railroad Survey Could Not See." *Journal of Public History and Technology* 12, no. 2 (2022): 45–62.
- With Jeff Tran. "Pinning Old Maps to the Ground: Georeferencing in the Classroom." In *Digital Heritage in Practice*, edited by L. Johnson. Desert University Press, 2023.

## Talks

- "The Trail That Leaves the Map." Digital Humanities Southwest Conference, Albuquerque, 2023.
- "What a Railroad Survey Could Not See." American Historical Association Annual Meeting, 2022.
- "One Map, One Week: Teaching with a Single Sheet." THATCamp Southwest, 2021.

The full list is on my [CV](cv).
