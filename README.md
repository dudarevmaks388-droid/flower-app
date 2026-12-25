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
        radial-gradient(circle at 50% 46%, rgba(225, 29, 72, 0.16), rgba(127, 29, 29, 0.05) 38%, #000000 72%);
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
      filter: drop-shadow(0 0 22px rgba(244, 63, 94, 0.35));
      opacity: 0;
      transition: opacity 1.1s ease;
    }
    #heart-glow.show { opacity: 1; }

    #heart-canvas {
      position: relative;
      width: 100%;
      height: 100%;
    }

    .word {
      position: absolute;
      transform: translate(-50%, -50%) scale(0.85);
      white-space: nowrap;
      font-weight: 600;
      opacity: 0;
      transition: opacity 0.6s ease, transform 0.6s ease;
      user-select: none;
      line-height: 1;
      unicode-bidi: isolate;
    }
    .word.show {
      opacity: 1;
      transform: translate(-50%, -50%) scale(1);
    }
    .word.core {
      text-shadow: 0 0 12px rgba(251, 113, 133, 0.55);
    }
    .word.spark {
      animation: twinkle 3.2s ease-in-out infinite;
    }

    @keyframes twinkle {
      0%, 100% { filter: brightness(0.92); }
      50% { filter: brightness(1.38); }
    }

    .pulse {
      animation: pulse 2.6s ease-in-out infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.035); }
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
      <svg id="heart-glow" viewBox="-20 -20 40 38" aria-hidden="true">
        <defs>
          <radialGradient id="hg" cx="50%" cy="42%" r="60%">
            <stop offset="0%" stop-color="#fb7185" stop-opacity="0.22" />
            <stop offset="65%" stop-color="#e11d48" stop-opacity="0.06" />
            <stop offset="100%" stop-color="#000000" stop-opacity="0" />
          </radialGradient>
        </defs>
        <path
          id="heart-path"
          fill="url(#hg)"
          stroke="rgba(244, 63, 94, 0.35)"
          stroke-width="0.35"
        />
      </svg>
      <div id="heart-canvas"></div>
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

    // 40+ языков
    const phrases = [
      "Я тебя люблю", "I love you", "Te amo", "Je t'aime", "Ich liebe dich",
      "Ti amo", "Eu te amo", "Seni seviyorum", "사랑해", "愛してる",
      "我爱你", "Kocham cię", "Miluji tě", "Ľúbim ťa", "Szeretlek",
      "Te iubesc", "Volim te", "Ljubim te", "Те сакам", "Обичам те",
      "Jag älskar dig", "Jeg elsker deg", "Rakastan sinua", "Ik hou van jou",
      "Aš tave myliu", "Es tevi mīlu", "Ma armastan sind", "Aloha au ia 'oe",
      "Anh yêu em", "ฉันรักคุณ", "Aku cinta kamu", "Mahal kita", "Ngiyakuthanda",
      "أحبك", "אני אוהב אותך", "मैं तुमसे प्यार करता हूँ", "நான் உன்னை காதலிக்கிறேன்",
      "Σ' αγαπώ", "Tá grá agam duit", "Mo ni fẹ́ràn rẹ", "Mina ngiyakuthanda",
      "Me quiero mucho", "Do 'kesh"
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

    function buildSvgHeart() {
      const pts = [];
      for (let i = 0; i <= 180; i++) {
        const t = (i / 180) * Math.PI * 2;
        const p = heartPoint(t);
        pts.push(`${i === 0 ? "M" : "L"}${p.x.toFixed(2)},${p.y.toFixed(2)}`);
      }
      pts.push("Z");
      document.getElementById("heart-path").setAttribute("d", pts.join(" "));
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
      const cy = h * 0.52;
      const scaleX = w / 38;
      const scaleY = h / 36;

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

      // 1. Плотный контур сердца (придаёт форму)
      for (let i = 0; i < 64; i++) {
        const t = (i / 64) * Math.PI * 2;
        const p = heartPoint(t);
        const x = cx + p.x * scaleX;
        const y = cy + p.y * scaleY;
        const text = nextPhrase();
        const fontSize = Math.max(8, Math.min(11.5, 12.2 - text.length * 0.18));
        const estWidth = text.length * fontSize * 0.52;

        const overlap = placed.some(q =>
          Math.hypot(q.x - x, q.y - y) < (q.w + estWidth) * 0.34
        );
        if (overlap) continue;

        placed.push({ x, y, w: estWidth });
        nodes.push({
          x, y, text, fontSize,
          color: edgePalette[i % edgePalette.length],
          role: "edge",
          order: i * 0.25
        });
      }

      // 2. Внутренние концентрические слои до центра
      const rings = [0.82, 0.64, 0.45, 0.26, 0.1];
      rings.forEach((rScale, rIdx) => {
        const count = Math.round(36 * rScale + 8);
        for (let i = 0; i < count; i++) {
          const t = (i / count) * Math.PI * 2 + rIdx * 0.35;
          const p = heartPoint(t);
          const x = cx + p.x * scaleX * rScale;
          const y = cy + p.y * scaleY * rScale;
          if (x < 10 || x > w - 10 || y < 10 || y > h - 10) continue;

          const text = nextPhrase();
          const isCore = rIdx >= 3;
          const fontSize = isCore
            ? Math.max(9.5, Math.min(13, 13.5 - text.length * 0.16))
            : Math.max(8, Math.min(11.5, 12 - text.length * 0.2));
          const estWidth = text.length * fontSize * 0.52;

          const overlap = placed.some(q =>
            Math.abs(q.x - x) < (q.w + estWidth) * 0.45 &&
            Math.abs(q.y - y) < 10.5
          );
          if (overlap) continue;

          placed.push({ x, y, w: estWidth });
          const color = isCore
            ? corePalette[Math.floor(Math.random() * corePalette.length)]
            : midPalette[Math.floor(Math.random() * midPalette.length)];

          nodes.push({
            x, y, text, fontSize, color,
            role: isCore ? "core" : "mid",
            order: Math.hypot(x - cx, y - cy * 0.92) * 0.22
          });
        }
      });

      nodes.sort((a, b) => a.order - b.order);

      nodes.forEach((n, idx) => {
        const el = document.createElement("div");
        el.className = `word ${n.role === "core" ? "core" : ""} ${Math.random() < 0.22 ? "spark" : ""}`;
        el.textContent = n.text;
        el.style.left = `${n.x}px`;
        el.style.top = `${n.y}px`;
        el.style.fontSize = `${n.fontSize}px`;
        el.style.color = n.color;
        el.style.animationDelay = `${(Math.random() * 2.5).toFixed(2)}s`;
        canvas.appendChild(el);

        const delay = animateFromBoot ? idx * 14 : idx * 6;
        setTimeout(() => el.classList.add("show"), delay);
      });

      setTimeout(() => glow.classList.add("show"), animateFromBoot ? 350 : 80);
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
