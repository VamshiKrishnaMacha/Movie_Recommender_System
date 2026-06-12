# System Architecture

## Overview

The Movie Recommender System follows a modular, layered architecture separating concerns between data, model, and presentation layers.

## High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph User_Layer["👤 User Layer"]
        U[Web Browser]
    end

    subgraph Presentation_Layer["🎨 Presentation Layer"]
        S[Streamlit App<br/>src/app.py]
    end

    subgraph Service_Layer["⚙️ Service Layer"]
        R[Recommendation Engine]
        P[Poster Fetcher<br/>TMDB API]
    end

    subgraph Data_Layer["📦 Data Layer"]
        MD[(Movie Dictionary<br/>movie_dict.pkl)]
        SIM[(Similarity Matrix<br/>similarity.pkl)]
    end

    subgraph External_Services["🌐 External Services"]
        TMDB[TMDB REST API]
    end

    U -->|HTTP| S
    S -->|Invoke| R
    R -->|Load| MD
    R -->|Load| SIM
    R -->|Compute| S
    S -->|Fetch Poster| P
    P -->|HTTPS| TMDB
    TMDB -->|JSON Response| P
    P -->|Image URL| S
    S -->|Render| U
```

## Component Descriptions

| Component | File | Responsibility |
|-----------|------|----------------|
| **Streamlit App** | `src/app.py` | UI rendering, user input handling, orchestration |
| **Recommendation Engine** | `src/app.py` (function: `recommend`) | Content-based similarity computation, top-N retrieval |
| **Poster Fetcher** | `src/app.py` (function: `fetch_poster`) | TMDB API integration for movie poster images |
| **Movie Dictionary** | `models/movie_dict.pkl` | Serialized movie metadata (title, genres, keywords, cast, crew) |
| **Similarity Matrix** | `models/similarity.pkl` | Precomputed cosine similarity matrix between movies |

## Design Patterns

- **Separation of Concerns**: UI, business logic, and data are cleanly separated
- **Lazy Loading**: Model artifacts are loaded once at app startup
- **External API Gateway**: TMDB API calls are isolated in a dedicated function

## Data Flow

1. **App Startup**: `movie_dict.pkl` → DataFrame | `similarity.pkl` → similarity matrix
2. **User Selection**: Dropdown renders movie titles from DataFrame
3. **Recommendation Trigger**: Button click invokes `recommend(movie)`
4. **Similarity Lookup**: Index lookup in similarity matrix → sort by score → top 5
5. **Poster Enrichment**: For each recommended movie, call TMDB API for poster image
6. **Render**: Display 5 movie cards with title and poster in a 5-column layout
