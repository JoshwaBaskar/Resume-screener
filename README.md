# 🚀 HireSense AI – Intelligent Resume Screening & Candidate Matching System

<p align="center">
  <strong>AI-Powered Recruitment | Smart Resume Analysis | Intelligent Candidate Matching</strong>
</p>

<p align="center">
  <a href="https://resume-screener-pyyy.onrender.com">
    <img src="https://img.shields.io/badge/🚀_Live_Demo-Visit_HireSense_AI-2563EB?style=for-the-badge" alt="Live Demo"/>
  </a>
  <img src="https://img.shields.io/badge/Status-Live-success?style=for-the-badge" alt="Status"/>
  <img src="https://img.shields.io/badge/AI-Gemini-orange?style=for-the-badge" alt="AI"/>
</p>

---

## 🌟 Overview

**HireSense AI** is an AI-powered resume screening and candidate matching platform designed to simplify and modernize the recruitment process.

The platform leverages Artificial Intelligence, Natural Language Processing (NLP), and semantic similarity techniques to analyze resumes, evaluate candidate qualifications, calculate ATS compatibility scores, and identify the most suitable candidates based on job descriptions.

Instead of manually reviewing hundreds of resumes, recruiters can use HireSense AI to automate resume analysis, improve candidate shortlisting, and make data-driven recruitment decisions.

### 🔗 Live Application

**Experience HireSense AI:**  
https://resume-screener-pyyy.onrender.com

---

## ✨ Key Features

### 🤖 AI-Powered Resume Analysis
- Automated resume parsing and information extraction.
- AI-powered candidate profile analysis.
- Extracts relevant skills, qualifications, and experience.
- Intelligent resume evaluation using Google Gemini API.

### 📊 ATS Compatibility Scoring
- Generates ATS compatibility scores.
- Evaluates candidate qualifications against job requirements.
- Identifies relevant skills and missing requirements.
- Helps recruiters prioritize suitable candidates.

### 🎯 Intelligent Candidate Matching
- Semantic matching between resumes and job descriptions.
- Vector-based similarity search using ChromaDB.
- Identifies candidates based on contextual relevance.
- Improves candidate shortlisting accuracy.

### 👨‍💼 Recruiter Dashboard
- Centralized candidate management.
- Resume analysis and candidate ranking.
- Recruitment insights and analytics.
- Simplified candidate evaluation workflow.

### 🔐 Secure Authentication
- User registration and login.
- JWT-based authentication.
- Protected application endpoints.
- Secure password hashing.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Python, FastAPI |
| AI Integration | Google Gemini API |
| Machine Learning | NLP, Semantic Similarity |
| Vector Database | ChromaDB |
| Database | MongoDB |
| Authentication | JWT |
| Containerization | Docker |
| API Communication | REST APIs |
| Version Control | Git, GitHub |
| Deployment | Render |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Recruiter / User] --> B[React Frontend]
    B --> C[FastAPI Backend]
    C --> D[JWT Authentication]
    C --> E[Resume Processing Engine]
    E --> F[Google Gemini API]
    E --> G[ChromaDB Vector Database]
    G --> H[Semantic Matching]
    H --> I[ATS Scoring and Ranking]
    I --> J[MongoDB]
    J --> K[Recruiter Dashboard]
```

---

## 🔄 How It Works

1. **User Authentication:** Recruiters register or log in securely.
2. **Resume Upload:** Users upload candidate resumes.
3. **Resume Parsing:** The system extracts relevant candidate information.
4. **AI Analysis:** Google Gemini analyzes resume content and extracts meaningful insights.
5. **Job Description Matching:** The platform compares candidate profiles with job requirements.
6. **Semantic Search:** ChromaDB supports contextual similarity-based matching.
7. **ATS Scoring:** Candidates receive compatibility scores.
8. **Candidate Ranking:** Recruiters can evaluate and prioritize matching candidates.

---

## 🧠 AI Integration

HireSense AI integrates Google's Gemini API to support intelligent resume understanding and candidate evaluation.

**AI Capabilities:**
- Resume information extraction.
- Skill and qualification identification.
- Context-aware resume analysis.
- Job description understanding.
- Candidate matching assistance.

**Semantic Search with ChromaDB:**

ChromaDB enables vector-based similarity search, helping the system identify relevant candidates based on contextual meaning rather than relying only on exact keyword matches.

---

## 🔐 Security Features

- JWT-based authentication.
- Password hashing.
- Protected API endpoints.
- Environment-based configuration.
- Secure handling of API credentials.

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### 2. Navigate to the Project Directory

```bash
cd YOUR_REPOSITORY
```

### 3. Install Dependencies

Install frontend dependencies:

```bash
npm install
```

Install backend dependencies:

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file and configure the required credentials.

```env
GEMINI_API_KEY=your_gemini_api_key
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
```

Configure additional environment variables required by your application.

**Important:** Never commit API keys, database credentials, or JWT secrets to GitHub.

### 5. Run the Application

Start the backend:

```bash
uvicorn main:app --reload
```

Start the frontend:

```bash
npm run dev
```

Use the frontend URL displayed in your terminal to access the application.

*Note: Adjust the startup commands and environment variable names to match your actual project configuration.*

---

## 📁 Project Modules

| Module | Description |
|---|---|
| Authentication | User registration and login |
| Resume Upload | Candidate resume submission |
| Resume Parser | Information extraction |
| AI Analysis | Gemini-powered resume analysis |
| ATS Evaluation | Resume compatibility scoring |
| Semantic Matching | Vector-based candidate matching |
| Recruiter Dashboard | Candidate management and insights |

---

## 🚀 Deployment

HireSense AI is deployed using **Render**.

### Live Deployment

🌐 https://resume-screener-pyyy.onrender.com

The deployed application provides access to the HireSense AI platform through a web browser.

---

## 🎯 Project Objectives

- Reduce manual resume screening effort.
- Improve recruitment efficiency.
- Automate resume evaluation.
- Enable intelligent candidate matching.
- Support data-driven hiring decisions.
- Improve the overall candidate shortlisting workflow.

---

## 🔮 Future Enhancements

- Advanced AI-based candidate recommendations.
- Interview question generation based on resumes.
- Automated candidate ranking improvements.
- Email notifications and recruitment workflow automation.
- Advanced recruitment analytics.
- Multi-format resume support.
- Explainable AI-based candidate evaluation.

---

## 👨‍💻 Developer

**Joshwa Baskar**

Final-Year B.E. Computer Science and Engineering (AI & ML)

Interested in Software Development, Artificial Intelligence, Machine Learning, and Full-Stack Development.

- GitHub: https://github.com/JoshwaBaskar
- Portfolio: https://joshwa-portfolio-9bydc08lf-dravxx.vercel.app/

---

## ⭐ Support

If you find this project interesting, consider giving the repository a ⭐ on GitHub.

Your support and feedback are appreciated!

---

<p align="center">
  <strong>HireSense AI</strong><br/>
  Transforming Recruitment Through Artificial Intelligence.
</p>
