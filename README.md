# Google Play Store App Insights Analysis

## Project Overview

This project analyzes Google Play Store applications and user reviews to uncover meaningful patterns in app ratings, installations, pricing, app size, user engagement and sentiment.

The objective is to generate actionable business insights that support app development strategies, improve user experience and identify market opportunities.

## Business Objectives

- Identify high-performing app categories and genres.
- Understand factors associated with app ratings and popularity.
- Compare free and paid applications.
- Analyze relationships between app size, price, reviews and installations.
- Evaluate user sentiment and identify common review themes.
- Provide data-driven business recommendations.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python 3.9.6 | Programming and data analysis |
| Pandas | Data cleaning and manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |
| VS Code | Development environment |

## Dataset Overview

| Dataset | Rows | Columns |
|---|---:|---:|
| Google Play Store Apps | 10,841 | 13 |
| Google Play Store User Reviews | 64,295 | 5 |

## Project Methodology

1. Data loading and inspection
2. Handling missing values
3. Data type conversion
4. Duplicate removal
5. Text standardization and date formatting
6. Exploratory data analysis
7. Statistical and correlation analysis
8. Sentiment and review theme analysis
9. Business recommendations

## Key Findings

- The cleaned dataset contains 9,659 app records across 33 categories.
- The average app rating is 4.17 out of 5.
- Free applications dominate the dataset.
- Game, Communication and Tools lead in aggregate reported install thresholds.
- Events has the highest average category rating.
- App size, price and installations exhibit weak linear relationships with app ratings.
- High-rated applications receive a greater proportion of positive reviews.
- Performance-related keywords are more common in reviews of lower-rated apps.

## Visualizations

- App size distribution histogram
- App ratings by content rating boxplot
- App size versus installations scatter plot
- Historical app update trend
- Average rating by installation group bar chart

## Project Deliverables

- [Python Analysis Notebook](EDA01.ipynb)
- [Final Business Analysis Report](EDA01%20-%20Final%20Report.docx)

The notebook includes solutions to 25 analytical questions covering basic, intermediate and advanced data analysis.

## How to Run

Install the required libraries using:

`python3 -m pip install pandas==2.2.3 matplotlib==3.9.4 seaborn==0.13.2 ipykernel==6.29.5`

Download the two CSV datasets from the source below and place them inside a folder named `datasets`. Open the notebook in VS Code or Jupyter Notebook, select the Python environment and run all cells sequentially.

## Dataset Source

[Google Play Store Apps – Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps)

## Limitations

The analysis is based on historical data. Installation figures represent reported minimum thresholds, update histories are incomplete, and observed correlations do not establish causation.

## Conclusion

The analysis demonstrates how data cleaning, statistical analysis, visualization and sentiment analysis can support informed business decisions in the mobile application industry.
