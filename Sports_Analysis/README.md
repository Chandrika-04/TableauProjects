## 🏅 Project 3 — 120 Years of Olympic History

### Overview
An advanced, portfolio-grade Tableau analytics platform built on 135,000+ athlete records spanning 120 years of Olympic Games (1896–2016). The project is structured as four interconnected dashboards plus a 5-slide Tableau Story — designed to answer questions that matter to sports analysts, the IOC, and media storytellers.

**Project Mission:** *Transform raw Olympic records into a multi-layered analytics product that uncovers national dominance patterns, athlete physiology profiles, gender parity trajectories, and sport-level competitiveness trends.*

### Dashboard Previews
> 📸 [Insert screenshots of all 4 dashboards here]

### 4 Dashboards + Story Structure

**Dashboard 1 — Global Olympics Overview**
The opening act. Sets scale and context with KPI tiles (135,571 athletes | 765 events | 39,783 medals | 230 nations), a dual-axis participation trend line split by gender, a world choropleth medal map, and a Summer vs. Winter stacked area chart.

**Dashboard 2 — Nation-Wise Olympic Performance**
The geopolitical chapter. Features a dynamic medal leaderboard (switchable between Total Medals / Gold Only / Medal Points / Efficiency Index), a medal composition stacked bar, an efficiency scatter (medals vs. athletes sent), and an animated cumulative ranking timeline using the Pages shelf.

**Dashboard 3 — Athlete Profile Analysis**
The human story. Includes an age distribution box plot by sport (Medalist vs. Non-Medalist coloring), a Height vs. Weight scatter revealing sport-specific body profiles, a Peak Performance Age heatmap (medal win rate by age group × sport), and a BMI jitter plot split by sex.

**Dashboard 4 — Sport Category Insights**
The competition landscape. Shows a medal concentration treemap (HHI-based), gender participation trend lines tracking parity progress from 1896–2016, a sports growth index diverging bar chart, and a competitiveness matrix scatter (countries per sport vs. total athletes).

**Tableau Story — 5 Key Narratives**
A data journalist-style presentation distilling the biggest findings:
1. 120 Years. 135,000 Athletes. One Story.
2. The Podium Power Shift: From Europe to America to Asia
3. The Champion's Blueprint: What Does a Gold Medalist Look Like?
4. Women in the Olympics: From 2% to 45% in 120 Years
5. The Efficient Nations: Who Gets More From Less

### Key Insights
- **The USA leads Summer; Norway dominates Winter** — but China's rise post-1992 is the defining modern trend, going from negligible presence to consistent top-3 finisher
- **Age of peak performance varies by 25+ years across sports** — gymnasts peak at 16–18 while equestrian and shooting athletes compete effectively into their 40s
- **Female participation grew from ~2% in 1900 to 45% in 2016** — but significant imbalances persisted in combat and strength sports well into the 1990s
- **Medal efficiency reveals small-nation success stories** — Jamaica, Kenya, and Ethiopia win disproportionately more medals per athlete than many larger delegations through sport specialization
- **Athletics, Swimming, and Rowing are the highest-volume sports** — but also among the most democratically distributed; gymnastics and weightlifting show far higher medal concentration among a handful of nations

### Technical Highlights

#### LOD Expressions
```
# Medal deduplication for team events
{ FIXED [NOC], [Year], [Season], [Event], [Medal] : MIN([Medal]) }

# Country-level medal totals (filter-immune)
{ FIXED [NOC] : COUNTD(IF NOT ISNULL([Medal]) THEN [NOC]+STR([Year])+[Event]+[Medal] ELSE NULL END) }

# Athlete debut year for career span analysis
First_Year = { FIXED [Name],[NOC] : MIN([Year]) }

# Medal win rate by sport and age group
Medal_Rate = { FIXED [Sport],[Age_Group] : SUM([Medal_Flag]) } / { FIXED [Sport],[Age_Group] : COUNTD([ID]) }

# Global benchmark (EXCLUDE)
Global_Avg = { EXCLUDE [Sport] : AVG([Countries_per_sport]) }
```

#### Calculated Fields
| Field | Logic |
|---|---|
| `Medal_Flag` | `IF ISNULL([Medal]) THEN 0 ELSE 1 END` |
| `Medal_Points` | Gold=3, Silver=2, Bronze=1, else 0 |
| `BMI` | `ROUND([Weight]/([Height]/100)^2, 1)` |
| `Age_Group` | Under 18 / 18-25 / 26-32 / 33-40 / 40+ |
| `Era` | Early / Inter-War / Post-War / Cold War / Modern |
| `Career_Span` | `Last_Year - First_Year` per athlete |
| `Gender_Ratio` | `COUNTD(female IDs) / COUNTD(all IDs)` |

#### Parameters Used
- `Select Season` — All / Summer / Winter
- `Top N Countries` — 5 / 10 / 15 / 20
- `Rank By Metric` — Total Medals / Gold Only / Points / Efficiency
- `Year Range (Start/End)` — 1896 to 2016
- `Analysis Mode` — All Athletes / Medalists Only
- `Select Sport` — Drives Dashboard 3 simultaneously across all charts

#### Advanced Features
- **Set Actions** — clicking a country adds it to a cross-dashboard highlight set
- **Viz-in-Tooltip** — hover over world map country to see mini Gold/Silver/Bronze breakdown bar; hover over bump chart line to see annual medal sparkline
- **Pages Shelf Animation** — animated cumulative ranking race using Year on Pages shelf

### Data Cleaning Notes
- **Null medals** are not missing data — they represent non-medalists. Created `Medal_Flag` to preserve these records
- **Team event deduplication** is critical: relay team members each receive a row but represent ONE country medal. Used FIXED LOD to deduplicate on `[NOC, Year, Season, Event, Medal]`
- **Age/Height/Weight nulls** are concentrated in pre-1960 data. Analysis filtered to complete records where relevant; a `Has_Demographics` flag was created
- **Country standardization:** used NOC 3-letter codes as the primary key rather than the inconsistent `Team` field

### Dataset
- **Source:** [Kaggle — 120 Years of Olympic History: Athletes and Results](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)
- **Size:** 271,116 rows | 15 columns
- **Period:** 1896–2016, Summer + Winter Games
- **Key Fields:** `ID`, `Name`, `Sex`, `Age`, `Height`, `Weight`, `NOC`, `Year`, `Season`, `Sport`, `Event`, `Medal`

---

## 🛠️ Tools & Technologies

- **Tableau Desktop / Tableau Public** — Primary visualization tool
