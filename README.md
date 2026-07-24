\# Historical NBA Game Analysis



I created this project to practice working with real data using Python,

pandas, NumPy, and Matplotlib.



\## What This Project Does



This project analyzes historical NBA regular-season games to answer the

following questions:



\- How many games did each franchise play in a season?

\- How many games did each franchise win and lose?

\- What was each franchise's win percentage?

\- Which franchises performed best in the latest available season?

\- How did the Lakers' performance change over time?

\- Did home teams win more frequently than away teams?



\## Tools Used



\- \*\*Python\*\* for writing the analysis

\- \*\*pandas\*\* for loading, filtering, grouping, and summarizing data

\- \*\*NumPy\*\* for converting game results into numerical win and loss values

\- \*\*Matplotlib\*\* for creating charts

\- \*\*Jupyter Notebook\*\* for combining code, explanations, tables, and charts



\## How the Analysis Works



1\. Load the historical NBA CSV file.

2\. Select the columns required for the analysis.

3\. Check for missing values.

4\. Keep completed regular-season games.

5\. Compare team points with opponent points.

6\. Store wins as `1` and losses as `0`.

7\. Group games by franchise and season.

8\. Calculate games played, wins, losses, and win percentage.

9\. Compare team performance and create charts.



\## Project Files



\- `analysis.ipynb` contains the complete analysis

\- `charts/` contains the saved graphs

\- `data/README.md` explains where to download the dataset

\- `requirements.txt` lists the Python packages required to run the project



\## Dataset



This project uses FiveThirtyEight's Historical NBA Elo dataset:



https://github.com/fivethirtyeight/data/tree/master/nba-elo



The notebook focuses on completed regular-season games. Playoff games and

rows without completed scores are excluded.



The source dataset normally contains two team-view rows for each game.

Team-level calculations use each team's row. The home-court analysis

keeps only the home-team row so each game is counted once.



\## Visualizations



\### Top Teams in the Latest Available Season



!\[Top teams](charts/top\_10\_teams\_150dpi.png)



\### Lakers Win Percentage Over Time



!\[Lakers performance](charts/lakers\_win\_percentage.png)



\### Home-Court Advantage



!\[Home-court advantage](charts/home\_court\_advantage.png)



\## Main Findings



The notebook compares franchise performance by season, follows the

Lakers' historical win percentage, and calculates home-team and

away-team win percentages.



The historical data shows that home teams won more frequently than away

teams. This result shows an association between game location and

winning, but it does not prove why the home advantage existed.



\## How to Run the Project



Create a Python virtual environment:



```bash

python -m venv .venv

