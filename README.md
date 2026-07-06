# 📰 Fake News Detection

A Machine Learning project that classifies news articles as **FAKE** or **REAL** using Natural Language Processing (NLP). The project utilizes **TF-IDF Vectorization** for feature extraction and a **Passive Aggressive Classifier** for text classification.

---

## 📌 Project Overview

The goal of this project is to automatically identify whether a news article is fake or real based on its textual content. This helps combat misinformation by leveraging machine learning and natural language processing techniques.

---

## 📊 Dataset

The dataset consists of news articles with the following columns:

- ID
- Title
- Text
- Label (FAKE / REAL)

> **Target Variable:** Label

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📚 Machine Learning & NLP Techniques

- Data Preprocessing
- Train-Test Split
- TF-IDF Vectorization
- Passive Aggressive Classifier
- Model Evaluation
- Confusion Matrix
- Accuracy Score

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Fake-News-Detection.git
```

Move into the project directory:

```bash
cd Fake-News-Detection
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

---

## 🚀 Usage

1. Open the Jupyter Notebook.

```bash
jupyter notebook
```

2. Run all notebook cells sequentially.

3. Load the dataset.

4. Train the model.

5. Test the model on unseen news articles.

Example:

```python
sample_news = [
    "Scientists discover a new renewable energy source that could revolutionize electricity generation."
]

vectorized_news = tfidf_vectorizer.transform(sample_news)
prediction = pac.predict(vectorized_news)

print("Prediction:", prediction[0])
```

---

## 🤖 Machine Learning Workflow

- Data Collection
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Text Preprocessing
- TF-IDF Feature Extraction
- Train-Test Split
- Model Training
- Prediction
- Performance Evaluation

---

## 📈 Model Evaluation

The model is evaluated using the following metrics:

- Accuracy Score
- Confusion Matrix

The project achieved an accuracy of approximately **93%** using the Passive Aggressive Classifier.

---

## ✨ Key Features

- Detects fake and real news articles
- Uses Natural Language Processing (NLP)
- TF-IDF feature extraction
- Passive Aggressive Classifier implementation
- Text classification with high accuracy
- Easy-to-understand Jupyter Notebook implementation

---

## 👨‍💻 Author

**Remas Alshely**


