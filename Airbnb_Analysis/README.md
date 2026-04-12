 ### Airbnb City Analysis- Chicago

### Overview
An exploratory data visualization project using real-world short-term rental data from Inside Airbnb. The dashboard analyzes listing prices, availability patterns, host behavior, and booking activity trends for a chosen city — telling a coherent story about that city's rental market for both travelers and property investors.

**Business Question:** *What does the Airbnb market look like in this city — where are the best value listings, who controls supply, and is there a relationship between price and guest satisfaction?*

### Dashboard Preview
> 📸 [Insert screenshot of Airbnb dashboard here]

### Key Insights
- **Neighbourhood price disparity is significant** — central and tourist-facing areas command prices 40–60% above city median, clearly visible on the choropleth map
- **Entire home listings dominate** at the top price range, but private rooms offer the most consistent mid-range value based on the price distribution box plot
- **Superhosts charge higher average prices** yet receive better review scores — suggesting premium quality is recognized and rewarded by guests
- **A small number of commercial hosts** (those with 10+ listings) account for a disproportionate share of total supply — the top 10 hosts by listing count are likely professional operators rather than individual homesharing hosts
- **Review volume dropped sharply in 2020** (COVID-19 impact visible in the reviews-over-time line chart) with gradual recovery through 2021–2022

### Visualizations Built
1. **Neighbourhood Price Map** — symbol/filled map plotting average nightly price geographically across city neighbourhoods
2. **Price Distribution by Room Type** — box plot comparing price spread across Entire home, Private room, Shared room, and Hotel room
3. **Listing Availability Heatmap** — bar chart of availability_365 by neighbourhood, identifying where supply is tightest
4. **Top Hosts by Listing Count** — bar chart distinguishing commercial multi-property operators from individual hosts
5. **Superhost vs. Regular Host Comparison** — grouped bar chart comparing price, ratings, and review count by host status
6. **Reviews Over Time** — line chart using reviews.csv showing booking activity trends including COVID-era dip and recovery

### Technical Highlights
- Cleaned price field from string (`"$120.00"`) to numeric using: `FLOAT(REPLACE(REPLACE([price], "$", ""), ",", ""))`
- Used `calculated_host_listings_count` to identify commercial vs. individual hosts
- Connected supplementary `reviews.csv` file for time-series booking trend analysis
- Dashboard includes at least one filter action — clicking a neighbourhood on the map filters the availability and price charts
- Source attribution: *Data: Inside Airbnb (insideairbnb.com)*

### Dataset
- **Source:** [Inside Airbnb](http://insideairbnb.com/get-the-data)
- **Files Used:** `listings.csv`, `reviews.csv`
- **Key Fields:** `price`, `neighbourhood_cleansed`, `room_type`, `latitude`, `longitude`, `host_is_superhost`, `review_scores_rating`, `availability_365`, `calculated_host_listings_count`

