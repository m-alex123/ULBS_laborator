# P23 · Ethical Sneaker Price Monitor

> Proiect realizat în cadrul activităților de laborator ULBS (Ingineria Programării / Tehnologii Web — Categoria E: Integrări & fișiere).

Sistem web de monitorizare etică a prețurilor și disponibilității pentru încălțăminte sport (*sneakers*) pe 3 retaileri din România (`jdsports.ro`, `sizeer.ro`, `buzzsneakers.ro`), cu deduplicare după SKU, istoric de prețuri, mod Vizitator (*Guest*) read-only, autentificare server-side cu roluri (`user` / `admin`), detecție de derivă (*Drift Detection*), panou de administrare și notificări prin Telegram Bot API și Email SMTP.

- **Aplicație Live (Render):** https://pricemonitor-ma.onrender.com/ (Login: https://pricemonitor-ma.onrender.com/login)
- **Document predare & detalii evaluare:** vezi [SUBMISSION.md](SUBMISSION.md) *(credențialele mediului live sunt transmise separat evaluatorului și nu sunt incluse în acest fișier)*.

---

## Stivă Tehnologică (`requirements.txt`, `app/`)

- **Backend & Web SSR:** Python 3, **FastAPI**, **Uvicorn**, **Jinja2** (`DS-01`..`DS-05`), CSS pur (`app/web/static/css/p23.css`) și **Chart.js** pentru istoricul de prețuri (`DS-03`).
- **Persistență:** **SQLAlchemy 2.0** cu **SQLite** ca bază de date implicită (`sqlite:///./data/pricemonitor.db`, fără servicii externe necesare local) și suport opțional pentru **PostgreSQL** (`psycopg` v3) prin variabila de mediu `DATABASE_URL`.
- **Autentificare & Securitate:** hash-uire parole cu **bcrypt**, cookie-uri `HttpOnly` (`SameSite=Lax`, `Secure` în producție) semnate **HMAC-SHA256** (`p23_session`), protecție CSRF, antete de securitate HTTP și control al rolurilor (`user` / `admin`) pe server.
- **Scraping Etic & Deduplicare:** **httpx**, **BeautifulSoup4**, `urllib.robotparser` + reguli wildcard RFC-9309 (`*`/`$`), cache `robots.txt` 24h (fail-closed), *Polite Polling* (`delay >= 10s`, `<= 30 req/h`), *Drift Detection* cu snapshot-uri HTML în `storage/snapshots/` și deduplicare multi-magazin după SKU.
- **Notificări:** **Telegram Bot API** (push real când `TELEGRAM_BOT_TOKEN` este configurat) și **Email SMTP** în mod **Safe / Preview** când credențialele SMTP nu sunt configurate, cu deduplicare în `NotificationLog`.
- **Testare & Verificare:** **pytest** (110 teste automate offline) și `docs/agents/tools/ledger-lint.py`.

---

## Configurare și Rulare Locală (Python + SQLite, fără Docker)

Proiectul rulează nativ în Python folosind baza de date locală **SQLite** (`data/pricemonitor.db`); Docker și PostgreSQL **nu** sunt necesare.

1. **Creează mediul virtual și instalează dependențele:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. **Inițializează schema și populează datele demonstrative (idempotent):**
   ```bash
   python3 -m app.db.seed
   ```
3. **Pornește serverul FastAPI:**
   ```bash
   uvicorn app.main:app --reload
   ```
4. **Accesează aplicația locală:**
   - Health check: `http://127.0.0.1:8000/health` → `{"status":"ok","database":"ok"}`
   - Catalog public (Guest read-only): `http://127.0.0.1:8000/catalog`
   - Autentificare / Înregistrare: `http://127.0.0.1:8000/login` / `http://127.0.0.1:8000/register`
   - Watchlist, Setări & Panou Admin: `/watchlist`, `/settings`, `/admin`
   - Conturi seed pentru mediul local `development` (`user@pricemonitor.local` și `admin@pricemonitor.local`): configurate prin `SEED_USER_*` / `SEED_ADMIN_*` din `app/core/config.py` (sau suprascrise în `.env`).
5. **Rulare manuală worker de scraping (opțional, o singură trecere):**
   ```bash
   python3 -m app.worker.runner --once
   ```

> **Notă opțională (PostgreSQL / Docker):** Dacă vrei să folosești o instanță PostgreSQL (ex. în producție), setează `DATABASE_URL=postgresql+psycopg://...` în mediu sau `.env`. Fișierele `Dockerfile` și `docker-compose.yml` sunt păstrate strict opțional pentru rulare containerizată.

---

## Verificări Automate

```bash
.venv/bin/pytest -v
python3 docs/agents/tools/ledger-lint.py
```

- `.venv/bin/pytest -v` rulează suita completă de **110 teste** offline (modele SQLAlchemy, securitate bcrypt/HMAC/CSRF, seed idempotent, client politicos `robots.txt`, adaptoare HTML, *Drift Detection*, deduplicare SKU, mod Guest + `DS-03`, ingestie URL watchlist, worker CLI, notificări Email/Telegram `DS-04` și panou Admin `DS-05`).
- `python3 docs/agents/tools/ledger-lint.py` validează integritatea registrului de decizii, tipare și contracte (`✓ ledger ok`).

---

## Variabile de Mediu (`app/core/config.py` & `.env.example`)

| Variabilă | Valoare implicită (dev) | Rol |
|---|---|---|
| `ENVIRONMENT` | `development` | `production` impune `SECRET_KEY` explicit (`>= 32` caractere) și cookie `Secure` |
| `APP_NAME` | `P23 Ethical Sneaker Price Monitor` | Titlul aplicației FastAPI |
| `DATABASE_URL` | `sqlite:///./data/pricemonitor.db` | SQLite local implicit; opțional `postgresql+psycopg://...` pentru PostgreSQL |
| `SNAPSHOTS_DIR` | `storage/snapshots` | Director local pentru snapshot-urile HTML salvate la derivă/erori |
| `SECRET_KEY` | `dev-only-change-before-production` | Cheie HMAC-SHA256 pentru semnarea cookie-urilor de sesiune și token-urilor CSRF |
| `SESSION_COOKIE_NAME` | `p23_session` | Numele cookie-ului `HttpOnly` de sesiune |
| `SESSION_MAX_AGE_SECONDS` | `604800` | Durata de viață a sesiunii (7 zile) |
| `DEFAULT_POLLING_INTERVAL_MINUTES` | `360` | Interval implicit de verificare (6 ore, conform `D-002`) |
| `DEFAULT_MIN_DELAY_SECONDS` | `10` | Pauză minimă între cereri către același domeniu (`>= 10s`) |
| `DEFAULT_MAX_REQUESTS_PER_HOUR` | `30` | Limită maximă cereri/oră per domeniu (`<= 30`) |
| `ROBOTS_CACHE_TTL_HOURS` | `24` | TTL cache local pentru `robots.txt` |
| `ENABLE_BACKGROUND_WORKER` | `False` | Activează/dezactivează bucla automată de polling în lifespan-ul FastAPI |
| `WORKER_LOOP_SLEEP_SECONDS` | `60` | Pauza între iterațiile buclei background (`>= 5s`) |
| `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` | `admin@pricemonitor.local` / *(dev default)* | Cont administrator inițial creat de `python3 -m app.db.seed` |
| `SEED_USER_EMAIL` / `SEED_USER_PASSWORD` | `user@pricemonitor.local` / *(dev default)* | Cont utilizator demo cu watchlist preîncărcat |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_BOT_USERNAME` | *(opțional)* | Configurare Telegram Bot API pentru notificări push reale |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | *(opțional, `SMTP_PORT=587`)* | Server SMTP pentru alerte Email (fără `SMTP_HOST`, canalul rulează în mod *Safe / Preview*) |

---

## Fundamentare & Politică Etică (`INTERVIEW.md` & `ETHICS.md`)

- **Validare nevoi ([INTERVIEW.md](INTERVIEW.md), 7 respondenți, 16.11.2026):**
  - **Categorie țintă:** Încălțăminte / articole sportive (*sneakers*, aleasă de **71,4%** dintre respondenți).
  - **Frecvență polling:** **6 ore** (4 verificări/zi, acoperă nevoile celor **57,2%** care verifică zilnic prețurile).
  - **Praguri de alertă:** scădere sub prag fix (**57,1%**), reducere `>= 15–20%` (**57,1%**), revenire în stoc (**28,6%**).
  - **Canale preferate:** Email (**100%**), Email + Telegram (**14,3%**), grafic istoric (**85,7%**).
- **Politică etică și legalitate ([ETHICS.md](ETHICS.md), 18.11.2026):**
  - **Magazine aprobate (3):** `jdsports.ro`, `sizeer.ro`, `buzzsneakers.ro` (pagini individuale de produs permise în `robots.txt`; rute `/search*`, `/cos/*`, `/login` excluse).
  - **Magazine respinse:** `zara.com` (ToS anti-scraping + WAF), `fashiondays.ro` (`robots.txt` redirect HTML), `epantofi.ro` (`robots.txt` 404 + anti-bot).
  - **Politețe:** `User-Agent` transparent `ULBS-Web2-PriceMonitor/1.0 (+https://github.com/m-alex123/ULBS_laborator)`, `delay >= 10s`, `<= 30 req/h`, cache `robots.txt` la `24h`.

---

## Arhitectura Sistemului

```mermaid
flowchart LR
    U[Browser / Student / Guest] -->|HTTP / HTTPS| W[FastAPI SSR<br/>app/main.py + Jinja2 DS-01..DS-05]
    W -->|Session Auth HMAC + bcrypt + CSRF| A[app/web/deps.py & auth.py]
    W -->|Catalog, Watchlist, Setări, Admin| S[app/services/]
    S -->|SQLAlchemy 2.0| DB[(SQLite implicit<br/>sau PostgreSQL via DATABASE_URL)]
    W -->|GET /health| H[app/web/routers/health.py]
    H --> DB
    WK[Worker & Ethical Scrapers<br/>app/worker/ + app/scraping/] -->|robots.txt + 10s delay| R[jdsports.ro / sizeer.ro / buzzsneakers.ro]
    WK -->|Drift Snapshots| ST[(storage/snapshots/)]
    WK --> DB
    WK -->|Alerte validate| N[Telegram Bot API & SMTP Safe/Preview]
```

## Documentație Suplimentară

- [SUBMISSION.md](SUBMISSION.md) — Informații predare, link aplicație live & demo video, arhitectură și comenzi rapide
- [API.md](API.md) — Specificația rutelor HTTP (`/health`, `/login`, `/register`, `/logout`, `/catalog`, `/products/{id}`, `/watchlist`, `/settings`, `/admin`)
- [docs/scope.md](docs/scope.md) — Domeniul de aplicare și cerințele funcționale P23
- [docs/agents/DECISIONS.md](docs/agents/DECISIONS.md) — Decizii arhitecturale (`D-001`..`D-007`)
- [docs/agents/CONTRACTS.md](docs/agents/CONTRACTS.md) — Contracte furnizate (`C-001`..`C-011`)
- [docs/agents/ARCHITECTURE.md](docs/agents/ARCHITECTURE.md) — Structura codului, modulele și stocarea datelor
