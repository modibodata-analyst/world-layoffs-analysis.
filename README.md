# World Layoffs Analysis

An end-to-end analysis of global company layoffs (2020-2023): cleaning the data in SQL, exploring it, and presenting the findings in an interactive Power BI dashboard.

## Problem
Raw layoff data had duplicates, inconsistent names and missing values, which made it unreliable. The goal was to clean it, find patterns, and present them in a way that is easy to understand.

## Project steps

### 1. Data cleaning (SQL)
- Removed duplicate records
- Standardised data (company names, industries, countries, dates)
- Handled null and blank values
- File: `Data cleaning.sql`

### 2. Exploratory data analysis (SQL)
- Explored layoffs by industry, country, company stage and time
- File: `world_layoffs_eda.sql`

### 3. Dashboard (Power BI)
- Interactive dashboard showing layoffs by industry, country, company stage and time
- Files: `world-layoff-powerBI project.pbix`, `dashboard.png`

## Dashboard preview
![Dashboard](dashboard.png)

## Key findings
- Scale: 383,320 employees were laid off across 1,991 layoff events, affecting 1,628 companies.
- By country: The United States is far ahead with about 256,420 employees laid off, followed by India (about 35,793), the Netherlands (about 17,220) and Sweden (about 11,264).
- Over time: Layoffs stayed low through 2020 and 2021, then rose sharply in 2022 and peaked in early 2023, at about 84,714 in a single month.
- By industry: Consumer (about 45,182) and Retail (about 43,613) lost the most employees, followed by Other, Transportation and Finance.
- Funding: Well-funded companies were affected too. Netflix tops the funds-raised chart at around 487,600 million, followed by Uber and WeWork.

## Tools
SQL, Power BI
