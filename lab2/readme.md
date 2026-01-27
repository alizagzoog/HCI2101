<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>لعبة XO بالعربية</title>
<style>
/* ===== عام ===== */
* { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Arial', sans-serif; }
body { background: linear-gradient(120deg, #f6d365, #fda085); display: flex; justify-content: center; align-items: center; min-height: 100vh; flex-direction: column; }
h1, h2 { text-align: center; margin-bottom: 20px; color: #333; }

/* ===== شاشة البداية ===== */
#start-screen { display: flex; flex-direction: column; align-items: center; gap: 15px; padding: 20px; background: rgba(255,255,255,0.9); border-radius: 15px; box-shadow: 0 0 15px rgba(0,0,0,0.2); }
input { padding: 10px; width: 220px; border-radius: 5px; border: 1px solid #ccc; text-align: center; font-size: 16px; }
button { padding: 10px 25px; border: none; border-radius: 5px; background-color: #4caf50; color: white; font-weight: bold; cursor: pointer; transition: 0.3s; font-size: 16px; }
button:hover { background-color: #45a049; }

/* ===== شاشة اللعبة ===== */
#game-screen { display: none; flex-direction: column; align-items: center; gap: 20px; }
#board { display: grid; grid-template-columns: repeat(3, 100px); grid-template-rows: repeat(3, 100px); gap: 5px; }
.cell { display: flex; justify-content: center; align-items: center; font-size: 50px; background-color: #fff; border-radius: 10px; cursor: pointer; transition: 0.2s; }
.cell:hover { background-color: #f0f0f0; }
#message { font-size: 20px; font-weight: bold; color: #333; }

/* ===== Footer ===== */
footer { position: fixed; bottom: 0; width: 100%; background: #333; color: #fff; text-align: center; padding: 10px 0; font-size: 14px; }

/* ===== Responsiveness ===== */
@media (max-width: 500px) {
    #board { grid-template-columns: repeat(3, 70px); grid-template-rows: repeat(3, 70px); }
    .cell { font-size: 35px; }
    input { width: 180px; }
}
</style>
</head>
<body>

<!-- شاشة البداية -->
<div id="start-screen">
    <h1>لعبة XO بالعربية</h1>
    <input type="text" id="player1" placeholder="اسم اللاعب 1">
    <input type="text" id="player2" placeholder="اسم اللاعب 2 (اختياري)">
    <button id="start-btn">ابدأ اللعبة</button>
</div>

<!-- شاشة اللعبة -->
<div id="game-screen">
    <h2 id="turn"></h2>
    <div id="board">
        <div class="cell" data-index="0"></div>
        <div class="cell" data-index="1"></div>
        <div class="cell" data-index="2"></div>
        <div class="cell" data-index="3"></div>
        <div class="cell" data-index="4"></div>
        <div class="cell" data-index="5"></div>
        <div class="cell" data-index="6"></div>
        <div class="cell" data-index="7"></div>
        <div class="cell" data-index="8"></div>
    </div>
    <div id="message"></div>
    <button id="restart-btn">إعادة اللعب</button>
</div>

<!-- Footer -->
<footer>
علي جميل بن احمد زقزوق | 44611441 | Mohammed Ahmed Jabali
</footer>

<script>
let board = Array(9).fill('');
let currentPlayer = 'X';
let gameActive = true;
let player1Name = '';
let player2Name = '';

const startScreen = document.getElementById('start-screen');
const gameScreen = document.getElementById('game-screen');
const startBtn = document.getElementById('start-btn');
const restartBtn = document.getElementById('restart-btn');
const turnText = document.getElementById('turn');
const messageText = document.getElementById('message');
const cells = document.querySelectorAll('.cell');

// بدء اللعبة
startBtn.addEventListener('click', () => {
    player1Name = document.getElementById('player1').value || 'اللاعب 1';
    player2Name = document.getElementById('player2').value || 'اللاعب 2';
    startScreen.style.display = 'none';
    gameScreen.style.display = 'flex';
    updateTurnText();
});

// إعادة اللعب
restartBtn.addEventListener('click', () => {
    board.fill('');
    cells.forEach(cell => cell.textContent = '');
    currentPlayer = 'X';
    gameActive = true;
    messageText.textContent = '';
    updateTurnText();
});

// اللعب على الخانات
cells.forEach(cell => cell.addEventListener('click', () => {
    const index = cell.getAttribute('data-index');
    if (board[index] !== '' || !gameActive) return;
    board[index] = currentPlayer;
    cell.textContent = currentPlayer;
    if (checkWinner()) {
        messageText.textContent = `${currentPlayer === 'X' ? player1Name : player2Name} فاز! 🎉`;
        gameActive = false;
        return;
    }
    if (board.every(cell => cell !== '')) {
        messageText.textContent = 'تعادل! 🤝';
        gameActive = false;
        return;
    }
    currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
    updateTurnText();
}));

function updateTurnText() {
    turnText.textContent = `${currentPlayer === 'X' ? player1Name : player2Name} دورك`;
}

// التحقق من الفوز
function checkWinner() {
    const winConditions = [
        [0,1,2],[3,4,5],[6,7,8],
        [0,3,6],[1,4,7],[2,5,8],
        [0,4,8],[2,4,6]
    ];
    return winConditions.some(condition => {
        return condition.every(i => board[i] === currentPlayer);
    });
}
</script>

</body>
</html>

