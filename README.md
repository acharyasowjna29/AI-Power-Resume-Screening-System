# AI-Power-Resume-Screening-System

Project Overview

The AI-Powered Resume Screening System is a web-based application designed to simplify the recruitment process by automatically analysing and evaluating resumes based on a given job description.

The application allows recruiters to upload multiple resumes in PDF format, compare candidates against job requirements, identify relevant skills, and generate useful screening insights.

Objectives

- Automate the initial resume screening process.
- Analyse resumes based on job descriptions.
- Identify matching and missing skills.
- Evaluate candidates based on skills and CGPA criteria.
- Reduce manual effort in the recruitment process.

Technologies Used

- **Python** – Core programming language.
- **Streamlit** – Web application interface.
- **FAISS** – Vector similarity search.
- **Sentence Transformers** – Text embeddings using `all-MiniLM-L6-v2`.
- **LLM Integration** – AI-powered analysis using an OpenAI-compatible chat model.
- **Google Colab** – Development and experimentation environment.

Key Features

- Upload multiple resumes in PDF format.
- Upload a job description.
- Extract and analyse resume content.
- Compare candidate profiles with job requirements.
- Identify matching and missing skills.
- Consider CGPA and skills-based criteria.
- Generate candidate summaries.
- Display screening results in a structured table.

How It Works

1. Upload multiple candidate resumes in PDF format.
2. Upload the job description.
3. Extract relevant information from the resumes.
4. Generate text embeddings for semantic comparison.
5. Compare candidate information with job requirements.
6. Analyse skills and CGPA criteria.
7. Display the final screening results.

Project Structure

```text
AI-Resume-Screening/
│
├── app.py
├── requirements.txt
├── README.md
└── .env
```

Future Improvements

- Improve resume parsing accuracy.
- Add candidate ranking and filtering.
- Support additional resume formats.
- Improve the user interface.
- Deploy the application for wider accessibility.
