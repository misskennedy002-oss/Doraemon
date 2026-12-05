# 🤖 Doraemon – Your Personal Family AI Assistant

> **Local Intelligence. Connected Knowledge. Personalized Assistance.**

---

## 🌟 About the Project

**Doraemon** is a personalized, family-oriented AI assistant designed to make everyday conversations smarter, simpler, and more helpful.

Unlike traditional chatbots, Doraemon aims to provide a personalized experience through conversational memory, contextual understanding, and a consistent personality.

It combines locally hosted AI capabilities with online information access, allowing users to interact with an AI assistant that can handle everyday conversations as well as questions requiring up-to-date information.

Whether it's answering general questions, explaining concepts, remembering useful information, or providing current updates, Doraemon aims to make AI more accessible and useful for everyday family life.

---

## 🎯 Project Vision

The vision behind Doraemon is to create an intelligent assistant that:

- Understands users and their conversational context.
- Remembers useful personal information.
- Communicates naturally in multiple languages.
- Provides relevant and practical assistance.
- Supports access to current information when required.
- Maintains a friendly and consistent personality.
- Balances local AI processing with online capabilities.

---

## ✨ Key Features

### 1. Personalized AI Personality

- Friendly, supportive, and conversational behaviour.
- Natural humour and gentle teasing.
- Honest suggestions and practical problem-solving.
- Consistent assistant identity.

### 2. Multilingual Communication

- Supports **English, Hindi, and Hinglish**.
- Designed to adapt responses according to the user's language.
- Handles language transitions within conversations.

### 3. Conversation Memory

- Maintains previous conversation context.
- Supports contextual follow-up questions.
- Stores conversation history.
- Provides continuity across conversations.

### 4. Real-Time Information Access

- Designed to connect to online information sources when required.
- Intended to support queries about current events, weather, news, and recent developments.
- Combines local language-model capabilities with external information retrieval.

*Online information retrieval may require additional integrations and internet connectivity.*

### 5. Hybrid AI Architecture

- Uses a locally hosted language model for regular conversations.
- Designed to integrate online services for information requiring current data.
- Reduces unnecessary dependence on external AI services.
- Balances privacy, accessibility, and intelligent assistance.

---

## 🛠️ Technology Stack

| Component | Technology |
| :--- | :--- |
| **Programming Language** | Python |
| **AI Model** | Gemma 3 4B |
| **Model Runtime** | Ollama |
| **Backend** | FastAPI |
| **HTTP Communication** | HTTPX |
| **Database** | SQLite |
| **Frontend** | HTML, CSS, JavaScript |
| **Version Control** | Git and GitHub |

---

## 🚀 Installation and Setup

Follow these instructions to install and run Doraemon on a fresh Windows laptop.

### Prerequisites

Install the following software before proceeding:

1. **Python 3.12** – [Download Python](https://www.python.org/downloads/)
2. **Git** – [Download Git](https://git-scm.com/downloads)
3. **Ollama** – [Download Ollama](https://ollama.com/download)

Make sure Python and Git are available from your terminal.

### Step 1: Clone the Repository

Open PowerShell or the VS Code terminal and run:

```powershell
git clone https://github.com/misskennedy002-oss/Doraemon.git
```

Navigate into the project directory:

```powershell
cd Doraemon
```

### Step 2: Create a Python Virtual Environment

Create a virtual environment:

```powershell
python -m venv .venv
```

This keeps Doraemon's Python dependencies separate from other Python projects.

### Step 3: Install Python Dependencies

Upgrade pip:

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

Install the required packages:

```powershell
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
```

### Step 4: Install and Download the AI Model

Install and open Ollama.

Download the model used by Doraemon:

```powershell
ollama pull gemma3:4b
```

Verify that the model is installed:

```powershell
ollama list
```

Make sure `gemma3:4b` appears in the model list.

Ollama must be running before starting conversations with Doraemon.

### Step 5: Start the Backend

Open a terminal in the root Doraemon project directory.

Run:

```powershell
.\.venv\Scripts\python.exe -m uvicorn backend.app.main:app --reload
```

The FastAPI backend will start at:

```text
http://127.0.0.1:8000
```

API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

Keep this terminal running.

### Step 6: Start the Frontend

Open a **second terminal** in the same project directory.

Run:

```powershell
.\.venv\Scripts\python.exe -m http.server 5500 --directory frontend
```

The frontend will be served at:

```text
http://127.0.0.1:5500
```

Keep this terminal running as well.

### Step 7: Open Doraemon

Open your web browser and visit:

**http://127.0.0.1:5500**

Register a new account or log in to start using Doraemon.

That's it! Doraemon is now running locally on your laptop.

---

## ▶️ Running Doraemon After Installation

You do not need to repeat the complete installation every time.

For subsequent use:

1. Start Ollama.
2. Open the Doraemon project directory.
3. Start the backend:

```powershell
.\.venv\Scripts\python.exe -m uvicorn backend.app.main:app --reload
```

4. Open a second terminal and start the frontend:

```powershell
.\.venv\Scripts\python.exe -m http.server 5500 --directory frontend
```

5. Visit:

```text
http://127.0.0.1:5500
```

Keep both terminals and Ollama running while using Doraemon.

---

## 🌐 Local Usage and Internet Connectivity

Doraemon uses a hybrid architecture.

- The locally installed AI model runs through Ollama.
- Regular conversations can be processed locally.
- The initial installation requires internet access to download the repository, Python dependencies, and AI model.
- Once installed, local AI conversations can work without an internet connection.
- Features that depend on external information or online services require internet connectivity.

Doraemon is therefore **not designed to be completely offline**. It combines local AI capabilities with the possibility of online information access.

---

## 🏗️ System Architecture

Doraemon follows a modular architecture consisting of the following components:

1. **Frontend:** Provides the interface for user interaction.
2. **Backend:** Handles requests, processes messages, and manages application logic.
3. **Memory System:** Stores and retrieves conversation history and relevant personal information.
4. **AI Engine:** Communicates with the locally hosted language model through Ollama.
5. **Online Information Layer:** Supports integration with external information sources when required.
6. **Response Generation:** Produces contextual and personalized responses for users.

---

## 🔐 Privacy and Accessibility

Doraemon emphasizes user privacy by using local AI processing for regular conversations wherever possible.

Online services are used when external information or additional capabilities are required.

This hybrid approach provides a balance between local data processing, accessibility, and access to up-to-date information.

---

## 📜 License

This project is licensed under the **MIT License**. See the [`LICENSE`](LICENSE) file for details.

---

## 💡 The Idea Behind Doraemon

Doraemon is more than just a question-answering chatbot. It represents the idea of an intelligent assistant that understands context, remembers what matters, communicates naturally, and helps people in their everyday lives.

*An AI assistant designed around people, their conversations, and their daily needs.*