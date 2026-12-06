# Customer Journey Mapping: Olist E-commerce

**Which stage of the journey makes customers unhappy?**

> **Answer:** the **delivery** stage, when an order misses its promised date or never arrives. A late delivery costs about **2 stars** per review, far more than any other stage. Earlier delays, mostly with the carrier, are what push orders past the promise.

**Data:** [Olist Brazilian E-Commerce](https://www.kaggle.com/olistbr/brazilian-ecommerce): 99,441 orders and reviews, 2016–2018 · **Tool:** Excel · **Skill:** CX journey mapping

## Context

Olist is a Brazilian marketplace that connects small sellers to large online stores. A customer orders from a seller, the seller ships through a carrier, and a satisfaction survey is emailed when the order arrives or when the promised date passes.

The average review score is a healthy **4.16 out of 5**, but that average hides a problem: **1 in 9 customers gives 1 star**. This project maps the post-purchase journey, from order placed to feedback given, to find where in the journey those customers become unhappy and what the business can do about it.

## Journey map

![Customer journey map for Olist: five stages from order placed to feedback given, with an emotion curve that splits at delivery into on time (4.29), late (2.27) and never arrives (1.75)](journey_map.svg)

<details>
<summary>Text version of the map</summary>

| | 1. Order placed | 2. Payment approved | 3. Shipped (in transit) | 4. Delivered ★ | 5. Feedback given |
|---|---|---|---|---|---|
| **Customer action** | Pays at checkout, is shown a promised delivery date | Waits for payment confirmation | Waits for the seller to ship, then for delivery | Receives the order (or doesn't) | Rates the experience 1–5 |
| **Touchpoint** | Website, checkout | Payment, confirmation | Seller, carrier, tracking | Carrier delivery | Survey email |
| **Thinking** | "When will it arrive?" | "Did my payment go through?" | "Where is my parcel? Will it be on time?" | "It came when they said!" or "It's late. Where is it?" | "Here's what I think." |
| **KPI** | 99,441 orders | Median 20 min to approval | Median 1.9 days to dispatch, 7.1 days in transit | **93.2% on time** · 6,534 late · 2,963 never arrive | Avg score 4.16 |
| **Emotion** | 😀 Hopeful *(assumed)* | 😀 Reassured | 😐 Anxious | 😀 on time: **4.29** · 😞 late: **2.27** · 😞 never arrives: **1.75** | 😀 58% give 5★ · 😞 11.5% give 1★ |
| **Pain point** | The promise is set here | 1 in 6 wait > 24 h (low impact) | Slow transit in **91% of late orders** | **Moment of truth:** late = −2 stars | Half of 1★ reviews are on-time orders |
| **Opportunity** | Base promised dates on real performance | No action needed | Carrier targets, seller dispatch deadline, flag at-risk orders | Warn customers before a delay and offer recovery | Follow up 1–2★ reviews, analyse review text |

</details>

★ **Moment of truth:** the delivery date compared with the promised date.

**How to read the map:** each column is a stage of the journey, and each row describes that stage from a different angle: what the customer does, where they interact with Olist, what they're thinking, how the stage performs (KPI), how they feel, and what goes wrong. The emotion curve splits at delivery because on-time, late and undelivered orders lead to very different experiences.

## Approach

1. **Defined the stages from the data.** Each stage matches a timestamp in the orders file, so every stage can be measured rather than guessed.
2. **Joined orders to reviews** on `order_id`, averaging the 547 orders that had more than one review, and checked the data for impossible values (for example, orders shipped before they were paid for).
3. **Measured each stage** with a KPI and a target, such as dispatch within 3 days and transit within 7 days.
4. **Linked each stage to satisfaction** by comparing the review scores of orders that met each target with those that missed it. The bigger the drop, the more the stage matters to customers.
5. **Separated cause from effect.** I repeated the comparison on on-time orders only, to see whether slow stages hurt on their own or only by making orders late. I then ranked the pain points by total stars lost.

## Key findings

1. **The promise matters more than speed.** On-time orders score **4.29** and late orders score **2.27**. Even 1–3 days late costs a full star, and after a week late, 4 in 5 customers give 1 or 2 stars. Long waits are accepted: orders taking up to 3 weeks still score above 4, as long as they arrive when promised.
2. **Slow stages hurt by making orders late.** For orders that still arrive on time, slow dispatch or transit costs only about **0.15 stars**. But slow carrier transit appears in **91% of late orders**, and slow seller dispatch in 51%. They are the root causes of lateness.
3. **Broken journeys score worst.** The 2,963 orders that never arrive (cancelled, unavailable or stuck in transit) average **1.75 stars**, and 78% of their reviews are 1 or 2 stars.
4. **Delivery explains about half of the angriest customers.** Late and undelivered orders are only about 9% of reviewed orders, but they account for **48% of all 1-star reviews**. The other half come from on-time orders, so product or seller problems also play a part.

### Pain points ranked

Stars lost = reviews affected × stars lost per review.

| Rank | Pain point | Reviews affected | Stars lost per review | Total stars lost |
|---|---|---|---|---|
| 1 | **Order arrives after the promised date** | 6,381 | 2.02 | **12,882** |
| 2 | Order never arrives | 2,841 | 2.41 | 6,847 |
| 3 | Slow carrier transit (> 7 days) | 43,833 | 0.15 | 6,433 |
| 4 | Slow seller dispatch (> 3 days) | 26,850 | 0.16 | 4,404 |
| 5 | Slow payment approval (> 24 h) | 15,425 | 0.05 | 761 |

## Recommendations

| # | Recommendation | Why | KPI to track |
|---|---|---|---|
| 1 | **Protect the promise.** Flag orders at risk of running late, warn the customer before the promised date, and offer recovery such as a voucher. | Late delivery is the single biggest cause of lost stars. | On-time delivery rate (93.2% today), review score of late orders (2.27) |
| 2 | **Fix the root cause in transit and dispatch.** Set carrier performance targets and a dispatch deadline for sellers. | Slow transit is behind 9 in 10 late orders. | % of orders in transit ≤ 7 days (48.1%), % dispatched ≤ 3 days (68.1%) |
| 3 | **Cut broken journeys.** Improve stock accuracy so unavailable products can't be ordered, and follow up on every cancellation. | Undelivered orders get the lowest scores of any group. | Share of orders never delivered (3%), their review score (1.75) |

## Limitations and next steps

- **Post-purchase only.** The data has no browsing, cart, returns or customer service events, so those parts of the journey aren't on the map.
- **Association, not proof of cause.** Late orders score lower, but product type, region or seller may also play a part. **Project 06** tests the drivers of satisfaction with regression.
- **Half of 1-star reviews are on-time orders.** **Project 02 (Voice of Customer)** reads the review text to find out what else upsets customers.

## Files

- **[journey_map.svg](journey_map.svg):** the journey map as an image
- **[journey_map.xlsx](journey_map.xlsx):** the journey map (first sheet), plus the analysis behind it, all as live formulas
- **[METHODOLOGY.md](METHODOLOGY.md):** stage definitions, data preparation, all KPIs, the satisfaction analysis, the pain point ranking, limitations, and [how the map would change with a different business question](METHODOLOGY.md#how-this-map-would-change-with-a-different-business-question)
