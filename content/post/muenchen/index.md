---
title: 'München und Umgebung'
date: 2021-06-15T16:29:42+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "München und Umgebung" published 1904 by Verlag von Preuss'' Institut Graphik, Berlin and Leipzig. <a class="worldcat" href="http://www.worldcat.org/oclc/633142994"><span class="screen-reader-text">WorldCat</span></a>'
outputs:
  - iiif-manifest
  - html
tags:
- Book
- bookEndPaper
- Ochre
- Red
- Abstract
- Geometric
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
  params:
    iiif: front-verso/info.json
    class: order-1
- src: "front-recto.jpg"
  name: preview
  params:
    iiif: front-recto/info.json
    class: order-2
---
Ein schöner Bildband über München mit sehr jugendstiligem Vorsatzpapier.

<!--more-->
<div class="source">
Gekauft im <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
