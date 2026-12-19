---
title: "Kassel und Wilhelmshöhe."
date: 2020-12-21T19:26:53+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'Dieses Vorsatzpapier stammt aus der Bildermappe "Kassel und Wilhelmshöhe.", erschienen zwischen ca. 1890 und 1910 bei Max Siering, Cassel. <a class="worldcat" href="http://www.worldcat.org/oclc/10159187"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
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
- src: "end-recto.jpg"
  name: preview
  params:
    iiif: end-recto/info.json
    class: order-1
    cropWidth: 2000
    cropHeight: 2000
---
Dies ist das Vorsatzpapier einer Sammelmappe mit Bildern aus Kassel um 1900.

<!--more-->
<div class="source">
Gekauft im <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
