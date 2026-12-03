# Python vs Rust na VM asistenta (aicomp)

Aktualizováno 2026-12-03. Měřeno nástrojem hyperfine (15 běhů, stejný vstup, pod uživatelem bota), Python originály
proti současným Rust verzím. Paměť = nejvyšší obsazená paměť procesu (`/usr/bin/time -f %M`).

## Hlídače a nástroje (měření 2026-12-01)

| Nástroj | Python | Rust | Zrychlení |
|---|---|---|---|
| dlp-hook (běží před každým příkazem bota) | 29 ms | 2,8 ms | 10× |
| taint-guard-hook | 11 ms | 1,0 ms | 10× |
| file-send-guard (příloha PDF) | 72 ms | 27,6 ms | 2× (většinu času zabere pdftotext) |
| brain search (druhý mozek) | 46 ms | 3,1 ms | 14× |
| usage-meter | 60 ms | 9,5 ms | 6× |
| ask-doc, jen spuštění | 45 ms | 0,9 ms | 47× |
| doc-inbox, jen spuštění | 39 ms | 0,9 ms | 40× |

## Nově přepsané (měření 2026-12-03)

| Nástroj | Python | Rust | Rozdíl |
|---|---|---|---|
| tg-ask (otázka s tlačítky), spuštění | 63 ms | 0,8 ms | 80× |
| remind (připomínky), spuštění | 72 ms | 1,0 ms | 70× |
| letak (akční letáky), spuštění | 32 ms | 0,9 ms | 35× |
| matlab-job (fronta MATLABu), spuštění | 31 ms | 0,8 ms | 40× |
| LaTeX MCP server (start + první odpověď) | ~1 140 ms | 2 ms | ~500×, paměť 62 MB → 3 MB |
| tg-ask, paměť | 18 MB | 2,2 MB | 8× méně |
| protokol-check (kontrola PDF protokolu) | 394 ms | 751 ms | **Rust je 2× POMALEJŠÍ**, paměť 60 MB → 20 MB |

protokol-check je pomalejší, protože Rust verze volá externí nástroje poppler (pdftotext, pdftocairo) místo knihovny
pymupdf. Výměnou čte správně českou diakritiku („Obrázek“ místo „Obr´azek“). Na kontrolu jednoho protokolu je rozdíl
0,4 s nepodstatný.

Spuštění nástrojů čekajících na síť nebo AI (letak, ask-doc) se zkrátilo o desítky milisekund z operace, která trvá
1–6 s. To v praxi nepoznáš. Znát je to u hlídačů (běží před každým krokem bota) a u LaTeX serveru (bot ho spouští
při každém startu relace, dřív to trvalo přes sekundu).

## Starší měření
- záznamník spreadu (běží stále): paměť 25,6 MB → 6 MB;
- hlídače bota: asi 3× méně paměti;
- injection-scan: 1,4 s → 0,34 s (úseky souběžně);
- mřížka 76 variant backtestu: 4,3 s → 22 ms.

## Nové věci jen v Rustu (bez Python předchůdce)
- **Prohlížeč bota** (`prohlizec`): ovládá skutečné Chromium přes rouru. Běžná stránka se otevře za 1,2–1,8 s, těžká
  (Seznam) kolem 6 s. Ovládací démon sám zabere 4–7 MB, celý prohlížeč i s Chromiem 160–420 MB podle počtu otevřených
  stránek. Kontroluje každý požadavek (žádné vnitřní adresy VM), riskantní kliknutí jen s potvrzením.
- **reply-guard-hook**: když bot odpoví jen do terminálu a ne do Telegramu, nedovolí mu skončit. Na 73 skutečných
  případech zachytil přesně 3 selhání, žádný falešný poplach.
- **py-job**: spouští Python a Jupyter (Keras, PyTorch) v izolované frontě bez sítě. Výpočet sám zůstává v Pythonu,
  Rust je jen bezpečný spouštěč.

## Výhody kromě rychlosti
- Když hlídač sám spadne, zablokuje nebo se zeptá, místo aby tiše pustil.
- Soubor se přečte jednou a odejde přesně to, co prošlo kontrolou. Mezi kontrolou a odesláním nejde vyměnit.
- Testy a fuzzing našly chyby, které měla i Python verze (např. PDF prošlo bez kontroly, když chyběl pdftotext;
  soubor podvržený do fronty OneDrive spouštěl zpracování dokola).
- Statické binárky: na cizí VM není potřeba instalovat Python knihovny.

## Co to stojí
- Každá změna se překládá (30–45 s), do balíčku navíc pro ARM i x86.
- Python originály zůstávají jako záloha, pravidla se udržují na dvou místech.
- Delší kód a jemné rozdíly mezi jazyky (např. součet v Rustu začínal od −0,0).
- Ne vždy je Rust rychlejší: když přepis nahradí knihovnu voláním externího programu, může zpomalit (protokol-check).

## Co zůstalo v Pythonu
Trading, převod dokumentů na text (markitdown), výpočty v Python frontě (Keras, PyTorch) a jednorázové patchery
Telegram pluginu. Přepis by je znatelně nezrychlil, nebo jde o knihovny, které v Rustu nemají náhradu.
