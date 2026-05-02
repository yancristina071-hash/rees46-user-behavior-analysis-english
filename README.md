# E-Commerce User Behavior Analysis: AARRR Framework for User Growth & Retention

> **Data Source**: Kaggle — Multi-Category Online Store Behavior Data (2019)
> **Tools**: Python (Pandas, NumPy, Seaborn, Matplotlib, Plotly), DuckDB, Tableau
> **Author**: Mengyuan (Cristina) Yang

## Project Overview

This project analyzes **111 million user behavior records** from a multi-category e-commerce platform using the **AARRR (Pirate Metrics)** framework. The goal is to identify key growth levers, diagnose user churn, and provide actionable recommendations backed by A/B testing.

### Key Metrics
- **111M** behavior records processed
- **553K** registered users (67K purchasers)
- **40+ categories** across the platform

---

## Key Findings & Business Impact

### 1. Activation Funnel — Biggest Leakage Point 🔍
- Browse → Add-to-cart conversion rate: **15.2%** (the weakest link)
- Add-to-cart → Purchase conversion rate: **>80%**
- **Impact**: A 5pp improvement in activation yields **+33% user gain**

### 2. Category Performance (2×2 Matrix) 📊
| Quadrant | Categories | Browse Volume | Conversion Rate | Action |
|----------|-----------|--------------|-----------------|--------|
| **Stars** | Electronics | Very High | **6.5%** (highest) | Maintain investment |
| **Problem** | Apparel, Furniture | High (avg 180K) | **1–2%** (lowest) | Optimize listings, reviews, sizing guides |
| **Potential** | Medicine, Food | Low (80K vs 140K avg) | **4.5–5%** (above avg) | Increase traffic allocation |
| **Underperform** | Others | Below avg | Below avg | Further analysis needed |

### 3. Promotion Behavior — It's a "Timing Window," Not a "Discount" 💡
- Users add items to cart **1 day before promotion**, triggering purchase **2 days after launch**
- **GMV spikes 8×** during promotion period vs daily average
- **AOV remains unchanged** before vs after promotion
- **Price elasticity < 1** — users are price-insensitive
- **Insight**: Promotions serve as a **"timing cue"** (telling users "now is the best time to buy"), not a price reduction tool

### 4. Retention Analysis — Habit Gap, Not Affordability Gap 🧠
- Retained vs churned users: **AOV is similar**, category preferences are consistent
- But retained users have **3.6× more sessions and active days**
- **Conclusion**: Users don't leave because they can't afford it — **they haven't built a shopping habit**

---

## A/B Test Results 🧪

Designed and implemented an A/B test targeting users with **add-to-cart but no purchase** behavior:

**Experiment Design**:
- **Control group**: No intervention
- **Test group**: Cart reminder within 20h + voucher within 72h (24h validity, max 2 sends per user to prevent discount dependency)

**Results**:

| Metric | Test Group | After Full Rollout |
|--------|-----------|-------------------|
| **Repurchase Rate** | **+5%** ✅ | **+6%** |
| **GMV** | **+8%** ✅ | **+13%** |
| **Statistical Significance** | p < 0.05 ✅ | ✅ |

---

## Repository Structure

```
├── README.md                           # This file (English)
├── Analysis_Report_and_Strategy_Recommendations.md  # Full analysis report (English)
├── REES46_Daily_Dashboard.html         # Interactive dashboard (English)
├── ecommerce_behavior_analysis.ipynb   # Jupyter notebook with full code
├── charts/                             # Visualization exports
│   ├── 1_category_performance.png
│   ├── 2_conversion_funnel.png
│   ├── 3_retention_churn.png
│   ├── 4_promotion_behavior.png
│   └── ...
```

> ⚠️ **Note**: This is the **English version** of the project. The Chinese version is available in a separate repository.

---

## Dashboard Preview 📈

The interactive Tableau dashboard covers:
1. **Daily KPIs**: GMV, conversion rate, AOV trends
2. **Activation Funnel**: Browse → Cart → Purchase breakdown
3. **Category Performance**: Revenue share, conversion by category
4. **Retention Analysis**: User lifecycle tracking
5. **Promotion Impact**: Pre/during/post promotion comparison

---

## Key Skills Demonstrated

| Skill | Application |
|-------|-----------|
| **Python & DuckDB** | Processing 111M records, feature engineering |
| **SQL** | Data extraction, cleaning, aggregation |
| **Tableau & PowerBI** | Interactive dashboard, visualization |
| **AARRR Framework** | User growth analysis methodology |
| **A/B Testing** | Experiment design, statistical testing |
| **Statistical Analysis** | Price elasticity, hypothesis testing |
| **Business Strategy** | Data-driven recommendations with measurable impact |
