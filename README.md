<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <title>Simple Pong Game</title>
  <style>
    body {
      background: #222;
      margin: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    #pongCanvas {
      background: #000;
      display: block;
      border: 3px solid #fff;
    }
    #scoreboard {
      color: #fff;
      text-align: center;
      font-size: 1.4rem;
      letter-spacing: 2px;
      margin-bottom: 12px;
      user-select: none;
    }
  </style>
</head>
<body>
  <div>
    <div id="scoreboard">Player: <span id="playerScore">0</span> | Computer: <span id="compScore">0</span></div>
    <canvas id="pongCanvas" width="600" height="400"></canvas>
  </div>
  <script>
    // Get canvas and context
    const canvas = document.getElementById('pongCanvas');
    const ctx = canvas.getContext('2d');

    // Score
    let playerScore = 0;
    let compScore = 0;
    const playerScoreEl = document.getElementById("playerScore");
    const compScoreEl = document.getElementById("compScore");

    // Game settings
    const paddleWidth = 12, paddleHeight = 80;
    const ballSize = 14;
    let leftPaddleY = canvas.height / 2 - paddleHeight / 2;
    let rightPaddleY = canvas.height / 2 - paddleHeight / 2;
    let paddleSpeed = 5;
    let upPressed = false, downPressed = false;
    let mouseY = null;

    // Ball
    let ballX = canvas.width / 2 - ballSize / 2;
    let ballY = canvas.height / 2 - ballSize / 2;
    let ballSpeedX = 5, ballSpeedY = 3;

    // Utility - Clamp value between min/max
    const clamp = (val, min, max) => Math.max(min, Math.min(val, max));

    // Draw paddles and ball
    function draw() {
      // Clear
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Draw paddles
      ctx.fillStyle = "#fff";
      ctx.fillRect(10, leftPaddleY, paddleWidth, paddleHeight); // Player
      ctx.fillRect(canvas.width - 10 - paddleWidth, rightPaddleY, paddleWidth, paddleHeight); // Computer

      // Draw ball
      ctx.beginPath();
      ctx.arc(ballX + ballSize/2, ballY + ballSize/2, ballSize/2, 0, 2 * Math.PI);
      ctx.fill();

      // Center line
      ctx.setLineDash([8, 8]);
      ctx.beginPath();
      ctx.moveTo(canvas.width/2, 0);
      ctx.lineTo(canvas.width/2, canvas.height);
      ctx.strokeStyle = "#aaa";
      ctx.stroke();
      ctx.setLineDash([]);
    }

    // Update paddles and ball
    function update() {
      // Player control (Arrow keys)
      if (upPressed) leftPaddleY -= paddleSpeed;
      if (downPressed) leftPaddleY += paddleSpeed;

      // Player control (Mouse)
      if (mouseY !== null) {
        // Gradual follow mouse with clamp
        const targetY = mouseY - paddleHeight/2;
        leftPaddleY += Math.sign(targetY - leftPaddleY) * Math.min(Math.abs(targetY - leftPaddleY), 8);
      }

      // Limit paddles to inside canvas
      leftPaddleY = clamp(leftPaddleY, 0, canvas.height - paddleHeight);

      // Computer AI: follow ball, but not perfectly
      if (rightPaddleY + paddleHeight/2 < ballY + ballSize/2 - 8)
        rightPaddleY += paddleSpeed * 0.7;
      else if (rightPaddleY + paddleHeight/2 > ballY + ballSize/2 + 8)
        rightPaddleY -= paddleSpeed * 0.7;
      rightPaddleY = clamp(rightPaddleY, 0, canvas.height - paddleHeight);

      // Move ball
      ballX += ballSpeedX;
      ballY += ballSpeedY;

      // Collisions with top & bottom
      if (ballY <= 0 || ballY + ballSize >= canvas.height) {
        ballSpeedY = -ballSpeedY;
        ballY = clamp(ballY, 0, canvas.height - ballSize);
      }

      // Collisions with paddles (Player)
      if (
        ballX <= 10 + paddleWidth &&
        ballY + ballSize > leftPaddleY &&
        ballY < leftPaddleY + paddleHeight
      ) {
        ballSpeedX = Math.abs(ballSpeedX);
        // Add vertical speed based on where ball hit the paddle
        let deltaY = ballY + ballSize/2 - (leftPaddleY + paddleHeight/2);
        ballSpeedY = deltaY * 0.20;
        ballX = 10 + paddleWidth + 1;
      }

      // Collisions with paddles (Computer)
      if (
        ballX + ballSize >= canvas.width - 10 - paddleWidth &&
        ballY + ballSize > rightPaddleY &&
        ballY < rightPaddleY + paddleHeight
      ) {
        ballSpeedX = -Math.abs(ballSpeedX);
        // Add vertical speed based on where ball hit the paddle
        let deltaY = ballY + ballSize/2 - (rightPaddleY + paddleHeight/2);
        ballSpeedY = deltaY * 0.20;
        ballX = canvas.width - 10 - paddleWidth - ballSize - 1;
      }

      // Score check
      if (ballX < 0) {
        compScore++;
        compScoreEl.textContent = compScore;
        resetBall(-1);
      }
      if (ballX + ballSize > canvas.width) {
        playerScore++;
        playerScoreEl.textContent = playerScore;
        resetBall(1);
      }
    }

    function resetBall(dir) {
      ballX = canvas.width / 2 - ballSize / 2;
      ballY = canvas.height / 2 - ballSize / 2;
      ballSpeedX = 5 * dir;
      // random angle Y
      ballSpeedY = (Math.random() - 0.5) * 6;
    }

    // Animation loop
    function loop() {
      update();
      draw();
      requestAnimationFrame(loop);
    }
    loop();

    // Keyboard controls
    document.addEventListener('keydown', (e) => {
      if(e.key === "ArrowUp") upPressed = true;
      if(e.key === "ArrowDown") downPressed = true;
    });
    document.addEventListener('keyup', (e) => {
      if(e.key === "ArrowUp") upPressed = false;
      if(e.key === "ArrowDown") downPressed = false;
    });

    // Mouse controls
    canvas.addEventListener('mousemove', (e) => {
      const bound = canvas.getBoundingClientRect();
      mouseY = e.clientY - bound.top;
    });
    canvas.addEventListener('mouseleave', () => {
      mouseY = null; // fallback to keyboard only
    });
  </script>
</body>
</html>
