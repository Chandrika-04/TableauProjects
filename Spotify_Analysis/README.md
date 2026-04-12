## 🎵  Beats & Data: Spotify Music Analytics

### Overview
An intermediate-level analytics project exploring what makes a song popular on Spotify. Built for a fictional music label's A&R team, the dashboard reveals how audio features — energy, danceability, valence, tempo — interact with popularity across 26+ genres and 10,000+ tracks.

**Business Question:** *How do audio features influence song popularity on Spotify, and what separates a hit from the rest across different genres?*

### Dashboard Preview
> 📸 [Insert screenshot of Spotify dashboard here]

### Key Insights
- **Pop, hip-hop, and dance** genres consistently rank highest in average popularity, while classical and children's music lag significantly behind the global average
- **Song duration sweet spot** sits between 2.5–4 minutes — tracks in the 3.0–3.5 min bin achieve the highest average popularity, aligning with streaming-era listener attention patterns
- **Energy alone does not predict popularity** — low-energy ballads frequently score above 70 in popularity, suggesting genre context and emotional valence are stronger drivers than raw intensity
- **Genre audio fingerprints are distinct:** classical = high acousticness + low energy; electronic = high energy + low acousticness; hip-hop = high danceability + high speechiness
- **Danceability shows high intra-genre variance**, especially in rock and alternative — meaning genre labels are not monolithic predictors of audio character

### Visualizations Built
1. **Popularity vs. Energy Scatter Plot** — with trend line, genre color coding, and danceability as size
2. **Average Popularity by Genre** — sorted horizontal bar chart with reference line at global average
3. **Danceability Distribution by Genre** — box-and-whisker plot showing spread and outliers per genre
4. **Genre Audio Fingerprint Heatmap** — highlight table mapping 6 audio features across all genres simultaneously
5. **Track Duration vs. Popularity** — binned histogram revealing the optimal song length for playlist performance

### Technical Highlights
- Created calculated field: `Duration (mins) = [duration_ms] / 60000`
- Built `Popularity Tier` classification: Viral / Popular / Niche / Underground using IF-ELSEIF logic
- Engineered `Mood Score = ([valence] * 0.6) + ([energy] * 0.4)` as a composite audio sentiment metric
- Implemented dynamic parameter `Select Audio Feature` — allows swapping Y-axis measure across 7 audio features without rebuilding the chart
- Dashboard uses filter + highlight actions so clicking a genre bar cross-filters all other views
- Color theme inspired by Spotify brand: `#191414` header, `#1DB954` accents, purple-to-green gradient for popularity encoding

### Dataset
- **Source:** [Kaggle — Ultimate Spotify Tracks DB by Zaheen Hamidani](https://www.kaggle.com/datasets/zaheenhamidani/ultimate-spotify-tracks-db)
- **Size:** ~232,000 tracks across 26+ genres
- **Key Fields:** `popularity`, `energy`, `danceability`, `valence`, `tempo`, `acousticness`, `genre`, `duration_ms`

