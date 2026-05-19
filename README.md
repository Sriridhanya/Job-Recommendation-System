# 🚀 AI-Powered Job Recommendation System
Updated project documentation

An end-to-end AI-based Job Recommendation and Resume Matching platform built using **Sentence Transformers**, **FAISS Vector Search**, **FastAPI**, and **Streamlit**.

This project recommends:

* ✅ Best matching jobs for a resume
* ✅ Best matching resumes for a job description
* ✅ Skill overlap explanations using NLP
* ✅ Real-time API + interactive UI

Designed as a production-style AI/ML application for placements, internships, and portfolio showcasing.

---

# 📌 Features

## 🔹 Resume → Job Recommendation

Paste a resume and get:

* Top matching jobs
* Similarity scores
* Company details
* Skill match explanations

---

## 🔹 Job → Resume Recommendation

Paste a job description and get:

* Top matching resumes
* Resume category
* Skill overlap
* Resume previews

---

## 🔹 AI Embedding Search

Uses:

* `sentence-transformers/all-MiniLM-L6-v2`
* Semantic vector embeddings
* FAISS similarity search

---

## 🔹 Explainable Recommendations

NLP-based skill extraction engine:

* Python
* SQL
* AWS
* Machine Learning
* FastAPI
* Docker
* NLP
* etc.

---

# 🧠 Tech Stack

| Technology            | Purpose                  |
| --------------------- | ------------------------ |
| Python                | Core development         |
| Sentence Transformers | Text embeddings          |
| FAISS                 | Vector similarity search |
| FastAPI               | Backend REST API         |
| Streamlit             | Frontend UI              |
| Pandas                | Data processing          |
| NumPy                 | Numerical operations     |
| PyArrow               | Parquet handling         |

---

# 📂 Project Structure

```text
job-recommendation-embeddings/
│
├── api/
│   └── app.py
│
├── data/
│   ├── processed/
│   │   ├── jobs.parquet
│   │   └── resumes.parquet
│   │
│   └── artifacts/
│       ├── job_embeddings.npy
│       ├── resume_embeddings.npy
│       ├── job_index.faiss
│       └── resume_index.faiss
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_embeddings.ipynb
│   └── 04_evaluation.ipynb
│
├── src/
│   ├── preprocess.py
│   ├── text_builder.py
│   ├── embed.py
│   ├── embed_resumes.py
│   ├── index_faiss.py
│   ├── recommend.py
│   ├── recommend_resumes.py
│   ├── explain.py
│   └── utils.py
│
├── ui/
│   └── streamlit_app.py
│
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

## 1️⃣ Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/job-recommendation-embeddings.git

cd job-recommendation-embeddings
```

---

## 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Project

# Step 1 — Start FastAPI Backend

```bash
python -m uvicorn api.app:app --reload
```

Backend runs on:

```text
http://127.0.0.1:8000
```

Swagger API Docs:

```text
http://127.0.0.1:8000/docs
```

---

# Step 2 — Start Streamlit UI

Open another terminal:

```bash
streamlit run ui/streamlit_app.py
```

Frontend runs on:

```text
http://localhost:8501
```

---

# 🧪 Example Usage

# Resume Input

```text
Python developer with experience in AWS,
ETL pipelines, SQL, and machine learning.
```

# Output

```text
Top Matches:

1. Data Engineer — Amazon
   Similarity Score: 0.87
   Matched Skills: Python, SQL, AWS

2. ML Engineer — Stripe
   Similarity Score: 0.84
   Matched Skills: Python, Machine Learning

3. Data Scientist — Uber
   Similarity Score: 0.81
   Matched Skills: Python, ML
```

---

# 🔍 API Endpoints

## GET /

Health check endpoint.

---

## POST /recommend

Recommend jobs from resume text.

### Request

```json
{
  "resume_text": "Python developer with AWS and SQL",
  "top_k": 5
}
```

---

## POST /recommend-resumes

Recommend resumes from job description.

### Request

```json
{
  "job_text": "Looking for ML engineer with Python and AWS",
  "top_k": 5
}
```

---

# 🧠 AI Workflow

## Step 1 — Data Preprocessing

* Clean resumes/jobs
* Normalize text
* Build searchable job text

---

## Step 2 — Embedding Generation

Generate semantic embeddings using:

```python
SentenceTransformer("all-MiniLM-L6-v2")
```

---

## Step 3 — Vector Search

Store embeddings inside:

* FAISS IndexFlatL2

Perform:

* semantic nearest-neighbor search

---

## Step 4 — Explanation Engine

Extract overlapping skills between:

* Resume
* Job description

---

## Step 5 — UI + API

* FastAPI backend
* Streamlit frontend
* Real-time recommendations

---

# 📈 Future Improvements

* 🔹 Hybrid recommendation system
* 🔹 Resume PDF upload
* 🔹 Job scraping pipeline
* 🔹 Advanced ranking models
* 🔹 LLM-based explanation engine
* 🔹 Docker deployment
* 🔹 Cloud hosting (AWS/GCP/Azure)
* 🔹 Authentication system

---

# 🎯 Learning Outcomes

This project demonstrates:

* NLP pipelines
* Semantic search
* Vector databases
* Information retrieval
* REST API development
* ML system architecture
* End-to-end AI application deployment

---

# 👨‍💻 Author

**Sriridhanya Balakrishnan**

* AI & ML Enthusiast
* Software Engineering Aspirant
* Interested in NLP, Recommendation Systems, and Generative AI

LinkedIn: https://www.linkedin.com/in/sriridhanya-balakrishnan-255724321/

GitHub: https://github.com/Sriridhanya


---

# ⭐ If You Like This Project

Give the repository a ⭐ on GitHub and connect with me on LinkedIn.
