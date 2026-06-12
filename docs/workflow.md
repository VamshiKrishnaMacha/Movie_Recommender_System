# Workflow Diagram

## End-to-End User Journey

```mermaid
flowchart LR
    A[User Opens App] --> B[App Loads Model Artifacts]
    B --> C[Movie Dropdown Populates]
    C --> D[User Selects a Movie]
    D --> E{Click Recommend}
    E -->|Yes| F[Compute Cosine Similarity]
    F --> G[Sort & Pick Top 5]
    G --> H[Fetch Posters from TMDB]
    H --> I[Display 5 Movie Cards]
    I --> J[User Views Results]
    E -->|No| D
    J --> K{Want Another?}
    K -->|Yes| D
    K -->|No| L[Exit]
```

## Algorithm Workflow

```mermaid
flowchart TD
    subgraph Input["📥 Input"]
        M[Selected Movie Title]
    end

    subgraph Processing["🔧 Processing"]
        I1[Find Movie Index<br/>in DataFrame]
        I2[Extract Similarity Row]
        I3[Enumerate & Sort by Score]
        I4[Skip Self & Take Top 5]
    end

    subgraph Enrichment["✨ Enrichment"]
        E1[For Each Recommended Movie]
        E2[Extract Movie ID]
        E3[Call TMDB API]
        E4[Fetch Poster URL]
    end

    subgraph Output["📤 Output"]
        O[5 Movie Titles + Posters]
    end

    M --> I1
    I1 --> I2
    I2 --> I3
    I3 --> I4
    I4 --> E1
    E1 --> E2
    E2 --> E3
    E3 --> E4
    E4 --> O
```

## Cold Start vs. Warm Start

| Phase | Action | Duration |
|-------|--------|----------|
| **Cold Start** | Load `movie_dict.pkl` + `similarity.pkl` | ~1-2s (one-time) |
| **Warm Start** | Recommendations from cached DataFrame | ~100-300ms |
| **API Calls** | TMDB poster fetch (5 parallel implied) | ~500-1500ms |

## Error Handling Flow

```mermaid
flowchart TD
    A[API Call] --> B{Success?}
    B -->|Yes| C[Parse JSON]
    C --> D[Extract poster_path]
    B -->|No| E[Return Fallback Placeholder]
    D --> F{poster_path exists?}
    F -->|Yes| G[Return Full URL]
    F -->|No| E
```
