# Zomato India Restaurant Analysis (Excel)

Analysis of 8,652 Indian restaurants listed on Zomato using Excel: pivot tables, formulas, pivot charts, slicers and a KPI dashboard

![Dashboard](dashboard.png)

## Key Insights
- **Higher price, higher rating:** average rating rises from 3.20 (price range 1) to 3.73 (price range 4)
- **Table booking linked to better ratings:** restaurants with table booking average 3.52–3.60 vs 3.31–3.32 without
- **North Indian dominates:** 2,990 restaurants list it as their main cuisine
- **Gurgaon is the most expensive city:** ₹714 average cost for two vs ₹596 in New Delhi

## KPIs
| Metric | Value |
|---|---|
| Total restaurants | 8,652 |
| Average rating (rated only) | 3.35 |
| Average cost for two | ₹623 |
| Online delivery | 28.0% |
| Unrated restaurants | 2,139 |

## Findings
**Restaurants by price range**
| Price range | Restaurants | Avg rating |
|---|---|---|
| 1 | 4,295 | 3.20 |
| 2 | 2,858 | 3.31 |
| 3 | 1,111 | 3.68 |
| 4 | 388 | 3.73 |

**Average rating by online delivery and table booking**
| Online delivery | Table booking | Avg rating |
|---|---|---|
| No | No | 3.31 |
| No | Yes | 3.52 |
| Yes | No | 3.32 |
| Yes | Yes | 3.60 |

**Top cities**
| City | Restaurants | Avg cost for two |
|---|---|---|
| New Delhi | 5,473 | ₹596 |
| Gurgaon | 1,118 | ₹714 |
| Noida | 1,080 | ₹539 |
| Faridabad | 251 | ₹448 |
| Ghaziabad | 25 | ₹602 |

**Top main cuisines:** North Indian (2,990), Chinese (829), Fast Food (658), Bakery (616), Cafe (561)

## Process
1. Matched country codes to country names with **XLOOKUP** and kept only Indian restaurants (8,652 of 9,551)
2. Checked data quality: no duplicate Restaurant IDs and no blank cuisines
3. Created a **Main Cuisine** column (first cuisine listed) with `IFERROR(LEFT(...FIND(...)))`
4. Created a **Region** column (Delhi NCR / Other Cities) with `IF(OR(...))`
5. Built pivot tables for each business question, excluding unrated restaurants (rating 0) from rating averages
6. Built a dashboard with pivot charts, KPI cards (`COUNTA`, `AVERAGEIF`, `COUNTIF`) and **Region** and **Price range** slicers

## Tools
- **Microsoft Excel:** XLOOKUP, COUNTIF, AVERAGEIF, IF/OR, text functions, pivot tables, pivot charts, slicers

## Data
- [Zomato Restaurants Data (Kaggle)](https://www.kaggle.com/datasets/shrutimehta/zomato-restaurants-data)
- Costs are in Indian Rupees (₹)
- 7,947 of 8,652 restaurants (92%) are in Delhi NCR, so results mainly reflect Delhi NCR
- 2,139 restaurants (25%) are unrated and are excluded from rating averages
