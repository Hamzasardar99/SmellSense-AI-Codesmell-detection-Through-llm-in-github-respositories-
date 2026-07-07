# 🚀 CodeSage-LLM

> AI-powered Code Smell Detection and Intelligent Refactoring Recommendation System using Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG).

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![LLM](https://img.shields.io/badge/AI-LLM-orange)
![GitHub](https://img.shields.io/badge/GitHub-Repository-black)
![Status](https://img.shields.io/badge/Status-Under%20Development-yellow)

---

## 📖 Overview

CodeSage-LLM is an AI-powered software engineering assistant designed to automatically detect **Code Smells** in Java GitHub repositories and provide **intelligent refactoring recommendations** using **Large Language Models (LLMs)** and **Retrieval-Augmented Generation (RAG)**.

The goal is to help developers improve code quality, maintainability, and software design by combining traditional software metrics with modern AI techniques.

---

## ✨ Features

- 🔍 Analyze Java GitHub repositories
- 📂 Parse Java source code
- 📊 Extract software quality metrics
- 🧠 Detect multiple Code Smells
- 📈 Predict severity levels
- 💡 Generate AI-powered explanations
- 🔧 Recommend intelligent refactoring strategies
- 📄 Generate JSON and PDF reports

---

## 🏗️ Project Architecture

```text
GitHub Repository
        │
        ▼
Repository Cloning
        │
        ▼
Java Source Code Parsing
        │
        ▼
Metrics Extraction
        │
        ▼
Knowledge Base (Dataset)
        │
        ▼
Embeddings + FAISS
        │
        ▼
RAG Pipeline
        │
        ▼
Large Language Model
        │
        ▼
Code Smell Detection
        │
        ▼
Severity Prediction
        │
        ▼
Refactoring Recommendation
        │
        ▼
Analysis Report
```

---

## 🛠️ Technologies Used

- Python
- FastAPI
- LangChain
- FAISS
- OpenAI API
- GitPython
- Tree-sitter
- Pandas
- NumPy
- GitHub API
- JSON
- VS Code
- GitHub Copilot

---

## 📂 Project Structure

```text
CodeSage-LLM/

├── api/
├── data/
├── parser/
├── metrics/
├── rag/
├── embeddings/
├── llm/
├── frontend/
├── reports/
├── tests/
├── utils/
├── requirements.txt
├── README.md
└── main.py
```

---

## 📊 Dataset

The project utilizes a structured dataset containing:

- Repository Information
- Version History
- Software Metrics
- Code Smell Labels

The dataset is used as historical knowledge for Retrieval-Augmented Generation (RAG).

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/CodeSage-LLM.git
```

Move into the project:

```bash
cd CodeSage-LLM
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Run the application:

```bash
python main.py
```

Enter a GitHub repository URL:

```text
https://github.com/junit-team/junit4
```

The application will:

- Clone the repository
- Analyze Java files
- Detect code smells
- Predict severity
- Recommend refactoring
- Generate reports

---

## 📸 Demo

> Screenshots and demo video will be added soon.

---

## 🚧 Current Status

This project is currently under active development as part of my Software Development & Machine Learning Internship at WAPDA.

Future enhancements include:

- Multi-language support
- Fine-tuned LLM
- CI/CD Integration
- Docker Deployment
- Web Dashboard
- IDE Plugin

---

## 🤝 Contributors

- **Sardar Hamza** *(Project Developer)*
- 

---

## 🙏 Acknowledgements

Special thanks to my internship mentor and instructor for their continuous guidance and support throughout this project.

---

## 📜 License

This project is licensed under the MIT License.

---

⭐ If you found this project interesting, consider giving it a Star!
