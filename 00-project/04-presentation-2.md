---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- @slide Cím -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
<!-- @space -->
# Tananyaghoz kötött feladatgeneráló és gyakorlóalkalmazás

<!-- @gap 6 -->
<!-- @color gray -->
Szerző: Vass Gergő Dániel  
Neptun: DYRKAU  
Témavezető: Sári Dávid  
Projektazonosító: 2026-SD-03  

<!-- @space -->

---
<!-- @slide A specifikáció összefoglalása -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _A specifikáció összefoglalása_

<!-- @space -->

<!-- @color gray -->
| Fő funkció                 | Mit követel meg technikailag? |
| -------------------------- | ----------------------------- |
| Forráshoz kötött kérdések  | RAG, részlet-hivatkozás       |
| Jóváhagyás generálás után  | Kérdés-életciklus             |
| Tananyag módosítása        | Verziózás, érvénytelenítés    |
| Megosztás, saját kérdésbank | Jogosultságkezelés           |
| Gyakorlás és értékelés     | Seed, AI-pontozás rubrickal   |

<!-- @space -->

---
<!-- @slide Fő felhasználói utak és követelmények -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Fő felhasználói utak és követelmények_

<!-- @space -->

##### 1. Saját jegyzetből gyakorlás

<!-- @align center -->
<!-- @width 75% -->
```mermaid
flowchart LR
  d1_A[Feltöltés] --> d1_B[Darabolás] --> d1_C[Generálás] --> d1_D[Jóváhagyás] --> d1_E[Gyakorlás] --> d1_F[Értékelés]
```

<!-- @gap 1 -->
##### 2. Megosztott tananyag

<!-- @align center -->
<!-- @width 37% -->
```mermaid
flowchart LR
  d2_A[Nyilvánossá tétel] --> d2_B[Könyvtárhoz adás] --> d2_C[Saját kérdésbank]
```

<!-- @gap 1 -->
##### 3. A tananyag megváltozik

<!-- @align center -->
<!-- @width 39% -->
```mermaid
flowchart LR
  d3_A[Új verzió] --> d3_B[Érintett kérdések felülvizsgálata] --> d3_C[Csak naprakész kérdés]
```

<!-- @space -->

---
<!-- @slide Követelmények -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Kötelező követelmények_

<!-- @space -->

<!-- @color gray -->
- Csak jóváhagyott darabolásból generálható kérdés
- Minden kérdés egy tananyagrészletre hivatkozik
- Gyakorlósorba csak jóváhagyott kérdés kerül
- Azonos seed és állapot mellett azonos gyakorlósor készül
- Tananyagváltozáskor az érintett kérdések felülvizsgálandók

<!-- @space -->
---
<!-- @slide Kezdeti technikai javaslat -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Kezdeti technikai javaslat_

<!-- @space -->

<!-- @align center -->
<!-- @width 90% -->
```mermaid
flowchart LR
  UI["<b>Frontend</b><br/>Svelte UI"] --> S["<b>Backend</b><br/>SvelteKit szerver<br/>Zod, Better Auth"]
  S --> RET["<b>Backend</b><br/>Visszakeresés"] --> PR["<b>Adatréteg</b><br/>Prisma ORM"] --> DB[("<b>Adatbázis</b><br/>PostgreSQL<br/>+ pgvector")]
  S --> L
  EV["<b>Mérés</b><br/>Értékelési szkript"] --> L
  subgraph L[" "]
    direction LR
    MAG["<b>Backend</b><br/>Tartományi mag"]
    AI["<b>Backend</b><br/>AI-réteg"]
    MAG ~~~ AI
  end
  L --> LLM["<b>Külső</b><br/>LLM API"]
```

<!-- @space -->

---
<!-- @slide Technológiai irány -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Technológiai irány_

<!-- @space -->

<!-- @color gray -->
| Terület       | Választás                   | Miért?                     |
| ------------- | --------------------------- | -------------------------- |
| Alkalmazás    | SvelteKit, Better Auth      | Egy kódbázis, kész belépés |
| Adat          | PostgreSQL, Prisma, Zod     | Típusos, validált adat     |
| Visszakeresés | Szöveges keresés, pgvector  | Nincs külön szolgáltatás   |
| AI            | Saját réteg (AI SDK / Harness) | Cserélhető modell és keret |
| Teszt, futtatás | Vitest, Playwright, Docker | Reprodukálható futás       |

<!-- @space -->

---
<!-- @slide Mi a RAG -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Kérdésgenerálás RAG-gal_

<!-- @space -->

<!-- @color gray -->
**RAG** (retrieval-augmented generation): az AI nem a teljes jegyzetet, csak a visszakeresett, releváns részleteket kapja.

<!-- @gap 2 -->
<!-- @align center -->
<!-- @width 70% -->
```mermaid
flowchart TB
  subgraph d4_P1[" "]
    direction LR
    d4_L1[Előkészítés]:::ragLbl ~~~ d4_A[Jegyzet] --> d4_B["Részletekre bontás<br/>300–600 token"] --> d4_C["Célrészlet<br/>seed alapján"]
  end
  subgraph d4_P2[" "]
    direction LR
    d4_L2[Generálás]:::ragLbl ~~~ d4_D["Visszakeresés<br/>szöveges + szemantikus"] --> d4_E[LLM] --> d4_F[Zod-ellenőrzés] --> d4_G["Kérdés<br/>forráshivatkozással"]
  end
  d4_P1 --> d4_P2
  classDef ragLbl fill:none,stroke:none,font-weight:bold
```

<!-- @space -->

---
<!-- @slide Kockázatok -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
### _Megvalósíthatóság és kockázatok_

<!-- @space -->

<!-- @color gray -->
<!-- @scale 85% -->
| Kockázat                  | Kezelés                       |
| ------------------------- | ----------------------------- |
| Hibás AI-kimenet          | Zod-validáció, nem mentődik   |
| Nem a forrásból válaszolható | Forrás + kézi jóváhagyás   |
| Pontatlan AI-pontozás     | Rubric, felülvizsgálati jelzés |
| Gyenge magyar keresés     | Hibrid keresés, mérés         |
| Instabil Harness          | Cserélhető AI-réteg           |

<!-- @space -->
---
<!-- @slide A 2. félév megvalósítási terve -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _A 2. félév megvalósítási terve_

<!-- @space -->

<!-- @color gray -->
| Hét    | Mérföldkő                  | Eredmény                         |
| ------ | -------------------------- | -------------------------------- |
| 1–3.   | Alap és tartományi mag     | Környezet, darabolás, tesztek    |
| 4–6.   | AI-prototípus, kérdésbank  | Modellválasztás, RAG, jóváhagyás |
| 7–9.   | Gyakorlás, megosztás       | Kérdéssor, értékelés, könyvtár   |
| 10–12. | Verziók, haladás           | Érvénytelenítés, haladáskövetés  |
| 13–14. | Mérések, tartalék          | Kutatási eredmények, javítás     |

<!-- @space -->

---
<!-- @slide Nyitott kockázatok és következő lépések -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
## _Nyitott kockázatok és következő lépések_

<!-- @space -->

<!-- @color gray -->
| Nyitott kérdések            | Következő lépések               |
| --------------------------- | ------------------------------- |
| Harness vagy saját AI-réteg | Prisma séma az adatmodellből    |
| AI-pontozás célértéke       | Tesztkészlet 2–3 jegyzetből     |
| Visszavont megosztás hatása | AI-prototípus, két modell mérése |
| Duplikátumszűrés küszöbe    | Issue-k mérföldkövenként        |

<!-- @space -->
---
<!-- @slide Köszönöm -->
<!-- @slide-theme slate blue slate -->
<!-- @slide-bg slate-900 -->

<!-- @set-colors blue sky slate -->
<!-- @space -->
<!-- @align center -->
# Köszönöm a figyelmet!

<!-- @color gray -->
<!-- @align center -->
Kérdések, észrevételek?

<!-- @space -->
