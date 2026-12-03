
# Talk-To-Teach

### AI-Powered Hinglish Video Lecture Generator

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Database-16A34A?style=for-the-badge)

## Project Overview

Talk-To-Teach is an AI-powered educational platform that transforms PDF study materials into interactive Hinglish video lectures, enabling students to learn complex concepts through personalized multimedia content.

This project is presented as part of our academic curriculum.

## Development Team

| Team Member | GitHub Profile |
|-------------|----------------|
| Apoorav Sharma | [@ApooravSharma01](https://github.com/ApooravSharma01) |
| Bhavya | [@Bhavya124](https://github.com/Bhavya124) |

## Key Features

- AI-powered PDF processing
- Automatic lecture slide generation
- Hinglish voice narration
- Educational image retrieval
- Downloadable MP4 video lectures
- Document-aware AI chatbot
- Retrieval-Augmented Generation (RAG)
- Automatic quiz generation
- Interactive flashcards
- Customizable presentation themes

## System Architecture

```mermaid
flowchart TD
    A[PDF Upload] --> B[Text Extraction]
    B --> C[Google Gemini AI]
    B --> D[Vector Embeddings]
    D --> E[ChromaDB]
    E --> F[RAG Chatbot]
    C --> G[Slide Generation]
    C --> H[Quiz and Flashcards]
    G --> I[Image Processing]
    G --> J[Hinglish Narration]
    I --> K[FFmpeg Video Rendering]
    J --> K
    K --> L[MP4 Video Lecture]
```

## Technology Stack

| Component | Technology |
|-----------|------------|
| Programming Language | Python |
| User Interface | Streamlit |
| Generative AI | Google Gemini |
| PDF Processing | PyMuPDF |
| Vector Database | ChromaDB |
| Embeddings | Sentence Transformers |
| Image Processing | Pillow |
| Text-to-Speech | Google Text-to-Speech |
| Video Processing | FFmpeg |

## Installation

Clone the repository:

```bash
git clone https://github.com/Bhavya124/Talk-To-Teach.git
cd Talk-To-Teach
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Install FFmpeg and ensure it is available in your system PATH.

Create a `.env` file:

```env
GEMINI_API_KEY=YOUR_API_KEY
```

Run the application:

```bash
streamlit run app.py
```

## Project Objectives

- Make educational content more accessible.
- Automate multimedia lecture generation.
- Support personalized and interactive learning.
- Demonstrate practical applications of Generative AI and RAG.

## Acknowledgements

Thanks to the original developers and open-source technologies that contributed to this project.

## Academic Project

Team 02 | Talk-To-Teach

Artificial Intelligence • Generative AI • Education • RAG
