# Evalueringsrammeverk for ERP-migrering
**Basert på bacheloroppgaven B26-ITK11 (Høgskolen i Østfold, 2026)**

Dette dokumentet presenterer et gjenbrukbart evalueringsrammeverk utviklet for å hjelpe bedrifter med å vurdere om det er hensiktsmessig å migrere sitt Enterprise Resource Planning (ERP)-system fra lokalt datasenter (on-premise) til en skybasert tjenestemodell (Cloud/SaaS).

Metodikken bygger på en triangulering av systematiske litteraturstudier (scoping review), gap-analyser og en vektet benchmarking-modell (Bradford score).

---

## Evalueringsmodellens fire faser

```mermaid
graph TD
    Fase1[Fase 1: AS-IS Status] --> Fase2[Fase 2: TO-BE Målbilde]
    Fase2 --> Fase3[Fase 3: Risikokartlegging]
    Fase3 --> Fase4[Fase 4: Benchmarking & Kalkulering]
    Fase4 --> Beslutning[Strategisk Beslutning]
```

---

## 1. Fase 1: AS-IS Status (Dagens tilstand)

Første steg er å kartlegge det nåværende systemlandskapet og avdekke sårbarheter i dagens drift. Fyll ut sjekklisten under:

| Kriterium | Spørsmål for kartlegging | Bedriftens status / Svar |
| :--- | :--- | :--- |
| **Systemalder & Support** | Kjører nåværende ERP på en versjon med varslet End-of-Life (EOL)? Hvor lenge har vi teknisk support? | |
| **Teknisk Gjeld** | Hvor mange dype spesialtilpasninger (skreddersøm) er gjort direkte i programvarekjernen? | |
| **Integrasjonsplattform** | Bruker vi eldre punkt-til-punkt-integrasjoner (f.eks. MEC) eller moderne API-er? | |
| **Økonomisk risiko** | Hva koster én time eller én dag med driftsavbrudd i ERP-systemet for vår vareflyt/kjernevirksomhet? | |
| **Eierskapskostnader** | Hva er de løpende kostnadene knyttet til strøm, kjøling, fysisk sikring og servervedlikehold (CAPEX)? | |

---

## 2. Fase 2: TO-BE Målbilde (Fremtidige forretningsbehov)

Bedriften må vurdere i hvilken grad sky-native egenskaper understøtter den overordnede strategien de neste 3–5 årene.

| Strategisk driver | Relevans for bedriften (Lav / Middels / Høy) | Begrunnelse og målsetting |
| :--- | :---: | :--- |
| **Skalerbarhet & Ekspansjon** | | Planlegges det oppkjøp (M&A), etablering på nye lokasjoner eller vekst på tvers av landegrenser? |
| **Innovasjon & AI-beredskap** | | Har vi behov for sky-native AI, maskinlæring eller sanntidsanalyse for å være konkurransedyktige? |
| **Prosess-standardisering** | | Er organisasjonen klar for å tilpasse sine rutiner til systemets standardfunksjonalitet (*Clean Core*)? |
| **Kompetanseskift** | | Har vi (eller kan vi rekruttere) ressurser innen skyforvaltning, API-styring og DevOps-kultur? |
| **Finansiell modell** | | Ønsker økonomiavdelingen å flytte IT-kostnader fra store uforutsigbare investeringer (CAPEX) til faste driftsutgifter (OPEX)? |

---

## 3. Fase 3: Risikokartlegging (7R-tilnærmingen)

Basert på Fase 1 og 2, må bedriften velge den mest hensiktsmessige migreringsveien for sine applikasjoner. Bruk 7R-modellen som retningslinje:

1.  **Retain (Beholde):** Beholdes lokalt dersom integrasjonsrisikoen er for høy og systemet er stabilt.
2.  **Rehost (Lift & Shift):** Flytte til skyinfrastruktur (IaaS) uten endringer. *Advarsel: Løser ikke underliggende teknisk gjeld.*
3.  **Replatform (Lift & Shape):** Flytte til skyen med mindre optimaliseringer (f.eks. databaseoppgradering).
4.  **Refactor / Rearchitect (Refaktorere):** Skrive om applikasjonen for å utnytte PaaS/SaaS fullt ut (f.eks. MEC ➔ ION). *Nødvendig for dype integrasjoner.*
5.  **Rebuy (Kjøpe nytt):** Gå over til en helt ny SaaS-løsning (Evergreen-paradigme).
6.  **Retire (Avvikle):** Sanere unødvendige applikasjoner eller dubletter i systemlandskapet.
7.  **Relocate (Relokalisere):** Flytte maskinvare/data til en annen fysisk lokasjon.

---

## 4. Fase 4: Benchmarking (Vektet Bradford-kalkulator)

For å fatte den endelige beslutningen, kjøres en komparativ benchmarking der **On-Premise** og **Cloud** måles mot hverandre på tre dimensjoner: **Teknisk**, **Strategisk** og **Økonomisk**.

### Slik kalkulerer du:
1.  **Vekt (W):** Tildel en vektingsverdi for hver indikator basert på bedriftens prioriteringer:
    *   `3` = Kritisk (helt avgjørende for drift/strategi)
    *   `2` = Viktig
    *   `1` = Mindre viktig / sekundært
2.  **Score (S):** Gi en score fra `1` (svært dårlig) til `10` (svært bra) for både lokalt og sky-alternativet.
3.  **Vektet score:** Regnes ut ved å gange Vekt med Score ($W \times S$).

### Evalueringsmatrise:

| Dimensjon | Indikator (Eksempel) | Vekt (W)<br>*(1–3)* | Score On-Prem (S)<br>*(1–10)* | Vektet On-Prem<br>*(W x S)* | Score Cloud (S)<br>*(1–10)* | Vektet Cloud<br>*(W x S)* |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **TEKNISK (FS1)** | Driftskontinuitet & redundans | | | | | |
| | Integrasjonskompleksitet | | | | | |
| | EOL- og sikkerhetsrisiko | | | | | |
| **STRATEGISK (FS2)** | Skalerbarhet (rask ekspansjon) | | | | | |
| | Tilgang på ny teknologi (AI/ML) | | | | | |
| | Prosess-standardisering | | | | | |
| **ØKONOMISK (FS3)** | Forutsigbare løpende kostnader | | | | | |
| | Investeringsbehov (CAPEX) | | | | | |
| | Driftsavlastning (IT-ressurser) | | | | | |
| **TOTALT** | **Summert vektet score** | - | - | **[Fyll inn]** | - | **[Fyll inn]** |

---

## 5. Strategisk beslutningsmatrise

Sammenlign de to vektede totalsummene for å finne konklusjonen:

*   **Cloud-score er vesentlig høyere:**  
    *   *Anbefaling:* **Gjennomfør sky-migrering.** Etabler et forprosjekt for en SaaS-løsning. 
    *   *Forutsetning:* Sikre at det settes av ressurser til intern endringsledelse og etablering av sky- og DevOps-kompetanse tidlig.
*   **On-Prem-score er høyere eller lik Cloud-score:**  
    *   *Anbefaling:* **Behold lokal installasjon (Retain uendret).** Kostnadene og kompleksiteten ved en migrering vil overstige gevinstene akkurat nå.
    *   *Alternativ:* Vurder en ren maskinvareoppgradering (f.eks. oppgradere til en modernisert lokal stack/Tech 2.0) for å overleve EOL-trusselen uten å ta den fulle sky-risikoen.
*   **Skyen har høyest score, men teknisk gjeld er kritisk (Fase 1):**  
    *   *Anbefaling:* **Rydd opp først (Clean Core-strategi).** Ikke forsøk en direkte migrering uendret. Rydd i integrasjonslaget (saner punkt-til-punkt-koblinger og fjern tilpasninger i kjernen) mens dere kjører lokalt, slik at overgangsrisikoen isoleres før dere migrerer.
