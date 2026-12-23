<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>၁၁ လပြည့် အမှတ်တရ 💌</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }

    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
      background: linear-gradient(155deg, #ff85a1 0%, #ffb3c6 42%, #ff9ebb 75%, #ffc2b4 100%);
      overflow: hidden;
      position: relative;
    }

    .floating-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 1;
      overflow: hidden;
    }

    .float-item {
      position: absolute;
      bottom: -40px;
      animation: floatUp linear infinite;
      opacity: 0.7;
    }

    @keyframes floatUp {
      0% { transform: translateY(0) scale(0.85) rotate(0deg); opacity: 0; }
      15% { opacity: 0.85; }
      85% { opacity: 0.75; }
      100% { transform: translateY(-112vh) scale(1.2) rotate(22deg); opacity: 0; }
    }

    .quiz-wrap {
      position: relative;
      z-index: 5;
      width: 100%;
      max-width: 420px;
      text-align: center;
      padding: 24px 16px;
    }

    .badge {
      display: inline-block;
      background: rgba(255, 255, 255, 0.75);
      color: #b5174b;
      font-size: 0.78rem;
      font-weight: 800;
      padding: 5px 14px;
      border-radius: 999px;
      margin-bottom: 12px;
      box-shadow: 0 6px 18px rgba(181, 23, 75, 0.14);
    }

    .question {
      font-size: 1.22rem;
      font-weight: 800;
      color: #3b0d24;
      line-height: 1.6;
      margin-bottom: 16px;
      text-shadow: 0 2px 12px rgba(255, 255, 255, 0.65);
    }

    .sticker-box {
      width: 165px;
      height: 165px;
      margin: 0 auto 20px;
      border-radius: 28px;
      background: rgba(255, 255, 255, 0.45);
      backdrop-filter: blur(8px);
      display: grid;
      place-items: center;
      box-shadow: 0 16px 34px rgba(181, 23, 75, 0.18);
      overflow: hidden;
    }

    .sticker-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .btn-area {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 14px;
      min-height: 64px;
      position: relative;
    }

    button {
      border: none;
      border-radius: 999px;
      font-weight: 800;
      cursor: pointer;
      transition: transform 0.2s ease, box-shadow 0.2s ease, padding 0.2s ease, font-size 0.2s ease;
    }

    #yesBtn {
      background: linear-gradient(135deg, #ff3366, #ff6b8b);
      color: #fff;
      padding: 13px 30px;
      font-size: 1.05rem;
      box-shadow: 0 10px 26px rgba(255, 51, 102, 0.38);
      z-index: 6;
    }

    #noBtn {
      background: #6c757d;
      color: #fff;
      padding: 13px 26px;
      font-size: 1rem;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.18);
      z-index: 7;
    }

    .tease-bubble {
      position: fixed;
      background: #59162b;
      color: #fff;
      padding: 8px 14px;
      border-radius: 16px;
      font-size: 0.84rem;
      font-weight: 600;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.25);
      z-index: 15;
      max-width: 240px;
      animation: bubblePop 0.25s ease;
      pointer-events: none;
    }

    @keyframes bubblePop {
      from { opacity: 0; transform: scale(0.75); }
      to { opacity: 1; transform: scale(1); }
    }

    .letter-wrap {
      display: none;
      position: relative;
      z-index: 10;
      width: 100%;
      max-width: 380px;
      animation: cardEnter 0.55s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .letter-wrap.show {
      display: block;
    }

    @keyframes cardEnter {
      from { opacity: 0; transform: translateY(24px) scale(0.95); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    .letter-card {
      background: #fff3f6;
      border-radius: 22px;
      padding: 26px 22px 30px;
      box-shadow: 0 24px 60px rgba(120, 18, 56, 0.32);
      border: 1px solid rgba(255, 255, 255, 0.85);
      position: relative;
      color: #3a1826;
    }

    .to-tag {
      font-size: 0.95rem;
      font-weight: 800;
      color: #e11d48;
      margin-bottom: 12px;
    }

    .letter-hero {
      width: 100%;
      height: 125px;
      border-radius: 14px;
      background: linear-gradient(135deg, #ffe4ec, #ffd6e0);
      display: grid;
      place-items: center;
      font-size: 2.6rem;
      margin-bottom: 16px;
      box-shadow: inset 0 0 0 1px rgba(225, 29, 72, 0.14);
    }

    .letter-body p {
      font-size: 0.94rem;
      line-height: 1.85;
      margin-bottom: 12px;
    }

    .highlight-note {
      display: inline-block;
      background: #ffe4ec;
      color: #be123c;
      font-weight: 700;
      padding: 3px 10px;
      border-radius: 10px;
      margin: 4px 0 12px;
      font-size: 0.88rem;
    }

    .letter-footer {
      margin-top: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.88rem;
      font-weight: 700;
      color: #be123c;
    }

    .seal-btn {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: linear-gradient(135deg, #ff3366, #d6286f);
      color: #fff;
      font-size: 1.15rem;
      display: grid;
      place-items: center;
      box-shadow: 0 8px 18px rgba(214, 40, 111, 0.35);
    }
  </style>
</head>
<body>
  <div class="floating-layer" id="floatingLayer"></div>

  <main class="quiz-wrap" id="quizWrap">
    <div class="badge">Jan 17 → Dec 17 • 11 Months</div>
    <h1 class="question">
      ၁၁ လပြည့်လေး နောက်ကျသွားပေမယ့်<br />
      ကိုယ့်ကို ဆက်ချစ်ပေးဦးမှာလား?
    </h1>

    <div class="sticker-box">
      <img
        id="stickerImg"
        src="https://media.tenor.com/1P9w5kQ8Q6AAAAAi/mochi-peach.gif"
        alt="Cute couple sticker"
      />
    </div>

    <div class="btn-area">
      <button id="yesBtn">Yes 💘</button>
      <button id="noBtn">No 💔</button>
    </div>
  </main>

  <section class="letter-wrap" id="letterWrap">
    <div class="letter-card">
      <div class="to-tag">💌 To You</div>
      <div class="letter-hero">🌹 11 Months 💌</div>
      <div class="letter-body">
        <p>
          ဇန်နဝါရီ ၁၇ ရက်နေ့က စခဲ့တဲ့ ကိုယ်တို့ရဲ့ ဇာတ်လမ်းလေး အခုဆို ၁၁ လတောင် ပြည့်ခဲ့ပြီ။
          ဒီဇင်ဘာ ၁၇ ရက်နေ့မှာ ၁၁ လပြည့် အမှတ်တရလေး မလုပ်ပေးလိုက်ရလို့ စိတ်မကောင်းဖြစ်မိပေမယ့်
          မင်းအပေါ် ထားတဲ့ ကိုယ့်ချစ်ခြင်းကတော့ နေ့တိုင်း ပိုပိုပြီး ခိုင်မြဲနေပါတယ်။
        </p>
        <div class="highlight-note">✨ နောက်ကျသွားတဲ့ ၁၁ လပြည့် Surprise လေးပါ</div>
        <p>
          အခက်အခဲတွေ ကြားထဲမှာပဲ ကိုယ့်ဘေးမှာ ရပ်တည်ပေးခဲ့တဲ့အတွက် အရမ်းကျေးဇူးတင်တယ်။
          ၁၂ လပြည့်၊ ၁ နှစ်ပြည့်နဲ့ နောက်ထပ် နှစ်ပေါင်းများစွာကိုလည်း မင်းနဲ့ပဲ အတူတူ ဖြတ်သန်းချင်တယ်။
        </p>
      </div>
      <div class="letter-footer">
        <span>Forever... 💕 (17.01 → 17.12)</span>
        <button class="seal-btn" id="replayBtn" title="ပြန်ကြည့်မယ်">♥</button>
      </div>
    </div>
  </section>

  <script>
    const floatingLayer = document.getElementById("floatingLayer");
    const quizWrap = document.getElementById("quizWrap");
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");
    const letterWrap = document.getElementById("letterWrap");
    const replayBtn = document.getElementById("replayBtn");

    const icons = ["💖", "🌸", "✨", "💘", "🎀"];
    for (let i = 0; i < 20; i++) {
      const span = document.createElement("span");
      span.className = "float-item";
      span.textContent = icons[i % icons.length];
      span.style.left = Math.random() * 100 + "%";
      span.style.fontSize = (14 + Math.random() * 16) + "px";
      span.style.animationDuration = (7 + Math.random() * 7) + "s";
      span.style.animationDelay = (-Math.random() * 9) + "s";
      floatingLayer.appendChild(span);
    }

    const teases = [
      "တကယ် မချစ်တော့ဘူးလား... 🥺",
      "နည်းနည်းလေးတောင် မချစ်ဘူးလား",
      "မရဘူး... Yes ပဲ နှိပ်ရမယ်နော်! 😤",
      "တစ်ခါလောက် အခွင့်အရေးပေးပါ... 🙏",
      "၁၁ လပြည့်လေးကို အလျှော့မပေးနဲ့နော် 💕"
    ];

    let noClicks = 0;

    function spawnBubble(text) {
      const bubble = document.createElement("div");
      bubble.className = "tease-bubble";
      bubble.textContent = text;
      const x = Math.max(16, Math.min(window.innerWidth - 250, Math.random() * (window.innerWidth - 220)));
      const y = Math.max(24, Math.min(window.innerHeight - 90, Math.random() * (window.innerHeight - 120)));
      bubble.style.left = x + "px";
      bubble.style.top = y + "px";
      document.body.appendChild(bubble);
      setTimeout(() => bubble.remove(), 2400);
    }

    noBtn.addEventListener("click", () => {
      spawnBubble(teases[noClicks % teases.length]);
      noClicks++;

      const scale = Math.min(1.85, 1 + noClicks * 0.16);
      yesBtn.style.transform = `scale(${scale})`;
      yesBtn.style.padding = `${13 + noClicks * 3}px ${30 + noClicks * 8}px`;

      const maxX = Math.max(24, window.innerWidth - 130);
      const maxY = Math.max(90, window.innerHeight - 110);
      noBtn.style.position = "fixed";
      noBtn.style.left = Math.floor(Math.random() * maxX) + "px";
      noBtn.style.top = Math.floor(Math.random() * maxY) + "px";
    });

    yesBtn.addEventListener("click", () => {
      document.querySelectorAll(".tease-bubble").forEach((el) => el.remove());
      quizWrap.style.display = "none";
      noBtn.style.display = "none";
      letterWrap.classList.add("show");
    });

    replayBtn.addEventListener("click", () => {
      noClicks = 0;
      yesBtn.style.transform = "scale(1)";
      yesBtn.style.padding = "13px 30px";
      noBtn.style.position = "static";
      noBtn.style.display = "inline-block";
      letterWrap.classList.remove("show");
      quizWrap.style.display = "block";
    });
  </script>
</body>
</html>
