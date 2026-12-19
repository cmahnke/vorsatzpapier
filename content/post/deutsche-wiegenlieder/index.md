---
title: "Deutsche Wiegenlieder"
date: 2020-08-05T19:36:07+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier ist aus dem Buch "Deutsche Wiegenlieder" von Hans Fraungruber, erschienen ca. 1909 im Verlag Gerlach und Wiedling, Wien und Leipzig, entnommen.  <a class="worldcat" href="http://www.worldcat.org/oclc/256761549"><span class="screen-reader-text">WorldCat</span></a>'
outputs:
  - iiif-manifest
  - html
tags:
- Book
- bookEndPaper
- Cream
- Olive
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
Die Digitalisierung dieses Vorsatzpapiers wurde durch eine freundliche Leihgabe des [Antiquariats Pretzsch](https://antiquariat-pretzsch.de/) unterstützt. Wer Interesse an historischen Vorsatzpapieren hat, kann dort eine große Auswahl finden.
<!--more-->
Es dient als Hintergrund für den [Krähenbeißer](https://krähenbeisser.de).

## Update 25.9.2020

Der Hintergrund des [Krähenbeißers](https://krähenbeisser.de) wurde [aktualisiert](/post/niedersachsens-sagenborn).

## Update 19.11.2020

Das Buch selbst ist nun auf [Kinderbücher](https://xn--kinderbcher-zhb.projektemacher.org/post/deutsche-wiegenlieder/) komplett einzusehen.
