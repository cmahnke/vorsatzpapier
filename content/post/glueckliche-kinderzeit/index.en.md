---
title: "Glückliche Kinderzeit"
date: 2020-09-17T07:37:34+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Glückliche Kinderzeit" by Lely Kempin, 7th edition, published 1925 by Velhagen and Klasing,  Bielefeld. <a class="worldcat" href="http://www.worldcat.org/oclc/257379110"><span class="screen-reader-text">WorldCat</span></a>'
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

An inexpensive gem from the 75¢ table of the [Antiquariat Pretzsch](https://antiquariat-pretzsch.de/) N°1.

<!--more-->
## Update 11/19/2020

The book itself is now available on [Kinderbücher](https://xn--kinderbcher-zhb.projektemacher.org/post/glueckliche-kinderzeit/).
