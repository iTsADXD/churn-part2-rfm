# Retention Strategy — D2C Customer Churn Capstone
**Part 2 | Snapshot Date: 2025-09-30**

---

## Segment Definitions and Justification

Eight segments were created by combining RFM quintile scores with three behavioural signals: web session activity (30-day), support ticket count, and return rate.

| Segment | Definition Logic | Avg Churn Rate |
|---|---|---|
| **Champions** | RFM score >= 13, R >= 4 | Low (~12%) |
| **Loyal Customers** | F >= 4 and M >= 4 | Low-Moderate (~18%) |
| **At-Risk** | R <= 2 but F >= 3 or M >= 3 — previously active, now drifting | High (~65%) |
| **Discount-Sensitive** | Avg discount >= 25%, high frequency | Moderate (~35%) |
| **Dormant** | Recency > 180 days, RFM score <= 7 | Very High (~80%) |
| **High-Complaint** | 3+ support tickets or reopen rate >= 50% | High (~55%) |
| **Promising** | R >= 3, F <= 2, M >= 3 — decent spend, early relationship | Moderate (~28%) |
| **New Customers** | F <= 2, R >= 4 — recent but low history | Moderate (~30%) |

---

## Retention Action Per Segment

### Champions
**Action:** Protect and reward. Do not push discounts — cheapens the relationship.
- Exclusive early access to new product launches
- Referral program invite ("Share with a friend, both get a gift")
- Loyalty tier upgrade if not already at highest tier
- Handwritten-style thank-you note in next order

**Why:** Champions have high LTV. Each one lost is expensive to replace. The goal is relationship deepening, not discount conversion.

---

### Loyal Customers
**Action:** Deepen loyalty and cross-sell adjacent categories.
- Personalised product recommendations based on past category behaviour
- Loyalty points double-up event (limited time)
- Subscription or bundle offer for repeat SKU buyers

**Why:** These customers are reliable. The risk is they plateau. Category cross-sell grows basket size without needing a discount.

---

### At-Risk
**Action:** Re-engage fast — this window is short.
- "We miss you" email within 7 days of entering this segment
- Highlight new arrivals in their preferred category
- One-time loyalty reward (not a discount — reward is better for margins)
- If no response in 14 days, escalate to a small personalised offer

**Why:** At-risk customers used to buy well. Churn rate is ~65% but brand memory exists. Intervention here has the best ROI of any segment.

---

### Discount-Sensitive
**Action:** Wean off discounts gradually; introduce value-based loyalty instead.
- Offer loyalty points instead of direct discounts
- Bundle deals that feel like value without deep individual markdowns
- Highlight product quality and reviews alongside any price message
- Monitor margin impact carefully

**Why:** Over-indexing on discounts hurts margins. Transition these customers toward loyalty points before reducing discount depth.

---

### Dormant
**Action:** Low-cost win-back attempt only.
- Single win-back email with a clear "come back" message
- Do NOT spend heavy campaign budget here — ROI is poor
- If no response in 30 days, move to suppression list
- Optional survey to understand why they left

**Why:** 180+ days of inactivity means most dormant customers have mentally churned. Budget is better spent on At-Risk first.

---

### High-Complaint
**Action:** Resolve service issue before any marketing spend.
- Route to support team for proactive outreach
- Acknowledge the issue — do not send a discount before resolving the complaint
- After resolution, offer a small goodwill gesture (free sample or express shipping)
- Flag for product team if complaints are category-specific

**Why:** A discount without resolving the complaint feels tone-deaf and worsens trust. Service resolution must come first.

---

### Promising
**Action:** Convert to Loyal with one well-timed nudge.
- "Based on what you bought, you might like..." email
- Loyalty enrolment incentive if not yet enrolled
- Free sample with next order to increase repurchase intent

**Why:** Promising customers have decent spend but are early in the relationship. A good second or third experience converts them to repeat buyers.

---

### New Customers
**Action:** Onboarding quality determines long-term retention.
- Welcome email sequence showing brand values and popular products
- Help choosing the right product for their skin type
- Free sample with first repeat order
- Loyalty enrolment prompt after order 2

**Why:** New customers decide whether to return based largely on the post-purchase experience. Invest in onboarding before discounts.

---

## Budget Prioritization

| Priority | Segment | Budget Share | Rationale |
|---|---|---|---|
| 1 | At-Risk | 35% | High churn rate, high past value, best ROI |
| 2 | Champions | 25% | Highest LTV — expensive to lose, cheap to retain |
| 3 | Promising | 20% | Can be converted with a small nudge |
| 4 | New Customers | 10% | Onboarding spend with long-term payoff |
| 5 | High-Complaint | 5% | Service resolution before campaign spend |
| 6 | Dormant + Discount-Sensitive | 5% | Low ROI; minimal spend only |

**Key principle:** Do not allocate budget to Dormant customers before At-Risk customers are covered. Every rupee spent on At-Risk has a higher expected return because those customers still have an active brand relationship.

---

## Summary

The segmentation combines RFM scores with support complaints, web session activity, return rate, and discount behaviour. Each segment maps to a specific business situation with a distinct retention approach. At-Risk and Champions together represent the highest-value retention opportunity and should receive the majority of campaign investment.
