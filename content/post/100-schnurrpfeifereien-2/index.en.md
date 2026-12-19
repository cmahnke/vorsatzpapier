---
title: "Hundert Schnurrpfeifereinen"
date: 2020-12-28T13:04:53+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Hundert Schnurrpfeifereinen" by Sophus Tromholt, 13th edition, published 1906 by Reclam, Leipzig. <a class="worldcat" href="http://www.worldcat.org/oclc/255740370"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Cream
- Ochre
- Abstract
- Geometric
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

Another one from my collection of children's books.<!--more--> The 14th edition already has it's [own entry](/post/100-schnurrpfeifereien-1). This time [the whole book](https://xn--kinderbcher-zhb.projektemacher.org/post/100-schnurrpfeifereien-1) is available, too.
