
# 🤖 AI-Powered Enterprise Support Agent

An intelligent customer support platform powered by Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and AI Tool Calling.

The application automates customer support operations by answering questions from company documents, retrieving order information, and managing customer support tickets through an AI-powered chatbot.

## 🚀 Key Features

- **AI-Powered Chatbot:** Understands natural-language customer queries and generates contextual responses.
- **Document-Based Question Answering (RAG):** Retrieves relevant information from company FAQs and return policy documents.
- **Order Tracking:** Retrieves customer order information using AI tool calling.
- **Support Ticket Management:** Creates and deletes customer support tickets through backend tools.
- **Context-Aware Responses:** Uses conversation history and tool outputs to provide relevant responses.
- **Reliable Responses:** Uses system instructions to reduce unsupported answers and avoid inventing order information or company policies.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API development |
| React | Frontend development |
| Vite | Frontend build tool |
| Groq API | AI model integration |
| Llama 3.1 8B Instant | Large Language Model |
| LangChain | AI agent and tool orchestration |
| FAISS | Vector similarity search |
| Hugging Face | Text embedding generation |
| JSON | Order and ticket data storage |

## 🧠 System Architecture

```text
                 Customer
                    |
                    v
              React Frontend
                    |
                    v
              FastAPI Backend
                    |
                    v
            AI Agent Orchestrator
                    |
                    v
                 Groq LLM
              (Llama 3.1)
                    |
          +---------+---------+
          |         |         |
          v         v         v
       RAG Tool  Order Tool  Ticket Tools
          |         |         |
          v         v         v
         FAISS     JSON      JSON
          |         |         |
          +---------+---------+
                    |
                    v
              AI Response
                    |
                    v
              React Frontend
```

## ⚙️ How It Works

1. Customer submits a question through the React chatbot.
2. React sends the request to the FastAPI backend.
3. The AI agent processes the question using the Llama language model.
4. Based on the query, the agent selects an appropriate tool:
   - RAG retriever for company policies and FAQs.
   - Order lookup tool for order-related queries.
   - Ticket management tools for support operations.
5. The selected tool retrieves information or performs the requested operation.
6. The AI generates a response using the available context.
7. The response is returned to the customer through the frontend.

## 📁 Project Structure

```text
AI-Powered-Enterprise-Support-Agent/
│
├── backend/
│   ├── api/
│   ├── rag/
│   ├── tools/
│   ├── orchestrator.py
│   ├── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── index.html
│
├── README.md
└── .gitignore
```

## 💻 Installation and Setup

### Prerequisites

- Python 3.10+
- Node.js and npm
- Git
- Groq API key

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd AI-Powered-Enterprise-Support-Agent
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace the placeholder with your actual Groq API key.

**Never upload your `.env` file or API keys to GitHub.**

### 4. Run the Backend

Use the entry point specified in your project. For example:

```bash
uvicorn main:app --reload
```

Backend API documentation:

http://127.0.0.1:8000/docs

### 5. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 🧪 Example Use Cases

| Customer Query | Expected Action |
|---|---|
| What is your return policy? | Search company documents using RAG |
| Where is my order ORD123? | Retrieve order information |
| I received a damaged product. Create a ticket. | Create a support ticket |
| Delete my ticket. | Request ticket deletion |

## 🔒 Security and Reliability

- API credentials are managed through environment variables.
- System instructions guide the AI to use available information.
- Backend tools handle order and ticket operations.
- Application-level validation and authorization should protect customer information and support operations.

## 🔮 Future Enhancements

- Integrate OpenAI API for AI-powered responses.
- Replace JSON-based storage with MySQL.
- Implement secure user authentication and role-based access.
- Add conversation history and customer dashboards.
- Improve error handling and automated testing.
- Deploy the application to a cloud platform.

## 👨‍💻 Author

**Tushar Jagdale**

- GitHub: YOUR_GITHUB_PROFILE_URL
- Portfolio: https://tushar-jagadale.netlify.app/

---

⭐ If you find this project interesting, consider giving the repository a star!
