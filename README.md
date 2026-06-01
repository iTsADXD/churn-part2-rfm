# Part 2 — RFM Segmentation & Retention Strategy

## Objective

Build customer segments using RFM features and behavioural signals, then recommend targeted retention actions for each segment.

## Files Included

- `rfm_segmentation.ipynb` — full notebook with RFM building, segmentation, charts, and exports
- `segments.csv` — one row per customer with segment name and key features
- `retention_strategy.md` — retention action and budget allocation per segment
- `manual_review_cases.md` — 10 borderline customer cases with analysis and recommendations
- `requirements.txt` — Python dependencies

## Dataset Files Required

Place these files in the same folder as the notebook:

- `customers.csv`
- `orders.csv`
- `support_tickets.csv`
- `web_events_snapshot.csv`
- `churn_labels.csv`
- `intervention_history.csv`

## Setup

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Running the Notebook

Open `rfm_segmentation.ipynb` in VS Code or Jupyter and run all cells.

The notebook will:
1. Build RFM features from clean pre-snapshot orders
2. Score customers using quintile-based R, F, M scoring
3. Add behavioural signals (sessions, support tickets, return rate, discount behaviour)
4. Assign one of 8 segments per customer
5. Generate 5 charts
6. Export `segments.csv`
7. Print budget prioritization logic

## Segments

| Segment | Business Meaning |
|---|---|
| Champions | Best customers — high RFM, recent, active |
| Loyal Customers | Frequent and high-spend, stable relationship |
| At-Risk | Previously strong, now drifting — top retention priority |
| Discount-Sensitive | Buy frequently but rely on discounts |
| Dormant | Inactive 180+ days, low overall score |
| High-Complaint | Service friction — resolve before retaining |
| Promising | Recent, decent spend, early relationship |
| New Customers | 1-2 orders, recent — onboarding critical |

## Notes

- Only pre-snapshot orders are used (order_date <= 2025-09-30)
- Duplicate-like order rows ending in _DUP are removed before RFM calculation
- churn_next_60d is used only for validation — not as a segmentation input
