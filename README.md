# 🚀 ResearchMind

### Multi-Agent AI Research Pipeline Powered by LangChain, Tavily & Mistral AI

[![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)]()
[![Streamlit](https://img.shields.io/badge/Streamlit-App-red?style=for-the-badge&logo=streamlit)]()
[![LangChain](https://img.shields.io/badge/LangChain-Agent-green?style=for-the-badge)]()
[![Mistral AI](https://img.shields.io/badge/Mistral-AI-purple?style=for-the-badge)]()

🌐 **Live Demo:** 
⭐ An intelligent multi-agent research platform that automates web research, information extraction, report generation, and quality review using collaborative AI agents.

---

## 📌 Overview

ResearchMind is a Multi-Agent AI Research System that leverages specialized AI agents to perform end-to-end research workflows autonomously.

Instead of relying on a single LLM response, ResearchMind orchestrates multiple intelligent agents that collaborate to:

* Search the web for relevant information
* Extract and analyze deep web content
* Generate structured research reports
* Critique and evaluate report quality
* Deliver publication-ready research results

---

## ✨ Key Features

### 🔍 Search Agent

* Real-time web search using Tavily Search API
* Reliable and recent information retrieval
* Intelligent source selection

### 📖 Reader Agent

* Content extraction and web scraping (BeautifulSoup)
* Key insight identification
* Information filtering and deep retrieval

### ✍️ Writer Agent

* Structured report generation
* Professional research formatting (Introduction, Key Findings, Conclusion, Sources)
* Clear and coherent content creation

### 🧠 Critique Agent

* Quality assurance & score rating (X/10)
* Detailed feedback on strengths and areas for improvement
* Constructive evaluation verdict

### 🎨 Modern User Interface

* Streamlit-powered interactive UI
* Real-time progress updates & workflow step tracking
* Interactive workflow visualization & report download

---

## 🏗️ Architecture

```text
User Query
    ↓
Search Agent  ──► Web Search (Tavily)
    ↓
Reader Agent  ──► Web Scraping (BeautifulSoup)
    ↓
Writer Agent  ──► Report Generation (Mistral AI)
    ↓
Critique Agent ──► Quality Review & Scoring
    ↓
Final Research Report
```

---

## 🛠️ Tech Stack

* **Language:** Python 3.11
* **Frontend:** Streamlit
* **Orchestration & LLM:** LangChain, Mistral AI (`mistral-small-latest`)
* **Search & Scraping:** Tavily Search API, BeautifulSoup4, Requests
* **Environment & Config:** python-dotenv, Pydantic

---

## 📂 Project Structure

```text
ResearchMind/
│
├── app.py              # Streamlit Web Application
├── agents.py           # Agent definitions (Search, Reader, Writer, Critique)
├── pipeline.py         # Multi-Agent Workflow Pipeline execution
├── tools.py            # Custom tools (Web Search & Web Scraping)
├── requirements.txt    # Project Python dependencies
├── runtime.txt         # Python runtime specification
├── .env                # API Keys configuration (gitignored)
├── .gitignore          # Ignored files for Git
│
└── README.md           # Project Documentation
```

---

## 🚀 Installation

### 1. Clone Repository

```bash
git clone https://github.com/Aanshikesh/ResearchMind.git

cd ResearchMind
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/Mac:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create `.env` file in the project root:

```env
MISTRAL_API_KEY=your_mistral_api_key
TAVILY_API_KEY=your_tavily_api_key
```

### 6. Run Locally

```bash
streamlit run app.py
```

---

## 🌐 Live Demo

https://researchmind-fjhr.onrender.com

---

## 🎥 Demo Video

Upload your demo video to YouTube and place the link here:

```text
https://youtu.be/your-video-id
```

---

## ☁️ Deployment

### Render Deployment

**Build Command:**

```bash
pip install -r requirements.txt
```

**Start Command:**

```bash
streamlit run app.py --server.address=0.0.0.0 --server.port=$PORT
```

**Environment Variables:**

```env
MISTRAL_API_KEY=xxxxxxxx
TAVILY_API_KEY=xxxxxxxx
```

---

## 🎯 Use Cases

* Academic Research
* Literature Reviews
* Technical Research
* Market Analysis
* Industry Reports
* Competitive Intelligence
* AI-Assisted Knowledge Discovery

---

## 🔮 Future Improvements

* PDF Export
* Citation Generation
* Research Memory
* Multi-Language Support
* RAG Integration
* Ollama Support
* Local LLM Support
* Advanced Fact Verification

---

## 👩‍💻 Author

### Aanshikesh

AI Enthusiast | Developer

Built with ❤️ using Streamlit, LangChain, Tavily Search, and Mistral AI.

GitHub: https://github.com/Aanshikesh

---

## ⭐ Support

If you found this project useful:

⭐ Star the repository

🍴 Fork the project

📢 Share it with fellow developers

Your support helps the project grow and reach more researchers and developers.
