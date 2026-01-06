<!doctype html>
<html lang="ms">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Suku Kata Feeding Frenzy</title>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="/_sdk/data_sdk.js"></script>
  <style>
    body {
      box-sizing: border-box;
    }
    
    html, body {
      margin: 0;
      padding: 0;
      height: 100%;
      width: 100%;
      overflow: hidden;
      font-family: 'Bangers', 'Comic Sans MS', cursive, sans-serif;
    }
    
    .game-wrapper {
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
    }
    
    .game-header {
      padding: 1.5rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
      z-index: 10;
    }
    
    .game-title {
      font-size: 2.5rem;
      font-weight: bold;
      margin: 0;
      text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
    }
    
    .score-panel {
      display: flex;
      gap: 2rem;
      font-size: 1.5rem;
      font-weight: bold;
    }
    
    .score-item {
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }
    
    .game-canvas {
      flex: 1;
      position: relative;
      overflow: hidden;
    }
    
    .start-overlay, .gameover-overlay {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2rem;
      z-index: 100;
      backdrop-filter: blur(5px);
    }
    
    .overlay-title {
      font-size: 4rem;
      font-weight: bold;
      text-shadow: 4px 4px 8px rgba(0,0,0,0.4);
      animation: pulse 2s ease-in-out infinite;
    }
    
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.05); }
    }
    
    .instruction-box {
      max-width: 600px;
      padding: 2rem;
      border-radius: 20px;
      font-size: 1.3rem;
      text-align: center;
      line-height: 1.8;
      box-shadow: 0 8px 20px rgba(0,0,0,0.3);
    }
    
    .name-input {
      padding: 1rem 2rem;
      font-size: 1.5rem;
      border: 4px solid;
      border-radius: 15px;
      font-family: inherit;
      font-weight: bold;
      text-align: center;
      outline: none;
      transition: all 0.3s;
    }
    
    .name-input:focus {
      transform: scale(1.05);
      box-shadow: 0 0 20px rgba(255,255,255,0.5);
    }
    
    .play-button, .replay-button {
      padding: 1.2rem 3rem;
      font-size: 2rem;
      font-weight: bold;
      border: none;
      border-radius: 20px;
      cursor: pointer;
      font-family: inherit;
      transition: all 0.3s;
      box-shadow: 0 6px 15px rgba(0,0,0,0.3);
    }
    
    .play-button:hover, .replay-button:hover {
      transform: scale(1.1) rotate(-2deg);
    }
    
    .play-button:disabled {
      opacity: 0.5;
      cursor: not-allowed;
      transform: none;
    }
    
    .player-fish {
      position: absolute;
      font-size: 4rem;
      cursor: pointer;
      user-select: none;
      transition: transform 0.05s;
      z-index: 50;
      filter: drop-shadow(3px 3px 6px rgba(0,0,0,0.4));
    }
    
    .bubble {
      position: absolute;
      padding: 0.8rem 1.5rem;
      border-radius: 25px;
      font-weight: bold;
      font-size: 1.8rem;
      cursor: pointer;
      user-select: none;
      box-shadow: 0 4px 12px rgba(0,0,0,0.3);
      border: 3px solid rgba(255,255,255,0.5);
      transition: transform 0.2s;
    }
    
    .bubble:hover {
      transform: scale(1.15);
    }
    
    .feedback-splash {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%) scale(0);
      font-size: 5rem;
      font-weight: bold;
      text-shadow: 4px 4px 8px rgba(0,0,0,0.5);
      z-index: 200;
      pointer-events: none;
      animation: splashAnimation 0.8s ease-out;
    }
    
    @keyframes splashAnimation {
      0% { transform: translate(-50%, -50%) scale(0) rotate(-10deg); opacity: 0; }
      50% { transform: translate(-50%, -50%) scale(1.3) rotate(5deg); opacity: 1; }
      100% { transform: translate(-50%, -50%) scale(0) rotate(10deg); opacity: 0; }
    }
    
    .score-float {
      position: absolute;
      font-size: 2.5rem;
      font-weight: bold;
      pointer-events: none;
      z-index: 150;
      text-shadow: 2px 2px 4px rgba(0,0,0,0.6);
      animation: floatUp 1.2s ease-out forwards;
    }
    
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity: 1; }
      100% { transform: translateY(-120px) scale(1.8); opacity: 0; }
    }
    
    .level-banner {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%) scale(0);
      background: linear-gradient(135deg, #FFD700, #FF6B00);
      color: #FFFFFF;
      padding: 2.5rem 5rem;
      border-radius: 30px;
      font-size: 4rem;
      font-weight: bold;
      text-shadow: 3px 3px 6px rgba(0,0,0,0.6);
      box-shadow: 0 15px 40px rgba(0,0,0,0.5);
      z-index: 200;
      pointer-events: none;
      border: 5px solid #FFFFFF;
      animation: bannerBounce 1.2s ease-out;
    }
    
    @keyframes bannerBounce {
      0% { transform: translate(-50%, -50%) scale(0) rotate(-15deg); }
      50% { transform: translate(-50%, -50%) scale(1.3) rotate(5deg); }
      70% { transform: translate(-50%, -50%) scale(0.95) rotate(-3deg); }
      100% { transform: translate(-50%, -50%) scale(0) rotate(0deg); }
    }
    
    .leaderboard-box {
      max-width: 550px;
      width: 90%;
      max-height: 350px;
      overflow-y: auto;
      border-radius: 20px;
      padding: 2rem;
      box-shadow: 0 10px 30px rgba(0,0,0,0.4);
    }
    
    .leaderboard-title {
      font-size: 2.5rem;
      font-weight: bold;
      margin-bottom: 1.5rem;
      text-align: center;
    }
    
    .leaderboard-row {
      display: flex;
      justify-content: space-between;
      padding: 0.8rem 1rem;
      margin-bottom: 0.8rem;
      border-radius: 12px;
      font-size: 1.3rem;
      font-weight: bold;
    }
    
    .final-score-display {
      font-size: 2.5rem;
      font-weight: bold;
      margin: 1rem 0;
    }
    
    .hidden {
      display: none !important;
    }
    
    .loading-text {
      font-size: 1.2rem;
      opacity: 0.8;
      margin-top: 1rem;
    }
    
    @media (max-width: 768px) {
      .game-title {
        font-size: 1.8rem;
      }
      
      .score-panel {
        font-size: 1.2rem;
        gap: 1rem;
      }
      
      .overlay-title {
        font-size: 2.5rem;
      }
      
      .instruction-box {
        font-size: 1.1rem;
        padding: 1.5rem;
      }
      
      .player-fish {
        font-size: 3rem;
      }
      
      .bubble {
        font-size: 1.4rem;
        padding: 0.6rem 1.2rem;
      }
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="https://cdn.tailwindcss.com" type="text/javascript"></script>
 </head>
 <body>
  <div class="game-wrapper">
   <header class="game-header" id="gameHeader">
    <h1 class="game-title" id="gameTitle">🐟 Suku Kata Frenzy 🐟</h1>
    <div class="score-panel">
     <div class="score-item"><span>🏆</span> <span id="scoreDisplay">0</span>
     </div>
     <div class="score-item"><span>📊</span> <span>Level <span id="levelDisplay">1</span></span>
     </div>
    </div>
   </header>
   <main class="game-canvas" id="gameCanvas"><!-- Start Overlay -->
    <div class="start-overlay" id="startOverlay">
     <div class="overlay-title">
      🐠 SUKU KATA FRENZY 🐠
     </div>
     <div class="instruction-box" id="instructionBox"><strong>🎯 CARA BERMAIN:</strong><br>
       Klik suku kata <strong>TERTUTUP</strong> sahaja! (kan, ban, lam, kat, mat, dll)<br>
       ❌ Jangan klik suku kata TERBUKA (ka, ba, la, ki, bu, dll)<br>
       🐟 Gerakkan ikan dengan tetikus atau jari anda<br>
       🏆 Kumpul 100 mata untuk naik level!
     </div><input type="text" class="name-input" id="nameInput" placeholder="📝 Masukkan nama anda" maxlength="20"> <button class="play-button" id="playButton">🎮 MULA BERMAIN</button>
    </div><!-- Game Over Overlay -->
    <div class="gameover-overlay hidden" id="gameoverOverlay">
     <div class="overlay-title">
      🏁 TAMAT!
     </div>
     <div class="final-score-display">
      Skor Akhir: <span id="finalScoreDisplay">0</span>
     </div>
     <div class="loading-text hidden" id="loadingText">
      💾 Menyimpan skor...
     </div>
     <div class="leaderboard-box" id="leaderboardBox">
      <div class="leaderboard-title">
       🏆 PAPAN PENDAHULU 🏆
      </div>
      <div id="leaderboardList"></div>
     </div><button class="replay-button" id="replayButton">🔄 MAIN LAGI</button>
    </div><!-- Player Fish -->
    <div class="player-fish hidden" id="playerFish">
     🐟
    </div>
   </main>
  </div>
  <script>
    const defaultConfig = {
      game_title: "🐟 Suku Kata Frenzy 🐟",
      instruction_text: "Klik suku kata TERTUTUP sahaja! (kan, ban, lam, kat, mat, dll). Jangan klik suku kata TERBUKA (ka, ba, la, ki, bu, dll). Gerakkan ikan dengan tetikus atau jari anda. Kumpul 100 mata untuk naik level!",
      background_color: "#1E88E5",
      header_color: "#FF6F00",
      text_color: "#FFFFFF",
      button_color: "#4CAF50",
      bubble_color: "#FFD54F"
    };

    // Suku kata data
    const closedSyllables = [
      "kan", "ban", "tan", "dan", "pan", "man", "san", "jan", "ran", "lan",
      "kat", "bat", "lat", "mat", "rat", "sat", "pat", "tat", "dat", "jat",
      "kap", "lap", "tap", "sap", "pap", "rap", "map", "cap",
      "kam", "lam", "ram", "sam", "tam", "dam", "jam", "pam",
      "kin", "bin", "tin", "din", "pin", "min", "sin", "jin",
      "kun", "bun", "tun", "dun", "pun", "mun", "sun", "jun",
      "kil", "bil", "til", "mil", "sil", "pil"
    ];

    const openSyllables = [
      "ka", "ba", "ta", "da", "pa", "ma", "sa", "ja", "ra", "la",
      "ki", "bi", "ti", "di", "pi", "mi", "si", "ji", "ri", "li",
      "ku", "bu", "tu", "du", "pu", "mu", "su", "ju", "ru", "lu",
      "ke", "be", "te", "de", "pe", "me", "se", "je", "re", "le"
    ];

    const correctMessages = [
      "🎉 BAGUS!", "⭐ HEBAT!", "💫 SYABAS!", "✨ TERBAIK!", 
      "🌟 CEMERLANG!", "👏 PANDAI!", "🎊 MANTAP!", "💪 TERUSKAN!",
      "🔥 POWER!", "🎯 TEPAT!"
    ];

    const wrongMessages = [
      "❌ SALAH!", "😢 CUBA LAGI!", "💔 OH TIDAK!", "⚠️ TIDAK BETUL!"
    ];

    // Game state
    let gameActive = false;
    let score = 0;
    let level = 1;
    let playerName = "";
    let fishX = 50;
    let fishY = 50;
    let bubbles = [];
    let gameLoopId = null;
    let spawnIntervalId = null;
    let allScores = [];

    // Data SDK handler
    const dataHandler = {
      onDataChanged(data) {
        allScores = data.sort((a, b) => b.score - a.score);
        renderLeaderboard();
      }
    };

    // Initialize Data SDK
    async function initializeDataSdk() {
      if (window.dataSdk) {
        const result = await window.dataSdk.init(dataHandler);
        if (!result.isOk) {
          console.error("Data SDK initialization failed");
        }
      }
    }

    // Render leaderboard
    function renderLeaderboard() {
      const listEl = document.getElementById('leaderboardList');
      
      if (allScores.length === 0) {
        listEl.innerHTML = '<div style="text-align: center; opacity: 0.7; padding: 1rem;">Tiada rekod lagi</div>';
        return;
      }
      
      const top10 = allScores.slice(0, 10);
      listEl.innerHTML = top10.map((entry, idx) => {
        const bgColor = idx === 0 ? 'rgba(255, 215, 0, 0.4)' : 
                       idx === 1 ? 'rgba(192, 192, 192, 0.4)' : 
                       idx === 2 ? 'rgba(205, 127, 50, 0.4)' : 'rgba(255, 255, 255, 0.2)';
        const icon = idx === 0 ? '🥇' : idx === 1 ? '🥈' : idx === 2 ? '🥉' : `${idx + 1}.`;
        return `
          <div class="leaderboard-row" style="background: ${bgColor};">
            <span>${icon} ${entry.player_name}</span>
            <span>${entry.score} (Lvl ${entry.level})</span>
          </div>
        `;
      }).join('');
    }

    // Save score to Data SDK
    async function saveScore() {
      if (allScores.length >= 999) {
        showInlineMessage("Had maksimum 999 rekod telah dicapai!");
        return;
      }

      const loadingEl = document.getElementById('loadingText');
      loadingEl.classList.remove('hidden');

      const result = await window.dataSdk.create({
        player_name: playerName,
        score: score,
        level: level,
        timestamp: new Date().toISOString()
      });

      loadingEl.classList.add('hidden');

      if (!result.isOk) {
        showInlineMessage("Ralat menyimpan skor. Sila cuba lagi.");
      }
    }

    // Show inline message
    function showInlineMessage(message) {
      const msgDiv = document.createElement('div');
      msgDiv.style.cssText = 'position: fixed; top: 20px; left: 50%; transform: translateX(-50%); background: rgba(0,0,0,0.9); color: white; padding: 1rem 2rem; border-radius: 10px; z-index: 1000; font-size: 1.2rem;';
      msgDiv.textContent = message;
      document.body.appendChild(msgDiv);
      setTimeout(() => msgDiv.remove(), 3000);
    }

    // Show feedback splash
    function showFeedback(message, color) {
      const splash = document.createElement('div');
      splash.className = 'feedback-splash';
      splash.textContent = message;
      splash.style.color = color;
      document.body.appendChild(splash);
      setTimeout(() => splash.remove(), 800);
    }

    // Show floating score
    function showFloatingScore(x, y, points) {
      const floatEl = document.createElement('div');
      floatEl.className = 'score-float';
      floatEl.textContent = '+' + points;
      floatEl.style.left = x + 'px';
      floatEl.style.top = y + 'px';
      floatEl.style.color = '#FFD700';
      document.getElementById('gameCanvas').appendChild(floatEl);
      setTimeout(() => floatEl.remove(), 1200);
    }

    // Show level up banner
    function showLevelBanner(lvl) {
      const banner = document.createElement('div');
      banner.className = 'level-banner';
      banner.textContent = `🎊 LEVEL ${lvl}! 🎊`;
      document.body.appendChild(banner);
      setTimeout(() => banner.remove(), 1200);
    }

    // Start game
    function startGame() {
      const nameVal = document.getElementById('nameInput').value.trim();
      if (!nameVal) {
        showInlineMessage("Sila masukkan nama anda!");
        return;
      }

      playerName = nameVal;
      score = 0;
      level = 1;
      bubbles = [];
      gameActive = true;

      document.getElementById('startOverlay').classList.add('hidden');
      document.getElementById('gameoverOverlay').classList.add('hidden');
      document.getElementById('playerFish').classList.remove('hidden');

      updateScoreDisplay();
      updateLevelDisplay();

      const canvas = document.getElementById('gameCanvas');
      fishX = canvas.offsetWidth / 2;
      fishY = canvas.offsetHeight / 2;
      updateFishPosition();

      startGameLoop();
    }

    // Start game loop
    function startGameLoop() {
      gameLoopId = setInterval(gameLoop, 30);
      spawnBubble();
      spawnIntervalId = setInterval(spawnBubble, Math.max(1500 / level, 800));
    }

    // Game loop
    function gameLoop() {
      const canvas = document.getElementById('gameCanvas');
      const canvasHeight = canvas.offsetHeight;

      bubbles.forEach((bubble, idx) => {
        bubble.y += bubble.speed;

        if (bubble.y > canvasHeight + 50) {
          bubble.element.remove();
          bubbles.splice(idx, 1);
        } else {
          bubble.element.style.top = bubble.y + 'px';
        }
      });
    }

    // Spawn bubble
    function spawnBubble() {
      if (!gameActive) return;

      const canvas = document.getElementById('gameCanvas');
      const isClosed = Math.random() < 0.5;
      const syllable = isClosed ? 
        closedSyllables[Math.floor(Math.random() * closedSyllables.length)] :
        openSyllables[Math.floor(Math.random() * openSyllables.length)];

      const bubbleEl = document.createElement('div');
      bubbleEl.className = 'bubble';
      bubbleEl.textContent = syllable;
      
      const xPos = Math.random() * (canvas.offsetWidth - 120) + 20;
      bubbleEl.style.left = xPos + 'px';
      bubbleEl.style.top = '-60px';

      const bubbleData = {
        element: bubbleEl,
        syllable: syllable,
        isClosed: isClosed,
        x: xPos,
        y: -60,
        speed: 1.5 + (level * 0.4)
      };

      bubbleEl.addEventListener('click', () => handleBubbleClick(bubbleData));

      canvas.appendChild(bubbleEl);
      bubbles.push(bubbleData);
    }

    // Handle bubble click
    function handleBubbleClick(bubble) {
      if (!gameActive) return;

      const clickX = bubble.x + 60;
      const clickY = bubble.y + 30;

      bubble.element.remove();
      const idx = bubbles.indexOf(bubble);
      if (idx > -1) bubbles.splice(idx, 1);

      if (bubble.isClosed) {
        // Correct answer
        const points = 10 * level;
        score += points;
        updateScoreDisplay();

        const msg = correctMessages[Math.floor(Math.random() * correctMessages.length)];
        showFeedback(msg, '#00FF00');
        showFloatingScore(clickX, clickY, points);

        // Level up check
        if (score >= level * 100) {
          level++;
          updateLevelDisplay();
          showLevelBanner(level);
          
          clearInterval(spawnIntervalId);
          spawnIntervalId = setInterval(spawnBubble, Math.max(1500 / level, 800));
        }
      } else {
        // Wrong answer - game over
        const msg = wrongMessages[Math.floor(Math.random() * wrongMessages.length)];
        showFeedback(msg, '#FF0000');
        endGame();
      }
    }

    // End game
    function endGame() {
      gameActive = false;
      clearInterval(gameLoopId);
      clearInterval(spawnIntervalId);

      bubbles.forEach(b => b.element.remove());
      bubbles = [];

      document.getElementById('playerFish').classList.add('hidden');
      document.getElementById('finalScoreDisplay').textContent = score;
      document.getElementById('gameoverOverlay').classList.remove('hidden');

      if (window.dataSdk) {
        saveScore();
      }
    }

    // Restart game
    function restartGame() {
      document.getElementById('gameoverOverlay').classList.add('hidden');
      document.getElementById('startOverlay').classList.remove('hidden');
      document.getElementById('nameInput').value = playerName;
    }

    // Update displays
    function updateScoreDisplay() {
      document.getElementById('scoreDisplay').textContent = score;
    }

    function updateLevelDisplay() {
      document.getElementById('levelDisplay').textContent = level;
    }

    function updateFishPosition() {
      const fishEl = document.getElementById('playerFish');
      fishEl.style.left = fishX + 'px';
      fishEl.style.top = fishY + 'px';
    }

    // Mouse/touch movement
    document.getElementById('gameCanvas').addEventListener('mousemove', (e) => {
      if (!gameActive) return;
      const canvas = document.getElementById('gameCanvas');
      const rect = canvas.getBoundingClientRect();
      fishX = e.clientX - rect.left - 30;
      fishY = e.clientY - rect.top - 30;
      updateFishPosition();
    });

    document.getElementById('gameCanvas').addEventListener('touchmove', (e) => {
      if (!gameActive) return;
      e.preventDefault();
      const canvas = document.getElementById('gameCanvas');
      const rect = canvas.getBoundingClientRect();
      const touch = e.touches[0];
      fishX = touch.clientX - rect.left - 30;
      fishY = touch.clientY - rect.top - 30;
      updateFishPosition();
    });

    // Button events
    document.getElementById('playButton').addEventListener('click', startGame);
    document.getElementById('replayButton').addEventListener('click', restartGame);

    document.getElementById('nameInput').addEventListener('keypress', (e) => {
      if (e.key === 'Enter') startGame();
    });

    // Element SDK
    async function onConfigChange(config) {
      const title = config.game_title || defaultConfig.game_title;
      const instruction = config.instruction_text || defaultConfig.instruction_text;
      const bgColor = config.background_color || defaultConfig.background_color;
      const headerColor = config.header_color || defaultConfig.header_color;
      const textColor = config.text_color || defaultConfig.text_color;
      const buttonColor = config.button_color || defaultConfig.button_color;
      const bubbleColor = config.bubble_color || defaultConfig.bubble_color;

      document.getElementById('gameTitle').textContent = title;
      document.getElementById('instructionBox').innerHTML = instruction.replace(/\n/g, '<br>');

      document.getElementById('gameCanvas').style.background = bgColor;
      document.getElementById('gameHeader').style.background = headerColor;
      document.getElementById('gameHeader').style.color = textColor;

      const overlays = document.querySelectorAll('.start-overlay, .gameover-overlay');
      overlays.forEach(overlay => {
        overlay.style.background = `linear-gradient(135deg, ${bgColor}f0, ${headerColor}f0)`;
        overlay.style.color = textColor;
      });

      const buttons = document.querySelectorAll('.play-button, .replay-button');
      buttons.forEach(btn => {
        btn.style.background = buttonColor;
        btn.style.color = textColor;
      });

      document.querySelector('.name-input').style.borderColor = buttonColor;
      document.querySelector('.instruction-box').style.background = 'rgba(255, 255, 255, 0.95)';
      document.querySelector('.instruction-box').style.color = '#333333';
      document.querySelector('.leaderboard-box').style.background = 'rgba(255, 255, 255, 0.95)';
      document.querySelector('.leaderboard-box').style.color = '#333333';

      const bubbleEls = document.querySelectorAll('.bubble');
      bubbleEls.forEach(bubble => {
        bubble.style.background = bubbleColor;
        bubble.style.color = '#333333';
      });
    }

    function mapToCapabilities(config) {
      return {
        recolorables: [
          {
            get: () => config.background_color || defaultConfig.background_color,
            set: (value) => {
              config.background_color = value;
              window.elementSdk.setConfig({ background_color: value });
            }
          },
          {
            get: () => config.header_color || defaultConfig.header_color,
            set: (value) => {
              config.header_color = value;
              window.elementSdk.setConfig({ header_color: value });
            }
          },
          {
            get: () => config.text_color || defaultConfig.text_color,
            set: (value) => {
              config.text_color = value;
              window.elementSdk.setConfig({ text_color: value });
            }
          },
          {
            get: () => config.button_color || defaultConfig.button_color,
            set: (value) => {
              config.button_color = value;
              window.elementSdk.setConfig({ button_color: value });
            }
          },
          {
            get: () => config.bubble_color || defaultConfig.bubble_color,
            set: (value) => {
              config.bubble_color = value;
              window.elementSdk.setConfig({ bubble_color: value });
            }
          }
        ],
        borderables: [],
        fontEditable: undefined,
        fontSizeable: undefined
      };
    }

    function mapToEditPanelValues(config) {
      return new Map([
        ["game_title", config.game_title || defaultConfig.game_title],
        ["instruction_text", config.instruction_text || defaultConfig.instruction_text]
      ]);
    }

    // Initialize
    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities,
        mapToEditPanelValues
      });
    }

    initializeDataSdk();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9b9b740352a38117',t:'MTc2NzcwNTAwMS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>