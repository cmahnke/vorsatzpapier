---
title: "Vielles chansons pour les petits enfants"
date: 2020-12-01T9:52:28+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: '"Vielles chansons pour les petits enfants" von Charles-Marie Widor und Louis Maurice Boutet de Monvel, erschienen ca. 1884 bei E. Plon, Nourrit et Cie., Paris. <a class="worldcat" href="http://www.worldcat.org/oclc/971014633"><span class="screen-reader-text">WorldCat</span></a>'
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

Dies ist zwar kein Vorsatzpapier sondern ein Buchdeckel (also bedruckter Stoff), aber es passt trotzdem in diese Sammlung,<!--more--> das Buch selbst kann man sich bei [Kinderbücher](https://xn--kinderbcher-zhb.projektemacher.org/post/vieilles-chansons-et-rondes) ansehen.
<div class="source">
Gefunden im <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°2.
</div>
