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
# curl -fsSL https://ollama.com/install.sh | sh

---
🧩 2. Pull a Model

Recommended fast models:
# ollama pull llama3.1:8b

Or even faster:
# ollama pull phi3

Test the model:
# curl http://127.0.0.1:11434/api/generate \
  -d '{"model":"llama3.1:8b","prompt":"hello"}'

---
🌐 3. Install Nginx
# sudo apt update
# sudo apt install nginx -y

Enable and start:
# sudo systemctl enable nginx
# sudo systemctl start nginx
---
📁 4. Create Web Directory
# sudo mkdir -p /var/www/ollama
---
💬 5. Create the Chat UI
# sudo nano /var/www/ollama/chat.html

Paste:
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Ollama Chat</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      height: 100vh;
    }
    #chat {
      flex: 1;
      padding: 20px;
      overflow-y: auto;
    }
    .bubble {
      max-width: 70%;
      padding: 12px 16px;
      margin: 10px 0;
      border-radius: 12px;
      line-height: 1.4;
    }
    .user {
      background: #007bff;
      color: white;
      margin-left: auto;
    }
    .bot {
      background: #e8e8e8;
      color: #333;
      margin-right: auto;
    }
    #inputBar {
      display: flex;
      padding: 10px;
      background: white;
      border-top: 1px solid #ccc;
    }
    #input {
      flex: 1;
      padding: 10px;
      font-size: 16px;
      border: 1px solid #ccc;
      border-radius: 6px;
    }
    button {
      margin-left: 10px;
      padding: 10px 20px;
      font-size: 16px;
      background: #28a745;
      color: white;
      border: none;
      border-radius: 6px;
      cursor: pointer;
    }
    button:hover {
      background: #218838;
    }
  </style>
</head>
<body>

<div id="chat"></div>

<div id="inputBar">
  <input id="input" type="text" placeholder="Type a message...">
  <button onclick="send()">Send</button>
</div>

<script>
let history = [];

function addBubble(sender, text) {
  const chat = document.getElementById("chat");
  const div = document.createElement("div");
  div.className = "bubble " + sender;
  div.textContent = text;
  chat.appendChild(div);
  chat.scrollTop = chat.scrollHeight;
}

async function send() {
  const text = document.getElementById("input").value;
  if (!text) return;

  addBubble("user", text);
  history.push(`user: ${text}`);
  document.getElementById("input").value = "";

  let botText = "";
  addBubble("bot", "");
  const bubbles = document.getElementsByClassName("bot");
  const botBubble = bubbles[bubbles.length - 1];

  const response = await fetch("/api/generate", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      model: "llama3.1:8b",
      prompt: history.join("\n"),
      stream: true
    })
  });

  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { value, done } = await reader.read();
    if (done) break;

    const chunk = decoder.decode(value);
    const lines = chunk.split("\n").filter(Boolean);

    for (const line of lines) {
      try {
        const json = JSON.parse(line);
        if (json.response) {
          botText += json.response;
          botBubble.textContent = botText;
          document.getElementById("chat").scrollTop =
            document.getElementById("chat").scrollHeight;
        }
      } catch {}
    }
  }

  history.push(`bot: ${botText}`);
}
</script>

</body>
</html>

---
🔁 6. Configure Nginx Reverse Proxy
Create config:
# sudo nano /etc/nginx/sites-available/ollama

Paste:

server {
    listen 80;
    server_name _;

    root /var/www/ollama;
    index chat.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:11434/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}



Enable site:
# sudo ln -s /etc/nginx/sites-available/ollama /etc/nginx/sites-enabled/

Disable default:
# sudo rm /etc/nginx/sites-enabled/default

Test:
# sudo nginx -t

Restart
# sudo systemctl restart nginx

---
🌍 7. Access the Chat UI
Open in browser:

http://<server-ip>/

Example:
http://192.168.56.113/

---
⚡ 8. Performance Tips
Use smaller models:
# ollama pull phi3

Update HTML:
model: "phi3",
---

Note:
Increase VM resources:
Minimum: 8 GB RAM

Best performance:
Run Ollama directly on host OS, not inside a VM.
---
the test on Ubuntu 22.04 LTS (Jammy Jellyfish) was successful.
---


