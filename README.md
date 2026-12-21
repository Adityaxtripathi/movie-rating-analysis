# Movie Rating Analysis & Visualization

## Project Objective
An exploratory data analysis (EDA) project built in Python to clean, analyze, and visualize a dataset of **800 movies** (2000–2025). The goal is to uncover rating trends across genres, directors, release years, production budgets, and box-office revenues.

## Dataset
- **File:** `data/movie_ratings_analysis_synthetic_dataset.csv`
- **Size:** 800 rows × 7 columns (`Movie_Title`, `Year`, `Genre`, `Director`, `Rating`, `Budget_Million_USD`, `Revenue_Million_USD`)
- **Missing Values Handled:**
  - `Genre` (12 missing) & `Director` (16 missing) → Filled with `'unknown'`
  - `Rating` (20 missing), `Budget_Million_USD` (28 missing), & `Revenue_Million_USD` (24 missing) → Imputed using **median** values
  - Converted `Year` column to `int` type

## Technologies Used
- **Python**
- **Pandas & NumPy** (data loading, cleaning, median imputation, grouping & aggregation)
- **Matplotlib** (bar charts, line plot, scatter plots, horizontal bar chart)
- **Google Colab**

## Project Structure
~~~text
movie_rating_analysis/
├── data/
│   └── movie_ratings_analysis_synthetic_dataset.csv
├── images/
│   ├── average_rating_by_genre.png
│   ├── budget_revenue_vs_rating.png
│   ├── rating_trends_over_time.png
│   ├── top_10_movies.png
│   └── top_directors_rating.png
├── Movie_Ratings_Analysis.ipynb
└── README.md
~~~

## Analysis Performed
- Inspected dataset shape, column data types, and missing value counts.
- Cleaned missing categorical and numerical values using constant fill (`'unknown'`) and median imputation.
- Calculated average rating, budget, and revenue grouped by **Genre**.
- Aggregated **Director** performance (`Avg_Rating` and `Total_Movies`) and filtered for directors with at least **10 movies**.
- Tracked yearly average movie rating trends from **2000 to 2025**.
- Examined relationships between **Budget vs. Rating** and **Revenue vs. Rating**.
- Identified the **Top 10 Highest-Rated Movies** in the dataset.

## Key Findings & Visuals

### 1. Average Rating by Genre
![Average Rating by Genre](images/average_rating_by_genre.png)
*Insight:* Compares average ratings (0–10 scale) across genres to highlight the highest- and lowest-rated movie categories.

### 2. Top 10 Directors by Average Rating (Min. 10 Movies)
![Top 10 Directors by Average Rating](images/top_directors_rating.png)
*Insight:* Highlights directors with at least 10 films who maintain the highest average audience ratings.

### 3. Movie Rating Trends Over Time (2000–2025)
![Movie Rating Trends Over Time](images/rating_trends_over_time.png)
*Insight:* Tracks year-over-year fluctuations in average movie ratings from 2000 to 2025.

### 4. Budget vs. Rating & Revenue vs. Rating
![Budget and Revenue vs Rating](images/budget_revenue_vs_rating.png)
*Insight:* Shows how production budgets and box-office revenues relate to movie ratings across the 800 titles.

### 5. Top 10 Highest-Rated Movies
![Top 10 Highest-Rated Movies](images/top_10_movies.png)
*Insight:* Displays the top 10 highest-scoring titles in the dataset based on viewer ratings.

## How to Run
1. Clone the repository:
~~~bash
git clone https://github.com/Adityaxtripathi/movie-rating-analysis.git
~~~
2. Open `Movie_Ratings_Analysis.ipynb` in **Google Colab** or **Jupyter Notebook**.
3. Ensure `movie_ratings_analysis_synthetic_dataset.csv` is in the working directory (or update the path to `data/movie_ratings_analysis_synthetic_dataset.csv`) and run all cells.

## Conclusion
This analysis demonstrates how Python, Pandas, and Matplotlib can transform raw, incomplete movie data into clear visual insights. Handling missing values with median imputation preserved the dataset's integrity, enabling reliable comparisons across genres, directors, time periods, and financial metrics.

## Future Scope
- Add a correlation heatmap and genre-wise ROI (Revenue vs. Budget) analysis.
- Build a predictive model for movie ratings using Scikit-learn.