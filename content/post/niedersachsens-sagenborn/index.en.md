---
title: "Niedersachsens Sagenborn"
date: 2020-09-25T16:54:45+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Niedersachsens Sagenborn" by Karl Henniger, published 1907 by August Lax, Hildesheim. <a class="worldcat" href="http://www.worldcat.org/oclc/903072932"><span class="screen-reader-text">WorldCat</span></a>'
outputs:
  - iiif-manifest
  - html
tags:
- Book
- bookEndPaper
- Blue
- Cream
- Grey
- Figurative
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
This beautiful pattern is the new background of the [Krähenbeißer](https: //krähenbeisser.de).<!--more--> It has been a recommendation of the [Antiquariat Pretzsch](https://antiquariat-pretzsch.de/). The book detectives there will also find the right endpaper for your internet presence or art projects.
