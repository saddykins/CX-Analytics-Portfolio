# Why Are Olist Orders Late? 🚚

**Short answer:** it's not *what* you buy. It's *where* it's going and *when*.

- 📍 **Where:** orders to the Northeast and Rio are late about **twice as often** as average
- 🛣️ **How far:** shipping between states? Almost **2× more likely** to be late
- 📅 **When:** Black Friday and Feb–Mar 2018 = traffic jam. **22% of orders, 48% of late ones**
- 📦 **What:** product type barely matters
- 🏪 **Who:** no "bad apple" sellers. Big sellers are late about as often as everyone else

**Data:** [Olist Brazilian E-Commerce](https://www.kaggle.com/olistbr/brazilian-ecommerce) · 96,470 delivered orders · 2016–2018
**Tool:** Excel · **Skill:** Root cause analysis

---

## Why this project? 🤔

- [Project 01](../01_customer_journey_mapping/README.md) found the villain: **late delivery** costs about **2 stars** per review
- It also found slow shipping was behind **9 in 10** late orders
- But "slow shipping" is a symptom, not a cause
- So this project asks: **slow for whom, and why?**

**"Late" means:** it arrived after the date promised at checkout. Simple.
**How many?** 6,534 of 96,470 orders. That's **6.8%**, our baseline.

---

## How I cracked it 🕵️

1. **Lined up 5 suspects:** where, how far, when, what, who
2. **Checked each one's late rate:** is a group late way more often than 6.8%? Then that suspect is guilty
3. **Checked the sellers:** do a few bad sellers cause most of the mess?

---

## The verdict ⚖️

| Suspect | The evidence | Guilty? |
|---|---|---|
| 📍 **Where the customer lives** | Northeast **12.7%** late · Rio **12.1%** · São Paulo just 4.5%. Rio alone = **23% of all late orders** | ✅ Yes |
| 🛣️ **Distance** | Seller in another state: **8.0%** late · same state: 4.5%. Cross-state orders = **76% of late orders** | ✅ Yes |
| 📅 **Timing** | Mar 2018: **19.0%** · Feb 2018: **14.1%** · Nov 2017 (Black Friday): **12.4%** | ✅ Yes |
| 📦 **What was bought** | Most categories: 4–8%. Heavy stuff (15 kg+) hits 10%, but it's only 3% of late orders | ❌ Barely |
| 🏪 **Who sold it** | Biggest 10% of sellers: **68%** of orders, **69%** of late orders. Late follows volume, not bad sellers | ❌ No |

### Late rate by region 🗺️

| Region | Orders | Late | Late rate |
|---|---|---|---|
| Northeast | 9,044 | 1,150 | **12.7%** 🔴 |
| North | 1,796 | 154 | 8.6% |
| Center-West | 5,624 | 367 | 6.5% |
| Southeast | 66,193 | 4,048 | 6.1% |
| South | 13,813 | 815 | 5.9% |
| **All orders** | **96,470** | **6,534** | **6.8%** |

👀 **Plot twist:** the Southeast looks fine overall, but inside it, **Rio is late almost 3× as often as São Paulo**, and it's right next door.

---

## What Olist should do 🛠️

1. **Promise realistic dates by route.** Far-away places get a later (but honest) date. Customers don't mind waiting. They mind broken promises (Project 01)
2. **Plan for the rush.** Extra carrier capacity and a buffer on promised dates around Black Friday. Also: find out what blew up in Feb–Mar 2018
3. **Check the carriers, starting with Rio.** It's next door to São Paulo yet late as often as the Northeast. Something's off

---

## Fine print 📎

- **One product per order.** For orders with several items (10%), I used the first item's product and seller
- **The data shows *what*, not always *why*.** Why Rio? Why March 2018? Carrier issues, strikes? Ask the operations team
- **Suspects overlap.** Most Northeast orders also cross state lines. Linked, not proven cause and effect

---

## Files 📂

- **[friction_analysis.xlsx](friction_analysis.xlsx):** everything, as live formulas
  - **Causes:** late rate by region, state, distance, month, weight, category and seller group
  - **Sellers:** every seller's orders and late orders, biggest first
  - **Data:** all 96,470 orders (customer and seller state, category, weight, month, late flag, review score)
