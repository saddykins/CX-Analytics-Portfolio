# Customer Journey Mapping: Olist E-commerce

**Which stage of the journey makes customers unhappy?**

> **Answer:** the **delivery** stage, when an order misses its promised date or never arrives. A late delivery costs about **2 stars** per review, far more than any other stage. Earlier delays, mostly with the carrier, are what push orders past the promise.

**Data:** [Olist Brazilian E-Commerce](https://www.kaggle.com/olistbr/brazilian-ecommerce): 99,441 orders and reviews, 2016–2018 · **Tool:** Excel · **Skill:** CX journey mapping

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

## Key findings

1. **The promise matters more than speed.** On-time orders score **4.29** and late orders score **2.27**. Customers accept waits of up to 3 weeks, as long as the order arrives when promised.
2. **Slow stages hurt by making orders late.** For orders that still arrive on time, slow dispatch or transit costs only about **0.15 stars**. But slow transit appears in **91% of late orders**.
3. **Broken journeys score worst.** The 2,963 orders that never arrive average **1.75 stars**, and 78% of their reviews are 1 or 2 stars.

## Recommendations

1. **Protect the promise.** Warn customers before an order runs late and offer recovery, for example a voucher.
2. **Fix the root cause in transit and dispatch.** Set carrier performance targets and a dispatch deadline for sellers.
3. **Cut broken journeys.** Improve stock accuracy and follow up on cancellations.

## Files

- **[journey_map.svg](journey_map.svg):** the journey map as an image
- **[journey_map.xlsx](journey_map.xlsx):** the journey map (first sheet), plus the analysis behind it, all as live formulas
- **[METHODOLOGY.md](METHODOLOGY.md):** stage definitions, data preparation, all KPIs, the satisfaction analysis, the pain point ranking, limitations, and [how the map would change with a different business question](METHODOLOGY.md#how-this-map-would-change-with-a-different-business-question)
