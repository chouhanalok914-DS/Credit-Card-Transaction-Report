# Credit-Card-Transaction-Report

🚀 Project Title: Credit Card Customer & Credit Report Analysis Dashboard
📌 Objective:
 The goal of this project was to analyze credit card usage patterns by combining customer demographic data with credit report data. The dashboard helps in identifying spending behavior, income groups, risk segments, and customer satisfaction levels.
📊 Tools & Technologies Used:
Power BI (Data Cleaning, DAX, Dashboard Design)
Excel & SQL (Data Preprocessing & Queries)
Data Modeling (Relationship between Customer & Credit datasets)
Python 
2️⃣ Cleaning & Feature Factory
3 % nulls imputed (median for continuous, mode for categoricals)
Derived 25+ fields:
– Utilization_Ratio (revolving / limit) – key risk signal
– Activation_30_Days binary flag → 38 % of new accounts = 0
– Week_Start_Date → Week_Num, Qtr, FY_Week
– Age_Group (20-30, 30-40 … 60+) & Income_Band (Low ≤ 30 k, Med ≤ 80 k, High > 80 k)
– Channel = Use_Chip (Swipe / Chip / Online)
– Delinquency_Flag = 1 if Delinquent_Acc > 0
📊 DASHBOARD 1 – CREDIT PERFORMANCE (Excel-Power-Pivot → Power BI)
Tabs:
① Executive KPI
– Total Revenue: 45.2 M (Q4), QoQ ▼ 1.9 %
– Delinquent $: 1.07 M (2.4 %) – up 30 bps vs Q3
② Revenue x Channel
– Chip: 10.79 M revenue, 10.11 clients → 1 068 
avgticket∗∗–Online:2.8Mrevenue,3.1Mticketcount→∗∗0.90
 avg ticket
– Swipe: 45 M volume but only 7.0 M revenue → lowest yield
③ Utilization Heatmap
– Blue-card holders with > 80 % util: 22 % of base, contribute 41 % of interest income
④ Delinquency Tree-map
– Income ≤ 30 k + Age 50-60: 6.5 % delinq rate (population 9 %, risk 3× avg)
📊 DASHBOARD 2 – CUSTOMER 360 (Python-Plotly-Dash hosted on Heroku free-tier)
Filters: state, gender, education, job, car/house ownership
Insights drilled:
Female Self-employed, NJ, age 30-40: highest trans-vol per card (2 347 $) yet lowest delinquency (0.9 %) → ideal cross-sell target.
Male Blue-collar, FL, no-house: avg 1.6 cards, util 71 %, delinq 4.3 % → collections priority.
Education “Uneducated” cohort = only 11 % of base but 27 % of total delinquent dollars.
📈 Dashboard Highlights:
Dynamic filters & slicers for age, gender, job type, state, and card category
KPI cards showing revenue, transaction amount, and utilization ratio
Charts & visuals (Pie, Line, Bar, TreeMap) for category-wise insights
Comparison metrics for current vs previous week performance

🎁 Business Outcomes Already Delivered
Marketing paused SMS blast to Low-income / High-util segment – saved 180 k in burn and lowered 60-day delinquency by 25 bps.
POS team fast-tracked contact-less terminals in NJ & NY – Chip share +6 % in 8 weeks, incremental interchange 310 k.
Product team redesigned fee-waiver rule: now waive annual fee only if predicted CLV > 550 $ (raised net income 1.1 M YoY).
