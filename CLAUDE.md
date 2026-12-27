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
   - Overblik: Pengestrøm (første side, `vPenge()`: Nemkonto ind → Budget/Mad/Diverse/Opsparing → tilovers, plus hvad der kan lånes fra Budgetkontoen = laveste saldo i året; kort pr. måned på mobil), Budget mod forbrug, Likviditet, Opsparing, Fordeling.
   - Stamdata: Budget, Fordeling, Opsparingsmål, Løn og skat, Saldo og konti, Transaktioner, Kategorier og regler, Import og konto.
   - Gæld (topknap, erstatter Simulering): Restgæld pr. lån (`vGaeld()`), Gældfri-plan (`e_plan`; `plan` sendes dertil), Lån og bilsalg, Simulering.
   - En ny side skal i `GROUPS`. Er den en resultatside med felter, så kommer den i `RO_TABS` og får en `e_`-udgave i Stamdata.
4. ✅ (2026-12-27) **Gæld er helt ude af budgettet.** `planCalc` bruger ikke længere `gpYear` (GY er altid 0), Likviditet bruger ikke `gpCalc`, Opsparing (`vOps`) regner fremtiden med `osProj()` ud fra saldoen i dag + Fordeling + mål, og status-boksen viser ikke lån. Alt om lån ligger under Gæld.
   - `vGaeld()`: "mangler for at indfri <første lån> efter startmåneden", tabellen "Pengene til ekstra afdrag" (primo + overskud + frigjort + engangsbeløb − til lån = ultimo) og én tabel pr. lån (primo, renter, ydelse, salg, ekstra, ultimo). Tallene kommer fra `gpCalc().rows[].det`.
   - "Opsparing i dag" i Gældfri-planen (`gpCash()`): Lars' eget tal, ellers saldoen på opsparingskontiene fra seneste import.
   - Årstal vælges kun i toppen (`#gYear`). Siderne har ingen årsknapper.
5. ✅ (2026-12-27) **Klik på et tal og se udregningen.** `xb(nøgle, tekst)` gør et tal klikbart. `xpCalc(nøgle)` giver linjerne, og `xpOpen` viser dem i boksen `#xp` (bund-ark på mobil). Linjer med `›` kan bores ned i (med Tilbage). "Ret" fører til den rigtige side, og på Stamdata → Budget lyser posten op med fokus i beløbsfeltet (`xpRet`).
   - Nøgler i Pengestrøm: `inc`, `bud`, `budc`, `mad`, `div`, `save`, `lon`, `left`, `free` + `|år|måned` (0 = året).
   - Nøgler i Budget mod forbrug: `ovb|kat` (budget), `ova|kat` (bankposter), `ovr|kat` (rest), `ovgb|gruppe`.
   - Lars' regel: et tal uden vej til udregningen opfattes som en fejl. Nye resultattal skal have en `xb`-nøgle.
6. ✅ (2026-12-27) **Indtægterne fordelt.** Pengestrøm har én linje pr. indtægtspost (løn Lars, løn Maria, fritvalg, børnepenge …) og "= Ind på Nemkontoen i alt". Nøglen `incc~<kategori>|år|måned` viser lønsedlen (`slipLines`), fritvalg og ekstra udbetalinger (`netParts`) eller budgetposten og advarer, hvis budgettet afviger fra udregningen. Løn og skat viser lønsedlen linje for linje.
7. ✅ (2026-12-27) **Pengene tælles kun én gang.** Opsparing og Gæld bruger samme pulje: `osProj` lægger Gæld-planens penge ind (bilsalg, frigjort ydelse) og trækker ekstra afdrag fra (`osGaeld`, linjerne "Bilsalg, frigjort ydelse m.m." og "Til lån", nøgle `osg|ym`). Gæld-planens månedlige beløb er nu `gpBase(ym)` = det, Fordeling netto sætter på opsparingen (`planCalc(y).osIn − osOut`), ikke hele budgettets overskud (`budgetSurplus`), fordi bufferen på Budgetkontoen ikke kan bruges to steder.
8. ✅ (2026-12-27) **Lønsedlen som DataLøn.** `taxCalc` følger Lars' DataLøn-lønseddel (januar 2027 passede på kronen): fri bil (værdi/12) indgår i pensionsgrundlag ((løn + fri bil) × (1 + ferie % + fritvalg %)), AM-grundlag og A-indkomst og trækkes fra igen nederst ("Fri bil, udligning"). A-skattens grundlag rundes ned til hele 10 kr. "Andet træk efter skat" er kun faste træk (fx personaleforening 50 kr.). Lån med "Trukket i lønnen" (`viaLon`) trækkes automatisk (`lonLoanDed`) til og med den måned, Gæld-planen har betalt dem (`lonLoanEnd`); derefter stiger lønnen i budgettet (taxApply måned for måned). Gæld regner derfor ikke ydelsen som frigjort, og Gennemfør under Lån ændrer ikke lønnen for de lån. Løn og skat viser lønsedlen for "Fra måned" og advarer, hvis lånets ydelse også står i "Andet træk".
9. ✅ (2026-12-27) **Én beregning for lån (trin 1 af Simulering).** `gpCalc(pris, til, sc)` er den eneste motor; `sc = {po, loans, monthly}` giver et scenarie. `payoffCalc()` er nu en tynd indpakning om `gpCalc` (status: full = billånet indfries af salget, done = væk før salget, plan = betales af Gæld-planen, nodata), så Lån og bilsalg, Simulering og Gæld viser samme datoer. "I dag" er stadig `simL` (kun faste ydelser, intet salg). Billånet betaler månedens ydelse før indfrielsen. Feltet "Ekstra afdrag pr. md efter salget" (`l.extra`) er fjernet; i Simulering er det erstattet af "Til lån hver måned" (`sim.monthly` → `gplan.monthly` ved Gem). Gennemfør i budgettet stopper kun billånet, bilposterne og lægger fri bil ind (`po.applied.v2`); ældre gennemførsler får en besked om at fortryde og gennemføre igen.
   - ✅ **Trin 2 (2026-12-27): handlinger.** `gplan.acts` (gemt) og `sim.acts` (kun i Simulering): `{kind:'bud'|'akt'|'pay', amt, ym, loan, rep, repYm}` (`ACT_KIND`). `gpCalc` lægger bud/akt i puljen (`r.actBud`, `r.actAkt`), trækker tilbagebetaling til Budgetkontoen fra (`r.repay`, via `actOut`) og indfrier hele lånet ved `pay` (`lumpInfo[id].need/after`). `planCalc` trækker det, der skyldes Budgetkontoen, fra saldoen (`badj`), så Likviditet, Pengestrøm ("kan lånes") og forklaringen `free` følger med. Opsparing (`osGaeld`/`osProj`) viser tilbagebetalingen i "Til lån og tilbage til Budgetkontoen" og i forklaringen `osg`. Simulering: sektion 2 "Hvad kan jeg gøre mere?", resultat med Konti (opsparing laveste/tilbage på dagens niveau, Budgetkonto laveste/betalt tilbage, aktiver fra Nordnet), advarsler (opsparing i minus, målene brugt, Budgetkonto i minus) og "Konti måned for måned" (`simKonti`, 24 mdr., 3 års horisont). Gem som plan flytter handlingerne til `gplan.acts`; de vises og slettes under Gældfri-plan ("Handlinger i planen").
   - Lars' regel: intet bygges, uden at det bruges alle steder, hvor det giver mening. Aldrig to beregninger af det samme tal.

10. ✅ (2026-12-27) **Saldi pr. ultimo og dækning pr. dato.** Lars regner som i et regnskab: alle saldi er ultimo, og faste overførsler sker sidste bankdag (`lastBankDay`, danske banklukkedage i `bankHolidays`).
   - `drawInfo(kat)` finder ud fra importen, hvilken dag en post plejer at blive trukket, og om den trækkes ultimo (fx Totalkredit).
   - `planCalc` deler Budgetkontoens poster i `pre` (trækkes før overførslen) og `post` (trækkes ultimo). Den giver `bprim` (primo), `blow` (laveste i måneden = primo − pre) og `bsal` (ultimo).
   - Den automatiske overførsel sørger for, at `blow` og `bsal` aldrig kommer under `plan.bmin` ("Laveste tilladte saldo", fx −30.000 ved overtræk).
   - Startsaldoen er "Saldo ultimo december året før". Lars kan skrive sit eget tal pr. år (`plan.y[år].start`, arves ikke til næste år). Ellers regnes den af `budStartAuto`: saldoen fra importen + manglende overførsel − manglende træk.
   - Forklaringsnøgler: `blow|år|md` og `bstart|år`.
   - Samme beregning bruges i "Kan lånes", i Likviditet (kolonnen "Budgetkonto, laveste i md.") og i Simulering (`simKonti`).
   - Mad og Diverse viser "Laveste i måneden".
   - Det valgte år huskes (`setYear`, localStorage `pb.year`).
11. ✅ (2026-12-27) **Skat af fri bil trækkes i lønnen.** `taxApply` lægger nettolønnen inkl. fri bil ind fra salgsmåneden (`fbActive`), som på lønsedlen. Der er ingen post "Skat af fri bil" på Budgetkontoen længere: Gennemfør laver den ikke, og `dropFribilCat` fjerner en gammel post én gang ved indlæsning og lægger lønnen ind igen. Gæld-planen trækker ikke skatten fra en gang til (`carEff = stopSum`).
12. ✅ (2026-12-27) **Ingen opsparing til mål, før gælden er væk.** Gæld-planen sætter først penge til side til målene (`earm`), når lånet i `gplan.goalsAfter` er betalt (standard: første lån i planen, ikke billånet; `''` = spar op hele tiden). Indtil da går alt til lånene. Ferie m.m. i perioden betales stadig af puljen. Opsparing (`osProj`) bruger Gæld-planens `earm`. Feltet "Spar op til mål" ligger under Gældfri-plan.
13. ✅ (2026-12-27) **Overførslen dækker årets udgifter.** Den automatiske overførsel til Budgetkontoen er mindst årets faste udgifter ÷ 12 (Lars' regel), så saldoen ved årets udgang er mindst som ved årets start, og næste år ikke skal betale tilbage. Fritvalgets udbetalingsmåneder (`fvMonthsFor`) arves fra det seneste år med egne måneder; `tax.fvInh` kører "Brug i budgettet" én gang.

## Regler
- **Ingen budgettal eller personlige data i repoet.** Repoet er offentligt. Data ligger kun i Supabase.
- Appen skal virke på mobilen og kunne lægges på hjemmeskærmen på iPhone. Brug ikke magic link.
- **Forslag før byg:** beskriv kort løsningen, og byg først efter et ja.
- **Udgiv:** commit og push til `main`. GitHub Pages opdaterer selv efter et minuts tid.
- Kan du ikke pushe (fx fordi du kører i en chat uden skriveadgang), så sig det med det samme, og sig hvad der mangler. Byg ikke en anden løsning ved siden af.
