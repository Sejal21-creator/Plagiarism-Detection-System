# Plagiarism Detection System

A web-based application designed to detect plagiarism in text, PDF, and DOCX documents using Natural Language Processing (NLP) techniques.

## Features
- **User Authentication**: Secure register and login system.
- **Multiple File Formats**: Supports `.txt`, `.docx`, and `.pdf`.
- **Advanced NLP**: Uses TF-IDF Vectorization and Cosine Similarity to calculate plagiarism scores.
- **Sentence Matching**: Identifies specific similar sentences between the uploaded file and the database.
- **Document Management**: Store reference documents in a SQLite database for future comparisons.

## Tech Stack
- **Backend**: Flask (Python)
- **NLP**: Scikit-learn (TfidfVectorizer, cosine_similarity), NLTK (Tokenization, Lemmatization, Stopwords)
- **Database**: SQLite3
- **File Handling**: PyPDF2 (PDF), python-docx (DOCX)
- **Frontend**: HTML/CSS (Jinja2 Templates)

## Setup and Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Sejal21-creator/Plagiarism-Detection-System.git
   cd plagiarism
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Download NLTK data**:
   ```python
   import nltk
   nltk.download('punkt')
   nltk.download('stopwords')
   nltk.download('wordnet')
   ```

4. **Run the application**:
   ```bash
   python app.py
   ```
   The app will be available at `http://127.0.0.1:5000/`.

## How it Works
1. **Extraction**: Text is extracted from uploaded files.
2. **Preprocessing**: Text is lowercased, punctuated removed, tokenized, and lemmatized.
3. **Comparison**: The processed text is compared against all documents in the database using TF-IDF and Cosine Similarity.
4. **Results**: A plagiarism percentage and a list of matching sentences are displayed to the user.
