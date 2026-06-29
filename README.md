# 🎬 Netflix Content Analytics Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Data%20Analytics-Netflix-E50914?style=for-the-badge"/>
</p>

<p align="center">
  An interactive Power BI–style analytics dashboard built for Netflix's content library — designed to surface data-driven insights for strategic decision-making.
</p>

---

## 📊 Live Preview

> Open `Netflix_Analytics_Dashboard.html` directly in any browser — no server required.

---

## 🗂️ Dataset Overview

| Property | Details |
|---|---|
| **Source** | Netflix Titles Dataset (IMDb metadata) |
| **Total Records** | 5,806 titles |
| **Content Types** | 3,759 Movies · 2,047 Shows |
| **Release Year Range** | 1945 – 2022 |
| **Top Production Countries** | US, India, Japan, UK |

### Features

| Column | Description |
|---|---|
| `title` | Name of the movie or show |
| `type` | Movie or Show |
| `release_year` | Year of release |
| `age_certification` | Audience rating (TV-MA, PG-13, R, etc.) |
| `runtime` | Duration in minutes |
| `genres` | Content categories (Comedy, Drama, Horror, etc.) |
| `production_countries` | Countries of production |
| `seasons` | Number of seasons (Shows only) |
| `imdb_id` | IMDb unique identifier |
| `imdb_score` | IMDb rating (0–10) |
| `imdb_votes` | Number of IMDb votes |

---

## 📈 Dashboard Features

### KPI Cards
- Total Titles on Netflix
- Average IMDb Score
- Total IMDb Votes
- Content breakdown (Movies vs Shows)

### Visualizations
- **Genre Distribution** — Most popular content categories
- **Movies vs Shows Split** — Doughnut chart breakdown
- **Release Year Trend** — Content volume over time (1945–2022)
- **IMDb Score Distribution** — Rating spread across all titles
- **Top Production Countries** — Geographic content sourcing
- **Age Certification Breakdown** — Audience targeting by rating
- **Top Rated Titles** — Highest IMDb scored content
- **Runtime Distribution** — Short vs long-form content patterns
- **Genre vs IMDb Score** — Quality analysis by category

---

## 💡 Key Insights

- 🎭 **Drama & Comedy** dominate the Netflix library in volume
- 📄 **Documentaries** punch above their weight in IMDb scores
- 📈 Content production **surged post-2015**, reflecting Netflix's global expansion push
- 🔞 **TV-MA** is the most common age rating — Netflix targets mature audiences
- 🌍 **US, India & Japan** are the top 3 production hubs on the platform

---

## 🛠️ Tech Stack

- **HTML5** — Dashboard structure
- **CSS3** — Netflix-themed dark UI with custom properties
- **JavaScript (Vanilla)** — Data parsing and interactivity
- **[Chart.js v4.4.1](https://www.chartjs.org/)** — All chart visualizations
- **Google Fonts** — Inter + Bebas Neue typography

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/neelrathod6353/netflix-analytics-dashboard.git

# Navigate into the folder
cd netflix-analytics-dashboard

# Open in browser (no server needed)
open Netflix_Analytics_Dashboard.html
# or on Windows
start Netflix_Analytics_Dashboard.html
```

---

## 📁 Project Structure

```
netflix-analytics-dashboard/
│
├── Netflix_Analytics_Dashboard.html   # Main dashboard (self-contained)
├── netflix.csv                        # Dataset (5,806 Netflix titles)
└── README.md                          # Project documentation
```

---

## 🎯 Use Cases

1. **Trend Analysis** — Identify evolving content patterns in Netflix's library
2. **Predictive Modeling** — Genre, rating & year data for viewer preference modeling
3. **Comparative Studies** — Success metrics across genres and release years
4. **Audience Targeting** — Age certification insights for content recommendations
5. **Viewer Engagement** — IMDb votes & scores as quality/engagement proxies

---

## 👨‍💻 Author

**Neel Rathod**  
Full-Stack Developer | Data Analytics Enthusiast  
🔗 [GitHub](https://github.com/neelrathod6353) · [LinkedIn](https://www.linkedin.com/in/neelrathod6353)

---

## ⭐ Show Your Support

If you found this project helpful, give it a ⭐ on GitHub — it helps others discover it!
