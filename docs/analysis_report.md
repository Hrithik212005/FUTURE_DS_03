# Marketing Funnel & Conversion Performance Analysis Report

## 1. Introduction

This project examines outbound marketing campaign performance using the Bank Marketing Dataset from the UCI Machine Learning Repository. The dataset represents direct marketing campaigns conducted by a Portuguese banking institution to promote term deposit subscriptions.

The primary goal of this analysis is to identify funnel drop-offs, evaluate campaign effectiveness across channels and customer segments, and uncover opportunities to improve lead-to-customer conversion performance.

## 2. Scope and Funnel Definition

The dataset begins at the campaign outreach stage and does not include website traffic or visitor-level activity. Therefore, the marketing funnel for this analysis was defined as follows:

  1 Campaign Contacts – Total customer outreach attempts
  2 Engaged Calls – Calls lasting at least 120 seconds
  3 High-Intent Calls – Calls lasting at least 300 seconds
  4 Conversions – Customers who subscribed to the term deposit

This structure provides a practical and measurable representation of funnel quality using the available campaign data.
## 3. Data Preparation

The analysis was conducted using the file bank-full.csv, containing 45,211 records and 17 attributes.
### Preparation steps
- Imported the dataset from bank+marketing.zip
- Standardized month ordering for chronological reporting
- Created a binary conversion indicator (converted)
- Generated derived funnel-stage variables:
    - engaged_120
    - high_intent_300
    - meaningful_60
- Created grouped analytical bands for:
    - Age
    - Account balance
    - Campaign intensity
- Exported a cleaned and analysis-ready dataset to:
  data/processed/bank_marketing_funnel_ready.csv

## 4. Key Performance Indicators

| KPI | Result |
|---|---:|
| Total contacts | 45,211 |
| Conversions | 5,289 |
| Overall conversion rate | 11.7% |
| Engaged leads (≥120 sec) | 31,303 |
| Engagement rate | 69.2% |
| High-intent leads (≥300 sec) | 12,329 |
| High-intent share | 27.3% |
| Engaged → High-intent conversion | 39.4% |
| High-intent → Conversion | 42.9% |

## 5. Funnel Analysis

The campaign funnel reveals noticeable drop-offs before final conversion. From 45,211 total contacts:

- 31,303 progressed to the engaged-call stage
- 12,329 advanced to the high-intent stage
- 5,289 successfully converted
### Key drop-offs
- Contacts → Engaged Leads: 30.8% decline
- Engaged Leads → High-Intent Calls: 60.6% decline
- High-Intent Calls → Conversions: 57.1% decline
### Interpretation
The analysis suggests that improving conversion efficiency and lead quality is more valuable than simply increasing outreach volume. Better engagement strategies can significantly improve funnel performance.
## 6. Channel Performance

The strongest scaled channel is **Cellular**.

| Channel | Contacts | Conversions | Conversion Rate |
|---|---:|---:|---:|
| Cellular | 29,285 | 4,369 | 14.9% |
| Telephone | 2,906 | 390 | 13.4% |
| Unknown | 13,020 | 530 | 4.1% |


### Interpretation
Cellular outreach achieves both strong scale and strong conversion quality. In contrast, unknown-channel records perform poorly, indicating possible issues with attribution accuracy or campaign execution quality.

## 7. Month Performance
Monthly campaign analysis shows that higher outreach volume does not always translate into stronger conversion outcomes.

- Highest campaign volume: May with 13,766 contacts
- Highest conversion rate: March with 52.0% conversion
### Interpretation
The performance gap in May highlights a volume-efficiency imbalance. Although outreach activity was highest, conversion effectiveness remained weak, suggesting potential issues related to targeting accuracy, campaign messaging, or seasonal timing.

## 8. Conversion Drivers


### Previous campaign outcome
This is the strongest driver in the dataset.

| Previous outcome | Conversion Rate |
|---|---:|
| Success | 64.7% |
| Other | 16.7% |
| Failure | 12.6% |
| Unknown | 9.2% |


### Campaign intensity
Conversion declines as contact attempts increase.

| Campaign band | Conversion Rate |
|---|---:|
| 1 contact | 14.6% |
| 2 contacts | 11.2% |
| 3 contacts | 11.2% |
| 4-5 contacts | 8.6% |
| 6+ contacts | 5.8% |


### Segment performance
- Students achieved a 28.7% conversion rate
- Retirees achieved a 22.8% conversion rate
- Customers with balances between 1,501 and 5,000 demonstrated stronger conversion efficiency

## 9. Recommendations

### Recommendation 1: Shift effort toward better-performing channels
Cellular communication should remain the primary outreach channel due to its superior balance of scale and conversion efficiency.
### Recommendation 2: Build a dedicated follow-up path for proven responders
Customers with previous successful campaign outcomes should receive prioritized follow-up workflows because of their significantly higher likelihood of conversion.
### Recommendation 3: Reduce over-contacting
Repeated outreach without strong engagement signals reduces efficiency. Leads requiring multiple unsuccessful attempts may need revised messaging or alternative strategies.
### Recommendation 4: Fix low-efficiency high-volume periods
Campaign periods with high outreach volume but weak conversion performance should be reviewed for targeting quality, offer relevance, and messaging effectiveness.
### Recommendation 5: Prioritize high-converting segments
Students, retirees, and higher-balance customer groups should receive more personalized campaigns and tailored promotional strategies.
### Recommendation 6: Use live engagement signals operationally
Calls exceeding 300 seconds should be classified as high-intent opportunities and routed into accelerated follow-up processes.
## 10. Conclusion
This analysis demonstrates that marketing performance can improve substantially without increasing overall campaign volume. The most impactful drivers are:

- hannel optimization
- Smarter follow-up strategies
- Better audience segmentation
- Improved engagement management

The key business takeaway is clear: well-targeted and high-quality outreach consistently outperforms high-volume campaign activity.