---
title: "Universalbuch der Reden und Toaste"
date: 2020-11-29T9:52:28+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Universalbuch der Reden und Toaste" by Justinus Abel, 9th increased and improved edition, published around 1902 by Levy & Müller, Stuttgart. <a class="worldcat" href="http://www.worldcat.org/oclc/729128580"><span class="screen-reader-text">WorldCat</span></a>'
outputs:
  - iiif-manifest
  - html
tags:
- Book
- bookEndPaper
- Beige
- Brown
- Ochre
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
  params:
    iiif: end-verso/info.json
    class: order-1
- src: "end-recto.jpg"
  name: preview
  params:
    iiif: end-recto/info.json
    class: order-2
---

Also from my collection of letter writers and guides, a more recent edition of the [Universalbuchs der Reden und Toaste](/post/universalbuch-der-reden-und-toaste-1).

<!--more-->
