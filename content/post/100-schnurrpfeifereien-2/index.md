---
title: "Hundert Schnurrpfeifereinen"
date: 2020-12-28T13:04:53+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier stammt aus dem Buch "Hundert Schnurrpfeifereinen" von Sophus Tromholt, 13. Auflage, erschienen 1906 bei Reclam, Leipzig. <a class="worldcat" href="http://www.worldcat.org/oclc/255740370"><span class="screen-reader-text">WorldCat</span></a>'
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

Wieder ein Buch aus der eigenen Sammlung.<!--more--> Die 14. Auflage war in [100 Schnurrpfeifereien 1](/post/100-schnurrpfeifereien-1) bereits zusehen. Diesmal kann auch [das ganze Buch](https://xn--kinderbcher-zhb.projektemacher.org/post/100-schnurrpfeifereien-1) betrachtet werden.
