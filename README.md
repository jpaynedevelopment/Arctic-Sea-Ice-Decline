# Arctic Sea Ice Decline: Linear Regression of March and September Trends

This project analyzes **Arctic sea ice extent** using monthly mean data from March and September. 
The analysis applies **ordinary least squares (OLS) regression** to quantify long-term trends, compare seasonal differences, and predict when sea ice could potentially disappear. 
Visualizations are created for both raw values and anomalies to highlight the differences in behavior between winter and summer ice.

## Project Goals
- Extract March and September mean ice extent from the dataset
- Fit linear regression models to both seasonal datasets
- Compute slope, intercept, R², and p-values to evaluate trend strength
- Generate predictions for potential ice-free conditions
- Visualize raw trends and anomalies for clearer comparison

## Data
The dataset comes from `data_79_21.csv`, containing Arctic sea ice extent measurements from 1979–2021.  
For this analysis, we focus on:
- **March (winter maximum)** monthly means  
- **September (summer minimum)** monthly means  

Anomalies are calculated as deviations from the long-term mean, making seasonal differences easier to compare.

## How It Works
- `get_Mar_Sept_frame()` extracts March and September means into a tidy DataFrame  
- `get_ols_parameters()` fits OLS regression and returns slope, intercept, R², and p-value  
- `make_prediction()` estimates when ice extent may reach zero based on regression lines  
- `make_fig_1()` and `make_fig_2()` generate professional plots of raw data and anomalies  
- `main()` ties everything together: builds data, runs regressions, makes predictions, and produces plots

## Requirements
```bash
pip install pandas matplotlib statsmodels numpy
```

## To Run
- Open `hw7_portfolio_ready.ipynb` in Jupyter Notebook  
- Run all cells to reproduce the analysis and visualizations  

## Results & Insights
- **September ice is declining faster** than March ice, reflecting stronger summer melt.  
- Regression fits indicate statistically significant trends, with high R² values.  
- Linear projections suggest a potential disappearance of September ice within this century.  
- **Limitations:** Climate change is nonlinear and influenced by external variables; linear regression provides an illustrative but simplified forecast.  

## Files
- `arctic_sea_ice_decline.ipynb` — polished notebook with analysis, code, and visualizations  
- `data_79_21.csv` — Arctic sea ice dataset (1979–2021)  