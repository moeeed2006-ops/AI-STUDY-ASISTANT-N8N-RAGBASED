# RAG-Based Educational Assistant for Lecture Notes

A **Retrieval-Augmented Generation (RAG)** educational assistant designed to help students interact with their lecture notes. This AI assistant allows users to upload lecture PDFs, generates embeddings, stores them in-memory, and provides context-grounded answers to questions using OpenAI models. Built with **n8n low-code workflows**, Hugging Face embeddings, and OpenAI chat models.

---

## Features

- Upload lecture PDFs for a specific course.
- Page-wise content processing to preserve semantic context.
- Vector embeddings using Hugging Face `sentence-transformers/all-MiniLM-L6-v2`.
- In-memory vector store for fast retrieval.
- Chat interface for asking questions about lecture content.
- Retrieval-Augmented Generation ensures answers are grounded in uploaded materials.
- Short-term conversation memory for coherent follow-up questions.
- Customizable prompts for precise and educational responses.

---

## System Overview

The workflow consists of:

1. **Upload PDFs** – Form-based trigger for users to submit lecture materials.
2. **Load PDF Documents** – Splits PDFs page by page and attaches source metadata.
3. **Hugging Face Embeddings** – Generates vector representations for each page.
4. **Store Lecture Vectors** – Inserts vectors into the in-memory vector store.
5. **Lecture Q&A Chat** – Public chat interface for asking questions.
6. **RAG Answer Agent** – Retrieves relevant vectors and generates grounded answers.
7. **Lecture Retrieval Tool** – Ensures only lecture-based content is used.
8. **Memory Nodes** – Short-term chat memory for follow-up questions.

This modular design allows easy extension for persistent storage, analytics, or integration with other systems.

---

## How to Use

1. **Download the Project**
   - Clone the repository or download the workflow JSON file.

2. **Open in n8n**
   - Import the `N8N Workflow.json` into your n8n instance.

3. **Set Up Credentials**
   - Configure your **Hugging Face API** key.
   - Configure your **OpenAI API** key for chat model integration.

4. **Run the Workflow**
   - Start the n8n workflow.
   - Use the **Upload PDFs** form to add lecture files.
   - Ask questions in the **Lecture Q&A Chat** interface.

5. **How It Works**
   - Uploaded PDFs are split and embedded.
   - The vector store is queried to find the top 3 relevant pages.
   - OpenAI generates answers based on the retrieved content.
   - Chat memory maintains coherence for follow-up questions.

---

## Dependencies

- [n8n](https://n8n.io/) – Low-code workflow automation tool.
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/index) – For embeddings.
- [OpenAI API](https://platform.openai.com/docs/) – Chat-based language model.
- PDF lecture notes to serve as the knowledge base.

---

## Project Files

- `N8N Workflow.json` – Full workflow implementing RAG-based assistant.
- `AI Project Report Latex FINAL REPORT.pdf` – Project report detailing system design, methodology, and results.

---

## Credits

**Project Author:** Abdul Moeed, AI Engineer  
**Course Instructors:** Mr. Abdullah Sajid (Lab Instructor), Dr. Shahnawaz (Course Instructor)  
**Institute:** PAFIAST Haripur, Pakistan  

---

This workflow demonstrates that a low-code AI assistant can integrate ingestion, vectorization, retrieval, memory, and response generation into a single practical educational pipeline.
