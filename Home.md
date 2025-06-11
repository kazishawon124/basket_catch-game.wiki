Welcome to the basket_catch-game wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Basket Catch Game</title>
  <style>
    body {
      margin: 0;
      background: #f0f4c3;
      font-family: sans-serif;
      text-align: center;
    }
    canvas {
      display: block;
      margin: auto;
      background: #c8e6c9;
      border: 5px solid #388e3c;
    }
    #score, #lives {
      font-size: 22px;
      margin: 5px;
      color: #2e7d32;
    }
    #gameOver {
      font-size: 28px;
      color: red;
      display: none;
    }
    #playAgainBtn {
      padding: 10px 20px;
      font-size: 20px;
      background-color: #388e3c;
      color: white;
      border: none;
      cursor: pointer;
      display: none;
    }
    #playAgainBtn:hover {
      background-color: #2c6e34;
    }
  </style>
</head>
<body>
  <h1>🏀 Catch the Ball!</h1>
  <div id="score">Score: 0</div>
  <div id="lives">❤️ Lives: 3</div>
  <div id="gameOver">💀 Game Over! Refresh to play again.</div>
  <button id="playAgainBtn" onclick="resetGame()">Play Again</button>
  <canvas id="gameCanvas" width="400" height="600"></canvas>

  <!-- 🎵 Sounds -->
  <audio id="catchSound" src="https://cdn.pixabay.com/audio/2022/03/15/audio_a5869f5e83.mp3"></audio>
  <audio id="missSound" src="https://cdn.pixabay.com/audio/2022/03/15/audio_f3c9a1e648.mp3"></audio>
  <audio id="bgMusic" src="https://cdn.pixabay.com/audio/2023/03/02/audio_1b4dfdd327.mp3" loop autoplay></audio>

  <script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const scoreDisplay = document.getElementById('score');
    const livesDisplay = document.getElementById('lives');
    const gameOverDisplay = document.getElementById('gameOver');
    const playAgainBtn = document.getElementById('playAgainBtn');

    const catchSound = document.getElementById('catchSound');
    const missSound = document.getElementById('missSound');
    const bgMusic = document.getElementById('bgMusic');

    let score = 0;
    let lives = 3;
    let isGameOver = false;

    let ball = {
      x: Math.random() * 360 + 20,
      y: 0,
      radius: 15,
      speed: 3
    };

    let hoop = {
      x: 150,
      y: 550,
      width: 100,
      height: 10,
      speed: 7
    };

    function drawBall() {
      ctx.beginPath();
      ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
      ctx.fillStyle = "#ff9800";
      ctx.fill();
      ctx.closePath();
    }

    function drawHoop() {
      ctx.fillStyle = "#ff5722";
      ctx.fillRect(hoop.x, hoop.y, hoop.width, hoop.height);
    }

    function update() {
      if (isGameOver) return;

      ctx.clearRect(0, 0, canvas.width, canvas.height);
      drawBall();
      drawHoop();

      ball.y += ball.speed;

      // Catch check
      if (
        ball.y + ball.radius >= hoop.y &&
        ball.x > hoop.x &&
        ball.x < hoop.x + hoop.width
      ) {
        score++;
        scoreDisplay.innerText = "Score: " + score;
        catchSound.play();
        resetBall();
      }

      // Missed
      if (ball.y > canvas.height) {
        lives--;
        livesDisplay.innerText = "❤️ Lives: " + lives;
        missSound.play();
        resetBall();
        if (lives === 0) {
          gameOver();
        }
      }

      requestAnimationFrame(update);
    }

    function resetBall() {
      ball.x = Math.random() * 360 + 20;
      ball.y = 0;
    }

    function gameOver() {
      isGameOver = true;
      gameOverDisplay.style.display = "block";
      playAgainBtn.style.display = "inline-block";
      bgMusic.pause();
    }

    function resetGame() {
      score = 0;
      lives = 3;
      scoreDisplay.innerText = "Score: " + score;
      livesDisplay.innerText = "❤️ Lives: " + lives;
      gameOverDisplay.style.display = "none";
      playAgainBtn.style.display = "none";
      isGameOver = false;
      ball.x = Math.random() * 360 + 20;
      ball.y = 0;
      bgMusic.play();
      update();
    }

    // Keyboard control
    document.addEventListener("keydown", (e) => {
      if (e.key === "ArrowLeft" && hoop.x > 0) {
        hoop.x -= hoop.speed;
      }
      if (e.key === "ArrowRight" && hoop.x + hoop.width < canvas.width) {
        hoop.x += hoop.speed;
      }
    });

    // Mobile Touch control
    canvas.addEventListener("touchmove", (e) => {
      const touchX = e.touches[0].clientX - canvas.getBoundingClientRect().left;
      hoop.x = touchX - hoop.width / 2;
    });

    bgMusic.volume = 0.2;
    update();
  </script>
</body>
</html>