# GODMODE Trader: handoff

Read this first in any new Claude chat about this project. It says what exists, where it is,
what is proven and what is not, and the rules the work follows.

## Where everything is

- Repository: `EricMohlathe/ALL-Things-built-ai-2026-` on GitHub, folder `godmode-trader/`.
- Branch: `claude/zen-mccarthy-1xj88v`. Pull request #10 (draft) into `godmode-ofea-workspace`.
- The GODMODE library it builds on, in the same repository: `MT5_MasterLibrary/Experts/GODMODE/`
  (GM01 to GM26 Expert Advisors), `cTrader_MasterLibrary/` (the same as cBots),
  `GODMODE_OFEA_MASTER_COMPENDIUM.md`.
- Start with `README.md` (what each skill does), then each skill's `SKILL.md`.

## What was built

A Claude Code plugin, version 4.0.0: 20 skills, 7 agents and one safety hook, all standard-library
Python 3.8+, on free data. Forex, commodities, indices and crypto, long and short.

| Area | Skills |
|---|---|
| Data | trader-data (Dukascopy M1 and ticks, Binance with taker delta, HistData, Yahoo, Stooq, FRED) |
| Research | trader-lab (all 26 GM setups + 2 claude-trader strategies, ranked with Holm-corrected p-values, walk-forward, Monte Carlo, FTMO pass odds), trader-structure (SMC / ICT and order flow), trader-macro, trader-cot, trader-news, trader-calendar, trader-dex (DEX Screener, paper only) |
| One trade | trader-scanner, trader-entry, trader-exit, trader-timemachine, trader-budget, trader-risk, trader-broker, trader-alerts |
| Accounts | trader-propfirm (FTMO rules as numbers), trader-journal, trader-mt5 (MetaTrader 5 bridge + MT5 Agent Toolkit) |
| Desk | trader-desk (one brief that ranks ideas by tested evidence) |

Agents (`agents/`): strategist, smc-analyst, macro-analyst, quant-researcher, risk-skeptic,
position-monitor, reflector. Hook (`hooks/`): an approval gate in front of every MCP tool that can
open a position.

## What is proven, and what is not

- 214 offline tests pass on Python 3.8 and 3.13, including a no-look-ahead check on every setup.
- **No setup has been shown to make money.** The tests use synthetic random-walk data, where
  nearly every setup loses, which is the correct result. Real evidence needs `lab.py rank` on
  years of real history, and only results that survive the Holm correction and the walk-forward
  out-of-sample test count.
- **No live data source or broker has been called.** The build sandbox blocked the network.
  Every decoder was tested against its documented format; the first live run of each source
  still needs checking.
- The plugin's hook and agents use the standard plugin layout; confirm they load after
  `/plugin install`.

## The rules this project follows

1. Paper trading by default. No order without the user's explicit yes for that one order.
2. Every number comes from a tool's output. Nothing is invented.
3. No tested setup, no trade idea. Backtests are the best case; live results are usually worse.
4. Nothing promises a profit.
5. Code from OpenTrade (Elastic License 2.0) and ai-trading-agent (private) is not copied:
   ideas only. MIT sources are credited in `THIRD_PARTY_NOTICES.md`.

## Pick up where it stopped

On a computer with the repository:

```bash
git clone https://github.com/EricMohlathe/ALL-Things-built-ai-2026-.git
cd ALL-Things-built-ai-2026- && git checkout claude/zen-mccarthy-1xj88v && cd godmode-trader
python3 -m unittest discover -s tests
python3 trader-data/data.py get EURUSD --from 2022-01-01
python3 trader-lab/lab.py rank EURUSD --save
```

Open next steps:

1. Download two or more years of real history for the markets you trade and run `lab.py rank`.
2. For anything that survives the correction: `lab.py optimize`, then `lab.py mc` and `lab.py prop`.
3. Check each live data source once (data.py get, macro.py refresh, dex.py scan, cot.py latest).
4. Install the plugin in Claude Code and confirm the agents and the approval gate load.
5. Run a survivor's EA in the MT5 Strategy Tester on real ticks, then on a demo account.

## Starter prompt for a new Claude chat

Paste this (with this file, or the exported conversation, attached):

> I built a trading project with Claude Code called GODMODE Trader. It is in the GitHub repository
> EricMohlathe/ALL-Things-built-ai-2026-, folder godmode-trader/, branch claude/zen-mccarthy-1xj88v
> (pull request #10). The attached HANDOFF.md says what exists, what is proven and what is not.
> Rules: paper trading by default, no order without my explicit yes for that one order, every
> number must come from data or a tool, and no setup counts until it survives an out-of-sample
> test with costs. Help me with: [what you want next].

## Backtesting with another AI (Vembit, TradingView, or any backtester that takes plain English)

These are the setups' exact default rules from `trader-lab/setups.py`, written for a backtester
that accepts plain-English strategies. Use one prompt per setup, so each is judged on its own.

Prompt template:

> Backtest this rule exactly as written on [MARKET], [TIMEFRAME], from [START] to [END]. Include
> a spread of [X], slippage of [Y] and commission of [Z]. Fill entries at the next bar's open. If
> a bar touches both the stop and the target, count it as a loss. Report: number of trades, win
> rate, average win and loss in R, expectancy in R, profit factor, maximum drawdown, the longest
> losing streak, and the results for the first and second half of the period separately. Do not
> optimise the parameters. Rule: [PASTE ONE SETUP BELOW]

Setups (ATR is ATR(14) on the setup's timeframe; R is the distance from entry to stop):

- **GM01 Opening-range breakout (M5).** The session's opening range is its first 30 minutes
  (London 08:00 London time for forex; 15 minutes for the US cash open, COMEX and indices). After
  the range ends, the first 5-minute close above the range high is a buy, below the range low a
  sell. Stop at the range midpoint. Target 2R. No entries in the last 30 minutes of the session;
  flat 5 minutes before the close. One trade per session.
- **GM02 Asian range sweep (M5, forex, metals, indices).** The Asian range is the high and low
  from 00:00 to 07:00 London time. Between 07:00 and 11:00 London, a bar that trades above the
  Asian high and closes back below it is a sell (the mirror for the low is a buy). Stop 0.1 ATR
  beyond that bar's extreme. Target the opposite side of the Asian range. Exit after 96 bars.
  Once a day.
- **GM03 FVG entry (M15).** A bullish fair value gap: candle 3's low is above candle 1's high. Take
  the first retrace into the gap within 30 bars of it forming, only when the last closed H1 bar
  has close > EMA50 > EMA200 (bearish: the mirror). Stop 0.1 ATR beyond the gap's far edge.
  Target 2R. Exit after 96 bars.
- **GM11 ICT Silver Bullet (M5).** Between 10:00 and 11:00 New York time, the first fair value gap
  that forms. Bullish: a buy limit at the gap's top, stop 0.1 ATR below candle 1's low; bearish:
  the mirror. Target 2R. The limit expires after 12 bars; exit after 36 bars. Once per window a day.
- **GM14 Turtle soup (M15).** A bar that trades below the lowest low of the previous 20 bars and
  closes back above it is a buy (the mirror at the 20-bar high is a sell). Stop 0.1 ATR beyond
  that bar's extreme. Target the middle of the 20-bar range. Exit after 60 bars.
- **GM19 RSI(2) (H1).** Close above the 200-bar SMA and RSI(2) under 10: buy. Close below the
  200-bar SMA and RSI(2) over 90: sell. Exit when the close crosses back over the 5-bar SMA. Stop
  2.5 ATR. Exit after 10 bars at most.
- **GM21 Previous-day levels (M15).** A bar that trades above yesterday's high and closes back
  below it is a sell (the mirror at yesterday's low is a buy). Stop 0.1 ATR beyond that bar's
  extreme. Target the middle of yesterday's range. Exit after 96 bars. Once a day per side. The
  trading day starts at 17:00 New York for forex, metals and indices, 00:00 UTC for crypto.
- **GM22 EMA pullback (M15 entries, H4 filter).** On the last closed H4 bar: close > EMA20 > EMA50,
  close > EMA200, RSI(14) > 58, ADX(14) > 22 and higher than the bar before. Then a buy when the
  M15 stochastic %K(14) crosses up through 25. Stop 1.2 x the H4 ATR. Target 2.5R. Exit after 60
  bars. Short: the mirror (RSI under 42, %K crossing down through 75).

The other setups (GM04 to GM10, GM12, GM13, GM15 to GM18, GM20, GM23 to GM26, CT01, CT02) are
in `trader-lab/setups.py`, each with a one-line title and its parameters.

Bring every result back to the same scoring: a result counts only with costs in, 100 or more
trades, and a positive expectancy in both halves of the period. Test 20 setups and about one
will look good by luck alone.
