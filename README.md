# Optimized Movie Recommendation System 🎬🧠

A content-based movie recommendation system built with Python, featuring an interactive graphical user interface (GUI) developed with Tkinter and powered by the MovieLens dataset.

---

## ⚡ The Optimization Challenge (Why this project matters)
The standout achievement of this project was engineering a solution around a massive memory bottleneck. A standard matrix-based approach for calculating similarity triggered a theoretical **60+ GB RAM requirement**, leading to an immediate `MemoryError` on standard hardware.

By redesigning the pipeline to compute vectors and metrics **on-demand** for the specific target item, the system was optimized to run seamlessly using **less than 1 MB of RAM** without compromising recommendation accuracy.

---

## 🛠️ Tech Stack & Ecosytem
* **Language:** Python
* **Data Processing:** Pandas & NumPy
* **Machine Learning:** Scikit-Learn (`TfidfVectorizer` & `Cosine Similarity`)
* **GUI / Interface:** Tkinter

---

## 🚀 Key Features
* **Smart Text Vectorization:** Uses TF-IDF to analyze and extract core themes from movie overviews and genres.
* **Real-Time Similarity Matrix:** Calculates cosine similarity on the fly, preventing memory overloads.
* **User-Friendly GUI:** A clean, responsive desktop interface with a search bar and dedicated results box to fetch recommendations instantly.

---

## 📦 How to Run
1. Clone the repository.
2. Place the MovieLens dataset files inside the project directory.
3. Run the main script:
   ```bash
   python main.py
