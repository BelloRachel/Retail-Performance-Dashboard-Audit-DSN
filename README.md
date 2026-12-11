# Retail Performance Dashboard Audit
An audit of a retail management dashboard built on flawed transaction data, completed in Microsoft Excel for the Data Science Nigeria (DSN) AI Bootcamp 2026 – Data Analytics Track. The project identifies the data-quality errors behind the original dashboard, rebuilds the analysis on clean data, tests eight management claims, and delivers a corrected interactive dashboard with data-driven recommendations.
Tool: Microsoft Excel (formulas, pivot tables, slicers)

# Problem Statement
A Nigerian retail business operating across five states and three sales channels had already presented a dashboard and a set of conclusions to management. These conclusions were about to shape budget allocation, market focus and discount policy.
However, the underlying dataset had never been validated. If the dashboard was wrong, management risked:
-Investing in the weakest market while under-funding the strongest
-Expanding discounts that quietly erode profit margins
-Expanding discounts that quietly erode profit margins
-Misreading seasonal performance and planning stock and staffing around the wrong months
-Losing trust in reporting altogether

#### In retail, decisions are only as good as the data behind them. A dashboard that looks polished but rests on bad data is more dangerous than no dashboard at all.

<img width="573" height="490" alt="image" src="https://github.com/user-attachments/assets/9c738147-fabf-47f7-a1ee-985f753ef3a2" />


## The Challenge: Audit the Dashboard

Acting as the company's Data Analyst, my task was to:

-Review the raw dataset and the existing management dashboard
-Find the data-quality issues that made the analysis unreliable
-Clean and validate the data
-Audit 8 management claims (Correct / Incorrect / Misleading / Cannot be determined)
-Build a corrected, decision-focused dashboard
-Explain what changed and recommend next actions
##### Main finding: the original dashboard had the market ranking and the monthly trend backwards. Abuja was presented as the most profitable market, but it is actually the least profitable; Lagos is the top market. August was called the strongest month, but it is the weakest; May is the strongest.

## Data Overview
One transactional dataset was supplied, covering January to August 2026.
Fields: Transaction ID · Date · Store ID · State · Channel · Product Category · Product · Customer ID · Customer Type · Units · Unit Price · Discount % · Reported Revenue · Cost per Unit · Return Flag · Sales Rep
Each record represents one sales transaction.

Dimension-Values
-States-Lagos, Kano, Ibadan, Port Harcourt, Abuja
-Channels-In-store, Online, WhatsApp
-Categories-Electronics, Home, Accessories
-Product-Smartphone, Earbuds, Power Bank, USB Cable, Phone Case, Backpack, Standing Fan, Blender, Electric Kettle

<img width="800" height="319" alt="image" src="https://github.com/user-attachments/assets/4fbe28eb-abaf-429d-ba35-0d04de814266" />


## Methodology
#### Profile the raw data for duplicates, blanks, inconsistent labels and calculation errors
#### Clean & validate in a separate Clean_Data sheet, keeping Raw_Data untouched for traceability
#### Derive corrected metrics (revenue, profit, margin, discount band, month, return flag)
#### Analyse with pivot tables by state, category, product, channel, month, discount band and sales rep
#### Audit each management claim as Correct / Incorrect / Misleading / Cannot be determined
#### Rebuild the dashboard with interactive slicers (Month, State, Bulk Order)
#### Recommend actions based only on corrected evidence

<img width="1316" height="908" alt="image" src="https://github.com/user-attachments/assets/3fb71da9-4883-4f40-a149-1f784b571298" />

## Key Metrics Calculated
-Total Net Revenue
-Total Profit
-Profit Margin
-Return Rate
-Profit by State, Category, Product and Sales Rep
-Margin by Discount Band (0%, 5–10%, 15–20%, 25%)
<img width="953" height="357" alt="image" src="https://github.com/user-attachments/assets/f22f747e-264a-4a56-99ae-d28403855f4d" />
<img width="1568" height="630" alt="image" src="https://github.com/user-attachments/assets/2444ba7a-8661-4697-baef-94db7c3b2e72" />


## Key Findings/Dashboard Preview
<img width="1831" height="699" alt="image" src="https://github.com/user-attachments/assets/3638a8b8-e05b-4d94-806d-158d66a8110e" />
-Visuals included: KPI cards · Profit by State · Monthly Sales Trend · Top 10 Products by Profit · Sales Rep Performance · Profit by Category · Revenue by Channel · Return Rate by Channel · Profit Margin by Discount Band · Management Summary panel
Corrected Retail Performance Dashboard

## Business Impact
Had management acted on the original dashboard, it could have:

-Moved budget into Abuja, the weakest market, and away from Lagos, the strongest
Increased discounting, cutting margins by up to 18 percentage points
-Planned around August as a peak month when it is the lowest
-Pushed Online and WhatsApp without accounting for their higher return costs
-Kept trusting a revenue field that is wrong on a large share of rows

### The core lesson is that the risk was not a lack of data. Unvalidated data looked trustworthy.

## Recommendations
1. Fix Data Governance First
2. Invest Where Profit Is Proven
3. Control Discounting
4. Reduce Returns in Digital Channels
5. Investigate the August Drop


## Skills Demonstrated
Data profiling · Data cleaning & validation · Deduplication · Missing-value imputation · Label standardisation · Metric recalculation · Pivot tables · Interactive Excel dashboards · Dashboard auditing · Business storytelling · Evidence-based recommendations

## Conclusion
The original dashboard told a confident story that the data did not support. After cleaning and correcting the dataset, the picture changed completely: Lagos and Electronics drive the business, deep discounts destroy margin, and the market and monthly rankings management relied on were reversed.
By fixing data governance, focusing investment on proven markets and products, and controlling discounts, the business can protect its margins and make decisions it can trust.
