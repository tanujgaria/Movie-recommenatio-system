# 🎬 Movie Recommendation System

A content-based movie recommender system built using Python, Pandas, and scikit-learn, inspired by the [CampusX YouTube tutorial](https://www.youtube.com/c/CampusX). The system suggests movies based on similarity in genres, overview, keywords, and cast information.

## 🚀 Features

- Recommends top 5 similar movies based on a selected title.
- Uses **TF-IDF** and **cosine similarity** for content-based filtering.
- Clean and interactive frontend using **Streamlit**.
- Movie posters fetched dynamically using the **TMDB API**.

## 📊 Tech Stack

- **Frontend**: Streamlit
- **Backend**: Python
- **Libraries**: Pandas, NumPy, scikit-learn, requests, pickle
- **Data**: TMDB 5000 Movie Dataset (`tmdb_5000_movies.csv`, `tmdb_5000_credits.csv`)

## 📁 Project Structure


## 🧠 How It Works

1. **Preprocessing**: Merge movie and credit data, extract keywords, genres, cast, and crew.
2. **Feature Engineering**: Combine relevant features into a single text field.
3. **Vectorization**: Use TF-IDF or CountVectorizer to convert text into numerical format.
4. **Similarity Scoring**: Apply cosine similarity to identify most similar movies.
5. **Display**: Render recommendations with posters and titles using Streamlit UI.


## 🔧 Setup Instructions

1. **Clone the repo**

```bash
git clone https://github.com/yourusername/movie-recommender.git
cd movie-recommender
pip install -r requirements.txt
streamlit run app.py
