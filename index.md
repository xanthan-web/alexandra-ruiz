---
title: Alexandra Ruiz
layout: base
date: 2026-12-26
---

{% include layout/profile-intro.html width="wide" %}

{% include layout/feature-block.html
  collection="projects" slug="old-spanish-trail"
  label="Current project" cta="Follow the trail" %}

{% include layout/section.html style="plain" width="wide" %}

{% assign sections = site.pages | where: "homepage", true %}
{% include cards/card-grid.html cards=sections %}

Alexandra Ruiz is not a real person. This site is the worked example for Xanthan's Portfolio starter, and every page on it is a text file. [Start a site like this one](https://xanthan-web.github.io/docs/getting-started/templates).

{% include layout/section-end.html %}
