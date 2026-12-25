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
      background: #050507;
      color: #e5e7eb;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      overflow: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    .screen {
      position: fixed;
      inset: 0;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 24px;
      transition: opacity 0.5s ease;
    }
    .hidden { opacity: 0; pointer-events: none; }

    .sys { color: #ef4444; font-size: 13px; margin-bottom: 8px; }
    .status { color: #f3f4f6; font-size: 14px; margin-bottom: 24px; }
    .status span { color: #9ca3af; }
    .prompt { color: #4ade80; font-size: 14px; margin-bottom: 22px; }

    .btn {
      width: 100%;
      padding: 15px 18px;
      background: #991b1b;
      border: 1px solid #ef4444;
      color: #fff;
      font-family: inherit;
      font-size: 14px;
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
      color: #6b7280;
    }

    #heart-screen {
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at center, rgba(220, 38, 38, 0.12), #050507 70%);
    }
    #heart-canvas {
      position: relative;
      width: min(94vw, 420px);
      height: min(94vw, 420px);
    }
    .word {
      position: absolute;
      transform: translate(-50%, -50%);
      white-space: nowrap;
      font-weight: 600;
      opacity: 0;
      transition: opacity 0.45s ease, transform 0.45s ease;
      text-shadow: 0 0 10px rgba(239, 68, 68, 0.35);
      user-select: none;
    }
    .word.show {
      opacity: 1;
    }
    .pulse {
      animation: pulse 2.2s ease-in-out infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.04); }
    }
  </style>
</head>
<body>
  <div id="boot-screen" class="screen">
    <div id="line-sys" class="sys"></div>
    <div id="line-status" class="status"></div>
    <div id="line-prompt" class="prompt"></div>
    <button id="open-btn" class="btn" style="display:none;">🔓 Секретное сообщение</button>
    <div id="hint" class="hint" style="display:none;">(или просто нажми в любом месте)</div>
  </div>

  <div id="heart-screen" class="screen hidden">
    <div id="heart-canvas" class="pulse"></div>
  </div>

  <script>
    const tg = window.Telegram?.WebApp;
    if (tg) {
      tg.ready();
      tg.expand();
    }

    const phrases = [
      "Я тебя люблю", "I love you", "Te amo", "Je t'aime", "Ich liebe dich",
      "Seni seviyorum", "사랑해", "愛してる", "Kocham cię", "Eu te amo",
      "Ti amo", "Anh yêu em", "Jag älskar dig", "Ik hou van jou", "AIu you"
    ];

    const palette = ["#ef4444", "#f87171", "#dc2626", "#fb7185", "#fca5a5", "#e11d48"];

    function typeText(el, text, speed = 28) {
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
      await typeText(document.getElementById("line-sys"), "[system] Initializing heart.PROTOCOL_v2.0...", 22);
      await new Promise(r => setTimeout(r, 350));

      const statusEl = document.getElementById("line-status");
      statusEl.innerHTML = '<span>[status]</span> READY';
      await new Promise(r => setTimeout(r, 450));

      await typeText(document.getElementById("line-prompt"), "> Секретное сообщение для тебя, открой его", 24);
      document.getElementById("open-btn").style.display = "block";
      document.getElementById("hint").style.display = "block";
    }

    // Проверка точки внутри классической кардиоиды
    function insideHeart(x, y) {
      // x, y в диапазоне [-1.2, 1.2]
      const nx = x;
      const ny = -y + 0.15;
      const a = nx * nx + ny * ny - 0.55;
      return (a * a * a - nx * nx * ny * ny * ny) <= 0;
    }

    function launchHeart() {
      const boot = document.getElementById("boot-screen");
      const heartScreen = document.getElementById("heart-screen");
      const canvas = document.getElementById("heart-canvas");

      boot.classList.add("hidden");
      setTimeout(() => {
        boot.style.display = "none";
        heartScreen.classList.remove("hidden");
      }, 400);

      const size = canvas.clientWidth;
      const placed = [];
      const nodes = [];

      // Равномерная сетка кандидатов внутри сердца
      const step = 22;
      for (let py = 18; py < size - 18; py += step) {
        for (let px = 18; px < size - 18; px += step) {
          const nx = (px / size) * 2.4 - 1.2;
          const ny = (py / size) * 2.4 - 1.2;
          if (!insideHeart(nx, ny)) continue;

          const text = phrases[Math.floor(Math.random() * phrases.length)];
          const fontSize = Math.max(9, Math.min(14, 15 - text.length * 0.28));
          const estWidth = text.length * fontSize * 0.56;

          const jitterX = px + (Math.random() - 0.5) * 8;
          const jitterY = py + (Math.random() - 0.5) * 8;

          const overlaps = placed.some(p =>
            Math.abs(p.x - jitterX) < (p.w + estWidth) * 0.48 &&
            Math.abs(p.y - jitterY) < 13
          );
          if (overlaps) continue;

          placed.push({ x: jitterX, y: jitterY, w: estWidth });

          const el = document.createElement("div");
          el.className = "word";
          el.textContent = text;
          el.style.left = `${jitterX}px`;
          el.style.top = `${jitterY}px`;
          el.style.fontSize = `${fontSize}px`;
          el.style.color = palette[Math.floor(Math.random() * palette.length)];
          canvas.appendChild(el);
          nodes.push({ el, dist: Math.hypot(jitterX - size / 2, jitterY - size * 0.45) });
        }
      }

      // Появление от центра к краям
      nodes.sort((a, b) => a.dist - b.dist);
      nodes.forEach((n, idx) => {
        setTimeout(() => n.el.classList.add("show"), idx * 28);
      });
    }

    document.getElementById("open-btn").addEventListener("click", (e) => {
      e.stopPropagation();
      launchHeart();
    });
    document.getElementById("boot-screen").addEventListener("click", launchHeart);

    runBoot();
  </script>
</body>
</html>import asyncio
from aiogram import Bot, Dispatcher, F
from aiogram.filters import CommandStart
from aiogram.types import InlineKeyboardButton, InlineKeyboardMarkup, Message, WebAppInfo

BOT_TOKEN = "ВАШ_ТОКЕН_ОТ_BOTFATHER"
WEB_APP_URL = "https://ваш-домен.github.io/heart-app/"  # Обязательно HTTPS

bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()


def secret_keyboard() -> InlineKeyboardMarkup:
    return InlineKeyboardMarkup(
        inline_keyboard=[
            [
                InlineKeyboardButton(
                    text="открыть",
                    web_app=WebAppInfo(url=WEB_APP_URL),
                )
            ]
        ]
    )


@dp.message(CommandStart())
async def cmd_start(message: Message) -> None:
    await message.answer("кое-что есть для тебя")
    msg = await message.answer("кое-что важное 🤍", reply_markup=secret_keyboard())
    await asyncio.sleep(1)
    await msg.edit_text("кое-что важное 🤍", reply_markup=secret_keyboard())


@dp.message(F.text.casefold().in_({"что это?", "открывай"}))
async def hint_reply(message: Message) -> None:
    await message.answer("Открой кнопку выше 👆", reply_markup=secret_keyboard())


async def main() -> None:
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())
