# Kaart van Nederland in open-wereld-gamestijl

Een webkaart van Nederland in de stijl van een moderne open-wereld-game: wit-blauwe gebouwen, turquoise water, zandstranden, groene parken en donkere 'fog' buiten het gebied.

- Uitgezoomd: platte 2D-topview van heel Nederland.
- Vanaf zoomniveau ~13,5 kantelt de camera geleidelijk naar een 3D birds-eye view met gebouwen.
- Ondergrond: [PDOK BRT-Achtergrondkaart](https://api.pdok.nl/kadaster/brt-achtergrondkaart/ogc/v1) (vector tiles).
- Gebouwhoogtes: [3DBAG](https://3dbag.nl) WFS, met een geschatte hoogte als terugval.
- Gebouwd met [MapLibre GL JS](https://maplibre.org).

Live: https://casmud.github.io/gta-map-nl/

Toetsen: C centreren, V 2D/3D (auto/aan/uit), M marker plaatsen, X route wissen, Esc sluiten.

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
