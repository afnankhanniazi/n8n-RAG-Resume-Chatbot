# 🤖 n8n RAG Resume Chatbot

## 📌 Project Overview
This project implements a fully functional **Retrieval-Augmented Generation (RAG)** AI chatbot designed to ingest, process, and answer highly specific questions about uploaded PDF documents (specifically resumes/CVs). 

It is built using **n8n** (a node-based workflow automation tool) and is split into two distinct, scalable workflows: an automated data ingestion pipeline and an interactive AI retrieval agent.

---

## 🏗️ System Architecture: Separation of Concerns
To ensure scalability and prevent redundant API calls, the system is intentionally split into two separate JSON workflows. This ensures that document processing (heavy lifting) only happens once, while the chat interface (lightweight) can be queried endlessly.

### 1. The Ingestion Pipeline (`Task1.json`)
This workflow acts as the automated filing system. Its primary job is to extract raw text from complex documents, format it, and store it in a vector database.
* **Trigger:** Webhook / Form Submission (Accepts PDF uploads).
* **Text Extraction:** Utilizes an `Extract from File` node to bypass formatting issues in image-heavy or uniquely formatted PDFs.
* **Chunking:** Uses a Recursive Character Text Splitter (1000-character chunks) to optimize the text for the LLM's context window.
* **Vectorization:** Converts the text chunks into mathematical embeddings (3072 dimensions).
* **Storage:** Upserts the vectorized data into a **Pinecone** Serverless vector database.

### 2. The Retrieval Agent (`Task-1.bot.json`)
This workflow acts as the user-facing AI librarian. It handles the natural language processing and dynamically fetches the relevant data from the database.
* **Trigger:** Chat interface.
* **Brain:** Powered by **Groq** (running LLaMA 3) for lightning-fast, high-accuracy inference.
* **Memory:** Maintains conversational context for follow-up questions.
* **Tooling:** Connects to the Pinecone Vector Store, allowing the AI agent to dynamically search the vector database, read the extracted resume chunks, and formulate precise, fact-based answers.

---

## 🛠️ Tech Stack
* **Orchestration:** n8n (Self-Hosted)
* **LLM / Inference:** Groq Cloud (LLaMA 3)
* **Embeddings / AI:** Google Gemini API 
* **Vector Database:** Pinecone (Serverless)
* **Data Parsing:** JSON, Document Extractors

---

## 🚀 How to Run This Project Locally

If you want to import and test this RAG system in your own environment:

1. **Install n8n:** Ensure you have n8n running locally or via cloud.
2. **Import Workflows:**
   * Go to your n8n dashboard.
   * Click **Add Workflow** > **Import from File**.
   * Upload `Ingestion_Pipeline.json`.
   * Repeat the process for `Chat_Agent.json`.
3. **Configure Credentials:** You will need to add your own API keys for the following nodes:
   * Pinecone Vector Store (API key & Index name)
   * Groq Chat Model (API key)
   * Google Gemini / Embeddings (API key)
4. **Execute:** * Run the Ingestion pipeline once and upload a PDF via the form.
   * Switch to the Chat Agent workflow, execute it, and start asking questions about the document!

---

## 💡 Key Learnings & Features
* **Format Agnosticism:** Successfully mitigated the "Flattened Image PDF" issue by implementing a dedicated file-to-text extraction node before vectorization.
* **API Rate Limit Handling:** Designed to easily hot-swap LLM models (e.g., moving from Gemini Flash to Groq) to bypass strict API rate limits during development and testing.
