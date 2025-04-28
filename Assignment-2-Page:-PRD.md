# PRD for AltIQ Commodities Trading Dashboard
**Version History**  
- v1.0 – April 28, 2025 – Initial Draft

---

# Related Documents/Links
- Github Link:  https://github.com/JOOJOONOGHLI/cs194-project-ryan 
- Literature Review and Current State of Research: https://github.com/JOOJOONOGHLI/cs194-project-ryan/blob/main/Literature_review_CS194.pdf 
# Messaging Activation Matrix

|                     | Website | Press Release | Sales Deck | Product Sheet | Social Post | Online Banner |
|:--------------------|:-------:|:-------------:|:----------:|:-------------:|:-----------:|:-------------:|
| Mission/Vision       |   ✔️    |       ✔️      |     ✔️      |      ✔️       |     ✔️      |               |
| Feature/Benefit #1 (Real-time Mean Reversion Signals) |   ✔️    |               |     ✔️      |      ✔️       |     ✔️      |      ✔️       |
| Feature/Benefit #2 (Lifecycle Risk Prediction) |   ✔️    |       ✔️      |     ✔️      |      ✔️       |             |      ✔️       |
| Feature/Benefit #3 (Lead-Lag Momentum Analysis) |   ✔️    |               |     ✔️      |      ✔️       |     ✔️      |               |
| Technology (ML-based Classification, Real-Time Data Processing) |   ✔️    |               |     ✔️      |             |             |               |
| Applications (Industrial Commodities, Refined products) |   ✔️    |       ✔️      |     ✔️      |             |             |               |
| Product Specs (Signal Latency, Model Accuracy) |   ✔️    |               |     ✔️      |      ✔️       |             |               |
| Case Studies / Example Trades (Optional for launch) |          |       ✔️      |     ✔️      |             |             |               |
| Testimonials / Early User Feedback (Optional) |          |               |     ✔️      |             |     ✔️      |               |
| About Us (Team background, motivation) |   ✔️    |       ✔️      |     ✔️      |             |             |               |


---

# Messaging Activation Matrix

---

# Overview
AltIQ is building a modular, intelligent commodities trading dashboard that empowers traders and researchers to diagnose market conditions, generate trading signals, and optimize strategies across lifecycle, momentum, and mean-reversion dimensions.  
**Mission:** Build the most intelligent real-time dashboard for commodities price discovery and trading edge generation.

---

# Problem and/or Opportunity
**Problem:**  
Current tools for trading alternative commodities (e.g. industrial metals) lack intelligent diagnostics — traders must manually synthesize pricing data, lifecycle risk, and external sentiment. This is slow, error-prone, and leaves alpha on the table. This occurs as the alternatives trading market becomes increasingly common.

**Opportunity:**  
Enable faster, smarter decision-making by integrating lifecycle prediction, price-based signals, and news-driven sentiment indicators into a **single, real-time dashboard**.

---

# Opportunity Sizing
- **Target opportunity:** ~$2.5B annual global alternative commodities trading volume (internal estimate).
- **Impact targets by June:**
  - Deliver at least **+10% predictive lift** in lifecycle transitions.
  - Enable **>3 Sharpe ratio** for at least one backtested quantitative strategy (mean reversion or lead-lag).
  - Achieve **<2s latency** for updated buy/sell signals from new data input.

---

# User Segments

| Segment | Description |
|:---|:---|
| Quantitative traders | Professionals managing commodities portfolios who need real-time, interpretable signals |
| Research analysts | Researchers diagnosing supply chain, EOL (end-of-life) risk, or pricing anomalies |
| Systematic fund managers | Users seeking modular signal components to integrate into broader trading systems |

---

# Use Cases
- Identify cheap/expensive refined products relative to mean-reversion bands.
- Predict lifecycle risk to avoid buying at peak obsolescence risk.
- Trade lead-lag momentum between correlated commodities.

---

# Value Prop / Differentiators and Competitors
**Differentiators:**  
- Integrated **multi-signal intelligence** (price action + lifecycle ML + sentiment).
- Real-time **interactive dashboard** tuned for low-latency decision-making.
- Customizable signals at the **commodity SKU level**.

**Competitors:**  
- Bloomberg Terminal (general but expensive, not lifecycle-tuned).
- Custom in-house analytics (slow to build, not modular).
- No direct mass-market competitor in alternative commodities whatsoever.

---

# Functional Requirements

| Functionality | User segment 1 | User segment 2 | User story | Priority |
|:---|:---|:---|:---|:---|
| Mean Reversion Signal Generation | ✔️ | ✔️ | As a trader, I want to see if a part is cheap or expensive based on Bollinger Bands and Z-scores | Must Have |
| Lead-Lag Momentum Analysis | ✔️ | ✔️ | As a researcher, I want to detect momentum signals based on related parts' price moves | Must Have |
| Lifecycle Prediction (ML Model) | ✔️ | ✔️ | As a trader, I want to see if a part is nearing end-of-life risk based on technical pricing features | Must Have |
| News Sentiment Tagging | ✔️ | ✔️ | As a manager, I want to overlay sentiment from alternative data sources on top of pricing signals | Nice to Have |
| Hypothetical Price Scenario Testing | ✔️ | ✔️ | As a trader, I want to test how a part's price movement affects signal generation | Nice to Have |

---

# Feature 1: Mean Reversion Signal Generation
- **Problem solved:** Traders miss reversion trades because they cannot quickly spot statistically significant mispricings.
- **Solution:** Plot Z-scores, Bollinger Bands, and volume-adjusted bandwidth in real-time.
- **Priority:** Must Have (M1 milestone)

**Feature 1.1:**  
- Add adjustable parameters (moving average window, number of standard deviations) in UI.

---

# Feature 2: Lead-Lag Momentum Detection
- **Problem solved:** Traders miss leading signals where part A price moves before part B.
- **Solution:** Run lagged correlation analysis and surface leader-follower pairs.
- **Priority:** Must Have (M2 milestone)

**Feature 2.1:**  
- Interactive leader identification panel based on adjustable lag window.

---

# Feature 3: Lifecycle Prediction
- **Problem solved:** Buying "cheap" parts that are actually distressed at end-of-life.
- **Solution:** ML model classifying parts into {Active, NRFFD, Discontinued} based on price/volatility features.
- **Priority:** Must Have (M2 milestone)

**Feature 3.1:**  
- Visual EOL prediction confidence score and risk flags.

---

# Feature 4: News Sentiment Overlay (Optional)
- **Problem solved:** Macro factors or supply shocks affect commodity prices unexpectedly.
- **Solution:** Ingest tagged news sentiment and visualize overlays on price charts.
- **Priority:** Nice to Have (stretch goal)

---

# Launch Plan
- Internal user testing by May 15.
- Alpha launch to curated beta tester group (~20 traders/analysts) by May 30.
- Formal dashboard demo at CS194 final project showcase June 5.

---

# Metrics for Success

| Metric | Target |
|:---|:---|
| Average model accuracy for EOL classification | > 80% |
| Number of actionable mean reversion signals per week | > 5 |
| Dashboard signal latency (new data to visualization) | < 2 seconds |
| User-reported satisfaction score (survey) | > 4.0 / 5.0 |

---

# Objective Function
**Objective:** Maximize actionable, interpretable trading opportunities while minimizing decision latency and information overload.

- Maximize predictive accuracy of lifecycle prediction.
- Maximize hit rate of mean-reversion and lead-lag signals.
- Minimize time from data update to user-facing signal (<2s).

---

# Goals
- Achieve >80% model performance by May 15.
- Produce actionable trade signals on >20 parts by June 1.
- Have 10+ external users test and provide feedback by June 5.
- Have at least one corporate partner with a trading house/have a lead on white labeling the software to generate MRR.

---

# Timeline

| Date | Milestone |
|:---|:---|
| May 5 | Alpha internal testing for mean reversion and lifecycle prediction |
| May 15 | Beta release with lead-lag momentum module |
| May 30 | Soft public beta to select external users |
| June 5 | Final demo at Stanford CS194 project showcase |

---

# Design Considerations
- Simple, clean UI (minimalist dark mode dashboard), made with dash/plotly
- Fast responsiveness even on commodity-grade laptops.
- Tooltips and signal explanations on hover.

---

# Technical Considerations
- Scalability of the ML model for batch processing incoming price data.
- Reliability and fault tolerance of news ingestion pipelines (if built).
- Latency optimization for real-time visual updates.

---

# Open Questions
- Should we pre-compute lifecycle predictions nightly, or compute on user-triggered requests?
- Should lead-lag analysis be purely statistical, or incorporate reinforcement learning?
- How to prioritize signal reliability vs signal frequency?
- Where do we host the alpha deployment (AWS, Heroku, GCP)?
- What is MVP scope: Mean Reversion + Lifecycle only, or full stack with News too?

---
