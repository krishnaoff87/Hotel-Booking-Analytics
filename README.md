# Hotel Bookings Data Analytics Portfolio Project

## Overview
A comprehensive data analytics project analyzing hotel booking patterns, cancellations, and revenue trends using a real-world Kaggle dataset. This project demonstrates the complete analytics workflow—from data cleaning and exploratory analysis to interactive dashboard development and business insights.

![Hotel_booking_analysis-1](https://github.com/user-attachments/assets/82f87714-dcd9-411d-8273-379e0ff46647)
![Hotel_booking_analysis-2](https://github.com/user-attachments/assets/7f5845f7-7ab0-4436-9964-fa50a4ed899a)

**Ideal for**: Travel-tech, hospitality, and revenue management roles | Built with fresher data analyst skill-set

---

## 🎯 Key Business Metrics

| Metric | Value | Impact |
|--------|-------|--------|
| **Total Bookings Analyzed** | 117,849 | Dataset scope |
| **Confirmed Bookings** | 73,760 | 62.6% completion rate |
| **Total Revenue Generated** | ₹12.15M | Realized bookings |
| **Lost Revenue (Cancellations)** | ₹16.73M | Critical finding |
| **Overall Cancellation Rate** | 37.4% | Industry concern |
| **Avg Daily Rate (ADR)** | ₹103 | 2015-2017 avg |

---

## 📊 Dashboard 1: Revenue & Booking Analysis

### Key Findings:

**1. Cancellation by Market Segment**
- **Groups**: 61.2% (Highest risk) 
- **Online TA**: 36.9%
- **Offline TA/TO**: 34.5%
- **Aviation**: 22.1%
- **Direct**: 15.5% (Most stable)

**Action**: Focus retention efforts on group bookings; Direct bookings show strongest loyalty.

---

**2. Lead Time = Cancellation Risk**

| Lead Time | Cancellation Rate |
|-----------|------------------|
| 365 Days | 67.74% |
| 181-365 Days | 55.54% |
| 91-180 Days | 44.81% |
| 31-90 Days | 37.87% |
| 8-30 Days | 28.10% |
| 0-7 Days | 9.73% |

**Insight**: Long-lead bookings (6+ months) are **7x riskier** than short-lead bookings.

---

**3. Deposit Strategy Impact**
- **No Deposit**: 87.48% of bookings → Higher cancellation risk
- **Non-Refundable**: 12.38% of bookings → Lower cancellation risk

**Recommendation**: Incentivize deposits to reduce cancellations by up to 70%.

---

**4. Seasonality Pattern**
- **Peak Cancellations**: April-May (41-42%)
- **Lowest**: January (31%), December (36%)
- **Trend**: Spring & early summer see spike in customer cancellations

---

## 📈 Dashboard 2: Cancellation Analytics

### Revenue Impact Breakdown:

**Monthly Revenue Trend**
- **Peak Month**: July (₹4.92M) + August (₹4.21M)
- **Lowest**: January (₹0.78M)
- **ADR Growth**: ₹88.52 (2015) → ₹99.72 (2016) → ₹115.70 (2017)

**Critical Finding**: Despite 17% ADR increase, cancellations eroded ₹16.73M in revenue—offsetting pricing gains.

---

### Customer Type Analysis

| Customer Type | % of Bookings | Cancellation Risk |
|---------------|---------------|------------------|
| Transient | 74.89% | Standard |
| Transient-Party | 21.19% | Elevated |
| Group | 3.44% | Highest (61.2%) |
| Contract | ~1% | Lowest |

**Strategy**: Contract customers = Revenue stabilizers; Groups = Require deposit enforcement.

---

### Hotel Type Performance

**City Hotel**
- Higher cancellation rate
- Lower ADR stability
- Transient-heavy customer base

**Resort Hotel**
- More stable cancellations
- Better ADR retention
- Leisure-focused (lower-risk) segment

---

## 🔍 Problem-Solution Framework

| Problem | Impact | Solution |
|---------|--------|----------|
| 87.48% no-deposit bookings | ₹16.73M lost revenue | Mandatory deposit policy |
| Long lead times (365 days) | 67.74% cancel rate | Reduce booking window or require milestone payments |
| Group bookings (61.2% cancel) | Unstable revenue | Group deposit + cancellation penalties |
| Spring seasonality spike | April-May volatility | Seasonal pricing + early-bird discounts |

---

## 💡 Actionable Insights

✅ **Quick Wins**
1. Enforce deposits on bookings >90 days out → Reduce cancellations by 30-40%
2. Cap booking window at 180 days → Lower lead-time risk
3. Require milestone payments for group bookings

✅ **Medium-Term**
4. Dynamic pricing based on lead time & customer type
5. Targeted retention campaigns for high-risk segments
6. Early warning system for cancellation-prone bookings

✅ **Revenue Recovery**
- Potential recovery: ₹4-6M annually from cancellation reduction
- ADR growth strategy working (up 31% over 3 years), but negated by cancellations

---

## Project Structure
```
hotel-bookings-analysis/
├── data/
│   └── hotel_bookings.csv              # 117,849 records
├── scripts/
│   ├── data_cleaning.R                 # Data prep & transformation
│   └── eda_analysis.R                  # Exploratory analysis
├── dashboard/
│   └── index.html                      # Interactive Chart.js dashboard
├── tableau/
│   ├── revenue_bookings_dashboard.twb  # Dashboard 1
│   ├── cancellation_analytics.twb      # Dashboard 2
│   └── kpi_cards.twb                   # KPI supplement
├── visualizations/
│   ├── Hotel_booking_analysis-1.jpg    # Revenue & Bookings screenshot
│   └── Hotel_booking_analysis-2.jpg    # Cancellation Analytics screenshot
└── README.md
```

---

## 📊 Tech Stack

| Tool | Usage |
|------|-------|
| **R** (tidyverse, dplyr, ggplot2) | Data cleaning, wrangling, EDA |
| **SQL** | Aggregations & segment analysis |
| **HTML/Chart.js** | Interactive web dashboard |
| **Tableau Public** | Professional dashboard publications |
| **Kaggle Dataset** | Real-world hotel operational data |

---

## 🚀 How to Use This Project

### View Dashboards
1. **Interactive Web Dashboard**
```bash
   open dashboard/index.html  # in your browser
```

2. **Tableau Public Dashboards**
   - Profile: `krishnandananalyst`
   - Dashboard 1: Revenue & Booking Analysis
   - Dashboard 2: Cancellation Analytics with KPIs

### Replicate Analysis
```bash
# Data cleaning & preparation
Rscript scripts/data_cleaning.R

# Exploratory analysis
Rscript scripts/eda_analysis.R

# Import cleaned data into Tableau Public for visualization
```

---

## 📌 Key Metrics at a Glance
```
Bookings Analyzed:        117,849
Confirmed Bookings:       73,760 (62.6%)
Cancellations:            44,089 (37.4%)

Revenue Realized:         ₹12.15M
Revenue Lost:             ₹16.73M (57.9% impact)

ADR Range:                ₹88.52 - ₹115.70
Peak Revenue Month:       July (₹4.92M)

Highest Risk Segment:     Groups (61.2% cancel rate)
Safest Segment:           Direct (15.5% cancel rate)
Riskiest Lead Time:       365 days (67.74% cancel rate)
```

---

## 💼 Why This Project Matters

✨ **For Travel-Tech Roles**:
- Mirrors real OTA/hotel management challenges
- Actionable revenue optimization strategies
- Data-driven decision making framework

✨ **For Fresher Analysts**:
- Full-stack analytical pipeline
- Multiple visualization tools (R, HTML, Tableau)
- Business acumen + technical execution
- Portfolio-ready professional output

---

## 📈 Skills Demonstrated

- **Data Wrangling**: Handling 117K+ records with complex business logic
- **Statistical Analysis**: Cancellation pattern discovery, seasonality detection
- **Visualization Design**: Multi-layered dashboards, KPI storytelling
- **Business Analytics**: Revenue impact quantification, actionable recommendations
- **Travel-Tech Domain**: Hospitality-specific metrics & challenges

---

## 🔗 Links & Contact

- **Tableau Public Profile**: [krishnandananalyst](https://public.tableau.com/profile/krishnandananalyst)
- **Dataset Source**: Kaggle Hotel Booking Demand
- **LinkedIn**: [Your LinkedIn Profile]
- **GitHub**: This Repository

---

**Project Timeline**: March 2026 | **Status**: Active | **Next Steps**: KPI card enhancements, predictive cancellation modeling
