# Spotify Dashboard

A comprehensive Power BI dashboard analyzing Spotify's Top 50 World tracks, providing insights into music trends, artist popularity, and song performance metrics.

![Spotify Dashboard Overview](1.png)

## 📊 Dashboard Overview

This interactive dashboard provides a detailed analysis of Spotify's top-performing songs worldwide, featuring multiple visualization pages to explore different aspects of music data.

### Dashboard Pages

1. **Home Page** - Navigation hub with quick access to all sections
2. **Overview Page** - High-level metrics and key performance indicators
3. **Artists Page** - Detailed artist analytics and comparisons
4. **Songs Page** - Individual song performance and rankings

## 🎯 Key Features

### Overview Analytics
- **789 Distinct Songs** tracked across the dataset
- **342 Unique Artists** contributing to the top charts
- **3.28 minutes** average song duration
- **90** average popularity score

### Visualizations Include:
- 📈 **Popularity Trends** - Track song popularity over time by month
- 🎵 **Song Distribution** - Analyze songs by album type (single vs. album)
- 🎤 **Artist Performance** - Compare artists by number of songs and popularity
- 📅 **Temporal Analysis** - View trends by year, month, and quarter
- 🏆 **Top Rankings** - Identify songs with #1 rank positions
- 📊 **Explicit Content Analysis** - Compare explicit vs. non-explicit songs

## 📁 Dataset

**File:** `spotify-top-50-world.csv`

### Data Columns:
- `date` - Chart date
- `position` - Chart position (1-50)
- `song` - Song title
- `artist` - Artist name(s)
- `popularity` - Spotify popularity score
- `duration_ms` - Song duration in milliseconds
- `album_type` - Type of release (album/single)
- `total_tracks` - Number of tracks in the album
- `release_date` - Official release date
- `is_explicit` - Explicit content flag
- `album_cover_url` - Album artwork URL

## 🎨 Dashboard Highlights

### Top Insights:
- **Most Popular Songs**: "I Wanna Be Yours" leads with 51K popularity
- **Top Artists**: Taylor Swift dominates with 85 songs in the dataset
- **Release Trends**: 2024 shows 452 songs vs. 423 in 2023
- **Album Distribution**: Singles make up 35.82% of tracks, albums 34.4%, and compilations 29.74%

### Featured Artists:
- Taylor Swift
- Travis Scott
- Drake
- Bad Bunny
- Beyoncé
- Kendrick Lamar
- Ariana Grande
- Eminem

## 🛠️ Technology Stack

- **Power BI Desktop** - Dashboard creation and data visualization
- **Data Source** - CSV file with Spotify chart data
- **Design** - Custom Spotify-themed dark mode interface

## 📸 Dashboard Screenshots

| Page | Description |
|------|-------------|
| ![Home](1.png) | Landing page with navigation |
| ![Overview](2.png) | Key metrics and performance indicators |
| ![Artists](3.png) | Artist analytics and comparisons |
| ![Songs](4.png) | Song-level details and rankings |

## 🚀 Getting Started

### Prerequisites
- Microsoft Power BI Desktop (latest version)
- Windows operating system (for .pbix files)

### Installation
1. Clone this repository
   ```bash
   git clone https://github.com/dharanidharansr/Spotify-Dashboard.git
   ```
2. Open `Dashboard.pbix` in Power BI Desktop
3. Refresh data connections if needed
4. Explore the interactive dashboard!

## 📊 Key Metrics Tracked

- **Song Popularity**: Real-time popularity scores from Spotify
- **Artist Performance**: Track counts, hit rates, and average popularity
- **Temporal Trends**: Monthly and yearly performance patterns
- **Album Analysis**: Distribution across different release types
- **Chart Performance**: Position tracking and #1 rank achievements

## 🎵 Data Insights

### Songs by Album Type:
- **Single**: 269 songs (35.82%)
- **Album**: 562 songs (34.4%)
- **Compilation**: Remaining percentage

### Popularity Trends:
- Average popularity remains consistent around 88-92 throughout the year
- Peak popularity observed in specific months
- Distinct seasonality patterns in new song releases

## 📝 File Structure

```
DA/
├── Dashboard.pbix          # Power BI dashboard file
├── spotify-top-50-world.csv # Dataset
├── 1.png                   # Home page screenshot
├── 2.png                   # Overview page screenshot
├── 3.png                   # Artists page screenshot
├── 4.png                   # Songs page screenshot
└── README.md               # This file
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📄 License

This project is created for educational and analytical purposes. Spotify data is subject to Spotify's terms of service.

## 👤 Author

**dharanidharansr**
- GitHub: [@dharanidharansr](https://github.com/dharanidharansr)

## 🙏 Acknowledgments

- Data sourced from Spotify's Top 50 World Charts
- Dashboard design inspired by Spotify's brand identity
- Power BI community for visualization techniques

---

⭐ If you find this project useful, please consider giving it a star!

**Note**: This dashboard is for analytical and educational purposes only and is not affiliated with Spotify.
