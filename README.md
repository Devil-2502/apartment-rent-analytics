# Apartment Rent Analytics

Analysis of factors related to apartment rental prices in the US, from data cleaning and EDA to multiple linear regression.

Final group project for **Data Analysis and Visualization**, Ton Duc Thang University.

## Overview

- **Data:** [Apartment for Rent Classified](https://archive.ics.uci.edu/dataset/555/apartment+for+rent+classified) (UCI, 10K listings, CC BY 4.0)
- **Pipeline:** data preparation and EDA → probability distributions → hypothesis testing → correlation analysis → multiple linear regression
- **Modeling:** cross-validation for model selection, test-set evaluation, multicollinearity (VIF) and residual diagnostics

## Run

```bash
pip install -r requirements.txt
jupyter notebook Apartment_Rent_Analytics.ipynb
```

Open the notebook and run all cells. The dataset is included in the repository root.

## Repository structure

```
Apartment_Rent_Analytics.ipynb          Full analysis notebook
apartments_for_rent_classified_10K.csv  Dataset (UCI)
report/report.pdf                       Written report
```

## Team

Trương Huỳnh Hoài Bảo · Lê Trung Bảo · Chung Nguyễn Minh Trí · Đặng Vĩnh Quang · Nguyễn Hoàng Minh

**My role (Lê Trung Bảo):** probability distribution analysis of rent price and related variables.
