# Del 6: Nøkkelfunn og benchmark (Slide 38–42)

Dette dokumentet inneholder lysbildetekst, talemanuskript og veiledningstips for presentasjonens sjette del, der dere presenterer de viktigste resultatene og benchmarking-scorene for de tre forskningsspørsmålene (FS1, FS2, FS3).

---

## Slide 38: Mellomslide
* **Tekst på lysbilde:**
  ```
  Nøkkelfunn
  Prosjektets viktigste nøkkelfunn
  ```
* **Ditt manus (Talenotater):**
  > Nå er vi tilbake til resultatene som utgjør det vi faktisk kan bevise av isfjellet vårt. Vi har samlet de forskjellige analysene (SWOT, TOWS, driftsmodellgapene, BMC og kostnadsfaktoranalysen) og kjørt dem gjennom benchmarking-modellene for hvert forskningsspørsmål.
* **Veilederens tips (Canva / Fremføring):**
  * *Canva:* Enkel overgangsslide.
  * *Fremføring:* Gjør sensorene oppmerksomme på at de tre neste slidene gir de konkrete svarene på de tre forskningsspørsmålene dere stilte innledningsvis.

---

## Slide 39: FS1 – Teknisk & Risiko
* **Tekst på lysbilde:**
  ```
  FS1 (Teknisk & Risiko)
  * Trusselfaktorer (Kort sikt):
    - Høy migrasjonskompleksitet (ombygging av MEC til ION, 8 systemtilpasninger i kjernen).
    - Risiko for driftsavbrudd i vareflyten (kritisk konsekvens).
    - Kompetanseskift og endringsmotstand.
    - Økt leverandøravhengighet (vendor lock-in) på SaaS-nivå.
  * Gevinster (Lang sikt):
    - Evergreen-paradigme (kontinuerlige oppdateringer via CI/CD, sanering av teknisk gjeld).
    - Høy tilgjengelighet og redundans via delte ansvarsmodeller.
    - Dynamisk og umiddelbar skalerbarhet.
  ```
* **Ditt manus (Talenotater):**
  > For forskningsspørsmål 1 ser vi at en cloud-migrering hovedsakelig truer den daglige driften på kort sikt (overgangsfasen), mens gevinstene er strukturelle og realiseres over tid. Dagens MEC-infrastruktur og BestillingsWeb utgjør en stor teknisk gjeld som krever omskriving til ION og etablering av en Clean Core. Samtidig vil skyen beskytte Europris mot lokale maskinvarefeil og strømbrudd, og gi en sikret oppetid på 99,9 % understøttet av leverandøren.
* **Veilederens tips (Canva / Fremføring):**
  * *Canva:* Bruk en to-delt layout: "Trusler (Kort sikt)" til venstre og "Gevinster (Lang sikt)" til høyre. Bruk gjerne piler eller ikoner for å vise tidsaksen.

---

## Slide 40: FS2 – Strategi
* **Tekst på lysbilde:**
  ```
  FS2 (Strategisk tilpasning)
  * Driftsmodellen må støtte Europris' strategiske ambisjoner:
    - Nordisk ekspansjon og ÖoB-integrasjon (383 butikker).
    - Kontrollert og disiplinert vekst ("Discipline beats pace").
    - Felles innkjøp med partner Tokmanni (Asia-kontor).
  * Dataeierskap (Databricks) fungerer som en proaktiv buffer mot leverandøravhengighet.
  ```
* **Ditt manus (Talenotater):**
  > For forskningsspørsmål 2 viser strategianalysen at cloud-migreringen i stor grad vil forsterke og støtte Europris' forretningsstrategi. Dagens lokale modell fungerer godt i det norske lavprismarkedet i dag, men for å lykkes med den planlagte turnarounden av ÖoB i Sverige, med ombygging av 35–45 butikker årlig, trenger konsernet en felles, grensekryssende og elastisk plattform. En viktig strategisk avveining er at Europris beholder dataeierskapet i Databricks, noe som gjør dem mindre sårbare for vendor lock-in hos Infor. (Merk: Siden Europris ikke har en formell, offentlig IT-strategi, har vi utledet IT-intensjonene fra deres vedtatte forretningsstrategi).
* **Veilederens tips (Canva / Fremføring):**
  * *Canva:* Vis en kobling mellom de tre strategiske målene til Europris og hvordan skykapabiliteter (som skalerbarhet og sanntids-API-er) muliggjør disse.

---

## Slide 41: FS3 – Kostnader
* **Tekst på lysbilde:**
  ```
  FS3 (Kostnadsfaktorer)
  * Endring i kostnadsstruktur: Fra eierskap (CAPEX) til leierskap/forbruk (OPEX).
  * Store besparelser: Eliminering av fysiske maskinvareinvesteringer og lokalt vedlikehold.
  * Økte kostnader på kort sikt: Byttekostnad i implementeringen (MEC til ION).
  * Skjulte kostnader: Integrasjonskompleksitet og overdimensjonering av skyressurser.
  ```
* **Ditt manus (Talenotater):**
  > For forskningsspørsmål 3 ser vi at kostnadsbildet endres fundamentalt fra eierskap til forbruk. De største endringene ligger i at forhåndsinvesteringer i maskinvare (CAPEX) faller bort, og løpende drift og vedlikehold avlastes. Kostnadene for lisenser og implementering endres moderat. For en stor aktør som Europris vil imidlertid den langsiktige økonomiske gevinsten avhenge av en streng forbruksstyring; hvis de fortsetter å overdimensjonere ressursene slik man gjør on-premise, kan sky-kostnadene fort overstige dagens nivå. (Merk: Siden vi manglet sensitive regnskapstall, fungerer disse funnene som retningsangivelser basert på litteraturstudiet, ikke absolutte kronebeløp).
* **Veilederens tips (Canva / Fremføring):**
  * *Canva:* Lag en tabell eller en visualisering av "Kostnadsgapet" som viser poster som forsvinner (on-site hardware, strøm, patching) og poster som oppstår (SaaS-lisenser, ION-byttekostnad, forbruksstyring).

---

## Slide 42: Benchmarking – De peker i samme retning
* **Tekst på lysbilde:**
  ```
  DE PEKER I SAMME RETNING

  [FS1: Teknisk & Risiko]  On-Premise: 97   |  Cloud: 125
  [FS2: Strategisk]        On-Premise: 69   |  Cloud: 96
  [FS3: Økonomisk]         On-Premise: 71   |  Cloud: 131
  ```
* **Ditt manus (Talenotater):**
  > Når vi sammenstiller resultatene fra de tre forskningsspørsmålene inn i de vektede benchmarkene, ser vi at samtlige tre målinger peker i samme retning: En cloud-migrering er det mest hensiktsmessige valget. Teknisk vinner skyen på grunn av overlegen driftskontinuitet (125 mot 97). Strategisk støtter skyen ekspansjonen og disiplinert vekst langt bedre (96 mot 69). Økonomisk gir skyen den mest fleksible og moderne kostnadsstrukturen (131 mot 71).
* **Veilederens tips (Canva / Fremføring):**
  * *Canva:* Lag et ryddig, fargerikt søylediagram eller en tabell i Canva som sammenligner de tre totalscorene side om side. La "Cloud"-søylene ha en markant og positiv farge (f.eks. grønn eller kongeblå) mot en mer nøytral farge for on-premise.
