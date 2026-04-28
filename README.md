# 🧠 News Text Clustering (K-Means & Hierarchical)

## 📌 Overview
This project applies **unsupervised machine learning** to cluster news statements based on textual similarity.  
It uses NLP techniques to preprocess text and compares **K-Means** and **Agglomerative Hierarchical Clustering**.

---

## ⚙️ Tech Stack
- Python
- NumPy, Pandas
- NLTK (text preprocessing)
- Scikit-learn
- Matplotlib, Seaborn

---

## 🔍 Workflow
1. **Data Cleaning**
   - Removed irrelevant columns
   - Balanced dataset across labels

2. **Text Preprocessing**
   - Lowercasing
   - Tokenization
   - Stopword & punctuation removal
   - Stemming (Porter Stemmer)

3. **Feature Engineering**
   - TF-IDF Vectorization

4. **Dimensionality Reduction**
   - PCA (2D for visualization)

5. **Clustering**
   - K-Means (Elbow Method → optimal K=6)
   - Agglomerative Hierarchical Clustering

---

## 📊 Results

| Algorithm | Silhouette Score |
|----------|----------------|
| K-Means | 0.358 |
| Hierarchical Clustering | **0.524** |

👉 Hierarchical clustering performed better on this dataset.

---

## 📈 Visualizations
- Elbow Method graph (K selection)
- K-Means cluster plot
- Dendrogram (hierarchical clustering)
- Cluster comparison charts

---

## 🧪 Sample Predictions
The model can cluster new unseen text after:
- preprocessing
- vectorization
- PCA transformation

Example:
```python
"The Chicago Bears have had more starting quarterbacks..."
→ Cluster 2

🚀 Key Takeaways
NLP preprocessing significantly improves clustering quality
Hierarchical clustering captured structure better than K-Means
PCA helps visualize high-dimensional text data effectively 

👤 Author

Mohammad
