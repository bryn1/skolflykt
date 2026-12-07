# Skolflykt Obby 3D

Ett webbaserat 3D-obby-spel (Three.js + Tailwind + Tone.js) där målet är att fly skolan
genom en svävande hinderbana. Spelas direkt i webbläsaren — mus föruts/kamera, tangenter
eller touch-knappar för hopp.

## Spela online

**https://sibbamala.com/skolflykt/**

## Hosting

Static app på vm106 (MC 13187/13188): den publik repo pushas → vm106-reconcilern
speer `index.html` via `hosting.yaml` på repo-root. Alla bibliotek (three.js, Tailwind,
Tone.js, Google Fonts) laddas från publike CDN:er i besökarens webbläsare — sajten
samlar ingen data och har ingen backend.

## Filer

- `index.html` — hela spelet (ett enda fristående HTML-dokument)
- `hosting.yaml` — vm106-hosting-deklaration (strict JSON)
- `LEDGER.md` — projektledger
