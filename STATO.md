# Emergenza Sicilia — STATO DEL PROGETTO
*Archiviato il 01/12/2026 · Ultimo lavoro: 27/03/2026 · Iniziato: 23/03/2026*

## Cos'è
Portale di informazione in tempo reale sulle emergenze in Sicilia: terremoti, maltempo, incendi, eruzioni e allerte di Protezione Civile da fonti ufficiali (INGV, Protezione Civile, ANAS).

## Cosa è stato fatto
- Feed eventi in tempo reale dalle pipeline INGV, Protezione Civile, ANAS
- Mappa interattiva (Leaflet) degli eventi attivi
- Notifiche push per provincia e categoria (Web Push / VAPID)
- Segnalazioni dei cittadini con rate limiting e coda di moderazione
- Sezione editoriale con sync da WordPress.com e paywall premium
- Dashboard admin (eventi, segnalazioni, regole di allerta)
- Italiano/inglese (next-intl), SEO (sitemap, robots, metadata)
- Ultimi giorni di lavoro dedicati a fonti e hero della home

## Stack
Next.js · Prisma · Tailwind · next-intl · Vitest · Vercel

## Dove sta il codice
GitHub: https://github.com/fmarino-cloud/emergenza-sicilia (sincronizzato)

## Documenti chiave
- `docs/superpowers/specs/2026-03-23-emergenza-sicilia-design.md`
- `docs/superpowers/plans/2026-03-24-emergenza-sicilia-mvp.md`
- `emergenza sicilia brand identity/` — identità visiva

## Come ripartire
1. `npm install`
2. Copia `.env.example` in `.env.local` e compila
3. Prepara il database (vedi README) e `npm run dev`
