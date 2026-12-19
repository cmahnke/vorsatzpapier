---
title: "Berlin halb und halb"
date: 2023-10-15T16:22:53+01:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'his endpaper is taken from the book "Berlin halb und halb" by Werner Kruse and Hans Rauschning, published 1959 by Lothar Blanvalet Verlag, Berlin. <a class="worldcat" href="https://search.worldcat.org/de/title/250786300"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Pink
- Red
- Figurative
outputs:
  - iiif-manifest
  - html
resources:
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
- src: "end-verso.jxl"
  name: preview
  params:
    iiif: end-verso/info.json
    class: order-1
    cropWidth: 2000
    cropHeight: 2000   
- src: "end-recto.jxl"
  params:
    iiif: end-recto/info.json
    class: order-2
---

Not only the endpapers, but also the illustrations are worth seeing!

<!--more-->
<div class="source">
Found at <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
