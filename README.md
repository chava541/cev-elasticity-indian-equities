# CEV Elasticity of Indian Large Caps

Does the volatility of a stock depend on its price level? This study estimates the elasticity of the constant elasticity of variance (CEV) model for 13 Indian large caps, using daily prices from January 2014 to May 2026.

**Finding:** 12 of the 13 stocks have an elasticity below 1, the value implied by geometric Brownian motion. Several of them, such as Infosys and Hindustan Unilever, are not clearly different from 1.

```math
dS_t = \mu S_t \, dt + \sigma S_t^{\alpha} \, dW_t
```

An elasticity below 1 means returns become more volatile as the price falls.

![Elasticity by stock](figures/elasticity_by_stock.png)

## Method

1. **Log-variance regression** of 21-day realised variance on price level, with Newey-West standard errors.
2. **Maximum likelihood** using the Euler approximation of the CEV process.
3. **Simulation check** with known elasticities from 0.5 to 1.2. Both estimators recover them to within about 0.015 on average.

## Results

| Stock | Regression | Maximum likelihood |
|---|---|---|
| ITC | 0.457 | 0.389 |
| ICICI Bank | 0.633 | 0.591 |
| State Bank of India | 0.660 | 0.661 |
| Bharti Airtel | 0.749 | 0.734 |
| Maruti Suzuki | 0.800 | 0.698 |
| Larsen & Toubro | 0.860 | 0.841 |
| Asian Paints | 0.907 | 0.918 |
| TCS | 0.913 | 0.882 |
| Hindustan Unilever | 0.941 | 0.994 |
| Reliance Industries | 0.941 | 0.918 |
| Bajaj Finance | 0.942 | 0.943 |
| Infosys | 0.979 | 0.909 |
| HDFC Bank | 1.046 | 1.056 |
| **Mean** | **0.833** | **0.810** |

The two methods agree closely, with a correlation of 0.98. They use the same prices, so this is not independent confirmation.

## Notes on the notebook

- The text mentions 15 stocks. Mahindra & Mahindra and Tata Motors returned no data, so the results cover 13.
- The text mentions adjusted prices. The code uses closing prices adjusted for splits but not for dividends.

## Limitations

- Most of these stocks rose strongly over the period. A long price trend combined with changing market volatility can look like low elasticity, so the results do not prove a leverage effect.
- The maximum likelihood standard errors assume the model is correct and are probably too small.
- One elasticity is fitted to the whole period, which ignores jumps and volatility clustering.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

Prices are downloaded from Yahoo Finance, so a new run needs an internet connection and may give slightly different values.
