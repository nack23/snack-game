<?php
session_start();

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
  $username = trim($_POST['username']);
  $_SESSION['username'] = $username === '' ? 'Guest123' : htmlspecialchars($username);
  header("Location: snake.php");
  exit();
}

if (!isset($_SESSION['username'])) {
?>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Enter Username</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      height: 100%;
      overflow: hidden;
    }
    body {
      background: #111;
      color: white;
      font-family: sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
    }
    form {
      background: #222;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 0 10px black;
      text-align: center;
      width: 90%;
      max-width: 350px;
    }
    input[type="text"],
    input[type="submit"] {
      padding: 10px;
      width: 100%;
      border: none;
      border-radius: 5px;
      font-size: 16px;
      margin-bottom: 15px;
    }
    input[type="submit"] {
      background: limegreen;
      color: black;
      font-weight: bold;
      cursor: pointer;
      margin-bottom: 0;
    }
  </style>
</head>
<body>
  <form method="POST">
    <h2>Enter Username to Play</h2>
    <input type="text" name="username" placeholder="Guest123">
    <input type="submit" value="Start Game">
  </form>
</body>
</html>
<?php exit(); } ?>

<!DOCTYPE html>
<html>
<head>
  <title>Snake Game - Inter10Media</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 0;
      background: #121212;
      font-family: 'Segoe UI', sans-serif;
      color: white;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .top-bar {
      width: 100%;
      padding: 15px;
      background: #1f1f1f;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .score { font-size: 18px; }
    .settings select {
      padding: 6px;
      border-radius: 5px;
      background: #333;
      color: #fff;
      border: none;
    }
    .top-scorer {
      width: 100%;
      text-align: center;
      margin-top: 5px;
      font-size: 16px;
      color: gold;
    }
    canvas {
      background: #000;
      margin-top: 10px;
      width: 95vw;
      max-width: 450px;
      aspect-ratio: 1 / 1;
      border: 3px solid limegreen;
    }
    .controls {
      margin-top: 15px;
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 10px;
      max-width: 300px;
      width: 90%;
    }
    .btn {
      padding: 15px;
      background: #222;
      border: 2px solid #444;
      color: white;
      font-size: 22px;
      border-radius: 10px;
      text-align: center;
      user-select: none;
      cursor: pointer;
    }
    .btn:active { background: #444; }
    .start-btn {
      margin-top: 15px;
      width: 150px;
      padding: 15px;
      font-size: 22px;
      background: #222;
      border: 2px solid #444;
      color: white;
      border-radius: 10px;
      text-align: center;
      user-select: none;
      cursor: pointer;
    }
    .start-btn:active { background: #444; }
  </style>
</head>
<body>
<div class="top-bar">
  <div class="score">Score: <span id="score">0</span></div>
  <div class="settings">
    ⚙️ Speed:
    <select id="speedSelect">
      <option value="6">Slow</option>
      <option value="4" selected>Medium</option>
      <option value="2">Fast</option>
    </select>
  </div>
</div>
<div class="top-scorer" id="topScorer">🏆 Top Scorer: Loading...</div>
<canvas id="gameCanvas" width="400" height="400"></canvas>
<div class="controls">
  <div></div>
  <div class="btn" onclick="changeDirection('up')">⬆️</div>
  <div></div>
  <div class="btn" onclick="changeDirection('left')">⬅️</div>
  <div class="btn" onclick="changeDirection('down')">⬇️</div>
  <div class="btn" onclick="changeDirection('right')">➡️</div>
</div>
<button class="start-btn" id="toggleBtn" onclick="toggleGame()">▶️ Start</button>
<audio id="eatSound" src="sounds/eat.wav" preload="auto"></audio>
<audio id="gameoverSound" src="sounds/gameover.wav" preload="auto"></audio>
<audio id="startSound" src="sounds/start.wav" preload="auto"></audio>
<audio id="pauseSound" src="sounds/pause.wav" preload="auto"></audio>
<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
const grid = 20;
let count = 0;
let speed = 4;
let score = 0;
let running = false;
let gameOverFlashInterval = null;
const scoreBox = document.getElementById("score");
document.getElementById("speedSelect").addEventListener("change", function() {
  speed = parseInt(this.value);
});
let snake = {
  x: 160,
  y: 160,
  dx: grid,
  dy: 0,
  cells: [],
  maxCells: 4
};
let apple = {
  x: 320,
  y: 320
};
function getRandomInt(min, max) {
  return Math.floor(Math.random() * (max - min)) + min;
}
function resetGame() {
  if (gameOverFlashInterval) {
    clearInterval(gameOverFlashInterval);
    gameOverFlashInterval = null;
  }
  snake = {
    x: 160,
    y: 160,
    dx: grid,
    dy: 0,
    cells: [],
    maxCells: 4
  };
  apple.x = getRandomInt(0, 20) * grid;
  apple.y = getRandomInt(0, 20) * grid;
  score = 0;
  scoreBox.innerText = score;
}
function loop() {
  if (!running) return;
  requestAnimationFrame(loop);
  if (++count < speed) return;
  count = 0;
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  snake.x += snake.dx;
  snake.y += snake.dy;
  if (snake.x < 0) snake.x = canvas.width - grid;
  else if (snake.x >= canvas.width) snake.x = 0;
  if (snake.y < 0) snake.y = canvas.height - grid;
  else if (snake.y >= canvas.height) snake.y = 0;
  snake.cells.unshift({x: snake.x, y: snake.y});
  if (snake.cells.length > snake.maxCells) snake.cells.pop();
  ctx.fillStyle = "red";
  ctx.fillRect(apple.x, apple.y, grid-1, grid-1);
  snake.cells.forEach(function(cell, index) {
    let hue = (count * 10 + index * 15) % 360;
    ctx.fillStyle = `hsl(${hue}, 100%, 50%)`;
    ctx.beginPath();
    ctx.arc(cell.x + grid / 2, cell.y + grid / 2, grid / 2.2, 0, Math.PI * 2);
    ctx.fill();
    if (cell.x === apple.x && cell.y === apple.y) {
      snake.maxCells++;
      score++;
      scoreBox.innerText = score;
      apple.x = getRandomInt(0, 20) * grid;
      apple.y = getRandomInt(0, 20) * grid;
      document.getElementById("eatSound").play().catch(()=>{});
    }
    for (let i = index + 1; i < snake.cells.length; i++) {
      if (cell.x === snake.cells[i].x && cell.y === snake.cells[i].y) {
        document.getElementById("gameoverSound").play().catch(()=>{});
        running = false;
        drawGameOver(score);
        document.getElementById("toggleBtn").innerText = "▶️ Start";
        saveScore(score);
      }
    }
  });
}
function toggleGame() {
  if (gameOverFlashInterval) resetGame();
  running = !running;
  document.getElementById("toggleBtn").innerText = running ? "⏸️ Stop" : "▶️ Start";
  if (running) {
    document.getElementById("startSound").play().catch(()=>{});
    loop();
  } else {
    document.getElementById("pauseSound").play().catch(()=>{});
  }
}
document.addEventListener("keydown", function(e) {
  if (e.key === "ArrowLeft" && snake.dx === 0) {
    snake.dx = -grid; snake.dy = 0;
  } else if (e.key === "ArrowUp" && snake.dy === 0) {
    snake.dy = -grid; snake.dx = 0;
  } else if (e.key === "ArrowRight" && snake.dx === 0) {
    snake.dx = grid; snake.dy = 0;
  } else if (e.key === "ArrowDown" && snake.dy === 0) {
    snake.dy = grid; snake.dx = 0;
  }
});
function changeDirection(dir) {
  if (!running) return;
  if (dir === 'left' && snake.dx === 0) {
    snake.dx = -grid; snake.dy = 0;
  } else if (dir === 'right' && snake.dx === 0) {
    snake.dx = grid; snake.dy = 0;
  } else if (dir === 'up' && snake.dy === 0) {
    snake.dy = -grid; snake.dx = 0;
  } else if (dir === 'down' && snake.dy === 0) {
    snake.dy = grid; snake.dx = 0;
  }
}
function drawGameOver(finalScore) {
  ctx.fillStyle = "rgba(0, 0, 0, 0.7)";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  ctx.fillStyle = "red";
  ctx.font = "bold 32px Arial";
  ctx.textAlign = "center";
  ctx.fillText("💥 GAME OVER 💥", canvas.width / 2, canvas.height / 2 - 20);
  ctx.fillStyle = "white";
  ctx.font = "24px Arial";
  ctx.fillText("Your Score: " + finalScore, canvas.width / 2, canvas.height / 2 + 20);
  startSnakeFlash();
}
function startSnakeFlash() {
  const colors = ['red', 'orange', 'yellow', 'green', 'blue', 'cyan', 'magenta', 'white'];
  let colorIndex = 0;
  if (gameOverFlashInterval) clearInterval(gameOverFlashInterval);
  gameOverFlashInterval = setInterval(() => {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = colors[colorIndex % colors.length];
    snake.cells.forEach(cell => {
      ctx.beginPath();
      ctx.arc(cell.x + grid / 2, cell.y + grid / 2, grid / 2.2, 0, Math.PI * 2);
      ctx.fill();
    });
    ctx.fillStyle = "red";
    ctx.fillRect(apple.x, apple.y, grid-1, grid-1);
    ctx.fillStyle = "rgba(0, 0, 0, 0.7)";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = "red";
    ctx.font = "bold 32px Arial";
    ctx.textAlign = "center";
    ctx.fillText("💥 GAME OVER 💥", canvas.width / 2, canvas.height / 2 - 20);
    ctx.fillStyle = "white";
    ctx.font = "24px Arial";
    ctx.fillText("Your Score: " + score, canvas.width / 2, canvas.height / 2 + 20);
    colorIndex++;
  }, 200);
}
function saveScore(finalScore) {
  fetch("save_score.php", {
    method: "POST",
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: "score=" + encodeURIComponent(finalScore)
  }).then(() => {
    loadTopScorer();
  });
}
function loadTopScorer() {
  fetch("get_top_scorer.php")
    .then(res => res.text())
    .then(txt => {
      document.getElementById("topScorer").innerText = "🏆 Top Scorer: " + txt;
    });
}
loadTopScorer();
</script>
</body>
</html>
