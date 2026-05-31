# 🔮 Next Word Prediction using LSTM

A deep learning project that predicts the next word in a sentence using an LSTM model, served via a Flask web app.

---

## 📁 Project Structure
Next_Word_Pred/
│
├── app.py               # Flask web app
├── lstm_model.h5        # Trained LSTM model
├── tokenizer.pkl        # Fitted tokenizer
├── max_len.pkl          # Max sequence length
├── requirements.txt     # Dependencies
└── README.md

---

## 🧠 Model Overview

- **Architecture:** LSTM (Long Short-Term Memory)
- **Task:** Next word prediction (language modeling)
- **Input:** A seed sentence
- **Output:** Top-K most probable next words with confidence scores

---

## 🚀 How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/Next_Word_Pred.git
cd Next_Word_Pred
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the app
```bash
python app.py
```

### 4. Open in browser
http://localhost:5000
---

## 🖥️ Features

- Enter any sentence and predict the next word
- View **Top 5 predictions** with probability scores
- Clean and simple web UI
- Fast inference using pre-trained LSTM model

---

## 📦 Requirements
flask
numpy
tensorflow==2.15.0
---

## 📸 Screenshot

> Add a screenshot of your app here

---

## 📌 Notes

- Make sure `lstm_model.h5`, `tokenizer.pkl`, and `max_len.pkl` are in the same folder as `app.py`
- Model was trained using Keras with TensorFlow 2.15.0 backend

---

## 👤 Author

Sarthak Sharma
[Sharmasarthak13](https://github.com/SharmaSarthak13)
