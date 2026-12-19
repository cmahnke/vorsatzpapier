---
title: "Also sprach Zarathustra"
date: 2021-03-09T16:22:53+01:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Also sprach Zarathustra: ein Buch für Alle und Keinen" by Friedrich Nietzsche, published 1900 by C. G. Naumann, Leipzig. <a class="worldcat" href="http://www.worldcat.org/oclc/864264525"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Olive
- Yellow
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
  name: preview
  params:
    iiif: end-verso/info.json
    class: order-1
- src: "end-recto.jpg"
  params:
    iiif: end-recto/info.json
    class: order-2
---

Finally, the book shops are open again!

<!--more-->
<div class="source">
Found at <a target="_blank" href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch</a> N°1.
</div>
