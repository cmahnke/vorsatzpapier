---
title: "Der grosse Brand und Wiederaufbau von Hamburg"
date: 2020-10-08T09:46:20+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier stammt aus dem Buch "Der grosse Brand und Wiederaufbau von Hamburg" von Julius Faulwasser, erschienen 1892 bei Otto Meißner, Hamburg. <a class="worldcat" href="http://www.worldcat.org/oclc/1152529039"><span class="screen-reader-text">WorldCat</span></a>'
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

Ein weiteres Fundstück aus der eigenen Sammlung.
<!--more-->
<div class="source">
Gekauft im <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
