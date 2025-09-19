
# Cem’s DealRadar (Next.js + Tailwind)

Dein persönliches Dashboard, um frisch eingestellte Gebrauchtwagen mit **konservativer VK‑Schätzung**, **Aufbereitungspuffer** und **Marge** zu bewerten. Optimiert für Nürnberg +150 km, ≤ 8.000 €, Benzin/Diesel – anpassbar.

## Features
- Live‑Modus (jedes Min. Pull von `/api/listings` – jetzt Demo, später echter Feed)
- Deal‑Score (Grün/Gelb/Rot) basierend auf Netto‑Marge
- CSV‑Export
- Verhandlungs‑Nachricht & Deal‑Dossier (Copy‑Buttons)
- JSON‑Import für eigene Listings (Schema unten)

## Entwickeln
```bash
pnpm i   # oder npm i / yarn
pnpm dev # http://localhost:3000
```

## Deploy mit Vercel
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone)

> Klicke den Button, wähle dieses Repo aus (nachdem du es in deinen GitHub geladen hast), und Vercel setzt alles automatisch auf.

## API‑Stub
`/api/listings` liefert Demo‑Listings. Hänge später deinen Feed/Scraper dort an (Serverless‑Funktion).

**Listing‑Schema:**
```json
{
  "listings": [
    {
      "id": "string",
      "platform": "mobile | kleinanzeigen | other",
      "title": "string",
      "url": "https://...",
      "city": "string",
      "price": 6500,
      "year": 2012,
      "km": 160000,
      "fuel": "Benzin | Diesel | Hybrid | Elektro | Unbekannt",
      "transmission": "Schalter | Automatik | Unbekannt",
      "huUntil": "MM/YYYY",
      "keys": 2,
      "serviceHistory": true,
      "notes": "string",
      "createdAt": "ISO Date"
    }
  ]
}
```

## Hinweis
Die Kalkulation ist heuristisch & konservativ. Für echte Live‑Daten benötigst du einen eigenen (rechtlich sauberen) Proxy/Feed.
