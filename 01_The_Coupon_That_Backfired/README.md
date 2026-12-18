# Chellappa's Insight Arena
## Challenge #1: The Coupon That Backfired

*A weekly data science challenge series. Each Saturday, one new problem, one clear story.*

A food delivery app sent coupons to some customers. The marketing head says: *"Customers who got a coupon ordered less next month. Stop all coupons!"*

This project checks whether that claim is fair.

> **Short answer:** No. The coupons went mostly to customers who were already ordering less. When customers with similar past activity are compared, coupon customers ordered **more**.

## Try It Yourself First

The original problem is in [`docs/challenge_brief.pdf`](docs/challenge_brief.pdf). Attempt it before reading the solution notebook.

**Challenge questions**
1. Compare the next-month order rate of customers with and without a coupon.
2. Investigate who received the coupons. How do they differ from the others?
3. Make a fairer comparison and show it in one chart.
4. In no more than three lines, recommend whether to stop, continue or change the coupons.

## Dataset

`data/coupon_challenge.csv` has **5,000 simulated customers**. The data was generated for learning and does not come from a real company.

| Column | Meaning |
|---|---|
| `customer_id` | Customer number |
| `city` | Customer's city |
| `orders_last_90_days` | Orders before the coupon |
| `got_coupon` | Whether the customer received a coupon |
| `ordered_next_month` | Whether the customer ordered the following month |

## Tools

Python, pandas, matplotlib, Jupyter Notebook

## Approach

1. **Understood the data:** checked size, columns, data types, missing values and duplicates (no problems found).
2. **Raw comparison:** calculated the next-month order rate for each group.
3. **Investigated who got coupons:** compared past orders, activity levels and cities.
4. **Fairer comparison:** compared coupon and non-coupon customers within the same activity level.

## Key Findings

| Step | Result |
|---|---|
| Raw comparison | 47.0% (coupon) vs 59.7% (no coupon) |
| Average past orders | 3.4 (coupon) vs 6.9 (no coupon) |
| Received a coupon | 63.6% of low-activity vs 16.9% of high-activity customers |
| Fair comparison, low activity (4 or fewer orders) | 38.0% vs 35.9% (+2.1 points) |
| Fair comparison, high activity (more than 4 orders) | 74.9% vs 68.3% (+6.6 points) |

The raw result reverses once customers are compared fairly, which is known as **Simpson's paradox**.

| Raw comparison | Fair comparison |
|---|---|
| ![Raw comparison](images/01_raw_comparison.png) | ![Fair comparison](images/03_fair_comparison.png) |

## Recommendation

- Do not stop coupons based on the raw number.
- Within both activity groups, coupon customers ordered more next month.
- Confirm the effect with a randomised A/B test, and check that the extra orders are worth the discount cost.

## Limitations

- This is observational data, and only past activity was controlled for.
- The size of the effect depends on how customers are grouped, so it is uncertain.
- Only a randomised experiment can show that coupons cause more orders.

## Lesson Learned

The raw average said coupons failed, but they had been given to customers who were already ordering less. Before trusting a comparison, check whether the groups were alike to begin with.

## Repository Structure

```text
01_The_Coupon_That_Backfired/
├── data/
│   └── coupon_challenge.csv
├── notebook/
│   └── coupon_analysis.ipynb
├── images/
│   ├── 01_raw_comparison.png
│   ├── 02_past_activity.png
│   └── 03_fair_comparison.png
├── docs/
│   ├── challenge_brief.pdf
│   └── requirements.txt
└── README.md
```

## How to Run

1. Download or clone this repository.
2. Install the libraries: `pip install -r docs/requirements.txt`
3. Open `notebook/coupon_analysis.ipynb` in VS Code or Jupyter.
4. Run all cells from top to bottom.

---

**Series:** Chellappa's Insight Arena | **Challenge:** #1 | **Hashtag:** #ChellappasInsightArena

*Simulated data. Challenge designed with the help of an AI trainer.*
