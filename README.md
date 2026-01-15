
<!DOCTYPE html>
<html lang="hr">
<head>
<meta charset="UTF-8">
<title>Moja 2D igrica</title>
<style>
    body {
        margin: 0;
        background: #222;
        color: white;
        font-family: Arial;
        text-align: center;
        overflow: hidden;
        touch-action: manipulation;
    }
    #hud {
        display: flex;
        justify-content: space-around;
        font-size: 20px;
        padding: 10px;
    }
    .circle {
        width: 70px;
        height: 70px;
        background: red;
        border-radius: 50%;
        position: absolute;
    }
    #gameOver {
        display: none;
        position: fixed;
        inset: 0;
        background: rgba(0,0,0,0.95);
        color: white;
        font-size: 28px;
        justify-content: center;
        align-items: center;
        flex-direction: column;
    }
    button {
        padding: 10px 20px;
        font-size: 20px;
        margin-top: 20px;
    }
</style>
</head>
<body>

<div id="hud">
    <div id="score">Bodovi: 0</div>
    <div id="time">Vrijeme: 30</div>
    <div id="level">Level: 1</div>
    <div id="best">Najbolje: 0</div>
</div>

<div id="gameOver">
    <div>KRAJ IGRE</div>
    <div id="finalScore"></div>
    <div id="bestScoreText"></div>
    <button onclick="location.reload()">Igraj opet</button>
</div>

<script>
let score = 0;
let time = 30;
let level = 1;
let fullscreenStarted = false;

// 🏆 High score
let bestScore = localStorage.getItem("bestScore") || 0;

// elementi
const scoreText = document.getElementById("score");
const timeText = document.getElementById("time");
const levelText = document.getElementById("level");
const bestText = document.getElementById("best");
const gameOverScreen = document.getElementById("gameOver");
const finalScore = document.getElementById("finalScore");
const bestScoreText = document.getElementById("bestScoreText");

// 🔊 zvuk
const clickSound = new Audio("https://www.soundjay.com/buttons/sounds/button-16.mp3");

bestText.innerText = "Najbolje: " + bestScore;

let circles = [];

// 📱 fullscreen
function startFullscreen() {
    if (!fullscreenStarted) {
        fullscreenStarted = true;
        if (document.documentElement.requestFullscreen) {
            document.documentElement.requestFullscreen();
        } else if (document.documentElement.webkitRequestFullscreen) {
            document.documentElement.webkitRequestFullscreen();
        }
    }
}

// random pozicija
function randomPosition(circle) {
    const x = Math.random() * (window.innerWidth - 70);
    const y = Math.random() * (window.innerHeight - 150) + 80;
    circle.style.left = x + "px";
    circle.style.top = y + "px";
}

// napravi krug
function createCircle() {
    const c = document.createElement("div");
    c.className = "circle";
    document.body.appendChild(c);
    randomPosition(c);

    c.addEventListener("click", () => {
        startFullscreen();

        score++;
        scoreText.innerText = "Bodovi: " + score;

        clickSound.currentTime = 0;
        clickSound.play();

        randomPosition(c);
        checkLevelUp();
    });

    circles.push(c);
}

// level up logika
function checkLevelUp() {
    const newLevel = Math.floor(score / 5) + 1;
    if (newLevel > level) {
        level = newLevel;
        levelText.innerText = "Level: " + level;
        createCircle(); // dodaj novi krug
    }
}

// početni krug
createCircle();

// timer
const timer = setInterval(() => {
    time--;
    timeText.innerText = "Vrijeme: " + time;

    if (time <= 0) {
        clearInterval(timer);
        circles.forEach(c => c.remove());
        gameOverScreen.style.display = "flex";

        finalScore.innerText = "Tvoj rezultat: " + score;

        if (score > bestScore) {
            bestScore = score;
            localStorage.setItem("bestScore", bestScore);
        }

        bestScoreText.innerText = "Najbolji rezultat: " + bestScore;
    }
}, 1000);
</script>

</body>
</html>
