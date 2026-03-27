# 🧠 Ollama + Nginx + Web Chat UI  
A lightweight, self‑hosted AI chat interface powered by **Ollama**, served through **Nginx**, with a clean streaming web UI.

This guide walks you through installing Ollama, configuring Nginx as a reverse proxy, and deploying a modern chat interface that streams responses like ChatGPT.

---

## 🚀 Features

- ✔️ Local AI inference using **Ollama**
- ✔️ Clean, modern chat UI (HTML/CSS/JS)
- ✔️ **Streaming responses** (token‑by‑token)
- ✔️ Conversation memory
- ✔️ Served through **Nginx**
- ✔️ Works on LAN (access from any device)
- ✔️ No external dependencies

---

# 📦 1. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
