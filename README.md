# Scraping and Analyzing Property House

## Overview

Scraping and Analyzing Property House is a Data Analytics project that collects real-world house listing data from **Rumah123** and analyzes it using descriptive and inferential statistics. The project was developed to help understand the fair price range of houses in Bekasi and the factors that most influence house prices, supporting smarter property buying and selling decisions.

The data is collected using **Web Scraping** with Selenium and BeautifulSoup, then cleaned, normalized, and analyzed using statistical methods such as skewness, kurtosis, correlation, confidence intervals, and hypothesis testing with Python.

---

# Repository Structure

```
Scraping-and-Analyzing-Property-House/
│
├── P0G3_Muhammad_Raifky.ipynb              # Web scraping, data cleaning, and statistical analysis
├── P0G3_data_Muhammad_Raifky_Leditho.csv   # Scraped raw dataset
└── README.md
```

---

# Problem Background

Buying a house is a major financial decision, yet many buyers do not have a clear picture of what a fair price actually looks like or which property attributes drive that price up. Public listing data is often scattered across pages and needs to be collected and cleaned before it can be used for analysis.

This project addresses that gap by scraping house listing data for the Bekasi area from Rumah123, cleaning it into an analyzable format, and applying statistical analysis to answer practical questions a prospective home buyer would ask, such as what a fair price range looks like and whether certain features (like a carport) are worth paying extra for.

---

# Objectives

- Collect house listing data (price, location, bedrooms, bathrooms, garage, land area, building area) from Rumah123 via web scraping.
- Clean and normalize the raw scraped data into a usable numerical format.
- Compute descriptive statistics (mean, median, standard deviation, skewness, kurtosis) for all numerical columns.
- Estimate a fair house price range in Bekasi using confidence intervals.
- Test whether houses with a carport are significantly more expensive than those without.
- Determine whether land area or building area has a stronger relationship with house price.
- Translate the statistical findings into practical, business-relevant recommendations.

---

# Analytics Workflow

```
Rumah123 Website (Bekasi Listings)
        │
        ▼
Web Scraping
(Selenium & BeautifulSoup)
        │
        ▼
Data Cleaning & Normalization
(Price formatting, missing value check)
        │
        ▼
Descriptive Statistics
(Mean, Median, Std Dev, Skewness, Kurtosis)
        │
        ▼
Problem Statement & SMART Analysis
        │
        ▼
Inferential Statistics
(Confidence Interval, T-Test, Spearman Correlation)
        │
        ▼
Business Insight & Recommendation
```

---

# Dataset

The dataset was scraped directly from house listing pages on Rumah123 for the Bekasi area (10 pages of listings), with the following columns:

- **Harga** – house price (cleaned into numeric IDR value)
- **Lokasi** – property location
- **Kamar_Tidur** – number of bedrooms
- **Kamar_Mandi** – number of bathrooms
- **Garasi** – number of garage/carport spaces
- **Luas_Tanah** – land area (m²)
- **Luas_Bangunan** – building area (m²)

The preprocessing pipeline includes:

- Extracting raw text fields from HTML using BeautifulSoup
- Cleaning the `Harga` column (removing "Rp", "Miliar", "Juta", and converting to a numeric value)
- Checking and validating data types for each column
- Checking for missing values

---

# Statistical Analysis

The analysis was guided by a clear **Problem Statement** and structured using a **SMART framework** (Specific, Measurable, Achievable, Relevant, Time-Bound), focused on understanding how building area relates to house price.

Key analyses performed:

- **Descriptive statistics** (mean, median, standard deviation, skewness, kurtosis) for all numerical columns to understand data distribution and detect outliers.
- **95% Confidence Interval** on house price to estimate a fair price range for houses in Bekasi.
- **Independent T-Test** comparing house prices with and without a carport, to test whether the price difference is statistically significant.
- **Spearman Correlation** between house price and both land area and building area, to determine which feature has a stronger influence on price.

---

# Key Findings

- **Price distribution**: House prices in Bekasi are right-skewed (skewness ≈ 3.39, kurtosis ≈ 16.34), indicating a small number of very expensive houses (outliers) alongside many more affordably priced ones.
- **Fair price range**: Using a 95% confidence interval, the fair average house price in Bekasi falls between approximately **Rp 1.22 billion and Rp 1.60 billion**.
- **Carport premium**: Houses with a carport are statistically significantly more expensive than houses without one (p-value < 0.05), meaning the carport does add measurable value to a property's price.
- **Land vs. building area**: Building area has a stronger correlation with price (ρ ≈ 0.71) compared to land area (ρ ≈ 0.62), suggesting building area is a more influential price driver, though land area still matters depending on buyer needs.

---

# Technologies

### Programming Language

- Python

### Web Scraping

- Selenium
- BeautifulSoup
- Requests / lxml

### Statistical Analysis

- SciPy (t-test, Spearman correlation, normal distribution)
- NumPy

### Data Processing

- Pandas

### Development Environment

- Jupyter Notebook / Google Colab
- Git
- GitHub

---

# Future Improvements

Possible future enhancements include:

- Expand scraping coverage to more pages, cities, or property listing platforms for a larger, more representative dataset.
- Handle outliers more robustly (e.g., winsorization or log transformation) before statistical testing.
- Build a regression model to predict house price based on multiple features simultaneously.
- Automate the scraping process on a schedule to track price trends over time.
- Visualize findings in an interactive dashboard for buyers and agents.

---

# Business Impact

This project demonstrates how web scraping and statistical analysis can support smarter property decisions by:

- Providing a data-driven estimate of fair house prices in a specific area.
- Quantifying the price premium associated with specific property features.
- Identifying which property attributes most strongly influence price.
- Supporting buyers, sellers, and agents with evidence-based pricing and investment strategy.

---

# Author

**Muhammad Raifky Leditho**

Machine Learning | Artificial Intelligence | Data Science
