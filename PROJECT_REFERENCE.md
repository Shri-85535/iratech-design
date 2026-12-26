# Iratech Design — Project Reference & Architecture Ledger

Last Updated: `2026-12-07`

---

## 1. Live Web Presence (Cloudflare Pages)

| Resource | URL | Verified Status | Purpose |
| --- | --- | --- | --- |
| **Brand Landing Page** | `https://iratech-design.pages.dev/` | Deployed via `Shri-85535/iratech-design` | Dark-mode brand landing page (`index.html`) with Amazon Associates disclosure |
| **Privacy Policy** | `https://iratech-design.pages.dev/privacy` | **HTTP `200 OK`** (verified `2026-12-07`) | Compliant Privacy Policy (`privacy.html`) for Pinterest v5 API app review |
| **Pinterest Profile** | `https://www.pinterest.com/iratechdesign` | Official handle `iratechdesign` | Target Pinterest Business account |

### Website Repository (`Shri-85535/iratech-design`)
- **Local Path:** `c:\Users\ragha\OneDrive\Documents\Iratech_Design_CS`
- **Remote:** `https://github.com/Shri-85535/iratech-design.git` (`main`)
- **Files:** `index.html`, `privacy.html`, `.gitignore`, `PROJECT_REFERENCE.md`
- **Isolation Rule:** `iratech-pinterest-bot/` is git-ignored in the root website repo so Python source code, queue CSVs, and history JSONs are **never** deployed to `iratech-design.pages.dev`.

---

## 2. Automation Pipeline (`iratech-pinterest-bot`)

- **Local Path:** `c:\Users\ragha\OneDrive\Documents\Iratech_Design_CS\iratech-pinterest-bot`
- **Target GitHub Repo:** `https://github.com/Shri-85535/iratech-pinterest-bot.git` (`main`)

### MVC Directory Structure

```text
iratech-pinterest-bot/
├── .env.example                          # Secret template (App ID/Secret, Access/Refresh Tokens, GITHUB_TOKEN)
├── .gitignore
├── .github/workflows/publish_pins.yml    # Cron: 0 14,18,22 * * * UTC + 60-480s jitter + git commit/push
├── config.py                             # Fixed brand/compliance constants & validators
├── main.py                               # CLI entrypoint (--dry-run, --list-boards, publish)
├── requirements.txt                      # Pillow, requests, python-dotenv, PyNaCl, pytest
├── README.md
├── assets/backgrounds/                   # Generated gradient / photo backgrounds
├── data/
│   ├── queue.csv                         # Columns: id, asin, board_id, title, hook_text, description_body, background_image_path, status
│   └── history.json                      # Schema: [{"asin", "board_id", "pin_id", "posted_at"}]
├── output/                               # --dry-run preview.png target
├── scripts/
│   ├── create_sample_bg.py               # Fallback 1000x1500 dark gradient generator
│   ├── get_oauth_tokens.py               # One-time OAuth 2.0 localhost:8080 token generator (boards:write,pins:write)
│   └── switch_to_production.py           # Helper to switch Sandbox -> Production (config, pin-001, history, dry-run)
├── src/
│   ├── models/
│   │   ├── pin_item.py                   # PinItem, PinStatus, HistoryEntry, PinPayload
│   │   ├── queue_repository.py           # Atomic CSV persistence
│   │   └── history_repository.py         # Atomic JSON persistence & 30-day (asin, board_id) guard
│   ├── views/
│   │   ├── pin_renderer.py               # Pillow 1000x1500 2:3 graphic renderer
│   │   └── console_view.py               # CLI output formatter
│   ├── controllers/
│   │   └── pin_controller.py             # Orchestration controller (max 1 pin/run, 201 Created gate)
│   ├── services/
│   │   ├── github_secrets_service.py     # Optional GitHub Secrets updater on token rotation
│   │   └── pexels_service.py             # Pexels API vertical background fetcher + cache + fallbacks
│   ├── image_builder.py                  # Public Pillow rendering & AUTO background facade
│   └── pinterest_client.py               # Pinterest v5 API client (OAuth refresh, boards, create_pin)
└── tests/
    ├── test_compliance.py
    ├── test_repositories.py
    ├── test_image_builder.py
    ├── test_controller_and_client.py
    ├── test_pexels_and_auto_bg.py
    ├── test_oauth_helper.py
    └── test_switch_to_production.py
```

---

## 3. Non-Negotiable Compliance & Operational Invariants

1. **Brand & Affiliate Tag:**
   - Brand: `Iratech Design` | Pinterest Handle: `iratechdesign` | Amazon Store ID: `iratechdesign-20`
2. **Canonical Outbound Link:**
   - Strictly `https://www.amazon.com/dp/{asin}/?tag=iratechdesign-20` (10-char alphanumeric ASIN; URL shorteners prohibited).
3. **Ad Disclosure:**
   - Every pin `description` must begin with `#ad` as the very first characters on line 1.
4. **No Price Rendering:**
   - Pin graphics (`1000x1500` PNG) render `hook_text`, `Iratech Design` badge (`#2dd4bf`), and `Explore Setup →` CTA pill — never product prices.
5. **30-Day Deduplication:**
   - An `(asin, board_id)` pair cannot be republished if logged in `data/history.json` within the past 30 days.
6. **Single-Pin Rate & Atomic State Mutation:**
   - `main.py` processes at most **1** eligible `PENDING` row per run.
   - `data/queue.csv` (`POSTED`) and `data/history.json` are updated **only** upon HTTP `201 Created`.
7. **Automatic Background Resolution (`background_image_path = AUTO` or empty):**
   - Searches Pexels API (`PEXELS_API_KEY`, portrait orientation, `"minimalist desk setup"` / `"home office desk"`), caches to `output/cache/`, and renders the `1000x1500` overlay.
   - When `PEXELS_API_KEY` is missing or offline, rotates randomly through high-resolution portrait photography in `assets/backgrounds/` (skipping placeholder `desk_setup_*` files), or generates a smooth dark-teal gradient card if that folder is empty.
   - `PinRenderer` keeps the workspace photograph clean and renders only a minimal frosted `• IRATECH DESIGN` pill badge above Pinterest's bottom UI controls (no large headline card or redundant `Explore Setup` button).

---

## 4. Operational Runbook & Commands

```powershell
# 1. Run unit & integration tests
cd c:\Users\ragha\OneDrive\Documents\Iratech_Design_CS\iratech-pinterest-bot
python -m unittest discover -s tests -v

# 2. Generate fallback placeholder backgrounds
python scripts/create_sample_bg.py

# 3. Verify graphic & JSON payload locally (no network call, no state change)
python main.py --dry-run

# 4. Obtain initial Pinterest v5 access & refresh tokens (pins:write scope)
python scripts/get_oauth_tokens.py --write-env

# 5. List Pinterest boards to populate data/queue.csv
python main.py --list-boards

# 6. Switch from Sandbox to Production when ready (do not run until approved)
python scripts/switch_to_production.py
```

### Pending Setup Actions
- [x] Create GitHub repository `https://github.com/Shri-85535/iratech-pinterest-bot` and push `iratech-pinterest-bot/` (`main`).
- [x] Switch to Production API (`https://api.pinterest.com/v5`) after Standard access approval (`f384600`) and populate real 18-digit `board_id` values in `data/queue.csv`.
- [x] Run `python scripts/get_oauth_tokens.py --write-env` locally (`2026-12-26`) to obtain valid Production `PINTEREST_ACCESS_TOKEN` and `PINTEREST_REFRESH_TOKEN`.
- [x] Sync the fresh `PINTEREST_ACCESS_TOKEN` and `PINTEREST_REFRESH_TOKEN` (plus `PINTEREST_APP_ID` and `PINTEREST_APP_SECRET`) into GitHub Repository Secrets (`https://github.com/Shri-85535/iratech-pinterest-bot/settings/secrets/actions`).
- [x] Add a Fine-Grained PAT with `Secrets: Read and write` as `SECRETS_PAT` in GitHub Repository Secrets for 30-day automatic token rotation in CI.
