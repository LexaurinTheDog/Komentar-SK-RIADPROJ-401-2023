# Kapitola komentára 03 — Tretia časť — Riadenie projektov metódou agile (§ 11 – § 15)

#### RIADENIE PROJEKTOV A ZMENOVÝCH POŽIADAVIEK V PROJEKTE METÓDOU AGILE

### § 11

**Znenie predpisu:**

> (1) Riadenie projektu metódou agile je možné začať, ak sú určení vhodní kandidáti na produktového vlastníka alebo tím produktových vlastníkov tak, že ich činnosťou je počas realizácie projektu možné zabezpečiť
>
> a) produktový manažment,
>
> b) zber a vyhodnocovanie spätnej väzby k elektronickej službe podľa osobitného predpisu[4] a
>
> c) organizačné a procesné zabezpečenie elektronizácie agendy verejnej správy podľa osobitného predpisu.[5]
>
> (2) Riadenie projektu metódou agile sa nevzťahuje na projekt
>
> a) konzultačných prác a poradenstva,
>
> b) obmeny a nákupu hardvéru,
>
> c) s inkrementom nad 1 000 000 eur alebo
>
> d) do ktorého nie je zapojený koncový používateľ.
>
> (3) Pri riadení projektu metódou agile sa na dosiahnutie prínosu pre koncového používateľa uplatňujú základné zásady zamerané na všeobecné využitie prvkov metódy agile v projektovom riadení, ktorými sú
>
> a) zameranie na potreby koncových používateľov,
>
> b) iteratívne a inkrementálne nasadenie,
>
> c) zlepšovanie procesov.
>
> (4) Základné pravidlá, ktoré sa uplatňujú počas celého projektu sú
>
> a) definovanie používateľských potrieb,
>
> b) uprednostňovanie funkčných prototypov,
>
> c) používanie existujúcej infraštruktúry a
>
> d) využívanie existujúcich riešení.

*Poznámka pod čiarou:* [4] § 11 vyhlášky č. 547/2021 Z. z.

*Poznámka pod čiarou:* [5] § 12 vyhlášky č. 547/2021 Z. z.

Paragraf 11, ktorý nemá vlastný nadpis, otvára úpravu metódy agile a plní funkciu jej všeobecnej časti: určuje vstupnú podmienku, negatívne vymedzuje pôsobnosť a formuluje zásady a pravidlá, ktoré sa uplatňujú počas celého projektu. Hoci nadpis skupiny paragrafov hovorí aj o zmenových požiadavkách v projekte, ustanovenia § 11 až § 15 sa týkajú predovšetkým projektu; zmeny sa pri agilnej metóde riešia úpravou produktového zoznamu (§ 14 ods. 21).

Odsek 1 podmieňuje začatie agilného riadenia tým, že sú určení vhodní kandidáti na produktového vlastníka alebo tím produktových vlastníkov, ktorí dokážu zabezpečiť produktový manažment (§ 2 ods. 1 písm. u) a § 2 ods. 6), zber a vyhodnocovanie spätnej väzby k elektronickej službe a organizačné a procesné zabezpečenie elektronizácie agendy. Poznámky [4] a [5] odkazujú na § 11 a § 12 vyhlášky č. 547/2021 Z. z. Bez obsadenia roly produktového vlastníka teda agilnú metódu nemožno použiť.

Odsek 2 vylučuje agilnú metódu pri štyroch typoch projektov: konzultačných prácach a poradenstve, obmene a nákupe hardvéru, projekte s inkrementom nad 1 000 000 eur a projekte, do ktorého nie je zapojený koncový používateľ. Prvé dve skupiny nemajú charakter iteratívneho vývoja produktu, tretia nadväzuje na kategorizačný limit podľa § 4 ods. 4 a štvrtá vychádza z toho, že bez spätnej väzby používateľa agilný prístup stráca zmysel. Na takéto projekty sa uplatní metóda waterfall podľa § 5 až § 10.

Odsek 3 formuluje tri základné zásady – zameranie na potreby koncových používateľov, iteratívne a inkrementálne nasadenie a zlepšovanie procesov – a odsek 4 štyri pravidlá: definovanie používateľských potrieb, uprednostňovanie funkčných prototypov, používanie existujúcej infraštruktúry a využívanie existujúcich riešení. Posledné dve pravidlá majú aj hospodársky rozmer, lebo bránia duplicitnému vývoju a nákupu infraštruktúry; pri výbere riešenia by ich mal objednávateľ preukázateľne zohľadniť.

Príklad: Úrad chce agilne obnoviť serverovú infraštruktúru bez zmeny aplikácií. Keďže ide o obmenu hardvéru, agilná metóda je vylúčená a projekt sa riadi metódou waterfall.

### § 12 — Prípravná fáza projektu

**Znenie predpisu:**

> (1) Prípravná fáza projektu je zameraná na oboznámenie sa s aktuálnym stavom produktu projektu ako aj s potrebami koncového používateľa, z ktorých vychádzajú funkčné a nefunkčné požiadavky a tiež technológiou, ktorá je použitá na riešenie. V prípravnej fáze projektu sa vylúčia nepotrebné funkcionality a určí spôsob riešenia na tie požiadavky, ktorých implementácia prinesie oproti implementácii iných požiadaviek väčší prínos.
>
> (2) Súčasťou prípravnej fázy projektu je zavedenie organizačného riadenia, ktoré tvorí produktový tím zložený z produktových vlastníkov a projektový tím.
>
> (3) Úlohou produktového tímu je ušetrenie času z dôvodu zohľadnenia skutočných potrieb používateľa, zníženie rizika nesprávne zvolenej stratégie implementácie, minimalizácia nepotrebných funkcionalít a potenciálne zníženie nákladov. Produktový tím tiež v reakcii na správanie sa používateľov zabezpečuje tieto úlohy:
>
> a) kontinuálne zlepšovanie znalosti o používateľoch a ich potrebách,
>
> b) identifikáciu používateľských problémov a ich riešenie,
>
> c) overovanie návrhu riešení,
>
> d) priorizáciu požiadaviek.
>
> (4) Projektový tím, do ktorého patria aj členovia produktového tímu, obsahuje tieto roly:
>
> a) projektový manažér,
>
> b) IT analytik alebo biznis analytik,
>
> c) IT architekt,
>
> d) manažér kvality, ak je to potrebné,
>
> e) manažér IT prevádzky, ak je to potrebné,
>
> f) biznis vlastník,
>
> g) UX dizajnér,
>
> h) manažér kybernetickej a informačnej bezpečnosti, ak je to potrebné,
>
> i) iná špecifická rola, ak je to potrebné.
>
> (5) Členom projektového tímu sa na riadenie a implementáciu projektu vyčlení najmenej 80 % z fondu pracovného času.
>
> (6) Jednorazovým projektovým výstupom prípravnej fázy projektu je používateľský prieskum (A-01).
>
> (7) Priebežnými projektovými výstupmi prípravnej fázy projektu sú
>
> a) Vízia produktu (A-02),
>
> b) Produktové iniciatívy (A-03),
>
> c) Používateľská cesta (A-04),
>
> d) Priorizované používateľské oblasti (A-05),
>
> e) Produktová mapa (A-06),
>
> f) Produktový zoznam požiadaviek (A-07) obsahujúci priorizované používateľské oblasti a priorizované používateľské príbehy,
>
> g) Mapa používateľských príbehov (A-08) s ohraničením minimálneho životaschopného produktu,
>
> h) Aktualizované údaje o e-Government komponentoch v centrálnom metainformačnom systéme verejnej správy (A-09), vrátane architektonických modelov.
>
> (8) Podľa výsledkov používateľského prieskumu sa určí vízia produktu a produktová iniciatíva.
>
> (9) Vízia produktu je vyhlásenie, ktoré opisuje
>
> a) súčasný stav, kľúčových partnerov, konkurenčné výhody a jeho špecifiká,
>
> b) koncových používateľov a ich potreby,
>
> c) budúci stav a riešenie používateľských problémov.
>
> (10) Účelom používania produktovej iniciatívy je definovať a sledovať pokrok cez konkrétne kvantifikovateľné ukazovatele, zabezpečiť jednotné smerovanie zúčastnených aktérov projektu, jasné priority, plynulé a udržateľné napredovanie projektu.
>
> (11) Na základe používateľského prieskumu, vízie produktu a produktovej iniciatívy sa vytvorí používateľská oblasť, používateľská cesta,[6] produktová mapa a produktový zoznam požiadaviek.
>
> (12) Používateľská oblasť poskytuje informácie o jednotlivých všeobecne zadefinovaných požiadavkách a obsahuje
>
> a) dátum vytvorenia,
>
> b) názov vystihujúci cieľ,
>
> c) produktového vlastníka zodpovedného za používateľskú oblasť,
>
> d) výstižný a zrozumiteľný opis obsahujúci pomenovanie koncového používateľa, činnosti, ktorú vykonáva, navrhovaného riešenia, ktoré použije, hodnoty rozdielu od konkurencie, súčasného riešenia alebo neexistujúceho riešenia,
>
> e) merateľné benefity zrealizovanej používateľskej oblasti,
>
> f) metriky pre meranie špecifického výsledku,
>
> g) nefunkčné požiadavky súvisiace s používateľskou oblasťou.
>
> (13) Pri tvorbe produktovej mapy sa postupuje tak, že jednotlivé používateľské oblasti a nefunkčné požiadavky sa plánujú okolo daných míľnikov v zmysle ich naplnenia a zohľadňujú sa v nej dátumy, dopredu dohodnuté alebo externými vplyvmi ovplyvnené míľniky. Produktová mapa sa pravidelne aktualizuje a zohľadňuje aktuálne priority a samotný pokrok projektu.
>
> (14) V prípravnej fáze projektu je produktová mapa orientačná a slúži ako vstup do ďalších fáz. Experimentálna fáza projektu potvrdí správnosť zasadenia jednotlivých používateľských oblastí do času a zvýši presnosť produktovej mapy. Rovnaký postup sa uplatní v realizačnej fáze projektu, kedy je mapa aktualizovaná na základe reality pri implementácii.
>
> (15) V prípravnej fáze sa realizuje kategorizácia používateľskej oblasti, pričom kategórie používateľských oblastí podľa veľkosti sú
>
> a) používateľská oblasť do 20 000 eur vrátane,
>
> b) stredná používateľská oblasť nad 20 000 eur do 100 000 eur vrátane,
>
> c) veľká používateľská oblasť nad 100 000 eur do 500 000 eur vrátane a
>
> d) veľmi veľká používateľská oblasť nad 500 000 eur do 800 000 eur alebo
>
> e) sa kategória určí iným obdobným spôsobom, ak je to potrebné.
>
> (16) Priorizácia používateľských oblastí sa zabezpečuje pravidelne. Pri priorizácii produktový vlastník prihliada na nové položky a všetky existujúce položky, ktorými sú
>
> a) základné funkcionality nevyhnutné pre produkt,
>
> b) požiadavky, ktoré výrazne vylepšujú produkt, ale nie sú kritické pre jeho samotné fungovanie,
>
> c) požiadavky, ktoré nemajú zásadný vplyv na konečný produkt,
>
> d) požiadavky s nízkou prioritou, ktoré sa po dohode nebudú implementovať.

*Poznámka pod čiarou:* [6] § 6 vyhlášky č. 547/2021 Z. z.

Paragraf 12 upravuje prípravnú fázu projektu riadeného metódou agile. Na rozdiel od prípravnej a iniciačnej fázy metódy waterfall (§ 5), ktorá smeruje k podrobnej špecifikácii a obstarávaniu, je agilná prípravná fáza zameraná na pochopenie potrieb koncového používateľa a na určenie, ktoré požiadavky prinesú najväčší prínos; nepotrebné funkcionality sa majú vylúčiť už na začiatku (ods. 1).

Odseky 2 až 5 upravujú organizačné riadenie. Tvorí ho produktový tím zložený z produktových vlastníkov a projektový tím. Produktový tím má šetriť čas a náklady zohľadnením skutočných potrieb, znižovať riziko nesprávnej stratégie a priebežne zlepšovať poznanie používateľov, identifikovať ich problémy, overovať návrhy a prioritizovať požiadavky (ods. 3). Projektový tím má deväť rolí, z ktorých projektový manažér, IT alebo biznis analytik, IT architekt, biznis vlastník a UX dizajnér sú povinné; manažér kvality, manažér IT prevádzky, manažér kybernetickej a informačnej bezpečnosti a iné roly sa obsadzujú podľa potreby (ods. 4). Oproti § 5 ods. 13 je UX dizajnér pri agilnej metóde obligatórny. Odsek 5 vyžaduje, aby členovia projektového tímu venovali projektu najmenej 80 % fondu pracovného času – ide o významnú personálnu požiadavku, ktorá zabezpečuje kontinuitu iterácií.

Odsek 6 určuje jediný jednorazový výstup fázy – používateľský prieskum (A-01) – a odsek 7 osem priebežných výstupov: víziu produktu (A-02), produktové iniciatívy (A-03), používateľskú cestu (A-04), prioritizované používateľské oblasti (A-05), produktovú mapu (A-06), produktový zoznam požiadaviek (A-07), mapu používateľských príbehov s ohraničením minimálneho životaschopného produktu (A-08) a aktualizované údaje o e-Government komponentoch (A-09). Odseky 8 až 14 opisujú ich obsah a vzájomnú nadväznosť: z prieskumu vychádza vízia a produktová iniciatíva, z nich používateľská oblasť, cesta (poznámka [6] odkazuje na § 6 vyhlášky č. 547/2021 Z. z.), produktová mapa a zoznam požiadaviek. Používateľská oblasť má sedem povinných náležitostí vrátane zodpovedného produktového vlastníka, merateľných benefitov a metrík (ods. 12). Produktová mapa je v prípravnej fáze len orientačná a spresňuje sa v experimentálnej a realizačnej fáze (ods. 13 a 14).

Odsek 15 zavádza kategorizáciu používateľských oblastí podľa veľkosti – do 20 000 eur, nad 20 000 do 100 000 eur, nad 100 000 do 500 000 eur a nad 500 000 do 800 000 eur – s možnosťou určiť kategóriu aj iným obdobným spôsobom. Odsek 16 upravuje pravidelnú prioritizáciu do štyroch úrovní, od nevyhnutných funkcionalít po požiadavky, ktoré sa po dohode nebudú implementovať.

Príklad: Používateľská oblasť „podanie žiadosti o dávku cez mobil“ odhadnutá na 120 000 eur patrí do kategórie veľkej používateľskej oblasti; produktový vlastník ju zaradí medzi základné funkcionality a v produktovej mape ju naviaže na míľnik spustenia služby.

### § 13 — Experimentálna fáza projektu

**Znenie predpisu:**

> (1) Cieľom experimentálnej fázy projektu je spresniť používateľské oblasti a z nich vychádzajúce funkčné a nefunkčné požiadavky tak, že je možné vytvoriť prototyp, minimalizovať riziká spojené s implementáciou, spresniť odhady a určiť minimálny životaschopný produkt. Cieľom experimentálnej fázy projektu nie je dodanie hotového riešenia. Medzi zistenia experimentálnej fázy projektu patrí
>
> a) identifikácia, ktoré údaje sú indikátorom pokroku v projekte a aké metriky sa na sledovanie použijú,
>
> b) overenie identifikovaných zúčastnených potrebných rol,
>
> c) určenie technológií a postupov,
>
> d) znalosť o cieľovom produkte a porozumenie požiadavkám koncových používateľov,
>
> e) spresnenie finančnej náročnosti,
>
> f) spresnenie časovej náročnosti implementácie cieľového produktu,
>
> g) identifikácia závislosti na externých subjektoch, externých informačných systémoch alebo odhalenie medziprojektových a medzirezortných povinností,
>
> h) rozhodnutie o pokračovaní v ďalšej fáze projektu alebo o ukončení projektu.
>
> (2) Výstupmi experimentálnej fázy projektu sú
>
> a) aktualizované priebežné projektové výstupy
>
> 1. zmenená vízia produktu (A-02), ak je to potrebné,
>
> 2. pridané, zmenené alebo upresnené produktové iniciatívy (A-03),
>
> 3. aktualizovaná používateľská cesta (A-04),
>
> 4. pridané, zmenené alebo upresnené používateľské oblasti (A-05),
>
> 5. aktualizovaná produktová mapa (A-06),
>
> 6. produktový zoznam požiadaviek (A-07) obsahujúci priorizované používateľské oblasti a priorizované používateľské príbehy,
>
> 7. mapa používateľských príbehov (A-08) s ohraničením minimálneho životaschopného produktu,
>
> 8. aktualizované údaje o e-Government komponentoch v centrálnom metainformačnom systéme verejnej správy (A-09), vrátane architektonických modelov.
>
> b) jednorazové projektové výstupy projektu
>
> 1. Iniciálny grafický návrh (A-10) vypracovaný podľa osobitného predpisu[3] a
>
> 2. Prototyp (A-11) jednorazový výstup na vybrané časti funkčných požiadaviek cieľového produktu, ktoré majú overiť uskutočniteľnosť vybraných funkcionalít a správnosť smerovania alebo
>
> 3. Overenie konceptu (A-12), ktorým je jednorazový výstup na vybrané časti nefunkčných požiadaviek cieľového produktu alebo
>
> 4. Demonštratívny produkt (A-13) na ukážku uskutočniteľnosti projektu.
>
> (3) Produktový zoznam požiadaviek tvoria používateľské oblasti a používateľské príbehy.
>
> (4) Používateľský príbeh obsahuje požiadavku koncového používateľa. Spôsob riešenia je obsiahnutý v úlohách, ktoré z opisu vyplynú. Používateľský príbeh obsahuje používateľskú rolu, jeho aktivitu a účel aktivity viazaný na biznisovú hodnotu. Pre každý používateľský príbeh sa určia akceptačné kritéria, ktoré definujú, kedy je cieľ z pohľadu produktového vlastníka splnený a akceptovateľný. Na nefunkčnú požiadavku sa prvá až štvrtá veta použijú rovnako.
>
> (5) Mapa používateľských príbehov slúži pre vizualizáciu jednotlivých súvislostí medzi používateľskými príbehmi. Cieľom mapy používateľských príbehov je
>
> a) identifikácia nedostatkov a chýbajúcich častí funkcionality, ktoré nie sú viditeľné pri požiadavkách s malou podrobnosťou,
>
> b) vysvetlenie globálneho pohľadu pri zameraní sa na jednotlivé čiastkové používateľské príbehy,
>
> c) zlepšenie synchronizácie medzi projektovými tímami,
>
> d) identifikáciu závislostí,
>
> e) identifikáciu alternatívnych možností.
>
> (6) Vizualizácia mapy používateľských príbehov obsahuje
>
> a) horizontálne členenie, ktoré obsahuje používateľskú cestu a používateľské oblasti,
>
> b) vertikálne členenie, kde každá používateľská oblasť obsahuje používateľské príbehy potrebné na jeho uskutočnenie; časť používateľských oblastí a používateľských príbehov je definovaná ako minimálny životaschopný produkt.
>
> (7) Vytvorenie prototypu, overenie konceptu alebo demonštratívneho produktu a iniciálneho grafického návrhu podľa osobitného predpisu[3] slúži na spresnenie zadania s cieľom pozitívneho vplyvu na odhadovaný čas, cenu a obsah. Prototyp sa vytvára z výstupov prípravnej fázy projektu a najprioritnejšie požiadavky sa implementujú tak, že na základe vytvoreného prototypu je možné vyhodnotiť experimentálnu fázu projektu.
>
> (8) Experimentálna fáza projektu sa ukončí vypracovaním priebežných výstupov projektu a jednorazových výstupov projektu. Produktový tím na základe výstupov rozhoduje o pokračovaní do realizačnej fázy životného cyklu projektu alebo o ukončení projektu.

*Poznámka pod čiarou:* [3] Vyhláška Ministerstva investícií, regionálneho rozvoja a informatizácie Slovenskej republiky č. 547/2021 Z. z. o elektronizácii agendy verejnej správy.

Paragraf 13 upravuje experimentálnu fázu projektu, ktorá je typickým prvkom agilnej metódy a nemá priamy ekvivalent pri metóde waterfall. Jej cieľom je spresniť používateľské oblasti a z nich vyplývajúce požiadavky tak, aby bolo možné vytvoriť prototyp, minimalizovať riziká, spresniť odhady a určiť minimálny životaschopný produkt; vyhláška výslovne uvádza, že cieľom nie je dodanie hotového riešenia (ods. 1).

Odsek 1 vymenúva osem okruhov zistení: metriky pokroku, overenie potrebných rolí, určenie technológií a postupov, porozumenie produktu a požiadavkám, spresnenie finančnej a časovej náročnosti, identifikáciu závislostí na externých subjektoch a systémoch a napokon rozhodnutie o pokračovaní alebo ukončení projektu (písm. h). Experimentálna fáza je teda aj bodom, v ktorom sa projekt môže riadene zastaviť, ak sa ukáže ako neuskutočniteľný alebo nehospodárny.

Odsek 2 rozlišuje aktualizované priebežné výstupy (A-02 až A-09) a jednorazové výstupy: Iniciálny grafický návrh (A-10) podľa vyhlášky č. 547/2021 Z. z. (poznámka [3]) a jeden z alternatívnych výstupov overenia – Prototyp (A-11) pre funkčné požiadavky, Overenie konceptu (A-12) pre nefunkčné požiadavky alebo Demonštratívny produkt (A-13). Spojka „alebo“ medzi bodmi 2 až 4 naznačuje, že postačuje jedna z foriem overenia podľa charakteru projektu, čo zodpovedá aj § 4 ods. 6 písm. d), podľa ktorého sa v experimentálnej fáze aspoň prvého inkrementu overuje použiteľnosť a životaschopnosť riešenia.

Odseky 3 až 6 opisujú nástroje práce s požiadavkami. Produktový zoznam tvoria používateľské oblasti a príbehy (ods. 3). Používateľský príbeh obsahuje rolu používateľa, jeho aktivitu a účel viazaný na biznisovú hodnotu a ku každému sa určia akceptačné kritériá; rovnako sa postupuje pri nefunkčných požiadavkách (ods. 4). Mapa používateľských príbehov má odhaliť chýbajúce funkcionality, závislosti a alternatívy a zlepšiť synchronizáciu tímov (ods. 5); horizontálne zobrazuje používateľskú cestu a oblasti, vertikálne príbehy a vymedzuje minimálny životaschopný produkt (ods. 6). Odseky 7 a 8 určujú, že prototyp sa vytvára z výstupov prípravnej fázy s implementáciou najprioritnejších požiadaviek a že o pokračovaní do realizačnej fázy alebo o ukončení projektu rozhoduje produktový tím. Výstupy experimentálnej fázy podliehajú aj verejnému pripomienkovaniu pred obstarávaním podľa § 4 ods. 11.

Príklad: Pri projekte elektronickej evidencie sa v experimentálnej fáze vytvorí prototyp kľúčového formulára a overenie konceptu výkonnosti integrácie s externým registrom. Ak overenie preukáže, že integrácia nie je v plánovanom čase uskutočniteľná, produktový tím môže rozhodnúť o ukončení projektu.

### § 14 — Realizačná fáza projektu

**Znenie predpisu:**

> (1) Účelom realizačnej fázy projektu je dodanie produktu na základe výstupov z experimentálnej fázy projektu. Pred začatím realizačnej fázy projektu projektový tím určí dĺžku iterácií, ktorá trvá dva až štyri týždne a ktorá sa počas trvania projektu môže zmeniť.
>
> (2) Každá iterácia obsahuje najmä
>
> a) plánovanie a začiatok iterácie,
>
> b) vývoj a testovanie,
>
> c) spresnenie a priorizáciu produktového zoznamu požiadaviek,
>
> d) vyhodnotenie a ukončenie iterácie,
>
> e) optimalizáciu a retrospektívu.
>
> (3) Realizačná fáza projektu začína nultou iteráciou, ktorá môže vychádzať z experimentálnej fázy a priamo na ňu nadväzovať, alebo sa využije na nastavenie alebo doplnenie prostredí, technológií alebo členov tímu tak, že je možné začať s realizáciou v prvej iterácii.
>
> (4) Prvá aktivita každej iterácie je naplánovanie jej obsahu z pohľadu výsledku. Produktový vlastník a projektový tím objednávateľa a dodávateľa prechádzajú produktovým zoznamom požiadaviek smerom od najprioritnejšej, prvej položky. Výber položky spočíva v odsúhlasení si výsledku implementácie na základe jej odôvodnenia produktovým vlastníkom. Projektový tím túto položku vyvíja a dodáva v súlade s akceptačnými kritériami. Do iterácie je možné zaradiť viac položiek a vzájomne si obsah iterácie potvrdiť.
>
> (5) Časťou plánovania je rozloženie jednotlivých používateľských príbehov na úlohy, ktoré vykonáva projektový tím. Každý používateľský príbeh obsahuje aspoň jednu úlohu.
>
> (6) Súčasťou iterácie je oprava chýb a dodatočné testovanie.
>
> (7) Dohodnuté položky iterácie môže počas trvania iterácie projektový tím meniť len v nevyhnutných a odôvodnených prípadoch.
>
> (8) Počas prebiehajúcej iterácie projektový tím denne konzultuje realizované činnosti, plánované činnosti a obmedzenia spomaľujúce členov projektového tímu.
>
> (9) Počas prebiehajúcej iterácie sa produktovým vlastníkom a produktovým tímom identifikujú informácie o
>
> a) potrebe doplnenia vybraných požiadaviek počas plánovania,
>
> b) stave plnenia požiadavky,
>
> c) závislosti jednotlivých požiadaviek,
>
> d) potrebe doplnenia nefunkčných požiadaviek,
>
> e) vhodnosti realizácie požiadavky v nasledujúcej iterácii.
>
> (10) Produktový vlastník priebežne priorizuje, dopĺňa, nahrádza alebo odstraňuje položky produktového zoznamu okrem tých, ktoré sú súčasťou prebiehajúcej iterácie. Pri viacerých tímoch sa zohľadní vzájomné ovplyvňovanie v rámci dohodnutých výsledkov prebiehajúcich iterácií s plánovaným obsahom budúcich iterácií.
>
> (11) Výsledkom iterácie je súbor akceptovaných požiadaviek vo forme inkrementu, ktorý je zdokumentovaný, otestovaný, spĺňa kritéria zadané produktovým vlastníkom, technické kritéria nastavené projektovým tímom, pravidlá a predpisy prostredia. Inkrement sa nasadzuje do prostredia, ktoré zodpovedá produkčnému prostrediu alebo na vopred dohodnuté prostredie pre ďalšie testovanie, ktoré nie je súčasťou iterácie.
>
> (12) Počas vývoja iterácie sa vykonávajú
>
> a) vývoj a testovanie (A-15),
>
> b) zavedenie akceptačných kritérií (A-14),
>
> c) školenie personálu (A-16),
>
> d) dokumentácia (A-17).
>
> (13) Počas projektu sa vykonajú
>
> a) testovanie požiadaviek počas prebiehajúcej iterácie,
>
> b) integračné testovanie počas nasledujúcej iterácie, ku ktorému môže dôjsť až po akceptácii všetkých súvisiacich požiadaviek vyvíjaných inými tímami v rozdielnych iteráciách; úlohou tímu produktových vlastníkov je minimalizovať časové rozdiely zaradenia do súbežných iterácií,
>
> c) testovanie produktovým vlastníkom počas nasledujúcej iterácie, pri ktorej sa overuje splnenie požiadaviek a ich akceptačných kritérií produktovým vlastníkom a okrem kontroly správnosti akceptácie slúži aj ako zdroj informácií pre plánovanie nasledujúcich iterácií a ovplyvnenie obsahu produktového zoznamu požiadaviek.
>
> (14) Projektové výstupy, ktoré sa vytvárajú priebežne a sú súčasťou iterácií sú
>
> a) aktualizované priebežné projektové výstupy
>
> 1. zmenená vízia produktu (A-02), ak je to potrebné,
>
> 2. pridané, zmenené alebo upresnené produktové iniciatívy (A-03),
>
> 3. aktualizovaná používateľská cesta (A-04),
>
> 4. pridané, zmenené alebo upresnené používateľské oblasti (A-05),
>
> 5. aktualizovaná produktová mapa (A-06),
>
> 6. produktový zoznam požiadaviek (A-07) obsahujúci priorizované používateľské oblasti a priorizované používateľské príbehy,
>
> 7. mapa používateľských príbehov (A-08) s ohraničením minimálneho životaschopného produktu,
>
> 8. aktualizované údaje o e-Government komponentoch v centrálnom metainformačnom systéme verejnej správy (A-09), vrátane architektonických modelov, aktualizovaný po každej iterácii.
>
> b) jednorazový projektový výstup, ktorý sa vytvára iba pre dokončenú iteráciu a v čase, ktorý je najbližšie k aktuálnemu vývoju danej časti iterácie je dokumentácia (A-17), ktorú tvoria aplikačná príručka, používateľská príručka, inštalačná príručka a pokyny na inštaláciu, konfiguračná príručka a pokyny pre diagnostiku, integračná príručka, prevádzkový opis a pokyny pre servis a údržbu, pokyny na obnovu pri výpadku alebo havárii, bezpečnostný projekt, údaje o monitorovaní úrovne poskytovaných služieb aktív informačnej technológie.
>
> (15) Zavedenie akceptačných kritérií definujúcich kvalitu naplnenia požiadavky slúži na posúdenie stavu požiadavky z pohľadu produktového vlastníka, ktorých realizáciou je požiadavka splnená. Medzi akceptačné kritériá patria zavedenie zdrojového kódu do repozitára, otestovanie, príprava testovacích scenárov, nasadenie na testovacie prostredie a ďalšie, ktoré si projektový tím dohodne a ktoré zaručujú kvalitu dodávaného produktu z technicko-vývojového pohľadu pre každú iteráciu.
>
> (16) Akceptáciu požiadaviek, kontrolu splnenia jednotlivých akceptačných kritérií, celkovej funkčnosti a použiteľnosti zabezpečuje produktový vlastník. Požiadavka nie je akceptovaná ak
>
> a) nie sú naplnené všetky akceptačné kritériá,
>
> b) nie je dokončená,
>
> c) implementácia má závažné nedostatky,
>
> d) nie je prezentovateľná.
>
> (17) Ak produktový vlastník zistí, že napriek splneniu všetkých akceptačných kritérií a naplneniu požiadavky, nie je dosiahnutý predpokladaný výsledok, vytvorí novú požiadavku, ktorú zaradí do produktového zoznamu.
>
> (18) Výstupy retrospektívy sa zaznamenávajú, vyhodnocujú a sú súčasťou priebežného riešenia. Iterácia je ukončená vyhodnotením
>
> a) úspešnosti dodaných požiadaviek,
>
> b) interakcie tímu,
>
> c) dĺžky trvania iterácie,
>
> d) splnenia ukazovateľov.
>
> (19) Výstupom realizačnej fázy projektu je hotový a nasadený produkt Nasadenie do produkčnej prevádzky (A-18) a Akceptácia spustenia do produkčnej prevádzky (A-19). Po dohode je možné projekt ukončiť aj pred dodaním úplného produktového zoznamu požiadaviek. Súčasťou nasadeného, funkčného a priebežne schvaľovaného produktu je dokumentácia, ktorú projektový tím vytvára priebežne.
>
> (20) Realizačná fáza projektu je ukončená nasadením funkcionalít dostatočných pre splnenie produktových iniciatív a dosiahnutie kľúčových výsledkov a cieľov.
>
> (21) Zmenové požiadavky v projekte úpravou produktového zoznamu je možné realizovať riadeným spôsobom. Zoznam požiadaviek sa môže meniť a ovplyvňovať aj funkcionalitu dodaného produktu. Priebežným vyhodnotením iterácií a ich výstupov sa zabezpečí kvalita dosiahnutého výsledku. Zmeny produktového zoznamu požiadaviek prebiehajú
>
> a) zmenou poradia prostredníctvom priorizácie na základe produktovej mapy,
>
> b) pridaním novej požiadavky,
>
> c) navýšením počtu požiadaviek produktového zoznamu alebo
>
> d) výmenou pôvodnej požiadavky v produktovom zozname za novú s rovnakými nákladmi pri zachovaní celkového rozpočtu produktového zoznamu.

Paragraf 14 upravuje realizačnú fázu projektu riadeného metódou agile, v ktorej sa produkt dodáva v opakujúcich sa iteráciách na základe výstupov experimentálnej fázy. Ide o najpodrobnejšie ustanovenie agilnej časti, ktoré normatívne zachytáva bežné agilné postupy (plánovanie iterácie, denné konzultácie, akceptácia, retrospektíva).

Odsek 1 ukladá projektovému tímu určiť pred začatím fázy dĺžku iterácií v rozpätí dva až štyri týždne, ktorá sa môže počas projektu meniť. Odsek 2 určuje obsah každej iterácie (plánovanie, vývoj a testovanie, spresnenie a prioritizácia zoznamu, vyhodnotenie, optimalizácia a retrospektíva) a odsek 3 zavádza nultú iteráciu na nadviazanie na experimentálnu fázu alebo na prípravu prostredí, technológií a tímu. Odseky 4 a 5 opisujú plánovanie: produktový vlastník s tímami objednávateľa a dodávateľa prechádza zoznam od najprioritnejšej položky, dohodne výsledok a príbehy sa rozložia aspoň na jednu úlohu. Odseky 6 až 8 dopĺňajú, že súčasťou iterácie je oprava chýb, dohodnuté položky možno počas iterácie meniť len v nevyhnutných a odôvodnených prípadoch a tím denne konzultuje vykonanú a plánovanú prácu a prekážky.

Odseky 9 a 10 vymedzujú úlohy produktového vlastníka a produktového tímu počas iterácie: identifikujú potrebu doplnenia požiadaviek, stav plnenia, závislosti a vhodnosť zaradenia do ďalšej iterácie; produktový vlastník priebežne upravuje produktový zoznam s výnimkou položiek prebiehajúcej iterácie. Odsek 11 určuje výsledok iterácie – zdokumentovaný a otestovaný inkrement spĺňajúci kritériá, nasadený do prostredia zodpovedajúceho produkčnému alebo dohodnutého testovacieho prostredia. Treba ho čítať spolu s § 2 ods. 5, podľa ktorého sa doručený inkrement projektu nasadzuje na produkčné prostredie.

Odseky 12 až 14 vymenúvajú činnosti a výstupy: vývoj a testovanie (A-15), akceptačné kritériá (A-14), školenie personálu (A-16), dokumentáciu (A-17), testovanie v rámci iterácie, integračné testovanie a testovanie produktovým vlastníkom v nasledujúcej iterácii a priebežné výstupy A-02 až A-09. Dokumentácia (A-17) zahŕňa okrem príručiek aj pokyny na obnovu po havárii, bezpečnostný projekt (porovnaj § 8a) a údaje o monitorovaní úrovne služieb.

Odseky 15 až 18 upravujú akceptáciu. Akceptačné kritériá zahŕňajú najmä uloženie zdrojového kódu do repozitára, otestovanie, testovacie scenáre a nasadenie na testovacie prostredie (ods. 15). Akceptáciu zabezpečuje produktový vlastník; požiadavka sa neakceptuje, ak nie sú splnené všetky kritériá, nie je dokončená, má závažné nedostatky alebo nie je prezentovateľná (ods. 16). Ak napriek splneniu kritérií nie je dosiahnutý zamýšľaný výsledok, vytvorí sa nová požiadavka (ods. 17), čím sa oddeľuje zmluvné splnenie od vecného prínosu. Iterácia sa končí vyhodnotením úspešnosti, interakcie tímu, dĺžky a ukazovateľov (ods. 18).

Odseky 19 a 20 určujú výstup fázy – nasadenie do produkčnej prevádzky (A-18) a akceptáciu spustenia (A-19) – a umožňujú ukončiť projekt po dohode aj pred dodaním úplného produktového zoznamu, ak sú nasadené funkcionality dostatočné na splnenie produktových iniciatív a kľúčových výsledkov. Odsek 21 upravuje zmenové požiadavky v projekte pri agilnej metóde: realizujú sa riadene úpravou produktového zoznamu – zmenou poradia, pridaním novej požiadavky, navýšením počtu požiadaviek alebo výmenou požiadavky za novú s rovnakými nákladmi pri zachovaní celkového rozpočtu. Navýšenie počtu požiadaviek môže mať rozpočtový dosah, a preto treba vždy posúdiť, či zmena nenapĺňa znaky zmenovej požiadavky v projekte podľa § 2 ods. 1 písm. af).

Príklad: Produktový vlastník zistí, že funkcia vyhľadávania síce spĺňa všetky akceptačné kritériá, ale používatelia ju nevyužívajú. Požiadavku akceptuje a do produktového zoznamu zaradí novú požiadavku na úpravu vyhľadávania; zároveň z neho vyradí menej prioritnú požiadavku s rovnakými nákladmi, aby zostal zachovaný rozpočet.

### § 15 — Dokončovacia fáza projektu

**Znenie predpisu:**

> (1) Dokončovacia fáza projektu zahŕňa
>
> a) vyhodnotenie efektívnosti projektu,
>
> b) vyhodnotenie naplnení produktových vízií a iniciatív,
>
> c) vypracovanie porovnávacej štúdie počiatočného a koncového stavu,
>
> d) manažérske správy zahŕňajúce plány a odporúčania, najmä správu o získaných poznatkoch, ktorá obsahuje súhrn informácií o tom, ako je projekt riadený, aké ponaučenia a odporúčania z toho vyplývajú, plán prevádzky a plán monitorovania a hodnotenia po odovzdaní projektu, v ktorom sa určí plán, kedy a aké merania dosiahnutých prínosov a úspešnosti projektu sa zrealizujú po skončení projektu, odporúčanie nadväzných krokov,
>
> e) manažérske správy, reporty, zoznamy a požiadavky, najmä zoznam rizík a závislostí a vyhodnotenie všetkých zostávajúcich zaznamenaných rizík a závislostí, ktoré môžu ovplyvniť projektové výstupy v rámci ich ďalšej prevádzky v projektovom produkte,
>
> f) odporúčania nadväzných krokov, záznam z auditu kvality, zoznam otvorených otázok, vyhodnotenie všetkých zostávajúcich otvorených otázok, ktoré môžu ovplyvniť projektové výstupy v rámci ich ďalšej prevádzky v projektovom produkte, zoznam ponaučení, správa o výnimočnej situácii, správa o stave projektu a správa o ukončení dokončovacej fázy projektu.
>
> (2) Vytvorenie a finálnu aktualizáciu manažérskych výstupov v dokončovacej fáze projektu zabezpečuje projektový manažér objednávateľa, ak určenie zodpovednosti za vytvorenie a aktualizáciu jednotlivých výstupov dokončovacej fázy projektu v menovacích dekrétoch členov projektového tímu objednávateľa nie je určené inak.
>
> (3) Ak sú naplnené všetky úlohy a projektové zadania, projektový tím, ako aj všetky ostatné projektové zdroje sú uvoľnené.

Paragraf 15 upravuje dokončovaciu fázu projektu riadeného metódou agile. Zodpovedá dokončovacej fáze metódy waterfall (§ 7), avšak bez výslovne vymedzeného schvaľovania riadiacim výborom; dôraz kladie na vyhodnotenie efektívnosti projektu a naplnenia produktových vízií a iniciatív.

Odsek 1 vymenúva obsah fázy: vyhodnotenie efektívnosti projektu (písm. a), vyhodnotenie naplnenia produktových vízií a iniciatív (písm. b), porovnávaciu štúdiu počiatočného a koncového stavu (písm. c) a manažérske správy a ďalšie dokumenty (písm. d) až f)). Medzi nimi sú správa o získaných poznatkoch, plán prevádzky, plán monitorovania a hodnotenia po odovzdaní projektu s určením, kedy a aké merania prínosov sa vykonajú, zoznam a vyhodnotenie zostávajúcich rizík, závislostí a otvorených otázok, záznam z auditu kvality, zoznam ponaučení, správa o výnimočnej situácii, správa o stave projektu a správa o ukončení dokončovacej fázy. Obsahovo sa tak výstupy prekrývajú so zložkami M-02 podľa § 7 ods. 1 písm. b). Porovnávacia štúdia podľa písmena c) je špecifická pre agilnú metódu a nadväzuje na víziu produktu (§ 12 ods. 9), ktorá opisuje súčasný aj budúci stav.

Odsek 2 obsahuje rovnaké dispozitívne pravidlo o zodpovednosti ako § 7 ods. 2: výstupy vytvára a finálne aktualizuje projektový manažér objednávateľa, ak menovacie dekréty neurčia inak. Odsek 3 ustanovuje, že po splnení všetkých úloh a zadaní sa projektový tím a ostatné zdroje uvoľnia; na rozdiel od § 7 ods. 3 nevyžaduje rozhodnutie riadiaceho výboru na návrh projektového manažéra.

Ak ide o veľký projekt riadený agilne, po dokončovacej fáze sa uplatní aj monitorovanie a hodnotenie podľa § 10, ktorý sa vzťahuje na veľký projekt bez ohľadu na zvolenú metódu.

Príklad: Po ukončení agilného projektu portálu pre podnikateľov porovnávacia štúdia ukáže, že priemerný čas vybavenia podania sa skrátil z desiatich dní na tri; plán monitorovania určí, že meranie sa zopakuje po roku prevádzky.
