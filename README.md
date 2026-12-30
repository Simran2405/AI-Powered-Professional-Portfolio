

### An AI-Powered Resume Assistant Built with FastAPI and Groq

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/LLM-Groq-orange" alt="Groq">
  <img src="https://img.shields.io/badge/Interface-HTML%20%7C%20CSS%20%7C%20JavaScript-yellow" alt="Frontend">
</p>

---

## 🌟 Overview

**HireMe AI** is an AI-powered resume assistant that allows users to interact with a candidate's resume through natural-language questions.

Instead of manually searching through a resume, users can ask questions about the candidate's skills, education, work experience, and projects. The application reads the resume PDF, uses a Groq-hosted language model to understand its content, and generates relevant answers through a simple web interface.

The project combines a **FastAPI backend**, **Groq LLM integration**, and a frontend built with **HTML, CSS, and JavaScript**.

## 🎯 Project Objectives

- Build an AI-powered assistant that can answer questions using resume content.
- Extract text from PDF resumes.
- Convert resume information into a structured representation.
- Use a Large Language Model (LLM) to generate context-aware answers.
- Provide a simple, interactive chat interface.
- Connect the frontend and backend through FastAPI endpoints.

## ✨ Key Features

- **PDF Resume Reading:** Extracts text from a resume PDF.
- **Resume Parsing:** Uses an LLM to organize resume information into structured fields.
- **AI-Powered Question Answering:** Answers questions based on the resume content.
- **Interactive Chat Interface:** Allows users to ask questions in natural language.
- **FastAPI Backend:** Provides API endpoints for the frontend.
- **Environment-Based API Configuration:** Keeps the Groq API key in a local `.env` file rather than hardcoding it in the source code.

## 🧠 How It Works

1. The application loads the candidate's resume PDF.
2. Text is extracted from the PDF.
3. The extracted resume content is processed into structured information using the Groq LLM.
4. A user submits a question through the chat interface.
5. The backend sends the question and relevant resume context to the language model.
6. The generated answer is returned to the frontend and displayed in the chat.

## 🏗️ Application Architecture

```text
                 HIREME AI
                     |
          +----------+----------+
          |                     |
      Frontend               Resume PDF
   HTML / CSS / JS                |
          |                 Text Extraction
          |                     |
          +----------+----------+
                     |
                FastAPI
                     |
              Resume Parsing
                     |
                 Groq LLM
                     |
             Question Answering
                     |
              Generated Answer
                     |
              Chat Interface
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Large Language Model | Groq API |
| Model Used | `openai/gpt-oss-120b` |
| PDF Processing | pypdf |
| Data Validation | Pydantic |
| Environment Variables | python-dotenv |
| Frontend | HTML, CSS, JavaScript |
| ASGI Server | Uvicorn |
| Development Tools | VS Code, Git, GitHub |

## 📂 Project Structure

```text
HireMe-AI/
│
├── frontend/
│   └── index.html
│
├── hiremeai.py
├── hiremeai-resume.pdf
├── .env                  # Local secrets; not committed
├── .env.example          # Example environment configuration
├── .gitignore
├── requirements.txt      # Dependency list (if present)
└── README.md
```

> **Note:** The structure above describes the main files used by the application. Adjust the dependency-file name in this section if your repository uses a different filename.

## ⚙️ Installation and Setup

Follow these steps to run HireMe AI locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/HireMe-AI.git
```

### 2. Navigate to the Project Directory

```bash
cd HireMe-AI
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

If your repository contains `requirements.txt`, run:

```bash
pip install -r requirements.txt
```

If you have not created a dependency file yet, install the packages used by the application:

```bash
pip install fastapi uvicorn groq python-dotenv pydantic pypdf
```

### 5. Configure the Groq API Key

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Get an API key from the [Groq Console](https://console.groq.com/).

**Security:** Never commit your `.env` file or publish your API key. Keep `.env` in `.gitignore`. You can include `.env.example` with placeholder values so other developers know which environment variables are required.

### 6. Add a Resume PDF

Place the resume PDF in the project root and ensure the filename matches the path configured in `hiremeai.py`.

For example:

```text
hiremeai-resume.pdf
```

Do not publish a resume containing personal information unless you have permission to do so.

### 7. Run the Application

Start the FastAPI server:

```bash
uvicorn hiremeai:app --reload
```

Open the application in your browser:

```text
http://127.0.0.1:8000/
```

To explore and test the API endpoints, visit:

```text
http://127.0.0.1:8000/docs
```

## 💬 Using the Application

1. Start the FastAPI server.
2. Open the local application URL in your browser.
3. Enter a question about the candidate's resume in the chat interface.
4. Submit the question.
5. Read the AI-generated response.

Example questions:

- What technical skills does the candidate have?
- Summarize the candidate's projects.
- What is the candidate's educational background?
- Which programming languages are mentioned in the resume?
- Describe the candidate's experience.

Responses depend on the information available in the supplied resume.

## 🔐 Security and Privacy

- Store API credentials in `.env`.
- Keep `.env` and virtual-environment folders out of version control.
- Do not upload private resumes or personal documents without permission.
- Use placeholder values in `.env.example`; never put real API keys in it.

## 🚀 Future Enhancements

- Allow users to upload resumes through the web interface.
- Support multiple resume formats and multiple candidates.
- Add resume summarization and skill extraction views.
- Add candidate-to-job-description matching.
- Include conversation history.
- Improve error handling and input validation.
- Deploy the application to a cloud platform.

## ⚠️ Current Scope and Limitations

- The current workflow is configured around a resume PDF stored by the application.
- Answers are based on the content extracted from that resume and may be limited by PDF text quality.
- AI-generated responses can occasionally be incomplete or inaccurate; verify important candidate information against the original resume.
- A valid Groq API key and an active internet connection are required for LLM requests.

## 👨‍💻 Author

**Simran Choure**

M.Tech | Computer Science and Technology

Interested in Artificial Intelligence, Machine Learning, Generative AI, and building practical AI-powered applications.

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

Suggestions, feedback, and contributions are welcome!

---

**HireMe AI — Making Resume Information Easier to Explore with AI.** 🚀


