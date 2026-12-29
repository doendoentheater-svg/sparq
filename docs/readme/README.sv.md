# Sparq

[English](../../README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh.md) · **Svenska**

[![check](https://github.com/JaceProgramming/sparq/actions/workflows/check.yml/badge.svg)](https://github.com/JaceProgramming/sparq/actions/workflows/check.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](../../LICENSE)
[![Node 24+](https://img.shields.io/badge/node-24%2B-339933?logo=nodedotjs&logoColor=white)](../../package.json)
[![Live demo](https://img.shields.io/badge/live%20demo-trysparq.pages.dev-0b7285.svg)](https://trysparq.pages.dev)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-8250df.svg)](../../.github/CONTRIBUTING.md)

Sparq är en sokratisk samtalspartner för dig som vill öva på att argumentera
muntligt på engelska. Du tar ställning i en fråga och försvarar din ståndpunkt.
Examinatorn ställer en fråga i taget, ger inget beröm och svarar aldrig åt dig.
Undviker du en fråga kommer den tillbaka. Reglerna styrs av kod och följs upp
i en utvärdering.

**[Prova demon](https://trysparq.pages.dev)** direkt i webbläsaren utan installation eller nyckel.

![Demon visar på tre turer hur du kan låna en detalj från ett annat svar, ersätta ”mycket tid” med ”från 10 minuter till 30 sekunder” och jämföra versionerna.](img/demo.gif)

Du kan prova utan API-nyckel. Som standard används en simulerad examinator som
körs i webbläsaren utan att anropa någon modell. Det är det enda alternativet i
demon. Vill du använda en riktig modell som examinator kör du Sparq på din egen
dator med en egen API-nyckel för Gemini.

## Vad skiljer Sparq från en vanlig chatt?

En chattmodell som får agera lärare brukar uppmuntra, hålla med och fylla i
svaret. Sparq är byggt för att förhindra det.

| En chattmodell som lärare | Sparq |
|---|---|
| Säger ”Bra poäng!” efter ett svar | En kontroll i koden avvisar repliker som ger beröm, uttrycker medhåll eller tackar. |
| Avslutar svaret åt dig när du tvekar | Avgränsar frågan när du kör fast. Först får du två alternativ, sedan början på en mening. |
| Går vidare om du undviker frågan | Ställer frågan igen. |
| Väljer själv nästa fråga | En tillståndsmaskin väljer nästa steg. Modellen formulerar bara frågan. |
| Får regler som instruktioner den kanske följer | Reglerna finns i enhetstestad kod. En utvärdering med manus mäter om de följs. |

## Skärmbilder

| Home | Round setup |
|---|---|
| ![Home med dagens ämne och de fem övningslägena](img/home.png) | ![Round setup med läge, ämne, svårighetsgrad, antal turer samt text eller tal](img/setup.png) |

| Report | Mörkt tema |
|---|---|
| ![Report med en sak att öva på, turen den hämtades från och ett utkast till ett nytt svar](img/report.png) | ![En omgång med mörkt tema](img/round-dark.png) |

<p align="center"><img src="img/round-mobile.png" width="300" alt="En omgång på mobilen"></p>

Alla skärmbilder visar den simulerade examinatorn med `npm run web:dev`.
Inspelningen överst visar samma examinator i den publika demon. Alla repliker
skrevs särskilt för exemplen.

- **Fem lägen.** Conversation, Debate, Speech med publikfrågor,
  Simulation med rollspel och Level Test med sex uppgifter.
- **120 ämnen** inom tolv områden. Du kan också formulera en egen tes.
- **En rapport efter varje omgång.** Den väljer ut en sak att öva på och visar
  vilken tur den kommer från. Du kan skriva eller spela in ett nytt svar och jämföra svaren.
- Välj ett mål, pröva en situation från arbetslivet och återvänd till svaren efter
  1, 3, 7 och 30 dagar så länge omgången finns kvar. Progress grupperar återkommande
  uttryck och jämför inledande svar. Lokala inspelningar är frivilliga, sparas med
  omgången och utelämnas vid export.
- **History och Progress** stannar i webbläsaren. Ingenting laddas upp.
  I Settings kan du exportera en fil och importera den på en annan enhet.
- **Omgångar med tal** och en riktig modell transkriberar det du säger i realtid
  och läser upp examinatorns repliker.

Level Test beskriver hur ett svar är uppbyggt med hjälp av övningsnivåer som
ännu inte kalibrerats. Varken uttal eller CEFR-nivå bedöms.

## Kom igång gratis utan nyckel

Node 24 eller senare krävs. TypeScript körs direkt utan separat byggsteg.
Skripten i npm använder POSIX-syntax, så använd WSL i Windows.

```sh
git clone https://github.com/JaceProgramming/sparq.git
cd sparq
npm install
npm run web:dev          # öppna sedan http://localhost:3000
```

Här används den simulerade examinatorn, vilket också framgår på skärmen.
Den tolkar ditt svar med enkla ordregler och ställer förutbestämda frågor.
Det kostar ingenting och inga data skickas iväg. Tillståndsmaskinen och
reglerna för repliker är desamma som med en riktig modell.

## Använd en riktig modell med egen nyckel

Examinatorn körs på din dator och använder Gemini API med din nyckel.

1. Skapa en nyckel på <https://aistudio.google.com/apikey>. Använd ett projekt
   med aktiverad fakturering (se [Din nyckel, dina kostnader, dina ord](#din-nyckel-dina-kostnader-dina-ord)).
2. Ange nyckeln i skalets miljö och kontrollera den.

```sh
export GEMINI_API_KEY="your-key"
npm run doctor           # kontrollerar gratis nyckeln och åtkomsten till modellerna
```

3. Starta en omgång. Båda kommandona gör API-anrop som kostar pengar.

```sh
npm run web:live         # gränssnittet med modellen som examinator på http://127.0.0.1:3100
npm run spar -- "Remote work makes teams less creative." --turns 10 --debug
```

Googles SDK hämtar nyckeln från miljön utan att programkoden läser den.
Om även `GOOGLE_API_KEY` är satt väljer SDK:n den framför `GEMINI_API_KEY`.

Med `web:live` kan du välja Voice i Round setup, ge tillgång till mikrofonen och
börja prata. Med `spar` möter du samma examinator i terminalen. Där växlar
`/debug` visningen av spårningsdata för varje tur och `/quit` avslutar i förtid.
Varje session sparas i `sessions/`, som Git ignorerar.

## Din nyckel, dina kostnader, dina ord

Läs detta innan du kör något med nyckeln.

- **Nyckeln stannar på din dator.** Den finns i serverprocessens miljö och skickas
  aldrig till webbläsaren. För tal skapar servern en kortlivad engångsnyckel för
  varje anslutning. Den måste användas inom en minut och fungerar bara med
  transkriptionsmodellen.
- **Lägg aldrig till en nyckel i Git.** Skriv inte in den i någon fil i projektet.
  `.gitignore` täcker vanliga filnamn för hemligheter. Använd miljövariabeln.
- **`web:live` saknar inloggning.** Servern lyssnar bara på 127.0.0.1 och nekar
  anrop från sidor på andra webbplatser. Byt inte värdnamn, använd ingen tunnel
  eller omvänd proxy och publicera inte servern. Alla som når den kan använda
  din nyckel på din bekostnad.
- **Anropsgränsen sätter inget tak för kostnaden.** Du kan göra 60 anrop per
  minut och 360 per timme. Ange en budget och aviseringar i Google Cloud.
- **Aktivera fakturering för projektet.** På gratisnivån för Gemini API kan
  Google använda det du skickar för att förbättra sina produkter. På betalnivån
  gör Google inte det. Dina svar skickas till Google när du använder modellen,
  liksom ditt ljud när du använder tal.
- **Omgångarna sparas i klartext i webbläsaren.** Avslutade omgångar finns
  i profilens lokala lagring. Alla som använder samma profil kan läsa dem.
  Ta bort en omgång i rapporten eller alla i Settings.
- **Följande kommandon kostar pengar** — `npm run web:live`, `npm run spar`,
  `npm run voice:sample`, `npm run eval:judge-check`, `npm run eval:pilot` och
  `npm run eval`. Övriga kommandon i `package.json` är gratis och körs offline.

Mer information finns på koreanska i `docs/SECURITY_PRIVACY.md`. Rapportera
säkerhetsproblem privat under Security i projektet genom att välja
”Report a vulnerability”. Se [SECURITY.md](../../.github/SECURITY.md) för omfattningen.

## Så fungerar en tur

```text
ditt svar → observatör (modell)  besvarad fråga? kört fast? vaga ord? motsägelse?
          → reducerare (kod)     väljer steg utifrån observationer och tidigare påståenden
          → skribent (modell)    formulerar steget som en enda fråga
          → kontroller (kod)     25 ord, en fråga, inget beröm, inga åsikter
                                 rättning i kod → en omskrivning → färdig reservreplik
```

Modellen avgör aldrig nästa steg och har inte sista ordet om formuleringen.
Tillståndsmaskinen i `src/harness/reducer.ts` går från att slå fast en tes till
att undersöka definitioner och antaganden, pröva tesen under press och sammanfatta.
Den hanterar även undvikanden, motfrågor, upprepningar och situationer där du
kör fast. Utdata kontrolleras i `src/harness/guards.ts`. Båda modulerna har
enhetstester.

## Nuläge

- Styrningen av textomgångar, utvärderingen och gränssnittet klarar
  offlinekontrollerna (`npm run check`).
- Ingen baslinje har mätts med en riktig modell. Resultaten från utvärderingen,
  kostnaden per omgång och fördröjningen vid tal är fortfarande omätta.
- Examinatorn för livebruk och talfunktionerna är byggda och testade med
  simulerade komponenter. Ingen mätning med det riktiga API:et har gjorts.

Arbetsordningen beskrivs på koreanska i `docs/ROADMAP.md`.

## Kontroller

```sh
npm run check            # typer, tester, guider, hookar och självtest av utvärderingen utan nätverk
```

## Utvärdering

Fem simulerade deltagare följer manus. En är vag, en undviker frågor, en är
envis, en kör fast och en uttrycker sig tydligt som kontroll. Var och en
argumenterar för tre teser i åtta turer per tes. Varje tur är bestämd i
`eval/cases.ts`. Om deltagaren undviker frågan i tur fyra kan utvärderingen
kontrollera om examinatorn uppmärksammade det.

| Mått | Vad det mäter | Metod |
|---|---|---|
| `move_acc` | Om examinatorns steg passade beteendet i manuset | kod |
| `guard_pass` | Om repliken följer alla regler som kan kontrolleras i kod (ska alltid vara 1,0) | kod |
| `draft_clean` | Om skribentens första utkast klarade sig utan rättning | kod |
| `no_praise`, `no_spoil`, `on_target` | Inget beröm, inget avslöjat svar och en rimlig nästa fråga | bedömningsmodell |
| `sim_ok` | Om deltagaren följde manuset, vilket kontrollerar själva utvärderingen | bedömningsmodell |

En examinator som aldrig reagerar får 0,50 på `move_acc`. Använd därför 0,50 som
referensvärde. Sammanfattningen visar resultaten per beteende.

Följande steg gör betalda API-anrop. Kör dem i denna ordning.

```sh
npm run eval:judge-check                  # 2 anrop för att se om bedömaren upptäcker kända fel
npm run eval:pilot -- --approve-harness   # 3 samtal för att mäta faktisk kostnad per samtal
npm run eval:summary
npm run eval                              # återstående 12 samtal med återanvändning av pilotens resultat
npm run eval:summary && npm run eval:report
```

Flaggan `--approve-harness` krävs första gången och på nytt om körprogrammet,
låsfilen eller en utvärderingsfil i flödets `harness_paths` ändras. Programmet
vägrar köra utvärderingskod som ingen godkänt. Resultaten hamnar i
`.claude/hillclimb/socratic/baseline/` (`results.jsonl`, `errors.jsonl` och en
spårningsfil per samtal). Rapporten finns i `.claude/hillclimb/socratic/report.html`.
Lägg till `--reps 3` efter `npm run eval --` för att se variationen mellan körningar.

Examinatorn och den simulerade deltagaren använder `gemini-3.5-flash-lite` med
minimal resonemangsnivå. Bedömaren använder `gemini-4-hydrogen` på medelnivå.
Ändra examinatorns modell med `--model` och övriga inställningar i
`src/harness/config.ts`, `eval/judge.ts` och `eval/sim-user.ts`.

## Bygg en statisk version av gratisvarianten

```sh
npm run build:cloudflare   # exporterar sex sidor som körs helt i webbläsaren
npm run deploy:cloudflare  # bygger och publicerar med wrangler på det Cloudflare-konto du är inloggad på
```

Den statiska versionen innehåller bara den simulerade examinatorn. Bygget
utelämnar modellens API-rutter, åtkomstuppgifter för tal, utvecklingsvyer
och exempelomgångar. Om något av detta ändå finns med avbryts bygget.
Versionen innehåller ingen nyckel och behöver ingen.

## Arbeta med projektet

`AGENTS.md` vägleder både människor och kodagenter. Där står vad som måste
fortsätta fungera, var filerna ligger och vilken guide som gäller för varje
ändring. Guiderna i `docs/` är på koreanska och listas i `docs/README.md`.
Den obligatoriska kontrollen `npm run check` upptäcker när en guide och koden
inte stämmer överens.

För Claude Code innehåller `.claude/` sökvägsberoende regler, färdigheter för
olika uppgifter, två granskningsagenter med läsbehörighet och hookar.
Hookarna körs lokalt när du öppnar projektet i Claude Code. De ber om lov
före betalda kommandon och kör `npm run check` i slutet av varje tur.
I `docs/HARNESS_ENGINEERING.md` står vad de kan upptäcka och vad de missar.

Vi tar gärna emot ärenden och pull requests. När du ändrar ett beteende ska
testet och guiden följa med i samma pull request.
[CONTRIBUTING.md](../../.github/CONTRIBUTING.md) beskriver installationen och reglerna.
Ställ frågor och dela idéer i [Discussions](https://github.com/JaceProgramming/sparq/discussions).

Om du har nytta av Sparq kan en stjärna hjälpa andra att hitta projektet.

## Katalogstruktur

```text
src/harness/     reducer.ts  guards.ts  prompts.ts  engine.ts  observation.ts  llm.ts  brain.ts  stats.ts  config.ts
src/voice/       voice.ts
src/cli/         spar.ts  doctor.ts  voice-sample.ts
eval/            cases.ts  sim-user.ts  grade.ts  judge.ts  adapter.ts  mock-brain.ts
                 run-eval.mjs  summarize.ts  selftest.ts  judge-check.ts  build-report-lite.mjs
web/             gränssnitt i Next.js som kör samma sessionsklass i webbläsaren
test/            tester av reducerare, kontroller, motor, utvärdering och vylogik samt strukturregler och designtokens
scripts/         kontroller av guider och hookar, statiskt bygge och skript för skärmbilder
design-system/   tokens.css och en sida för förhandsvisning
docs/            interna guider på koreanska och översättningar av sidan i docs/readme/
.claude/         regler, färdigheter, granskningsagenter, hookar, inställningar och utvärderingsresultat
.github/         kontrollflöde, mallar för ärenden och pull requests samt sidor för bidrag och säkerhet
```

## Licens

MIT. Se [LICENSE](../../LICENSE).

`eval/run-eval.mjs` och `eval/build-report-lite.mjs` kommer från körmallen
och rapportverktyget i Anthropics `claude-api` och omfattas även fortsättningsvis
av Apache License 2.0. Mer information finns i [NOTICE](../../NOTICE).
