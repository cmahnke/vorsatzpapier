---
title: "Vielles chansons pour les petits enfants"
date: 2020-12-01T9:52:28+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: '"Vielles chansons pour les petits enfants" by Charles-Marie Widor and Louis Maurice Boutet de Monvel, published around 1884 by E. Plon, Nourrit et Cie., Paris. <a class="worldcat" href="http://www.worldcat.org/oclc/971014633"><span class="screen-reader-text">WorldCat</span></a>'
outputs:
  - iiif-manifest
  - html
tags:
- Book
- Fabric
- Grey
- Red
- Dots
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
- src: "back.jpg"
  name: preview
  params:
    iiif: back/info.json
    class: order-1
    cropWidth: 3000
    cropHeight: 3000
---

This is not an endpaper but a book cover (i.e. printed canvas), but it still fits into this collection,<!--more--> the book itself can be viewed at [Kinderbücher](https://xn--kinderbcher-zhb.projektemacher.org/post/vieilles-chansons-et-rondes).
<div class="source">
Found at <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°2.
</div>
