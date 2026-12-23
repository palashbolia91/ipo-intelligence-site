# IPO Intelligence

Live dashboard forecasting Indian **Mainboard & SME IPO listing prices**, **SEBI category-wise allotment odds**, and **AI qualitative risk memos** — strictly **without Grey Market Premium (GMP)**.

**[Open Live Dashboard →](https://palashbolia91.github.io/ipo-intelligence-site/)**

## What You Get
- **No-GMP Listing-Price Forecasts (`v4` Two-Stage Hurdle):** Combines a direction classifier (`P(Gain > 0%)`) with dedicated upside and downside ensembles, SEBI circuit clipping, a `±5%` target band, and calibrated `P(±5%)` probabilities.
- **Qualitative AI Analyst Overlay:** Concise **Bull Case, Bear Case, Key Risk, Proceeds Quality, and Risk Flag** memos inside each IPO drawer — shown side-by-side without altering the quantitative ML price.
- **SEBI Category-Wise Allotment Odds:** Live comparisons across Retail, sHNI, bHNI (`4.87×` Mainboard lottery rule and `min_bHNI ÷ min_sHNI` on book-built SMEs), Employee, and Shareholder quotas with min capital and expected value per lot.
- **Out-of-Sample Reality Check:** Tracks the **last 15 listed IPOs** (`Pred ₹` vs. `Actual ₹`, exact `Pred − Actual` error bars, and rolling drift monitor) plus a full **Research & Backtest** report with model ablation comparisons.

## Walk-Forward Accuracy (248 Unseen IPOs, 723 Trained, No GMP)

| Metric | Value |
| :--- | ---: |
| **R²** (listing gain %) | `+0.5042` |
| **Spearman rank correlation** | `+0.7034` |
| **Listing-price MAPE** | `10.04%` |
| **Within ±5% / ±10% of actual ₹** | `37.9% / 64.9%` |
| **Directional accuracy** | `76.2%` |
| **`APPLY` precision (>0%)** | `87.4%` *(avg actual gain `+36.1%`)* |

## Update Schedule
- **Live predictions & AI memos:** Weekdays (Mon–Fri) at **9:00 AM, 2:30 PM, 3:30 PM, 5:00 PM & 8:00 PM IST**
- **New listings & model check:** Weekly on **Sundays at 8:00 PM IST**

## Disclaimer
This project is an educational and analytical tool based solely on publicly available factual data (no GMP). It is **not** SEBI-registered financial or investment advice. Always review the RHP/DRHP and your risk tolerance before applying to any IPO.

---

**Bolia AI ventures**
