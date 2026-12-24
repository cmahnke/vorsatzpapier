---
title: "Das Füllhorn der Fee"
date: 2021-06-08T19:57:53+01:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Das Füllhorn der Fee" by Jeannot Emil von Grotthuß, 5th edition, published around 1918 by Greiner & Pfeiffer, Stuttgart. <a class="worldcat" href="http://www.worldcat.org/oclc/256827328"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Fabric
- Blue
- Cream
- Green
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
- src: "end-verso.jpg"
  params:
    iiif: end-verso/info.json
    class: order-1
- src: "end-recto.jpg"
  params:
    iiif: end-recto/info.json
    class: order-2
- src: "back.jpg"
  name: preview
  params:
    iiif: back/info.json
    class: order-3
---

This book not only has a beautiful deep blue endpaper, but is also covered with a patterned, padded fabric.
<!--more-->
Yet another inexpensive find from the 75¢ table of the [Antiquarian Pretzsch](https://antiquariat-pretzsch.de/) N°1.
