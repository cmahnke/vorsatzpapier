---
title: 1x1 des Tapezierens - Versuch's mal selber
date: 2020-11-08T9:52:28+02:00
description: 'Das Buch "1x1 des Tapezierens - Versuch''s mal selber" von Georg Waterstradt, 5. Auflage erschienen 1973 im Verlag für Bauwesen, Berlin.'
params:
  issueYear: 1973
  iiifcontext: http://iiif.io/api/presentation/3/context.json
  view: book
  itemType: book
  noPreview: true
  iiif:
    manifest: ./manifest.json
    structure:
    - label: {de: [Vorwort zur 5. Auflage]}
      page: page003
    - label: {de: [Inhaltsverzeichnis]}
      page: page004
    - label: {de: [Womit es anfängt]}
      page: page007
    - label: {de: ['1. Gab es schon immer Tapete?']}
      page: page009
    - label: {de: [2. Über den Geschmack läßt sich streiten]}
      page: page012
      items:
      - label: {de: [2.1. Faustregeln für Tapetenwahl]}
        page: page012
      - label: {de: ['2.2. Schauwand – ja oder nein?']}
        page: page016
      - label: {de: ['2.3. Welche Farbe – welche Muster?']}
        page: page018
      - label: {de: [2.4. Die verschiedenen Tapetenmuster]}
        page: page021
    - label: {de: [3. Mit der Decke beginnen]}
      page: page023
      items:
      - label: {de: ['3.1. Leimfarbenanstrich, selbst zubereitet']}
        page: page024
      - label: {de: [3.2. Fertig geleimte Farben]}
        page: page024
      - label: {de: [3.3. Latexfarben]}
        page: page026
      - label: {de: [3.4. Das Streichen lernen wir schnell]}
        page: page027
    - label: {de: [4. Mit dem Zollstock in der Hand]}
      page: page030
      items:
      - label: {de: [4.1. Kein Rechenschieber notwendig]}
        page: page030
      - label: {de: ['4.2. Wieviel Tapete brauchen wir?']}
        page: page031
    - label: {de: [5. Gut vorbereitet ist halb vollendet]}
      page: page032
      items:
      - label: {de: [5.1. Etwas vom Kleister]}
        page: page032
      - label: {de: [5.2. Was noch gebraucht wird]}
        page: page033
    - label: {de: [6. Rund um die Wand]}
      page: page036
      items:
      - label: {de: [6.1. Auf feuchten Wänden hält keine Tapete]}
        page: page036
      - label: {de: [6.2. Decken- und Wandrisse schließen]}
        page: page037
      - label: {de: [6.3. Der Fleck muß vorher weg]}
        page: page038
      - label: {de: [6.4. Neue Tapete nicht auf alte kleben]}
        page: page040
      - label: {de: [6.5. Keine Tapete direkt auf Holzwände]}
        page: page042
      - label: {de: [6.6. Nicht auf alte Leimfarbe kleben]}
        page: page042
      - label: {de: [6.7. …und nicht auf rauhe Betonwände]}
        page: page044
      - label: {de: [6.8. Keine Hindernisse für Tapeten]}
        page: page044
    - label: {de: [7. Plastische Anstriche und Tapete]}
      page: page046
    - label: {de: [8. Vor Beginn]}
      page: page048
      items:
      - label: {de: [8.1. Erst die Makulatur]}
        page: page048
      - label: {de: [8.2. Auch Spachteln hilft]}
        page: page050
      - label: {de: [8.3. Etwas vom Schnurschlag]}
        page: page050
      - label: {de: ['8.4. Tapetenabschluß: ja oder nein?']}
        page: page052
    - label: {de: [9. Und nun geht das Tapezieren los]}
      page: page055
      items:
      - label: {de: [9.1. Rapport und was dahintersteckt]}
        page: page055
      - label: {de: [9.2. Das Zuschneiden der Tapeten]}
        page: page057
      - label: {de: [9.3. Das Einkleistern]}
        page: page058
      - label: {de: [9.4. Selfkante beschneiden]}
        page: page058
      - label: {de: [9.5. Einweichen]}
        page: page060
    - label: {de: [10. Das Ankleben der Tapeten]}
      page: page063
      items:
      - label: {de: ['10.1. Wo beginnen?']}
        page: page063
      - label: {de: [10.2. Etwas vom Schnurlot]}
        page: page063
      - label: {de: [10.3. Tapete richtig anfassen]}
        page: page064
      - label: {de: [10.4. Immer schön andrücken]}
        page: page066
      - label: {de: [10.5. Jetzt kommt die Fußleiste]}
        page: page067
      - label: {de: [10.6. Weitere Hindernisse]}
        page: page068
      - label: {de: [10.7. Lichtleitungen und Schalter]}
        page: page069
      - label: {de: [10.8. An Fenstern und Türen]}
        page: page070
      - label: {de: [10.9. Über das Tapezieren der Decke]}
        page: page071
      - label: {de: [10.10. Tapezieren – einmal anders herum]}
        page: page072
      - label: {de: [10.11. Tapete überstreichen]}
        page: page073
    - label: {de: ['11. Fehler, ihre Ursachen und Beseitigung']}
      page: page074
    - label: {de: [12. Verarbeiten von Plastfolie]}
      page: page079
  itemDescription: 'Hier handelt es sich um das Buch "1x1 des Tapezierens - Versuch''s mal selber" von Georg Waterstradt, 5. Auflage erschienen 1973 im Verlag für Bauwesen, Berlin. <a class="worldcat" href="http://www.worldcat.org/oclc/73914715"><span class="screen-reader-text">WorldCat</span></a>'
  cc: false
outputs:
  - iiif-manifest
  - html
  - mets
tags:
- Book
resources:
- src: "front.jpg"
  name: front
  params:
    iiif: front/info.json
    class: front
    view: true
- src: "page001.jpg"
  name: title
  params:
    iiif: page001/info.json
    class: title
- src: "page002.jpg"
  params:
    iiif: page002/info.json
- src: "page003.jpg"
  params:
    iiif: page003/info.json
- src: "page004.jpg"
  params:
    iiif: page004/info.json
- src: "page005.jpg"
  params:
    iiif: page005/info.json
- src: "page006.jpg"
  params:
    iiif: page006/info.json
- src: "page007.jpg"
  params:
    iiif: page007/info.json
    label: 7
- src: "page008.jpg"
  params:
    iiif: page008/info.json
    label: 8
- src: "page009.jpg"
  params:
    iiif: page009/info.json
    label: 9
- src: "page010.jpg"
  params:
    iiif: page010/info.json
    label: 10
- src: "page011.jpg"
  params:
    iiif: page011/info.json
    label: 11
- src: "page012.jpg"
  params:
    iiif: page012/info.json
    label: 12
- src: "page013.jpg"
  params:
    iiif: page013/info.json
    label: 13
- src: "page014.jpg"
  params:
    iiif: page014/info.json
    label: 14
- src: "page015.jpg"
  params:
    iiif: page015/info.json
    label: 15
- src: "page016.jpg"
  params:
    iiif: page016/info.json
    label: 16
- src: "page017.jpg"
  params:
    iiif: page017/info.json
    label: 17
- src: "page018.jpg"
  params:
    iiif: page018/info.json
    label: 18
- src: "page019.jpg"
  params:
    iiif: page019/info.json
    label: 19
- src: "page020.jpg"
  params:
    iiif: page020/info.json
    label: 20
- src: "page021.jpg"
  params:
    iiif: page021/info.json
    label: 21
- src: "page022.jpg"
  params:
    iiif: page022/info.json
    label: 22
- src: "page023.jpg"
  params:
    iiif: page023/info.json
    label: 23
- src: "page024.jpg"
  params:
    iiif: page024/info.json
    label: 24
- src: "page025.jpg"
  params:
    iiif: page025/info.json
    label: 25
- src: "page026.jpg"
  params:
    iiif: page026/info.json
    label: 26
- src: "page027.jpg"
  params:
    iiif: page027/info.json
    label: 27
- src: "page028.jpg"
  params:
    iiif: page028/info.json
    label: 28
- src: "page029.jpg"
  params:
    iiif: page029/info.json
    label: 29
- src: "page030.jpg"
  params:
    iiif: page030/info.json
    label: 30
- src: "page031.jpg"
  params:
    iiif: page031/info.json
    label: 31
- src: "page032.jpg"
  params:
    iiif: page032/info.json
    label: 32
- src: "page033.jpg"
  params:
    iiif: page033/info.json
    label: 33
- src: "page034.jpg"
  params:
    iiif: page034/info.json
    label: 34
- src: "page035.jpg"
  params:
    iiif: page035/info.json
    label: 35
- src: "page036.jpg"
  params:
    iiif: page036/info.json
    label: 36
- src: "page037.jpg"
  params:
    iiif: page037/info.json
    label: 37
- src: "page038.jpg"
  params:
    iiif: page038/info.json
    label: 38
- src: "page039.jpg"
  params:
    iiif: page039/info.json
    label: 39
- src: "page040.jpg"
  params:
    iiif: page040/info.json
    label: 40
- src: "page041.jpg"
  params:
    iiif: page041/info.json
    label: 41
- src: "page042.jpg"
  params:
    iiif: page042/info.json
    label: 42
- src: "page043.jpg"
  params:
    iiif: page043/info.json
    label: 43
- src: "page044.jpg"
  params:
    iiif: page044/info.json
    label: 44
- src: "page045.jpg"
  params:
    iiif: page045/info.json
    label: 45
- src: "page046.jpg"
  params:
    iiif: page046/info.json
    label: 46
- src: "page047.jpg"
  params:
    iiif: page047/info.json
    label: 47
- src: "page048.jpg"
  params:
    iiif: page048/info.json
    label: 48
- src: "page049.jpg"
  params:
    iiif: page049/info.json
    label: 49
- src: "page050.jpg"
  params:
    iiif: page050/info.json
    label: 50
- src: "page051.jpg"
  params:
    iiif: page051/info.json
    label: 51
- src: "page052.jpg"
  params:
    iiif: page052/info.json
    label: 52
- src: "page053.jpg"
  params:
    iiif: page053/info.json
    label: 53
- src: "page054.jpg"
  params:
    iiif: page054/info.json
    label: 54
- src: "page055.jpg"
  params:
    iiif: page055/info.json
    label: 55
- src: "page056.jpg"
  params:
    iiif: page056/info.json
    label: 56
- src: "page057.jpg"
  params:
    iiif: page057/info.json
    label: 57
- src: "page058.jpg"
  params:
    iiif: page058/info.json
    label: 58
- src: "page059.jpg"
  params:
    iiif: page059/info.json
    label: 59
- src: "page060.jpg"
  params:
    iiif: page060/info.json
    label: 60
- src: "page061.jpg"
  params:
    iiif: page061/info.json
    label: 61
- src: "page062.jpg"
  params:
    iiif: page062/info.json
    label: 62
- src: "page063.jpg"
  params:
    iiif: page063/info.json
    label: 63
- src: "page064.jpg"
  params:
    iiif: page064/info.json
    label: 64
- src: "page065.jpg"
  params:
    iiif: page065/info.json
    label: 65
- src: "page066.jpg"
  params:
    iiif: page066/info.json
    label: 66
- src: "page067.jpg"
  params:
    iiif: page067/info.json
    label: 67
- src: "page068.jpg"
  params:
    iiif: page068/info.json
    label: 68
- src: "page069.jpg"
  params:
    iiif: page069/info.json
    label: 69
- src: "page070.jpg"
  params:
    iiif: page070/info.json
    label: 70
- src: "page071.jpg"
  params:
    iiif: page071/info.json
    label: 71
- src: "page072.jpg"
  params:
    iiif: page072/info.json
    label: 72
- src: "page073.jpg"
  params:
    iiif: page073/info.json
    label: 73
- src: "page074.jpg"
  params:
    iiif: page074/info.json
    label: 74
- src: "page075.jpg"
  params:
    iiif: page075/info.json
    label: 75
- src: "page076.jpg"
  params:
    iiif: page076/info.json
    label: 76
- src: "page077.jpg"
  params:
    iiif: page077/info.json
    label: 77
- src: "page078.jpg"
  params:
    iiif: page078/info.json
    label: 78
- src: "page079.jpg"
  params:
    iiif: page079/info.json
    label: 79
- src: "page080.jpg"
  params:
    iiif: page080/info.json
    label: 80
- src: "back.jpg"
  name: back
  params:
    iiif: back/info.json
    class: back
---

Kurz vor dem Abschluss des Themenmonats über's tapezieren, hier noch eine Anleitung zum Thema.<!--more-->

<div class="source">
Gefunden bei <a target="_blank" href="https://www.neue-arbeit-brockensammlung.de/geschaefte/zweigstelle-kim/">KiM</a>
</div>
