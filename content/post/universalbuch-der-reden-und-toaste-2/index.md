---
title: "Universalbuch der Reden und Toaste"
date: 2020-11-29T9:52:28+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier stammt aus dem Buch "Universalbuch der Reden und Toaste" von Justinus Abel, 9. vermehrte und verbesserte Auflage, erschienen ca. 1902 bei Levy & Müller, Stuttgart. <a class="worldcat" href="http://www.worldcat.org/oclc/729128580"><span class="screen-reader-text">WorldCat</span></a>'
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

Auch aus meiner Sammlung an Briefstellern und Ratgebern, eine neuere Auflage des [Universalbuchs der Reden und Toaste](/post/universalbuch-der-reden-und-toaste-1).

<!--more-->
