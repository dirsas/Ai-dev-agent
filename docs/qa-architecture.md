# QA AI Engineer — Architektūra

> Dizaino dokumentas. Aprašo, kaip veikia automatinis QA variklis „brief app builder + QA AI engineer for MVP" produkte.
> Stack: **TypeScript / Node**. Šis dokumentas yra planas — kodo dar nėra.

---

## 1. Tikslas ir principai

QA variklio užduotis — ne „sugeneruoti testus", o **įrodyti, kad sukurtas MVP veikia, ir surasti kaip jis lūžta** — automatiškai, be žmogaus įsikišimo kiekvienam žingsnyje.

Pagrindiniai principai:

1. **Vykdymas > generavimas.** Testas neturi vertės, kol nebuvo paleistas ir nepamatytas realus rezultatas. „Atrodo teisingai" nėra signalas.
2. **Adversarinis mąstymas.** Atskiras nepriklausomas agentas *bando sulaužyti* kodą, o ne patvirtinti, kad jis veikia.
3. **Struktūrizuota išvestis.** Kiekvienas radinys turi `severity`, `repro žingsnius` ir `failęs input → gautas output`.
4. **Determinizmas.** Flaky testai gaudomi ir žymimi; nestabilumas nelaikomas „praėjusiu".
5. **Signalas, ne triukšmas.** Ataskaita žmogui — trumpa ir prioritetizuota. Coverage yra kryptis, ne tikslas.

---

## 2. Aukšto lygio srautas

```
  brief / kodo pakeitimas
          │
          ▼
   ┌─────────────┐     ┌──────────────┐     ┌───────────────┐
   │  PLANNER    │ ──▶ │  GENERATOR   │ ──▶ │   RUNNER      │
   │ ką testuoti │     │ rašo testus  │     │ paleidžia CI  │
   └─────────────┘     └──────────────┘     └──────┬────────┘
          ▲                                        │
          │            ┌──────────────┐            ▼
          │            │  ADVERSARY   │     ┌───────────────┐
          └──────────  │ bando laužyti│ ◀── │    TRIAGE     │
             regresija │  edge-cases  │     │ klaidų analizė│
                       └──────────────┘     └──────┬────────┘
                                                   │
                                                   ▼
                                            ┌───────────────┐
                                            │   REPORTER    │
                                            │ ataskaita +   │
                                            │ auto-fix loop │
                                            └───────────────┘
```

Kilpa kartojasi, kol: (a) visi testai žali **ir** (b) adversary agentas per N raundų neranda nieko naujo.

---

## 3. Agentų vaidmenys

| Agentas | Įvestis | Išvestis | Atsakomybė |
|---------|---------|----------|------------|
| **Planner** | brief + kodo diff | testų planas (sąrašas scenarijų su rizikos lygiu) | Nusprendžia *ką* verta testuoti; prioritetizuoja pagal riziką, ne pagal coverage |
| **Generator** | testų planas | testų failai (`*.test.ts`, `*.spec.ts`) | Rašo unit / integration / E2E testus pasirinktame lygyje |
| **Runner** | testų failai | struktūrizuoti rezultatai (pass/fail/flaky, logai) | Paleidžia testus izoliuotoje aplinkoje; fiksuoja realų elgesį |
| **Adversary** | veikiantis kodas | nauji failing testai + edge-case radiniai | Nepriklausomai bando sulaužyti: null, ribos, lygiagretumas, tinklo klaidos |
| **Triage** | failing rezultatai | klasifikuoti radiniai (bug vs flaky vs testo klaida) | Atskiria realų bug'ą nuo blogo testo ar nestabilumo |
| **Reporter** | triage radiniai | žmogui skirta ataskaita + auto-fix pasiūlymai | Prioritetizuota santrauka; inicijuoja taisymo kilpą |

**Kodėl atskiras Adversary agentas?** Tas pats modelis, kuris rašė funkcionalumą, turi „patvirtinimo šališkumą" — jis testuoja happy path. Nepriklausomas agentas su vienintele instrukcija *„surask kaip tai sugriūva"* randa tai, ko autorius nemato. Tai svarbiausias skirtumas tarp tikro QA inžinieriaus ir testų generatoriaus.

---

## 4. Testų piramidė

```
        ╱╲        E2E (Playwright)  — realūs vartotojo srautai, mažai, brangūs
       ╱──╲       Integration       — komponentai + DB + API kartu
      ╱────╲      Unit (Vitest)     — gryna logika, daug, greiti
```

- **Unit** — `Vitest`. Grynos funkcijos, business logika, ribinės reikšmės.
- **Integration** — komponentų sąveika, DB (testcontainers / in-memory), API route'ai.
- **E2E** — `Playwright` (jau įdiegtas web aplinkoje). Kritiniai vartotojo scenarijai.
- **Kontraktų testai** — jei yra atskiri frontend/backend, tikrina API kontraktą (pvz. `zod` schemų validacija abiejose pusėse).

Rizikos taisyklė: kuo aukščiau piramidėje, tuo mažiau testų, bet tik kritiniams keliams.

---

## 5. Auto-fix kilpa

Runner → Triage nustatė realų bug'ą → Reporter inicijuoja taisymą:

```
1. Perskaityk failing testo output (stack trace, gautas vs tikėtasi)
2. Lokalizuok priežastį kode
3. Pasiūlyk minimalų fix'ą
4. Paleisk PILNĄ testų rinkinį (ne tik failing testą — regresijos apsauga)
5. Jei žalia → commit; jei ne → kartok (max K iteracijų)
6. Jei po K iteracijų neišsprendė → eskaluok žmogui su diagnoze
```

Svarbu: **niekada netaisyti testo, kad jis praeitų** — pirma įsitikinti, ar problema kode, ar teste (tai Triage sprendimas).

---

## 6. Flaky testų valdymas

- Kiekvienas testas paleidžiamas **N kartų** (pvz. 3) esant įtarimui.
- Jei rezultatas nevienodas → žymimas `flaky`, **neįskaitomas kaip praėjęs**.
- Flaky testai izoliuojami ir raportuojami atskirai, kad neužterštų signalo.
- Dažnos priežastys, kurias tikrina Triage: laiko priklausomybės, lygiagretumas, nevalyta būsena tarp testų, tinklo/laiko zonos.

---

## 7. Struktūrizuota radinio schema

Kiekvienas radinys (naudojamas ir vidiniam sprendimui, ir ataskaitai):

```ts
interface QAFinding {
  id: string;
  severity: "critical" | "high" | "medium" | "low";
  category: "correctness" | "regression" | "edge-case" | "flaky" | "performance";
  title: string;                 // viena eilutė
  file?: string;                 // kur, jei žinoma
  line?: number;
  repro: string[];               // žingsniai atkartojimui
  failureScenario: string;       // input → gautas output vs tikėtasi
  suggestedFix?: string;         // jei auto-fix turi pasiūlymą
  confidence: number;            // 0..1 — kiek Triage tikras, kad tai realu
}
```

Ataskaita žmogui: radiniai rūšiuojami pagal `severity`, tada `confidence`. Trumpa. Be triukšmo.

---

## 8. Technologijų pasirinkimas (TypeScript / Node)

| Sluoksnis | Įrankis | Kodėl |
|-----------|---------|-------|
| Unit / integration runner | **Vitest** | Greitas, TS-native, geras watch/coverage |
| E2E | **Playwright** | Jau įdiegtas aplinkoje; patikimas, multi-browser |
| Schemų validacija | **zod** | Runtime validacija + kontraktų testai |
| DB integ. testai | **testcontainers** arba in-memory | Reali DB izoliuotai |
| Coverage | **c8 / istanbul** | Kryptis, ne KPI |
| Agentų orkestracija | Claude API (structured output tools) | Kiekvienas agentas — atskiras kvietimas su schema |

---

## 9. Įgyvendinimo etapai (roadmap)

- **M1 — Runner pagrindas.** Paleisti Vitest, surinkti struktūrizuotus rezultatus. Be to nieko kito nėra.
- **M2 — Generator + Planner.** Iš brief/diff sugeneruoti unit testus, paleisti per Runner.
- **M3 — Triage + auto-fix kilpa.** Atskirti bug/flaky/testo klaidą; minimalus taisymo ciklas.
- **M4 — Adversary agentas.** Nepriklausomas edge-case laužytojas.
- **M5 — E2E (Playwright) + Reporter.** Vartotojo srautai + prioritetizuota ataskaita.
- **M6 — Flaky valdymas + regresijos apsauga** kaip nuolatinė dalis.

---

## 10. Sėkmės metrikos

- **Rasti realūs bug'ai** prieš žmogaus review (ne coverage %).
- **False positive rate** — kiek Reporter radinių pasirodo netikri (turi mažėti).
- **Auto-fix success rate** — kiek bug'ų išsprendžiama be žmogaus.
- **Flaky testų dalis** — turi būti stebima ir mažinama.
- **Wall-clock iki pirmo signalo** — kaip greitai QA duoda pirmą naudingą radinį.
