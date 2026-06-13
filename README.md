A research notebook that builds and **statistically validates** a breakout trading
signal on end-of-day equity data. The idea: in the absence of news, stocks tend to
oscillate within a range; when price breaks out of that range, the move tends to
continue. The notebook codes that hypothesis as a long/short signal and then tests
whether its returns are actually meaningful or just noise. The dataset is
end-of-day data from Quotemedia.  

> Conclusion: I learned the alpha research workflow, form a hypothesis first, build
> the signal, then statistically stress-test it for robustness, and recognize when
> an apparent edge is just a few outliers.  

## What it does

1. **Breakout channel**: rolling 50-day high/low bands as the breakout indicator (`get_high_lows_lookback`).
2. **Long/short signal**: go long when the close breaks above the band, short when it breaks below (`get_long_short`).
3. **Signal filtering**: collapse repeated same-direction signals within a window so each breakout is counted once (`filter_signals` / `clear_signals`).
4. **Forward returns**: compute 5/10/20-day lookahead log returns and the return earned per signal (`get_lookahead_prices`, `get_return_lookahead`, `get_signal_return`).
5. **Significance testing**: a per-ticker **Kolmogorov–Smirnov test** against a normal distribution (`calculate_kstest`) flags outlier tickers by KS statistic + p-value (`find_outliers`), so the signal isn't credited to a handful of anomalous names.

## Selected results

**Breakout channel**: closing price (black) against the rolling 50-day high/low bands.
A close above the upper band is a long signal; below the lower band, a short.

![Breakout high/low channel](images/high_low_bands.png)

**Filtered entries**: long/short signals after removing redundant repeats within the window.

![Filtered long/short signals](images/filtered_signals.png)

**Significance test**: signal-return distributions (lavender) vs. a fitted normal (dark).
*With outliers*, fat tails distort the distribution:

![Signal returns vs normal, with outliers](images/signal_returns_vs_normal.png)

*With outlier tickers removed*, the returns line up much more closely with a normal
distribution: the apparent edge was being driven by a few outlier names:

![Signal returns vs normal, outliers removed](images/signal_returns_no_outliers.png)

## Run it

Open the notebook for the full walkthrough, code, and interactive Plotly charts:

```bash
pip install -r requirements.txt
jupyter notebook breakout_strategy.ipynb
```

> **Used:** python · pandas · numpy · scipy (`scipy.stats`) · plotly

See [`breakout_strategy.ipynb`](breakout_strategy.ipynb) for the complete analysis.
