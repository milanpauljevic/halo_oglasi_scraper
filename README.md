# HaloOglasi skrejper

Na svakih ~15 minuta proverava nove oglase za izdavanje stanova na [HaloOglasi](https://www.halooglasi.com)
i za svaki nov oglas šalje Telegram poruku (slika, cena, m², sobe, lokacija, link).
Radi na GitHub Actions, i kad ti je računar ugašen.

Delovi sistema:
- **GitHub Actions** pokreće skriptu.
- **Rezidencijalni proxy** (DataImpulse) je potreban jer HaloOglasi (Cloudflare) blokira GitHub servere.
  Košta najmanje 5 $ uplate, što traje mesecima.
- **cron-job.org** (besplatno) pokreće workflow na svakih 15 min, jer GitHub-ov raspored ume da
  preskače pokretanja satima.

Filteri su u [config.yaml](config.yaml): Novi Beograd, do 600 €, 2.0+ sobe, bez Ledina i Surčina.

## 1. Napravi Telegram bota (2 min)

1. U Telegramu (pretraga/lupa) otvori **@BotFather** (plava kvačica), dodirni **Start** i pošalji `/newbot`.
2. Unesi ime bota (bilo koje), pa korisničko ime koje se završava na `bot` (npr. `moji_stanovi_bot`).
3. Dobićeš **token**. Ceo niz je token: cifre, dvotačka i ~35 karaktera, bez razmaka, npr.
   `7123456789:AAHk3x9_Fq-ZbW2mN8pLr5tYv1cXe0aB4dQ`. Ne deli ga ni sa kim.
   Kasnije ga opet vidiš preko `/mybots` → tvoj bot → **API Token** (ne diraj *Revoke*).
4. Otvori svog novog bota i dodirni **Start**. Bez ovoga bot ne može da ti piše.
5. **Chat id:** u pretrazi nađi **@userinfobot**, dodirni **Start**; broj pored **Id** je tvoj chat id.

## 2. Napravi proxy nalog (DataImpulse)

1. Registruj se na **https://dataimpulse.com** i uplati minimum (5 $) za **Residential** proxy.
   Skripta troši oko 0,1–0,5 GB mesečno (~1 $/GB), pa uplata traje dugo; saobraćaj ne ističe.
2. U panelu (**https://dashboard.dataimpulse.com**) otvori **Proxy Access** i uzmi **login** i **password**.
   To nisu podaci za prijavu na sajt. Ako password sadrži `@ : / # ?`, resetuj ga dok ne dobiješ
   password bez tih znakova.
3. Host je `gw.dataimpulse.com`, port `823` (rotirajuće adrese, svaki zahtev nova IP).
4. Za IP adrese iz Srbije dodaj `__cr.rs` (dve donje crte) na login. Konačna adresa:
   ```
   http://TVOJLOGIN__cr.rs:TVOJPASSWORD@gw.dataimpulse.com:823
   ```
   To je vrednost za GitHub secret `PROXY_URL` (korak 3).

## 3. Napravi svoj repo na GitHub-u (sve iz browsera)

1. Otvori **https://github.com/milanpauljevic/halo_oglasi_scraper** i klikni
   **Use this template → Create a new repository**. Ostavi ga **Public**.
   (Ako nema dugmeta *Use this template*, klikni **Fork** → **Create fork**, pa u svom repou otvori
   **Actions** i klikni **I understand my workflows, go ahead and enable them**.)
   - **Javni** repo ima neograničene besplatne Actions minute. Tokeni i lozinke su u Secrets i ne vide se.
   - **Privatni** ima 2000 min/mesec, što na 15 min nije dovoljno; tada u `.github/workflows/scrape.yml`
     promeni cron na `*/30 * * * *`, a na cron-job.org (korak 4) izaberi *Every 30 minutes*.
2. U svom repou **obriši `seen.json`** (otvori ga → „…“ → **Delete file** → **Commit changes**).
   To je lista oglasa koje je video prethodni vlasnik; bez brisanja bi ti prvo pokretanje poslalo
   gomilu starih oglasa.
3. Podesi svoje filtere u `config.yaml` (otvori ga → olovka → **Commit changes**); vidi
   [Izmena filtera](#izmena-filtera).
4. **Settings → Secrets and variables → Actions → New repository secret**, dodaj sva tri:
   - `TELEGRAM_BOT_TOKEN`: ceo token od BotFather-a
   - `TELEGRAM_CHAT_ID`: samo broj od @userinfobot
   - `PROXY_URL`: `http://TVOJLOGIN__cr.rs:TVOJPASSWORD@gw.dataimpulse.com:823`
5. **Actions** tab → *HaloOglasi skrejper* → **Run workflow** da ga odmah pokreneš.
   Prvo pokretanje samo zapamti postojeće oglase i pošalje poruku „Praćenje pokrenuto“.
   Posle toga stižu samo novi oglasi.

Za ručno pokretanje uvek koristi **Run workflow**, ne *Re-run jobs*.

## 4. Pouzdan raspored preko cron-job.org

GitHub-ov `schedule` ume da preskoči pokretanja i po nekoliko sati. cron-job.org na svakih 15 min
poziva GitHub API i pokreće workflow, isto kao klik na **Run workflow**.

**GitHub token:**
1. Otvori **https://github.com/settings/personal-access-tokens/new** (Fine-grained token).
2. **Token name:** `cron-halo-oglasi`; **Expiration:** koliko ti treba (npr. 30 dana);
   **Repository access:** *Only select repositories* → ovaj repo;
   **Permissions → Repository permissions → Actions:** **Read and write**. Ostalo ne diraj.
3. **Generate token** i kopiraj ga (`github_pat_...`). Vidi se samo jednom.

**cron-job.org:**
1. Napravi nalog na **https://cron-job.org** → **Create cronjob**.
2. **Common:** URL
   `https://api.github.com/repos/<korisnik>/<repo>/actions/workflows/scrape.yml/dispatches`
   (zameni `<korisnik>` svojim GitHub imenom i `<repo>` imenom svog repoa),
   **Execution schedule:** *Every 15 minutes*.
3. **Advanced:** **Request method** `POST`; **Headers**:

   | Key | Value |
   |---|---|
   | `Authorization` | `Bearer github_pat_...` |
   | `Accept` | `application/vnd.github+json` |
   | `X-GitHub-Api-Version` | `2022-11-28` |
   | `Content-Type` | `application/json` |

   **Request body:** `{"ref":"main"}`
4. **Test run** treba da vrati **204** i da se u **Actions** pojavi novo pokretanje. Zatim **Create**.
   - **401:** token loše nalepljen (mora `Bearer`, razmak, token).
   - **403/404:** token nema **Actions: Read and write** ili nije izabran ovaj repo.

GitHub-ov `schedule` u workflow-u ostaje kao rezerva; pokretanja koja se poklope čekaju jedno drugo,
pa dupli oglasi ne stižu.

## Test da sve radi

1. Na GitHub-u otvori `seen.json` → olovka (Edit) i obriši **jedan red iz sredine** liste
   (ne poslednji, jer on nema zarez na kraju), pa **Commit changes**.
2. **Actions → Run workflow**. Za minut stiže taj oglas na Telegram, kao da je nov.

## Isključivanje

Kad ti skrejper više ne treba:
1. Na cron-job.org obriši (ili pauziraj) cronjob.
2. Na GitHub-u: **Actions → HaloOglasi skrejper → „…“ → Disable workflow**.
3. Po želji obriši GitHub token (**Settings → Developer settings → Personal access tokens**).

Neiskorišćen proxy saobraćaj ostaje na DataImpulse nalogu.

## Izmena filtera

Izmeni [config.yaml](config.yaml) direktno na GitHub-u (olovka → **Commit changes**). Polja:

| Polje | Značenje | Primer |
|---|---|---|
| `grad` | grad kao u HaloOglasi adresi | `beograd`, `novi-sad` |
| `lokacija` | jedna opština; prazno = ceo grad | `novi-beograd`, `vracar`, `zvezdara`, `savski-venac`, `stari-grad`, `zemun` |
| `cena_min` / `cena_max` | cena u € (`null` = bez ograničenja) | `600` |
| `sobe_min` / `sobe_max` | 0.5, 1.0, 1.5 … 5.0 (`null` = bez ograničenja) | `2.0` |
| `iskljuci_lokacije` | izbaci oglase iz ovih naselja (cele reči) | `[Ledine, Surčin]` |
| `iskljuci_reci` | izbaci oglase sa ovim rečima u naslovu/opisu | `[agencija]` |

`grad` i `lokacija` se spajaju u adresu `halooglasi.com/nekretnine/izdavanje-stanova/<grad>-<lokacija>`.
Proveri je tako što je otvoriš u browseru: ako se prikažu oglasi iz te opštine, naziv je dobar
(bez kvačica, razmak = crtica). Pogrešan naziv daje grešku `HTTP 404` u logu.
Za Novi Sad: `grad: novi-sad`, `lokacija:` prazno.

Kad promeniš filtere, obriši `seen.json`. Tako će sledeće pokretanje samo zapamtiti oglase koji već
postoje za nove filtere, umesto da ih sve pošalje.

## Lokalno pokretanje (opciono, za Windows)

Nije potrebno za rad na GitHub-u. Sa kućnog interneta proxy nije potreban.

```powershell
cd c:\HaloOglasiScraper
.\.venv\Scripts\python.exe scraper.py --dry-run          # samo ispis, bez Telegrama i bez čuvanja
$env:TELEGRAM_BOT_TOKEN="..."; $env:TELEGRAM_CHAT_ID="..."
.\.venv\Scripts\python.exe scraper.py --test-telegram    # probna poruka
.\.venv\Scripts\python.exe scraper.py                    # pravo pokretanje
$env:PROXY_URL="http://login__cr.rs:password@gw.dataimpulse.com:823"   # opciono: test preko proxy-ja
```

Novo okruženje: `python -m venv .venv` pa `.\.venv\Scripts\pip install -r requirements.txt`.

## Greške i napomene

- `HTTP 403 ... cf-mitigated=challenge` / „Ni pravi browser nije prošao Cloudflare proveru“:
  `PROXY_URL` nije postavljen ili ne radi (proveri login, password, `__cr.rs` i stanje na DataImpulse nalogu).
- `HTTP 404`: pogrešan `grad` ili `lokacija` u `config.yaml` (vidi [Izmena filtera](#izmena-filtera)).
- „TELEGRAM_BOT_TOKEN nije ispravan“: u secret stavi ceo token, bez razmaka i navodnika.
- „TELEGRAM_CHAT_ID nije ispravan“: proveri broj od @userinfobot i da si svom botu dodirnuo **Start**.
- Ako i pored proxy-ja stigne Cloudflare provera, skripta pokušava sa drugom IP adresom, a zatim pokreće
  pravi Chrome (SeleniumBase UC režim) preko istog proxy-ja. Lokalno: `$env:FORCE_BROWSER="1"`.
- „Sajt prijavljuje oglase, ali nijedan nije pročitan“: HaloOglasi je promenio izgled stranice i parser
  u `scraper.py` treba ažurirati.
- `seen.json` čuva ID-jeve viđenih oglasa (stariji od 120 dana se brišu).
