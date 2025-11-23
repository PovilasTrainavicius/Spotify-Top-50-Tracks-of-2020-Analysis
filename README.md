# Spotify Top 50 Tracks of 2020 Analysis

## Overview

This project analyzes the Spotify Top 50 Tracks of 2020 dataset. It covers data handling, exploratory data analysis (EDA), and insights into the dataset's features and suggestions for how analysis could be improved later on.

## Requirements

- **Python** 3.7+
- **Libraries**: Pandas, NumPy

## Dataset

[**Kaggle**: Top 50 Spotify Tracks 2020](https://www.kaggle.com/datasets/atillacolak/top-50-spotify-tracks-2020/data)

## Steps

### Data Cleaning

- Handling missing values
- Removing duplicate samples and features
- Treating the outliers

### Exploratory Data Analysis

- Analyze features.
- Identify categorical and numeric features.
- Investigate popular artists, albums, and genres.
- Examine tracks with specific danceability and loudness scores.
- Compare feature scores (danceability, loudness, acousticness) across genres.
- Assess feature correlations.

### Key Questions Answered

- How many observations are there in this dataset?
- How many features this dataset has?
- Which of the features are categorical?
- Which of the features are numeric?
- Are there any artists that have more than 1 popular track? If yes, which and how many?
- Who was the most popular artist?
- How many artists in total have their songs in the top 50?
- Are there any albums that have more than 1 popular track? If yes, which and how many?
- How many albums in total have their songs in the top 50?
- Which tracks have a danceability score above 0.7?
- Which tracks have a danceability score below 0.4?
- Which tracks have their loudness above -5?
- Which tracks have their loudness below -8?
- Which track is the longest?
- Which track is the shortest?
- Which genre is the most popular?
- Which genres have just one song on the top 50?
- How many genres in total are represented in the top 50?
- Which features are strongly positively correlated?
- Which features are strongly negatively correlated?
- Which features are not correlated?

### Additional Questions Answered

- How does the danceability score compare between Pop, Hip-Hop/Rap, Dance/Electronic, and Alternative/Indie genres?
- How does the loudness score compare between Pop, Hip-Hop/Rap, Dance/Electronic, and Alternative/Indie genres?
- How does the acousticness score compare between Pop, Hip-Hop/Rap, Dance/Electronic, and Alternative/Indie genres?

## How to Run

1. Clone this repository.
2. Install dependencies:

**Copy code**

```bash
pip install pandas numpy
```

3. Download the dataset and place it in your directory.
4. Run the analysis notebook: Top_50_Spotify_Tracks_2020_Analysis.ipynb