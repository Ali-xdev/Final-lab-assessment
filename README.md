# Final-lab-assessment
# Air Quality Data Analysis – Final Term Lab Assessment

**Course:** AI2203 – Programming for AI  
**Program:** BSAI-A  
**Semester:** 3rd Semester  
**Project:** Air Quality Data Analysis (India, 2015–2020)

## Project Overview
This project analyzes air pollution data from different cities in India using Python. It focuses on exploring air quality, handling missing values, performing statistical analysis, creating visualizations, and predicting PM2.5 levels using Linear Regression.

## Project Objectives
1. Load and explore the air quality dataset.
2. Identify and handle missing values.
3. Perform statistical analysis using NumPy.
4. Calculate average PM2.5 levels for different cities.
5. Identify cities with the highest air pollution.
6. Create four different data visualizations.
7. Train and evaluate a Linear Regression model.
8. Prepare the project for GitHub submission.

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- GitHub

## Dataset
**Dataset Name:** city_day.csv

The dataset contains air quality readings from 26 Indian cities between 2015 and 2020.

Important columns include:
- City
- Date
- PM2.5
- PM10
- NO2
- CO
- SO2
- O3

## Data Cleaning
- Checked missing values in the dataset.
- Removed pollutant columns with more than 50% missing values.
- Removed the Xylene column.
- Filled missing PM2.5 values using the median (48.57).
- Converted the Date column into datetime format.

## NumPy Analysis
Performed the following calculations:
- Mean
- Maximum
- Standard Deviation
- Boolean Masking
- Min-Max Scaling
- Count of readings above 100.

## Data Visualization
Four charts were created:

1. Line Chart – Daily PM2.5 in Delhi during 2019.
2. Bar Chart – Five cities with the highest average PM2.5.
3. Scatter Plot – Relationship between PM2.5 and PM10.
4. Histogram – Distribution of PM2.5 readings.

## Machine Learning Model
**Algorithm:** Linear Regression

**Input Features:**
- PM10
- NO2
- CO
- SO2
- O3

**Target Variable:** PM2.5

**Train-Test Split:**
- Training: 80%
- Testing: 20%

## Project Results

| Metric | Result |
|---|---:|
| Total Records | 29,531 |
| Total Cities | 26 |
| Average PM2.5 | 64.51 |
| Highest PM2.5 | 949.99 |
| Readings Above 100 | 4,417 |
| Highest Pollution City | Delhi |
| Delhi Average PM2.5 | 117.13 |
| R² Score | 0.7353 |
| Mean Absolute Error | 15.0525 |

## Project Files
- `Air_Quality_Final_Assessment_Solution.ipynb` – Complete Google Colab notebook.
- `Air_Quality_Final_Assessment_Solution.py` – Python source code.
- `city_day.csv` – Original dataset.
- `city_day.csv.zip` – Compressed dataset.
- `cleaned_city_day.csv` – Cleaned dataset.
- `readings_above_100.csv` – Readings above 100.
- `all_readings_sorted_by_PM25.csv` – Sorted pollution readings.
- `city_average_PM25.csv` – City-wise average PM2.5.
- `chart1_line_delhi_2019.png` – Line chart.
- `chart2_bar_five_worst_cities.png` – Bar chart.
- `chart3_scatter_pm25_pm10.png` – Scatter plot.
- `chart4_histogram_pm25.png` – Histogram.
- `results_summary.json` – Results in JSON format.
- `Results_Summary.txt` – Summary of analysis results.

## How to Run the Project
1. Download the project repository from GitHub.
2. Open Google Colab.
3. Upload `Air_Quality_Final_Assessment_Solution.ipynb`.
4. Upload `city_day.csv`.
5. Run all notebook cells from top to bottom.
6. View the analysis results, charts, and model evaluation.

## Conclusion
This project demonstrates how Python, data analysis, visualization, and Machine Learning can be used to study air pollution patterns and predict PM2.5 levels. It also provides practical experience with Pandas, NumPy, Matplotlib, and Scikit-learn.

## Author
AI2203 – Programming for AI  
BSAI-A | 3rd Semester
