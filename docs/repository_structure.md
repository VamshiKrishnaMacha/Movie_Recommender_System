# Repository Structure

```
Movie_Recommender_System/
│
├── 📁 src/                          # Application source code
│   └── app.py                       # Streamlit web application
│                                    #    - UI rendering
│                                    #    - Recommendation engine
│                                    #    - TMDB API integration
│
├── 📁 models/                       # Pre-trained model artifacts
│   ├── movie_dict.pkl               # Serialized movie metadata dictionary
│   ├── movies.pkl                   # Processed movie DataFrame
│   └── similarity.pkl               # Cosine similarity matrix (missing ⚠️)
│
├── 📁 docs/                         # Project documentation
│   ├── architecture.md              # System architecture diagram & design
│   ├── workflow.md                  # User journey & algorithm workflow
│   ├── mindmap.md                   # Project concept mind maps
│   └── repository_structure.md      # This file
│
├── 📁 assets/                       # Static assets (images, diagrams)
│                                    #    - Placeholder for screenshots, logos
│
├── 📁 config/                       # Configuration & deployment scripts
│   └── setup.sh                     # Streamlit cloud deployment setup
│
├── 📄 README.md                     # Project overview & getting started
├── 📄 requirements.txt              # Python dependencies
├── 📄 Procfile                      # Heroku deployment configuration
├── 📄 LICENSE                       # MIT License
├── 📄 CONTRIBUTING.md               # Contribution guidelines
└── 📄 .gitignore                    # Git ignore rules
```

## File Inventory

| File / Directory | Type | Purpose | Lines / Size |
|------------------|------|---------|-------------|
| `src/app.py` | Python | Streamlit application | ~50 lines |
| `models/movie_dict.pkl` | Binary | Movie metadata | ~3.4 MB |
| `models/movies.pkl` | Binary | Processed DataFrame | ~3.4 MB |
| `models/similarity.pkl` | Binary | Similarity matrix | ⚠️ **Missing** |
| `docs/*.md` | Markdown | Documentation | ~200 lines |
| `config/setup.sh` | Shell | Deployment config | ~12 lines |
| `requirements.txt` | Text | Dependencies | ~5 lines |
| `Procfile` | Text | Heroku config | 1 line |

## Navigation Guide

- **New to the project?** → Start with `README.md`, then `docs/architecture.md`
- **Want to run it?** → See `README.md` → Setup section
- **Want to understand the algorithm?** → See `docs/workflow.md`
- **Want to deploy?** → See `Procfile` and `config/setup.sh`
