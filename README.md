# AI-QA-Chatbot-n8n

# 🤖 AI-Powered Question & Answer Chatbot using n8n & OpenAI

An intelligent **Question & Answer Chatbot** built using **n8n** and **OpenAI**. The chatbot leverages an AI Agent to understand user queries, search a structured Q&A database, and generate accurate, context-aware responses.

## 🚀 Project Overview

This project demonstrates how to build an AI-powered chatbot using **n8n's AI Agent** with **OpenAI GPT-5 Mini**, **Simple Memory**, and a **Data Table Tool**.

Instead of relying solely on the LLM's knowledge, the AI Agent searches a custom Q&A database and responds using the retrieved information, making the chatbot more reliable and domain-specific.

---

## 🏗️ Workflow Architecture

```text
User
   │
   ▼
When Chat Message Received
   │
   ▼
AI Agent
   ├──────────────┐
   │              │
   ▼              ▼
OpenAI Chat Model  Simple Memory
   │
   ▼
Data Table Tool (Q&A Database)
   │
   ▼
AI-Powered Response
```

---

## ✨ Features

* 🤖 AI Agent orchestration using n8n
* 💬 Interactive Question & Answer chatbot
* 🧠 OpenAI GPT-5 Mini integration
* 📝 Context-aware conversations using Simple Memory
* 🔎 Intelligent search over a custom Q&A database
* ⚡ Low-code workflow automation
* 🔄 Real-time responses based on stored knowledge

---

## 🛠️ Technologies Used

* **n8n**
* **OpenAI GPT-5 Mini**
* **AI Agent**
* **Simple Memory**
* **n8n Data Tables**
* **Prompt Engineering**

---

## ⚙️ How It Works

1. The user sends a question through the Chat Trigger.
2. The AI Agent receives the user's message.
3. The OpenAI Chat Model interprets the query.
4. The Data Table Tool searches the Q&A database using the **Question** and **Tags** fields.
5. The AI Agent combines the retrieved information with the LLM to generate an accurate answer.
6. Simple Memory stores conversation history, allowing the chatbot to maintain context across multiple messages.

---

## 📂 Workflow Components

| Component         | Purpose                              |
| ----------------- | ------------------------------------ |
| Chat Trigger      | Receives user messages               |
| AI Agent          | Coordinates reasoning and tool usage |
| OpenAI Chat Model | Generates natural language responses |
| Simple Memory     | Maintains conversation context       |
| Data Table Tool   | Searches the Q&A database            |

---

## 💡 Use Cases

* Customer Support Chatbot
* FAQ Assistant
* Internal Knowledge Base
* HR Helpdesk
* Product Information Assistant
* Educational Q&A Bot

---

## 📸 Workflow Screenshot

> Add a screenshot of your n8n workflow here.

Example:

```
images/workflow.png
```

---

## 🚀 Future Enhancements

* Vector Database Integration
* Retrieval-Augmented Generation (RAG)
* Multi-Agent Architecture
* Document Upload & Search
* Voice-based Chatbot
* WhatsApp & Telegram Integration
* Web Deployment
* User Authentication

---

## 📌 Repository Structure

```
AI-QA-Chatbot-n8n/
│── README.md
│── workflow.json
│── images/
│   └── workflow.png
└── LICENSE
```

---

## 🤝 Connect with Me

If you have any suggestions or feedback, feel free to connect with me on LinkedIn.

⭐ If you found this project useful, consider giving this repository a **Star**!
