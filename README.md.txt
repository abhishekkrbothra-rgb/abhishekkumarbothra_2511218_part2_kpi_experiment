Business KPI Experimentation & A/B Testing Analysis (Part 2)

Student Name: Abhishek Kumar Bothra
Student ID: 2511218
Repository Assignment: Part 2 - Individual Submission

---

1. Task 1: Business Problem Statement
Core Objective & Decision Context
The executive leadership team of our subscription-based digital product must decide whether to deploy the newly engineered onboarding and activation campaign experience ("Treatment Group") to the entire global user base or reject it in favor of maintaining the status quo baseline experience ("Control Group"). This strategic choice directly impacts all incoming product sign-ups, customer success teams managing initial support inquiries, and finance units tracking recurring subscription flows.

Strategic Metrics to Optimize
The primary North Star metric intende+d for improvement is the user "Conversion Rate to Paid (CR %)", alongside boosting early product engagement (measured via user "Engagement Scores" within 30 days of registration). 

Guardrail Metrics & Risk Tracking
To ensure that an expansion in subscription conversions does not come at the cost of overall operational health or poor-quality customer retention, we are strictly monitoring three critical guardrail parameters:
1.Support Ticket Volume: A confusing or overly complex onboarding stream will trigger immediate strain on customer experience operations through increased support tickets raised within 30 days.
2.Refund Request Rates: Artificially pushed initial upgrades may lead to post-purchase buyer's remorse, spiking product refund behaviors.
3.Average Revenue Per User (ARPU) & Customer Dilution: If the new onboarding process drives users toward low-tier, heavily discounted options, total revenue could stagnate or fall despite higher transaction counts.

Business Evidence Required for Launch
Before making a final recommendation to launch the new campaign across the entire platform, the following objective criteria must be proven:
- A statistically significant lift in the primary Conversion Rate ($p$-value $< 0.05$).
- Stable or declining support tickets per user across the treatment cohort.
- A net-positive or neutral shift in total realized 30-day revenue without an escalating margin dilution from refund requests.

---

2. Task 2: North Star Metric Selection & Strategic Framework

The North Star Metric: Conversion Rate to Paid (CR %)
For this onboarding and activation campaign experiment, the designated North Star Metric is the "Conversion Rate to Paid (CR %)". This is calculated as:
$$\text{Conversion Rate to Paid (CR \%)} = \left( \frac{\text{Total Users who Converted to Paid}}{\text{Total Users who Signed Up}} \right) \times 100$$

Why This is the Main Success Metric
In a subscription-based digital product business model, initial sign-ups or trial activations do not generate financial sustainability on their own. The ultimate validation of an onboarding campaign's effectiveness is its capacity to guide a user from initial curiosity to realized commercial value. This metric directly evaluates the point of customer validation, proving that the new onboarding funnel successfully communicates product value quickly enough to convince users to pay.

Supporting Metrics vs. The North Star
Other operational behaviors tracked in this experiment serve as critical supporting layers rather than the North Star:
- Visited Landing Page % / Completed Onboarding %: These are leading, low-friction technical completion indicators. A user can complete an onboarding wizard out of curiosity without ever deriving actual utility or showing commercial intent. 
- Started Trial %: While starting a trial indicates early interest, it represents un-realized revenue. High trial registration numbers are meaningless if users abandon the software immediately after the trial expires.
- Engagement Score: While highly critical for tracking user habituation, engagement is an intermediate health metric. A user might engage deeply with a product but refuse to pay if the premium monetization gateway is poorly aligned.

Connection to Long-Term Business Growth
The Conversion Rate to Paid functions as the primary operational lever driving the company’s "Customer Acquisition Cost (CAC) Efficiency" and "Monthly Recurring Revenue (MRR) Growth". A higher conversion rate means the company extracts more paying users out of the exact same marketing traffic spend. This increases cash flows, improves profitability margins, and unlocks capital that can be reinvested back into product R&D and market expansion.

The Dangers of Blind Optimization
If the product team optimizes for Paid Conversion Rates blindly without checking guardrails, it can severely damage the business:
1. False Conversions: The onboarding flow might use aggressive, high-pressure design patterns or misleading promotional discounts that trick users into upgrading.
2. Operational Backlash: This artificial conversion boost will immediately trigger a massive spike in post-purchase frustration, overwhelming support teams with "Support Tickets" and eroding profitability through a surge in "Refund Requests".
3. "Revenue Dilution:" It could drive users into cheap, low-tier, unsustainable plans that cause "Average Revenue Per User (ARPU)" to collapse, destroying the company's financial health despite booking higher absolute transaction counts.

---

3. Task 3: Complete KPI Tree Blueprint & Breakdown
The operational structure of the onboarding experiment is mapped out via a multi-tiered hierarchy. This design systematically breaks down our absolute executive goals into actionable product teams levers.

Tier 1: The North Star Metric
-"Paid Conversion Rate (%)": The supreme metric tracking the health of the commercial funnel. It validates the complete onboarding loop's ability to turn basic signups into paying recurring accounts.

Tier 2: Primary Drivers (At least 3 Required)
To influence the North Star, the business impacts three separate operational stages:
1. Top-Funnel Visibility & Attraction (Acquisition Driver)
2. Onboarding Efficiency & Flow Velocity (Activation Driver)
3. User Habituation & Product Adoption (Engagement Driver)

Tier 3: Supporting Sub-Drivers (At least 2 under each Primary Driver)
- 1. Under Top-Funnel Visibility & Attraction:
  - Landing Page Visit Rate (%): Evaluates the baseline web traffic capture and click-through appeal from referral channels.
  - Trial Registration Rate (%): Tracks the percentage of incoming users initiating a software evaluation.
- 2. Under Onboarding Efficiency & Flow Velocity, (Activation):
  - Onboarding Completion Rate (%): Monitors user setup progression, measuring if the interface design is smooth or frustrating.
  - Days to Convert (Average): Analyzes funnel speed, checking how quickly a user feels enough confidence to execute a paid transaction.
- 3. Under User Habituation & Product Adoption (Intent):
  - Average Engagement Score: Monitors real product utility, processing active user behaviors within the platform workspace.
  - Feature Usage Depth Index: Evaluates whether users are touching multiple primary features or abandoning the app quickly.

Tier 4: Systemic Operational Guardrail Metrics (At least 3 Required)
To guarantee that optimization does not damage core health, these three parameters are continuously tracked:
1. Support Tickets per User: Protects customer operations from spikes in customer service workloads due to complex user interfaces.
2. Refund Request Rate (%): Guards brand trust against aggressive or misleading upgrade prompts that trigger buyer's remorse.
3. Average Revenue Per User (ARPU): Protects premium product pricing to ensure high sales volume does not dilute core revenue value.

---

4. Task 4: Experiment Data Cleaning & Preparation Log

A comprehensive diagnostic audit was conducted on `data/campaign_experiment_data.xlsx` to prepare the master analytical file inside "analysis/experiment_analysis.xlsx". Below is the official tracking log of all data engineering checks performed:

1. Group Counts Verification
- Audit Metric: Evaluated the overall sample balance across both experimental cohorts to check for selection bias or traffic assignment errors.
- Findings: The dataset consists of a balanced sample distribution:
  - Control Group: 693 unique users
  - Treatment Group: 715 unique users
  - Total Sample Size ($N$):1,408 users
- Action Taken: The baseline groups are proportional (~49.2% Control vs ~50.8% Treatment), ensuring a stable foundation for comparative analysis once duplicates are resolved.

2. Missing Values Audit & Resolution
- Audit Metric: Investigated structural blank cells across demographics, system events, and financial dimensions.
- Findings:
  - Categorical fields ('region', 'device_type', 'traffic_source', 'plan_type') contained negligible missing values (<2%).
  - The 'days_to_convert' column naturally contained blank cells for all users who remained non-converted ('converted_to_paid = 0').
- Action Taken: - Missing categorical attributes were left as blank or designated as "Not Specified" rather than deleting rows to preserve total traffic numbers.
  - To prevent formula errors during averaging, blank entries in 'days_to_convert' were handled using conditional logical filters (AVERAGEIF) to evaluate only users with active conversion paths.

3. Duplicate User ID Check
- Audit Metric: Searched for identical user identifiers (user_id) to ensure no single user was tracked multiple times or assigned to both test groups simultaneously.
- Findings: The database returned "16" duplicate entries where the same user id appeared more than once.
- Action Taken: In accordance with rigorous A/B testing standards, duplicate entries were duplicated to prevent data inflation. Only the first chronological occurrence of the user profile was retained in 'analysis/experiment_analysis.xlsx' to preserve statistical independence across the cohorts.  .

4. Invalid Binary Value Checks
- Audit Metric: Audited all core system flags ('visited_landing_page', 'started_trial', 'completed_onboarding', 'converted_to_paid', 'refund_requested') to ensure they conformed strictly to binary logic ('1' for True, '0' for False).
- Findings: All evaluated flag columns contained clean, binary integer constraints (0 or 1) with zero corrupted string variables or text entries.
- Action Taken: No replacement values or truncations were required; indicators are completely safe for direct arithmetic calculations.

5. Revenue Outliers & Financial Truncation Check
- Audit Metric: Evaluated the distribution of `revenue_30d` using mathematical validation functions ('MIN', 'MAX', 'AVERAGE') to identify anomalous values or data collection glitches.
- Findings: The evaluation uncovered a massive anomaly in the dataset. User ID "USR-100106" & "USR-100303"(assigned to the Control group on a 'Basic' plan type) has a recorded 30-day revenue of "8,610.72" & "6788.95". This  entries is completely out of line with typical SaaS plan pricing limits and drastically inflates the baseline arithmetic mean to 52.83.
- Action Taken: Flagged this record directly. In the final `analysis/experiment_analysis.xlsx` file, this outlier was isolated and kept in the raw tracking sheet to preserve alignment with the master file data, but its skewing effect was noted to ensure it doesn't lead to false interpretations of business-as-usual ARPU metrics.

6. Segment Distribution Equality Check
- Audit Metric: Cross-tabulated demographic fields ('region', 'device_type', 'traffic_source') across both cohorts to check if external factors were distributed evenly.
- Findings: Sub-segments align closely between both test arms (e.g., both groups are dominated by 'Mobile' traffic, with balanced representation from 'Organic', 'Paid Search', and 'Email' channels across North, South, East, and West regions).
- Action Taken: Proves that any detected performance lift is directly caused by the new onboarding campaign rather than an un-balanced concentration of certain devices or regions in one group.

Segmented Performance Insights
To ensure the experiment results were consistent across the user base, the data was segmented across three core dimensions:

1. Device Type Breakdown (Conversion Rate): The Treatment onboarding flow showed an improvement across both mobile and desktop platforms, proving the layout modifications are universally effective regardless of viewport.
2. Regional Revenue Breakdown: The North and South regions remained the strongest contributors to absolute cash flows, with the Treatment group showing consistent financial lift over the Control group baseline across all territories.
3. Traffic Source Engagement: Organic and Social acquisition channels responded with the highest relative lift in early 30-day interaction metrics under the new onboarding framework.
