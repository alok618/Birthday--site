<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday Guyzzz 🎂</title>
  <style>
    body {
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      text-align: center;
      font-family: 'Comic Sans MS', cursive, sans-serif;
      padding: 40px;
      overflow-x: hidden;
      overflow-y: hidden;
    }
    h1 {
      font-size: 3em;
      color: #ff1493;
      text-shadow: 0 0 10px white;
      margin-bottom: 20px;
    }
    p {
      font-size: 1.5em;
      margin: 15px auto;
      color: #333;
      max-width: 600px;
      line-height: 1.5;
    }
    .heart {
      font-size: 3em;
      animation: heartbeat 1s infinite;
    }
    @keyframes heartbeat {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.3); }
    }
    .footer {
      margin-top: 40px;
      font-size: 1.2em;
      color: #ff1493;
    }
    button {
      margin-top: 20px;
      padding: 12px 25px;
      font-size: 1.2em;
      border: none;
      border-radius: 25px;
      background: #ff1493;
      color: white;
      cursor: pointer;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
      transition: 0.3s;
    }
    button:hover {
      background: #ff69b4;
    }
    #surprise {
      display: none;
      font-size: 1.8em;
      color: #ff1493;
      margin-top: 20px;
      text-shadow: 0 0 10px white;
    }

    /* Balloons */
    .balloon {
      position: absolute;
      bottom: -150px;
      width: 80px;
      height: 100px;
      background: red;
      border-radius: 50% 50% 50% 50%;
      animation: float 10s infinite ease-in;
      opacity: 0.8;
    }
    .balloon:before {
      content: "";
      position: absolute;
      bottom: -20px;
      left: 35px;
      width: 2px;
      height: 40px;
      background: black;
    }
    @keyframes float {
      0% { transform: translateY(0) rotate(0); opacity: 1; }
      100% { transform: translateY(-120vh) rotate(360deg); opacity: 0; }
    }
  </style>
</head>
<body>
  <h1>🎂 Happy 19th Birthday, My Love Guyzzz 💖</h1>
  <p>You are the most special part of my life.</p>
  <p>May your day be filled with happiness, laughter, and love.</p>
  <p>✨ Every moment with you is magical.</p>
  <p>I am so lucky to have you in my life.</p>
  <p>Wishing you all the love, success, and joy forever.</p>
  <p>I love you endlessly... Happy Birthday! 💕</p>

  <div class="heart">❤️</div>

  <button onclick="showSurprise()">🎉 Open Your Surprise 🎉</button>
  <p id="surprise">🎂 You are my everything, Guyzzz 💖 Forever yours! 💕</p>

  <div class="footer">Made with ❤️ just for you</div>

  <!-- Balloons -->
  <div class="balloon" style="left:10%; background: #ff4d4d; animation-delay:0s;"></div>
  <div class="balloon" style="left:30%; background: #4da6ff; animation-delay:2s;"></div>
  <div class="balloon" style="left:50%; background: #33cc33; animation-delay:4s;"></div>
  <div class="balloon" style="left:70%; background: #ffa31a; animation-delay:6s;"></div>
  <div class="balloon" style="left:90%; background: #cc33ff; animation-delay:8s;"></div>

  <script>
    function showSurprise() {
      document.getElementById("surprise").style.display = "block";
      launchConfetti();
    }

    // Confetti effect 🎉
    function launchConfetti() {
      for (let i = 0; i < 100; i++) {
        let confetti = document.createElement("div");
        confetti.style.position = "fixed";
        confetti.style.width = "10px";
        confetti.style.height = "10px";
        confetti.style.backgroundColor = getRandomColor();
        confetti.style.left = Math.random() * window.innerWidth + "px";
        confetti.style.top = "-10px";
        confetti.style.opacity = "0.8";
        confetti.style.animation = "fall 3s linear forwards";
        document.body.appendChild(confetti);

        setTimeout(() => confetti.remove(), 3000);
      }
    }

    function getRandomColor() {
      const colors = ["#ff1493", "#ff4500", "#32cd32", "#1e90ff", "#ff69b4", "#ffa500", "#9400d3"];
      return colors[Math.floor(Math.random() * colors.length)];
    }

    const style = document.createElement("style");
    style.innerHTML = `
      @keyframes fall {
        0% { transform: translateY(0) rotate(0); }
        100% { transform: translateY(100vh) rotate(720deg); }
      }
    `;
    document.head.appendChild(style);
  </script>
</body>
</html>


---

