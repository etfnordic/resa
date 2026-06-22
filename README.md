# Friresans 🚆

Reseplanerare för kollektivtrafik i Sverige **utan förhandsbokning**.  
Filtrerar bort SJ, Snälltåget och andra operatörer som kräver biljettköp i förväg.

Data via [ResRobot v2.1 / Trafiklab](https://www.trafiklab.se/api/our-apis/resrobot-v21/).

---

## Arkitektur

```
Browser  ──GET /api/trip──►  Cloudflare Worker  ──►  ResRobot API
                              (håller API-nyckel        (api.resrobot.se)
                               hemlig som secret)
         ◄── filtrerade resor ──────────────────────────────────────
```

**Varför en Worker?**  
ResRobot tillåter inte direktanrop från webbläsaren (CORS-begränsning + API-nyckel
måste skyddas). Workers kör på Cloudflares edge-nätverk globalt och är gratis upp
till 100 000 anrop/dygn.

---

## Kom igång

### 1. Klona repot

```bash
git clone https://github.com/DITT-KONTO/friresans.git
cd friresans
npm install
```

### 2. Skaffa en ResRobot API-nyckel (gratis)

1. Gå till [trafiklab.se](https://www.trafiklab.se) och skapa ett konto
2. Klicka **Projekt** → **Skapa nytt projekt**
3. Lägg till API:et **ResRobot Reseplanerare v2.1**
4. Klicka **Hämta nyckel** och kopiera nyckeln

### 3. Lokal utveckling

```bash
# Kopiera exempelfilen och lägg in din nyckel
cp .dev.vars.example .dev.vars
# Öppna .dev.vars och ersätt 'paste-your-key-here' med din nyckel

# Starta lokal dev-server (öppnar http://localhost:8787)
npm run dev
```

### 4. Deploya till Cloudflare

#### Alternativ A – manuellt (enklast)

```bash
# Logga in på Cloudflare
npx wrangler login

# Sätt API-nyckeln som krypterad secret (klistras aldrig i kod)
npm run secret
# → Klistra in nyckeln och tryck Enter

# Deploya
npm run deploy
```

Din app är live på `https://friresans.<ditt-subdomain>.workers.dev`

#### Alternativ B – GitHub Actions (automatisk deploy vid push)

1. Gå till [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens)
   → **Create Token** → använd mallen **Edit Cloudflare Workers**

2. Hitta ditt **Account ID** på Cloudflare-dashboardens startsida (höger kolumn)

3. Lägg till dessa som GitHub Secrets (repo → Settings → Secrets → Actions):
   - `CLOUDFLARE_API_TOKEN` – API-token från steg 1
   - `CLOUDFLARE_ACCOUNT_ID` – Account ID från steg 2

4. Sätt ResRobot-nyckeln **en gång** lokalt:
   ```bash
   npx wrangler secret put RESROBOT_KEY
   ```

5. Pusha till `main` → GitHub Actions deployar automatiskt.

---

## Projektstruktur

```
friresans/
├── src/
│   └── worker.js          # Cloudflare Worker (proxy + filtrering)
├── public/
│   └── index.html         # Frontend (statisk HTML/CSS/JS)
├── .github/
│   └── workflows/
│       └── deploy.yml     # GitHub Actions pipeline
├── wrangler.toml          # Cloudflare Workers-konfiguration
├── package.json
├── .dev.vars.example      # Mall för lokal API-nyckel (ej committad)
└── .gitignore
```

---

## API-endpoints (Worker)

| Endpoint | Parametrar | Beskrivning |
|---|---|---|
| `GET /api/stops` | `q=<sökterm>` | Hållplatssökning |
| `GET /api/trip` | `from=<id>`, `to=<id>`, `date=YYYY-MM-DD`, `time=HH:MM`, `products=<bitmask>` | Reseplanerare |
| `GET /*` | – | Statiska filer (public/) |

### Products bitmask
| Värde | Trafikslag |
|---|---|
| 2 | Regionaltåg |
| 4 | Lokaltåg |
| 8 | Buss |
| 16 | Expressbuss |
| 32 | Båt |
| 64 | Tunnelbana |
| 128 | Spårvagn |

Kombinera med bitwise OR, t.ex. `2+4+8+16+32+64+128 = 254` för allt utom fjärrtåg.

---

## Filtrerade operatörer (bokningspliktiga)

- SJ
- Snälltåget
- Vy Tåg
- MTR Express
- Inlandsbanan

Resor med dessa operatörer returneras aldrig av `/api/trip`.

---

## Licens

MIT
