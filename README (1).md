# 🎬 Netflix Unwrapped

How did Netflix's catalogue grow, and what is in it? An exploratory analysis of 8,807 titles using Python and Tableau.

![Netflix Unwrapped dashboard](images/dashboard.png)

## 🍿 Key findings

| Question | Finding |
|---|---|
| Movies or TV shows? | 6,131 movies and 2,676 TV shows (about 70% movies) |
| When did the catalogue grow? | Sharp growth from 2016, peaking in 2019 |
| Where is it from? | The United States leads, followed by India |

## 🛠️ Tools

Python (pandas, Matplotlib) in Google Colab, and Tableau.

## 🧹 Data cleaning

- Moved duration values that had been entered in the rating column.
- Filled missing director, cast, country and rating with "Unknown".
- Converted `date_added` to a date and added `year_added`.

## ⚠️ Limitations

- The 2021 data may cover only part of the year, so its lower count is not a like-for-like drop.
- Titles listing several countries are counted as separate combinations in the country chart.
- 10 titles have no date added.

## 📁 Structure

```
netflix-unwrapped/
├── README.md
├── data/README.md
├── notebooks/netflix_analysis.ipynb
└── images/dashboard.png
```

## 📦 Data source

"Netflix Movies and TV Shows" by Shivam Bansal, on Kaggle. Download `netflix_titles.csv` from there to run the notebook.
