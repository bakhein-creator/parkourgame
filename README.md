<!DOCTYPE html>
<html lang="ko">
<head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <title>위로 올라가는 파쿠르 게임</title>
   <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
   <style>
       body {
           display: flex;
           justify-content: center;
           align-items: center;
           height: 100vh;
           margin: 0;
           background-color: #554130;
           font-family: 'Inter', sans-serif;
           color: #ecf0f1;
           overflow: hidden;
           flex-direction: column;
       }


       #game-container {
           position: relative;
           width: 360px; /* 모바일 크기 */
           height: 640px; /* 모바일 크기 */
           border: 5px solid #453426;
           border-radius: 20px;
           box-shadow: 0 10px 20px rgba(0, 0, 0, 0.5);
           overflow: hidden;
           background-color: #453426;
           display: flex;
           flex-direction: column;
           justify-content: center;
           align-items: center;
       }


       #game-canvas {
           background-color: #453426;
           width: 100%;
           height: 100%;
       }


       .ui-panel {
           position: absolute;
           top: 0;
           width: 100%;
           display: flex;
           justify-content: space-between;
           align-items: center;
           padding: 10px 20px;
           box-sizing: border-box;
           background: linear-gradient(to bottom, rgba(69, 52, 38, 0.8), transparent);
           z-index: 10;
       }


       #score, #high-score {
           font-size: 1.5rem;
           font-weight: bold;
           text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
       }


       #start-screen {
           position: absolute;
           top: 0;
           left: 0;
           width: 100%;
           height: 100%;
           background-color: rgba(69, 52, 38, 0.95);
           display: flex;
           flex-direction: column;
           justify-content: center;
           align-items: center;
           z-index: 20;
           border-radius: 15px;
       }


       #game-over-screen {
           position: absolute;
           top: 0;
           left: 0;
           width: 100%;
           height: 100%;
           background-color: rgba(69, 52, 38, 0.95);
           display: none;
           flex-direction: column;
           justify-content: center;
           align-items: center;
           z-index: 20;
           border-radius: 15px;
       }


       .message {
           font-size: 2rem;
           font-weight: bold;
           margin-bottom: 20px;
           color: #d35400;
           text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
       }


       .score-display {
           font-size: 1.2rem;
           margin-bottom: 10px;
           color: #bdc3c7;
       }


       .button {
           padding: 12px 24px;
           font-size: 1.2rem;
           font-weight: bold;
           color: #ecf0f1;
           background-color: #e67e22;
           border: none;
           border-radius: 10px;
           cursor: pointer;
           transition: transform 0.2s, background-color 0.2s, box-shadow 0.2s;
           box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
           text-transform: uppercase;
       }


       .button:hover {
           background-color: #f39c12;
           transform: translateY(-2px);
           box-shadow: 0 6px 12px rgba(0, 0, 0, 0.4);
       }


       .button:active {
           transform: translateY(0);
           box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
       }


       #controls {
           display: flex;
           justify-content: center;
           gap: 20px;
           margin-top: 20px;
       }


       .control-button {
           width: 60px;
           height: 60px;
           background-color: #554130;
           border: 3px solid #8c6e54;
           border-radius: 50%;
           display: flex;
           justify-content: center;
           align-items: center;
           color: #ecf0f1;
           font-size: 1.5rem;
           cursor: pointer;
           transition: background-color 0.2s, transform 0.2s, box-shadow 0.2s;
           box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
       }


       .control-button:active {
           background-color: #8c6e54;
           transform: scale(0.95);
           box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
       }


       #jump-button {
           background-color: #d35400;
           border-color: #c0392b;
       }
      
       #jump-button:active {
           background-color: #c0392b;
       }


       .instructions {
           text-align: center;
           font-size: 1rem;
           color: #bdc3c7;
           margin-top: 10px;
       }


   </style>
</head>
<body>
   <div id="game-container">
       <div id="game-canvas-container">
           <canvas id="game-canvas"></canvas>
       </div>
       <div class="ui-panel">
           <div id="score">0</div>
           <div id="high-score">최고 점수: 0</div>
       </div>
      
       <div id="start-screen">
           <h1 style="color: #e67e22; text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);">건조한 땅 위로 파쿠르</h1>
           <p class="instructions">
               갈라진 땅을 피해 위로 올라가세요!<br>
               점프, 왼쪽, 오른쪽 버튼으로 캐릭터를 조작하세요.
           </p>
           <button id="start-button" class="button">게임 시작</button>
       </div>


       <div id="game-over-screen">
           <div class="message">게임 오버!</div>
           <div class="score-display">점수: <span id="final-score">0</span></div>
           <div class="score-display">최고 점수: <span id="final-high-score">0</span></div>
           <button id="restart-button" class="button">다시 시작</button>
       </div>
   </div>


   <div id="controls">
       <button id="left-button" class="control-button"><i class="fas fa-arrow-left"></i></button>
       <button id="jump-button" class="control-button"><i class="fas fa-arrow-up"></i></button>
       <button id="right-button" class="control-button"><i class="fas fa-arrow-right"></i></button>
   </div>


   <script>
       document.addEventListener('DOMContentLoaded', () => {
           const canvas = document.getElementById('game-canvas');
           const ctx = canvas.getContext('2d');
           const startScreen = document.getElementById('start-screen');
           const startButton = document.getElementById('start-button');
           const gameOverScreen = document.getElementById('game-over-screen');
           const restartButton = document.getElementById('restart-button');
           const scoreDisplay = document.getElementById('score');
           const highScoreDisplay = document.getElementById('high-score');
           const finalScoreDisplay = document.getElementById('final-score');
           const finalHighScoreDisplay = document.getElementById('final-high-score');
           const leftButton = document.getElementById('left-button');
           const rightButton = document.getElementById('right-button');
           const jumpButton = document.getElementById('jump-button');


           let game;


           function resizeCanvas() {
               const container = document.getElementById('game-container');
               canvas.width = container.clientWidth;
               canvas.height = container.clientHeight;
           }


           window.addEventListener('resize', resizeCanvas);
           resizeCanvas();


           class Game {
               constructor() {
                   this.player = {
                       x: canvas.width / 2,
                       y: canvas.height - 50,
                       width: 30,
                       height: 30,
                       velocityY: 0,
                       isJumping: false,
                       speedX: 0,
                       color: '#f1c40f'
                   };
                   this.gravity = 0.5;
                   this.jumpStrength = -12;
                   this.platforms = [];
                   this.coins = [];
                   this.waterDrops = []; // 가뭄 테마를 위한 물방울 배열 추가
                   this.platformSpeed = 2;
                   this.score = 0;
                   this.highScore = localStorage.getItem('parkourHighScore') || 0;
                   this.isGameOver = false;
                   this.keys = {};
                   this.touchMoveLeft = false;
                   this.touchMoveRight = false;
                   this.touchJump = false;
               }


               init() {
                   this.resetGame();
                   this.addEventListeners();
                   this.render();
                   highScoreDisplay.textContent = `최고 점수: ${this.highScore}`;
               }


               resetGame() {
                   this.player.x = canvas.width / 2;
                   this.player.y = canvas.height - 50;
                   this.player.velocityY = 0;
                   this.player.isJumping = false;
                   this.player.speedX = 0;
                   this.platforms = [];
                   this.coins = [];
                   this.waterDrops = [];
                   this.score = 0;
                   this.isGameOver = false;
                   this.keys = {};
                   this.touchMoveLeft = false;
                   this.touchMoveRight = false;
                   this.touchJump = false;
                   scoreDisplay.textContent = '0';
                   gameOverScreen.style.display = 'none';
                   startScreen.style.display = 'none';
                  
                   // 초기 플랫폼 생성
                   this.platforms.push({ x: canvas.width / 2 - 50, y: canvas.height - 30, width: 100, height: 20, isMovable: false, isBreakable: false, isJumping: false });
                   for (let i = 0; i < 15; i++) {
                       this.spawnPlatform();
                   }
               }
              
               addEventListeners() {
                   window.addEventListener('keydown', (e) => this.handleKeyDown(e));
                   window.addEventListener('keyup', (e) => this.handleKeyUp(e));
                  
                   leftButton.addEventListener('touchstart', (e) => { e.preventDefault(); this.touchMoveLeft = true; });
                   leftButton.addEventListener('touchend', (e) => { e.preventDefault(); this.touchMoveLeft = false; });
                   rightButton.addEventListener('touchstart', (e) => { e.preventDefault(); this.touchMoveRight = true; });
                   rightButton.addEventListener('touchend', (e) => { e.preventDefault(); this.touchMoveRight = false; });
                   jumpButton.addEventListener('touchstart', (e) => { e.preventDefault(); this.touchJump = true; });
                   jumpButton.addEventListener('touchend', (e) => { e.preventDefault(); this.touchJump = false; });


                   startButton.addEventListener('click', () => {
                       this.init();
                   });
                   restartButton.addEventListener('click', () => {
                       this.init();
                   });
               }
              
               handleKeyDown(e) {
                   this.keys[e.key] = true;
               }
              
               handleKeyUp(e) {
                   this.keys[e.key] = false;
               }


               update() {
                   if (this.isGameOver) return;
                  
                   // 키보드 입력 처리
                   this.player.speedX = 0;
                   if (this.keys['ArrowLeft'] || this.keys['a']) {
                       this.player.speedX = -5;
                   }
                   if (this.keys['ArrowRight'] || this.keys['d']) {
                       this.player.speedX = 5;
                   }
                   if ((this.keys['ArrowUp'] || this.keys['w'] || this.keys[' ']) && !this.player.isJumping) {
                       this.player.velocityY = this.jumpStrength;
                       this.player.isJumping = true;
                   }
                  
                   // 터치 입력 처리
                   if (this.touchMoveLeft) {
                       this.player.speedX = -5;
                   }
                   if (this.touchMoveRight) {
                       this.player.speedX = 5;
                   }
                   if (this.touchJump && !this.player.isJumping) {
                       this.player.velocityY = this.jumpStrength;
                       this.player.isJumping = true;
                   }
                  
                   this.player.x += this.player.speedX;
                   this.player.velocityY += this.gravity;
                   this.player.y += this.player.velocityY;
                  
                   // 플레이어 화면 밖으로 나가지 않게 하기
                   if (this.player.x < 0) this.player.x = 0;
                   if (this.player.x + this.player.width > canvas.width) this.player.x = canvas.width - this.player.width;


                   // 플랫폼 이동
                   this.platforms.forEach(platform => {
                       if (platform.isMovable) {
                           platform.x += platform.speed;
                           if (platform.x <= 0 || platform.x + platform.width >= canvas.width) {
                               platform.speed *= -1;
                           }
                       }
                   });


                   // 플레이어-플랫폼 충돌 감지
                   this.player.isJumping = true;
                   this.platforms.forEach(platform => {
                       if (this.player.y + this.player.height >= platform.y &&
                           this.player.y + this.player.height <= platform.y + platform.height &&
                           this.player.x + this.player.width > platform.x &&
                           this.player.x < platform.x + platform.width &&
                           this.player.velocityY >= 0) {
                              
                               if (platform.isBreakable) {
                                   platform.shouldRemove = true; // 부서지는 플랫폼 제거
                               } else {
                                   this.player.isJumping = false;
                                   this.player.velocityY = 0;
                                   this.player.y = platform.y - this.player.height;
                               }
                       }
                   });
                  
                   // 플레이어-코인 충돌 감지
                   this.coins.forEach(coin => {
                       if (this.player.x < coin.x + coin.radius &&
                           this.player.x + this.player.width > coin.x - coin.radius &&
                           this.player.y < coin.y + coin.radius &&
                           this.player.y + this.player.height > coin.y - coin.radius) {
                          
                           coin.shouldRemove = true;
                           this.score += 10;
                           scoreDisplay.textContent = this.score;
                       }
                   });


                   // 플레이어-물방울 충돌 감지
                   this.waterDrops.forEach(waterDrop => {
                       if (this.player.x < waterDrop.x + waterDrop.radius &&
                           this.player.x + this.player.width > waterDrop.x - waterDrop.radius &&
                           this.player.y < waterDrop.y + waterDrop.radius &&
                           this.player.y + this.player.height > waterDrop.y - waterDrop.radius) {
                          
                           waterDrop.shouldRemove = true;
                           this.score += 20; // 물방울은 코인보다 점수 UP!
                           scoreDisplay.textContent = this.score;
                       }
                   });


                   this.platforms = this.platforms.filter(platform => !platform.shouldRemove);
                   this.coins = this.coins.filter(coin => !coin.shouldRemove);
                   this.waterDrops = this.waterDrops.filter(waterDrop => !waterDrop.shouldRemove); // 물방울 제거


                   // 화면 스크롤
                   if (this.player.y < canvas.height * 0.4) {
                       const scrollSpeed = canvas.height * 0.4 - this.player.y;
                       this.player.y = canvas.height * 0.4;
                       this.platforms.forEach(platform => platform.y += scrollSpeed);
                       this.coins.forEach(coin => coin.y += scrollSpeed);
                       this.waterDrops.forEach(waterDrop => waterDrop.y += scrollSpeed);
                      
                       this.score = Math.floor(this.score + scrollSpeed / 10);
                       scoreDisplay.textContent = this.score;


                       // 새 플랫폼 생성
                       const lastPlatform = this.platforms[this.platforms.length - 1];
                       if (lastPlatform.y > 0) {
                           this.spawnPlatform();
                       }
                   }


                   // 플랫폼 및 아이템 화면 밖으로 나가면 제거
                   this.platforms = this.platforms.filter(platform => platform.y < canvas.height);
                   this.coins = this.coins.filter(coin => coin.y < canvas.height);
                   this.waterDrops = this.waterDrops.filter(waterDrop => waterDrop.y < canvas.height);
                  
                   // 게임 오버 조건
                   if (this.player.y > canvas.height) {
                       this.endGame();
                   }
               }
              
               spawnPlatform() {
                   const lastY = this.platforms[this.platforms.length - 1].y;
                   const platformY = lastY - (Math.random() * 80 + 50); // 플랫폼 간 거리 조절
                   const platformX = Math.random() * (canvas.width - 100);
                   const isMovable = Math.random() < 0.2; // 20% 확률로 움직이는 플랫폼
                   const isBreakable = Math.random() < 0.1; // 10% 확률로 부서지는 플랫폼
                  
                   this.platforms.push({
                       x: platformX,
                       y: platformY,
                       width: 100,
                       height: 20,
                       isMovable: isMovable,
                       isBreakable: isBreakable,
                       speed: isMovable ? (Math.random() > 0.5 ? this.platformSpeed : -this.platformSpeed) : 0,
                   });
                  
                   // 50% 확률로 코인 생성
                   if (Math.random() < 0.5) {
                       this.coins.push({
                           x: platformX + 50,
                           y: platformY - 20,
                           radius: 8
                       });
                   }


                   // 30% 확률로 물방울 생성
                   if (Math.random() < 0.3) {
                       this.waterDrops.push({
                           x: platformX + 50,
                           y: platformY - 35,
                           radius: 12
                       });
                   }
               }
              
               draw() {
                   ctx.clearRect(0, 0, canvas.width, canvas.height);
                  
                   // 플레이어 그리기
                   ctx.fillStyle = this.player.color;
                   ctx.beginPath();
                   ctx.arc(this.player.x + this.player.width / 2, this.player.y + this.player.height / 2, this.player.width / 2, 0, Math.PI * 2);
                   ctx.fill();
                  
                   // 플랫폼 그리기
                   this.platforms.forEach(platform => {
                       ctx.fillStyle = platform.isBreakable ? '#a64d00' : (platform.isMovable ? '#7a5a49' : '#b08a6b');
                       ctx.fillRect(platform.x, platform.y, platform.width, platform.height);
                      
                       // 플랫폼 종류에 따라 아이콘 추가
                       if (platform.isBreakable) {
                           ctx.fillStyle = 'rgba(255, 255, 255, 0.5)';
                           ctx.font = '20px FontAwesome';
                           ctx.textAlign = 'center';
                           ctx.textBaseline = 'middle';
                           ctx.fillText('\uf00d', platform.x + platform.width / 2, platform.y + platform.height / 2);
                       }
                       if (platform.isMovable) {
                           ctx.fillStyle = 'rgba(255, 255, 255, 0.5)';
                           ctx.font = '20px FontAwesome';
                           ctx.textAlign = 'center';
                           ctx.textBaseline = 'middle';
                           ctx.fillText('\uf060', platform.x + platform.width / 2 - 10, platform.y + platform.height / 2);
                           ctx.fillText('\uf061', platform.x + platform.width / 2 + 10, platform.y + platform.height / 2);
                       }
                   });
                  
                   // 코인 그리기
                   this.coins.forEach(coin => {
                       ctx.fillStyle = '#f39c12';
                       ctx.beginPath();
                       ctx.arc(coin.x, coin.y, coin.radius, 0, Math.PI * 2);
                       ctx.fill();
                   });


                   // 물방울 그리기
                   this.waterDrops.forEach(waterDrop => {
                       ctx.fillStyle = '#3498db';
                       ctx.font = `${waterDrop.radius * 2}px FontAwesome`;
                       ctx.textAlign = 'center';
                       ctx.textBaseline = 'middle';
                       ctx.fillText('\uf043', waterDrop.x, waterDrop.y);
                   });
               }


               endGame() {
                   this.isGameOver = true;
                  
                   if (this.score > this.highScore) {
                       this.highScore = this.score;
                       localStorage.setItem('parkourHighScore', this.highScore);
                   }
                  
                   finalScoreDisplay.textContent = this.score;
                   finalHighScoreDisplay.textContent = this.highScore;
                   highScoreDisplay.textContent = `최고 점수: ${this.highScore}`;
                   gameOverScreen.style.display = 'flex';
               }
              
               render() {
                   if (this.isGameOver) return;
                  
                   this.update();
                   this.draw();
                   requestAnimationFrame(() => this.render());
               }
           }
          
           game = new Game();
           startButton.addEventListener('click', () => {
               game.init();
           });
           restartButton.addEventListener('click', () => {
               game.init();
           });
       });
   </script>
</body>
</html>



