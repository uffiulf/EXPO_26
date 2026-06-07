<!-- Slide number: 1 -->

FRA TEKNISK GJELD
TIL MER TIL OVERS
Et strategisk veivalg:  Er dagens IT-løsning rigget for morgendagens varehandel?
Presentert av B26-ITK11
LINE HENRIKSEN, OLAV LILJEBERG & LUDVIG UTENG

### Notes:
[Line]

Velkommen til "Fra teknisk gjeld til mer til overs" en presentasjon om vår analyse om det strategiske veivalget Europris står ovenfor.

<!-- Slide number: 2 -->

Prosessen
Konklusjon

benchmarks
refleksjon
resultater
arbeidsmetodikk
analyser

leveranser
problemstilling
datainnsamling
avgrensninger

bakgrunn

### Notes:

Dette viser et overordnet bilde av prosessen.

Nå har vi presentert bakgrunn, avgrensning og problemstilling, og nå skal vi presentere hvordan vi gikk fra forskningsspørsmål til konklusjon

(etablere
problemstilling,
som igjen utledet
forskningsspørsmålene,
som igjen formet
leveranser,
som ledet til
analyser (rammeverket) som ga
resultater, som vi la inn i en
benchmark,
som til slutt svarte på FS1-3, og
svarer på problemstilling)

<!-- Slide number: 3 -->

Prosjektgruppen

Prosjektgruppen består av Olav M. S. Liljeberg, Ludvig V. A. Uteng,
og Line Henriksen, som fullfører bachelor informasjonssystemer og innen informatikk ved Høgskolen i Østfold.

### Notes:
[Line]

Jeg heter Line og har med meg Olav og har med Ludvig digitalt. Vi kjenner hverandre godt fra tidligere prosjekter og har jobbet godt sammen.

Vår motivasjon for hvorfor vi ønsket å jobbet med nettopp denne oppgaven kommer av felles interesse for forretningssystemer, IT-arkitektur og IT-strategi.

<!-- Slide number: 4 -->

Agenda

1

4

Oppdragsgiver
Nøkkelfunn

2

5

Oppdraget
Prosjektstyring

3

6

Konklusjonen
Refleksjon

### Notes:
[Line]

Presentasjonens agenda:

Vi vil først presentere prosjektets bakgrunn, oppdragsgiver og viktigheten av ERP-systemer, samt oppdraget og konklusjonen.

Så skal vi presentere hvordan vi kom frem til konklusjonen og tilslutt refleksjoner

<!-- Slide number: 5 -->

### Notes:
[Line]

Prosjektets oppdragsgiver er en av Norges ledende aktører innen detaljhandel; Europris.

<!-- Slide number: 6 -->

Nøkkeltall:

Driftinntekter:
14 878 millioner NOK

Ansatte:
5 443

Kundetransaksjoner:
∼ 60 millioner årlig

Lojalitetsprogram:
4,6 millioner medlemmer

Stores
383
(Europris årsrapport 2025)

### Notes:
[Line]

Her er noen nøkkeltall som viser omfanget til Europris' operasjon som gjør dem til en ledende aktør innen lavprisdetaljehandel

Totalt 383 fysiske butikker.

<!-- Slide number: 7 -->

ERP støtter operasjon

ERP-system:
Infor M3 versjon 13.4 (tech 1.0 On-premise)
Integrert med RELEX, BW via MEC
Hvor kritisk er ERP?
40, 761, 644 NOK per dag
1, 697, 239 NOK per time
28, 287 NOK per minutt
(Europris, ERP-løftet  2025; Europris årsrapport 2025)

### Notes:
[Line]

For å opprettholde operasjonen er Europris avhengig av:

Gode IT-løsninger og ERP-system

Europris drifter i dag sitt ERP-system, Infor M3 versjon 13.4 på Tech 1.0, lokalt på egne servere.

For en stor aktør som Europris, med ~60 millioner årlige kundetransaksjoner og 383 butikker i to land, er ERP-systemet kritisk:

stopper systemet i en dag mister en inntekt på xxxx
på en time xxxx
et minutt xxxx

Et overordnede oversikt av vareflyt, logistikk og innkjøp skal Olav gå nærmere inn på...

_________

Europris' strategi hviler på fire pilarer: pris, kundeopplevelse, kundevekst og ansvarlighet. Alt drevet av en kostnadsfokusert forretningsmodell.

For å realisere denne strategien, sammen med ambisjoner slik som ÖoB-turnarounden, er ERP-systemet det sentrale knutepunktet.

Dra inn viktigheten med en god IT-strategi

<!-- Slide number: 8 -->
RELEX → BW → INFOR M3 → PLUKK/LAGER → BUTIKKER

Oversikt generert med KI, 2026

### Notes:
[Olav]

Her har vi et overordnet bilde av
vareflyten, som i stor grad tilrettelegges av ERP-systemet.

Som Line nevnte på forrige slide så er konsekvensen ganske kostbar dersom vareflyten stopper opp og Europris ikke for solgt varer.

Viktigheten at et robust IT-løsning er på plass spiller en stor rolle for vareflyten.

______

Brytes ett ledd — stopper alt.
 --- Viktigheten at et robust IT-løsning er på plass spiller en stor rolle for vareflyten.

Den største konsekvensen for Europris er at vareflyten ut til butikkene stopper opp og at de ikke får solgt varer.
Et godt ERP system sørger for at dette ikke skjer og derfor er det helt avgjørende å ha en solid driftsmodell.

<!-- Slide number: 9 -->

(Europris, intervju 2025)

### Notes:
[Olav]

Dette er en løsningsskisse av Europris' ERP-system

Skissen viser et komplekst nettverk med integrasjoner som "snakker sammen" og sørger for at vareflyten er kontinuerlig.

Dagens ERP-system har sørget for at Europris har oppnådd sin ledende posisjon i lavprismarkedet.
Det vil jo tilsi at systemet har fungert bra, som reflekteres i nøkkeltallene vi akkurat viste.

... så hvorfor vurdere å endre dette med en ny løsning, når det allerede fungerer bra?

<!-- Slide number: 10 -->
Hvorfor vurdere arkitektonisk endring?

1

Kommende  End of Life

2

Tydelig uttalt vekststrategi

3

Teknisk gjeld og infrastructural embeddedness

### Notes:
[Olav]

Europris har ikke selv uttalt en konkret migreringsplan, men gjennom oppgaven vår har vi identifisert tre årsaker som peker mot et arkitekturskifte som vist på skjermen.

Dagens løsning kjører på tech 1.0
hvor systemleverandør har opplyst om kommende EOL.

Tech 1.0 er en programvareplattform hvor M3 13.4 kjører. En EOL betyr at støtte opphører fra systemleverandør, og kan ha fatale konsekvenser i vareflyten om Europris risikerer å forbli om det ville oppstå brudd mellom integrasjonene.

Og som tidligere nevnt, har Europris tydelig uttalte ambisjoner og vekststrategier. (oppkjøp ÖoB + Ledende nordisk aktør).

Dagens løsning har akkumulert teknisk gjeld og infrastructural embeddedness som skaper utfordring ved å oppdatere eller migrere.

__________________________
De vurderer derfor på sikt å løfte ERP-løsningen fra on-premise til en Cloud løsning.
Fordi:
1. Slippe Teknisk gjeld og infrastructural embeddedness.
2. Skalering
3. Konsolidering.

<!-- Slide number: 11 -->

Oppdrag

“Skape et beslutningsgrunnlag for Europris’ kommende forprosjekt, med innsikt i hvordan en cloud-migrering kan skape endringer i drift, integrasjoner, brukere, lisenser og andre sentrale deler av systemlandskapet.“

### Notes:
[Olav]

Basert på dette ønsket Europris innsikt i hvilke fordeler og ulemper som ligger i å bli værende med dagens on-prem-løsning og tilsvarende ved å flytte løsningen til cloud

En slik overgang utgjør et sentralt strategisk veivalg for Europris, men også for moderne bedrifter, både i Norge og internasjonalt.

Oppdraget begynner med en problemstilling som Line skal snakke mer om.

<!-- Slide number: 12 -->
VIL DET VÆRE HENSIKTSMESSIG FOR
EUROPRIS Å MIGRERE INFOR M3
FRA ON-PREMISE TIL CLOUD?

### Notes:
[Line]

For å løse oppdraget utarbeidet vi følgende problemstilling:
"Vil det være hensiktsmessig for Europris å løfte Infor M3 fra on-premise til Cloud?"

.. og konklusjonen vi kom frem til er ..

<!-- Slide number: 13 -->

JA!

### Notes:

JA!

Men til vår konklusjon er vi nødt til å bruke en analogi, da svaret ikke er entydig.

På overflaten ser det ut som at en migrering er hensiktigmessig, fordi dette er basert på data vi "har sett" ...

________________
dette kan kanskje brukes:

men det var visse faktorer vi ikke hadde tilganger til... f.eks detaljert tekniske informasjon som kan ha betydning på europris sitt beslutningsgrunnlag.... ettersom vi ikke hadde tilgang ble dette en naturlig avgrensings for prosjektets omfang (scope)

Prosjektet hadde en avgrensing som ikke tillot fullstendig innsikt på alle detaljene fra Europris, derfor er all vår data hentet fra overordnet intervjuer og offentlig informasjon som Europris selv har publisert.

<!-- Slide number: 14 -->

MEN..

### Notes:

...MEN under overflaten, finnes data og informasjon som vi ikke "har sett" (tilgang til)
og er derfor ikke en del av vår konklusjon.

Konklusjonen vår er med andre ord ikke basert på hele isfjellet, bare det som har vært tilgjengelig for oss.

________________
dette kan kanskje brukes:

men det var visse faktorer vi ikke hadde tilganger til... f.eks detaljert tekniske informasjon som kan ha betydning på europris sitt beslutningsgrunnlag.... ettersom vi ikke hadde tilgang ble dette en naturlig avgrensings for prosjektets omfang (scope)

Prosjektet hadde en avgrensing som ikke tillot fullstendig innsikt på alle detaljene fra Europris, derfor er all vår data hentet fra overordnet intervjuer og offentlig informasjon som Europris selv har publisert.

<!-- Slide number: 15 -->

Detaljert teknisk info
Forretningsspesifikasjoner
Detaljert økonomisk data
Juridiske forhold

### Notes:

... data som vi ikke hadde tilgjengelig ("ikke har sett") disse detaljerte data [pek på skjermen].

<!-- Slide number: 16 -->

Offentlig informasjon
Årsrapporter
Overordnet intervju

Detaljert teknisk info
Forretningsspesifikasjoner
Detaljert økonomisk data
Juridiske forhold

### Notes:

... data som vi har basert rapport og konklusjonen på ("ikke har sett")

<!-- Slide number: 17 -->
LEVERANSER
RAMMEVERK

Driftmodellanalyse

DRIFTGAP

SWOT

TOWS

Migrasjonsrisikoanalyse

7R’s

RISIKOMATRISE

Strategianalyse

BMC

STRATEGY PYRAMID

Kostnadsfaktoranalyse

KOSTGAP

KVALITATIV UNDERSØKELSE

Benchmark

VEKTET SCOREBOARD

### Notes:

.. og for utføre oppdraget utarbeidet vi spesifikke leveranser tilknyttet hvert forkskningsspørsmål.

[pek på skjermen - leveranser]

For å få omsatt leveransene til resultater, etablerte vi et "rammeverk" av følgende analyse-metoder.

 [pek på skjermen - rammeverk]

Hver FS får sin egen benchmark for å tydeliggjøre resultatene.

___________
Rammeverket er produktet vi skal selge, or nah?

<!-- Slide number: 18 -->
LEVERANSER

Driftmodellanalyse

Migrasjonsrisikoanalyse

Strategianalyse

Kostnadsfaktoranalyse
RAMMEVERK

SWOT

STRATEGY PYRAMID

KVALITATIV UNDERSØKELSE

TOWS

7R’s

KOSTGAP

DRIFTGAP

BMC

RISIKOMATRISE

Benchmark

VEKTET SCOREBOARD

### Notes:

.. og for utføre oppdraget utarbeidet vi spesifikke leveranser tilknyttet hvert forkskningsspørsmål.

[pek på skjermen - leveranser]

For å få omsatt leveransene til resultater, etablerte vi et "rammeverk" av følgende analyse-metoder.

 [pek på skjermen - rammeverk]

Hver FS får sin egen benchmark for å tydeliggjøre resultatene.

___________
Rammeverket er produktet vi skal selge, or nah?

<!-- Slide number: 19 -->

Nøkkelfunn

Prosjektets viktigste nøkkelfunn fra prosjektets forskningsspørsmål

### Notes:
[Olav]

La oss se på funnene som avgjorde konklusjonen, som vi tidligere påpekte er toppen av isfjellet

<!-- Slide number: 20 -->
Hva er de viktige funnene vi har gjort?
Eks på funn å ha med til FS1:
TOWS - fordi det kobler makro til EP
Fallgruver med prislapper - konsekvensen når det går skikkelig galt (LIDL, target, felleskjøpet)
GAP: integrasjonsgapet MEC ⟶ ION (ha med 3 andre i backup til Q&A)
7R - hvilken strategi som passer best og hvorfor
Hva betyr disse funn for europris? Hva er verdien?

### Notes:

En migrering truer hovedsakelig daglig drift på kort sikt
men gevinstene realisers over tid.

<!-- Slide number: 21 -->

FS1

Med dagens eksisterende løsning, hva er trusselfaktorer og potensielle gevinster med å migrere On-Premise til Cloud?

### Notes:
[Olav]

En migrering truer hovedsakelig daglig drift på kort sikt, men gevinstene realisers over tid.

Funnene viser et overordnet bilde, fordi resultatene er preget av mangel på detaljert teknisk data.

Full innsikt over bedriftens tekniske landskap ville nøyaktige svar, men igjen ville krevd mer ressurser og tid enn prosjektet hadde til rådighet.

(Forslag til ekstra punkt om hvordan metodene våre påvirket resultatet: Feks om MEC visste vi at den måtteskrives om til ION, men ikke hvor omfattende. Og Risikovurderingen er kvalitative, ikke datadrevne)

__________

Skala: 1 til 10

Vekt:
3 = kritisk
2 = viktig
1 = mindre viktig

for FS1 kan vi se..... blablabla

<!-- Slide number: 22 -->
Hva er de viktige funnene vi har gjort?
Eks på funn å ha med til FS2:
(EP gjør det bra for å komme dit de vil idag, men de vil ekspandere og da passer cloud bedre)
Kostnadsposisjon fungerer (idag) ekspansasjon (imorgen)
trade offs –> funn: databrick, felles innkjøp (idag) konsolidering over grenser (imorgen)
Fit: innkjøp⟶ pris ⟶ lojalitet (idag) sentralisert styring+standardisert (imorgen)
Hva betyr disse funn for europris? Hva er verdien?
On-premise sikret dagens posisjon. Cloud muliggjør morgendagens ambisjoner.

### Notes:

<!-- Slide number: 23 -->

FS2

I hvilken grad støtter en cloud-migrering Europris' IT- og forretningsstrategi?

### Notes:
[Olav]

Strategianalysen viser at en migrering i stor grad vil forsterke og støtte Europris’ forretnings-
strategi.

Dagens løsningen har sikret bedriftens posisjon i det norske lavprismarkedet idag, men med ambisjoner om grensekryssende ekspansjon og konsolidering tilbyr cloud det som kreves,
forutsatt at bedriften er forberedt på et organisatorisk skifte parallelt med det tekniske.

Analysen kun har vurdert forretningsstrategien på et dokumentert grunnlag, da det ikke er funnet en formell
IT-strategi hos Europris.
Resultatene er derfor basert på våre tolkninger av kildene, ikke interne data.
Dette begrenser besvarelsen, men svekker ikke den samlede vurderingen.

<!-- Slide number: 24 -->
Hva er de viktige funnene vi har gjort?
Eks på funn å ha med til FS3:
vise graden av kostnadsendring i en graf
Andre funn
Skjulte kostnader funn:
Planleggingsfeil:
Tre scenarioer fra s.119:
A: Oppgrader Tech 2.0 (~1M).
B: Full cloud-migrering (betydelig byttekostnad, men varig).
C: Utsett (risikabelt — akkumulerer usynlige kostnader).
Hva betyr disse funn for europris? Hva er verdien?
kostnadskommernotatghjmhvgljvkhvk

<!-- Slide number: 25 -->

![](Picture2.jpg)

<!-- Slide number: 26 -->

FS3

Hvilke kostnadsfaktorer påvirkes ved en migrering fra on-premise til Cloud?

### Notes:
[Olav]

Resultatet viser at kostnadsbildet endres i ulik grad:
- Størst endring vises i forhåndsinvesteringer, drift/vedlikehold og skalerbarhet
- minst endring i compliance og opplæringskosntader.

Overordnet vil en migrering endre kostnadsbildet fra "eierskap til leierskap".
og vi vurderer at en migrering kan medføre betydelig kostnad ved ombygging av nåværende løsning

Langsiktig gevinst oppnås ved
Streng kostnadskontroll og bevisst forhold til skjulte kostnader.

Uten interne budsjett- og regnskapstall er alle funn "retningsangivelser" som ikke sier noe om hvor mye billigere den ene driftmodellen er vs den andre.
Våre funn er også hentet fra litteratursøk - ikke Europris, så vi vet ikke hvilke kostnadsfaktorer som gjelder deres situasjon.

<!-- Slide number: 27 -->
DE PEKER I SAMME RETNING

ON-PREMISE
CLOUD

FS1
125

97

FS2
69

96

FS3
71

131

### Notes:
[Olav]

Oppsummert ser vi at hver benchmark peker mot at "Ja cloud-migrering, er hensiktsmessig for Europris"..
..MEN metodene våre kan ha påvirket resultatet, som eksempelvis:

Med kun offentlige data, ingen regnskapstall:
- FS3 ble en kvalitativ analyse — vi vet retningen, men ikke prisene

Ingen formell IT-strategi:
- FS2 konkluderer på utledede intensjoner, ikke dokumenterte

<!-- Slide number: 28 -->

Prosjektstyring & samarbeid

Prosjektstyringen formet ikke bare arbeidsformen, den formet også funnene.

### Notes:
[Ludvig]

.. og hvordan arbeidet vi med leveransene for å produsere resultater?

Dette er den arbeidsmetodikken vi har implementert for å holde prosjektet i gang..

<!-- Slide number: 29 -->

Østfold

Japan

### Notes:
[Ludvig]

Prosjektgruppen har operert som et distribuert team gjennom hele perioden, der en i gruppen har konsekvent deltatt digitalt fra utveksling.

Denne gruppeinndeling påvirket hvordan vi jobbet og resultatene våre..

<!-- Slide number: 30 -->
samhandlingsverktøy
Scrum
Kvalitetssikring

### Notes:
[Ludvig]

Spesielt viktig med en slik gruppedistribusjon var behovet for gode sanntidsverktøy.

Samhandlingsverktøyene har bidratt til at alle i gruppen på tvers av tidssoner var oppdatert og hadde korrekt informasjon tilgjengelig, spesielt pga sine sanntidsfunksjoner.
Det har påvirket prosjektet på en positiv måte fordi det bidro til progressjon og at "ingen henger etter".
Et negativ påvirkning har vært i de tilfeller der verktøyene har hatt "tekniske hick ups", som har ført til brått avsluttede møter.

Vi brukte Scrum for iterative leveranser og løpende samhandling med Europris og veileder, særlig tidlig for scope-avklaring, med tydelig rollefordeling i teamet og enkle verktøy tilpasset distribuert arbeid.

Vi har operert med en todelt kvalitetssikring:
1. Prisma (neste slide)
2. Gjennomgruppemøter, i dialog med oppdragsgiver og veileder.
En kontinuerlig sjekk bidro til at det ble mindre omskrivinger o.l. men har tatt betydelig mye tid og ressurser fordi .... (neste slide)

____________

Sanntidsoppdateringer sørget for at alle i teamet på tvers av tidssoner var oppdatert og hadde korrekt informasjon tilgjengelig.

Overleaf ga kontinuerlig tilgang og samtidsskriving, som sikret løpende kvalitetssikring på tvers av tidssoner.
Tekniske utfordringer oppstod, men påvirket ikke den overordnede fremdriften.

Vi brukte Scrum for iterative leveranser og løpende samhandling med Europris og veileder, særlig tidlig for scope-avklaring, med tydelig rollefordeling i teamet og enkle verktøy tilpasset distribuert arbeid.

I retrospektiv ser vi hvor avgjørende dette har vært for prosjektets fremdrift, og for kvaliteten på sluttresultatet.

<!-- Slide number: 31 -->
Forskningsmetodikk

PRISMA ScR
craap
intervju
Scoping Review
Systematisk datainnsamling
Currency
Relevance
Authority
Accuracy
Purpose
Semi strukturert
Intern bedriftperspektiv
Ekstern bransjeekspertise

### Notes:
[Ludvig]

.. og vi har benyttet følgende forskningsmetodikk:

PRISMA
PCC
CRAAP
INTERVJU

[Ludvig]

vår forskningsmetodikk baserte seg på følgende hovedpillarer som vist her

PRISMA SCR er et omfattende rammeverk for innsamling og validering av data, ved bruk av dette rammeverket ble oppgaven styrket betydelig ved at all data som ble samlet inn kunne bli sporet og rapporten reprodusert. bruk av en slik fremgang ga også betydelig mer arbeid enn andre metoder, eksempelvis IMRAD.

vi tok også i bruk CRAAP rammeverket for kildevurdering. ved bruk at dette kunne vi med sikkerhet stole på at alle kilder brukt i oppgaven var inkludert forsvarlig.

vi tok også i bruk intervjuer for å kunne hente inn primærdata, og konfidensiell data for et mer klart bilde av industrirealiteten

INTERVJU (bare forslag:
Sammen med PRISMA-ScR
utførte vi semi-strukturert intervjuer

som samlet utgjør en triangulering.

Semi-strukturert intervjuform
passet godt til
prosjektets behov, da intervjuene er avgrenset til konkrete temaer knyttet til problemstillingen, samtidig som informantene gis mulighet til å utdype sine svar.)

Ekspertintervjuet ga én bransjestemme — flere kilder kunne nyansert bildet.

<!-- Slide number: 32 -->

PRISMA ScR
datainnsamling
Intern
bedriftperspektiv
Ekstern
bransjeekspertise

### Notes:

<!-- Slide number: 33 -->

Refleksjon

Våre refleksjoner, begrensninger og kritikk

### Notes:
[Olav]

Nå et kritisk blikk på eget arbeid: hva var vi gode på, hva kunne vi gjort bedre, og hva er oppgavens verdi?

<!-- Slide number: 34 -->
svakheter
styrker

Utilgjengelig detaljert data
Ingen IT-strategi identifisert
Metodisk Triangulering
Makro/Case
IT-strategi må tolkes fra
offentlige dokumenter
Bransjerelevant ekspertintervju
gir bransjerelevant tyngde
Praktisk gjenbrukbart
rammeverk
Kun ett ekspertintervju

### Notes:
[Olav]

Svakheter (Begrensninger):
Fravær av interne data,
- Økonomisk vurdering er kvalitativ, ikke kvantitativ

- Ingen formell IT-strategi hos Europris: strategiske IT-intensjoner må tolkes fra offentlige kilder. Dette vurderes som en svakhet kun fordi det besvarer halve FS2.

- Kun ett ekspertintervju gir ensidig syn og kan farges av personens preferanser.

Styrker:
- Triangulering og Todelt Makro/Case-struktur gir et sterkere grunnlag:
med et slikt skille unngår oppgaven at interne utfordringer farger den generelle teknologivurderingen.

- Ekspertintervju tilfører bransjerelevant stemme om det norske markedet, som vi fant overasskende lite informasjon om

- Rammeverket vi har satt sammen kan gjenbrukes av sammenlignbare bedrifter

<!-- Slide number: 35 -->
HVa Vi kunne gjort Annerledes?

Flere intervjukilder

Flere prosjektrisikovurderinger

Raskere scope-avklaring

### Notes:
[Olav]

Hva ville vi gjort annerledes:
- Flere intervjukilder:
Vi kunne begynt arbeidet med intervjuer på et mye tidligere tidspunkt, slik at vi kunne forsterket med flere intervjukilder.
På slik måte kunne funnene i større grad kunne blitt sjekket opp mot andres erfaringer, ikke bare én og gitt et mer nyansert bilde.

- En siste prosjektrisikovurdering: En tredje supplerende runde mot slutten av prosessen kunne ha fanget opp nye risikoer knyttet til den avsluttende syntesen, som for eksempel tidsestimering

- scope avklaring:
Vi brukte mye tid på scope-avklaring med Europris i starten. Det var nødvendig for å lande riktig nivå — en High Level Assessment — men en raskere avklaring kunne frigjort tid til dybdeanalyser.»

<!-- Slide number: 36 -->
OPPGAVENS VERDI

Europris
Markedet
For oss
Et strukturert beslutningsgrunnlag
Gjør grovarbeidet
Kan gjenbrukes ved fremtidige teknologivalg
Overføringsverdi til lignende bedrifter
Tematikk gjelder alle store bedrifter som vurderer ERP-migrering
Rammeverket kan benyttes av andre aktører
Lærdom og innsikt om et aktuelt tema innen IT

### Notes:
[Olav]

(under arbeid)

oppgavens verdi

For Europris:
Et strukturert beslutningsgrunnlag for kommende forprosjekt, som er gjenbrukbart ved fremtidige teknologivalg.
Sparte konsulentkostnader ved at "grovjobben" er gjort.

For markedet:
Overføringsverdi - funn har relevans for lignende retail-bedrifter, fordi
Makro-vurderinger (kostnadsdrivere og strukturelle utfordringer feks) er "generelle"

Infrastructural embeddedness, clean-core og CAPEX til OPEX er universale tilknyttet ERP-migrering
Rammeverket kan gjenbrukes

For oss:
Læringskurven var bratt, særlig på det tekniske området, men den tidlige investeringen i felles forståelse
lønte seg senere i form av bedre teknisk forståelse og et felles språk i gruppen.
Vi  ønsker
også å belyse at samarbeidet med oppdragsgiver også har bidratt til lærdom og innsikt som har vært
både gunstig for oppgaven, og for oss

Vi har vært heldig og fått god oppfølging fra oppdragsgiveren vår, og er svært fornøyd med hvor imøtekommende arbeidsgiver har vært.

<!-- Slide number: 37 -->

TAKK FOR OSS!

### Notes:
[Olav]

(under arbeid)

Takk for oss!