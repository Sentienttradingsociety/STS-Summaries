# Why Retail “Backtesting” Fails and What Jim Simons Actually Built

**If there is no mechanical reason for a strategy to continue performing well, the data is likely useless.**

Most backtesting approaches function as a coping mechanism, even with out-of-sample testing and forward testing (which can survive by chance).

The potential number of coincidences scales to infinity with regular backtesting practices seen in trading spaces (data snooping).

Without a mechanical reason for continuation, any pattern in data can be a natural statistical outlier instead of an edge. Mechanical validation before testing reduces that probability and the impact of selection bias.

People quote Jim Simons to justify strategies that have statistically significant results with no mechanical backing, yet his operation, Renaissance Technologies, engineered advanced strategies using predictive modelling (a mechanism) and statistical arbitrage (a defined source of edge) rather than technical analysis algorithms with optimised parameters. Conflating these two independent processes is what many traders, especially algo traders, waste years doing.

Invoking Jim Simons or Renaissance Technologies to defend overfitted toy systems is what many traders with automated systems waste their time doing. Testing on past or future data is easy to survive by chance when building, whereas a real mechanism (the why) must be defined when engineering serious trading strategies.

In the 1980s and 90s, anyone could buy breakouts (e.g., with Darvas boxes) and make money trend-following gold. Jim Simons even talks about this specific trending anomaly in an interview. Markets these days are more efficient, which is why RenTech has always concealed its actual granular processes behind privacy agreements.

iframe - https://www.youtube.com/watch?v=QNznD9hMEh0

As you can see in the famous Jim Simons Numberphile2 interview, Jim Simons states the core logic of his workflow clearly between 28:22 and 30:23.

Mechanism first, data second.

If the data does not validate the expectation, the idea is discarded (“thrown out”).

For short-term opportunities based on genuine information asymmetry (knowing information before other participants can act on it), extensive statistical validation with historical data is often not required (except for institutional price impact modelling). Because almost no retail traders can access these opportunities at an institutional level, comparing strategies that appear to work on data without any mechanical backing is misguided and often results in wasted time or financial harm.

Mechanically reasoned strategies, later validated by statistical significance, are the sole feasible path for retail traders; other routes purported to be are mostly fantasies with genuine conflicts of interest beneath them, such as courses, affiliations and other links that benefit from monetary loss.

We warn about the dangers of charlatanism, “institutional” framing and overfitting through several angles in the STS public materials to help traders avoid being deceived by data or misled by educators.

Before trusting any reproducible testing data, ask yourself:

> What is the exact structural mechanism causing this edge to exist, and who is on the other side of the trade? If you cannot name both without pointing to your strategy’s parameters, you may be looking at an outlier from pure statistical variance instead of a real edge.

#### Thanks for Reading - Sentient Trading Society

Original article: https://medium.com/@SentientTradingSociety/why-retail-backtesting-fails-and-what-jim-simons-actually-built-b41659a1cb73
