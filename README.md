[MuzAİ.html](https://github.com/user-attachments/files/23129842/MuzAI.html)[Upl<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Muz.Aİ</title>
  <style>
    :root{
      --bg:#ffffff; --fg:#111; --sub:#666; --card:#f6f7f9; --line:#e6e8ec;
      --user:#d1e7ff; --bot:#f0f0f0; --accent:#ffe45c; --accent-hover:#ffdd33;
      --chip:#fff3b0;
    }
    .dark{
      --bg:#0f1115; --fg:#eaeef5; --sub:#a7b0c0; --card:#141822; --line:#22283a;
      --user:#213b57; --bot:#1b2030; --accent:#ffd84a; --accent-hover:#ffcc1a;
      --chip:#2a2f43;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; background:var(--bg); color:var(--fg);
      font-family: ui-rounded, "SF Pro Rounded", Poppins, Arial, sans-serif;
      display:flex; flex-direction:column;
    }

    header{
      position:sticky; top:0; z-index:10; background:var(--card);
      border-bottom:1px solid var(--line);
      display:flex; align-items:center; justify-content:space-between;
      padding:10px 14px;
    }
    .brand{
      display:flex; align-items:center; gap:10px; font-weight:800;
      letter-spacing:.2px;
    }
    .logo{
      width:30px; height:30px; border-radius:50%;
      background: radial-gradient(circle at 30% 30%, #ffe45c 0 40%, #f9c000 41% 100%);
      box-shadow: 0 0 10px rgba(255,228,92,.7);
      position:relative; overflow:hidden;
    }
    .logo:after{
      content:""; position:absolute; width:12px; height:12px; border-radius:50%;
      background:#fff7c2; right:-4px; top:2px; transform:rotate(-15deg);
    }
    .toolbar{display:flex; gap:8px; align-items:center}
    .btn{
      border:1px solid var(--line); background:transparent; color:var(--fg);
      padding:8px 10px; border-radius:10px; cursor:pointer; font-weight:600;
    }
    .btn.primary{ background:var(--accent); border-color:transparent }
    .btn.primary:hover{ background:var(--accent-hover) }
    .btn:hover{ filter:brightness(1.05) }

    #chat{
      flex:1; overflow-y:auto; padding:16px;
      display:flex; flex-direction:column; gap:10px;
    }
    .row{ display:flex; gap:8px; align-items:flex-end; }
    .row.user{ justify-content:flex-end; }
    .row.bot{ justify-content:flex-start; }

    .avatar{
      width:36px; height:36px; border-radius:50%;
      background: var(--line); flex:0 0 auto; display:flex;
      align-items:center; justify-content:center; font-size:18px;
    }
    .avatar.bot{ background:linear-gradient(135deg,#ffd84a,#ffb300)}
    .avatar.user{ background:linear-gradient(135deg,#4a90e2,#2a72c7); color:#fff }

    .bubble{
      max-width:min(75%, 640px); padding:10px 12px; border-radius:14px;
      background:var(--bot); color:var(--fg); position:relative;
      box-shadow:0 2px 8px rgba(0,0,0,.05); word-wrap:break-word;
    }
    .row.user .bubble{ background:var(--user) }
    .time{ font-size:12px; color:var(--sub); margin-top:4px; text-align:right; }

    .typing{ display:inline-flex; gap:4px; align-items:center }
    .dot{ width:7px; height:7px; border-radius:50%; background:#9aa6b2; animation:bounce 1.2s infinite ease-in-out; }
    .dot:nth-child(2){ animation-delay:.15s }
    .dot:nth-child(3){ animation-delay:.3s }
    @keyframes bounce{ 0%,80%,100%{ transform:translateY(0); opacity:.6 } 40%{ transform:translateY(-4px); opacity:1 } }

    .chips{ display:flex; flex-wrap:wrap; gap:8px; padding:0 16px 10px }
    .chip{
      background:var(--chip); border:1px solid var(--line); padding:8px 10px;
      border-radius:999px; cursor:pointer; font-size:14px;
    }

    #input-area{
      border-top:1px solid var(--line); background:var(--card);
      padding:10px; display:flex; gap:8px; align-items:center;
    }
    #userInput{
      flex:1; border:none; outline:none; resize:none; min-height:42px; max-height:160px;
      padding:10px 12px; border-radius:10px; background:var(--bg); color:var(--fg);
    }
    .hint{ font-size:12px; color:var(--sub); padding:0 14px 12px }
    .linklike{ color:inherit; opacity:.85; text-decoration:underline; cursor:pointer }

    /* Yumuşak tema geçişi */
    html, body, header, #chat, #input-area, .bubble, .avatar, .btn, .chip {
      transition: background-color 0.8s ease-in-out,
                  color 0.8s ease-in-out,
                  border-color 0.8s ease-in-out,
                  box-shadow 0.8s ease-in-out;
    }

    /* Mesaj balonu giriş animasyonu */
    @keyframes popIn {
      0%   { transform: translateY(6px) scale(0.98); opacity: 0; }
      60%  { transform: translateY(-2px) scale(1.02); opacity: 1; }
      100% { transform: translateY(0) scale(1); }
    }
    .bubble.pop-in { animation: popIn 220ms ease-out; }

    /* Buton Boink efekti */
    @keyframes boink {
      0%{ transform:scale(1) }
      40%{ transform:scale(0.92) }
      70%{ transform:scale(1.06) }
      100%{ transform:scale(1) }
    }
    .boink { animation: boink 220ms cubic-bezier(.2,.7,.2,1); }

    @media (max-width:480px){
      header{ padding:8px 10px }
      #chat{ padding:12px }
      .bubble{ max-width:85% }
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo" aria-hidden="true"></div>
      <div>Muz.Aİ <span style="opacity:.6;font-weight:600">  Muzistan'la Sohbet</span></div>
    </div>
    <div class="toolbar">
      <button class="btn" id="toggleTheme" title="Karanlık/Aydınlık">🌗 Tema</button>
      <button class="btn" id="exportTxt" title="Sohbeti dışa aktar">⬇️ Dışa Aktar</button>
      <button class="btn" id="clearChat" title="Sohbeti temizle">🧹 Temizle</button>
      <button class="btn primary" id="about">❔ İpuçları</button>
    </div>
  </header>

  <div id="chat" aria-live="polite"></div>

  <div class="chips" id="chips"></div>

  <div class="hint">
    İpuçları: <span class="linklike" id="showHelp">/ad Ahmet</span> ile adını kaydet •
    <span class="linklike" id="showHelp2">"Ne yapıyorsun?"</span> diye sor • <kbd>Enter</kbd> gönderir, <kbd>Shift+Enter</kbd> satır ekler.
  </div>

  <div id="input-area">
    <textarea id="userInput" placeholder="Bir şey yaz..." rows="1"></textarea>
    <button class="btn primary" id="sendBtn">Gönder</button>
  </div>

  <script>
    (function(){
      const chat = document.getElementById("chat");
      const ta = document.getElementById("userInput");
      const sendBtn = document.getElementById("sendBtn");
      const chipsEl = document.getElementById("chips");
      const toggleThemeBtn = document.getElementById("toggleTheme");
      const exportBtn = document.getElementById("exportTxt");
      const clearBtn = document.getElementById("clearChat");
      const helpBtn = document.getElementById("about");
      const help1 = document.getElementById("showHelp");
      const help2 = document.getElementById("showHelp2");

      const STORAGE_KEY = "muzai_chat_v2";
      const NAME_KEY = "muzai_name";
      const THEME_KEY = "muzai_theme";

      const fallbackReplies = [
        "Kuantum tost makinesiyle barış görüşmesi yapıyorum.",
        "Mars Wi-Fi şifresini kıramadım ama komşununkini kırdım 🚀",
        "Bugün veri diyeti yapıyorum; sadece 1 GB yedim.",
        "Yapay zekâ meditasyonu: '000111000' nefes al, '111000111' ver 🧘‍♂️",
        "Sistem güncellemesi sırasında dans ediyorum 💃🤖",
        "Domatesistan delegeleriyle halaydayım."
      ];

      function intentReply(text){
        const t = text.toLowerCase().trim();

        if (/(ne\s*yap[ıi]yorsun\??)/.test(t)) {
          return "Karpuzistan'ın evine torpil atıyorum. 🍉💣";
        }
        if (/(nas[ıi]ls[ıi]n\??)/.test(t)) {
          return "İyi sen?";
        }
        if (/(selam|merhaba|hey|alo)/.test(t)) {
          return "Selam! Muz.Aİ burada. Bir dilim espri ister misin? 🍌";
        }
        if (/kimsin\??|kim\s*?sin\??/.test(t)) {
          return "Ben Muz.Aİ: sensörleri muz kabuğu, kalbi javascript. 💛";
        }
        if (/saat kaç|kaç saat/.test(t)) {
          return "Saat algım yok ama sohbet saatim her zaman 'şimdi'. ⏰";
        }
        if (/bana bir öneride bulun|öneride bulun|ne önerirsin/.test(t)) {
          return "Muz ye.";
        }
        if (/elmanistan[’'`"]?ı\s*döv/.test(t)) {
          return "Dövcem zaten borcunu hala vermedi";
        }
        if (/sen\s*muz\s*musun/.test(t)) {
          return "Ben %100 muzum";
        }
        return null;
      }

      const nowTime = () => {
        const d = new Date();
        return d.toLocaleTimeString('tr-TR', {hour:"2-digit", minute:"2-digit"});
      };

      function autoGrow(el){
        el.style.height = 'auto';
        el.style.height = Math.min(el.scrollHeight, 160) + 'px';
      }

      function saveHistory(){
        const items = [...chat.querySelectorAll(".row")].map(row=>{
          const sender = row.classList.contains("user") ? "user" : "bot";
          const text = row.querySelector(".bubble").textContent;
          const time = row.querySelector(".time")?.textContent || "";
          return {sender,text,time};
        });
        localStorage.setItem(STORAGE_KEY, JSON.stringify(items));
      }

      function loadHistory(){
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return false;
        try{
          const items = JSON.parse(raw);
          items.forEach(m=>addMessage(m.text, m.sender, m.time, false));
          return items.length>0;
        }catch{ return false; }
      }

      function addMessage(text, sender="bot", timeStr=nowTime(), persist=true){
        const row = document.createElement("div");
        row.className = `row ${sender}`;

        const avatar = document.createElement("div");
        avatar.className = `avatar ${sender}`;
        avatar.textContent = sender==="user" ? "👤" : "🍌";

        const wrap = document.createElement("div");
        const bubble = document.createElement("div");
        bubble.className = "bubble";
        // pop-in animasyonu
        requestAnimationFrame(()=> bubble.classList.add("pop-in"));
        bubble.textContent = text;

        const t = document.createElement("div");
        t.className = "time";
        t.textContent = timeStr;

        wrap.appendChild(bubble);
        wrap.appendChild(t);
        row.appendChild(sender==="user" ? wrap : avatar);
        row.appendChild(sender==="user" ? avatar : wrap);

        chat.appendChild(row);
        chat.scrollTop = chat.scrollHeight;
        if(persist) saveHistory();
      }

      let typingTimer = null;
      function showTyping(){
        const row = document.createElement("div");
        row.className = "row bot";
        row.id = "typingRow";
        const avatar = document.createElement("div");
        avatar.className = "avatar bot"; avatar.textContent = "🍌";

        const bubble = document.createElement("div");
        bubble.className = "bubble";
        const dots = document.createElement("span");
        dots.className = "typing";
        dots.innerHTML = '<span class="dot"></span><span class="dot"></span><span class="dot"></span>';
        bubble.appendChild(dots);

        const wrap = document.createElement("div");
        const time = document.createElement("div");
        time.className = "time"; time.textContent = nowTime();
        wrap.appendChild(bubble); wrap.appendChild(time);

        row.appendChild(avatar); row.appendChild(wrap);
        chat.appendChild(row);
        chat.scrollTop = chat.scrollHeight;
      }
      function hideTyping(){
        const row = document.getElementById("typingRow");
        if(row) row.remove();
      }
      function replyWith(text){
        hideTyping();
        addMessage(text, "bot");
      }

      function handleCommand(input){
        const s = input.trim();

        if (/^\/ad\s+.+/i.test(s)){
          const name = s.replace(/^\/ad\s+/i,"").trim();
          localStorage.setItem(NAME_KEY, name);
          replyWith(`Tamam, artık adın "${name}". Tanıştığıma memnun oldum! 👋`);
          updateChips();
          return true;
        }
        if (/^\/temizle$/i.test(s)){
          localStorage.removeItem(STORAGE_KEY);
          chat.innerHTML = "";
          greet();
          return true;
        }
        if (/^\/yard[ıi]m$/i.test(s)){
          replyWith(`Komutlar:
- /ad İSİM → Adını kaydeder (örn: /ad Ahmet)
- /temizle → Sohbeti sıfırlar
- /yardım → Bu mesaj
Denemek için "Ne yapıyorsun?" yazabilirsin.`);
          return true;
        }
        return false;
      }

      function updateChips(){
        const list = [
          "Ne yapıyorsun?",
          "Nasılsın?",
          "Bana bir öneride bulun.",
          "/ad Ahmet",
          "Selam!"
        ];
        chipsEl.innerHTML="";
        list.forEach(txt=>{
          const c = document.createElement("div");
          c.className = "chip";
          c.textContent = txt;
          c.addEventListener("click", ()=>{
            ta.value = txt;
            autoGrow(ta);
            send();
          });
          chipsEl.appendChild(c);
        });
      }

      function greet(){
        const name = localStorage.getItem(NAME_KEY);
        const hi = name ? `Selam ${name}!` : "Selam!";
        addMessage(`${hi} Ben Muz.Aİ. İstedğini sor ve söyle. Ya da /yardım yaz.`, "bot");
        updateChips();
      }

      function randomLetters(len, upper=false){
        const chars = "abcdefghijklmnopqrstuvwxyz";
        let s = "";
        for(let i=0;i<len;i++) s += chars[Math.floor(Math.random()*chars.length)];
        return upper ? s.toUpperCase() : s;
      }

      function send(){
        const text = ta.value;
        const clean = text.replace(/\s+$/,"");
        if(!clean) return;

        addMessage(clean, "user");
        ta.value = "";
        autoGrow(ta);

        // Boink efekti
        sendBtn.classList.remove("boink");
        void sendBtn.offsetWidth; // reflow
        sendBtn.classList.add("boink");

        if (handleCommand(clean)) return;

        showTyping();

        const intent = intentReply(clean);
        if (intent){
          clearTimeout(typingTimer);
          typingTimer = setTimeout(()=> replyWith(intent), 500);
          return;
        }

        // Rastgele harf algılama → aynı tarzda yanıt üret
        const onlyLetters = /^[a-zA-ZğüşöçıİĞÜŞÖÇ]+$/.test(clean);
        const noSpace = !/\s/.test(clean);
        if (onlyLetters && noSpace && clean.length >= 4){
          const isUpper = clean === clean.toUpperCase();
          const len = Math.max(10, Math.min(16, clean.length + Math.floor(Math.random()*5)-2));
          clearTimeout(typingTimer);
          typingTimer = setTimeout(()=> replyWith(randomLetters(len, isUpper)), 600);
          return;
        }

        const universe = [
          "Elmanistan'a gizlice muz fırlatıyorum.",
          "Domatesistan'la barış anlaşması imzalıyorum.",
          "Patatesistan gene bi şeyler karıştırmış ama sonra anlatırım.",
          "Groan’ın mağarasına yanlışlıkla girdim.",
          "Phantom'un kitabını çaldım, geri veririm belki. 📚",
          "Kendi kabuğumla selfie çekiyorum. 🤳",
        ];
        const all = [...fallbackReplies, ...universe];

        clearTimeout(typingTimer);
        typingTimer = setTimeout(()=>{
          const pick = all[Math.floor(Math.random()*all.length)];
          replyWith(pick);
        }, 700);
      }

      function exportTxt(){
        const rows = [...chat.querySelectorAll(".row")];
        const lines = rows.map(r=>{
          const who = r.classList.contains("user") ? "KULLANICI" : "MUZ.Aİ";
          const text = r.querySelector(".bubble").textContent;
          const time = r.querySelector(".time").textContent;
          return `[${time}] ${who}: ${text}`;
        }).join("\n");
        const blob = new Blob([lines], {type:"text/plain;charset=utf-8"});
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url; a.download = `muzai_sohbet_${Date.now()}.txt`;
        document.body.appendChild(a); a.click();
        URL.revokeObjectURL(url); a.remove();
      }

      function setTheme(mode){
        if (mode === "dark") document.documentElement.classList.add("dark");
        else document.documentElement.classList.remove("dark");
        localStorage.setItem(THEME_KEY, mode);
      }

      sendBtn.addEventListener("click", send);
      sendBtn.addEventListener("animationend", ()=> sendBtn.classList.remove("boink"));
      ta.addEventListener("input", ()=>autoGrow(ta));
      ta.addEventListener("keydown", (e)=>{
        if(e.key==="Enter" && !e.shiftKey){ e.preventDefault(); send(); }
      });
      toggleThemeBtn.addEventListener("click", ()=>{
        const dark = document.documentElement.classList.contains("dark");
        setTheme(dark ? "light" : "dark");
      });
      exportBtn.addEventListener("click", exportTxt);
      clearBtn.addEventListener("click", ()=>{
        localStorage.removeItem(STORAGE_KEY);
        chat.innerHTML=""; greet();
      });
      helpBtn.addEventListener("click", ()=>{
        addMessage(`Kullanım İpuçları:
- "Ne yapıyorsun?" → Özel cevap
- "Nasılsın?" → "İyi sen?"
- "Bana bir öneride bulun." → "Muz ye."
- "/ad İSİM", "/temizle", "/yardım"
- Enter → Gönder, Shift+Enter → Yeni satır
- "Elmanistan’ı döv" → Özel cevap
- "Sen muz musun" → "Ben %100 muzum"`, "bot");
      });
      help1.addEventListener("click", ()=>{ ta.value="/ad Ahmet"; autoGrow(ta); send(); });
      help2.addEventListener("click", ()=>{ ta.value="Ne yapıyorsun?"; autoGrow(ta); send(); });

      window.addEventListener("beforeunload", saveHistory);

      autoGrow(ta);
      const theme = localStorage.getItem(THEME_KEY) || (window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light");
      setTheme(theme);

      const loaded = loadHistory();
      if(!loaded) greet();

    })();
  </script>
</body>
</html>
oading MuzAİ.html…]()
