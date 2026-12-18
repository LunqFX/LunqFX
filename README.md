<p align="center">
  <a href="https://lunqfx.com?utm_source=github&utm_medium=profile&utm_campaign=org-readme">
    <img src="assets/lunqfx-github-banner.svg" alt="LunqFX — Closed-Candle Non-Repainting MT4, MT5 & TradingView Tools" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://lunqfx.com?utm_source=github&utm_medium=profile&utm_campaign=org-readme"><img src="https://img.shields.io/badge/Website-lunqfx.com-0D0F12?style=for-the-badge" alt="lunqfx.com" /></a>
  <a href="https://www.tradingview.com/u/LunqFX/"><img src="https://img.shields.io/badge/TradingView-3.3K%2B%20Followers%20%C2%B7%2050%2B%20Scripts-0F8A5F?style=for-the-badge" alt="TradingView" /></a>
  <a href="https://lunqfx.github.io/ftmo-prop-firm-risk-calculator-mt4-mt5/"><img src="https://img.shields.io/badge/Live%20Web%20Tool-Prop%20Risk%20Simulator-0F8A5F?style=for-the-badge" alt="Prop Risk Simulator" /></a>
  <a href="https://t.me/LunqFX_Sales"><img src="https://img.shields.io/badge/Support-Telegram-0D0F12?style=for-the-badge" alt="Telegram Support" /></a>
</p>

---

### Welcome to LunqFX

We are an independent trading software studio building **strictly closed-candle, non-repainting indicators** and **fixed-Stop-Loss Expert Advisors** for **MetaTrader 4**, **MetaTrader 5**, and **TradingView**.

Most trading tools look clean on historical screenshots and break down in live markets. Every open-source utility on this GitHub profile exists so you can audit signals, size risk accurately for prop-firm rules, and verify our engineering standard before spending a dollar.

---

### Start Here (Pick What You Need in 10 Seconds)

| What You Want to Do | Open-Source Repository | Platform |
|---|---|---|
| **Check if any MT4/MT5/Pine indicator repaints** | [**mt4-mt5-non-repainting-tester**](https://github.com/LunqFX/mt4-mt5-non-repainting-tester) — Strategy Tester auditor + Node.js code scanner | MT4 · MT5 · Pine v6 · CLI |
| **Plot XAUUSD `$50`/`$10` round levels, PDH/PDL & Asian box** | [**mt4-mt5-xauusd-gold-levels**](https://github.com/LunqFX/mt4-mt5-xauusd-gold-levels) — clean levels + live `$0.10 = 1 pip` HUD | MT4 · MT5 |
| **Calculate FTMO lot sizes & simulate 10% drawdown breach odds** | [**ftmo-prop-firm-risk-calculator-mt4-mt5**](https://github.com/LunqFX/ftmo-prop-firm-risk-calculator-mt4-mt5) — on-chart monitor + [live browser simulator](https://lunqfx.github.io/ftmo-prop-firm-risk-calculator-mt4-mt5/) | MT4 · MT5 · Browser |
| **Browse 26+ free TradingView scripts & Pine v6 templates** | [**tradingview-pinescript-non-repainting-suite**](https://github.com/LunqFX/tradingview-pinescript-non-repainting-suite) — ICT/SMC, Order Flow CVD, Volume Profile & Risk | TradingView · Pine v6 |

---

### How Our Closed-Candle Standard Works

```text
  Candle Closes [bar 1]          Completed HTF [1]           Fixed Structural SL            Execution & Audit
 ┌──────────────────────┐      ┌────────────────────┐      ┌──────────────────────┐      ┌──────────────────────┐
 │ barstate.isconfirmed │ ───> │ lookahead_off      │ ───> │ Hard SL before entry │ ───> │ 0% repaint on reload │
 │ No bar-0 flicker     │      │ iBarShift + 1      │      │ Zero grid/martingale │      │ Strategy Tester safe │
 └──────────────────────┘      └────────────────────┘      └──────────────────────┘      └──────────────────────┘
```

**Four rules we never break:**
1. **Closed-candle only:** Signals evaluate strictly after bar close (`shift = 1` in MQL, `barstate.isconfirmed` in Pine). Arrows never move or vanish on chart refresh.
2. **Hard Stop Loss on every position:** Risk per trade is defined before execution. We never use martingale lot multipliers, recovery grids, or hidden averaging.
3. **Prop-firm compatible:** Fixed fractional risk sizing, daily loss limits, and drawdown caps built around FTMO, Funding Pips, and similar funded rules.
4. **Inspectable code & transparent verification:** Test any of our open-source utilities here, inspect `50+` public scripts on [TradingView](https://www.tradingview.com/u/LunqFX/), or run any MT4/MT5 tool in Strategy Tester under our **14-day Demo & Strategy Tester Guarantee**.

---

### Quick CLI Demo — Audit Any Indicator Source in 3 Seconds

```bash
git clone https://github.com/LunqFX/mt4-mt5-non-repainting-tester.git
node mt4-mt5-non-repainting-tester/scanner/audit_repaint_code.mjs path/to/your_indicator.pine
```

---

### Full LunqFX Ecosystem

| Category | Products & Verified Details | Explore |
|---|---|---|
| **Free MT4 & MT5 Tools ($0)** | **Gold Levels** (XAUUSD + 10-page Gold Scalper's Playbook PDF), **Quiet Hours** (session & spread clock), **NeuroLunq FX Free**, **Arc Scalper** | [Free Indicators](https://lunqfx.com/free-indicators?utm_source=github&utm_medium=profile&utm_campaign=org-readme) |
| **Pro MT4 & MT5 Indicators** | **AURUM** (XAUUSD close-confirmed A/B/C graded impulses with fixed SL & TP1–TP3), **KINETIC** (volatility compression breakouts — multi-market test results across Gold, Indices, and Forex: Portfolio PF `2.36`, `59.5%` win rate across 6 markets), **RIPTIDE + FLEET** (liquidity sweeps + 28-pair scanner), **Obsidian**, **Nova Reversal Bands**, **SIESTA Signals** | [Paid Indicators](https://lunqfx.com/paid-indicators?utm_source=github&utm_medium=profile&utm_campaign=org-readme) |
| **Automated EAs (Fixed SL)** | **NIGHT OWL EA** (`+194.8%` across `803` public live trades, Profit Factor `2.29`, 14-month public track record), **SIESTA EA** (`255` live closed trades published, `16:00–18:00 GMT`, flat by `20:00 GMT`), **KINETIC EA**, **DESK Risk Panel** | [EA Access](https://lunqfx.com/ea-access?utm_source=github&utm_medium=profile&utm_campaign=org-readme) |
| **All-Access & Upgrade Credit** | **14-day Demo & Strategy Tester Guarantee** + **30-day 100% Upgrade Credit** from any standalone tool toward Bundles or All-Access | [All-Access](https://lunqfx.com/all-access?utm_source=github&utm_medium=profile&utm_campaign=org-readme) |
| **TradingView Suite** | `50+` free public scripts on [TradingView](https://www.tradingview.com/u/LunqFX/) + **TradingView Premium** (5 invite-only scripts, 7-day free trial) | [TV Premium](https://lunqfx.com/premium?utm_source=github&utm_medium=profile&utm_campaign=org-readme) |

---

<p align="center">
  <sub>MIT-licensed open-source tools by <a href="https://lunqfx.com?utm_source=github&utm_medium=profile&utm_campaign=org-readme">LunqFX</a> · Questions or licensing support: <a href="https://t.me/LunqFX_Sales">t.me/LunqFX_Sales</a></sub>
</p>
