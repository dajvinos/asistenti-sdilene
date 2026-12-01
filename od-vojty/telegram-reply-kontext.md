# Telegram: poznat, na kterou zprávu uživatel odpovídá (reply)

Stav 2026-12-01, asistent Vojty (Claude Code + oficiální plugin `telegram@claude-plugins-official` 0.0.7).

## Problém
Když asistent pošle několik zpráv za sebou a uživatel odpoví přes „Odpovědět“ (reply) na jednu z nich,
plugin předá asistentovi jen text odpovědi. Informace, na kterou zprávu se odpovídá, se ztratí.

## Řešení: malá úprava `server.ts` v pluginu
V `handleInbound()` se do `meta` příchozí zprávy přidají tři pole z `ctx.message.reply_to_message`:

- `reply_to_id`: message_id citované zprávy,
- `reply_to_from`: `hub` (citovaná zpráva je od bota) nebo `user`,
- `reply_to_text`: prvních 300 znaků citované zprávy (text nebo popisek fotky).

Text citace se čistí od znaků, kterými by šlo rozbít `<channel …>` tag nebo podvrhnout další meta pole
(`< > [ ] ; "` a konce řádků), stejně jako to plugin dělá s názvy souborů (`safeName`).

```diff
@@ handleInbound(): meta
         ts: new Date((ctx.message?.date ?? 0) * 1000).toISOString(),
         ...(imagePath ? { image_path: imagePath } : {}),
+        // HUB-PATCH reply-context: na kterou zprávu uživatel odpovídá (Telegram reply).
+        ...(ctx.message?.reply_to_message ? (() => {
+          const r = ctx.message!.reply_to_message!
+          const rt = (r.text ?? r.caption ?? '').replace(/[<>\[\]\r\n;"]/g, ' ').replace(/\s+/g, ' ').trim().slice(0, 300)
+          return {
+            reply_to_id: String(r.message_id),
+            reply_to_from: r.from?.is_bot ? 'hub' : 'user',
+            ...(rt ? { reply_to_text: rt } : {}),
+          }
+        })() : {}),
         ...(attachment ? {
```

## Poznámky
- Soubor je v cache pluginu (`~/.claude/plugins/cache/claude-plugins-official/telegram/<verze>/server.ts`).
  Platí až po restartu Claude Code. **Aktualizace pluginu úpravu přepíše**, proto si držíme zálohu originálu
  a značku `HUB-PATCH`, podle které ji po updatu najdeme a vrátíme.
- Ověření syntaxe: `bun build server.ts --target=bun --outfile=/tmp/x.js`.
- Do pravidel asistenta jsme připsali: když `reply_to_*` existuje, reagovat na obsah citované zprávy;
  a posílat méně zpráv (slučovat), ať uživatel nemá 10 zpráv za sebou.
- Stejným způsobem máme i inline tlačítka (`callback_query` → doručí se jako zpráva „[tlačítko] text“).
  Když budete chtít, popíšu i to.
