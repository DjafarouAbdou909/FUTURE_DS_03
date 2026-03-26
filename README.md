# E-commerce Conversion Funnel Analysis

## Project Overview

The objective of this project is to analyze the user journey in an e-commerce environment in order to identify friction points that prevent users from converting.

By examining user behavior, conversion funnel stages, and product interactions, this project aims to provide actionable insights to improve conversion performance.

## Key Questions

This analysis focuses on answering the following questions:

* At which stage do users abandon the conversion process?
* Which steps in the funnel show the highest drop-off?
* What are the main causes of low conversion rates?
* Which parts of the user journey require priority optimization?


## Data Cleaning

The following preprocessing steps were applied:

* Removal of missing values (`dropna()`)
* Removal of duplicate rows
* Conversion of `event_time` to datetime format

A clean dataset (`df_clean`) was created for reliable analysis.

## Conversion Funnel Analysis

The conversion funnel was structured into three main stages:

1. **View**
2. **Add to Cart**
3. **Purchase**

### Key Results

* Only **2.2%** of views lead to add-to-cart
* Around **77.8%** of carts lead to purchase

### Insight

* Major drop-off occurs at the **view → cart** stage
* Checkout process is **efficient**
* The main issue is converting visitors into buyers


## Visualizations

The project includes several visual analyses:

* Conversion funnel chart
* Distribution of views per user
* Price distribution by event type (boxplot)
* Missing values visualization


## User Behavior Analysis

Users were classified into three categories:

* **Visitor**: only views products
* **Interested**: adds products to cart
* **Buyer**: completes purchases

This segmentation helps understand different engagement levels.


## Price Analysis

Key findings:

* Purchased products have a slightly higher average price than viewed products
* Price is **not a major barrier** to purchase
* Users do not necessarily prefer cheaper products

uggests the presence of **high-value customers**

## Key Insights

* The biggest friction point is at the **beginning of the funnel**
* Product pages may lack:

  * attractiveness
  * trust signals
  * clear value proposition
* Once users add to cart, they are highly likely to purchase

## Recommendations

Based on the analysis:

* Improve product pages (images, descriptions, UX)
* Optimize call-to-action (CTA)
* Use personalization or recommendations
* Implement retargeting strategies for visitors


## Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Missingno


## Installation

git clone https://github.com/your-username/your-repo.git
cd your-repo
pip install -r requirements.txt

## Future Improvements

* Add machine learning models for conversion prediction
* Perform user segmentation (clustering)
* Analyze marketing channels
* Build a dashboard (Power BI / Streamlit)


##  Author

**Djafarou Abdou**

* Passionate about Data Science & AI
* Focused on solving real-world problems using data


## ⭐️ If you like this project

Give it a ⭐️ on GitHub and feel free to connect!
