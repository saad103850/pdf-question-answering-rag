# PDF Question Answering using RAG

An AI-powered PDF Question Answering Assistant built with **Retrieval-Augmented Generation (RAG)**. Upload a PDF document and ask questions about its content. The system retrieves relevant text chunks and generates answers using a language model.

## Features

- Upload and read PDF documents
- Extract text with page numbers
- Split documents into overlapping text chunks
- Generate semantic embeddings using Sentence Transformers
- Store and search embeddings using FAISS
- Retrieve relevant context for user questions
- Generate answers using Google's FLAN-T5 model
- Display source page numbers and similarity scores
- Interactive chat interface using Gradio
- Supports question answering based on the uploaded PDF

## Technologies Used

- Python
- Google Colab
- PyPDF
- Sentence Transformers
- FAISS
- Hugging Face Transformers
- FLAN-T5
- Gradio
- PyTorch

## How It Works

1. User uploads a PDF document.
2. Text is extracted from the PDF with page information.
3. Extracted text is divided into chunks.
4. Sentence Transformer converts chunks into embeddings.
5. FAISS stores and searches the embeddings.
6. User asks a question.
7. The system retrieves the most relevant chunks.
8. Retrieved context is passed to FLAN-T5.
9. The model generates an answer with source page references.

## RAG Architecture

```text
PDF Upload
    |
    v
Text Extraction
    |
    v
Text Chunking
    |
    v
Embedding Generation
    |
    v
FAISS Vector Index
    |
    v
User Question
    |
    v
Semantic Retrieval
    |
    v
Relevant Context
    |
    v
FLAN-T5 Language Model
    |
    v
Answer + Source Pages
```

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Run the Project

This project was developed in **Google Colab**.

1. Open the project notebook in Google Colab.
2. Install the required dependencies.
3. Upload your PDF document.
4. Run the notebook cells.
5. Ask questions through the Gradio chat interface.

## Models Used

- Embedding Model: `sentence-transformers/all-MiniLM-L6-v2`
- Language Model: `google/flan-t5-base`
- Vector Database: FAISS (`IndexFlatIP`)

## Project Structure

```text
pdf-question-answering-rag/
│
├── pdf_question_answering_rag.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Future Improvements

- Support multiple PDF documents
- Add OCR support for scanned PDFs
- Improve retrieval with reranking
- Add conversation memory
- Support larger language models
- Deploy the application as a web service

## Important Notes

- The system answers questions using retrieved PDF content.
- Answer quality depends on PDF text extraction and retrieval quality.
- Scanned PDFs may require OCR.
- RAG can reduce hallucinations but cannot guarantee completely accurate answers.
- This project is an educational prototype.


