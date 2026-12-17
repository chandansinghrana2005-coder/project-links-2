# FNP Sales Analysis Dashboard

**An interactive Excel dashboard analysing revenue, delivery performance and customer behaviour for a gifting business.**

---

## Executive Summary

This project is an interactive Excel dashboard built for an FNP-style gifting business. It turns **126 customer orders** into a clear view of revenue, delivery performance and customer behaviour. Slicers for **Order Date**, **Delivery Date** and **Occasion** filter every chart at once, so stakeholders can see which products, occasions, cities and time periods drive the business.

---

## Headline KPIs

- **Total Orders:** 126. This is the size of the analysed order base.
- **Total Revenue:** ₹5,86,176. This is total sales across the period.
- **Avg. Order-Delivery Time:** 5.53 days. This is the typical fulfilment speed.
- **Avg. Customer Spending:** ₹4,652 (₹5,86,176 ÷ 126). This is the average order value.

An average order value of about ₹4,650 points to a mid-to-premium gifting basket rather than low-ticket impulse purchases.

---

## Dashboard Components

- **Revenue by Occasions:** compares revenue across Anniversary, Birthday, Diwali, Holi, Raksha Bandhan and Valentine's Day.
- **Revenue by Category:** compares Colors, Mugs, Raksha Bandhan, Soft Toys and Sweets.
- **Revenue by Hour (Order Time):** shows when customers place orders during the day.
- **Revenue by Months:** shows the seasonal trend from January to December.
- **Top 5 Products by Revenue:** lists the best-selling SKUs.
- **Top 10 Cities by Orders:** shows the geographic spread of demand.
- **Slicers:** Order Date, Delivery Date and Occasion.

---

## Key Findings

### Product and Category Performance
- **Soft Toys** is the clear revenue leader at roughly ₹2.9L, about half of all revenue.
- **Sweets** (~₹1.2L) and **Colors** (~₹1.05L) follow. **Raksha Bandhan** items (~₹0.6L) and **Mugs** (~₹0.1L) contribute little.
- The **top 5 products** generate roughly ₹4.5L, about 75-80% of revenue. Magnam Set leads (~₹1.2L), followed by Exercitationem Pack, Expedita Gift, Nihil Box and Fugit Set. Revenue is concentrated in a handful of SKUs.

### Occasion Performance
- **Anniversary** and **Raksha Bandhan** are the strongest occasions, followed by **Holi** and the generic "All Occasions" tag.
- **Birthday**, **Valentine's Day** and **Diwali** rank lowest in revenue.
- The business is festival- and event-driven rather than dependent on one season.

### Seasonality (Monthly)
- **February** is the peak month (~₹80K), consistent with Valentine's Day and Anniversary demand.
- **April** is the trough (~₹29K), followed by a recovery in May and June (~₹63K).
- A mid-year dip in July-August is followed by steady revenue of about ₹40-45K through autumn, then a strong **December** (~₹64K).

### Customer Ordering Behaviour (Hourly)
- Order revenue peaks in the early hours (around hours 3-5, ~₹50K), with another cluster in the late evening (hours 20-22).
- Midday (around hours 12-13) is the weakest window (~₹10K).
- Customers appear to plan gifts at night or ahead of time, which matters for campaign timing and delivery promises.

### Geography
- Orders are widely spread across cities. **Kavali** leads with 7 orders, followed by **Machilipatnam** (5). Most other top-10 cities have 3-4 orders each.
- The top 10 cities account for only about a third of orders (~41 of 126), so demand is fragmented across many Tier-2 and Tier-3 cities rather than concentrated in metros.

---

## Strategic Insights

1. **Revenue concentration risk.** Soft Toys and a few hero products carry the business, so stock-outs or competitor moves in these lines would hit revenue disproportionately.
2. **Event-led demand.** Peaks around Valentine's Day, Anniversary, Raksha Bandhan, Holi and December show strong occasion-driven buying. Marketing and inventory should be planned around these events.
3. **Tier-2/3 opportunity.** Strong order counts from cities like Kavali, Machilipatnam and Kota show demand beyond the metros.
4. **Delivery speed is a lever.** At 5.53 days on average, delivery is slow for gifting, where date-specific delivery matters. Faster or guaranteed-date fulfilment could improve satisfaction and repeat purchases.

---

## Recommendations

- **Double down on hero products.** Keep Soft Toys, Sweets and the top 5 SKUs well stocked ahead of peak occasions, and use them for bundles and upsells.
- **Fix weak categories.** Review pricing, visibility or range for Mugs and Raksha Bandhan items, or bundle them with higher-performing products.
- **Plan an occasion calendar.** Start campaigns 3-4 weeks before Valentine's Day, Raksha Bandhan, Holi and Diwali. Run low-season promotions in April and July-August to lift the troughs.
- **Time marketing to behaviour.** Schedule ads, push notifications and flash offers around the late-night and early-morning order peaks, and use the midday lull for discounts.
- **Invest in Tier-2/3 logistics.** Partner with local fulfilment points in high-order cities to bring delivery time below 5.53 days.
- **Raise average order value.** Offer combo gifts, add-ons (sweets with toys, for example) and free-delivery thresholds above ₹4,652.

---

## Data Quality Notes

- **Occasion chart scale:** its bars add up to far more than the ₹5.86L total revenue, while the Category and Month charts reconcile with it. Check the pivot's value field, filters and axis scaling.
- **"All Occasions" tag:** it appears as an occasion in its own right. It is probably a catch-all, and splitting it out would sharpen the occasion analysis.
- **Early-morning order peak:** confirm that the Order Time field uses the correct time zone and format, because a 3-5 AM peak could be a data artefact.
- **Date slicers:** order dates fall in 2023 and delivery dates in 2024. Confirm the analysis window so monthly trends are not misread.
- **Delivery-time unit:** label the 5.53 figure as "days" on the dashboard.

---

## Tools Used

- Microsoft Excel (PivotTables, PivotCharts, Slicers)
- Data cleaning and KPI calculations
- Dashboard design and visualisation

---

## Conclusion

The dashboard shows a gifting business with a strong hero-product core, clear occasion-driven seasonality and a geographically broad customer base. The biggest opportunities are diversifying beyond the top products, smoothing the low-season dips, improving delivery speed and targeting Tier-2/3 cities. Once the data caveats above are resolved, it can support inventory planning, campaign timing and logistics decisions.
