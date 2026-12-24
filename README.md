# Tibo Data Tools

Read-only Polymarket microstructure auditing & structured B2B web data feeds.

- **Landing page:** [tibo-official.github.io](https://tibo-official.github.io)
- **Contact:** [tibo95271@gmail.com](mailto:tibo95271@gmail.com)

---

## Open-Source Tooling

### [`polyedge-audit`](https://github.com/tibo-official/polyedge-audit) (MIT)

Read-only Python CLI for auditing Polymarket leaderboard wallets and live CLOB L2 orderbook execution friction:

- Screens leaderboard wallets for `SPLIT` / `MERGE` / `CONVERSION` arbitrage noise, two-sided market-making, short holding times, and closed-position sample size.
- Normalizes live CLOB `/book` depth and walks `$500` / `$2,000` notional for VWAP slippage and CLOB V2 dynamic taker fees from Gamma `feeSchedule`.
- Standard-library Python, machine-readable JSON output. **Zero private keys, zero API secrets, zero order placement.**

---

## Custom & Batch Data Delivery (Sample-First)

All batch deliveries are read-only snapshots or diffs from public endpoints, shipped as clean **JSONL + CSV** with a **SHA-256** verification manifest (`SHA256SUMS.txt`).

| Offering | Scope & Schema | Starting Price |
| --- | --- | --- |
| **Polymarket Wallet & Depth Audit Batches** | 25–100 target wallets + live `$500`/`$2,000` CLOB L2 VWAP slippage & CLOB V2 dynamic taker fee audit reports | **from $49 USDC/USDT** |
| **Public ATS Hiring-Signal Snapshots & Diffs** | Greenhouse, Lever, Ashby & Workday normalized **21-field schema** + SHA-256 `content_hash` diffing (`new` / `updated` / `closed`) | **from $75 USDC/USDT** |
| **Public Google Ads Transparency Snapshots & Diffs** | Public Google Ads Transparency Center creatives in a normalized **16-field schema** (advertiser ID, format, active dates, preview/image URLs, `content_hash`) | **from $79 USDC/USDT** |

---

## How Ordering Works (Sample-First, Zero-KYC Settlement)

1. **Send scope** — Email target wallets, company domains, or keywords + desired schema to [tibo95271@gmail.com](mailto:tibo95271@gmail.com) (or open an issue on [`polyedge-audit`](https://github.com/tibo-official/polyedge-audit/issues)).
2. **Verify a free sample first** — Receive a free 20-row verified sample (or 3 wallets + 2 orderbooks for Polymarket audits) before paying anything.
3. **Settle on-chain & receive full delivery** — Pay directly via non-custodial USDC/USDT and receive full JSONL/CSV + SHA-256 verification manifest (`SHA256SUMS.txt`) upon finality.

---

## Public Non-Custodial Settlement Addresses

Receive-only public addresses. Verify network and token before sending, then reply with your `tx_hash`.

| Network | Accepted Assets | Public Receive-Only Address |
| --- | --- | --- |
| **EVM** (Base / Polygon / Arbitrum) | USDC or USDT | `0x2eaa97FDddE72Fd968Ae9cbF997125e24c559f6f` |
| **Solana** | USDC (SPL) | `BujnGMzqQNJYpW1mbWNTWt2w5iGmjfY3vF8uPUb3k5nV` |
| **Tron** | USDT (TRC-20) | `TUnUxgSNweKzVW678T9E42wRiaFNRXuuAe` |

---

## Scope & Security Boundaries

- Strictly read-only public data pipelines: no private key custody, no automated trade execution, no return guarantees.
- Publicly accessible sources only: no CAPTCHA bypasses, login-wall circumvention, or private account scraping.
- Independent open-source tooling (`github.com/tibo-official/polyedge-audit`); not affiliated with hosted copy-trading services.

Full catalog and copyable settlement details: **[https://tibo-official.github.io](https://tibo-official.github.io)**
