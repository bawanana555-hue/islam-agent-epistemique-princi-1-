

<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Islam Agent Épistémique - Pack Final</title>
  <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
  <style>
    :root {
      --primary: #1a5f7a;
      --accent: #088395;
      --sky-blue: #87CEEB;
      --bg: #f4f7f6;
      --text: #222;
    }

    body {
      margin: 0;
      font-family: "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      display: flex;
      justify-content: center;
      color: var(--text);
    }

    .container {
      max-width: 750px;
      width: 100%;
      padding: 20px;
      padding-bottom: 120px;
    }

    /* EN-TÊTE */
    .header {
      width: 100%;
      text-align: center;
      margin-bottom: 20px;
      padding: 25px 0;
      background: linear-gradient(135deg, var(--sky-blue), #b0e2ff);
      border-radius: 14px;
      position: relative;
    }

    .header img {
      width: 120px;
      filter: drop-shadow(0 2px 4px rgba(0,0,0,0.1));
    }

    /* BOUTON CONFIGURATION */
    .config-btn {
      position: absolute;
      top: 10px;
      right: 10px;
      background: rgba(255,255,255,0.8);
      border: none;
      border-radius: 50%;
      width: 35px;
      height: 35px;
      cursor: pointer;
      font-size: 18px;
    }

    /* ZONE DE MESSAGES */
    .msg {
      margin: 15px 0;
      padding: 15px;
      border-radius: 12px;
      line-height: 1.6;
      max-width: 85%;
      animation: fadeIn 0.3s ease;
    }

    .user-msg { background: #e8f4fa; margin-left: auto; border-bottom-right-radius: 2px; }
    .bot-msg { background: #ffffff; margin-right: auto; border-bottom-left-radius: 2px; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }

    /* STYLE DES CITATIONS */
    .bot-msg blockquote {
      border-left: 4px solid var(--accent);
      margin: 10px 0;
      padding: 5px 15px;
      background: #f9f9f9;
      font-style: italic;
    }

    /* FENÊTRE MODALE (GUIDE) */
    .modal {
      display: none;
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(0,0,0,0.5);
      z-index: 1000;
      justify-content: center; align-items: center;
    }

    .modal-content {
      background: white;
      padding: 25px;
      border-radius: 15px;
      max-width: 90%;
      max-height: 80%;
      overflow-y: auto;
    }

    code {
      background: #eee;
      padding: 2px 5px;
      border-radius: 4px;
      font-family: monospace;
      color: #d63384;
    }

    pre {
      background: #2d2d2d;
      color: #7cfc00;
      padding: 15px;
      border-radius: 8px;
      overflow-x: auto;
    }

    /* BARRE DE SAISIE */
    .chat-input-wrapper {
      position: fixed; bottom: 0; left: 0; right: 0;
      max-width: 750px; margin: auto; padding: 20px;
      background: linear-gradient(transparent, var(--bg) 20%);
    }

    .chat-input {
      display: flex; background: white; border-radius: 16px; padding: 8px 16px;
      box-shadow: 0 -2px 10px rgba(0,0,0,0.05); border: 1px solid #ddd;
    }

    .chat-input input { flex: 1; border: none; outline: none; padding: 12px 0; font-size: 16px; }

    .chat-input button {
      background: var(--primary); border: none; color: white;
      width: 45px; border-radius: 12px; cursor: pointer;
    }

    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
  </style>
</head>
<body>

<div class="container">
  <div class="header">
    <button class="config-btn" onclick="toggleModal()">⚙️</button>
    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/0b/Quran.png/600px-Quran.png" alt="Logo">
    <h3 style="color: var(--primary); margin: 10px 0 0 0;">Agent Épistémique</h3>
  </div>

  <div id="messages">
    <div class="msg bot-msg">
      Paix. Je suis votre assistant. Pour commencer, assurez-vous qu'Ollama est lancé via Termux. Cliquez sur la roue ⚙️ en haut pour le guide.
    </div>
  </div>

  <div class="chat-input-wrapper">
    <div class="chat-input">
      <input id="user-input" type="text" placeholder="Posez votre question..." autocomplete="off">
      <button id="send-btn">➤</button>
    </div>
  </div>
</div>

<div id="configModal" class="modal">
  <div class="modal-content">
    <h2 style="color: var(--primary);">Configuration Android (Termux)</h2>
    <p>1. Installez Ollama :</p>
    <pre>pkg update && pkg install ollama</pre>
    <p>2. Téléchargez le modèle :</p>
    <pre>ollama pull mistral</pre>
    <p>3. Activez le serveur (<b>IMPORTANT</b>) :</p>
    <pre>export OLLAMA_ORIGINS="*"
ollama serve</pre>
    <p><i>Gardez Termux ouvert et rafraîchissez cette page.</i></p>
    <button onclick="toggleModal()" style="width: 100%; padding: 10px; background: var(--primary); color: white; border: none; border-radius: 8px;">Fermer</button>
  </div>
</div>

<script>
  const sendBtn = document.getElementById("send-btn");
  const input = document.getElementById("user-input");
  const messagesDiv = document.getElementById("messages");

  function toggleModal() {
    const modal = document.getElementById("configModal");
    modal.style.display = (modal.style.display === "flex") ? "none" : "flex";
  }

  function addMessage(content, from="user") {
    const div = document.createElement("div");
    div.className = `msg ${from}-msg`;
    div.innerHTML = from === "bot" ? marked.parse(content) : content;
    messagesDiv.appendChild(div);
    window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' });
  }

  async function callOllama(userPrompt) {
    try {
      const response = await fetch("http://127.0.0.1:11434/api/generate", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "mistral",
          prompt: `[SYSTÈME]: Expert en pensée islamique. Attribue chaque avis à un savant ou une école. [QUESTION]: ${userPrompt}`,
          stream: false
        })
      });
      const data = await response.json();
      return data.response;
    } catch (e) {
      return "⚠️ **Erreur** : Impossible de joindre Ollama. Vérifiez le guide de configuration (bouton ⚙️).";
    }
  }

  async function handleSend() {
    const text = input.value.trim();
    if (!text) return;
    addMessage(text, "user");
    input.value = "";
    const response = await callOllama(text);
    addMessage(response, "bot");
  }

  sendBtn.onclick = handleSend;
  input.addEventListener("keypress", (e) => { if (e.key === "Enter") handleSend(); });
</script>

</body>
</html>
