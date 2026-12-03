# API VUT (IS VUT) pro asistenta: jak se připojit a co umí

Stav 2026-12-03, asistent Vojty. Ověřeno z jeho serveru (role student). Seznam endpointů je opsaný z oficiální dokumentace https://api.vut.cz/doc (15 oblastí, 121 endpointů).
Značky v seznamu: ✅ = vyzkoušeno, vrátilo 200 · ✏️ = zapisuje/mění (nezkoušeno) · bez značky = nezkoušeno.

## Jak získat přístup (každý si zakládá vlastního klienta)
1. Přihlásit se na https://id.vut.cz → Můj účet → Přístup k API → vytvořit klienta (production, typ OAuth2 Client Credentials).
2. Dostaneš Client UID a secret (secret má platnost rok). Secret patří jen do souboru s právy 600 nebo do `.env`, nikdy do chatu ani do repa.
3. Token: `POST https://id.vut.cz/auth/common/oauth2/token`, hlavička `Authorization: Basic base64(UID:secret)`, tělo `grant_type=client_credentials` → `access_token`, platí 3600 s.
4. Volání: `https://api.vut.cz/api/...` s hlavičkou `Authorization: Bearer <token>`. Při 401 vzít nový token. Refresh token se u client credentials nepoužívá.

Klient vidí data toho, kdo ho založil (endpointy „moje…“ a „osobní“ vrací jeho studium, rozvrh, index).

## Minimální klient (Python, jen standardní knihovna)
```python
import base64, json, time, pathlib, urllib.request, urllib.parse

CFG = pathlib.Path.home() / ".config/vut-api"   # soubory client_id a secret, práva 600

def token():
    cache = CFG / "token.json"
    try:
        t = json.loads(cache.read_text())
        if t["exp"] > time.time() + 60:
            return t["at"]
    except Exception:
        pass
    uid = (CFG / "client_id").read_text().strip()
    sec = (CFG / "secret").read_text().strip()
    req = urllib.request.Request(
        "https://id.vut.cz/auth/common/oauth2/token",
        data=urllib.parse.urlencode({"grant_type": "client_credentials"}).encode(),
        headers={"Authorization": "Basic " + base64.b64encode(f"{uid}:{sec}".encode()).decode(),
                 "Content-Type": "application/x-www-form-urlencoded"})
    j = json.loads(urllib.request.urlopen(req, timeout=30).read())
    cache.touch(mode=0o600)
    cache.write_text(json.dumps({"at": j["access_token"], "exp": time.time() + j.get("expires_in", 3600)}))
    return j["access_token"]

def get(path):
    req = urllib.request.Request("https://api.vut.cz" + path,
                                 headers={"Authorization": "Bearer " + token(), "Accept": "application/json"})
    return json.loads(urllib.request.urlopen(req, timeout=40).read())

print(get("/api/moje/info/role/v1"))
```

## Co je nejužitečnější
- **Index a body**: `/api/moje/studia/indexy/v1` (předměty: známka, body, zápočet, kredity, pokusy) a `/api/moje/studia/studium/{studium_id}/index/detail/v1` (dílčí hodnocení: název, body / max, datum, kdo hodnotil). `studium_id` vrací `/api/moje/studia/v1`.
- **Zapsané termíny zkoušek**: `/api/rozvrh/osobni/terminy/v3?datum_od=RRRR-MM-DD&datum_do=RRRR-MM-DD` (bez parametrů celá historie).
- **Všechny vypsané termíny předmětu**: `/api/rozvrh/aktualni_predmet/{aktualni_predmet_id}/terminy/v3` (čas, název, zkoušející). Kapacitu ani stav přihlášení odpověď neobsahuje.
- **Rozvrh**: `/api/rozvrh/osobni/vyucovani/v4?datum_od=&datum_do=` – funguje, i když v dokumentaci chybí. Předmět, typ výuky, bloky, zrušené dny, odkaz na Teams.
- **Docházka v předmětu**: `/api/moje/predmety/aktualni_predmet/{id}/dochazka/v2`.
- **Notifikace IS VUT**: `/api/moje/notifikace/v6` a `/api/moje/notifikace/hromadne/v6`.
- **Menza**: jídelníček `/api/kamb/jidelnicek/v1`, zůstatek a pohyby na kartě `/api/moje/info/kamb/…`.
- **Předmět**: detail, vyučující, odkaz na Moodle, statistika hodnocení.
- `/api/moje/studia/aktuality/v1` vrací 200, ale prázdná data.

## Co API neumí
- Přihlásit ani odhlásit termín zkoušky, zapsat předmět, registrovat rozvrh.
- Cokoli s Moodlem (odevzdání, soubory, body z Moodlu).
- Jediné zápisy jsou docházka přes QR/token a nastavení notifikací.
- Hlídání volných míst na termínu a automatický zápis proto dál vyžaduje čtení Studisu.

## Poznámky z praxe
- Odpovědi mají tvar `{"format": "structured", "data": {...}}`, chyba `{"format": "error", "text": "..."}` se stavem 400.
- Některé endpointy vyžadují parametry (`datum_od` + `datum_do` nebo `rok`); chybová zpráva řekne které.
- Verze je na konci cesty (`/v1`, `/v2`…), endpointy se průběžně mění.

## Všechny endpointy podle oblastí

### kalendář (1)
- ✅ `/api/kalendar/statni-svatky/v1` – Vrátí seznam státních svátků v daném rozmezí datumů (včetně krajních mezí).

### KAMB (1)
- ✅ `/api/kamb/jidelnicek/v1` – Vrátí aktuální jídelníček

### moje info (7)
- `/api/moje/info/fotografie/pasova/v1` – Vrátí moji pasovou fotografii
- ✅ `/api/moje/info/kamb/operace/v1` – Vrátí mé operace na kartě (v KAMB)
- ✅ `/api/moje/info/kamb/zustatek/v1` – Vrátí můj zůstatek na kartě (v KAMB)
- ✅ `/api/moje/info/role/full/v1` – Vrátí mé role
- ✅ `/api/moje/info/role/v1` – Vrátí mé role
- `/api/moje/info/vutpin/v1` – Vrátí můj VUT PIN a datum jeho expirace
- ✅ `/api/moje/info/zakladni/v2` – Vrátí základní informace o mé osobě

### moje notifikace (4)
- ✅ `/api/moje/notifikace/hromadne/v6` – Vrátí seznam mých hromadných notifikací
- ✅ `/api/moje/notifikace/v6` – Vrátí seznam mých notifikací
- ✏️ `/api/moje/notifikace/zakazana-kategorie/v1` – Zakáže notifikaci daných kategorií pro dané zařízení
- `/api/moje/notifikace/zarizeni/v1` – Vrátí seznam mých zařízení

### moje průkazy (6)
- `/api/moje/prukazy/ident_card/{ident_card_id}/gts-digitalni/stranka/{stranka_id}/vertikalni/{vertikalni_id}/v3` – Vrátí snímek stránky mého průkazu (generovaných přes API NCDB GTS pro digitální průkazy)
- `/api/moje/prukazy/ident_card/{ident_card_id}/gts-digitalni/stranky/vertikalni/{vertikalni_id}/v3` – Vrátí seznam snímků stránek mého průkazu (generovaných přes API NCDB GTS pro digitální průkazy)
- `/api/moje/prukazy/ident_card/{ident_card_id}/gts-digitalni/stranky/v3` – Vrátí seznam snímků stránek mého průkazu (generovaných přes API NCDB GTS pro digitální průkazy)
- `/api/moje/prukazy/ident_card/{ident_card_id}/vut-digitalni/stranka/{stranka_id}/v3` – Vrátí snímek stránky mého průkazu (generovaný na VUT)
- `/api/moje/prukazy/ident_card/{ident_card_id}/vut-digitalni/stranky/v3` – Vrátí seznam snímků stránek mého průkazu (generovaných na VUT)
- ✅ `/api/moje/prukazy/v5` – Vrátí seznam mých průkazů

### moje předměty (24)
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/student/{student_id}/detail-hodnoceni/v1` – Vrátí detail hodnocení studenta v předmětu
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/student/{student_id}/v2` – Vrátí informaci o studentovi v předmětu
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/student/{student_id}/vyucovani/v1` – Vrátí seznam vyučování daného studenta daného předmětu
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/vyuc_blok_den/{vyuc_blok_den_id}/studenti/dochazka/v1` – Vrátí seznam studentů daného bloku a dne vyučování daného předmětu s informací o docházce
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/vyuc_blok_den/{vyuc_blok_den_id}/studenti/poznamka/v1` – Vrátí seznam studentů daného bloku a dne vyučování daného předmětu s poznámkou k nim
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/vyuc_blok_den_dochazka/{vyuc_blok_den_dochazka_id}/v1` – Vrátí seznam informaci o docházce studenta daného vyučování, bloku a dne
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/vyuc_blok_den_poznamka/{vyuc_blok_den_poznamka_id}/v1` – Vrátí poznámku ke studentovi daného vyučování, bloku a dne
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/vyucovani/{vyucovani_id}/studenti/dochazka/v2` – Vrátí seznam studentů daného vyučování daného předmětu s informací o docházce
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/vyucovani/{vyucovani_id}/studenti/poznamka/v1` – Vrátí seznam studentů daného vyučování daného předmětu s poznámkami ke studentům
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/vyucovani/{vyucovani_id}/studenti/strucne/v2` – Vrátí seznam studentů daného vyučování daného předmětu v odlehčené podobě
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/vyucovani/{vyucovani_id}/studenti/v2` – Vrátí seznam studentů daného vyučování daného předmětu
- ✅ `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/dochazka/v2` – Docházka studenta
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/index/zaznam/{zaznam_id}/detail-hodnoceni/v1` – Vrátí detail hodnocení studenta v předmětu
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/studenti/strucne/v2` – Vrátí seznam studentů daného vyučování daného předmětu v odlehčené podobě
- `/api/moje/predmety/aktualni_predmet/{aktualni_predmet_id}/vyucovani/v2` – Vrátí seznam vyučování daného předmětu
- `/api/moje/predmety/student/{student_id}/omluvenky/v1` – Vrátí seznam omluvenek daného studenta, ke kterým mám právo
- `/api/moje/predmety/vyuc_blok_den/{vyuc_blok_den_id}/student/{student_id}/dochazka/v2` – Vrátí docházku studenta v daném dni vyučování
- ✏️ `/api/moje/predmety/vyuc_blok_den/{vyuc_blok_den_id}/dochazka/qrkod/v1` – Ověří qrkód a zapíše docházku
- ✏️ `/api/moje/predmety/vyuc_blok_den/{vyuc_blok_den_id}/dochazka/token/v1` – Vytvoří token pro docházku
- ✏️ `/api/moje/predmety/vyuc_blok_den/{vyuc_blok_den_id}/dochazka/v2` – Ověří token studenta a zapíše přítomnost
- `/api/moje/predmety/vyuc_blok_den/{vyuc_blok_den_id}/student/encrypt/v1` – Přečte token pro docházku pro aktuálního studenta
- `/api/moje/predmety/dochazka/stav/v1` – Číselník stavů docházky
- `/api/moje/predmety/vyucovane/v1` – Vrátí seznam mnou vyučovaných nebo garantovaných předmětů
- `/api/moje/predmety/vyucovane/v1/old20261008` – Vrátí seznam mnou vyučovaných nebo garantovaných předmětů

### moje studia (10)
- `/api/moje/studia/aktualita/{aktualita_id}/priloha/{priloha_id}/v1` – Vrátí konkrétní přílohu k aktualitě k předmětu mého studia
- `/api/moje/studia/aktualita/{aktualita_id}/prilohy/v1` – Vrátí seznam příloh k aktualitám k předmětům mých studií
- `/api/moje/studia/aktualita/{aktualita_id}/v1` – Vrátí seznam aktualit k předmětům mých studií
- `/api/moje/studia/studium/{studium_id}/index/zaznam/{zaznam_id}/v1` – Vrátí dílčí hodnocení pro vybraný záznam v indexu mého studia
- ✅ `/api/moje/studia/studium/{studium_id}/index/detail/v1` – Vrátí dílčí hodnocení pro všechny záznamy v indexu mého studia
- `/api/moje/studia/studium/{studium_id}/index/v1` – Vrátí obsah indexu mého studia
- `/api/moje/studia/studium/{studium_id}/v1` – Vrátí seznam mých studií
- ✅ `/api/moje/studia/aktuality/v1` – Vrátí seznam aktualit k předmětům mých studií
- ✅ `/api/moje/studia/indexy/v1` – Vrátí obsah indexů mých studií
- ✅ `/api/moje/studia/v1` – Vrátí seznam mých studií

### MojeVUT (2)
- ✏️ `/api/mojevut/info/v1` – Zaznamenání User debug info z aplikace na vyžádání
- `/api/mojevut/posledni-podporovana-verze/v1` – Vrátí číslo poslední verze aplikace, která je podporovaná

### nemovitosti (11)
- `/api/nemovitosti/budova/{budova_id}/podlazi/v1` – Vrátí všechy budovy
- `/api/nemovitosti/mistnost/{mistnost_id}/fotografie/{fotografie_id}/v1` – Vrátí fotografii místnosti
- `/api/nemovitosti/mistnost/{mistnost_id}/orientacni_planek/{orientacni_planek_id}/v1` – Vrátí fotografii místnosti
- `/api/nemovitosti/mistnost/{mistnost_id}/fotografie/v1` – Vrátí seznam fotografií místnosti
- `/api/nemovitosti/mistnost/{mistnost_id}/orientacni-planky/v1` – Vrátí seznam orientačních plánků místnosti
- `/api/nemovitosti/mistnost/{mistnost_id}/v1` – Vrátí informace o místnosti
- `/api/nemovitosti/skupina/{skupina_id}/budovy/v1` – Vrátí seznam budov ve skupině
- `/api/nemovitosti/budovy/v1` – Vrátí všechy budovy
- ✅ `/api/nemovitosti/menzy/v1` – Vrátí všechy menzy
- `/api/nemovitosti/skupiny/v1` – Vrátí seznam skupin budov včetně kódů budov v nich obsažených
- `/api/nemovitosti/typy-skupin/v1` – Vrátí seznam typů skupin budov

### notifikace (1)
- `/api/notifikace/kategorie/v1` – Vrátí seznam definovaných kategorií notifikací

### org (1)
- `/api/org/vut/soucasti/v1` – Vrátí seznam všech součástí VUT

### osoby (2)
- `/api/osoby/osoba/{osoba_id}/info/fotografie/pasova/v1` – Vrátí pasovou fotografii osoby
- `/api/osoby/osoba/{osoba_id}/info/zakladni/v2` – Vrátí základní informace o osobě

### předměty (10)
- ✅ `/api/predmety/aktualni_predmet/{aktualni_predmet_id}/odkazy/moodle/v1` – Vrátí odkaz na moodle, pokud existuje
- `/api/predmety/aktualni_predmet/{aktualni_predmet_id}/plany/v1` – Vrátí seznam programů, oborů, plánů ve kterých je předmět použit
- ✅ `/api/predmety/aktualni_predmet/{aktualni_predmet_id}/v1` – Vrátí detail předmětu
- ✅ `/api/predmety/aktualni_predmet/{aktualni_predmet_id}/vyucujici/v1` – Vrátí seznam vyučujících předmětu
- `/api/predmety/predmet/{predmet_id}/prerekvizity/v1` – Vrátí seznam prerekvizit předmětu
- `/api/predmety/predmet/{predmet_id}/statistika/hodnoceni/v1` – Vrátí statistiku hodnocení předmětu
- `/api/predmety/predmet/{predmet_id}/statistika/hodnoceni/v2` – Vrátí statistiku hodnocení předmětu - podle ukonceni v EI
- ✅ `/api/predmety/povinnosti/v1` – Vrátí seznam povinností předmětů ke studentovi
- `/api/predmety/typy-rozvrhovych-jednotek/v1` – Vrátí seznam typů rozvrhových jednotek
- `/api/predmety/typy-ukonceni/v1` – Vrátí seznam typů ukončení předmětu

### rozvrhy (39)
- ✅ `/api/rozvrh/aktualni_predmet/{aktualni_predmet_id}/terminy/v3` – Vrátí rozvrh předmětu - termíny zkoušek
- `/api/rozvrh/aktualni_predmet/{aktualni_predmet_id}/vyucovani/tydny/v2` – Vrátí týdny rozvrhu předmětu
- `/api/rozvrh/mistnost/{mistnost_id}/komise-prijimacich-zkousek/v1` – Vrátí rozvrh místnosti - komise přijímacích zkoušek
- `/api/rozvrh/mistnost/{mistnost_id}/komise-szz/v1` – Vrátí rozvrh místnosti - komise szz
- `/api/rozvrh/mistnost/{mistnost_id}/konzultacni-hodiny/v1` – Konzultační hodiny v místnosti
- `/api/rozvrh/mistnost/{mistnost_id}/promoce/v1` – Vrátí rozvrh místnosti - termíny promocí
- `/api/rozvrh/mistnost/{mistnost_id}/rezervace/v1` – Vrátí rozvrh místnosti - rezervace místností
- `/api/rozvrh/mistnost/{mistnost_id}/terminy/v3` – Vrátí rozvrh místnosti - termíny zkoušek
- `/api/rozvrh/mistnost/{mistnost_id}/vyucovani/tydny/v1` – Vrátí týdny rozvrhu místnosti
- `/api/rozvrh/mistnost/{mistnost_id}/vyucovani/tydny/v2` – Vrátí týdny rozvrhu místnosti
- `/api/rozvrh/osoba/{osoba_id}/konzultacni-hodiny/v1` – Konzultační hodiny osoby
- `/api/rozvrh/osoba/{osoba_id}/rezervace/v1` – Vrátí rozvrh místnosti - rezervace místností
- `/api/rozvrh/osoba/{osoba_id}/terminy/v3` – Vrátí rozvrh osoby - termíny zkoušek
- `/api/rozvrh/osoba/{osoba_id}/vyucovani/tydny/v1` – Vrátí týdny rozvrhu osoby
- `/api/rozvrh/osoba/{osoba_id}/vyucovani/tydny/v2` – Vrátí týdny rozvrhu osoby
- `/api/rozvrh/prednaskova_skupina/{prednaskova_skupina_id}/vyucovani/tydny/v2` – Vrátí týdny rozvrhu přednáškové skupiny
- `/api/rozvrh/prednaskova_skupina/{prednaskova_skupina_id}/vyucovani/v1` – Vrátí rozvrh přednáškové skupiny - vyučování, bloky a dny (bez místností, vyučujících a studijních skupin)
- `/api/rozvrh/studijni_skupina/{studijni_skupina_id}/vyucovani/tydny/v1` – Vrátí týdny rozvrhu studijní skupiny
- `/api/rozvrh/studijni_skupina/{studijni_skupina_id}/vyucovani/tydny/v2` – Vrátí týdny rozvrhu studijní skupiny
- `/api/rozvrh/termin/{termin_id}/mistnosti/v2` – Vrátí místnosti termínu zkoušky
- `/api/rozvrh/vyuc_blok_den/{vyuc_blok_den_id}/mistnosti/v1` – Vrátí seznam místností ke dni bloku vyučování
- `/api/rozvrh/vyuc_blok_den/{vyuc_blok_den_id}/vyucujici/v1` – Vrátí seznam vyučujících ke dni bloku vyučování
- `/api/rozvrh/vyucovani/{vyucovani_id}/mistnosti/podrobne/v1` – Vrátí seznam místností ke dni bloku vyučování
- `/api/rozvrh/vyucovani/{vyucovani_id}/mistnosti/v1` – Vrátí seznam místností k vyučování
- `/api/rozvrh/vyucovani/{vyucovani_id}/popis-limitu/v1` – Načtení popisu limitu vyučování
- `/api/rozvrh/vyucovani/{vyucovani_id}/skupiny/v1` – Vrátí seznam studijních skupin a přednáškových skupin k vyučování
- `/api/rozvrh/vyucovani/{vyucovani_id}/vyucujici/podrobne/v1` – Vrátí seznam vyučujících ke dni bloku vyučování
- `/api/rozvrh/vyucovani/{vyucovani_id}/vyucujici/v1` – Vrátí seznam vyučujících k vyučování
- `/api/rozvrh/vyucovani_blok/{vyucovani_blok_id}/mistnosti/podrobne/v1` – Vrátí seznam místností ke dni bloku vyučování
- `/api/rozvrh/vyucovani_blok/{vyucovani_blok_id}/mistnosti/v1` – Vrátí seznam místností k bloku vyučování
- `/api/rozvrh/vyucovani_blok/{vyucovani_blok_id}/vyucujici/podrobne/v1` – Vrátí seznam vyučujících ke dni bloku vyučování
- `/api/rozvrh/vyucovani_blok/{vyucovani_blok_id}/vyucujici/v1` – Vrátí seznam vyučujících k bloku vyučování
- ✅ `/api/rozvrh/moje/tydny/v1` – Vrátí seznam týdnů semestrů mých studií
- `/api/rozvrh/osobni/konzultacni-hodiny/v1` – Moje konzultační hodiny
- `/api/rozvrh/osobni/rezervace/v1` – Vrátí rozvrh místnosti - rezervace místností
- ✅ `/api/rozvrh/osobni/terminy/v3` – Vrátí můj rozvrh - termíny zkoušek
- `/api/rozvrh/osobni/vyucovani/tydny/v1` – Vrátí týdny mého rozvrhu
- `/api/rozvrh/osobni/vyucovani/tydny/v2` – Vrátí týdny mého rozvrhu — 400 bez parametrů (chce datum_od + datum_do nebo rok)
- `/api/rozvrh/osobni/vyucovani/tydny/v2/old20261008` – Vrátí týdny mého rozvrhu

### vyhledávání (2)
- `/api/vyhledavani/najdi/qr/v1` – Vyhledá osobu podle QR kódu
- `/api/vyhledavani/najdi/v1` – Vyhledá osobu nebo předmět — 400 – neznám název parametru (q nebere)
