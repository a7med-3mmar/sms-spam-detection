# SMS/Email Spam Classifier

A machine learning project to classify SMS/Email messages as **Spam** or **Not Spam** using **Natural Language Processing (NLP)** and a **Naive Bayes classifier**.

---

## Features
- Preprocesses text (tokenization, stopword removal, stemming).
- Uses **TF-IDF vectorization** for feature extraction.
- Trained with **Multinomial Naive Bayes**.
- Interactive web app built with **Streamlit**.

---

## 🛠️ Tech Stack
- Python 
- Scikit-learn
- NLTK
- Streamlit
- Pandas

---

## Project Structure
sms-spam-detection/
│── app.py # Streamlit app
│── model.pkl # Saved trained model
│── vectorizer.pkl # Saved TF-IDF vectorizer
│── notebook.ipynb # Training notebook
│── requirements.txt # Dependencies
│── README.md # Documentation


1. Clone the repo:
   ```bash
   git clone https://github.com/a7med_3mmar/sms-spam-detection.git
   cd sms-spam-detection


2. Install dependencies:

pip install -r requirements.txt


3. Run the Streamlit app:

streamlit run app.py
