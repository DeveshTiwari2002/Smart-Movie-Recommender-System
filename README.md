# Smart Movie Recommender System

## Project Overview

The Smart Movie Recommender System is a Machine Learning and Natural Language Processing (NLP) based web application that recommends movies similar to a user-selected movie using Content-Based Filtering techniques.

The system analyzes movie metadata such as:
- Genres
- Keywords
- Cast
- Crew
- Movie Overview

and recommends movies with similar content.

The project demonstrates the practical implementation of:
- Recommendation Systems
- Natural Language Processing
- Machine Learning
- Streamlit Web Application Development

---

# Features

- Content-Based Movie Recommendation
- NLP-based Text Processing
- Cosine Similarity Calculation
- Interactive Streamlit Web Interface
- Fast and Efficient Recommendation System
- User-Friendly Design

---

# Technologies Used

## Programming Language
- Python

## Libraries Used
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Pickle
- Streamlit

## Tools & Platforms
- Jupyter Notebook
- PyCharm
- Miniconda / Anaconda

---

# Dataset Used

The project uses the TMDB 5000 Movies Dataset.

Files Used:
- tmdb_5000_movies.csv
- tmdb_5000_credits.csv

Dataset Source:
TMDB (The Movie Database)

---

# Machine Learning Techniques Used

- Content-Based Filtering
- Natural Language Processing (NLP)
- CountVectorizer
- Cosine Similarity
- Stemming using PorterStemmer

---

# Project Workflow

Dataset Collection  
↓  
Data Preprocessing  
↓  
Feature Engineering  
↓  
Tags Creation  
↓  
Natural Language Processing  
↓  
Text Vectorization  
↓  
Cosine Similarity Calculation  
↓  
Movie Recommendation  
↓  
Streamlit Web Application

---

# Project Structure

Smart-Movie-Recommender-System/

├── app.py  
├── Smart_movies_recommender_system.ipynb  
├── movie_dict.pkl  
├── similarity.pkl  
├── tmdb_5000_movies.csv  
├── tmdb_5000_credits.csv  
├── README.md  
└── Project_Report.pdf  

---

# How to Run the Project

## Step 1: Install Required Libraries

```bash
pip install pandas numpy scikit-learn nltk streamlit
```

## Step 2: Run the Streamlit Application

```bash
streamlit run app.py
```

---

# Output

The system recommends top similar movies based on the selected movie.

Example:
- Input Movie: Batman Begins
- Recommended Movies:
  - The Dark Knight
  - Batman
  - Batman Returns
  - The Prestige
  - Man of Steel

---

# Future Enhancements

- Add TMDB API integration
- Display movie posters and ratings
- Add collaborative filtering
- Improve UI design
- Deploy application on cloud platforms

---

# Developed By

Devesh Tiwari

---

# Project Type

Machine Learning + NLP + Recommendation System

---

# Conclusion

The Smart Movie Recommender System successfully demonstrates how Machine Learning and NLP techniques can be used to build an intelligent recommendation engine. The project provides accurate movie recommendations using movie metadata and cosine similarity, along with an interactive web application interface using Streamlit.
