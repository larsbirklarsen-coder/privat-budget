# Noter til Claude: privat budget

Svar på dansk.

## Hvad det her er
- Det her repo **er** appen "privat budget": husholdningens budget med Nykredit-import, kategorier, budget mod faktisk, opsparing og likviditet.
- **Byg aldrig en ny app, et nyt Excel-ark eller en ny artifact til budgettet.** Ret i `index.html` her. Er du i tvivl, så spørg.
- Der findes også en "SPG-budget", som er firmaets. Den er **ikke** denne app og ligger ikke her.

## Opbygning
- Hele appen er én fil: `index.html` (HTML, CSS og JS i samme fil). Den udgives på GitHub Pages fra `main`.
- Data ligger i Supabase-projektet `privat-budget`, i tabellen `budget_docs`, med RLS pr. bruger (`db/01_schema.sql`). Login sker med mail og adgangskode.
- `.github/workflows/keepalive.yml` holder Supabase-projektet vågent.

## Regler
- **Ingen budgettal eller personlige data i repoet.** Repoet er offentligt. Data ligger kun i Supabase.
- Appen skal virke på mobilen og kunne lægges på hjemmeskærmen på iPhone. Brug ikke magic link.
- **Forslag før byg:** beskriv kort løsningen, og byg først efter et ja.
- **Udgiv:** commit og push til `main`. GitHub Pages opdaterer selv efter et minuts tid.
- Kan du ikke pushe (fx fordi du kører i en chat uden skriveadgang), så sig det med det samme, og sig hvad der mangler. Byg ikke en anden løsning ved siden af.
