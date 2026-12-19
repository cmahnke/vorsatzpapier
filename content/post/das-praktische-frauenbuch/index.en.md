---
title: "Das praktische Frauenbuch"
date: 2021-02-04T07:00:00+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Das praktische Frauenbuch", by Wilhelm Möller, published 1901 by Wilhelm Möller himself, Berlin. <a class="worldcat" href="http://www.worldcat.org/oclc/249946401"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Cream
- Grey
- Floral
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
Another book from my collection.
<!--more-->
<div class="source">
Found at <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
