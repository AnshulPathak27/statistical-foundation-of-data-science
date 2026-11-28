# Statistics for Data Science Practical (S2): Server Failure Times

**Name:** Anshul Pathak
**Reg. ID:** GF202456024
**University:** Shoolini University, B.Tech

## About
This practical studies server failure times using the exponential distribution.
The mean time between failures (MTBF) is 200 hours. I generated 5,000 failure
times with a fixed random seed so the results can be checked:

```python
rng = np.random.default_rng(12)
ttf = rng.exponential(200, 5_000)  # hours
```

## What the code does
1. Plots a histogram of the failure times with the fitted exponential PDF
   (`scipy.stats.expon.fit(ttf, floc=0)`).
2. Finds the estimated mean and the failure rate λ.
3. Calculates P(T > 200) from the simulation.
4. Tests the memoryless property: P(T > 300 | T > 100) compared with P(T > 200).
5. Finds the 10th percentile of T.
6. Bonus: checks memorylessness at ages 50, 100, 200 and 300 hours.

## Results
| Quantity | Value |
|---|---|
| Estimated mean (MTBF) | 203.92 hours |
| Failure rate λ | 0.004904 per hour |
| P(T > 200) (simulation) | 0.3800 (theory: 0.3679) |
| P(T > 300 \| T > 100) | 0.3834 |
| 10th percentile | 19.66 hours (theory: 21.07) |

## Conclusion
- P(T > 300 | T > 100) and P(T > 200) are almost equal, so the memoryless
  property holds. An old server is not more likely to fail than a new one.
- Because of this, replacing servers every 100 hours is not useful for
  exponentially failing parts. It would make sense for parts that wear out
  (for example a Weibull distribution with shape k > 1).

## Libraries used
numpy, pandas, scipy, matplotlib

## How to run
1. Open `S2_notebook.ipynb` in Google Colab or Jupyter Notebook.
2. Run all cells (Runtime → Run all).
