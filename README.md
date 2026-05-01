# Amazon Prime Titles Data Analysis

## Overview
This project performs an exploratory data analysis (EDA) on the Amazon Prime Titles dataset.  
The goal is to explore the dataset, clean the data, perform preprocessing, create visualizations, and apply feature engineering techniques.

## Dataset
The dataset contains information about titles available on Amazon Prime, including:
- Title
- Type (Movie or TV Show)
- Director
- Cast
- Release Year
- Duration
- Rating
- Genre

## Project Steps

### 1. Exploratory Data Analysis (EDA)
- Examined dataset structure
- Checked missing values
- Checked duplicate rows
- Analyzed distributions of key features

### 2. Data Cleaning
- Removed columns with excessive missing values
- Filled missing values in director, cast, and rating
- Verified that no missing values remain

### 3. Data Visualization
Several visualizations were created including:
- Pie chart of content types
- Box plot of release years
- Line chart of titles released per year
- Multi-line comparison of Movies vs TV Shows
- Scatter plot of duration vs release year
- Error bar chart of average duration
- Interactive Plotly visualization

### 4. Preprocessing
- Converted categorical variables to numerical values
- Applied standardization to numeric features

### 5. Feature Engineering
Created new features such as:
- Number of cast members
- Number of genres
- Content age
- Release decade
- Log-transformed duration
- Average duration by content type

### 6. Feature Selection
Used Mutual Information to evaluate feature importance relative to the target variable.

### 7. Dimensionality Reduction
Applied Principal Component Analysis (PCA) to reduce feature dimensionality while preserving most of the variance.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- Jupyter Notebook

## Repository Contents
- `amazon_prime_titles.zip` → Dataset and Main project notebook
- `README.md` → Project description

## Author
Student project for the **ADS 2026 course assignment**
Raha Jahed 400109521
Spring of 1405
