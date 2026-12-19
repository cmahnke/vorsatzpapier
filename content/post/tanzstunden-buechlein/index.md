---
title: "Tanzstunden Büchlein"
date: 2023-12-18T17:13:30+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier ist aus dem Buch "Tanzstunden Büchlein" von Rosemarie Schittenhelm, erschienen 1955 bei der Franckh''schen Verlagshandlung, Stuttgart. <a class="worldcat" href="http://www.worldcat.org/oclc/73736770"><span class="screen-reader-text">WorldCat</span></a>'
outputs:
  - iiif-manifest
  - html
tags:
- bookEndPaper
- Book
- Cream
- Red
- Figurative
resources:
- src: "end-verso.jpg"
  name: preview
  params:
    iiif: end-verso/info.json
    cropWidth: 2000
    cropHeight: 2000   
- src: "end-recto.jpg"
  name: page
  params:
    iiif: end-recto/info.json
- src: "title.jpg"
  name: title
  params:
    iiif: title/info.json
- src: "front.jpg"
  name: front
  params:
    iiif: front/info.json
---

Ein eher seltener Fund: Ein gestaltetes Vorsatzpapier aus deinem Buch aus den 50ern.<!--more-->
<div class="source">
Eine freundliche Empfehlung des <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
