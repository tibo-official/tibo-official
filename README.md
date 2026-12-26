# Tibo Data Tools

Read-only Polymarket wallet conservation auditing & structured B2B web data packs (deterministic 5-file `.tar.gz` + `SHA256SUMS.txt`).

- **Storefront & Live Samples:** [tibo-official.github.io](https://tibo-official.github.io)
- **Instant Zero-Input Explorer:** [tibo-official.github.io/#explorer](https://tibo-official.github.io/#explorer)
- **Scope & Quote Desk:** [tibo95271@gmail.com](mailto:tibo95271@gmail.com)
- **Open-Source CLI & Recompute Bundles:** [github.com/tibo-official/polyedge-audit](https://github.com/tibo-official/polyedge-audit)

---

## Fixed-Scope Read-Only Data Packs (Sample-First)

Every delivery ships as a deterministic 5-file `.tar.gz` archive (`data.csv`, `data.jsonl`, `summary.json`, `METHODOLOGY.md`, `SHA256SUMS.txt`). Inspect live sanitized samples (`HTTP 200`) before sending any target list:

| SKU | Scope & Verified Schema | Live Public Sample | Flat Price |
| --- | --- | --- | --- |
| **`POLY-AUDIT-50`** | Up to **50 Polymarket wallets** · **32-column** core or **52-column** Deep Edition CSV + JSONL (`CONVERSION` & share-deficit fail-closed; post-fee net edge, maker-rebate vs taker alpha, `100ms`/`500ms`/`2s` copy-latency decay & `/v2/activity` sector HHI) | [`poly-audit-50-sample.csv`](https://tibo-official.github.io/samples/poly-audit-50-sample.csv) | **$49** |
| **`ATS-SNAPSHOT-25`** | Up to **25 companies** · **15-column** CSV + JSONL normalized across Ashby, Greenhouse, Lever & Workday with SSRF public-IP verification and SHA-256 `content_hash` | [`ats-snapshot-25-sample.csv`](https://tibo-official.github.io/samples/ats-snapshot-25-sample.csv) | **$39** |
| **`ADS-RADAR-25`** | Up to **25 target domains** · **13-column** CSV + JSONL from Google Ads Transparency Center strictly bound on RPC field `"14"` target-domain match | [`ads-radar-25-sample.csv`](https://tibo-official.github.io/samples/ads-radar-25-sample.csv) | **$59** |

---

## Open Methodology Benchmark Reports (Zero-Dependency Recompute)

Every benchmark ships with a pure Python 3.9+ standard-library recompute bundle (`python3 -I recompute.py`, `diff_count == 0` offline):

| Benchmark Report | Key Empirical Findings | Live Report & Recompute Bundle |
| --- | --- | --- |
| **`polymarket-top200-audit`** | Monthly Top-200 Polymarket wallets (`76,391` activity events): **14/200** share-conserved, **8/200** copy-eligible, `512` `CONVERSION` events fail-closed; median `$500` CLOB buy slippage **364.94 bps** across 30 live books | [Read Report](https://tibo-official.github.io/reports/polymarket-top200-audit/) · [Bundle](https://github.com/tibo-official/polyedge-audit/tree/main/reports/polymarket-top200-audit) |
| **`ai-saas-signals-2026q4`** | `261` YC B2B AI candidates (`team_size >= 25`) → **70** domain-verified ATS boards (**1,640** open roles, median `14.5`); **53** run field `"14"` domain-bound US Google Ads (`1,261` lower-bound creatives), **5** verified zero-ads | [Read Report](https://tibo-official.github.io/reports/ai-saas-signals-2026q4/) · [Bundle](https://github.com/tibo-official/polyedge-audit/tree/main/reports/ai-saas-signals-2026q4) |

---

## Precomputed Instant-Sample Coverage (`11,088` Verified Targets · `2026-12-26`)

- **Polymarket Multi-Board & Active-Tape Pool (`10,216` distinct wallets across `day/week/month/all` × `PNL/VOLUME` + 7 sector boards):** **977 / 10,216 (`9.56%`)** pass pre-fee cash-flow conservation without unresolved `CONVERSION` gaps; **169 / 10,216 (`1.65%`)** pass all 6 directional copy-eligibility checks; **129 / 10,216 (`1.26%`)** remain net-profitable at **2,000 ms (2 s)** copy latency (**105** at ranks `#201+` vs **24** in `#1–#200`, a **4.38×** uncrowded pool).
- **Market-Sector HHI Specialization (`2,837` `/v2/activity`-classified wallets across `29,965` indexed conditions):** Filterable live by sector (`Sports`, `Crypto`, `Politics`, `Macro`, `Tech & AI`, `Culture`, `Multi-Sector`) and `0x00..0xff` wallet prefix bucket at [`tibo-official.github.io/#explorer`](https://tibo-official.github.io/#explore=m:poly,sec:sports,c:c2000) — **`sports`** specialists account for **98 / 129 (`75.97%`)** of all 2s-resilient copy survivors (`median sector_hhi = 1.0000`), while **`crypto`** Top-200 collapses to **1 / 196 (`0.51%`)** vs **22 / 444 (`4.95%`)** at `#201+`.
- **4-Platform Multi-ATS Hiring Pool (`412` strictly domain-verified companies across Ashby `275`, Greenhouse `107`, Lever `21` & Workday `9` · `13,598` open roles · `4,161` remote):** Bound via first-party HTML link attributes, redirects, or job-URL domain ownership (`evidence_version = 4`, unverified slug collisions rejected fail-closed; browse Workday boards at [`#explore=m:b2b,p:workday`](https://tibo-official.github.io/#explore=m:b2b,p:workday)).
- **Google Ads Transparency Pool (`768` probed B2B domains · `454` active domains · `13,253` field-`"14"` domain-bound creatives · `314` verified zero-ads).**
- **Public coverage exports:** [`b2b-verified-coverage.csv`](https://tibo-official.github.io/samples/b2b-verified-coverage.csv) (`872` verified B2B domains · 9 columns) · [`catalog-coverage.json`](https://tibo-official.github.io/samples/catalog-coverage.json) (aggregate pool, board & rank-tier metrics).

---

## Open-Source CLI: [`polyedge-audit`](https://github.com/tibo-official/polyedge-audit) (`v0.2.0` · MIT)

Zero-dependency Python 3.9+ standard-library CLI for Data API v2 cursor-paginated leaderboard/wallet auditing (`--time-period {day,week,month,all}`, `--sort-by {PNL,VOLUME}`, `--anonymize-handles`, `python3 -I verify_report.py`) and live CLOB `/book` `$500` / `$2,000` VWAP slippage + CLOB V2 dynamic taker fees.

---

## Scope-First Ordering & Point-to-Point Settlement

1. **Inspect samples & send target list** — Filter live slices on [`tibo-official.github.io/#explorer`](https://tibo-official.github.io/#explorer) or download the sanitized CSV samples above, then open a 1-click [Sample & Quote Issue](https://github.com/tibo-official/polyedge-audit/issues/new?template=sample-quote-request.yml) or email [tibo95271@gmail.com](mailto:tibo95271@gmail.com).
2. **Confirm coverage & targeted preview** — Public endpoint reachability and edge cases are verified against our precomputed target catalog and live read-only endpoints; you receive a scoped summary, anonymized preview snippet, and confirmed flat quote (`$39` / `$49` / `$59`).
3. **Point-to-point settlement & delivery** — Non-custodial USDC/USDT receive instructions for your preferred network (Base, Polygon, Arbitrum, Solana, or Tron) are issued point-to-point inside your confirmed quote reply. Full 5-file `.tar.gz` + `SHA256SUMS.txt` ships once finality confirms.

---

## Operational & Custody Boundaries

- **Zero private keys:** Never displays static reusable cold-wallet addresses on public pages, never runs browser wallet connectors, and never requests private keys, seed phrases, trading API keys, or login credentials.
- **Strictly read-only public endpoints:** No CAPTCHA bypass, no login-wall circumvention, and no private account scraping. Unavailable endpoints and conservation-unknown wallets are disclosed transparently in `summary.json`.
