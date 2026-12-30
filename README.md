# World Population Analysis | Power BI

Interaktivní projekt v Microsoft Power BI zaměřený na analýzu vývoje světové populace v letech **1970–2022**.

Projekt vznikl v rámci mého praktického vzdělávání v datové analytice. Původní sestava byla postupně přepracována a její hlavní populační data nahrazena daty **World Bank**.

Výsledkem jsou dva interaktivní dashboardy umožňující porovnávat populační a demografické ukazatele mezi zeměmi a kontinenty.

## Cíl projektu

- Analyzovat historický vývoj světové populace.
- Porovnávat populaci jednotlivých zemí a kontinentů.
- Identifikovat pět nejlidnatějších a pět nejméně lidnatých zemí a území.
- Sledovat procentuální zastoupení mužů a žen.
- Vytvořit interaktivní geografické vizualizace.
- Umožnit filtrování podle roku, kontinentu a země.

## Zdroje dat

### World Bank

Hlavním zdrojem populačních údajů finální sestavy jsou data World Bank.

- **Zdroj:** [World Bank Open Data](https://data.worldbank.org/)
- **Období:** 1970–2022
- **Rozsah:** 217 zemí a území v datovém modelu
- **Sledované roky:** 1970, 1980, 1990, 2000, 2010, 2015, 2020 a 2022

Data byla připravena pro analytické zpracování v Power BI a propojena pomocí standardizovaných třípísmenných kódů zemí.

### Původní dataset Kaggle

Projekt původně vycházel z datasetu **World Population Dataset** od Sourava Banerjeeho, dostupného na [Kaggle](https://www.kaggle.com/datasets/iamsouravbanerjee/world-population-dataset).

Při následném přepracování byla hlavní populační data nahrazena daty World Bank. Původní dataset je proto uveden jako součást historie projektu, nikoliv jako hlavní zdroj finální analýzy.

### Demografická a pomocná data

Projekt dále obsahuje údaje o procentuálním zastoupení mužů a žen, hlavních městech, rozloze a geografickém zařazení zemí.

Část pomocných dat byla obnovena ze staršího datového modelu a následně upravována. Původ všech historických demografických hodnot není jednoznačně doložen.

## Ukázky dashboardů

### Celkový přehled (2022)

![Celkový přehled 2022](images/world-population-overview.png)

### Detailní pohled na Českou republiku (2022)

![Detailní pohled na Českou republiku 2022](images/world-population-detail.png)

## Obsah sestavy

### 1. Celkový přehled

- Populace podle šesti kontinentů.
- Průměrný podíl mužů a žen podle kontinentů.
- Top 5 zemí podle populace.
- Bottom 5 zemí a území podle populace.
- Interaktivní mapa Azure Maps s populačními bublinami.
- Kontrolní přehled počtu zemí s dostupnými daty.
- Výběr historického roku.

### 2. Detailní pohled

- Výběr kontinentu a konkrétní země.
- Populační KPI pro osm historických období.
- Graf procentuálního zastoupení mužů a žen.
- Geografická mapa s automatickým přiblížením.
- Barevné zvýraznění vybraných zemí.
- Tooltip s názvem země, ISO kódem, hlavním městem, rozlohou, hustotou zalidnění, podílem světové populace a demografickými ukazateli.

## Použité technologie

- Microsoft Power BI Desktop
- Power Query (M)
- DAX
- Datové modelování a relace
- Azure Maps
- Microsoft Excel
- Git a GitHub

## Zpracování dat a datový model

Během přepracování projektu byly provedeny následující činnosti:

1. Příprava a sjednocení populačních dat World Bank.
2. Kontrola názvů zemí, datových typů a chybějících hodnot.
3. Propojení tabulek pomocí kódů zemí.
4. Vytvoření dynamických DAX měr.
5. Ověření správnosti populačních a demografických výpočtů.
6. Úprava geografického mapování pomocí ISO kódů.
7. Odstranění nepotřebných tabulek z původního datového modelu.
8. Testování filtrů, interakcí a výsledků dashboardů.

### Geografické mapování

Pro přesnější rozpoznávání zemí v Azure Maps byl vytvořen samostatný sloupec `Země ISO pro mapu`.

Používá třípísmenné kódy, například:

| Země | ISO kód |
| --- | --- |
| Česká republika | CZE |
| Albánie | ALB |
| Írán | IRN |
| Rusko | RUS |
| Severní Korea | PRK |

Původní názvy zemí zůstaly zachovány pro filtry a tooltipy. ISO kódy umožňují spolehlivější geografické rozpoznávání některých států v Azure Maps.

## Struktura projektu

```text
world-population-analysis/
├── README.md
├── images/
│   ├── world-population-overview.png
│   └── world-population-detail.png
└── powerbi/
    └── World_Population_Analysis_final.pbix
```

Zdrojové Excel soubory jsou uchovávány lokálně a nejsou součástí veřejné verze repozitáře.

## Datové zdroje Power Query

Finální sestava používá následující zdroje:

| Dotaz | Zdroj |
| --- | --- |
| `WorldBank_data` | `world_bank_unified_powerbi_working.xlsx` |
| `Zeme_a_uzemi` | `world_bank_population_split.xlsx` |
| `Země11` | `Zeme11_World_Bank_CCA3_pracovni.xlsx` |
| `Muži_v (2)` | `Muzi_v_3_recovered.xlsx` |
| `Svetova_populace_WB` | Interní tabulka Power Query |

Dotazy `WorldBank_data` a `Zeme_a_uzemi` používají pevně zadané lokální cesty k Excel souborům.

Dotazy `Země11` a `Muži_v (2)` využívají parametr `DataFolderPath`.

Pomocná tabulka `Svetova_populace_WB` je uložena přímo v Power Query a není automaticky načítána z externího souboru.

## Jak otevřít projekt

1. Stáhněte nebo naklonujte GitHub repozitář.
2. Otevřete soubor `powerbi/World_Population_Analysis_final.pbix` v Microsoft Power BI Desktop.
3. Prohlížejte dashboardy **Celkový přehled** a **Detailní pohled**.
4. Pomocí průřezů vybírejte roky, kontinenty a země.

**Důležité:** Zdrojové Excel soubory nejsou součástí repozitáře. Pokud jsou data uložená v datovém modelu Power BI, lze sestavu prohlížet bez jejich okamžitého načtení. Aktualizace dat však vyžaduje dostupnost původních zdrojových souborů a správně nastavené cesty.

### Aktualizace dat

Pro aktualizaci dat je nutné:

1. Zajistit dostupnost všech čtyř zdrojových Excel souborů.
2. V Power Query ověřit a případně upravit pevné cesty v dotazech `WorldBank_data` a `Zeme_a_uzemi`.
3. Nastavit parametr `DataFolderPath` pro dotazy `Země11` a `Muži_v (2)`.
4. Použít **Zavřít a použít** a následně **Aktualizovat**.
5. Ověřit správnost načtených dat a vizualizací.

Bez původních zdrojových souborů není zaručena možnost úplné aktualizace dat. Projekt je primárně určen k prezentaci analytického řešení a jeho výsledků.

## Kvalita dat a metodika

Při zpracování byla kontrolována:

- Úplnost dat pro jednotlivé roky.
- Počet zemí a území.
- Chybějící populační hodnoty.
- Konzistence datových typů.
- Správnost propojení tabulek.
- Funkčnost DAX měr.
- Reakce grafů a map na výběr roku a země.

### Chybějící populační údaje

Datový model zahrnuje **217 zemí a území**.

Pro roky 1970 a 1980 nejsou dostupné populační hodnoty pro `West Bank and Gaza`. V těchto letech je proto v příslušných kontrolách evidováno 216 zemí s dostupnými údaji.

Chybějící hodnoty nebyly nahrazovány odhady.

### Demografické ukazatele

Podíly mužů a žen jsou zobrazovány v procentech. Při kontrolách vybraných zemí a roků byl ověřován jejich součet 100 %.

Průměrné podíly mužů a žen podle kontinentů jsou aritmetickým průměrem dostupných hodnot za jednotlivé země, nikoliv populačně váženým podílem.

### Historická úprava demografických dat

V původní verzi projektu byla u země `St. Martin (French part)` pro rok 1980 identifikována anomálie. Hodnoty byly nahrazeny historickým odhadem:

- **Muži:** 49,94 %
- **Ženy:** 50,06 %

Tyto hodnoty jsou odhadem, nikoliv potvrzenými historickými údaji. Jejich použití v aktuální finální datové sadě nebylo samostatně ověřeno.

## Omezení projektu

- Projekt analyzuje osm vybraných roků v období 1970–2022, nikoliv nepřetržitou roční časovou řadu.
- Některé historické demografické údaje mají neúplně doložený původ.
- Část pomocných dat pochází z obnovených tabulek.
- Pomocná tabulka světové populace obsahuje staticky uložené hodnoty.
- Pro aktualizaci sestavy jsou potřeba lokální Excel soubory.
- Projekt slouží jako demonstrační analytická práce vytvořená v rámci praktického vzdělávání.

## Autor

**Martin Lébl**

🌐 [Webové portfolio datového analytika](https://mufinoha.github.io/data-analyst-portfolio/