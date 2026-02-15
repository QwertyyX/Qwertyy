[index.html](https://github.com/user-attachments/files/25322467/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flood Puzzle</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .tile { transition: background-color 0.2s ease-in-out; }
        .win-animate { animation: bounce 0.5s infinite; }
        @keyframes bounce {
            0%, 100% { transform: translateY(-5%); }
            50% { transform: translateY(0); }
        }
    </style>
</head>
<body class="min-h-screen bg-slate-900 text-slate-100 flex flex-col items-center p-4 font-sans">

    <h1 class="text-4xl font-black mb-4 bg-clip-text text-transparent bg-gradient-to-r from-cyan-400 to-fuchsia-500">
        FLOOD FILL
    </h1>

    <div class="grid grid-cols-3 gap-4 mb-6 w-full max-w-md bg-slate-800 p-4 rounded-3xl shadow-xl border border-slate-700 text-center">
        <div>
            <p class="text-xs uppercase text-slate-400">Moves</p>
            <p id="moves" class="text-xl font-bold text-cyan-400">0</p>
        </div>
        <div>
            <p class="text-xs uppercase text-slate-400">Time</p>
            <p id="time" class="text-xl font-bold text-fuchsia-400">0s</p>
        </div>
        <div>
            <p class="text-xs uppercase text-slate-400">Best</p>
            <p id="bestScore" class="text-xl font-bold text-yellow-400">-</p>
        </div>
    </div>

    <div class="flex gap-2 mb-6 flex-wrap justify-center">
        <select id="difficulty" class="bg-slate-700 p-2 rounded-xl border border-slate-600 outline-none">
            <option value="8">Easy (8x8)</option>
            <option value="12" selected>Medium (12x12)</option>
            <option value="16">Hard (16x16)</option>
        </select>
        <button id="moveLimitBtn" class="px-4 py-2 bg-indigo-600 hover:bg-indigo-500 rounded-xl transition shadow-lg font-bold">Limit: OFF</button>
        <button id="restartBtn" class="px-4 py-2 bg-rose-600 hover:bg-rose-500 rounded-xl transition shadow-lg font-bold">Restart</button>
    </div>

    <div class="relative">
        <div id="board" class="grid gap-1 p-2 bg-slate-800 rounded-xl shadow-2xl border-4 border-slate-700"></div>
        
        <div id="overlay" class="hidden absolute inset-0 bg-slate-900/80 backdrop-blur-sm rounded-lg flex flex-col items-center justify-center text-center p-4">
            <h2 id="overlayTitle" class="text-3xl font-bold mb-2"></h2>
            <p id="overlaySub" class="text-slate-300 mb-4"></p>
            <button onclick="resetGame()" class="px-6 py-2 bg-cyan-500 rounded-full font-bold hover:scale-105 transition">Play Again</button>
        </div>
    </div>

    <div class="flex gap-3 mt-8 flex-wrap justify-center" id="colorButtons"></div>

    <script>
        const COLORS = ["#ef4444", "#3b82f6", "#22c55e", "#facc15", "#a855f7", "#ec4899"];
        const LIMITS = { "8": 22, "12": 28, "16": 36 };

        let size = 12;
        let grid = [];
        let moves = 0;
        let time = 0;
        let timer = null;
        let moveLimitMode = false;
        let gameOver = false;

        // Sound Effects
        const sounds = {
            click: new Audio("https://actions.google.com/sounds/v1/cartoon/wood_plank_flicks.ogg"),
            win: new Audio("https://actions.google.com/sounds/v1/cartoon/concussive_drum_hit.ogg"),
            lose: new Audio("https://actions.google.com/sounds/v1/cartoon/string_pizzicato.ogg")
        };

        const boardEl = document.getElementById("board");
        const movesEl = document.getElementById("moves");
        const timeEl = document.getElementById("time");
        const bestEl = document.getElementById("bestScore");
        const difficultyEl = document.getElementById("difficulty");
        const moveLimitBtn = document.getElementById("moveLimitBtn");
        const overlay = document.getElementById("overlay");
        const colorButtonsEl = document.getElementById("colorButtons");

        function init() {
            createColorButtons();
            updateBestScoreDisplay();
            resetGame();
        }

        function updateBestScoreDisplay() {
            const best = localStorage.getItem(`flood_best_${size}`);
            bestEl.textContent = best ? `${best}m` : "-";
        }

        function saveBestScore() {
            const currentBest = localStorage.getItem(`flood_best_${size}`);
            if (!currentBest || moves < parseInt(currentBest)) {
                localStorage.setItem(`flood_best_${size}`, moves);
                updateBestScoreDisplay();
            }
        }

        function createColorButtons() {
            colorButtonsEl.innerHTML = "";
            COLORS.forEach((color, i) => {
                const btn = document.createElement("button");
                btn.className = "w-12 h-12 rounded-xl shadow-lg border-2 border-slate-700 hover:scale-110 active:scale-90 transition-transform";
                btn.style.backgroundColor = color;
                btn.onclick = () => handleColorClick(i);
                colorButtonsEl.appendChild(btn);
            });
        }

        function resetGame() {
            clearInterval(timer);
            size = parseInt(difficultyEl.value);
            grid = Array.from({ length: size }, () => 
                Array.from({ length: size }, () => Math.floor(Math.random() * COLORS.length))
            );
            
            moves = 0;
            time = 0;
            gameOver = false;
            movesEl.textContent = "0";
            timeEl.textContent = "0s";
            overlay.classList.add("hidden");
            
            updateBestScoreDisplay();
            renderBoard();
            
            timer = setInterval(() => {
                time++;
                timeEl.textContent = `${time}s`;
            }, 1000);
        }

        function renderBoard() {
            boardEl.style.gridTemplateColumns = `repeat(${size}, minmax(0, 1fr))`;
            const tileSize = size > 12 ? 'w-5 h-5' : 'w-7 h-7';
            
            boardEl.innerHTML = "";
            for (let i = 0; i < size; i++) {
                for (let j = 0; j < size; j++) {
                    const tile = document.createElement("div");
                    tile.className = `${tileSize} rounded-sm tile`;
                    tile.style.backgroundColor = COLORS[grid[i][j]];
                    boardEl.appendChild(tile);
                }
            }
        }

        function handleColorClick(colorIndex) {
            if (gameOver || grid[0][0] === colorIndex) return;

            sounds.click.currentTime = 0;
            sounds.click.play().catch(()=>{});

            floodFill(0, 0, grid[0][0], colorIndex);
            moves++;
            movesEl.textContent = moves;
            renderBoard();

            if (checkWin()) {
                endGame(true);
            } else if (moveLimitMode && moves >= LIMITS[size]) {
                endGame(false);
            }
        }

        function floodFill(x, y, target, newColor) {
            const stack = [[x, y]];
            while (stack.length > 0) {
                const [cx, cy] = stack.pop();
                if (cx < 0 || cy < 0 || cx >= size || cy >= size) continue;
                if (grid[cx][cy] !== target) continue;

                grid[cx][cy] = newColor;
                stack.push([cx+1, cy], [cx-1, cy], [cx, cy+1], [cx, cy-1]);
            }
        }

        function checkWin() {
            const firstColor = grid[0][0];
            return grid.every(row => row.every(cell => cell === firstColor));
        }

        function endGame(isWin) {
            gameOver = true;
            clearInterval(timer);
            overlay.classList.remove("hidden");
            
            const title = document.getElementById("overlayTitle");
            const sub = document.getElementById("overlaySub");

            if (isWin) {
                sounds.win.play();
                title.textContent = "VICTORY!";
                title.className = "text-3xl font-bold mb-2 text-green-400 win-animate";
                sub.textContent = `Cleared in ${moves} moves and ${time}s`;
                saveBestScore();
            } else {
                sounds.lose.play();
                title.textContent = "GAME OVER";
                title.className = "text-3xl font-bold mb-2 text-rose-500";
                sub.textContent = `You reached the ${LIMITS[size]} move limit!`;
            }
        }

        moveLimitBtn.onclick = () => {
            moveLimitMode = !moveLimitMode;
            moveLimitBtn.textContent = moveLimitMode ? `Limit: ${LIMITS[size]}` : "Limit: OFF";
            moveLimitBtn.classList.toggle("bg-amber-600");
            resetGame();
        };

        difficultyEl.onchange = resetGame;
        document.getElementById("restartBtn").onclick = resetGame;

        init();
    </script>
</body>
</html>
