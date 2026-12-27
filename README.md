[![make.fun · u-bryanphan-solana-1h-bar-paper-00ada55c](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/FOX0740/makefun-hourly-sol-b-1227/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/FOX0740/makefun-hourly-sol-b-1227/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)

# Solana 1H Bar Paper — oversold dips, trend veto

Entry for https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c

A deterministic paper-trading bot for the hourly bars-replay
universe. It buys washed-out names — oversold RSI and a close
stretched under its 20-bar mean — only when the slower trend has
not broken down, so dips are bought and falling knives are vetoed.
Exits sell the snap-back (RSI recovery, mean reclaim, take-profit)
and cut anything that keeps falling, with a cooldown after stops.

Dev `grade-local` (process driver): net PnL **+16.87 USDC** vs
buy-and-hold baseline **-869.34 USDC** on the same dev window;
12 trades, max drawdown 3.1%, guardrails met.

`main.py` is the strategy (Python standard library only);
`vendor/makefun_bars.py` is the kit's protocol shim. Paper money only.
