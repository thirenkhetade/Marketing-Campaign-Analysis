# Marketing Campaign Analysis

An end-to-end marketing analytics project developed using a Novacart business case to evaluate campaign performance, customer behavior, channel effectiveness, and marketing budget allocation.

The project converts marketing data into actionable business insights and recommendations to help management make better marketing decisions.

---

## 📌 Business Problem

Novacart runs marketing campaigns across multiple channels such as Google, Facebook, Instagram, Email, Influencer, and YouTube.

However, the company faces several business challenges:

- Difficulty identifying high- and low-performing campaigns.
- Different campaigns generate different levels of return.
- Different customer groups respond differently to marketing channels.
- Lack of clarity about the best channel for each customer segment.
- Marketing budget may not be aligned with channel performance.
- Different customer groups require different marketing strategies.

### Business Objective

The objective of this project is to answer:

> **Which campaign should be scaled, which customers should be targeted, which channel should be used, and where should marketing investment be optimized?**

---

# 🎯 Business Questions

The analysis answers the following questions:

1. Which campaigns generate the highest and lowest ROAS?
2. Which campaigns need creative, conversion, or strategy optimization?
3. Which channels generate the strongest returns?
4. Which customer segment contributes the most customers and revenue?
5. Which acquisition channel works best for each customer segment?
6. Which channels appear under- or over-allocated under the performance-weighted framework?
7. Which campaigns should be scaled or maintained?
8. Which customer groups require retention, re-engagement, or promotional strategies?

---

# 📊 Analysis Performed

## 1. Campaign Performance Analysis

Campaigns were evaluated using:

- Impressions
- Clicks
- Leads
- Conversions
- Marketing Spend
- Revenue
- CTR
- Conversion Rate
- ROAS

The analysis identifies high-performing campaigns and campaigns that require optimization.

---

## 2. Channel Performance Analysis

The following marketing channels were compared:

- Google
- Facebook
- Instagram
- Email
- Influencer
- YouTube

Channels were evaluated using:

- Spend
- Revenue
- CTR
- Conversion Rate
- ROAS

---

## 3. Customer Segmentation Analysis

Customers were analyzed based on their purchasing behavior and value.

The identified segments were:

- Potential
- Discount Seeker
- At Risk
- High Value

---

## 4. Customer Segment × Channel Analysis

Customer segments were compared with acquisition channels to determine which channel generates the strongest conversion performance for each customer group.

---

## 5. Marketing Budget Analysis

Current channel allocation was compared with a performance-weighted budget scenario.

The framework uses:

- ROAS → 50%
- Conversion Rate → 30%
- CTR → 20%

This provides a performance-based scenario for evaluating potential budget allocation.

---

# 🔍 Key Findings

## Campaign Performance

### Highest Performing Campaign

**Monsoon Collection**

- ROAS: **94.49**

Other strong campaigns:

- Flash Sale → **90.40**
- Summer Sale → **89.10**
- VIP Customer Offer → **86.87**

### Lowest Performing Campaign

**Winter Collection**

- ROAS: **52.39**

This campaign requires further investigation before increasing investment.

---

# 📈 Channel Performance

| Channel | ROAS |
|---|---:|
| Google | **86.06** |
| Facebook | **80.67** |
| Email | **79.69** |
| Instagram | 70.62 |
| Influencer | 63.79 |
| YouTube | 62.59 |

### Key Finding

**Google generated the strongest overall return**, followed by Facebook and Email.

---

# 👥 Customer Segmentation

| Customer Segment | Customers | Revenue |
|---|---:|---:|
| Potential | **1,011** | **₹25.21M** |
| Discount Seeker | 816 | ₹19.25M |
| At Risk | 610 | ₹15.33M |
| High Value | 522 | ₹13.43M |

### Key Finding

**Potential customers are the largest customer segment and contribute the highest total revenue.**

---

# 🎯 Best Channel by Customer Segment

| Customer Segment | Best Channel | Conversion Rate |
|---|---|---:|
| Discount Seeker | Facebook | **14.62%** |
| High Value | Facebook | **13.88%** |
| At Risk | Facebook | **13.85%** |
| Potential | Google | **12.67%** |

### Key Finding

Different customer groups respond differently to acquisition channels.

- Potential → **Google**
- Discount Seeker → **Facebook**
- High Value → **Facebook**
- At Risk → **Facebook**

---

# 💰 Budget Allocation Analysis

| Channel | Current Share | Recommended Share |
|---|---:|---:|
| Google | 26.63% | **31.58%** |
| Facebook | 15.53% | **23.67%** |
| Email | 9.33% | **23.29%** |
| Instagram | 22.99% | **9.74%** |
| Influencer | 4.61% | **7.03%** |
| YouTube | 20.91% | **4.68%** |

### Interpretation

The performance-weighted framework suggests:

### Increase / Test

- Google
- Facebook
- Email
- Influencer

### Review / Optimize

- Instagram
- YouTube

> These percentages are performance-weighted scenarios and should be validated through controlled budget experiments before making large-scale changes.

---

# 💡 Business Recommendations

## Campaign Strategy

Scale campaigns with strong performance:

- Monsoon Collection
- Flash Sale
- Summer Sale
- VIP Customer Offer

Review weaker campaigns such as Winter Collection before increasing investment.

---

## Customer Strategy

### Potential

**Recommendation:** Personalized nurturing and conversion campaigns.

### Discount Seeker

**Recommendation:** Discounts, promotions, flash sales, and limited-time offers.

### At Risk

**Recommendation:** Re-engagement and win-back campaigns.

### High Value

**Recommendation:** VIP treatment, premium offers, and retention campaigns.

---

## Channel Strategy

Use channels according to customer behavior:

```text
Potential
    ↓
Google

Discount Seeker
    ↓
Facebook

High Value
    ↓
Facebook

At Risk
    ↓
Facebook
