# 📄 AI-Powered Research Paper Summarizer

## 🚀 Overview

This project is a web-based application that automatically summarizes research papers (PDFs) using Artificial Intelligence. It extracts content, processes it using NLP models, and generates meaningful summaries along with question-answering capabilities.

---

## 🎯 Features

* 📑 Upload research paper (PDF)
* 🧠 Automatic text extraction and section detection
* ✂️ Smart summarization of content
* ❓ Question-answering using RAG (Retrieval-Augmented Generation)
* ⚡ Fast and efficient processing using vector database (FAISS)

---

## 🛠️ Tech Stack

* Python
* Flask (Backend)
* LangChain
* HuggingFace Transformers
* FAISS (Vector Database)
* Groq API (LLM)
* PyPDF2

---

## 📂 Project Structure

```
project/
│── app.py
│── requirements.txt
│── templates/
│── static/
│── uploads/
│── src/
│── research_paper_vector_db/
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```
git clone <your-repo-link>
cd <project-folder>
```

### 2. Create virtual environment

```
python -m venv researchenv
```

### 3. Activate environment

```
researchenv\Scripts\activate
```

### 4. Install dependencies

```
pip install -r requirements.txt
```

### 5. Add environment variables

Create a `.env` file and add:

```
GROQ_API_KEY=your_api_key_here
```

---

## ▶️ Run the Application

```
python app.py
```

Open browser:

```
http://127.0.0.1:5000/
```

---



## 🔮 Future Improvements

* Support for multiple file formats
* Better UI/UX
* Real-time chat interface
* Multi-language support

---

## 👨‍💻 Author

Rahul Dutta
B.Tech CSE (AI & ML)

---

## 📜 License

This project is for educational purposes.
