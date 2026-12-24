---
title: "Das Füllhorn der Fee"
date: 2021-06-08T19:57:53+01:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier stammt aus dem Buch "Das Füllhorn der Fee" von Jeannot Emil von Grotthuß, 5. Auflage, erschienen ca. 1918 bei Greiner & Pfeiffer, Stuttgart. <a class="worldcat" href="http://www.worldcat.org/oclc/256827328"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Fabric
- Blue
- Cream
- Green
- Floral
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
  params:
    iiif: end-verso/info.json
    class: order-1
- src: "end-recto.jpg"
  params:
    iiif: end-recto/info.json
    class: order-2
- src: "back.jpg"
  name: preview
  params:
    iiif: back/info.json
    class: order-3
---

Die Buch hat nicht nur ein schönes tiefblaues Vorsatzpapier, sondern ist auch mit einem gemustertem, gepolstertem Stoff bespannt.
<!--more-->
Dies ist ein weiteres günstiges Fundstück vom 75¢ Tisch des [Antiquariats Pretzsch](https://antiquariat-pretzsch.de/) N°1.
