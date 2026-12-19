---
title: "Die Geschichte vom braven Kasperl"
date: 2024-01-08T16:22:53+01:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier stammt aus dem Buch "Die Geschichte vom braven Kasperl und dem schönen Annerl" von Clemens Brentano, mit Lithographien von Carl Schulda, erschienen 1920 beim Verlag Paul Knepler, Wien. <a class="worldcat" href="https://search.worldcat.org/de/title/163022841"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Black
- Cream
- Abstract
outputs:
  - iiif-manifest
  - html
resources:
- src: "front-paper.jxl"
  name: preview
  params:
    iiif: front-paper/info.json
    class: order-1
    cropWidth: 2000
    cropHeight: 2000  
- src: "front.jxl"
  name: front
  params:
    iiif: front/info.json
    class: front
- src: "title.jxl"
  name: title
  params:
    iiif: title/info.json
    class: title
---

Da das Buch relativ klein und das Vorsatzpapier sowohl kleinteilig ist und sich dazu auch nicht wiederholt, ist diese Papier ausnahmsweise als einzelnes Bild abgebildet.

<!--more-->
<div class="source">
Gekauft im <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
