
#  Study Buddy – AI Learning & Placement Companion

Study Buddy is a Generative AI-powered learning and placement preparation platform designed to help students prepare for academics, technical assessments, and job interviews.

It combines document-based learning, Retrieval-Augmented Generation (RAG), AI-powered career preparation, resume analysis, and interactive mock interviews in one application.

##  Key Features

### 1. Document Study Assistant
- Upload PDF and DOCX study materials.
- Extract and process document content.
- Generate document summaries and key takeaways.
- Create page-wise topic navigation maps.
- Ask questions based on uploaded documents.
- Generate source-grounded practice assessments.

### 2. Company-Specific Preparation
- Generate company-oriented technical and aptitude MCQs.
- Generate role-specific interview questions.
- Create personalized preparation checklists.
- Select target company, role, subject, and difficulty.

### 3. Job Description Analyzer
- Analyze company job descriptions.
- Extract essential and preferred skills.
- Identify missing skills and knowledge gaps.
- Generate a prioritized preparation roadmap.

### 4. Resume Analyzer
- Upload resumes in PDF or DOCX format.
- Compare resume skills against job descriptions.
- Identify strongly evidenced, weakly evidenced, and missing skills.
- Generate improvement recommendations.
- Calculate an indicative skill and evidence alignment score.

### 5. Interactive Mock Interview
- Configure interviews based on target roles.
- Select company, difficulty, and interview mode.
- Practice questions interactively.
- Receive structured feedback and performance evaluation.

### 6. Progress & Personalized Learning
- Track learning and assessment progress.
- Identify weaknesses and knowledge gaps.
- Support personalized preparation.

##  Technologies and Concepts

- Python
- Streamlit
- Generative AI / Large Language Models
- Retrieval-Augmented Generation (RAG)
- Text Embeddings
- FAISS Vector Search
- Natural Language Processing (NLP)
- Document Text Extraction
- AI-based Skill Matching

##  Project Architecture

1. User uploads study material or enters career-related information.
2. The application processes the input.
3. Relevant NLP and AI modules analyze the information.
4. RAG retrieves relevant document context where applicable.
5. The AI generates summaries, answers, questions, or recommendations.
6. Streamlit displays the results through an interactive interface.

##  Running the Project

The project was developed using Google Colab.

To run the application locally:

1. Clone this repository.
2. Install the required dependencies.
3. Configure the necessary API credentials.
4. Launch the Streamlit application.

```bash
git clone https://github.com/Jiya-Yadav/Gen_AI_Project_Study_Buddy.git

cd Gen_AI_Project_Study_Buddy

pip install -r requirements.txt

streamlit run app.py
```

Note: The local launch command assumes the project contains an `app.py` entry point. Adapt it if the application is launched differently.

##  Project Objective

The objective of Study Buddy is to create an intelligent student companion that combines personalized learning and placement preparation using Generative AI.

It aims to reduce manual preparation effort, improve learning efficiency, and help students identify and address their skill gaps.

##  Project Information

**Project:** Study Buddy – AI Learning & Placement Companion

**Category:** Generative Artificial Intelligence

**Development Platform:** Google Colab

**Interface:** Streamlit
