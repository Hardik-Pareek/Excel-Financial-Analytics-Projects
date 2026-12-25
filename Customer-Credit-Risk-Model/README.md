# Customer Credit Risk Model

## Weighted Credit Risk Scoring and Loan Decision Support

### Project Overview
A credit risk scoring model that evaluates borrowers using weighted financial and qualitative factors to produce a total risk level and loan decision recommendation. Built in Microsoft Excel for credit analysis and loan portfolio assessment.

### Project Overview
A credit risk scoring model that evaluates borrowers using weighted financial and qualitative factors to produce a total risk level and loan decision recommendation. Built in Microsoft Excel for credit analysis and loan portfolio assessment.

### Objectives
- Score customer creditworthiness using a weighted factor model
- Produce a total risk level (Low/Medium/High) for each borrower
- Support loan approval/rejection decisions based on risk thresholds
- Assess individual risk factors: Income Risk, Credit Risk, Employment Risk, Loan Risk
- Provide a weighted aggregate risk score and risk change flag

### Workbook Structure
The model consists of 4 worksheets, each serving a specific purpose:

| Worksheet | Purpose |
|---|---|
| Customer_Data | Customer identification and factor input |
| Risk_Criteria | Risk factor thresholds and weight definitions |
| Risk_Model | Weighted scoring formula and risk level assignment |
| Dashboard | Risk overview and loan decision summary |

### Scoring Methodology
- **Four Risk Factors**: Income Risk, Credit Risk, Employment Risk, Loan Risk
- Each factor scored on a scale (typically 1-5, where higher = higher risk)
- **Weighted Risk**: Each factor carries a weight; total = sum of (factor score × weight)
- **Total Risk Level**: Aggregated level based on weighted score threshold
  - Low Risk: Weighted score below threshold
  - Medium Risk: Weighted score in intermediate range
  - High Risk: Weighted score above threshold
- **Risk Change Flag**: Indicates whether risk level has changed from previous assessment
- **Loan Decision**: Auto-derived recommendation (Approve / Review / Reject) based on risk level

### Key Features
- Four-dimensional risk assessment covering income, credit, employment, and loan specifics
- Configurable weights on the Risk_Criteria worksheet
- Automatic risk level classification based on weighted scores
- Loan decision recommendation based on risk classification
- Color-coded risk visualization (green/yellow/red convention)
- Customer identification and tracking

### How to Use
1. Open the `Customer Credit Risk Scoring Model.xlsx` file in Microsoft Excel (version 2016 or later recommended)
2. Enter customer data on the `Customer_Data` worksheet (Customer ID, Income Risk, Credit Risk, Employment Risk, Loan Risk)
3. Review the risk weights and thresholds on the `Risk_Criteria` worksheet
4. The `Risk_Model` worksheet will automatically calculate the weighted total risk level and loan decision
5. Examine the `Dashboard` worksheet for risk summary and customer assessment
6. Adjust factor weights on the `Risk_Criteria` worksheet to reflect changing credit policy
7. Do not modify formula cells or weight assignments without understanding the risk methodology

### Assumptions and Limitations
- Scoring accuracy depends on quality and completeness of factor input data
- Weight thresholds are calibrated for the specific lending segment and may not generalize
- Four-factor model provides a simplified assessment; real-world credit risk has many additional dimensions
- Risk levels are probabilistic indicators, not guarantees of repayment
- Model is designed for educational and analytical purposes; do not rely solely for loan decisions

### Skills Demonstrated
- Credit risk assessment and scoring
- Weighted aggregate calculation
- Excel-based model building
- Risk factor analysis and classification
- Data-driven decision support

### Project Files
- `Customer Credit Risk Scoring Model.xlsx` — Complete 4-worksheet credit risk scoring model

---

*This model was developed as part of MBA Finance coursework and demonstrates proficiency in Excel-based credit analysis and risk scoring techniques.*