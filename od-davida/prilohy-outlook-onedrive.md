# Přílohy do Outlooku přes OneDrive u asistenta Davida

Stav 2026-12-03. Navazuje na `outlook-napojeni.md`. Konektor Microsoft 365 z claude.ai umí koncepty a odeslání,
ale **neumí přiložit soubor ze serveru**. Proto bot soubory nepřikládá, nahraje je na OneDrive a do mailu dá odkaz.

## Tok
```
bot: onedrive-upload soubor1 [soubor2…] [--public]
  │  1. kontrola cesty a obsahu (file-send-guard, stejná jako pro přílohy do Telegramu)
  │  2. soubory přečte JEDNOU do paměti a zkopíruje do /srv/odjobs/incoming/<id>  (co prošlo kontrolou, to odejde)
  │  3. přesun do /srv/odjobs/queue/<id>
  ▼
od-worker.path → od-worker.service (uživatel odrunner, bez shellu, přihlášení jen on)
  │  rclone copy → OneDrive:VM-bot/<datum_čas>/
  │  rclone link → odkaz jen pro čtení
  │  výsledek /srv/odjobs/done/<id>/RESULT.json
  ▼
bot: vypíše odkaz → outlook_create_draft (HTML s odkazem) → David zkontroluje a odešle jedním klepnutím
```

## Proč takhle
- **Přihlášení k OneDrive bot nevidí.** `rclone.conf` leží v `/var/lib/odrunner` (600, uživatel `odrunner`), ve spravovaném
  nastavení je na tu složku deny pro čtení i zápis. Bot jen vkládá úlohy do fronty.
- **Fronta místo sudo.** `/srv/odjobs` má ACL: bot smí zapisovat jen do `incoming`/`queue` a číst `done`. Worker zpracuje
  jen platnou složku úlohy. Cokoli jiného (soubor, symlink, skrytá položka, špatný název) odstraní, aby se path jednotka
  nespouštěla dokola (tohle jsme našli testem).
- **Kontrola před odesláním** (`file-send-guard`, Rust, spouští ho root):
  - jen povolené složky (pracovní výstupy bota: LaTeX, MATLAB/Python výstupy, studium, prohlížeč, příchozí z Telegramu),
    nic z domovské složky, žádné skryté soubory ani symlinky ven;
  - jen povolené přípony (pdf, png, jpg, tex, txt, md, csv, m, mat, slx, ipynb, py, zip…);
  - obsah se prohledá na tajné údaje (API klíče, tokeny, privátní klíče, hodnoty z .env), u PDF i text, u zipu každý člen
    (bez skrytých, bez `..`, max 60 MB rozbaleno); když chybí pdftotext, PDF se zablokuje, ne pustí;
  - max 100 MB na úlohu.
- **Odkaz s rozsahem organizace** (`--onedrive-link-scope organization`, jen pro čtení): otevře ho jen někdo přihlášený
  účtem VUT. Mimo VUT (Gmail…) to nejde.
- **Veřejný odkaz jen výjimečně:** `onedrive-upload --public` = odkaz pro kohokoli, jen čtení, platí 7 dní
  (`--onedrive-link-scope anonymous --expire 7d`). Bot ho smí použít jen na Davidův výslovný pokyn pro konkrétní soubory
  a příjemce mimo VUT, a předem řekne, že ho otevře kdokoli s odkazem. Nikdy pro osobní údaje, hodnocení ani smlouvy.
- **Mail jen jako koncept.** Bot vytvoří `outlook_create_draft` (adresovaný Davidovi, nebo konkrétnímu příjemci na jeho
  pokyn). Odeslání chrání ask pravidlo + strict-confirm-hook a v Telegramu tlačítko „📤 Odeslat“ s náhledem.

## Přihlášení a odhlášení OneDrive (dělá David, ne bot)
- na PC: `rclone authorize "onedrive" | ssh aicomp sudo od-login` (přihlášení v prohlížeči na PC, token jde rovnou přes SSH
  na VM, nikde v chatu)
- odhlášení: `ssh aicomp sudo od-login --logout`
- rclone na VM je oficiální binárka s ověřeným SHA256, na PC z winget.

## Pravidlo v CLAUDE.md bota (zkráceně)
„Když David chce soubory v mailu: `onedrive-upload` → odkaz → koncept s odkazem. Koncept NEODESÍLEJ a cizím lidem jen na
Davidův výslovný pokyn s konkrétní adresou. Při ‚OneDrive není přihlášený‘ řekni Davidovi příkaz od-login, sám ho nespouštěj.“

## Bonus: zálohy
Stejný rclone účet používá i denní záloha VM: archiv se zašifruje `age` (na VM jen veřejný klíč) a nahraje do
`OneDrive:VM-zaloha/`, drží se 30 dní. Soukromý klíč je jen na Davidově PC.
