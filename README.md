<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <title>مساعد الذكاء الاصطناعي</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-2: #0b1220;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-2: #0284c7;
      --user-msg: #0369a1;
      --ai-msg: #273549;
      --border: rgba(255, 255, 255, 0.08);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100dvh;
      display: flex;
      justify-content: center;
    }

    .app {
      width: 100%;
      max-width: 520px;
      min-height: 100dvh;
      display: flex;
      flex-direction: column;
      background: var(--bg);
    }

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: rgba(15, 23, 42, 0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
      padding: 12px 14px;
    }

    .top-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 10px;
    }

    .title-wrap h1 {
      margin: 0;
      font-size: 1.05rem;
      font-weight: 700;
    }

    .title-wrap span {
      font-size: 0.78rem;
      color: var(--accent);
    }

    .header-actions {
      display: flex;
      gap: 6px;
    }

    button.icon-btn {
      background: var(--card);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 7px 10px;
      font-size: 0.8rem;
      cursor: pointer;
    }

    .modes {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 2px;
      scrollbar-width: none;
    }

    .modes::-webkit-scrollbar {
      display: none;
    }

    .mode-btn {
      flex: 0 0 auto;
      background: var(--card);
      color: var(--muted);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 6px 12px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
    }

    .mode-btn.active {
      background: var(--accent);
      color: #082f49;
      border-color: var(--accent);
    }

    .settings-panel {
      display: none;
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 12px 14px;
    }

    .settings-panel.open {
      display: block;
    }

    .settings-panel label {
      display: block;
      font-size: 0.8rem;
      color: var(--muted);
      margin-bottom: 6px;
    }

    .settings-row {
      display: flex;
      gap: 8px;
    }

    .settings-panel input {
      flex: 1;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 9px 11px;
      font-size: 0.85rem;
    }

    .save-key-btn {
      background: var(--accent-2);
      color: #fff;
      border: none;
      border-radius: 10px;
      padding: 0 14px;
      font-weight: 600;
      cursor: pointer;
    }

    main.chat {
      flex: 1;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .msg {
      max-width: 86%;
      padding: 11px 13px;
      border-radius: 16px;
      font-size: 0.92rem;
      line-height: 1.5;
      white-space: pre-wrap;
      word-break: break-word;
    }

    .msg.user {
      align-self: flex-start;
      background: var(--user-msg);
      border-bottom-right-radius: 4px;
    }

    .msg.ai {
      align-self: flex-end;
      background: var(--ai-msg);
      border: 1px solid var(--border);
      border-bottom-left-radius: 4px;
    }

    .msg-meta {
      font-size: 0.7rem;
      color: rgba(255, 255, 255, 0.65);
      margin-bottom: 4px;
    }

    footer.composer {
      position: sticky;
      bottom: 0;
      background: rgba(15, 23, 42, 0.95);
      backdrop-filter: blur(12px);
      border-top: 1px solid var(--border);
      padding: 10px 12px;
      display: flex;
      gap: 8px;
      align-items: flex-end;
    }

    textarea#promptInput {
      flex: 1;
      resize: none;
      max-height: 120px;
      min-height: 42px;
      background: var(--card);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 12px;
      font-size: 0.92rem;
      font-family: inherit;
    }

    button#sendBtn {
      background: var(--accent);
      color: #082f49;
      border: none;
      border-radius: 14px;
      height: 42px;
      padding: 0 16px;
      font-weight: 700;
      cursor: pointer;
    }

    button#sendBtn:disabled {
      opacity: 0.5;
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <div class="top-row">
        <div class="title-wrap">
          <h1>مساعدي الذكي</h1>
          <span id="modeBadge">الوضع: محادثة عامة</span>
        </div>
        <div class="header-actions">
          <button class="icon-btn" id="toggleSettingsBtn">المفتاح</button>
          <button class="icon-btn" id="clearChatBtn">مسح</button>
        </div>
      </div>

      <div class="modes" id="modesBar">
        <button class="mode-btn active" data-mode="chat">محادثة عامة</button>
        <button class="mode-btn" data-mode="summarize">تلخيص</button>
        <button class="mode-btn" data-mode="translate">ترجمة</button>
        <button class="mode-btn" data-mode="code">برمجة</button>
      </div>
    </header>

    <section class="settings-panel" id="settingsPanel">
      <label for="apiKeyInput">مفتاح Gemini API (يُحفظ محلياً على جهازك فقط):</label>
      <div class="settings-row">
        <input type="password" id="apiKeyInput" placeholder="الصق المفتاح هنا..." />
        <button class="save-key-btn" id="saveKeyBtn">حفظ</button>
      </div>
    </section>

    <main class="chat" id="chatContainer"></main>

    <footer class="composer">
      <textarea id="promptInput" rows="1" placeholder="اكتب رسالتك أو النص هنا..."></textarea>
      <button id="sendBtn">إرسال</button>
    </footer>
  </div>

  <script>
    const MODE_CONFIG = {
      chat: {
        label: "محادثة عامة",
        instruction: "أجب بوضوح وبأسلوب عملي ومباشر."
      },
      summarize: {
        label: "تلخيص",
        instruction: "لخّص النص التالي في نقاط واضحة ومباشرة دون حشو."
      },
      translate: {
        label: "ترجمة",
        instruction: "ترجم النص بدقة واحترافية مع الحفاظ على المعنى الطبيعي."
      },
      code: {
        label: "برمجة",
        instruction: "اشرح أو اكتب الكود بدقة مع خطوات واضحة وحل مباشر."
      }
    };

    const STORAGE_KEY = "ai_web_app_messages_v1";
    const API_KEY_STORAGE = "ai_web_app_gemini_key_v1";

    let currentMode = "chat";
    let messages = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");

    const chatContainer = document.getElementById("chatContainer");
    const promptInput = document.getElementById("promptInput");
    const sendBtn = document.getElementById("sendBtn");
    const modeBadge = document.getElementById("modeBadge");
    const settingsPanel = document.getElementById("settingsPanel");
    const apiKeyInput = document.getElementById("apiKeyInput");

    apiKeyInput.value = localStorage.getItem(API_KEY_STORAGE) || "";

    function saveMessages() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(messages));
    }

    function nowTime() {
      return new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" });
    }

    function renderMessages() {
      chatContainer.innerHTML = "";
      if (messages.length === 0) {
        const welcome = document.createElement("div");
        welcome.className = "msg ai";
        welcome.innerHTML = `<div class="msg-meta">النظام • ${nowTime()}</div>أهلاً بك! اختر الوضع من الأعلى ثم اكتب سؤالك أو النص الذي تريد معالجته.`;
        chatContainer.appendChild(welcome);
        return;
      }

      for (const m of messages) {
        const div = document.createElement("div");
        div.className = `msg ${m.role}`;
        div.innerHTML = `<div class="msg-meta">${m.role === "user" ? "أنت" : "AI"} • ${m.modeLabel} • ${m.time}</div>${escapeHtml(m.text)}`;
        chatContainer.appendChild(div);
      }
      window.scrollTo({ top: document.body.scrollHeight, behavior: "smooth" });
    }

    function escapeHtml(str) {
      return str
        .replaceAll("&", "&amp;")
        .replaceAll("<", "&lt;")
        .replaceAll(">", "&gt;");
    }

    async function askAI(userText) {
      const apiKey = localStorage.getItem(API_KEY_STORAGE) || "";
      const cfg = MODE_CONFIG[currentMode];

      if (!apiKey) {
        return `[وضع التجربة - ${cfg.label}]\nوصل النص: "${userText}".\nأدخل مفتاح API من زر "المفتاح" في الأعلى للحصول على إجابة ذكاء اصطناعي حقيقية.`;
      }

      const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(apiKey)}`;
      const body = {
        contents: [
          {
            parts: [
              { text: `التعليمات: ${cfg.instruction}\n\nالنص:\n${userText}` }
            ]
          }
        ]
      };

      const res = await fetch(url, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(body)
      });

      if (!res.ok) {
        throw new Error(`HTTP ${res.status}`);
      }

      const data = await res.json();
      return data?.candidates?.[0]?.content?.parts?.[0]?.text?.trim() || "لم يرد النموذج بنص.";
    }

    document.querySelectorAll(".mode-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".mode-btn").forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        currentMode = btn.dataset.mode;
        modeBadge.textContent = `الوضع: ${MODE_CONFIG[currentMode].label}`;
      });
    });

    document.getElementById("toggleSettingsBtn").addEventListener("click", () => {
      settingsPanel.classList.toggle("open");
    });

    document.getElementById("saveKeyBtn").addEventListener("click", () => {
      localStorage.setItem(API_KEY_STORAGE, apiKeyInput.value.trim());
      settingsPanel.classList.remove("open");
      alert("تم حفظ المفتاح محلياً.");
    });

    document.getElementById("clearChatBtn").addEventListener("click", () => {
      messages = [];
      saveMessages();
      renderMessages();
    });

    sendBtn.addEventListener("click", async () => {
      const text = promptInput.value.trim();
      if (!text) return;

      const label = MODE_CONFIG[currentMode].label;
      messages.push({ role: "user", text, modeLabel: label, time: nowTime() });
      saveMessages();
      renderMessages();

      promptInput.value = "";
      promptInput.style.height = "42px";
      sendBtn.disabled = true;

      try {
        const reply = await askAI(text);
        messages.push({ role: "ai", text: reply, modeLabel: label, time: nowTime() });
      } catch (err) {
        messages.push({
          role: "ai",
          text: `تعذّر الاتصال بالخدمة (${err.message}). تحقق من الإنترنت أو المفتاح.`,
          modeLabel: label,
          time: nowTime()
        });
      } finally {
        saveMessages();
        renderMessages();
        sendBtn.disabled = false;
      }
    });

    promptInput.addEventListener("input", () => {
      promptInput.style.height = "42px";
      promptInput.style.height = Math.min(promptInput.scrollHeight, 120) + "px";
    });

    renderMessages();
  </script>
</body>
</html>

