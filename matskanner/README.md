# Matskanner — PWA

Strekkodeskanner for matvarer med næringsinnhold fra Open Food Facts.

## Filer
- `index.html` — selve appen
- `manifest.json` — gjør den til en PWA
- `sw.js` — service worker (offline-støtte)
- `icon-192.png` og `icon-512.png` — app-ikoner (lag disse selv, eller bruk et nettverktøy)

## Slik publiserer du gratis på Vercel

1. Lag en gratis konto på https://vercel.com
2. Installer Vercel CLI: `npm i -g vercel`
3. Gå til mappen: `cd matskanner`
4. Kjør: `vercel`
5. Følg instruksjonene — du får en gratis URL som f.eks. `matskanner.vercel.app`

## Slik lager du ikoner

Gå til https://favicon.io eller https://realfavicongenerator.net
Last opp et bilde (f.eks. en QR-kode eller matbilde)
Last ned og legg `icon-192.png` og `icon-512.png` i samme mappe

## Slik installerer brukere appen

**iPhone/iPad:**
Åpne lenken i Safari → trykk Del-knappen → "Legg til på hjemskjerm"

**Android:**
Åpne lenken i Chrome → trykk meny → "Installer app"

## Test-strekkoder
- 7038010013077 — Kvikk Lunsj
- 7020097008693 — Grandiosa Original
- 5000159407236 — Kit Kat
