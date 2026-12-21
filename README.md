<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>A Birthday Surprise ❤️</title>

  <style>
    :root {
      --pink: #ff3f91;
      --deep: #210b1c;
      --cream: #fff3df;
      --gold: #e9bd65;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      overflow: hidden;
      background: #100711;
      color: #fff;
      font-family: Georgia, serif;
    }

    #app {
      position: relative;
      width: min(100vw, 440px);
      height: min(100dvh, 900px);
      min-height: 620px;
      overflow: hidden;
      padding: 26px 20px 70px;
      border: 1px solid #5a2949;
      text-align: center;
      background: radial-gradient(ellipse at 50% 40%, #55203e 0, #2b1024 48%, #160914 100%);
      box-shadow: 0 0 35px #000;
    }

    #app::before {
      position: absolute;
      inset: 0;
      pointer-events: none;
      content: "";
      background-image:
        radial-gradient(#ffffff55 1px, transparent 1.5px),
        radial-gradient(#ffb3d455 1px, transparent 1.5px);
      background-size: 73px 83px, 109px 117px;
      background-position: 0 0, 30px 40px;
      animation: twinkle 5s linear infinite;
    }

    @keyframes twinkle {
      50% { opacity: 0.35; }
    }

    .screen {
      position: absolute;
      z-index: 1;
      inset: 0;
      display: none;
      overflow: auto;
      padding: 42px 20px 76px;
      scrollbar-width: none;
    }

    .screen.active {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      animation: fade 0.8s ease both;
    }

    @keyframes fade {
      from { opacity: 0; transform: translateY(15px); }
      to { opacity: 1; transform: none; }
    }

    h1 {
      margin: 8px 0;
      color: #fff8ed;
      font-size: clamp(27px, 7vw, 38px);
      line-height: 1.02;
      letter-spacing: 1px;
      text-shadow: 0 3px 12px #ff5b9a66;
    }

    h2 {
      margin: 8px 0;
      color: #fff0dc;
      font-size: 26px;
    }

    p {
      color: #f4dce9;
      font-size: 14px;
      line-height: 1.55;
    }

    .name {
      margin: 5px 0 18px;
      color: #ffd27a;
      font-size: 25px;
      font-style: italic;
    }

    .bear {
      font-size: 90px;
      filter: drop-shadow(0 8px 12px #0008);
      animation: bob 2s ease-in-out infinite;
    }

    @keyframes bob {
      50% { transform: translateY(-9px) rotate(2deg); }
    }

    .btn {
      z-index: 3;
      margin: 12px 0;
      padding: 13px 25px;
      border: 0;
      border-radius: 30px;
      background: linear-gradient(90deg, #ff4b9c, #d91b70);
      color: white;
      font-size: 15px;
      font-weight: bold;
      box-shadow: 0 6px 20px #f23b8b55;
      cursor: pointer;
    }

    .btn:active { transform: scale(0.96); }

    .pink {
      background: linear-gradient(135deg, #fff0f6, #ffd5e7);
      color: #c51662;
    }

    .pink h1, .pink h2 { color: #d51b6d; }
    .pink p { color: #a63d6e; }

    .rose {
      font-size: 90px;
      animation: rise 2s ease both;
    }

    @keyframes rise {
      from { opacity: 0; transform: translateX(130px) scale(0.5); }
      to { opacity: 1; transform: none; }
    }

    .cake {
      font-size: 100px;
      filter: drop-shadow(0 8px 12px #0008);
      cursor: pointer;
      animation: bob 2s infinite;
    }

    .balloons {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 14px;
      margin: 28px 0;
    }

    .balloon {
      font-size: 55px;
      filter: drop-shadow(0 5px 8px #0007);
      cursor: pointer;
      animation: float 2.5s ease-in-out infinite;
    }

    .balloon:nth-child(2) { animation-delay: 0.4s; }
    .balloon:nth-child(3) { animation-delay: 0.8s; }
    .balloon:nth-child(4) { animation-delay: 1.2s; }

    @keyframes float {
      50% { transform: translateY(-15px); }
    }

    .message {
      width: 100%;
      margin: 5px 0;
      padding: 10px 12px;
      border: 1px solid #d99b5c88;
      border-radius: 12px;
      background: #ffffff12;
      color: #fff1df;
      font-size: 13px;
      text-align: left;
      animation: fade 0.5s;
    }

    .tag {
      color: #ff9ac5;
      font-size: 10px;
      letter-spacing: 2px;
    }

    /* Five permanent photo frames */
    .photos {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      width: 100%;
      margin: 12px 0;
    }

    .photo {
      min-width: 0;
      padding: 8px 8px 14px;
      background: #fff4e5;
      color: #51243b;
      box-shadow: 0 5px 15px #0008;
      transform: rotate(-2deg);
    }

    .photo:nth-child(even) { transform: rotate(2deg); }

    .photo img {
      display: block;
      width: 100%;
      height: 125px;
      object-fit: cover;
    }

    .photo small {
      display: block;
      margin-top: 7px;
      font-style: italic;
    }

    .envelope {
      font-size: 125px;
      filter: drop-shadow(0 8px 12px #0008);
      cursor: pointer;
      transition: 0.5s;
    }

    .letter {
      width: 100%;
      max-height: 70%;
      overflow: auto;
      padding: 22px 18px;
      border-radius: 4px;
      background: var(--cream);
      color: #73465b;
      font-family: Georgia, serif;
      font-style: italic;
      line-height: 1.6;
      text-align: left;
      white-space: pre-wrap;
      box-shadow: 0 10px 30px #0008;
    }

    .confetti {
      position: absolute;
      z-index: 2;
      top: -20px;
      width: 8px;
      height: 12px;
      animation: fall linear forwards;
    }

    @keyframes fall {
      to { opacity: 0.2; transform: translateY(110vh) rotate(720deg); }
    }

    .footer {
      position: absolute;
      z-index: 4;
      right: 0;
      bottom: 13px;
      left: 0;
      color: #d6a9c1aa;
      font: 11px Arial, sans-serif;
    }

    .hidden { display: none !important; }
  </style>
</head>

<body>
  <main id="app">
    <!-- Screen 1: Birthday welcome -->
    <section class="screen active" id="s0">
      <h1>HAPPY<br>BIRTHDAY</h1>
      <div class="name" id="heroName">My Love</div>
      <div class="bear">🧸</div>
      <p>A little world made just for you… with all my love ❤️</p>
      <button class="btn" onclick="go(1)">Open your surprise ✨</button>
    </section>

    <!-- Screen 2: Birthday greeting -->
    <section class="screen pink" id="s1">
      <h1>It's your birthday…<br>Yay!!! 🎉</h1>
      <p>Today is all about you, my favourite person 💗</p>
      <button class="btn" onclick="go(2)">Continue 💕</button>
    </section>

    <!-- Screen 3: Flower surprise -->
    <section class="screen pink" id="s2">
      <p>It's officially your special day!</p>
      <h1>HAPPY BIRTHDAY<br><span id="pinkName">My Love</span> 🎊</h1>
      <div class="rose">💐</div>
      <p>A little bouquet for the most beautiful soul 🌹</p>
      <button class="btn" onclick="go(3)">One more surprise 💌</button>
    </section>

    <!-- Screen 4: Make a wish -->
    <section class="screen" id="s3">
      <h2>Make a wish first. Obviously. 🎂</h2>
      <div class="cake" onclick="cakeWish()">🎂</div>
      <p id="cakeHint">Tap the cake and make a wish ✨</p>
      <button class="btn hidden" id="cakeNext" onclick="go(4)">Wish made! 💖</button>
    </section>

    <!-- Screen 5: Pop the balloons -->
    <section class="screen" id="s4">
      <h2>Pop the balloons 🎈</h2>
      <p>Some surprises are waiting inside. Pop each one at a time!</p>
      <div class="balloons" id="balloons"></div>
      <div id="messages"></div>
      <button class="btn hidden" id="balloonNext" onclick="go(5)">Keep going 💛</button>
    </section>

    <!-- Screen 6: Five separate memories -->
    <section class="screen" id="s5">
      <h2>Remember these? 📸</h2>
      <p>Five little snapshots of my favourite girl ❤️</p>

      <div class="photos">
        <div class="photo">
          <img src= https://i.postimg.cc/WzFfhbKT/IMG-20261219-WA0174.jpg  alt = "My beautiful girl">
          <small>My beautiful girl ❤️</small>
        </div>

        <div class="photo">
          <img src=https://i.postimg.cc/bJ6KZ5w3/IMG-20261221-075128.jpg alt="That lovely smile">
          <small>That lovely smile 😍 </small>
        </div>

        <div class="photo">
          <img src=https://i.postimg.cc/Kc1Zn7hc/IMG-20261221-075217.jpg alt="My pretty flower">
          <small>My pretty flower</small>
        </div>

        <div class="photo">
          <img src=https://i.postimg.cc/1tJZptJV/IMG-20261221-074736.jpg alt="My favourite memory">
          <small>My natural beauty </small>
        </div>

        <div class="photo">
          <img src=https://i.postimg.cc/R048Xm3s/IMG-20261221-075158.jpg alt="Always special to me">
          <small>My hotie  baby 🔥 </small>
        </div>
      </div>

      <button class="btn" onclick="go(6)">Keep going ✨</button>
    </section>

    <!-- Screen 7: Open the letter -->
    <section class="screen" id="s6">
      <h2>Before this ends,<br><span id="name2">My Love</span>…</h2>
      <p>A letter from someone who loves you endlessly.</p>
      <div class="envelope" id="env" onclick="openLetter()">💌</div>
      <p>👆<br>Open when you are ready</p>
    </section>

    <!-- Screen 8: Personal letter -->
    <section class="screen" id="s7">
      <div class="letter">
        <b>Dear <span id="letterName">My Love</span>,</b><br><br>
        <span id="letterText">I just want you to know how special you are to me. You make ordinary days brighter, and your smile makes everything feel better. I pray to god this year brings you happiness, beautiful memories, and all the love your heart can hold. Thank you for being you. And sorry if anytime  my actions had hurt you . I am so lucky to have you in my life. Happy birthday, my love. ❤️. And congratulate you now we you are one year closer for our marriage 😉 </span><br><br>
        <b>All my love,<br>Your favourite person 💗</b>
      </div>
      <button class="btn" onclick="go(8)">One last thing… 💞</button>
    </section>

    <!-- Screen 9: Final birthday message -->
    <section class="screen" id="s8">
      <h1>HAPPY<br>BIRTHDAY</h1>
      <div class="name" id="finalName">My Love</div>
      <div class="bear">🧸</div>
      <p>May your day be as beautiful as your heart. I love you! ❤️</p>
      <button class="btn" onclick="go(0)">Watch again ↻</button>
    </section>

    <div class="footer">Made with ❤️ just for you</div>
  </main>

  <!-- YouTube background music: kept outside the changing screens so it
       continues playing while the birthday pages change. -->
  <div id="musicPlayer" aria-hidden="true" style="position:fixed;width:1px;height:1px;left:-10px;top:-10px;overflow:hidden;">
    <iframe
      id="birthdayMusic"
      width="1"
      height="1"
      title="Birthday background music"
      allow="autoplay; encrypted-media; picture-in-picture"
      referrerpolicy="strict-origin-when-cross-origin">
    </iframe>
  </div>

  <script>
    // =========================================================
    // BACKGROUND MUSIC: starts on the first button click and stays
    // playing while the birthday screens change.
    // =========================================================
    let musicStarted = false;

    function startMusic() {
      if (musicStarted) return;

      const player = document.getElementById("birthdayMusic");
      player.src =
        "https://www.youtube.com/embed/nVxTTBlUTlg?autoplay=1&loop=1&playlist=nVxTTBlUTlg&playsinline=1";
      musicStarted = true;
    }

    // =========================================================
    // 1. PERSONAL DETAILS: Change the name, wishes and letter here
    // =========================================================
    const girlfriendName = "Bishnupriya";

    const wishes = [
      "You are the girl who makes my life more beautiful. ❤️",
      "You are the most beautiful girl I have ever known, my cutie baby 🥺❤️",
      "I want to make you smile and be beside you through every little thing 💗",
      "You are my favourite person and my whole world. I love you! 💞"
    ];

    const letter = "I just want you to know how special you are to me. You make ordinary days brighter, and your smile makes everything feel better. I hope this year brings you happiness, beautiful memories, and all the love your heart can hold. Thank you for being you. I am so lucky to have you in my life. Happy birthday, my love. ❤️";

    // =========================================================
    // 2. INITIAL SETUP: Add her name and letter to the page
    // =========================================================
    document
      .querySelectorAll("#heroName, #pinkName, #name2, #letterName, #finalName")
      .forEach((element) => {
        element.textContent = girlfriendName;
      });

    document.getElementById("letterText").textContent = letter;

    let popped = 0;

    // =========================================================
    // 3. SCREEN NAVIGATION
    // =========================================================
    function go(screenNumber) {
      // The first screen button click starts the song. The player is not
      // recreated during navigation, so playback continues until the end.
      startMusic();

      document.querySelectorAll(".screen").forEach((screen) => {
        screen.classList.remove("active");
      });

      document.getElementById("s" + screenNumber).classList.add("active");

      if (screenNumber === 0 || screenNumber === 8) {
        confetti(45);
      }

      if (screenNumber === 4) {
        initBalloons();
      }

      if (screenNumber === 2) {
        confetti(25);
      }
    }

    // =========================================================
    // 5. CAKE WISH INTERACTION
    // =========================================================
    function cakeWish() {
      document.getElementById("cakeHint").textContent =
        "Wish made! May all your dreams come true ✨";

      document.querySelector(".cake").textContent = "🕯️🎂🕯️";
      document.getElementById("cakeNext").classList.remove("hidden");

      confetti(35);
    }

    // =========================================================
    // 6. BALLOON CREATION AND POPPING
    // =========================================================
    function initBalloons() {
      const balloonContainer = document.getElementById("balloons");

      if (balloonContainer.children.length) return;

      ["🎈", "🎈", "🎈", "🎈"].forEach((balloon, index) => {
        const element = document.createElement("span");
        element.className = "balloon";
        element.textContent = balloon;
        element.onclick = () => pop(element, index);

        balloonContainer.appendChild(element);
      });
    }

    function pop(element, index) {
      if (element.dataset.done) return;

      element.dataset.done = "1";
      element.textContent = "💥";

      setTimeout(() => element.remove(), 300);

      const messageBox = document.createElement("div");
      messageBox.className = "message";
      messageBox.innerHTML =
        '<span class="tag">SURPRISE NO. ' + (index + 1) + ' ❤️</span><br>' +
        wishes[index];

      document.getElementById("messages").appendChild(messageBox);

      popped++;

      if (popped === 4) {
        document.getElementById("balloonNext").classList.remove("hidden");
      }
    }

    // =========================================================
    // 7. LETTER OPENING INTERACTION
    // =========================================================
    function openLetter() {
      document.getElementById("env").textContent = "💖";

      setTimeout(() => go(7), 350);
      confetti(25);
    }

    // =========================================================
    // 8. CONFETTI ANIMATION
    // =========================================================
    function confetti(count) {
      const app = document.getElementById("app");
      const colors = ["#ff5c9a", "#ffd166", "#fff1df", "#9ee7dc", "#b99aff"];

      for (let i = 0; i < count; i++) {
        const piece = document.createElement("i");
        piece.className = "confetti";
        piece.style.left = Math.random() * 100 + "%";
        piece.style.background = colors[i % colors.length];
        piece.style.animationDuration = 2 + Math.random() * 3 + "s";
        piece.style.animationDelay = Math.random() + "s";

        app.appendChild(piece);
        setTimeout(() => piece.remove(), 5500);
      }
    }
  </script>
</body>
</html>
