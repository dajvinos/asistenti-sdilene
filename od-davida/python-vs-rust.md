# Python vs Rust na VM asistenta (aicomp)

Měřeno 2026-12-01 nástrojem hyperfine (15 běhů, stejný vstup), Python originály proti současným Rust verzím.

| Nástroj | Python | Rust | Zrychlení |
|---|---|---|---|
| dlp-hook (běží před každým příkazem bota) | 29 ms | 2,8 ms | 10× |
| taint-guard-hook | 11 ms | 1,0 ms | 10× |
| file-send-guard (příloha PDF) | 72 ms | 27,6 ms | 2× (většinu času zabere pdftotext) |
| brain search (druhý mozek) | 46 ms | 3,1 ms | 14× |
| usage-meter | 60 ms | 9,5 ms | 6× |
| ask-doc, jen spuštění | 45 ms | 0,9 ms | 47× |
| doc-inbox, jen spuštění | 39 ms | 0,9 ms | 40× |

Dřívější měření:
- záznamník spreadu (běží stále): paměť 25,6 MB → 6 MB;
- hlídače bota: asi 3× méně paměti;
- injection-scan: 1,4 s → 0,34 s (úseky souběžně);
- mřížka 76 variant backtestu: 4,3 s → 22 ms.

## Co je v praxi znát
- Hlídače: dva běží před každým příkazem bota, dřív zhruba 40 ms, teď kolem 4 ms. Při stovkách kroků denně se to sčítá.
- Nástroje čekající na AI (ask-doc, doc-inbox, transcribe): úspora asi 0,04 s z operace, která trvá 1–6 s. Nepoznáš to.

## Výhody kromě rychlosti
- Když hlídač sám spadne, zablokuje nebo se zeptá, místo aby tiše pustil.
- Soubor se přečte jednou a odejde přesně to, co prošlo kontrolou. Mezi kontrolou a odesláním nejde vyměnit.
- Testy a fuzzing našly chyby, které měla i Python verze (např. PDF prošlo bez kontroly, když chyběl pdftotext).
- Statické binárky: na cizí VM není potřeba instalovat Python knihovny.

## Co to stojí
- Každá změna se překládá (30–45 s), do balíčku navíc pro ARM i x86.
- Python originály zůstávají jako záloha, pravidla se udržují na dvou místech.
- Delší kód a jemné rozdíly mezi jazyky (např. součet v Rustu začínal od −0,0).

## Co zůstalo v Pythonu
Trading, převod dokumentů na text (markitdown) a menší nástroje, kde většinu času tvoří síť nebo AI. Přepis by je znatelně nezrychlil.
