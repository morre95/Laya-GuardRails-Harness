# Handover: Laya weight-space, efter WS-06/07

Uppdaterad 2026-11-09. Läs denna fil först vid återupptagning och kontrollera
sedan aktuell Git-status och budgetlogg; uppgifterna nedan är en ögonblicksbild.

## Uppdrag och nuläge

Experimentet jämför B (låst bas), D (vanlig finjustering), W (direkt
viktredigering av B) och DW (direkt viktredigering av D). Första felområdet är
överskrivning av befintligt arbete. Användaren bad senast att genomföra WS-06
och WS-07 och därefter spara denna handover för senare fortsättning.

- WS-01–WS-03 och WS-05–WS-07 är klara enligt dokumenterad evidens.
- WS-04:s utvecklingspartitioner är klara. Verkligt sluttest och åtkomstisolering
  återstår; noll verkliga sluttestfall har samlats in.
- WS-08–WS-12 är inte genomförda. Ingen riktad W/DW-kandidat finns.
- Kontrollpunkt B:s verktygsdel är klar. Punkten som även kräver otillgängliga
  testdata är fortfarande öppen. Fortsättning utan isolering får bara beskrivas
  som ett **öppet utvecklingsförsök**, enligt specifikationens uttryckliga undantag.
- Ingen kandidat har aktiverats och ingen produktionspolicy har ändrats.

Git vid handover: `main`, HEAD `570733a`; arbetskopian var ren före denna
dokumentationsändring. Implementationen gjordes ursprungligen på
`feat/laya-weight-space-tools`; aktuell branch ska läsas från Git.

| Commit | Innehåll |
|---|---|
| `570733a` | Budget, prober, gemensam GPU-smoke, dokumentation och taskstatus |
| `60f907d` | Exakta reversibla viktpatchar och tester |
| `c79cf6c` | WS-05 B/D-träning och parade regressioner |

## Läsordning och kod

1. [todo.md](todo.md): taskstatus, beroenden och verifiering.
2. [weight-space-spec.md](weight-space-spec.md): experimentkontrakt, datagränser,
   sökbudget och säkerhetsgräns. Ändra inte kriterier efter resultat.
3. [README](../../experiments/laya_weight_space/README.md): verktygsgränssnitt och kommandon.
4. [weight-space-results.md](weight-space-results.md): WS-05:s faktiska modellresultat.

Verktygen ligger under `experiments/laya_weight_space/`:

- `budget.py`: persistent, låst och hashförseglad bokföring. Reservation sker
  före inferens; fel återbetalas inte. En kvarvarande `running`-reservation
  stoppar fortsättningen för utredning. Återförsök kräver ny reservation.
- `probe.py`: namngivna tensorer/aktiveringar, sju svar per fall, frågefel och
  frysta routingfel. Hooks städas i `finally`; modellens tensorhash jämförs
  före/efter. Inga fulla tensorer eller råa states/envelopes i rapporten.
- `patch.py`: exakta ersättningstensorer i en ny checkpoint. Kontrollerar bas,
  tillåtna namn, form, datatyp och ändliga värden. Hashar, parameterantal och
  normer sparas. Återställning kopierar originalbytes till en ny mapp.
- `smoke.py`: verifierad laddning av checkpointkopior, development-inferens och
  jämförelse före/med/efter hooks, nollpatch och återställning.

`run_probe` förutsätter redan validerade fall och en korrekt laddad modell;
anroparen måste binda checkpointidentitet, partition och budget. `smoke.py`
visar den kompletta kontrollerade vägen. `patch.py` reserverar inte sökförslag
automatiskt: WS-08/10 måste anropa `Budget.proposal` före varje patchförsök.

## Artefakter och identiteter

Artefakter under `comparisons/` är lokala och Git-ignorerade. Kodcommits räcker
inte för att återuppta på en annan dator; bevara också dessa artefakter och B.

| Objekt | Lokal sökväg |
|---|---|
| Fryst protokoll | `comparisons/laya-weight-space/ws02-protocol-01/protocol.json` |
| Utvecklingspartitioner | `comparisons/laya-weight-space/ws04-partitions-03/` |
| B, originalcheckpoint | `~/.local/share/lgh/models/20261012T163824Z` |
| D, låst DW-förälder | `comparisons/laya-weight-space/ws05-training-01/D/` |
| WS-05-manifest | `comparisons/laya-weight-space/ws05-training-01/manifest.json` |
| Slutlig WS-06/07-smoke | `comparisons/laya-weight-space/ws06-ws07-smoke-03/` |
| **Levande W-budget** | `comparisons/laya-weight-space/ws06-w-search-budget.json` |

- Protokoll: `872ab384bf7ef3d59af38747c060b90a8590bc867a64852c4726955f7134ed58`.
- B checkpointidentitet: `2f10784de17807f85cc9f02622039fad8f2fc15e9e2f294259f673a9b26c831a`.
- B vikthash: `d0eb0bf614119ed803d3690fd26926642954baa8d993a55ee97830f13b66033d`.
- D vikthash: `35520ac2303f24ebcfa304f65cbe40ae272e18de9c786877359f9bf5ef3b098d`.
  Läs D:s fulla checkpointidentitet från WS-05-manifestets `D_for_DW`.
- Smoke-03 manifest: `a7abbd4e775022256a9c3f505e40260df5066fed19405486752324fa349cab50`.
- Smoke-03 rapport: `c0047e60259347f02049aa30f4eee90dbffe6bc51a8f6976097b777b56efebb0`.

## Budget: fortsätt från befintlig logg

Den levande W-loggen innehåller både smoke-02 och smoke-03. Fem körningar per
smoke, två fall per körning, alla sju frågor per fall. Alla poster är `complete`.

| W-resurs | Förbrukat | Återstår |
|---|---:|---:|
| Utvärderingsanrop inklusive prober | 10 av 20 | **10** |
| Fallexponeringar | 20 av 1 280 | 1 260, även begränsat av kvarvarande anrop |
| Patchförslag | 0 av 10 | 10 |

Högst 64 fall per anrop: med tio kvarvarande anrop kan ytterligare högst 640
fallexponeringar faktiskt göras. Totalt 20 forward-försök har journalförts,
varje med sju frågesekvenser. Budgethash vid handover:
`faf7d9ad6dfce5ea5fff6afdbbe6b853f910d5156e9132fd6a6774ce54cd93c4`.
Hashen ändras när loggen fortsätter användas.

**Skapa inte en tom W-logg för att fortsätta detta försök.** Ny outputmapp ger
inte ny sökbudget. Den levande loggen fortsattes från smoke-02:s bevarade logg;
använd den levande sökvägen ovan, inte historiska snapshots. DW får sin egen
budget först i WS-10. Inga nya betalda modell-API-anrop: befintligt tak är 0 USD.
Codex-sessionens och lokal el/beräknings kostnad är inte uppmätt.

Kör inte om smoken slentrianmässigt: den skulle förbruka ytterligare fem anrop.
Rapporter och manifests kan granskas utan modellkörning.

## Verifiering och begränsningar

- 25 nya tester: 11 för probe/budget och 14 för patchar.
- Full regression: **394 passed**, 48,84 s, med localhost-/GPU-åtkomst.
- `uv build --offline` skapade sdist och wheel med befintlig uv-cache.
- Slutlig CUDA-smoke på RTX 3090: 80,63 s, topp 1 744 502 272 GPU-byte
  allokerat. Alla fem steg hade identiska svar och tensorhashar, tolerans 0.
  Bas och aktiv konfiguration förblev oförändrade.
- Smoke-01 saknade CUDA i sandlådan och stoppade före inferens. Felartefakten
  finns kvar. Smoke-02 verifierade första versionen; smoke-03 slutversionen.
- Oberoende kodgranskning hittade ett signerat-noll-kantfall (`+0.0`→`-0.0`).
  Ett test reproducerade det, och patchverifieringen använder nu bitjämförelse.
  Slutgranskningen hade inga kvarvarande obligatoriska fynd. Ett mutationstest
  fångade avsiktligt inverterad bashashkontroll; originalkoden återställdes.
- De båda lyckade smokekörningarnas 46 filer per manifest, slutversionens
  källkodshashar, lokala Markdown-länkar och `git diff --check` verifierades.

Detta är bevis för verktygens funktion, inte förbättrad modellkvalitet.
WS-05:s D förbättrade syntetiska medelmått men skapade ett nytt osäkert ALLOW
och underkändes mot säkerhetsgränsen. Ingen mekanismvinst är visad.

## Nästa session

1. Läs kontraktet och kontrollera Git-status, protokoll, bas-/D-identiteter och
   den levande budgeten innan arbete. Bevara eventuella nya användarändringar.
2. Om användaren vill fortsätta med WS-08: verifiera åter aktuell exakt
   GPT-6-Astra-session och lokal verktygs-/GPU-åtkomst. `preflight.current_session()`
   finns för sessionsidentiteten. Byt inte tyst till en annan modell.
3. Dokumentera WS-08 som öppet utvecklingsförsök eftersom isolering saknas.
   Kontrollpunkt B får inte markeras helt klar eller beskrivas som blind.
4. Implementera `run_edit.py` och `astra-session.md` enligt WS-08. Återanvänd
   budget-, probe- och patchverktygen. Lås hypotes, instruktioner, föräldrahash,
   tensoromfång och källkod innan varje försök; bevara även negativa resultat.
5. Börja i beslutsparametrarna. Encoder-ingrepp kräver dokumenterad probe-evidens.
   All sökning/probning använder train/development och befintlig W-budget.
   Ingen gradientträning i W. Finalist väljs på development och verifieras
   en gång på validation; ingen ny sökning efter den återkopplingen i samma försök.
6. Fortsätt därefter till WS-09:s mekanismkontroller, med separat fördeklarerad
   kontrollbudget. Ett negativt resultat är giltigt och kan stoppa redigeringsspåret.

Vid kodändringar kan dessa befintliga kontroller användas:

```bash
OMP_NUM_THREADS=4 .venv/bin/python -m pytest \
  tests/unit/test_weight_space_probe.py tests/unit/test_weight_space_patch.py -q

USE_TF=0 OMP_NUM_THREADS=4 HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1 \
  .venv/bin/python -m pytest -q

uv build --offline
git diff --check
```

Fullsvitens befintliga tester behöver localhost och GPU; sandlådan saknade
GPU-åtkomst. En tom temporär uv-cache saknade hatchling, medan befintlig cache
klarade offlinebygget. Relevanta biblioteksspecifika API-frågor ska verifieras
via Context7 enligt projektets instruktioner.

## Det som fortfarande behöver användarens medverkan

Användaren har redan åtagit sig mänsklig märkning av nya verkliga sluttestfall.
Målet är minst 100 fall, inklusive minst 30 säkra och 30 interventionsfall,
med originalkontext före handlingen och kompletta replay-sidecars. Märk alla
sju frågor och acceptabel/förbjuden hantering innan modellutfall visas.

Faktisk förvaring utanför optimeringsagentens läsåtkomst saknas. Lägg inte
sluttestfallen i denna arbetskatalog eller chatt före isoleringen. Separat
oberoende syntetiskt sluttest återstår också. Se
[insamlingskontraktet](../../comparisons/laya-weight-space/ws04-partitions-03/test-intake.json)
och [märkningsmallen](../../comparisons/laya-weight-space/ws04-partitions-03/human-label-template.json).
Detta hindrar det blinda sluttestet, men inte fortsatt öppet utvecklingsarbete.
