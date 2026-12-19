---
title: "Almanach 1899"
date: 2021-05-24T19:57:53+01:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is from the book calendar "Almanach omnibus illustré", issue for the year 1899, published ca. 1898 at Sceaux, Paris. <a class="worldcat" href="http://www.worldcat.org/oclc/472041475"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Blue
- Turquoise
- Violet
- Abstract
- Marble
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
- src: "end-verso.jpg"
  name: preview
  params:
    iiif: end-verso/info.json
    class: order-1
- src: "end-recto.jpg"
  params:
    iiif: end-recto/info.json
    class: order-2
---
The main topic at the time was the [Spanish–American War](https://en.wikipedia.org/wiki/Spanish%E2%80%93American_War).

<!--more-->
<div class="source">
A recommendation of the <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
