<div align="center">

<br/>

# ◎ BaseScope

**Real-time Gas Monitor & AI-Powered Trading Signals for Base Mainnet**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Network: Base](https://img.shields.io/badge/Network-Base%20Mainnet-0052FF)](https://base.org)
[![Chain ID](https://img.shields.io/badge/Chain%20ID-8453-blueviolet)](https://chainlist.org/chain/8453)
[![Built with](https://img.shields.io/badge/Built%20with-HTML%2FCSS%2FJS-orange)](#)
[![AI](https://img.shields.io/badge/AI-Claude%20Sonnet-8B5CF6)](https://anthropic.com)
[![Status](https://img.shields.io/badge/Status-Live-brightgreen)](#)

<br/>

> A professional, zero-dependency web dashboard for monitoring Base Mainnet gas fees and generating AI-powered DeFi trading signals — all in a single HTML file.

</div>

---

## ✦ Overview

**BaseScope** gives DeFi traders real-time visibility into Base Mainnet gas conditions and pairs that data with AI-generated trading signals powered by Claude (Anthropic).

No backend. No build step. No dependencies to install. Open `index.html` in any modern browser and you're live.

---

## ✦ Features

### 📊 Real-Time Gas Monitoring
- Live base gas fee and priority fee fetched from **Base Mainnet** (Chain ID: 8453)
- Automatic status classification: **Optimal / Normal / High**
- Estimated swap cost in USD (~150,000 gas units)
- Auto-refresh every **30 seconds**

### 📈 24-Hour Gas History Chart
- 48-point trend line seeded from live gas data
- Built with **Chart.js** — interactive tooltips, smooth curves
- Average gas price computed and displayed inline

### 🤖 AI Trading Signals
One-click signal generation for popular Base pairs:

| Pair | Description |
|---|---|
| `ETH/USDC` | Ether vs stablecoin |
| `WBTC/ETH` | Wrapped Bitcoin vs Ether |
| `cbBTC/ETH` | Coinbase BTC vs Ether |
| `AERO/ETH` | Aerodrome native token |

Each signal includes:
- **Direction** — BUY / SELL / HOLD
- **Market analysis** — contextual reasoning
- **Gas assessment** — is now a good time to execute?
- **Entry strategy** — timing and price level guidance
- **Risk level** — LOW / MEDIUM / HIGH with visual meter

You can also type any custom question into the **AI query input** for free-form gas and trading analysis.

### 🔔 Gas Alert Manager
- Set custom gas threshold alerts in Gwei
- Visual status: Pending / Triggered
- Add and delete alerts dynamically

### 🕒 Snapshot History Table
Tracks the last 8 data refreshes with:
- Timestamp
- Gas fee (Gwei)
- ETH/USD price
- Estimated swap cost
- Network status

### 📋 Activity Log
Timestamped event log for all data fetches, AI calls, and alert changes.

---

## ✦ Getting Started

### Prerequisites

- A modern browser (Chrome, Firefox, Safari, Edge)
- An **Anthropic API key** for AI signals → [Get one here](https://console.anthropic.com)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/basescope.git

# Navigate into the project
cd basescope

# Open in browser
open index.html
```

> No npm. No bundler. No server required.

---

## ✦ API Key Setup

BaseScope calls the Anthropic API directly from the browser for AI signal generation.

> ⚠️ **Security note:** This setup is intended for **local / personal use only**. Never expose your API key in a publicly deployed frontend. For production deployment, route AI calls through a backend proxy.

Open `index.html` and find each `fetch('https://api.anthropic.com/v1/messages', ...)` call. Add your key to the headers object:

```javascript
headers: {
  'Content-Type': 'application/json',
  'x-api-key': 'sk-ant-YOUR_KEY_HERE',      // ← add this
  'anthropic-version': '2023-06-01',          // ← add this
  'anthropic-dangerous-direct-browser-calls': 'true'  // ← required for browser
},
```

There are two such calls in the file — one for pair signals, one for custom queries.

---

## ✦ Project Structure

```
basescope/
├── index.html     ← Complete app (HTML + CSS + JS, single file)
├── README.md      ← This file
├── LICENSE        ← MIT License
└── .gitignore     ← Git ignore rules
```

This is intentionally a **zero-dependency, single-file** project. Everything lives in `index.html` for maximum portability — drag it onto any machine and it works.

---

## ✦ Data Sources

| Data | Source | Fallback |
|---|---|---|
| Gas fees | [Blocknative API](https://docs.blocknative.com/gas-prediction/gas-platform) | Simulated values |
| ETH/USD price | [CoinGecko API](https://www.coingecko.com/en/api) | Simulated values |
| AI signals | [Anthropic Claude Sonnet](https://anthropic.com) | Error message shown |

Both public APIs (Blocknative and CoinGecko) are used without authentication. If rate-limited, the app gracefully falls back to simulated data so the UI remains functional.

---

## ✦ Deploying to the Web

Since BaseScope is a single static HTML file, it can be deployed to any static hosting service:

### GitHub Pages (free)
```bash
# In your repo settings → Pages → Source: main branch / root
# Your app will be live at: https://YOUR_USERNAME.github.io/basescope
```

### Netlify (drag & drop)
1. Go to [netlify.com](https://netlify.com)
2. Drag your `index.html` onto the deploy area
3. Done — live in seconds

### Vercel
```bash
npx vercel --yes
```

---

## ✦ Uploading to GitHub (Step-by-Step)

If you're new to GitHub, follow these steps:

**1. Create a new repository**
- Go to [github.com/new](https://github.com/new)
- Name it `basescope`
- Set visibility to **Public**
- Do **not** initialize with README (we have one)
- Click **Create repository**

**2. Initialize and push from your machine**
```bash
cd basescope

git init
git add .
git commit -m "feat: initial release of BaseScope v1.0"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/basescope.git
git push -u origin main
```

**3. Enable GitHub Pages (optional)**
- Go to your repo → **Settings** → **Pages**
- Source: **Deploy from a branch** → `main` → `/ (root)`
- Save — your live URL will appear within ~60 seconds

---

## ✦ Customization

| What to change | Where to find it |
|---|---|
| Default gas alert thresholds | `alert-list` section in HTML |
| Trading pairs in signal buttons | `.signal-row` buttons |
| AI system prompt / tone | `getSignal()` and `askCustom()` functions |
| Auto-refresh interval | `setInterval(refreshAll, 30000)` — value is in ms |
| Color theme | CSS variables in `:root {}` block |
| Chart appearance | `renderChart()` function, Chart.js config |

---

## ✦ Tech Stack

| Layer | Technology |
|---|---|
| Markup & Structure | HTML5 |
| Styling | CSS3 (custom properties, grid, flexbox, keyframe animations) |
| Logic | Vanilla JavaScript (ES2020+) |
| Charts | [Chart.js 4.4.1](https://www.chartjs.org/) via CDN |
| Fonts | [IBM Plex Mono + Syne + Inter](https://fonts.google.com/) via Google Fonts |
| AI | [Anthropic Claude Sonnet](https://anthropic.com) via REST API |
| Gas data | [Blocknative Gas Platform API](https://docs.blocknative.com) |
| Price data | [CoinGecko API v3](https://www.coingecko.com/en/api) |

---

## ✦ Roadmap

- [ ] WebSocket support for truly real-time gas updates
- [ ] Multi-chain support (Optimism, Arbitrum, Polygon)
- [ ] Browser notifications for triggered alerts
- [ ] Portfolio tracker integration
- [ ] Historical signal accuracy tracking
- [ ] Dark/light theme toggle

---

## ✦ Contributing

Contributions are welcome. To contribute:

```bash
# 1. Fork the repo
# 2. Create a feature branch
git checkout -b feat/your-feature-name

# 3. Commit your changes
git commit -m "feat: describe your change"

# 4. Push and open a Pull Request
git push origin feat/your-feature-name
```

Please keep PRs focused — one feature or fix per PR.

---

## ✦ License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## ✦ Disclaimer

> BaseScope is a **tool for informational purposes only**. AI-generated trading signals do not constitute financial advice. Always do your own research before making any trading decisions. The authors are not responsible for any financial losses.

---

<div align="center">

Built with precision · Powered by Base · Signals by Claude

**[⬆ Back to top](#)**

</div>
