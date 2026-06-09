# ClickHouse Hyperliquid Data - Smart Wallets 2026

## Wallet Deep-Dive: #8 — `0x9ef0c73fb9cxxx2dd2a855e4`

**Query date:** 2026-06-07  
**Period:** Last 90 days (2026-03-09 to 2026-06-06)

---

## Profile

| Metric | Value |
|--------|-------|
| Sharpe | 15.8 |
| Sortino | 44.8 |
| Total PnL | $90,309 |
| Total Volume | $2.99M |
| PnL/Vol | 3.03% |
| Active Days | 23 |
| Win Rate | 73.9% |
| Profit Factor | 20x |

---

## Asset Breakdown

| Asset | Fills | Volume | PnL | PnL/Vol% | W fills | L fills |
|-------|-------|--------|-----|----------|---------|---------|
| `vntl:OPENAI` | 224 | $188K | $42,068 | 22.4% | 224 | 0 |
| `vntl:ANTHROPIC` | 896 | $497K | $22,642 | 4.6% | 132 | 56 |
| `cash:META` | 2,962 | $1.27M | $12,213 | 1.0% | 256 | 0 |
| `xyz:CBRS` | 224 | $697K | $11,969 | 1.7% | 131 | 41 |
| `vntl:SPACEX` | 25 | $11K | $1,417 | 12.9% | 25 | 0 |
| `xyz:INTC` | 58 | $135K | $0 | 0% | 0 | 0 |
| `xyz:AMD` | 9 | $54K | $0 | 0% | 0 | 0 |
| `xyz:DRAM` | 50 | $129K | $0 | 0% | 0 | 0 |

**Asset prefixes explained:**
- `vntl:` — venture tokens: tokenized pre-IPO private companies (OpenAI, Anthropic, SpaceX)
- `cash:` — cash-settled synthetic public equities (META)
- `xyz:` — another synthetic public equity wrapper (CBRS, INTC, AMD, DRAM)

---

## Fill Type Breakdown

| Fill Type | Fills | Volume | PnL | Avg Fill |
|-----------|-------|--------|-----|---------|
| Open Long | 2,823 | $949K | — | $336 |
| Open Short | 760 | $615K | — | $809 |
| Close Long | 505 | $842K | $55,698 | $1,667 |
| Close Short | 360 | $580K | $34,611 | $1,611 |

Both long and short. Closes are ~5x larger than opens — accumulates in small pieces, exits in larger chunks.

---

## Daily PnL

| Date | PnL | Volume | Fills | Markets |
|------|-----|--------|-------|---------|
| 2026-03-14 | +$10,134 | $511K | 2,127 | OPENAI, SPACEX, META |
| 2026-03-15 | +$2,537 | $181K | 674 | META, OPENAI |
| 2026-03-16 | +$451 | $19K | 31 | META |
| 2026-03-17 | +$11,763 | $624K | 227 | META |
| 2026-04-18 | +$371 | $117K | 290 | ANTHROPIC, SPACEX |
| 2026-04-19 | **+$17,228** | $207K | 498 | ANTHROPIC, OPENAI |
| 2026-04-20 | +$784 | $4K | 1 | OPENAI |
| 2026-04-21 | +$3,288 | $45K | 28 | OPENAI, ANTHROPIC, SPACEX |
| 2026-04-23 | +$598 | $11K | 2 | ANTHROPIC |
| 2026-04-24 | +$350 | $6K | 12 | ANTHROPIC |
| 2026-04-26 | +$195 | $4K | 2 | ANTHROPIC |
| 2026-04-28 | +$3,421 | $61K | 18 | ANTHROPIC |
| 2026-04-29 | **+$16,841** | $129K | 96 | ANTHROPIC |
| 2026-04-30 | +$1,490 | $15K | 1 | ANTHROPIC |
| 2026-05-01 | +$17 | $0.4K | 1 | ANTHROPIC |
| 2026-05-02 | -$145 | $6K | 52 | ANTHROPIC |
| 2026-05-03 | -$125 | $5K | 4 | ANTHROPIC |
| 2026-05-13 | $0 | $160K | 5 | CBRS |
| 2026-05-14 | **-$4,484** | $394K | 145 | CBRS (short squeeze) |
| 2026-05-21 | +$277 | $3K | 4 | CBRS |
| 2026-05-22 | **+$25,319** | $165K | 118 | CBRS (re-shorted, won) |
| 2026-06-03 | $0 | $318K | 117 | INTC, AMD, DRAM (open) |
| 2026-06-04 | $0 | $0 | 1 | — |

**Cumulative PnL peak:** ~$90K  
**Max drawdown:** $4,484 (the CBRS squeeze, May 14)

---

## Top Trades by PnL Impact

| Datetime | Asset | Type | Price | Size | Notional | PnL | Start Pos |
|----------|-------|------|-------|------|----------|-----|-----------|
| 2026-04-19 15:12 | `vntl:OPENAI` | Close Long | $892 | 47.9 | $42,747 | +$8,254 | 234 |
| 2026-05-14 15:02 | `xyz:CBRS` | Close Short | $339 | 147 | $49,999 | **-$6,017** | -728 |
| 2026-05-14 15:02 | `xyz:CBRS` | Close Short | $340 | 105 | $35,856 | **-$4,380** | -571 |
| 2026-04-19 13:14 | `vntl:OPENAI` | Close Long | $892 | 20.1 | $17,909 | +$3,458 | 256 |
| 2026-03-17 18:34 | `cash:META` | Close Long | $623 | 298 | $185,951 | +$3,136 | 589 |
| 2026-03-17 19:18 | `cash:META` | Close Long | $623 | 289 | $179,891 | +$2,946 | 289 |
| 2026-05-22 00:27 | `xyz:CBRS` | Close Short | $281 | 89.0 | $25,008 | +$2,877 | -565 |
| 2026-04-29 14:43 | `vntl:ANTHROPIC` | Close Short | $925 | 16.2 | $15,001 | +$2,825 | -61 |

---

## Strategy Assessment

### What this wallet is
A **tokenized pre-IPO / synthetic equity trader** — the most unusual strategy in the top 10. This is discretionary macro bets on private company valuations, not crypto.

### Edge breakdown
- **OPENAI (22.4% edge):** Perfect entry timing. No losing fills at all. Held a long through the entire run-up.
- **SPACEX (12.9% edge):** Small position, clean exit.
- **ANTHROPIC (4.6% edge):** More active — trades both sides. Likely has a fundamental view and fades short-term moves.
- **META (1.0% edge):** High-volume, tight-margin. Possibly using as a hedge or relative-value pair.
- **CBRS:** Got squeezed short on May 14 (-$4,484 net on the day; two individual fills lost -$10.4K but a simultaneous OPENAI close recovered +$1.8K), held conviction, reshorted May 22 and made it back 6x (+$25,319). Exceptional conviction trade.
- **INTC/AMD/DRAM:** Opened June 3. No PnL yet — positions still running as of query date (June 7th).

### Copy-trade verdict
**Not copy-tradeable.** This is discretionary fundamental research — bets on private company valuations. To follow this wallet you need:
1. The same macro/VC thesis on OpenAI, Anthropic, SpaceX
2. Conviction to hold through the CBRS-style squeezes
3. Access to the same tokenized equity markets

The edge is in the research, not the execution mechanics.

Data: https://onchaindivers.com/
