---
title: "Album"
date: 2021-03-15T16:29:42+02:00
params:
  iiifContext: http://iiif.io/api/image/2/context.json
  view: portfolio
outputs:
  - iiif-manifest
  - html
tags:
- Portfolio
- Cream
- Olive
- Ornamental
resources:
- src: "front.jpg"
  params:
    iiif: front/info.json
- src: "front-recto.jpg"
  name: preview
  params:
    iiif: front-recto/info.json
- src: "front-verso.jpg"
  params:
    iiif: front-verso/info.json
---
Dies ist das Vorsatzpapier eines Albums mit Einträgen von zwischen 1922 bis 1930. Es selbst ist vermutlich älter.
