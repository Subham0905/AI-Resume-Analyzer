# AI Resume Analyzer

## Project Overview
AI Resume Analyzer is an AI-powered web application developed using Python, Flask, and MySQL. It helps candidates analyze their resumes, identify relevant skills, and evaluate their compatibility with specific job descriptions. The system provides useful insights to improve resume quality and support better career opportunities.

## Features

- **User Authentication:** Secure registration and login for candidates and administrators.
- **Resume Upload:** Upload resumes in PDF and DOCX formats.
- **Resume Analysis:** Extract and analyze resume content.
- **Skill Identification:** Identify relevant skills from uploaded resumes.
- **Job Description Matching:** Compare resume skills with job requirements.
- **Analysis History:** View previous resume analysis results.
- **PDF Reports:** Generate and download detailed analysis reports.
- **Admin Dashboard:** Manage registered users and job listings.
- **Job Management:** Add, update, and manage available job opportunities.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL |
| Resume Processing | PDF and DOCX Extraction |
| Machine Learning | Scikit-learn |
| Development Environment | Visual Studio Code |

## Project Structure

```text
AI-Resume-Analyzer/
│
├── app.py
├── templates/
├── static/
├── uploads/
├── utils/
├── models/
├── requirements.txt
├── .env
└── README.md
```

## Installation and Setup

**1. Clone the Repository**

```bash
git clone https://github.com/your-username/AI-Resume-Analyzer.git
```

**2. Navigate to the Project Directory**

```bash
cd AI-Resume-Analyzer
```

**3. Create a Virtual Environment**

```bash
python -m venv venv
```

**4. Activate the Environment**

Windows:

```bash
venv\Scripts\activate
```

**5. Install Dependencies**

```bash
pip install -r requirements.txt
```

**6. Configure MySQL Database**

- Create a MySQL database named `ai_resume_analyzer`.
- Configure database credentials in the `.env` file.
- Ensure the MySQL server is running.

**7. Run the Application**

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## Application Modules

1. **Candidate Module:** Registration, login, resume upload, analysis, and report generation.
2. **Admin Module:** Dashboard, user management, and job management.
3. **Resume Analysis Module:** Resume text extraction, skill identification, and job description matching.
4. **Report Module:** Analysis history and downloadable PDF reports.

## Project Objectives

- Automate the resume analysis process.
- Help candidates identify their skills and missing requirements.
- Improve resume compatibility with job descriptions.
- Simplify the recruitment and resume evaluation process.
- Provide an easy-to-use platform for candidates and
