| Vil det   | være | strategisk |        | hensiktsmessig   |     |          | for Europris |
| --------- | ---- | ---------- | ------ | ---------------- | --- | -------- | ------------ |
| å migrere |      | Infor      | M3 fra | on-premise       |     | til      | cloud?       |
|           |      | En scoping | review | av ERP-migrering | for | Europris |              |
Bachelor-rapport
B26-ITK11
|     |     | Line Henriksen, | Olav | M. S. Liljeberg | & Ludvig | V.  | A. Uteng |
| --- | --- | --------------- | ---- | --------------- | -------- | --- | -------- |
Informasjonsteknologi
|     |     |     | Høgskolen | i Østfold |     |     |     |
| --- | --- | --- | --------- | --------- | --- | --- | --- |
Halden
|     |     |     | Januar | – Mai 2026 |     |     |     |
| --- | --- | --- | ------ | ---------- | --- | --- | --- |

Sammendrag
Bakgrunn
Migrering av Enterprise Resource Planning (ERP)-systemer fra lokale servere (on-premise) til cloud-
løsninger representerer en av de mest betydningsfulle strategiske beslutningene en moderne bedrift kan
ta. Beslutningen påvirker bedriftens fremtidige konkurranseevne, økonomiske struktur og operasjonelle
fleksibilitet. Europris står i dag overfor dette valget, da deres nåværende tekniske plattform nærmer seg
slutten av sin levetid.
Målsetting
FormåletmedoppgavenerålevereetkvalitativtbeslutningsgrunnlagtilEuropris’kommendeforprosjekt.
Gjennom en komparativ analyse av driftsmodellene belyses det hvordan et arkitekturskifte vil påvirke
bedriftens strategi, IT-infrastruktur, operasjonelle stabilitet og økonomiske struktur.
Teori
Det faglige fundamentet er todelt: Den tekniske delen redegjør for driftsmodeller, ERP-arkitektur og
underliggende teknologiske prinsipper. Den analytiske delen presenterer verktøyene og modellene som
strukturerer selve analysen.
Metode
Studien anvender en deduktiv, kvalitativ tilnærming. Gjennom et systematisk scoping review basert på
PRISMA-ScR ble det utført strukturerte søk etter akademisk litteratur og grålitteratur i databaser som
Google Scholar, IEEE Xplore og Oria. Kildeutvalget ble vurdert gjennom PCC-rammeverket, validert
med CRAAP-testing og komplementert med semistrukturerte ekspertintervjuer. Dataene ble syntetisert
gjennom gap-analyser og en formell, vektet benchmarking-modell.
1

Resultater
| Analysen avdekker | fire kjernefunn: |     |     |     |     |
| ----------------- | ---------------- | --- | --- | --- | --- |
• On-premise (Tech 1.0) utgjør en økende operasjonell risiko grunnet End-of-life. Cloud
Risiko:
| tvinger | frem standardisering | og  | eliminerer | lokal infrastrukturrisiko. |     |
| ------- | -------------------- | --- | ---------- | -------------------------- | --- |
• Forretningsmodellanalysen og strategipyramiden viser at cloud gir nødvendig elastisitet
Strategi:
og skalerbarhet for å understøtte tverrnasjonal ekspansjon og oppkjøp (som ÖoB).
• Økonomi: Driftskostnadene endres fundamentalt fra CapEx til OpEx. Cloud gir driftsavlastning,
| men krever | aktiv kapasitetsstyring |     | for | å unngå skjulte | kostnader. |
| ---------- | ----------------------- | --- | --- | --------------- | ---------- |
• Benchmarking: Den vektede sammenligningen gir cloud-alternativet en signifikant høyere
| totalscore | på teknologisk | modernisering |     | og langsiktig | vekst. |
| ---------- | -------------- | ------------- | --- | ------------- | ------ |
Konklusjon
Studien konkluderer med at en migrering av Infor M3 til cloud er strategisk hensiktsmessig og nødvendig
for Europris. Etter dagens on-premise-modell når end-of-life, vil den ikke kunne understøtte konsernets
krav til tverrnasjonal skalerbarhet og operasjonell smidighet. Overgangen til cloud-basert arkitektur
introduserer kortsiktig implementeringsrisiko, men sikrer langsiktig konkurranseevne, fjerner teknisk
gjeld og etablerer en standardisert kjerne (Clean Core) tilpasset konsernets nordiske vekstambisjoner.
| Bedriften anbefales | å initiere | et formelt | forprosjekt. |     |     |
| ------------------- | ---------- | ---------- | ------------ | --- | --- |
2

| Takk til |     |     |     |
| -------- | --- | --- | --- |
En stor takk rettes til vår veileder, Stig H. Johansen, for verdifull akademisk veiledning, konstruktive
| tilbakemeldinger | og stødig oppfølging | gjennom hele | prosessen. |
| ---------------- | -------------------- | ------------ | ---------- |
Vi vil også takke vår oppdragsgiver, Sindre Haraldsen, for et utfordrende og givende oppdrag, og for
den utmerkede tilretteleggingen og støtten vi har fått underveis i arbeidet.
| Halden, mai 2026 |     |     |     |
| ---------------- | --- | --- | --- |
3

Leserveiledning
Nåværende oppgave forutsetter at leseren har en grunnleggende forståelse av sentrale konsepter innen
IT-infrastruktur og bedriftssystemer, med særlig vekt på ERP (Enterprise Resource Planning). For å
ivareta faglig presisjon og i tråd med etablert bransjestandard, benyttes engelsk terminologi konsekvent
der dette vurderes som mest hensiktsmessig. Dette innebærer at etablerte faguttrykk som «cloud» og
«on-premise» brukes systematisk fremfor norske oversettelser som «sky» og «lokale løsninger». Denne
tilnærmingen er valgt for å sikre samsvar med den internasjonale faglitteraturen og den praktiske
terminologien som benyttes i næringslivet.
Dersom terminologi eller forkortelser er ukjente, bes leseren om å henvende seg til ordlisten.
4

Innhold
Takk til 3
1 Introduksjon 11
1.1 Innledning . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
1.2 Prosjektgruppen . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
1.3 Oppdragsgiver . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
1.3.1 Europris: Bedriftsbeskrivelse. . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
1.3.2 Historie . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
1.4 Bakgrunn . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
1.5 Formål . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14
1.6 Problemstilling . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14
1.6.1 Forskningsspørsmål . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14
1.7 Leveranser . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15
1.7.1 Driftmodellanalyse: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15
1.7.2 Migrasjonsrisikoanalyse: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15
1.7.3 Strategianalyse: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15
1.7.4 Kostnadsfaktoranalyse: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15
1.7.5 Benchmark: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15
1.8 Avgrensning . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 16
1.9 Disposisjon . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 16
2 Teori og Rammeverk 18
2.1 Introduksjon . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18
2.2 Del 1: Tekniske landskapet . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 19
2.2.1 Forretningssystemer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 19
2.2.2 ERP-systemer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 20
2.2.3 ERP Evolusjon . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 20
2.2.4 ERP-Driftsmodeller . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21
2.2.5 On-premise driftmodell. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21
2.2.6 Cloud-baserte driftsmodeller . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22
2.2.7 Felles for begge driftsmodeller . . . . . . . . . . . . . . . . . . . . . . . . . . . . 26
2.2.8 IT-arkitektur og teknologiske prinsipper . . . . . . . . . . . . . . . . . . . . . . 27
2.2.9 Clean Core . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27
2.3 Del 2: Teoretisk rammeverk for beslutningsgrunnlaget . . . . . . . . . . . . . . . . . . 29
2.3.1 Rammeverk for driftmodellanalysen . . . . . . . . . . . . . . . . . . . . . . . . 29
2.3.2 Rammeverk for migrasjonsrisikoanalysen . . . . . . . . . . . . . . . . . . . . . . 31
2.3.3 Teoretisk rammeverk for strategianalysen . . . . . . . . . . . . . . . . . . . . . 34
2.3.4 Teoretisk grunnlag for kostnadsfaktoranalyse . . . . . . . . . . . . . . . . . . . 37
2.3.5 Rammeverk for beslutningsgrunnlag . . . . . . . . . . . . . . . . . . . . . . . . 40
5

3 Metode 41
3.1 Introduksjon . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 41
3.2 Forskningsmetodikk . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 42
3.2.1 PRISMA-ScR . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 42
3.2.2 Formål: PCC . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 42
3.2.3 Litteratursøk . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46
3.2.4 Kildevurdering: CRAAP . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 50
3.2.5 Intervjumetodikk . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 56
3.3 Leveransemetodikk . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 57
3.3.1 Metode for Gap-analyse . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 58
3.3.2 Metode for driftmodellanalyse . . . . . . . . . . . . . . . . . . . . . . . . . . . . 59
3.3.3 Metode for migrasjonsrisikoanalyse . . . . . . . . . . . . . . . . . . . . . . . . . 60
3.3.4 Metode for strategianalyse . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 61
3.3.5 Metode for kostnadsfaktoranalyse . . . . . . . . . . . . . . . . . . . . . . . . . . 62
3.3.6 Metode for Benchmark . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 63
3.4 Arbeidsmetodikk . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 65
3.4.1 Prosjektstyring . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 65
4 Resultat 69
4.1 Introduksjon . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 69
4.2 Driftmodellanalyse: Resultater og funn . . . . . . . . . . . . . . . . . . . . . . . . . . . 70
4.2.1 SWOT-analyse: On-premise . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 70
4.2.2 SWOT-analyse: Cloud . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 73
4.2.3 TOWS-analyse . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 75
4.2.4 Gap-analyse: Driftsmodellgapet . . . . . . . . . . . . . . . . . . . . . . . . . . . 77
4.3 Migrasjonsrisikoanalyse: resultat og funn . . . . . . . . . . . . . . . . . . . . . . . . . . 80
4.3.1 Generelle migrasjonsrisikoer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 80
4.3.2 Case: Migrasjonsrisikoanalyse 7Rs . . . . . . . . . . . . . . . . . . . . . . . . . 82
4.3.3 Kvalitativ risikomatrise for migrasjonsalternativer . . . . . . . . . . . . . . . . . 85
4.4 Strategianalyse: Resultater og funn . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 85
4.4.1 Forretningsmodellsanalyse . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 85
4.4.2 Funn om Europris’ strategi . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 91
4.5 Kostnadsfaktoranalyse: resultater og funn . . . . . . . . . . . . . . . . . . . . . . . . . 94
4.5.1 Kostnadsfaktoranalyse: Ytterligere funn . . . . . . . . . . . . . . . . . . . . . . 98
5 Diskusjon 101
5.1 FS1: Trusselfaktorer og potensielle gevinster . . . . . . . . . . . . . . . . . . . . . . . . 102
5.1.1 Trusselfaktorer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 102
5.1.2 Potensielle gevinster . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 103
5.1.3 Benchmark: Trusselfaktor og potensielle gevinster . . . . . . . . . . . . . . . . . 105
5.2 FS2: Grad av strategisk støtte . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 108
5.2.1 Porters prinsipper . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 108
5.2.2 Strategisk ambisjon. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 112
6

5.2.3 Benchmark: grad av strategisk støtte . . . . . . . . . . . . . . . . . . . . . . . . 114
5.3 FS3: Kostnadsendringer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 116
5.3.1 Endring fra eierskap til forbruk . . . . . . . . . . . . . . . . . . . . . . . . . . . 116
5.3.2 Overgangsfasen: implementering . . . . . . . . . . . . . . . . . . . . . . . . . . 117
5.3.3 Løpende operasjonelle kostnadsforskjeller . . . . . . . . . . . . . . . . . . . . . 118
5.3.4 Tre økonomiske scenarier for Europris . . . . . . . . . . . . . . . . . . . . . . . 119
5.3.5 Ytterligere kostnadsfunn utenfor de ni kategoriene . . . . . . . . . . . . . . . . 120
5.3.6 Benchmark: Kostnadsendringer . . . . . . . . . . . . . . . . . . . . . . . . . . . 122
5.4 Videre diskusjon og anbefalinger . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 124
5.4.1 Alternative tolkninger . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 124
5.4.2 Oppgavens styrker og svakheter . . . . . . . . . . . . . . . . . . . . . . . . . . . 124
5.4.3 Oppgavens relevans . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 124
5.4.4 Anbefalinger . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 125
5.5 Refleksjoner av prosjektet . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 125
5.5.1 Arbeidsmetodikk og prosjektstyring. . . . . . . . . . . . . . . . . . . . . . . . . 125
5.5.2 Samarbeid og kommunikasjon . . . . . . . . . . . . . . . . . . . . . . . . . . . . 126
5.5.3 Læring . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 128
5.5.4 Metodikkrefleksjon . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 128
6 Konklusjon 129
Ordliste 131
A Vedlegg 137
A.1 Intern risikovurdering . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 139
A.2 Forretningsmodellanalyse . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 140
A.3 Strategisk kartlegging . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 141
A.4 Resultat av CRAAP-evaluering . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 145
A.5 PRISMA Datakartlegging . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 146
Referanseliste 167
7

Figurer
1.1 Europris logo med slagordet Mer til overs . . . . . . . . . . . . . . . . . . . . . . . . . 12
1.2 Europris’ milepæler innen oppkjøp 2021-2024 (Europris, 2024a) . . . . . . . . . . . . . 13
2.1 Illustrasjon av et ERP-system integrert mot forretningsprosesser, (Bradford, 2025, s.3) 19
2.2 Evolusjon av forretningssystemer, (Bradford, 2025, s.12) . . . . . . . . . . . . . . . . . 20
2.3 Figur gjenspeiler behov og krav for leveransemodellene SaaS, PaaS og Iaas, (Nishimura,
2022, s.29) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23
2.4 Division of responsibility (Microsoft, 2026) . . . . . . . . . . . . . . . . . . . . . . . . . 25
2.5 SWOT-matrisen, (Center for Community Health and Development, 2024) . . . . . . . 30
2.6 TOWS-matrisen, (Digital Leadershop, 2024) . . . . . . . . . . . . . . . . . . . . . . . . 31
2.7 De 7 R-ene: AWS Migreringsstrategier . . . . . . . . . . . . . . . . . . . . . . . . . . . 32
2.8 Et eksempel på klassisk risikomatrise, der risikoelementer vurderes langs to akser: sann-
synlighet og konsekvens (Universitetet i Oslo, 2017) . . . . . . . . . . . . . . . . . . . 33
2.9 Business Model Canvas med de ni byggeklossene, (Osterwalder mfl., 2015, s.44) . . . . 35
2.10 Strategy pyramid, (McGuinness, 2025) . . . . . . . . . . . . . . . . . . . . . . . . . . . 36
3.1 PRISMA-ScR sources . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 55
3.2 Prosjektets risikovurdering . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 68
A.1 Prosjektets fremdriftsplan . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 138
A.2 Prosjektets risikovurdering: Matrise . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 139
A.3 Forretningsmodellanalyse: Europris . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 140
A.4 Strategisk kartlegging: Europris . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 141
A.5 Resultat 7Rs, migrasjonsveier . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 142
A.6 Prisma-Scr checklist . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 143
8

Tabeller
3.1 Population–Concept–Context (PCC) rammeverk for problemstillingen . . . . . . . . . 43
3.2 Inklusjonskriterier . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 44
3.3 Eksklusjonskriterier . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 45
3.4 Oversikt over systematiske søk i databaser. . . . . . . . . . . . . . . . . . . . . . . . . 47
3.5 Kildeutvelgelse . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 47
3.6 Metodiske prinsipper for screeningprosessen (PRISMA-ScR Element 9) . . . . . . . . . 48
3.7 Mal for datakartlegging og ekstraksjon (Item 11) . . . . . . . . . . . . . . . . . . . . . 49
3.8 Anvendelse av kildevalideringsrammeverket (CRAAP) . . . . . . . . . . . . . . . . . . 51
3.9 Karakteristikker og kartlagte variabler fra de inkluderte kildene (PRISMA-ScR Element
15) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 54
4.1 SWOT-oversikt for On-premise som driftsmodell (Litteraturfunn) . . . . . . . . . . . . 70
4.2 SWOT-oversikt for Cloud som driftsmodell (Litteraturfunn) . . . . . . . . . . . . . . . 73
4.3 TOWS-matrise: Kobling mellom teknologi (SWOT) og bedriftskontekst (Europris) . . 76
4.4 Eierskapsgapet: CAPEX til OPEX . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 78
4.5 Endringsparadigmet: Periodisk til kontinuerlig . . . . . . . . . . . . . . . . . . . . . . . 78
4.6 Ansvarsgapet: Intern kontroll til delt ansvar . . . . . . . . . . . . . . . . . . . . . . . . 79
4.7 Integrasjons- og tilpasningsgapet: Clean Core . . . . . . . . . . . . . . . . . . . . . . . 79
4.8 Funn: Generelle migrasjonsrisiko . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 80
4.9 Funn: Fallgruver fra virkeligheten . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 81
4.10 Funn: 7Rs Migrasjonsrisikoer: Retain . . . . . . . . . . . . . . . . . . . . . . . . . . . . 82
4.11 Funn: 7Rs Migrasjonsrisikoer: Replatform . . . . . . . . . . . . . . . . . . . . . . . . . 82
4.12 Funn: 7Rs Migrasjonsrisikoer: Refactor . . . . . . . . . . . . . . . . . . . . . . . . . . . 83
4.13 Funn: 7Rs Migrasjonsrisikoer: Repurchase . . . . . . . . . . . . . . . . . . . . . . . . . 83
4.14 Funn: 7Rs Migrasjonsrisikoer: Rehost . . . . . . . . . . . . . . . . . . . . . . . . . . . . 84
4.15 Funn: 7Rs Migrasjonsrisikoer: Relocate . . . . . . . . . . . . . . . . . . . . . . . . . . . 84
4.16 Funn: 7Rs Migrasjonsrisikoer: Retire . . . . . . . . . . . . . . . . . . . . . . . . . . . . 84
4.17 Risikomatrise: Sannsynlighet × Konsekvens for 7R-alternativene . . . . . . . . . . . . 85
4.18 BMC funn: Verdiløftet . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 86
4.19 BMC funn: Nøkkelressurser . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 86
4.20 BMC funn: Nøkkelpartnere . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 87
4.21 BMC funn: Nøkkelaktiviteter . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 87
4.22 BMC funn: Kundesegmenter . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 88
4.23 BMC funn: Kunderelasjoner . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 88
4.24 BMC funn: Kanaler . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 89
4.25 BMC funn: Kostnadsstruktur . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 89
4.26 BMC funn: Inntektsstrøm . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 90
4.27 Strategipyramide funn: Formål (Purpose) . . . . . . . . . . . . . . . . . . . . . . . . . 91
4.28 Strategipyramide funn: Strategi (Strategy) . . . . . . . . . . . . . . . . . . . . . . . . . 92
9

4.29 Strategipyramide funn: Utførelse (Execution) . . . . . . . . . . . . . . . . . . . . . . . 93
4.30 Forhåndinvesteringer for On-premise ERP og Cloud-ERP . . . . . . . . . . . . . . . . 94
4.31 Programvarelisenskostnader for On-premise ERP og Cloud-ERP . . . . . . . . . . . . . 94
4.32 Drift- og vedlikeholdskostnader for On-premise ERP og Cloud-ERP . . . . . . . . . . . 94
4.33 Implementeringskostnader for On-premise ERP og Cloud-ERP . . . . . . . . . . . . . 95
4.34 Nedetidskostnader for On-premise ERP og Cloud-ERP . . . . . . . . . . . . . . . . . . 95
4.35 Skalerbarhetskostnader for On-premise ERP og Cloud-ERP . . . . . . . . . . . . . . . 96
4.36 Opplæringskostnader for On-premise ERP og Cloud-ERP . . . . . . . . . . . . . . . . 96
4.37 Kostnader for sikkerhet og backup for On-premise ERP og Cloud-ERP . . . . . . . . . 96
4.38 Compliance-kostnader for On-premise ERP og Cloud-ERP . . . . . . . . . . . . . . . . 97
4.39 Skjulte og usynlige kostnader . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 98
4.40 Overdimensjonering av ressurser . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 99
4.41 Planleggingsfeil og estimeringsutfordringer . . . . . . . . . . . . . . . . . . . . . . . . . 100
5.1 Vektet benchmark: Trusselfaktorer og gevinster . . . . . . . . . . . . . . . . . . . . . . 107
5.2 Vektet benchmark: Strategi . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 115
5.3 Vektet benchmark: Kostnadsfaktor . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 123
A.1 Resultat av CRAAP-evaluering: for strategianalyse og kostnadsfaktoranalyse . . . . . . 145
A.2 Data items extracted from included sources . . . . . . . . . . . . . . . . . . . . . . . . 146
10

1 Introduksjon
| 1.1 | Innledning |     |     |     |     |
| --- | ---------- | --- | --- | --- | --- |
Dette kapittelet presenterer prosjektgruppen og oppdragsgiver. Videre redegjøres det for formålet
med arbeidet, oppgavens bakgrunn og problemstilling, samt de valgte avgrensningene. Avslutningsvis
| beskrives | prosjektets     | leveranser | og oppgavens | disposisjon. |     |
| --------- | --------------- | ---------- | ------------ | ------------ | --- |
| 1.2       | Prosjektgruppen |            |              |              |     |
ProsjektgruppenbeståravtrestudenterinneninformasjonssystemeroginneninformatikkvedHøgskolen
i Østfold. Medlemmene har arbeidet sammen fra før i ulike prosjekter gjennom studiet, og har dermet
| etablert | et godt kjennskap |     | til hverandre | og et godt | samarbeide. |
| -------- | ----------------- | --- | ------------- | ---------- | ----------- |
| Ludvig   | V. A. Uteng       |     |               |            |             |
Studerer Informatikk - design og utvikling av IT-systemer med fordypning i Datasikkerhet. Han har
god innsikt i systemutvikling og CI/CD. Hans evne til å jobbe fleksibelt på tvers av IT-fagfelt bidrar til
| å koble     | de tekniske | løsningene | mot cloud-strategien. |     |     |
| ----------- | ----------- | ---------- | --------------------- | --- | --- |
| Olav-Marius | S.          | Liljeberg  |                       |     |     |
Studerer Informasjonssystemer med fordypning innen Webutvikling og Datasikkerhet. Med praktisk
erfaring fra drift og nettverksarkitektur, bidrar han med forståelse for den tekniske transformasjonen
som kreves når lokal infrastruktur erstattes av en cloud-basert driftsmodell.
Line Henriksen
Studerer Informasjonssystemer med fordypning innen Webutvikling og Datasikkerhet. Med bakgrunn i
forretningssystemer, prosjektledelse og IT-strategi er hun særlig involvert i den strategiske og system-
| tekniske | dimensjonen | av analysen. |     |     |     |
| -------- | ----------- | ------------ | --- | --- | --- |
Vår motivasjon
Oppgaven appellerte til gruppen fordi den kombinerer systemarkitektur, IT-strategi og moderne IT-drift,
fagområder vi har fordypet oss i gjennom studiet. Gruppens sammensetning dekker de tre dimensjonene
oppgavenkrever:systemarkitekturogdrift,systemutviklingogcloud-teknologi,samtforretningssystemer,
IT-strategi og prosjektledelse. Temaet er aktuelt og relevant for arbeidslivet, og gir oss mulighet til å
| anvende | teori i en | realistisk | kontekst. |     |     |
| ------- | ---------- | ---------- | --------- | --- | --- |
11

1.3 Oppdragsgiver
| 1.3.1 Europris: |     | Bedriftsbeskrivelse |     |     |
| --------------- | --- | ------------------- | --- | --- |
Prosjektets oppdragsgiver er en av Norges ledende aktører innen detaljhandel; Europris. Europris
har en landsdekkende tilstedeværelse gjennom fysiske butikker og nettplattformer som gir en betydelig
posisjon i det norske lavprismarkedet. Disse butikkene inkluderer den svenske kjeden ÖoB, samt e-
handelsselskapene Lekekassen og Strikkemekka. (Europris, 2025a). Basert på Europris (2025a) finnes
| følgende nøkkeltall   | om Europris: |               |                     |     |
| --------------------- | ------------ | ------------- | ------------------- | --- |
| • Driftinntekter:     | 14878        | millioner     | NOK                 |     |
| • Ansatte:            | 5443 (4,066  | i Norge       | og 1,377 i Sverige) |     |
| • Kundetransaksjoner: |              | ∼60 millioner | årlig               |     |
• Lojalitetsprogram: 4,6 millioner medlemmer i Mer-klubben (Europris, 2025a, s.4).
Europris tilbyr sine kunder et bredt utvalg av egne og kjente merkevarer fra ulike produktkategorier
(Europris, 2024a, s.5), presentert i butikker med standardisert utforming som er designet for å gi
kunden en enkel, smart og effektiv handleopplevelse (Europris, 2025a, s.11). Europris kombinerer en
lavprismodell og innkjøpsvolum for å tilby lave produktkostnader og et variert produktsortiment.
|     |     | Figur 1.1: Europris | logo med slagordet | Mer til overs |
| --- | --- | ------------------- | ------------------ | ------------- |
1.3.2 Historie
Den første Europris-butikken, kalt Støperigata, ble åpnet i Stavanger mai 1992 av Wiggo Erichsen. I
år 2000 kjøpte «engros-gründeren» Terje Høili seg inn i selskapet, og bidro til å gjøre Europris til et
anerkjent merkenavn for norske forbrukere. Han solgte seg senere ut av selskapet. En ny fase i bedriftens
historie startet i juni 2015 da Europris ble børsnotert på Oslo Børs (Europris, 2024a). Børsnoteringen
markerer begynnelsen på et nytt kapittel preget av vekst og strategiske oppkjøp, som vises i 1.2 under:
12

2021 Oppkjøp av Lunehjem (nå solgt) og Lekekassen
2022 Oppkjøp av Strikkemekka 67%
2023 Resterende andeler i Lekekassen
2024 Fullstendig eierskap av ÖoB
Figur 1.2: Europris’ milepæler innen oppkjøp 2021-2024 (Europris, 2024a)
Med overtakelsen av svenske ÖoB i 2024 tok Europris et viktig strategisk steg i Norden. De tilførte 92
nye butikker til de eksisterende 291 (268 konsernseide, 21 franchise, 2 Lekekassen) (Europris, 2025a,
s.5).
1.4 Bakgrunn
Overgangen fra on-premise til cloud utgjør et sentralt strategisk veivalg for moderne bedrifter. For en
stor aktør som Europris, der ERP-systemet fungerer som et kritisk knutepunkt for vareflyt, logistikk og
innkjøp, medfører et slikt teknologiskifte betydelig operasjonell risiko.
Europris drifter i dag sitt ERP-system, Infor versjon 13.4, lokalt på egne servere (Europris-kilde, 2026).
Denne versjonen ble implementert i 2023, når Europris migrerte fra Movex i et større migreringsprosjekt
(Europris ASA, 2023). Prognoseverktøyet Relex genererer innkjøpsprognoser basert på salgsdata, mens
BestillingsWeb håndterer varebestillinger til butikkene med om lag 4 000 brukere (Europris-kilde, 2026).
Integrasjonen mellom systemene går via Infors lokale plattform MEC. For å redusere leverandøravhen-
gighet lagrer Europris alle data uavhengig i Databricks, utenfor Infors kontroll. Nåværende løsning (Tech
1.0) nærmer seg End-of-life, noe som innebærer opphør av teknisk støtte og sikkerhetsoppdateringer fra
leverandøren. Samtidig medfører konsernets vekststrategi og oppkjøpet av den svenske kjeden ÖoB et
økt behov for en skalerbar og fleksibel IT-plattform som kan operere på tvers av landegrenser.
Som følge av dette vurderer bedriften å gå over til en cloud-basert driftsmodell, eller foreta en opp-
13

gradering til Tech 2.0 (Infors nyere on-premise-plattform). For å gjøre et trygt strategisk valg, trengs
det innsikt i hvilke fordeler og ulemper som ligger i å bli værende med dagens on-premise-modell, og
tilsvarende ved å flytte ERP-systemet til cloud-modell. Med utgangspunkt i eksisterende applikasjons-
portefølje skal det utarbeides et beslutningsgrunnlag som veier driftsmodellene mot hverandre. Analysen
skal vurdere konsekvensene ved en migrering og hvordan valget påvirker bedriftens IT-arkitektur,
| driftsmodell, | lisenskostnader | og  | fremtidige planer. |
| ------------- | --------------- | --- | ------------------ |
Gitt teknologiens raske utviklingstakt, bygger dette grunnlaget på en bred datainnsamling fra både
akademiske tidsskrifter, industrirapporter, og annen relevant grålitteratur.
white papers
| 1.5 | Formål |     |     |
| --- | ------ | --- | --- |
Formålet med oppgaven er å produsere et kvalitativt beslutningsgrunnlag som kan benyttes av Europris
i et kommende forprosjekt. Beslutningsgrunnlaget består av en overordnet komparativ analyse av de to
driftsmodellene, samt analyser av bedriftens strategi, forretningsmodell og IT-infrastruktur. Hensikten
er å belyse hvordan et arkitekturskifte påvirker drift, integrasjonslandskap og operasjonell stabilitet og
| økonomisk | struktur.       |     |     |
| --------- | --------------- | --- | --- |
| 1.6       | Problemstilling |     |     |
For å imøtekomme oppgavens formål, har oppgaven en overordnet problemstilling
Vil det være hensiktsmessig for Europris å migrere Infor M3 fra On-premise til Cloud?
Med menes i denne sammenheng en samlet vurdering av om en cloud-migrering støtter
hensiktsmessig
Europris’ strategiske mål, er gjennomførbar gitt teknisk kompleksitet og eksisterende integrasjoner, og
| er forsvarlig | sett fra           | et overordnet | kostnadsperspektiv. |
| ------------- | ------------------ | ------------- | ------------------- |
| 1.6.1         | Forskningsspørsmål |               |                     |
For å besvare problemstillingen er tre forskningsspørsmål formulert, ett for hvert perspektiv:
1.
Med dagens eksisterende løsning, hva er trusselfaktorer og potensielle gevinster med å migrere
| On-Premise | til | Cloud? |     |
| ---------- | --- | ------ | --- |
2. I hvilken grad støtter en Cloud-migrering Europris’ IT- og forretningsstrategi?
3.
Hvilke kostnadsfaktorer påvirkes ved en migrering fra on-premise til Cloud?
For å avgrense disse spørsmålene benyttes et PCC-rammeverk, som beskrevet i kapittel 3.2.2.
14

| 1.7 | Leveranser |     |     |
| --- | ---------- | --- | --- |
Hovedleveranse er et overordnet beslutningsgrunnlag som oppdragsgiver kan bruke i sitt forprosjekt.
Hovedleveransen er delt inn i underleveranser som på hver sin måte skal besvare forskningsspørsmålene,
og igjen problemstillingen. I denne oppgaven fungerer hovedleveransen som det overordnede målet med
prosjektet, og underleveransene som delmålene. Underleveransene er følgende:
| 1.7.1 | Driftmodellanalyse: |     |     |
| ----- | ------------------- | --- | --- |
Leveransen bygger på SWOT- og TOWS-rammeverkene, som kartlegger fordeler og ulemper ved de to
driftsmodellalternativene, og Gap-analyse, som identifiserer avstanden mellom dem. Sammen vurderer
de interne styrker og svakheter ved dagens driftsmodell opp mot de strategiske mulighetene og truslene
| i et cloud-basert | scenario,                | og gapet mellom | dem. |
| ----------------- | ------------------------ | --------------- | ---- |
| 1.7.2             | Migrasjonsrisikoanalyse: |                 |      |
En systematisk risikoanalyse av migreringsstrategiene i 7R og risikomatrise. Analysen suppleres med
funn fra litteraturen som belyser suksessfaktorer og fallgruver (pitfalls) fra lignende prosjekter. Samlet
vil driftmodellanalysen og migrasjonsanalysen besvare forskningspørsmål 1.
| 1.7.3 | Strategianalyse: |     |     |
| ----- | ---------------- | --- | --- |
LeveransenerenkartleggingavEuropris’forretningsmodellogstrategiskeretning,gjennomførtvedhjelp
av verktøyene Business Model Canvas (Business Model Canvas) og Strategy Pyramid. Strategianalysen
| vil besvare | forskningspørsmål      | 2.  |     |
| ----------- | ---------------------- | --- | --- |
| 1.7.4       | Kostnadsfaktoranalyse: |     |     |
Leveransenerbyggetoppavenkvalitativundersøkelseoggap-analyseavdekostnadsfaktorersomberøres
avenmigrering,samtøvrigefunnfralitteratursøk.Kostnadsfaktoranalysenvilbesvareforskningspørsmål
| 3 og bidra | på forskningspørsmål | 1.  |     |
| ---------- | -------------------- | --- | --- |
| 1.7.5      | Benchmark:           |     |     |
Avslutningsvisvilbenchmark-scorenforhvertforskningsspørsmåldrøftes,oggienavsluttendeanbefaling.
15

| 1.8 | Avgrensning |     |     |     |     |
| --- | ----------- | --- | --- | --- | --- |
Oppgaven avgrenses til å undersøke de overordnede fordeler og ulemper ved en overgang fra dagens
on-premise løsning (Infor M3 versjon 13.4) til en cloud-basert driftsmodell.
Datatilgangen utgjør en sentral rammebetingelse for oppgaven. Ettersom analysen primært bygger på
offentlig tilgjengelig informasjon, årsrapporter og overordnede intervjuer, utelates detaljerte tekniske og
forretningsspesifikasjoner, samt nøyaktige integrasjonsmappinger. Denne avgrensningen mot tekniske
dybdeanalysereretbevisstmetodiskvalgforåforankreoppgavensomenoverordnetstrategiskvurdering
| (High  | Level Assessment). |          |         |               |        |
| ------ | ------------------ | -------- | ------- | ------------- | ------ |
| Videre | ekskluderes        | følgende | områder | fra oppgavens | Scope: |
• Detaljert økonomisk data: Siden bedriftssensitive regnskapsdata og spesifikke tilbud fra
leverandører ikke er tilgjengelige, begrenses den økonomiske vurderingen til en kvalitativ analyse.
Analysen fokuserer på identifisering av kostnadsdrivere og forventede kostnadsendringer ved en
|     | migrering, | fremfor | kvantitative | beregninger | i valuta. |
| --- | ---------- | ------- | ------------ | ----------- | --------- |
• Juridiske og kontraktsmessige forhold: Detaljer vedrørende spesifikke lisensavtaler, tjeneste-
nivåavtaler (SLA) eller juridiske spissfindigheter i databehandleravtaler utelates.
• Operativ prosjektplanlegging: Oppgaven leverer et beslutningsgrunnlag for et forprosjekt,
men utformer ikke operative fremdriftsplaner eller detaljert ressursallokering for en faktisk
gjennomføringsfase.
• Metodisk avgrensning: PRISMA-ScR anvendes på forskningsspørsmål 2 og 3. Forskningsspørs-
mål 1 bygger på en tematisk analyse og har derfor et mindre systematisk kildegrunnlag enn de to
øvrige.
| 1.9       | Disposisjon |             |             |     |     |
| --------- | ----------- | ----------- | ----------- | --- | --- |
| Rapporten | er          | strukturert | som følger: |     |     |
• Kapittelet gir en introduksjon til bachelorgruppen og oppdragsgi-
|     | Innledning | og  | forkunnskap: |     |     |
| --- | ---------- | --- | ------------ | --- | --- |
verEuropris.Videreutdypesprosjektbakgrunn,problemstilling,planlagteleveranserogprosjektets
|     | avgrensninger, | disposisjon. |     |     |     |
| --- | -------------- | ------------ | --- | --- | --- |
• Kapittelet etablerer det faglige fundamentet ved å presentere relevant
|     | Teori | og rammeverk: |     |     |     |
| --- | ----- | ------------- | --- | --- | --- |
teori om det teknologiske landskapet, etterfulgt av de analytiske rammeverkene som benyttes i
oppgaven.
• Kapittelet beskriver de metodiske valgene, som inkluderer litteratur- og kildevurde-
Metode:
|     | ringsmetodikk, | leveransemetodikk |     | og prosjektets | arbeidsmetodikk. |
| --- | -------------- | ----------------- | --- | -------------- | ---------------- |
• Her presenteres de empiriske funn fra litteratursøk og kildevurderinger, intervju, og
Resultat:
|     | resultater | fra leveransene. |     |     |     |
| --- | ---------- | ---------------- | --- | --- | --- |
16

• Diskusjon: Kapittelet presenterer resultatene og funn i lys av teorien. Det reflekteres også over
selve prosessen og hvordan de metodiske valgene har påvirket funnene.
• Konklusjon: Avslutningsvis presenteres en konklusjon som besvarer problemstillingen basert på
de funn som er gjort i analysen, etterfulgt av en oppsummering av prosjektets hovedpunkter.
17

| 2 Teori | og           | Rammeverk |     |     |     |     |     |
| ------- | ------------ | --------- | --- | --- | --- | --- | --- |
| 2.1     | Introduksjon |           |     |     |     |     |     |
Dette kapittelet presenterer det teoretiske og teknologiske grunnlaget som ligger til grunn for oppgavens
analyser.
| Kapittelet | er strukturert | i to hoveddeler: |          |                   |             |               |             |
| ---------- | -------------- | ---------------- | -------- | ----------------- | ----------- | ------------- | ----------- |
|            |                |                  | redegjør | for ERP-systemers | arkitektur, | driftmodeller | for forret- |
| Del 1:     | Det tekniske   | landskapet       |          |                   |             |               |             |
ningssystemer, inndelt i lokal drift (on-premise) til cloud-baserte driftsmodeller.
Del 2: Teoretisk rammeverk for beslutningsgrunnlaget utdyper de prinsipper og rammeverk
som benyttes i analysene. Samlet gir disse rammeverkene den faglige forankringen som er nødvendig
for å danne beslutningsgrunnlaget, som vurderer hvorvidt en cloud-migrering understøtter Europris’
| overordnede | forretningsmål. |     |     |     |     |     |     |
| ----------- | --------------- | --- | --- | --- | --- | --- | --- |
18

2.2 Del 1: Tekniske landskapet
2.2.1 Forretningssystemer
Et forretningssystem er de applikasjonene eller applikasjonstjenester en bedrift anvender i sin daglige
drift for å støtte eller automatisere utførelsen av forretningsprosesser. Forretningsprosessene er struk-
turerte prosesser som består av manuelle eller automatiserte sekvensielle handlinger. Ofte assosieres
disse strukturerte prosessene med verdikjeder, som hver for seg representerer måter å skape verdi
på (Christensen, 2021, s.139). De verdiskapende prosessene, i alt fra logistikk, produksjon, salg eller
service, krever alle en bestemt form for systemstøtte. Samtidig har hver forretningsprosess et sett
med forretningsregler, som igjen bestemmer hvordan systemet skal løse oppgaven (Christensen, 2021,
s.136). Systemet som skal løse oppgaven eller opptre som en systemstøtte for forretningsprosessene kan
være et ERP-system, som Christensen (2021) kategoriserer som et av de viktigste kategoriene innen
forretningssystem.
Figur 2.1: Illustrasjon av et ERP-system integrert mot forretningsprosesser, (Bradford, 2025, s.3)
19

| 2.2.2 | ERP-systemer |     |     |     |     |
| ----- | ------------ | --- | --- | --- | --- |
Enterprise Resource Planning (ERP), eller ressursplanleggingssystem, defineres av Bradford (2025) som
et sofistikert forretningsystem programvare designet for å effektivisere tidligere fragmenterte prosesser
og tilrettelegger for sømløs koordinering på tvers av bedriften. ERP-systemer kjennetegnes av iboende
integrasjon,sombetyratdatakunregistreresoglagreséngang.Detteredusererrisikoforunøyaktigheter
og dataredundans, samt eliminerer behovet for å avstemme data på tvers av flere systemer (Bradford,
2025, s.2). Integrasjonen skjer først og fremst på databasenivå, ved at systemet støttes av én database og
én strukturert datamodell. Dette etablerer en såkalt Single Point of Truth som igjen sikrer datakvalitet.
Det er denne tette integrasjonen som er et av ERP-systemers hovedmål, sammen med ERP-systemets
arkitektur,somsierbeskriverhvortydeligogkonsekventløsningenskalprogrammeres,
| homogene   | tekniske         |               |                   |     |     |
| ---------- | ---------------- | ------------- | ----------------- | --- | --- |
| integreres | og implementeres | (Christensen, | 2021, s.139–140). |     |     |
| 2.2.3      | ERP Evolusjon    |               |                   |     |     |
Teknologien har sine røtter i 1960-tallets lagerkontrollsystemer og utviklet seg til Material Requirements
Planning (MRP) på 1970-tallet for å monitorere produksjonsmaterialer. Gjennom 1990 og 2000-tallet
modnet teknologien til moderne ERP med integrasjon mot HR, salg, økonomistyring og varehus og
transport, samt funksjonalitet innen (Bradford, 2025, s.11–12).
|     |     |     | Product Liftecycle Management |     |     |
| --- | --- | --- | ----------------------------- | --- | --- |
Fram til dette tidspunktet i historien var On-premise den tradisjonelle måten å drifte et ERP-system
på. En bedrift installerte og opererte ERP-systemet på egne servere, typisk i et fysisk datasenter og
| driftet av | interne IT-ansatte | (Bradford, | 2025, s.37). |     |     |
| ---------- | ------------------ | ---------- | ------------ | --- | --- |
Men i løpet av 2010-tallet ble ERP-markedet transformert av cloud-teknologi og fremveksten av cloud-
basert ERP-systemer. Drevet av fremveksten av internett, tilbød Cloud ERP utvidet tilgjengelighet
og tilkoblingsmuligheter, en forbedret brukeropplevelse, rimeligere systemer og forbedret samhandling
| (Bradford, | 2025, s. 12). |           |                         |            |             |
| ---------- | ------------- | --------- | ----------------------- | ---------- | ----------- |
|            | Figur 2.2:    | Evolusjon | av forretningssystemer, | (Bradford, | 2025, s.12) |
Den nyeste ERP-generasjonen er postmoderne ERP, som vist i figur 2.2 over. Konseptet går hovedsakelig
ut på å migrere fra utdaterte, skreddersydde systemer til en hybrid og modulær arkitektur. Ved å
20

bruke cloud- og on-premise-løsninger løst koblet sammen, oppnås en interoperabilitet og gjør det også
enklere å bygge inn kunstig intelligens (AI), maskinlæring (ML) og bedre brukeropplevelser (UX) i
kjernefunksjonene (Bradford, 2025, s.12).
2.2.4 ERP-Driftsmodeller
Innen ERP-driftmodeller skilles det fundamentalt mellom tradisjonell on-premise drift og ulike former
for cloud-baserte tjenestemodeller. Det finnes også hybrid-løsninger, men i denne oppgaven er fokuset
på on-premise og cloud.
2.2.5 On-premise driftmodell
On-premise driftsmodell innebærer at bedriften installerer og forvalter IT-infrastrukturen på egne
servere i et eget datasenter. Bedriften eier den fysiske maskinvaren og har det fulle ansvaret for
operativsystemer, applikasjoner, sikkerhetskonfigurasjoner og vedlikehold (Nishimura, 2022, s. 25–26).
De følgende underavsnittene utdyper modellens sentrale karakteristikker.
Isolert og kontrollert
En sentral karakteristikk ved on-premise er at hver bedrift opererer med en dedikert og isolert instans av
applikasjonen.Detteinnebæreratallprogramvare,databaseogkonfigurasjonerlokalisertpåegneservere
uten deling med andre organisasjoner. Denne isolasjonen gir full kontroll over tilpasningsmuligheter og
sikrer at ingen andre aktører påvirker systemets ytelse eller tilgjengelighet (Mhaskey, 2025, s.113–114).
Forhåndsinvesteringer (CAPEX)
On-premise drift krever betydelige forhåndsinvesteringer i maskinvare, nettverksutstyr, lagringssystemer
og infrastruktur (Nishimura, 2022, s. 5–6). Disse kostnadene omfatter ikke bare anskaffelse, men
også løpende utgifter til strøm, kjøling, vedlikehold og erstatning av komponenter. Bedriften må også
bære kostnaden ved periodsvis oppgradering av maskinvaren for å opprettholde tilstrekkelig ytelse og
sikkerhet.
Energikostnader
Drift av servere og kjølesystemer krever betydelige mengder elektrisk energi. Kosten ved strømforbruk
til datasenterdrift utgjør en stadig større del av de totale driftskostnadene, og energieffektiviteten til
maskinvaren er direkte knyttet til løpende driftsutgifter (Nishimura, 2022, s. 46–48). Effektiviteten til
kjølesystemer og strømleveranse påvirker også de totale kostnadene betydelig.
21

Oppdateringer
I on-premise-miljøer gjennomføres oppdateringer som periodiske, omfattende prosjekter som krever
planlegging, testing og implementering (Katuri, 2025, s. 165). I tradisjonell programvareutvikling var
det vanlig at én person hadde ansvaret for miljøet, og det å installere og oppgradere applikasjonen var
en manuell prosess (Scholl mfl., 2019, s. 2).
Skalering og kapasitet
On-premise gir begrenset skaleringskapasitet. Fysisk maskinvare er vanskelig å skalere opp eller ned
raskt fordi det krever kjøp og installasjon av tilleggsmaskinvare (Nishimura, 2022, s. 5–6). Kapa-
sitetsplanlegging må skje proaktivt basert på forventet vekst, og overkapasitet resulterer i ubrukt
infrastruktur. Feilberegning av kapasitetsbehov fører til enten overforsyning med unødvendige kostnader
eller underforsyning med driftsproblemer (Nishimura, 2022, s. 22–24).
Sikkerhet, backup og gjenoppretting
Datasenteret må sikres mot uautorisert tilgang gjennom fysiske tiltak som låser, adgangskontroll-
systemer, overvåkningskameraer og sikkerhetspersonell (Nishimura, 2022, s. 25–26). I tillegg må det
etableres prosedyrer for håndtering av strømbrudd, brann, vannskade og andre fysiske trusler mot
infrastrukturen. Ansvaret for backup og gjenoppretting etter datafeil eller katastrofer ligger fullt og
helt hos bedriften selv. Bedriften må etablere backup-rutiner, regelmessig teste gjenopprettingspro-
sedyrer og lagre sikkerhetskopier på sikre lokasjoner (Nishimura, 2022, s. 32–33, 59). Kostnadene for
Disaster Recovery-løsninger kan være betydelige, da redundante datasentre eller geografisk spredte
backup-løsninger ofte er nødvendige for tilstrekkelig robusthet.
End-of-life
En iboende utfordring ved on-premise-modellen er at både maskinvare og programvare har en begrenset
levetid. Bradford påpeker at selv om en bedrift allerede har infrastrukturkomponenter på plass, servere
kan disse nærme seg slutten av sin levetid og kreve oppgradering (Bradford, 2025, s. 38).
2.2.6 Cloud-baserte driftsmodeller
Cloud er en arkitekturmetode for levering av IT-ressurser der brukeren får tilgang til datakraft, lagring
og programvare som en tjeneste via internett (Nishimura, 2022, s. 4). Denne modellen endrer bedriftens
kostnadsprofil fra investeringer (CAPEX) til løpende driftsutgifter (OPEX) (Bradford, 2025, s. 34).
Kjennetegn
En cloud-tjeneste defineres av følgende fem iboende egenskaper (Erl & Barcelo, 2023, s.79):
1. On-demand self-service: Brukeren kan skaffe dataressurser automatisk uten manuell leveran-
dørinvolvering.
22

2. Ressursene er tilgjengelige via standard nettverksprotokoller på tvers
| Broad    | network access: |     |     |
| -------- | --------------- | --- | --- |
| av ulike | plattformer.    |     |     |
3. Resource pooling: Leverandøren samler ressurser i en felles pool (en samling av delte datares-
surser som kan tildeles ulike brukere etter behov) som betjener flere forbrukere samtidig.
4. Rapid elasticity: Kapasiteten kan skaleres raskt opp og ned etter behov (Erl & Barcelo, 2023, s.
79).
5. Ressursbruken overvåkes og rapporteres, noe som muliggjør forbruksbasert
| Measured | service: |     |     |
| -------- | -------- | --- | --- |
fakturering.
Leveransemodeller
Cloud-tjenester tilbys i ulike leveransemodeller som representerer ulike nivåer av ansvar og kontroll (Erl
| & Barcelo, 2023, | s. 79–83): |     |     |
| ---------------- | ---------- | --- | --- |
• Software as a Service (SaaS): Leverandøren drifter hele applikasjonsstacken. Kunden admini-
| strerer | egne data og konfigurasjoner. |     |     |
| ------- | ----------------------------- | --- | --- |
• Leverandøren leverer en utviklings- og kjøremiljø der kunden
| Platform | as a Service       | (PaaS): |                         |
| -------- | ------------------ | ------- | ----------------------- |
| bygger   | egne applikasjoner | uten å  | håndtere infrastruktur. |
• Infrastructure as a Service (IaaS): Leverandøren tilbyr virtualiserte dataressurser der kunden
| har full | kontroll over | operativsystem | og applikasjoner. |
| -------- | ------------- | -------------- | ----------------- |
Figur 2.3: Figur gjenspeiler behov og krav for leveransemodellene SaaS, PaaS og Iaas, (Nishimura, 2022,
s.29)
Evergreen-paradigmet
Utover de generelle karakteristikkene for cloud-tjenester, kjennetegnes moderne SaaS-løsninger av
Evergreen-paradigmet. Dette representerer en driftsmodell der programvaren holdes kontinuerlig opp-
datert gjennom små, hyppige og automatiserte utrullinger fra leverandørens side, i motsetning til de
tradisjonelle og omfattende oppgraderingsprosjekter som kjennetegner on-premise drift (Katuri, 2025, s.
165).
23

Evergreen-modellen sikrer at bedriften til enhver tid opererer på den nyeste tilgjengelige versjonen av
programvaren, noe som eliminerer behovet for periodisk håndtering av teknisk gjeld og End-of-life-risiko
knyttet til eldre versjoner. Ved å benytte prinsipper for kontinuerlig integrasjon og leveranse (CI/CD),
overtar leverandøren det fulle ansvaret for vedlikehold og funksjonell forbedring, noe som reduserer
den operasjonelle byrden for kundens IT-avdeling og muliggjør raskere utnyttelse av ny funksjonalitet
| (Katuri, 2025; | Scholl mfl., | 2019). |     |     |     |     |
| -------------- | ------------ | ------ | --- | --- | --- | --- |
Distribusjonsmodeller
Cloud-tjenester tilbys i ulike distrinusjonssmodeller (Erl & Barcelo, 2023, s. 81–82):
• Ressursene eies og driftes av en tredjepartsleverandør og deles mellom flere
| Public     | cloud:         |     |     |     |     |     |
| ---------- | -------------- | --- | --- | --- | --- | --- |
| leietakere | via internett. |     |     |     |     |     |
• Ressursene holdes i et dedikert miljø som enten eies av bedriften selv eller leies
| Private | cloud:      |     |     |     |     |     |
| ------- | ----------- | --- | --- | --- | --- | --- |
| av en   | tredjepart. |     |     |     |     |     |
• Hybrid cloud: En kombinasjon der bedriften benytter bådepublic og private cloud-ressurser
| med | mulighet for | flyt mellom | dem. |     |     |     |
| --- | ------------ | ----------- | ---- | --- | --- | --- |
Tenant-modeller
Tenant-modeller beskriver hvordan ulike kunder (leietakere) er organisert i forhold til den underliggende
infrastrukturen:
• Når programvaretjeneste leveres som betyr det at kunden er eneste
| Single-tenant: |     |     |     | single | tenant |     |
| -------------- | --- | --- | --- | ------ | ------ | --- |
leietaker. Den konkrete programvare ressursen deles ikke med andre. Konseptet er likt on-premise
| alltid | har vært (Christensen, |     | 2021, s.168). |     |     |     |
| ------ | ---------------------- | --- | ------------- | --- | --- | --- |
• Understøtter ressursdeling. I motsetning til tenancy, vil en
| Multi-tenant: |     |     |     |     | single | multi tenancy |
| ------------- | --- | --- | --- | --- | ------ | ------------- |
innebære at flere leietakere (kunder) benytter én og samme instans av programvaren og/eller
databasen. SaaS-leverandøren har bare én installasjon av sitt produkt (én instans) som alle
| leietakere | anvender | (Christensen, | 2021, | s.169). |     |     |
| ---------- | -------- | ------------- | ----- | ------- | --- | --- |
Delte ansvarsmodeller
En grunnleggende forutsetning i cloud-baserte tjenester er den delte ansvarsmodellen (Shared
Responsi-
bility Model). Denne modellen definerer at sikkerhet og forvaltning er fordelt mellom leverandøren og
| kunden avhengig | av leveransemodell |     | (Nishimura, | 2022, s. 88–89): |     |     |
| --------------- | ------------------ | --- | ----------- | ---------------- | --- | --- |
• Leverandøren har ansvar for sikkerhet infrastrukturen, plattformen og applikasjonen.
| I SaaS: |     |     |     | av  |     |     |
| ------- | --- | --- | --- | --- | --- | --- |
Kunden har ansvar for sikkerhet i miljøet, herunder data, brukerkontoer og forretningsspesifikke
konfigurasjoner.
• Leverandøren håndterer infrastruktur og plattform, mens kunden er ansvarlig for
I PaaS:
| applikasjoner | og  | data. |     |     |     |     |
| ------------- | --- | ----- | --- | --- | --- | --- |
• I IaaS: Leverandøren leverer kun den virtualiserte infrastrukturen, og kunden har ansvar for alt
24

fra operativsystem og applikasjoner til data og sikkerhetskonfigurasjon.
|     |     | Figur 2.4: Division | of responsibility | (Microsoft, | 2026) |
| --- | --- | ------------------- | ----------------- | ----------- | ----- |
Forståelsen av denne ansvarsfordelingen er sentral ved vurdering av cloud-leverandører og migreringsbe-
slutninger.
Kostnadsmodeller
| Cloud-tjenester | følger | ulike prismodeller | (Nishimura, | 2022): |     |
| --------------- | ------ | ------------------ | ----------- | ------ | --- |
• Brukeren betaler kun for faktisk ressursforbruk, ofte per time eller per måned.
Pay-as-you-go:
• Spot instances: Mulighet til å utnytte cloud-leverandørens ledige overskuddskapasitet til en
| betydelig | redusert | pris. |     |     |     |
| --------- | -------- | ----- | --- | --- | --- |
• Forhåndsbetalt avtale for å sikre kapasitet til redusert pris over lengre
| Reserved | capacity: |     |     |     |     |
| -------- | --------- | --- | --- | --- | --- |
periode.
Hyperscalere
Markedet for IaaS og PaaS domineres av et fåtall store aktører, omtalt som hyperscalers. Amazon Web
Services (AWS), Microsoft Azure og Google Cloud Platform (GCP) er de tre største (Gupta, 2023,
s. 15). Denne markedskonsentrasjonen innebærer at bytte mellom leverandører medfører betydelige
| økonomiske | og tekniske | barrierer (Alhosban | mfl., | 2024, s. 4–5). |     |
| ---------- | ----------- | ------------------- | ----- | -------------- | --- |
25

Infor CloudSuite og Infor Leap
Infor tilbyr sin ERP-løsning M3 i en cloud-basert versjon kalt CloudSuite. Denne versjonen leveres som
SaaS med en multi-tenant-arkitektur der kunden deler underliggende infrastruktur med andre leietakere
(Infor, 2026a). Infors nyere satsing, omtalt som Infor Leap, representerer en utvidet cloud-plattform
med AI-drevne funksjoner og utvidet analysekapasitet bygget oppå CloudSuite-miljøet (Infor, 2026b).
2.2.7 Felles for begge driftsmodeller
Enkelterammebetingelsergjelderuavhengigavombedriftenvelgeron-premiseellercloud.Dissepåvirker
hvordan driftsmodellen forvaltes og hvilke krav som stilles til leverandører og intern organisering.
Tjenesteavtaler (SLA)
EnSLA(Service Level Agreement)definererforventettjenestenivåmellomleverandørogkunde,herunder
krav til oppetid, responstid og kompensasjon ved avvik. For on-premise inngås SLA-er typisk med
maskinvareleverandører og driftsleverandører for enkeltkomponenter, mens bedriften selv har det
overordnede ansvaret for at systemet som helhet fungerer. For cloud-baserte SaaS-løsninger ligger
ansvaret for hele plattformen hos leverandøren, og SLA-en dekker dermed tjenesten som en helhet.
Typisk oppetidsgaranti for SaaS er 99,9% (Nishimura, 2022, s. 88–89).
Juridiske rammebetingelser og compliance
Valg av driftsmodell for ERP-systemer påvirkes av juridiske krav til databehandling. I EU reguleres
behandlingavpersonopplysningeravGDPR(General Data Protection Regulation),implementertinorsk
rett gjennom personopplysningsloven. Personvernlovgivningen sikrer at personopplysninger behandles
trygtogutelukkendebrukestilsamtykkedeformål.Videregirlovverketindividetretttilåkreveutdatert
informasjon slettet, forutsatt at ikke andre lovkrav pålegger fortsatt lagring (Christensen, 2021, s.244).
Ved bruk av cloud-tjenester lagres og prosesseres data ofte i datasentre utenfor bedriftens eget land, eller
utenfor EØS. Dette kan reise juridiske spørsmål om overføringsgrunnlag og tilstrekkelige garantier for
personvernet(Erl&Barcelo,2023).SchremsII-dommenfraEU-domstolen(2020)fastsloatoverføringav
personopplysninger fra EU til USA krever særskilte sikkerhetsmekanismer, og underkjente det tidligere
overføringsgrunnlaget Privacy Shield (EPRS, 2020).
For on-premise-løsninger forblir data innenfor bedriftens egen infrastruktur, noe som gir full kon-
troll over dataenes fysiske plassering og dermed reduserer den juridiske kompleksiteten knyttet til
grenseoverskridende dataoverføring.
IT-governance og forvaltningsmodeller
Uavhengig av driftsmodell krever forvaltning av ERP-systemer en tydelig styringsmodell. IT-governance
omfatter strukturer, prosesser og roller som sikrer at IT-investeringer understøtter bedriftens strategiske
mål (Bradford, 2025, s. 34). I en on-premise-modell ligger styringsansvaret internt, og bedriften
kontrollerer hele verdikjeden fra maskinvare til applikasjon. I en cloud-modell forskyves deler av
26

styringsansvaret til leverandøren, noe som krever nye former for leverandørstyring, kontraktsoppfølging
og risikohåndtering (Haque & Rahman, 2021, s. 176).
Vendor lock-in
Leverandørbinding,heretterrefererttilsomVendorlock-in,oppstårnårenbedriftgjørsegtungtavhengig
av en spesifikk teknologileverandør, slik at overgangskostnadene ved å bytte system blir uforholdsmessig
høye. Mens tradisjonell on-premise ERP ofte skaper bindinger gjennom lukkede programvarekjerner og
proprietære integrasjoner, har fremveksten av cloud aktualisert problematikken ved at bedrifter bygger
tette avhengigheter til tjenester og funksjoner som utelukkende tilbys av én bestemt cloud-leverandør
(Scholl mfl., 2019, s. 183).
For komplekse ERP-systemer forsterkes problematikken. Hustad et al.(Hustad mfl., 2020, s. 11–12)
viser at eksisterende informasjonsinfrastruktur skaper Infrastructural Embeddedness i form av ster-
ke infrastrukturelle avhengigheter, og peker på relasjonen til cloud-leverandøren samt frykten for
leverandørbinding som sentrale barrierer for cloud-migrering av ERP-systemer.
Leverandørbinding er imidlertid ikke en binær tilstand. Hohpe (Hohpe, 2020, s. 171, 173–176) beskriver
fenomenet gjennom flere fasetter: arkitektonisk binding, plattformbinding og kompetansebinding. Fra
dette perspektivet argumenterer Hohpe for at forsøk på å oppnå full portabilitet ofte medfører en
høy reell kostnad i form av økt systemkompleksitet og underutnyttelse av cloud-leverandørens mest
avanserte tjenester, ettersom løsningen begrenses til et laveste felles multiplum på tvers av leverandører
(Hohpe, 2020, s. 177–178). Også Scholl et al.(Scholl mfl., 2019, s. 183) bekrefter at organisasjoner ofte
bruker uforholdsmessig mye ressurser på portabilitet uten å forstå de underliggende kravene, noe som
går på bekostning av både tid til markedet og funksjonalitet.
2.2.8 IT-arkitektur og teknologiske prinsipper
Dette delkapittelet redegjør for sentrale arkitektoniske prinsipper og begreper som ligger til grunn for
oppgavens analyser av migrasjonskompleksitet og teknologisk modernisering.
2.2.9 Clean Core
Clean Core er et arkitektonisk prinsipp for cloud-baserte ERP-systemer der applikasjonskjernen holdes
standardisert og fri for kundespesifikke tilpasninger. Alle modifikasjoner og utvidelser flyttes ut av
kjernen og realiseres i stedet gjennom leverandørens PaaS-plattform (Scholl mfl., 2019, s. 130). Formålet
er å muliggjøre hyppige, automatiserte oppdateringer uten risiko for at tilpasninger bryter sammen.
Prinsippet innebærer et brudd med tradisjonell ERP-praksis, der bedrifter over tid har bygget opp
omfattende spesialtilpasninger direkte i systemkjernen. Gjennomføring av en Clean Core-strategi følger
enstrukturerttilnærming.Førstkartleggeseksisterendetilpasningerogderesforretningskritiskefunksjon.
Deretter vurderes hver tilpasning opp mot standardfunksjonalitet i den nye plattformen. Tilpasninger
som ikke kan erstattes av standardfunksjonalitet, realiseres som utvidelser på leverandørens PaaS-
plattform. Målet er å redusere antall modifikasjoner til et absolutt minimum, slik at systemet kan motta
27

kontinuerlige oppdateringer uten friksjon (Katuri, 2025; Scholl mfl., 2019).
Infrastructural Embeddedness
Infrastructural Embeddedness beskriver hvordan et ERP-system over tid blir dypt integrert i bedriftens
prosesser, dataflyt og omkringliggende systemer. Denne integrasjonen gjør systemet stadig vanskeligere
å erstatte eller migrere, fordi endringer i ett ledd får konsekvenser for hele verdikjeden. Fenomenet er
særlig relevant for store bedrifter med komplekse systemlandskap, der ERP-systemet fungerer som et
nav i et omfattende integrasjonsnettverk (Hustad & Solli-Sæther, 2020, s. 18).
Big Bang-strategi
En big bang-strategi-strategi innebærer at hele systemet byttes ut i én enkelt operasjon ved en definert
go-live-dato. Alle integrasjoner, data og prosesser migreres samtidig, og det gamle systemet slås av idet
det nye aktiveres. Tilnærmingen gir et raskt skifte og unngår kostnadene ved langvarig parallelldrift,
men konsentrerer samtidig all migrasjonsrisiko i ett enkelt tidspunkt. Alternativet er en faset tilnærming,
der systemet migreres gradvis med parallelldrift i overgangsperioden (Bradford, 2015, s. 118).
28

| 2.3 | Del 2: | Teoretisk | rammeverk | for beslutningsgrunnlaget |
| --- | ------ | --------- | --------- | ------------------------- |
Dette delkapittelet redegjør for det de prinsipper og teoretiske rammeverket som benyttes i analysear-
beidet, som samlet gir den faglige forankringen for å danne beslutningsgrunnlaget.
| 2.3.1 | Rammeverk | for | driftmodellanalysen |     |
| ----- | --------- | --- | ------------------- | --- |
SWOT
SWOT-Rammeverket gir en strukturert tilnærming til å utforske både interne og eksterne faktorer som
kan påvirke strategiske beslutninger. Rammeverket kan gi nyttig perspektiver til ethvert trinn i ulike
prosesser, samtidig som det kan brukes til å kommunisere initiativer eller organisere informasjon fra
undersøkelser (Center for Community Health and Development, 2024).
| Forkortelsen |     | står for: |     |     |
| ------------ | --- | --------- | --- | --- |
SWOT
| • Strengths | (styrker)   |     |     |     |
| ----------- | ----------- | --- | --- | --- |
| •           | (svakheter) |     |     |     |
Weaknesses
| • Opportunities |           | (muligheter) |     |     |
| --------------- | --------- | ------------ | --- | --- |
| •               | (trusler) |              |     |     |
Threats
Styrker og svakheter refererer til interne forhold knyttet til organisasjonens egne ressurser, prosesser eller
valgte teknologiplattformer. Muligheter og trusler er faktorer i det bredere, eksterne miljøet, slik som
markedstrender eller bransjestandarder, som ofte ligger utenfor organisasjonens umiddelbare kontroll
| (Center | for Community | Health and | Development, | 2024). |
| ------- | ------------- | ---------- | ------------ | ------ |
29

Figur 2.5: SWOT-matrisen, (Center for Community Health and Development, 2024)
Gjennom å sette disse fire dimensjonene opp mot hverandre, muliggjør SWOT-analysen en helhetlig
og systematisk vurdering der både teknologiske egenskaper og mer kvalitative, strategiske hensyn
kan kartlegges. Dette gjør rammeverket særlig relevant i beslutningskontekster der flere komplekse
alternativer eksisterer, og der valget innebærer strategiske avveininger (Haque & Rahman, 2021, s. 169).
TOWS
MensSWOT-analysenprimært giretoversiktligbildeavnå-situasjonen,erTOWS-matrisen etanalytisk
verktøy for å utlede strategiske alternativer og veivalg (David & David, 2017, s. 251). Dette gjøres ved
å systematisk koble de interne og eksterne funnene fra SWOT-analysen sammen, som presentert i figur
2.6. Gjennom å krysse disse faktorene genereres fire spesifikke handlingsstrategier (David & David,
2017, s. 251–252):
• SO-strategier (Styrker–Muligheter): Strategier som er et resultat av å koble bedriftens
| interne styrker | med eksterne | muligheter | i markedet. |     |     |     |     |
| --------------- | ------------ | ---------- | ----------- | --- | --- | --- | --- |
• ST-strategier (Styrker–Trusler): Strategier som oppstår ved å bruke interne styrker til å
| unngå, eller  | redusere effekten       | av, eksterne   | trusler.    |            |                |                  |         |
| ------------- | ----------------------- | -------------- | ----------- | ---------- | -------------- | ---------------- | ------- |
| •             |                         |                |             | Strategier | som har som    | mål å overvinne  | interne |
| WO-strategier | (Svakheter–Muligheter): |                |             |            |                |                  |         |
| svakheter     | ved å dra nytte         | av eksterne    | muligheter. |            |                |                  |         |
| •             |                         |                |             | Defensive  | strategier som | søker å minimere | interne |
| WT-strategier | (Svakheter–Trusler):    |                |             |            |                |                  |         |
| svakheter     | og samtidig             | unngå eksterne | trusler.    |            |                |                  |         |
30

Figur 2.6: TOWS-matrisen, (Digital Leadershop, 2024)
2.3.2 Rammeverk for migrasjonsrisikoanalysen
AWS’ 7R-er
Det anerkjente rammeverket er videreutviklet fra Gartners 5 R’s, hvor hver R representerer en spesifikk
migreringsstrategi (Nem, 2024)
Rehosting omtales ofte som Lift-and-shift, betyr at applikasjoner flyttes til cloud miljø uten endringer
i kode eller arkitektur, typisk via virtuelle maskiner(VM). Egner seg for rask migrering og umiddelbare
kostnadsbesparelser, uten ressurskrav til omfattende omarbeidelse. Imidlertid vil denne fremgangsmåten
ikke benytte seg av alle fordelene cloud har å tilby
Relocate handler om å flytte virtuelle maskiner, særlig VMware-baserte arbeidsbelastninger, direkte
mellom miljøer uten å påvirke applikasjonene. Strategien lar organisasjoner beholde sitt eksisterende
virtualiseringslag, noe som sikrer rask overføring og operativ stabilitet.
Replatforming innebærermålrettetoptimaliseringavapplikasjoneneundermigrasjonenforåutnytte
Cloud-kapabiliteter, uten å endre grunnleggende arkitektur. Et typisk eksempel er å pakke applikasjonen
inn i en Container for å dra nytte av cloud-tjenester uten å måtte kode alt fra bunnen av.
Refactor betyr å ombygge applikasjonen til Cloud-native arkitektur, som Mikrotjenester eller Server-
less-plattformer. Strategien velges ofte ved betydelig applikasjonsskalering eller ny funksjonalitet som
31

| den gamle | arkitekturen | ikke lenger | kan støtte. |     |
| --------- | ------------ | ----------- | ----------- | --- |
Repurchase betyråerstatteeksisterendeapplikasjonermedCloud-baserteSaaS-løsninger(Softwareas
a Service). Det er aktuelt når standardløsninger tilbyr tilsvarende funksjonalitet på mer kostnadseffektiv
| måte enn | den gamle | programvaren. |     |     |
| -------- | --------- | ------------- | --- | --- |
innebærer å avvikle applikasjoner som ikke lenger gir tilstrekkelig forretningsverdi. Migrasjons-
Retire
prosjekter avdekker ofte systemer med lavt bruksomfang eller høye kostnader relativt til bidraget de
gir.
(også kalt Revisit) innebærer å beholde applikasjonen i sitt eksisterende miljø. Strategien
Retain
brukes ofte på nylig oppgraderte systemer, applikasjoner med strenge Compliance-krav, eller systemer
| med komplekse | avhengigheter | som   | krever mer planlegging. |                      |
| ------------- | ------------- | ----- | ----------------------- | -------------------- |
|               |               | Figur | 2.7: De 7 R-ene: AWS    | Migreringsstrategier |
Risikomatrise
OvergangfraeteldreERP-system,somerkritiskforbedriftensdagligedrift,tilmodernecloud-arkitektur
medfører betydelig operasjonell, strategisk og teknisk risiko (Hustad & Solli-Sæther, 2020, s. 18). For
å strukturere denne usikkerheten benyttes ofte en klassisk risikomatrise, et anerkjent verktøy innen
| prosjektledelse | (Verzuh, | 2021). |     |     |
| --------------- | -------- | ------ | --- | --- |
En risikomatrise evaluerer potensielle uønskede hendelser (risikoer) basert på to dimensjoner:
32

| •   | Sannsynligheten |     | for at hendelsen | inntreffer. |
| --- | --------------- | --- | ---------------- | ----------- |
Sannsynlighet:
• Konsekvens: Konsekvensen hendelsen vil ha for bedriften dersom den inntreffer.
Gjennom å multiplisere disse faktorene fremkommer et samlet risikonivå, ofte uttrykt ved formelen:
|     |     | Risiko | = Sannsynlighet×Konsekvens |     |
| --- | --- | ------ | -------------------------- | --- |
Dette muliggjør en strukturert prioritering av forebyggende tiltak (mitigering) og beredskapsplaner
| (Verzuh, 2021, | s. 144). |     |     |     |
| -------------- | -------- | --- | --- | --- |
Teoretisk kan en slik risikomatrise med fordel kobles direkte mot strategiske migrasjonsrammeverk,
slik som Gartners og AWS’ 7R for cloud-migrering (Nem, 2024). Mens 7R-rammeverket kartlegger de
ulike handlingsalternativene (som Rehost, Refactor, eller Repurchase), tilfører risikomatrisen en metode
for å systematisk vurdere og tallfeste den spesifikke hvert av disse alternativene utgjør for
trusselen
driftsstabilitet og teknisk gjeld. Sammen utgjør disse rammeverkene et solid fundament for strukturerte
| risikoanalyser | av komplekse | IT-migreringer. |     |     |
| -------------- | ------------ | --------------- | --- | --- |
Figur2.8:Eteksempelpåklassiskrisikomatrise,derrisikoelementervurdereslangstoakser:sannsynlighet
| og konsekvens | (Universitetet | i Oslo, | 2017) |     |
| ------------- | -------------- | ------- | ----- | --- |
33

| 2.3.3    | Teoretisk   | rammeverk    | for          | strategianalysen |              |
| -------- | ----------- | ------------ | ------------ | ---------------- | ------------ |
| Porter’s | prinsipper: | Operasjonell | effektivitet |                  | vs. strategi |
Porter (2018) skiller fundamentalt mellom operasjonell effektivitet og strategi. Mens operasjonell
effektivitet handler om å utføre aktiviteter bedre og raskere enn rivalene, handler ekte strategi om å
| bevare | bedriftens | egenart gjennom | bevisste valg. |     |     |
| ------ | ---------- | --------------- | -------------- | --- | --- |
En essensiell del av operasjonell effektivitet er knyttet til bevegelsen mot produktivitetsfronten. Porter
(2018) definerer denne fronten som «summen av alle eksisterende beste praksiser på et gitt tidspunkt»,
med andre ord det maksimale en bedrift kan levere av verdi til en gitt kostnad ved bruk av beste
tilgjengelige teknologi, ferdigheter og ledelsesteknikker. Når selskaper implementerer ny teknologi og
forbedrer sin operasjonelle effektivitet, beveger de seg mot denne fronten (Porter, 2018, s. 3). Selv
om kontinuerlig forbedring er nødvendig, er det ifølge Porter farlig å la dette erstatte en reell strategi
| (Porter, | 2018, s. 5). |     |     |     |     |
| -------- | ------------ | --- | --- | --- | --- |
En ensidig jakt på operasjonell effektivitet fører til det han kaller (konkur-
Competitive convergence
ransemessig konvergens). Ettersom bedrifter driver med kontinuerlig benchmarking og outsourcer til
de samme effektive tredjepartene, begynner de å ligne mer og mer på hverandre. Konsekvensen er at
konkurransen blir redusert til et kappløp langs identiske stier som ingen kan vinne, noe som resulterer i
gjensidig destruktiv konkurranse og utmattelseskriger på pris. Videre påpeker Porter at når selskaper
når produktivitetsfronten, vil de oppleve avtagende avkastning på sine operasjonelle forbedringer. En
vesentlig utfordring er også fordelingen av gevinst. Den den absolutte effektiviteten i bransjen øker,
men gevinsten fra produktivitetsforbedringene blir ofte fanget opp av kunder (gjennom lavere priser)
og leverandører, fremfor å bli beholdt som økt lønnsomhet i bedriften (Porter, 2018, s. 5).
| Porters | prinsipper | for vellykket | strategi |     |     |
| ------- | ---------- | ------------- | -------- | --- | --- |
For å unngå den operative fellen, må bedrifter ifølge Porter (2018) etablere en strategi som følger tre
| sentrale | elementer: |     |     |     |     |
| -------- | ---------- | --- | --- | --- | --- |
• Strategi er skapelsen av en unik og verdifull posisjon som involverer
| Strategisk |     | posisjonering: |     |     |     |
| ---------- | --- | -------------- | --- | --- | --- |
et annet sett med aktiviteter. Essensen i strategisk posisjonering er å velge aktiviteter som er
forskjellige fra rivalenes. Hvis det samme settet med aktiviteter var best for å produsere alle
varianter, dekke alle behov og nå alle kunder, ville operasjonell effektivitet alene avgjort hvem som
gjorde det best. Posisjonering handler ikke bare om å finne en nisje; en posisjon kan være bred eller
smal. Uansett grunnlag – varianter, behov, tilgang eller en kombinasjon – krever posisjonering et
skreddersydd sett med aktiviteter fordi det alltid er en funksjon av forskjeller på tilbudssiden,
| altså | forskjeller | i aktiviteter |     |     |     |
| ----- | ----------- | ------------- | --- | --- | --- |
• Bevisste avveininger (Trade-offs): Strategisk posisjon er ikke bærekraftig med mindre det er
avveininger mot andre posisjoner. Avveininger (trade-offs) oppstår når aktiviteter er uforenlige, og
handler om hva bedriften skal gjøre for å forsterke sin posisjon. Ved å velge bort aktiviteter
ikke
som er inkompatible, kan bedriften skape en barriere for å gjøre det vanskelig for konkurrenter å
| kopiere | strategien | og samtidig | ikke svekke | egen | drift. |
| ------- | ---------- | ----------- | ----------- | ---- | ------ |
34

• Sammenheng mellom aktiviteter (Fit): Mens operasjonell effektivitet handler om å oppnå
fremragende resultater i individuelle aktiviteter eller funksjoner, handler strategi om å kombinere
aktiviteter og å skape sammenheng (fit) mellom et selskaps aktiviteter. Konkurransefortrinn
vokser ut av hele aktivitetssystemet, fordi det kommer fra måten aktivitetene samsvarer med (fit)
og forsterker hverandre. Strategisk sammenheng mellom mange aktiviteter er fundamentalt ikke
bare for konkurransefortrinn, men også for hvor bærekraftig dette fortrinnet er over tid.
Business Model Canvas
En forretningsmodell beskriver logikken bak hvordan en organisasjon skaper, leverer og fanger verdi
(Osterwalder mfl., 2015, s.14), og fungerer som en blåkopi for strategisk implementering. Rammeverket
Business Model Canvas (BMC) visualiserer denne logikken via sine 9 byggeklosser: verdiløftet, kundeseg-
menter, nøkkelaktiviteter, kanaler, kunderelasjoner, nøkkelpartnere, nøkkelressurser, inntektsstrømmer,
og kostnadsstruktur. En sentralt konsept med rammeverket er å skape et felles språk, slik at man kan
enkelt beskrive og endre forretningsmodellen for å skape nye strategiske alternativer (Osterwalder mfl.,
2015, s.15)
Den venstre siden omhandler den interne driften, som samlet er ansvarlig for verdiskapningen, og
den høyre siden viser hvordan bedriften gjennom kanaler og relasjoner leverer verdi til kundene. Som
illustrert i figur 2.9, er forretningsmodellens kjerne verdiløftet (Value proposition) (Osterwalder mfl.,
2015, s.16–17).
Figur 2.9: Business Model Canvas med de ni byggeklossene, (Osterwalder mfl., 2015, s.44)
35

| Strategy | pyramid |     |     |     |     |
| -------- | ------- | --- | --- | --- | --- |
For å iverksette strategiarbeidet og sikre samsvar mellom ambisjon og handling, utviklet McGuinness
(2025) strategipyramiden (Strategy pyramid). Hensikten med modellen var å bryte ned høytflyvende
visjoner til konkrete, målbare initiativer. Man kartlegger bedriften fra toppen ved å hente ut konkrete
mål, og nedover mot bunn, der man kartlegger de ressursene og tiltakene som faktisk kreves for å nå
målet.Nårmankartleggerfratopptilbunnavdekkermanenrødtrådmellomhvabedriftenoverordnede
mål og ambisjoner, og hvilke tiltak de iverksetter for å nå dem. På en slik måte kan man kartlegge om
| topp og bunn | er aligned | (samlet) | (McGuinness, | 2025). |     |
| ------------ | ---------- | -------- | ------------ | ------ | --- |
Pyramiden er også metodisk inndelt i tre nivåer som underbygger McGuinness’ hensikt om å forenkle
strategisk arbeid, samtidig som det besvarer de fundamentale spørsmål tilknyttet strategi:
1. Formål (Purpose): Besvarer spørsmålet hvorfor bedriften eksisterer.
2. Strategi (Strategy): Gir svar på hva bedriften må gjøre for å oppnå sitt formål.
3. (Execution): Belyser strategien iverksettes gjennom konkrete tiltak og målinger.
| Tiltak |     |             | hvordan  |                       |       |
| ------ | --- | ----------- | -------- | --------------------- | ----- |
|        |     | Figur 2.10: | Strategy | pyramid, (McGuinness, | 2025) |
GAP-analyse
Gap-analyse er et etablert rammeverk som brukes til å identifisere avstanden mellom en organisasjons
nåværende situasjon, deres AS IS-tilstand, og ønskede fremtidige situasjon, deres TO BE-tilstand
| (Bradford, | 2015, s. 48). |     |     |     |     |
| ---------- | ------------- | --- | --- | --- | --- |
Analysen kan anvendes på flere nivåer: Det strategiske gapet omhandler avstanden mellom langsiktige
36

ambisjoner og organisatoriske kapabiliteter, det operasjonelle gapet fokuserer på prosessforbedringer,
mens det teknologiske gapet refererer til avstanden mellom eksisterende infrastruktur og mulighetene
moderne cloud-baserte løsninger tilbyr. I konteksten av ERP-migrering kalles dette ofte en Fit/Gap-
analyse. Her representerer «fits» områder der standardløsningen dekker bedriftens behov, mens «gaps»
er mangler som må tettes gjennom tilpasninger. For vurdering av kostnader, fungerer gap-analysen som
et metodisk speil der to ulike teknologiske tilstander (for eksempel on-premise og cloud) settes opp mot
hverandre for å identifisere selve endringene i kostnadsbildet (Bradford, 2015, s. 110).
2.3.4 Teoretisk grunnlag for kostnadsfaktoranalyse
Total Cost of Ownership (TCO)
Gartner definerer TCO som the holistic view of costs across enterprise boundaries over time (Mieritz
& Kirwin, 2005, s. 3). Begrepet Total Cost of Ownership (TCO) ble etablert av Gartner i 1986 som
et svar på behovet for å identifisere et helhetlig kostnadsbilde, og å fange opp de reelle kostnadene
ved IT-investeringer som befinner seg utenom selve IT-budsjettet (Mieritz & Kirwin, 2005, s.3).
Datidens kostnadsmodeller, sentrert rundt datasenteret og IT-budsjettet, klarte ikke å fange opp
sluttbrukerkostnader som opplæring og nedetid. Gartners publiseringer, opprinnelig omtalt som Life
cycle cost of PCs, har siden den gang utviklet seg til dagens TCO-metodikk og blitt en anerkjent
bransjestandard (Mieritz & Kirwin, 2005, s. 3).
For å iverksette rammeverket kreves det at kostnader deles inn i målbare komponenter, der det primært
skilles mellom direkte og indirekte kostnader (Mieritz & Kirwin, 2005, s. 4). Mens de direkte kostnadene
kan spores til konkrete budsjettlinjer, som maskinvare og programvarelisenser, omfatter de indirekte
kostnadene mer diffuse faktorer som for eksempel brukerstøtte og nedetid. Innenfor ERP-litteraturen
videreføres denne todelingen av Bradford (2025, s. 87), som beskriver TCO som summen av samtlige
direkte og indirekte kostnader knyttet til en ERP-investering, fra implementering til løpende drift etter
lansering.
For en migreringsanalyse er dette skillet avgjørende: Mens en overgang til cloud ofte eliminerer tunge
direktekapitalutgifter(somserverkjøp),fangerTCO-rammeverketopphvordandettesamtidigendrerde
indirekte kostnadene, som redusert nedetid og endret opplæringsbehov. Uten dette helhetsperspektivet
over systemets levetid (Mieritz & Kirwin, 2005, s. 5), vil en ren budsjettsammenligning gi et ufullstendig
bilde av den reelle verdi til cloud.
CAPEX
Kapitalutgifter (CAPEX) defineres av Nishimura (2022) som investeringer tilknyttet anskaffelse, opp-
gradering eller vedlikehold av fysiske driftsmidler. Dette er langsiktige investeringer i infrastruktur som
ofte krever betydelig kapitalutlegg for å opprettholde bedriftens operative kapasitet. Et typisk eksempel
er utskifting av selskapets maskinvarepark; dersom bedriften opererer med en fast treårig livssyklus for
bærbare datamaskiner, vil disse gjenkjøpene klassifiseres som CAPEX.
37

OPEX
Driftskostnader OPEX er de løpende utgiftene et selskap pådrar seg gjennom sin daglige drift. For en IT-
avdeling innebærer dette typisk kostnader som programvarelisenser, internettabonnement, leasingavtaler
ogservicekontrakterforskrivere.ForbedriftermedlokalIT-infrastrukturinkludererdetteogsåstrømmen
som kreves for å drive og kjøle ned IT-infrastrukturen (Nishimura, 2022, s.19). Skiftet mellom CAPEX
og OPEX er et sentralt tema i migreringsanalyser, fordi de to driftsmodellene fordeler kostnadene på
fundamentalt ulike måter.
Økonomiske prinsipper ved systembytte
Dissegrunnleggendekostnadsbegrepene(TCO,OPEXogCAPEX)fårsærligrelevansvedetsystemskifte.
Enhverinvesteringietnyttforretningssystemmåforsvaresutfrahvilkepositiveeffektersomkanoppnås
og hvilke økonomiske gevinster som kan høstes (Christensen, 2021, s. 86). De følgende prinsippene
beskriver sentrale økonomiske mekanismer ved systembytte.
Tvunget valg
I enkelte situasjoner er det ikke meningsfylt å utvikle en komplett business case som grunnlag for
en investeringsbeslutning. De fleste forretningssystemer må betraktes som infrastrukturelle ressurser:
noe den ansatte, markedet eller kundene tar for gitt. Å investere i infrastruktur er ofte en nødvendig
inngangsbillett for å kunne operere i en bransje (Christensen, 2021, s. 95).
Dersom en bedrift benytter et forretningssystem som ikke lenger vedlikeholdes av leverandøren, tvinges
kunden til et systemskifte. Dette betegnes som et tvunget valg. I en slik situasjon kan analysen begrenses
til å sammenligne alternativenes samlede eierskapskost opp mot deres samlede kvalitet, det vil si
evnen til å dekke bedriftens behov på kort og lang sikt (Christensen, 2021, s. 95–96). En fullstendig
gevinstrealiseringsplan er ikke nødvendig, fordi gevinsten i praksis er å betrakte som billetten for å
forbli i markedet.
Byttekostnad
Ved et systemskifte defineres prosjektkostnaden som byttekostnad. Denne omfatter alle kostnader
forbundet med å få på plass den nye løsningen (Christensen, 2021, s. 96). Byttekostnaden representerer
det bedriften må investere for å redusere den årlige eierskapskostnaden, eller for å oppnå gevinster som
ikke lar seg realisere i den gamle plattformen.
En sentral utfordring er at byttekostnadene ved ERP-skifter ofte er høye, hvilket gjør det krevende å
få investeringen tilbakebetalt. Det er derfor ikke uvanlig at et ERP-bytte må forsvares både gjennom
lavere eierskapskost og gjennom gevinster som følger av økt digitalisering (Christensen, 2021, s. 96).
Situasjonen blir særlig utfordrende når den gamle løsningen har lav eierskapskostnad, ettersom et bytte
da kan resultere i et høyere årlig kostnadsnivå.
Effekt og gevinst
Et grunnleggende skille i økonomisk analyse av systembytte går mellom effekt og gevinst (Christensen,
2021, s. 86–89). En effekt er verdinøytral: den kan være positiv eller negativ, kvalitativ eller kvantitativ.
En forbedret responstid er et eksempel på en kvantitativ positiv effekt, mens en mer tidkrevende
38

funksjon i det nye systemet er en kvantitativ negativ effekt. En er derimot alltid kvantitativ og
gevinst
kommertiluttrykkibedriftensregnskap.Deteringenautomatisksammenhengmellomeffektoggevinst.
Slik det kreves tiltak for å utløse positive effekter, kreves det ytterligere tiltak for å realisere gevinster
(Christensen, 2021, s. 87). Frigjort tid hos en ansatt er for eksempel en kvantitativ effekt, men gevinst
oppnås først når ledelsen beslutter å fjerne en tilsvarende ressursmengde, enten ved nedbemanning eller
| ved å utsette | en planlagt | ansettelse. |     |     |
| ------------- | ----------- | ----------- | --- | --- |
Det er også en tidsforsinkelse mellom oppnådd effekt og realisert gevinst. Effektrealisering skjer typisk i
løpet av de første to driftsårene etter oppstart, mens har sitt tyngdepunkt ett til to
gevinstrealisering
| år senere | (Christensen, | 2021, | s. 88). |     |
| --------- | ------------- | ----- | ------- | --- |
Systemregnskap
Før en anskaffelsesprosess bør bedriften ha kartlagt de samlede drifts- og forvaltningskostnadene for
løsningen som eventuelt skal erstattes. Dette betegnes som et systemregnskap (Christensen, 2021, s. 97).
Et systemregnskap synliggjør når et systemskifte bør gjennomføres, og består av følgende poster:
• Ekstern vedlikeholdsavgift på kjøpte lisenser (eventuelt leiekostnad for SaaS-tjenester)
| • Ekstern | driftskostnad |     |     |     |
| --------- | ------------- | --- | --- | --- |
| • Ekstern | brukerstøtte  |     |     |     |
• Ekstern konsulentbistand til løpende utvikling og justering av løsningsoppsett
| • Intern | forvaltningskost |     | (selvkost | på interne timer) |
| -------- | ---------------- | --- | --------- | ----------------- |
Systemregnskapet gir et faktabasert grunnlag for å vurdere hvordan kostnadsstrukturen endres ved
overgang til et nytt system. Uten et slikt regnskap risikerer man å basere beslutningen på generelle
TCO-estimater som ikke reflekterer virksomhetens faktiske kostnadsbilde (Christensen, 2021, s. 97).
| Kostnadspåslag: | usikkerhet |     | og risiko |     |
| --------------- | ---------- | --- | --------- | --- |
Alle estimater, både kostnadsestimater og gevinstestimater, er beheftet med usikkerhet. I tillegg er
ethvertdigitaliseringsprosjektutsattforrisikoiformavuventedenegativehendelsersliksomteknologiske
ellerorganisatoriskehendelser,bådeiprosjektfasenogiforvaltningsfasen.(Christensen,2021,s.100–101).
I estimeringsteorien skilles det mellom to typer påslag (Christensen, 2021, s. 100–101):
Allowance («known unknown»): Påslag for statistisk usikkerhet i estimatene innenfor de avtalte
prosjektrammene. Dette handler om usikkerhet knyttet til oppgavene som må løses for å realisere
prosjektet.
Contingency («unknown unknown»): Påslag for uforutsette hendelser som ikke lot seg forutse på
estimeringstidspunktet. Dette kan være endringer i prosjektets avtalte rammer, eller risiko knyttet
| til markedet, | teknologien |     | eller organisasjonen. |     |
| ------------- | ----------- | --- | --------------------- | --- |
39

| 2.3.5 | Rammeverk | for beslutningsgrunnlag |     |
| ----- | --------- | ----------------------- | --- |
Benchmarking er en systematisk og kontinuerlig prosess for å måle og sammenligne en organisasjons
prosesser, produkter eller tjenester mot en anerkjent standard, eller direkte mot konkur-
best practice
rerende alternativer. Hensikten er å identifisere kvalitetsgap og etablere et grunnlag for å utarbeide
handlingsplaner som gjør at organisasjonen kan møte eller overgå konkurrentene (Bradford, 2015, s. 55).
Innen IT-strategi og systemvalg benyttes benchmarking ofte for å evaluere konkurrerende teknologier
eller driftsmodeller opp mot definerte kriterier, slik som ytelse, sikkerhet, skalerbarhet og kostnad
(Bonthu,2025).Idenpraktiskeutvelgelsesfasenoperasjonaliseresgjernedennebenchmarkingengjennom
et (Bradford, 2025, s. 98–99). Ved å tildele de ulike alternativene en formell score
| weighted | score sheet |     |     |
| -------- | ----------- | --- | --- |
basert på forhåndsdefinerte kriterier, reduseres kompleksiteten i beslutningsgrunnlaget, og valget
| forankres | i objektive data | fremfor subjektive | preferanser. |
| --------- | ---------------- | ------------------ | ------------ |
40

3 Metode
| 3.1 | Introduksjon |     |     |     |
| --- | ------------ | --- | --- | --- |
Dette kapittelet redegjør for prosjektets metodikk og begrunnelsene bak dem. Det er tre hovedkategorier
| metodikk | benyttet: |     |     |     |
| -------- | --------- | --- | --- | --- |
Forskningsmetodikk (3.2) omhandler de metoder brukt for å samle inn data og kildevurderinger
| som legger | grunnlaget | for prosjektets | innledning | og teorikapittel. |
| ---------- | ---------- | --------------- | ---------- | ----------------- |
Leveransemetodikk (3.3) beskriver de metoder brukt for å produsere de ulike leveransene som skal
| svare på | problemstillingen. |     |     |     |
| -------- | ------------------ | --- | --- | --- |
(3.4)omhandlerdemetoderbruktforprosjektledelseavoppgaven.Herpresenteres
Arbeidsmetodikk
engjennomgangavmetodikkinnenprosjekt-ogrisikostyring,verktøyogkvalitetssikring,ogbegrunnelser
| for hvorfor | de ulike | metodene er benyttet. |     |     |
| ----------- | -------- | --------------------- | --- | --- |
41

| 3.2 Forskningsmetodikk |     |     |     |     |     |     |
| ---------------------- | --- | --- | --- | --- | --- | --- |
Analysene i prosjektet gjennomføres kvalitativt ved hjelp av intervjuer, dokumentanalyse og littera-
turgjennomgang. Forskningsarbeidet følger en deduktiv tilnærming, hvor innsamlet data benyttes i
| analysearbeidet | og diskuteres | mot eksisterende | teori. |     |     |     |
| --------------- | ------------- | ---------------- | ------ | --- | --- | --- |
Denne seksjonen presenterer forskningsmetodikken, med følgende inndeling:
| • PRISMA-Src       | (3.2.1) |     |     |     |     |     |
| ------------------ | ------- | --- | --- | --- | --- | --- |
| • PCC (3.2.2)      |         |     |     |     |     |     |
| • Litteratursøk    | (3.2.3) |     |     |     |     |     |
| • CRAAP            | (3.2.4) |     |     |     |     |     |
| • Intervjumetodikk | (3.2.5) |     |     |     |     |     |
| 3.2.1 PRISMA-ScR   |         |     |     |     |     |     |
Forskningstilnærmingen er operasjonalisert i to spor. Mens forskningsspørsmål 2 og forskningsspørsmål
3 følger metodikken, er forskningsspørsmål 1 behandlet gjennom en forenklet littera-
PRISMA-ScR
turgjennomgang. Valget om å ikke anvende PRISMA-ScR på forskningsspørsmål 1 skyldes behovet
for å prioritere prosjektets tidsressurser mot kjerneanalysen. Dette sikrer at oppgavens hovedfunn er
forankret i en systematikk, mens forskningsspørsmål 1 fungerer som et støttende fundament basert på
| etablert bransjekunnskap. |     |     |     |     |     |     |
| ------------------------- | --- | --- | --- | --- | --- | --- |
PRISMA-ScR ble spesifikt valgt fremfor andre rammeverk ettersom gruppen identifiserte oppgavens
behov for å samle en rekke data fra et bredt spekter av kilder. Oppgavens tematikk er i rask utvikling,
noe som gjør at data blir hyppig publisert, og ikke alltid gjennom fagfellesvurderte kanaler, som gir
et behov for å kunne vurdere grålitteraturkilder. PRISMA er et anerkjent rammeverk for akademiske
scoping reviews, og med scr utvidelsen gir det rom for å treffe oppgavens behov. Andre rammeverk
som ble vurdert var; Scoping, og Review. PRISMA-ScR ble til slutt utvalgt
|     | JBI | SALSA | Integrative |     |     |     |
| --- | --- | ----- | ----------- | --- | --- | --- |
for sin fleksibilitet i hvilke kilde den kan inkorporere, og balansen mellom modenhet og moderne
tankegang i motsetning til eldre rammeverk.Siden metoden er svært tid- og ressurskrevende, var det
ikke praktisk mulig å gjennomføre en full PRISMA-ScR-prosess for alle forskningsspørsmål. For å se
| hele PRISMA-SrC-sjekklisten |     | se vedlegg | A.6. |     |     |     |
| --------------------------- | --- | ---------- | ---- | --- | --- | --- |
| 3.2.2 Formål:               | PCC |            |      |     |     |     |
For å strukturere litteratursøket og sikre at kildene besvarer oppgavens problemstilling, er forsk-
ningsspørsmålene operasjonalisert gjennom et PCC (Population Concept Context)-rammeverk. Dette
rammeverket definerer de overordnede kriteriene for hvilke kilder som anses som relevante. PCC ble
utvalgt som beste alternativ fremfor rammeverkene PICO (population,
|     |     |     |     | intervention, | comparison, | out- |
| --- | --- | --- | --- | ------------- | ----------- | ---- |
come) og CIMO (context,intervention,mechanism,outcome). PCC skiller seg ut ved at den har en mer
fleksibel oppbygning, som fokuserer mer på kvantitativ data (PICO), eller fokuserer seg inn på en
42

| spesifikk tematikk | (CIMO | inn mot organisasjonsteori). |                |                    |           |        |
| ------------------ | ----- | ---------------------------- | -------------- | ------------------ | --------- | ------ |
|                    |       | Europris,                    | med referanser | til sammenlignbare | Bedrifter | i sam- |
Population
me situasjon
Concept Migrering av ERP-systemer fra on premise til cloud, spesifi-
|     |     | sert til Infor | M3  |     |     |     |
| --- | --- | -------------- | --- | --- | --- | --- |
Context Strategiske beslutningsbilde innen norsk detaljhandel,
|     |     | 2020–2026, | med vekt         | på kostnader, | risiko, gevinst, | vendor |
| --- | --- | ---------- | ---------------- | ------------- | ---------------- | ------ |
|     |     | lock-in og | industritrender. |               |                  |        |
Tabell 3.1: Population–Concept–Context (PCC) rammeverk for problemstillingen
Protokoll
Etter at PRISMA-ScR ble valgt som rammeverk, utarbeidet prosjektgruppen en intern kontroll.
Protokollen definerer oppgavens målsetting, inklusjonskriterier (tabell 3.2), søkestrategi (tabell ??) og
metode for datakartlegging (tabell 3.2.3). Selv om prosessen ikke ble formelt forhåndsregistrert før selve
scoping reviewet startet, er protokollen i sin helhet beskrevet nedenfor.
43

Inklusjonskriterier
|           |             | Tabell 3.2: | Inklusjonskriterier |             |     |     |     |
| --------- | ----------- | ----------- | ------------------- | ----------- | --- | --- | --- |
| KRITERIUM | BESKRIVELSE |             |                     | BEGRUNNELSE |     |     |     |
Tidsperiode 1996–2026, med hovedvekt på 2020– Hovedvekten legges på teknologiske kil-
|     | 2026 |     |     | der og           | industrirapporter | fra            | de siste  |
| --- | ---- | --- | --- | ---------------- | ----------------- | -------------- | --------- |
|     |      |     |     | fem årene,       | da cloud-markedet |                | er i rask |
|     |      |     |     | endring.         | Etablerte         | strategiske    | ramme-    |
|     |      |     |     | verk (f.eks.     | Porter            | 1996/2018)     | og me-    |
|     |      |     |     | todiske          | standardverk      | (f.eks.        | Bradford  |
|     |      |     |     | 2015) aksepteres | i                 | eldre utgaver, | da de-    |
|     |      |     |     | res teoretiske   | gyldighet         | ikke           | svekkes   |
over tid.
Språk Norsk og engelsk Norsk dekker bedriftsinterne kilder og
|     |     |     |     | den norske     | casen;                  | engelsk dekker | den |
| --- | --- | --- | --- | -------------- | ----------------------- | -------------- | --- |
|     |     |     |     | internasjonale | forskningslitteraturen. |                |     |
Kildetyper Fagfellevurderte artikler, semistruktu- Fagfeltet spenner over akademisk forsk-
rerte intervjuer med nøkkelpersonell, ning og praksisnær innsikt. Et bredt
industrirapporter fra anerkjente ana- kildegrunnlag sikrer at både teoretisk
lysebyråer, tekniske rapporter, bedrif- dybde og operasjonell relevans ivaretas
|     | tens offentlige               | dokumenter | (årsrappor- |     |     |     |     |
| --- | ----------------------------- | ---------- | ----------- | --- | --- | --- | --- |
|     | ter), leverandørdokumentasjon |            | og grå-     |     |     |     |     |
litteratur
Tematisk relevans ERP-systemer, cloud-migrering, on- Knyttet direkte til problemstillingen
|     | premise | drift, IT-arkitektur, | TCO for | og PCC-rammeverket. |     |     |     |
| --- | ------- | --------------------- | ------- | ------------------- | --- | --- | --- |
cloud-tjenester
Kontekst Detaljhandel, systemintegrasjon, mi- Sikrer relevans for Europris’ strategis-
|     | grering |     |     | ke situasjon | som en    | stor detaljhandels- |     |
| --- | ------- | --- | --- | ------------ | --------- | ------------------- | --- |
|     |         |     |     | aktør med    | komplekst | integrasjonsland-   |     |
skap.
Studiedesign Kvalitative studier, casestudier, tek- En scoping review inkluderer et bredt
niske analyser, whitepapers, meta- spekter av studiedesign for å kartlegge
|     | analyser | og bransjerapporter |     | kunnskapslandskapet |     | helhetlig. |     |
| --- | -------- | ------------------- | --- | ------------------- | --- | ---------- | --- |
44

Eksklusjonskriterier
|           |     |             | Tabell | 3.3: Eksklusjonskriterier |     |             |     |
| --------- | --- | ----------- | ------ | ------------------------- | --- | ----------- | --- |
| KRITERIUM |     | BESKRIVELSE |        |                           |     | BEGRUNNELSE |     |
Skala Studier som utelukkende fokuserer på Små virksomheter har ikke samme
små bedrifter (under 50 ansatte) ERP-kompleksitet, integrasjonsdybde
eller skalautfordringer som Europris.
Sektor Kilder fra sektorer med vesentlig av- Sikrer at funnene er overførbare til de-
vikende regulatoriske krav eller logis- taljhandelens konkurranse- og drifts-
|     |     | tikkbehov | (f.eks. | helsevesen, | forsvar) | vilkår. |     |
| --- | --- | --------- | ------- | ----------- | -------- | ------- | --- |
Irrelevant tematikk Studier som ikke omhandler ERP- Sikrer tematisk fokus mot problemstil-
|     |     | migrering, | cloud-transformasjon |               | eller | lingens | kjerne. |
| --- | --- | ---------- | -------------------- | ------------- | ----- | ------- | ------- |
|     |     | tilhørende | strategiske          | implikasjoner |       |         |         |
Teknisk irrelevans Studier som utelukkende omhandler Sikrer relevans for store, integrerte
enkeltmoduler uten tilknytning til ERP-økosystemer og komplekse cloud-
|     |     | ERP-migrering, |      | eller ren            | maskinvare- | transformasjoner. |     |
| --- | --- | -------------- | ---- | -------------------- | ----------- | ----------------- | --- |
|     |     | arkitektur     | uten | applikasjonskontekst |             |                   |     |
Duplikater Dupliserte publikasjoner identifisert Standard PRISMA-krav for å unngå
|     |     | på  | tvers av databaser |     |     | dobbelttelling | i syntesen. |
| --- | --- | --- | ------------------ | --- | --- | -------------- | ----------- |
Kommersiell bias Kilder fra leverandører som ikke lar Sikrer at kommersielt motiverte på-
seg triangulere mot uavhengige funn stander ikke uforholdsmessig påvirker
konklusjonene.
| Informasjonskilder |     | og  | databaser |     |     |     |     |
| ------------------ | --- | --- | --------- | --- | --- | --- | --- |
For å gjennomføre litteratursøk som oppfyller inklusjons- og eksklusjonskriterier, ble det utført syste-
matisk og manuelle søk. Hovedsøket ble gjennomført i perioden januar 2026 til april 2026, og det siste
| søk på tvers | av alle | databaser | ble utført | den 15 | mai 2026 |     |     |
| ------------ | ------- | --------- | ---------- | ------ | -------- | --- | --- |
Følgende databaser og søkemotorer ble benyttet for å identifisere relevante publikasjoner:
• Google Scholar: Valgt på grunn av sin omfattende, tverrfaglige dekning. Siteringsrangerings-
funksjonen ble brukt for å identifisere sentrale, høyt siterte studier innen feltet.
• Inkludert for sin omfattende indeksering av fagfellevurderte tidsskrifter innen informa-
Scopus:
sjonssystemer og IT-strategi, og for avansert søkefiltrering med boolske operatorer.
• IEEE Xplore Digital Library:Inkludertforåsikreteknologiskdybdeogtilgangtilspesialiserte,
| fagfellevurderte |     | studier | innen | cloud-teknologi | og IT-arkitektur. |     |     |
| ---------------- | --- | ------- | ----- | --------------- | ----------------- | --- | --- |
• Oria (Universitetsbiblioteket): Benyttet for institusjonell tilgang til vitenskapelige tidsskrifter,
pensumlitteratur og norske masteravhandlinger innen organisasjon og IT-strategi.
• Anvendt som en åpen kilde for å fange opp nyere forskning, og
ResearchGate: preprints
prosjektrapporter. Dette muliggjorde identifisering av ferskere data (grålitteratur) i et fagfelt med
45

høy utviklingstakt, hvor relevant innsikt ikke nødvendigvis har rukket å gjennomgå fullstendig
fagfellevurdering.
• Google Books: Benyttet som et supplerende søkeverktøy for å identifisere og lokalisere digitale
utgaver av sentrale faglitterære verk og grunnbøker. Dette var særlig viktig for å innhente
etablert kjerneteori innen migreringsstrategi (bl.a. Gregor Hohpe) og dyptgående kunnskap om
ERP-systemer, som ofte krever et bredere format enn det vitenskapelige artikler isolert sett tilbyr.
Supplerende søk og grålitteratur
Det akademiske litteratursøket ble supplert med manuelle søk for å minimere risikoen for akademisk
bias og fange opp kommersielle og strategiske hensyn ved cloud-migrering. Ved å inkludere innsikt fra
ledende industri- og analyseselskaper, som for eksempel Gartner og Panorama Consulting Group, fikk
prosjektgruppen tilgang til blant annet bransjerelaterte kostnadsoverskridelser og rammeverk som Total
Cost of Ownership (TCO)-analyser.
3.2.3 Litteratursøk
Søkestrategi
Gitt at rammeverket tilrettelegger for bruk av grålitteratur (som beskrevet i kapittel 3.2.1), ble
triangulering inkludert som et sentralt metodisk grep i litteratursøket. Siden tilgangen på interne
detaljdokumenter fra oppdragsgiver er begrenset (se avgrensninger 1.8), er oppgaven avhengig av et
bredt, eksternt kildegrunnlag. For å sikre validitet og pålitelighet, fungerer trianguleringen som en
nødvendig sikring mot bias der avsender kan ha egeninteresse av å underbygge en bestemt vinkel.
Søkeord
Følgende søkeord og begreper ble valgt ut basert på sin relevans for problemstillingen. Her er de samlet
og inndelt inn i kategorier:
• Teknologi: Cloud migration, Cloud adoption, On-premise to cloud, ERP system, Enterprise
Resource Planning, ERP
• Strategi: Migration strategy, Migration framework, Strategy, Business model.
• Migreringsrisiko: Vendor lock-in, pitfalls, ERP-failure, migration risk, risk, ERP risk.
• Økonomi: TCO (Total Cost of Ownership), Cost changes migration, CAPEX, OPEX
Søkestrenger
Tabell 3.4 viser et eksempel over noen søkestrenger som ble benyttet i de ulike databasene, samt de
mest relevante kildene som ble identifisert for den videre analysen.
46

|          |         |            | Tabell 3.4:     | Oversikt | over systematiske | søk i | databaser.     |               |          |
| -------- | ------- | ---------- | --------------- | -------- | ----------------- | ----- | -------------- | ------------- | -------- |
| Database |         | Søkestreng |                 | / Logikk |                   |       | Sentrale       | funn (Utvalg) |          |
| Google   | Scholar |            |                 |          |                   |       | Measuring      | the Business  | Value of |
|          |         | erp        | cloud migration | tco"     |                   |       | Infrastructure | Migration     | to the   |
|          |         |            |                 |          |                   |       | Cloud (Rosati  | & Lynn)       |          |
Scopus TITLE-ABS-KEY(("cloudERP"ORERPmigration") Challenges in the Establishment
|     |     | AND | ( pitfalls | OR challenges | ) ) |     | of Cloud ERP | Systems |     |
| --- | --- | --- | ---------- | ------------- | --- | --- | ------------ | ------- | --- |
ResearchGate ERP cloud OR cloud migration AND (pitfalls OR chal- Top 7 pitfalls to avoid during
|           |     | lenge)     |     |              |     |     | cloud migrations |     |     |
| --------- | --- | ---------- | --- | ------------ | --- | --- | ---------------- | --- | --- |
| Utvikling | og  | evaluering | av  | søkestrategi |     |     |                  |     |     |
Søkestrategien ble utviklet og utført i fellesskap av gruppen i perioden januar 2026 til mai 2026. Det
ble ikke benyttet en ekstern person, og søkestrategien har ikke gjennomgått en formell fagfellevurdering
etter PRESS-sjekklisten (Peer Strategies). Strategien ble i stedet iterativt
|     |     |     |     | Review of Electronic | Search |     |     |     |     |
| --- | --- | --- | --- | -------------------- | ------ | --- | --- | --- | --- |
testet og justert gjennom testsøk for å sikre balanse mellom spesifisitet og sensitivitet i trefflistene. Det
siste oppdateringssøket på tvers av de elektroniske databasene ble utført den 15 mai 2026.
Kildeutvelgelse
Etter det innledende søket ble samtlige sammendrag (abstracts) gjennomlest og vurdert for relevans
av et flertall i prosjektgruppen. Endelig inkludering av en kilde forutsatte enighet, ved uenighet ble
kilden ekskludert. For grålitteratur ble det innført et ekstra kvalitetssikringsledd. Dersom en slik kilde
ble ansett som relevant, ble det foretatt et nytt, målrettet søk for å finne uavhengig støttelitteratur.
Kunne ikke funnene underbygges av andre kilder, ble grålitteraturen enten forkastet eller inkludert
| under strenge |     | krav til | triangulering. |     |     |     |     |     |     |
| ------------- | --- | -------- | -------------- | --- | --- | --- | --- | --- | --- |
Utvelgelsesprosessenavinkludertekilderblegjennomførtienstrukturertogtransparentflertrinnsfasefor
åsikreetterrettelighetogminimererisikoenforseleksjonsbias.Seleksjonsprosessenfulgteenstandardisert
to-stegs screeningstrategi: først en vurdering basert på tittel og sammendrag (abstrakt), etterfulgt av
| en grundig | fulltekstlesing |     | av potensielt | relevante | artikler.            |             |     |     |     |
| ---------- | --------------- | --- | ------------- | --------- | -------------------- | ----------- | --- | --- | --- |
|            |                 |     |               | Tabell    | 3.5: Kildeutvelgelse |             |     |     |     |
| Kriterie   |                 |     | Beskrivelse   |           |                      | Begrunnelse |     |     |     |
Relevansvurdering Først tittel og abstrakt, deretter full- standard to stegs screening strategi i
|        |           |     | tekst   |          |     | scoping    | reviews         |     |     |
| ------ | --------- | --- | ------- | -------- | --- | ---------- | --------------- | --- | --- |
| Antall | vurdering |     | Minst 2 | personer |     | PRISMA-ScR | transparenskrav |     |     |
Konfliktløsning Uenigheter løst gjennom diskusjoner PRISMA-ScR transparenskrav
|             |     |                 | og avsluttende | konsensus |     |     |     |     |     |
| ----------- | --- | --------------- | -------------- | --------- | --- | --- | --- | --- | --- |
| Kalibrering | og  | standardisering |                |           |     |     |     |     |     |
Foråstandardisereutvelgelsenbledetutvikletetdigitaltvurderingsskjemabasertpåstudietsinklusjons-
47

og eksklusjonskriterier. Før den reelle screeningen startet, ble det gjennomført en kalibreringsøvelse
hvor gruppen uavhengig av hverandre testet skjemaet på et tilfeldig utvalg av ti titler og abstrakter og
tre fulltekstartikler. Målet med denne øvelsen var å samkjøre forståelsen av kriteriene, spesielt opp mot
| skillet mellom   | akademisk | litteratur            | og grålitteraturrapporter. |     |     |     |
| ---------------- | --------- | --------------------- | -------------------------- | --- | --- | --- |
| Screeningprosess |           | og konflikthåndtering |                            |     |     |     |
Hovedscreeningenbleutførtifellesskap,derethvertabstraktogtilknyttetfulltekstblevurdertuavhengig
av minst to personer for å ivareta kravene til gjennomsiktighet i prisma scoping review. Endelig
inkludering krevde full konsensus av alle i gruppen. Ved eventuelle uenigheter eller ulik tolkning av en
kildes relevans, ble konflikten løst gjennom felles diskusjoner og iterativ gjennomgang av kildeteksten
| inntil konsensus | ble        | oppnådd.         |     |     |     |     |
| ---------------- | ---------- | ---------------- | --- | --- | --- | --- |
| Spesifikk        | håndtering | av grålitteratur |     |     |     |     |
Gitt fagfeltets høye utviklingshastighet ble det satt ett fokus på evaluering av grålitteratur. Dersom en
grålitteraturkilde (eksempelvis en industrirapport eller et preprint) ble vurdert som faglig relevant, ble
prosessen utvidet med et triangulerende søk etter sekundære eller støttende kilder som kunne verifisere
dataene. Hvis uavhengig verifikasjon eller tilstrekkelig datagrunnlag for triangulering ikke kunne bli
| funnet, | ble kilden | ekskludert for | å opprettholde | studiets validitet. |     |     |
| ------- | ---------- | -------------- | -------------- | ------------------- | --- | --- |
En skjematisk oversikt over de metodiske prinsippene og begrunnelsene som definerte screeningprosessen
| er sammenstilt | i tabell | 3.6. |     |     |     |     |
| -------------- | -------- | ---- | --- | --- | --- | --- |
Tabell 3.6: Metodiske prinsipper for screeningprosessen (PRISMA-ScR Element 9)
Kriterie Metodisk beskrivelse Faglig begrunnelse (PRISMA-ScR)
Relevansvurdering To-trinns vurdering: Først tittel og abs- Standard screeningstrategi i scoping re-
trakt, etterfulgt av fulltekstanalyse. viewsforeffektivelimineringavirrelevante
studier.
Antall vurderere Duplisert screening utført uavhengig av Reduserer personlig bias og oppfyller
|     |     | minst to forskere. |     |     | PRISMA-ScR-kravet | om transparens. |
| --- | --- | ------------------ | --- | --- | ----------------- | --------------- |
Konfliktløsning Uenigheter løst gjennom intern diskusjon Sikrer en enhetlig tolkning av kildegrunn-
|     |     | og avsluttende | konsensus. |     | laget uten behov | for tredjepart. |
| --- | --- | -------------- | ---------- | --- | ---------------- | --------------- |
Datakartlegging
For å strukturere og utarbeide informasjonen fra de inkluderte kildene, ble det utviklet et standardisert
datakartleggingsskjema (data charting form) i Overleaf (Latex). Før datakartleggingen ble gjort,
gjennomførte prosjektgruppen en runde kalibrering der to utvalgte artikler ble kartlagt i fellesskap for å
| sikre en | koordinert | registreringspraksis. |     |     |     |     |
| -------- | ---------- | --------------------- | --- | --- | --- | --- |
Arbeidsflyten for datakartlegging fulgte følgende modell for kvalitetssikring:
1. Datauthenting: Et gruppemedlem leste kilden og hentet ut relevante datapunkter til et delt
prosjektdokument.
2. Verifisering: En annen person i gruppen fungerte som kontrollør. Denne personen verifiserte
48

datapunktet opp mot kildematerialet, kontrollerte sidetall og sjekket at datapunktet var relevant
|     | for utvalgte | analyser. |     |     |     |     |     |     |     |     |     |     |
| --- | ------------ | --------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
3. Iterativ kontroll: Eventuelle avvik eller uklarheter ble kommentert i dokumentet. Originalfor-
|     | fatteren | reviderte | arbeidet |     | basert på tilbakemeldingene. |     |     |     |     |     |     |     |
| --- | -------- | --------- | -------- | --- | ---------------------------- | --- | --- | --- | --- | --- | --- | --- |
4. Enighet:Prosessenfortsatteiflererunderinntildeltagerneoppnåddeenighetomatdatauttrekket
|     | var nøyaktig | og  | representativt |     | for kilden. |     |     |     |     |     |     |     |
| --- | ------------ | --- | -------------- | --- | ----------- | --- | --- | --- | --- | --- | --- | --- |
Dataelementer
For hver kilde ble det søkt etter spesifikke variabler utformet for å besvare studiets forskningsspørsmål.
Variablene omfatter en kombinasjon av kvalitative observasjoner og kvantitative økonomiske/tekniske
| metrikker | knyttet | til           | migrering. |     |     |     |     |     |     |     |     |     |
| --------- | ------- | ------------- | ---------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Metodiske |         | forenklinger: |            |     |     |     |     |     |     |     |     |     |
Under datakartleggingen ble det gjort noen forenklinger for å muliggjøre en meningsfull utvikling av
kildegrunnlaget:
• Ved uttrekk av kvantitative kostnadsdata (f.eks TCO og migreringsut-
|     | Valutakurs | og  | inflasjon: |     |     |     |     |     |     |     |     |     |
| --- | ---------- | --- | ---------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
gifter) ble det antatt at de relative økonomiske forholdene og prosentvise besparelsene rapportert
i primærkildene er overførbare på tvers av tidsperioden, uten at det ble foretatt eksplisitte
|     | justeringer   | for | inflasjon               | eller | valutasvingninger. |     |            |                        |     |     |               |     |
| --- | ------------- | --- | ----------------------- | ----- | ------------------ | --- | ---------- | ---------------------- | --- | --- | ------------- | --- |
|     | •             |     |                         |       |                    | Det | ble antatt | at migreringsbarrierer |     |     | og økonomiske |     |
|     | Likeverdighet |     | i virksomhetsstørrelse: |       |                    |     |            |                        |     |     |               |     |
drivere identifisert i generelle studier av større virksomheter har overførbar verdi til storskala
retail-infrastruktur, med mindre kildematerialet eksplisitt pekte til det motsatte.
|     | •          |     |             |     |             | For | å samle | data | ble tekniske | begreper | forenklet | på  |
| --- | ---------- | --- | ----------- | --- | ----------- | --- | ------- | ---- | ------------ | -------- | --------- | --- |
|     | Forenkling | av  | teknologisk |     | arkitektur: |     |         |      |              |          |           |     |
overordnet nivå. Ulike nyanser av cloud-arkitekturer ble under den initielle kartleggingen forenklet
til kategorien "cloud-løsningerdersom kilden manglet tilstrekkelig arkitektonisk dybde.
Tabell 3.7 viser et eksempel på hvordan datapunkter ble systematisert av prosjektgruppen. For hvert
datapunkt ble det hentet ut følgende data for hvert datapunkt: Kilde, årstall, kategori, migrasjons-
| type/kontekst, |     | datapunkt |        | og dimensjon. |                     |      |                |     |       |     |           |     |
| -------------- | --- | --------- | ------ | ------------- | ------------------- | ---- | -------------- | --- | ----- | --- | --------- | --- |
|                |     |           | Tabell | 3.7: Mal      | for datakartlegging |      | og ekstraksjon |     | (Item | 11) |           |     |
| Source         |     | Year      |        | Category      | Migration           | Con- | Metric         |     | Data  |     | Dimension |     |
|                |     |           |        |               | text                |      |                |     | Point |     |           |     |
Kildeeksempel 2024 Academic Cloud ERP Adop- TCO 15% save Economic
tion
| Definisjon |     | av variabler: |     |     |     |     |     |     |     |     |     |     |
| ---------- | --- | ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
For å sikre konsistent registrering av datapunkter ble variablene definert og avgrenset som følger:
49

| •           | Angir         | forfatter(e) | og publiseringsår |      |     |     |     |
| ----------- | ------------- | ------------ | ----------------- | ---- | --- | --- | --- |
| Source      | og Year:      |              |                   |      |     |     |     |
| • Category: | Klassifiserer | kilden på    | overordnet        | nivå |     |     |     |
• Migration Context: Beskriver den spesifikke kontekstuelle rammen for kilden
| •      |                | Angir | hva som måles | kategorisk | (f.eks. TCO, | costs,    |        |
| ------ | -------------- | ----- | ------------- | ---------- | ------------ | --------- | ------ |
| Metric | og Data Point: |       |               |            |              | switching | vendor |
lock-in eller oppetid) satt sammen med det kvalitative eller kvantitative funnet
• Kobling direkte opp mot studiets overordnede forskningsspørsmål, kategorisert i tre
Dimension:
kjerneområder: Teknisk (forskningsspørsmål 1), Strategisk (forskningsspørsmål 2) eller Økonomisk
| (forskningsspørsmål   | 3). |       |     |     |     |     |     |
| --------------------- | --- | ----- | --- | --- | --- | --- | --- |
| 3.2.4 Kildevurdering: |     | CRAAP |     |     |     |     |     |
For å sikre kvaliteten og påliteligheten til datagrunnlaget, ble det gjennomført en systematisk kvalitets-
vurdering av kildene basert på CRAAP-rammeverket (Blakeslee, 2004). Dette rammeverket ble valgt
fremfor alternativer som CASP, ettersom CRAAP er særlig velegnet for å kritisk vurdere grålitteratur
og nettbaserte kilder. Fordi prosjektet i utstrakt grad støtter seg på slike kilder for å kompensere for
mangelfulle interne data fra oppdragsgiver, ble CRAAP ansett som det mest hensiktsmessige verktøyet.
Rammeverket består av fem evalueringskriterier (Meriam Library, California State University, Chico,
2010):
| •   | (Aktualitet) |     |     |     |     |     |     |
| --- | ------------ | --- | --- | --- | --- | --- | --- |
Currency
| • Relevance | (Relevans)  |     |     |     |     |     |     |
| ----------- | ----------- | --- | --- | --- | --- | --- | --- |
| •           | (Autoritet) |     |     |     |     |     |     |
Authority
| • Accuracy | (Nøyaktighet) |     |     |     |     |     |     |
| ---------- | ------------- | --- | --- | --- | --- | --- | --- |
| • Purpose  | (Formål)      |     |     |     |     |     |     |
Itrådmedavgrensningenesattforlitteratursøket(sekapittel3.2.1),erCRAAP-evalueringenutelukkende
anvendt på kildene som besvarer forskningsspørsmål 2 og 3. Samtlige av disse kildene ble systematisk
vurdert opp mot de fem kriterier i rammeverket før endelig inkludering i oppgaven. En detaljert
redegjørelse for hvordan kriterier er benyttet og tilpasset dette spesifikke prosjektet, presenteres i tabell
3.8 nedenfor.
50

|           | Tabell 3.8:  | Anvendelse    |       | av         | kildevalideringsrammeverket |     |                    | (CRAAP)     |                  |                  |            |     |
| --------- | ------------ | ------------- | ----- | ---------- | --------------------------- | --- | ------------------ | ----------- | ---------------- | ---------------- | ---------- | --- |
| KRITERIUM | TERSKELVERDI |               |       |            |                             |     | BEGRUNNELSE        |             |                  |                  |            |     |
|           |              |               |       |            | 2020-2026.                  |     | Litteratur         | og kilder   | om               | IT-infrastruktur |            |     |
| Currency  | Teknologi,   |               | Cloud | og ERP:    |                             |     |                    |             |                  |                  |            |     |
|           |              |               |       | 1996-2026. |                             |     | og cloud-løsninger |             | må               | være             | publisert  | i   |
|           | Teori        | og rammeverk: |       |            |                             |     |                    |             |                  |                  |            |     |
|           |              |               |       |            |                             |     | oppgitt            | periode     | for å reflektere |                  | moderne    |     |
|           |              |               |       |            |                             |     | teknologiske       | standarder. |                  | For              | strategis- |     |
|           |              |               |       |            |                             |     | ke rammeverk       |             | og grunnteori    |                  | aksepteres |     |
|           |              |               |       |            |                             |     | eldre kilder,      | dersom      | den              | er               | allment    | an- |
erkjent.
Direkte tilknyttet PCC-rammeverket el- Tilknytning til strategisk fit, kostnads-
Relevance
ler forskningsspørsmålene. faktorer, eller teknisk arkitektur sikrer
|           |            |     |           |     |            |     | tematisk               | kohesjon | og       | at kildene |     | har di- |
| --------- | ---------- | --- | --------- | --- | ---------- | --- | ---------------------- | -------- | -------- | ---------- | --- | ------- |
|           |            |     |           |     |            |     | rekte overføringsverdi |          |          | til casen. |     |         |
|           |            |     | Forfatter |     | tilknyttet | en  | Avgjørende             | for      | å skille | akademisk  |     | faglig  |
| Authority | Akademisk: |     |           |     |            |     |                        |          |          |            |     |         |
forsknings-eller utdanningsinstitusjon tyngde fra rene kommersielle innlegg.
|     | eller | publisert | i   | fagfellevurdert |     | tids- |     |     |     |     |     |     |
| --- | ----- | --------- | --- | --------------- | --- | ----- | --- | --- | --- | --- | --- | --- |
skrift.
|     | Grålitteratur: |     |           | Utgitt | av    | anerkjent  |     |     |     |     |     |     |
| --- | -------------- | --- | --------- | ------ | ----- | ---------- | --- | --- | --- | --- | --- | --- |
|     | tredjepart     |     | (Gartner, | etc.)  | eller | tekno-     |     |     |     |     |     |     |
|     | logileverandør |     | (Infor,   | AWS,   |       | Microsoft, |     |     |     |     |     |     |
etc.).
Accuracy Påstander må ha data, case-studier, ty- Nødvendig for å filtrere ut spekulativt
delig metodikk eller referanse til lignen- språk og svakt forankrede påstander.
|     | de studie.      |     | Subjektive |            | påstander | uten    |     |     |     |     |     |     |
| --- | --------------- | --- | ---------- | ---------- | --------- | ------- | --- | --- | --- | --- | --- | --- |
|     | kildehenvisning |     | gir        | umiddelbar |           | eksklu- |     |     |     |     |     |     |
sjon.
Kildens overordnede mål vurderes for å Kilder fra leverandører godkjennes kun
Purpose
avdekke skjult agenda eller bias. dersom de kan trianguleres med uavhen-
gige funn.
| Kildevurdering | resultat: |     | CRAAP |     |     |     |     |     |     |     |     |     |
| -------------- | --------- | --- | ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Etter å ha anvendt kriteriene definert i tabell 3.8, ble primærkilder og virksomhetsdokumentasjonen
tiltenkt forskningsspørsmål 2 og 3 validert. Resultatene fra den individuelle evalueringen er presentert i
vedlegg A.4
| Datasyntese | og presentasjonsform |     |     |     |     |     |     |     |     |     |     |     |
| ----------- | -------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
For å besvare studiets forskningsspørsmål og oppfylle målet om å kartlegge det nåværende kunn-
skapsgrunnlaget for cloud-basert ERP-migrering, ble det laget en strukturert plan for datasyntese for
PRISMA-ScR resulatene. Som beskrevet i 3.2.3, benyttes også triangulerende metodikk i datasyntesen
| og presentasjonsform | som | kontrollmekanisme. |     |     |     |     |     |     |     |     |     |     |
| -------------------- | --- | ------------------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
51

| Plan for | datasyntese |     |     |     |
| -------- | ----------- | --- | --- | --- |
Analysearbeidet og aggregeringen av data ble organisert dedikert rundt de to predefinerte dimensjonene
i kartleggingsskjemaet for å sikre direkte kobling til forskningsspørsmålene:
| Strategisk | dimensjon | (forskningsspørsmål |     | 2): |
| ---------- | --------- | ------------------- | --- | --- |
Porters prinsipper for strategisk posisjonering, avveininger (trade-offs) og aktivitetssammenheng (fit).
Dataen presenteres gjennom Business Model Canvas og Strategipyramiden.
| Økonomisk | dimensjon | (forskningsspørsmål |     | 3): |
| --------- | --------- | ------------------- | --- | --- |
Kostnadsrelaterte datapunkter og TCO-metodikk sammenstilles. Resultatet presenteres i en helhetlig
kostnadsfaktoranalyse med ni kategorier, supplert med en gap-analyse av kostnadsstrukturen
| mellom       | driftsmodellene. |            |     |     |
| ------------ | ---------------- | ---------- | --- | --- |
| Presentasjon | av               | resultater |     |     |
Resultatene fra datasyntesen vil presenteres gjennom en kombinasjon av tre formater for å sikre optimal
| struktur | og lesbarhet: |     |     |     |
| -------- | ------------- | --- | --- | --- |
1. Narrativt format: En sammenhengende, tematisk drøftingstekst som utdyper nyansene, kon-
teksten og årsakssammenhengene bak de identifiserte datapunktene innenfor hver dimensjon.
2. Tabeller: Oppsummerende tabeller som samler nøkkelmetrikker, migreringsutfordringer og
| strategiske |     | suksessfaktorer. |     |     |
| ----------- | --- | ---------------- | --- | --- |
3. Grafiske fremstillinger for å visualisere sammenhenger og strukturelle funn
| Visuelle        | modeller: |                   |     |     |
| --------------- | --------- | ----------------- | --- | --- |
| (F.eks          | BMC,      | 7Rs)              |     |     |
| Kildeutvelgelse |           | og søkeresultater |     |     |
Søkearbeidet resulterte i totalt 34 identifiserte kilder. Etter elektronisk og manuell fjerning av 3
| duplikater, | gjenstod | kandidat | kilder til screening. |     |
| ----------- | -------- | -------- | --------------------- | --- |
31
Etter en innledende screening av tittel og sammendrag ble 6 kilder ekskludert fordi de falt utenfor
studiets kjerneområde. Totalt 25 kilder ble hentet ut og vurdert i fulltekst for endelig egnethet. Av
| disse ble | dokumenter | ekskludert | på fulltekstnivå. |     |
| --------- | ---------- | ---------- | ----------------- | --- |
6
Dette resulterte i en endelig inkludering av 19 kilder til syntesen. Seleksjonsprosessen i sin helhet er
| presentert       | under. |               |        |     |
| ---------------- | ------ | ------------- | ------ | --- |
| Karakteristikker |        | av inkluderte | kilder |     |
Totalt ble unike kilder identifisert og kartlagt gjennom dataekstraksjonsprosessen (se vedlegg A.2).
19
Kildegrunnlaget presenterer en tverrfaglig kombinasjon av fagfellevurdert akademisk litteratur, teknolo-
giske spesifikasjoner, industrirapporter fra ledende analyseselskaper og offisiell virksomhetsdokumenta-
sjon for Europris-casen.
Tabell 3.9 oppsummerer karakteristikkene til de inkluderte kildene, deres spesifikke fokusområder, samt
hvilke kjernevariabler (metrics) de bidrar med under syntesearbeidet.
52

| Oppsummering |     | av det | kartlagte |     | kildegrunnlaget: |     |     |     |     |
| ------------ | --- | ------ | --------- | --- | ---------------- | --- | --- | --- | --- |
For å gi en helhetlig oversikt over datagrunnlagets sammensetning, kan karakteristikkene oppsummeres
| på tvers   | av tre | dimensjoner   | utledet | direkte    | fra | tabellen:      |            |          |                   |
| ---------- | ------ | ------------- | ------- | ---------- | --- | -------------- | ---------- | -------- | ----------------- |
| •          |        |               |         |            |     | Det inkluderte | materialet | strekker | seg over perioden |
| Tidsmessig |        | og typemessig |         | fordeling: |     |                |            |          |                   |
1996–2026, der bidragene fra 2020 primært utgjør et metodisk og kontekstuelt fundament (Hohpe,
2020, Hustad og Solli-Sæther, 2020, Europris, 2025a). Det er en tydelig overvekt av akademisk
litteratur publisert i 2025 (Bonthu, 2025, Katuri, 2025, Jaiswal, 2025, Mhaskey, 2025), noe som
bekrefter at TCO-evaluering av cloud-migreringer er et dagsaktuelt forskningsområde med høy
relevans.
| •               |     |     |                 |     |         | Grunnlaget | er delt | inn i to distinkte | profiler. Den |
| --------------- | --- | --- | --------------- | --- | ------- | ---------- | ------- | ------------------ | ------------- |
| Sektorspesifikk |     |     | og kontekstuell |     | profil: |            |         |                    |               |
akademiske profilen bidrar med generelle, kvantitative og kvalitative metrikker knyttet til cloud-
arkitektur kontra on-premise (TCO-reduksjoner, lisensforskjeller, oppetid og juridisk compliance).
| Den |                       |     |     |          | (Europris-dokumentasjonen, |     |     | 2020–2026) | gir det empiriske |
| --- | --------------------- | --- | --- | -------- | -------------------------- | --- | --- | ---------- | ----------------- |
|     | virksomhetsspesifikke |     |     | profilen |                            |     |     |            |                   |
grunnlaget for retailkonteksten, forretningsmål, eksisterende IT-arkitektur (Infor M3, AWS, Relex)
og økonomiske rammer (COGS, OPEX og oppkjøp/omprofilering av ÖoB).
• Datatypemiksogtolkningsbehov:Kildenesikrerenbalansertfordelingmellomhardemetrikker
(f.eks. Bonthu, 2025 sine målinger på 33% latency-forbedring, eller Europris sine finansielle måltall
på 14097M NOK i retailsalg) og rent kvalitative, strategiske komponenter (f.eks. strategisk
| kommunikasjon |     | til | styret, verdisett, |     | og organisatoriske |     | enablers). |     |     |
| ------------- | --- | --- | ------------------ | --- | ------------------ | --- | ---------- | --- | --- |
53

Tabell 3.9: Karakteristikker og kartlagte variabler fra de inkluderte kildene (PRISMA-ScR Element 15)
| Kilde / |     |     | Migreringskontekst | /   |     | Kartlagte |
| ------- | --- | --- | ------------------ | --- | --- | --------- |
Kildetype
| Dokument |     |     | Primærfokus |     |     | kjernevariabler |
| -------- | --- | --- | ----------- | --- | --- | --------------- |
Bonthu, 2025 / Akademisk Cloud-native vs. on-premise Latency, Error Rate, Uptime,
| Bonthu, 2025 |     | arkitektur |     |     | Upfront | cost |
| ------------ | --- | ---------- | --- | --- | ------- | ---- |
Nishimura, 2022 Akademisk On-premise kontroll og Data Sovereignty, Utilization,
|     |     | operasjonell | modell |     | CapEx/OpEx |     |
| --- | --- | ------------ | ------ | --- | ---------- | --- |
ErlogBarcelo,2023 Akademisk Datakontroll og cloud-migrasjon Data Sovereignty, Data
replication
Gupta, 2023 Akademisk Cloud-migrasjon og ytelse Scalability, Advanced data
analysis tools
Katuri, 2025 / Ka- Akademisk Økonomisk evaluering av cloud Deployment timeline, TCO, ROI,
| turi, 2025 |     | vs. on-prem |     |     | IT staffing |     |
| ---------- | --- | ----------- | --- | --- | ----------- | --- |
Jaiswal, 2025 Akademisk Lisensmodeller og funksjonell Perpetual vs. Recurring,
|     |     | sammenligning |     |     | Compliance, | DR  |
| --- | --- | ------------- | --- | --- | ----------- | --- |
Kinnunen og Kinn- Akademisk ERP-adopsjon i mindre/større Capital limitations, Security
| unen, 2025 |     | virksomheter |     |     | maintenance |     |
| ---------- | --- | ------------ | --- | --- | ----------- | --- |
Mhaskey, 2025 Akademisk Lisensiering og Packaged licensing, Automated
|     |     | implementeringskostnader |     |     | currency | updates |
| --- | --- | ------------------------ | --- | --- | -------- | ------- |
Rosati og Lynn, Akademisk Infrastrukturstyring (IaaS) og Maintenance lower costs, Facility
| 2020 / Rosati | og  | sikkerhet |     |     | security, | DR  |
| ------------- | --- | --------- | --- | --- | --------- | --- |
Lynn, 2020
Hohpe, 2020 Grålitteratur Cloud-arkitektur og Provisioning automation,
|     |     | automatisering |     |     | Redundant | hardware |
| --- | --- | -------------- | --- | --- | --------- | -------- |
Hustad og Solli- Akademisk Cloud-baserte SaaS-modeller og Direct procurement removal,
| Sæther, 2020 |     | ERP-distribusjon |     |     | Virtualization |     |
| ------------ | --- | ---------------- | --- | --- | -------------- | --- |
Europris, 2025a Virksomhet Bærekraft og operasjonelle tiltak Transport, Electric savings,
Garbage disposal
Europris, 2024b / Virksomhet Forretningsstrategi og e-CRM Mobile application, Sortiment
| Europris, 2024b |     | kanaler |     |     | harmonization |     |
| --------------- | --- | ------- | --- | --- | ------------- | --- |
Europris, 2025a / Virksomhet Finansiell status, mål og Retail sales, COGS, OPEX, ÖoB
| Europris, 2025c |     | strategiske | oppkjøp |     | turnaround |     |
| --------------- | --- | ----------- | ------- | --- | ---------- | --- |
Europris, 2025b Virksomhet Logistikk, betalingsløsninger og Post delivery, Payment solutions,
|     |     | partnerøkosystem |     |     | Key partners |     |
| --- | --- | ---------------- | --- | --- | ------------ | --- |
Europris, 2025b / Virksomhet IT-økosystem og strategiske Infor M3, AWS, Relex solutions,
| Europris, 2026 |     | partnere |     |     | B2B channels |     |
| -------------- | --- | -------- | --- | --- | ------------ | --- |
54

Figur 3.1: PRISMA-ScR sources
Endelig liste over datapunkter
for en ekstensiv oversikt over inkluderte datapunkter, referer til vedlegg PRISMA A.5
Finansieringskilder
Dette studiet, inkludert intervjuet med eksterne informanter, har ikke mottatt noen form for ekstern
finansiering eller økonomisk støtte.
De inkluderte akademiske kildene (eksempelvis Bonthu, 2025; Hustad og Solli-Sæther, 2020; Mhaskey,
2025; Rosati og Lynn, 2020) er i hovedsak finansiert gjennom offentlige utdanningsinstitusjoner og
nasjonale forskningsråd. Bedriftsdokumenter, regulatorisk litteratur og øvrig grålitteratur, slik som
årsrapporter fra Europris europris2024; europris2025, casestudier fra RELEX Solutions og TCO-
definisjoner fra Gartner, er finansiert av de respektive kommersielle organisasjonene.
Ettersomdesistekildeneerfinansiertavkommersielleenheter,hardeunderanalysenogsyntesearbeidet
blitt behandlet med forbehold knyttet til potensiell markedsorientert eller strategisk bias. Dette er gjort
for å sikre en balansert og objektiv fremstilling i tråd med akademiske retningslinjer.
55

| 3.2.5 | Intervjumetodikk |     |     |     |
| ----- | ---------------- | --- | --- | --- |
Intervjuformål
Hensikten med å utføre intervjuer for prosjektet er å innhente data fra fagpersoner som har direkte og
| indirekte       | kjennskap til | problemstillingen. |     |     |
| --------------- | ------------- | ------------------ | --- | --- |
| Semistrukturert |               | intervjumetodikk   |     |     |
For å utføre intervjuer er en semistrukturert intervjumetodikk valgt. Kvale (2015) definerer semistruk-
turert intervju som en samtale med et bestemt formål, strukturert rundt en intervjuguide som sirkler
inn på spesifikke temaer, men med rom for oppfølgingsspørsmål og dialog. Denne formen passer godt til
prosjektets behov, da intervjuene er avgrenset til konkrete temaer knyttet til problemstillingen, samtidig
som informantene gis mulighet til å utdype sine svar. Intervjueemetoden er også ofte transkribert og
| materialet     | danner grunnlag | for den                          | etterfølgende | analysen. |
| -------------- | --------------- | -------------------------------- | ------------- | --------- |
| Datagrunnlaget | bygger          | på to ulike intervju-kategorier: |               |           |
1. Bedriftsintervju: Gjennomført med nøkkelpersonell i Europris for å kartlegge teknologiske
premisser(herunderInforversjon13.4),strategiskemålogådanneetbildeavbedriftensnåværende
situasjon.
2. Ekspertintervju: Gjennomført med en uavhengig løsningsarkitekt fra IT-bransjen for å validere
teoretiske funn opp mot praktisk erfaring med cloud-migreringer. Intervjuet dekket tematikk
innen migreringskompleksitet, arkitektoniske fallgruver ved lift-and-shift, kompetanseskifte i
| IT-organisasjonen, |     | vendor lock-in | og exit-strategier. |     |
| ------------------ | --- | -------------- | ------------------- | --- |
Det ble gjennomført ett bedriftsintervju og ett ekspertintervju, begge i perioden januar–april 2026,
med en varighet på ca. 60–90 minutter hver. Dette utgjør et begrenset empirisk grunnlag, men
trianguleringen mellom bedriftens interne perspektiv, uavhengig bransjeekspertise og den systematiske
litteraturgjennomgangen reduserer bias og øker oppgavens pålitelighet.
En transkripsjon av ekspertintervjuet er presentert i vedleggene. Bedriftintervjuet er bevisst ikke
inkludert, for å bevare anonymitet til kilde. I denne oppgaven benyttes intervjusvar fra ekspertintervjuet
som en praktisk forankring i kapittel 5, ettersom informanten besitter reell operativ erfaring med
prosjektets problemstilling, mens intervjusvar fra bedriftsintervjuet benyttes for å kartlegge den tekniske
arkitekturen og gi den nødvendige konteksten for case-spesifikke vurderinger gjennom hele analysen.
56

| 3.3 | Leveransemetodikk |     |     |     |     |     |     |     |     |     |
| --- | ----------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
I denne seksjonen presenteres metodikken benyttet for å utføre prosjektets leveranser. Analysene bygger
på hverandre for å skape et helhetlig beslutningsgrunnlag, og består av:
| • SWOT-analyse            |     |                   | med         | TOWS (se        | avsnitt     | 3.3.2) |         |        |     |     |
| ------------------------- | --- | ----------------- | ----------- | --------------- | ----------- | ------ | ------- | ------ | --- | --- |
| • Driftmodellgapet        |     |                   | (se         | avsnitt 3.3.2)  |             |        |         |        |     |     |
| • Business                |     | Model             | Canvas      | (BMC)           | (se avsnitt | 3.3.4) |         |        |     |     |
| • Strategy                |     | Pyramid           | (SP)        | (se avsnitt     | 3.3.4)      |        |         |        |     |     |
| • Migrasjonsrisikoanalyse |     |                   |             | (7R) (se        | avsnitt     | 3.3.3) |         |        |     |     |
| • Kostnadsfaktoranalyse   |     |                   |             | med kostnadsgap |             | (se    | avsnitt | 3.3.5) |     |     |
| • Benchmarking            |     |                   | (se avsnitt | 3.3.6)          |             |        |         |        |     |     |
| Begrunnelse               |     | leveransemetodikk |             |                 |             |        |         |        |     |     |
Rammeverkene for leveransene er valgt fordi de samlet adresserer både teknologiske, økonomiske
og operasjonelle dimensjoner, og bevarer oppgavens formål om en overordnet vurdering (High Level
Assessment). Ytterligere detaljering og metodisk begrunnelse for hver enkelt analyse er redegjort for i
| deres respektive |     | underavsnitt. |     |     |     |     |     |     |     |     |
| ---------------- | --- | ------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ekskluderte      |     | metodikker    |     |     |     |     |     |     |     |     |
Under vurderingen av leveransemetodikk ble flere rammeverk vurdert og ekskludert på overordnet
nivå. PESTEL (Political, Economical, Social, Technical, Legal and Environmental)-analyse ble samtlige
forhold faller utenfor oppgavens definerte avgrensning (se 1.8). Videre ble prioriteringsrammeverket
| MoSCoW | (Must |       |        |       |       |           |       | have) vurdert, | men forkastet. | MoSCoW |
| ------ | ----- | ----- | ------ | ----- | ----- | --------- | ----- | -------------- | -------------- | ------ |
|        |       | have, | Should | have, | Could | have, and | Won’t |                |                |        |
egner seg primært for operativ kravspesifisering og prioritering av funksjonalitet, og ble ansett som for
snevert for å besvare oppgavens strategiske problemstilling. De valgte rammeverkene vurderes som mer
tilpasset formål for å levere en helhetlig og overordnet migrasjonsanalyse.
|           |                   |     |     |     |     |     | High | Level Assessment |     |     |
| --------- | ----------------- | --- | --- | --- | --- | --- | ---- | ---------------- | --- | --- |
| Inndeling | leveransemetodikk |     |     |     |     |     |      |                  |     |     |
Forålevereetobjektivtogtransparentbeslutningsgrunnlag,eranalysenbyggetopprundttooverordnede
perspektiver. Inndelingen er en direkte konsekvens av oppgavens avgrensning (1.8). Siden detaljerte
tekniske spesifikasjoner, interne regnskapsdata og en formell IT-strategi ikke har vært tilgjengelige, kan
enkelte analyser kun gjennomføres på et overordnet nivå. Der oppgaven har tilstrekkelig bedriftsspesifikk
informasjon, gjennom årsrapporter og intervjuer, forankres analysen i Europris’ konkrete kontekst.
|          |                     |     |     |          |     | Gitt | at problemstillingen |     | krever en redegjørelse | av hvor |
| -------- | ------------------- | --- | --- | -------- | --- | ---- | -------------------- | --- | ---------------------- | ------- |
| Generelt | teknologiperspektiv |     |     | (Makro): |     |      |                      |     |                        |         |
hensiktsmessig en cloud-migrering er for Europris, kreves det objektive analyser av de to driftmodell-
alternativene med et generelt teknologiperspektiv. Dette perspektivet, videre kalt Makro, vil derfor
presentere de to driftmodellene på et overordnet nivå for å gi et nøytralt og uavhengig bilde av hva
57

teknologiene faktisk innebærer. Formålet er å presentere driftsmodellenes iboende egenskaper, styrker
og svakheter, uavhengig av Europris sin nåværende situasjon. Dette skaper et objektivt fundament
hvor alternativene vurderes på egne premisser, som bidrar til å besvare forskningsspørsmålene på
et overordnet nivå. Til makro-perspektivet, benyttes analyserammeverket SWOT og en kvalitativ
kostnadsfaktorsanalyse som generelle rammeverk for å evaluere driftmodellene cloud og on-premise mot
hverandre.
Bedriftsspesifikt perspektiv (Case): Parallelt med de generelle teknologivurderingene, benyt-
tes et bedriftsspesifikt case-perspektiv for å forankre analysen i Europris’ faktiske kontekst. Der
makro-perspektivet presenterer driftmodell-alternativene, vil case-perspektivet bidra til å belyse de
forskningsspørsmålene som knytter problemstillingen direkte til oppdragsgiver. Dette gjøres ved å ta
utgangspunkt i innsikten innhentet gjennom empiriske data, som årsrapporter og intervjuer, for å
vurdere hvordan de to alternativene faktisk vil fungere i praksis for bedriften.
Til case-perspektivet, benyttes rammeverk slik som TOWS, GAP-analyse, Business Model Canvas,
Strategy Pyramid, og AWS 7R’s, som spesifikke rammeverk for å besvare forskningsspørsmål fra
bedriftens ståsted.
Resultater av leveransemetodikk
Alle resultater utført med leveransemetodikken presenteres i kapittel 4 som rene objektive funn.
Resultatene drøftes deretter opp mot oppgavens forskningsspørsmål i kapittel 5.
3.3.1 Metode for Gap-analyse
Toavprosjektetsleveranser,Driftsmodellanalysen(sekapittel4.2)ogKostnadsfaktoranalysen(sekapittel
4.5), baserer seg begge på å kartlegge en nåværende situasjon (AS IS) opp mot et ønsket målbilde (TO
BE). Derfor er GAP-analyse-rammeverket valgt fordi dens kjernefunksjon er å systematisere avstanden
mellom to tilstander som nevnte analyser omhandler.
Som et alternativ ble Force field-analysen vurdert. Dette rammeverket kartlegger imidlertid primært
drivkrefter for endring opp mot motkrefter som bevarer status quo (EBSCO, 2022), fremfor å sammen-
ligne to distinkte, teknologiske alternativer. Siden både driftmodellanalysen og kostnadsfaktoranalysen
krever en sammenligning av to ulike driftsmodeller og avstanden mellom dem, ble dette verktøyet ansett
som uegnet. Gap-analysen ble i stedet valgt, da denne metodikken er designet nettopp for å vurdere to
situasjoner opp mot hverandre, med dagens situasjon (AS IS) og ønsket fremtidig tilstand (TO BE).
Gap-analyse: to dimensjoner
Gap-analysen anvendes i to dimensjoner: Driftsmodellgapet kartlegger det arkitektoniske tomrommet
mellom on-premise og cloud, mens Kostnadsgapet sammenligner kostnadsstrukturene mellom driftsmo-
dellene. Den spesifikke anvendelsen er nærmere utdypet i de respektive underavsnittene (3.3.2 og 3.3.5).
58

3.3.2 Metode for driftmodellanalyse
SWOT-analyse
I denne oppgaven anvendes derfor SWOT til å utføre en objektiv analyse av driftsmodellene . For
å sikre at analysen forankres i etablerte teoretiske perspektiver, baseres SWOT-matrisene på funn
fra litteraturstudiet og tilgjengelig markedsdata. SWOT-analysen er valgt fordi den tilbyr et nøytralt
rammeverk for å utføre en overordnet sammenligning av driftsmodellene cloud og on-premise. SWOT er
en anerkjent bransjestandard fordi den tvinger frem en systematisk separasjon av interne organisatoriske
forhold (styrker og svakheter) og eksterne teknologiske markedsforhold (muligheter og trusler) (David
& David, 2017, s. 203). Som et metodisk alternativ ble VRIO-rammeverket vurdert. VRIO (valuable,
rare, inimitable, and organization) fokuserer imidlertid utelukkende på interne ressurser og hvorvidt
disse gir varige konkurransefortrinn. Ettersom en migrering i høy grad drives av eksterne faktorer
og teknologiske paradigmeskifter, vurderes VRIO som uegnet til å vurdere de nødvendige eksterne
variablene. SWOT-analysen er plassert i det generelle teknologiperspektivet (Makro), da analysen
utelukkende baserer seg på litteraturfunn og tilgjengelig markedsdata, uavhengig av Europris’ spesifikke
situasjon
TOWS-rammeverk
I dette prosjektet blir rammeverket benyttet som beskrevet i 2.3.1, ved å koble det teknologiske
perspektivet(makro)vedcloudogon-premisemotEuropris’bedriftspesifikkperspektiv(case).Analysen
danner et datagrunnlag som direkte identifiserer de nødvendige endringene som videre kartlegges i den
etterfølgende analysen driftmodellgapet.
TOWS-matrisen ble konsekvent valgt fremfor et lignende rammeverk, SOAR, på grunn av prosjektets
iboende risikoprofil. Å migrere et forretningskritisk ERP-system innebærer store operasjonelle risiko
knyttet til nedetid, kostnadsoverskridelser og informasjonssikkerhet. SOAR har et utelukkende positivt
fokus på styrker og muligheter, og ignorerer trusler fullstendig. I dette prosjektet vurderes en slik
tilnærming som ufullstendig. TOWS tvinger derimot frem en metodisk kobling mellom prosjektets
svakheter for å utlede nødvendige risikoreduserende tiltak.
Driftsmodellgapet (gap-analyse)
Driftsmodellgapet tilhører det bedriftsspesifikke perspektivet (Case), da analysen forutsetter innsikt i
Europris’ nåværende IT-arkitektur og anvender de strategiske krysningene fra TOWS-analysen for å
kartlegge avstanden til et cloud-basert målblide. Driftmodellgapet utføres som en klassisk gap-analyse
som beskrevet i kapittel 3.3.1. Gjennom prosjektets forstudie (scoping review) ble det identifisert at
suksessfaktorer og barrierer i ERP-migreringer kan kategoriseres i fire dimensjoner: økonomisk struktur,
innovasjonstakt, ansvarsfordeling og arkitektonisk integritet (Bradford, 2015; Katuri, 2025; Scholl mfl.,
2019).Dissefiredimensjoneneutgjørrammeverketfordriftmodellgapet.Metodengårutpååstrukturere
de strategiske krysningene fra TOWS-analysen inn i disse kategoriene for å kartlegge avstanden mellom
Europris’ nåværende on-premise-situasjon (AS IS) og det cloud-baserte målbildet (TO BE).
59

3.3.3 Metode for migrasjonsrisikoanalyse
AWS 7R ble valgt fordi rammeverket anvender migreringsbeslutningen i konkrete, gjensidig utelukkende
handlingsalternativer (fra Rehost til Retire) som lar analysen vurdere hver strategi på egne premisser.
Risikomatrisen er koblet til 7R for å tilføre en systematisk vurdering av sannsynlighet og konsekvens
for hvert alternativ, i tråd med etablert prosjektledelsesteori (Verzuh, 2021).
Utover 7R-rammeverket, vurderte gruppen to alternativer; Microsoft Cloud Adoption Framework (M-
CAF) og Google Cloud Adoption Framework (G-CAF). M-CAF er designet for bred transformasjon
av bedriften med flere faser og omfattende styringsprosesser, som for en High Level Assessment av
én enkelt migrasjonsbeslutning fremstod som mindre fokusert enn 7R. G-CAF er mindre utbredt i
ERP-migrasjonslitteraturen og tilbyr færre spesifikke kategorier for vurdering av migrasjonsveier, og ble
derfor forkastet til fordel for 7R.
Risikovurdering
Risikovurderingen bygger på en todelt tilnærming. Først sammenstilles generelle migrasjonsrisikoer og
historiske fallgruver (pitfalls) fra litteraturen. Deretter anvendes disse funnene på Europris’ spesifikke
IT-arkitektur basert på intervjudata om systemtilpasninger, integrasjonsvolum og forretningskritikalitet.
Dersom den systematiske kildegjennomgangen avdekket relevante risikofaktorer som ikke lot seg
kategorisere direkte innenfor 7R-rammeverkets handlingsalternativer, ble disse likevel inkludert for å
bevare et helhetlig bilde. Slike funn presenteres i en separat seksjon i resultatkapittelet, og inngår i den
samlede risikovurderingen som viktige supplerende perspektiver.
Case: AWS 7Rs og risikomatrise
Basert på intervjuer med Europris Europris-kilde (2026) er det identifisert følgende teknologiske
premisser for vurderingen: en eksisterende Tech 1.0-plattform med Infor M3 versjon 13.4, åtte sys-
temtilpasninger (modifikasjoner) i selve M3-kjernen, samt flere integrasjoner via MEC. Disse premissene
danner utgangspunktet når 7R-rammeverket anvendes for å kategorisere mulige handlingsalternativer.
Av disse peker noen alternativer seg ut som strategisk relevante for videre analyse.
Risikoscore Fra samme intervju defineres den mest forretningskritiske sårbarheten for Europris
eventuelle brudd i vareflyten, eller at integrasjoner knyttet til kritiske løsninger stopper opp, da dette
direkte medfører tap av omsetning og inntekter (Europris-kilde, 2026). Dette scenarioet fungerer derfor
som referansepunktet for å definere maksimal konsekvensgrad (alvorlighetsgrad) i den påfølgende
risikomatrisen.
Hvert 7R-alternativ vurderes kvalitativt basert på to dimensjoner:
• Sannsynlighet: Fra lav til svært høy sannsynlighet for at uønskede hendelser inntreffer under
migreringen.
• Konsekvens: Fra ubetydelig til kritisk påvirkning på Europris’ vareflyt og drift.
Den samlede risikovurderingen presenteres i resultatkapittelet i form av en kvalitativ risikomatrise der
60

alternativene plasseres i en grid basert på sannsynlighet og konsekvens. Risikonivået avleses direkte
av cellen alternativet havner i, og fargekoder (grønn, gul, oransje, rød) angir alvorlighetsgraden. En
numerisk scoring er ikke benyttet, da dette forutsetter tilgang til interne driftsdata og ligger utenfor
| oppgavens | rammer som | en High Level       | Assessment. |
| --------- | ---------- | ------------------- | ----------- |
| 3.3.4     | Metode     | for strategianalyse |             |
Strategianalysen tilhører det bedriftsspesifikke perspektivet (Case), da analysen utelukkende bygger på
Europris’ offentlig tilgjengelige data, slik som års- og kvartalsrapporter fra 2024 og 2025, sammen med
intervju av Europris og dokumentasjon fra selskapets offisielle nettside.
| Trinn | 1: Kartlegging | av forretningsmodell |     |
| ----- | -------------- | -------------------- | --- |
BusinessModelCanvas(BMC)benyttesforåkartleggeEuropris’forretningsmodell.Ianalysenvektlegges
byggeklossene nøkkelressurser, nøkkelaktiviteter og verdiløfte, da disse danner grunnlaget for å senere
vurdere bedriftens operasjonelle fit, slik Porter (2018) foreskriver for varig konkurransefortrinn.
BusinessModelCanvasblevalgtfremforValue Shop,dasistnevnteprimærtegnersegforproblemløsende
tjenestevirksomheter og i mindre grad fanger opp verdikjeden i en varehandelsbedrift. Modellen har
metodiske begrensninger, siden den gir et statisk øyeblikksbilde og mangler en ekstern konkurransedi-
mensjon, men vurderes av prosjektgruppen som egnet som kartleggingsverktøy for denne analysen og
dens formål.
| Trinn | 2: Kartlegging | av strategi | og tiltak |
| ----- | -------------- | ----------- | --------- |
Strategy Pyramid benyttes for å analysere Europris’ overordnede strategi. Modellen er valgt fordi dens
tre nivåer (formål, strategi, tiltak) synliggjør sammenhengen mellom bedriftens overordnede ambisjoner
og konkrete IT-investeringer. Alternativene Strategic Alignment Model (SAM) og Strategy Map ble
vurdert, men forkastet. SAM forutsetter dyp innsikt i organisatorisk modenhet som ikke har vært
tilgjengelig for prosjektet. Strategy Map fokuserer på resultatmåling for hele virksomheten snarere enn
| å vurdere | et spesifikt | prosjekts strategiske | samsvar. |
| --------- | ------------ | --------------------- | -------- |
Kilden for Strategy pyramid, McGuinness (2025), er en nettblogg og ikke en fagfellevurdert publikasjon,
noe som reduserer kildens autoritet etter CRAAP-kriteriene. Forbeholdet svekker ikke modellens verdi
som struktureringsverktøy, men funnene må ses i sammenheng med Porters prinsipper, BMC, og den
| avsluttende | benchmarksyntesen. |            |     |
| ----------- | ------------------ | ---------- | --- |
| Trinn       | 3: Strategisk      | evaluering |     |
Funnene fra Trinn 1 og 2 evalueres opp mot Porters tre strategiprinsipper, for å vurdere om Europris har
enunikposisjonering,omdetarbevissteavveiningerogomdetersammenhengmellomderesaktiviteter,
samt mot konsernets vedtatte strategiske ambisjoner. Resultatet måles i en vektet benchmark (3.3.6)
61

| som bidrar | til å besvare | forskningsspørsmål        | 2.  |
| ---------- | ------------- | ------------------------- | --- |
| 3.3.5      | Metode        | for kostnadsfaktoranalyse |     |
Kostnadsfaktoranalysen tilhører det generelle teknologiperspektivet (Makro), da analysen utelukkende
baseres på litteraturfunn og undersøker hvilke kostnadsfaktorer som befinner seg på de ulike driftmodel-
lene, og hvordan disse kostnadene endrer seg i en migreringssituasjon. Denne endringen av kostnadene,
| utgjør kostnadsfaktorgapet |             | beskrevet     | i kapittel 3.3.1. |
| -------------------------- | ----------- | ------------- | ----------------- |
| Metodisk                   | avgrensning | og tilnærming |                   |
Grunnet manglende tilgang på interne regnskapsdata og detaljerte budsjetter, slik det er redegjort
for i oppgavens avgrensning (1.8), er kvantitative beregningsmodeller som
Return on Investment
(ROI) forkastet. Analysen benytter heller TCO som en analytisk sorteringsystem for å kategorisere
kostnadselementer, snarere enn et verktøy for finansiell beregning. Ved å anvende en komparativ gap-
analyse skiftes fokuset fra eksakte kronebeløp til identifisering av strukturelle kostnadsskifter mellom
driftsmodellene.
| Datagrunnlag | og  | kildeutvalg |     |
| ------------ | --- | ----------- | --- |
For å sikre et validert datagrunnlag er det foretatt en systematisk gjennomgang av ni uavhengige
litteraturkilder, bestående av faglitteratur og akademiske metaanalyser. Utvalget er begrenset for å
sikre metodisk metning og et konsentrert analysearbeid, og er godkjent gjennom CRAAP-rammeverket
| (se vedlegg | A.4). |     |     |
| ----------- | ----- | --- | --- |
Kostnadsfaktorer
Med utgangspunkt i Jaiswal (2025) sin inndeling for kvalitative og kvantitative metrics, støttet av
gjentakende temaer i det øvrige kildegrunnlaget, ble ni kostnadskategorier etablert, slik som forhåndsin-
vesteringer, programvarelisenser, drift og vedlikehold, implementering, nedetid, skalerbarhet, opplæring,
| sikkerhet | og Compliance. |     |     |
| --------- | -------------- | --- | --- |
Kostnadsfaktorgapet
Kostnadsfaktorgapet er gap-analysen tilknyttet kostnadsfaktoranalysen, og utføres som en klassisk
gap-analyse som beskrevet i kapittel 3.3.1. For å strukturere dette arbeidet ble det konstruert en
konseptmatrise inndelt i fire kolonner: Kostnadskategori, On-premise (AS IS), Cloud (TO BE), og en
| beskrivelse | av selve endringen | (GAP-analyse). |     |
| ----------- | ------------------ | -------------- | --- |
Analysen gjennomføres som en klassisk gap-analyse, i tråd med metoden beskrevet i kapittel 3.3.1.
Hver kostnadsfaktor vurderes systematisk for begge driftsmodeller og presenteres i en tredelt tabell:
dagens on-premise-situasjon (AS IS), det cloud-baserte målbildet (TO BE), og selve gapet som beskriver
62

hvordan kostnadsstrukturen endrer seg. Datainnhentingen foregikk ved en systematisk gjennomgang av
de utvalgte kildene. Relevant informasjon ble ekstrahert basert på de definerte kostnadskategoriene
og dokumentert med nøyaktige kilde- og sidetall. Dersom kildegjennomgangen avdekket relevante
kostnadsdrivere utenfor det forhåndsdefinerte rammeverket, ble disse inkludert, men presentert i egen
seksjon utenfor analysen, for å ivareta kravene til en helhetlig TCO-vurdering. Resultatene fra både
kostnadsfaktoranalysen og de ytterligere funn er presentert i kapittel 4 (4.5 og 4.5.1).
| 3.3.6 | Metode | for Benchmark |     |     |     |
| ----- | ------ | ------------- | --- | --- | --- |
Benchmarken sammenstiller funn fra både det generelle teknologiperspektivet (Makro) og det bedrifts-
spesifikke perspektivet (Case) i en strukturert, vektet sammenligning av de to driftsmodellene.
| Bradfords | weighted | score sheet |     |     |     |
| --------- | -------- | ----------- | --- | --- | --- |
Benchmarken gjennomføres ved hjelp av Bradfords weighted score sheet (Bradford, 2025, s. 97–98).
Metoden består av tre elementer, som forhåndsdefinerte kriterier, en av hvert kriterium, og en
vekting
per driftsmodell. beregnes som produktet av vekt og poengscore, og
| poengscore          |     | Vektet            | score          |     | totalscoren |
| ------------------- | --- | ----------------- | -------------- | --- | ----------- |
| danner utgangspunkt |     | for en kvalitativ | sammenligning. |     |             |
Metoden er valgt fordi den reduserer kompleksiteten i beslutningsgrunnlaget og forankrer vurderingen i
objektive, etterprøvbare kriterier. Rammeverket er spesifikt utviklet for evaluering av ERP-systemer og
| driftsmodeller, | og er | derfor godt egnet | til oppgavens | problemstilling. |     |
| --------------- | ----- | ----------------- | ------------- | ---------------- | --- |
Alternativer for benchmark ble vurdert, men forkastet. For eksempel ble Pugh-matrise, en beslutnings-
matrise uten vekting, vurdert for enkel, ettersom den ikke fanger opp at kriteriene har ulik strategisk
tyngde. Uten vekting kan et mindre viktig kriterium slå like sterkt ut som et kritisk, noe som gir et
misvisende beslutningsgrunnlag. Ren kost-nytte-analyse, ble også vurdert men ble evaluert som for
ensidig ettersom den tar for seg økonomiske faktorer og utelater strategiske og risikomessige dimensjoner
| som er sentrale | i oppgavens | problemstilling. |     |     |     |
| --------------- | ----------- | ---------------- | --- | --- | --- |
Allebenchmarkerbenytterenpoengscorefra1til10perkriteriumforbådeon-premiseogcloud.Vektska-
laen går fra 1 til 3, men tolkningen av hva vekten representerer varierer mellom forskningsspørsmålene,
| slik det er | spesifisert | nedenfor.              |     |     |     |
| ----------- | ----------- | ---------------------- | --- | --- | --- |
| Vekting     | og scoring  | for forskningsspørsmål |     | 1   |     |
Kriteriene er fire trusselfaktorer (migrasjonskompleksitet, leverandøravhengighet, organisatorisk risiko,
driftskontinuitet) og tre gevinstfaktorer (teknologisk modernisering, driftsavlastning, skalerbarhet).
| Vekten tildeles | etter      | kriteriets strategiske | viktighet: |     |     |
| --------------- | ---------- | ---------------------- | ---------- | --- | --- |
| • Vekt          | 3: Kritisk |                        |            |     |     |
| •               | Viktig     |                        |            |     |     |
| Vekt            | 2:         |                        |            |     |     |
| • Vekt          | 1: Mindre  | viktig                 |            |     |     |
63

Poengsummen tolkes ulikt for de to underkategoriene: For indikerer høyere score at gevinsten
gevinster
realiseres i større grad. For indikerer høyere score at driftsmodellen er bedre beskyttet.
trusler
| Vekting |     | og scoring |     | for forskningsspørsmål |     |     | 2   |
| ------- | --- | ---------- | --- | ---------------------- | --- | --- | --- |
Kriteriene er Porters tre prinsipper, strategisk posisjonering, bevisste avveininger og sammenheng
| mellom | aktiviteter, |     | samt | strategisk | ambisjon. |     |     |
| ------ | ------------ | --- | ---- | ---------- | --------- | --- | --- |
Vekten tildeles kriteriene likt med vekt 3, fordi Porters prinsipper er gjensidig avhengige, og strategisk
ambisjon representerer konsernets vedtatte strategiske retning. Kriteriene anvendes slik i vurderingen:
• Driftsmodellen muliggjør en tydelig, koherent og vanskelig kopierbar
|     | Strategisk |     | posisjonering: |     |     |     |     |
| --- | ---------- | --- | -------------- | --- | --- | --- | --- |
posisjon
• Bevisste avveininger: Driftsmodellen forsterker bevisste avveininger uten å introdusere uaksep-
|     | table | nye bindinger |     |     |     |     |     |
| --- | ----- | ------------- | --- | --- | --- | --- | --- |
• Sammenheng mellom aktiviteter (Fit): Driftsmodellen forsterker sammenhengen mellom
|     | aktiviteter |     | og muliggjør |     | organisatorisk | samsvar |     |
| --- | ----------- | --- | ------------ | --- | -------------- | ------- | --- |
• Driftsmodellen muliggjør realisering av visjon, intensjon, drivere og
|     | Strategiske |     | ambisjoner: |     |     |     |     |
| --- | ----------- | --- | ----------- | --- | --- | --- | --- |
mål
Høyere score indikerer at driftsmodellen støtter strategien i større grad.
| Vekting |     | og scoring |     | for forskningsspørsmål |     |     | 3   |
| ------- | --- | ---------- | --- | ---------------------- | --- | --- | --- |
Kriteriene er ni kostnadskategorier: forhåndsinvesteringer, programvarelisenser, drift og vedlikehold,
implementering, nedetidrisiko, skalerbarhet, opplæring, sikkerhet og backup, samt compliance.
| Vekten        | reflekterer |            | kostnadsgapets |            | størrelse | og vedvarenhet: |     |
| ------------- | ----------- | ---------- | -------------- | ---------- | --------- | --------------- | --- |
|               | •           | Stort      | og             | vedvarende | gap       |                 |     |
|               | Vekt        | 3:         |                |            |           |                 |     |
|               | • Vekt      | 2: Moderat |                | gap        |           |                 |     |
|               | •           | Marginalt  |                | gap        |           |                 |     |
|               | Vekt        | 1:         |                |            |           |                 |     |
| Gjennomføring |             |            | av             | benchmark  |           |                 |     |
Hver benchmark er selvstendig og besvarer ett forskningsspørsmål. Det gjennomføres ingen samlet
tverrgående summering av totalscorene av de tre benchmarks, ettersom forskningsspørsmålene 1
vurderer migreringstrusler og gevinster, forskningsspørsmål 2 måler grad av strategisk tilpasning
mens forskningsspørsmål 3 vurderer kostnadsgapet i overgangen mellom driftmodellene. En aggregert
totalscore ville derfor sammenstille ulike måledimensjoner og gi et misvisende beslutningsgrunnlag.
64

3.4 Arbeidsmetodikk
Prosjektgruppen har operert som et distribuert team gjennom hele prosjektperioden, der ett medlem
konsekvent har deltatt digitalt mens de resterende har vært i samme område. For å sikre effektiv sam-
handling, likestilt deltakelse og kontinuerlig fremdrift på tvers av fysiske og digitale lokasjoner, har dette
stilt krav til gode rutiner, tydelig kommunikasjon og strukturert bruk av digitale samhandlingsverktøy.
Denne seksjonen redegjør for hvordan prosjektet har vært styrt, fra overordnet metodikk til operative
verktøy og kvalitetssikring.
3.4.1 Prosjektstyring
Prosjektet kombinerer en overordnet sekvensiell struktur med en smidig arbeidsform inspirert av Agile
(Edge, 2018, s.2). De fire kjerneaktivitetene nedenfor har en naturlig rekkefølge, men innenfor hver
aktivitet er utføres arbeidet gjentakende/iterativt. Som for eksempel, ved nye funn i analysefasen fører
til supplerende litteratursøk, innsikter fra intervjuer reviderer tidligere tolkninger, og datapunkter i
PRISMA-kartleggingen har blitt kontrollert og revidert i flere runder av ulike gruppemedlemmer før
endelig inkludering. Også selve tekstarbeidet følger en iterativ rytme der kapitler skrives, kvalitetssikres
av medforfattere, og omarbeides basert på tilbakemeldinger. En rigid fossefallsmodell (Waterfall)
ble vurdert for risikabel, fordi dens form forutsetter at hver fase er fullstendig ferdig før man går
videre og tilrettelegger i liten grad ikke løpende justeringer. Bekymringen var at fossefall-metoden
kunne potensielt resultere i store feil eller mangler i endelig beslutningsgrunnlag, som ville enten ledet
til store omskrivninger eller å ikke fullføre oppdraget. En smidig tilnærming muliggjør de løpende
kvalitetssikringene og tilpasningene prosjektgruppen følte var nødvendig, samtidig ivaretar den smidige
rammen den løpende dialogen med oppdragsgiver, som har vært avgjørende for å validere case-spesifikke
funn underveis (Verzuh, 2021, s.59).
Kjerneaktiviteter
Prosjektarbeidet er strukturert rundt følgende kjerneaktiviteter:
• Forstudie og litteraturkartlegging (Scoping review): Løpende kompetanseheving og syste-
matisk kartlegging av eksisterende forskning som oppdateres i takt med prosjektets funn.
• Datainnsamling: Innhenting av empiri fra publiserte forskningsartikler, bransjestandarder og
teknologiske rapporter. Dette gjøres stegvis for å kunne justere kursen basert på tidlige funn.
• Analyse: Vurdering av innsamlet data mot teori. Funn her gir føringer for om prosjektet krever
ytterligere teoretisk forankring eller dypere datagrunnlag.
• Resultat og konklusjon:Sammenstillingavfunnogutarbeidelseavendeligstrategiskanbefaling
for oppdragsgiver.
65

Scrum
3.4.1 Scrum er en ledelsestilnærming designet for trinnvise leveranser, med fokus på hvordan pro-
sjektteamet samarbeider og samhandler med kunden. Scrum er en av de agile-tilnærmingene valgt
fordi prosjektets karakter krever to ting Scrum er særlig egnet for. Det er iterative leveranser der
innhold utvikles og kvalitetssikres sprint for sprint, og hyppig samhandling med ekstern oppdragsgiver
som godkjenner og avklarer underveis (Verzuh, 2021, s.224). Kanban mangler denne strukturen i sin
metodikk, men kanban som verktøy er benyttet og blir videre utdypet i punkt 3.4.1.
| Til dette prosjektet | benyttes | følgende | Scrum-elementer: |     |     |
| -------------------- | -------- | -------- | ---------------- | --- | --- |
• Sprint: En tidsavgrenset arbeidsperiode på 1–2 uker. I løpet av en sprint gjennomføres standups
| hvor oppdateringer |     | deles | og utfordringer | adresseres. |     |
| ------------------ | --- | ----- | --------------- | ----------- | --- |
• Sprint planning: Sprint-planlegging var tiltenkt som en fast innledning til hver sprint, men ble i
praksis erstattet av oppgavens underleveranser (1.7.1) som overordnede leveranseplaner. Dette
skyldtes at prosjektets scope og konkrete leveranser ikke var tilstrekkelig definert i de tidlige
fasene til å brytes ned i sprint-spesifikke mål, og når de først ble det så føltes leveransene mer
| naturlig | å bruke | som leveranseplan. |     |     |     |
| -------- | ------- | ------------------ | --- | --- | --- |
• Korte møter med statusoppdateringer spredt utover en sprint. Selv om Verzuh (2021)
Standups:
anbefaler en daglig sjekk på 15 minutter, har prosjektet tilpasset dette til en realistisk frekvens
på 3–4 statusmøter per uke. Siden ett gruppemedlem deltar digitalt, gjennomføres alle standups
| og øvrige | møter | i et digitalt | rom. |     |     |
| --------- | ----- | ------------- | ---- | --- | --- |
• Sprint review og retrospektive: Hver sprints avsluttes med en gjennomgang av det utførte ar-
beidet (review), samt en refleksjon over arbeidsprosessen for å identifisere forbedringspotensial
(retrospektive).
• Backlog: Prosjektets prioriterte hovedliste over alle kjente oppgaver og krav som trengs for
| leveransen.        | Disse        | ble opprettet | og fulgt    | i verktøyet | Trello. |
| ------------------ | ------------ | ------------- | ----------- | ----------- | ------- |
| Scrum team         | i prosjektet |               |             |             |         |
| I dette prosjektet | fordeles     | rollene       | på følgende | måte:       |         |
• Developers: I dette prosjektet er Developer Team alle i prosjektgruppen. Alle har ansvar for å
planlegge, utføre og levere leveranser i hver sprint basert på kompetanseområder.
• Rollen som Scrum Master er tildelt Olav, som skal ha ansvar for at Scrum-
| Scrum | Master: |     |     |     |     |
| ----- | ------- | --- | --- | --- | --- |
prosessene følges og evalueres for hver sprint. Han koordinerer sprint-planlegging, stand-up møter
| og retrospektiv. |     |     |     |     |     |
| ---------------- | --- | --- | --- | --- | --- |
• Oppdragsgiver i Europris representerer denne rollen. I prosjektets første faser var
| Product | owner: |     |     |     |     |
| ------- | ------ | --- | --- | --- | --- |
oppdragsgiver sterkt involvert for å forankre problemstilling og datagrunnlag. Etter dette tok
prosjektgruppen selv ansvar til å godkjenne at de leveransene holdt seg innenfor rammene.
66

Samhandlingsverktøy
Trello For å sikre god prosjektstyring og fremdrift i en distribuert arbeidsform, benyttes Trello
som sentralt samhandlingsverktøy. Verktøyet bygger på Kanban-metodikken, hvor arbeidsoppgaver
visualiseres og organiseres i et tavlesystem med statuskolonnene To do, In progress, Review og Done. I
tillegg er det opprettet egne lister for møteplaner og milepæler. For å styrke tids- og ressursstyringen
ytterligere, er utvidelsen Planyway integrert. Dette plugin-verktøyet supplerer de tradisjonelle Kanban-
tavlene med tidslinjer, fremdriftsplaner, timeregistrering og visuelle rapporter for tidsforbruk (Planyway,
2026).Samletsettgirdenneoppsetningenprosjektgruppenenkontinuerligoversiktoveransvarsfordeling,
aktuell status og forestående frister.
Se prosjektets fremdriftsplan i vedlegg A.1.
Microsoft 365 er valgt som hovedkommunikasjonsplattform grunnet en eksisterende lisens via
Høgskolen i Østfold som ivaretar sikker datalagring. Gjennom denne plattformen benyttes Teams som
intern kommunikasjonskanal for ukentlige møter, stand-ups og felles dokumenthåndtering. Verktøyet
har vært avgjørende for å sikre god samhandling og inkludering, da det tilrettelegger for at hele
prosjektgruppen kan delta på lik linje i et felles digitalt rom. Videre brukes OneDrive til trygg cloud-
lagring, noe som gir alle medlemmene enkel tilgang til prosjektfilene uavhengig av fysisk lokasjon. Til
slutt håndteres all ekstern kommunikasjon med oppdragsgiver og veileder via Outlook.
Latex Overleaf sin Online Latex Editor er benyttet for å skrive bachelorrapporten, da det tillater
versjonskontroll og samtidig redigering uavhengig av lokasjon. I prosjektgruppen er Line utpekt som
redaktør av Latex-dokumentet, med særlig ansvar for formatering og feilfri kompilering.
Miro er en digital samarbeids- og innovasjons-arbeidsflate der team av alle størrelser kan designe og
bygge prosjekter sammen over samme lerret (Canvas) i sanntid eller asynkront (Miro, 2026). Verktøyet
er brukt for å produsere visuelle modeller, flowcharts og annen skjematikk som har vært relevant for
oppgaven. Verktøyet har vært spesielt gunstig gitt gruppens distribuerte arbeidsform, da det fungerer
som en felles digital tavle for idémyldring og utarbeidelse av relevante datavisualiseringer.
Kvalitetssikring av arbeidsprosess
Kvalitetssikringiprosjektethåndterespåtonivåer:denadministrativearbeidsprosessenogdetmetodiske
innholdet. Den faglige kvalitetssikringen av datagrunnlag og litteratur redegjøres under forskningsme-
todikk (se avsnitt 3.2.1). Kvalitetssikringen av selve prosessfremdriften ivaretas gjennom kontinuerlig
gjennomgang av rapportens struktur, språk og flyt i gruppemøter, og gjennom regelmessige møter med
veiledersikreratprosjektetfølgerformellefagligekravogopprettholderriktigkursmotproblemstillingen.
Risikostyring
For å systematisk håndtere usikkerhet og sikre prosjektfremdriften, ble det i oppstartsfasen utarbeidet
en intern risikovurdering basert på rammeverket til Verzuh (2021).
Se fullstendig matrise i vedlegg A.2.
67

|     |     |     | Figur 3.2: Prosjektets | risikovurdering |     |
| --- | --- | --- | ---------------------- | --------------- | --- |
Dette rammeverket ble valgt fremfor tyngre prosjektmetodikker fordi det er pragmatisk og handlings-
orientert, og krever minimal administrativ arbeid. Modellen er spesielt egnet for gruppens smidige
arbeidsform, da den gjør det enkelt å oversette identifisert usikkerhet direkte til konkrete, forebyggende
| oppgaver  | i prosjektets  | backlog. |     |     |     |
| --------- | -------------- | -------- | --- | --- | --- |
| Prosessen | har fire faste | trinn:   |     |     |     |
1. Kartlegging av potensielle hendelser og scenarier som kan påvirke prosjektet
Identifisering:
negativt.
2. Analyse og prioritering: Beregning av et fargekodet risikonivå ved å multiplisere hendelsens
| sannsynlighet |     | med dens konsekvens | (begge | på en skala fra | 1 til 5). |
| ------------- | --- | ------------------- | ------ | --------------- | --------- |
3. Tiltak og beredskap: Utvikling av proaktive (forebyggende) og reaktive (beredskap) tiltak for å
| senke | risikonivået. | Hver risiko | tildeles | en spesifikk ansvarlig. |     |
| ----- | ------------- | ----------- | -------- | ----------------------- | --- |
4. Løpende revidering av risikobildet for å fange opp nye trusler.
| Kontinuerlig |     | oppfølging: |     |     |     |
| ------------ | --- | ----------- | --- | --- | --- |
Risikovurderingen ble gjennomført i to runder, én i oppstartsfasen og én midtveis i prosjektet. En
planlagt tredje runde mot slutten av prosessen ble nedprioritert til fordel for analysearbeidet.
68

4 Resultat
4.1 Introduksjon
I dette kapittelet presenteres de funn hentet inn gjennom dokumentasjonanalyse, intervjuer og datainn-
samling. Innholdet i dette kapittelet fremstilles objektivt og uten tolkning for å danne et rent grunnlag
for det påfølgende vurderingsgrunnlaget.
Her presenteres funn fra prosjektets leveranser (se 1.7.1):
Driftmodellanalysen
Funn fra SWOT, TOWS, og driftmodellgapet (GAP) presentert i kapittel 4.2
Migrasjonsrisikoanalysen
Funn fra risikoanalyser med 7R-rammeverket, risikomatrise og generelle risikovurderinger presentert i
kapittel 4.3
Strategianalysen
Funn fra forretningsmodellanalyse (BMC) og strategy pyramid presentert i kapittel 4.4
Kostnadsfaktoranalysen
Funn fra kostnadsfaktor gapet (GAP) og ytterligere funn tilknyttet undersøkelsene presentert i kapittel
4.5
69

| 4.2 Driftmodellanalyse: |     | Resultater | og funn |     |
| ----------------------- | --- | ---------- | ------- | --- |
Kapittel 4.2 inneholder funn og resultater fra SWOT-og TOWS-analyser, samt driftmodellgapet (gap-
analyse).
| 4.2.1 | SWOT-analyse: On-premise |     |     |     |
| ----- | ------------------------ | --- | --- | --- |
Tabell 4.1: SWOT-oversikt for On-premise som driftsmodell (Litteraturfunn)
| Styrker |     | Muligheter |     |     |
| ------- | --- | ---------- | --- | --- |
• Full kontroll og dataintegritet • Utnyttelse av eksisterende investeringer
| • Høy tilpasningsgrad   |                    | • Kombinerte  | løsninger            | gir muligheter |
| ----------------------- | ------------------ | ------------- | -------------------- | -------------- |
| • Nettverksuavhengighet |                    | • Investering | i internkompetanse   |                |
| • Egnet                 | for større aktører |               |                      |                |
| Svakheter               |                    | Trusler       |                      |                |
|                         |                    | • Teknisk     | gjeld og End-of-life |                |
• Høy kapitalinvesteringer (CAPEX)
• Tidskrevende implementering • Hinder for Forretningsutvikling
• Ressurskrevende vedlikehold • Ressursmangel- og kompetanseflukt
| • Begrenset | skalerbarhet | • Lokale | forstyrrelser |     |
| ----------- | ------------ | -------- | ------------- | --- |
| Styrker     | (Strengths)  |          |               |     |
• Full kontroll og dataintegritet: On-premise gir bedriften full fysisk og logisk kontroll over egne
systemer og vedlikehold for egne infrastrukturnettverk, og har høy datasikkerhet og Compliance-
rangering (Bradford, 2025; Hohpe, 2020; Hustad mfl., 2020; Jaiswal, 2025; Katuri, 2025; Mhaskey,
2025; Nishimura, 2022). Samtidig gir on-premise med sin lokale lagring et forenklet samsvar
(Compliance) med lokale forskrifter (Jaiswal, 2025, s. 10), og kan gi bedrifter i bransjer med høye
krav til datasuverenitet direkte kontroll over sensitiv data (Rosati & Lynn, 2020, s.24). Ifølge
(Bonthu, 2025; Katuri, 2025) kan man oppnå opptil 100% overholdelse av reguleringer (som
HIPAA og GDPR) ved å holde all data strengt innenfor egne landegrenser (Bonthu, 2025; Katuri,
2025).
• Høy tilpasningsgrad: Modellen støtter dype systemtilpasninger og integrasjon av proprietære
arbeidsflyter (Katuri, 2025; Singh, 2025), samt omfattende personaliseringsmuligheter og bedre
tilpasning til bedriftens forretningsprosesser (Hustad mfl., 2020; Mhaskey, 2025). Ifølge Katuri
(2025)implementererbedrifterisnitt247tilpassedemodulerperutrulling,somkangienforbedring
på 34,8% i prosesseffektivitet og en kundetilfredshet på 89% knyttet til tilpasningsmuligheter
| (Katuri, | 2025, s. 153, 165–166). |     |     |     |
| -------- | ----------------------- | --- | --- | --- |
70

• Nettverksuavhengighet: Siden organisasjonen har fullstendig kontroll over eget nettverk for
infrastrukturen (Nishimura, 2022, s.33), er systemene ikke avhengige av ekstern internettilkob-
ling. Dette gjør at bedriften kan opprettholde høy operasjonell kontinuitet (99,95%) under
nettverksbrudd (i snitt 432 timer årlig) (Katuri, 2025, s. 167).
• Egnet for større aktører: on-premise velges oftere av større bedrifter fordi driftmodellen tilbyr
høy tilpasningsgrad (Mhaskey, 2025, s. 114), samtidig som det imøtekommer store bedrifters
omfattende brukskrav (Kinnunen & Kinnunen, 2025, s. 8). Samtidig påpeker Bradford (2025) at
større bedrifter kan velge on-premise-løsning hvis de må overholde strenge datasikkerhetskrav
og Compliance, slik som dataoppbevaringskrav innen landegrenser, eller pålagte driftkrav. Ifølge
Katuri (2025) kan store bedrifter (over 1000 brukere) oppnå langsiktig kostnadsfordel ved å nå et
break-even-punkt etter gjennomsnittlig 4,2 år med årlige driftskostnadene 34,6% lavere enn for
tilsvarende cloud-abonnementer, noe som gir en 23% økonomisk fordel i total eierkostnad (TCO)
på lang sikt, selv om oppstartskostnader er høye.
Svakheter (Weaknesses)
• Høye kapitalinvesteringer (CAPEX):Kreverstoreforhåndsinvesteringerimaskinvare,servere
og evigvarende programvarelisenser (Hustad mfl., 2020; Katuri, 2025; Mhaskey, 2025; Nishimura,
2022; Rosati & Lynn, 2020; Singh, 2025). For bedrifter med over 500 brukere er startinvesteringen
i snitt 2,8 millioner USD, der maskinvare alene utgjør 42% av implementeringsbudsjettet, ifølge
(Katuri, 2025, s. 153, 174)
• Tidkrevende implementering: on-premise (tradisjonell) ERP-implementering er komplekst og
krevende (Hustad mfl., 2020, s.6). Manuelle tilpasninger, testrutiner, langsom anskaffelsesprosess
og klargjøringer bidrar til tidskrevende implementeringer (Bonthu, 2025; Bradford, 2015; Hohpe,
2020;Katuri,2025).Gjennomsnittligimplementeringstiderlengrehoson-premise-løsninger,mener
Katuri (2025), og viser til 11,5 måneder grunnet store manuelle tilpasninger og testrutiner En
lengreimplementeringstidhoson-premisestøttesavBonthu(2025)somvisertilengjennomsnittlig
ledetid på 9,2 uker mot cloud sitt 5,5uker.
• Ressurskrevende vedlikehold: on-premise-drift krever store interne IT-ressurser som organisa-
sjonen må administrere selv (Mhaskey, 2025; Nishimura, 2022; Rosati & Lynn, 2020). Pågående
vedlikehold og behov for spesialisert IT-personell kreves (Mhaskey, 2025) Omfattende systemved-
likehold kan kreve i snitt 8,7 heltidsansatte til en årlig kostnad på USD 957 000, i tillegg til at
årlige vedlikeholdsgebyrer på lisenser typisk ligger på 15–20% av opprinnelig kjøpesum, ifølge
(Bonthu, 2025; Jaiswal, 2025; Katuri, 2025)
• Begrenset skalerbarhet: Skalering av kapasitet er utfordrende (Bradford, 2025) og vil ofte kreve
innkjøpavnyfysiskmaskinvareoglisenser,samttidkrevenderekonfigureringognettverkssikkerhet
(Hohpe, 2020; Jaiswal, 2025; Mhaskey, 2025). on-premise møter vanligvis problemer med smidighet
og skalerbarhet sammenlignet med cloud-baserte løsninger (Bonthu, 2025, s.7)
71

Muligheter (Opportunities)
• Utnyttelse av eksisterende investeringer: Bedrifter som allerede har investert stort i on-
premise-infrastruktur, har mulighet til å maksimere levetiden og avkastningen på tidligere ma-
skinvareinvesteringer ved å bygge videre på dette (Hohpe, 2020)
• Kombinert/Hybrid cloud-integrasjon: På områder det ikke er mulig å gå helt eller delvis
til cloud, kan on-premise kan gi en operasjonell fordel og fungere som et fundament i en hybrid
driftsmodell (Hohpe, 2020; Nishimura, 2022). Kombinasjonen kan gi strategiske fordeler:
– Moderne ressursstyring: Bedrifter kan bruke avansert cloud-teknologi som virtualisering eller
ressursstyringsverktøy (Nishimura, 2022, s.33)
– Datasikkerhet: Beholde kun den forretningskritiske data lokalt (Katuri, 2025, s.178), mens
man flytter ikke-sensitiv data til cloud (Hohpe, 2020)
– Testing: Miljø for test og oppsett kan kjøre i cloud samtidig som produksjonen kjører
on-premise (Hohpe, 2020)
• Investering i intern ekspertise: Bedrifter som har on-premise-system har interne IT-ressurser
og kan utvikler sin egen forretningsprosessekspertise i stedet for å være avhengige av en ekstern
organisasjon til å gjøre dette for dem (Bradford, 2015, s.88) Ifølge Jaiswal (2025) vil noen bedrifter
med gode interne IT-ressurser foretrekke on-premise for å videre sikre Compliance
Trusler (Threats)
• Teknisk gjeld og End-of-life: Ifølge Siddiqui mfl. (2023) er teknisk gjeld et hinder for digital
transformasjon. Eldre systemer kan gi problemer til integrasjoner mot moderne systemer (Singh,
2025, s.16) og eldre programvare kan slutte å støtte bedriftens nye forretningsmodell (End-of-life)
(Bradford, 2015, s.5). Komplekse systemtilpasninger gjør at manuelle oppgraderinger ofte utsettes
i flere år, som fører til akkumulert av teknisk gjeld og utdaterte systemer som forhindrer bruk av
moderne teknologi (Jaiswal, 2025; Siddiqui mfl., 2023).
• Hinder for forretningsutvikling Med økende forventninger til tilgjengelighet, sanntidsbe-
handling og innovasjon, har on-premise-systemene blitt vanskelige for bedriftsutvikling (Singh,
2025, s. 31), slik at bedrifter som bruker on-premise faller bak konkurrentene når det gjelder
funksjonalitet og digital modenhet (Jaiswal, 2025, s.6), eller taper mot konkurrenter som ruller ut
tjenester raskere (Hohpe, 2020, s.257). Tradisjonelle on-premise integrasjonsarkitekturer er ofte
rigide og tregere til å tilpasse seg smidige forretningsprosesser (Bonthu, 2025, s. 10)
• Ressurs- og kompetansemangel: Ettersom modellen baserer seg fullt ut på interne ressurser,
utgjør mangel på IT-talent en alvorlig trussel som kan føre til kritiske forsinkelser i vedlikehold og
økt nedetid (Jaiswal, 2025, s. 8–9). Ved på bringe arbeidet in house, stopper man en ressursflukt
og sørger for å beholde kompetansen innad bedriften (Hohpe, 2020, s.49)
• Lokale forstyrrelser: on-premise-systemer er utsatt for lokale forstyrrelser på grunn av strøm-
brudd, maskinvarefeil eller til og med brudd på nettsikkerheten, som kan innebære manuell
inngripen og lengre nedetider (Jaiswal, 2025, s.6) Systemoppgraderinger og testing er ofte kom-
plekse og kan forstyrre forretningsaktiviteter (Mhaskey, 2025, s.113)
72

| 4.2.2 | SWOT-analyse: | Cloud |     |     |     |
| ----- | ------------- | ----- | --- | --- | --- |
Tabell 4.2: SWOT-oversikt for Cloud som driftsmodell (Litteraturfunn)
| Styrker        |               |     | Muligheter                   |           |           |
| -------------- | ------------- | --- | ---------------------------- | --------- | --------- |
| • Finansiell   | fleksibilitet |     | • Forretningsmodellutvikling |           |           |
| • Skalerbarhet | og ytelse     |     | • Integrasjoner              | med andre | tjenester |
• Kontinuerlig optimalisering • Tilgang til avansert teknologi
| • Tilgjengelighet |                   |     | • Global     | tilgjengelighet |     |
| ----------------- | ----------------- | --- | ------------ | --------------- | --- |
| • Sikkerhet       | og automatisering |     | • Frigjøring | av IT-ressurser |     |
| Svakheter         |                   |     | Trusler      |                 |     |
• Standardiserte prosesser gir begrensninger • Avhengigheter og bindinger
• Driftkontinuitet er nettverksavhengig • Regulatorisk usikkerheter
• Ansvarsfordeling krever leverandørtillit • Uforutsette og skjulte eierkostnader
|         |             |     | • Organisatoriske | motstand |     |
| ------- | ----------- | --- | ----------------- | -------- | --- |
| Styrker | (Strengths) |     |                   |          |     |
• Cloud-løsninger muliggjør en overgang fra tunge kapitalinvesteringer
| Finansiell | fleksibilitet: |     |     |     |     |
| ---------- | -------------- | --- | --- | --- | --- |
(CAPEX) til løpende driftsutgifter (OPEX) knyttet til faktisk forbruk (Haque & Rahman, 2021;
Hohpe, 2020; Hustad mfl., 2020; Mhaskey, 2025; Nishimura, 2022; Rosati & Lynn, 2020; Singh,
2025). Selv om leverandøren bærer kostnadene for fysisk infrastruktur (Nishimura, 2022), viser
studier at modellen likevel kan gi en gjennomsnittlig reduksjon på 47,2% i oppstartskostnader
| (Katuri, | 2025, s. 162). |     |     |     |     |
| -------- | -------------- | --- | --- | --- | --- |
• Cloud-teknologi tilbyr høy fleksibilitet og skalerbarhet (Bonthu, 2025,
| Skalerbarhet | og ytelse: |     |     |     |     |
| ------------ | ---------- | --- | --- | --- | --- |
s.2). Dette muliggjør opp-og nedskalering av ressurser etter behov, noe som sikrer stabil ytelse
ved sesongvariasjoner uten behov for overdimensjonert maskinvare (Mhaskey, 2025; Nishimura,
2022; Singh, 2025). Kapasitetstyringen blir praktisk talt leverandørens ansvar (Hohpe, 2020, s.90).
Ifølge Katuri (2025) sin undersøkelser, kan systemene håndtere kapasitetsøkninger på 300% innen
24 timer og opprettholder responstider under 1,2 sekunder ved ekstreme belastningstopper
• Ved å benytte prinsipper for kontinuerlig integrasjon og leveranse
| Kontinuerlig | optimalisering: |     |     |     |     |
| ------------ | --------------- | --- | --- | --- | --- |
(CI/CD), mottar systemet hyppige, automatiserte oppdateringer (gjennomsnittlig 4,7 funksjonelle
oppdateringer årlig) uten behov for tradisjonelle «Big Bang»-oppgraderinger (Scholl mfl., 2019,
s. 130; Katuri, 2025, s. 163). Dette fjerner manuelle installasjonsprosesser som ofte preger eldre
| arkitektur | (Scholl mfl., | 2019, s. 2). |     |     |     |
| ---------- | ------------- | ------------ | --- | --- | --- |
• Tilgjengelighet: Cloud-applikasjoner har svært høy tilgjengelighet dersom det er konfigurert
korrekt (opptil 99%) (Bonthu, 2025; Hohpe, 2020) Tilgang til systemet via mobile enheter og
nettlesere (94,3% tilgjengelighet) tilrettelegger for uavbrutt beslutningstaking uavhengig av
geografisk lokasjon (Nishimura, 2022, s. 7; Katuri, 2025, s. 164). Dette har vist seg å øke ansattes
73

| produktivitet | med 34,7% | (Katuri, | 2025, | s. 164). |     |     |     |     |
| ------------- | --------- | -------- | ----- | -------- | --- | --- | --- | --- |
• Sikkerhet og automatisering: Cloud-leverandører har en sterk sikkerhetsposisjon som drar
nytte av driftsmodellens hyppige og automatiserte oppdateringer, og tilbyr innebygde sikker-
hetskomponenter for å beskytte applikasjonene (Hohpe, 2020, s. 92). Ved å flytte ansvaret for
infrastrukturen til profesjonelle leverandører (Shared Model), reduseres risikoen for
Responsibility
menneskelige feil knyttet til manuell patching og konfigurasjon (Nishimura, 2022, s. 88–89).
| Svakheter (Weaknesses) |     |     |     |     |     |     |     |     |
| ---------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
• Cloud-basert ERP kan kreve at bedriften tilpasser sine prosesser til
| Standardiserte | prosesser: |     |     |     |     |     |     |     |
| -------------- | ---------- | --- | --- | --- | --- | --- | --- | --- |
programvarens innebygde standardfunksjonalitet. Dette begrenser mulighetene for dyp skredder-
sømogunikearbeidsflytersomtidligereblehåndtertikjerneapplikasjonen(Hustad&Solli-Sæther,
| 2020, s. 9). |     |     |     |     |     |     |     |     |
| ------------ | --- | --- | --- | --- | --- | --- | --- | --- |
• Nettverksavhengighet:Driftskontinuitetener100%avhengigavenforutsigbarnettverkstilgang.
Tap av tilgang til cloud vil i praksis lamme samtlige forretningsprosesser knyttet til ERP-systemet
| (Nishimura, | 2022, s. | 7). |     |     |     |     |     |     |
| ----------- | -------- | --- | --- | --- | --- | --- | --- | --- |
• Gjennom den delte ansvarsmodellen mister bedriften direkte kontroll over de
Ansvarsfordeling:
underliggende lagene i teknologistabelen, noe som krever en fundamental tillit til leverandørens
| evne til å | ivareta sikkerhet |     | og oppetid | (Nishimura, | 2022, s. 88–89). |     |     |     |
| ---------- | ----------------- | --- | ---------- | ----------- | ---------------- | --- | --- | --- |
| Muligheter | (Opportunities)   |     |            |             |                  |     |     |     |
• Med sine iboende egenskaper støtter cloud nye forretningsmu-
Forretningsmodellutvikling:
ligheter og prosesser (Gupta, 2023; Mhaskey, 2025). Bedrifter kan dermed benytte cloud som
driftsmodell for å utforske og integrere nye forretningslinjer (Bradford, 2015, s. 5).
| •             |     |       |            | cloud-tjenester | muliggjør | opprettelse | av kraftige | og  |
| ------------- | --- | ----- | ---------- | --------------- | --------- | ----------- | ----------- | --- |
| Integrasjoner | med | andre | tjenester: |                 |           |             |             |     |
komplekse applikasjoner som utnytter alle mulighetene i cloud-økosystemet (Gupta, 2023, s.73).
• Tilgang til avansert teknologi: Modellen gir utvidede informasjonsmuligheter gjennom inte-
grerte AI-funksjoner som åpner for prediktive verktøy og sanntidsanalyser (Bonthu, 2025; Hohpe,
| 2020; Mhaskey, | 2025). |     |     |     |     |     |     |     |
| -------------- | ------ | --- | --- | --- | --- | --- | --- | --- |
• Global tilgjengelighet: Cloud-teknologi støtter global drift og kan gi konkurransefortrinn i det
internasjonale markedet (Gupta, 2023; Mhaskey, 2025; Nishimura, 2022). Plattformene sikrer
feiltoleranse ved automatisk å distribuere funksjoner på tvers av flere soner, noe som minimerer
risikoen for nedetid (Gupta, 2023, s. 73). For selskaper med internasjonale ambisjoner forenkles
utrullingen av felles prosesser, noe som kan redusere tiden for gjennomføring av internasjonale
forretningsprosesser med gjennomsnittlig 47,8% (Katuri, 2025, s. 164).
• Frigjøring av IT-ressurser: Cloud-prismodellen baseres på faktisk forbruk, som muliggjør stort
potensial i kostnadsbesparelser ettersom bedriften ikke betaler for overflødig kapasitet (Gupta,
2023; Hohpe, 2020). Reduksjon i driftskostnader og administrasjonstid frigjør interne IT-team
til å være mer produktive og effektive (Gupta, 2023, s.72), og bedrifter kan bruke mer tid og
| ressurser | på kunder | og innovasjon | (Nishimura, |     | 2022, s.26). |     |     |     |
| --------- | --------- | ------------- | ----------- | --- | ------------ | --- | --- | --- |
74

| Trusler | (Threats) |     |     |
| ------- | --------- | --- | --- |
• Avhengighet (Vendor Lock-in): Bedrifter som lener seg tungt på en leverandørs spesifikke
verktøy kan oppleve det som problematisk å bytte tjenesteleverandør i ettertid (Singh, 2025, s.16).
Bindingen oppstår ikke bare på applikasjonsnivå, men også gjennom proprietære dataformater
og plattformspesifikke integrasjonsverktøy. Dette medfører betydelige «exit»-kostnader (Scholl
mfl., 2019, s. 184–185). Organisasjonen blir også sårbar for endringer i leverandørens finansielle
| stabilitet | eller forretningsstrategi | (Mhaskey, | 2025, s. 116). |
| ---------- | ------------------------- | --------- | -------------- |
• Regulatorisk usikkerhet: Behandling av data i et delt, geografisk distribuert miljø skaper
utfordringer knyttet til juridisk Compliance og datasuverenitet (Nishimura, 2022, s.60), spesielt i
lys av Schrems II-dommen og strenge GDPR-krav (Bonthu, 2025; Erl & Barcelo, 2023).
• Skjulte kostnader: Uforutsette kostnader kan oppstå dersom man ikke kontinuerlig benytter
kapasitetsjustering og ressursdimensjonering (Hohpe, 2020; Singh, 2025). Over tid kan akku-
mulerte abonnementskostnader (SaaS), kombinert med utgifter til integrasjonsvedlikehold og
endringsledelse, overstige kostnaden ved en tradisjonell driftsmodell (Haque & Rahman, 2021, s.
176).
• Teknisk endring uten tilsvarende organisatorisk endring kan føre
| Organisatorisk | motstand: |     |     |
| -------------- | --------- | --- | --- |
til motstand blant de ansatte (Hohpe, 2020; Mhaskey, 2025). Dersom bedriftskulturen ikke er
forberedt på overgangen, vil en cloud-driftsmodell sjelden gi de forventede resultatene.
| 4.2.3 | TOWS-analyse |     |     |
| ----- | ------------ | --- | --- |
TOWS-matrise
Gjennom anvendelse av TOWS-rammeverket (se kapittel 2.3.1), kobles de interne og eksterne funnene
fra SWOT-analysen systematisk sammen med virksomhetens kontekst. De strategiske krysningene som
| utledes | av dette, presenteres | i tabell 4.3. |     |
| ------- | --------------------- | ------------- | --- |
75

Tabell 4.3: TOWS-matrise: Kobling mellom teknologi (SWOT) og bedriftskontekst (Europris)
| Kategori | Kobling | (SWOT-faktorer) |     |     | Identifisert | handlingsrom |     |     |     |
| -------- | ------- | --------------- | --- | --- | ------------ | ------------ | --- | --- | --- |
SO cloud-skalerbarhet og bedriftens Muliggjør og tilrettelegger for raskere
|     | vekststrategi |     |     |     | ekspansjon         | og konsolidering |      |       | av nye    |
| --- | ------------- | --- | --- | --- | ------------------ | ---------------- | ---- | ----- | --------- |
|     |               |     |     |     | forretningsområder |                  | uten | behov | for lokal |
infrastruktur-skalering.
WO Evergreen-prinsippet og akkumulert Utnytter kontinuerlige leveranser fra
|     | teknisk | gjeld |     |     | leverandøren    | for      | å sanere                 | eksisterende |     |
| --- | ------- | ----- | --- | --- | --------------- | -------- | ------------------------ | ------------ | --- |
|     |         |       |     |     | teknisk         | gjeld og | eliminere                | fremtidige,  |     |
|     |         |       |     |     | ressurskrevende |          | oppgraderingsprosjekter. |              |     |
ST Intern IT-arkitektur (Databricks) og Etablere bruk av intern, uavhengig
|     | Vendor | lock-in |     |     | dataplattform | (Databricks) |          |        | som en   |
| --- | ------ | ------- | --- | --- | ------------- | ------------ | -------- | ------ | -------- |
|     |        |         |     |     | strategisk    | buffer       | for å    | aktivt | mitigere |
|     |        |         |     |     | avhengighet   | (Vendor      | lock-in) |        | mot      |
cloud-leverandøren.
WT MEC-avhengighet og End-of-life Krever overgang fra lokal, dype
|             |             |              |          |      | systemtilpasninger |       | (MEC)           | til  |       |
| ----------- | ----------- | ------------ | -------- | ---- | ------------------ | ----- | --------------- | ---- | ----- |
|             |             |              |          |      | standardisert      | Clean | Core-arkitektur |      | for å |
|             |             |              |          |      | opprettholde       | drift | etter           | EOL. |       |
| TOWS        | funn        |              |          |      |                    |       |                 |      |       |
| Her utdypes | krysningene | identifisert | i tabell | 4.3: |                    |       |                 |      |       |
kobler skalerbarhet i cloud med Europris’ strategi om ekspansjon i det nordiske markedet
SO-feltet
(Europris, 2024a). Analysen viser at integrering av ÖoB og butikketableringer i Sverige støttes av en
infrastruktur som kan skaleres på tvers av landegrenser uten tap av ytelse. Funn i SO-feltet viser at
skalerbarhet muliggjør vekst, men dette forutsetter en finansiell modell som ikke binder kapital, derav
eierskapsgapet.
WO-feltet kobler akkumulert teknisk gjeld i BestillingsWeb og MEC med Evergreen-prinsippet i
cloud(Europris-kilde, 2026). Analysen identifiserer Evergreen-modellen som en teknisk mekanisme for
kontinuerlig sanering av teknisk gjeld. Dette skiller seg fra dagens modell, som preges av akkumulering
| av gjeld i | intervallene | mellom | tradisjonelle | oppgraderingsprosjekter. |     |     |     |     |     |
| ---------- | ------------ | ------ | ------------- | ------------------------ | --- | --- | --- | --- | --- |
ST-feltet viser at etableringen av Databricks fungerer som en uavhengig dataplattform. Resultatene
identifiserer dette som et tiltak for å opprettholde kontroll over data utenfor Infors økosystem. Analysen
identifiserer samtidig at leverandørers bruk av lukkede standarder representerer en økt risiko for Vendor
lock-in ved en eventuell migrering. Med andre ord, vil Databricks redusere lock-in-risikoen, men selve
| ansvarsmodellen | i   | cloud forblir | delt, derav | ansvarsgapet. |     |     |     |     |     |
| --------------- | --- | ------------- | ----------- | ------------- | --- | --- | --- | --- | --- |
76

WT-feltetidentifiserersammentreffetmellomMEC-avhengighetogforventetEnd-of-lifeforversjon13.4
som en tidsmessig rammebetingelse. Analysen viser at behovet for å erstatte MEC med ION er direkte
knyttet til levetiden på nåværende plattform. Resultatene indikerer at arkitektonisk standardisering er
| en forutsetning   | for å opprettholde | driftskontinuitet | etter EOL. |
| ----------------- | ------------------ | ----------------- | ---------- |
| TOWS datagrunnlag |                    |                   |            |
Funnene i TOWS-matrisen utgjør datagrunnlaget for analysen av driftsmodellsgapene i neste delkapittel
4.2.4:
1. Funn i SO-feltet belyser behov for endring i finansiell struktur som begrunner behovet for analyse
| av eierskapsgapet. |     |     |     |
| ------------------ | --- | --- | --- |
2. Funn i WO-feltet peker direkte på overgang til en kontinuerlig leveransemodell som begrunner
| analysen | av endringsparadigmet. |     |     |
| -------- | ---------------------- | --- | --- |
3. Funn i ST-feltet identifiserer lock in-risiko. Databricks reduserer denne, men selve ansvarsmodellen
| i cloud | forblir delt, | derav ansvarsgapet. |     |
| ------- | ------------- | ------------------- | --- |
4. Funn i WT-feltet identifiserer behovet for analyse av grunnet
integrasjons- og tilpasningsgapet
| den kritiske       | konflikten | avdekket her.     |     |
| ------------------ | ---------- | ----------------- | --- |
| 4.2.4 Gap-analyse: |            | Driftsmodellgapet |     |
I dette delkapittelet presenteres resultatene fra driftmodellsgapet, en analyse som kartlegger avstanden
mellom Europris’ nåværende IT-arkitektur og et potensielt cloud-basert scenario. Analysen baserer seg
på datagrunnlaget fra SWOT og de fire definerte koblingene fra TOWS-analysen (se kapittel 4.2.3).
| Eierskapsgapet | (CAPEX | til OPEX) |     |
| -------------- | ------ | --------- | --- |
Gapet i tabell 4.4 beskriver den finansielle og strukturelle endringen i hvordan IT-tjenester finansieres
og forvaltes.
77

|       |              |     | Tabell 4.4: | Eierskapsgapet: |     | CAPEX         | til OPEX |
| ----- | ------------ | --- | ----------- | --------------- | --- | ------------- | -------- |
| AS IS | (Infor 13.4) |     |             |                 |     | TO BE (Cloud) |          |
Tradisjonell eierskapsmodell (CAPEX) Abonnementsbasert tjenestemodell (OPEX)
Europris benytter en tradisjonell eierskapsmodell En overgang til cloud innebærer en abonnements-
(CAPEX) der bedriften eier og drifter egen ma- basert tjenestemodell (OPEX), der kostnadene
skinvare og infrastruktur. Basert på litteratur vil flyttes fra store engangsinvesteringer til løpende,
bedrifter med denne modellen, bruke store deler brukerbaserte driftsutgifter.
| av IT-budsjettet |               | på vedlikehold | av  | eksisterende |     |     |     |
| ---------------- | ------------- | -------------- | --- | ------------ | --- | --- | --- |
| serverpark       | og on-premise | lisenser.      |     |              |     |     |     |
| Identifisert     | gap:          |                |     |              |     |     |     |
Eierskapsgapet utgjør et fundamentalt skifte i økonomisk styring, der forutsigbarheten i faste
maskinvarekostnader erstattes av en variabel og skalerbar kostnadsmodell styrt av faktisk forbruk og
antall brukere.
| Endringsparadigmet |     | og  | CI/CD-gapet |     |     |     |     |
| ------------------ | --- | --- | ----------- | --- | --- | --- | --- |
Gapet i tabll 4.5 adresserer frekvensen og metoden for systemoppdateringer og funksjonell forbedring.
|       |              | Tabell | 4.5: Endringsparadigmet: |     |     | Periodisk     | til kontinuerlig |
| ----- | ------------ | ------ | ------------------------ | --- | --- | ------------- | ---------------- |
| AS IS | (Infor 13.4) |        |                          |     |     | TO BE (Cloud) |                  |
Systemoppdateringer gjennomføres som sjeldne, Cloud opererer etter et Evergreen-prinsipp med
omfattende og ressurskrevende prosjekter, som kontinuerlig forbedring (CI/CD). Oppdateringer
for eksempel ved migreringsprosjektet fra Movex og nye funksjoner rulles ut automatisk og hyppig
| i 2023 (Europris |                  | ASA, 2023). | Mellom  | disse    | pro- | av leverandøren. |     |
| ---------------- | ---------------- | ----------- | ------- | -------- | ---- | ---------------- | --- |
| sjektene         | forblir systemet | i en        | statisk | tilstand | med  |                  |     |
| voksende         | teknisk          | gjeld.      |         |          |      |                  |     |
| Identifisert     | gap:             |             |         |          |      |                  |     |
Endringsparadigme-gapet krever en organisatorisk omstilling fra å håndtere IT-oppgraderinger som
isolerteprosjekter,tilåutviklekapabiliteterforåabsorbereogutnytteenkontinuerligleveransemodell
| som en | integrert | del av daglig | drift. |     |     |     |     |
| ------ | --------- | ------------- | ------ | --- | --- | --- | --- |
Ansvarsgapet
Dette gapet ser på fordelingen av ansvar (intern kontroll til delt ansvar) for sikkerhet, tilgjengelighet og
infrastrukturforvaltning.
78

|              |       | Tabell | 4.6: Ansvarsgapet: |     | Intern kontroll | til delt ansvar |
| ------------ | ----- | ------ | ------------------ | --- | --------------- | --------------- |
| AS IS (Infor | 13.4) |        |                    |     | TO BE           | (Cloud)         |
Europrisharidaginterntansvarforheleteknologi- Cloud-basert drift bygger på en delt ansvars-
stabelen, fra fysisk sikkerhet i datasenteret til ap- modell (Shared Responsibility Model). Cloud-
plikasjonsforvaltning. Bedriften har etablert egne leverandør overtar ansvaret for sikkerheten
av
løsninger for dataeierskap utenfor Infors platt- infrastrukturen, mens Europris beholder ansvaret
form gjennom Databricks(Europris-kilde, 2026). for sikkerheten i systemet (data, tilgangsstyring
og konfigurasjon).
| Identifisert | gap: |     |     |     |     |     |
| ------------ | ---- | --- | --- | --- | --- | --- |
Ansvarsgapet innebærer at Europris må transformere IT-avdelingens rolle fra operativ drift og
maskinvarekontroll til strategisk leverandørstyring og overvåking av tjenestenivåavtaler (SLA).
| Integrasjons- | og  | tilpasningsgapet |     | (Clean | Core) |     |
| ------------- | --- | ---------------- | --- | ------ | ----- | --- |
Dette gapet kartlegger de arkitektoniske kravene til systemtilpasninger(modifikasjoner) og kommunika-
| sjon mellom  | satellittsystemer. |             |               |     |                      |            |
| ------------ | ------------------ | ----------- | ------------- | --- | -------------------- | ---------- |
|              |                    | Tabell 4.7: | Integrasjons- |     | og tilpasningsgapet: | Clean Core |
| AS IS (Infor | 13.4)              |             |               |     | TO BE                | (Cloud)    |
Dagens løsning inneholder 8 unike systemtilpas- En SaaS-modell krever en standardisert kjerne
ninger(Europris ASA, 2023). Integrasjoner mot (Clean Core), der tilpasninger må flyttes ut av
kritiske systemer som Relex og BestillingsWeb selve applikasjonskoden. Alle integrasjoner må
(som utgjør den største tekniske gjelden i system- kommunisere via moderne standarder som ION.
| landskapet)         | håndteres | via den             | on-premise |     | inte-  |     |
| ------------------- | --------- | ------------------- | ---------- | --- | ------ | --- |
| grasjonsplattformen |           | MEC(Europris-kilde, |            |     | 2026). |     |
| Identifisert        | gap:      |                     |            |     |        |     |
Integrasjons- og tilpasningsgapet utgjør det mest omfattende tekniske gapet, da samtlige eksisterende
MEC-integrasjoner og hardkodede koblinger må skrives om til en ny arkitektonisk standard for å
| muliggjøre | migrasjon. |     |     |     |     |     |
| ---------- | ---------- | --- | --- | --- | --- | --- |
79

| 4.3 Migrasjonsrisikoanalyse: |     |     | resultat |     | og  | funn |
| ---------------------------- | --- | --- | -------- | --- | --- | ---- |
Analysen er bygget opp etter de to perspektivene i leveransemetodikken. Makro sammenstiller generelle
migrasjonsrisikoer fra litteraturen. Case anvender disse funnene på Europris’ spesifikke teknologiske
premisser.
| 4.3.1 Generelle | migrasjonsrisikoer |            |           |                  |     |     |
| --------------- | ------------------ | ---------- | --------- | ---------------- | --- | --- |
|                 | Tabell             | 4.8: Funn: | Generelle | migrasjonsrisiko |     |     |
| KILDE           | FUNN               |            |           |                  |     |     |
(Haque & Fremhever tekniske og forretningsmessige risikofaktorer, deriblant avbrudd i
Rahman, 2021; tjenester (nedetid), datatap og sikkerhetsbrudd under migreringen
Kalu, 2024)
(EPRS, 2020) Europeiskebedriftermøtermanglendetillittilpersonvernoverforamerikanske
|     | leverandører, | særlig etter | Schrems | II-dommen |     |     |
| --- | ------------- | ------------ | ------- | --------- | --- | --- |
(Hustad mfl., Migrering fra tradisjonelle ERP-løsninger til cloud-baserte systemer kan
2020) være spesielt krevende for store organisasjoner med komplekse systemer,
noe som gjør migreringen svært dyr og tidkrevende. Migrasjonsrisikoen for
|     | ERP-systemer | eskalerer | grunnet |     |     | Embeddedness. |
| --- | ------------ | --------- | ------- | --- | --- | ------------- |
Infrastructural
(Hustad mfl., Migrering til cloud-tjenester kan endre IT-avdelingens rolle i organisasjoner
2025) betydelig. Denne endringen kan også påvirke kulturen i ulike avdelinger
ettersom hvert team tar i bruk sin egen forståelse av cloud-tjenester, noe
|     | som kompliserer | migreringsprosessen |     |     | ytterligere. |     |
| --- | --------------- | ------------------- | --- | --- | ------------ | --- |
(Jayakumar, Manglende oversikt over komplekse systemintegrasjoner kan føre til at til-
2025) synelatende urelaterte systemer feiler under migrering. Problemet oppstår
når avhengighetene forblir udokumenterte eller dårlig forstått, som kan lede
|     | til kaskadefeil | på tvers | av tilsynelatende |     | urelaterte | systemer. |
| --- | --------------- | -------- | ----------------- | --- | ---------- | --------- |
(Jayakumar, Inkonsekvent forståelse av migreringsmål, tidslinjer eller driftsmessige konse-
2025) kvenser blant interessenter. Når ulike enheter og team opererer med forskjel-
lige forventninger eller prioriteringer, kan migreringer lykkes teknisk, men
|     | mislykkes | organisatorisk. |     |     |     |     |
| --- | --------- | --------------- | --- | --- | --- | --- |
(Jayakumar, Lift-and-shift avapplikasjonerutenåmodernisereogautomatisereutviklings-
2025) og utrullingsprosessene, noe som sterkt begrenser verdien av cloud-
migreringen.
80

| Funn: Fallgruver | (pitfalls) | fra virkeligheten |            |                   |     |
| ---------------- | ---------- | ----------------- | ---------- | ----------------- | --- |
|                  | Tabell     | 4.9: Funn:        | Fallgruver | fra virkeligheten |     |
| KILDE            |            | FUNN              |            |                   |     |
(FelleskjøpetAgri,2021) Felleskjøpets ERP-prosjekt med Infor viser at leverandørforsinkelser,
prosjektstans og påfølgende kontraktsmessige uenigheter kan medføre
betydelig forsinkelse, kostnadsøkning og juridisk risiko i større sys-
temanskaffelser og migreringsprosjekter. Felleskjøpet ble dømt til å
betale ERP-leverandør Infor erstatning med 84 millioner kroner, med
|     |     | tillegg av renter, | og sakskostnader | på 50 millioner | kroner |
| --- | --- | ------------------ | ---------------- | --------------- | ------ |
(Lehmann, 2018) Den tyske lavpriskjeden LIDLs mislykkede SAP-implementering: Etter
sju år og en investering anslått til 500 millioner euro valgte LIDL å
avskrive hele prosjektet, grunnet systemets standardlogikk ikke lot seg
|     |     | tilpasse kjedens | spesifikke | og etablerte forretningsprosesser |     |
| --- | --- | ---------------- | ---------- | --------------------------------- | --- |
(Innovapte, 2019) For den amerikanske retail-giganten Target, førte en kombinasjon av
urealistiske tidsrammer, mangelfull data-validering og en feilslått ny-
etableringsstrategi til total operasjonell lammelse. Manuelle feil i over
75 000 produktdata lammet forsyningskjeden og distribusjonssentrene,
noe som resulterte i tomme butikkhyller, konkurs og et tap på ca. 7
milliarder dollar.
81

| 4.3.2 Case: | Migrasjonsrisikoanalyse |     |     |     | 7Rs |     |     |
| ----------- | ----------------------- | --- | --- | --- | --- | --- | --- |
Her presenteres migrasjonsrisikoene etter anvendelse av 7R. Fullstendig grafisk visualisering av resulta-
| tene er presentert | i vedlegg | A.5 |     |     |     |     |     |
| ------------------ | --------- | --- | --- | --- | --- | --- | --- |
Funn: Retain
|     |     | Tabell | 4.10: Funn: | 7Rs | Migrasjonsrisikoer: | Retain |     |
| --- | --- | ------ | ----------- | --- | ------------------- | ------ | --- |
Retain
Beskrivelse Dette alternativet innebærer å opprettholde dagens on-premise driftsmodell,
eventuelt med en ren maskinvareoppgradering (Tech 1.0 til Tech-2.0) til en
|     |     | kostnad | av om lag | 1 million | NOK (Europris-kilde, |     | 2026). |
| --- | --- | ------- | --------- | --------- | -------------------- | --- | ------ |
Gjennomførbarhet Krever minimal kortsiktig teknisk endring, da systemet og integrasjonene
fortsetter som i dag. Løser imidlertid ikke utfordringen med akkumulert
|     |     | teknisk | gjeld. |     |     |     |     |
| --- | --- | ------- | ------ | --- | --- | --- | --- |
Sannsynlighet Høy for teknisk blokkering, gitt at plattformen forventes å nå End-of-life
|     |     | (EOL) (Europris-kilde, |     | 2026). |     |     |     |
| --- | --- | ---------------------- | --- | ------ | --- | --- | --- |
Konsekvens Kritisk, med manglende leverandørstøtte på kjerneinfrastruktur vil ved et
eventuelt nedetidsscenario direkte ramme de ∼60 millioner årlige kunde-
transaksjonene.
Funn: Replatform
|     |     | Tabell 4.11: | Funn: 7Rs | Migrasjonsrisikoer: |     | Replatform |     |
| --- | --- | ------------ | --------- | ------------------- | --- | ---------- | --- |
Replatform
Beskrivelse Dette alternativet innebærer å flytte Infor M3 versjon 13.4 til cloud uten
omfattende omarbeiding av applikasjonskoden. Plattformen byttes, men
|     |     | funksjonaliteten | bevares |     | i størst mulig | grad. |     |
| --- | --- | ---------------- | ------- | --- | -------------- | ----- | --- |
Gjennomførbarhet Teknisk gjennomførbart, men begrenset av Clean Core-kravet. MEC-
integrasjoner må skrives om til ION, og eksisterende tilpasninger i M3-
|     |     | kjernen | må håndteres. |     |     |     |     |
| --- | --- | ------- | ------------- | --- | --- | --- | --- |
Sannsynlighet for driftsforstyrrelser i migreringsfasen grunnet kompleksiteten i å
Høy
|     |     | migrere | flere integrasjoner |     | til ION. |     |     |
| --- | --- | ------- | ------------------- | --- | -------- | --- | --- |
Konsekvens Kritisk. MEC er så sentralt i verdikjeden at et integrasjonsbrudd lammer
|     |     | all vareflyt. |     |     |     |     |     |
| --- | --- | ------------- | --- | --- | --- | --- | --- |
82

Funn: Refactor
| Tabell   | 4.12: Funn:   | 7Rs | Migrasjonsrisikoer: |     | Refactor |     |
| -------- | ------------- | --- | ------------------- | --- | -------- | --- |
| Refactor | /Re-architect |     |                     |     |          |     |
Beskrivelse Dette alternativet innebærer en full omskrivning av applikasjonskoden for å
utnytte cloud-native funksjonalitet, herunder Clean Core-arkitektur, ION-
| integrasjoner | og  | mikrotjenester. |     |     |     |     |
| ------------- | --- | --------------- | --- | --- | --- | --- |
Gjennomførbarhet Krever betydelig arkitektonisk omlegging. Samtlige MEC-integrasjoner må
skrives om, og alle 8 systemtilpasninger må erstattes av standardfunksjona-
| litet eller | PaaS-utvidelser. |     |     |     |     |     |
| ----------- | ---------------- | --- | --- | --- | --- | --- |
Sannsynlighet Høy for forsinkelser og kostnadsoverskridelser. LIDL-caset (Lehmann, 2018)
| illustrerer | risikoen | ved | omfattende | omskrivning. |     |     |
| ----------- | -------- | --- | ---------- | ------------ | --- | --- |
Konsekvens Kritisk. Feil i den nye arkitekturen kan lamme vareflyten på samme måte
som ved Replatform, men med lengre nedetid grunnet større kompleksitet.
Funn: Repurchase
| Tabell 4.13: | Funn: | 7Rs | Migrasjonsrisikoer: |     | Repurchase |     |
| ------------ | ----- | --- | ------------------- | --- | ---------- | --- |
Repurchase
Beskrivelse Dette alternativet innebærer å forlate Infor til fordel for en helt ny ERP-
leverandør.
Gjennomførbarhet Representerer det mest omfattende IT-prosjektet en bedrift kan gjennomføre.
Innebærer maksimal eksponering for fallgruvene identifisert av Panorama
| Consulting | Group | (2024) | og LIDL-caset |     | (Lehmann, | 2018). |
| ---------- | ----- | ------ | ------------- | --- | --------- | ------ |
Sannsynlighet Svært høy for kostnadsoverskridelser, grunnet behovet for total utskifting
| av teknologi, | prosesser |     | og kompetanse. |     |     |     |
| ------------- | --------- | --- | -------------- | --- | --- | --- |
Konsekvens Kritisk. Massiv kapitalbinding (CAPEX) og flerårig operasjonell risiko.
83

Funn: Rehost
|     | Tabell | 4.14: Funn: | 7Rs Migrasjonsrisikoer: |     | Rehost |
| --- | ------ | ----------- | ----------------------- | --- | ------ |
Rehost
Beskrivelse
Gjennomførbarhet Dette forutsetter at systemet kan flyttes til cloud uten endringer. cloud
krever Clean Core og ION-migrering, noe som gjør Rehost uanvendelig.
| Sannsynlighet | Ikke vurdert. |     |     |     |     |
| ------------- | ------------- | --- | --- | --- | --- |
| Konsekvens    | Ikke vurdert. |     |     |     |     |
Funn: Relocate
|     | Tabell 4.15: | Funn: 7Rs | Migrasjonsrisikoer: |     | Relocate |
| --- | ------------ | --------- | ------------------- | --- | -------- |
Relocate
Beskrivelse Migrere arbeidsbelastninger uten å påvirke pågående drift, omskrive appli-
|     | kasjonens | kildekode | eller anskaffe | ny maskinvare. |     |
| --- | --------- | --------- | -------------- | -------------- | --- |
Gjennomførbarhet Flytte infrastruktur mellom datasentre er lite relevant ved overgang til en
SaaS-modell.
| Sannsynlighet | vurdert. |     |     |     |     |
| ------------- | -------- | --- | --- | --- | --- |
Ikke
| Konsekvens | vurdert. |     |     |     |     |
| ---------- | -------- | --- | --- | --- | --- |
Ikke
Funn: Retire
|     | Tabell | 4.16: Funn: | 7Rs Migrasjonsrisikoer: |     | Retire |
| --- | ------ | ----------- | ----------------------- | --- | ------ |
Retire
| Beskrivelse | Avvikling | (Stop using) |     |     |     |
| ----------- | --------- | ------------ | --- | --- | --- |
Gjennomførbarhet Innebæreråavviklesystemet,noesomikkeeraktueltforetforretningskritisk
ERP-system.
| Sannsynlighet | vurdert. |     |     |     |     |
| ------------- | -------- | --- | --- | --- | --- |
Ikke
| Konsekvens | vurdert. |     |     |     |     |
| ---------- | -------- | --- | --- | --- | --- |
Ikke
84

| 4.3.3 Kvalitativ |     | risikomatrise |     |     | for migrasjonsalternativer |     |     |
| ---------------- | --- | ------------- | --- | --- | -------------------------- | --- | --- |
Basert på funnene i delkapittel 4.3, sammenstilles de fire vurderte 7R-alternativene i en risikomatrise
med sannsynlighet på den vertikale aksen og konsekvens på den horisontale aksen.
Tabell 4.17: Risikomatrise: Sannsynlighet × Konsekvens for 7R-alternativene
|     | Sannsynlighet |     |            |     |     | Konsekvens |             |
| --- | ------------- | --- | ---------- | --- | --- | ---------- | ----------- |
|     |               |     | Ubetydelig |     | Lav | Moderat    | Høy Kritisk |
Svært høy Repurchase
Høy Replatform
Refactor
Retain
Moderat
Lav
Svært lav
|              |               |         |          | Grønn     | = akseptabel  | risiko.  |                        |
| ------------ | ------------- | ------- | -------- | --------- | ------------- | -------- | ---------------------- |
|              |               |         |          |           | Gul = lav     | risiko.  |                        |
|              |               |         | Oransje  | = moderat | til           | høy. Rød | = kritisk.             |
|              |               | Rehost, | Relocate | og Retire | er ekskludert |          | (jf. delkapittel 4.3). |
| Vurdering av | alternativene |         |          |           |               |          |                        |
Alle fire vurderte alternativer har kritisk konsekvens. Brudd i Infor M3 eller MEC kan potensielt ramme
Europris’ ∼60 millioner årlig kundetransaksjoner eller forsyningskjeden til over 380 butikker (Europris,
| 2025a). Forskjellen | ligger | i sannsynlighet |     | og  | handlingsrom. |     |     |
| ------------------- | ------ | --------------- | --- | --- | ------------- | --- | --- |
Repurchase rangeres som kritisk (mørk rød). Sannsynligheten for kostnadsoverskridelser er svært høy,
og alternativet innebærer maksimal operasjonell og finansiell risiko. Det elimineres fra videre drøfting.
Retain,Replatformog Refactorhavneralleirødsonefordikonsekvensenavsystemsvikterkritiskog
sannsynligheten for problemer er høy. Forskjellen ligger i handlingsrommet: Retain utsetter problemet,
mens Replatform og Refactor kan mitigere risikoen gjennom gradvis overgang, parallelldrift og godt
forprosjekt.
| 4.4 Strategianalyse: |     |     |     | Resultater |     | og  | funn |
| -------------------- | --- | --- | --- | ---------- | --- | --- | ---- |
4.4.1 Forretningsmodellsanalyse
Her presenteres kartleggingen av Europris’ forretningsmodell. Fullstendig grafisk visualisering av resul-
| tatene er presentert | i   | vedlegg | A.2 |     |     |     |     |
| -------------------- | --- | ------- | --- | --- | --- | --- | --- |
85

|     |     |     |     | Tabell | 4.18: | BMC | funn: | Verdiløftet |     |     |     |
| --- | --- | --- | --- | ------ | ----- | --- | ----- | ----------- | --- | --- | --- |
Europris tilbyr sine kunder et bredt sortiment av varer til lave priser, under
Verdiløftet
|     |     | slagordet | Mer | til | overs. |     |     |     |     |     |     |
| --- | --- | --------- | --- | --- | ------ | --- | --- | --- | --- | --- | --- |
Lave priser, sterk markedsføring og kampanjemotor (Europris, 2025a, s.4), med dokumentert
| prisleder |     | av forbruksvarer |     | (Nettavisen) |     |     | (Europris, | 2025a, | s.12). |     |     |
| --------- | --- | ---------------- | --- | ------------ | --- | --- | ---------- | ------ | ------ | --- | --- |
Bredt sortiment av private label og merkevarer på tvers av produktkategorier(Europris, 2025a,
s.11).
Enkel, smart og effektiv handleopplevelse i tydelig definerte Shop-in-shop butikkutforming
| (Europris,  |        | 2025a,           | s.11). |     |                |     |     |              |         |         |            |
| ----------- | ------ | ---------------- | ------ | --- | -------------- | --- | --- | ------------ | ------- | ------- | ---------- |
|             |        |                  |        |     | er strukturert |     | for | å gi kundene | en klar |         | (Europris, |
| Kategori-og |        | produktkonsepter |        |     |                |     |     |              |         | Reasons | to go      |
| 2025a,      | s.11). |                  |        |     |                |     |     |              |         |         |            |
Bærekraft: ambisjon om netto null utslipp innen 2050, med godkjente klimamål fra Science
| Based | Targets |     | initiative | (SBTi) | (Europris, |     | 2025a, | s.11)           |     |     |     |
| ----- | ------- | --- | ---------- | ------ | ---------- | --- | ------ | --------------- | --- | --- | --- |
|       |         |     |            | Tabell | 4.19:      | BMC | funn:  | Nøkkelressurser |     |     |     |
Nøkkelressurser Europris’ forretningsmodell er avhengig av følgende kritiske ressurser for å
|     |     |     | levere | verdiløftet. |     |     |     |     |     |     |     |
| --- | --- | --- | ------ | ------------ | --- | --- | --- | --- | --- | --- | --- |
IT-systemer slik som Infor 13.4 (ERP), BestillingsWeb (innkjøp), AWS (cloud) (Europris-kilde,
2026) og et oppgradert ERP-system tilknyttet ÖoB-oppkjøpet (Europris, 2024a, s.22).
i cloud (Data Lake) uavhengig av systemleverandør (Europris-kilde, 2026).
Eget dataeierskap
Prognose- og planleggingsdata fra Relex Solutions (Europris-kilde, 2026)
e-CRM-system som tilbyr kunder god informasjon, samt brukes til å øke trafikk til de fysiske
| butikkene |     | (Europris, |     | 2024a, | s.21). |     |     |     |     |     |     |
| --------- | --- | ---------- | --- | ------ | ------ | --- | --- | --- | --- | --- | --- |
Innsiktsdata fra markedsundersøkelsesverktøy (brand tracker) får Europris overvåket
| kundeinteraksjoner |     |     | av  | Europris-merkevaren |     |     | (Europris, | 2025a, | s.41) |     |     |
| ------------------ | --- | --- | --- | ------------------- | --- | --- | ---------- | ------ | ----- | --- | --- |
(291 Europris-butikker i Norge (hvorav 2 Lekekassen-butikker) og 92
Fysisk butikknettverk
ÖoB-butikker i Sverige) som utgjør sentral infrastruktur for salg og distribusjon (Europris,
| 2025a,          | s.11) |     |              |          |          |            |            |         |        |     |     |
| --------------- | ----- | --- | ------------ | -------- | -------- | ---------- | ---------- | ------- | ------ | --- | --- |
| Høyautomatisert |       |     | sentrallager |          | i Moss   | (Europris, |            | 2025b). |        |     |     |
|                 |       |     | i            | Kina med | Tokmanni |            | (Europris, | 2025a,  | s.11). |     |     |
Felles innkjøpskontor
| En sterk      | merkevare |              | (Europris, |                | 2025a, | s.4). |            |        |       |     |     |
| ------------- | --------- | ------------ | ---------- | -------------- | ------ | ----- | ---------- | ------ | ----- | --- | --- |
| 5443          | ansatte   | (Europris,   |            | 2025a,         | s.4).  |       |            |        |       |     |     |
|               |           |              |            | (Shop-in-shop) |        |       | (Europris, | 2025a, | s.11) |     |     |
| Standardisert |           | butikkonsept |            |                |        |       |            |        |       |     |     |
86

Tabell 4.20: BMC funn: Nøkkelpartnere
Nøkkelpartnere Europris’ forretningsmodell er avhengig av strategiske partnerskap for å
understøtte innkjøp, distribusjon og drift.
Tokmanni: finsk retailer og samarbeidspartner innen innkjøp, som deler innkjøpskontor i Kina
(Europris, 2025a, s.11).
Franchise-takere: 21 selvstendige forhandlere i Norge (Europris, 2025a, s.15)
IT-leverandører: Infor (ERP), AWS (Cloud), Microsoft 365 (Europris-kilde, 2026)
Relex Solutions: Dataanalyse og prognose (Europris-kilde, 2026; RELEX Solutions, u.å.)
Postleveranse: Postnord og Helthjem (Europris, 2025b)
VIPPS, Klarna og Visa: Partnere for betalingsløsninger (Europris, 2025b)
Bærekraftpartnere: Green Dot, Amfori, Virke og Norwegian Retailers Environment Fund
(Europris, 2025a, s.41)
Tabell 4.21: BMC funn: Nøkkelaktiviteter
Nøkkelaktiviteter Europris’ aktiviteter er innrettet mot å understøtte lavprismodellen og
sikre produkttilgjengelighet (Europris, 2025a, s.11).
Hovedfunn:
Innkjøp i store volum direkte fra leverandører, primært via felles innkjøpskontor i Asia delt med
samarbeidspartner Tokmanni (Europris, 2025a, s.11)
Logistikk og distribusjon via sentrallager i Moss (Europris, 2025b)
Kategoristyring og butikkutforming: sortimenteterorganisertiklartdefinertebutikkonsepter
(Shop-in-Shop) som oppdateres jevnlig (Europris, 2025a, s.11)
Markedsføring og kampanjer: planlegge, utforme og gjennomføre kampanjer(Europris, 2024a,
s.10).
Bærekraftstiltak: avfallshåndtering,strømsparingogeffektiviseringavtransport(Europris,2020)
Direkte markedsføring: via e-CRM system ut mot kundeklubb (Europris, 2024a, s.21)
ÖoB-turnaround:
ERP-oppgraderingsprosjekt for ÖoB (Europris, 2024a, s.22)
Forbedring av butikkdrift og verdikjede (Europris, 2025a, s.12), med:
• Harmonisering av kategorisortiment
• Sammenkjøring av innkjøp, ved å stenge ÖoBs kjøpskontor og konsolidere med felles
innkjøpskontor med Tokmanni
• Forbedring av kundeopplevelse
Butikkombygging av 92 ÖoB-butikker: 4 gjennomført i 2025, med videre plan om 35-45 butikker
per år i 2026-2027 (Europris, 2025a, s.12)
87

|     |     |     | Tabell | 4.22: | BMC funn: | Kundesegmenter |     |
| --- | --- | --- | ------ | ----- | --------- | -------------- | --- |
Kundesegmenter Europris betjener i hovedsak prisbevisste forbrukere som søker bredt sort-
iment til lave priser (Europris, 2025a, s.12), som inndeles i primær- og
sekundærkunder.
Primærkunder:
Kunder som søker praktiske, smarte og rimelige handleopplevelser (Europris, 2025a, s.5)
Lojale klubbmedlemmer: ca. 4,6 millioner medlemmer i Mer-klubben (Europris, 2025a, s.4)
Svenske ÖoB-kunder: eksisterende kundebase i Sverige, med ambisjon om å tiltrekke nye kunde-
| segmenter | gjennom | butikkombygging |     |     | (Europris, |     | 2025a, s.17) |
| --------- | ------- | --------------- | --- | --- | ---------- | --- | ------------ |
Utover forbrukerne retter Europris seg mot bedriftsmarkedet gjennom en egen
Sekundærkunder:
B2B-portal, men ifølge Europris (2025a) utgjør dette en ubetydelig (”immaterial”) andel av de
totale inntektene. B2B er derfor et marginalt nisjesegment sammenlignet med det prisbevisste
privatmarkedet.
|     |     |     | Tabell | 4.23: | BMC funn: | Kunderelasjoner |     |
| --- | --- | --- | ------ | ----- | --------- | --------------- | --- |
Europrisopprettholderkunderelasjonergjennomflerekanalerogmekanismer
Kunderelasjoner
Lojalitetsprogram: Mer-klubben med ca. 4,6 millioner medlemmer (Europris, 2025a, s.4) brukes
for å levere målrettet markedsføring og kundeinformasjon (Europris, 2025a, s.30)
handleopplevelse: Butikkene er utformet for en enkel og effektiv handleopplevelse
Selvbetjent
| gjennom | tydelige | Shop-in-shop-konsepter |     |     |     | (Europris, | 2025a, s.11) |
| ------- | -------- | ---------------------- | --- | --- | --- | ---------- | ------------ |
Kundekommunikasjon: via sosiale medier, nyhetsbrev, nettsider og løpesedler, i tillegg til
| kundeservice | over | email | og telefon |     | (Europris, | 2025a, | s.41) |
| ------------ | ---- | ----- | ---------- | --- | ---------- | ------ | ----- |
Kundeservicesenter: Reklamasjon og retur håndteres i butikk og via kundeservicesenter (e-post,
| telefon | og nettkanal) |     | (Europris, | 2025a, | s.108) |     |     |
| ------- | ------------- | --- | ---------- | ------ | ------ | --- | --- |
88

|     |          |          | Tabell | 4.24:   | BMC | funn: Kanaler |
| --- | -------- | -------- | ------ | ------- | --- | ------------- |
|     | Europris | når sine | kunder | gjennom |     | sine kanaler. |
Kanaler
butikker: 291 Europris-butikker i Norge (hvorav 2 Lekekassen-butikker) og 92 ÖoB-
Fysiske
| butikker | i Sverige | (Europris, |     | 2025a, | s.11) |     |
| -------- | --------- | ---------- | --- | ------ | ----- | --- |
E-handel: Lekekassen og Strikkemekka utgjør konsernets Pure play-portefølje og er de to hoveds-
kanalene for netthandel, i tillegg til Europris’ nettside (Europris, 2025a, s.11)
Nettside: som informasjons- og markedsføringskanal, med funksjonalitet for
www.europris.no
| produktinformasjon |     | og  | kundeservice |     |     |     |
| ------------------ | --- | --- | ------------ | --- | --- | --- |
Digitale markedsføringskanaler: sosiale medier, nyhetsbrev og løpesedler (Europris, 2025a,
s.41)
Reklame: Kundeaviser og reklameannonseringer i avis (Europris, 2026)
Europris Kundeapp: digital kanal for handel, MER-klubb og kundeservice (Europris, 2024b)
Europris Bedrift: dedikert B2B-kanal med netthandel og kundefordeler (Europris, 2026)
|     |     | Tabell |     | 4.25: BMC | funn: | Kostnadsstruktur |
| --- | --- | ------ | --- | --------- | ----- | ---------------- |
Kostnadsstruktur Europris opererer med en kostnadsdrevet forretningsmodell (cost-driven),
der målet er å minimere kostnader for å opprettholde lavest mulig priser
|     |     | til kunde |     | (Europris, | 2025a, | s.11). |
| --- | --- | --------- | --- | ---------- | ------ | ------ |
Hovedfunn:
| Kapitalinvesteringer |     | (CAPEX): |     |     |     |     |
| -------------------- | --- | -------- | --- | --- | --- | --- |
Nye butikker, relokasjon og modernisering/remodelering: NOK 5,6–6,6 mill. per butikk
| Kategoriutvikling: |                 | NOK | 25-35 | million    | årlig      |              |
| ------------------ | --------------- | --- | ----- | ---------- | ---------- | ------------ |
| IT                 | og vedlikehold: | NOK | 50    | mill årlig | (Europris, | 2025c, s.32) |
Faste kostnader: Konsumprisjusterte (CPI) leiekontrakter (Europris, 2025c, s.32)
kostnader: varekjøp (COGS) (NOK 8799 mill. i 2025) (Europris, 2025a, s.9) Stor-
Variable
driftsfordeler gjennom direkte voluminnkjøp fra leverandører og felles innkjøpskontor med
Tokmanni er en sentral mekanisme for å holde disse enhetskostnadene nede (Europris, 2025a,
s.11)
(OPEX): NOK 3700 mill., tilsvarende 24,9% av omsetning (Europris, 2025a,
Driftskostnader
s.9)
Logistikk- og distribusjonskostnader: Strømlinjeformet logistikk og effektiv distribusjon er
en del av bedriftens kosteffektive forretningsmodell (Europris, 2025a, s.11).
Butikkombygging av 35-45 butikker per år i 2026-2027 er det estimert ca. SEK
ÖoB-turnaround:
2,5 mill. i CAPEX per butikk, samt tapt salg og økt OPEX i ombyggingsperioden (Europris, 2025c,
s.11–12) Disse kostnadene forventes å nullstille underliggende resultatforbedring i Sverige i 2026
| (Europris, | 2025a, s.17) |     |     |     |     |     |
| ---------- | ------------ | --- | --- | --- | --- | --- |
89

|     |     | Tabell | 4.26: BMC | funn: Inntektsstrøm |
| --- | --- | ------ | --------- | ------------------- |
Inntektsstrømmene oppstår som følge av verdiløftet Europris tilbyr sine kunde-
Inntektsstrøm
segment.
|     | (retail): | NOK 14097 | mill. (Europris, | 2025a, s.9) |
| --- | --------- | --------- | ---------------- | ----------- |
Butikksalg
Engrossalg (wholesale) til franchisebutikker: NOK 643 mill. (Europris, 2025a, s.9, s.50)
Pure play-selskapene (Lekekassen og Strikkemekka): NOK 828 mill. (Europris, 2025a, s.15)
|     |     | (fees): NOK | 69 mill. (Europris, | 2025a, s.150) |
| --- | --- | ----------- | ------------------- | ------------- |
Franchiseavgifter
Private-label:produkteneerdesignetforåreflekterekundenespreferanser,ogbidrartilkonsernets
| konkurranseevne |     | og lønnsomhet | (Europris, | 2025a, s.11). |
| --------------- | --- | ------------- | ---------- | ------------- |
90

| 4.4.2 | Funn om | Europris’ |     | strategi |     |     |
| ----- | ------- | --------- | --- | -------- | --- | --- |
Her presenteres kartleggingen av Europris’ strategi. Fullstendig grafisk visualisering av resultatene er
| presentert | i vedlegg  | A.3    |       |                  |              |           |
| ---------- | ---------- | ------ | ----- | ---------------- | ------------ | --------- |
| 1. Formål  | (Purpose)  |        |       |                  |              |           |
|            |            | Tabell | 4.27: | Strategipyramide | funn: Formål | (Purpose) |
|            | Pyramidens | første | nivå: | Formål (Purpose) |              |           |
Misjon Europris bruker ikke begrepet misjon eksplisitt i sine årsrapporter, men bedriftens overordnede
|     | formål og | kundeløfte | er slagordet | «Mer | til overs» (Europris, | 2025b). |
| --- | --------- | ---------- | ------------ | ---- | --------------------- | ------- |
I praksis fungerer kundeløftet som selskapets misjon, siden kjernen i forretningsmodellen er å drive
kostnadseffektivt for å kunne tilby lave priser og et bredt sortiment, slik at kundene får nettopp
|     | mer til | overs i hverdagen |     | (Europris, 2025a, | s.11). |     |
| --- | ------- | ----------------- | --- | ----------------- | ------ | --- |
Verdier Europris bygger bedriften på verdiene enkelhet og klarhet, som gjenspeiles i kommunikasjon og drift
|     | på tvers | av organisasjonen |     | (Europris, 2024a, | s.98). |     |
| --- | -------- | ----------------- | --- | ----------------- | ------ | --- |
Visjon Europris har som visjon å bli det foretrukne valget for kunder som søker en praktisk, smart og
rimelig handleopplevelse, og bærekraft er en grunnleggende strategikomponent og er tilknyttet
|     | visjonen | (Europris, | 2025a, | s.11). |     |     |
| --- | -------- | ---------- | ------ | ------ | --- | --- |
91

2. Strategi (Strategy)
Tabell 4.28: Strategipyramide funn: Strategi (Strategy)
Pyramidens andre nivå: Strategi (Strategy)
Intensjon Posisjon som ledende nordisk aktør innen lavprisdetaljehandel og en vellykket ÖoB-
turnaround (Europris, 2025a, s.11–12). Langsiktige ambisjoner:
Levere sammenlignbar (like-for-like) vekst over markedet over tid
Åpne gj. fem nye Europris-butikker per år
ÖoB: SEK 5 mrd. i omsetning med 5% EBIT-margin innen 2028
Øke EBIT-margin over tid
Utbetale utbytte: 50-60% av nettoresultatet, med effektiv balanse
Redusere utslipp til 0 innen 2050 i tråd med Paris-avtalen(Europris, 2025a, s.52)
Drivere Fire strategiske fokusområder (Europris, 2025a, s.11):
1. Styrke pris- og kostnadsposisjon
2. Forbedre kundeopplevelsen
3. Drive kundevekst
4. Handle ansvarlig (acting responsibly)
ÖoB-turnarounden: tre drivere identifisert (Europris, 2025a, s.12):
1. Kategorisharmonisering og felles innkjøp
2. Styrke gjennomføring på tvers av verdikjeden
3. Forbedre kundeopplevelsen
Tilretteleggere
IT-systemer: Infor M3 (ERP), AWS (cloud), Microsoft 365 og Relex Solutions (Europris-
kilde, 2026)
Databricks/Data Lake: eget dataeierskap i cloud-en uavhengig av systemleverandør, som
reduserer vendor lock-in (Europris-kilde, 2026)
Høy automatisert sentrallager i Moss (Europris, 2025b)
Felles innkjøpskontor med Tokmanni for kostnadseffektivt innkjøp og pris- og kostnadspo-
sisjon (Europris, 2025a, s.11)
BI-toolbox støtter rapportering og analyse (Europris, 2024a, s.13)
5443 ansatte med erfaring fra lavprisdetaljhandel tilrettelegger for strategigjennomføring
(Europris, 2025a, s.4–12)
e-CRM for personalisert direkte markedsføring (Europris, 2024a, s.21).
Bredt sortiment for tilpasning til konkurransesituasjonen (Europris, 2025a, s.30)
Butikklager som buffer mot forstyrrelser i forsyningskjeden (Europris, 2025a, s.31)
92

3. Utførelse (Execution)
Tabell 4.29: Strategipyramide funn: Utførelse (Execution)
Pyramidens tredje nivå: Utførelse (Execution)
Mål Følgende mål, planer og initiativer er iverksatt for å realisere konsernets strategi:
35-45 ombygginger per år i 2026–2027 (Europris, 2025a, s.12)
Etablere ÖoB som attraktivt sesongbasert handelsdestinasjon (Europris, 2025a, s.12)
Øke butikktrafikk via målrettet markedsføring og kundeinformasjon fra digital kanaler (Europris,
2025a, s.30)
Digitale initiativer for å øke kundefrekvensen, styrke lønnsomheten og forbedre kundeopplevelsen
ved fysiske og digitale kanaler (Europris, 2025a, s.11).
Redusere cyberrisiko og øke systemabilitet fra IT-investeringer (Europris, 2025a, s.31)
Klimahandlingsplan for nullutslipp innen 2050 (Europris, 2025a, s.12–13)
KPI-er Strategisk fremgang målt gjennom følgende prestasjonsindikatorer:
Like-for-like vekst: oppnådd 6,3% i 2025 (Europris, 2025a, s.15)
EBIT-margin (Norge): øke driftsresultatmargin (operation profit margin) over tid (Europris, 2025a,
s.12–15)
EBIT-margin (Sverige): 5% innen 2028 (3,7% i 2025) (Europris, 2025a, s.12–17)
Driftskostnader omsetning (Opex-to-sales): 24,9% i 2025 (Europris, 2025a, s.9)
Snitt på 5 nye butikker årlig (Europris, 2025a, s.12), med 8 godkjente åpninger i 2026 (Europris,
2025a, s.15).
ÖoB omsetning SEK 5 mrd. innen 2028 (Europris, 2025a, s.12)
Test Strategikommunikasjon:
Transparent rapportering av strategi og resultater til Oslo Børs (newsweb) og investorsider
Styret mottar månedlig finans- og driftrapporter fra CEO med kvartalvis gjennomgang(Europris,
2025a, s.25)
Interne retningslinjer kommuniserer strategiske prioriteringer på tvers av bedriften (Europris,
2025a, s.21)
Strategitesting:
Årlig revisjon av initiativer, strategiske mål og risiko i ledergruppen og styret (Europris, 2025a,
s.29–36)
Løpende konkurrentanalyse og prisundersøkelser tester prisstrategi og konkurransedyktighet (Euro-
pris, 2025a, s.30)
brand tracker overvåker kundeopplevelse av Europris-merkevaren (Europris, 2025a, s.41)
Intern strategiforankring via årlige ansatteundersøkelser, personalmøter og intranet (Europris,
2025a, s.41)
93

| 4.5 | Kostnadsfaktoranalyse: |     | resultater | og funn |
| --- | ---------------------- | --- | ---------- | ------- |
I denne seksjonen presenteres de konkrete funn fra kostnadsfaktoranalysen som identifiserer de ulike
kostnadsfaktorer for driftmodellene on-premise og cloud og gapet mellom dem.
Tabell 4.30: Forhåndinvesteringer for On-premise ERP og Cloud-ERP
| On-Premise |     |     | Cloud |     |
| ---------- | --- | --- | ----- | --- |
Stor forhåndsinvestering i maskinvare og infra- Ingen forhåndsinvestering i maskinvare
struktur
| Kostnadsendring: | Forhåndinvesteringer |     |     |     |
| ---------------- | -------------------- | --- | --- | --- |
Investeringsbehovet for fysisk infrastruktur elimineres og overføres til løpende kostnader. Undersøkelsen
viser at tradisjonelle on-premise løsninger krever store forhåndsinvesteringer i maskinvare og lokaler (se
4.30 ) (Jaiswal, 2025; Katuri, 2025; Kinnunen & Kinnunen, 2025; Mhaskey, 2025; Rosati & Lynn, 2020;
Singh, 2025). Videre viser undersøkelsen at en overgang til cloud-løsning eliminerer behovet for fysisk
maskinvare og infrastruktur, og krever derfor ingen forhåndsinvesteringer i maskinvare og infrastruktur
(Bonthu, 2025; Hohpe, 2020; Jaiswal, 2025; Katuri, 2025; Kinnunen & Kinnunen, 2025; Mhaskey, 2025)
Tabell 4.31: Programvarelisenskostnader for On-premise ERP og Cloud-ERP
| On-Premise |     |     | Cloud |     |
| ---------- | --- | --- | ----- | --- |
Anskaffelseskostnad for programvarelisens. Lisenser innbakt i abonnementsmodellen(SaaS),
|                  |                     |     | forutsigbare | priser |
| ---------------- | ------------------- | --- | ------------ | ------ |
| Kostnadsendring: | Programvarelisenser |     |              |        |
Analysen viser at ved on-premise-løsninger er det vanlig med eierskapsmodell ved evigvarende program-
varelisenser som krever store engangskostnader (Jaiswal, 2025; Kinnunen & Kinnunen, 2025; Mhaskey,
2025; Rosati & Lynn, 2020). Ved overgang til cloud-løsning, vil eierskapsmodellen essensielt endres fra
eie til leie, og kostnadsendringen går fra store engangskostnader til fleksible, utjevnede og forutsigbare
lisenskostnader i driftsbudsjettet (Bonthu, 2025; Hohpe, 2020; Kinnunen & Kinnunen, 2025; Mhaskey,
| 2025; Rosati | & Lynn, 2020; | Singh, 2025). |     |     |
| ------------ | ------------- | ------------- | --- | --- |
Tabell 4.32: Drift- og vedlikeholdskostnader for On-premise ERP og Cloud-ERP
| On-Premise |     |     | Cloud |     |
| ---------- | --- | --- | ----- | --- |
Faste kostnader til fasiliteter, personell for ma- Driftes av leverandøren og ingen direkte kost-
nueltmaskinvarevedlikeholdogavhending,samt nader, utenom forbruk.
| årlige vedlikeholdsavgifter. |     |     |     |     |
| ---------------------------- | --- | --- | --- | --- |
94

| Kostnadsendring: |     | Drift og vedlikehold |     |     |     |
| ---------------- | --- | -------------------- | --- | --- | --- |
Undersøkelsen viser at faste utgiftene til fasiliteter og manuelt vedlikehold som forekommer ved on-
premise-løsning forsvinner etter overgang til cloud-basert løsning, da drift av fysisk infrastruktur
overtas av leverandøren. Kostnadsendringen viser seg derfor å bestå av en direkte eliminering av
vedlikeholdskostnader, men krever at bedriften etablerer stram intern forbruksstyring for å unngå
uforutsette utgifter knyttet til skaleringsbruken (Bonthu, 2025; Katuri, 2025; Mhaskey, 2025; Rosati &
| Lynn, 2020; | Singh, 2025). |     |     |     |     |
| ----------- | ------------- | --- | --- | --- | --- |
Tabell 4.33: Implementeringskostnader for On-premise ERP og Cloud-ERP
| On-Premise |     |     |     | Cloud |     |
| ---------- | --- | --- | --- | ----- | --- |
Krever kostnader til fysisk montering og konfi- Leverandørstyrt (multi-tenant) Infrastruktur
gurasjon over tid før systemet er i drift kan raskt rulles ut
| Kostnadsendring: |     | Implementering |     |     |     |
| ---------------- | --- | -------------- | --- | --- | --- |
Undersøkelsene viser at der on-premise-løsninger krever kostnader for ressurser til fysisk montering og
konfigurasjon over tid før implementering (Hustad mfl., 2020; Jaiswal, 2025; Katuri, 2025; Kinnunen
& Kinnunen, 2025), er implementeringsfasen leverandørstyrt og betydelig kortere ved cloud-løsning.
Kostnadsendringer speiles derfor av reduserte lønns- og implementeringsprosjektkostnader, noe som
potensielt gir raskere ROI (Return Investment) (Hustad mfl., 2020; Jaiswal, 2025; Katuri, 2025;
on
| Kinnunen   | & Kinnunen, | 2025; Mhaskey,          | 2025; Rosati | & Lynn,    | 2020).           |
| ---------- | ----------- | ----------------------- | ------------ | ---------- | ---------------- |
|            | Tabell      | 4.34: Nedetidskostnader | for          | On-premise | ERP og Cloud-ERP |
| On-Premise |             |                         |              | Cloud      |                  |
Kostnader til gjenoppretting ved nedetid grun- Riktig konfigurert kan gi høy oppetid (SLA 99,9
net feil på egen IT-infrastruktur. %) og nedetidskostnader er innbakt i abonne-
ment.
| Kostnadendring: | Nedetidrisiko |     |     |     |     |
| --------------- | ------------- | --- | --- | --- | --- |
Analysen påpeker at de direkte og indirekte kostnadene tilknyttet maskinvarefeil og nedetid ved on-
premise-løsninger, ofte er nedetidsårsak (hardware, strøm, cyber-security angrep), dedikert IT-ressurser
for å håndtere manuelle oppdateringer og manuell gjenoppretting (Jaiswal, 2025; Katuri, 2025; Mhaskey,
2025).Vedmigreringredusereskostnadsbildetbetydeligsidenfeilsøkingenoggjenopprettingenhåndteres
av leverandør (Bonthu, 2025; Hohpe, 2020; Jaiswal, 2025; Rosati & Lynn, 2020).
95

Tabell 4.35: Skalerbarhetskostnader for On-premise ERP og Cloud-ERP
| On-Premise |     |     | Cloud |
| ---------- | --- | --- | ----- |
Kapasitetsøkning krever nye maskinvareinveste- Fleksibel skalering (pay as you go)
ringer
| Kostnadsendring: | Skalerbarhet |     |     |
| ---------------- | ------------ | --- | --- |
Undersøkelsen viser at behovet for kostbare maskinvareinvesteringer for å håndtere vekst, skalering og
økt kapasitet for on-premise er tidskrevende og kostbart (Jaiswal, 2025; Mhaskey, 2025). Ved migrering
til cloud-basert løsning kan skaleringskostnader i form av maskinvareinvesteringer elimineres. Siden
skaleringen skjer fleksibelt, kan dette gjøres helt uten nye fysiske installasjoner, og kostnadene styres
utelukkende av faktisk forbruk (Jaiswal, 2025; Katuri, 2025; Mhaskey, 2025).
Tabell 4.36: Opplæringskostnader for On-premise ERP og Cloud-ERP
| On-Premise |     |     | Cloud |
| ---------- | --- | --- | ----- |
Kostnad for kontinuerlig opplæring i manuelt Innebygd supportinfrastruktur, mulighet for
| server-vedlikehold | og egne, | skreddersydde | opp- opplæringspakker |
| ------------------ | -------- | ------------- | --------------------- |
sett
| Kostnadsendring: | Opplæring |     |     |
| ---------------- | --------- | --- | --- |
Kostnadene skifter fokus fra å rekruttere og lære opp ansatte i manuelt maskinvarevedlikehold, til å
hente ut verdien av leverandørens standardiserte supportinfrastruktur. Opplæringsbudsjettet endres
dermed mot optimalisering fremfor drift (Jaiswal, 2025; Rosati & Lynn, 2020; Singh, 2025).
Tabell 4.37: Kostnader for sikkerhet og backup for On-premise ERP og Cloud-ERP
| On-Premise |     |     | Cloud |
| ---------- | --- | --- | ----- |
Krever direkte investeringer i dedikerte sikker- Standardisert sikkerhet og sikkerhetskopiering
hetssystemer og programvare, ressurser og sik- driftes og styres leverandøren.
kerhetsoppgraderinger.
| Kostnadsendring: | Sikkerhet | og backup |     |
| ---------------- | --------- | --------- | --- |
Undersøkelsen viser at infrastruktursikkerhet og sikkerhetskopiering for on-premise-systemer krever
direkte investeringer i dedikert sikkerhetsutstyr, programvare og interne IT-ressurser til sikkerhetsarbeid,
samt vedlikehold av sikre programvarekonfigurasjoner og distribusjon av sikkerhetsoppdateringer
på ulike tekniske lag (Jaiswal, 2025; Kinnunen & Kinnunen, 2025; Rosati & Lynn, 2020). Disse
kostnadsinvesteringene vil elimineres ved en migrering til cloud-baserte løsninger, da de er inkludert som
en standardisert tjeneste, noe som også overfører den tekniske og økonomiske byrden til leverandøren
96

(Jaiswal, 2025; Rosati & Lynn, 2020).
Tabell 4.38: Compliance-kostnader for On-premise ERP og Cloud-ERP
On-Premise Cloud
Krever kostnader tilknyttet interne sikkerhets- Standardisert compliance overholdes av leveran-
revisjoner, juridisk rådgivning og tilpasninger, dør, men juridiske kostnader kan vedvare.
samt datarensing
Kostnadsendring: Compliance
Kostnadsendringene ligger i besparelser i ressurser tilknyttet interne Compliance-revisjoner og manuelle
tilpasninger av lovkrav (Jaiswal, 2025; Katuri, 2025). Ettersom cloud-leverandør tilbyr standardisert og
forhåndsdokumentert Compliance på plattformnivå, reduseres kostnader til ekstern juridisk og teknisk
rådgivning, vurderinger og evalueringer (Jaiswal, 2025; Rosati & Lynn, 2020).
97

4.5.1 Kostnadsfaktoranalyse: Ytterligere funn
Under gjennomføringen av kostnadsfaktoranalysen (se seksjon 4.5) ble det identifisert ytterligere
kostnadsfaktorer i kildegrunnlaget. Selv om disse funnene falt utenfor de forhåndsdefinerte kostnads-
kategoriene, anses de som avgjørende for å opprettholde det helhetlige kostnadsperspektivet som
TCO-rammeverket (Total Cost of Ownership) krever. For å sikre en komplett analyse som fanger opp
de reelle økonomiske konsekvensene ved en migrering, presenteres disse funnene her.
Skjulte og usynlige kostnader
Tabell 4.39: Skjulte og usynlige kostnader
KILDE FUNN
(Haque & Utfordring ved fremveksten av skjulte eller usynlige kostnader ved cloud-
Rahman, 2021; driftmodell, slik som nedetid, leverandørstøtte, ytelsesvariabilitet, Vendor
Hohpe, 2020; lock-in, nedetid og implementering- og integrasjonskostnader i TCO-
Jaiswal, 2025; beregninger. Samtlige kilder påpeker nødvendigheten ved å ta disse kostnade-
Singh, 2025) neibetraktningnårmanvurdererdemuligepåvirkningenepåkostnadsbildet,
og bør derfor innlemmes i den økonomiske modellen.
(Haque & Tilfeller med et stort migrasjonsomfang (målt ved Cloud Migration Footprint
Rahman, 2021, Index) rapporterer ofte om høyere ytelse, men opplever samtidig et større
s.181–193) press fra skjulte kostnader sammenlignet med mindre prosjekter. Målinger
fra samme viser at skjulte kostnader ofte er like store som besparelser. 22,9
% av respondenters økonomiske fordeler blir oppspist av skjulte kostnader,
tross ytelsesforbedringer.
(Hohpe, 2020) Skjulte kostnader kan oppstå i rekruttering, hvor kostnadene ved å finne de
rette talentene er høy, da man må sile gjennom svært mange kandidater for å
finne de gode. Friksjon fra dårlig utstyr og infleksibel support kan jage bort
talenter, som kan føre til at dyre nyansettelser slutter før de har levert verdi.
(Hohpe, 2020) Enhverkostnadsomikkeuttrykkeligfremkommersomenbudsjettpost,antas
å være null.
98

Overdimensjonering av ressurser
| Tabell 4.40: | Overdimensjonering | av ressurser |     |
| ------------ | ------------------ | ------------ | --- |
KILDE FUNN
(Singh, 2025) Tradisjonell on-premise IT-infrastruktur har historisk sett krevd massive
investeringer, hvor man bevisst overdimensjonerer maskinvaren for å være
sikker på at systemet tåler fremtidig vekst eller uventede belastningstopper.
Kopieres det gamle on-premise-oppsettet til cloud, vil man lide under at
| overdimensjonering | og underutnyttelse | av  | ressurser vedvarer. |
| ------------------ | ------------------ | --- | ------------------- |
(Hohpe, 2020; Programvareleverandører kan oppgi høyere ressurskrav enn nødvendig for å
Singh, 2025) unngå fremtidige ytelsesdiskusjoner, noe som tvinger kunden til unødvendige
maskinvareanskaffelser. Selv i cloud-miljøer, hvor et «pay-as-you-go»-konsept
teoretiskmuliggjørspesifikkkostnadssporing,fortsettermangeorganisasjoner
| å overdimensjonere | som følge | av manglende | innsikt. |
| ------------------ | --------- | ------------ | -------- |
99

Planleggingsfeil og estimeringsutfordringer
Tabell 4.41: Planleggingsfeil og estimeringsutfordringer
KILDE FUNN
(Bonthu, 2025) 70 % av Implementeringprosjekter av ERP-systemer overskrider fastsat-
te budsjetter og forventede tidsrammer. Overskridelsene forårsakes typisk
av mangelfull planlegging, utilstrekkelig ressurstilgang og komplekse in-
tegrasjonsutfordringer mot utdatert infrastruktur (legacy-systemer), samt
fraværende beredskapsplan fra manglende retningslinjer for feilhåndtering.
(Hohpe, 2020) Innsatsestimater er ofte svært unøyaktige, ettersom at migrering avviker
vesentlig fra ordinær drift. Å utelukkende øke arbeidsbelastningen for å
overholde urealistiske estimater er ikke bærekraftig for å opprettholde migre-
ringshastigheten. Systematisk koordinering av avhengigheter og kontinuerlig
oppdatering av tidsplaner krever i stedet dedikerte ressurser, og utgjør i seg
selv en fulltids kjerneaktivitet under en migrering.
(Rosati & Lynn, Nettbaserte TCO-kalkulatorer fra cloud-leverandører er lett tilgjengelig for
2020) sine kunder, men kalkulatorene kan fokusere på relativt enkle, håndgripelige
beregninger av driftskostnader og kan derfor gi et delvis bilde av kostnadene
og fordelene som genereres av nettskytjenester. De kan derfor under- eller
overestimere de økonomiske utfallene av cloud-investeringer.
(Katuri, 2025) Organisasjoner som allokerer minimum 12 % av det totale prosjektbudsjettet
til innledende forundersøkelser, oppnår 52,4 % høyere avkastning på investe-
ringen (ROI)
(Hohpe, 2020) Organisasjoner og leverandører legger ofte til grunn urealistiske løfter, som
umiddelbare kostnadsreduksjoner på 30 % eller 99,99 % oppetid for utdaterte
applikasjoner, samt en friksjonsfri digital transformasjon. Slike overoptimis-
tiske ambisjoner tåkelegger det faktiske risikobildet og skaper en fundamental
forventningsbrist mellom prosjektets budsjetter og dets reelle utfall.
100

5 Diskusjon
Kapittelet presentere tolkninger og drøftinger av funnene fra kapittel 4 opp mot teoretisk rammeverk
og forskningsspørsmålene, før kapittelet avsluttes med evalueringer om oppgavens styrker og svakheter,
| implikasjoner | og     | anbefalinger           | for veien videre. |     |
| ------------- | ------ | ---------------------- | ----------------- | --- |
| Kapittelet    | har    | følgende inndeling:    |                   |     |
| Drøfting      | rettet | mot forskningsspørsmål |                   | 1   |
Drøfting av resultater fra driftmodellanalyse og migrasjonsrisikoanalysen, med fokus på trusselfaktorer
| og potensielle | gevinster | presentert             | i kapittel | 5.1–5.1.3 |
| -------------- | --------- | ---------------------- | ---------- | --------- |
| Drøfting       | rettet    | mot forskningsspørsmål |            | 2         |
Diskusjon av funn fra strategianalysen, med fokus på strategisk posisjon og bedriftens fremtidige
| ambisjoner | presentert | i kapittel             | 5.2–5.2.3 |     |
| ---------- | ---------- | ---------------------- | --------- | --- |
| Drøfting   | rettet     | mot forskningsspørsmål |           | 3   |
Drøfting av resultater fra kostnadsfaktoranalysen supplert med ytterligere funn, med fokus på endringer
| i kostnadsfaktorer |          | i en migrering  | presentert | i kapittel 5.3–5.3.6 |
| ------------------ | -------- | --------------- | ---------- | -------------------- |
| Videre             | drøfting | og anbefalinger |            |                      |
Diskusjon av alternative tolkninger, oppgavens relevans, styrker og svakheter, samt anbefalinger
| presentert   | i kapittel | 5.4           |     |     |
| ------------ | ---------- | ------------- | --- | --- |
| Refleksjoner |            | av prosjektet |     |     |
Avsluttende refleksjoner av prosjektet, samarbeidet, læring og måloppnåelse presentert i kapittel 5.5
101

5.1 FS1: Trusselfaktorer og potensielle gevinster
5.1.1 Trusselfaktorer
Arkitektoniske trusler: tilpasninger og integrasjoner
Den mest konkrete tekniske trusselen er tilknyttet Europris’ eksisterende systemtilpasninger og integra-
sjonsarkitektur. I 2023 reduserte bedriften aktivt sin teknisk gjeld fra 60–70 modifikasjoner ned til kun
åtte i selve applikasjonskoden under arkitekturløftet i 2023 (Europris-kilde, 2026). Integrasjoner mot
kritiske systemer som Relex og BestillingsWeb håndteres via den on-premise-baserte integrasjonsplatt-
formen MEC. Spesielt BestillingsWeb, som utgjør et sentralt element i Europris’ verdikjede, er preget av
harde koblinger og representerer den største gjenværende teknisk gjelden i systemlandskapet (Europris-
kilde, 2026). En overgang til cloud krever at samtlige integrasjoner skrives om til cloud-standarden ION,
og at de gjenværende åtte tilpasningene flyttes ut av applikasjonskjernen for å oppnå et fullstendig
Clean Core-prinsipp, der antallet tilpasninger i kjernen er null (4.7).
Litteraturen inneholder flere advarende eksempler på hva som kan skje når spesialtilpassede ERP-
løsninger tvinges inn i standardiserte cloud-miljøer. I tabell 4.9 identifiserte analysen et fremtredende
case er den tyske lavpriskjeden LIDL, som måtte avskrive et SAP-prosjekt til en verdi av 500 millioner
euro fordi spesialprosesser ble tvunget inn i en standardløsning uten tilstrekkelig forarbeid. For Europris
innebærer dette at feil i oversettelsen fra MEC til ION ikke bare er en teknisk utfordring, men en trussel
mot selve vareflyten.
Ekspertintervjuet støtter dette risikobildet, fremhever arkitektur-tvang som den største fallgruven, og
fraråder omfattende refaktorering av legacy ERP-systemer før migrering til cloud. I stedet anbefales
as-is-migrering med påfølgende gradvis modernisering mot et Clean Core-prinsipp. Teoretisk sett kan
denne trusselen forstås gjennom 7R-modellen (4.12). Behovet for å transformere de gjenværende åtte
tilpasningene, kombinert med kravet om å bygge om integrasjonsmønsteret fra lokal mellomvare (MEC)
til cloud-baserte standarder, tilsier at en Replatform- eller Refactor-tilnærming er nødvendig slik
kartlagt i tabell (4.12 og 4.11). Dette medfører en betydelig høyere kompleksitet og risiko enn en ren
Lift-and-shift-strategi. Samtidig representerer en Retain-strategi et defensivt, men rasjonelt valg på
kort sikt, fordi det innebærer å opprettholde nåværende løsning(4.10). Dette alternativet støttes av
Europris’ mulighet for å oppgradere til Tech 2.0, en vei preget av lavere kompleksitet og en dokumentert
evne til å gjennomføre massive IT-prosjekter. Migreringen fra Movex til Infor M3 versjon 13.4 i 2023
krevde om lag 10000 konsulenttimer fra implementeringspartner og en kjernegruppe på 20–25 interne
ressurser(Europris ASA, 2023), noe som beviser at bedriften besitter den nødvendige modenheten og
kompetansen for å håndtere komplekse løft på en on-premise-arkitektur.
Organisatoriske trusler: kompetanse og kultur
En cloud-migrering innebærer ikke kun et teknologiskifte, men også et organisatorisk skifte. Ekspertin-
tervjuet inneholder et illustrerende case fra en større bedrift der fem erfarne databaseadministratorer sa
opp i løpet av få måneder da tradisjonelle Oracle-databaser ble erstattet med cloud-baserte alternativer.
Eksperten påpeker at kompetanse bygget over flere tiår ble devaluert over natten, noe som skapte
102

betydelig spenning i organisasjonen. Eksperten trekker også frem at migrering krever et management-
og tankesettskift for å benytte seg av cloud, og bruker Westrums organisasjonteori som et eksempel
på hvordan organisasjonens struktur reflekteres i deres programvare. Dette rolleskiftet, fra operativ
drift til strategisk leverandørstyring, er identifisert driftmodellanalysen i tabell 4.6 som et ansvarsgap
for Europris. Dette samsvarer med funn fra de generelle migrasjonsrisikoene identifisert i tabell 4.8,
som viser at cloud-migreringer kan endre IT-avdelingens rolle og organisasjonskultur betydelig, og at
migreringer kan lykkes teknisk, men mislykkes organisatorisk. Utsagnet om Westrums organisasjons-
teori, kan også være viktig for Europris. Med over 5400 ( se tabell 4.19) ansatte som må forholde
seg til nye systemer, utgjør endringsmotstand en reell operasjonell trussel. Sårbarheten ved tap av
nøkkelkompetanse vurderes som høy, da bedriften i dag besitter dyp ekspertise på on-premise drift som
ble bekreftet under arkitekturløftet i 2023.
Operasjonelle trusler: nedetid og forretningskontinuitet
Europris’verdikjedefraBestillingsWebviaInforM3versjon13.4tilsentrallageretutgjørentettintegrert
enhet (Europris-kilde, 2026). Som vist i risikomatrisen (4.3.3), vil et brudd i ett ledd lamme vareflyten
til over 380 butikker i to land. Med ∼60 millioner årlig kundetransaksjoner vurderes konsekvensen av
driftsavbrudd som kritisk, særlig i perioder som julehandel og påske. Eksperten understreker viktigheten
av en Exit-strategi og sammenligner behovet for en plan for Disaster Recovery med å kjenne til
nødutgangene før man går inn i en bygning. For Europris innebærer dette at kritiske systemer må ha
tilstrekkelig redundans i overgangsfasen for å sikre forretningskontinuitet.
Strategiske trusler: vendor lock-in
Overgangen til cloud innebærer en forsterket binding til Infor og deres cloud-partner AWS. I tabell
4.2 i SWOT-analysen for cloud identifiseres dette som en trussel i et marked preget av få aktører.
Eksperten nyanserer bildet ved å påpeke at bindingen til selve ERP-systemet i utgangspunktet er
en større forpliktelse enn bindingen til infrastrukturleverandøren. Europris har imidlertid tatt aktive
strategiske grep gjennom etableringen av Databricks som identifisert i tabell 4.3. Ved å koble dataene
fri fra applikasjonsleverandørens økosystem, reduseres den totale avhengigheten og det bygges inn
nødvendig strategisk fleksibilitet.
5.1.2 Potensielle gevinster
Teknologiske gevinster
Den mest fremtredende teknologiske gevinsten er overgangen til et Evergreen-paradigme. Som beskrevet
i endringsparadigme-gapet (4.5), tilbyr cloud kontinuerlig forbedring gjennom CI/CD, og SWOT-
analysen dokumenterer at slike systemer i snitt mottar 4,7 funksjonelle oppdateringer årlig uten behov
for tradisjonelle Big Bang-oppgraderinger (4.2.2). For Europris er dette særlig relevant, siden TOWS-
analysen viser at evergreen-modellen fungerer som en mekanisme for kontinuerlig sanering av den
akkumulerte tekniske gjelden i BestillingsWeb og MEC (4.3), og eliminerer dermed behovet for de
ressurskrevende oppgraderingsprosjektene bedriften historisk har måttet gjennomføre.
103

CleanCore-prinsippetrepresentererpålengresiktengevinstgjennombetydeligreduserttekniskgjeldog
en mer smidig systemarkitektur. Videre gir cloud tilgang til innovasjonskraft fra hyperscalers som ikke er
tilgjengeliglokalt,slikSWOT-analysensfunnomintegrerteAI-funksjonerogprediktiveverktøybekrefter
(4.2.2). Eksperten illustrerer dette poenget gjennom tilgangen til spesialisert maskinvare som Googles
TPU-er for maskinlæring, teknologier som i praksis er utilgjengelige for private on-premise-datasentre.
Operasjonelle gevinster
En overgang til cloud endrer rollen til Europris’ IT-avdeling i tråd med Shared Responsibility Model.
Som identifisert i kostnadsfaktoranalysen (tabell 4.37), flyttes ansvaret for infrastruktursikkerhet og
backup til leverandøren, samtidig som faste kostnader til fasiliteter og manuelt maskinvarevedlikehold
elimineres (4.32). Dette frigjør interne ressurser fra operativ drift til strategisk verdiutvikling, og
SWOT-analysen bekrefter at denne frigjøringen gir IT-team mulighet til å være mer produktive og
rette innsatsen mot kunder og innovasjon (4.2.2).
Skalerbarhet utgjør en kritisk gevinst for en sesongbasert bedrift. Som identifisert i SWOT krever on-
premisemaskinvareinvesteringogtidskrevenderekonfigurering(sekapittel4.2.1),tillaterclouddynamisk
skaleringetterfaktiskbehov(rekapittel4.2.2).Denneelastisitetensikreroptimalressursutnyttelseunder
kritiske perioder og reduserer kostnader knyttet til ubenyttet kapasitet i lavsesong (4.35). Samtidig
gir cloud tilgjengelighet via mobile enheter og nettlesere, noe SWOT-analysen dokumenterer kan øke
ansattes produktivitet med 34,7% (4.2.2).
Strategiske gevinster
Cloud fungerer som en standardisert plattform for Europris’ nordiske ekspansjon, spesielt relevant for
konsolideringen av ÖoB (som også dekkes i kapittel 5.2). TOWS-analysen viser at den ene styrken
ved cloud-modellen, dens skalerbarhet, direkte understøtter konsernets vekststrategi og muliggjør
raskere ekspansjon uten behov for lokal infrastruktur-skalering (Se SO-felt i 4.2.3). Dette forsterkes
av SWOT-analysens funn om at cloud-baserte plattformer kan redusere tiden for gjennomføring av
internasjonale forretningsprosesser med gjennomsnittlig 47,8% (se finansiell fleksibilitet i kapittel 4.2.2),
og at automatisk distribusjon av funksjoner på tvers av geografiske soner minimerer nedetidsrisikoen
ved grensekryssende drift (se global tilgjengelighet i kapittel 4.2.2 ). En standardisert modell forenkler
utrulling til nye lokasjoner og land, og reduserer tiden til operativ drift. Eksperten støtter dette ved
å påpeke at cloud i de fleste tilfeller er det riktige valget når beslutningen er forankret i bedriftens
langsiktige strategiske mål.
En mer utfyllende drøfting av cloud-migreringens strategiske implikasjoner er presentert i kapittel 5.2.
104

| 5.1.3 | Benchmark: |     | Trusselfaktor |     | og  | potensielle | gevinster |
| ----- | ---------- | --- | ------------- | --- | --- | ----------- | --------- |
Basert på drøftingen over, samles funnene i en strukturert benchmark, i tråd med metoden i delkapit-
tel 3.3.6. Kriteriene er forankret i resultatene presentert i kapittel 4.2 og kapittel 4.3.
| Trusselfaktorer |     | (høyere | score | =   | bedre beskyttet) |     |     |
| --------------- | --- | ------- | ----- | --- | ---------------- | --- | --- |
Migrasjonskompleksitet (Vekt: 3 | Score: on-premise: 9, cloud: 2 )
Vektenersatttil3fordifeilslåtteERP-migreringerkanfåkatastrofalekonsekvenser,slikdetfremkommer
| i analysen | av historiske | fallgruver |     | (4.3). |     |     |     |
| ---------- | ------------- | ---------- | --- | ------ | --- | --- | --- |
Selv om Retain-strategien innebærer kritisk konsekvens ved systemfeil grunnet platformens kommende
End-of-life (4.3.3), vurderes oppgradering til Tech 2.0 som den minst komplekse migreringsveien blant
de vurderte alternativene. Denne veien representerer lav kompleksitet og et moderat kostnadsbilde
| sammenlignet |     | med Replatform |     | eller Refactor. |     |     |     |
| ------------ | --- | -------------- | --- | --------------- | --- | --- | --- |
Videre har bedriften bevist sin evne til å håndtere slike løft gjennom den tidligere migreringen til Infor
M3 versjon 13.4 i 2023. Prosjektet ble utført i samarbeid med implementeringspartneren Vince og
evaluert til ’strøken A’ av ERP-ekspert Bo Hjort Christensen, noe som beviser at bedriften besitter
| nødvendig | internkompetanse |     | til | å håndtere | komplekse | migrasjoner. |     |
| --------- | ---------------- | --- | --- | ---------- | --------- | ------------ | --- |
Cloud-alternativet innebærer derimot betydelig kompleksitet. For det første må åtte systemtilpasninger
i kjernen håndteres, da disse ikke kan videreføres direkte (4.2.4). For det andre må samtlige MEC-
integrasjonerskrivesomtilION.FordettredjekreverCleanCore-prinsippetenomfattendearkitektonisk
omlegging. 7R-analysen bekrefter at en Replatform- eller Refactor-tilnærming er nødvendig, noe som
medfører betydelig høyere risiko enn en ren Lift-and-shift-strategi (4.3). Disse utfordringene gir cloud
| en lav | score på | 2.     |            |             |     |           |     |
| ------ | -------- | ------ | ---------- | ----------- | --- | --------- | --- |
| Vendor | lock-in  | (Vekt: | 2 | Score: | on-premise: | 8,  | cloud: 3) |     |
Vekten er satt til 2 fordi Vendor lock-in utgjør en betydelig strategisk risiko ved overgang til en ren
SaaS-modell.
Ved å flytte kjernevirksomheten til cloud, overleverer Europris i praksis fullstendig kontroll over
infrastruktur og applikasjonsforvaltning til Infor og AWS. Selv om etableringen av Databricks og
uavhengigSQL-replikeringfungerersomenstrategiskgamechanger somsikrersuverenitetoveregnedata
(4.2.2), er bedriften fortsatt fundamentalt prisgitt leverandørens oppdateringssykluser og prismodeller.
On-premise-løsningen gir derimot maksimal kontroll og eierskap over hele teknologistabelen, noe som
gir en høy score på 8. Cloud vurderes som sårbar på dette punktet og gis en lav score på 3.
| Organsisatorisk |     | risiko | (Vekt: | 2 | Score: | on-premise: | 9, cloud: | 4)  |
| --------------- | --- | ------ | ------ | ---------- | ----------- | --------- | --- |
Vekten er satt til 2 fordi kompetansebehov og endringsmotstand er kritiske suksessfaktorer som må
| håndteres | for å | unngå operasjonell |     | lammelse. |     |     |     |
| --------- | ----- | ------------------ | --- | --------- | --- | --- | --- |
Dagens drift krever ingen organisatorisk endring, og kompetansen fra 2023-prosjektet er direkte overfør-
bar. En cloud-migrering medfører derimot betydelige kompetansebehov og risiko for endringsmotstand,
slik det er beskrevet i det identifiserte ansvarsgapet (4.2.4). Sårbarheten ved tap av nøkkelkompetanse
105

vurderes som høy basert på empiriske observasjoner fra sammenlignbare teknologiskifter. For en bedrift
med over 5400 ansatte utgjør dette en reell risiko og gir cloud en lav score på 4.
| Driftskontinuitet |     | (Vekt: | 3   | | Score: on-premise: |     | 6, cloud: 9) |
| ----------------- | --- | ------ | --- | -------------------- | --- | ------------ |
Vekten er satt til 3 fordi konsekvensen av nedetid vurderes som kritisk. Ethvert brudd i vareflyten
rammer direkte ∼60 millioner årlige kundetransaksjoner og vareforsyningen til over 380 butikker, slik
| dokumentert | i risikomatrisen |     |     | (4.3.3). |     |     |
| ----------- | ---------------- | --- | --- | -------- | --- | --- |
On-premise-systemer er sårbare for lokale forstyrrelser som strømbrudd, maskinvarefeil og sikkerhets-
brudd,somoftekrevermanuellinngripenogmedførerlengrenedetider.Systemoppgraderingerogtesting
er komplekse og kan forstyrre forretningsaktiviteter (4.2.1). Dette gir on-premise en score på 6.
Cloud har dokumentert høy teknisk tilgjengelighet (opptil 99 %) dersom løsningen er korrekt konfigurert
(4.2.2), og infrastrukturrisikoen bæres av leverandøren gjennom Shared Responsibility Model. Kontinuer-
lige oppdateringer via Evergreen-prinsippet eliminerer komplekse, forstyrrende oppgraderingsprosjekter.
| Cloud gis   | derfor    | en høy | score | på 9. |     |     |
| ----------- | --------- | ------ | ----- | ----- | --- | --- |
| Potensielle | gevinster |        |       |       |     |     |
Teknologisk modernisering (Vekt: 3 | Score: on-premise: 2, cloud: 10)
Vekten er satt til 3 fordi kontinuerlig tilgang til oppdateringer og ny teknologi er avgjørende for å
| overleve den | forestående |     | End-of-life-trusselen |     |     | (4.2.4). |
| ------------ | ----------- | --- | --------------------- | --- | --- | -------- |
On-premise er begrenset til periodiske versjonsoppgraderinger som hemmer innovasjonstakten. Cloud
opererer derimot etter et Evergreen-prinsipp med kontinuerlig leveranse av nye funksjoner gjennom
CI/CD. Tilgangen til avansert teknologi gjennom globale cloud-leverandører gir en maksimal score på
dette punktet.
| Driftsavlastning |     | (Vekt: | 2 | | Score: on-premise: |     | 3, cloud: 9) |
| ---------------- | --- | ------ | --- | ------------------ | --- | ------------ |
Vekten er satt til 2 fordi frigjøring av interne IT-ressurser fra operativ drift til strategisk verdiutvikling
gir betydelig gevinst, men er underordnet forretningskritiske faktorer som oppetid.
On-premise krever omfattende internt vedlikehold av egen infrastruktur (4.2.1). Cloud flytter dette
ansvarettilleverandørenitrådmedSharedResponsibilityModel,noesomreduserertidenIT-avdelingen
| må bruke | på operativ | drift.   | Cloud    | gis derfor  | en  | høy score.    |
| -------- | ----------- | -------- | -------- | ----------- | --- | ------------- |
|          |             | (Vekt: 3 | | Score: | on-premise: |     | 2, cloud: 10) |
Skalerbarhet
Vekten er satt til 3 fordi evnen til å håndtere ekstreme belastningstopper under sesongvariasjoner er en
| kjernekomponent |     | i bedriftens |     | operasjonelle | modell | (4.4). |
| --------------- | --- | ------------ | --- | ------------- | ------ | ------ |
On-premise-maskinvare er begrenset av fysisk kapasitet og må dimensjoneres for maksimal belastning,
noe som medfører ineffektivitet i lavsesong. Cloud muliggjør dynamisk og umiddelbar skalering etter
106

faktisk behov, slik at bedriften sikres optimal ressursutnyttelse gjennom hele året. Dette gir cloud en
maksimal score.
|                        |               | Tabell  | 5.1:    | Vektet      | benchmark:       | Trusselfaktorer |           | og         | gevinster |
| ---------------------- | ------------- | ------- | ------- | ----------- | ---------------- | --------------- | --------- | ---------- | --------- |
| Kriterium              |               |         |         | Vekt        | On-premise       |                 |           | Cloud      |           |
|                        |               |         |         | (1–3)       | Score            | Vektet          |           | Score      | Vektet    |
| Trusselfaktorer        |               | (høyere |         | score =     | bedre beskyttet) |                 |           |            |           |
| Migrasjonskompleksitet |               |         |         | 3           | 9                |                 | 27        | 2          | 6         |
| Vendor lock-in         |               |         |         | 2           | 8                |                 | 16        | 3          | 6         |
| Organisatorisk         |               | risiko  |         | 2           | 9                |                 | 18        | 4          | 8         |
| Driftskontinuitet      |               |         |         | 3           | 6                |                 | 18        | 9          | 27        |
| Potensielle            | gevinster     |         | (høyere | score       | = realiseres     |                 | bedre)    |            |           |
| Teknologisk            | modernisering |         |         | 3           | 2                |                 | 6         | 10         | 30        |
| Driftsavlastning       |               |         |         | 2           | 3                |                 | 6         | 9          | 18        |
| Skalerbarhet           |               |         |         | 3           | 2                |                 | 6         | 10         | 30        |
| Totalt                 |               |         |         |             |                  |                 | 97        |            | 125       |
|                        |               |         | Skala:  | 1–10. Vekt: | 3 = kritisk,     | 2               | = viktig, | 1 = mindre | viktig.   |
Kriterier forankret i gap-analyse, SWOT, 7R-risikovurdering, TOWS og bedriftsspesifikke funn.
107

5.2 FS2: Grad av strategisk støtte
5.2.1 Porters prinsipper
Strategisk posisjonering
Europris’ posisjon i dag
Fra strategianalysen fremstår Europris med en tydelig definert posisjon i det nordiske lavprissegmentet,
forankret i en kostnadsdrevet forretningsmodell der slagordet Mer til overs fungerer som det sentrale
verdiløftet. Det kostnadsdrevne verdiløftet realiseres gjennom nøkkelaktiviteter som muliggjøres av
bedriftensnøkkelressurser,blantdemforretningskritiskeIT-systemer,prognoseverktøyoginnkjøpskontor,
i samspill med strategiske partnere som Tokmanni. Forretningsmodellkartleggingen viser dermed at
verdiløftet ikke er en isolert påstand, men resultatet av en integrert forretningsmodell der aktiviteter,
ressurser og partnerskap forsterker hverandre.
Strategipyramiden viser at visjonen om å «bli det foretrukne valget for prisbevisste kunder» omsettes til
konkrete strategiske drivere, slik som å styrke pris- og kostnadsposisjonen og forbedre kundeopplevelsen.
Posisjonen fremstår derfor som internt samstemt og fremtidsrettet. Det bør likevel bemerkes at det
i forbindelse med denne analysen ikke er identifisert noen formell IT-strategi hos Europris, verken i
årsrapportene eller gjennom intervjuet, der det oppgis at det kun foreligger en overordnet føring om
konsolidering og standardisering av løsninger (Europris-kilde, 2026). Det kan ikke utelukkes at en slik
strategi eksisterer, men at den ikke har vært tilgjengelig for prosjektet. I tråd med Porter (2018) krever
strategisk posisjonering at man utfører aktiviteter annerledes enn konkurrentene.
Cloud-migreringens påvirkning av posisjonen
På den ene siden kan cloud-baserte systemer, med fleksible kostnadsmodeller og skalerbar infrastruktur,
tilrettelegge for de stordriftsfordelene og den kostnadskontrollen posisjonen til Europris hviler på.
Elastisk infrastruktur kan håndtere sesongsvingninger uten overinvestering i maskinvare, og samlet
data i Databricks sammen med prognoseverktøyet Relex kan gi raskere beslutningsgrunnlag. Men
på den andre siden drøfter Porter (2018) faren ved konkurransemessig konvergens, tap av konkur-
ransekraft grunnet konkurrenter som implementerer de samme digitale produktene (Porter, 2018, s.4).
Ekspertintervjuet forsterker dette perspektivet, og forteller om et mønster der bedrifter migrerer til
cloud fordi konkurrentene gjør det, uten at en helhetlig analyse ligger til grunn. For Europris virker
cloud-adopsjonen forankret i konkrete forretningsbehov, som konsolidering av ÖoB, tilretteleggelse og
optimalisering av nøkkelaktiviterer, snarere enn en ukritisk jakt på best practice. Dette indikerer at en
migrering i nåværende tilstand kan forsterke posisjonen snarere enn å true den.
Hvorvidt denne forankringen faktisk skiller Europris fra konkurrentene eller gir dem en unik posisjon er
imidlertid usikkert, da prosjektet ikke har analysert konkurrentene. Det kan derfor ikke utelukkes at
også Europris, til tross for de forretningsmessige begrunnelsene, beveger seg mot konkurransemessig
konvergens ved å ta i bruk de samme cloud-verktøyene som rivalene.
108

Bevisste avveininger (trade-offs)
Bevisste avveininger i dagens strategi
En sentral avveining (trade-off) er knyttet til dataeierskap. Europris aksepterer leverandøravhengighet
(vendor lock-in) på ERP-systemet Infor M3, men velger samtidig bort å la dataene være låst til
systemleverandøren. All data eies og dupliseres uavhengig i Databricks utenfor leverandørens kontroll.
Dette er en eksplisitt avveining der systembindingen aksepteres, mens data-uavhengigheten reduserer
den samlede lock-in-risikoen.
En annen identifisert avveining handler om standardisering kontra lokal tilpasning. Som vist i strategi-
analysen anvender Europris et standardisert Shop-in-shop-konsept, noe som reflekterer et valg om å
gi avkall på den fleksibiliteten lokal tilpasning kunne gitt den enkelte butikk. Lokal butikktilpasning
kunne også gitt verdi for kunder, men Europris velger konseptet som virker å støtte sin kostnadsdrevne
posisjon.
Investeringen i butikklager som buffer, som er trukket frem som en tilrettelegger (4.28), representerer
en avveining der Europris velger å binde kapital for å sikre tilgjengelighet (Europris, 2025a, s.11–12).
Avveiningen tolkes som en strategisk avgjørelse, ved at høyere varelagerkostnad aksepteres for å bygge
kundelojalitet og tillit til at annonserte kampanjevarer faktisk er tilgjengelige.
Videre identifiseres en avveining ved Europris’ innkjøpsstrategi, der de velger vekk selvstendig innkjøps-
arbeid til fordel for et felles innkjøpskontor sammen med samarbeidspartneren Tokmanni. Gevinstene de
oppnår er volumrabatter og stordriftsfordeler, men de gir avkall på uavhengighet i innkjøpsbeslutninger,
noe som i praksis betyr at de ofrer muligheten for fullstendig produktdifferensiering. Tolkningen av
funnet er at denne uavhengigheten velges bevisst bort for å oppnå de gevinster som sikrer deres
kostnadsdrevne forretningsmodell.
I årsrapporten beskriver Europris’ konsernsjef at «Discipline beats pace» (Europris, 2025a, s.10), og
at ÖoB-turnarounden er ifølge konsernsjefen «not a quick fix», men «a long-term value creation
project» (Europris, 2025a, s.10). Dette kan tolkes som en avveining, der bedriften velger bort et raskt
markedsgjennomslag, til fordel for kontrollert, lønnsom vekst over tid. Strategianalysen bekrefter at
«tempoet» realiseres i praksis med ombygningsplanene og en planlagt oppskalering i perioden 2026–2027
(4.21). Ambisjon om SEK 5 milliarder i omsetning innen 2028 for ÖoB (4.29) støtter at dette er en
bevisst, langsiktig strategi snarere enn hastverk.
Cloud-migreringens påvirkning på avveiningene
Når det gjelder dataeierskapet, kan en cloud-migrering forsterke avveiningen i vesentlig grad, da
Europris har allerede etablert datauavhengighet gjennom Databricks, hvor rådata lagres og prosesseres
utenfor Infors kontroll. I dag krysser datastrømmene grensen mellom et on-premise ERP-system og en
cloud-basert dataplattform. Ved å flytte infrastrukturen til cloud blir lagring og prosessering elastisk og
separert fra applikasjonslaget. Europris kan behandle rådata i sanntid til en lavere enhetskostnad, noe
som gjør det teknisk og økonomisk lettere å opprettholde avveiningen. Applikasjonsbindingen (lock-in)
til Infor M3 aksepteres, samtidig som data-uavhengigheten utenfor leverandørens kontroll blir mer
gjennomførbar i praksis. Fra ekspertintervjuet påpekes det at man i alle IT-løsninger «alltid er bundet
til noe», men at et lokalt ERP-system ofte gir en hardere binding enn cloud-baserte leverandører, og at
en exit-strategi må planlegges før migreringen iverksettes, ikke først etter. At Europris allerede har
109

etablert et uavhengig dataeierskap gjennom Databricks før en eventuell full migrering, fremstår derfor
som en fornuftig og proaktiv risikomitigering og avveining.
For avveiningen mellom standardisering og lokal tilpasning påvirker en Cloud-migrering primært det
digitalelaget.DerdetfysiskeShop-in-shop-konseptetberøresilitengrad,kanstandardiseringenforsterke
de sentrale nøkkelressurser som ERP, POS og lagerstyring. På den ene siden kan Cloud-arkitekturen la
Europrisfjernelokaleservereogtvingegjennomidentiskedigitalemalerogumiddelbareoppdateringerpå
tvers av alle butikker. Men på den andre siden kan denne sentraliseringen fjerne rommet for individuelle
IT-tilpasninger og introduserer en ny operasjonell sårbarhet, slik det også identifiseres i kapittel 5.1.
Varelager-avveiningen kan få en endret karakter. Med en cloud-migrering kan integrasjonen med Relex
transformere det i mer prediktiv retning. Relex sitt prognoseverktøy kan kreve betydelig regnekraft
for å kjøre, en kapasitet som cloud-teknologi leverer elastisk. Dersom Europris fortsetter med sitt
«butikkbufferlager» (og binder kapital til det), kan cloud-basert prediksjon redusere risikoen for at
kapital bindes i varer som ikke selges. Avveiningen består, men forutsatt høy kvalitet på grunndataene,
kan cloud gi et sterkere datadrevet beslutningsgrunnlag for å identifisere nøyaktig hvilke varer det
lønner seg å binde kapital i.
Når det gjelder innkjøpsstrategien, kan cloud bedre tilrettelegge for datadeling på tvers av organisa-
sjonsgrenser, som kan være gunstig for Europris som har et felles innkjøpskontor i Asia med Tokmanni.
Samarbeidet krever koordinering av innkjøpsvolumer mellom to separate selskaper. I et tradisjonelt
on-premise-miljø ville slik datadeling krevd rigide punkt-til-punkt-integrasjoner mellom de to aktørenes
fysiske datasentre. cloud-baserte plattformer med sikre API-er kan bidra til en mer dynamisk sanntids-
datadeling. I den grad felles innkjøp medfører redusert selvstendighet i innkjøpsbeslutninger, kan cloud
bidra til at det felles kontoret likevel klarer å hente ut stordriftsfordelene uten at tekniske barrierer
forsterker denne bindingen.
Avveiningen mellom tempo og disiplin tolkes å ha en todelt effekt i cloud. Cloud-migrering assosieres
ofte med tempo gjennom rask provisjonering av servere og systemer, men i Europris’ tilfelle underbygger
cloud snarere disiplinen. Når bedriften ruller ut det oppgraderte ERP-systemet til de planlagte 35–45
ÖoB-butikkeneperår(4.29),tillaterencloud-arkitektursentralisertstyringforhverbutikk.Europriskan
dermed gjennomføre den kontrollerte utrullingen uten at maskinvarebegrensninger eller lokal IT-friksjon
tvinger frem raske, udisiplinerte kompromisser. Ekspertintervjuet peker likevel på at utfordringen
flyttes fra maskinvare til mennesker: Hvis Europris mangler sentral cloud- og DevOps-kompetanse, kan
prosjektet stoppe opp uavhengig av teknologi. Gitt riktig kompetanse, støtter cloud at det er strategisk
disiplin som dikterer tempoet.
Sammenheng mellom aktiviteter (fit)
Dagens sammenheng mellom aktiviteter Analysen viser at en grunnleggende sammenheng
eksisterer mellom innkjøpsvolum og kostnadsposisjon. Kartlegging av forretningsmodellen viser at
Europris kjøper inn store kvanta direkte fra leverandører, og at disse voluminnkjøpene muliggjøres av
det felles innkjøpskontoret med samarbeidspartneren Tokmanni. Kostnadsstrukturen dokumenterer at
stordriftsfordeler gjennom direkte voluminnkjøp er en sentral mekanisme for å holde enhetskostnadene
nede. Denne sammenhengen er også forankret i strategipyramiden, der å styrke pris- og kostnadsposi-
110

er angitt som et av fire strategiske fokusområder. Aktiviteten (voluminnkjøp) forsterker dermed
sjonen
| utfallet | (lave priser), | som igjen realiserer | verdiløftet |     |     | overs. |     |     |     |     |
| -------- | -------------- | -------------------- | ----------- | --- | --- | ------ | --- | --- | --- | --- |
|          |                |                      |             | Mer | til |        |     |     |     |     |
En annen sammenheng ser ut til å oppstå mellom de fysiske butikkene og Europris’ digitale initiativer.
| Årsrapporten | presiserer | at disse | digitale initiativene |     |            |          |     |         |              |        |
| ------------ | ---------- | -------- | --------------------- | --- | ---------- | -------- | --- | ------- | ------------ | ------ |
|              |            |          |                       |     | «primarily | intended | to  | support | the physical | store  |
|              |            |          |                       |     |            |          |     |         | (Europris,   | 2025a, |
network through customer information, targeted marketing and increased store traffic»
s.11). De opptrer derfor ikke som adskilte enheter, men som et sammenhengende system der de digitale
kanalene driver kundetrafikk til de fysiske butikkene. e-CRM, som i strategianalysen er definert som
en nøkkelressurs 4.19 og nøkkelaktivitet (4.21) nettopp fordi det er systemet (ressurs) som muliggjør
aktiviteten med å levere personalisert markedsføring til Mer-klubbens 4,6 millioner medlemmer (4.22).
Sammenhengen mellom de digitale initiativer og fysiske butikker forsterker butikksalget.
En tredje sammenheng identifisert gjelder kategoristyring, kampanjer og kundelojalitet. Butikkene er
strukturert med tydelig definerte Shop-in-shop-kategorier som oppdateres jevnlig, og sortimentet er
tilpasset både hverdagsbehov og sesong. Forretningsmodellen viser at kampanjer og markedsføring er
sentrale nøkkelaktiviteter, og at produktkonseptene er utformet for å gi kundene klare
|                        |     |            |                  |     |     |       |            |                 | «Reasons | to       |
| ---------------------- | --- | ---------- | ---------------- | --- | --- | ----- | ---------- | --------------- | -------- | -------- |
| go». Strategipyramiden |     | angir      |                  |     | og  |       |            | som strategiske |          | drivere. |
|                        |     | å forbedre | kundeopplevelsen |     | å   | drive | kundevekst |                 |          |          |
Sammenhengen fungerer slik at kategoristyring og kampanjer skaper kundefrekvens, som igjen bygger
lojalitet fra kundene. Sammenhengen er derfor en selvforsterkende sløyfe der hver aktivitet understøtter
den neste.
En fjerde aktivitetssammenheng er knyttet til ÖoB-oppkjøpet og operasjonelle synergier. Årsrap-
porten beskriver at ÖoB-turnarounden innebærer harmonisering av kategorisortiment, felles innkjøp
og utveksling av best practice mellom kjedene. Analysen viser at ÖoBs ERP-system oppgraderes
og at innkjøpsfunksjonen konsolideres med Europris’. Årsrapporten bekrefter at oppkjøpet «brings
operational synergies between the Europris and ÖoB concepts through the exchange of best practices
|         |             |                 |        |           |        | (Europris, | 2025a, | s.11). | Dette | kan derfor |
| ------- | ----------- | --------------- | ------ | --------- | ------ | ---------- | ------ | ------ | ----- | ---------- |
| and the | achievement | of efficiencies | across | the value | chain» |            |        |        |       |            |
tolkes som en strategisk sammenheng. Tiltakene i ÖoB forsterker konsernets samlede innkjøpsstyrke og
kostnadskontroll, samtidig som de legger grunnlaget for den nordiske veksten strategipyramiden sikter
mot.
| Cloud-migreringens |     | påvirkning | på sammenhengene |     |     |     |     |     |     |     |
| ------------------ | --- | ---------- | ---------------- | --- | --- | --- | --- | --- | --- | --- |
For sammenhengen mellom innkjøpsvolum og kostnadsposisjon, som også er berørt under avveiningene
(5.2.1), er det i hovedsak prosessen rundt sammenhengen som cloud kan påvirke, snarere enn selve
forretningslogikken. cloud-basert datadeling kan muliggjøre raskere koordinering av innkjøpsvolumer på
tvers av Europris og Tokmanni, men at store volum gir lavere enhetspriser forblir et forretningslogisk
forhold; dette endres ikke nødvendigvis av om dataene flyter via on-premise eller cloud. Hvorvidt raskere
datadeling i praksis fører til bedre innkjøpsbeslutninger har prosjektet ikke grunnlag for å konkludere
| om, da | det ikke foreligger | innsikt | i de operative | innkjøpsprosessene. |     |     |     |     |     |     |
| ------ | ------------------- | ------- | -------------- | ------------------- | --- | --- | --- | --- | --- | --- |
Sammenhengen mellom digitale initiativer og fysiske butikker kan potensielt forsterkes gjennom cloud-
basert integrasjon. cloud tilrettelegger for sanntidsintegrasjon, som kan forsterke den identifiserte
sammenhengen mellom Europris’ digitale kanalen. Med en cloud-basert infrastruktur kan kundedata
fra Mer-klubben oppdateres kontinuerlig, og personalisert markedsføring kan utløses basert på ferske
kjøpshistorikker. Sammenhengen som allerede er etablert hos Europris, der digitale kanaler driver
111

trafikk til de fysiske butikkene, kan bli mer responsive. Samtidig vil en strategisk beslutning om å
beholdeintegrasjonenavslikeforretningskritiskekundedataon-premisekunnebeskytteEuropris’kanskje
viktigste immaterielle ressurs mot plattformavhengighet. For en aktør med en streng lavprisstrategi,
kan dette være et relevant mothensyn for en kostnadsdrevet aktør.
Når det gjelder sammenhengen mellom kategoristyring, kampanjer og kundelojalitet, er påvirkningen
mer indirekte og bør drøftes med forbehold. Cloud-basert prediksjon gjennom Relex kan gi mer
presise prognoser for etterspørsel i ulike sesonger, noe som potensielt kan gi bedre datagrunnlag for
kampanjeplanlegging og kategoritilpasning. I hvilken grad dette faktisk forsterker kundelojaliteten
avhenger imidlertid av faktorer utover datasiden (som kampanjeutforming, kreativ markedsføring,
leverandøravtaler og butikkansattes gjennomføringsevne) er vel så avgjørende. Cloud kan med andre
ord påvirke beslutningsgrunnlaget for kategoristyring, men ikke nødvendigvis beslutningene i seg selv.
Videre kan standardiserte cloud-verktøy forsterke faren for konkurransemessig konvergens, slik det er
drøftet under strategisk posisjonering (5.2.1). Det kan derfor stilles spørsmål ved om cloud i praksis
forsterker denne spesifikke sammenhengen, eller om effekten primært er indirekte.
Som drøftet under avveiningene (5.2.1) tilrettelegger en cloud-arkitektur sentralisert styring. Når 35–45
ÖoB-butikker skal oppgraderes årlig i 2026–2027(4.29), kan identisk systeminfrastruktur rulles ut uten
lokal tilpasning. Sentrale oppdateringer i ERP-systemet kan skje umiddelbart på tvers av begge kjedene.
Dettekanfjernetekniskeflaskehalserfordenplanlagteutrullingenoggjøreatdeoperasjonellesynergiene
mellom Europris og ÖoB kan hentes ut raskere enn i et on-premise-scenario.
Utover de fire aktivitetssammenhengene peker ekspertintervjuet på at organisasjonen må optimalisere
seg for cloud og omtaler cloud-migrering som et organisatorisk skifte, ikke bare et IT-skifte». En cloud-
migrering krever et rolleskifte i IT-organisasjonen. Der et on-premise-miljø krevde server-administratorer
og nettverksteknikere, krever cloud DevOps-utviklere som forstår containere, skalering og cloud-basert
drift. Eksperten påpeker videre at en organisasjons struktur reflekteres i applikasjonene den bygger.
Dersom teknologien endres uten at organisasjonen og kompetansen følger etter, kan det oppstå et
misforhold som undergraver nettopp den sammenhengen cloud ellers kunne forsterket. Hvorvidt cloud
styrker fit-en avhenger dermed ikke bare av teknisk arkitektur, men av om organisasjonen evner å
gjennomføre det nødvendige kompetanseskiftet.
5.2.2 Strategisk ambisjon
Der Del 1 vurderte dagens strategi opp mot Porters prinsipper, rettes blikket her fremover. Strategipy-
ramiden dokumenterer ikke bare hva Europris er i dag, men hvor bedriften ønsker å bevege seg mot i
fremtiden. Følgende drøfting vurderer i hvilken grad henholdsvis on-premise og cloud kan realisere de
strategiske ambisjonene slik de er dokumentert i kapittel 4.4.
Overordnet visjon
Visjonen om å bli det foretrukne valget for prisbevisste kunder forutsetter tilstedeværelse og konkur-
ransekraft på tvers av det nordiske markedet. Med driftmodellen on-premise har Europris bevist at de
har oppnådd sin egen sterke posisjon i markedet, der 291 butikker driftes på dagens plattform. Frem til
112

nå har ambisjonen vært norsk, ikke nordisk, og det er her bedriften når et spenningspunkt. For hver
nye butikk vil on-premise kreve lokal infrastruktur, og ekspansjon utover landegrenser introduserer
kompleksitet i datadeling, systemintegrasjon og drift. cloud tilbyr en arkitektur der standardisert
infrastruktur kan rulles ut på tvers av landegrenser uten lokal maskinvare, og der sanntidsdata flyter
mellom enheter uavhengig av geografisk plassering. For en visjon om nordisk lederskap kan cloud som
driftmodell være bedre rustet til å muliggjøre den geografiske ekspansjonen visjonen krever.
Intensjon og langsiktige ambisjoner
Strategipyramidenangirsekskonkreteambisjoner,dersærligtostillerkravtilunderliggendedriftsmodell:
Åpne fem nye Europris-butikker per år og nå SEK 5 milliarder i omsetning for ÖoB med 5 prosent
EBIT-margin innen 2028 (4.28). on-premise kan mest sannsynlig understøtte førstnevnte uten store
problemer, siden fem nye norske butikker årlig er en lineær skalering innenfor et kjent driftsmønster.
ÖoB-turnarounden stiller derimot krav til integrasjon og oppgradering av 92 svenske butikker i et
konsern som tidligere kun har operert i Norge. Her kreves blant annet standardisert utrulling, felles
masterdata og koordinert innkjøp på tvers av to land. Dette er operasjoner som i on-premise forutsetter
separate datasentre og tidkrevende punkt-til-punkt-integrasjoner. Cloud muliggjør sentralisert styring,
identiske systemmaler for hver butikk og sanntids datadeling på tvers av landegrenser, noe som kan
redusere komplekse operasjoner ved en grensekryssende konsolidering. For de øvrige fire ambisjonene
(like-for-like vekst, økt EBIT-margin, utbyttepolitikk, nullutslipp) er driftsmodellens direkte påvirkning
mer begrenset fordi disse er i større grad forretningsmessige og finansielle mål der IT-infrastruktur
spiller en indirekte rolle.
Drivere og fokusområder
De fire strategiske fokusområdene og de tre ÖoB-driverne representerer hvordan Europris planlegger
å nå ambisjonene (4.28). Cloud vurderes særlig relevant for drivere som avhenger av sanntidsdata og
sentralisert styring. «Å styrke pris- og kostnadsposisjonen» kan understøttes av cloud sin elastiske
infrastrukturogforbruksbasertekostnadsmodell,menon-premisegirpåsinsideabsoluttkostnadskontroll
og forutsigbarhet, som er en fordel for en kostnadsdrevet aktør. «Å forbedre kundeopplevelsen» og
«å drive kundevekst» forutsetter sømløs dataflyt mellom e-CRM, kundeapp og butikk, noe cloud
kan forsterke gjennom sanntidsintegrasjon. Når driverne vurderes, fremkommer et tydeligere bilde.
Kategorisharmonisering og felles innkjøp krever koordinering på tvers av to lands systemer, og her kan
cloud-baserte API-er og felles dataplattform bidra til å redusere friksjonen i denne prosessen.
Mål og initiativer
Utførelsesnivået i strategipyramiden viser at Europris allerede har iverksatt konkrete tiltak. Det mest
ambisiøse er planen om 35–45 ÖoB-butikkombygginger per år i perioden 2026–2027 (4.29). Cloud tilbyr
en strukturell egenskap som er relevant for denne typen storskalert utrulling. Identiske systemmaler
kan rulles ut sentralt, og oppgraderinger kan skje umiddelbart på tvers av samtlige butikker uten lokal
konfigurasjon. Dette reduserer tidsbruk og kompleksitet ved repeterende utrullingsoppgaver. Hvorvidt
on-premise kan møte det samme behovet avhenger av ÖoBs eksisterende infrastruktur som Europris
113

skal bygge om. Dette er noe prosjektet ikke har innsyn i. For de øvrige målene, digitale initiativer,
cyberrisiko-reduksjon, klimahandlingsplan, er driftsmodellens påvirkning mer sammensatt. Cloud kan
muliggjøre raskere digitale initiativer, men introduserer samtidig en sentral sårbarhet som kan motvirke
målet om økt systemabilitet, slik det er diskutert i del 1 i kapittel 5.2.1.
5.2.3 Benchmark: grad av strategisk støtte
Basert på drøftingen ovenfor samles funnene i en benchmark, i tråd med metoden i kapittel 3.3.6.
Kriteriene er forankret i resultatene presentert i 4.4 og som beskrevet i 3.3.6 vektes alle kriterier med 3.
Strategisk posisjonering (Vekt: 3 | Score: on-premise: 6, cloud: 8)
on-premise gis score 6. Strategianalysen dokumenterer en tydelig definert strategisk posisjon forankret i
en kostnadsdrevet forretningsmodell. Her realiseres verdiløftet Mer til overs gjennom nøkkelaktiviteter
og ressurser i tett samspill med strategiske partnere. Strategipyramiden bekrefter posisjonens interne
samstemthet, der visjonen om å «bli det foretrukne valget» systematisk omsettes til konkrete strategiske
drivere. Siden prosjektet ikke analyserer konkurrentenes forretningsmodeller, kan det imidlertid ikke
fastslås med sikkerhet om posisjonen er fullstendig unik i Porters forstand.
cloudgisscore8.Elastiskinfrastrukturogsamletdataeierskapkanforsterkestordriftsfordeleneposisjonen
hviler på. Selv om Porter advarer mot konkurransemessig konvergens, viser strategianalysen at cloud-
adopsjonen virker å være drevet av konkrete forretningsbehov, snarere enn en ukritisk jakt på best
practice. Risikoen for konvergens er vanskelig å kvantifisere uten innsyn i konkurrentenes strategier,
men funnene indikerer samlet sett at en migrering vil forsterke, fremfor å true, bedriftens strategiske
posisjon.
Bevisste avveininger (Vekt: 3 | Score: on-premise: 6, cloud: 8)
on-premise gis score 6. Det er identifisert fem fungerende avveininger, men de er ikke uten friksjon. For
eksempel kjører Databricks allerede i cloud, mens ERP-systemet ligger on-premise, noe som krever at
datastrømmerkontinuerligmåkrysseplattformgrenser.VidereerinnkjøpskoordineringenmedTokmanni
og butikklagerets prediktive støtte områder der dagens løsning har et uforløst potensial sammenlignet
med hva cloud-teknologi kan tilby.
cloudgisscore8.Fireavfemavveiningerkanforsterkesmedcloud-teknologi,foreksempelidatastrømmen
som krysser plattformgrenser og innkjøpskoordineringen. Med hver forsterkning kan imidlertid en ny
bindingtilkomme,sammenmedsentraliseringssårbarhetogvariablekostnader,somtrekkerfratoppscore.
Sammenheng mellom aktiviteter (Vekt: 3 | Score: on-premise: 6, cloud: 7)
on-premise gis score 6. Analysen dokumenterte fire aktivitetssammenhenger som fungerer i dagens
drift, og strategipyramiden viser at sammenhengene måles og følges opp. cloud gis score 7. Den
tekniske sammenhengen kan forsterkes gjennom sanntidsintegrasjoner og standardiserte utrullinger,
114

særlig innen Europris’ digitale initiativer og ÖoB-synergiene. Samtidig kan sammenhengen i innkjøp
og kategoristyring påvirkes mer indirekte, der prediktive verktøy potensielt kan gi Europris de samme
analysene som andre lavpris-rivaler. Scoren til cloud trekkes imidlertid ned grunnet funn om risiko for
| manglende   | organisatorisk |     | fit | og tap | av nøkkelkompetanse. |             |     |           |     |     |
| ----------- | -------------- | --- | --- | ------ | -------------------- | ----------- | --- | --------- | --- | --- |
|             |                |     |     | (Vekt: | 3 | Score:           | on-premise: |     | 5, cloud: | 9)  |     |
| Strategiske | ambisjoner     |     |     |        |                      |             |     |           |     |     |
on-premise gis score 5. Dagens plattform har bevist å håndtere den norske kjernevirksomheten solid,
og vekstmålet på fem nye butikker årlig innenlands representerer kun en lineær skalering innenfor
et veletablert driftsmønster. Ambisjonene strekker seg imidlertid utover Norges landegrenser. Denne
oppskaleringen krever en grensekryssende drift som i et on-premise-scenario kan forutsette drift av
| tunge, kostbare |     | separate | datasentre |     | i hvert | land. |     |     |     |     |
| --------------- | --- | -------- | ---------- | --- | ------- | ----- | --- | --- | --- | --- |
Den cloud-drevne plattformen tilrettelegger for den typen grensekryssende konsolidering som Europris’
strategiske ambisjoner krever. På grunnlag av Europris’ planer om konsolidering, ekspansjon og ambi-
sjoner, tilbyr cloud strukturelle fordeler, som standardiserte systemmaler som kan rulles ut sentralt til
nye og ombygde butikker uten lokal IT-konfigurasjon, og sentrale oppgraderinger skjer umiddelbart på
tvers av samtlige enheter. At scoren havner på 9, skyldes utelukkende den iboende usikkerheten knyttet
til «organisatorisk-fit» og kompetansetap, som redegjort for under fit.
|            |               |        |             | Tabell     | 5.2:             | Vektet           | benchmark: | Strategi               |          |        |
| ---------- | ------------- | ------ | ----------- | ---------- | ---------------- | ---------------- | ---------- | ---------------------- | -------- | ------ |
| Kriterier  |               |        |             |            | Vekt             |                  | on-premise |                        | Cloud    |        |
|            |               |        |             |            | (1               | til 3)           | Score      | Vektet                 | Score    | Vektet |
| Strategisk | posisjonering |        |             |            |                  | 3                | 6          | 18                     | 8        | 24     |
| Bevisste   | avveininger   |        |             |            |                  | 3                | 6          | 18                     | 8        | 24     |
| Sammenheng |               | mellom | aktiviteter |            |                  | 3                | 6          | 18                     | 7        | 21     |
| Strategisk | ambisjon      |        |             |            |                  | 3                | 5          | 15                     | 9        | 27     |
| Totalsum   |               |        |             |            |                  |                  |            | 69                     |          | 96     |
|            |               | Skala: | 1 til       | 10. Høyere | score            | = driftsmodellen |            | støtter strategien     | i større | grad.  |
|            |               |        | Basert      | på         | strategianalysen |                  | i kapittel | 4.4 og FS2-drøftingen. |          |        |
115

5.3 FS3: Kostnadsendringer
5.3.1 Endring fra eierskap til forbruk
De tre første kostnadskategoriene fra kapittel 4.5; forhåndsinvesteringer, programvarelisenser og
drift/vedlikehold, utgjør overgangen fra en eierskapsmodell til en forbruksmodell, et gjennomgående
skifte i IT-økonomien. Skiftet vurderes som reelt og betydelig, men det er viktig å skille mellom de tre
kategoriene, ettersom de kan påvirke Europris’ økonomi på vidt forskjellige måter.
Forhåndsinvesteringer
Det mest markerte kostnadsendringen som man kan forvente i en migrering er det identifiserte gapet
mellom driftmodellene i kapitalbindingen (se tabell 4.30). Analysen viser at on-premise krever betydelige
forhåndsinvesteringer (CAPEX) i maskinvare og infrastruktur, mens cloud eliminerer denne posten
fullstendig. Funnet samsvarer med den utbredte oppfatningen i litteraturen om at cloud fjerner den
initiale kapitalbarrieren(Jaiswal, 2025; Katuri, 2025; Kinnunen & Kinnunen, 2025; Mhaskey, 2025;
Rosati & Lynn, 2020; Singh, 2025). I Europris’ spesifikke kontekst kan dette utgjøre en vesentlig
finansiell effekt, siden de investerer årlig om lag 50 millioner kroner i IT-og vedlikehold (Europris, 2025c,
s.32). En frigjøring av denne kapitalen kan gi økt finansiell handlefrihet til økt utbytte, reinvestering i
kjernevirksomheten eller finansiering av selve migreringsprosjektet. For en kostnadsdrevet lavprisaktør
kan en slik kapitalfrigjøring utgjøre et strategisk konkurransefortrinn.
Enalternativtolkningerimidlertidatdennefordelenoverdrivesicloud-diskursen.Nårmaskinvarenførst
er avhendet, oppstår det ingen ytterligere kapitalbesparelse. Fordelen er med andre ord en engangseffekt,
og den langsiktige økonomien avgjøres av de løpende kostnadene. Poenget kan ofte underkommuniseres
i leverandørstyrt markedsmateriell, men er avgjørende for en bedrift som vurderer et 10-årsperspektiv.
Dette understøttes av funn om at leverandørers TCO-kalkulatorer kan gi et ufullstendig bilde ved å
fokusere på enkle driftskostnader og utelate moderniseringskostnader (se tabell 4.41).
Programvarelisenser
Analysen viser at det kan oppstå en endring i kostnadsfaktoren programvarelisenser. Funn fra tabell
4.31 viser en endring fra evigvarende lisenser med årlige vedlikeholdsgebyrer på 15 til 20 prosent
av lisensverdien, til abonnementsbaserte lisenser innbakt i en løpende tjenestepris. Denne endringen
understreker endringen fra eierskapet til forbruksmodell.
I et konsern der IT-kostnader konkurrerer med andre strategiske investeringer, har denne forutsigbar-
heten en egenverdi utover det rent regnskapsmessige. For Europris kan dette skiftet vises fra ujevne
engangsutbetalinger til økt forutsigbarhet i budsjetter men er noe oppgaven ikke kan si med sikkerhet
gitt oppgavens avgrensninger.
Det identifiseres imidlertid en vesentlig motvekt oligopol-risikoen. Oligopol, referer til de få store
aktørene som dominerer cloud-markedet (se kapittel 2.2.6). Ved å flytte til en cloud-tjeneste, eksem-
pelvis Infor CloudSuite på AWS (Infor, 2026a), låser Europris seg til en prismodell de har begrenset
kontroll over. Dette står i kontrast til on-premise, hvor lisensvilkårene er forhandlet frem og låst over
116

kontraktsperioden. Kostnadskonsekvensen av denne avhengigheten vurderes som reell, men vanskelig å
kvantifisere. Den representerer en usikkerhet snarere enn en kostnad, og usikkerhet har en pris i ethvert
investeringsregnskap.
Drift og vedlikehold
Driftogvedlikeholdvirkeråværedenmestomstridtekostnadskategorienilitteraturen,oganalysensfunn
plasserer seg midt i denne debatten. På den ene siden tyder funnene i tabell 4.32 på at det liten tvil om
at cloud eliminerer kostnader til fasiliteter og manuelt vedlikehold. Ansvaret overføres til leverandøren
gjennom en evergreen-modell med kontinuerlige oppdateringer, som kartlagt i driftmodellanalysen i
tabell 4.5. For en IT-avdeling som i dag bruker betydelige ressurser på operativ drift, tolkes dette som
en reell avlastning med direkte økonomisk verdi.
På den andre siden utfordrer empirisk forskning antakelsen om at cloud alltid er billigst i drift. Studier
viser at store virksomheter med over 1000 brukere kan oppnå lavere løpende driftskostnader ved å
beholde on-premise. Fra SWOT-analysen i tabell 4.2.1 vises at on-premise løsninger kan nå et break-
even-punkt etter 4,2 år, hvoretter løsningen kan ha opptil 34,6 prosent lavere årlige driftskostnader
enn tilsvarende cloud-abonnementer. For Europris, med over 5400 ansatte og et ERP-system som
allerede er implementert og nedbetalt, er dette et tungtveiende motargument. Det reiser spørsmålet om
kostnadsbesparelsene ved cloud primært tilfaller mindre virksomheter som ikke har stordriftsfordeler i
egen drift.
Vurderingen på dette punktet er at litteraturen ikke gir et entydig svar, og at Europris’ størrelse
plasserer bedriften i et grenseland der begge modeller kan forsvares økonomisk. En fullstendig kostnads-
sammenligning ville forutsatt et systemregnskap som bryter ned de faktiske kostnadene per post: ekstern
vedlikeholdsavgift, ekstern driftskostnad, brukerstøtte, konsulentbistand og intern forvaltningskost.
Slike data har ikke vært tilgjengelige for denne oppgaven, og dette er en klar begrensning ved studien.
Fremtidig forskning med tilgang til Europris’ faktiske driftsregnskap ville kunne gi et mer presist svar.
5.3.2 Overgangsfasen: implementering
Implementering
Implementering utgjør en kostnadsendring som kun skjer engang, i overgangen mellom modellene.
Dette engangsgapet i kostnadsfaktoranalysen viser i tabell 4.33 at cloud-implementeringer generelt er
leverandørstyrte og raskere enn on-premise-installasjoner. For Europris er dette funnet imidlertid lite
relevant i praksis, ettersom Infor M3 allerede er implementert on-premise og implementeringskostnaden
er allerede håndtert (når migrering til Infor fra Movex i 2023 (Europris ASA, 2023)). Kostnadsfaktoren
har derfor kun en relevant for Europris dersom de igangsetter migrering til cloud og implementerer en
ny driftmodell.
Cloud-alternativet innebærer derimot en betydelig byttekostnad, slik det er definert i teorikapittelet som
kostnaden ved å erstatte dagens løsning med en ny (2.3.4). Samtlige integrasjoner i MEC-plattformen
må overføres til ION, ettersom MEC ikke kommuniserer med cloud-miljøet. At byttekostnadene ved
ERP-skifter ofte er høye, og at et bytte kan resultere i et høyere årlig kostnadsnivå dersom den gamle
117

løsningen har lav eierskapskostnad (se kapittel 2.3.4), forsterker vurderingen om at denne posten er den
største enkeltusikkerheten i cloud-alternativets kostnadsprofil.
Ytterligere funn fra driftmodellanalysen kan bidra til å forsterke dette bildet. Som dokumentert i de
ytterlige kostnadsfunn i tabell 4.41 overskrider 70 prosent av ERP-implementeringsprosjekter fastsatte
budsjetter. Fra kostnadsfaktoranalysens ytterligere funn kan TCO-kalkulatorer fra cloud-leverandører
kan gi et ufullstendig bilde av de reelle overgangskostnadene i en implementering. Dette er ikke et
argument mot migrering, men et argument for grundig forarbeid og realistisk budsjettering.
5.3.3 Løpende operasjonelle kostnadsforskjeller
Nedetidrisiko
Nedetid er operasjonelt kritisk for en detaljhandelsbedrift som håndterer ∼60 millioner årlig kundetrans-
aksjoner og forsyner over 380 butikker (se nøkkeltall 1.3.1). Kostnadsfaktoranalysen viser imidlertid at
kostnadsfaktorendringen, eller kostnadsgapet, mellom modellene på dette punktet er moderat. Cloud
tilbyr en SLA på 99,9 % oppetid (se tabell 4.34), men funn fra SWOT-analysen viser at en veldre-
vet on-premise-installasjon med et kompetent driftsteam oppnår i praksis tilsvarende nivå (se tabell
4.2.1). Kostnadsendringen ligger primært i hvem som bærer risikoen og betaler for det, ikke i forventet
nedetidsomfang.
Vurderingen er imidlertid forbundet med usikkerhet. Uten tilgang til Europris’ historiske nedetidsstati-
stikk kan det ikke fastslås om dagens on-premise-drift faktisk oppnår 99,9 prosent oppetid slik funnet
tilsier, eller om det er et urealisert potensial for forbedring gjennom cloud. Dette er et område der
videre forskning med operasjonelle data ville styrket analysegrunnlaget betydelig.
Skalerbarhet
Skalerbarhet er den tydeligste kostnadsfordelen ved cloud, særlig for en sesongbasert virksomhet
som Europris. Kostnadsfaktoranalysen i tabell 4.35 viser at On-premise-maskinvare dimensjoneres for
toppbelastning (typisk julehandel og påske) og står følgelig underutnyttet store deler av året. Dette
representerer en vedvarende form for overprovisjonering som direkte påvirker bunnlinjen som identifisert
i ytterligere funn om overdimensjonering i tabell 4.40. Cloud sin pay-as-you-go-modell snur denne
logikken fundamentalt.
Bildet kan likevel nyanseres. Den praktiske realiseringen av denne fordelen forutsetter at Euro-
pris etablerer intern styring som forhindrer ukontrollert forbruksvekst, den såkalte cloud-sprawl-
problematikken(Singh, 2025). Dette illustrerer et grunnleggende skille mellom effekt og gevinst, slik
det er redegjort for i teorikapittelet (2.3.4). Cloud-elastisitet er en teknisk effekt, men den økonomiske
gevinsten realiseres først når bedriften aktivt styrer forbruket. Uten slik styring forblir effekten urealisert
i regnskapet, på samme måte som frigjort tid hos en ansatt først blir en gevinst når ledelsen faktisk
fjerner en tilsvarende ressursmengde (Christensen, 2021).
118

Opplæring
Analysen viser at opplæringskostnaden ser ut til å endre karakteren snarere enn omfanget ved en
migrering. Mens on-premise krever kontinuerlig opplæring i maskinvarevedlikehold, skifter cloud kompe-
tansebehovet mot plattformoptimalisering og kostnadsstyring (se tabell 4.36). Analysen gir lite grunnlag
for å hevde at kostnaden endres dramatisk i noen av retningene, men erkjenner at dette er et område der
studien har begrenset datagrunnlag. Inngående intervjuer med Europris’ HR-avdeling eller IT-ledelse
kunne gitt et mer nyansert bilde av kostnadsfaktorgapet for opplæring.
Sikkerhet og backup
Sikkerhetskostnaden følger et mønster som ligner på drift og vedlikehold. Der Cloud overfører ansvaret
for infrastruktursikkerhet til leverandøren gjennom Shared Responsibility Model, krever On-premise
dedikerte investeringer i sikkerhetsutstyr, programvare og personell on-site (se tabell 4.37). Dersom
kostnadsfaktorendringen er med på å fjerne store kostnader, tolkes funnet som en kostnadsfordel for
cloud som driftmodell. For en Europris, der cyberrisiko eksplisitt nevnes i årsrapporten (Europris, 2025a,
s.31), har sikkerhetskostnaden en strategisk dimensjon som går utover det rent økonomiske.
Compliance
Av de ni kategoriene er compliance den der gapet mellom modellene virker minst (4.38). Cloud-
leverandøren tilbyr forhåndsvalidert Compliance på plattformnivå, men Europris’ regulatoriske ekspone-
ring, personvernlovgivning, regnskapsstandarder og kravene som følger av å være børsnotert, vedvarer
uavhengig av driftsmodell. Funnene tolkes som at Compliance-kostnaden i all hovedsak er applikasjons-
og forretningsdrevet, ikke infrastrukturdrevet. En migrering endrer derfor lite på dette punktet.
5.3.4 Tre økonomiske scenarier for Europris
Drøftingen over viser at kostnadsbildet ikke kan reduseres til et binært valg mellom on-premise og cloud.
Slik dette prosjektet anser det, foreligger det reelt sett tre økonomiske scenarier for Europris, med svært
ulik kostnadsprofil på kort og lang sikt. Her presenteres disse som et tankeverktøy for beslutningstakere
snarere enn en uttømmende analyse.
Scenario A: Oppgradere on-premise til Tech 2.0
Den minst kostnadskrevende veien på kort sikt, med en estimert oppgraderingskostnad på om lag én
million kroner (Europris-kilde, 2026). Driftsmodellen forblir uendret, og End-of-life-problematikken
utsettes i tid. Vurderingen er at dette er et defensivt, men forutsigbart valg. Imidlertid er det viktig å
påpeke at Tech 2.0 på et tidspunkt også vil nå sin EOL, og at dette scenariet derfor kun kjøper tid,
ikke løser det underliggende dilemmaet.
Scenario B: Migrere til Cloud
Detmestkostnadskrevendescenarietpåkortsikt,drevetavbyttekostnadenvedMECtilIONognyeabon-
nementslisenser. Til gjengjeld elimineres fremtidige maskinvareinvesteringer, og EOL-problematikken
119

løses strukturelt gjennom evergreen-prinsippet. Vurderingen er at dette scenariet gir den beste langsik-
tige kostnadsposisjonen, men også en usikkerhet. Den langsiktige kostnadsprofilen avhenger av faktorer
som Europris har begrenset kontroll over, og det er blant annet hyperscale-leverandørenes prismodeller,
abonnementseskalering ved økt transaksjonsvolum, og hvorvidt stordriftsfordeler i egen drift ville gitt
lavere kostnader on-premise.
Scenario C: Utsette beslutningen
Det billigste scenariet på kort sikt, men også det mest risikable. Vurderingen er at dette scenariet er
potensielt en fallgruve, siden kostnaden ved passivitet er usynlig, men reell. Økende supportkostnader
for en plattform som nærmer seg EOL, voksende teknisk gjeld, og en stadig kortere tidshorisont for
å gjennomføre et kontrollert løft akkumuleres gradvis. I verste fall tvinges bedriften til en dyrere og
dårligere planlagt migrering i senere tid.
Disse tre scenariene understreker et sentralt poeng: Kostnadsgapet mellom on-premise og cloud er ikke
statisk, men utvikler seg over tid. Scenario A kjøper tid, men løser ikke det underliggende dilemmaet.
Scenario B krever mest nå, men gir varig arkitektonisk frihet. Scenario C er tilsynelatende gratis, men
akkumulerer usynlige kostnader.
5.3.5 Ytterligere kostnadsfunn utenfor de ni kategoriene
Under gjennomføringen av kostnadsfaktoranalysen ble det identifisert tre ytterligere kostnadsfaktorer
i kildegrunnlaget (se 4.5.1). Selv om disse falt utenfor de ni forhåndsdefinerte kategoriene, vurderes
de som avgjørende for et helhetlig kostnadsbilde. At faktorene opptrer på tvers av uavhengige kilder
indikerer at de utgjør systematiske kostnadsdrivere snarere enn tilfeldige avvik.
Skjulte og usynlige kostnader
Litteraturen viser gjennomgående at skjulte kostnader systematisk undervurderes i migreringsprosjekter.
Disse oppstår typisk i grensesnittet mellom systemer, ofte drevet av uforutsett integrasjonskompleksitet,
økt behov for leverandørstøtte og ytelsesvariabilitet. Empiriske studier viser at selv om disse kostnadene
er betydelige, vil gevinstene ved forbedret ytelse og redusert totalkostnad normalt overstige utgiftene.
Skjulte kostnader utgjør dermed en reell risiko, men er sjelden prosjektødende.
For Europris kan integrasjonskompleksitet være en kilde til slike skjulte kostnader. En overgang fra
MEC til ION kan eksponere grensesnitt som i dag fungerer uproblematisk i et stabilt on-premise-
miljø, men som kan avdekke uventede avhengigheter på en ny plattform. Dette fremstår som en
hyppig undervurdert kostnadsdriver i mange cloud-caser. Litteraturen identifiserer styringsmodenhet og
implementeringskvalitet som de viktigste faktorene for å kontrollere disse avvikene. Europris’ evne til
stram prosjektstyring kan følgelig bli vel så avgjørende for den faktiske totalkostnaden som selve valget
av driftsmodell.
120

Overdimensjonering av ressurser
Overdimensjonering er en strukturell arv fra on-premise-modellen, der maskinvare dimensjoneres for
fremtidigvekstogekstremebelastningstopper.Dettekanresultereriatbetydeligkapasitetstårubenyttet
i normaldrift, noe som representerer en iboende kostnadsulempe. Litteraturen advarer samtidig mot
en velkjent fallgruve ved cloud-migreringer, der organisasjoner har en tendens til å kopiere det gamle
dimensjoneringsmønsteret (lift and shift), og dermed videreføre kapasitets-underutnyttelsen i et nytt
kostnadsregime.
Siden retailbransjen er sterkt drevet av sesongsvingninger, kan det oppstå et initiativ til å la ressursene
være dimensjonert for sesonghandelen gjennom hele året, også i cloud. Uten en disiplinert og dynamisk
kapasitetsstyring, kan en vesentlig del av de potensielle cloud-besparelsene gå tapt. Dette illustrerer et
viktig skille mellom effekt og gevinst, der den tekniske muligheten for dynamisk skalering er en effekt,
men gevinsten realiseres først gjennom aktiv forvaltning.
Planleggingsfeil og estimeringsutfordringer
Migrering avviker fundamentalt fra ordinær drift, og innsatsestimater har en tendens til å være
systematisk for lave. Som tidligere vist, overskrider 70 prosent av ERP-implementeringsprosjekter
fastsatte budsjetter (tabell 4.41).
Target Canadas mislykkede ERP-utrulling, dokumentert i migrasjonsrisikoanalysen, illustrerer konse-
kvensene. Der optimistiske prognoser for det canadiske markedet, kombinert med mangelfull planlegging,
resulterte i tomme butikkhyller, kaotiske distribusjonssentre og et tap på om lag 7 milliarder dollar (se
tabell 4.9).
Urealistiske forventninger forsterker problemet. Analysen viser at organisasjoner og leverandører ofte
legger til grunn overoptimistiske ambisjoner (som umiddelbare kostnadsreduksjoner på 30 prosent eller
99,99 prosent oppetid for utdaterte applikasjoner) noe som tåkelegger det faktiske risikobildet og skaper
en fundamental forventningsbrist mellom budsjett og reelt utfall (se tabell 4.41). TCO-kalkulatorer fra
cloud-leverandører kan i tillegg gi et ufullstendig bilde ved å fokusere på enkle, målbare driftskostnader
og utelate moderniseringskostnader (se tabell 4.41).
Usikkerheten rundt estimater og planlegging handler om to ting, slik det er redegjort for i teorikapittelet
(se kap. 2.3.4): statistisk usikkerhet i estimatene (allowance) og uforutsette hendelser som ikke lot seg
forutse (contingency). Ytterligere funn fra kostnadsfaktoranalysen viser at en endring av prosjektets
avtalte rammer, eller risiko knyttet til marked, teknologi eller organisasjon, faller i den siste kategorien.
Innsatsestimater er ofte svært unøyaktige, og å utelukkende øke arbeidsbelastningen for å overholde
urealistiske estimater er ikke bærekraftig (se tabell 4.41). Et realistisk kostnadsestimat for en cloud-
migrering bør derfor inkludere et eksplisitt risikopåslag som dekker begge disse kategoriene.
Et motstykke til dette pessimistiske bildet er funnet om at organisasjoner som allokerer minimum 12
prosent av det totale prosjektbudsjettet til innledende forundersøkelser, oppnår 52,4 prosent høyere
avkastning på investeringen (se tabell 4.41). For Europris kan dette innebære at strategiske og tekniske
forundersøkelser utgjør en egenverdi, da den systematiske kartleggingen i seg selv reduserer risikoen for
kostnadsoverskridelser. Grundighet i planleggingsfasen representerer dermed ikke en ren merkostnad,
men en risikoreduserende investering.
121

| 5.3.6 | Benchmark: |     |     | Kostnadsendringer |     |     |     |     |     |
| ----- | ---------- | --- | --- | ----------------- | --- | --- | --- | --- | --- |
Basert på drøftingen av kostnadsgapet ovenfor, presenteres her en strukturert benchmark av kostnads-
faktorene. Evalueringen følger metodikken i delkapittel 3.3.6 og benytter Bradfords weighted score sheet
for å sammenligne on-premise og cloud på tvers av de ni kostnadskategoriene fra kapittel 4.5. Vektene
reflekterer kostnadsgapets størrelse og vedvarenhet for Europris, slik begrunnet i drøftingen over.
| Evaluering |     | av kostnadskriterier |     |        |            |     |             |           |     |
| ---------- | --- | -------------------- | --- | ------ | ---------- | --- | ----------- | --------- | --- |
|            |     |                      |     | (Vekt: | 3 | Score: |     | on-premise: | 2, cloud: | 10) |
Forhåndsinvesteringer
Vekten er satt til 3 fordi dette er det største enkeltgapet mellom modellene. On-premise binder titalls
millioner kroner i maskinvare og infrastruktur, mens cloud eliminerer denne posten fullstendig. For en
bedrift som utbetaler 50 til 60 prosent av overskuddet til aksjonærene, har frigjøringen av kapital en
| direkte             | og målbar | effekt | på     | finansiell | handlefrihet. |             |     |           |     |
| ------------------- | --------- | ------ | ------ | ---------- | ------------- | ----------- | --- | --------- | --- |
| Programvarelisenser |           |        | (Vekt: |            | 2 | Score:    | on-premise: |     | 5, cloud: | 7)  |
Vekten er satt til 2 fordi gapet er reelt, men lisensandelen av total TCO er moderat. Skiftet fra engangs-
sum til abonnement gir økt budsjettforutsigbarhet, men oligopol-risikoen (AWS, Azure) introduserer en
| usikkerhet | om          | fremtidig | prisnivå |     | som er     | vanskelig   |     | å kvantifisere. |     |
| ---------- | ----------- | --------- | -------- | --- | ---------- | ----------- | --- | --------------- | --- |
| Drift og   | vedlikehold |           | (Vekt:   |     | 3 | Score: | on-premise: |     | 3 , cloud:      | 8 ) |
Vekten er satt til 3 fordi dette er det største løpende gapet, og fordi det er den mest omstridte kost-
nadsposten i litteraturen. Cloud eliminerer fasiliteter, maskinvarevedlikehold og patching gjennom
evergreen-modellen. Empirisk forskning indikerer imidlertid at store aktører kan oppnå lavere drifts-
kostnader on-premise etter break-even. Over en 10-årsperiode utgjør dette et betydelig beløp, og gapet
| vedvarer       | gjennom | hele | systemets |            | levetid.    |     |     |           |     |
| -------------- | ------- | ---- | --------- | ---------- | ----------- | --- | --- | --------- | --- |
| Implementering |         |      | (Vekt:    | 2 | Score: | on-premise: |     | 7,  | cloud: 4) |     |
Vekten er satt til 2 fordi dette er et engangsgap, om enn et betydelig et. On-premise representerer status
quo og krever ingen nye implementeringskostnader. Cloud-alternativet innebærer en byttekostnad der
samtlige MEC-integrasjoner må overføres til ION. Forskning viser at 70 prosent av ERP-prosjekter
overskrider budsjetter, men dette er en prosessrisiko, ikke en garantert merkostnad.
|     |     | (Vekt: | 1   | | Score: | on-premise: |     | 5,  | cloud: 8) |     |
| --- | --- | ------ | --- | -------- | ----------- | --- | --- | --------- | --- |
Nedetidsrisiko
Vekten er satt til 1 fordi kostnadsgapet mellom modellene er marginalt, til tross for at nedetid er
operasjonelt kritisk. Cloud tilbyr SLA på 99,9 prosent oppetid, men en veldrevet on-premise-installasjon
oppnår i praksis tilsvarende nivå. Forskjellen i forventet nedetidskostnad over tid er liten.
|     |     | (Vekt: | 2 | | Score: | on-premise: |     | 4 , cloud: | 9 ) |     |
| --- | --- | ------ | --- | ------ | ----------- | --- | ---------- | --- | --- |
Skalerbarhet
Vekten er satt til 2 fordi gapet er betydelig og vedvarende for en sesongbasert virksomhet. On-
premise-maskinvare dimensjoneres for toppbelastning og står underutnyttet i lavsesong, en form for
overprovisjonering som direkte påvirker bunnlinjen. Cloud sin pay-as-you-go-modell gir et langt bedre
| samsvar | mellom | kostnader |     | og faktisk | forbruk. |     |     |     |     |
| ------- | ------ | --------- | --- | ---------- | -------- | --- | --- | --- | --- |
122

Opplæring (Vekt: 1 | Score: on-premise: 6, cloud: 7)
Vektenersatttil1fordigapetersmalt.Beggemodellerkreveropplæring,ognettokostnadenervanskelig
å kvantifisere. On-premise krever maskinvarekompetanse, cloud krever plattformkompetanse. Det er lite
som tyder på at opplæringsbudsjettet endres dramatisk.
Sikkerhet og backup (Vekt: 2 | Score: on-premise: 4 , cloud: 8 )
Vekten er satt til 2 fordi gapet er moderat, men reelt. Cloud inkluderer standardisert sikkerhet og
backup i abonnementet gjennom Shared Responsibility Model. On-premise krever egne investeringer
i sikkerhetsutstyr, programvare og personell. For en virksomhet med økende cyberrisiko er dette en
relevant, men ikke dimensjonerende kostnadsfaktor.
Compliance (Vekt: 1 | Score: on-premise: 5 , cloud: 6 )
Vekten er satt til 1 fordi gapet er marginalt. Cloud-leverandøren tilbyr forhåndsvalidert compliance på
plattformnivå, men Europris’ regulatoriske eksponering (personvern, regnskap, børsnotert) vedvarer
uavhengig av driftsmodell. Juridiske kostnader og compliance-arbeid på applikasjonsnivå forblir i stor
grad uendret.
Tabell 5.3: Vektet benchmark: Kostnadsfaktor
Kostnadskriterium Vekt On-premise Cloud
(1 til 3) Score Vektet Score Vektet
Forhåndsinvesteringer 3 2 6 10 30
Programvarelisenser 2 5 10 7 14
Drift og vedlikehold 3 3 9 8 24
Implementering 2 7 14 4 8
Nedetidrisiko 1 5 5 8 8
Skalerbarhet 2 4 8 9 18
Opplæring 1 6 6 7 7
Sikkerhet og backup 2 4 8 8 16
Compliance 1 5 5 6 6
Totalsum 17 71 131
Skala: 1 til 10. Høyere score = mer fordelaktig kostnadsprofil.
Vekt: 3 = stort og vedvarende gap, 2 = moderat gap, 1 = marginalt gap.
Basert på kostnadsfaktoranalysen i kapittel 4.5 og case-spesifikke vurderinger.
123

5.4 Videre diskusjon og anbefalinger
5.4.1 Alternative tolkninger
En god drøfting er å vurdere om dataene kan tolkes annerledes. Hvis kostnad er det aller viktigste for
Europris, kan man argumentere for at det lønner seg å beholde dagens løsning så lenge som mulig for å
utnytte investeringene som allerede er gjort. Bedriften kan i så fall oppgradere til Tech 2.0 for å holde
driften i gang. Dette er et rasjonelt alternativ hvor man tar de oppgraderingene som kreves for å støtte
ekspansjonen i Sverige underveis. Da får bedriften også tid til å bygge cloud-kompetanse internt før
dagens plattform fases ut og utføre ekspansjonen som et «a long-term value creation project», som
konsersjefen selv omtaler det (Europris, 2025a, s.10). Å utsette overgangen er en legitim strategi hvis
målet kun er å bevare kostnader. Likevel er det viktig å presisere at det bare er Europris selv, med sine
interne regnskapstall, som kan avgjøre om dette faktisk er mest lønnsomt på sikt.
5.4.2 Oppgavens styrker og svakheter
En styrke i oppgaven ligger triangulerings-metodikken som er brukt og den todelte analysestrukturen.
Ved å systematisk skille mellom et uavhengig teknologiperspektiv (Makro) og bedriftens spesifikke
virkelighet (Case), unngår oppgaven at interne utfordringer farger den generelle teknologivurderingen.
Å vurdere de tekniske, strategiske og økonomiske dimensjonene parallelt, basert på uavhengig forskning
(PRISMA),offentligtilgjengeligerapporteroginnsiktfrainternekilder,giretrobustbeslutningsgrunnlag.
Innsikten fra Europris var strengt begrenset til en oversikt over integrasjonslandskapet (Relex, MEC,
Infor M3 versjon 13.4, BestillingsWeb), forestående End-of-life for Tech 1.0, og nødvendigheten av å løse
teknisk gjeld knyttet til harde koblinger. Mer detaljert teknologisk innsikt over bedriftens infrastruktur
gitt et mer nøyaktig resultat for driftmodellanalysen. Likevel er det nettopp sammenstillingen av
Makro-teori og Case-spesifikk arkitektur som gir oppgaven en valid High Level Assessment.
Oppgavensåpenbaresvakheterfraværetavinterneøkonomiskedata.Mangelenpåabsolutteregnskapstall
ogbudsjetterforIT-driftentvingerTCO-vurderingenoverikvalitativeestimaterderbreak-evenpunkter
hviler på eksterne oppgaver og ikke bedriftens egen regnskapsbok. I tillegg foreligger det ingen formell,
skriftlig IT-strategi i konsernet, slik at IT-intensjonene i strategianalysen i stor grad måtte utledes
gjennom bedriftens offentliggjorte strategier og overordnede mål. Oppgavens diskusjonskapittel styrkes
av ekspertinterjuet, fordi det tilfører en bransjerelevant stemme fra det norske markedet som anses som
svært verdifull i en oppgave som vurderer en norsk detaljehandelaktør. En slik stemme burde vært
forsterket med flere intervjukilder, slik at funnene i større grad kunne blitt sjekket opp mot andres
erfaringer, noe som ville redusert faren for at drøftingen farges av én persons subjektive oppfatning.
5.4.3 Oppgavens relevans
Selv om oppgaven er designet som en casestudie av en detaljhandelsaktør kan funnene ha overførings-
verdi for lignende bedrifter. Siden oppgaven gjennomfører en overordnet strategisk vurdering unngår
den å bli begrenset av spesifikke regnskapsdetaljer som kun gjelder for én enkelt bransje. Fokuset
124

rettes i stedet mot å identifisere fundamentale kostnadsdrivere og strukturelle utfordringer. Innsikte-
ne knyttet til demonstrerer faren ved dypt forankret teknisk gjeld og
|     | infrastructural | embeddedness |     |
| --- | --------------- | ------------ | --- |
modifikasjonstunge integrasjoner. Behovet for et Clean Core prinsipp og overgangen fra CAPEX til
OPEX gjelder fundamentalt for tilnærmet alle store bedrifter som vurderer å migrere eldre løsninger
for ERP til cloud. De sentrale nøkkelpunktene og det metodiske rammeverket kan dermed benyttes
som et beslutningsgrunnlag av andre bedrifter i en tilsvarende moderniseringsprosess.
| 5.4.4 Anbefalinger |              |              |               |
| ------------------ | ------------ | ------------ | ------------- |
| Ut ifra oppgaven   | gis følgende | anbefalinger | til Europris: |
1. Håndter teknisk gjeld før migrering Modernisering av MEC-integrasjonene og BestillingsWeb
bør gjennomføres mens bedriften fortsatt er on-premise, slik at overgangsrisikoen isoleres fra selve
cloud-migreringen.
2. Planlegg for kompetanseskift og endringsledelse IT-ressurser med spesialisert on-premise-
kompetansebørinvolverestidligogtilbysomskoleringtilcloud-drift,slikatviktigdomeneforståelse
| ikke går | tapt i overgangen. |     |     |
| -------- | ------------------ | --- | --- |
3. Etabler kostnads- og kapasitetsstyring cloud sin elastisitet gir kun økonomisk gevinst dersom
kapasiteten aktivt skaleres ned i lavsesong. En videreføring av on-premise-baserte dimensjo-
neringsvaner, der kapasitet holdes konstant for toppbelastning, vil redusere den økonomiske
fordelen.
| 5.5 Refleksjoner |     | av prosjektet |     |
| ---------------- | --- | ------------- | --- |
I den følgende seksjonen reflekteres det over prosjektets gjennomføring, herunder samarbeid, metodiske
| valg, fremdrift,      | læring og måloppnåelse. |                    |                 |
| --------------------- | ----------------------- | ------------------ | --------------- |
| 5.5.1 Arbeidsmetodikk |                         | og                 | prosjektstyring |
| Smidig tilnærming     | vs.                     | fossefallsmodellen |                 |
Arbeidsprosessene har i hovedsak vært organisert etter smidige prinsipper, og en variant av Scrum
ble benyttet for å sikre fremdrift (se kapittel 3.4). Det ble organisert med sprinter på 1–2 uker, som
ga en fast rytme i arbeidet, og tilpassede standups med en frekvens på 3–4 ganger per uke ivaretok
kontinuerlig koordinering på tvers av fysiske og digitale lokasjoner. Dette var særlig viktig gitt at ett
medlem deltok digitalt, og at alle møter derfor ble avholdt i et digitalt rom via Teams.
125

Prosjektstyringsvalg
Valget av en smidig tilnærming fremfor en helhetlig fossefallsmodell (Waterfall) ble i prosjektstarten
vurdert for risikabel, da vi fryktet at en steg-for-steg prosess kunne føre til at om det dukket opp
avgjørende funn for de delene av oppgaven som allerede var ferdig, ville det enten ledet til tidskrevende
omskrivninger eller ufullstendig oppdragsutførelse. Hensikten med de smidige elementene var å sikre
fleksibilitet. I ettertid vurderte gruppen om det likevel var hensiktsmessig å velge en smidig tilnærming
for oppgaven. Analysearbeidet har på en naturlig måte utartet seg i en stegvis progresjon der hver fase
har lagt føringer for den neste, som har ført til at den løpende fleksibiliteten i noen tilfeller likevel førte
til uforutsett omarbeid. En ren, rigid Waterfall-modell kunne potensielt ha sikret en mer disiplinert og
stabil progresjon, og dermed forhindret at tidligere faser kontinuerlig måtte revideres. Men gruppen
anser likevel at en hybrid løsning mellom smidig og waterfall har fungert tilstrekkelig.
Scrum ikke anvendt fullt ut, men fungerte som en fleksibel ramme for justeringer underveis og løpende
dialog med oppdragsgiver og veileder. Trello sin plug-in-funksjon Planyway har også blitt brukt for å
utforme fremdriftsplanen, som har fungert som den overordnede prosjektplanen. Den har blitt revidert
i løpet av prosjektet, spesielt under utviklingen av metodekapittelet, som krevde mer tid og ressurser
enn planlagt. Dette gjelder særlig arbeidet med rammeverket PRISMA-ScR, som beskrives under 5.5.4.
Retrospektivene har blitt benyttet aktivt, da dette falt gruppen naturlig å inkludere i møtevirksomheten.
Gruppen har ofte vurdert hva de selv kunne gjort bedre og vært fleksible for tilpasning til oppgavens
beste, der det var behov. Derimot ble sprint planning ikke benyttet så aktivt som tiltenkt, og årsaken
til dette er at selv med en overordnet fremdriftsplan, målsetting og inndelte sprinter, så har det vært
utfordrende å utforme konkrete leveranseplaner for hver eneste Sprint. Dette gjaldt spesielt i perioden
før prosjektet hadde utformet et tydelig Scope etterfulgt av tydelige definerte leveranser. Istedet for
sprint planning med detaljerte leveranseplaner tilknyttet hver Sprint, ble det mer naturlig å bruke
oppgavens underleveransene som leveranseplaner (1.7.1) og overordnede målsetting for oppgaven. Dette
ble derimot ikke etablert før underleveransene og scopet har landet.
Risikostyring
Den planlagte risikostyringen for prosjektet med intern risikovurdering ble gjennomført i to runder i
løpet av prosjektet. En tredje supplerende runde mot slutten av prosessen kunne ha fanget opp nye
risikoer knyttet til den avsluttende syntesen. Men dette ble nedprioritert til fordel for å ferdigstille
analysearbeidet innenfor den gjenværende tidsrammen. Dette kunne ha fanget opp nyoppståtte risikoer
knyttet til den avsluttende fasen, som for eksempel tidspress under den avsluttende skrivingen eller
formatering.Selvomfraværetavensisterisikovurderingenansessomensvakhet,vurderesrisikostyringen
samlet sett som tilstrekkelig for et prosjekt av dette omfanget.
5.5.2 Samarbeid og kommunikasjon
Internt samarbeid
Fra tidlig i prosjektet har flere verktøy blitt benyttet for å overholde tidsfrister og kommunisere dem
internt. Fremdriftsplan og Kanban-board ble tidlig strukturert og fulgt opp, spesielt i gruppemøter.
126

Utover i prosjektet oppnådde gruppen en større grad av selvstendighet, og med hyppige møter ble
oppdatering av oppgavene i Kanban noe nedprioritert. Siden et gruppemedlem har vært på utenlandsut-
veksling, har det vært hyppige digitale møter. I starten av prosjektet ble det satt et realistisk mål på tre
til fire statusmøter på ukentlig nivå, som i stor grad har blitt overholdt. Nærmere slutten av prosjektet
har denne frekvensen faktisk økt, opptil daglig, noe som reduserte behovet for Kanban-oppdatering da
mye av oppdateringene foregikk muntlig. Gruppemøtene har i stor grad vært statusmøter, men har
i økende grad blitt lengre digitale arbeidsøkter for å sikre at hele prosjektgruppen er på samme side
under arbeidet.
Det har vært noen utfordringer med et slikt «langdistansesamarbeid», spesielt innen det tekniske. Teams
harfungertsomhovedkommunikasjonskanal,menhartidvisværtpregetavdårliglydogdekningskvalitet.
Konsekvensen av dette ble møter som ikke alltid ble fullført i sin helhet, og frustrasjon i gruppen. Det
påvirket ikke fremdriften på et overordnet nivå, men opplevdes som uproduktivt til tider og påvirket
kommunikasjonen.
Frafall i gruppen
En annen utfordring som oppstod, var frafallet av et gruppemedlem. Selv om dette skjedde tidlig i
prosjektfasen måtte oppgavens scope justeres og gruppen måtte raskt omrokkerte roller og ansvar, viste
konsekvensene seg å være mer langvarige enn først antatt. Tilsynelatende gikk overgangen fra fire til tre
medlemmer sømløst, men reduksjonen i kapasitet skapte betydelige ringvirkninger utover i prosjektfor-
løpet. Den økte arbeidsbelastningen på de gjenværende medlemmene, kombinert med implementeringen
av et komplekst metodikkrammeverk som PRISMA-ScR og et omfattende prosjektomfang, førte til
tap av nødvendig tidsbuffer og redusert total timekapasitet. Med fire medlemmer er prosjektgruppen
vesentlig mer robust overfor uforutsette hendelser som sykdom eller eksamensperioder i andre emner.
En direkte konsekvens av den reduserte kapasiteten var at en siste supplerende risikovurdering måtte
nedprioriteres til fordel for å ferdigstille selve analysearbeidet (som diskutert i 5.5.1). Erfaringen med å
håndtere en slik ressursendring anses likevel som en verdifull lærdom og en realistisk forberedelse på
arbeidslivet.
Rapportskriving
Også i arbeidet med rapportskrivingen har samarbeidet fungert godt. Gruppen fordelte tidlig roller og
ansvarsområder, og har løpende fordelt skriveoppgavene mellom seg etter tema og kompetanse, noe som
gjorde det mulig å jobbe parallelt med flere deler av rapporten. Dette har gjort at gruppen har arbeidet
med alle aspekter av oppgaven, og sikret at alle medlemmene leste hverandres tekster underveis og
kom med innspill og forbedringsforslag. På denne måten ble kvalitetssikringen av arbeidsprosessen
opprettholdt. Oppgaven har blitt utformet i Overleaf sin Online Latex Editor, og dokumentet har derfor
hele tiden vært tilgjengelig for gruppen. Det har åpnet for dialog og diskusjon rundt rapportskrivingen,
sikret faglig klarhet, god flyt og et best mulig sluttresultat, samtidig som alle i gruppen har hatt eierskap
til rapporten som helhet.
127

Eksterne samarbeid
Samarbeidet med oppdragsgiver fungerte også svært godt. I prosjektets oppstartsfase ble det avholdt
jevnligemøterderoppdragsgivervistestorinteresseogengasjement,deltesinkompetanseogerfaring,og
bidro tidlig med nødvendig innsikt i systemlandskap og strategiske prioriteringer. Den tette oppfølgingen
skapte trygghet i arbeidet og motiverte prosjektgruppen gjennom hele prosessen. Samarbeidet med
oppdragsgiver har vært verdifull og svært lærerik, og i ettertid ser vi at denne dialogen har vært
essensiell for oppgaven. Det samme gjelder samarbeidet med prosjektets veileder, som har vært et
stabilt «faglig anker» og sikret at prosjektgruppen har holdt en stødig fremdrift i arbeidet.
5.5.3 Læring
Prosjektets første fase var preget av nødvendig kunnskapsheving. Gruppen måtte sette seg inn i både
tekniske temaer, cloud-arkitektur, on-premise-teknologi, ERP-migrering, og i verktøy som LaTeX.
Læringskurven var bratt, særlig på det tekniske området, men den tidlige investeringen i felles forståelse
lønte seg senere i form av bedre teknisk forståelse og et felles språk i gruppen. Prosjektgruppen ønsker
også å belyse at samarbeidet med oppdragsgiver også har bidratt til lærdom og innsikt som har vært
både gunstig for oppgaven, og for prosjektmedlemmene.
5.5.4 Metodikkrefleksjon
Bruken av LaTeX via Overleaf var et gjennomgående metodisk grep som påvirket hele skriveprosessen.
Fordelene, blant annet profesjonell typografi, automatisk kryssreferering, og konsistent kildehåndtering
via BibLaTeX, veide opp for den innledende læringskurven. Samtidig medførte verktøyet en viss rigiditet
i det siste formatarbeidet, der uforutsette kompileringsfeil tidvis forsinket ferdigstillelsen.
Med et tilbakeblikk ser man at tidsbruken knyttet til kildeutvalg for rapporten og spesifikt forsknings-
spørsmål var langt mer krevende enn hva som var forutsett i starten av prosessen. Ved å prioritere den
systematiske metodikken på de mest kritiske strategiske analysene, har man unngått en overflatisk
behandlingavEuropris’kjernebehov.SelvomikkealleforskningsspørsmålbleutsattforenfullPRISMA-
ScR-prosess, vurderes datagrunnlaget som tilstrekkelig for å danne et forsvarlig beslutningsgrunnlag.
128

6 Konklusjon
| Oppfyllelse | av formål |     |     |     |     |     |     |
| ----------- | --------- | --- | --- | --- | --- | --- | --- |
FormåletmedoppgavenvaråprodusereetkvalitativtbeslutningsgrunnlagsomkanbenyttesavEuropris
i et kommende forprosjekt. Oppgavens underleveranser (1.7.1) fungerte som prosjektets delmål, og det
har vært prosjektgruppens hovedfokus å fullføre disse. Samlet vurderes dette formålet som oppnådd. De
tre forskningsspørsmålene er besvart gjennom separate analyser og sammenstilt i hver sin benchmark.
FS 1: Med dagens eksisterende løsning, hva er trusselfaktorer og potensielle gevinster med å migrere
| On-Premise          | til Cloud? |                                  |     |                  |     |              |     |
| ------------------- | ---------- | -------------------------------- | --- | ---------------- | --- | ------------ | --- |
| Driftmodellanalysen | viser      | at med dagens on-premise-løsning |     | er               |     |              |     |
|                     |            |                                  |     | trusselfaktorene | ved | en migrering | i   |
overgangsfasen. Kompleksiteten ved ombygging av eksisterende integra-
| hovedsak | konsentrert | i   |     |     |     |     |     |
| -------- | ----------- | --- | --- | --- | --- | --- | --- |
sjoner, risiko for driftavbrudd i en tett integrert verdikjede, og intern endringsmotstand knyttet til
kompetanseskifte. De potensielle gevinstene er strukturelle og langsiktige, fordi en standardisert
plattform som oppdateres kontinuerlig, frigjøring av interne IT-ressurser fra operativ drift og dynamisk
skalering, som støtter fremtidig vekst. Truslene truer hovedsakelig daglig drift på kort sikt, mens
| gevinstene | realisers over | tid. |     |     |     |     |     |
| ---------- | -------------- | ---- | --- | --- | --- | --- | --- |
FS 2: I hvilken grad støtter en cloud-migrering Europris’ IT- og forretningsstrategi?
Strategianalysen viser at en migrering i stor grad vil forsterke og støtte Europris’ forretnings-
strategi. Dagens on-premise-løsningen har sikret bedriften solide posisjon i det norske lavprismarkedet
idag, men med ambisjoner om grensekryssende ekspansjon og konsolidering tilbyr cloud det som kreves,
forutsatt at bedriften er forberedt på et organisatorisk skifte parallelt med det tekniske. Analysen
kun har vurdert forretningsstrategien på et dokumentert grunnlag, da det ikke er funnet en formell
IT-strategi hos Europris. Dette begrenser besvarelsen, men svekker ikke den samlede vurderingen.
FS 3: Hvilke kostnadsfaktorer påvirkes ved en migrering fra on-premise til Cloud?
En migrering endrer kostnadsfaktorene i svært ulik grad: Forhåndsinvesteringer elimineres, drift avlastes
og skalerbarhet forbedres betydelig, mens lisenser og implementering endres moderat, og øvrige faktorer
påvirkes i liten grad. Overordnet vil en migrering leierskap,
|     |     |     | endre kostnadsbildet |     | fra eierskap | til |     |
| --- | --- | --- | -------------------- | --- | ------------ | --- | --- |
og kan medføre en betydelig kostnad ved ombygging av eksisterende integrasjoner. For en stor aktør
som Europris avhenger den langsiktige gevinsten en streng kostnadskontroll og et bevisst forhold til
skjulte kostnader, slik at de løpende kostnadene ikke overstiger on-premise.
129

Problemstilling
Vil det være hensiktsmessig for Europris å migrere Infor M3 fra On-premise til Cloud?
Nårdetreforskningsspørsmåleneveiesmothverandre,fremstårenmigreringtilcloudsomhensiktsmessig
for Europris. Samtlige tre benchmarker peker i samme retning. Teknisk gir cloud en tydelig fordel
(97 mot 125), drevet av høyere driftskontinuitet og bedre beskyttelse mot lokale forstyrrelser, men
migrasjonskompleksiteten og Vendor lock-in forblir reelle trusler. Strategisk veier cloud tyngst (69 mot
96), forankret i ambisjonene om grensekryssende konsolidering og skalerbar vekst. Kostnadsmessig gir
cloud det største utslaget (71 mot 131), men de løpende kostnadene forblir beheftet med usikkerhet for
en stor aktør.
Samtidig må det understrekes at beslutningsgrunnlaget er en High Level Assessment, et strategisk
utgangspunkt, ikke en ferdig prosjektplan. Oppgaven har lagt det analytiske fundamentet. Den konkrete
verdien for Europris realiseres først når funnene bearbeides videre med interne data i et dedikert
forprosjekt.
130

Ordliste
De syv migrasjonsstrategiene (Rehost, Replatform, Repurchase, Refactor, Retire, Retain, Relocate)
7R
brukt for å vurdere migrasjonsalternativer i cloud-prosjekter.. 15, 60, 102, 105, 107
Enprosjektstyringsprosessellerfilosofisomvektleggertilpasningsevne,fleksibilitetogkontinuerlig
Agile
| leveranse | av kundeverdi.. |     | 65  |     |     |     |
| --------- | --------------- | --- | --- | --- | --- | --- |
Begrepet innen forretningsanalyse som representerer nåværende tilstand for en prosess, system
AS IS
| eller en organisasjon.. |     |     | 36, 58, | 59, 62 |     |     |
| ----------------------- | --- | --- | ------- | ------ | --- | --- |
AWS Amazon Web Services, leverandør for cloud-tjenester. 86, 103, 105
best practice (Best practice) Mønsterpraksis, metoder eller teknikker som regnet som overlegne til
andre alternativer fordi de resulterer i bedre eller mer effektive resultater . 40, 108, 111, 114
BestillingsWeb Et sentralt bestillingssystem i en virksomhet, ofte brukt for å håndtere ordreprosesser
| internt eller | eksternt.. |     | 13, 76, | 79, 102, | 103, 124, | 125 |
| ------------- | ---------- | --- | ------- | -------- | --------- | --- |
En migrasjons- eller implementeringsstrategi der man bytter ut hele det gamle
big bang-strategi
systemet med et nytt system i én enkelt overgang, fremfor å rulle det ut gradvis.. 28
Break-even Et økonomisk konsept som beskriver dekningspunktet der totale inntekter er nøyaktig
lik totale kostnader, slik at virksomheten verken går med overskudd eller underskudd (David &
David, 2017, s. 195). Konseptet brukes for å beregne hvor mange enheter av et produkt eller en
tjeneste som må selges for å dekke alle faste og variable kostnader.. 124
Analyseverktøy for forretningsmodeller som gir en visuell oversikt over
| Business Model | Canvas |     |     |     |     |     |
| -------------- | ------ | --- | --- | --- | --- | --- |
samhandlinger mellom de ni ulike seksjonene i en forretning. 15, 35, 61
CAPEX (Capital Expenditure). Kapitalutgifter.. 21, 22, 37, 38, 71, 73, 78, 83, 89, 116, 125
ci/cd Continuous Integration og Continuous Deployment (eller Delivery). Praksiser for kontinuerlig og
automatisert oppdatering, testing og utrulling av programvare som muliggjør raskere innovasjon
| og færre | manuelle | oppgaver.. |     | 24, 73, | 78, 103, | 106 |
| -------- | -------- | ---------- | --- | ------- | -------- | --- |
clean-core En strategi for å holde ERP-systemets kjerne fri for tilpasninger ved å bruke standard-
funksjonalitet og eksterne utvidelser (extensions).. 76, 79, 82–84, 102, 104, 105, 125
cloud (Cloud-tjenester) IT-tjenester, slik som lagring, datakraft, databaser og programvare, levert
over internett fra eksterne datasentre.. 2, 5, 11, 13–16, 18, 20–27, 31–33, 37, 45, 53, 57–59, 62, 63,
| 71–79, 82–84, | 86, | 92, | 94–100, | 102–116, | 119–125, | 129, 130, 132 |
| ------------- | --- | --- | ------- | -------- | -------- | ------------- |
Cloud ERP Cloudbasert forretningssystem, der bedriftens systemer og data lagret hos en tredjeparts-
leverandør over internett. Her overføres ansvaret for vedlikehold, sikkerhet og IT-ressurser til
| leverandøren | (Bradford, |     | 2015, | s. 34). | . 20 |     |
| ------------ | ---------- | --- | ----- | ------- | ---- | --- |
cloud-native Applikasjoner eller systemer designet spesifikt for å kjøre i cloud-infrastruktur, og som
| utnytter | cloud-egenskaper |     | fullt | ut. 31 |     |     |
| -------- | ---------------- | --- | ----- | ------ | --- | --- |
131

COGS (Cost Of Goods Sold). Varekostnad, solgte varers kost eller vareinnsats. De direkte kostnadene
forbundet med produksjon eller innkjøp av varene et selskap selger i en gitt periode.. 89
Competitive convergence Fenomenet der bedrifter i samme bransje blir stadig mer uatskillelige
som følge av at alle adopterer de samme beste praksiser og bedrer operasjonell effektivitet på
samme måter(Porter, 2018). 34
Compliance Organisasjoners evne til å følge og overholde lover, regler, standarder, retningslinjer og
etiske normer.. 32, 62, 70–72, 75, 97, 119
container Kjørbare enheter av programvare som pakker applikasjonskoden sammen med dets bi-
blioteker og avhengigheter, som muliggjør kjøring av koden i enhver datamiljø (IBM, 2025a).
31
data sovereignty Datasuverenitet; prinsippet om at data er underlagt lovene og rettsmyndigheten i
landet der de er samlet inn eller lagret. Dette er spesielt kritisk ved bruk av globale cloud-tjenester
der data kan lagres på tvers av landegrenser (Erl & Barcelo, 2023, seksjon 14.8).. 75
Databricks EnCloud-basertdataplattformspesialisertpåbehandlingoganalyseavstoredatamengder
gjennom en kombinasjon av Data Lake og Data Warehouse.. 13, 76, 79, 103, 105, 108–110, 114
disaster recovery En strategi og et sett med mekanismer for å sikre forretningskontinuitet ved
uforutsette hendelser og katastrofer. Dette gjøres primært ved å replikere data og applikasjoner
til alternative lokasjoner. Mens tradisjonell on-premise drift krever kostbare og ofte manuelle
gjenopprettingsrutiner, tilbyr cloud-leverandører automatiserte løsninger (DRaaS) som raskt
gjenoppretter driften for å minimere nedetid og datatap (Gupta & Rahi, 2023, s. 36–37, 346).. 22,
103
e-CRM (ElectronicCustomerRelationshipManagement)erencloud-basertvidereføringavtradisjonell
CRM. 86, 87, 92, 111
EBIT (Earnings Before Interest and Taxes) er et nøkkeltall for driftsresultat, som viser en virksomhets
lønnsomhet før rentekostnader og skatt trekkes fra.. 92, 113
End-of-life End-of-life (EOL). Tidspunktet hvor en leverandør slutter å vedlikeholde, oppdatere eller
tilby kundestøtte for et spesifikt produkt eller en versjon.. 13, 24, 76, 77, 82, 106, 124
ERP Enterprise Resource Planning. 13, 20, 26–28, 32, 38, 46, 59, 60, 63, 74, 80, 83, 84, 92, 100, 102,
103, 105, 109, 110, 114, 125, 128, 133
evergreen En programvaremodell der systemet oppdateres kontinuerlig med små, hyppige endringer
fra leverandøren, i motsetning til tradisjonelle "Big Bang"-oppgraderinger (Bradford, 2015, s.
118). Dette sikrer at virksomheten alltid opererer på den nyeste versjonen av programvaren uten
behov for omfattende migrasjonsprosjekter (Katuri, 2025, s. 165).. 23, 76, 103, 106
Exit-strategi Enplansombeskriverhvordanenorganisasjonskalavslutteetkontraktsforholdogflytte
data eller tjenester bort fra en cloud-leverandør uten tap av data eller funksjonalitet (Alhosban
mfl., 2024, s. 12).. 103
Fit Sammenheng mellom aktiviteter som forsterker hverandre(Porter, 2018). 35
132

I ERP-sammenheng ofte kalt en Fit/Gap-analyse. Dette er en metode som brukes for å
GAP-analyse
sammenligne en virksomhets forretningskrav med funksjonaliteten som tilbys av et ERP-system.
«Fits» representerer områder der systemet dekker bedriftens behov, mens «gaps» er mangler eller
avvik mellom ERP-systemet og selskapets krav. Slike funksjonalitetsgap må typisk tettes gjennom
tilpasninger (customizations) av systemet, endring av egne prosesser, eller ved å implementere
|     | tilleggsløsninger |     | (Bradford, |     | 2015, | kapittel | 5).. 62 |     |
| --- | ----------------- | --- | ---------- | --- | ----- | -------- | ------- | --- |
GDPR EUs personvernforordning (General Data Protection Regulation) (European Union, 2016).. 26
De største globale leverandørene av cloud-tjenester og IT-infrastruktur, i hovedsak AWS,
hyperscalers
|     | Microsoft | Azure | og  | Google | Cloud | Platform.. | 25, | 104 |
| --- | --------- | ----- | --- | ------ | ----- | ---------- | --- | --- |
IaaS Infrastructure as a Service. Cloud-infrastruktur levert som en tjeneste, hvor leverandøren drifter
|     | fysiske | servere | og virksomheten |     | drifter |     | alt virtuelt.. | 23–25 |
| --- | ------- | ------- | --------------- | --- | ------- | --- | -------------- | ----- |
Infor Amerikansk programvareleverandør som utvikler ERP-systemet Infor M3 og den cloud-baserte
plattformen CloudSuite.. 13, 14, 56, 76, 83, 86, 103, 105, 109, 130, 133
ERP-systemet som tilbys av Infor, og som kan installeres både lokalt (on-
| Infor | M3 versjon |     | 13.4 |     |     |     |     |     |
| ----- | ---------- | --- | ---- | --- | --- | --- | --- | --- |
premise) og i Cloud-miljøer (Infor, 2026a).. 16, 60, 82, 102, 103, 105, 124
infrastructural embeddedness Begrepet beskriver hvordan IT-infrastruktur blir en integrert og
uatskillelig del av virksomhetens organisasjon og prosesser over tid, noe som gjør endring og
|     | migrasjon | krevende |     | (Hustad | & Solli-Sæther, |     | 2020).. | 27, 28, 80 |
| --- | --------- | -------- | --- | ------- | --------------- | --- | ------- | ---------- |
ion Intelligent Open Network. Infor sin moderne, cloud-baserte integrasjonsplattform som erstatter
|     | MEC.. | 77, 79, | 82–84, | 102, | 105 |     |     |     |
| --- | ----- | ------- | ------ | ---- | --- | --- | --- | --- |
IT Informasjonsteknologi. 1, 11, 13, 14, 21, 22, 24, 71, 86, 99, 106, 109, 124, 125
IT-governance Lederskap, organisatoriske strukturer og prosesser som sikrer at en organisasjons
|        | teknologi | understøtter    |     | og  | videreutvikler |         | dens strategier | og mål.. 26 |
| ------ | --------- | --------------- | --- | --- | -------------- | ------- | --------------- | ----------- |
| Kanban | Visuell   | arbeidsmetodikk |     |     | for            | å styre | arbeidsflyt..   | 66          |
KPI Key Performance Indicator. Kvantitative og målbare nøkkeltall som brukes til å evaluere en
|     | organisasjons |     | prestasjon | innen | ulike | områder.. | 93  |     |
| --- | ------------- | --- | ---------- | ----- | ----- | --------- | --- | --- |
Lift-and-shift "Lift and shift", også kjent som "rehosting", er prosessen med å migrere en eksakt kopi
av et program sammen med datalageret og operativsystemet (OS), fra ett IT-miljø til et annet -
vanligvis fra en lokal til en offentlig ller privat cloud. (IBM, 2025b). 31, 105
M3 Enterprise Collaborator (Infors integrasjonsplattform). 13, 60, 76, 77, 79, 82, 83, 102, 103,
MEC
|     | 105, 124, | 125 |     |     |     |     |     |     |
| --- | --------- | --- | --- | --- | --- | --- | --- | --- |
mikrotjenester Arkitekturstil der en applikasjon bygges som en samling små, uavhengige tjenester
|     | som kommuniserer |     |     | via API-er. | 31  |     |     |     |
| --- | ---------------- | --- | --- | ----------- | --- | --- | --- | --- |
Movex Et eldre ERP-system utviklet av Intentia, som senere ble kjøpt opp av Infor og videreutviklet
|     | til det | som i | dag er | Infor | M3.. 102 |     |     |     |
| --- | ------- | ----- | ------ | ----- | -------- | --- | --- | --- |
133

| Material | Requirements |     |     | Planning, | en forløper |     | av ERP. | 20  |     |
| -------- | ------------ | --- | --- | --------- | ----------- | --- | ------- | --- | --- |
MRP
on-premise Lokal installasjon av maskin- og programvare på virksomhetens egne servere og i eget
datasenter, i motsetning til Cloud-baserte løsninger.. 5, 13, 14, 16, 18, 20–24, 26, 27, 37, 58, 59,
62, 63, 70–72, 78, 79, 82, 94–96, 99, 102–106, 109–116, 119–123, 125, 128–130, 132
OPEX (Operating Expenditure). De løpende driftskostnader.. 22, 38, 73, 78, 89, 125
Oracle En multinasjonal teknologibedrift som utvikler programvare og maskinvare, herunder relasjons-
| databasesystemet |     | Oracle |     | Database.. | 102 |     |     |     |     |
| ---------------- | --- | ------ | --- | ---------- | --- | --- | --- | --- | --- |
PaaS Platform as a Service. Cloud-plattform levert som en tjeneste, hvor virksomheten kan rulle ut
| egne applikasjoner |     | i   | et ferdig | oppsatt | miljø.. |     | 23–25 |     |     |
| ------------------ | --- | --- | --------- | ------- | ------- | --- | ----- | --- | --- |
En samling av delte dataressurser, som serverkraft, lagring og nettverkskapasitet, som dynamisk
pool
kan tildeles og omfordeles mellom flere brukere eller applikasjoner etter behov.. 23
strukturert litteratursøknadsmetodikk hvor en systematisk vurderer fagfel-
| prisma scoping | review |     |     |     |     |     |     |     |     |
| -------------- | ------ | --- | --- | --- | --- | --- | --- | --- | --- |
levurdert litteratur og grå litteratur for å kartlegge omfanget, typene og kunnskapshull i et
| forskningsfelt; |     | følger | prisma-scr-retningslinjene |     |     |     | vedlagt. | 48  |     |
| --------------- | --- | ------ | -------------------------- | --- | --- | --- | -------- | --- | --- |
Pure play: selskap som utelukkende opererer i én kanal eller ett forretningsområde. Europris
Pure play
bruker begrepet om sine rene netthandelsselskaper (Lekekassen og Strikkemekka), i motsetning til
| kjedene | som opererer |     | fysiske | butikker.. |     | 89, 90 |     |     |     |
| ------- | ------------ | --- | ------- | ---------- | --- | ------ | --- | --- | --- |
En programvareløsning som tilbyr optimalisering av prognoser, kampanjer og andre forsynings-
Relex
| kjedeprosesser.. |     | 13, | 79, 86, | 102, | 124 |     |     |     |     |
| ---------------- | --- | --- | ------- | ---- | --- | --- | --- | --- | --- |
ROI Return on Investment. Økonomisk fagterminologi som måler hvor lønnsom en investering er.. 100
Software as a Service. En distribusjonsmodell der programvare gjøres tilgjengelig for brukere
SaaS
over internett, og hvor leverandøren har ansvar for drift og vedlikehold.. 23, 24, 26, 32, 39, 75, 79,
84, 105
| Systems, | Applications |     | &   | Products | (Tysk | ERP-leverandør). |     | 81, | 102 |
| -------- | ------------ | --- | --- | -------- | ----- | ---------------- | --- | --- | --- |
SAP
Schrems II en rettsak hvor det ble bestemt at europeisk data ikke lenger kunne bli overført til land
| uten tilstrekkelig |     | databeskyttelse, |     |     | inkludert | land | som USA. | 80  |     |
| ------------------ | --- | ---------------- | --- | --- | --------- | ---- | -------- | --- | --- |
Omfang; definerer rammene, målene og arbeidsoppgavene i et prosjekt, og angir hva som må
Scope
| gjøres for | å fullføre |     | det.. | 16, 126 |     |     |     |     |     |
| ---------- | ---------- | --- | ----- | ------- | --- | --- | --- | --- | --- |
scoping review Enmetodiskogsystematisktilnærmingtillitteratursøksomhartilhensiktåkartlegge
omfanget av og arten til den tilgjengelige forskningen på et bestemt emne, ofte brukt for å
| identifisere | kunnskapshull |     |     | før man | gjennomfører |     | dypere | analyser.. | 59  |
| ------------ | ------------- | --- | --- | ------- | ------------ | --- | ------ | ---------- | --- |
serverless Cloud-modell der leverandøren håndterer all infrastruktur, og utviklere kun skriver kode
| uten å administrere |     |     | servere.. | 31  |     |     |     |     |     |
| ------------------- | --- | --- | --------- | --- | --- | --- | --- | --- | --- |
Shared Responsibility Model En modell der sikkerhetsansvaret for cloudinfrastruktur deles mel-
lom cloud-leverandøren og kunden. Leverandøren er ansvarlig for infrastrukturens sikkerhet i
134

underliggende lag, mens kunden er ansvarlig for sine egne data, identiteter og tilgangskontroll
| (Nishimura, | 2022, | s. 88–89).. | 24, | 74, 104, | 106 |     |
| ----------- | ----- | ----------- | --- | -------- | --- | --- |
Shop-in-shop Konsept der butikk er inndelt i tydelige soner, hver sone fremstår som en "butikk i
butikken", hvor kunden navigerer og betjener seg selv gjennom en gjennomtenkt butikkstruktur..
86, 88
SLA Service Level Agreement. En kontrakt mellom en tjenesteleverandør og en kunde som definerer
nivåetpåtjenestensomforventes,inkludertparameteresomoppetid,responstidogsupportkvalitet..
16, 26
Sprint En tidsavgrenset arbeidsperiode i Scrum (typisk 1–4 uker) hvor teamet arbeider for å ferdigstille
| en spesifisert | leveranse.. |     | 126 |     |     |     |
| -------------- | ----------- | --- | --- | --- | --- | --- |
Strategy Pyramid Analyseverktøy for forretningsstrategi som presenterer strategi i et hierarkisk
| nivåbasert | system. | 15, 61 |     |     |     |     |
| ---------- | ------- | ------ | --- | --- | --- | --- |
Total Cost of Ownership. Anerkjent som bransjestandardmetoden for økonomisk analyse av IT-
TCO
og andre bedriftskostnader (Mieritz & Kirwin, 2005).. 37, 39, 62, 63, 71, 98, 124
Tech 1.0 Infors eldre generasjon av teknologiske arkitektur for lokal installasjon (on-premise) av
| ERP-systemer | som | Infor | M3.. | 13, 60, | 82  |     |
| ------------ | --- | ----- | ---- | ------- | --- | --- |
tech 2.0 Infors moderniserte on-premise teknologi-stack som fungerer som en bro mellom Tech 1.0 og
| en ren | cloud-basert | arkitektur |     | (CloudSuite).. | 14, 102, | 105 |
| ------ | ------------ | ---------- | --- | -------------- | -------- | --- |
En metafor for tekniske kompromisser som hoper seg opp over tid, gjerne i form av
teknisk gjeld
hardkodede koblinger, utdaterte integrasjoner eller mangelfull dokumentasjon. Jo mer gjeld som
samler seg, desto dyrere og mer krevende blir det å videreutvikle og modernisere systemet.. 24,
| 70, 72, | 102, 104, | 124, 125 |     |     |     |     |
| ------- | --------- | -------- | --- | --- | --- | --- |
TO BE Begrepet innen forretningsanalyse som representerer en ønsket fremtidlig tilstand for en
prosess, system eller en organisasjon etter forbedringer, oppgraderinger eller transformasjoner..
| 36, 58, | 59, 62 |     |     |     |     |     |
| ------- | ------ | --- | --- | --- | --- | --- |
TPU (TensorProcessingUnit).Enspesialisertprosessorbrikke(ASIC)utvikletavGoogle,skreddersydd
for å akselerere maskinlæring og kunstig intelligens. Representerer avansert maskinvare som
| primært | er tilgjengelig |     | via globale | cloud-leverandører.. |     | 104 |
| ------- | --------------- | --- | ----------- | -------------------- | --- | --- |
Trade-offs strategiske avveininger, bevisste valg om hva man ikke skal gjøre(Porter, 2018). 34
metodikk i PRISMA-scr rammeverket hvor en dobbeltsjekker data/utsagn fra grålitte-
triangulering
| ratur/med | fagfellesvurdert |     | data/utsagn. |     | 46–48 |     |
| --------- | ---------------- | --- | ------------ | --- | ----- | --- |
Value proposition Verdiløftet søker å løse kundeproblemer og tilfredsstille kundebehov med verdiløf-
ter.. 35
Vendor lock-in Situasjon der en virksomhet blir teknisk eller økonomisk avhengig av én leverandør,
slik at bytte av leverandør medfører betydelige kostnader eller operasjonell risiko.. 27, 76, 98, 105,
130
135

| (Virtual Machines), | virtuelle | maskiner.. | 31  |     |
| ------------------- | --------- | ---------- | --- | --- |
VM
VMware programvareselskapsomtilbyrvirtualiseringsløsningersommuliggjørkjøringavflerevirtuelle
maskiner (VMs) på samme fysiske server, hvor hver maskin kjører sitt eget operativsystem og
| fungerer som | en uavhengig | datamaskin | (IBM, 2025c). | 31  |
| ------------ | ------------ | ---------- | ------------- | --- |
Waterfall En prosjektstyringsprosess som følger en lineær og sekvensiell faseinndeling, hvor hver fase
| må ferdigstilles | før neste | påbegynnes.. | 65, 126 |     |
| ---------------- | --------- | ------------ | ------- | --- |
En sjekkliste med viktige utvelgelseskriterier kombinert med et poengsystem.
| weighted score | sheet |     |     |     |
| -------------- | ----- | --- | --- | --- |
Hvert kriterium tildeles en vekt basert på hvor kritisk utvelgelsesteamet vurderer at funksjonen er
for virksomheten. Verktøyet brukes for å sikre en objektiv evaluering og sammenligning av ulike
ERP-leverandører eller driftsmodeller (Bradford, 2015, s. 93–94). 40, 63, 122
136

137

A Vedlegg
20. mai 2026
Created with Planyway.com
| Figur A.1: | Prosje1k3t8ets | fremdriftsplan |
| ---------- | -------------- | -------------- |

A.1 Intern risikovurdering
| Figur A.2: | Prosjektets | risikovurdering: | Matrise |
| ---------- | ----------- | ---------------- | ------- |
139

A.2 Forretningsmodellanalyse
rednuk eksnevs go eksroN
TNEMGESEDNUK remmeldembbulk elajoL
)B2B( rednukstfirdeB
rednuk etssivebsirP
|     | eksisyf go elatigid i nojsakinummokednuK | egirevS i 29 & egroN i 192 :rekkitub eksisyF |     |     |
| --- | ---------------------------------------- | -------------------------------------------- | --- | --- |
elaisos go relanaksgnirøfsdekram latigiD
RENOJSALEREDNUK
nebbulk-reM :margorpstetilajoL
 eslevelppolednah tnejtebvleS
|     |     | RELANAK | rednuktfirdeb rof lanak-B2B |     |
| --- | --- | ------- | --------------------------- | --- |
on.sirporuE & lednah-E
|                | retnesecivresednuK |     |  ppaednuK sirporuE |                                 |
| -------------- | ------------------ | --- | ------------------ | ------------------------------- |
| )pohs-ni-pohS( |                    |     |                    | )yalP eruP( retketnnilednahtteN |
reidem
|     | retalf |     |     | )elaselohw( glassorgnE |
| --- | ------ | --- | --- | ---------------------- |
MØRTSSTKETNNI )liater( glaskkituB retfigvaesihcnarF
rutkurtsnigraM
retpesnoktkudorp go-irogetaK ”og ot snosaeR“ ednuk ig å rof
|     |                                                   | vitkeffe go trams ,leknE tpesnok pohs-ni-pohS i    |                    |     |
| --- | ------------------------------------------------- | -------------------------------------------------- | ------------------ | --- |
|     | krets ,resirp evaL go gnirøfsdekram rotomejnapmak |  go lebal etavirP reravekrem enge eslevelppolednah | vitaitinitfarkeræB |     |
TETFØLIDREV srevo lit reM
7202-6202 gniggybmokkituB
| nojsargetni-RPE :dnuoranrut-boÖ | go regnirøjkmaS gniggybmokkitub |     | bbulkednuk go rekcart dnarb  arf atadstkisnnI |     |
| ------------------------------- | ------------------------------- | --- | --------------------------------------------- | --- |
:savnaC ledoM ssenisuB :XEPAC
|                         |     |     | metsysesongorp go rutkurtsarfni-TI :gilyN |     |
| ----------------------- | --- | --- | ----------------------------------------- | --- |
| RETETVITKALEKKØN :gilyN |     |     | sellef go regallartnes tresitamotuA       |     |
sirporuE va esylanalledomsgninterroF
RESRUSSER
nojsubirtsid go -kkitsigoL
 krevttenkkitub ksisyF
| pøjknni tresabmuloV |     | sirporuE :neravekreM |     | TI go gnilkivtuirogetak ,gniresgniredomkkitub :XEPAC |
| ------------------- | --- | -------------------- | --- | ---------------------------------------------------- |
go gnirytsirogetaK
go gnirøfdekraM
|     | gnimroftukkitub |     | rotnokspøjknni                              |                                             |
| --- | --------------- | --- | ------------------------------------------- | ------------------------------------------- |
|     |                 |     | ettasna 3445                                |  llim 9978 KON SGOC     llim 007 3 KON XEPO |
|     | rejnapmak       |     |  lledomsirpval )nevird-tsoc( nevirdsdantsoK |                                             |
diebramasspøjknni go pøjknnimulov
SWA & rofnI :rerødnarevel-TI
|  innamkoT rentrapspøjknnI | & droNtsoP :esnareveltsoP |                            |     |     |
| ------------------------- | ------------------------- | -------------------------- | --- | --- |
|                           | rentrapesongorp go ataD   | ,SPPIV :regninsølsgnilateB |     |     |
ERENTRAPLEKKØN RUTKURTSSDANTSOK
|     |     |  :erentrapstfarkeræB | sreliateR naigewroN |     |
| --- | --- | -------------------- | ------------------- | --- |
dnuF tnemnorivnE
erekat-esihcnarF
anralK & asiV
 ,toD neerG
mejhtleH
|     |     |  ,irofmA  & ekriV |     |     |
| --- | --- | ----------------- | --- | --- |
xeleR
| Figur | A.3: Forretningsmodellanalyse: |     | Europris |     |
| ----- | ------------------------------ | --- | -------- | --- |
140

A.3 Strategisk kartlegging
| Figur A.4: | Strategisk | kartlegging: | Europris |
| ---------- | ---------- | ------------ | -------- |
141

| Resultat: | Migrasjonsrisikoanalyse |            | 7Rs           |                 |
| --------- | ----------------------- | ---------- | ------------- | --------------- |
|           |                         | Figur A.5: | Resultat 7Rs, | migrasjonsveier |
142

Preferred Reporting Items for Systematic reviews and Meta-Analyses extension for
Scoping Reviews (PRISMA-ScR) Checklist
REPORTED
SECTION ITEM PRISMA-ScR CHECKLIST ITEM
ON PAGE #
TITLE
Title 1 Identify the report as a scoping review.
ABSTRACT
Provide a structured summary that includes (as
applicable): background, objectives, eligibility criteria,
Structured
2 sources of evidence, charting methods, results, and
summary
conclusions that relate to the review questions and
objectives.
INTRODUCTION
Describe the rationale for the review in the context of
what is already known. Explain why the review
Rationale 3
questions/objectives lend themselves to a scoping
review approach.
Provide an explicit statement of the questions and
objectives being addressed with reference to their key
Objectives 4 elements (e.g., population or participants, concepts, and
context) or other relevant key elements used to
conceptualize the review questions and/or objectives.
METHODS
Indicate whether a review protocol exists; state if and
Protocol and where it can be accessed (e.g., a Web address); and if
5
registration available, provide registration information, including the
registration number.
Specify characteristics of the sources of evidence used
Eligibility criteria 6 as eligibility criteria (e.g., years considered, language,
and publication status), and provide a rationale.
Describe all information sources in the search (e.g.,
Information databases with dates of coverage and contact with
7
sources* authors to identify additional sources), as well as the
date the most recent search was executed.
Present the full electronic search strategy for at least 1
Search 8 database, including any limits used, such that it could be
repeated.
Selection of
State the process for selecting sources of evidence (i.e.,
sources of 9
screening and eligibility) included in the scoping review.
evidence†
Describe the methods of charting data from the included
sources of evidence (e.g., calibrated forms or forms that
Data charting have been tested by the team before their use, and
10
process‡ whether data charting was done independently or in
duplicate) and any processes for obtaining and
confirming data from investigators.
List and define all variables for which data were sought
Data items 11
and any assumptions and simplifications made.
If done, provide a rationale for conducting a critical
Critical appraisal of
appraisal of included sources of evidence; describe the
individual sources 12
methods used and how this information was used in any
of evidence§
data synthesis (if appropriate).
Describe the methods of handling and summarizing the
Synthesis of results 13
data that were charted.
1
Figur A.6: Prisma-Scr checklist
143

144

| A.4 Resultat |     | av CRAAP-evaluering |     |     |     |     |     |
| ------------ | --- | ------------------- | --- | --- | --- | --- | --- |
Tabell A.1: Resultat av CRAAP-evaluering: for strategianalyse og kostnadsfaktoranalyse
| Kilde (År) | CRAAP-vurdering |     | (Oppsummering) |     |     |     | Status |
| ---------- | --------------- | --- | -------------- | --- | --- | --- | ------ |
Jaiswal C: 2025. R: Relevant for TCO. A: Akademisk forskningsmiljø. A: Godkjent
(2025) Kvantitativ og forankret. P: Objektiv analyse uten kommersiell bias.
Bonthu 2025. ERP-integrasjoner og budsjettoverskridelser. Akade- Godkjent
|     | C:  | R:  |     |     |     | A:  |     |
| --- | --- | --- | --- | --- | --- | --- | --- |
(2025) misk kilde. A: Støttes av industri-statistikk (70 % overskridelse). P:
Utforskende.
Katuri 2025. Driftsmodeller og CapEx/OpEx. Akademisk publise- Godkjent
|     | C:  | R:  |     |     | A:  |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- |
(2025) ring. A: Høy; empiriske gjennomsnittstall. P: Objektiv ROI-måling.
Hohpe C: 2020. R: Skjulte kostnader og "Velocity". A: Anerkjent bransje- Godkjent
(2020) ekspert/tredjepart.A:Kvalitativdybdebasertpåempiriskestorskala-
|     | caser. P: | Strategisk | (bransjebias | nøytralisert). |     |     |     |
| --- | --------- | ---------- | ------------ | -------------- | --- | --- | --- |
Kinnunen C: 2025. R: Lisensmodeller. A: Akademisk kilde. A: Basert på Godkjent
og Kinn- anerkjent økonomisk modellering. Nøytral sammenligning.
P:
unen (2025)
Hustad mfl. C: 2020. R: Teknisk gjeld og migrering. A: Fagfellevurdert viten- Godkjent
(2020) skapelig artikkel. Tydelig empirisk datainnsamlingsmetodikk.
|     |           | A:           |     |     |     | P:  |     |
| --- | --------- | ------------ | --- | --- | --- | --- | --- |
|     | Akademisk | kartlegging. |     |     |     |     |     |
Mhaskey C: 2025. R: Migrasjonsstrategier og transformasjonsgap. A: Aka- Godkjent
(2025) demisk kilde. A: Underbygget av endringsledelses-rammeverk. P:
|     | Objektiv | teknologiovergang. |     |     |     |     |     |
| --- | -------- | ------------------ | --- | --- | --- | --- | --- |
Haque og C: 2025. R: TCO-avvik, styringsmodenhet og skjulte utgifter. A: Godkjent
Rahman Fagfellevurdert metaanalyse. A: Svært høy; kvantitative regresjons-
| (2021) | modeller. | Vitenskapelig. |     |     |     |     |     |
| ------ | --------- | -------------- | --- | --- | --- | --- | --- |
P:
Rosati og C: 2020. R: Pay-as-you-go og eliminering av overdimensjonering. Godkjent
Lynn (2020) A: Akademisk forskning. A: Etablert rammeverk forretningsverdi-
|     | måling. | Nøytral. |     |     |     |     |     |
| --- | ------- | -------- | --- | --- | --- | --- | --- |
P:
Singh C: 2025. R: Skjulte kostnader og friksjon (CMFI/HCR). A: Akade- Godkjent
(2025) misk kilde. A: Høy statistisk nøyaktighet og konkrete måleverktøy.
|     | Belyser | balansert | ulemper/fordeler. |     |     |     |     |
| --- | ------- | --------- | ----------------- | --- | --- | --- | --- |
P:
Europris 2024, 2025. Relevant case-kontekst (AS-IS finanser og IT). Godkjent
|     | C:  | R:  |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- |
(2024a, A: Offisiell bedriftdokumentasjon (børsnotert). A: Høy; lovpålagt
2025a) finansiell rapportering. P: Informere markedet; iboende strategisk
|     | optimisme | håndteres | via triangulering. |     |     |     |     |
| --- | --------- | --------- | ------------------ | --- | --- | --- | --- |
Europris C:2025.R:Ferske,tidsrelevanteoperativeogfinansiellenøkkeltall.A: Godkjent
(2025c) Offisiell dokumentasjon fra Europris ASA. A: Høy på finansielle data,
|     | følger standarder |     | for delårsrapportering. |     | Informere | investorer: |     |
| --- | ----------------- | --- | ----------------------- | --- | --------- | ----------- | --- |
P:
145
|     | markedsorientert | bias | krever | metodisk aktsomhet. |     |     |     |
| --- | ---------------- | ---- | ------ | ------------------- | --- | --- | --- |

| A.5 PRISMA | Datakartlegging |     |     |     |     |
| ---------- | --------------- | --- | --- | --- | --- |
TabellA.2:Dataitemsextractedfromincludedsources
| Source | Year Category | Migration | Metric | Data Point | Dimension |
| ------ | ------------- | --------- | ------ | ---------- | --------- |
Type / Con-
text
| Bonthu | 2025 Latency | Cloud-native | Improvement | 33% | technical |
| ------ | ------------ | ------------ | ----------- | --- | --------- |
vs.On-premise
Bonthu 2025 ErrorRate Cloud-native Reduction vs. 0.39% technical
On-premise
| Bonthu | 2025 Uptime | Cloud-native | Improvement | 0.06% | technical |
| ------ | ----------- | ------------ | ----------- | ----- | --------- |
vs.On-premise
Nishimura,H. 2022 On-Premise Risk of Com- Reduced(ZeroPublicIn- Strategy/
|     |     | Control | promise | ternetexposure) | governance |
| --- | --- | ------- | ------- | --------------- | ---------- |
Nishimura,H. 2022 On-Premise DataSovereign- Total (On-site physical security
|     |     | Control | ty  | datacenters) |     |
| --- | --- | ------- | --- | ------------ | --- |
Nishimura,H. 2022 On-Premise Resource Increased(viaVirtualiza- Strategy/
|     |     | Control | Utilization | tion) | Operational |
| --- | --- | ------- | ----------- | ----- | ----------- |
Nishimura,H. 2022 opex/capex operationalmo- capitalavailabi- increasedinopex Strategy/
|     |     | del | lity |     | Operational |
| --- | --- | --- | ---- | --- | ----------- |
Nishimura,H. 2022 On-Premise DataSovereign- shared (between tenant security
|     |     | Control | ty  | andprovider) |     |
| --- | --- | ------- | --- | ------------ | --- |
Erl&barcelo 2023 Datacontrol DataSovereign- lessenedbydatareplica- security
|     |     |     | ty  | tionoverborders |     |
| --- | --- | --- | --- | --------------- | --- |
Europris2025a 2025 clientgoals clientgoals statedsharehol- low prices, strong cam- clientstrategy
|     |     |     | dergoal | paigns |     |
| --- | --- | --- | ------- | ------ | --- |
Europris2025a 2025 clientgoals clientgoals statedsharehol- offerqualityprivatemer- clientstrategy
|     |     |     | dergoal | chandize and | selected |
| --- | --- | --- | ------- | ------------ | -------- |
brandedmerchandize
Europris2025a 2025 clientgoals clientgoals statedsharehol- convenientandfastshop- clientstrategy
|     |     |     | dergoal | ping with | shop-in shop |
| --- | --- | --- | ------- | --------- | ------------ |
experience
Europris2025a 2025 clientgoals clientgoals statedsharehol- net zero emissions by clientstrategy
|     |     |     | dergoal | 2050 |     |
| --- | --- | --- | ------- | ---- | --- |
Europris2025a 2025 clientresources clientresources available mossautomationcentre client
|     |     |     | resources |     | resources |
| --- | --- | --- | --------- | --- | --------- |
Europris2025a 2025 clientresources clientresources available chinesesourcingcentre client
|     |     |     | resources |     | resources |
| --- | --- | --- | --------- | --- | --------- |
Europris2025a 2025 clientresources clientresources available nationwide store cover- client
|     |     |     | resources | age | resources |
| --- | --- | --- | --------- | --- | --------- |
Fortsetter på neste side
146

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
Type / Con-
text
Europris 2026, 2026 clientresources clientresources available IT-systemersliksomIn- client
| anonymous |     |     | resources | for M3, BestillingsWeb, | resources |
| --------- | --- | --- | --------- | ----------------------- | --------- |
AWS
Europris 2026, 2026 clientresources clientresources available solution and planning client
| anonymous |     |     | resources | datafromrelexsolutions | resources |
| --------- | --- | --- | --------- | ---------------------- | --------- |
Europris2024a 2024 clientresources clientresources available e-CRM for marketing client
|     |     |     | resources | andcommunication | resources |
| --- | --- | --- | --------- | ---------------- | --------- |
Europris2025a 2025 clientresources clientresources available 5443employees client
|     |     |     | resources |     | resources |
| --- | --- | --- | --------- | --- | --------- |
Europris 2025 clientresources clientresources available 92 ÖoB stores, logisitic client
| 2025a/2025c |     |     | resources | centreinsweden | resources |
| ----------- | --- | --- | --------- | -------------- | --------- |
Europris2025a 2025 clientresources clientresources available nationwide store cover- client
|     |     |     | resources | age | resources |
| --- | --- | --- | --------- | --- | --------- |
Europris2020 2020 clientresources clientresources implemented garbage disposal, trans- client
|     |     |     | measures | porteffectiveness,electric | resources |
| --- | --- | --- | -------- | -------------------------- | --------- |
savings
Europris2024a 2024 clientresources clientresources keyactivities harmonizationofproduct client
|     |     |     |     | sortiment | resources |
| --- | --- | --- | --- | --------- | --------- |
Europris2024a 2024 clientresources clientresources keyactivities synergising ÖoB and client
|     |     |     |     | europrisbuyingchannels | resources |
| --- | --- | --- | --- | ---------------------- | --------- |
Europris2024a 2024 clientresources clientresources keyactivities enhancing customer client
|     |     |     |     | experience | resources |
| --- | --- | --- | --- | ---------- | --------- |
Europris2025a 2025 clientresources clientresources keyactivities remodelingÖoBstores client
resources
Europris2025a 2025 clientresources shared chinese keypartners Tokmanni client
|     |     | buyingchannel |     |     | resources |
| --- | --- | ------------- | --- | --- | --------- |
Europris2025a 2025 clientresources keypartners 21independentnorwegi- client
|     |     |     |     | anfranchisees | resources |
| --- | --- | --- | --- | ------------- | --------- |
Europris 2026, 2026 clientresources keypartners IT partners: AWS, M3, client
| anon |     |     |     | microsoft365 | resources |
| ---- | --- | --- | --- | ------------ | --------- |
Europris 2026, 2026 clientresources data-Analysis keypartners Relexsolutions client
| anon |     | andprognosis |     |     | resources |
| ---- | --- | ------------ | --- | --- | --------- |
Europris2025b 2025 clientresources Postdelivery keypartners Postnord,Helthjem client
resources
Europris2025a 2025 clientresources sustainability keypartners GreenDot,Amfori,Vir- client
|     |     |     |     | ke og Norwegian Retai- | resources |
| --- | --- | --- | --- | ---------------------- | --------- |
lersEnvironmentFund
Europris2025b 2025 clientresources Payment Solu- keypartners VIPPS,klarnaandVISA client
|     |     | tions |     |     | resources |
| --- | --- | ----- | --- | --- | --------- |
Fortsetter på neste side
147

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
Type / Con-
text
Europris2025a 2025 clientresources key consumer 4,6Mclubmemberships client
markets resources
Europris2025a 2025 clientresources key consumer existing swedish ÖoB client
|     |     |     | markets | customerbase | resources |
| --- | --- | --- | ------- | ------------ | --------- |
Europris2025a 2025 clientresources key consumer B2Bcustomers client
markets resources
Europris2025a 2025 clientresources volume and customer rela- 60 million customer client
|     |     | reach | tions | transactionsyearly | resources |
| --- | --- | ----- | ----- | ------------------ | --------- |
Europris2025a 2025 clientresources loyaltyprogram customer rela- client
tions resources
Europris2025a 2025 clientresources customer customer rela- returnsandandcompla- client
|     |     | service | tions | intsarehandledthrough | resources |
| --- | --- | ------- | ----- | --------------------- | --------- |
customerservicecentre
Europris2025a 2025 clientresources customer customer rela- returnsandandcompla- client
|     |     | service | tions | intsarehandledthrough | resources |
| --- | --- | ------- | ----- | --------------------- | --------- |
customerservicecentre
Europris2025a 2025 clientresources online commu- customer rela- communication through client
|     |     | nity | tions | socialmedia,flyers,new- | resources |
| --- | --- | ---- | ----- | ----------------------- | --------- |
sletters
Europris2025a 2025 clientresources brandtracker customer rela- communication through client
|     |     |     | tions | socialmedia,flyers,new- | resources |
| --- | --- | --- | ----- | ----------------------- | --------- |
sletters
Europris2025a 2025 clientresources physicalstores customer 291norwegianstores,92 client
|     |     |     | channels | ÖoBstores | resources |
| --- | --- | --- | -------- | --------- | --------- |
Europris2025a 2025 clientresources E-commerce customer pure play portfolio; client
|     |     |     | channels | including | lekekassen resources |
| --- | --- | --- | -------- | --------- | -------------------- |
strikkemekka"and
webpage
Europris2025a 2025 clientresources webpage customer informatio and marke- client
|     |     |     | channels | tingchannel | resources |
| --- | --- | --- | -------- | ----------- | --------- |
Europris2024a 2024 clientresources E-CRM customer drivescustomersfromon- client
|     |     |     | channels | lietophysicalstores | resources |
| --- | --- | --- | -------- | ------------------- | --------- |
Europris2024b 2024 clientresources Europris custo- customer digital channel for client
|     |     | mer mobile | ap- channels | purchase,customerclub | resources |
| --- | --- | ---------- | ------------ | --------------------- | --------- |
|     |     | plication  |              | andservice            |           |
Europris2026 2026 clientresources europrisbedrift customer dedicatedb2bchannel client
channels resources
|     | coststructure |     | normalcosts | store rental, | salary,IT- client |
| --- | ------------- | --- | ----------- | ------------- | ----------------- |
infrastructure resources
Europris2025a 2025 coststructure variablecosts COGS 8799MNOK client
resources
Fortsetter på neste side
148

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
Type / Con-
text
| Europris2025a | 2025 coststructure |     | OPEX | 3700MNOK | client |
| ------------- | ------------------ | --- | ---- | -------- | ------ |
resources
Europris2026 2026 coststructure large retail be- largevolumimporterdis- client
|     |     |     | nefits | count | resources |
| --- | --- | --- | ------ | ----- | --------- |
Europris 2025 coststructure projected sto- 2,5MSEKcapexpersto- client
| 2025c,2025a |     |     | re remodeling | re,lossofrevenueinclos- | resources      |
| ----------- | --- | --- | ------------- | ----------------------- | -------------- |
|             |     |     | costs         | ing period,             | expected to    |
|             |     |     |               | netralize               | expected gains |
intheswedishmarket
| Europris | 2025 revenuestream |     | retailsales | 14097MNOK | client |
| -------- | ------------------ | --- | ----------- | --------- | ------ |
2025c,2025a resources
| Europris2025a | 2025 revenuestream |     | wholesale | 643MNOK | client |
| ------------- | ------------------ | --- | --------- | ------- | ------ |
resources
| Europris2025a | 2025 revenuestream |     | pureplay | 828MNOK | client |
| ------------- | ------------------ | --- | -------- | ------- | ------ |
resources
| Europris2025a | 2025 revenuestream |     | franchisefees | 69MNOK | client |
| ------------- | ------------------ | --- | ------------- | ------ | ------ |
resources
Europris2025a 2025 purpose mission offercheapandwidepro- strategic
|     |     |     |     | ducts to | cover everyday |
| --- | --- | --- | --- | -------- | -------------- |
needs
Europris2024a 2024 purpose values simplicity,clarity strategic
Europris2025a 2025 purpose vision become the preferred strategic
|     |     |     |     | choice     | for custimers |
| --- | --- | --- | --- | ---------- | ------------- |
|     |     |     |     | who prefer | practicality, |
smartsandbargains
Europris2025a 2025 strategy strategic inten- Like-for-like growth, strategic
|     |     |     | tion | open a | net average of |
| --- | --- | --- | ---- | ------ | -------------- |
fivenewEuroprisstores,
|     |     |     |     | SEK 5 | billion in sales, |
| --- | --- | --- | --- | ----- | ----------------- |
IncreasetheEBIT,50-60
|     |     |     |     | per cent | of net profit to |
| --- | --- | --- | --- | -------- | ---------------- |
parent
Europris2025a 2025 strategy ÖoB tur- 5MRD SEK and EBIT strategic
|     |     |     | naround | 5%revenuewithin2028 |     |
| --- | --- | --- | ------- | ------------------- | --- |
Europris2025a 2025 strategy stores open 5 new stores per strategic
year
Europris2025a 2025 strategy payout payout50-60%ofnetto strategic
shareholders
Europris2025a 2025 strategy climategas reduceemissionstozero strategic
by2050
Europris2025a 2025 strategy drivers/focus Strengtheningpriceand strategic
costposition
Fortsetter på neste side
149

TabellA.2–Fortsetter fra forrige side
Source Year Category Migration Metric Data Point Dimension
Type / Con-
text
Europris2025a 2025 strategy drivers/focus Improving customer strategic
experience
Europris2025a 2025 strategy drivers/focus Drivingcustomergrowth strategic
Europris2025a 2025 strategy drivers/focus Actingresponsibly strategic
Europris2025a 2025 strategy drivers/focus Actingresponsibly strategic
Europris2025a 2025 strategy ÖoBspecifcally drivers/focus category harmonisation strategic
andjointsourcing
Europris2025a 2025 strategy ÖoBspecifcally drivers/focus strengthening execution strategic
acrossthevaluechain
Europris2025a 2025 strategy ÖoBspecifcally drivers/focus improving the customer strategic
experience
Europris2025b 2025 strategy enablers logisticsinfrastructure strategic
Europris2024a 2024 strategy enablers businessintelligencetool- strategic
box
Europris2025a 2025 strategy competentemp- enablers 5443 strategic
loyees
Europris2025a 2025 strategy enablers wideproduct-portfolio strategic
Europris2025a 2025 strategy enablers durablesupplychain strategic
Europris2025a 2025 strategy executions ITinvestments;reducing strategic
cybersecurityrisks
Europris2025a 2025 strategy executions social compliance; adhe- strategic
ringtosocialandsustai-
nabilitystandards
Europris2025a 2025 strategy KPIs likeforlikegrowth;6,3% strategic
achievedin2025
Europris2025a 2025 strategy norwayEBIT KPIs 13,9%achievedin2025 strategic
Europris2025a 2025 strategy swedenEBIT KPIs 3,7% achieved in 2025, strategic
5%targetfor2028
Europris2025a 2025 strategy norway gross KPIs 44,7%in2025 strategic
marginCOGS
Europris2025a 2025 strategy opextosalesra- KPIs 24,1%in2025 strategic
tio
Europris2025a 2025 strategy storegrowth KPIs targetof5newstoresper strategic
year,8approvedfor2026
Europris2025a 2025 strategy ÖoBrevenue KPIs 5SEKbillionby2028 strategic
Fortsetter på neste side
150

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
Type / Con-
text
Europris2025a 2025 strategy investor com- Strategic com- annual and quarter- strategic
|     |     | munication | munication | ly reports,   | investor   |
| --- | --- | ---------- | ---------- | ------------- | ---------- |
|     |     |            |            | presentations | via inves- |
tor.europris.no
Europris2025a 2025 strategy investor com- Strategic com- allcommuncationtothe strategic
|     |     | munication | munication | oslo stock    | exchange is  |
| --- | --- | ---------- | ---------- | ------------- | ------------ |
|     |     |            |            | publushed     | concurrently |
|     |     |            |            | to Europris   | investor pa- |
|     |     |            |            | ges to ensure | transpa-     |
rancy
Europris2025a 2025 strategy board commu- Strategic com- the board recives mon- strategic
|     |     | nication | munication | thly reports | from the |
| --- | --- | -------- | ---------- | ------------ | -------- |
CEOregardingfinancial,
judicial,opertionalstatus
etc
Europris2025a 2025 strategy internal com- Strategic com- guidelines regarding et- strategic
|     |     | muncation | munication | hics,anticorruption,data |           |
| --- | --- | --------- | ---------- | ------------------------ | --------- |
|     |     |           |            | security etc             | communca- |
testheirstrategicimpor-
tanceintheorganization
Europris2025a 2025 strategy strategic tes- Strategic com- director for strategy strategic
|     |     | ting | munication | and sustainability | goes      |
| --- | --- | ---- | ---------- | ------------------ | --------- |
|     |     |      |            | through            | an annual |
|     |     |      |            | review with        | the board |
|     |     |      |            | regarding          | Europris  |
strategicinitiatives
Europris2025a 2025 strategy strategicreview assesment theboardmakesriskas- strategic
|     |     |     |     | ssesment | and strategic |
| --- | --- | --- | --- | -------- | ------------- |
goalsyearly
Europris2025a 2025 strategy market/competitoarssessment continous competitor strategic
|     |     |     |     | and market | analysis to |
| --- | --- | --- | --- | ---------- | ----------- |
ensure competitiveness
ofeuropris
Europris2025a 2025 strategy market/competitoarssessment internalstrategyreinfor- strategic
cementthroughemploy-
eemeetings,surveysand
intranet
gupta2023cloudjour2n0e2y3 performance scaleability x cloudmodelgivesflexibi- technical
litytoscaleupanddown
resourceswithoutmana-
gingphysicalhardware
katuri 2025 performance economical in some cases, on prem technical
|     |     |     |     | outcompetes | cloud de- |
| --- | --- | --- | --- | ----------- | --------- |
ploymentsafter4.2years
of
Fortsetter på neste side
151

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
|        |               | Type / Con-          |             |            |           |
text
gupta2023cloudjour2n0e2y3 performance scaleability x modern cloud platforms technical
|     |     |     |     | provides | advanced data |
| --- | --- | --- | --- | -------- | ------------- |
analysistools
nishimura 2022 implementation scaleability x modern cloud platforms technical
|     | speed |     |     | offers faster | scalability |
| --- | ----- | --- | --- | ------------- | ----------- |
thanonprem
Jaiswal:2025 2025 initial invest- cloud imple- hardwareandinfrastruc- economic
|     | ment | mentation |     | tureincludedinsubscrip- |     |
| --- | ---- | --------- | --- | ----------------------- | --- |
|     |      | cost      |     | tion                    |     |
Jaiswal:2025 2025 initial invest- on premise im- costcategories hardware,infrastructure, economic
|     | ment | plementation |     | recruitment | and imple- |
| --- | ---- | ------------ | --- | ----------- | ---------- |
mentationcosts
Jaiswal:2025 2025 on prem soft- perpetual cost capex economic
warelicences
Jaiswal:2025 2025 cloud software recurring cost opex economic
licences
Jaiswal:2025 2025 cloud maintai- category includedinsubscriptions economic
nace
Jaiswal:2025 2025 on premise category hardware service, sofwa- economic
|     | maintainace |     |     | reandsecurityupdated, |     |
| --- | ----------- | --- | --- | --------------------- | --- |
backups,salary
Jaiswal:2025 2025 cloud imple- timeline measuredinweeks,stan- economic
|     | mentation |     |     | darized |     |
| --- | --------- | --- | --- | ------- | --- |
Jaiswal:2025 2025 on premise im- timeline measured in months , economic
|     | plementation |     |     | non-standarized |     |
| --- | ------------ | --- | --- | --------------- | --- |
Jaiswal:2025 2025 onpremisesca- costcategory additional hardware, economic
|     | leability |     |     | licenses, | configuration |
| --- | --------- | --- | --- | --------- | ------------- |
changes
| Jaiswal:2025 | 2025 cloudscaleabili- |     | costcategory |     | economic |
| ------------ | --------------------- | --- | ------------ | --- | -------- |
ty
Jaiswal:2025 2025 on premi- costcategory external consul- economic
|     | se          | training |     | tants/internal | trai-    |
| --- | ----------- | -------- | --- | -------------- | -------- |
|     | requirement |          |     | ning,updating  | teaching |
material,salaryforslower
users
Jaiswal:2025 2025 cloud training costcategory includedinsubscription economic
requirement
| Jaiswal:2025 | 2025 cloud | security | costcategory |     | economic |
| ------------ | ---------- | -------- | ------------ | --- | -------- |
measures
Jaiswal:2025 2025 on premi- costcategory directandcustomizable, economic
|     | se  | security |     | internalresources |     |
| --- | --- | -------- | --- | ----------------- | --- |
measures
| Jaiswal:2025 | 2025 onpremiseuser |     | costcategory |     | economic |
| ------------ | ------------------ | --- | ------------ | --- | -------- |
satisfaction
Fortsetter på neste side
152

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
Type / Con-
text
Jaiswal:2025 2025 onpremiseuser costcategory UI,ITsupport,automa- economic
|     | satisfaction |     |     | tic updates | contributes |
| --- | ------------ | --- | --- | ----------- | ----------- |
toproductivity
Jaiswal:2025 2025 on premise re- costcategory local regulation costs, economic
|     | gulatory com- |     |     | lawyers,internalexperts |     |
| --- | ------------- | --- | --- | ----------------------- | --- |
pliance
Jaiswal:2025 2025 cloud regula- costcategory includedinsubscription economic
tory complian-
ce
Jaiswal:2025 2025 cloud disaster costcategory includedinsubscription economic
recovery
Jaiswal:2025 2025 cloud disaster costcategory investingininfrastructu- economic
|     | recovery |     |     | re(capex) |     |
| --- | -------- | --- | --- | --------- | --- |
Kinnmunnenand 2025 on premis categorical smallfirmsdonthavethe economic
| Kinnmunnen | ERP imple- |     |     | neccesary           | capital to im- |
| ---------- | ---------- | --- | --- | ------------------- | -------------- |
|            | mentation  |     |     | plementonpremiseERP |                |
|            | cost       |     |     | system              |                |
mhaskey 2025 on premise im- quantifiable on premise ERP presen- economical
|     | plementation |     |     | tetdas3xthepriceofa |     |
| --- | ------------ | --- | --- | ------------------- | --- |
|     | cost         |     |     | cloudsolution       |     |
rosatiandlynn 2025 on premise im- quantifiable onpremisepresentedan economical
|     | plementation |     |     | upfrontcostofnearly4x |     |
| --- | ------------ | --- | --- | --------------------- | --- |
|     | cost         |     |     | ofacloudsolution      |     |
mhaskey 2025 cloudhardware categorical cloudsolutionspressents economical
|     | requirements |     |     | little to | no hardware |
| --- | ------------ | --- | --- | --------- | ----------- |
requirements
bonthu 2025 on premise im- categorical onpremisesolutionspre- economical
|     | plementation |     |     | sentslargeupfrontcosts |     |
| --- | ------------ | --- | --- | ---------------------- | --- |
cost
bonthu 2025 cloudhardware categorical onpremisesolutionspre- economical
|     | requirements |     |     | sentslargeupfrontcosts |     |
| --- | ------------ | --- | --- | ---------------------- | --- |
katuri2025a 2025 on prem imple- categorical onpremiserequiressigni- economical
|     | mentationcost |     |     | ficantcapitalexpenditu- |     |
| --- | ------------- | --- | --- | ----------------------- | --- |
re
katuri2025a 2025 on prem imple- quantifiable onpremiserequiressigni- economical
|     | mentationcost |     |     | ficantcapitalexpenditu- |     |
| --- | ------------- | --- | --- | ----------------------- | --- |
reapprox47.2%
katuri2025a 2025 cloudhardware quantifiable significantlylessthanon economical
|     | requirement |     |     | prem |     |
| --- | ----------- | --- | --- | ---- | --- |
Mhaskey 2025 softwarelicence categorical cloudsolutionsoftenco- economical
|     | cost |     |     | mes with      | software licen- |
| --- | ---- | --- | --- | ------------- | --------------- |
|     |      |     |     | ses packaged, | reducing        |
externalsoftwarelicence
need
Fortsetter på neste side
153

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
Type / Con-
text
Mhaskey 2025 softwarelicence categorical Onpremisepresentsone economical
|     | cost |     |     | time high | cost perpetu- |
| --- | ---- | --- | --- | --------- | ------------- |
allicenceacqusitioncost,
cloudproviedasubscrip-
tionmodel
Kinnmunnenand 2025 costmodel categorical On premise (anypremi- economic
| Kinnmunnen |     |     |     | se)presentsonetimeper- |     |
| ---------- | --- | --- | --- | ---------------------- | --- |
petuallicenceacqusition
cost,cloudproviedasub-
scriptionmodel
| bonthu | 2025 upkeepcosts |     | categorical |     | economical |
| ------ | ---------------- | --- | ----------- | --- | ---------- |
katuri2025a 2025 upkeepcosts quantitative cloud saved 287k USD economical
overon-premise
Mhaskey 2025 upkeep licence categorical traditionalERPsystems, economical
|     | cost |     |     | which often | require     |
| --- | ---- | --- | --- | ----------- | ----------- |
|     |      |     |     | significant | upfront in- |
|     |      |     |     | vestments   | and ongoing |
maintenancefees
rosatiandlynn 2025 upkeepcosts categorical KeybenefitsofIaaSare economical
|     |     |     |     | related to | the fact that |
| --- | --- | --- | --- | ---------- | ------------- |
thetypicaltasksrelated
|     |     |     |     | to managing        | and main-  |
| --- | --- | --- | --- | ------------------ | ---------- |
|     |     |     |     | taining a physical | infra-     |
|     |     |     |     | structure are      | not requi- |
redanymore
Hustadmfl. 2020 upkeepcosts categorical In a cloud-based (SaaS) economical
model,usersdonotown,
|     |     |     |     | manage, or | operate the |
| --- | --- | --- | --- | ---------- | ----------- |
underlyinginfrastructure
,effectivelyremovingthe
|     |     |     |     | direct cost | of hardware |
| --- | --- | --- | --- | ----------- | ----------- |
procurementandmainte-
nancefromtheclient’sre-
sponsibility.
Kinnmunnenand 2025 upkeepcost categorical On premise (anypremi- economic
| Kinnmunnen |     |     |     | se)presentsonetimeper- |     |
| ---------- | --- | --- | --- | ---------------------- | --- |
petuallicenceacqusition
cost,cloudproviedasub-
scriptionmodel
Hustadmfl. 2020 upkeepcosts categorical Virtualization creates economical
newpossibilitiesforswift
|     |     |     |     | and cost-efficient | ERP |
| --- | --- | --- | --- | ------------------ | --- |
deployment[8]-[11],
Fortsetter på neste side
154

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
Type / Con-
text
katuri2025a 2025 ROI/salary quantitative This trend is particular- economical
|     |     |     |     | ly pronounced | in medi- |
| --- | --- | --- | --- | ------------- | -------- |
umsizedenterprises,whe-
|     |     |     |     | re cloud | ERP imple- |
| --- | --- | --- | --- | -------- | ---------- |
mentationshavedemon-
stratedanaveragereduc-
|     |     |     |     | tion in total | cost of ow-  |
| --- | --- | --- | --- | ------------- | ------------ |
|     |     |     |     | nership (TCO) | of 35%       |
|     |     |     |     | compared      | to traditio- |
nalon-premisessolutions
|     |     |     |     | (.....)According | to medi- |
| --- | --- | --- | --- | ---------------- | -------- |
anmeasurementsacross
industries,organizations
typicallyachieveareturn
oninvestment(ROI)wit-
hin15.2months.
Mhaskey 2025 ROI/salary categorical Additionally,cloudERP economical
|     |     |     |     | reduces      | ongoing opera- |
| --- | --- | --- | --- | ------------ | -------------- |
|     |     |     |     | tional costs | by elimina-    |
tingtheneedforon-site
maintenanceandminimi-
zingexpensesassociated
withsystemmanagement
rosatiandlynn 2025 softwarelicence quantifiable Cloud native applica- economical
|     | cost |     |     | tions provide | clear tech- |
| --- | ---- | --- | --- | ------------- | ----------- |
nicaladvantagesinterms
ofisolationandreusabili-
|     |     |     |     | ty, which | lower costs as- |
| --- | --- | --- | --- | --------- | --------------- |
sociatedwithmaintenan-
ceandoperations
katuri2025a 2025 ROI/salary quantitative ITstaffingrequirements economical
average8.7full-timeemp-
loyeesforcomprehensive
systemmaintenance,
Mhaskey 2025 ROI/salary categorical Cloud-based ERP sys- economical
temsoftenprovideauto-
|     |     |     |     | matic updates | for cur- |
| --- | --- | --- | --- | ------------- | -------- |
rencyexchangerates,en-
suringthatfinancialdata
remainsaccurateandup-
to-datewithoutrequiring
manualintervention
katuri2025a 2025 downtimerisk quantitative cloud-native systems economical
|     |     |     |     | have benefited | from           |
| --- | --- | --- | --- | -------------- | -------------- |
|     |     |     |     | expedited      | recovery       |
|     |     |     |     | efforts,       | facilitated by |
|     |     |     |     | automatic      | recovery and   |
real-timetracking
Fortsetter på neste side
155

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
Type / Con-
text
Mhaskey 2025 downtimecosts categorical Extensivetestingandpo- economical
|     | onprem |     |     | tentialdowntimearene- |     |
| --- | ------ | --- | --- | --------------------- | --- |
cessarytoensurecompa-
tibilityandfunctionality.
|     |     |     |     | This complexity | can le- |
| --- | --- | --- | --- | --------------- | ------- |
adtoincreasedcostsand
theneedfordedicatedIT
|     |     |     |     | resources | tomanage up- |
| --- | --- | --- | --- | --------- | ------------ |
gradeseffectively
hohpe 2020 clouddowntime categorical If your software pro- economical
|     |     |     |     | visioning | is fully auto- |
| --- | --- | --- | --- | --------- | -------------- |
mated,meaningthatyou
|     |     |     |     | can spool | up a new in- |
| --- | --- | --- | --- | --------- | ------------ |
|     |     |     |     | stance in | mere minutes |
orevensecondsasoppo-
sedtodaysorhours,then
|     |     |     |     | you may | not need that |
| --- | --- | --- | --- | ------- | ------------- |
redundanthardware,you
|     |     |     |     | simply deploy | a new in- |
| --- | --- | --- | --- | ------------- | --------- |
stancewhentheprimary
instancefails
rosatiandlynn 2025 clouddowntime quantifiable Cloud computing enab- economical
|     | recovery |     |     | les firms | to better pro- |
| --- | -------- | --- | --- | --------- | -------------- |
visionforbetterdisaster
|     |     |     |     | recovery due | to the off- |
| --- | --- | --- | --- | ------------ | ----------- |
sitenatureofthetechno-
logy
katuri2025a 2025 scaleability categorical Cloud-native ERP sys- economical
|     |     |     |     | tems aredesigned | to be |
| --- | --- | --- | --- | ---------------- | ----- |
launchedquicklyandpro-
videtheflexibilityforany
|     |     |     |     | business to       | scale up or |
| --- | --- | --- | --- | ----------------- | ----------- |
|     |     |     |     | down in real-time | as ne-      |
eded,inlinewiththede-
|     |     |     |     | mand of | existing cloud |
| --- | --- | --- | --- | ------- | -------------- |
applications
Mhaskey 2025 hardwarescala- categorical Scaling an on-premises economical
|     | bility |     |     | system often | necessita- |
| --- | ------ | --- | --- | ------------ | ---------- |
tesfurtherinvestmentsin
hardwareandinfrastruc-
ture,whichmaybecostly
andtime-consuming.
Fortsetter på neste side
156

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
Type / Con-
text
| Jaiswal | 2025 training | on-premise | Initial capital |     | economical |
| ------- | ------------- | ---------- | --------------- | --- | ---------- |
|         | requirement   |            | expenditures,   |     |            |
|         |               |            | recurring sub-  |     |            |
|         |               |            | scription       | or  |            |
maintenance
fees, upgrade
costs, training
|     |     |     | expenses, and |     |     |
| --- | --- | --- | ------------- | --- | --- |
indirect costs
such as down-
|     |     |     | time were the |     |     |
| --- | --- | --- | ------------- | --- | --- |
main compo-
|     |     |     | nents of the |     |     |
| --- | --- | --- | ------------ | --- | --- |
model.
Jaiswal 2025 security and On-Premise Security tail- On-PremiseQADexcels economical
|     | backup |     | oring | in areas | that require di- |
| --- | ------ | --- | ----- | -------- | ---------------- |
rectcontrol,i.e.,security
tailoringandcompliance
|     |     |     |     | with regulations, | and is     |
| --- | --- | --- | --- | ----------------- | ---------- |
|     |     |     |     | hence suited      | for compa- |
|     |     |     |     | nies in highly    | regulated  |
industries.
Jaiswal 2025 security invest- On-Premise Cyber Security On-Premise QAD sys- economical
|     | ments |     | upgrades | tems require | high and |
| --- | ----- | --- | -------- | ------------ | -------- |
continuousmaintenance.
|     |     |     |     | Some of       | them are inter- |
| --- | --- | --- | --- | ------------- | --------------- |
|     |     |     |     | nal hardware  | servicing,      |
|     |     |     |     | software      | updates, data-  |
|     |     |     |     | base backups, | and cy-         |
bersecurityupgrades.
Kinnmunnenand 2025 security and On-Premise Security costs Maintaining secure soft- economical
| Kinnmunnen | backup |     | maintenance | ware configurations | and |
| ---------- | ------ | --- | ----------- | ------------------- | --- |
deployingsecuritypatch-
|     |     |     |     | es on different | technical |
| --- | --- | --- | --- | --------------- | --------- |
layers,suchasOS,data-
base,ERPetc.
RosatiandLynn 2025 security and On-Premise Securitycosts Ongoing operational economical
|     | backup |     |     | costs such     | as: Premises  |
| --- | ------ | --- | --- | -------------- | ------------- |
|     |        |     |     | and facilities | (security,    |
|     |        |     |     | physical       | access, HVAC, |
electricalandUPS)
RosatiandLynn 2025 security and Cloud Security stan- standard application economical
|     | backup |     | dards | functions | such as       |
| --- | ------ | --- | ----- | --------- | ------------- |
|     |        |     |       | caching,  | database sca- |
ling,security,loggingetc.
|     |     |     |     | and provides | them as a |
| --- | --- | --- | --- | ------------ | --------- |
service
Fortsetter på neste side
157

|        |               | TabellA.2–Fortsetter | fra forrige | side       |           |
| ------ | ------------- | -------------------- | ----------- | ---------- | --------- |
| Source | Year Category | Migration            | Metric      | Data Point | Dimension |
Type / Con-
text
Jaiswal 2025 Security and Cloud Security sa- The internal IT team is economical
|     | backup |     | vings | notinvolvedmuchbecau- |     |
| --- | ------ | --- | ----- | --------------------- | --- |
sethevendordealswith
|     |     |     |     | updates, | security patch- |
| --- | --- | --- | --- | -------- | --------------- |
|     |     |     |     | es, and  | server manage-  |
ment.Thisresultsinsa-
|     |     |     |     | ving both | direct costs |
| --- | --- | --- | --- | --------- | ------------ |
andtimeotherwisetaken
|     |     |     |     | to keep | the system ope- |
| --- | --- | --- | --- | ------- | --------------- |
rating.
Jaiswal 2025 Security and Cloud Security sa- The internal IT team is economical
|     | backup |     | vings | notinvolvedmuchbecau- |     |
| --- | ------ | --- | ----- | --------------------- | --- |
sethevendordealswith
|     |     |     |     | updates, | security patch- |
| --- | --- | --- | --- | -------- | --------------- |
|     |     |     |     | es, and  | server manage-  |
ment.Thisresultsinsa-
|     |     |     |     | ving both | direct costs |
| --- | --- | --- | --- | --------- | ------------ |
andtimeotherwisetaken
|     |     |     |     | to keep | the system ope- |
| --- | --- | --- | --- | ------- | --------------- |
rating.
Jaiswal 2025 Compliance On-Premise(vs. Compliance Compliance, however, economical
|     |     | Cloud) | costs | is solely      | the company’s  |
| --- | --- | ------ | ----- | -------------- | -------------- |
|     |     |        |       | responsibility | and may        |
|     |     |        |       | involve        | heavy internal |
|     |     |        |       | monitoring.    | A study        |
|     |     |        |       | found that     | companies      |
|     |     |        |       | that had       | internal teams |
|     |     |        |       | of lawyers     | and IT com-    |
|     |     |        |       | pliance        | experts felt   |
|     |     |        |       | comfortable    | with On-       |
Premiseenvironments.
Katuri 2025 Compliance On-Premise(vs. Compliance FinancialServicesRegu- economical
|     |     | Cloud) | costs | latoryCompliance. |     |
| --- | --- | ------ | ----- | ----------------- | --- |
Jaiswal 2025 Compliance Cloud Compliance Vendordependent economical
Cost
RosatiLynn 2025 Compliance Cloud Compliance Standardisertplattform- economical
|     |     |     | costs | compliance | reduserer   |
| --- | --- | --- | ----- | ---------- | ----------- |
|     |     |     |       | kostnader  | til ekstern |
|     |     |     |       | juridisk   | og teknisk  |
rådgivning.
158

Transkripsjon: Vurdering av Cloud kontra
On-Premise
Tema: Arkitekturvalg, skymigrering, sikkerhet, kostnader og organisatoriske endringer
Deltakere: Intervjuer 1 (hovedintervjuer), Intervjuer 2 (assisterende/skriver), og IT-Ekspert.
Transkripsjonen er redigert og anonymisert
Del 1: Introduksjon og grunnleggende om Cloud vs.
On-Premise
Intervjuer 1: I det første intervjuet hoppet vi over introduksjonen, men vi bør gjerne ha med en
kort presentasjon om hva slags stilling og erfaring du har.
IT-Ekspert: Ok, ja. Jeg trenger ikke si hvor jeg har jobbet og sånt, vi kan ta det på
ansvarsområder. Jeg kan gi en full bakgrunn, men da dekker vi til spesifikke navn, ikke sant?
Intervjuer 1: Absolutt, vi sørger for at alt anonymiseres. Og når vi sender deg transkripsjonen i
etterkant, kan du bare gi beskjed hvis det er noe du vil at vi skal fjerne.
IT-Ekspert: OK, den er grei. Dere fikser på det selv og redigerer det til slutt. Det er som om
dere er journalister, ikke sant?
Intervjuer 1: Ja, stemmer. Da går vi til det første spørsmålet: Kan du si litt om dine generelle
ansvarsområder og faglige bakgrunn?
IT-Ekspert: OK, jeg kan si litt om det, for det kan være relevant. Jeg startet karrieren min som
ML-ingeniør og Data Scientist i en stor privat bedrift. Etter over fem år byttet jeg til offentlig
sektor, og jobbet i to ulike offentlige etater som Data Scientist og senere Data Science Lead.
Deretter gikk jeg over til et konsulentselskap, og min rolle der i dag er Solution Architect.
Intervjuer 1: Da går vi rett på det første faglige spørsmålet. Uten å gå inn i konfidensielle
detaljer, hvilken generell erfaring har du med vurderinger og beslutningsprosesser knyttet til
Cloud kontra On-Premise?
IT-Ekspert: Så det vi prøver å finne ut av her er mine erfaringer med hvordan en
arkitekturløsning on-prem fungerer kontra en Cloud. Er det noen ting du foretrekker? Er det
noen ting som du ser er bra på den ene versus den andre?
Intervjuer 1: Ja, presis. Og gjerne hvilke vurderinger selskaper foretar for å gå over fra
159

on-prem til cloud eller vice versa.
IT-Ekspert: Ja, så... Som sagt, siden jeg har for det meste jobbet innenfor ML og AI, så... fra
sånn medio 2010-tallet, når termen "Big Data" begynte å komme. Da var faktisk dataverdenen
blant de første moverne som tvang mange selskaper til å bevege seg mot Cloud. For mye av
prosessering av veldig store mengder data, er distribuert. Distribuert prosessering krever ofte
kompetanse som ikke var like høy on-premise som det cloud-providerne kunne tilby. I hvert fall
i de selskapene jeg jobbet med, var data den største pådriveren for migreringen fra on-premise
til sky. For eksempel, trening av ML-modeller. I 2019 skulle vi trene en stor språkmodell (BERT).
For å trene den on-premise måtte vi hatt tilgang på GPU-er. Vi hadde on-prem-løsning, men
ikke tilgjengelige GPU-er for dette formålet. Så for å svare på spørsmålet: Å bruke Cloud er ikke
et "must", men det gjør livet mye enklere. Men husk, dette er fra et dataperspektiv.
Intervjuer 1: Hadde det tatt lenger tid og vært utfordrende å skulle hente inn GPU-er til
on-prem-løsningen i det tilfellet?
IT-Ekspert: Ja, ikke bare det at det hadde tatt lenger tid. Hvis vi ser på hvordan en
on-prem-løsning fungerer i slike tilfeller: Du committer til for eksempel 20 GPU-er for å trene
modellen din. Du trener den kanskje én eller to ganger i året, og oppdaterer den maks en gang i
måneden. Resten av tiden ligger disse GPU-ene ubrukte, men binder kapital. Og etter kort tid,
med den raske utviklingen av chips, forringes verdien fort. Maskinvaren er utdatert om kanskje
5-7 år. For software engineering generelt, eller f.eks. et regnskapssystem, er dynamikken
annerledes. Men for AI, ML og Big Data gir Cloud langt mer mening enn on-premise.
Intervjuer 1: Det gir veldig mening. Det er også derfor vi vil ha en PESTEL-analyse, for da
analyserer man the political environment, social, tech, legal og alt dette her. Det er ikke bare en
ren teknisk greie.
IT-Ekspert: Jo, du er inne på et poeng som er veldig, veldig viktig her. Social, ikke sant? Man
skulle tenke at "social" ikke har så mye å si. Men veldig mange selskaper ser til andre selskaper
og tenker, "å ja, ok, de har migrert til cloud, det må være noe i det, vi skal også migrere til cloud".
Det er ikke nødvendigvis at de har gjort en grundig teknisk analyse som tilsier at det er riktig for
akkurat dem. Kanskje mange utviklere i dag heller vil jobbe i Cloud. Skal du da migrere til Cloud
for å tiltrekke deg dyktige utviklere, eller holde deg til on-prem og risikere å ikke få tak i riktig
kompetanse? Så det er summen av alle disse aspektene – tekniske, økonomiske, geopolitiske
og sosiale – som spiller inn.
Intervjuer 1: Er det disse sosiale og sosiopolitiske faktorene som ofte er de viktigste driverne
for at bedrifter velger å flytte?
IT-Ekspert: 100 prosent enig. Man må ha en helhetlig analyse, for alle disse faktorene påvirker
valget. Det er ikke én enkelt ting som avgjør om du vil gå over til skyen eller ikke.
Intervjuer 1: Finnes det fremdeles scenarioer der on-prem er det beste valget? For eksempel
160

for forsvaret?
IT-Ekspert: Ja, on-prem... National security for eksempel. Hvis du vil ha 100 prosent kontroll
over ingress og egress av dataene dine. Forsvaret og selskaper med kritisk infrastruktur er
gode eksempler. I situasjoner med naturkatastrofer, mangel på strøm og nett, ønsker du å
beholde full operasjonell kontroll på egne servere som du selv supplerer med strøm. Da kan
systemene være tilgjengelige, selv om nettet er nede. Så behovet for on-premise vil aldri
forsvinne helt, men det gjelder ofte veldig spesifikke use-cases.
Intervjuer 1: Har latency noe å si her også?
IT-Ekspert: Ja, det er et godt eksempel. Det er veldig mange ting som kan diktere at man skal
bli på on-prem. Men det ene ekskluderer ikke nødvendigvis det andre. Ta en web-app som du
enkelt kan hoste på en lokal maskin; hvorfor skulle du ikke gjøre det? Samtidig trenger du
kanskje skykraft for tunge språkmodeller. Det er alltid en trade-off. Derfor ser vi mye
hybridløsninger nå: Multi-cloud, public, private. For eksempel Azure for sikkerhetsverktøyene,
og Google Cloud for BigQuery.
Intervjuer 1: Er det noen områder i on-prem som er betydelig mye bedre teknologisk enn i
cloud i dag?
IT-Ekspert: Det er vanskelig å argumentere for. Hyperscalerne (Google, Microsoft, Amazon) vil
alltid ha mer ressurser til å utvikle virkelig high-tech løsninger enn enkelte små selskap. Som et
eksempel, Kubernetes. Det startet som et Google-prosjekt. Spotify forsøkte noe lignende selv
tidligere, men de kunne ikke matche Google sin teknologi. Du kan prøve å konkurrere, men det
blir fort David mot Goliat.
Intervjuer 1: I forbindelse med gap-analysen vi skal gjøre, hvis man sammenligner en
on-prem-løsning med en IaaS-løsning i cloud; hva blir egentlig den største forskjellen mellom
dem, hvis man ser bort fra governance?
IT-Ekspert: La oss starte med at mange antar at IaaS er den mest like løsningen til on-prem,
men det er ikke en én-til-én-sammenligning. Med on-prem kjøper du serveren din én gang, og
den forringes over tid. Med IaaS derimot, selv om du kanskje betaler for en bestemt type
maskin, vil for eksempel Microsoft kontinuerlig oppdatere hardware i bakgrunnen for deg. Du
oppnår at din IaaS-løsning holdes oppdatert, mens on-prem-maskinen din blir eldre og tregere
etter fire–fem år. Gapet handler også om ressursutnyttelse. En typisk applikasjon har kanskje
mye trafikk mellom kl. 08 og 16, og lite ellers. On-premise har du kommittet for hele døgnet. I
skyen betaler du bare for det du bruker, selv om det kan se dyrere ut på papiret når du
beregner peak performance.
Intervjuer 1: Så det å få en nøyaktig gap-analyse er kanskje det vanskeligste?
IT-Ekspert: Ikke sant. Det er ikke så straightforward. Når det gjelder performance, ligger cloud
ofte foran fordi de store aktørene kjøper opp all den ypperste maskinvaren. Vi trente for
161

eksempel modeller hos Google med TPUs (Tensor Processing Units). Disse får du ikke kjøpt
on-premise i det hele tatt. Å prøve å sammenligne det, blir fort som å sammenligne en bil med
en sykkel.
Del 2: Juridiske krav, sikkerhet og Cloud-leverandører
(Schrems II)
Intervjuer 1: Veldig bra. Da kan vi hoppe videre til temaet arkitekturvalg, metodikk og sikkerhet.
Hvilke grunnlag – tekniske krav, sikkerhet eller kostnad – opplever du at veier tyngst når dere
skal ta et arkitekturvalg?
IT-Ekspert: I noen organisasjoner er det de lovmessige kravene som trumfer alt. Dere kjenner
sikkert til "Schrems II"-dommen rundt 2020. Det handlet om at EU konkluderte med at
amerikanske selskaper var underlagt lovverk som ga USA tilgang til dataene deres uansett hvor
serverne stod. Google og de andre gigantene argumenterer med at de kan hoste data på
europeisk jord via europeiske datterselskaper, men i min vurdering var Schrems II en
avgjørende faktor for om vi kunne benytte Google Cloud.
Intervjuer 1: Mm, det setter jo tydelige føringer.
IT-Ekspert: Ja, men det handler også om organisatorisk dynamikk. Vi på IT-siden ønsket oss
Google for ytelsen. Juridisk avdeling var skeptiske. Selv om Google tilbød kryptering "at rest"
og "in transit", kom de senere med kryptering mellom RAM og prosessor – noe vi ikke hadde
sjans til å få til on-prem. Slik high-end teknologi demonstrerer høy sikkerhet, selv om du aldri
helt vet hva leverandøren har tilgang til i bunn. Beslutningene dikteres ofte av sterkt personell
og lovverk. For eksempel kan ikke alle offentlige aktører i Norge bruke Google i dag, fordi
kravet om arkivering på norsk jord kun tilfredsstilles av f.eks. Azure. I tillegg må man vurdere
den interne kompetansen; det er en stor risiko å migrere hvis staben mangler erfaring med
skyen.
Del 3: Bransjespesifikke hensyn og "It depends"
Intervjuer 1: At du snakker om fallgruver (pitfalls) er veldig relevant for oppgaven. Vi var innom
kompetanse og sikkerhet, men hvilke andre hensyn veier tungt?
IT-Ekspert: Det avhenger veldig av organisasjonen. En statlig etat dikteres sterkt av
forvaltningslover, og forventes å være forbilder når det gjelder data og personvern. Forsvaret
kan ikke eksperimentere like fritt. Mens et oljeselskap kanskje bryr seg mye mer om å predikere
markedet og dele data internasjonalt.
Intervjuer 2: Så det viktigste er rett og slett å anse hvem kunden er – om de er offentlig sektor
eller retail?
IT-Ekspert: Ja, det spørsmålet er veldig relevant for dere. Hvem er kunden dere skriver for?
162

Retail er noe helt annet enn energi eller telekommunikasjon. Konsulenter sier ofte "it depends",
men her er det faktisk helt sant.
Del 4: Arkitekturvalg og fallgruver (Pitfalls) ved
Cloud-migrering
Intervjuer 1: Hvis vi retter det mot Europris og detaljhandel; hvordan kan vi metodisk kartlegge
hva som veier tyngst av tekniske krav, sikkerhet og kostnad når de skal ta et arkitekturvalg?
IT-Ekspert: I rollen som konsulent blir vi ofte hentet inn etter at bedriften allerede har bestemt
seg for at de vil til skyen. De har vurdert det, men mangler kompetansen til å utføre det. Ofte er
skyen riktig valg. Men det mønsteret jeg ofte ser når jeg blir hentet inn, er at de har arvet den
samme arkitekturen de hadde on-premise, og implementert den i skyen. Joda, alt er mulig med
"compute", så det vil fungere. Men du ender opp med å slåss mot den naturlige tingen skyen er
ment for å gjøre. Da forsvinner mange av gevinstene.
Intervjuer 2: Mener du at det er spesielt viktig at selve arkitekturoppsettet endres for at det
skal passe til skyen, fremfor bare software-komponentene?
IT-Ekspert: Ja, på arkitekturoppsettet. La meg gi et eksempel fra dataverdenen. Tradisjonell
on-premise arkitektur for analyse brukte ofte en "fakta- og dimensjonstabell"
(medaljong-arkitektur). Dette ga mening på 70-tallet. Men flytter du dette rett inn i f.eks.
Google BigQuery i skyen, slåss du mot arkitekturen. BigQuery er optimalisert for massive
"white tables" uten kompliserte joins. Prøver du å kjøre tunge joins der, blir det ineffektivt og
dyrt.
Intervjuer 1: Man bruker altså unødvendig mye compute-kostnader hvis man bare dytter en
on-prem-løsning rett opp i skyen?
IT-Ekspert: Ja, compute koster mer, og iterasjonene går saktere. Du kan ikke operere med
faste "bestillingsrutiner" mellom en forretningsavdeling og IT, slik man gjorde før. Skyen betaler
du for "as you go", og effektivitet er essensen. Man må gjøre et management- og
tankesettskifte i organisasjonen for å faktisk kunne benytte seg av skyen.
Del 5: Endringsledelse (Change Management) og
organisasjonskultur
Intervjuer 1: Hele organisasjonskartet må med andre ord endre seg for å bli optimalisert for
Cloud?
IT-Ekspert: Til en viss grad, ja. Har dere hørt om Westrums organisasjonsteori? Den sier at en
organisasjons struktur reflekteres i applikasjonene de lager. Du må ha andre roller. On-premise
krevde en server-admin og nettverksteknikere. I skyen trenger du DevOps-utviklere som
163

forstår containere og Cloud Run, og vet hvordan de skal skalere globalt. Det er et organisatorisk
skifte, ikke bare et IT-skifte.
Intervjuer 1: Vår oppdragsgiver nevnte at brukeropplevelsen for ansatte er viktig i dette
perspektivet. Er det typisk mye motstand – "resistance" – når man tilnærmer seg ny teknologi
på denne måten? Ansatte som har jobbet der i 15 år blir kanskje redde for jobbene sine?
IT-Ekspert: 100 %. Det er veldig mye tension. Jeg var in-house i et selskap som gjorde en total
omveltning til Google Cloud. Vi fant ut at tradisjonelle Oracle-lisenser var ekstremt dyrt
sammenlignet med skyen. Men vi hadde DBA-er (databaseadministratorer) som hadde 20 års
erfaring på Oracle. Plutselig følte de at ekspertisen deres var borte. I løpet av kort tid sa fem av
dem opp. For en IT-direktør er dette et kjempeproblem; du sitter der med applikasjoner og
mangler databaseadministratorer til å migrere. Så brukeropplevelsen og tryggheten til
utviklerne er utrolig viktig å ta hensyn til. Du kan ikke bare avfeie det.
Del 6: Flere fallgruver, lisensiering og MLOps
Intervjuer 1: Hva er andre kjente eller store "pitfalls" som det er veldig lett å havne i?
IT-Ekspert: Tilbake til eksempelet med databasene – teknisk gjeld og skjulte lisenskostnader er
en stor fallgruve. Selv om vi hadde regnet ut besparelsene, viste det seg at applikasjonene
deres var skrevet i Java, og Oracle eier Java. Noen av Java-bibliotekene de var avhengige av,
var faktisk inkludert i den gamle lisensen. Så det er vanskelig å bare "flytte" teknisk gjeld og
kompleksitet.
En annen fallgruve er at bedrifter flytter til skyen, men ikke benytter seg av mulighetene. De
ansetter geniale Data Scientists som bygger flotte modeller i Python, men mangler
kompetansen til å operasjonalisere modellene – det som heter MLOps. De bygger kanskje noe
som fungerer lokalt på en PC, men de aner ikke hvordan det skal driftes i produksjon.
Intervjuer 1: Det blir en klassisk mismatch mellom teori og praksis?
IT-Ekspert: Helt riktig. Du kan sitte og teoretisere og skrive tall så det ser bra ut, men setter du
det i operasjon så ser det helt annerledes ut i virkeligheten.
Del 7: Edge cases, vendor lock-in og exit-strategi
Intervjuer 1: Vi har snakket litt om "vendor lock-in" tidligere. For et selskap som Europris, som
bruker Infor og AWS, hva må man tenke på før man tar et valg om migrering med tanke på
vendor lock-in? Hvor viktig er det i betraktningen?
IT-Ekspert: Realiteten er at i alle IT-løsninger er du bundet til noe. Et lokalt ERP-system binder
deg ofte mye hardere enn en skyleverandør. I skyen kan du pakke applikasjonen i en container
og flytte den (løft og skift). Vendor lock-in blir først veldig synlig når du bruker
164

leverandørspesifikke (native) løsninger, for eksempel BigQuery i Google. Da er applikasjonen
tilpasset akkurat det miljøet. Du kan bygge det slik at det er fleksibelt og flyttbart, men da
koster det mer penger å vedlikeholde. Men en ERP-SaaS-løsning er uansett en mye større
vendor lock-in enn selve skyinfrastrukturen.
Intervjuer 1: Gitt at vendor lock-in er en faktor, tar man alltid høyde for en exit-strategi før man
migrerer?
IT-Ekspert: Ja, det gjøres alltid en vurdering på det. Tenk deg at du skal inn i en leilighet og det
begynner å brenne. Du må vite hva du skal gjøre før du går inn, ikke mens det brenner. Man ser
på Disaster Recovery og hvor kritiske systemene er. Å ha full backup-redundans på tvers av
skyer er ekstremt dyrt. Så man må gjøre trade-offs; kanskje de mest kritiske systemene kan
holdes delvis uavhengige, mens man låser seg til skyen på andre ting.
Del 8: Kompleksitet og avrunding
Intervjuer 1: Helt til slutt vil jeg høre litt om kompleksiteten ved integrasjoner, det som kalles
"structural embeddedness". I hvilken grad kan bedriftens sammenknytninger on-prem være en
reell hindring for migrering?
IT-Ekspert: Det er et paradoks her. Det kan faktisk være bra at de ikke har Cloud-ekspertise fra
før. En ekspert vil optimalisere ("embedde") løsningen dypt inn i for eksempel AWS sine egne
tjenester for å spare penger. Har de ikke den kunnskapen, bygger de kanskje en mye mer
generisk løsning. Den koster mer i drift, men den er ikke like låst til plattformen, og blir dermed
lettere å flytte senere. Så i noen tilfeller lønner det seg å ikke ha optimalisert alt i starten.
Intervjuer 1: Men hvis man sitter med et stort, eldre ERP-system on-premise, med massiv
kompleksitet og modifikasjoner. Er det en strategi å heller bare lage noe helt nytt i Cloud?
IT-Ekspert: Å drive ren "refactoring" (å skrive om komplisert kode kun for skyen) er sjelden
anbefalt for slike monolitter. Bransjestandarden for eldre systemer som ikke lett kan puttes i
containere, er at man migrerer det "as-is", og så legger man en langsiktig plan for gradvis
modernisering ("Clean Core"). Å plukke hele systemet fra hverandre på én gang er det verste
du kan gjøre; plutselig slutter alt å fungere.
Intervjuer 1: Ja, vi er egentlig mot slutten nå. Er det noen ting vi ikke har spurt om, som du
synes vi burde ta med?
IT-Ekspert: Nei, ikke fra meg, men dere kan jo spørre prosjektleder de relevante spørsmålene:
Hvorfor vil de flytte til Cloud? Hva vil de få ut av det som de ikke får On-prem? For oss har det
vært et "high level view" om hvorfor man skal til Cloud. Har de behov for veldig mye "data
crunching", er de avhengige av "distributed system processing"? Hvis de sliter med å gi en
klinkende klar grunn – "hvorfor reiser du deg opp nå? Jeg vil gå og spise, jeg er sulten" – så
tenker jeg at... å flytte til Cloud kan være kult, men det kan også være veldig kostbart hvis du
165

ikke vet hva du driver med.
Intervjuer 1: Det er sant, Tusen takk for at du stilte opp. Ok, da avslutter vi intervjuet.
166

Referanseliste
Alhosban,A.,Pesingu,S.,&Kalyanam,K.(2024).CVL:ACloudVendorLock-InPredictionFramework.
|     | Mathematics, | 12(3), 387. | https://doi.org/10.3390/math12030387 |     |     |     |     |     |
| --- | ------------ | ----------- | ------------------------------------ | --- | --- | --- | --- | --- |
Blakeslee, S. (2004). The CRAAP test [Lest: 05 april 2026]. LOEX Quarterly, 31(3). https://commons.
emich.edu/cgi/viewcontent.cgi?article=1009&context=loexquarterly
Bonthu, C. (2025). The future of ERP integrations: Cloud-native vs. on-premise strategies.
American
Journal of Technology, 4(2), 1–28. https://doi.org/10.58425/ajt.v4i2.437
Bradford, D. M. (2015). Modern ERP: Select, Implement, and Use Today’s advanced business systems
(3. utg.). Raleigh, NC : North Carolina State University, College of Management.
| Bradford, | D. M. | (2025). |     |     |     |     |     |     |
| --------- | ----- | ------- | --- | --- | --- | --- | --- | --- |
Modern ERP: Select, Implement, and Use Today’s advanced business systems
|     | (5. utg.). |     |     |     |     |     |     |     |
| --- | ---------- | --- | --- | --- | --- | --- | --- | --- |
Center for Community Health and Development. (2024). Section 14. SWOT Analysis: Strengths,
|     |             |                | Threats. | University | of Kansas. | Hentet | 11. april 2026, | fra https: |
| --- | ----------- | -------------- | -------- | ---------- | ---------- | ------ | --------------- | ---------- |
|     | Weaknesses, | Opportunities, | and      |            |            |        |                 |            |
//ctb.ku.edu/en/table-of-contents/assessment/assessing-community-needs-and-resources/
swot-analysis/main
Christensen, B. H. (2021). (1. utg.). Cappelen Damm Akademisk.
|        |          | Forretningsutvikling |                | og digitalisering |     |             |           |           |
| ------ | -------- | -------------------- | -------------- | ----------------- | --- | ----------- | --------- | --------- |
| David, | F. R., & | David, F. R.         | (2017).        |                   |     |             |           |           |
|        |          |                      | Strategic      | Management:       | A   | Competitive | Advantage | Approach, |
|        | Concepts | and Cases (16.       | utg.). Pearson | Education.        |     |             |           |           |
Digital Leadershop. (2024 april). Tows Matrix Analysis: Meaning, Template and Examples [Hentet 9.
|     | mai 2026]. | https://digitalleadership.com/unite-articles/tows-matrix/ |     |     |     |     |     |     |
| --- | ---------- | --------------------------------------------------------- | --- | --- | --- | --- | --- | --- |
EBSCO. (2022). Force-field analysis [Accessed: 2026-05-10]. https://www.ebsco.com/research-
starters/social-sciences-and-humanities/force-field-analysis
| Edge, J. | (2018). |     |     |     |     |     |     |     |
| -------- | ------- | --- | --- | --- | --- | --- | --- | --- |
Agile: an essential guide to Agile project management, the Kanban process and lean
(1.utg.)[heftet].CreatespaceIndependentPublishing
thinking+acomprehensiveguidetoScrum
Platform.
EPRS. (2020). The Schrems II judgment of the Court of Justice (tekn. rapp.) (Hentet 9. mai 2026).
European Precious Research Service, European Parliament. https://www.europarl.europa.eu/
RegData/etudes/ATAG/2020/652073/EPRS_ATA(2020)652073_EN.pdf
Erl, T., & Barcelo, E. (2023). Cloud Computing: Concepts, Technology, Security, and Architecture
|     | (2. utg.). | Pearson Education. |     |     |     |     |     |     |
| --- | ---------- | ------------------ | --- | --- | --- | --- | --- | --- |
European Union. (2016). Regulation (EU) 2016/679 of the European Parliament and of the Council
(General Data Protection Regulation) [Hentet 9. mai 2026]. https://eur-lex.europa.eu/eli/reg/
2016/679/oj/eng
Europris. (2020). [Oppdatert: 22. desember 2025]. https://www.europris.no/ep/miljo-
|     |     | Vår klimaprofil |     |     |     |     |     |     |
| --- | --- | --------------- | --- | --- | --- | --- | --- | --- |
barekraft/
Europris. (2024a). Annual report 2024 (årsrapport). EuroprisASA. https://s21.q4cdn.com/815767348/
files/doc_financials/2024/ar/Annual-report-2024-updated-280425.pdf
Europris. (2024b). [Lest: 20. mars 2026]. https://www.europris.
|     |     | Enklere hverdag | med Europris-appen |     |     |     |     |     |
| --- | --- | --------------- | ------------------ | --- | --- | --- | --- | --- |
no/last_ned_app
167

Europris. (2025a). (årsrapport). EuroprisASA. https://s21.q4cdn.com/815767348/
|     | Annual | report 2025 |     |     |     |
| --- | ------ | ----------- | --- | --- | --- |
files/doc_financials/2025/ar/Europris-ASA-Annual-report-2025.pdf
Europris. (2025b). Historien om Europris [Lest: 15. januar 2026]. https://www.europris.no/historie
Europris. (2025c). Q4 2025 Earnings (kvartalsrapport). EuroprisASA. https://s21.q4cdn.com/
815767348/files/doc_financials/2025/q4/Europris-ASA-Q4-2025-presentation.pdf
Europris. (2026). Europris bedrift forside [Lest: 20. mars 2026. Ingen dato/år oppgitt, derfor er år 2026
|          | lagt inn.]. https://bedrift.europris.no/ |     |     |     |         |
| -------- | ---------------------------------------- | --- | --- | --- | ------- |
| Europris | ASA. (2023).                             |     |     |     | (Intern |
Prosjektrapport: Migrering fra Movex til Infor M3 Tech 1.0 (2022-2023)
prosjektdokumentasjon) (Dokumenterer modernisering av over 200 integrasjoner og reduksjon
|     | til 8 systemtilpasninger.). | Europris | ASA. |     |     |
| --- | --------------------------- | -------- | ---- | --- | --- |
Europris-kilde.(2026).IntervjuomIT-strategiogERP-situasjonhosEuropris[Personligkommunikasjon,
|     | gjennomført | 5. februar 2026]. |     |     |     |
| --- | ----------- | ----------------- | --- | --- | --- |
Felleskjøpet Agri. (2021 juli). Infor fikk medhold i ankesaken mot Felleskjøpet [Besøkt 2026-05-14].
https://fka.felleskjopet.no/presse/pressemeldinger/infor-fikk-medhold-i-ankesaken-mot-
felleskjoepet/
| Gupta, | D., & Rahi, | R. (2023). |     |     |     |
| ------ | ----------- | ---------- | --- | --- | --- |
The Cloud Computing Journey: Design and Deploy Resilient and Secure
Multi-Cloud Systems with Practical Guidance. Birmingham, England: Packt Publishing Ltd.
| Gupta, | D. (2023). The | Cloud Computing | Journey. Packt | Publishing. |     |
| ------ | -------------- | --------------- | -------------- | ----------- | --- |
Haque, B. M. T., & Rahman, M. A. (2021). ERP Modernization Outcomes in Cloud Migration:
A Meta- Analysis of Performance and Total Cost of Ownership (TCO) Across Enterprise
Implementations. International Journal of Scientific Interdisciplinary Research, 2(2), 168–203.
https://doi.org/10.63125/vrz8hw42
| Hohpe, | G. (2020). |     |     |     | (1. utg.). |
| ------ | ---------- | --- | --- | --- | ---------- |
Cloud Strategy: A decision-based Approach to successfull Cloud Migration
LeanPub.
Hustad, E., Hammen, H., Joergensen & Ghebreselassie, M. Y. (2025). Challenges and Considerations in
Migration to Cloud Solutions: A Systematic Literature Review. Science,
Procedia Computer
|     | 256, 214–221. | https://doi.org/10.1016/j.procs.2025.02.114 |     |     |     |
| --- | ------------- | ------------------------------------------- | --- | --- | --- |
Hustad, E., Soerheller, V. U., Joergensen, E. H., & Vassilakopoulou, P. (2020). Moving enterprise
resource planning (ERP) systems to the cloud: the challenge of infrastructural embeddedness.
International Journal of Information Systems and Project Management, 8(1), 5–20. https:
//doi.org/10.12821/ijispm080101
Hustad, E., & Solli-Sæther, H. (2020). Integrating Infrastructure in Enterprise Systems: A Case
Study of Infrastructural Embeddedness. Frontiers, 22(4), 1–18. https:
|     |     |     | Information | Systems |     |
| --- | --- | --- | ----------- | ------- | --- |
//doi.org/10.1007/s10796-020-10042-w
IBM. (2025a). Containers defined. IBM. Hentet 25. mars 2026, fra https://www.ibm.com/think/topics/
containers
IBM. (2025b). What is lift and shift? IBM. Hentet 25. mars 2026, fra https://www.ibm.com/think/
topics/lift-and-shift
IBM. (2025c). IBM. Hentet 25. mars 2026, fra https://www.ibm.com/think/topics/
|     | What | is VMware? |     |     |     |
| --- | ---- | ---------- | --- | --- | --- |
vmware
Infor. (2026a). Infor M3: Infor M3 History [Lest: 15. januar 2026]. https://www.infor.com/solutions/
erp/m3
168

Infor. (2026b). MT SaaS: What’s the difference, why does it matter? [Lest: 14. januar 2026]. https:
//www.infor.com/resources/mt-saas-why-does-it-matter
Innovapte. (2019). How poor data governance killed a $5B retailer: A cautionary tale of supply chain
mismanagement [Accessed 2026-05-15]. https://innovapte.com/blog/how-poor-data-governance-
killed-a-5b-retailer/
Jaiswal, R. (2025). Cloud ERP vs. On-Premise QAD ERP: A Cost-Benefit Analysis for Mid-Sized
Manufacturers. JENRS. https://doi.org/10.55708/js0407001
Jayakumar, V. (2025). Top 7 Pitfalls to Avoid During Cloud Migration of Financial Applications.
Journal of Computer Science and Technology Studies (JCSTS), 7(5), 159–166. https://doi.org/
10.32996/jcsts.2025.7.5.21
Kalu, S. (2024). Cloud Migration, Its Risks and Opportunities: A Systematic Literature Review [Master’s
thesis]. Lappeenranta–Lahti University of Technology LUT. https://lutpub.lut.fi/bitstream/
handle/10024/168746/Masters_Thesis_Sandra_Kalu.pdf?sequence=1
Katuri, D. R. K. (2025). Choosing the right ERP deployment: Cloud ERP VS. On-premises ERP.
International Journal of Advanced Research in Engineering and Technology, 16(1), 162–175.
https://doi.org/https://doi.org/10.34218/IJARET_16_01_013
Kinnunen,M.,&Kinnunen,J.(2025).Subscriptionvs.Perpetual:AnalysisofCloudERPandTraditional
ERP Operational Impact on IS Life Cycle Costs. Proceedings of the 2025 8th International
Conference on Software Engineering and Information Management (ICSIM 2025). https://doi.
org/10.1145/3725899.3725943
Kvale, S., S. og Brinkmann. (2015). Det Kvalitative Forskningsintervju (3. utg.). Gyldendal Akademisk.
Lehmann, O. F. (2018). Mission failure at LIDL – But actually, what was the mission? PM World
Journal, 7(8). https://pmworldlibrary.net/wp-content/uploads/2018/08/pmwj73-Aug-2018-
Lehmann-Mission-Success-series-article3.pdf
McGuinness, W. (2025 januar). The Origins of the Strategy Pyramid [Web blog]. McGuinness Institute.
Hentet 13. mars 2026, fra https://www.mcguinnessinstitute.org/strategynz/the-origins-of-the-
strategy-pyramid/
Meriam Library, California State University, Chico. (2010). Evaluating Information: Applying the
CRAAP Test. Hentet 14. mars 2026, fra https://www.csuchico.edu/lins/handouts/eval_
websites.pdf
Mhaskey, S. V. (2025). Transitioning from Traditional to Cloud ERP: A Comprehensive Review.
JCEM: International Journal of Core Engineering & Management, 8(1), 112–124. https://www.
researchgate.net/publication/390520747_TRANSITIONING_FROM_TRADITIONAL_
TO_CLOUD_ERP_A_COMPREHENSIVE_REVIEW
Microsoft. (2026). Division of responsibility. Hentet 6. mai 2026, fra https://learn.microsoft.com/en-
us/azure/security/fundamentals/shared-responsibility
Mieritz, L., & Kirwin, B. (2005 desember). Defining Gartner Total Cost of Ownership (tekn. rapp.
Nr. G00131837) (Research Publication). Gartner, Inc.
Miro. (2026). What is Miro? [What is Miro? A quick product overview]. Hentet 7. februar 2026, fra
https://miro.com/what-is-miro/#what-is-miro?-a-quick-product-overview
169

| Nem, | R. (2024). |               |     |            |                   |            | [Hentet: | 2026-04-15]. |     | AWS |
| ---- | ---------- | ------------- | --- | ---------- | ----------------- | ---------- | -------- | ------------ | --- | --- |
|      |            | Understanding |     | the “7 Rs” | - Cloud Migration | Strategies |          |              |     |     |
Builder Center. https://builder.aws.com/content/2cKbgI3WsAYTiDM0J48uEMVqOVW/
understanding-the-7-rs-cloud-migration-strategies
Nishimura, H. (2022). AWS for Non-Engineers. Manning Publications.
| Osterwalder, | A., | Pigneur, | Y., | & Clark, T. | (2015).  |                   |     |         |                |     |
| ------------ | --- | -------- | --- | ----------- | -------- | ----------------- | --- | ------- | -------------- | --- |
|              |     |          |     |             | Business | Model Generation: | en  | håndbok | for nytenkere, |     |
banebrytere og opprørere [Norsk versjon, oversatt av Ane Sjøbu.]. Gyldendal akademisk.
Panorama Consulting Group. (2024). The 2024 ERP Report (tekn. rapp.) (Cloud vs. on-premises
data on pp. 9–10). Panorama Consulting Group. https://4439340.fs1.hubspotusercontent-
na1.net/hubfs/4439340/Reports/ERP%20Report/2024-erp-report-panorama-consulting-
group.pdf
Planyway. (2026). Plan projects in Trello visually [Easy-to-use Trello team calendar for better resource
planning, project management and time tracking]. Hentet 7. februar 2026, fra https://planyway.
com/trello
Porter, M. E. (2018). What is Strategy? [(Original work published 1996)]. I HBR’s 10 Must Reads
|     |             |     |            | (s. 1–24). | Harvard Business | Review | Press. | https://bibsys-uc. |     |     |
| --- | ----------- | --- | ---------- | ---------- | ---------------- | ------ | ------ | ------------------ | --- | --- |
|     | on Strategy | for | Healthcare |            |                  |        |        |                    |     |     |
primo.exlibrisgroup.com/discovery/fulldisplay?docid=cdi_proquest_ebookcentralchapters_
5180061_4_16&context=PC&vid=47BIBSYS_HIO:HIO&lang=no
RELEX Solutions. (u.å.). Case study: Europris. Hentet 7. mai 2026, fra https://www.relexsolutions.
com/resources/europris/
Rosati, P., & Lynn, T. (2020). Measuring the Business Value of Infrastructure Migration to the Cloud.
I T. Lynn mfl. (Red.), Measuring the Business Value of Cloud Computing (s. 19–37). Palgrave
|         | Macmillan.   | https://doi.org/10.1007/978-3-030-43198-3_2 |                 |               |                 |                   |     |            |     |          |
| ------- | ------------ | ------------------------------------------- | --------------- | ------------- | --------------- | ----------------- | --- | ---------- | --- | -------- |
| Scholl, | B., Swanson, |                                             | T., & Jausovec, | P. (2019).    |                 |                   |     |            |     |          |
|         |              |                                             |                 |               | Cloud Native:   | Using Containers, |     | Functions, |     | and Data |
|         | to Build     | Next-Generation                             |                 | Applications. | O’Reilly Media. |                   |     |            |     |          |
Siddiqui, N. A., Limon, G. Q., Hossain, M. S., & Mintoo, A. A. (2023). A systematic review of ERP
implementation strategies in the retail industry: Integration challenges, success factors, and
digital maturity models. American Journal of Scholarly Research and Innovation, 2(2), 135–165.
https://doi.org/10.63125/pfdm9g02
| Singh, | S. (2025 | juli). |     |     |     |     |     |     |     |     |
| ------ | -------- | ------ | --- | --- | --- | --- | --- | --- | --- | --- |
Benefits of Migration from On-Premise to Cloud Infrastructure for Large-Scale
Business [Master’s Thesis]. Metropolia University of Applied Sciences [Degree Programme:
Information Technology]. https://www.theseus.fi/handle/10024/895332
Universitetet i Oslo. (2017). sårbarhetsanalyser. Hentet 25. mars 2026, fra https://www.uio.
|     |     |     | Risiko- | og  |     |     |     |     |     |     |
| --- | --- | --- | ------- | --- | --- | --- | --- | --- | --- | --- |
no/tjenester/it/sikkerhet/lsis/7.html
Verzuh, E. (2021). The fast forward MBA in Project Management: The comprehensive, easy-to-read
handbook for beginners and pros (6. utg.) [heftet]. John Wiley & Sons, Inc.
170
