# Project Mind Map

```mermaid
mindmap
  root((🎬 Movie<br/>Recommender<br/>System))
    Data
      TMDB 5000 Movies Dataset
      Movie Metadata
        Title
        Genres
        Keywords
        Cast
        Crew
        Overview
    Algorithm
      Content-Based Filtering
      Cosine Similarity
      Text Vectorization
        TF-IDF / Bag-of-Words
      Similarity Matrix
        Precomputed .pkl
    Application
      Streamlit Web UI
      Interactive Dropdown
      Poster Display
      5-Column Layout
    Deployment
      Heroku Ready
      Procfile
      Setup Script
      Configurable Port
    Architecture
      Model Layer
        movie_dict.pkl
        similarity.pkl
      Service Layer
        recommend()
        fetch_poster()
      Presentation Layer
        Streamlit Components
    External APIs
      TMDB REST API
        Movie Details
        Poster Images
    Tech Stack
      Python 3.11
      Streamlit
      Pandas
      Scikit-learn
      Requests
      Pickle
```

## Key Concepts

```mermaid
mindmap
  root((Content-Based<br/>Filtering))
    What
      Recommends items similar<br/>to what user liked
    How
      Compute item feature vectors<br/>Measure vector similarity
    Why
      No user history needed<br/>Explainable results
    Metrics
      Cosine Similarity Score
    Strengths
      No cold-start for users
      Independent of other users
    Limitations
      No serendipity
      Limited to known features
```
