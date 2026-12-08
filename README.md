<p align="center"><img src="docs/portfolio-banner.svg" alt="Movie Recommender System — project workflow" width="100%"></p>
<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-0f3452?style=for-the-badge">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-0f3452?style=for-the-badge">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit-learn-0f3452?style=for-the-badge">
</p>
<p align="center"><a href="#project-navigation"><img alt="Browse project" src="https://img.shields.io/badge/EXPLORE-PROJECT-0f766e?style=for-the-badge"></a> <a href="#original-project-documentation"><img alt="Read documentation" src="https://img.shields.io/badge/READ-DOCUMENTATION-2563eb?style=for-the-badge"></a> <a href="https://github.com/VamshiKrishnaMacha/Movie_Recommender_System/issues"><img alt="Issues" src="https://img.shields.io/badge/OPEN-ISSUES-334155?style=for-the-badge"></a></p>

## From problem to solution

<p align="center"><img src="assets/cinematic-storyboard.svg" width="100%" alt="Find the next film. — conceptual three-stage walkthrough"></p>

### The problem

A large movie catalog creates choice overload. A content-based recommender can narrow the options using a selected title as a starting point.

### The solution

The Streamlit application loads a precomputed similarity matrix, locates the selected movie, sorts candidates by score and returns five related titles. TMDB is used for poster enrichment.

### Understand the implementation

| Component | Technical explanation |
|---|---|
| **Input** | Movie metadata and serialized similarity artifacts. |
| **Ranking** | Item-to-item similarity row and descending score order; the first item is excluded. |
| **Output** | Five candidate titles and remote poster images. |
| **Evaluation** | Precision@k, Recall@k, nDCG, diversity and cold-start handling are future evaluation work. |

<p align="center"><a href="src/app.py"><img alt="App source" src="https://img.shields.io/badge/App%20source-0f766e?style=for-the-badge"></a> <a href="#project-navigation"><img alt="Source navigation" src="https://img.shields.io/badge/Source%20navigation-315ca8?style=for-the-badge"></a></p>

*Poster cards and similarity scores in the visual are symbolic. Rotate the credential found in the historical code; use trusted pickle artifacts only.*

---

## Engineering case study

<p align="center"><img src="docs/engineering-blueprint.svg" width="100%" alt="Content-Based Recommendation: implementation blueprint and configuration"></p>

An interactive content-based recommendation application using precomputed item-to-item similarity, ranked candidate retrieval and remote poster metadata enrichment.

<p align="center"><a href="#implementation-evidence"><img src="https://img.shields.io/badge/IMPLEMENTATION-EVIDENCE-0F766E?style=for-the-badge" alt="Implementation evidence"></a> <a href="#validation-and-engineering-roadmap"><img src="https://img.shields.io/badge/VALIDATION-ROADMAP-2563EB?style=for-the-badge" alt="Validation roadmap"></a> <a href="https://github.com/VamshiKrishnaMacha/Movie_Recommender_System"><img src="https://img.shields.io/badge/EXPLORE-SOURCE-334155?style=for-the-badge&logo=github" alt="Source repository"></a></p>

### Implementation evidence

| Engineering component | Evidence in repository |
|---|---|
| **Candidate generation** | Select movie title and index into precomputed similarity row |
| **Ranking** | Sort scores descending; discard first candidate; return five items |
| **Application integration** | Streamlit selection and five-column layout; TMDB REST poster request |
| **Artifacts** | movie_dict.pkl and similarity.pkl loaded from models/ |

### Validation and engineering roadmap

Training notebook and ranking evaluation are not included. The code contains a hardcoded API credential: rotate it and move configuration to environment variables. Use trusted pickle artifacts only. Recommended enhancements: Precision@k, Recall@k, NDCG@k, diversity, caching and robust HTTP error handling.

### Technical competencies and search keywords

Recommender Systems, Content-Based Filtering, Cosine Similarity, Item-to-Item Retrieval, Top-K Ranking, Information Retrieval, Feature Vectorization, Streamlit, REST API Integration, Python, pandas, Model Serialization.

---

## Project navigation

Content-based filtering · Cosine similarity · TMDB.

[requirements.txt](requirements.txt)

```mermaid
flowchart LR
 A["Select movie"] --> B["Similarity lookup"] --> C["Top 5 + posters"]
```

<details open><summary><b>Repository map — selected files</b></summary>

```text
├── src/
├── models/
├── docs/
├── config/
└── requirements.txt
```
</details>

**Keywords:** Python · Streamlit · scikit-learn · Select movie · Similarity lookup · Top 5 + posters

## Original project documentation

<div align="center">

# 🎬 Movie Recommender System

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.30-FF4B4B.svg)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.4-F7931E.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**A content-based movie recommendation engine delivering personalized suggestions with rich visual previews.**

[Overview](#overview) • [Features](#features) • [Tech Stack](#tech-stack) • [Architecture](#architecture) • [Getting Started](#getting-started) • [Documentation](#documentation)

</div>

---

## Overview

This project implements a **content-based filtering** recommendation system that suggests movies based on similarity between item features (genres, keywords, cast, crew, overview). Given a movie you enjoy, the system computes cosine similarity against a pre-trained matrix and surfaces the top 5 most alike titles — complete with poster images fetched from [The Movie Database (TMDB)](https://www.themoviedb.org/) API.

The application is built as an interactive web app using **Streamlit**, designed for rapid prototyping and easy deployment to platforms like Heroku.

## Features

| Feature | Description |
|---------|-------------|
| 🎯 **Smart Recommendations** | Content-based filtering using cosine similarity on textual movie features |
| 🖼️ **Rich Posters** | Automatic TMDB API integration fetches high-resolution movie posters |
| ⚡ **Fast Lookup** | Precomputed similarity matrix enables sub-second recommendation retrieval |
| 🖥️ **Interactive UI** | Clean Streamlit interface with dropdown selection and 5-column card layout |
| 🚀 **Cloud Ready** | Heroku deployment configured via `Procfile` and setup script |

## Tech Stack

```
┌─────────────────────────────────────────────────────────┐
│  Presentation    │  Streamlit 1.30                       │
├─────────────────────────────────────────────────────────┤
│  Data Processing │  Pandas 2.1, NumPy                    │
├─────────────────────────────────────────────────────────┤
│  ML / NLP        │  scikit-learn 1.4, NLTK 3.8           │
├─────────────────────────────────────────────────────────┤
│  API Integration │  Requests 2.31, TMDB REST API         │
├─────────────────────────────────────────────────────────┤
│  Serialization   │  Python Pickle                        │
├─────────────────────────────────────────────────────────┤
│  Deployment      │  Heroku (Procfile + setup.sh)         │
└─────────────────────────────────────────────────────────┘
```

## Architecture

The system follows a **3-layer architecture**:

```
┌──────────────────────────────────────────────┐
│  Presentation Layer                          │
│  Streamlit Web App (src/app.py)              │
│  • Dropdown selection  • Poster grid layout  │
└──────────────────┬───────────────────────────┘
                   │
┌──────────────────▼───────────────────────────┐
│  Service Layer                               │
│  • recommend()  — similarity lookup & sort   │
│  • fetch_poster() — TMDB API image fetch     │
└──────────────────┬───────────────────────────┘
                   │
┌──────────────────▼───────────────────────────┐
│  Data Layer                                  │
│  movie_dict.pkl  → Movie metadata DataFrame  │
│  similarity.pkl  → Cosine similarity matrix  │
└──────────────────────────────────────────────┘
```

> **📖 Full architecture details:** [`docs/architecture.md`](docs/architecture.md)

## Algorithm

```mermaid
flowchart LR
    A[User Selects Movie] --> B[Find Index in DataFrame]
    B --> C[Extract Similarity Row]
    C --> D[Sort by Cosine Score]
    D --> E[Return Top 5 Movies]
    E --> F[Fetch TMDB Posters]
    F --> G[Display Results]
```

**Technique:** Content-Based Filtering  
**Similarity Metric:** Cosine Similarity  
**Feature Engineering:** Text vectorization on genres, keywords, cast, crew, and overview  
**Data Source:** TMDB 5000 Movies Dataset

> ⚠️ **Note:** The original model training notebook and evaluation metrics are not present in this repository. The precomputed `similarity.pkl` matrix was generated offline. See [`docs/repository_structure.md`](docs/repository_structure.md) for details.

## Repository Structure

```
Movie_Recommender_System/
├── src/
│   └── app.py                 # Streamlit application
├── models/
│   ├── movie_dict.pkl         # Movie metadata
│   ├── movies.pkl             # Processed DataFrame
│   └── similarity.pkl         # Similarity matrix
├── docs/
│   ├── architecture.md        # System architecture
│   ├── workflow.md            # User journey workflows
│   ├── mindmap.md             # Project concept maps
│   └── repository_structure.md
├── config/
│   └── setup.sh               # Deployment setup
├── requirements.txt
├── Procfile
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.9+
- pip package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/VamshiKrishnaMacha/Movie_Recommender_System.git
cd Movie_Recommender_System

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the application
streamlit run src/app.py
```

The app will open at `http://localhost:8501`.

### Heroku Deployment

```bash
# Ensure Heroku CLI is installed
heroku create your-app-name
git push heroku main
```

## Documentation

| Document | Description |
|----------|-------------|
| [`docs/architecture.md`](docs/architecture.md) | System architecture diagram & component design |
| [`docs/workflow.md`](docs/workflow.md) | End-to-end user journey & algorithm flow |
| [`docs/mindmap.md`](docs/mindmap.md) | Conceptual mind maps for the project |
| [`docs/repository_structure.md`](docs/repository_structure.md) | Detailed directory map & file guide |

## Project Analysis Summary

| Aspect | Finding |
|--------|---------|
| **Recommendation Technique** | Content-Based Filtering (Cosine Similarity) |
| **Model Training Code** | Not present in repository |
| **Evaluation Metrics** | None present (no RMSE, MAE, Precision, Recall) |
| **Dataset** | TMDB 5000 Movies Dataset |
| **Feature Engineering** | Text vectorization on genres, keywords, cast, crew, overview |
| **Model Artifacts** | Precomputed `.pkl` files (3.4 MB each) |
| **Missing Artifact** | `similarity.pkl` — referenced in code but not committed |

## Contributing

Contributions are welcome! Please see [`CONTRIBUTING.md`](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License — see [`LICENSE`](LICENSE) for details.

---

<div align="center">

Made with ❤️ and 🍿

</div>

