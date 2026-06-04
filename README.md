# 🔮 Next Word Predictor using LSTM

A deep learning NLP project that predicts the next word in a sentence using an LSTM model trained on a real-world quotes dataset, served via a Flask web application.

---

## 📁 Project Structure

Next_Word_Predictor/
│
├── app.py              # Flask web app
├── lstm_model.h5       # Trained LSTM model
├── tokenizer.pkl       # Fitted tokenizer
├── max_len.pkl         # Max sequence length
├── requirements.txt    # Dependencies
└── README.md

---

## 📊 Dataset

- **Source:** Quotes Dataset (Kaggle)
- **Size:** ~3,038 quotes across 1,005 unique authors
- **Columns:** `quote`, `Author`
- **Notable authors:** Cassandra Clare (92), J.K. Rowling (71), Albert Einstein (51), Mark Twain (48)
- **Avg quote length:** ~155 characters

---

## 🧠 Model Overview

- **Architecture:** LSTM (Long Short-Term Memory)
- **Task:** Next word prediction (language modeling)
- **Input:** A seed sentence
- **Output:** Top-5 most probable next words with confidence scores
- **Training data:** 3,038 literary and motivational quotes

---

## 📈 Performance

- **Training Accuracy:** ~85% on validation split

---

## 🚀 How to Run Locally

### 1. Clone the repository
git clone https://github.com/SharmaSarthak13/Next_Word_Predictor.git
cd Next_Word_Predictor

### 2. Install dependencies
pip install -r requirements.txt

### 3. Run the app
python app.py

### 4. Open in browser
http://localhost:5000

---

## 🖥️ Features

- Enter any sentence and get the next word predicted
- View Top-5 predictions with probability scores
- Trained on real literary quotes from 1,000+ authors
- Clean web UI via Flask

---

## 📦 Requirements

flask
numpy
tensorflow==2.15.0
keras
pandas

---

## 👤 Author

Sarthak Sharma — https://github.com/SharmaSarthak13
