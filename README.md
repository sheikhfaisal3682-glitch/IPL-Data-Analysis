# 🏏 IPL Cricket Data Analysis (2008–2024)

An exploratory data analysis (EDA) project analyzing historical Indian Premier League (IPL) match and ball-by-ball datasets using **Python, Pandas, Matplotlib, and Seaborn**.

## 🔍 Key Questions Explored
1. **Team Dominance:** Which franchises have won the highest number of matches across IPL history?
2. **Batting Consistency:** Who are the all-time highest run scorers?
3. **Toss Advantage:** Does winning the toss significantly increase the probability of winning the match?
4. **Bowling Impact:** Which bowlers lead the all-time wicket tally (excluding run-outs)?
5. **Power Hitting:** Who has hit the most sixes in IPL history?

## 🛠️ Data Cleaning & Methodology
- **Standardized Franchise Names:** Merged historical team rebrands (e.g., *Delhi Daredevils* → *Delhi Capitals*, *Kings XI Punjab* → *Punjab Kings*, *Royal Challengers Bangalore* → *Royal Challengers Bengaluru*).
- **Handled Missing Values:** Imputed missing `city`, `winner`, and `player_of_match` entries for washed-out or neutral-venue fixtures.
- **Domain-Specific Filtering:** Excluded non-bowler dismissals (such as run-outs and retired hurt) when calculating bowler wicket totals.

## 📊 Visual Insights

### 1. Most Successful Teams
![Top Teams](1_top_teams.png)

### 2. All-Time Top Run Scorers
![Top Run Scorers](2_top_run_scorers.png)

### 3. Impact of Winning the Toss
![Toss Impact](3_toss_impact.png)

### 4. All-Time Top Wicket Takers
![Top Wicket Takers](4_top_wicket_takers.png)

### 5. Most Sixes Hit
![Top Six Hitters](5_top_six_hitters.png)

## 💻 Tech Stack
- **Language:** Python 3
- **Libraries:** NumPy, Pandas, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook in VS Code (Linux Mint)
