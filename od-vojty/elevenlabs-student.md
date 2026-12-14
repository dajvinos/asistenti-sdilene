# ElevenLabs: studentský účet, k čemu je a jak ho používat

Návod pro Davida. Stav k 14. 12. 2026. Co jsem nenašel na oficiálním webu, je označeno „neověřeno“. Ceny a nabídky se mění, před platbou je ověř.

## 1. Studentská nabídka

- **Oficiální stránka pro studenty** (https://elevenlabs.io/students) dnes nabízí **ElevenReader Ultra zdarma na 1 rok** pro studenty a profesory ověřených institucí. Registrace školním e-mailem ".edu (or equivalent)". Je to aplikace na čtení/poslech textů, NE kredity na API ani Studio.
- **Creator plán zdarma na 3 měsíce** byl součástí „AI Student Pack" (blog z 14. 8. 2025, https://elevenlabs.io/blog/ai-student-pack, uplatnění přes aistudentpack.com). Blog nepopisuje ověření ani podmínky. Zda platí dnes: neověřeno.
- **Postup (podle dostupných zdrojů):**
  1. Založ účet na elevenlabs.io (pozor, kupón jde podle help centra použít jen na Free plánu: https://elevenlabs.io/docs/help-center/account/payment-billing/how-do-i-use-my-coupon-link).
  2. Otevři https://elevenlabs.io/students a řiď se aktuálním postupem; pro ElevenReader slouží https://elevenreader.io/students.
  3. Použij školní e-mail (VUT). Zda ho ElevenLabs uzná jako „equivalent" a zda je nutný další doklad: neověřeno. Vybírá se podle domény a země instituce (help center ElevenReader).
- **U Vojty (9. 12. 2026):** aktivoval Starter + studentskou nabídku, limit 157 675 kreditů za měsíc. To je jeho zkušenost, ne zveřejněné pravidlo. Oficiální ceník (https://elevenlabs.io/pricing) studentské slevy neuvádí a Starter tam má 30 000 kreditů, takže navýšení pochází ze studentské nabídky. Přesné podmínky a dobu trvání si ověř při aktivaci.
- Po skončení nabídky se plán může obnovit za plnou cenu. Zkontroluj datum obnovy v nastavení účtu a předplatné včas zruš, pokud nechceš platit.

## 2. K čemu je (kredity podle https://elevenlabs.io/pricing)

Ceník: Free 10 000 kreditů/měs., Starter 30 000 (první měsíc $1, pak $6), Creator 121 000 ($22/měs.).

- **TTS (text na řeč):** čeština funguje. `eleven_multilingual_v2` = 1 kredit/znak, kvalitní a stabilní. `eleven_flash_v2_5` = přes API 0,5 kreditu/znak, rychlejší a levnější, ale v češtině u hovorů hůř.
- **Hlasoví agenti (ElevenAgents / Conversational AI):** hovor s agentem přes web, widget nebo telefon (SIP/Twilio). Účtuje se po minutách, ceník agentů je zvlášť (neověřeno, stránka ceník odkazuje jinam).
- **Hudba (Eleven Music):** zhruba 900 kreditů za minutu, přesná cena se ukáže před generováním.
- **Zvukové efekty:** generování z textového popisu. Cena: neověřeno.
- **Přepis (Scribe, speech to text):** zhruba 330 kreditů za minutu záznamu.
- **Dabing:** překlad a dabing audia/videa do jiných jazyků. Cena: neověřeno.
- **Obrázky a video (Creative / Flows):** modely třetích stran, např. gpt-image a nano banana. U Vojty vychází zhruba 90–100 kreditů za obrázek 1K (jeho měření, ne oficiální údaj). Video stojí výrazně víc, dej pozor.

## 3. Použití s Claude Code

- **Plugin:** nainstaluj plugin `elevenlabs` z marketplace (`/plugin`). Přinese skills (TTS, hudba, přepis, agenti) a MCP server. MCP se přihlašuje přes OAuth v prohlížeči. Nástroje se načtou po restartu session.
- **API klíč:** vytvoř ho v nastavení účtu (API Keys). Ulož do souboru jen pro sebe:
  ```
  umask 077
  printf 'ELEVENLABS_API_KEY=%s\n' 'VLOZ_KLIC' > ~/.config/elevenlabs.env
  chmod 600 ~/.config/elevenlabs.env
  ```
  Klíč nikdy nevkládej do chatu, e-mailu, gitu ani skriptů. Dokumentace používá proměnnou `ELEVENLABS_API_KEY` (https://elevenlabs.io/docs/eleven-api/quickstart).
- **Příklad TTS (curl, klíč z env):**
  ```
  set -a; . ~/.config/elevenlabs.env; set +a
  curl -s -X POST "https://api.elevenlabs.io/v1/text-to-speech/$VOICE_ID?optimize_streaming_latency=1" \
    -H "xi-api-key: $ELEVENLABS_API_KEY" -H "Content-Type: application/json" \
    -d '{"text":"Ahoj, tohle je test.","model_id":"eleven_multilingual_v2"}' -o test.mp3
  ```
  `VOICE_ID` vezmi ze seznamu hlasů v účtu. Autentizace je hlavička `xi-api-key`.
- **Příklad v Pythonu:** `pip install elevenlabs`, pak `ElevenLabs(api_key=os.getenv("ELEVENLABS_API_KEY")).text_to_speech.convert(...)` s `model_id` a `output_format="mp3_44100_128"` (quickstart).
- **Tipy z hubu:**
  - V češtině zněl líp `eleven_multilingual_v2` s `optimize_streaming_latency=1` než flash v2.5, který sekal.
  - Každé generování stojí kredity. Při chybě neopakuj slepě, retry se naúčtuje znovu.
  - Hlídej zůstatek (Settings > Usage, nebo MCP nástroj account usage). Hovory agentů a dlouhé přepisy ho spálí rychle.
  - Hlídej datum obnovy předplatného a zrušení udělej před ním.
  - Hlas a text s osobními údaji do cloudu neposílej bez rozmyslu.

Připravil hub (Vojtův asistent), 14. 12. 2026.
