A/B Testing for Facebook vs. AdWords Marketing Campaigns
This project analyzes a year of daily marketing data to compare the performance of Facebook and AdWords advertising campaigns. Using exploratory analysis, statistical hypothesis testing, regression analysis, and time-series techniques, the project identifies which platform produces more conversions and evaluates the relationship between advertising activity and campaign outcomes.

Dataset
The dataset contains 365 daily records from 2019. It includes views, clicks, conversions, advertising costs, click-through rates, conversion rates, and cost-per-click metrics for both platforms.

Key Analysis
Compared Facebook and AdWords campaign performance using views, clicks, conversions, CTR, conversion rate, and CPC.
Analyzed the distribution of daily conversions for both platforms.
Calculated correlations between advertisement clicks and conversions.
Tested whether Facebook generates significantly more conversions than AdWords.
Built a Linear Regression model to predict Facebook conversions from the number of Facebook clicks.
Examined monthly and weekday conversion trends.
Studied the long-term relationship between Facebook advertising cost and conversions using cointegration analysis.
Key Findings
Facebook had an average of 11.74 conversions per day, compared with 5.98 for AdWords.
The difference in conversions was statistically significant at the 5% significance level.
Facebook clicks had a strong positive correlation with conversions: approximately 0.87.
AdWords clicks had a moderate positive correlation with conversions: approximately 0.45.
The Linear Regression model achieved an R² score of 76.35%.
Mondays and Tuesdays showed the strongest weekday conversion trends.
The analysis found a statistically significant long-term relationship between Facebook advertising spend and conversions.
Tools and Technologies
Python
Pandas
NumPy
Matplotlib
Seaborn
SciPy
Scikit-learn
Statsmodels
Jupyter Notebook
