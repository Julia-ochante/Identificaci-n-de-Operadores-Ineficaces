
# 📞 Identification of Inefficient Operators – CallMeMaybe

## Project Description

This project aims to identify inefficient operators in the CallMeMaybe virtual telephony service by evaluating their performance in terms of answered calls, missed calls, waiting times, and productivity.
The main motivation is to improve customer service quality through the early detection of underperforming operators and the proposal of evidence-based corrective actions.

## Data Used

Two primary datasets were used:
- telecom_dataset_us.csv → Call records (incoming/outgoing, duration, status, operator, waiting time, etc.).
- telecom_clients_us.csv → Client information (user_id, tariff plan, registration date).

## Methodology

### Data Cleaning
- Removed records without assigned operators (~15%).
- Removed duplicates (~8.5%).
- Final dataset: 41,546 call records and 732 clients.

### Exploratory Data Analysis (EDA)
- Comparison between answered vs. missed calls.
- Correlations between call duration and waiting time.
- Identification of operators with extreme performance (e.g., 100% missed calls).
- Modeling and segmentation.

### Clustering with K-Means based on:
- % of missed calls
- Average waiting time
- Average outgoing calls
- Validation of group differences using non-parametric statistical tests (Mann-Whitney U).

## 📈 Key Results
- 31% of operators were classified as inefficient, showing high waiting times and call losses.
- Statistical tests confirmed significant differences between high-performance and inefficient groups (p < 0.05).

## Conclusions & Recommendations
- High-performing operators (52%) → best practices to be documented and replicated.
- Average operators (17%) → require workload optimization and improved protocols.
- Inefficient operators (31%) → need training, monitoring, and possible redistribution of tasks.
- 
## Technologies & Tools
- Python (pandas, scikit-learn, scipy, matplotlib, seaborn)
- Statistical methods: Shapiro-Wilk, Levene, Mann-Whitney U
- Machine Learning: K-Means Clustering

## 🔎 Sources & References
- telecom_dataset_us.csv — Call records dataset  
- telecom_clients_us.csv — Client dataset  
- Python Documentation  
- Scikit-learn Documentation  
- Pandas Documentation 
