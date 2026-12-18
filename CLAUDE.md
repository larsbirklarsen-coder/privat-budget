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

## Ny opbygning (besluttet 2026-12-18)
Lars tænker som i sine Excel-ark, og appen ombygges trinvis til tre dele:
- **Overblik:** kun beregninger og resultater, ingen indtastningsfelter.
- **Stamdata:** al indtastning (budgettal, lån, løn og skat, opsparingsmål, kategorier og regler, import).
- **Simulering:** udvalgte tal som "Nu" (stamdata) og "Simulering" side om side med forskel. Ændrer intet før "Gem som plan".

Trin:
1. ✅ Simulering for lån og bilsalg (fanen `sim`, `vSim()`, data i `settings.sim`). Lån har nu "kendt indfrielse" (`known` + `knownYm`), som bruges i både Lån og bilsalg, Simulering og Gældfri-planen. Lån kan vælges fra i Simulering (`settings.sim.hide`): de er så helt ude af beregningen i både Nu og Simulering, men ikke andre steder.
2. ✅ Topmenuen er Overblik, Stamdata og Simulering (`GROUPS` og `TABGROUP` i `index.html`, sidemenu som "piller" i `.subnav`). Topknappen husker den sidst brugte side i gruppen. Et klik mere går til gruppens første side (første punkt i `GROUPS`).
3. ✅ Overblik er skrivebeskyttet: `roify()` gør felter til tekst og fjerner knapper, der ændrer data (kun handlinger i `RO_OK` bliver), og viser et link til Stamdata. Samme side med felter ligger under Stamdata med id'et `e_<side>` (`EDIT_OF`), og `renderAll` bruger samme view-funktion.
   - Overblik: Pengestrøm (første side, `vPenge()`: Nemkonto ind → Budget/Mad/Diverse/Opsparing → tilovers → afdrag, plus hvad der kan flyttes fra Budgetkontoen = laveste saldo i året; tal fra `planCalc` og `gpCalc`; kort pr. måned på mobil), Budget mod forbrug, Likviditet, Opsparing, Gældfri-plan, Fordeling.
   - Stamdata: Budget, Fordeling, Opsparingsmål, Lån og bilsalg, Gældfri-plan, Løn og skat, Saldo og konti, Transaktioner, Kategorier og regler, Import og konto.
   - Simulering: Simulering.
   - En ny side skal i `GROUPS`. Er den en resultatside med felter, så kommer den i `RO_TABS` og får en `e_`-udgave i Stamdata.

## Regler
- **Ingen budgettal eller personlige data i repoet.** Repoet er offentligt. Data ligger kun i Supabase.
- Appen skal virke på mobilen og kunne lægges på hjemmeskærmen på iPhone. Brug ikke magic link.
- **Forslag før byg:** beskriv kort løsningen, og byg først efter et ja.
- **Udgiv:** commit og push til `main`. GitHub Pages opdaterer selv efter et minuts tid.
- Kan du ikke pushe (fx fordi du kører i en chat uden skriveadgang), så sig det med det samme, og sig hvad der mangler. Byg ikke en anden løsning ved siden af.
