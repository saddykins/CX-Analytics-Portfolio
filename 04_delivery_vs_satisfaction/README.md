# Does a Longer Wait Mean a Lower Score? ⏳⭐

**Short answer:** a little. But a **broken promise** hurts a lot.

- ⏳ **The wait:** longer delivery = lower score, but only a **moderate** link
- 🗓️ **The promise:** telling customers "3 weeks" upfront? **No effect at all**
- 📅 **The deadline:** early by 1 day or 15? Same happy customer. Late by 1–3 days? **−0.8 stars.** A week late? Down to about **2 stars**

**Data:** [Olist Brazilian E-Commerce](https://www.kaggle.com/olistbr/brazilian-ecommerce) · 95,824 delivered orders with a review · 2016–2018
**Tool:** Excel · **Skill:** Correlation

![Bar chart: average review score is about 4.3 for early orders and 4.0 on the promised day, then drops to 3.3 at 1–3 days late, 2.1 at 4–7 days late and 1.7 at 8+ days late](score_cliff.svg)

---

## Correlation in 10 seconds 🧠

**Correlation = do two things move together?** It's a number from −1 to +1:

| Number | Means | Example |
|---|---|---|
| **+1** | Perfect partners: one goes up, so does the other | 🍦 Ice cream sales and 🌡️ temperature |
| **0** | No link at all | 👟 Shoe size and 🧠 exam scores |
| **−1** | Perfect opposites: one goes up, the other goes down | ⏳ Wait time and ⭐ review score? *Let's find out* |

**How strong?** Ignore the minus sign: 0–0.1 none · 0.1–0.3 weak · 0.3–0.5 moderate · 0.5+ strong

---

## What I measured 📏

Three ways to measure "time" for every order, each compared with its review score:

1. ⏳ **Days to deliver:** how long the customer *actually* waited
2. 🗓️ **Days promised:** how long they were *told* to wait at checkout
3. 📅 **Days early or late:** arrival date minus promised date (minus = early)

---

## The results 📊

| Compared with review score | Correlation | Strength | In plain English |
|---|---|---|---|
| ⏳ Days to deliver | **−0.33** | 🟡 Moderate | Longer wait, lower score. Real, but not huge |
| 🗓️ Days promised | **−0.05** | ⚪ None | A long promise doesn't annoy anyone |
| 📅 Days early or late | **−0.27** | 🟢 Weak | Wait… only weak? 🤨 |

### 🤨 Hold on. Project 01 said late orders lose 2 stars. Why is this "weak"?

**Because correlation only measures straight lines, and customers don't think in straight lines.**

Split the orders at the promise date and look again:

| Orders | Correlation | What it means |
|---|---|---|
| ✅ **On time or early:** days early vs score | **−0.03** | Zero. Early is early. Nobody gives extra stars for *extra* early |
| ✅ **On time or early:** days waited vs score | **−0.13** | Weak. Keep the promise and a long wait barely matters |
| ❌ **Late:** days late vs score | **−0.15** | Weak too, because the damage happens on **day 1** |

👉 It's not a slope. **It's a cliff** (see the chart above). The number is small because the drop is *sudden*, not gradual.

### The cliff in numbers

| Arrived | Orders | Avg score | 1–2 star reviews |
|---|---|---|---|
| 15+ days early | 34,771 | 4.32 | 9.0% |
| 8–14 days early | 36,158 | 4.31 | 8.9% |
| 1–7 days early | 17,234 | 4.20 | 10.2% |
| On the day | 1,280 | 4.04 | 12.3% |
| **1–3 days late** | 1,852 | **3.29** 📉 | **32.2%** |
| 4–7 days late | 1,748 | 2.11 | 67.6% |
| 8–14 days late | 1,446 | 1.67 | 80.1% |
| 15+ days late | 1,335 | 1.73 | 78.2% |

---

## So what? 💡

1. **Promise long, deliver early.** A longer promise costs nothing (−0.05), and a missed one costs everything. Pad the estimate
2. **Day 1 late is the danger zone.** That's where the score falls off the cliff. Flag orders *before* they cross the line, and warn the customer
3. **Don't chase speed for its own sake.** Shaving days off an on-time delivery barely moves the score (−0.13). Spend the money on keeping promises instead

---

## Lessons for analysts 🎓

- **Always look at the shape, not just the number.** A weak correlation can hide a huge effect when the relationship is a cliff, not a line
- **Correlation ≠ causation.** Late orders score lower, but other things (product, seller, region) also play a part. Project 06 tests that with regression

---

## Fine print 📎

- **Orders with 2+ reviews** use the average score (e.g. 4.5)
- **Only delivered orders with a review** are included. Orders that never arrived can't be early or late
- **"Days early or late" compares dates only**, not times of day. Arriving at 9 pm on the promised day counts as on time

---

## Files 📂

- **[score_cliff.svg](score_cliff.svg):** the chart above
- **[delivery_vs_satisfaction.xlsx](delivery_vs_satisfaction.xlsx):** everything, as live formulas
  - **Correlation:** the 3 correlations, the split by promise kept vs broken, and a strength guide
  - **Shape:** average score by days early or late, and by total wait, with charts
  - **Data:** all 95,824 orders, with the 3 timing columns as formulas
