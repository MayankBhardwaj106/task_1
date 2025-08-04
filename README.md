# Customer Personality Analysis

## Project Overview

This project analyzes a marketing campaign dataset to understand customer behavior, demographics, and purchasing patterns. The goal is to extract insights that can help improve marketing strategies and customer targeting.

The dataset contains information about customers' personal details, purchase amounts across various product categories, response to marketing campaigns, and web/catalog/store activity.

## Dataset

- Source: [Marketing Campaign Dataset](https://www.kaggle.com/datasets/sdolezel/marketing-campaign)
- Format: CSV file with tab-separated values (`marketing_campaign.csv`)
- Number of records: 2,240 customers
- Number of columns: 29 features + calculated features

## Key Features

- Personal info: `ID`, `Year_Birth`, `Education`, `Marital_Status`, `Income`, `Kidhome`, `Teenhome`
- Customer engagement: `Recency`, `NumDealsPurchases`, `NumWebPurchases`, `NumCatalogPurchases`, `NumStorePurchases`, `NumWebVisitsMonth`
- Spending categories: `MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, `MntGoldProds`
- Campaign response indicators: `AcceptedCmp1` to `AcceptedCmp5`, `Response`
- Additional calculated fields: `Age`, `join_year`, `number_joined_years`, `total_amount`

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/customer-personality-analysis.git
   cd customer-personality-analysis
