# RAG_POWERED_ASSISTANT

## Project Overview
This project is a **Retrieval-Augmented Generation (RAG)** powered assistant designed to answer questions by searching through documents or knowledge bases. It combines vector embeddings, vector stores, and large language models to deliver accurate and context-aware responses.
The pipeline follows these core steps:  **Embed → Store → Retrieve → Generate**
---
## Project Goal
Build a mini AI-powered application that answers questions from uploaded documents such as PDFs, text files, or structured data like resumes.
---
## Technologies Used
- **Model:** [tiiuae/falcon-7b-instruct](https://huggingface.co/tiiuae/falcon-7b-instruct)  - **Vector Store:** FAISS (in-memory, fast similarity search)  - **RAG Framework:** LangChain  - **UI:** Gradio for interactive question answering  - **Data:** CSV file containing resumes categorized by job type  
---
## Use Case: AI-Powered Resume Screener (Mini HR Tool)
- Upload a CSV file containing multiple resumes under different categories  - Ask questions like: *"Find candidates with TensorFlow + AWS experience"*  - The assistant retrieves relevant resumes and summarizes the best matches  - Multiple queries tested, with screenshots taken for demonstration  
---
## Implementation Details
1. **Load & Process Data**     - Read resumes from a CSV file     - Extract category and resume text columns  
2. **Embedding & Storage**     - Use sentence-transformers embeddings     - Store vectors in FAISS for efficient similarity search  
3. **Query & Retrieval**     - Convert user queries into embeddings     - Retrieve top relevant resumes from FAISS  
4. **Generation**     - Format prompt with retrieved resumes as context     - Generate answers using Falcon 7B instruct model via LangChain  
5. **User Interface**     - Built with Gradio for easy text input and output     - Allows asking questions interactively  


## Learning Outcomes
- Understanding and implementing **RAG architecture**  - Working with **vector embeddings and vector stores**  - Integrating **open-source LLMs** (Falcon 7B) with retrieval  - Building interactive **AI apps with Gradio**  - Handling real-world data like **resumes in CSV format**  
---
