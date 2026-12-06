# Netflix Content Analysis (EDA)

Exploratory data analysis of the Netflix Movies and TV Shows catalog (November 2019 snapshot) using Python. The project looks at what kind of content Netflix has, when it was added, who it targets, and how long it runs.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14K5bhCBibnx4EeSf0jotkLv6cvXW73tg?usp=sharing)
## Dataset

- **File:** `netflix_titles_nov_2019.csv`
- **Source:** Kaggle, "Netflix Movies and TV Shows"
- **Columns:** `show_id`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`, `type`

## Tools Used

- Python 3
- pandas, NumPy
- Matplotlib, Seaborn
- Google Colab

## What I Did

1. **Data loading and cleaning**: handled missing values and converted `date_added` to datetime.
2. **Feature engineering**: created `year_added`, `month_added` and `duration_num` (numeric minutes or seasons extracted from `duration`).
3. **Visualizations**:
   - Movies vs TV Shows
   - Content added per year
   - Top 10 countries
   - Top 10 genres
   - Movie duration distribution
   - Content by rating
   - TV Shows by number of seasons
4. **Insights and conclusion** written at the end of the notebook.

## Key Findings

- **Movies outnumber TV Shows** in the catalog.
- **2019 was the peak year for additions**: 1,843 titles were added, followed by 2018 (1,629) and 2017 (1,184).
- **TV-MA is the most common rating** (1,937 titles), then TV-14 (1,593) and TV-PG (678), so the catalog leans toward mature and teen audiences.
- **Average movie length is about 98 minutes.**
- **Most TV Shows have only 1 season**, and very few run beyond 3 seasons.

## How to Run

1. Open the notebook in Google Colab (use the badge above).
2. Upload `netflix_titles_nov_2019.csv` to the Colab Files panel.
3. Click **Runtime > Run all**.

Note: if the Colab runtime resets, re-upload the CSV and run all cells again.

## Future Work

- Genre trends by country
- Change in the Movie vs TV Show mix over the years
- Word cloud or text analysis of descriptions

#Author
Bathula priyanka https://github.com/priyankabathula2321/netflix-eda-analysis
