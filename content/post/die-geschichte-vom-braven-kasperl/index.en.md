---
title: "Die Geschichte vom braven Kasperl"
date: 2024-01-08T16:22:53+01:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Die Geschichte vom braven Kasperl und dem schönen Annerl" by Clemens Brentano, with lithographs by Carl Schulda, published in 1920 by Verlag Paul Knepler, Vienna. <a class="worldcat" href="https://search.worldcat.org/de/title/163022841"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Black
- Cream
- Abstract
outputs:
  - iiif-manifest
  - html
resources:
- src: "front-paper.jxl"
  name: preview
  params:
    iiif: front-paper/info.json
    class: order-1
    cropWidth: 2000
    cropHeight: 2000  
- src: "front.jxl"
  name: front
  params:
    iiif: front/info.json
    class: front
- src: "title.jxl"
  name: title
  params:
    iiif: title/info.json
    class: title
---

As the book is relatively small and the endpaper is both small and not repeated, this paper is exceptionally shown as a single image.

<!--more-->
<div class="source">
Bought at <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
