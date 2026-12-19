# 🎬 Netflix Content Library & Strategy Analysis (Excel Dashboard)

An interactive Microsoft Excel dashboard analyzing the Netflix content library—covering movies, TV shows, content ratings, top directors, release year trends, leading countries, and top genres. Built with Pivot Tables, Slicers, and custom Netflix-themed visualizations.

![Netflix Content Library & Strategy Analysis Dashboard](screenshots/dashboard.png)

---

## 📌 Project Overview

This project explores the distribution and growth strategy of Netflix's catalog using Microsoft Excel. The dashboard provides a high-level summary of key metrics alongside interactive filtering by content type (`Movie` / `TV Show`).

---

## 📊 Key Metrics (KPIs)

- **Total Titles:** 314,257
- **Total Movies & TV Shows:** 8,807
- **Total Actors & Actress:** 7,982

---

## 📈 Dashboard Visualizations

1. **Movies and TV Shows in Percentage** – Pie chart breaking down the catalog split by content type (`Movie` vs. `TV Show`).
2. **Ratings of Movies and TV Shows** – Line chart tracking title counts across audience ratings (e.g., `TV-14`, `TV-MA`, `R`, `PG-13`, `PG`, `TV-Y`).
3. **Top Directors by Title Count** – Horizontal bar chart highlighting prolific directors (including Shravan Kumar, Zak Hilditch, Nottapon Boonprakob, and John Suits).
4. **Movies and TV Shows Count by Release Year** – Column chart visualizing content release volume from 2000 to 2021, showing peak growth between 2016 and 2018.
5. **Top 10 Countries of Movies and TV Shows** – Column chart ranking content production by country, led by the United States, India, and the United Kingdom.
6. **Top 10 Genres of Movies and TV Shows** – Column chart showcasing popular categories such as Documentaries, Stand-Up Comedy, Dramas, Comedies, and Children & Family.

---

## 🛠️ Tools & Features Used

- **Microsoft Excel**
  - Pivot Tables & Pivot Charts
  - Interactive Slicers (`Movie` / `TV Show`)
  - Custom Dark/Red Netflix-Inspired Theme & Formatting

---

## 🔍 Key Insights

- **Peak Growth Period:** Content releases surged significantly after 2014, peaking around **2017–2018** before dipping in 2020–2021.
- **Top Markets:** The **United States** leads content production by a wide margin, followed by **India** and the **United Kingdom**.
- **Rating Distribution:** Mature and teen-oriented ratings (such as `TV-14`, `TV-MA`, and `R`) make up the largest share of the catalog.
- **Popular Genres:** **Documentaries**, **Dramas**, **Stand-Up Comedy**, and **Comedies** dominate the top genre categories.

---

## 📂 Repository Structure

```text
├── netflix-analysis-dashboard.xlsx   # Main interactive Excel dashboard workbook
├── screenshots/
│   └── dashboard.png                 # Dashboard overview screenshot
├── data/                             # Raw/cleaned dataset (if included)
└── README.md                         # Project documentation