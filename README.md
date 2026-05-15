# 🎬 Movie Data Analysis

> Exploratory Data Analysis (EDA) on a movie dataset to uncover trends in genres, popularity, and release patterns using Python.

---

## 📌 Project Overview

This project performs end-to-end **Exploratory Data Analysis** on a movie database (`mymoviedb.csv`). The goal is to answer key business questions about movie genres, audience votes, and popularity trends using data cleaning, transformation, and visualization techniques.

---

## 🎯 Business Questions Answered

| # | Question | Finding |
|---|----------|---------|
| Q1 | What is the most frequent genre? | **Drama** — appeared in 14%+ of all movies |
| Q2 | Which genre has the highest votes? | **Drama** leads with 18.5% of popular-rated movies |
| Q3 | Which movie has the highest popularity? | **Spider-Man: No Way Home** (Action, Adventure, Sci-Fi) |
| Q4 | Which movie has the lowest popularity? | **The United States vs. Thread** (Music, Drama, War, Sci-Fi, History) |
| Q5 | Which year had the most movies filmed? | **2020** had the highest filming rate |

---

## 🗂️ Dataset

- **File:** `mymoviedb.csv`
- **Rows (after cleaning):** 25,551
- **Columns (after cleaning):** 6

### Key Columns Used

| Column | Description |
|--------|-------------|
| `Title` | Movie title |
| `Genre` | One or more genres per movie |
| `Release_Date` | Year of release (extracted from date) |
| `Popularity` | Numeric popularity score |
| `Vote_Average` | Average audience vote score |
| `Vote_Count` | Total number of votes |

> **Dropped columns:** `Overview`, `Original_Language`, `Poster_Url` (not needed for analysis)

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Python 3** | Core programming language |
| **Pandas** | Data loading, cleaning, transformation |
| **NumPy** | Numerical operations |
| **Matplotlib** | Base plotting library |
| **Seaborn** | Advanced statistical visualizations |
| **Jupyter Notebook** | Interactive development environment |

---

## 🔄 Project Workflow

```
1. Data Loading        →  Read CSV using Pandas
2. Data Exploration    →  .info(), .describe(), .duplicated()
3. Data Cleaning       →  Date parsing, column dropping, NaN removal
4. Feature Engineering →  Categorize Vote_Average into 4 labels
5. Genre Expansion     →  Split & explode multi-genre rows
6. Visualization       →  Seaborn/Matplotlib charts for each question
7. Conclusions         →  Insights summarized per question
```

---

## 🧹 Data Cleaning Steps

1. **Parsed `Release_Date`** — converted full date string to year (integer)
2. **Dropped unnecessary columns** — `Overview`, `Original_Language`, `Poster_Url`
3. **Categorized `Vote_Average`** into 4 quartile-based labels:
   - `not_popular` | `below_avg` | `average` | `popular`
4. **Removed NaN rows** — ensured clean dataset
5. **Exploded `Genre` column** — split multi-genre strings into individual rows for accurate genre-level analysis

---

## 📊 Visualizations

- **Genre Distribution** — Horizontal bar chart (most to least frequent genres)
- **Vote Average Distribution** — Category count plot
- **Release Year Histogram** — Year-wise movie count trend

---

## 💡 Key Insights

- **Drama dominates** — It is both the most filmed and most voted genre
- **2020 peak** — The dataset shows a surge in movies released in 2020
- **Spider-Man: No Way Home** holds the highest popularity score, driven by its multi-genre mass appeal
- **25.5% of movies** fall in the "popular" vote category

---

## 📁 Project Structure

```
Movie_Data_Analysis/
│
├── Movie_data_analysis.ipynb   # Main Jupyter Notebook
├── mymoviedb.csv               # Dataset (not included — add manually)
└── README.md                   # Project documentation
```

---

## ▶️ How to Run

1. Clone this repository
   ```bash
   git clone https://github.com/your-username/movie-data-analysis.git
   cd movie-data-analysis
   ```

2. Install required libraries
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. Open the notebook
   ```bash
   jupyter notebook Movie_data_analysis.ipynb
   ```

4. Add `mymoviedb.csv` to the `/content/` directory (or update the path in the notebook)

---

## 👤 Author

**Gaurav Kumar**
- 📍 Noida, Uttar Pradesh, India
- 🔗 [LinkedIn](https://www.linkedin.com/in/gaurav-kumar-a14050233)
- 💻 [GitHub](https://github.com/your-username)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
