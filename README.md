
# TextShield AI
### Multilingual AI-Generated Text Detection & Plagiarism Analysis Platform

<p align="center">
  <strong>Analyze Content. Detect AI. Verify Originality.</strong>
</p>

---

## Overview

**TextShield AI** is an intelligent, multilingual text analysis platform that combines AI-generated content detection and plagiarism/similarity analysis into a unified web application.

Built using Natural Language Processing (NLP), Machine Learning, and linguistic feature extraction, the platform analyzes submitted text to estimate AI-writing likelihood and identify potentially matching content across available reference sources.

With support for English, Hindi, and Marathi, TextShield AI aims to make content verification more accessible through detailed analysis, sentence-level insights, and downloadable PDF reports.

## Problem Statement

The increasing use of generative AI tools and the widespread availability of online information have made content verification increasingly challenging.

Traditional plagiarism detection focuses primarily on matching existing content, whereas AI-content detection requires analyzing linguistic patterns, statistical characteristics, and writing styles.

TextShield AI addresses both challenges through an integrated platform that provides AI-writing analysis, text similarity detection, and multilingual content verification.

## Key Features

### AI Content Detection
- Machine Learning-based AI-writing classification.
- Logistic Regression-based prediction.
- Word-level and character-level TF-IDF analysis.
- Linguistic and stylometric feature extraction.
- Sentence-length and vocabulary analysis.
- Statistical predictability and repetition analysis.
- AI-writing probability estimation.

### Plagiarism & Similarity Detection
- Local reference-document comparison.
- TF-IDF-based text representation.
- Cosine similarity calculation.
- N-gram overlap analysis.
- Sentence-level similarity detection.
- Potentially matching source identification.
- Optional online source retrieval.

### Multilingual Support
- English
- Hindi
- Marathi

### Document & Report Management
- Text input and document uploads.
- PDF, DOCX, TXT, and CSV support.
- Downloadable PDF analysis reports.
- Previous analysis history.
- User dashboard and document management.

### User Management
- User registration and authentication.
- Password hashing.
- Guest access with limited free analyses.
- Registered-user analysis history.

## Core Modules

| Module | Functionality |
|---|---|
| AI Detection | Estimates AI-generated writing likelihood |
| Similarity Detection | Identifies potentially matching content |
| Text Preprocessing | Cleans and prepares submitted text |
| Feature Extraction | Extracts linguistic and statistical features |
| Source Retrieval | Retrieves local and external references |
| Report Generation | Generates downloadable PDF reports |
| User Management | Handles authentication and analysis history |

## System Architecture

```text
              USER INPUT
                   |
          +--------+--------+
          |                 |
       Paste Text       Upload File
          |                 |
          +--------+--------+
                   |
                   v
          DOCUMENT PROCESSING
                   |
                   v
           TEXT PREPROCESSING
                   |
          +--------+--------+
          |                 |
          v                 v
      AI DETECTION      SIMILARITY
        MODULE           MODULE
          |                 |
          v                 v
      TF-IDF &          Source Retrieval
      Linguistic        & Text Comparison
      Features
          |                 |
          v                 v
      Logistic           TF-IDF & Cosine
      Regression         Similarity
          |                 |
          +--------+--------+
                   |
                   v
             RESULT ANALYSIS
                   |
                   v
          SENTENCE HIGHLIGHTING
                   |
                   v
           PDF REPORT GENERATION
                   |
                   v
              USER DASHBOARD
```

## Machine Learning & NLP Methodology

### 1. AI-Generated Text Detection

The AI detection module combines text representations and linguistic characteristics to estimate the likelihood of AI-generated writing.

**Feature Extraction:**
- Word-level TF-IDF features.
- Character-level TF-IDF features.
- Sentence-length variation.
- Vocabulary diversity.
- Repetition patterns.
- Punctuation characteristics.
- Statistical text features.

**Classification Algorithm:**

Logistic Regression is used with extracted text and stylometric features to classify writing patterns.

### 2. Plagiarism & Similarity Detection

The similarity detection module uses multiple NLP techniques to compare submitted content against available reference sources.

**Techniques:**
- Text normalization and preprocessing.
- Tokenization.
- TF-IDF vectorization.
- Cosine similarity.
- N-gram overlap analysis.
- Sentence-level similarity scoring.
- Source matching and content highlighting.

### 3. Academic & Online Source Retrieval

The platform supports different reference-source mechanisms:

- Local reference-document retrieval.
- Academic publication retrieval through OpenAlex.
- Optional Google Programmable Search integration.
- Webpage content extraction.
- URL deduplication and response caching.

Online search depends on external service availability and API configuration.

## Model Evaluation

The bundled AI detection model was evaluated on a held-out test dataset.

| Evaluation Metric | Result |
|---|---:|
| Test Samples | 481 |
| Accuracy | 93.97% |
| Precision | 91.73% |
| Recall | 96.68% |
| F1-Score | 94.14% |
| ROC-AUC | 98.50% |

### Confusion Matrix

| Actual / Predicted | Class 0 | Class 1 |
|---|---:|---:|
| Class 0 | 219 | 21 |
| Class 1 | 8 | 233 |

*These results represent the bundled model's evaluation run and are not guarantees of performance on unseen content or every supported language.*

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| Flask | Backend web framework |
| Scikit-learn | Machine Learning and NLP |
| Logistic Regression | AI text classification |
| TF-IDF | Text feature representation |
| NumPy | Numerical computation |
| SciPy | Scientific computing |
| SQLite | Database management |
| Requests | API communication |
| BeautifulSoup | Webpage content extraction |
| OpenAlex API | Academic source retrieval |
| pdfplumber | PDF text extraction |
| python-docx | DOCX text extraction |
| ReportLab | PDF report generation |
| HTML5 | Frontend structure |
| CSS3 | Interface styling |
| JavaScript | Frontend interactions |

## Repository Contents

This repository contains the complete TextShield AI project, including **100+ project files** organized into dedicated modules and directories.

The project includes:

- Complete Python source code and backend implementation.
- Machine Learning models and trained model artifacts.
- NLP processing and text analysis modules.
- AI detection and plagiarism detection components.
- Frontend templates, CSS, and JavaScript files.
- Dataset preparation and model training scripts.
- Model evaluation utilities.
- Database and configuration modules.
- Automated tests and supporting utilities.
- Documentation and dependency files.

### Project Structure

```text
TextShield-AI/
│
├── app.py
├── translations.py
├── requirements.txt
├── README.md
├── .env.example
│
├── config/
├── database/
├── data/
│   ├── ai_training/
│   ├── ai_detection/
│   └── reference_documents/
│
├── models/
│   └── ai_detector/
│       ├── model.joblib
│       ├── word_vectorizer.joblib
│       ├── char_vectorizer.joblib
│       ├── scaler.joblib
│       ├── metadata.json
│       └── metrics.json
│
├── scripts/
│   ├── download_datasets.py
│   ├── build_ai_dataset.py
│   ├── train_ai_detector.py
│   └── evaluate_ai_detector.py
│
├── services/
│   ├── ai_detector.py
│   ├── ai_model.py
│   ├── ai_feature_extractor.py
│   ├── similarity_detector.py
│   ├── text_features.py
│   ├── document_processor.py
│   ├── source_retriever.py
│   ├── academic_source_provider.py
│   └── report_generator.py
│
├── templates/
├── static/
│   ├── css/
│   ├── js/
│   └── uploads/
│
└── tests/
```

*The structure above is a simplified overview. The repository contains additional supporting files and modules.*

## Installation & Setup

### Prerequisites

- Python 3.10 or above.
- pip package manager.
- Git.
- Internet connection for optional external source retrieval.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/TextShield-AI.git
```

### 2. Navigate to the Project Directory

```bash
cd TextShield-AI
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file using the example configuration.

**Windows:**

```bash
copy .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Configure the required environment variables and set a secure SECRET_KEY.

Optional Google Programmable Search configuration:

```env
SEARCH_API_KEY=your_api_key
SEARCH_ENGINE_ID=your_search_engine_id
```

Never commit real API keys or passwords to GitHub.

### 6. Run the Application

```bash
python app.py
```

Open your browser:

```text
http://localhost:5000
```

## Model Training & Evaluation

To rebuild and retrain the AI detection model, run the following scripts from the project root:

**Download datasets:**

```bash
python scripts/download_datasets.py
```

**Prepare the dataset:**

```bash
python scripts/build_ai_dataset.py
```

**Train the model:**

```bash
python scripts/train_ai_detector.py
```

**Evaluate the model:**

```bash
python scripts/evaluate_ai_detector.py
```

The trained model artifacts and evaluation information are stored in the `models/ai_detector/` directory.

The bundled trained model can be used without retraining, provided the required model files are present.

## Testing

Run the available test suite:

```bash
python -m unittest discover tests -v
```

## Security & Privacy

- Never upload `.env` files containing real credentials.
- Do not publish private user documents or uploaded reports.
- Review SQLite databases for personal information before publishing.
- Exclude virtual environments and Python cache files.
- Validate uploaded file types and sizes.
- Use production-ready deployment settings before public hosting.

### Suggested .gitignore

```gitignore
.env
venv/
.venv/
__pycache__/
*.py[cod]

static/uploads/*
!static/uploads/.gitkeep

database/*.db
database/*.sqlite
database/*.sqlite3

.vscode/
.idea/
.DS_Store
Thumbs.db
```

Keep `.env.example` with placeholder values only.

## Future Scope

- Transformer-based semantic similarity analysis.
- Improved multilingual NLP capabilities.
- Advanced explainable AI for writing predictions.
- Expanded academic source indexing.
- Browser extension for real-time content analysis.
- API integration for educational platforms.
- Institutional dashboards and advanced analytics.

## Limitations & Responsible Use

- AI detection produces probabilistic estimates and cannot conclusively establish authorship.
- Human-written content may be classified as AI-generated and vice versa.
- Detection performance depends on dataset diversity, language, writing style, and text length.
- Similarity scores do not independently establish plagiarism.
- External source retrieval depends on API availability and configuration.
- Model evaluation results should not be generalized beyond the evaluated dataset.

TextShield AI is intended as an assistance tool for content verification and should not be the sole basis for academic disciplinary or other high-impact decisions.

## Project Information

**Project Name:** TextShield AI

**Domain:** Artificial Intelligence | Natural Language Processing | Machine Learning | Web Development

**Languages:** English, Hindi, Marathi

**Backend:** Python & Flask

**Database:** SQLite

## Author

**Aarya Mhatre**

B.Tech – Computer Engineering

GitHub: (https://github.com/aarya-214)

---

<p align="center">
  <strong>TextShield AI</strong><br>
  <em>Promoting originality and transparency in the age of generative AI.</em>
</p>
