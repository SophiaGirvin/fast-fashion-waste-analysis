
# Fast Fashion & Textile Waste Analysis

**Michigan State University | CMSE 201**

An exploratory statistical analysis of textile waste, clothing production, and environmental sustainability using Python and regression modeling.

## Project Overview

This project investigates relationships between fast fashion production, consumer behavior, and landfill waste using historical data from 2015–2024. Linear regression is used to explore potential waste trends through 2044.

## Technical Skills

- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Exploratory data analysis
- Correlation analysis
- Linear regression and forecasting
- Residual analysis

## Dataset

The original Kaggle dataset contains 3,000 observations and 25 variables. The analysis focuses on U.S.-based observations, with EPA resources providing additional environmental background.

## Key Findings

- Average landfill waste fluctuated considerably between 2015 and 2024.
- Clothing production and landfill waste showed a weak positive correlation of 0.246.
- Social media activity and sustainability scores showed no clear linear relationship with waste in the visualizations.
- The exploratory regression model projected a modest increase in average landfill waste through 2044.

## Data Visualizations

### Historical Waste Trends

![Waste trends](visuals/waste-trends.png)

### Production and Landfill Waste

![Production regression](visuals/production-regression.png)

### Correlation Analysis

![Correlation heatmap](visuals/correlation-heatmap.png)

### Residual Analysis

![Residual analysis](visuals/residual-analysis.png)

### Future Waste Forecast

![Waste forecast](visuals/waste-forecast.png)

## Limitations

- Limited historical period of 10 years
- Correlation does not establish causation
- Potential dataset and reporting limitations
- Future policy and consumer behavior changes are not modeled
- Forecasts are exploratory estimates, not validated predictions or official national landfill totals

## Running the Project

Install dependencies:

    pip install pandas numpy matplotlib scikit-learn jupyter

Open the Jupyter notebook with the CSV dataset in the same directory and execute the cells sequentially.

## Author

Sophia Girvin

Statistics Student | Michigan State University
