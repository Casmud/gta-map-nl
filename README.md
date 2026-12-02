# Kaart van Nederland in open-wereld-gamestijl

Een webkaart van Nederland in de stijl van een moderne open-wereld-game: wit-blauwe gebouwen, turquoise water, zandstranden, groene parken en donkere 'fog' buiten het gebied.

- Uitgezoomd: platte 2D-topview van heel Nederland.
- Vanaf zoomniveau ~13,5 kantelt de camera geleidelijk naar een 3D birds-eye view met gebouwen.
- Ondergrond: [PDOK BRT-Achtergrondkaart](https://api.pdok.nl/kadaster/brt-achtergrondkaart/ogc/v1) (vector tiles).
- Terreinhoogte (3D-reliëf): [AHN](https://www.ahn.nl) maaiveldhoogte via de PDOK WCS, met wereldwijde [Terrarium-hoogtetegels](https://registry.opendata.aws/terrain-tiles/) als terugval en voor lage zoomniveaus.
- Gebouwhoogtes: [3DBAG](https://3dbag.nl) WFS, met een geschatte hoogte als terugval.
- Gebouwd met [MapLibre GL JS](https://maplibre.org).

Live: https://casmud.github.io/gta-map-nl/

Toetsen: C centreren, V 2D/3D (auto/aan/uit), H reliëf (×1,5 / ×4 / uit), M marker plaatsen, X route wissen, Esc sluiten.

Geen merknamen, logo's of assets van bestaande games; alleen de stijl is nagebootst.

## Functies
- Zoekbalk (PDOK Locatieserver): vlieg naar een plaats of adres.
- Echte GPS-positie (terugval: de Dam).
- Extra POI's (12 categorieën: eten, winkels, kleding/kappers, geld, auto, OV, sport, uitgaan, hotels, zorg/politie, natuur, bezienswaardigheden) en 3D-bomen uit OpenStreetMap (Overpass API), vanaf zoom ~14,5.
- Vanaf zoom 17 echte wegvlakken uit PDOK BGT: rijbanen, fietspaden, stoepen, parkeervakken, bermen.
- Route over echte wegen (OSRM via routing.openstreetmap.de): auto, fiets of lopen.
- Klik op een 3D-gebouw: highlight plus adres, bouwjaar, hoogte, gebruiksdoel.
- Vereenvoudigde 3D-landmarks: Domtoren, Euromast, Erasmusbrug, Westertoren, molens van Kinderdijk en Zaanse Schans.
- Hoogste zoom: schuine daken (benadering uit 3DBAG-dakhoogtes), huisnummers (PDOK BAG), straatnamen (BRT), groen en water in detail (BGT: struiken in 3D, kademuren, steigers, bruggen), straatmeubilair en wegmarkeringen (OpenStreetMap).
- Lettertype voor labels: Noto Sans (SIL Open Font License), meegeleverd in `fonts/` via protomaps/basemaps-assets.

## 3D-reliëf: hoe alles op het terrein 'plakt'
- **Terrein**: een eigen `dem://`-protocol haalt per kaarttegel de AHN-DTM (maaiveld, zonder gebouwen en bomen) op in RD New, projecteert die naar de Web Mercator-tegel en codeert hem als Terrarium-PNG. MapLibre maakt daar een 3D-mesh van (`terrain`), plus een subtiele reliëfschaduw (`hillshade`). Gaten in de AHN (water, plekken onder panden) worden gevuld met de laagste buurwaarde, de rest uit Terrarium.
- **Wegen, water, groen, labels, markers, routes**: worden door MapLibre automatisch over het terrein gedrapeerd.
- **Gebouwen, bomen, landmarks en straatmeubilair** (fill-extrusion): MapLibre zet elk object op de terreinhoogte onder het midden van de footprint en laat de muren 10 m de grond in lopen, zodat er op een helling niets zweeft.
- **Schuine daken** (eigen WebGL-laag): krijgen dezelfde terreinhoogte onder het midden van het pand mee, zodat ze precies op de muren blijven staan.
- Nederland is plat, dus de hoogtes staan standaard ×1,5 overdreven; met H ga je naar ×4 (dijken, terpen en de Veluwe springen er dan uit) of zet je het reliëf uit.
