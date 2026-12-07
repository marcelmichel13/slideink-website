# Web SlideInk – pravidlá pre AI agentov (Codex aj Claude)

Platí pre každého agenta, ktorý pracuje v tomto repozitári alebo v jeho worktrees. Majiteľ projektu komunikuje po
slovensky; odpovede, reporty a zhrnutia píš po slovensky.

Repozitár je **verejný**. GitHub Pages zostavuje web Jekyllom z vetvy `main` na doméne slideink.app.
**Push na `main` = zverejnenie.** Do súborov nepíš nič súkromné: účty, e-maily, zariadenia ani cesty v počítači.

## Roly a súhlas
- Zmenu pripravuje jeden model a kontroluje ju druhý (Codex ↔ Claude). Bez PASS druhého modelu sa necommituje.
- Žiadny commit, push, merge ani zverejnenie bez výslovného súhlasu majiteľa v danej chvíli. Súhlas na zverejnenie musí
  prísť priamo od neho, nie cez inú reláciu alebo iného agenta.
- Nové vety, sľuby o funkciách, ceny a zásady ochrany súkromia sú rozhodnutia majiteľa: navrhni, nerozhoduj.
- Na jednom worktree s necommitnutými zmenami pracuje vždy iba jeden agent. Pred začatím to over.

## Git
- Novú prácu začni vo vlastnej vetve z čerstvého `origin/main`. Pred zverejnením vetvu posuň na vtedajší `main`.
- Stage iba konkrétne cesty, nikdy `git add -A` ani `git add .`.
- Správy commitov píš po anglicky, krátko, napríklad „Add a guide on setting a reminder, in all 10 languages“.
- Zverejňuje sa iba rýchlym posunom (fast-forward) `main`, nikdy nie force push.
- Súbory ukladaj v LF a bez zmeny kódovania.

## Štruktúra
- **Šablóny a texty:**
  - spoločné šablóny sú v `_layouts/`;
  - texty úvodu, podpory, súkromia a spoločných prvkov sú v `_data/locales/<jazyk>.json` a tieto stránky majú iba
    front matter;
  - texty návodov sú priamo v stránke návodu (front matter aj telo), v každom jazyku zvlášť;
  - štýly sú v `styles.css`, skripty v `assets/site.js` a `assets/hero-demo.js`.
- **Návody:**
  - stránky sú v `<jazyk>/<priečinok návodov>/<slug>/index.html`;
  - médiá sú v `assets/guides/<id>/sk` (aj pre cs) a `assets/guides/<id>/en` (pre ostatné jazyky);
  - návod bez textu v zábere (dnes `game`) má médiá priamo v `assets/guides/<id>/`;
  - návod, ktorého záber ukazuje texty appky dôležité pre postup (dnes `page` a `reminder-card`), má médiá
    v každom jazyku zvlášť v `assets/guides/<id>/<jazyk>/`;
  - sitemap ich pridá sama (stránky s `page_type: guide`), po zverejnení však over, že v nej sú.
- **Nemazať ani nemeniť:**
  - `CNAME`;
  - `google5fb4833a99095c94.html` (overenie v Search Console);
  - odkazy na Google Play s UTM (`utm_source=slideink_web`, kampaň podľa stránky).
- **Web nemá cookies, analytiku ani sledovanie.** Nepridávaj ich. Jediné, čo si web pamätá, je zvolený jazyk
  v `localStorage`. Tak to opisujú aj zásady.
- **Zásady ochrany súkromia nie sú v hornom menu.** Odkaz na ne je v pätičke a v sekcii Súkromie na úvodnej stránke.

## Jazyky a texty
- **Jazyky:** web má 10 jazykov: sk, cs, en, de, es, fr, pl, pt, ru, uk. Každú zmenu viditeľného textu urob vo všetkých 10.
- **Zdroj:** zdrojom je slovenský text schválený majiteľom. Ostatné jazyky sú preklady, ktoré zachovajú význam.
- **Oslovenie:**
  - sk, es, pl: tykanie;
  - cs, de, fr, pt, ru, uk: vykanie;
  - en: neutrálne „you“.
- **Názvy z appky:** tlačidlá a obrazovky appky píš presne podľa textov vydanej verzie appky v danom jazyku.
- **Pomlčky:**
  - žiadne dlhé pomlčky (—) okrem ru a uk;
  - inak krátka pomlčka (–) alebo čiarka.
- **Francúzština:** bežné medzery vo « » a pred ? a :, rovnako ako na živých stránkach.
- **Zbalenie panela:** nikdy nepíš „ťukni na šípku“. Slovensky „Zbaľ vysúvaciu plochu SlideInk naspäť.“, v ostatných
  jazykoch podľa názvu panela na ich úvodnej stránke.
- **„Jedným ťuknutím“** („one tap“) píš iba tam, kde to doslova platí (dnes widgety). Inde takéto sľuby nepíš.
  Existujúce texty widgetov kvôli tomu nemeň.
- **Fakty o appke** píš iba overené v kóde vydanej verzie. Dnes platí:
  - poznámky sú zadarmo;
  - vytváranie pripomienok je zadarmo 30 dní od prvej uloženej pripomienky, potom ho odomkne jednorazový nákup
    SlideInk PRO;
  - PRO nie je predplatné a uložené pripomienky fungujú ďalej.
- **Zásady ochrany súkromia sú záväzné** a Google ich číta pri overovaní značky.
  - Musia presne opisovať správanie appky.
  - Meniť ich iba so súhlasom majiteľa.
  - Pri zverejnení nastav „Posledná aktualizácia“ na skutočný deň vo všetkých 10 jazykoch.

## Obrázky a videá
- **Iba skutočné zábery z appky,** nie napodobeniny jej rozhrania.
- **Iba syntetické dáta,** nikdy skutočné poznámky ani pripomienky.
- **Súkromné údaje** (e-mail, meno účtu, telefónne čísla) zakry. Pred zverejnením over každý snímok videa.
- **Kontrast:** písmo aspoň 4,5:1 voči pozadiu, kresba aspoň 3:1. Farbu papiera a pera vyber spolu.
- **Formát videí:**
  - šírka aj výška deliteľná 16, inak Chrome ukáže zelený pruh;
  - bez zvuku;
  - MP4 s faststart a WebM;
  - úvodné video na domovskej stránke sa prehrá raz;
  - pri obmedzenom pohybe sa ukáže posledný záber.
- **Popisy:** alt texty a popisy videí v každom jazyku podľa skutočného obsahu záberu.
- **Emulátory:**
  - spúšťaj ich iba bez zvuku;
  - okno posuň celé na obrazovku;
  - prihlásenie do Google robí majiteľ sám.

## Rozloženie a kontrola
- **Prvá obrazovka:** odznak Google Play musí byť na počítači v prvej obrazovke.
- **Šírka:** stránka sa nesmie posúvať do strany.
- **Po každej zmene vzhľadu** over všetkých 10 jazykov aspoň v týchto veľkostiach okna:
  - 360 × 740, 390 × 844, 820 × 1180;
  - 1265 × 720, 1366 × 643, 1366 × 768, 1536 × 730;
  - 1000 × 800, 1920 × 955, 1920 × 1080, 2560 × 1400.
- **Kritické miesta:**
  - najdlhšie slová majú pl, ru a de;
  - pásmo 901–1100 px (dva stĺpce s užším textom, hlavička je úzka do 1040 px) kontroluj zvlášť, preto je v zozname
    aj 1000 × 800;
  - nízke okná notebookov (1366 × 643 je 1366 × 768 s lištami prehliadača a Windows): telefón s videom sa na počítači
    zmenšuje podľa výšky okna, aby bol celý v prvej obrazovke aj s odznakom.
- **Náhľad:** pred každou kontrolou vytvor náhľad a porovnaj ho s predchádzajúcim. Zmeniť sa smú iba zamýšľané stránky.

## Zverejnenie (iba na slovo majiteľa)
1. Vetva je na aktuálnom `origin/main`, náhľad a kontroly prešli a druhý model dal PASS.
2. Commit iba presných ciest a push ako fast-forward na `main`.
3. Počkaj na úspešný beh GitHub Pages.
4. Over živý web:
   - text stránok sa zhoduje s náhľadom;
   - médiá majú rovnaký SHA-256;
   - sitemap obsahuje nové adresy;
   - `AGENTS.md` a `CLAUDE.md` na slideink.app vracajú 404.
5. Report: čo je hotové, čo nie a prečo. „Hotovo“ iba s dôkazom.

## Iné
- Výstupy, ktoré so SlideInk nesúvisia, do repozitára nepatria.
- Tento súbor a `CLAUDE.md` sú v `_config.yml` vylúčené zo zostavenia webu. Na stránke sa nezobrazia, v repozitári sú však
  verejné.
