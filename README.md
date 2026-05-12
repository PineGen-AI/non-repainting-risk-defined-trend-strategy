# Quality-Controlled Trend Strategy (Non-Repainting, Risk-Defined)

## Overview

This strategy focuses on structural quality and execution realism rather than optimization or curve fitting.

All signals are evaluated on confirmed bars, with ATR-based risk controls and straightforward trend logic, so backtest behavior aligns closely with how the strategy behaves in real time.

## Purpose

Many public scripts emphasize signal frequency or visual appeal, while overlooking execution realism.

This script is designed as a reference framework that prioritizes:

confirmed-bar logic

consistent indicator calculations

predefined risk per trade

repeatable behavior across markets

The goal is to provide a clean, auditable baseline for strategy development.

## Design principles

Confirmed-bar entries only

No intrabar or hindsight-based conditions

Single, consistent indicator inputs

Defined stop-loss and take-profit logic

One position at a time

Unique and explicit order IDs

## Trading logic (high level)

### Trend context

EMA 50 vs EMA 200 defines directional bias

### Entry conditions

Pullback toward EMA 50 within trend context

RSI used as a momentum confirmation (not as an overbought/oversold trigger)

### Risk management

Stop-loss based on ATR

Fixed risk-to-reward structure

Position sizing remains consistent

## Why this structure matters

Strategies that rely on confirmed signals, explicit exits, and consistent calculations tend to produce more reliable backtests and clearer expectations.

This script is intentionally simple and is best viewed as a structural template that can be extended or adapted, rather than a finished trading system.

## Usage notes

Results vary depending on symbol, timeframe, volatility regime, and parameter selection.

Users are encouraged to validate settings across multiple markets and forward-test before using alerts or live execution.

## Automate It with PineGen AI

Take this strategy to the next level with PineGen AI automation:

Website: https://www.pinegen.ai/

Twitter: https://x.com/PineGenAI

Telegram Channel: https://t.me/PineGenAI

YouTube Channel: https://www.youtube.com/@pinegenai

## Pine Script Code

```pine
//@version=6
strategy(
    "Quality-Controlled Trend Strategy v2 (Expectancy Focused)",
    overlay = true,
    initial_capital = 10000,
    commission_type = strategy.commission.percent,
    commission_value = 0.04
)


// ───────── Inputs
fastEmaLen = input.int(50,  "Fast EMA")
slowEmaLen = input.int(200, "Slow EMA")
rsiLen     = input.int(14,  "RSI Length")
atrLen     = input.int(14,  "ATR Length")
rr         = input.float(2.5, "Risk : Reward", step = 0.1)
cooldown   = input.int(10, "Bars Between Trades")


// ───────── Indicators (computed once)
emaFast = ta.ema(close, fastEmaLen)
emaSlow = ta.ema(close, slowEmaLen)
rsiVal  = ta.rsi(close, rsiLen)
atrVal  = ta.atr(atrLen)


// ───────── Trend Strength Filter
emaSlope = emaFast - emaFast[5]


bullTrend = emaFast > emaSlow and emaSlope > 0
bearTrend = emaFast < emaSlow and emaSlope < 0


// ───────── Volatility Filter (avoid dead markets)
volOk = atrVal > ta.sma(atrVal, 20)


// ───────── Pullback Logic
longPullback  = bullTrend and low <= emaFast and close > emaFast
shortPullback = bearTrend and high >= emaFast and close < emaFast


// ───────── Momentum Filter
longMomentum  = rsiVal > 50 and rsiVal < 65
shortMomentum = rsiVal < 50 and rsiVal > 35


// ───────── Trade Cooldown
var int lastTradeBar = na
canTrade = na(lastTradeBar) or bar_index - lastTradeBar > cooldown


// ───────── Final Signals (non-repainting)
longSignal  = barstate.isconfirmed and volOk and canTrade and longPullback and longMomentum
shortSignal = barstate.isconfirmed and volOk and canTrade and shortPullback and shortMomentum


// ───────── Entries
if longSignal and strategy.position_size == 0
    strategy.entry("Long", strategy.long)
    lastTradeBar := bar_index


if shortSignal and strategy.position_size == 0
    strategy.entry("Short", strategy.short)
    lastTradeBar := bar_index


// ───────── Risk Management (structure-aware)
longStop  = emaFast - atrVal * 1.2
longLimit = close + atrVal * rr


shortStop  = emaFast + atrVal * 1.2
shortLimit = close - atrVal * rr


strategy.exit("Long Exit",  from_entry="Long",  stop=longStop,  limit=longLimit)
strategy.exit("Short Exit", from_entry="Short", stop=shortStop, limit=shortLimit)


// ───────── Visuals
plot(emaFast, title="EMA 50", color=color.orange)
plot(emaSlow, title="EMA 200", color=color.blue)
```
