# Uber Ride Bookings - Exploratory Data Analysis

A comprehensive Exploratory Data Analysis (EDA) on Uber's 2024 ride-sharing dataset containing 150,000 booking records. The analysis uncovers insights into booking patterns, vehicle performance, revenue streams, cancellation behaviors, and customer satisfaction metrics.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1jg8VWILW-I7drEktsNMNha-PvvIriTLc)

---

## Objective

Perform EDA on the Uber dataset that contains detailed ride-sharing data from Uber operations for the year 2024, providing insights into booking patterns, vehicle performance, revenue streams, cancellation behaviors, and customer satisfaction metrics.

---

## Dataset

**Uber Data Analytics Dashboard** - NCR Ride Bookings 2024

| Property | Value |
|----------|-------|
| Total Records | 150,000 |
| Total Features | 21 |
| Duplicates | 0 |
| Source | [Kaggle - Uber Data Analytics](https://www.kaggle.com/datasets/nidhisharma25/uber-ride-bookings-ncr-2024) |

**Key columns:** Date, Time, Booking ID, Booking Status, Customer ID, Vehicle Type, Pickup Location, Drop Location, Ride Distance, Booking Value, Payment Method, Driver Ratings, Customer Rating, Avg VTAT, Avg CTAT

---

## Analysis Pipeline

```
Load Dataset (150,000 rows × 21 cols)
        ↓
Basic Data Exploration (shape, info, describe)
        ↓
Handle Missing Values (median for numeric, mode for categorical)
        ↓
Handle Duplicates (0 found)
        ↓
Outlier Detection & Removal (IQR method)
        ↓
Univariate Analysis (Vehicle Type distribution, Booking Value histogram)
        ↓
Bivariate Analysis (Booking Value vs Payment Method, Ride Distance vs Booking Value)
        ↓
Data Normalization & Standardization (MinMaxScaler + StandardScaler)
```

---

## Key Analyses

### Missing Value Treatment
- Numeric columns (Avg VTAT, Avg CTAT) → filled with **median**
- Categorical columns (Pickup Location, Drop Location) → filled with **mode**
- Dropped non-analytical ID columns (Booking ID, Customer ID)

### Outlier Detection
Used **IQR (Interquartile Range)** method to detect and remove outliers in Avg VTAT and Avg CTAT columns.

### Univariate Analysis - Vehicle Type Distribution

| Vehicle Type | Approx. Bookings |
|-------------|-----------------|
| Auto | ~37,000 (most popular) |
| Go Mini | ~29,000 |
| Go Sedan | ~27,000 |
| Bike | ~22,000 |
| Premier Sedan | ~18,000 |
| eBike | ~10,500 |
| Uber XL | ~4,500 (least popular) |

### Bivariate Analysis - Booking Value by Payment Method

| Payment Method | Avg Booking Value |
|---------------|------------------|
| UPI | ~₹510 |
| Debit Card | ~₹510 |
| Cash | ~₹510 |
| Uber Wallet | ~₹505 |
| Credit Card | ~₹510 |

> All payment methods show nearly identical average booking values (~₹510), indicating no payment preference bias in pricing.

### Normalization & Standardization
- Applied MinMaxScaler on Driver & Customer Ratings
- Applied StandardScaler for standardization

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3 |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Preprocessing | Scikit-learn (MinMaxScaler, StandardScaler) |
| Environment | Google Colab |

---

## Project Structure

```
uber-eda/
├── uber_eda.ipynb    # Main notebook with full EDA pipeline
├── README.md         # Project documentation
└── .gitignore        # Excludes sensitive files (e.g., kaggle.json)
```

---

## Getting Started

### 1. Open in Google Colab

Click the badge above.

### 2. Upload Kaggle credentials

Upload your kaggle.json to the Colab file browser to download the dataset automatically.

### 3. Run all cells

**Runtime → Run all** - the notebook handles everything from data loading to visualization automatically.

---

## Key Observations

- The dataset contains **150,000 records** with no duplicate entries
- **Auto** is the most booked vehicle type (~37,000 bookings), **Uber XL** the least (~4,500)
- All **5 payment methods** show nearly equal average booking values (~₹510) — no pricing bias
- Missing values were present in Avg VTAT, Avg CTAT, Pickup Location and Drop Location
- Booking statuses include: Completed, Incomplete, and No Driver Found

---

## Author

**Samya Laddha** - [GitHub](https://github.com/SamyaLaddha)

---

## Acknowledgements

- [Uber Data Analytics Dashboard Dataset](https://www.kaggle.com/datasets/nidhisharma25/uber-ride-bookings-ncr-2024) on Kaggle
- [Seaborn](https://seaborn.pydata.org/) and [Matplotlib](https://matplotlib.org/) for visualizations
