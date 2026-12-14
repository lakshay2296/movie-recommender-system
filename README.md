# Movie Recommender System

A content-based movie recommender built with Python. You pick a movie and it suggests similar ones.

## How it works
- Movie data comes from the TMDB dataset.
- Each movie's overview, genres, cast and keywords are combined into text.
- The text is turned into vectors and compared using cosine similarity.
- The most similar movies are shown as recommendations.

## Run it
1. Install the libraries: `pip install -r requirements.txt`
2. Start the app: `streamlit run app.py`

## Credits
Based on the CampusX tutorial project, with my own changes.
