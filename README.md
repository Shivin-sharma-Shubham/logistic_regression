# **About LoanTap**


LoanTap is an online lending platform that offers customized loan products to millennials. It provides quick and flexible credit solutions like Personal Loans, EMI-Free Loans, Overdrafts, and Advance Salary Loans to salaried professionals and small businesses.

#**Problem Statement**

LoanTap wants to automate its Personal Loan approval process using machine learning to predict whether a customer will repay the loan or not. Based on the prediction, the company also aims to suggest suitable repayment terms.

#**Objective**

- Build a classification model to predict loan repayment status (Fully Paid or Charged Off).

- Analyze key factors affecting loan default.

- Provide business recommendations on repayment terms for eligible applicants.

#**Concepts used**

- EDA
- Feature Engineering
- Logistic Regression
- Precission and Recall tradeoff

  #Insights & Recommendations
---
##Insights

- **Data Distribution & Outliers:**
Most numerical features exhibit right-skewed distributions with significant outliers, particularly in annual income, loan amount, and revolving utilization. This indicates the need for careful outlier handling and feature scaling during modeling.

- **Loan Terms and Default Risk:**
Loans with longer terms (60 months) have a higher default (charged-off) rate, highlighting increased risk with longer repayment periods. The majority of borrowers choose 36-month loans, which generally perform better.

- **Loan Grades and Risk:**
Lower loan grades (A, B, C) dominate the dataset and have better repayment rates, whereas higher grades (D–G) show significantly more defaults, confirming grade as a strong risk indicator.

- **Geographic Influence:**
Certain pincodes exhibit higher default rates, suggesting location-specific economic or demographic factors affect loan performance and could be used for regional risk stratification.

- **Borrower Profile:**
Most applicants are individuals with ≥10 years of employment, focusing on loan consolidation and credit card repayment. Borrowers with limited credit history (fewer total and open credit lines) tend to default more, while those with more mortgage experience default less.

- **Credit History and Public Records:**
Public records and bankruptcies, though mostly low in count, are associated with increased default risk as their values rise. These features can be important risk flags.

- **Interest Rates and Defaults:**
Higher interest rates are linked to higher default rates, indicating that riskier borrowers are charged more, consistent with risk-based pricing.

- **Loan Amounts and Installments:**
Mid-range loan amounts (~$5,000–$15,000) and installment values ($200–$600) show higher default rates, pointing to specific risk bands within loan sizes.

- **Feature Correlations:**
Strong correlations exist between loan amount and installment, total and open accounts, and between public records and bankruptcies, which should be considered to avoid redundancy in modeling.

- **Income as a Weak Predictor:**
Despite being skewed, annual income alone does not strongly predict defaults, implying that income should be used alongside other features for better risk assessment.
---


##Recomendations


- **Prioritize 36-Month Loan Terms**:
Given the higher default rates on 60-month loans, encourage 36-month loans by offering slightly better terms (e.g., lower interest or processing fees) to reduce long-term risk exposure.

- **Grade-Based Lending Strategy**
    - Approve loans more confidently for Grade A–C borrowers.

    - For Grades D–G, consider reducing loan amounts or requiring additional collateral or documentation.
- **Location-Specific Risk Adjustment**
  - Implement regional risk scoring by incorporating pincode-level default trends. High-risk areas could be subjected to stricter eligibility or additional checks.

- **Limit Loan Size in Risk Bands**
  - Since defaults cluster around mid-range loan amounts and installments (₹5,000–₹15,000), these brackets should be reviewed closely. Set stricter approval criteria or limit exposure in these ranges.
- **Combine Income with Other Risk Factors**
  - Since income alone isn't a strong predictor, build composite risk profiles using income, DTI, employment length, and credit history together rather than in isolation.

#Conclusion

 Best model is the final model  which combines SMOTE, class weighting, threshold tuning, and regularization. This model offers the best balance between precision, recall, and accuracy, making it ideal for minimizing credit risk and ensuring reliable loan classification.
