# 🤖 Chatbot using Machine Learning (Logistic Regression + TF-IDF)

This project is a simple **Machine Learning-based Chatbot** built with **Python, scikit-learn, and NLTK**.  
It uses **TF-IDF Vectorization** and a **Logistic Regression classifier** to predict the intent of user queries and respond accordingly.

---

## 📌 Features
- Handles multiple **intents** such as greetings, farewells, help, budget tips, credit score info, etc.
- Uses **TF-IDF Vectorizer** to convert text into numerical features.
- Uses **Logistic Regression** for intent classification.
- Provides **random responses** from predefined intent responses for variety.
- Can be extended to **Streamlit** or **Flask** for a web-based chatbot.

---

## 📂 Dataset / Intents
The intents are stored directly in the Python script as a list of dictionaries with:
- **tag** → Intent name (e.g., "greeting", "help", "budget").
- **patterns** → Example sentences users might say.
- **responses** → Possible replies the chatbot can give.
- **context** (optional) → Context for multi-turn conversation (not fully implemented here).

---
🚀 Future Improvements

Add more intents & responses for richer conversations.

Integrate with Flask or Streamlit for a web app.

Use word embeddings or transformers for better intent recognition.

Implement contextual conversation memory.

📜 License

This project is open-source under the MIT License.

---
Author

Saniya Chhabra
---
