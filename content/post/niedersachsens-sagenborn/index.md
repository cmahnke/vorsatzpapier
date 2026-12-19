---
title: "Niedersachsens Sagenborn"
date: 2020-09-25T16:54:45+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier stammt aus dem Buch "Niedersachsens Sagenborn" von Karl Henniger, erschienen 1907 im Verlag August Lax, Hildesheim. <a class="worldcat" href="http://www.worldcat.org/oclc/903072932"><span class="screen-reader-text">WorldCat</span></a>'
outputs:
  - iiif-manifest
  - html
tags:
- Book
- bookEndPaper
- Blue
- Cream
- Grey
- Figurative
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
Dieses schöne Fundstück ist die Quelle für den neuen Hintergrund des [Krähenbeißers](https://krähenbeisser.de).<!--more--> Es ist eine Empfehlung des [Antiquariats Pretzsch](https://antiquariat-pretzsch.de/). Die Buchdetektivinnen dort finden auch das richtige Vorsatzpapier für eure Internetauftritte.
