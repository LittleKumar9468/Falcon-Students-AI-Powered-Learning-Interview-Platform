# Falcon Students — AI-Powered Learning & Interview Platform

An end-to-end learning and placement preparation platform built with **Python**, **Streamlit**, **Gemini API**, and **MongoDB**

## Key Features
- **RAG-Based AI Tutor:** Processes uploaded PDFs and syllabus notes to answer topic-specific questions with context-aware responses
- **Mock Interview Simulator:** Evaluates technical answers in real time using the Gemini API, complete with a custom HTML/JS voice-to-text module for audio responses, scoring, and structured feedback
- **Adaptive Quiz & Readiness Analytics:** Uses Pandas data pipelines to generate dynamic quizzes, track topic-wise accuracy, and estimate placement readiness
- **Secure Authentication:** Implements OTP-based email verification (SMTP), PBKDF2 password hashing, and JWT-style session management

## Tech Stack
- **Frontend & App Framework:** Streamlit, Custom HTML/CSS/JS
- **Backend & Data:** Python, MongoDB, Pandas
- **AI / LLM:** Google Gemini API, Retrieval-Augmented Generation (RAG)

## Run Locally
```bash
git clone [https://github.com/LittleKumar9468/Falcon-Students-AI-Powered-Learning-Interview-Platform.git](https://github.com/LittleKumar9468/Falcon-Students-AI-Powered-Learning-Interview-Platform.git)
cd Falcon-Students-AI-Powered-Learning-Interview-Platform
pip install -r requirements.txt
streamlit run app.py
