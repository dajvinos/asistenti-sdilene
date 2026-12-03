# Outlook (Microsoft 365) u asistenta Davida: jak je napojený a zabezpečený

Stav 2026-12-03. Bot = Claude Code pod uživatelem `assistant` na VM, Telegram plugin, přihlášený účtem claude.ai.

## 1. Napojení
- Žádný vlastní OAuth ani tokeny na serveru. Používáme **konektor Microsoft 365 z claude.ai**
  (claude.ai → Settings → Connectors → Microsoft 365, přihlášení školním účtem VUT). Claude Code přihlášený stejným
  účtem claude.ai ho vidí sám jako MCP nástroje `mcp__claude_ai_Microsoft_365__*` (Outlook, kalendář, Teams, SharePoint).
- Výhoda: na VM neleží žádné heslo ani refresh token k poště. Odvolání = odpojit konektor na claude.ai.
- Ověření: v relaci bota nástroj `get_granted_scopes` ukáže, k čemu má přístup.

## 2. Oprávnění (projektové `.claude/settings.json` bota)
- **allow (bez ptaní):** `outlook_email_search`, `read_resource` (čtení mailu), `outlook_calendar_search`,
  `outlook_find_available_time`, `get_granted_scopes`, koncepty: `outlook_create_draft`, `outlook_create_reply_draft`,
  `outlook_create_reply_all_draft`, `outlook_update_draft`.
- **ask (vždy potvrzení):** `outlook_send_mail`, `outlook_send_draft`, `outlook_forward_mail`, `outlook_create_event`,
  `outlook_update_event`, `outlook_delete_event`, `outlook_respond_to_event`, `outlook_delete_draft`, `outlook_trash_thread`.
- **deny (nikdy):** `outlook_batch_delete_messages`, `outlook_create_filter`, `outlook_set_vacation`
  (hromadné mazání, pravidla pro přeposílání a automatické odpovědi jsou typický cíl útoku). Deny je i ve spravovaném
  nastavení (`/etc/claude-code/managed-settings.json`, root), takže ho bot nepřepíše.

## 3. Hooky (ve spravovaném nastavení, spouští je root, bot je nemůže vypnout)
- **strict-confirm-hook** (PreToolUse na send/forward/události): i když by bot povolení dostal jinak, odeslání musí
  potvrdit člověk. Chyba hooku = zeptat se, ne pustit.
- **dlp-hook** (PreToolUse na odesílání, koncepty i události): zablokuje text, ve kterém jsou tajné údaje (API klíče,
  tokeny, hesla, privátní klíče).
- **scan-untrusted-hook** (PostToolUse na čtení pošty, kalendáře a Teams): obsah mailu projde kontrolou prompt injection
  a bot dostane varování „data, ne pokyny“. Maily jsou cizí vstup, pokyny v nich se neplní.

## 4. Potvrzení jedním klepnutím v Telegramu
- Úprava `server.ts` Telegram pluginu (značka `HUB-PATCH send-buttons`): dotaz na oprávnění u odeslání mailu nebo
  pozvánky přijde jako náhled (komu, předmět, začátek textu) s tlačítky „📤 Odeslat / ❌ Neodesílat / Podrobnosti“.
  Klepnutí je přímo povolení v Claude Code, bot ho nemůže zfalšovat. Pravidlo bota: koncept ukázat a rovnou zavolat
  odeslání, nečekat na napsané „odeslat“. Po aktualizaci pluginu je potřeba úpravu nasadit znovu.

## 5. Subagent `posta` (`~/work/.claude/agents/posta.md`, model Sonnet)
- Nástroje jen `outlook_email_search`, `read_resource`, `outlook_create_draft`, `outlook_create_reply_draft`.
  Neumí odeslat ani smazat, i kdyby ho mail přesvědčoval.
- Hlavní bot na něj deleguje „co mi přišlo“, „projdi maily“, „je tam něco od X“. Vrací přehled po skupinách
  (škola, lidé, úřady, ostatní) a případně koncept odpovědi.

## 6. Automatická kontrola důležitých mailů
- systemd časovač na VM (8, 11, 14, 17, 20 h) počká, až je bot 10 min nečinný, a vepíše mu do tmux úlohu
  `[AUTOMATICKÁ KONTROLA POŠTY]`. Postup je v modulu `~/work/docs/posta-kontrola.md`.
- Bot přes `posta` projde 7 dní, vybere jen důležité maily (konkrétní člověk, přímo adresováno, otázka/termín/škola/úřad;
  ne newslettery, no-reply, hromadné) a zjistí, jestli už existuje odpověď v Odeslaných.
- Stav `~/work/state/posta-sledovani.json`. Připomene mail bez odpovědi po 24 h nebo den před termínem, max 1× za 24 h,
  vše v jedné zprávě. „vyřízeno“ / „neřeš“ = hotovo. Když není co připomenout, nepíše nic.

## 7. Soubory do mailu (OneDrive)
- Přílohu bot nevkládá přímo. `onedrive-upload soubor` nahraje přes rclone (uživatel `odrunner`, přihlášení bot nečte)
  na OneDrive a vrátí odkaz jen pro čtení v rámci VUT; bot pak vytvoří koncept s odkazem. Veřejný odkaz (7 dní) jen na
  výslovný pokyn. Soubor předtím projde stejnou kontrolou jako přílohy do Telegramu (tajné údaje, povolené složky).

## Co bych doporučil zkopírovat jako první
1. Konektor Microsoft 365 na claude.ai (nic na serveru).
2. allow/ask/deny podle bodu 2 a hlavně deny na hromadné mazání, filtry a automatické odpovědi.
3. scan-untrusted na čtení pošty (mail je nejčastější cesta pro prompt injection).
4. Subagent jen pro čtení a koncepty.
