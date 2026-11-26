# Amazon Laptop Web Scraping and EDA

## Project Overview

This project focuses on scraping laptop product data from Amazon, cleaning the collected data, and performing Exploratory Data Analysis (EDA) using Python.

The project helps to understand laptop prices, ratings, brands, RAM, storage, colors, and processors available in the scraped dataset.

## Technologies Used

- Python
- Requests
- BeautifulSoup
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Web Scraping
2. Data Collection
3. Data Cleaning
4. Exploratory Data Analysis
5. Data Visualization

## Dataset

The laptop data was collected through web scraping.

The dataset contains the following columns:

- `title` – Laptop product name
- `price` – Laptop price
- `rating` – Customer rating
- `brand` – Laptop brand
- `ram` – RAM capacity
- `storage` – Storage capacity
- `color` – Laptop color
- `processor` – Processor type

## Data Cleaning

The following data cleaning steps were performed:

- Removed duplicate records
- Handled missing values
- Replaced `N/A` values with `Unknown`
- Converted price values into numeric format
- Converted rating values into numeric format
- Handled invalid rating values
- Filled missing ratings using the median
- Cleaned RAM and storage values
- Removed unnecessary columns

## Exploratory Data Analysis

The following visualizations were created:

1. Number of Laptops by Brand
2. Laptop Price Distribution
3. Laptop Rating Distribution
4. Average Laptop Price by Brand
5. Laptop Price vs Rating
6. Number of Laptops by RAM
7. Number of Laptops by Storage
8. Average Rating by Brand
9. Average Laptop Price by RAM
10. Top 10 Most Expensive Laptops

## Key Insights

- The dataset contains laptops from multiple brands.
- Laptop prices vary across different products and brands.
- Different RAM and storage configurations are available.
- Laptop ratings vary across products.
- Price and rating can be compared to understand their relationship.
- Some brands have higher average prices than otherrs.

## Project Files

```text
Amazon-Laptop-Scraping-EDA/
│
├── Amazon_Laptop_Scraping_EDA.ipynb
├── amz2_raw_data.csv
├── amz2_cleaned_data.csv
└── README.md
