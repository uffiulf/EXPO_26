# Kontekst og mål (Context and Goals - CAG) for BA26

Dette dokumentet oppsummerer konteksten, problemstillingene, det tekniske landskapet og anbefalingene fra bachelorrapporten **BA26-IKT11** for Europris.

---

## 1. Metadata for Bacheloroppgaven
* **Tittel:** *Vil det være strategisk hensiktsmessig for Europris å migrere Infor M3 fra on-premise til cloud? En scoping review av ERP-migrering for Europris*
* **Forfattere:** Line Henriksen, Olav M. S. Liljeberg & Ludvig V. A. Uteng
* **Institusjon:** Høgskolen i Østfold, Avdeling for Informasjonsteknologi
* **Dato:** Januar – Mai 2026
* **Kildedokument:** [BA26-IKT11.md](file:///Users/luffi/Library/CloudStorage/OneDrive-%C3%98stfoldUniversityCollege/2026/BA-presentasjoner/02-kilde/BA26-IKT11.md)

---

## 2. Problemstilling og Forskningsspørsmål
* **Problemstilling:**  
  *Vil det være hensiktsmessig for Europris å migrere Infor M3 fra On-premise til Cloud?*
* **Forskningsspørsmål:**
  1. **FS1 (Teknisk/Risiko):** Med dagens eksisterende løsning, hva er trusselfaktorer og potensielle gevinster med å migrere On-Premise til Cloud?
  2. **FS2 (Strategisk):** I hvilken grad støtter en Cloud-migrering Europris’ IT- og forretningsstrategi?
  3. **FS3 (Økonomisk):** Hvilke kostnadsfaktorer påvirkes ved en migrering fra on-premise til Cloud?

---

## 3. Dagens Teknologiske Landskap (AS IS)
* **ERP-system:** Infor M3 (versjon 13.4), implementert lokalt i 2023 etter en migrering fra Movex.
* **Integrasjonsplattform:** MEC (on-premise), som håndterer et komplekst landskap av integrasjoner.
* **Kritiske avhengigheter:**
  * **BestillingsWeb:** Håndterer varebestillinger for ca. 4000 brukere, preget av hardkodede koblinger og utgjør den største gjenværende tekniske gjelden i systemlandskapet.
  * **Relex:** Genererer innkjøpsprognoser basert på salgsdata.
* **Datahåndtering:** Databricks (Data Lake) brukes for uavhengig lagring og analyse av rådata for å redusere leverandøravhengighet (lock-in).
* **Nøkkeltall for Europris:** 
  * ~60 millioner årlige kundetransaksjoner.
  * 381 butikker i Norden (291 Europris i Norge + 92 ÖoB i Sverige under full overtakelse i 2024).

---

## 4. Ønsket Fremtidig Tilstand (TO BE - Cloud)
* **Driftsmodell:** Cloud-basert SaaS/tjenestemodell (skifte fra CAPEX til OPEX).
* **Integrasjoner:** Overgang fra MEC til Infor ION (moderniserte API-er og standarder).
* **Kjerne-arkitektur:** **Clean Core**-prinsippet (ingen tilpasninger direkte i programvarekjernen, flytte utvidelser til leverandørens PaaS-plattform).
* **Oppdateringer:** Evergreen (kontinuerlige, automatiske oppdateringer via CI/CD, gjennomsnittlig 4,7 oppdateringer årlig).

---

## 5. Resultater fra Benchmarking (Bradford Weighted Score)
Samtlige tre benchmark-undersøkelser konkluderer med at en sky-migrering er fordelaktig:

| Evaluert område | On-premise (AS IS) | Cloud (TO BE) | Hoveddriver for Cloud-score |
| :--- | :---: | :---: | :--- |
| **Teknisk & Risiko (FS1)** | 97 | **125** | Høyere driftskontinuitet (SLA 99,9 %), redusert lokal infrastrukturrisiko, men migrasjonskompleksitet forblir en trussel. |
| **Strategisk Støtte (FS2)** | 69 | **96** | Støtter nordisk ekspansjon og ÖoB-integrering gjennom en felles nordisk, skalerbar plattform. |
| **Kostnadsprofil (FS3)** | 71 | **131** | Eliminerer forhåndsinvesteringer (CAPEX) og gir driftsavlastning. Løpende TCO krever dog streng forbrukskontroll. |

---

## 6. Strategiske Anbefalinger for Europris
1. **Håndter teknisk gjeld før migrering:** Moderniser MEC-integrasjonene og BestillingsWeb mens bedriften fortsatt kjører on-premise, slik at overgangsrisikoen isoleres.
2. **Planlegg for kompetanseskift og endringsledelse:** Omskoler internt driftspersonell fra tradisjonell serverforvaltning til sky- og DevOps-kompetanse tidlig i prosessen.
3. **Etabler kostnads- og kapasitetsstyring:** Etabler rutiner for dynamisk nedskalering av ressurser i lavsesong. Hvis on-premise-vaner med konstant dimensjonering for toppbelastning videreføres, vil skyens økonomiske gevinster reduseres vesentlig.
