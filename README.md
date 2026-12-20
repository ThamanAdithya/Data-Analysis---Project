# 🍽️ Zomato Restaurant Data Analysis | Python EDA

### Turning Restaurant Data into Meaningful Business Insights

An end-to-end Exploratory Data Analysis (EDA) project using Python to uncover patterns in restaurant categories, customer engagement, ratings, pricing, and online-ordering preferences.

---

## 📌 Project Overview

This project explores a Zomato restaurant dataset containing **148 restaurant records and 7 columns** to understand restaurant performance and customer preferences.

Using Python, Pandas, NumPy, Matplotlib, and Seaborn, I performed data cleaning, preprocessing, statistical analysis, and visualization to identify meaningful trends and business insights.

The analysis focuses on understanding what makes restaurant categories popular, how customer engagement relates to ratings, and how service availability differs across restaurants.

## 🎯 Business Objectives

- Understand restaurant category distribution.
- Identify restaurants with the highest customer engagement.
- Analyze customer ratings and voting patterns.
- Compare average ratings across restaurant categories.
- Examine online-ordering and table-booking availability.
- Analyze average dining costs across restaurant categories.
- Discover relationships between important restaurant attributes.
- Translate raw data into actionable insights through visualization.

## 🛠️ Tech Stack

| Technology | Application |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development environment |

## 📂 Dataset Information

The dataset contains 148 records and 7 columns.

| Column | Description |
|---|---|
| Restaurant Name | Restaurant name |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Customer rating out of 5 |
| Votes | Total customer votes |
| Approx_Cost (For Two People) | Estimated dining cost |
| Listed_In(Type) | Restaurant category |

## 🔍 Project Workflow

**01 — Data Loading & Inspection**
- Imported the required Python libraries.
- Loaded the CSV dataset using Pandas.
- Examined dataset dimensions, structure, and statistical summaries.

**02 — Data Cleaning & Preprocessing**
- Converted restaurant ratings into numerical values.
- Standardized column names.
- Renamed the cost column for easier analysis.
- Checked missing values and duplicate records.

**03 — Exploratory Data Analysis**
- Applied grouping and aggregation.
- Compared restaurant categories.
- Identified top-performing restaurants.
- Analyzed customer ratings and votes.
- Examined service availability.
- Created pivot tables and heatmaps.

**04 — Data Visualization**
- Bar charts
- Pie charts
- Histograms
- Scatter plots
- Box plots
- Heatmaps

## 📊 Key Findings & Business Insights

Here are some of the most interesting findings from the analysis:

| Analysis | Key Finding |
|---|---|
| Most Common Category | Dining — 110 restaurants (74.3%) |
| Highest Customer Votes | Dining — 20,363 votes |
| Most Voted Restaurant | Empire Restaurant — 4,884 votes |
| Highest Average Rating | Other — 3.91/5 |
| Overall Average Rating | 3.63/5 |
| Table Booking Availability | Only 5.4% |
| Highest Average Cost | Buffet — 671.43 |
| Rating & Votes Correlation | Approximately 0.49 |

### 📈 1. Restaurant Category Distribution
Dining restaurants account for approximately 74.3% of the dataset, making them the dominant restaurant category.

### ⭐ 2. Customer Engagement
Dining restaurants received the highest total customer votes, with 20,363 votes.

### 🏆 3. Most Voted Restaurants
- Empire Restaurant — 4,884 votes
- Meghana Foods — 4,401 votes

### 📉 4. Ratings & Customer Votes
The analysis identified a moderate positive correlation of approximately 0.49 between restaurant ratings and customer votes.

### 💰 5. Average Dining Cost
Buffet restaurants recorded the highest average estimated cost for two people at approximately 671.43.

### 📦 6. Online Ordering Analysis
Restaurants offering online ordering had an average rating of approximately 3.86, compared with 3.49 for restaurants without online ordering.

### 📅 7. Table Booking Analysis
Only 8 out of 148 restaurants (5.4%) offered table-booking facilities.

### 🔥 8. Online Ordering by Restaurant Category
Dining restaurants had the highest number of records without online ordering, with 77 restaurants.

*Note: Cost units and currency should be confirmed from the original dataset before interpreting the cost values as monetary amounts.*

## 💡 Skills Demonstrated

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Data Aggregation & Grouping
- Statistical Analysis
- Correlation Analysis
- Data Visualization
- Pivot Table Analysis
- Business Insight Generation
- Python Programming

## ⚙️ Installation & Execution

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/Zomato-Data-Analysis.git
```

**Step 2: Navigate to the project directory**

```bash
cd Zomato-Data-Analysis
```

**Step 3: Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open the project notebook and run the cells to explore the analysis.

## 📁 Repository Structure

```text
Zomato-Data-Analysis/
│
├── Zomato_EDA.ipynb
├── zomato_data.csv
├── README.md
│
└── images/
    └── visualizations/
```

## 🎓 Conclusion

This project demonstrates how Python-based Exploratory Data Analysis can transform raw restaurant data into meaningful insights.

The analysis highlights the dominance of Dining restaurants, differences in customer engagement, variations in restaurant ratings, and limited table-booking availability.

It also provides practical experience in data cleaning, statistical analysis, visualization, and extracting business insights from structured datasets.

The findings are limited to the 148 records included in the dataset and should not be considered representative of all Zomato restaurants.

---

## 👨‍💻 About Me

**J. Thaman Adithya**

Aspiring Data Analyst | Python | SQL | Excel | Power BI

Interested in transforming data into insights and solving business problems through analytics.

⭐ If you find this project interesting, feel free to explore the repository!

