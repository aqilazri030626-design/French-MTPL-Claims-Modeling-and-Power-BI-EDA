# French-MTPL-Claims-Modeling-and-Power-BI-EDA
![image alt](https://github.com/aqilazri030626-design/French-MTPL-Claims-Modeling-and-Power-BI-EDA/blob/main/Screenshot%202026-05-11%20005746.png?raw=true)

This dashboard provides a visual exploration of the classic French Motor Third-Party Liability (MTPL) dataset. As a foundational component for modelling car insurance claims, it is essential to understand the underlying risk profile, exposure distribution, and the behavioral traits of the portfolio before applying predictive algorithms or actuarial pricing models. This dashboard serves as the comprehensive exploratory data analysis phase, highlighting the primary rating factors that drive claim frequency and severity.
Key Insights & Visualizations

Portfolio Scale and Financial Summary
The portfolio consists of a massive 678,013 policyholders but only 26,000 recorded claims, immediately illustrating the low-frequency nature of motor insurance data. The dashboard visually breaks down the overall claim amount versus the pure premium, providing a high-level macro view of the portfolio's financial liabilities at a glance.

Justifying the Model Distribution
The visualization of policyholders by the number of claims perfectly illustrates the zero-inflated reality of auto insurance. The overwhelming majority of the policyholders have zero claims, followed by a steep drop-off at one claim, and negligible counts for two or more. This visual is critical as it mathematically validates the requirement to use a Poisson or Negative Binomial distribution for the frequency modeling phase, rather than relying on standard linear regression.

Demographic Risk Profiling
Mapping the exposure and pure premium by driver age on a dual-axis chart compares the financial risk directly against the data volume. It clearly captures the classic actuarial U-shaped risk curve, where the pure premium spikes significantly for younger, less experienced drivers. The risk then stabilizes and drops for middle-aged drivers where the bulk of the exposure sits, before becoming highly volatile again for elderly drivers. The low exposure in the upper age brackets indicates that those late-stage spikes may lack statistical credibility.

Driving History and Vehicle Characteristics
Isolating the frequency by Bonus-Malus score reveals exactly how historical driving behavior impacts future risk. The severe spikes in the chart highlight how specific penalty and discount thresholds strongly correlate with claim frequency, proving it to be a highly predictive feature. Additionally, analyzing the frequency by vehicle brand and gas type reveals risk disparities between different vehicle categories. This segment indicates that certain car types or fuel choices, like diesel versus regular gas, are associated with distinct driving behaviors or higher baseline risks.

Next Steps: Predictive Modeling
The insights gathered from this dashboard dictate the feature engineering and distribution selections for the next phase of the study: training and evaluating Generalized Linear Models (GLMs) and Machine Learning algorithms to accurately predict pure premiums and build a robust, data-driven tariff structure.
