# 🎸 Thomann Cyber Deals tracker

Tracks **every** deal on [thomann.pl Cyber Deals](https://www.thomann.pl/special_cyber-deals.html) (all pages behind "Pokaż więcej") and reports what changed since the last check: new and removed deals, price drops and rises, discount changes, and stock changes. It runs for free on GitHub Actions and writes plain Markdown, so you can read it on any phone.

<!-- DASHBOARD:START -->
**Last check:** 2026-11-30 23:00 CET · **1686** deals tracked of 1687 advertised · checks every **3 h**

📋 [All deals](deals.md) · 👀 [Watchlist](watchlist.md) (0) · 🕘 [Change log](CHANGELOG.md) · ⚙️ [Settings](config.yml)

## Latest changes

❌ 18 removed deals · ✅ 1 back in stock · 📦 23 stock changes → [full report](changes/2026-11-30T2200Z.md)

### ❌ Removed deals (18)

| Product | Price | Discount | 30-day best | Stock | Badge |
|---|--:|--:|--:|---|---|
| [One Control Blackberry Bass OD Overdrive](https://www.thomann.pl/one_control_blackberry_bass_od_overdrive.htm) | 439 zł | ‑56% | 999 zł | Dostępny w magazynie |  |
| [One Control Hooker's Green Bass Machine 4K](https://www.thomann.pl/one_control_hookers_green_bass_machine_4k.htm) | 261 zł | ‑56% | 599 zł | Dostępny w magazynie |  |
| [SKB iSeries ST/T-Style Flight Case](https://www.thomann.pl/skb_iseries_st_t_style_flight_case.htm) | 1 299 zł | ‑31% | 1 877 zł | Dostępny w magazynie |  |
| [Ampeg RB-112](https://www.thomann.pl/ampeg_rb_112.htm) | 1 844 zł |  |  | Dostępny w magazynie |  |
| [Antelope Zen Quadro Synergy Core](https://www.thomann.pl/antelope_zen_quadro_synergy_core.htm) | 2 399 zł |  |  | Dostępny w magazynie |  |
| [Cort MBM-2 Meta Dry Satin Black LH](https://www.thomann.pl/cort_mbm_2_meta_dry_satin_black_lh.htm) | 1 969 zł |  |  | Dostępny w magazynie |  |
| [Efnote 3X E-Drum Set](https://www.thomann.pl/efnote_3x_e_drum_set.htm) | 9 799 zł |  |  | Dostępny w magazynie |  |
| [Focal Alpha Twin Evo](https://www.thomann.pl/focal_alpha_twin_evo.htm) | 1 699 zł |  |  | Dostępny w magazynie |  |
| [Gibson Les Paul Studio Smokehouse Bt](https://www.thomann.pl/gibson_les_paul_studio_smokehouse_bt.htm) | 6 666 zł |  |  | Dostępny w magazynie |  |
| [Hils HNT1R Black](https://www.thomann.pl/hils_hnt1r_black.htm) | 1 477 zł |  |  | Dostępny w magazynie |  |

…and 8 more in the full report.

### ✅ Back in stock (1)

| Product | Price | Was | Now |
|---|--:|---|---|
| [Sequential Fourm](https://www.thomann.pl/sequential_fourm.htm) | 2 899 zł | Krótki czas oczekiwania (zazwyczaj 2-5 dni) | **Dostępny w magazynie** |

### 📦 Stock changes (23)

| Product | Price | Was | Now |
|---|--:|---|---|
| [Shure SM 7 dB](https://www.thomann.pl/shure_sm_7_db.htm) | 2 333 zł | Dostępny w magazynie | **Dostępny za 2–3 tygodnie** |
| [Singular Sound BeatBuddy Mini 2](https://www.thomann.pl/singular_sound_beatbuddy_mini_2.htm) | 525 zł | Dostępny w magazynie | **Krótki czas oczekiwania (zazwyczaj 2-5 dni)** |
| [Orange Guitar Butler](https://www.thomann.pl/orange_guitar_butler.htm) | 699 zł | Dostępny w magazynie | **Krótki czas oczekiwania (zazwyczaj 2-5 dni)** |
| [EV ZLX 12P G2 Stereo Stand Bundle](https://www.thomann.pl/ev_zlx_12p_g2_stereo_stand_bundle.htm) | 4 555 zł | Dostępny w magazynie | **Krótki czas oczekiwania (zazwyczaj 2-5 dni)** |
| [Harley Benton TE-20HH SBK w/Marshall MG10G](https://www.thomann.pl/harley_benton_te_20hh_sbk_w_marshall_mg10g.htm) | 789 zł | Dostępny w magazynie | **Krótki czas oczekiwania (zazwyczaj 2-5 dni)** |
| [Stageworx LB-3 Lighting Stand Set Bundle](https://www.thomann.pl/stairville_lb_3_lighting_stand_set_bundle.htm) | 879 zł | Dostępny w magazynie | **Dostępny za 2–3 tygodnie** |
| [Yamaha CLP-875 B](https://www.thomann.pl/yamaha_clp_875_b.htm) | 13 080 zł | Dostępny w magazynie | **Dostępny za 1–2 tygodnie** |
| [Behringer X32 Rack Live 40 Bundle](https://www.thomann.pl/behringer_x32_rack_live_40_bundle.htm) | 3 599 zł | Dostępny w magazynie | **Dostępny za 2–3 tygodnie** |
| [Harley Benton ST-20HH Active SBK Bundle](https://www.thomann.pl/harley_benton_st_20hh_active_sbk_bundle_package.htm) | 749 zł | Dostępny w magazynie | **Krótki czas oczekiwania (zazwyczaj 2-5 dni)** |
| [Harley Benton Traveler-E-Steel](https://www.thomann.pl/harley_benton_traveler_e_steel.htm) | 289 zł | Dostępny w magazynie | **Krótki czas oczekiwania (zazwyczaj 2-5 dni)** |

…and 13 more in the full report.

<!-- DASHBOARD:END -->

---

## How it works

1. Something starts the workflow (see [What starts a check](#what-starts-a-check)). If `check_every_hours` in [config.yml](config.yml) says a check is due, it fetches `?pg=1`, `?pg=2`, … one page at a time until no new deals appear.
2. It compares the result with the last snapshot (`data/snapshot.json`) and writes:
   - **README.md**: this dashboard with the latest changes
   - **[deals.md](deals.md)**: every current deal in one table, with price, discount, 30-day best price, lowest price seen and stock
   - **[watchlist.md](watchlist.md)**: current deals matching your keywords
   - **[CHANGELOG.md](CHANGELOG.md)** + `changes/<time>.md`: the full history of changes (new, returned and removed deals, price, discount and stock changes)
   - `data/price_history.csv`: every price event, for spreadsheets
3. Optional alerts: a GitHub issue (GitHub emails it and sends it to the GitHub app) and/or an [ntfy](https://ntfy.sh) phone push.

Safety nets: a deal must be missing **2 checks in a row** before it counts as removed. If a check looks incomplete (a page never loaded, far fewer deals than last time, or fewer than Thomann itself advertises), removals are skipped for that run.

All times are shown in the zone set by `display_timezone`, and each check uses one time everywhere: the moment it started.

## What starts a check

The workflow can be started three ways. The title of each run in the **Actions** tab says which one it was:

| Run title | Started by |
|---|---|
| **Scheduled check (GitHub cron)** | GitHub's own timer (`cron` in `.github/workflows/track.yml`), every hour at :30 |
| **Scheduled check (started by Claude)** | An outside trigger that runs `gh workflow run track.yml --ref main -f force=false` |
| **Manual check** | You: **Actions → Track deals → Run workflow**, or `gh workflow run track.yml` |

A scheduled start only does a full check when `check_every_hours` have passed since the last scheduled check *started*; otherwise it ends after a few seconds. A manual check always runs and doesn't shift that rhythm.

GitHub does not guarantee its timer, and on this repo it has not fired at all, so an outside trigger does the job. Any scheduler that can run the command above works (a cron job on your own machine, cron-job.org with a token, a Claude scheduled task).

## Settings

Everything is in **[config.yml](config.yml)**. You can edit it on github.com or in the GitHub app:

| Setting | What it does |
|---|---|
| `schedule.check_every_hours` | Hours between scheduled checks (whatever starts the workflow must fire at least this often) |
| `schedule.active_from` / `active_until` | Only check during the sale |
| `report.show.*` | Which change types to report |
| `diff.min_price_change_pct` | Ignore price moves smaller than this (default 1 %) |
| `display_timezone` | Time zone for all times shown |
| `report.filters` | Minimum discount, price range, include/exclude keywords, section, stock |
| `report.deals_sort` | Sorting of deals.md (default: newest first, then biggest discount) |
| `watchlist` | Your keywords/products → watchlist.md + alerts |
| `alerts` | GitHub issue and/or ntfy push, which events, minimum drop % |
| `alerts.discord` | Discord message on new deals (or other change types) |
| `source.concurrency`, `source.delay_seconds` | How fast pages are fetched (default: one page every ~3 s, which Thomann doesn't throttle) |
| `source.cumulative_pages` | Shortcut: page 20 repeats pages 1–19, so those are skipped (checked on every run; 0 turns it off) |
| `source.url` | Track a different Thomann shop or deals page |

## Discord alerts

After each check that finds new deals, one message goes to a Discord channel listing them, with links to `deals.md` and the full report.

1. In Discord, open the channel's **Edit Channel → Integrations → Webhooks → New Webhook**, then **Copy Webhook URL**. You need the *Manage Webhooks* permission on that server.
2. Save it as a repo secret, never in config.yml:
   ```bash
   gh secret set DISCORD_WEBHOOK_URL
   ```
   (paste the URL when asked)
3. Adjust `alerts.discord` in config.yml: which change types (`on`), filters, and how many deals to list.

If the repo is private, people in the channel need access to the repo to open the `deals.md` link. The product links work for everyone.

## Share or set up your own copy

Anyone can **read** this repo if it's public. To get your own tracker with your own settings:

1. **Fork** this repo (or *Use this template*).
2. In your fork, open **Actions** and click **Enable workflows**.
3. Run **Track deals → Run workflow** once to save a baseline. If GitHub's timer fires for your fork, it runs by itself from then on; if not, see [What starts a check](#what-starts-a-check).
4. Edit `config.yml` to your taste.

Public repos get GitHub Actions for free with no limits. A private repo's free allowance (2,000 min/month) also covers hourly checks.

## Run locally

```bash
pip install -r requirements.txt
FORCE=1 python -m tracker.main
python -m unittest discover tests   # offline tests with a simulated shop (about 15 s)
```

The tests also run on GitHub whenever the code or `config.yml` changes (the **Tests** workflow), so a typo in the settings shows up as a failed run.

If a check parses 0 deals (Thomann changed its HTML), the workflow fails, GitHub emails you, and the raw page is attached to the failed run as `debug-html`.
