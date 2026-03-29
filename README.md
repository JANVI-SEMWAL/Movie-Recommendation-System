# Movie Recommendation System

> A production-ready, AI-powered movie recommendation system built with Django and advanced machine learning. Scalable from thousands to millions of movies.

## Table of Contents

- [Overview](#-overview)
- [Screenshots](#-screenshots)
- [Features](#-features)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [Model Training](#-model-training)
- [API Reference](#-api-reference)
- [Configuration](#-configuration)
- [Documentation](#-documentation)
- [Contributing](#-contributing)
- [License](#-license)

---

## Overview

The Movie Recommendation System provides intelligent movie suggestions using **content-based filtering** with TF-IDF and SVD dimensionality reduction. It features a modern web interface, RESTful API, and supports datasets from 2K to 1M+ movies.

### Why This Project?

- **Production Ready** - Security hardened, optimized, well-documented
- **Scalable Architecture** - Handles millions of movies efficiently
- **Modern Tech Stack** - Django 5.0, Python 3.10+, advanced ML
- **Easy to Use** - Simple installation, clear documentation
- **Flexible** - Train your own models or use demo models

### Key Technologies

- **Backend**: Django 6.0, Python 3.10+
- **ML/Data**: scikit-learn, pandas, numpy, scipy
- **Storage**: Parquet (efficient data format)
- **Deployment**: Render, Heroku, Docker compatible

## Features

### User Features

- **Smart Search** - Real-time autocomplete with fuzzy matching
- **AI Recommendations** - Content-based filtering with 15+ suggestions
- **Rich Metadata** - Ratings, votes, genres, production companies
- **External Links** - Google Search and IMDb integration
- **Responsive Design** - Works seamlessly on all devices
- **Fast Performance** - Sub-50ms recommendation generation

### Technical Features

- **Advanced ML** - TF-IDF + SVD dimensionality reduction
- **Scalable** - Handles 2K to 1M+ movies
- **Efficient Storage** - Parquet format with compression
- **Configurable** - Easy model switching via `MODEL_DIR`
- **REST API** - JSON endpoints for integration
- **Secure** - Production-ready security settings
- **Logging** - Comprehensive error tracking
- **Deployment Ready** - Render, Heroku, Docker configs included

---

## Quick Start

### Prerequisites

- Python 3.10 or higher
- pip package manager
- 8GB RAM (recommended for training)
- Git

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/JANVI-SEMWAL/Movie-Recommendation-System.git
cd movie-recommendation-system

# 2. Create virtual environment
python -m venv venv

# 3. Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Run database migrations
python manage.py migrate

# 6. Start the development server
python manage.py runserver
```

### Access the Application

Open your browser and navigate to:

```
http://localhost:8000
```

---

### Web Interface

1. **Search for a Movie**
   - Go to `http://localhost:8000`
   - Start typing a movie name in the search box
   - Select from autocomplete suggestions or type the full name

2. **View Recommendations**
   - Click "Get Recommendations"
   - Browse 15 similar movie suggestions
   - Each card shows: rating, release date, genres, production company

3. **Explore Movies**
   - Click "Google" to search for the movie
   - Click "IMDb" to view on IMDb (if available)
