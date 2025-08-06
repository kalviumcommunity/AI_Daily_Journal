# 📘 AI Daily Journal

An AI-powered journaling assistant that helps users reflect, track emotions, and receive personalized well-being suggestions using advanced language models and intelligent automation.

---

## 🌟 Key Features

- Daily journal entries with smart AI prompts  
- Mood tracking and visualizations  
- Summaries of journal logs  
- Personalized mental health tips and motivation (via RAG)  
- Export options (PDF, email)  
- Daily reminders and progress insights (via function calling)

---

## 🛠️ Tech Stack

| Layer            | Tech                                  |
|------------------|----------------------------------------|
| **Frontend**     | React / Next.js + Tailwind CSS         |
| **Backend**      | Node.js + Express or Python FastAPI    |
| **Database**     | MongoDB / PostgreSQL                   |
| **Authentication** | Firebase Auth / JWT                  |
| **AI/LLM**       | OpenAI GPT / Mistral / Claude          |
| **Vector DB**    | Pinecone / ChromaDB / FAISS            |
| **Function Calling** | OpenAI Function Calling or LangChain Tools |

---

## 🔗 How AI Integrations Work

### ✅ Prompting

Used to:
- Generate daily writing prompts
- Ask reflective questions
- Summarize entries with empathy
- Analyze tone, sentiment, and emotional state

---

### 🔍 Retrieval-Augmented Generation (RAG)

Used to fetch:
- Mindfulness and CBT tips
- Motivational quotes
- Past journal entries or trends
- External well-being content

**RAG Workflow:**
1. Convert journal entry into embedding  
2. Search vector DB for relevant content  
3. Inject retrieved content into LLM prompt

---

### 📦 Structured Output

AI returns structured JSON like:
```json
{
  "mood": "stressed",
  "summary": "You had a challenging day at work.",
  "activity_suggestion": "Try a 10-minute mindfulness meditation.",
  "quote": "Peace begins with a smile. — Mother Teresa"
}
