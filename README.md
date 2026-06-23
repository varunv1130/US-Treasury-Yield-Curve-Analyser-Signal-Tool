# US-Treasury-Yield-Curve-Analyser-Signal-Tool

A Python-based rates trading analytical tool built to replicate the 
core workflow of a fixed income trading desk. Constructed from live 
US Treasury market data.

## What this does

- **Yield curve construction**: live US Treasury yields across 5 
  maturities (3M, 2Y, 5Y, 10Y, 30Y) with historical 2s10s and 5s30s 
  spread tracking
- **DV01 & duration calculator**: bond pricer computing Macaulay 
  duration, modified duration, and DV01 across the full curve
- **Macro event overlay**: 20 events (FOMC decisions, CPI releases, 
  Fed appointments) overlaid onto yield history with quantified 
  basis point impact per event
- **2s10s curve trade backtest**: DV01-neutral steepener/flattener 
  strategy using a z-score mean reversion signal, sized at $100k DV01

## Key findings (June 2026)

The 2s10s spread stands at 0.26bps, effectively flat after 
normalising from deep inversion. The Warsh appointment (1 March 2026) 
produced a textbook bear flattening: 2Y yields rose 13.0bps versus 
9.4bps on the 10Y, compressing the spread by 3.6bps on the day as 
markets repriced near-term Fed policy upward while long-run inflation 
expectations remained anchored.

The mean reversion backtest produced a Sharpe of 0.21, a near-zero 
edge. The strategy underperformed because the 2s10s was in a 
structural trending regime (normalising from inversion) rather than 
mean-reverting. The appropriate signal for this macro environment 
would have been momentum-based. See writeup.pdf for full analysis.

## Files

- `Yield_Curve_Analyser_Rates_Trading_Signal_Tool.ipynb`: full 
  notebook across all four stages
- `writeup.txt`: one-page market analysis and backtest writeup

## Tech stack

Python: NumPy, pandas, matplotlib, yfinance, pandas-datareader  
Environment: Google Colab

## Stages

1. Yield curve construction and 2s10s spread history
2. DV01 and modified duration across the curve
3. Macro event overlay with basis point impact analysis
4. DV01-neutral 2s10s curve trade backtest
