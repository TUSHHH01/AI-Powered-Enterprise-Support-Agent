<<<<<<< HEAD
# Project: AI-Powered Enterprise Support Agent

## 1. Project Overview
An AI-powered customer support application designed to automate customer queries using Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and AI tool calling.

The system helps customers get answers from company documents, retrieve order details, and create support tickets through an AI chatbot.

## 2. Project Objectives
- Automate repetitive customer support queries.
- Provide answers using company knowledge-base documents.
- Retrieve customer order information.
- Create and manage customer support tickets.
- Improve customer support efficiency using AI.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | Backend REST APIs |
| React | Frontend development |
| Vite | Frontend development server |
| Groq API | AI model access |
| Llama 3.1 8B | Language model |
| LangChain | LLM application integration |
| FAISS | Vector similarity search |
| Hugging Face | Text embeddings |
| JSON | Data storage |

## 4. Main Features

### A. AI Chatbot
- Accepts customer questions.
- Understands natural-language queries.
- Generates AI-powered responses.

### B. Document-based Question Answering (RAG)
- Retrieves information from company documents.
- Uses embeddings and vector search.
- Provides answers based on relevant document content.

### C. Order Tracking
- Retrieves order information.
- Checks order status.
- Uses backend functions to access order records.

### D. Support Ticket Management
- Creates customer support tickets.
- Stores ticket information.
- Helps manage customer issues.

## 5. How the Project Works

1. Customer enters a question through the React frontend.
2. Frontend sends the request to the FastAPI backend.
3. Backend processes the request using the AI orchestration logic.
4. The system either retrieves relevant documents through RAG or calls an appropriate backend tool.
5. The AI model generates a response.
6. Backend returns the response to the frontend.
7. Customer sees the answer in the chatbot.

## 6. Installation Requirements
- Python
- Node.js and npm
- Git
- VS Code
- Groq API key

## 7. Backend Setup

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Run the backend using the entry point and command specified by the repository.

## 8. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

## 9. Environment Variables

Example:

```env
GROQ_API_KEY=your_api_key
```

Never expose actual API keys in GitHub.

## 10. My Learning Objectives

I want to understand:
- How React communicates with FastAPI.
- How REST APIs work.
- How an LLM generates responses.
- How RAG retrieves information.
- How embeddings and FAISS work.
- How AI tool calling works.
- How backend functions access data.
- How to test and debug the application.

## 11. Future Improvements

- Replace Groq API with OpenAI API.
- Replace JSON storage with MySQL.
- Implement secure user authentication.
- Improve error handling and input validation.
- Add conversation history.
- Deploy the complete application.

## 12. Final Learning Goal

Understand the complete architecture and independently rebuild the AI-powered enterprise support application using OpenAI API, RAG, FastAPI, React, and MySQL.
=======
>>>>>>> b2e0df7 (Done)
