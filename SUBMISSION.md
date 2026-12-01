# Predare Proiect — P23: PriceMonitor (KicksRadar)

## 1. Informații Generale
* **Proiect:** P23 — PriceMonitor (Monitorizare etică prețuri sneakers & detecție derivă adaptoare)
* **Aplicație Live (Render):** https://pricemonitor-ma.onrender.com/ (Login direct: https://pricemonitor-ma.onrender.com/login)
* **Videoclip Demo (2–3 min):** https://drive.google.com/file/d/1GSaR6gqYytYhYQumPM2g3EOotzUipREW/view?usp=sharing
* **Repository GitHub:** https://github.com/m-alex123/ULBS_laborator.git

## 2. Credențiale de Test (Mediu Live / Producție)
* **Utilizator standard (Watchlist & Setări):**
  * **Email:** `user@pricemonitor.local`
  * **Parolă:** *(transmisă privat evaluatorului pentru mediul live; pentru rulare locală se folosește configurația din `.env` / mod dezvoltare)*
* **Administrator (Sănătate adaptoare, Snapshot-uri HTML & Deduplicare):**
  * **Email:** `admin@pricemonitor.local`
  * **Parolă:** *(transmisă privat evaluatorului pentru mediul live; pentru rulare locală se folosește configurația din `.env` / mod dezvoltare)*
* **Mod Vizitator (Guest):** Acces direct read-only la catalog (`/catalog`) și la paginile comparative de produse (`/products/{canonical_id}`) fără autentificare, plus înregistrare cont nou (`/register`).

## 3. Arhitectură și Funcționalități Implementate
* **S1 — Fundație & Modele Canonice:** Schema SQLAlchemy 2.0 (`CanonicalProduct`, `ProductListing`, `PriceHistory`, `WatchlistItem`, `NotificationLog`, `SiteConfig`, `AdapterRunLog`, `User`), suport dual SQLite (local/teste) și PostgreSQL 16 (producție/Docker) cu inițializare și migrări aditive idempotente (`init_db()`), autentificare cu hash-uire `bcrypt` și cookie-uri `HttpOnly` semnate HMAC-SHA256, protecție CSRF, antete de securitate (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`) și seed idempotent (`python3 -m app.db.seed`).
* **S2 — Adaptoare Etice, Deduplicare & Detecție Derivă (Drift Detection):**
  * Adaptoare dedicate pentru `jdsports.ro`, `sizeer.ro` și `buzzsneakers.ro` cu verificarea `robots.txt` (inclusiv reguli wildcard `*`/`$` și cache 24h), pauză minimă `>= 10s` și plafon `<= 30 req/h` per domeniu (`Polite Polling`).
  * Deduplicare multi-magazin pe baza codului SKU normalizat al producătorului și a similarității de titlu (marcând potrivirile incerte cu `match_needs_review=True`).
  * **Protecție la derivă (`status="suspect"`):** Citirile cu preț invalid (`< 50 RON` / `<= 0`), variații anormale (`> 70%` scădere sau `> 200%` creștere), similaritate a titlului `< 60%` sau câmpuri lipsă sunt izolate automat, excluse din statistici/alerte și salvate cu snapshot HTML în `storage/snapshots/` pentru inspecție în `/admin`.
* **S3 — Watchlist, Alerte Telegram/Email & Panou Admin:**
  * Gestionare Watchlist (`/` și `/watchlist`) cu preț țintă (`RON`), istoric vizual Chart.js (`DS-03`) și comparație cross-site pe cei 3 retaileri.
  * Notificări push reale prin **Telegram Bot API** (cu ghid de conectare în 2 pași în `/settings`) și canal **Email SMTP** în mod *Safe / Preview* când credențialele SMTP nu sunt configurate (cu deduplicarea alertelor în `NotificationLog`).
  * Panou `/admin` (`DS-05`) pentru monitorizarea sănătății adaptoarelor (`healthy` / `suspect` / `circuit_open`), vizualizarea snapshot-urilor HTML escapate, resetarea stării adaptoarelor și gestionarea mapărilor de deduplicare SKU.

## 4. Rulare Locală & Verificare Automată
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 -m app.db.seed
uvicorn app.main:app --reload
```

Verificări automate:
```bash
.venv/bin/pytest -v
python3 docs/agents/tools/ledger-lint.py
```
