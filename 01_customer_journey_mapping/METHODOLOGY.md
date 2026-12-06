# Methodology and full analysis: Customer Journey Mapping (Olist)

← Back to the [journey map](README.md) · Workbook: [journey_map.xlsx](journey_map.xlsx)

This page has the full detail behind the journey map: how the stages were defined, how the data was prepared, every KPI, and the evidence for each pain point.

**Data:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/olistbr/brazilian-ecommerce) (~99,000 orders, 2016–2018) · **Tool:** Excel

## Business question

**Which stage of the journey makes customers unhappy?**

| | |
|---|---|
| **Customer** | An online shopper in Brazil buying a product from a seller on the Olist marketplace |
| **Scope** | Post-purchase journey: from **order placed** to **feedback given** |
| **Data used** | `olist_orders_dataset.csv` (order timestamps), `olist_order_reviews_dataset.csv` (review scores), joined on `order_id` |

## Journey stages

Each stage is defined by a timestamp the data records, so every stage can be measured.

| # | Stage | Data source (column) | What the customer is thinking |
|---|---|---|---|
| 1 | Order placed | `order_purchase_timestamp` | "I've just bought something. Did my payment go through?" |
| 2 | Payment approved | `order_approved_at` | "Great, it's confirmed. When will the seller send it?" |
| 3 | Shipped (in transit) | `order_delivered_carrier_date` | "It's on the way. Where is it now? Will it arrive on time?" |
| 4 | Delivered | `order_delivered_customer_date` | "It's here! Is it what I ordered, and did it come when they said?" |
| 5 | Feedback given | `review_answer_timestamp` | "Here's what I think of the whole experience." |

### The delivery promise

`order_estimated_delivery_date` is not a stage. It's the delivery date the customer is promised at checkout. Customers judge delivery against that promise, not just by speed: a 15-day delivery promised in 20 days can feel fine, while a 7-day delivery promised in 5 feels late. Comparing the actual delivery date with this promise gives the **on-time delivery** KPI.

### Outside the scope of this data

- **Before purchase:** browsing, searching, comparing products, the shopping cart and cart abandonment
- **After delivery:** using the product, returns and refunds, customer service contact, repeat purchase

## Data preparation

### 1. Joining orders to reviews

The two files are joined on `order_id` to give one row per order (99,441 orders).

- **547 orders have more than one review.** A plain XLOOKUP would quietly return only the first one, so the scores were **averaged per order**.
- **768 orders have no review**, and their review score is left blank.

Prepared file: `data/processed/olist_journey_orders.csv`

### 2. Calculated columns

Each journey moment is a timestamp. To measure the stages, the gaps between moments were calculated:

| Column | What it measures | Excel formula |
|---|---|---|
| `approve_hrs` | Order placed → payment approved (hours) | `=IF([@approved]="","",([@approved]-[@purchased])*24)` |
| `dispatch_days` | Payment approved → handed to carrier (days) | `=IF(OR([@dispatched]="",[@approved]=""),"",[@dispatched]-[@approved])` |
| `transit_days` | Handed to carrier → delivered (days) | `=IF(OR([@delivered]="",[@dispatched]=""),"",[@delivered]-[@dispatched])` |
| `on_time` | Delivered on or before the promised date (1 = yes, 0 = no) | `=IF([@delivered]="","",--(INT([@delivered])<=INT([@estimated_delivery])))` |
| `month` | Month the order was placed | `=TEXT([@purchased],"yyyy-mm")` |

### 3. Completed vs broken journeys

| Order status | Orders | Journey |
|---|---|---|
| delivered | 96,478 | Completed |
| shipped | 1,107 | Broken: never confirmed as delivered |
| canceled | 625 | Broken |
| unavailable | 609 | Broken: product not available |
| invoiced / processing / created / approved | 622 | Broken: stuck before shipping |

Stage KPIs are measured on **completed journeys**. Broken journeys are kept as a separate pain point rather than deleted, because a customer who never receives their order is part of the experience.

### 4. Data quality checks

| Issue | Orders | Decision |
|---|---|---|
| Delivered orders with no delivery date | 8 | Excluded from KPIs (96,470 delivered orders remain) |
| Handed to carrier **before** payment approval (negative `dispatch_days`) | 1,350 | Impossible order of events: excluded from dispatch time only |
| Delivered **before** handed to carrier (negative `transit_days`) | 23 | Excluded from transit time only |
| Very few orders in 2016 and Sep–Oct 2018 | ~350 | Excluded from monthly trends (Jan 2017 to Aug 2018 used) |
| Extreme durations (longest transit 205 days, longest payment approval 31 days) | few | Kept, but **medians** reported alongside averages so outliers don't distort results |

## Stage KPIs

All stage KPIs use **completed journeys**: 96,470 delivered orders with a delivery date. Targets are my own assumptions, chosen as reasonable service levels for a marketplace. They're editable in the workbook (`Analysis` sheet).

| Stage | KPI | Orders measured | Average | Median | Target | % meeting target |
|---|---|---|---|---|---|---|
| Payment approved | Hours from order to approval | 96,456 | 10.3 h | **0.3 h** (20 min) | ≤ 24 h | 82.5% |
| Seller dispatch | Days from approval to carrier | 95,105 | 2.9 days | **1.9 days** | ≤ 3 days | 68.1% |
| Carrier transit | Days from carrier to customer | 96,446 | 9.3 days | **7.1 days** | ≤ 7 days | 48.1% |
| Delivered | Days from order to delivery | 96,470 | 12.6 days | **10.2 days** | ≤ 14 days | 68.7% |
| Delivered | On-time delivery rate | 96,470 | | | by promised date | **93.2%** (6,534 late) |
| Feedback given | Review score (1–5) | 95,824 | **4.16** | 5 | 4 or 5 stars | 78.9% |

### Orders reaching each stage

| Stage | Orders | % of placed |
|---|---|---|
| Order placed | 99,441 | 100% |
| Payment approved | 99,281 | 99.8% |
| Seller dispatch | 97,658 | 98.2% |
| Delivered | 96,476 | 97.0% |
| Feedback given | 98,673 | 99.2% |

More orders have a review than were delivered, because the survey is also sent when the promised date passes. Customers whose order never arrived can therefore leave a review, which makes them an important group for the next step.

### Order volume

Orders grew from 800 in January 2017 to between 6,000 and 7,000 a month in 2018, an average of **4,955 a month** (Jan 2017 to Aug 2018). The peak was **November 2017 (7,544 orders)**, the month of Black Friday.

### What the KPIs show

- **Transit takes up most of the journey.** The median order takes 10.2 days door to door, and 7.1 of those are spent with the carrier. Fewer than half of orders are delivered within a week of handover.
- **Averages are pulled up by a small number of very slow orders.** The median approval takes 20 minutes, but the average is 10 hours because 1 in 6 orders waits more than a day. That's why medians are reported alongside averages.
- **Deliveries are slow but mostly on time.** Only 68.7% arrive within 14 days, yet 93.2% arrive by the promised date. Olist sets generous delivery estimates, so speed and keeping the promise are separate things.
- **Almost every order gets through the journey:** 97% are delivered. The remaining 3% are broken journeys.
- **Satisfaction is high on average**, at 4.16 out of 5, with 79% of reviews at 4 or 5 stars. The KPIs don't yet show *which* stage drives the unhappy 21%. That's the next step: linking each stage to review scores.

## Linking stages to satisfaction

The review score is the only direct measure of how customers feel. To find which stage makes customers unhappy, I compared review scores for orders where each stage **met** its target with orders where it **missed** it. The bigger the drop in score, the more that stage drives unhappiness. (Workbook: `Satisfaction` sheet.)

### 1. Which stage hurts most when it goes wrong?

| Stage | Target | Avg score: met | Avg score: missed | Score drop |
|---|---|---|---|---|
| Payment approved | ≤ 24 h | 4.16 | 4.11 | 0.05 |
| Seller dispatch | ≤ 3 days | 4.24 | 3.97 | 0.27 |
| Carrier transit | ≤ 7 days | 4.34 | 3.98 | 0.36 |
| Order to delivery | ≤ 14 days | 4.35 | 3.72 | 0.63 |
| **Delivered by promised date** | on time | **4.29** | **2.27** | **2.02** |

Missing the **delivery promise** costs about 2 stars, several times more than missing any other target. Slow payment approval barely matters to customers.

### 2. The later the order, the lower the score

| Days late | Orders | Avg score | % 1–2 stars |
|---|---|---|---|
| On time or early | 89,443 | 4.29 | 9.2% |
| 1–3 days late | 1,852 | 3.29 | 32.2% |
| 4–7 days late | 1,748 | 2.11 | 67.6% |
| 8+ days late | 2,781 | 1.70 | 79.2% |

Even 1–3 days late costs a full star. After a week late, 4 in 5 customers give 1 or 2 stars.

### 3. Long waits hurt, but only past three weeks

| Total delivery time | Orders | Avg score | % 1–2 stars |
|---|---|---|---|
| 0–7 days | 25,933 | 4.42 | 7.4% |
| 8–14 days | 39,997 | 4.31 | 8.9% |
| 15–21 days | 17,582 | 4.14 | 11.6% |
| 22–30 days | 7,882 | 3.61 | 24.3% |
| 31+ days | 4,430 | 2.25 | 62.9% |

Customers accept up to three weeks with only a small fall in score. That fits the promise finding: most long deliveries were promised as long, so they still arrive "on time."

### 4. Broken journeys get the worst scores

| Order status | Orders reviewed | Avg score | % 1–2 stars |
|---|---|---|---|
| Delivered | 95,832 | 4.16 | 12.8% |
| Shipped (never confirmed delivered) | 1,032 | 2.00 | 69.3% |
| Canceled | 605 | 1.80 | 76.7% |
| Unavailable | 595 | 1.53 | 84.7% |
| Invoiced | 309 | 1.64 | 81.9% |
| Processing | 295 | 1.27 | 92.5% |
| **All broken journeys** | **2,841** | **1.75** | **77.9%** |

Customers whose order never arrives are the unhappiest group of all, averaging under 2 stars. Statuses with only a handful of reviews (created: 3, approved: 2) are too small to read on their own.

### 5. Customers either love it or hate it

| Stars | Share of reviews |
|---|---|
| 5 | 57.8% |
| 4 | 19.3% |
| 3 | 8.3% |
| 2 | 3.2% |
| 1 | 11.5% |

Reviews cluster at the two extremes, with few in the middle. An average of 4.16 hides the fact that **1 in 9 customers gives 1 star**. Late and broken journeys make up only about 9% of reviewed orders, yet they account for **48% of all 1-star reviews**. The other half of 1-star reviews come from orders that arrived on time, so delivery is not the only cause (for example, product quality or wrong items). Project 02 (Voice of Customer) looks at what those customers wrote.

## Pain points and the moment of truth

Step 5 showed that slow stages and late deliveries both lower scores. They overlap, though, because slow stages are what make orders late. To separate them, I ran two extra checks. (Workbook: `Pain Points` sheet.)

### Is slowness itself the problem?

Here the stage comparison is repeated using **on-time orders only**:

| Stage | Score drop: all orders | Score drop: on-time orders only |
|---|---|---|
| Payment approved | 0.05 | 0.05 |
| Seller dispatch | 0.27 | 0.16 |
| Carrier transit | 0.36 | 0.15 |

Once late orders are removed, the drop for slow dispatch and slow transit shrinks by more than half. **A slow stage doesn't upset customers much in itself. What upsets them is the order arriving late.**

### What causes late deliveries?

| Stage | % of late orders that missed this target | % of all delivered orders | Over-represented in late orders by |
|---|---|---|---|
| Carrier transit (> 7 days) | 91.4% | 51.9% | 1.8x |
| Seller dispatch (> 3 days) | 51.1% | 31.9% | 1.6x |
| Payment approval (> 24 h) | 21.0% | 17.5% | 1.2x |

**Slow carrier transit appears in 9 of 10 late orders**, and slow seller dispatch in half of them. These are the root causes of the moment of truth.

### Pain point ranking

Stars lost = number of reviews affected × stars lost per review. The stage rows use the on-time-only drop, so lateness isn't counted twice.

| Rank | Pain point | Stage | Reviews affected | Score drop | Stars lost | Type |
|---|---|---|---|---|---|---|
| 1 | **Order arrives after the promised date** | Delivered | 6,381 | 2.02 | 12,882 | **Moment of truth** |
| 2 | Order never arrives | Shipped / delivered | 2,841 | 2.41 | 6,847 | Major pain point |
| 3 | Slow carrier transit | In transit | 43,833 | 0.15 | 6,433 | Root cause of lateness |
| 4 | Slow seller dispatch | Approved → shipped | 26,850 | 0.16 | 4,404 | Root cause of lateness |
| 5 | Slow payment approval | Payment approved | 15,425 | 0.05 | 761 | Not a pain point |

### The moment of truth

**The moment of truth is the delivery date compared with the promised date.** One late delivery costs about 2 stars, and it's the biggest single cause of lost satisfaction in the journey. Customers don't mind a long wait as long as the order arrives when promised. When it misses the promise, slow transit (91% of late orders) and slow dispatch (51%) are almost always behind it.

### Answer to the business question

> **Which stage of the journey makes customers unhappy?**
> The **delivery** stage, when the order misses its promised date or never arrives. Earlier stages matter mainly because delays there, especially with the carrier, push deliveries past the promise.

## Limitations

- **Only the post-purchase journey.** There's no data on browsing, the cart or checkout before purchase, or on returns, customer service and repeat purchase after delivery. The "Order placed" emotion on the map is an assumption.
- **The review score is the only measure of feeling.** It's given once, at the end, so it can't show how emotion changes stage by stage. Stage emotions are inferred from how the score changes with each stage's outcome.
- **The analysis shows association, not proof of cause.** Late orders score lower, but other factors (product type, region, seller) may also play a part. Project 06 tests this with regression.
- **Targets are assumptions.** The 24 h, 3-day, 7-day and 14-day targets are my own choices of reasonable service levels. They're editable in the workbook.
- **Data quality.** 1,350 orders with impossible dispatch times and 23 with impossible transit times were excluded from those KPIs. Months with too few orders were excluded from trends.

## How this map would change with a different business question

A journey map is built for one question. The rows (action, touchpoint, thinking, KPI, emotion, pain point, opportunity) are a standard template and mostly stay the same. The question decides everything else:

> **Question → customer → scope → stages → which data fills each row**

| Business question | Customer | Stages | What changes in the rows |
|---|---|---|---|
| **Which stage makes customers unhappy?** (this project) | Any shopper | Order placed → payment approved → shipped → delivered → feedback | KPIs measure stage speed and the delivery promise; emotion comes from the review score |
| **Why don't customers buy again?** | Any shopper | The same 5 stages **plus "Buy again"**: the scope gets longer | A new KPI: only **3.1%** of Olist customers (2,997 of 96,096) ever place a second order. Pain points become what stops a second purchase |
| **Do customers far from São Paulo have a worse experience?** | **Two segments:** south-east vs north of Brazil | The same 5 stages | One map per segment, or side-by-side columns. KPIs are split by region, and the pain points may differ |
| **Why do sellers stop selling on Olist?** | **The seller**, not the shopper | New: sign up → list products → receive orders → ship → get paid | Every row changes. Touchpoints become the seller dashboard, shipping labels and payouts |
| **Where do shoppers drop off before buying?** | Any shopper | New: discover → browse → add to cart → checkout | **This dataset can't answer it.** It has no browsing or cart data, so website analytics would be needed |

**What this shows:**
- **Stages change when the customer or the scope changes.** Rows usually stay the same, but can be added when the question needs them. For example, a **service blueprint** adds rows for the internal staff and system actions behind each stage, which is useful when the goal is fixing internal processes.
- **The content of every row changes**, because each question looks for a different kind of pain.
- **Check the data before building the map.** A question the data can't answer needs new data, not a guessed map. That's why this project's scope ends at "feedback given": it's where the data ends.
