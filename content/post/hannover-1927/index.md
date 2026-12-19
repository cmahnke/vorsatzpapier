---
title: 'Hannover die Großstadt im Grünen'
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
description: 'Fritz Stadelmann: Hannover die Großstadt im Grünen. Herausgegeben und verlegt vom Verkehrs-Verein Hannover e.V., Hannover 1927. <a class="worldcat" href="https://www.worldcat.org/de/title/72612183"><span class="screen-reader-text">WorldCat</span></a>'
date: 2024-06-23T20:25:07+02:00
outputs:
  - iiif-manifest
  - html
tags:
- Book
- bookEndPaper
- Cream
- Grey
- Abstract
resources:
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
- src: "front-verso.jxl"
  name: preview
  params:
    iiif: front-verso/info.json
    class: order-1
    cropWidth: 2000
    cropHeight: 2000    
- src: "front-recto.jxl"
  params:
    iiif: front-recto/info.json
    class: order-2
---

Das Vorsatzpapier zum Beitrag auf [Backsteinexpressionismus](https://backsteinexpressionismus.projektemacher.org/post/hannover-1927/).
