# 🏏 IPL Analysis (2008–2024): A Power BI Dashboard

> An interactive Power BI report built on every ball of every IPL match from 2008 to 2024. Pick a team, then explore its overview, batting, bowling and key insights.

![Cover](screenshots/01_cover.png)

🎥 **Demo video (50 sec):** [demo/IPL_Dashboard_Demo.mp4](demo/IPL_Dashboard_Demo.mp4)

---

## 📌 Project at a glance

| | |
|---|---|
| **Matches** | 1,095 |
| **Deliveries (ball-by-ball rows)** | 2,60,920 |
| **Seasons** | 17 (2008–2024) |
| **Teams with their own pages** | 10 current franchises (CSK, DC, GT, KKR, LSG, MI, PBKS, RR, RCB, SRH) |
| **Tool** | Power BI (Power Query, DAX) |

## 🎯 Why I built this

I wanted to work with a real, large dataset instead of a practice file. IPL ball-by-ball data is a good fit: it is big, it has many dimensions (team, player, venue, season, phase of the innings), and everyone has an opinion about it, so the numbers can be checked against what people already know.

The goal: **let anyone pick a team and quickly see how it has performed over 17 seasons, what it does well, and where it struggles.**

## 🗂️ Dataset

Two files (in the `data/` folder):

- **deliveries.xlsx**: one row per ball (`Match_Id, Inning, Batting_Team, Bowling_Team, Over, Ball, Batter, Bowler, Non_Striker, Batsman_Runs, Extra_Runs, Total_Runs, Extras_Type, Is_Wicket, Player_Dismissed, Dismissal_Kind, Fielder`)
- **matches.xlsx**: one row per match (`Id, Season, City, Date, Match_Type, Player_Of_Match, Venue, Team1, Team2, Toss_Winner, Toss_Decision, Winner, Result, Result_Margin, Target_Runs, Target_Overs, Super_Over, Method, Umpire1, Umpire2`)

Source: [IPL Complete Dataset](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020) by patrickb1912 on Kaggle. The files used here cover 2008–2024.

### Data cleaning
Franchises that were renamed appear under different names in the raw files, so they were merged into one team each:

| Merged into | Raw names |
|---|---|
| Royal Challengers Bengaluru | Royal Challengers Bangalore |
| Delhi Capitals | Delhi Daredevils |
| Punjab Kings | Kings XI Punjab |
| Rising Pune Supergiants | Rising Pune Supergiant |

## 🧭 How the report works

```
Index (cover)
 ├── Team Overview    → pick a team logo → team page
 ├── Batting Analysis → pick a team logo → batting page
 ├── Bowling Analysis → pick a team logo → bowling page
 └── Key Insights     → one summary card per team
```

Every page has a **Year slicer**, a **Back** button and quick-switch buttons (Team/Index, Batting/Bowling, next team).

### 1. Team Overview
KPIs, win % by season, Player of the Match awards, best venues, and wins vs losses against every opponent.

![Team overview](screenshots/03_team_overview_csk.png)

### 2. Batting Analysis
Run rate by season, run rate by phase (powerplay / middle / death), top 10 run-scorers, sixes per match, and how the team's batters get dismissed.

![Batting](screenshots/06_batting_rcb.png)

### 3. Bowling Analysis
Economy by season, economy by phase, top 10 wicket-takers, wickets per season, dot-ball %, extras per match, and wicket types.

![Bowling](screenshots/09_bowling_kkr.png)

### 4. Key Insights
A one-page summary of the main story of each team.

![Key insights](screenshots/10_key_insights.png)

## 📐 Metric definitions

| Metric | Definition |
|---|---|
| **Win %** | Wins ÷ matches with a result (ties and no-results are excluded) |
| **Run rate** | Total runs ÷ overs faced (legal balls ÷ 6; wides and no-balls are not counted as balls) |
| **Economy** | Runs conceded ÷ overs bowled (legal balls ÷ 6) |
| **Boundary %** | Runs scored from fours and sixes ÷ runs scored off the bat |
| **Wickets** | Dismissals credited to the bowler (run-outs and retirements excluded) |
| **Sixes per match** | Sixes hit by the team ÷ matches played |

## 🔍 Some findings

- **CSK** have the best win rate (58.47%) among teams with 200+ matches, and 50 of their wins came at MA Chidambaram Stadium (70 matches there).
- **KKR** won 11 of 14 matches (78.57%) in 2024, tied with MI in 2020 for the highest single-season win rate since 2010. Sunil Narine has 180 wickets for them, the most for any single franchise.
- **RCB** batting leans on Virat Kohli (8,000+ runs). AB de Villiers has 25 Player of the Match awards overall, the most by any player.
- **Mumbai Indians** hit their lowest win rate (28.57%) in two of the last three seasons (2022 and 2024).
- **Punjab Kings** have the lowest overall win rate of the 10 teams (45.04%), including 15.38% in 2015.
- **Lucknow Super Giants** saw their win rate fall each season: 60% → 57% → 50%.
- **Gujarat Titans** won the title in their debut season (2022) and were runners-up in 2023 (small sample, new franchise).
- **Scoring has jumped.** Across the league, run rate went from 8.54 (2022) to 8.99 (2023) and 9.56 (2024), and sixes per match (both teams combined) from 14.4 to 15.2 to 17.8. This is worth testing against the Impact Player rule introduced in 2023.

## 🛠️ Skills used

- **Data modelling**: Teams table, relationships between matches, deliveries and teams
- **Power Query**: cleaning and merging renamed franchises
- **DAX**: win %, run rate, economy, strike rate, dot-ball %, boundary %, sixes per match
- **Report design**: dark and gold theme, logo buttons, page navigation, tooltips
- **Storytelling**: turning numbers into short insights per team

## 📁 Repository structure

```
IPL-Analysis-PowerBI/
├── IPL_Analysis.pbix
├── data/
│   ├── deliveries.xlsx
│   └── matches.xlsx
├── demo/
│   └── IPL_Dashboard_Demo.mp4
├── screenshots/
└── README.md
```

## ▶️ How to open it

1. Download `IPL_Analysis.pbix`
2. Open it in **Power BI Desktop**
3. Start from the cover page and click through


## 👤 Author

**Sahil Mor**: aspiring Data Analyst (SQL, Excel, Power BI, Python)

- LinkedIn: [linkedin.com/in/sahil-mor](https://www.linkedin.com/in/sahil-mor)
- GitHub: [github.com/Sahil-Mor2005](https://github.com/Sahil-Mor2005)

⭐ If you found this useful, a star on the repo would be great. Feedback is welcome.

⭐ If you found this useful, a star on the repo would be great. Feedback is welcome.
