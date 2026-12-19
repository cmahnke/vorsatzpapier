---
title: "Für junge Mütter"
date: 2021-01-28T07:00:00+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier stammt aus der Buch "Für junge Mütter ", 5. Auflage, von Dr. med. Fischer, erschienen ca. 1905 bei im Verlag von Wilhelm Möller, Berlin.'
tags:
- Book
- bookEndPaper
- Cream
- Grey
- Grid
- Ornamental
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

Wieder ein Stück aus der eigenen Sammlung.
<!--more-->
<div class="source">
Gekauft im <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
