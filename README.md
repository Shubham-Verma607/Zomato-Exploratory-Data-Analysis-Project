# Zomato Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on performing Exploratory Data Analysis (EDA) on a Zomato restaurant dataset using Python. The analysis explores restaurant types, customer votes, ratings, table booking availability, approximate costs, and online/offline ordering patterns to identify useful insights.

## Objectives
- Understand the structure and characteristics of the dataset.
- Clean and prepare data for analysis.
- Analyze restaurant ratings and customer votes.
- Explore table booking and online ordering availability.
- Compare restaurant categories based on ratings and approximate costs.
- Identify patterns and trends through data visualization.

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
The dataset contains **148 rows and 7 columns**, with information about restaurants, ratings, customer votes, ordering options, and approximate costs.

### Dataset Columns
- Restaurant Name
- Online_Order
- Book_Table
- Rate
- Votes
- Approx_Cost (For Two People)
- Listed_In(Type)

## Data Cleaning & Preparation
The following data-cleaning steps were performed:

1. Converted the restaurant rating column into a numeric data type by removing `/5`.
2. Standardized column names by converting them to lowercase.
3. Renamed `approx_cost(for two people)` to `approx_cost`.
4. Checked the dataset for missing values.
5. Checked for duplicate records.

## Exploratory Data Analysis (EDA)

The following 11 business questions were explored:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which type of restaurant do the majority of customers order from?
7. What rating do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Which order mode, online or offline, gets better ratings?
10. Which restaurant types have more online and offline ordering records?
11. Which restaurant type has the highest number of offline-ordering records?

## Key Findings

- **Restaurant Category:** Dining is the most common restaurant type, with 110 records.
- **Table Booking:** Only 8 restaurants (5.4%) offer table booking, while 140 (94.6%) do not.
- **Top Voted Restaurant:** Empire Restaurant received the highest number of votes (4,884), followed by Meghana Foods (4,401).
- **Ratings and Votes:** The analysis shows a positive relationship between restaurant ratings and customer votes.
- **Average Rating:** The Other category has the highest average rating of approximately 3.91.
- **Most Common Rating:** The most frequently received restaurant rating is 3.8.
- **Average Cost:** Buffet restaurants have the highest average approximate cost for two people (671.43).
- **Online vs Offline Ratings:** Restaurants offering online ordering have a higher average rating than those without online ordering.
- **Ordering Preferences:** Dining restaurants have the highest number of records in both online and offline ordering.
- **Offline Ordering:** Dining has the highest number of offline-ordering records (77), followed by Cafes (8), Buffet (3), and Other (2).

## Conclusion

This exploratory data analysis provides insights into restaurant categories, customer preferences, ratings, votes, pricing, and ordering patterns.

The analysis shows that Dining is the most common restaurant category, Buffet has the highest average cost, and restaurants offering online ordering have higher average ratings in the analyzed dataset.

This project helped strengthen practical skills in data cleaning, data manipulation, grouping, aggregation, and visualization using Python libraries.

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Domain:** Food & Restaurant Industry  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn
