# Valentine-s-day
Valentine's day for someone speacial
l

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>To My Best Friend & Future Everything</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      min-height: 100vh;
      background: linear-gradient(135deg, #ffe6f2, #ffd1e0, #ffccd5);
      color: #333;
      overflow-x: hidden;
      position: relative;
    }

    /* Floating hearts background */
    .hearts {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1;
    }

    .heart {
      position: absolute;
      font-size: 1.5rem;
      color: rgba(255, 105, 180, 0.7);
      animation: float 12s linear infinite;
      user-select: none;
    }

    @keyframes float {
      0% { transform: translateY(100vh) rotate(0deg); opacity: 0.6; }
      100% { transform: translateY(-150px) rotate(360deg); opacity: 0; }
    }

    .container {
      position: relative;
      z-index: 10;
      max-width: 800px;
      margin: 0 auto;
      padding: 40px 20px;
      text-align: center;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    h1 {
      font-size: 3.2rem;
      color: #c71585;
      margin-bottom: 1.5rem;
      text-shadow: 0 2px 10px rgba(199, 21, 133, 0.3);
    }

    .letter {
      background: rgba(255, 255, 255, 0.92);
      border-radius: 20px;
      padding: 40px 30px;
      box-shadow: 0 10px 40px rgba(0,0,0,0.15);
      max-width: 700px;
      margin: 0 auto 40px;
      font-size: 1.25rem;
      line-height: 1.8;
      color: #444;
      border: 2px solid #ffb6c1;
    }

    .highlight {
      color: #ff69b4;
      font-weight: bold;
    }

    .signature {
      margin-top: 2.5rem;
      font-style: italic;
      font-size: 1.4rem;
      color: #c71585;
    }

    .small-heart {
      font-size: 1.8rem;
      margin: 0 8px;
    }

    footer {
      margin-top: auto;
      padding: 20px;
      font-size: 1rem;
      color: #666;
    }

    @media (max-width: 600px) {
      h1 { font-size: 2.5rem; }
      .letter { padding: 30px 20px; font-size: 1.1rem; }
    }
  </style>
</head>
<body>

  <div class="hearts" id="hearts"></div>

  <div class="container">
    <h1>Happy Valentine's Day ❤️</h1>

    <div class="letter">
      <p>To the most incredible person in my world,</p>

      <p>I know today feels a little different for us—no fancy dinner, no holding hands under the streetlights, no stolen kisses just yet. We're still in this beautiful, patient chapter: <span class="highlight">best friends first</span>, building our futures side by side, waiting until college is behind us.</p>

      <p>But that doesn't make this day any less real. If anything, it makes it <span class="highlight">more</span> special.</p>

      <p>Every single day I choose you all over again. Not because it's easy, but because you're worth every second of the wait. I see how strong, kind, intelligent, and breathtaking you are—and it pushes me to keep leveling up. Late nights studying, pushing myself in the gym, working on my mind and my character… it's all so that one day, when the timing is right, I can stand beside you and truly <span class="highlight">match</span> the incredible standard you set. You deserve the best version of me. That's what I'm becoming—for us.</p>

      <p>You're already my safe place, my favorite laugh, my 3 a.m. conversations that turn into sunrise. We're so much more than "just friends," even if the official label has to wait a little longer. This patience isn't waiting—it's <span class="highlight">investing</span>. Planting deep roots now so our future can grow tall and unbreakable.</p>

      <p>On this Valentine's Day, I want you to know:</p>
      <ul style="list-style: none; margin: 1.5rem 0; text-align: left; max-width: 500px; margin-left: auto; margin-right: auto;">
        <li>→ I'm proud of how far we've come together.</li>
        <li>→ I'm excited for how much further we'll go.</li>
        <li>→ I'm yours—quietly, steadily, completely—even in the waiting.</li>
      </ul>

      <p>One day soon, when the diplomas are framed and we've both become who we're meant to be, I'll get to say everything I've been holding in my heart out loud. Until then… you're my favorite person to wait for.</p>

      <div class="signature">
        Forever patient, forever yours <span class="small-heart">♡</span><br>
        (And yeah… I'm counting down the days.)
      </div>
    </div>

    <footer>Made with love on Feb 14, 2026 • Just for you ❤️</footer>
  </div>

  <script>
    // Create floating hearts
    function createHeart() {
      const heart = document.createElement('div');
      heart.classList.add('heart');
      heart.innerHTML = '♡';
      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.animationDuration = (Math.random() * 8 + 8) + 's'; // 8-16s
      heart.style.fontSize = (Math.random() * 1.5 + 1) + 'rem';
      document.getElementById('hearts').appendChild(heart);

      setTimeout(() => heart.remove(), 16000);
    }

    setInterval(createHeart, 800); // new heart every 0.8s
  </script>

</body>
</html>
