# PDF Query and AI Chatbot with Ollama & ChromaDB using Flask

A Flask-based AI application that allows users to upload PDF documents, extract and process their text, and interact with the content through an AI-powered chatbot.
The application uses Hugging Face embeddings, Chroma vector storage, Ollama, and an external LLM API to retrieve relevant document information and generate responses.

## Features

* Upload PDF documents securely
* Extract text from PDFs using `pdfplumber`
* Split PDF content into smaller chunks
* Generate embeddings using `sentence-transformers/paraphrase-MiniLM-L6-v2`
* Store document embeddings using Chroma vector database
* Retrieve relevant PDF content using similarity search
* Ask questions based on uploaded PDF documents
* General AI chat functionality
* PDF query endpoint with source information
* Support for Ollama-based local LLM interaction
* External LLM API integration using environment variables
* Secure file handling using `secure_filename`
* Responsive web interface built with HTML, CSS, and JavaScript

![Project Screenshot](screenshot.png)

## Technologies Used

* **Flask** — Backend web framework
* **pdfplumber** — PDF text extraction
* **Transformers** — Hugging Face model loading and text embeddings
* **Sentence Transformers** — `paraphrase-MiniLM-L6-v2` embedding model
* **Chroma** — Vector database for document storage and retrieval
* **Ollama** — Local LLM integration
* **LangChain** — Document retrieval and question-answering pipeline
* **PyTorch** — Model inference
* **scikit-learn** — Cosine similarity calculation
* **HTML, CSS, JavaScript** — Frontend interface

## Project Structure

```text
flask-rag-pdf-chatbot-ollama-chromadb/
│
├── static/
│   ├── scripts.js
│   └── styles.css
│
├── templates/
│   └── index.html
│
├── uploads/              # Uploaded PDF files
├── chroma_db/            # Chroma vector database storage
│
├── .env                  # Environment variables (not included in GitHub)
├── .gitignore
├── app.py                # Flask application
├── requirements.txt      # Project dependencies
└── README.md
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Um-E-Salma/flask-rag-pdf-chatbot-ollama-chromadb.git
```

### 2. Navigate to the project directory

```bash
cd flask-rag-pdf-chatbot-ollama-chromadb
```

### 3. Create and activate a virtual environment

```bash
python -m venv venv
```

For Windows:

```bash
venv\Scripts\activate
```

For macOS/Linux:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the root directory of the project:

```env
API_KEY=your_api_key
API_ENDPOINT=your_api_endpoint
MODEL_NAME=your_model_name
```

The `.env` file should not be committed to GitHub.

## Ollama Setup

This project uses Ollama with the `llama3` model for local AI functionality.

Make sure Ollama is installed and the required model is available:

```bash
ollama pull llama3
```

## Running the Application

Start the Flask application:

```bash
python app.py
```

Then open your browser and navigate to:

```text
http://127.0.0.1:5000
```

## How to Use

1. Start the Flask application.
2. Open the application in your browser.
3. Select a PDF file using the upload option.
4. Process the PDF.
5. The application extracts the PDF text and creates embeddings.
6. Ask questions through the chat interface.
7. The chatbot retrieves relevant document content and generates a response.

## API Routes

| Route         | Method | Description                                 |
| ------------- | ------ | ------------------------------------------- |
| `/`           | GET    | Loads the main application interface        |
| `/upload_pdf` | POST   | Uploads and processes a PDF document        |
| `/chat`       | POST   | Handles chatbot conversations               |
| `/ai`         | POST   | Handles general AI queries using Ollama     |
| `/ask_pdf`    | POST   | Answers questions based on the uploaded PDF |

## Security

Sensitive API credentials are stored in environment variables and loaded using a `.env` file.

Make sure the following files and folders are included in `.gitignore`:

```gitignore
.env
__pycache__/
*.pyc
uploads/*
!uploads/.gitkeep
chroma_db/
```

## Contributing

Contributions, issues, and feature suggestions are welcome. Feel free to fork the repository and submit a pull request.

## License

This project is available for educational and portfolio purposes.


