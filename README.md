# Video Game Sales — Explanatory Analytics

## Business question
Do Action games have higher total global sales because more Action game records are released, or because they have higher average sales per game record?

## Tools
Python · pandas · Matplotlib · Jupyter Notebook

## Dataset
Video Game Sales dataset from Kaggle: https://www.kaggle.com/datasets/gregorut/videogamesales

The dataset contains 16,598 game-platform records and 11 columns, including game name, platform, release year, genre, publisher, and regional/global sales in millions of units.

## Data inspection
- Missing values: `Year` (271) and `Publisher` (58)
- Duplicate rows: 0
- Analysis columns selected: `Genre` and `Global_Sales`
- No rows were removed because the selected analysis columns had no missing values.

## Key findings
1. **Action leads total sales** with 1,751.18 million units, about 19.63% of global sales in the dataset.
2. **Action also has the most records** with 3,316 game-platform records.
3. **Platform leads average sales** with approximately 0.94 million units per record, despite having only 886 records.
4. Action averages approximately 0.53 million units per record, so its total-sales lead is mainly explained by volume rather than higher average sales.

## Conclusion
Action games generate the highest total sales because there are many more Action game records. Platform games perform better on average per record. Developers and publishers should therefore compare total sales, average sales, and release volume together instead of relying on total sales alone.

## Limitations
- Historical sales may not represent current gaming trends.
- Development costs and profits are not included, so profitability cannot be determined.
- The same game on multiple platforms can appear as separate records.
- Average sales can be influenced by a small number of blockbuster games.

## How to run
1. Download `vgsales.csv` from the Kaggle source above.
2. Place it in `data/raw/vgsales.csv`.
3. Open `video_game_sales_analysis.ipynb`.
4. Run all cells from top to bottom.
