# Manual Review Cases — Part 2 RFM Segmentation

These are 10 customer IDs where the segment assignment is not fully straightforward.  
Each case has conflicting signals, so a strict rule-based segmentation may miss the real business situation.

---

## How These Cases Were Selected

Customers were flagged for manual review if they had:
- a middle-band RFM score,
- at least one conflicting behaviour signal,
- or a case where the assigned segment and the observed churn outcome do not line up neatly.

This helps identify customers who may need a more careful retention decision instead of a one-size-fits-all action.

---

## Case 1

**Customer ID:** `CUST0005`  
**Assigned Segment:** **Discount-Sensitive**  
**Conflicting Signal:** Very strong browsing activity with 18 sessions in the last 30 days, but average discount usage is 44.3%.

**Situation:** This customer is clearly engaged and still visiting frequently, which is a healthy sign. However, the customer seems highly dependent on discounts, so frequent purchases may be driven more by offers than by genuine brand loyalty.

**Recommended action:** Do not offer another deep discount immediately. Try moving this customer toward loyalty points, bundle value, or a limited member-only perk to reduce discount dependence while keeping engagement high.

---

## Case 2

**Customer ID:** `CUST0026`  
**Assigned Segment:** **Others**  
**Conflicting Signal:** Fairly high monetary value (3561.39) and 3 purchases, but recency is 72 days and return rate is 33.3%.

**Situation:** This customer has spent a solid amount and ordered multiple times, so they are not low-value. At the same time, the high return rate suggests possible product mismatch, dissatisfaction, or experimentation that is not converting into stable loyalty.

**Recommended action:** Treat this as a product-fit review case. Instead of a generic retention offer, send a personalized recommendation based on prior purchase category and ask for lightweight feedback.

---

## Case 3

**Customer ID:** `CUST0032`  
**Assigned Segment:** **Discount-Sensitive**  
**Conflicting Signal:** Good monetary value (1948.75), strong RFM score of 10, and moderate sessions, but average discount usage is 36.7%.

**Situation:** This customer is active enough to look retainable, but the pattern suggests purchases are happening mainly when promotions are available. That makes the relationship fragile if discounts are reduced suddenly.

**Recommended action:** Keep this customer in a controlled-value strategy. Offer points, tier benefits, or a small add-on gift instead of repeating flat discounting.

---

## Case 4

**Customer ID:** `CUST0036`  
**Assigned Segment:** **Discount-Sensitive**  
**Conflicting Signal:** Churn label is 1 even though recency is only 27 days and the customer has 10 sessions in the last 30 days.

**Situation:** On the surface, this customer looks active because they are recent and still browsing. But the actual churn outcome shows that these engagement signals were misleading, which makes this a classic borderline case.

**Recommended action:** This customer should have been targeted earlier with a more conversion-focused message. For similar future cases, use browsing activity together with purchase intent signals instead of treating sessions alone as healthy engagement.

---

## Case 5

**Customer ID:** `CUST0044`  
**Assigned Segment:** **Discount-Sensitive**  
**Conflicting Signal:** Reasonable monetary value (2724.09) and 3 purchases, but zero sessions in the last 30 days and average discount usage is 38.7%.

**Situation:** This customer has bought before, but current digital engagement is missing. That suggests they may only return when a discount offer appears rather than because they are actively considering the brand.

**Recommended action:** Use a low-cost reactivation message with a product reminder or bundle value message. Avoid spending too much on this customer unless they show fresh engagement.

---

## Case 6

**Customer ID:** `CUST0052`  
**Assigned Segment:** **Others**  
**Conflicting Signal:** RFM score is 10 and monetary value is solid (2807.14), but churn label is 1 and return rate is 33.3%.

**Situation:** This is a strong example of why pure RFM segmentation has limits. The customer looks decent from an RFM perspective, but the high return rate suggests dissatisfaction that likely contributed to churn.

**Recommended action:** For similar customers, return behaviour should be treated as a stronger warning signal. This case should be flagged for product-fit intervention rather than standard promotional retention.

---

## Case 7

**Customer ID:** `CUST0066`  
**Assigned Segment:** **Loyal Customers**  
**Conflicting Signal:** High spend (4598.95), 5 orders, and recency of 32 days, but churn label is 1.

**Situation:** This customer looked like a stable loyal buyer at snapshot time, which makes the churn outcome surprising. This is likely a false-negative type of case where something outside basic RFM signals changed suddenly, such as a bad service event, competitor switch, or unresolved issue.

**Recommended action:** For customers like this, combine loyalty status with recent support or session-drop monitoring. A high-value customer who stops progressing should trigger proactive outreach before they fully churn.

---

## Case 8

**Customer ID:** `CUST0090`  
**Assigned Segment:** **Discount-Sensitive**  
**Conflicting Signal:** Platinum loyalty tier but zero sessions in the last 30 days and recency of 80 days.

**Situation:** The Platinum tier suggests historically strong brand value, but current engagement is weak. This is exactly the kind of customer where past loyalty may hide present disengagement.

**Recommended action:** Treat this as a VIP recovery case. A loyalty-exclusive message or early-access benefit would fit better than a generic win-back discount.

---

## Case 9

**Customer ID:** `CUST0101`  
**Assigned Segment:** **Loyal Customers**  
**Conflicting Signal:** 5 orders and strong monetary value (3514.87), but recency is 108 days and churn label is 1.

**Situation:** This customer has a strong purchase history, but the long recency shows they were already drifting before churn became visible. The assigned segment is understandable historically, but operationally this customer was already moving toward At-Risk.

**Recommended action:** This customer should be treated as a save-priority case rather than standard loyal maintenance. Add a rule so high-frequency customers with recency above 90 days are reviewed separately.

---

## Case 10

**Customer ID:** `CUST0109`  
**Assigned Segment:** **Loyal Customers**  
**Conflicting Signal:** Excellent monetary value (3837.05), 5 purchases, and recency of 92 days, but only 1 session in the last 30 days.

**Situation:** The purchase history is strong, but current digital engagement is almost gone. This could mean the customer is silently drifting and may soon become At-Risk even though the loyalty-looking history is still strong.

**Recommended action:** Send a personalized re-engagement message tied to past purchase category. This customer should be monitored closely because they may be in the early stage of churn.

---

## Summary

These 10 cases show where rule-based segmentation can become too rigid:

- high-value customers can still churn,
- loyalty tiers can hide disengagement,
- return rate can reveal hidden dissatisfaction,
- and web sessions alone do not always mean healthy intent.

The manual review step is useful because it catches cases where simple segment labels do not fully reflect the customer’s actual risk or value.