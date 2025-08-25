# 🎬 Movie Recommendation System

This project implements a **Movie Recommendation System** using the MovieLens 100K dataset.  
The goal is to recommend movies to users based on their past preferences and the preferences of similar users.

---

## 🔍 Project Description
- **Dataset:** [MovieLens 100K](https://grouplens.org/datasets/movielens/100k/)  
- Built a **User-Item Matrix** from user ratings.  
- Calculated **User Similarity** using Cosine Similarity.  
- Implemented **User-Based Collaborative Filtering** to generate recommendations.  
- Evaluated the system using **Precision@K**.  
- Exported personalized recommendations for each user into a CSV file.  

---

## ⚙️ Tools & Libraries
- Python  
- Pandas  
- NumPy  
- Scikit-learn  

---

## 📊 Results
- Achieved an average **Precision@5 ≈ 0.60** across users.  
- Generated a CSV file containing top recommendations for each user along with Precision scores.  

---

## 🚀 Bonus
- Also implemented **Item-Based Collaborative Filtering** for comparison.  
