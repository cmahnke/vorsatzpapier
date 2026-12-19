---
title: "Der grosse Brand und Wiederaufbau von Hamburg"
date: 2020-10-08T09:46:20+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Der grosse Brand und Wiederaufbau von Hamburg" by Julius Faulwasser, published 1892 by Otto Meißner, Hamburg. <a class="worldcat" href="http://www.worldcat.org/oclc/1152529039"><span class="screen-reader-text">WorldCat</span></a>
  '
outputs:
  - iiif-manifest
  - html
tags:
- bookEndPaper
- Book
- Brown
- Cream
- Olive
- Floral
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

From my own collection.
<!--more-->
<div class="source">
Bought at <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
