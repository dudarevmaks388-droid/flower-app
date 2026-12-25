<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>heart.PROTOCOL</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      height: 100%;
      background: #000000;
      color: #e5e7eb;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Noto Sans", sans-serif;
      overflow: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    .screen {
      position: fixed;
      inset: 0;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 22px;
      transition: opacity 0.45s ease;
    }
    .hidden { opacity: 0; pointer-events: none; }

    .sys { color: #ef4444; font-size: 13px; margin-bottom: 6px; }
    .status { color: #9ca3af; font-size: 14px; margin-bottom: 26px; }
    .status .ok { color: #22c55e; font-weight: 700; }
    .prompt { color: #22c55e; font-size: 14px; margin-bottom: 18px; }

    .btn {
      width: 100%;
      padding: 15px 18px;
      background: #7f1d1d;
      border: 1px solid #991b1b;
      border-radius: 4px;
      color: #fff1f2;
      font-family: inherit;
      font-size: 13px;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      cursor: pointer;
    }
    .btn:active { transform: scale(0.98); }

    .hint {
      margin-top: 14px;
      text-align: center;
      font-size: 12px;
      color: #9ca3af;
    }

    #heart-screen {
      align-items: center;
      justify-content: center;
      background:
        radial-gradient(circle at 50% 46%, rgba(225, 29, 72, 0.14), rgba(127, 29, 29, 0.04) 38%, #000000 72%);
    }

    #heart-wrap {
      position: relative;
      width: min(96vw, 440px);
      height: min(92vw, 420px);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    #heart-glow {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      filter: drop-shadow(0 0 22px rgba(244, 63, 94, 0.32));
      opacity: 0;
      transition: opacity 1s ease;
    }
    #heart-glow.show { opacity: 1; }

    #heart-clip {
      position: relative;
      width: 100%;
      height: 100%;
      clip-path: url(#heart-clip-path);
      -webkit-clip-path: url(#heart-clip-path);
    }

    #heart-canvas {
      position: relative;
      width: 100%;
      height: 100%;
    }

    .word {
      position: absolute;
      transform: translate(-50%, -50%) scale(0.88);
      white-space: nowrap;
      font-weight: 600;
      opacity: 0;
      transition: opacity 0.55s ease, transform 0.55s ease;
      user-select: none;
      line-height: 1;
      unicode-bidi: isolate;
    }
    .word.show {
      opacity: 1;
      transform: translate(-50%, -50%) scale(1);
    }
    .word.core {
      text-shadow: 0 0 12px rgba(251, 113, 133, 0.5);
    }
    .word.spark {
      animation: twinkle 3.2s ease-in-out infinite;
    }

    @keyframes twinkle {
      0%, 100% { filter: brightness(0.92); }
      50% { filter: brightness(1.35); }
    }

    .pulse {
      animation: pulse 2.6s ease-in-out infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.03); }
    }

    .replay-hint {
      position: fixed;
      bottom: 18px;
      left: 0;
      right: 0;
      text-align: center;
      font-size: 11px;
      color: rgba(156, 163, 175, 0.55);
      pointer-events: none;
    }
  </style>
</head>
<body>
  <div id="boot-screen" class="screen">
    <div id="line-sys" class="sys"></div>
    <div id="line-status" class="status"></div>
    <div id="line-prompt" class="prompt"></div>
    <button id="open-btn" class="btn" style="display:none;">🔒 СЕКРЕТНОЕ СООБЩЕНИЕ</button>
    <div id="hint" class="hint" style="display:none;">(или просто нажми в любом месте)</div>
  </div>

  <div id="heart-screen" class="screen hidden">
    <div id="heart-wrap" class="pulse">
      <svg id="heart-glow" viewBox="0 0 440 420" aria-hidden="true">
        <defs>
          <clipPath id="heart-clip-path" clipPathUnits="objectBoundingBox">
            <path id="heart-clip-d" />
          </clipPath>
          <radialGradient id="hg" cx="50%" cy="44%" r="58%">
            <stop offset="0%" stop-color="#fb7185" stop-opacity="0.22" />
            <stop offset="68%" stop-color="#e11d48" stop-opacity="0.06" />
            <stop offset="100%" stop-color="#000000" stop-opacity="0" />
          </radialGradient>
        </defs>
        <path
          id="heart-path"
          fill="url(#hg)"
          stroke="rgba(244, 63, 94, 0.45)"
          stroke-width="2"
        />
      </svg>
      <div id="heart-clip">
        <div id="heart-canvas"></div>
      </div>
    </div>
    <div class="replay-hint">нажми по сердцу, чтобы обновить узор</div>
  </div>

  <script>
    const tg = window.Telegram?.WebApp;
    if (tg) {
      tg.ready();
      tg.expand();
      tg.setBackgroundColor?.("#000000");
      tg.setHeaderColor?.("#000000");
    }

    // 70+ языков и диалектов
    const phrases = [
      "Я тебя люблю", "I love you", "Te amo", "Je t'aime", "Ich liebe dich",
      "Ti amo", "Eu te amo", "Seni seviyorum", "사랑해", "愛してる",
      "我爱你", "我愛你", "Kocham cię", "Miluji tě", "Ľúbim ťa",
      "Szeretlek", "Te iubesc", "Volim te", "Ljubim te", "Те сакам",
      "Обичам те", "Волим те", "Jag älskar dig", "Jeg elsker deg", "Rakastan sinua",
      "Ik hou van jou", "Aš tave myliu", "Es tevi mīlu", "Ma armastan sind", "Aloha au ia 'oe",
      "Anh yêu em", "Em yêu anh", "ฉันรักคุณ", "Aku cinta kamu", "Saya cinta kamu",
      "Mahal kita", "Ngiyakuthanda", "أحبك", "بحبك", "אני אוהב אותך",
      "मैं तुमसे प्यार करता हूँ", "मैं तुमसे प्यार करती हूँ", "நான் உன்னை காதலிக்கிறேன்", "నేను నిన్ను ప్రేమిస్తున్నాను", "ഞാൻ നിന്നെ സ്നേഹിക്കുന്നു",
      "நான் உன்னை விரும்புகிறேன்", "तुझ्यावर प्रेम आहे", "હું તને પ્રેમ કરું છું", "ਮੈਂ ਤੈਨੂੰ ਪਿਆਰ ਕਰਦਾ ਹਾਂ", "আমি তোমাকে ভালোবাসি",
      "Σ' αγαπώ", "Tá grá agam duit", "Mo ni fẹ́ràn rẹ", "Mina ngiyakuthanda", "Ke a go rata",
      "Ndinokuda", "Nakupenda", "Ek is lief vir jou", "Ti vogghiu beni", "T'estimo",
      "Maite zaitut", "Te quero", "Aroha ahau ki a koe", "Ka ʻaloha au iā ʻoe", "Ua aloha au iaʻoe",
      "Nimekupenda", "Akeyi", "Mən səni sevirəm", "მე შენ მიყვარხარ", "Ես քեզ սիրում եմ",
      "S'agapo", "Rwy'n dy garu di", "Mi lobi yu", "Do 'kesh", "Minä rakastan sinua"
    ];

    const edgePalette = ["#fda4af", "#fb7185", "#f43f5e", "#fecdd3"];
    const midPalette  = ["#ef4444", "#dc2626", "#e11d48", "#f87171"];
    const corePalette = ["#fecaca", "#fb7185", "#f3f4f6", "#fda4af"];

    function heartPoint(t) {
      const x = 16 * Math.pow(Math.sin(t), 3);
      const y = -(
        13 * Math.cos(t) -
        5 * Math.cos(2 * t) -
        2 * Math.cos(3 * t) -
        Math.cos(4 * t)
      );
      return { x, y };
    }

    function buildSvgHeart(w = 440, h = 420) {
      const cx = w * 0.5;
      const cy = h * 0.53;
      const sx = (w * 0.44) / 16;
      const sy = (h * 0.44) / 17;

      const pts = [];
      const normPts = [];
      for (let i = 0; i <= 200; i++) {
        const t = (i / 200) * Math.PI * 2;
        const p = heartPoint(t);
        const px = cx + p.x * sx;
        const py = cy + p.y * sy;
        pts.push(`${i === 0 ? "M" : "L"}${px.toFixed(2)},${py.toFixed(2)}`);
        normPts.push(`${i === 0 ? "M" : "L"}${(px / w).toFixed(4)},${(py / h).toFixed(4)}`);
      }
      pts.push("Z");
      normPts.push("Z");

      const svg = document.getElementById("heart-glow");
      svg.setAttribute("viewBox", `0 0 ${w} ${h}`);
      document.getElementById("heart-path").setAttribute("d", pts.join(" "));
      document.getElementById("heart-clip-d").setAttribute("d", normPts.join(" "));
    }

    // Проверка, что весь прямоугольник фразы лежит внутри кардиоиды
    function isBoxInsideHeart(x, y, halfW, halfH, cx, cy, sx, sy, inset = 0.9) {
      const corners = [
        [x - halfW, y - halfH],
        [x + halfW, y - halfH],
        [x - halfW, y + halfH],
        [x + halfW, y + halfH],
        [x, y]
      ];
      return corners.every(([px, py]) => {
        const nx = (px - cx) / (sx * 16 * inset);
        const ny = -(py - cy) / (sy * 17 * inset) + 0.25;
        const a = nx * nx + ny * ny - 0.58;
        return (a * a * a - nx * nx * ny * ny * ny) <= 0.06;
      });
    }

    function typeText(el, text, speed = 20) {
      return new Promise((resolve) => {
        let i = 0;
        const timer = setInterval(() => {
          el.textContent += text[i++];
          if (i >= text.length) {
            clearInterval(timer);
            resolve();
          }
        }, speed);
      });
    }

    async function runBoot() {
      const statusEl = document.getElementById("line-status");
      statusEl.textContent = "[status]";

      await typeText(document.getElementById("line-sys"), "[system] Initializing heart.PROTOCOL_v2.0...", 18);
      await new Promise(r => setTimeout(r, 250));

      statusEl.innerHTML = '[status] <span class="ok">READY</span>';
      await new Promise(r => setTimeout(r, 350));

      await typeText(document.getElementById("line-prompt"), "> Секретное сообщение для тебя, открой его", 20);
      document.getElementById("open-btn").style.display = "block";
      document.getElementById("hint").style.display = "block";
    }

    function renderHeart(animateFromBoot = false) {
      const canvas = document.getElementById("heart-canvas");
      const glow = document.getElementById("heart-glow");
      canvas.innerHTML = "";
      glow.classList.remove("show");

      const w = canvas.clientWidth;
      const h = canvas.clientHeight;
      const cx = w * 0.5;
      const cy = h * 0.53;
      const sx = (w * 0.44) / 16;
      const sy = (h * 0.44) / 17;
      buildSvgHeart(w, h);

      const placed = [];
      const nodes = [];
      const bag = [...phrases].sort(() => Math.random() - 0.5);
      let bagIdx = 0;
      const nextPhrase = () => {
        if (bagIdx >= bag.length) {
          bag.sort(() => Math.random() - 0.5);
          bagIdx = 0;
        }
        return bag[bagIdx++];
      };

      const stepY = 12;
      const stepX = 12;

      for (let py = 16; py < h - 16; py += stepY) {
        for (let px = 16; px < w - 16; px += stepX) {
          const text = nextPhrase();
          const isShort = text.length <= 8;
          const fontSize = isShort ? 10.5 : Math.max(7.5, Math.min(10, 11.2 - text.length * 0.16));
          const halfW = (text.length * fontSize * 0.31) + 2;
          const halfH = fontSize * 0.55;

          const x = px + (Math.random() - 0.5) * 4;
          const y = py + (Math.random() - 0.5) * 4;

          if (!isBoxInsideHeart(x, y, halfW, halfH, cx, cy, sx, sy, 0.96)) continue;

          const overlap = placed.some(p =>
            Math.abs(p.x - x) < (p.halfW + halfW) * 0.92 &&
            Math.abs(p.y - y) < (p.halfH + halfH) * 0.95
          );
          if (overlap) continue;

          placed.push({ x, y, halfW, halfH });

          const dist = Math.hypot((x - cx) / sx, (y - cy) / sy);
          const isCore = dist < 5.2;
          const isEdge = dist > 11.5;

          const color = isEdge
            ? edgePalette[Math.floor(Math.random() * edgePalette.length)]
            : isCore
              ? corePalette[Math.floor(Math.random() * corePalette.length)]
              : midPalette[Math.floor(Math.random() * midPalette.length)];

          nodes.push({
            x, y, text, fontSize, color,
            role: isCore ? "core" : "mid",
            order: dist * 3.5 + Math.random() * 4
          });
        }
      }

      nodes.sort((a, b) => a.order - b.order);

      nodes.forEach((n, idx) => {
        const el = document.createElement("div");
        el.className = `word ${n.role === "core" ? "core" : ""} ${Math.random() < 0.2 ? "spark" : ""}`;
        el.textContent = n.text;
        el.style.left = `${n.x}px`;
        el.style.top = `${n.y}px`;
        el.style.fontSize = `${n.fontSize}px`;
        el.style.color = n.color;
        el.style.animationDelay = `${(Math.random() * 2.5).toFixed(2)}s`;
        canvas.appendChild(el);

        const delay = animateFromBoot ? idx * 10 : idx * 5;
        setTimeout(() => el.classList.add("show"), delay);
      });

      setTimeout(() => glow.classList.add("show"), animateFromBoot ? 300 : 60);
    }

    function launchHeart() {
      const boot = document.getElementById("boot-screen");
      const heartScreen = document.getElementById("heart-screen");

      boot.classList.add("hidden");
      setTimeout(() => {
        boot.style.display = "none";
        heartScreen.classList.remove("hidden");
        renderHeart(true);
      }, 350);
    }

    buildSvgHeart();

    document.getElementById("open-btn").addEventListener("click", (e) => {
      e.stopPropagation();
      launchHeart();
    });
    document.getElementById("boot-screen").addEventListener("click", launchHeart);
    document.getElementById("heart-wrap").addEventListener("click", () => renderHeart(false));

    runBoot();
  </script>
</body>
</html>
