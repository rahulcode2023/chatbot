# 💬 LLM Chatbot — Streaming Conversational AI with OpenAI & Streamlit

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.x-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--3.5%20Turbo-412991?logo=openai&logoColor=white)](https://platform.openai.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://chatbot-template.streamlit.app/)

A production-ready conversational AI chatbot built with **Streamlit** and the **OpenAI Chat Completions API**. Features real-time **streaming responses**, persistent **multi-turn conversation memory**, and a clean, minimal UI — all in under 60 lines of Python.

---

## 🚀 Live Demo

👉 [**Try it live on Streamlit Cloud →**](https://chatbot-template.streamlit.app/)

---

## ✨ Features

- **Streaming responses** — tokens stream to the UI in real time using OpenAI's SSE stream, so users see output instantly rather than waiting for the full response
- **Multi-turn memory** — full conversation history is preserved in `st.session_state` and sent to the model on every turn, enabling coherent back-and-forth dialogue
- **Secure key handling** — API key accepted via a password-masked text input or a local secrets file; never exposed in the UI or source code
- **Zero-config deployment** — one command to run locally; one click to deploy on Streamlit Community Cloud
- **Model-agnostic architecture** — swap `gpt-3.5-turbo` for any OpenAI-compatible model (GPT-4o, etc.) with a single line change

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│                 Streamlit UI                │
│  ┌──────────┐  ┌──────────────────────────┐ │
│  │ Chat     │  │  st.session_state        │ │
│  │ History  │  │  [ {role, content}, ... ]│ │
│  └──────────┘  └──────────────────────────┘ │
│         │               │                   │
│         └───────┬───────┘                   │
│                 ▼                           │
│         Chat Input Widget                   │
└─────────────────┬───────────────────────────┘
                  │ Full message history
                  ▼
┌─────────────────────────────────────────────┐
│           OpenAI Chat Completions           │
│        POST /v1/chat/completions            │
│        model: gpt-3.5-turbo                │
│        stream: True                         │
└─────────────────┬───────────────────────────┘
                  │ Server-Sent Events (SSE)
                  ▼
         Token-by-token streaming
         back into Streamlit UI
```

**Key design decisions:**
- **Stateless backend, stateful frontend** — all conversation state lives in Streamlit's session state, keeping the server layer simple and horizontally scalable
- **Streaming over buffering** — using `stream=True` + `st.write_stream()` gives users perceived sub-second latency on long responses
- **No database dependency** — conversation context is held in-memory per session, making local dev and deployment frictionless

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| UI Framework | [Streamlit](https://streamlit.io/) |
| LLM Provider | [OpenAI API](https://platform.openai.com/) — `gpt-3.5-turbo` |
| Language | Python 3.9+ |
| Deployment | [Streamlit Community Cloud](https://streamlit.io/cloud) |

---

## ⚡ Quick Start

### Prerequisites

- Python 3.9 or higher
- An [OpenAI API key](https://platform.openai.com/account/api-keys)

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/chatbot.git
cd chatbot
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the app

```bash
streamlit run streamlit_app.py
```

The app will open in your browser at `http://localhost:8501`. Enter your OpenAI API key when prompted.

### (Optional) Store your API key locally

Instead of entering it each time, create `.streamlit/secrets.toml`:

```toml
# .streamlit/secrets.toml  ← already in .gitignore, never commit this
OPENAI_API_KEY = "sk-..."
```

Then access it in code via `st.secrets["OPENAI_API_KEY"]`.

---

## ☁️ Deploy to Streamlit Cloud

1. Fork this repo to your GitHub account
2. Go to [share.streamlit.io](https://share.streamlit.io/) and click **New app**
3. Select your repo and set **Main file path** to `streamlit_app.py`
4. Under **Advanced settings → Secrets**, add:
   ```toml
   OPENAI_API_KEY = "sk-..."
   ```
5. Click **Deploy** — live in seconds

---

## 📁 Project Structure

```
chatbot/
├── streamlit_app.py        # Main application — UI + LLM integration
├── requirements.txt        # Python dependencies
├── .gitignore              # Excludes secrets, caches, venvs
├── .github/
│   └── CODEOWNERS          # Code ownership rules
├── .devcontainer/
│   └── devcontainer.json   # One-click dev environment (GitHub Codespaces / VS Code)
└── LICENSE                 # MIT License
```

---

## 🔭 Roadmap

Potential enhancements to extend this into a more complete applied AI project:

- [ ] **Model selector** — dropdown to switch between GPT-3.5, GPT-4o, and other models at runtime
- [ ] **System prompt editor** — let users customize the assistant's persona and instructions
- [ ] **Conversation export** — download chat history as Markdown or JSON
- [ ] **Token usage display** — show prompt/completion token counts and estimated cost per message
- [ ] **RAG integration** — add document upload + vector search (e.g., FAISS / ChromaDB) so the chatbot can answer questions grounded in user-provided files
- [ ] **Persistent history** — optional SQLite or Supabase backend to save and reload past conversations
- [ ] **Evaluation harness** — automated response quality testing with a reference dataset

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'feat: add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- [Streamlit](https://streamlit.io/) for making Python-native web apps possible
- [OpenAI](https://openai.com/) for the Chat Completions API
- Streamlit's official [Build a Conversational App tutorial](https://docs.streamlit.io/develop/tutorials/llms/build-conversational-apps) which inspired the foundation of this project


---

## 🧑‍💻 Author
Name: Rahul Ganbote
GitHub: @rahulganbote
---

*© 2026 Rahul Ganbote · All rights reserved.*