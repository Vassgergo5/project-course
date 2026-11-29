---
project_outline: "[[00-project/01-project-outline]]"
---
# Tananyaghoz kötött feladatgeneráló és gyakorlóalkalmazás

Kapcsolódó outline: [01-project-outline.md](01-project-outline.md)

## 1. Szereplők és jogosultságok

Egyfajta felhasználói fiók van, a szerepet a tananyaghoz vagy kérdésbankhoz fűződő viszony határozza meg. Ugyanaz a személy lehet az egyik tananyagnál tulajdonos, a másiknál tanuló. Mindenkinek tananyagonként saját kérdésbankja van, amelyet csak ő módosíthat. A megosztott tananyagot a tanuló saját jegyzetekkel bővítheti, de az eredetit nem módosíthatja.

| Szerep | Igény | Felelősség / hozzáférés |
| --- | --- | --- |
| Tananyag tulajdonosa | A saját jegyzetéből tanulni, esetleg megosztani | Feltölti és módosítja a tananyagot, ellenőrzi a darabolást, privát vagy nyilvános állapotot választ. Nyilvános tananyagnál a kérdésbankja is nyilvános. |
| Tanuló | Saját vagy megosztott tananyagból tanulni és gyakorolni | Tanul, a megosztott tananyagot saját jegyzetekkel bővítheti, kérdéseket generál a privát kérdésbankjába, használja a tulajdonos nyilvános kérdésbankját, gyakorol és jelentheti a hibás tartalmat. |
| Ellenőrzött oktató (lehetséges) | Jelezni, hogy egy tartalmat szakértőként validált | Normál fiók egy oktatói jelöléssel, amely az általa validált tartalmakon megjelenik. |
| Szerző (fejlesztő) | A módszerek mérhető összehasonlítása | Összeállítja a tesztkészletet, és szkripttel futtatja az értékelést. |
| Témavezető / értékelő | A megvalósítás ellenőrzése | Kipróbálja a fő folyamatokat, és újrafuttathatja az értékelést. |

## 2. Use case-ek / user storyk

### UC1: Tananyag feltöltése és darabolása

- **Szereplő:** Tulajdonos
- **Előfeltétel:** A felhasználó be van jelentkezve.
- **Fő folyamat:**
  1. A felhasználó feltölt vagy beilleszt egy .txt tananyagot.
  2. A konverter a belső formátumra alakítja, és felismeri a fejezeteket.
  3. A rendszer részletekre bontja, és mindegyikhez kulcsot és tartalom-hash-t rendel.
  4. A felhasználó ellenőrzi a darabolást, szükség esetén részleteket összevon vagy szétvág, majd jóváhagyja.
- **Alternatív / hibafolyamatok:** Nem támogatott, hibás vagy üres fájlnál a rendszer hibát jelez, és nem hoz létre verziót.
- **Utófeltétel:** A tananyag privát állapotban, jóváhagyott darabolással eltárolódott.

### UC2: Megosztás és könyvtárhoz adás

- **Szereplő:** Tulajdonos, Tanuló
- **Előfeltétel:** A darabolás jóvá van hagyva.
- **Fő folyamat:**
  1. A tulajdonos nyilvánossá teszi a tananyagot.
  2. Egy másik felhasználó megkeresi és a könyvtárához adja.
  3. A tanuló tanulhat belőle, bővítheti saját jegyzetekkel, használhatja a tulajdonos kérdésbankját, és saját kérdéseket generálhat a privát bankjába.
- **Alternatív / hibafolyamatok:** Visszavont megosztásnál a tananyag új felhasználóknak nem érhető el.
- **Utófeltétel:** A tananyag megjelenik a tanuló könyvtárában. Az eredetit nem módosíthatja, a saját bővítményei külön tárolódnak (lásd UC6).

### UC3: Kérdések generálása és jóváhagyása

- **Szereplő:** Tanuló (Tulajdonosként is)
- **Előfeltétel:** A könyvtárban van jóváhagyott darabolású tananyag.
- **Fő folyamat:**
  1. A felhasználó kiválaszt egy vagy több fejezetet, a kérdéstípust, a nehézséget és a darabszámot.
  2. A rendszer szerveroldalon meghívja az LLM-et, sémával validálja a választ, és ellenőrzi, hogy a kérdés létező tananyagrészletre hivatkozik-e.
  3. A közel azonos kérdéseket megjelöli, az érvényeseket vázlatként menti.
  4. A felhasználó a saját tudása és a hivatkozott részlet alapján jóváhagyja, javítja vagy elutasítja őket.
- **Alternatív / hibafolyamatok:** Hibás vagy részlethivatkozás nélküli kimenet nem mentődik. Elérhetetlen LLM esetén a meglévő adatok változatlanok maradnak.
- **Utófeltétel:** A jóváhagyott kérdések a felhasználó kérdésbankjába kerülnek, az AI-eredeti és a javítás is megmarad.

### UC4: Tanulás és gyakorlás

- **Szereplő:** Tanuló
- **Előfeltétel:** A könyvtárban van tananyag jóváhagyott kérdésekkel.
- **Fő folyamat:**
  1. A felhasználó tanulási módban fejezetenként halad, akár több tananyagban párhuzamosan.
  2. Gyakorláshoz kiválaszt egy tananyagot, egy vagy több fejezetet, a nehézséget, a feladatszámot és a kérdésbankot.
  3. A rendszer seed alapján összeállítja a sort a lefedettség és a korábbi próbálkozások alapján, duplikátumok nélkül.
  4. A rendszer a feleletválasztós válaszokat determinisztikusan, a rövideket rubric alapján AI-val értékeli.
- **Alternatív / hibafolyamatok:**
  - Kevés kérdésnél a rendszer megnevezi a nem teljesíthető feltételt, és kisebb sort ajánl.
  - A bizonytalan AI-értékelés felülvizsgálati jelzést kap, és elfogadásig nem számít bele a haladásba.
  - A hibás kérdés vagy értékelés jelenthető. Saját kérdésnél a kérdés felülvizsgálandó lesz, másénál a jelentés a tulajdonoshoz kerül.
- **Utófeltétel:** A válaszok és a haladás tananyagonként és fejezetenként eltárolódtak.

### UC5: Tananyag módosítása

- **Szereplő:** Tulajdonos
- **Előfeltétel:** Létezik tananyag jóváhagyott kérdésekkel.
- **Fő folyamat:**
  1. A tulajdonos feltölti az új változatot, amelynek darabolását újra jóváhagyja.
  2. A rendszer kulcs és hash alapján összeveti a részleteket az előző verzióval.
  3. A megváltozott részletek kérdései felülvizsgálandók, a megszűntekéi érvénytelenek lesznek minden ráépülő kérdésbankban.
  4. Az érintettek értesítést kapnak, és kérdéseiket újra jóváhagyhatják, javíthatják vagy újragenerálhatják, a korábbi javítással összevetve.
- **Utófeltétel:** Gyakorlásba csak az aktuális verzióhoz hű kérdés kerül.

### UC6: Megosztott tananyag bővítése saját jegyzetekkel

- **Szereplő:** Tanuló
- **Előfeltétel:** A könyvtárban van egy más által megosztott tananyag.
- **Fő folyamat:**
  1. A tanuló saját jegyzetet tölt fel a tananyaghoz, amely a megszokott módon konvertálódik és darabolódik.
  2. A bővítmény az eredeti tananyagtól elkülönítve, a tanuló nevével jelenik meg, az eredeti tananyag és szerzője mindig látható marad.
  3. A bővítmény részleteiből ugyanúgy generálhat, hagyhat jóvá és gyakorolhat kérdéseket, mint az eredetiből.
- **Alternatív / hibafolyamatok:** Ha a bővítményt vagy az eredeti tananyagot módosítják, az érintett kérdések a szokásos módon felülvizsgálandók vagy érvénytelenek lesznek. A bővített tananyag nem osztható tovább.
- **Utófeltétel:** A bővítmény a tanuló privát tartalma, a gyakorlásban az eredetivel együtt egy tananyagnak számít.

### Kérdés életciklusa

```mermaid
stateDiagram-v2
  [*] --> DRAFT: generálás
  DRAFT --> APPROVED: jóváhagyás
  DRAFT --> REJECTED: elutasítás
  APPROVED --> NEEDS_REVIEW: forrás változott / jelentés
  APPROVED --> INVALID: forrás megszűnt
  NEEDS_REVIEW --> APPROVED: újra jóváhagyva
  NEEDS_REVIEW --> DRAFT: újragenerálás
  NEEDS_REVIEW --> REJECTED: elvetve
```

## 3. Funkcionális követelmények

| Követelmény | Elfogadási kritérium | Prioritás |
| --- | --- | --- |
| Regisztráció és bejelentkezés, elkülönített adatokkal. | Más privát tananyaga és kérdésbankja nem érhető el. | Kötelező |
| .txt tananyag feltöltése bővíthető konverteren keresztül. | Ugyanaz a bemenet mindig ugyanazt a belső formátumot adja. Új formátumhoz csak új konverter kell. | Kötelező |
| Darabolás kézi ellenőrzéssel és javítással. | Minden részlet kulcsot és hash-t kap, és csak jóváhagyott darabolásból generálható kérdés. | Kötelező |
| Tananyag nyilvánossá tétele és könyvtárhoz adása. | A nyilvános tananyag kereshető, a tanuló használhatja, de nem módosíthatja. | Kötelező |
| Saját kérdésbank tananyagonként. | A tanuló kérdései a privát bankjába kerülnek, nyilvános tananyagnál a tulajdonos bankja is használható. | Kötelező |
| Forráshoz kötött kérdésgenerálás két módban (teljes dokumentum és RAG). | Minden kérdés tartalmazza a hivatkozott részlet azonosítóját, verzióját és hash-ét, és a részletből kiderül, hogy a kérdés a tananyag ismeretével megválaszolható. Rögzül a mód, az idő és a tokenfelhasználás. | Kötelező |
| Érvénytelen LLM-kimenet nem mentődik. | Sémahibás válasznál nem jön létre kérdés, a hiba naplózódik. | Kötelező |
| Jóváhagyás, szerkesztés, nehézségi kategóriák és duplikátumszűrés. | Vázlat kérdés nem kerül gyakorlásba, az AI-eredeti megmarad, egy sorba duplikátumcsoportonként egy kérdés kerül. | Kötelező |
| Érvénytelenítés tananyagváltozáskor. | Az érintett kérdések minden ráépülő bankban felülvizsgálandók vagy érvénytelenek lesznek, újrageneráláskor a javítással összevethető tervezet készül. | Kötelező |
| Reprodukálható gyakorlósor egy tananyag több fejezetéből. | Tananyagok nem keverednek, azonos seed és állapot mellett a sor azonos, a véletlenszerű módszer összehasonlításként elérhető. | Kötelező |
| Értékelés és jelentés. | Feleletválasztósnál nincs LLM-hívás, rövid válasznál szempontonkénti pont és indoklás mentődik. A jelentés típussal rögzül. | Kötelező |
| Haladáskövetés és reprodukálható értékelési eljárás. | Az eredmények tananyagonként elérhetők, és két azonos konfigurációjú futás azonos eredményt ad. | Kötelező |
| Megosztott tananyag bővítése saját jegyzetekkel. | Az eredeti tananyag nem módosul, a bővítmény elkülönítve jelenik meg, és a kérdésgenerálás, a jóváhagyás és az érvénytelenítés rá is vonatkozik. A bővített tananyag nem osztható tovább. | Ajánlott |
| Tanulási mód párhuzamos tananyagokkal és fejezetvégi ellenőrző sorral. | A rendszer tananyagonként megjegyzi, hol tart a felhasználó. | Ajánlott |
| Eredmény forrásrészlettel, új sor gyenge témából, változásértesítés, keresés a nyilvános tananyagok között. | A funkciók elérhetők a felületen. | Ajánlott |
| Ellenőrzött oktatói jelölés. | Az oktató által validált tartalom jelölést kap. | Ajánlott |
| Tananyag megosztása linken keresztül. | Egy privát tananyag akár egy linken keresztül is megosztható. | Lehetséges |
| További konverterek (.md, .docx, szöveges PDF, .pptx). | A konverter a címsorok megőrzésével állítja elő a belső formátumot. | Lehetséges |
| Ismétlési ütemezés és natív mobilalkalmazás Capacitorral. | A funkciók a meglévő backenddel működnek. | Lehetséges |

A **Kötelező** prioritás a végtermékhez szükséges elemet jelöl, az **Ajánlott** fontosat, a **Lehetséges** pedig olyat, ami csak idő esetén készül el.

## 4. Üzleti szabályok és korlátok

| Szabály vagy korlát | Indoklás |
| --- | --- |
| A tananyagot csak a tulajdonosa, a kérdésbankot csak a gazdája módosíthatja. | Egyértelmű felelősség. |
| Minden kérdés egy részlet adott verziójához kötődik, és a hivatkozott részletből kiderül, hogy a kérdés a tananyaghoz illik és a tananyag ismeretével megválaszolható. | Visszakövethetőség és ellenőrizhető forráskötés. |
| A tananyag validálása a darabolás ellenőrzése, a kérdésé a felhasználó tudásán és a hivatkozott részleten alapul. A rendszer a tananyaghoz való hűséget garantálja, a tananyag helyességét nem. | A rossz határú részlet félrevezető forrást adna. |
| Gyakorlásba csak jóváhagyott kérdés kerül, az állapot csak az életciklus-diagram szerint változhat. | Hibás vagy elavult kérdés nem jut el a felhasználóhoz. |
| A tulajdonos nyilvános kérdésbankjába csak az általa jóváhagyott kérdés kerülhet. | A nyilvános tartalomért a tulajdonos felel. |
| Egy gyakorlósor egyetlen tananyagból áll, de több fejezetet is lefedhet. A tananyag és a tanuló saját bővítménye egy tananyagnak számít. | Értelmezhető haladáskövetés. |
| A megosztott tananyagot a tanuló csak saját bővítménnyel egészítheti ki, az eredetit nem módosíthatja. A bővítményre ugyanaz a kérdésgenerálás, jóváhagyás és érvénytelenítés vonatkozik, és a bővített tananyag nem osztható tovább. | Az eredeti szerzőség megmarad. A továbbosztás szerzői jogi kockázata miatt nem része a projektnek. |
| A bemenetet mindig konverter alakítja a belső formátumra. | Új formátum a többi modul módosítása nélkül felvehető. |
| A rövid válaszos kérdésnek kötelező referencia-válasza és rubricja van. Az értékelés bizonytalan, ha a független pontozások eltérnek, vagy a pontszám a megfelelési határ közelébe esik. | Az LLM saját magabiztossága nem megbízható. |
| A gyakorlósor eltárolja a seedet, a paramétereket és a kérdésazonosítókat. | Reprodukálhatóság későbbi változás után is. |
| A tartományi logika független a felülettől, az adatbázistól és az LLM-től. AI-hívás csak szerveroldalon történik. | Tesztelhetőség és biztonság. |

## 5. Felhasználói felület és munkafolyamat

A felület egy reszponzív webes alkalmazás. A bal oldali menü pontjai a Könyvtár, a Dokumentumok (a feltöltött dokumentumok egyben), a Tanulás, a Gyakorlás, a Haladás és a Felülvizsgálat. A fejlécben kenyérmorzsa mutatja az aktuális helyet, mellette a kereső, az értesítések és a profil található. A legfontosabb képernyő a jóváhagyási nézet, ahol a kérdés és a hivatkozott forrásrészlet egymás mellett látható. A gyakorlás fókusznézetben fut menü és oldalsáv nélkül, hogy semmi ne terelje el a figyelmet a kérdésről.

#### Főképernyő (Könyvtár)

Az alábbi vázlat csak minta és kezdeti terv, a végleges felület a megvalósítás során alakul ki. Jelmagyarázat: `(!)` az értesítések, `(P)` a profil, `>` az aktív menüpont.

```text
+-----------------------------------------------------------------------------------------+
| [ Logó / név ]       | < >  Könyvtár           [ Keresés a tananyagok... ] (!) (P)      |
+----------------------+------------------------------------------------------------------+
| MENÜ                 | +-------------------------------------------------------------+  |
| > Könyvtár           | | Folytatás · 3. fejezet                                      |  |
|   Dokumentumok       | | ADATBÁZISOK 2                                               |  |
|   Tanulás            | | Következő: Kulcsok és megszorítások                         |  |
|   Gyakorlás          | | [##################----------]  65%                         |  |
|                      | | [ Tanulás folytatása ]                                      |  |
| ÁTTEKINTÉS           | +-------------------------------------------------------------+  |
|   Haladás            |                                                                  |
|   Felülvizsgálat (4) | Tananyagaim                                   [ + Új tananyag ]  |
|                      | +-------------+ +-------------+ +-------------+ +-------------+  |
| ÁLTALÁNOS            | |Adatbázisok 2| |Programozás  | |Operációs    | |Számítógép-  |  |
|   Beállítások        | |             | |             | |rendszerek   | |architektúrák|  |
|   Kijelentkezés      | |Privát       | |Nyilvános    | |Nyilvános    | |Nyilvános    |  |
|                      | |Saját        | |Kiss A.      | |Saját        | |Tóth B.      |  |
|                      | |[#######----]| |[###--------]| |[#########--]| |[#----------]|  |
|                      | +-------------+ +-------------+ +-------------+ +-------------+  |
|                      |                                                                  |
|                      | Legutóbbi gyakorlások                                            |
|                      |   3. fejezet (Adatbázisok 2) ............................. 8/10  |
|                      |   Rekurzió (Programozás) ................................. 6/10  |
|                      |   Ütemezés (Operációs rendszerek) ........................ 9/10  |
|                      |   Gyorsítótárak (Számítógép-architektúrák) ............... 5/10  |
+----------------------+------------------------------------------------------------------+
```

## 6. Nem funkcionális követelmények

| Követelmény | Ellenőrzés módja |
| --- | --- |
| A konverzió, a darabolás és a gyakorlósor azonos bemenetre azonos eredményt ad. | Automatizált tesztek két futás összehasonlításával. |
| Az AI hibája nem okoz adatvesztést. | Integrációs teszt hibázó, mockolt LLM-mel. |
| A tartományi logika külső függőség nélkül tesztelhető. | A tesztek adatbázis és LLM nélkül lefutnak. |
| Az AI-pontozás legalább 70%-ban egyezik a kézivel (legfeljebb egypontos eltérés). | Értékelési eljárás a tesztkészleten. |
| Más privát adata nem érhető el. | Jogosultsági tesztek több felhasználóval. |
| A felület 360 px szélességtől használható. | Kézi és megfigyeléses teszt. |
| A repóban futtatási útmutató és mintaadat van, titkos kulcs nincs. | Futtatás tiszta környezetben, secret scanning. |

## 7. Nyitott kérdések és kockázatok

| Kérdés / kockázat | Hatás | Felelős | Feloldás / döntés |
| --- | --- | --- | --- |
| 1. Mekkora legyen egy részlet, és mi alapján bontsuk tovább a hosszú fejezeteket? | A kérdésgenerálás és a visszakeresés pontossága. | Szerző | Döntés: fejezetenként, a hosszú szakaszokat bekezdéshatáron bontva, kb. 300–600 tokenes célmérettel, átfedés nélkül (lásd 8. fejezet). A méret a mérések alapján hangolható. |
| 2. Mi legyen a ráépülő kérdésbankokkal és bővítményekkel, ha a tulajdonos visszavonja a megosztást? | A tanulók elveszíthetik a kérdéseiket és a jegyzeteiket. | Szerző, témavezető | Javaslat: megtartják az utolsó verziót, de újat nem kapnak. |
| 3. Hová kapcsolódik egy bővítmény az eredeti tananyagon belül, és mi történik vele, ha az eredeti fejezet megszűnik? | A bővítmény elhelyezése és érvényessége. | Szerző | Javaslat: a bővítmény fejezethez kapcsolódik, megszűnt fejezetnél a tananyag végére kerül, és a tanuló értesítést kap. |
| 4. Melyik nyelvi modellt használjuk? | Magyar nyelvi minőség, strukturált kimenet. | Szerző | Jelöltek egy Claude modell és a DeepSeek V4-Pro. A prototípusban egy fejezeten mért magyar minőség, sémahelyesség és késleltetés alapján dől el. |
| 5. Hogyan mérjük a közel azonos kérdéseket, és mekkora legyen a küszöb? | Duplikátumszűrés és ismétlődés mérése. | Szerző | Javaslat: determinisztikus szöveghasonlóság, a küszöb kézzel jelölt párokon hangolva. |
| 6. Hogyan mérjük az AI-értékelés bizonytalanságát? | A felülvizsgálati jelzés megbízhatósága. | Szerző | Javaslat: több független pontozás, eltérési küszöb és a megfelelési határ körüli sáv. |
| 7. Továbbosztható-e a saját jegyzetekkel bővített tananyag? | A megosztási és szerzőségi szabályok, az adatmodell. | Szerző | Döntés: nem osztható tovább, mert a más szerzők tartalmát vegyítő továbbosztás szerzői jogi kockázatot jelentene. A továbbosztás nem része a projektnek. |
| 8. A DeepSeek Harness vagy saját AI-réteg legyen az elsődleges? | Stabilitás, fejlesztési idő. | Szerző, témavezető | Javaslat: saját réteg Vercel AI SDK-val, a Harness kísérleti adapterként. |

## 8. Kezdeti technikai javaslat

### Javasolt megoldás

Egyetlen SvelteKit alkalmazás. A tartományi mag tiszta TypeScript modul, amely a konverziót, a darabolást, az állapotátmeneteket, az érvénytelenítést, a forráshivatkozás ellenőrzését, a duplikátumszűrést, a seedelt összeállítást és a feleletválasztós értékelést végzi. Erre épül a szerveroldali réteg (Zod, Prisma, jogosultság, visszakeresés, AI-réteg) és a Svelte kliens. Az értékelési szkript ugyanazt a magot és AI-réteget használja.

### A RAG menete

A kérdésgenerálásnál a felhasználó fejezeteket választ, nem keresőkérdést ad meg, ezért a visszakeresés a kiválasztott részletekből indul. A rendszer a kiválasztott fejezetekből seed alapján, a lefedettséget figyelembe véve célrészleteket választ, és minden kérdés egy célrészlethez készül. RAG módban a modell a célrészlet mellé a szomszédos részleteket és a tananyag többi, tartalmilag hasonló részletét kapja kontextusként. Teljes dokumentumos módban ugyanarra a célrészletre a teljes tananyag a kontextus. A két mód így csak a kontextusban tér el, ami tisztán összehasonlíthatóvá teszi őket.

A darabolás elsődleges határa a fejezet. A hosszú szakaszokat a rendszer bekezdéshatáron bontja tovább, nagyjából 300–600 tokenes célmérettel és felső korláttal. A részletek között nincs átfedés, mert a részlet a hivatkozás egysége, és átfedésnél nem lenne egyértelmű a forrás. A pontos méretet a mérések alapján hangolom.

A visszakeresés PostgreSQL-en belül történik. A szöveges keresés (`tsvector`, magyar szótövezéssel) a pontos szakkifejezéseket találja meg, a pgvector-alapú szemantikus keresés a jelentésbeli hasonlóságot. A két találati listát Reciprocal Rank Fusion fésüli össze. A szöveges keresés a szomszédos részletekkel Kötelező, a beágyazás (embedding) és a hibrid összefésülés Ajánlott, és harmadik változatként a kutatási összehasonlításba is bekerülhet.

### Kutatási kérdések

| Vizsgálat | Összehasonlított változatok | Mért értékek |
| --- | --- | --- |
| Generálás kontextusa | Teljes dokumentum, illetve RAG | Sémabeli érvényesség, forráshoz köthetőség, tartalmi helyesség, megválaszolhatóság, referencia-válasz helyessége, ismétlődés, kézi javítási igény, késleltetés, tokenfelhasználás |
| Rövid válaszok értékelése | AI-pontszám, illetve kézi pontszám | Egyezési arány, a bizonytalansági jelzés pontossága |
| Feladatsor-összeállítás | Véletlenszerű, illetve feltételes | Témalefedettség, ismétlés, teljesíthetőség, összeállítási idő |

### Technológiai irány

| Terület | Jelölt technológia / megközelítés | Megfontolás oka | Nyitott kérdés / kockázat |
| --- | --- | --- | --- |
| Alkalmazás | SvelteKit, TypeScript | Egy kódbázis, később Capacitorral natív alkalmazás | A natív apphoz a logikát API-végpontokon is elérhetővé kell tenni. |
| Adat és hitelesítés | PostgreSQL, Prisma, Zod, Better Auth | Típusos, validált adatfolyam és kész bejelentkezés | — |
| Konverzió | Saját konverter-interfész, először .txt | Formátumonként bővíthető | A belső formátum szerkezete. |
| Visszakeresés | PostgreSQL szöveges keresés, kiegészítve pgvectorral és Reciprocal Rank Fusionnel | Nem kell külön szolgáltatás, a pontos és a jelentésbeli egyezés is lefedett | Magyar szótövezés minősége, a beágyazási modell kiválasztása. |
| AI | Saját, vékony AI-réteg (`LlmProvider` interfész), első megvalósítás a Vercel AI SDK-val, Zod-validált kimenettel | Az alkalmazásnak egyszeri, strukturált kimenetű hívások kellenek, ágensciklus nem. A modell és a keretrendszer cserélhető marad. | A DeepSeek Harness (a témavezető javaslata) ágensfuttató környezet, fejlesztői előzetes változat, visszafelé nem kompatibilis változásokkal, ezért kísérleti adapterként tervezem. Modelljelöltek egy Claude modell és a DeepSeek V4-Pro, a döntés a prototípus mérése után születik. |
| Tesztelés és futtatás | Vitest, Playwright, Docker Compose | Determinisztikus tesztek, reprodukálható környezet | — |

### Kezdeti architektúravázlat

```mermaid
flowchart LR
  U[Felhasználó] --> UI[Svelte UI]
  UI --> S[SvelteKit szerver + Zod]
  S --> CORE[Tartományi mag]
  CORE --> CONV[Konverterek]
  S --> R[Visszakeresés - FTS + pgvector] --> P
  S --> AI[AI-réteg - LlmProvider] --> EXT[Külső LLM API]
  S --> P[Prisma] --> D[(PostgreSQL)]
  EV[Értékelési szkript] --> CORE
  EV --> AI
```

### Kezdeti adatmodell

Az adatmodell középpontjában a tananyag verziózott szerkezete áll, mert erre épül a forráskötés és az érvénytelenítés. Minden kérdés egy konkrét verziójú részlethez kötődik, a gyakorlás és a generálás pedig minden olyan adatot eltárol, amely az eredmény reprodukálásához szükséges. Az ábra csak a legfontosabb mezőket mutatja, a hitelesítés táblái a Better Auth sémájából származnak.

```mermaid
erDiagram
  User ||--o{ Material : "tulajdonol"
  User ||--o{ LibraryEntry : "könyvtár"
  Material ||--o{ LibraryEntry : "szerepel"
  Material ||--o{ MaterialVersion : "verziók"
  Material |o--o{ Material : "bővítmény"
  MaterialVersion ||--o{ Chapter : "fejezetek"
  Chapter ||--o{ Chunk : "részletek"
  User ||--o{ QuestionBank : "gazda"
  Material ||--o{ QuestionBank : "ráépül"
  QuestionBank ||--o{ Question : "tartalmaz"
  Chunk ||--o{ Question : "forrás"
  GenerationRun ||--o{ Question : "létrehozta"
  User ||--o{ ExerciseSet : "gyakorol"
  Material ||--o{ ExerciseSet : "témája"
  ExerciseSet ||--o{ ExerciseItem : "elemek"
  Question ||--o{ ExerciseItem : "szerepel"
  ExerciseItem ||--o| Answer : "válasz"
  Question ||--o{ Report : "jelentés"
  User ||--o{ Notification : "értesítés"

  Material {
    uuid id PK
    uuid ownerId FK
    enum visibility
    uuid currentVersionId FK
    uuid baseMaterialId FK "bővítménynél"
  }
  MaterialVersion {
    uuid id PK
    uuid materialId FK
    int versionNo
    enum status
  }
  Chapter {
    uuid id PK
    uuid versionId FK
    int ordinal
    string title
  }
  Chunk {
    uuid id PK
    uuid chapterId FK
    string key
    int ordinal
    text text
    string contentHash
    tsvector tsv
    vector embedding "opcionális"
  }
  LibraryEntry {
    uuid userId FK
    uuid materialId FK
  }
  QuestionBank {
    uuid id PK
    uuid userId FK "userId+materialId egyedi"
    uuid materialId FK
  }
  Question {
    uuid id PK
    uuid bankId FK
    uuid chunkId FK
    string chunkHash
    enum type
    text stem
    json options
    string correctAnswer
    text referenceAnswer
    json rubric
    enum difficulty
    enum status
    json aiOriginal
    string duplicateGroup
    uuid generationRunId FK
  }
  GenerationRun {
    uuid id PK
    enum mode "FULL vagy RAG"
    string model
    string promptVersion
    int tokens
    int latencyMs
    json rawOutput
  }
  ExerciseSet {
    uuid id PK
    uuid userId FK
    uuid materialId FK
    string seed
    json params
  }
  ExerciseItem {
    uuid setId FK
    uuid questionId FK
    int ordinal
  }
  Answer {
    uuid id PK
    uuid itemId FK
    text response
    float score
    json aiScores
    boolean needsReview
  }
  Report {
    uuid id PK
    uuid questionId FK
    enum type
  }
  Notification {
    uuid id PK
    uuid userId FK
    enum type
  }
```

**Forráskötés.** A kérdés nem a tananyagra, hanem egy adott verzió adott részletére hivatkozik, és a részlet tartalom-hash-ét is eltárolja. Így később is ellenőrizhető, hogy a kérdés pontosan melyik szövegből készült, és az a szöveg változott-e azóta.

**Érvénytelenítés.** Új verzió jóváhagyásakor a rendszer a részleteket a kulcsuk alapján párosítja az előző verzióval. Azonos hash esetén a kérdés automatikusan átkerül az új részletre, eltérő hash esetén `NEEDS_REVIEW` állapotba kerül, a megszűnt részlet kérdései pedig `INVALID` állapotúak lesznek. Ez minden olyan kérdésbankban megtörténik, amely az adott tananyagra épül.

**Bővítmény.** A tanuló saját bővítménye maga is egy Material, amely a `baseMaterialId` mezővel az eredetire mutat. Ezért a darabolás, a generálás és az érvénytelenítés külön logika nélkül rá is működik, az eredeti tananyag pedig változatlan marad.

**Reprodukálhatóság.** A gyakorlósor eltárolja a seedet, a paramétereket és a kiválasztott kérdéseket a sorrendjükkel együtt. A generálási futás a módot, a modellt, a promptverziót és a nyers kimenetet rögzíti, így a kutatási mérések a mentett kimenetekből is megismételhetők.

**Haladás.** A haladás külön tábla helyett az Answer rekordokból számolódik tananyagonként és fejezetenként. Ha ez lassúnak bizonyul, később gyorsítótárazó tábla vehető fel. A bővítmény fejezethez kötésének módja a 3. nyitott kérdés döntésétől függ.

### Megvalósíthatóság és technikai kockázatok

| Kockázat / feltételezés | A 2. félévre tervezett validáció | Tartalék megközelítés |
| --- | --- | --- |
| A kiválasztott modell az AI-rétegen keresztül stabilan ad strukturált kimenetet. | Korai prototípus egy generálási folyamattal, a jelölt modellek összevetésével. | Másik modell ugyanazon az interfészen. A DeepSeek Harness kísérleti adapterként kipróbálható. |
| A magyar szótövezés és a beágyazás elég jó visszakeresést ad. | Kézzel jelölt releváns részletpárokon mért találati pontosság. | Csak szomszédos részletek és szöveges keresés. |
| Az LLM sémahelyes magyar kérdéseket ad, helyes részlethivatkozással. | Mérés egy fejezeten. | Szigorúbb prompt, a részletek egyértelmű azonosítása a promptban. |
| A részletek két verzió között megbízhatóan párosíthatók. | Tipikus módosítások utáni érvénytelenítés ellenőrzése. | Szöveghasonlóság alapú párosítás. |
| Egy megosztott tananyag módosítása sok kérdésbankot érint. | Érvénytelenítési idő mérése több felhasználóval. | Háttérfeladatban futó érvénytelenítés. |
| A kísérletek az LLM változása miatt nem reprodukálhatók. | A modell- és promptverzió és a nyers kimenet rögzítése. | Kiértékelés a mentett kimenetekből. |
