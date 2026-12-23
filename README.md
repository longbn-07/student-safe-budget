# Safe Living Budget and Emergency Fund for Students

Code and data for *Analyzing Students' Spending Behavior over Time to Determine a Safe Living Budget and an Emergency Fund* (University of Information Technology, VNU-HCM).

We model daily spending with a three-state Markov chain and unexpected expenses with a Poisson process, then simulate 10,000 months to estimate how likely a budget is to run out.

| Result (million VND) | Value |
|---|---|
| Safe living budget per month, with rent | 8.04 |
| One-time emergency fund | 4.17 |
| Mean monthly spending | 7.74 |
| Months that run out with a mean budget | 46% |

## Reproduce / Chạy lại

**Google Colab:** mở [ `experiment.ipynb` trên Colab](https://colab.research.google.com/github/longbn-07/student-safe-budget/blob/main/experiment.ipynb), chọn **Runtime → Run all**. Notebook tự tải `real_logs.csv` từ repo này. 


Chạy khoảng 1 phút. Ô cuối so 20 giá trị chính với báo cáo và phải in ra `20/20 values match the report.`

## Files

| Path | Content |
|---|---|
| `experiment.ipynb` | Data generation, hypothesis tests, Markov chain, Monte Carlo, check against the paper |
| `real_logs.csv` | Real spending logs, September–November 2026 (the only input) |

## Data

- **September–October 2026:** real logs, used to calibrate the simulated data.
- **September 2025–August 2026:** simulated by Part 0 of the notebook (seed 2025). This is **not** real data. The day-to-day habit and the cut-back after a shock are assumptions of the group.
- **November 2026:** real logs, used only for the final test.

## Limitations

The real logs do not confirm the day-to-day dependence assumed by the Markov chain, and only two large unexpected expenses appear in the calibration months, so the emergency fund is uncertain. See Section V-D and the conclusion of the paper.

## Future Work

1. **Collect at least 12 months of real logs from several students.** This would replace the simulated training data and show whether the results hold for more than one spending profile.
2. **Test the Markov assumption again on more real data.** The two calibration months do not show day-to-day dependence. If a longer log agrees, a simpler model with independent days may be enough.
3. **Improve the shock model.** Only two large expenses appear in the calibration months. More events would narrow the range of the emergency fund and allow separate types, such as health, vehicle and device repairs.
4. **Check the cut-back after a shock on real data.** It is an assumption of the simulation, because the real logs contain too few shocks to test it.
5. **Validate on more unseen months.** One month cannot test the 95th percentile. Several held-out months, including one with a shock, would give a stronger test.
6. **Extend the budget model.** Possible additions are income from part-time jobs, savings carried over between months, price increases and different rent levels.
7. **Build a small tool.** Students could enter their own logs and get a budget and an emergency fund with an uncertainty range.

## Authors

| Author | Part |
|---|---|
| Thao Thi-Thanh Le | Markov chain model |
| Long Nguyen Bui | Monte Carlo simulation |
| Dung Thanh Nguyen | Hypothesis testing |

University of Information Technology, Vietnam National University, Ho Chi Minh City
