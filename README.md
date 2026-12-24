# DPX Stability Oracle

[![Live](https://img.shields.io/badge/live-stability.untitledfinancial.com-brightgreen)](https://stability.untitledfinancial.com)
[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

**Built by Victoria Lee Case** — founder, creator, and sole technical builder of DPX and Untitled_ LuxPerpetua Technologies, Inc.

**Live:** `https://stability.untitledfinancial.com`  
**License:** BSD 3-Clause — © 2024-2026 Victoria Case / Untitled_ LuxPerpetua Technologies, Inc.

---

## What it is

The DPX Stability Oracle is an 11-layer self-adjusting intelligence system that monitors global economic signals and predicts currency movements before they impact settlements. It is the signal backbone of the [DPX settlement rail](https://github.com/untitledfinancial/dpx-mcp).

```
Traditional systems:  Price drops → React → Emergency intervention → Maybe recovery
DPX Stability Oracle: Oil spike detected → Predict USD strength → Adjust weights → Peg holds
```

Two roles in the DPX system:

1. **Intelligence product** — pay-per-call macro/climate/ESG briefings via [x402](https://x402.org) (no API key required). Used directly by AI agents.
2. **Settlement gating** — every DPX settlement is oracle-gated. The oracle must return STABLE or CAUTION before a transaction executes.

---

## Part of the DPX product suite

| Service | Domain | Role |
|---------|--------|------|
| **Stability Oracle** | `stability.untitledfinancial.com` | FX rates · peg defense · AI briefings |
| [ESG Oracle](https://github.com/untitledfinancial/dpx-esg-oracle) | `esg.untitledfinancial.com` | ESG scores → settlement fees |
| [Compliance Oracle](https://github.com/untitledfinancial/dpx-compliance-public) | `compliance.untitledfinancial.com` | VoP · FATF R16 · AML |
| [DPX MCP Server](https://github.com/untitledfinancial/dpx-mcp) | `mcp.untitledfinancial.com` | 113 MCP tools for AI agents |
| Intelligence API | `intelligence.untitledfinancial.com` | Pay-per-call data endpoints |

---

## Oracle layers (v9.0)

The oracle synthesizes 32+ real-time signals across 11 layers, followed by synthesis stages and an AI reasoning pass. Tier weights are self-calibrating — the system adjusts its own signal weights based on prediction accuracy over time.

| Layer | Category |
|-------|----------|
| 0 | Climate & Environmental |
| 1 | Commodities & Energy |
| 2 | Macroeconomic |
| 3 | Currency & FX |
| 4 | Basket Verification |
| 5 | Infrastructure Weak Spots |
| 6 | War & Conflict |
| 7 | Bond Yields + Yield Curve |
| 8 | Geopolitical Risk |
| 9 | Capital Flows |
| 10 | USD Structural Health |

---

## Intelligence API

**Base URL:** `https://intelligence.untitledfinancial.com`

Pay per call in USDC on Base mainnet via [x402](https://x402.org). No API key. No subscription.

| Endpoint | Price | Cache | What it returns |
|----------|-------|-------|-----------------|
| `GET /intelligence/macro-stress` | $0.15 | 1h | Credit regime classification — spread, volatility, and lending signals with 2–6 week lead time for FX and commodity moves |
| `GET /intelligence/climate` | $0.25 | 24h | Precipitation anomalies across 10 agricultural zones vs historical baseline — commodity exposure and food inflation signals |
| `GET /intelligence/climate-pulse` | $0.25 | 6h | Near real-time climate anomaly pulse — active weather extremes, drought indices, and flood risk by region |
| `GET /intelligence/supply-chain` | $0.25 | 6h | Global supply chain pressure indices and critical waterway monitoring — goods inflation lead signal |
| `GET /intelligence/energy-transition` | $0.25 | 24h | Renewable share, grid carbon intensity, fossil demand curve |
| `GET /intelligence/esg/:address` | $0.25 | 6h | Entity-level ESG score from multi-source regulatory, environmental, and corporate compliance data |
| `GET /intelligence/earth-systems` | $0.50 | 48h | Planetary health dashboard — atmospheric concentrations, temperature, sea ice vs pre-industrial baseline, proximity to 9 climate tipping points |
| `GET /intelligence/instability` | $0.50 | 1h | Composite instability signal — cross-tier regime detection when macro, geopolitical, and climate signals compound |
| `GET /intelligence/cascade` | $0.75 | 30m | Full cascade risk model — shock propagation across tiers, amplification loops, forward scenario tree |

**x402 example — no API key:**

```typescript
import { withPaymentInterceptor } from 'x402-fetch';

const fetchWithPayment = withPaymentInterceptor(fetch, wallet);
const data = await (
  await fetchWithPayment('https://intelligence.untitledfinancial.com/intelligence/macro-stress')
).json();
// → { stressIndex: 42, regime: "LATE_CYCLE", leadSignals: { fxImplication: "USD_STRENGTH_RISK", ... } }
```

---

## Free oracle feeds

**Base URL:** `https://intelligence.untitledfinancial.com/oracle-feed`

Lightweight numeric signals designed for on-chain consumption (Chainlink Functions, API3 dAPI). No payment required — signal only, not full intelligence report.

```bash
curl https://intelligence.untitledfinancial.com/oracle-feed
# → { feed: "stability-score", value: 8100, scale: 100, unit: "score×100", signal: "STABLE" }

curl https://intelligence.untitledfinancial.com/oracle-feed/earth-health-index
curl https://intelligence.untitledfinancial.com/oracle-feed/atmospheric-co2
```

Returns scaled integers (no floats) suitable for on-chain use.

---

## Stability API

**Base URL:** `https://stability.untitledfinancial.com`

### `GET /oracle` — Full oracle output

Returns all 11 layer scores, active alerts, chaos regime flag, basket recommendations, and AI synthesis layer briefing.

```bash
curl https://stability.untitledfinancial.com/oracle
```

```json
{
  "stabilityScore": 81,
  "regime": "STABLE",
  "chaosFlag": false,
  "alerts": [],
  "tiers": {
    "climate": 88,
    "macro": 79,
    "fx": 83,
    "usdStructural": 76
  },
  "aiBriefing": "Late-cycle macro with elevated but stable FX volatility. No cascade risk detected.",
  "updatedAt": 1748390400
}
```

### `GET /rates/:currency` — Live FX rate

```bash
curl https://stability.untitledfinancial.com/rates/EUR
```

```json
{
  "currency": "EUR",
  "rate": "1.0842",
  "basket": { "usd": 0.55, "eur": 0.36, "gbp": 0.09 },
  "stabilityScore": 81,
  "updatedAt": 1748390400
}
```

### `GET /reliability` — Oracle stability gate

Returns `STABLE` / `CAUTION` / `UNSTABLE` — the check run before every DPX settlement.

### `GET /quote` — Settlement fee estimate

```bash
curl "https://stability.untitledfinancial.com/quote?amountUsd=1000000&hasFx=true&esgScore=75"
```

### `GET /health` — Health check

---

## Self-calibrating architecture

The oracle learns from its own predictions. Every economic state is fingerprinted, every recommendation is logged against outcome, and signal weights shift automatically over time to track what actually predicts market moves. When a new market state resembles a past fingerprint, prior outcomes inform the current recommendation. Autonomous policy execution includes configurable notional caps, cooling periods between adjustments, and circuit breakers that halt execution below a safe stability threshold.

---

## How it gates settlements

```
AI agent calls settlement.execute
        │
        ▼
oracle.reliability check
        │
    STABLE / CAUTION → proceed
    UNSTABLE → hold
        │
        ▼
esg.score check → fee tier set
        │
        ▼
settlement executes on Base mainnet
```

---

## Compliance

GENIUS Act (US) · MiCA (EU) · EU SFDR/CSRD · Basel III · FCA/PSR (UK) · FATF Travel Rule

---

## Links

- **Live API**: [stability.untitledfinancial.com](https://stability.untitledfinancial.com)
- **Intelligence API**: [intelligence.untitledfinancial.com](https://intelligence.untitledfinancial.com)
- **MCP server**: [mcp.untitledfinancial.com](https://mcp.untitledfinancial.com)
- **npm**: [@untitledfinancial/dpx-mcp](https://www.npmjs.com/package/@untitledfinancial/dpx-mcp)
- **Docs**: [docs.untitledfinancial.com](https://docs.untitledfinancial.com)

---

## License

BSD 3-Clause. Copyright (c) 2024-2026 Victoria Case / [Untitled_ LuxPerpetua Technologies, Inc.](https://untitledfinancial.com)
