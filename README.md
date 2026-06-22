# RAYA AI - Scalable, Cross-Platform AI Assistant

RAYA AI is a highly professional, modular, secure, and extensible AI assistant inspired by ChatGPT and JARVIS. It features a futuristic React-based web interface, a FastAPI backend with SQLite/PostgreSQL, LangChain/LangGraph orchestrations, semantic memory, system automation, browser controls, and a secure Owner Dashboard.

Created by **Bajrang Pawar**.

---

## Key Features

1. **Human-like Conversation**: Natural multi-turn conversations with contextual awareness and long-term memory.
2. **AI Brain**: Pluggable models router supporting local models (Ollama, Qwen, DeepSeek) and Cloud APIs (Gemini, OpenAI).
3. **Owner Dashboard**: Secure management interface for Bajrang Pawar to toggle plugins, clear memory, inject instructions, edit owner profile, and check logs.
4. **System Control**: OS automation (file management, system info, launching apps, browser searching, scripting).
5. **Plugins**: calculator, notes, calendar, weather, translator, and more.
6. **Voice & Vision Assistant**: Interactive voice synthesis (TTS) & speech recognition (STT) along with visual image recognition (OCR).

---

## File Structure

```
RAYA_AI/
├── backend/            # FastAPI, Database, AI agents, Tools, Voice, Vision
├── frontend/           # React + Tailwind CSS dashboard & chat
├── mobile/             # Flutter configuration stub
├── desktop/            # Tauri desktop configuration stub
├── tests/              # Unit and integration tests
├── requirements.txt    # Python backend requirements
└── README.md           # This documentation
```

---

## Setup & Installation

### Backend Setup

1. Create a Python Virtual Environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run FastAPI backend server:
   ```bash
   python3 backend/main.py
   ```
   The API will be available at `http://localhost:8000`.

### Frontend Setup

1. Navigate to the `frontend` folder:
   ```bash
   cd frontend
   ```

2. Install packages:
   ```bash
   npm install
   ```

3. Start Vite dev server:
   ```bash
   npm run dev
   ```
   The frontend will be available at `http://localhost:5173`.
