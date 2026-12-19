---
title: "Kultur-Kuriosa - Second volume"
date: 2021-06-29T19:57:53+01:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: endpaper
  itemType: book
  itemDescription: 'This endpaper is taken from the book "Kultur-Kuriosa", first volume by Max Kemmerich, published 1910 by Albert Langen, Munich. <a class="worldcat" href="http://www.worldcat.org/oclc/923684527"><span class="screen-reader-text">WorldCat</span></a>'
tags:
- Book
- bookEndPaper
- Brown
- Cream
- Green
- Geometric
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
  name: preview
  params:
    iiif: end-recto/info.json
    class: order-2
---
This is the second volume, because it was published as a part of a different edition than the [first volume](/post/kultur-kuriosa-1), the endpaper is also different. More about the [author](https://de.wikipedia.org/wiki/Max_Kemmerich) is available in the Wikipadia (in German only).

<!--more-->
Found at [Antiquariat Pretzsch](https://antiquariat-pretzsch.de/) N°1.
