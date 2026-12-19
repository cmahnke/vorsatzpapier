---
title: "Glückliche Kinderzeit"
date: 2020-09-17T07:37:34+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier stammt aus dem Buch "Glückliche Kinderzeit" von Lely Kempin, 7. Auflage, erschienen 1925 bei Velhagen und Klasing in Bielefeld. <a class="worldcat" href="http://www.worldcat.org/oclc/257379110"><span class="screen-reader-text">WorldCat</span></a>'
outputs:
  - iiif-manifest
  - html
tags:
- Book
- bookEndPaper
- Blue
- Cream
- Orange
- Figurative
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

Ein günstiges Fundstück vom 75¢ Tisch des [Antiquariats Pretzsch](https://antiquariat-pretzsch.de/) N°1.

<!--more-->
## Update 19.11.2020

Das Buch selbst ist nun auf [Kinderbücher](https://xn--kinderbcher-zhb.projektemacher.org/post/glueckliche-kinderzeit/) komplett einzusehen.
