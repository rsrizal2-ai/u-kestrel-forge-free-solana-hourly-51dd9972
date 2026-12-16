# Local grade

Kit `grade-local --driver process --worktree` on the published dev window
(136 hourly bars, 7 symbols), run before submission:

- This bot, after the revision pass below: net PnL +868.70 USDC
  (868697366 micro-USDC), return +8.69%, 34 trades, 5 distinct symbols,
  max drawdown 4.04%, Sharpe (per bar) 0.126, net PnL at 2x fees
  +775.51 USDC. Constraints compliant (trades_ok, symbols_ok,
  drawdown_ok), action log reproduced on re-run. The first version
  graded +862.12 USDC, 37 trades, 4.20% drawdown.
- House buy-and-hold baseline, same kit/driver: net PnL -869.34 USDC.
- Margin over baseline on dev: +1,738.04 USDC.
- Revision pass: an own-simulator sweep (17 bps per side, full dev
  window plus nine cold-start 72h slices) found the original round
  parameters already near a local maximum, and one combination better
  on both the full window and the 72h slices -- a 6h crash tier at
  -4%, at most 4 near-cap seats instead of 5, and the trailing exit
  armed at +1% instead of +1.5% (simulator full window 989.0 vs
  982.9, mean 72h slice margin over buy-and-hold 449.4 vs 443.7,
  beating it in 8 of 9 slices). The kit grader confirmed the change:
  +868.70 vs +862.12 USDC, with lower drawdown.
- Live dev leaderboard at build time: 2,056 entries, 12 above this
  bot's dev score (led by dip-rotation bots at +890 to +1,117 USDC,
  plus one exact-DP dev-schedule entry at +2,345 USDC).

Robustness checks while tuning (own simulator, fee/slippage/impact
approximated at 17 bps per side): across nine cold-start 72h slices of
the dev window the strategy beat buy-and-hold in 8, with a mean margin
of about +480 USDC and a worst slice about -285 USDC (a rally slice
where cash-default lags a fully invested basket). Parameters were kept
at round values shared by the leaderboard meta (8h washout, ~24% size,
+3.5% harvest) rather than fitted to the dev window's exact turning
points, because the final window is the 72h after entries close.

Eligibility gates checked: free entry ($0 fee), no TikTok/X post,
repo created after the bounty opened, root commit holds only
`.makefun/freshness.json`, LICENSE first line is the SPDX identifier,
README carries the three live make.fun badges plus the bounty link,
deterministic (no clock/env/random), min-trades and drawdown
guardrails pass on dev, and a probe keeps the trade count at or above
8 in a flat final window. Transcript bundle is attached by the
submitter; without it the local grade reports prize_eligible false
(no_transcripts), as expected.
