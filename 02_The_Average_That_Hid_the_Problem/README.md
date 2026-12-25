# Chellappa's Insight Arena
## Challenge #2: The Average That Hid the Problem

*A weekly data science challenge series. Each Saturday, one new problem, one clear story.*

A food delivery app promises delivery **within 30 minutes**. The monthly report says the average delivery time is under that promise, and the operations head says: *"We are on target. No action needed."* Yet customer complaints keep rising.

This project checks whether the average is telling the whole story.

> **Short answer:** No. The average (27.3 minutes) meets the promise, but 27.4% of orders took longer than 30 minutes. The worst delays are concentrated in evening orders in the rain, in Bengaluru and Mumbai.

## Try It Yourself First

The original problem is in [`docs/challenge_brief.pdf`](docs/challenge_brief.pdf). Attempt it before reading the solution notebook.

**Challenge questions**
1. Calculate the average delivery time. Does it meet the 30-minute promise?
2. Look beyond the average: find the median, the 90th percentile, and the share of orders taking more than 30 and more than 45 minutes. Show the distribution in one chart.
3. Find where and when slow deliveries happen. Compare cities, hours and weather, and show your main finding in one chart.
4. Check how delivery time affects customer ratings.
5. In no more than three lines, tell the operations head where to focus first.

## Dataset

`data/delivery_challenge.csv` has **8,000 simulated delivery orders**. The data was generated for learning and does not come from a real company.

| Column | Meaning |
|---|---|
| `order_id` | Order number |
| `city` | City where the order was delivered |
| `hour_of_day` | Hour the order was placed (0 to 23) |
| `weather` | Weather at delivery time (Clear or Rain) |
| `distance_km` | Distance from restaurant to customer |
| `delivery_minutes` | Minutes from order to delivery |
| `customer_rating` | Customer rating (1 to 5 stars) |

## Tools

Python, pandas, matplotlib, Jupyter Notebook

## Approach

1. **Calculated the average** and compared it with the 30-minute promise.
2. **Looked beyond the average:** median, percentiles and the share of late orders, with a distribution chart.
3. **Found where and when:** compared cities, time slots and weather, one factor at a time and then combined.
4. **Checked the effect on customers:** compared ratings across delivery time bands.
5. **Recommended** where to focus first.

## Key Findings

| Step | Result |
|---|---|
| Average delivery time | 27.3 minutes (under the 30-minute promise) |
| Median / 90th percentile | 26 minutes / 38 minutes |
| Orders over 30 minutes | 27.4% (2,191 orders) |
| Orders over 45 minutes | 4.5% (357 orders) |
| Evening + rain, Bengaluru | 100% of orders over 45 minutes |
| Evening + rain, Mumbai | 56.5% of orders over 45 minutes |
| Evening + rain, Delhi | 1.6% of orders over 45 minutes |
| Average rating by delivery time | 4.52 (on time), 4.32 (late), 3.66 (over 45 minutes) |

Evening rain orders in Bengaluru and Mumbai are only about 4% of all orders, but they account for **68% of the orders over 45 minutes**. The overall average hid them.

![Distribution of delivery times](images/01_delivery_distribution.png)

![Slow deliveries by city and weather](images/02_slow_deliveries_by_segment.png)

![Rating by delivery time](images/03_rating_vs_delivery_time.png)

## Recommendation

- Do not treat the 30-minute promise as met. The average hides the fact that more than one in four orders was late.
- Focus first on evening rain in Bengaluru and Mumbai.
- Report percentiles and the share of late orders every month, not just the average.

## Limitations

- The data shows where and when deliveries are slow, not why. Causes such as too few riders in the rain need checking with the operations team.
- The link between delivery time and ratings is modest (correlation of -0.29), so delivery time is not the only driver of low ratings.
- The data is simulated.

## Lesson Learned

An average describes the typical case, so it can look healthy while a small group has a serious problem. Always check how the numbers are spread, then break them down by where and when.

## Repository Structure

```text
02_The_Average_That_Hid_The_Problem/
├── data/
│   └── delivery_challenge.csv
├── notebook/
│   └── delivery_analysis.ipynb
├── images/
│   ├── 01_delivery_distribution.png
│   ├── 02_slow_deliveries_by_segment.png
│   └── 03_rating_vs_delivery_time.png
├── docs/
│   ├── challenge_brief.pdf
│   └── requirements.txt
└── README.md
```

## How to Run

1. Download or clone this repository.
2. Install the libraries: `pip install -r docs/requirements.txt`
3. Open `notebook/delivery_analysis.ipynb` in VS Code or Jupyter.
4. Run all cells from top to bottom.

---

**Series:** Chellappa's Insight Arena | **Challenge:** #2 | **Hashtag:** #ChellappasInsightArena

*Simulated data. Challenge designed with the help of an AI trainer.*
