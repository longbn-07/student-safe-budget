# Safe Living Budget and Emergency Fund for Students

Code, data and paper for *Analyzing Students' Spending Behavior over Time to Determine a Safe Living Budget and an Emergency Fund* (University of Information Technology, VNU-HCM).

We model daily spending with a three-state Markov chain and unexpected expenses with a Poisson process, then simulate 10,000 months to estimate how likely a budget is to run out.

| Result (million VND) | Value |
|---|---|
| Safe living budget per month, with rent | 8.04 |
| One-time emergency fund | 4.17 |
| Mean monthly spending | 7.74 |
| Months that run out with a mean budget | 46% |

## Reproduce / Chạy lại

**Google Colab:** [mở `experiment.ipynb` trên Colab](https://colab.research.google.com/github/longbn-07/student-safe-budget/blob/main/experiment.ipynb), chọn **Runtime → Run all**. Notebook tự tải `real_logs.csv` từ repo này. Nếu repo đang để private, notebook sẽ hiện nút để chọn file đó từ máy.

**Máy cá nhân:**

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace experiment.ipynb
```

Chạy khoảng 1 phút. Ô cuối so 20 giá trị chính với báo cáo và phải in ra `20/20 values match the report.`

## Files

| Path | Content |
|---|---|
| `experiment.ipynb` | Data generation, hypothesis tests, Markov chain, Monte Carlo, check against the paper |
| `real_logs.csv` | Real spending logs, September–November 2026 (the only input) |
| `paper/` | LaTeX source, figures and PDF |

## Data

- **September–October 2026:** real logs, used to calibrate the simulated data.
- **September 2025–August 2026:** simulated by Part 0 of the notebook (seed 2025). This is **not** real data. The day-to-day habit and the cut-back after a shock are assumptions of the group.
- **November 2026:** real logs, used only for the final test.

## Limitations

The real logs do not confirm the day-to-day dependence assumed by the Markov chain, and only two large unexpected expenses appear in the calibration months, so the emergency fund is uncertain. See Section V-D and the conclusion of the paper.

## Authors

Thao Thi-Thanh Le, Long Nguyen Bui, Dung Thanh Nguyen
