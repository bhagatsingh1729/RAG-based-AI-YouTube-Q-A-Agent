# RAG-based AI YouTube Q&A Agent 🎥🤖

## 📌 Project Overview
This project is a **Retrieval-Augmented Generation (RAG) based AI Agent** built using **LangChain** and **Generative AI**.  
The agent takes a **YouTube Video ID** as input, processes its transcript, and allows users to **ask questions** related to the video. It then provides **context-aware, accurate answers** by leveraging embeddings, vector databases, and large language models.

---

## 🚀 Features
- 🔗 Fetches transcripts of YouTube videos using their **Video ID**  
- 🧠 Uses **RAG (Retrieval-Augmented Generation)** to combine context retrieval with LLM reasoning  
- ⚡ Built with **LangChain** for easy orchestration of LLM + retrieval pipeline  
- 🎯 Answers user queries with **high accuracy** using Generative AI  
- 📂 Modular and extendable design  

---

## 🛠️ Tech Stack
- **Python**
- **LangChain**
- **OpenAI / GenAI models**
- **Vector Database (FAISS/Chroma)**
- **YouTube Transcript API**

---

## 📊 Workflow
1. **Input:** User provides a YouTube Video ID  
2. **Transcript Extraction:** Fetch video transcript  
3. **Chunking & Embedding:** Split transcript and generate embeddings  
4. **Vector Store Search:** Store embeddings in FAISS/Chroma for retrieval  
5. **Query Processing:** User asks a question  
6. **Answer Generation:** Relevant chunks are retrieved and passed to LLM for final response  

