# Effect-of-ad-variety-and-session-level-history-on-customer-response-to-mobile-advertising
Consulting project for Electronic Arts or EA investigating the effect of ad-variety and session-level history on customer response to mobile advertising.

🚀 Overview

This project uses experimental data (80k+ impressions) to evaluate:
- Whether within-session or pre-session user history better predicts clicks
- How ad variety affects CTR
- Performance of CART and XGBoost models
- How EA can optimize ROI by buying only high-CTR impressions

All work is implemented in Python in a structured notebook.

🛠️ Methods

Descriptive analysis: CTR, histograms, correlations, CTR vs. variety

Models:
- _Within-session_: CART, XGBoost
- _Pre-session_: CART, XGBoost
- _Full model_: CART, XGBoost

Evaluation: AUC and RIG

Business analysis: ROI for buying all impressions vs. top 5000 predicted impressions

🔍 Key Findings
- Full-feature XGBoost model delivers the highest predictive performance.
- Ad variety affects click probability in measurable ways (details in notebook).
- Within-session behavior adds strong predictive value, but full models perform best.
- Limiting to the top 5000 impressions significantly increases EA’s ROI.
