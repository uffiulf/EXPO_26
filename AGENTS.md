# AGENTS.md — BA-presentasjoner (B26-ITK11)

Dette repoet er en samling presentasjonsressurser for bacheloroppgaven B26-ITK11.
Det er **ikke** et programvareprosjekt (ingen package.json, bygg, tester, linters, CI, eller kode).

## Hva dette repoet inneholder

| Sti | Innhold |
|---|---|
| `01-administrasjon/bakgrunn.md` | Admin-info: gruppe, skole, oppdragsgiver, problemstilling |
| `02-kilde/BA26-IKT11.md` | Full bachelorrapport (tekst) |
| `02-kilde/BA26-IKT11.pdf` | Rapport i PDF |
| `02-kilde/EXPO-11-juni-2026.pptx` | PowerPoint-presentasjon |
| `02-kilde/EXPO-11-juni-2026.md` | Markdown-utskrift av PPTX med notater |
| `02-kilde/CAG.md` | Kortversjon: problemstilling, funn, anbefalinger |
| `03-instruks/instruks.md` | Presentasjonsrammer (20 min, backup-krav, etc.) |
| `03-instruks/struktur.md` | Foreslått disposisjon (pyramideprinsippet) |
| `05-forslag-fra-agent/presentasjonstips.md` | AI-genererte forbedringsforslag til slides |

## Sentrale fakta for agenter

- **Presentasjon 11. juni 2026, maks 20 minutter** — strengt kontrollert.
- **3 foredragsholdere** — Line, Olav-Marius, Ludvig.
- **Pyramideprinsippet**: konklusjon presenteres tidlig (slide 12), deretter bevisføring.
- **Hovedkilden** for alt innhold er `02-kilde/BA26-IKT11.md`. CAG.md er et sammendrag.
- `EXPO-11-juni-2026.md` inneholder talenotater (under "### Notes:") pr. slide.
- `.pptx` er binær — bruk `EXPO-11-juni-2026.md` som kilde for slideinnhold og manusforslag.
- `04-skills/` er tomt — ignorer.

## Arkitektur og kontekst

- **Problemstilling:** "Vil det være hensiktsmessig for Europris å migrere Infor M3 fra on-premise til cloud?"
- **3 forskningsspørsmål:** Teknisk/risiko (FS1), strategisk (FS2), økonomisk (FS3).
- **Konklusjon:** Cloud-migrering er hensiktsmessig og strategisk nødvendig (alle tre benchmarks peker cloud).
- **Metode:** PRISMA-ScR, PCC, CRAAP, semistrukturerte intervju, triangulering.
- **Begrensning:** Ingen detaljert teknisk/økonomisk data — kun offentlige kilder og overordnede intervju.
- **Slides 17–21 kan sløyfes** (markert i notater).
