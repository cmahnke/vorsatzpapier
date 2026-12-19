---
title: "Die Heilige Insel"
date: 2020-09-26T07:37:53+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier stammt aus dem Buch "Die Heilige Insel" von Lely Kempin, 8. Auflage, erschienen 1921 bei Velhagen & Klasing, Bielefeld. <a class="worldcat" href="http://www.worldcat.org/oclc/936421290"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Beige
- Green
- Violet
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

Ein weiteres günstiges Fundstück vom 75¢ Tisch des [Antiquariats Pretzsch](https://antiquariat-pretzsch.de/) N°1.

<!--more-->
