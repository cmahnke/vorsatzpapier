---
title: "Der Jungfrau Leben im Lichte von Zeit und Ewigkeit"
date: 2021-01-14T10:37:53+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Der Jungfrau Leben im Lichte von Zeit und Ewigkeit" by Sophie von Reutern, published 1892 by Verlag der Vereinsbuchhandlung, Calw and Stuttgart. <a class="worldcat" href="http://www.worldcat.org/oclc/246876126"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Beige
- Green
- Geometric
- Ornamental
outputs:
  - iiif-manifest
  - html
resources:
- src: "front.jpg"
  name: front
  params:
    iiif: front/info.json
    class: front
- src: "title.jpg"
  name: title
  params:
    iiif: title/info.json
    class: title
- src: "front-verso.jpg"
  name: preview
  params:
    iiif: front-verso/info.json
    class: order-1
- src: "front-recto.jpg"
  params:
    iiif: front-recto/info.json
    class: order-2
---

<!--more-->
<div class="source">
Found at <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
