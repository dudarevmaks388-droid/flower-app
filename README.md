import asyncio
from aiogram import Bot, Dispatcher, F
from aiogram.filters import CommandStart
from aiogram.types import InlineKeyboardButton, InlineKeyboardMarkup, Message, WebAppInfo

BOT_TOKEN = "ВАШ_ТОКЕН_ОТ_BOTFATHER"
WEB_APP_URL = "https://ваш-домен.github.io/heart-app/"  # Только HTTPS

bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()


def open_keyboard() -> InlineKeyboardMarkup:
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
    await asyncio.sleep(0.4)
    await message.answer("кое-что важное 🤍", reply_markup=open_keyboard())


@dp.message(F.text.casefold() == "что это?")
async def what_is_this(message: Message) -> None:
    me = await bot.get_me()
    username = f"@{me.username}" if me.username else "@AniSmiBot"
    await message.answer(f"Это {username}", reply_markup=open_keyboard())


@dp.message(F.text.casefold().in_({"открывай давай", "открывай"}))
async def open_now(message: Message) -> None:
    await message.answer("Открывай давай", reply_markup=open_keyboard())


async def main() -> None:
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())<!DOCTYPE html>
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
      background: #000000;
    }
    #heart-canvas {
      position: relative;
      width: min(96vw, 430px);
      height: min(92vw, 410px);
    }
    .word {
      position: absolute;
      transform: translate(-50%, -50%);
      white-space: nowrap;
      font-weight: 600;
      opacity: 0;
      transition: opacity 0.55s ease, filter 0.55s ease;
      user-select: none;
      line-height: 1;
    }
    .word.show {
      opacity: 1;
    }
    .pulse {
      animation: pulse 2.4s ease-in-out infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.03); }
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
    <div id="heart-canvas" class="pulse"></div>
  </div>

  <script>
    const tg = window.Telegram?.WebApp;
    if (tg) {
      tg.ready();
      tg.expand();
      tg.setBackgroundColor?.("#000000");
      tg.setHeaderColor?.("#000000");
    }

    const phrases = [
      "Я тебя люблю", "I love you", "Te amo", "Je t'aime", "Ich liebe dich",
      "Seni seviyorum", "사랑해", "爱してる", "Kocham cię", "Eu te amo",
      "Ti amo", "Anh yêu em", "Jag älskar dig", "Aku cinta kamu",
      "मैं तुमसे प्यार करता हूँ", "Z' eymü", "Σ' αγαπώ"
    ];

    const palette = [
      "#dc2626", "#ef4444", "#b91c1c", "#f87171",
      "#991b1b", "#e11d48", "#d1d5db", "#9ca3af"
    ];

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

    function insideHeart(x, y) {
      const nx = x * 1.05;
      const ny = -y + 0.22;
      const a = nx * nx + ny * ny - 0.58;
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
      }, 350);

      const w = canvas.clientWidth;
      const h = canvas.clientHeight;
      const placed = [];
      const nodes = [];

      const stepY = 15;
      const stepX = 16;

      for (let py = 12; py < h - 10; py += stepY) {
        for (let px = 10; px < w - 10; px += stepX) {
          const nx = (px / w) * 2.4 - 1.2;
          const ny = (py / h) * 2.4 - 1.2;
          if (!insideHeart(nx, ny)) continue;

          const text = phrases[Math.floor(Math.random() * phrases.length)];
          const fontSize = Math.max(8, Math.min(12.5, 13.5 - text.length * 0.22));
          const estWidth = text.length * fontSize * 0.54;

          const x = px + (Math.random() - 0.5) * 6;
          const y = py + (Math.random() - 0.5) * 4;

          const overlaps = placed.some(p =>
            Math.abs(p.x - x) < (p.w + estWidth) * 0.48 &&
            Math.abs(p.y - y) < 10.5
          );
          if (overlaps) continue;

          placed.push({ x, y, w: estWidth });

          const color = Math.random() < 0.14
            ? (Math.random() < 0.5 ? "#d1d5db" : "#9ca3af")
            : palette[Math.floor(Math.random() * 6)];

          const el = document.createElement("div");
          el.className = "word";
          el.textContent = text;
          el.style.left = `${x}px`;
          el.style.top = `${y}px`;
          el.style.fontSize = `${fontSize}px`;
          el.style.color = color;
          canvas.appendChild(el);

          // Волна заполнения сверху/справа-центра к краям
          const score = Math.hypot((x - w * 0.62) * 0.9, (y - h * 0.35) * 1.1);
          nodes.push({ el, score });
        }
      }

      nodes.sort((a, b) => a.score - b.score);
      nodes.forEach((n, i) => {
        setTimeout(() => n.el.classList.add("show"), i * 16);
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
</html>
