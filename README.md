# Hybrid Anime Recommendation System

This project presents a comprehensive, end-to-end hybrid recommendation system for anime. It combines the strengths of both **Collaborative Filtering** and **Content-Based Filtering** to provide accurate, personalized, and explainable recommendations.

The entire project, from data exploration and cleaning to model development and evaluation, is documented to showcase a complete machine learning workflow.

### Key Features
- **Hybrid Model:** Integrates a **Collaborative Filtering** model (SVD) with a **Content-Based Filtering** model (NLP Embeddings) to achieve superior recommendation accuracy.
- **Data-Driven Performance:** The final hybrid model achieved a **17.4% lift in NDCG@10** and a **15.6% lift in Precision@10** over the next-best model, demonstrating a clear and quantifiable improvement.
- **Modern NLP:** Leverages a **Sentence Transformer** model to convert anime metadata (genre, type, etc.) into meaningful vector embeddings, allowing the system to understand nuanced content similarities.
- **Performance Optimized:** The codebase is engineered for efficiency, using vectorized NumPy and SciPy operations to dramatically speed up computations for hyperparameter tuning and evaluation.
- **Explainability:** Includes a feature that provides "Because you liked..." style explanations, enhancing user trust by revealing the logic behind its suggestions.

---

### Key Insights from Exploratory Data Analysis

A detailed EDA was conducted to understand the dataset's characteristics, which directly informed the modeling strategy. *(The full analysis can be found in `Exploratory_Data_Analysis.ipynb`.)* Key findings include:

1.  **Long-Tail Distribution:** The dataset exhibits a classic long-tail pattern for both user activity and anime popularity. A vast number of animes have received very few ratings, and many users have rated only a handful of titles.
    *   **Impact:** This highlights the "cold-start" problem and was the primary motivator for developing a **hybrid model**, as a pure collaborative filtering approach would struggle with less popular items.

2.  **Positive Rating Skew:** User ratings are heavily skewed towards positive scores, with 7, 8, 9, and 10 being the most common ratings.
    *   **Impact:** This insight confirmed the necessity of applying **user-specific demeaning** (subtracting each user's average rating) as a crucial preprocessing step to normalize individual biases before training the SVD model.

3.  **Popularity Bias:** A small number of highly popular animes (like "Death Note") dominate the dataset, accounting for a disproportionately large share of ratings.
    *   **Impact:** This reinforced the need for a personalized approach. While a simple popularity model serves as a strong baseline, the hybrid system is designed to surface less-known but highly relevant "long-tail" content for individual users.

---

### Final Evaluation Results

The models were rigorously evaluated on a test set of **66,351 users** using a "leave-one-out" strategy. The hybrid model demonstrated clear superiority across all metrics.

| Model      | NDCG@10 | Precision@10 |
|------------|---------|--------------|
| POP        | 0.0598  | 0.1099       |
| CB         | 0.0260  | 0.0403       |
| CF         | 0.0690  | 0.1107       |
| **HYBRID** | **0.0810**  | **0.1280**   |

---

### Tech Stack
- **Languages:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, SciPy
- **NLP:** Sentence-Transformers (Hugging Face)
- **Environment:** Jupyter Notebook / Google Colab

---

### Project Structure
```text
duplicate-question-pair-detection/
├── readme.md
├── requirements.txt
├── Exploratory_Data_Analysis.ipynb 
├── Hybrid_anime_Recommendation.ipynb

```

---

### How to Run This Project
1.  **Clone the Repository**
    ```bash
    git clone https://github.com/Imro-iitr6394/hybrid_recommender.git
    cd hybrid-anime-recommender
    ```

2.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```


3  **Run the Notebooks**
    - To see the data analysis, open and run `Exploratory_Data_Analysis.ipynb`.
    - To run the full recommendation system pipeline, open and run `anime_recommendation_system.ipynb`.
