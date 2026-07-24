\# Historical NBA Game Analysis



I created this project to practice working with real data using Python,

pandas, NumPy, and Matplotlib.



\## What the project does



The project analyzes historical NBA regular-season games to answer these

questions:



\- How many games did each franchise play in a season?

\- How many games did each franchise win and lose?

\- What was each franchise's win percentage?

\- Which franchises performed best in the latest available season?

\- How did the Lakers' performance change over time?

\- Did home teams win more frequently than away teams?



\## Tools used



\- pandas to load, filter, group, and summarize the game data

\- NumPy to convert score comparisons into win and loss values

\- Matplotlib to create charts

\- Jupyter Notebook to combine code, explanations, tables, and charts



\## Project files



\- `analysis.ipynb` contains the complete analysis

\- `charts/` contains the saved graphs

\- `data/README.md` explains where to download the dataset

\- `requirements.txt` lists the required Python libraries



\## Dataset



This project uses FiveThirtyEight's Historical NBA Elo dataset:



https://github.com/fivethirtyeight/data/tree/master/nba-elo



The analysis focuses on completed regular-season games.



\## Main findings



The notebook compares team performance by season, tracks the Lakers'

historical win percentage, and measures how often home teams won.



The results show that home teams won more frequently than away teams in

the historical regular-season data. This is an association and does not

prove why the home advantage existed.



\## Visualizations



\### Top teams in the latest available season



!\[Top teams](charts/top\_10\_teams\_150dpi.png)



\### Lakers win percentage over time



!\[Lakers performance](charts/lakers\_win\_percentage.png)



\### Home-court advantage



!\[Home-court advantage](charts/home\_court\_advantage.png)



