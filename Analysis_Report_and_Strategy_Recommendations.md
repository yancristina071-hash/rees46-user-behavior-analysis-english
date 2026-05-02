# Analysis Report & Strategy Recommendations

## Multi-Category E-Commerce User Behavior Analysis
> Based on AARRR (Pirate Metrics) Framework

---

## 1. Executive Summary

This report analyzes the behavior of **553K registered users** (67K purchasers) across **111 million events** on a multi-category e-commerce platform. Using the **AARRR framework**, we identified critical growth levers and delivered measurable business impact through targeted A/B testing:

- **+5%** repurchase rate lift (A/B test)
- **+13%** GMV increase (post full rollout)
- **33%** potential user gain via activation optimization

---

## 2. Activation Funnel Analysis

### Funnel Performance

| Stage | Users | Conversion Rate |
|-------|-------|-----------------|
| Browse | 100% | — |
| Add to Cart | 15.2% | 15.2% |
| Purchase | 12.4% | **81.6%** (cart → purchase) |

### Key Insight
The **Browse → Add-to-Cart** step is the **single biggest leakage point** in the user journey. With only **15.2%** conversion, this is 5× weaker than the Add-to-Cart → Purchase step (81.6%).

**Business Impact**: A **5 percentage point improvement** in activation would generate **33% more user revenue**, significantly reducing customer acquisition pressure.

---

## 3. Category Performance (2×2 Matrix)

Using browse volume and conversion rate as axes, we classified 40+ categories into four quadrants:

```
                    ↑
       High Browse  |   Problem Categories    Star Categories
       Low Conv.    |   (Apparel, Furniture)  (Electronics)
                    |   Conv: 1-2%            Conv: 6.5%
                    |   Vol: 180K+            Vol: 300K+
                    |
────────────────────┼───────────────────────────────
                    |
       Low Browse   |   Underperform          Potential Categories
       Low Conv.    |   (Further analyze)     (Medicine, Food)
                    |                         Conv: 4.5-5%
                    |                         Vol: 80K (below avg)
                    ↓
                    Low Conversion ────────── High Conversion →
```

### Key Categories

| Category | Browse Vol. | Conversion | Status | Recommended Action |
|----------|------------|------------|--------|-------------------|
| 💊 **Medicine** | 80K (below avg) | **5.0%** | **Potential** | Increase traffic → quick GMV win |
| 🥩 **Food** | 80K (below avg) | **4.8%** | **Potential** | Increase traffic → quick GMV win |
| 👕 **Apparel** | 180K+ (high) | **1-2%** | **Problem** | Optimize listings, reviews, fit guides |
| 🪑 **Furniture** | 180K+ (high) | **1-2%** | **Problem** | Optimize listings, reviews, sizing |
| 💻 **Electronics** | 300K+ (very high) | **6.5%** | **Star** | Maintain investment |
| ❓ **Others** | Below avg | Below avg | — | Further analysis |

---

## 4. Retention & Churn Analysis

### Profile Comparison: Retained vs Churned Users

| Dimension | Retained Users | Churned Users | Difference |
|-----------|---------------|---------------|------------|
| AOV | $45.20 | $44.10 | **+2.5%** |
| Category Preference | Same top 5 | Same top 5 | **No difference** |
| Monthly Active Days | 12.6 days | 3.5 days | **3.6×** |
| Monthly Sessions | 38.2 | 10.6 | **3.6×** |

### Root Cause Diagnosis
> **"Users aren't leaving because they can't afford it — they haven't built a shopping habit."**

Since AOV and category preferences are nearly identical between retained and churned users, the churn is **behavioral, not economic**. The key lever is **habit formation** — getting users to return regularly.

---

## 5. Promotion Behavior Analysis

### Pre/During/Post Promotion Patterns

```
Activity Volume
         ↑
   8×    |      ██
         |      ██
   6×    |      ██
         |      ██
   4×    |      ██
         |      ██
   2×    |  ██  ██  ██
         |  ██  ██  ██
         └────────────────────→ Time
           -1d   0d   +2d
           Add  Launch  Peak
           Cart         GMV
```

### Key Findings

1. **Timing pattern**: Users add items to cart **1 day before promotion**, with GMV peaking **2 days after launch**
2. **AOV consistency**: No significant AOV difference before vs after promotion
3. **Price insensitivity**: Category-level price elasticity is **< 1** across all major categories
4. **Core insight**: Promotions serve as a **"timing cue"**, not a price reduction mechanism
   - Users already know what they want — they're waiting for the "best time" to buy
   - This is fundamentally different from "users buy because it's on sale"

### Strategic Implication
> **Send a cart reminder 1 hour BEFORE the promotion** → higher ROI than sending a coupon DURING the promotion

---

## 6. A/B Test: Activation Optimization

### Experiment Overview

| Parameter | Detail |
|-----------|--------|
| **Target** | Users with add-to-cart but no purchase |
| **User Segment** | Mid-value potential users |
| **Sample** | Randomized split (control vs test) |
| **Duration** | 2 weeks (excluding promotion periods) |

### Treatment Design

| Channel | Timing | Content | Frequency Limit |
|---------|--------|---------|-----------------|
| Push Notification | Within **20h** of cart action | "Your items are waiting!" reminder | Max 2 per user |
| Voucher | Within **72h** of cart action | Limited-time discount (24h valid) | — |

### Results

| Metric | Test Group vs Control | Statistical Significance |
|--------|---------------------|----------------------|
| Repurchase Rate | **+5%** | ✅ p < 0.05 |
| GMV | **+8%** | ✅ p < 0.05 |

### Full Rollout Results

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Repurchase Rate | Baseline | **+6%** | ✅ |
| GMV | Baseline | **+13%** | ✅ |

### Client Outcome
The client **adopted the recommendation**, rolled out the experiment **platform-wide**, and subsequently **renewed their contract** for long-term engagement.

---

## 7. Key Business Metrics Summary

The following table consolidates the core metrics from the full analysis, with professional assessment of their business implications:

| Metric | Value | Professional Assessment & Insight |
|--------|-------|----------------------------------|
| **Total Users** | 5,316,649 | Combined user base spanning purchasers and browsing visitors |
| **L2P Conversion Rate** | 13.1% | Notable upper-funnel attrition from browsing to purchase, indicating room for engagement optimization |
| **View-to-Cart CV** | 15.2% | **Critical friction point**; cart addition represents the highest drop-off stage in the conversion funnel |
| **Cart-to-Purchase CV** | 86.4% | Strong purchase intent at the bottom of funnel; conversion accelerates significantly post-cart |
| **New User M2 Retention** | 26.3% | Below-benchmark first-month retention; highlights the need for structured onboarding and early engagement |
| **Repeat Buyer Ratio** | 36.8% | Indicates a moderate returning customer base, consistent with session-based behavioral patterns |
| **Purchaser M2 Retention** | 73.7% | Solid month-over-month retention among purchasers; however, 26.3% churn signals opportunity for targeted win-back initiatives |
| **HVU GMV Concentration** | 79.3% | Pronounced Pareto effect—revenue is heavily concentrated within the highest-value user segment |
| **HVU ARPPU Multiple** | 52.9× | **52.9× spending gap** between high-value and average users, underscoring the strategic importance of VIP-tier retention |
| **Promo GMV Multiple** | ~7× | Strong promotion-driven GMV uplift, demonstrating high elasticity to time-bound marketing levers |
| **Repurchase Model AUC** | 0.799 | Robust predictive accuracy; validated against data leakage for reliable deployment |
| **Active SKUs** | 160,594 | Total distinct SKUs with at least one transaction record |
| **SKU Head Concentration** | 676 SKUs → 80% | Pronounced head effect—80% of revenue is driven by only 676 SKUs, while the long tail remains largely dormant |
| **Brand Leader (Apple)** | $236.6M | High-value electronics dominate total revenue contribution |
| **Hit-Product Model AUC** | 0.904 | Highly predictive; validated with time-based train-test split to ensure forward-looking reliability |
| **High-Risk SKU Ratio** | 6.3% | SKUs exhibiting high demand volatility; flagged for prioritized safety stock planning to prevent stockouts |

---

## 8. Methodology

### AARRR Framework Application

| Metric | What We Measured | Key Finding |
|--------|-----------------|-------------|
| **A**cquisition | Traffic sources, new user registrations | Limited data in this project |
| **A**ctivation | Browse → Cart conversion | **15.2%** — biggest opportunity |
| **R**etention | User return rate, churn analysis | Habit gap drives churn (3.6× gap) |
| **R**evenue | GMV, AOV, promotion impact | Promotions = timing window, not discount |
| **R**eferral | N/A (no referral data available) | — |

### Technical Stack

| Tool | Purpose |
|------|---------|
| Python (Pandas, NumPy) | Data processing, feature engineering |
| DuckDB | Large-scale data queries (111M records) |
| SQL | Data extraction, cleaning |
| Tableau / PowerBI | Dashboard, visualization |
| Scipy | Statistical testing (A/B test significance) |

---

## 9. Recommendations Summary

| Priority | Action | Expected Impact | Effort |
|----------|--------|----------------|--------|
| 🥇 | Cart reminder triggered within cart → no purchase gap | +5-13% GMV | Low |
| 🥇 | Drive traffic to potential categories (Medicine, Food) | Quick GMV uplift | Medium |
| 🥈 | Activate churned users via repurchase campaigns | Recover 26% users | Medium |
| 🥈 | Optimize problem category listings (Apparel, Furniture) | Improve 1-2% conv. → 3%+ | High |
| 🥉 | Promotion strategy: emphasize "timing" over "discount" | Higher ROI per promo | Low |

---

*Report prepared by Mengyuan (Cristina) Yang*  
*Tools: Python, DuckDB, Tableau, PowerBI*
