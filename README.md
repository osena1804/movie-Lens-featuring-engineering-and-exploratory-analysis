# movie-Lens-featuring-engineering-and-exploratory-analysis
Feature engineering &amp; EDA on MovieLens to uncover rating trends, genre patterns &amp; support recommender systems.

**Author:** Linda Osena  
**Tools Used:** Python, pandas, matplotlib, Jupyter Notebook  
**Dataset:** [MovieLens Latest Small](https://grouplens.org/datasets/movielens/)  

## 📌 Objective

This project enhances the MovieLens dataset through feature engineering and exploratory data analysis (EDA) to uncover patterns in user ratings, genre complexity, and temporal trends. The goal is to prepare the data for intelligent recommendation systems and clustering models.

## 🧹 Data Preparation

- Loaded and merged `ratings.csv`, `movies.csv`, `tags.csv`, and `links.csv`
- Handled missing values strategically:
  - Created `has_tag` to capture user engagement
  - Retained missing `tmdbId` entries (13 rows) as non-critical
  - Dropped unused timestamp columns after converting to datetime
- Preserved all rows to maintain dataset integrity

## 🛠️ Feature Engineering

| Feature         | Description                                                                 |
|----------------|-------------------------------------------------------------------------------|
| `released_year` | Extracted from movie titles for trend analysis                              |
| `genre_count`   | Measures genre complexity for clustering and preference modeling            |
| `is_multi_genre`| Flags movies with multiple genres                                            |
| `title_length`  | Supports NLP-based filtering and memorability analysis                      |
| `has_tag`       | Indicates user engagement through tagging                                    |
| `decade`        | Enables decade-level trend analysis for storytelling and segmentation        |

## 📊 Exploratory Data Analysis

- **Total Ratings:** 279,957  
- **Unique Users:** 610  
- **Unique Movies:** 9,742  
- **Rating Scale:** 0.5 to 5.0

### 🔍 Key Insights

1. **Ratings Distribution:** Skewed toward positive ratings (3.0–5.0), suggesting selective user engagement  
2. **Genre Trends:** Film-Noir, War, and Documentary receive highest average ratings  
3. **Genre Complexity:** Movies with 2–4 genres tend to score higher, indicating balanced storytelling  
4. **Decade Trends:** Movies from the 1940s–1960s show higher average ratings  
5. **Title Length:** No strong correlation, but shorter titles cluster around higher ratings  
6. **Tagged Movies:** Tagged movies average 3.7 vs. 3.5 for untagged—suggesting engagement boosts appreciation

## 🤖 Relevance to Recommendation Systems

- Enables genre-based filtering and clustering  
- Supports temporal segmentation (e.g., by decade or release year)  
- Incorporates user engagement signals like tags  
- Allows for content-based recommendations using title length and genre complexity

## 📈 Visualizations

- Histogram of ratings  
- Bar charts for genre and decade trends  
- Line and scatter plots for genre complexity and title length  
- Tag-based rating comparison

## ⚠️ Limitations

- Sparse tagging data (99,000+ missing entries)  
- Small sample sizes in older decades  
- No demographic data for personalized recommendations  
- Ratings skewed toward positive values

## 🚀 Future Work

- Build a content-based recommender using engineered features  
- Apply clustering to identify viewer segments  
- Integrate external APIs using `tmdbId` for richer metadata

---

