# finley
3d prints 
// Game Variables
let isGameRunning = false;
let playerY = 0;
let playerVelocity = 0;
const gravity = 0.6;
const jumpStrength = -15;
const groundLevel = 120;

let distance = 0;
let speed = 8;
let score = 0;
let highScore = localStorage.getItem('emojiHighScore') || 0;

// Character emojis - Changes every 100 meters
const characters = ['😔', '😊', '😎', '🤔', '😍', '🤗', '😲', '🎉'];
let currentCharacterIndex = 0;

// Collected characters storage
let collectedCharacters = JSON.parse(localStorage.getItem('collectedCharacters')) || {};
let lastCollectedDistance = 0;

// Obstacle types
const obstacles = ['🌲', '🏔️', '⚡', '🪨'];

// Initialize game
document.addEventListener('DOMContentLoaded', () => {
    initializeGame();
    loadCollectedCharacters();
    document.getElementById('highScore').textContent = highScore;
});

function initializeGame() {
    // Keyboard controls
    document.addEventListener('keydown', (e) => {
        if (e.code === 'Space' && isGameRunning) {
            e.preventDefault();
            jump();
        }
    });

    // Touch controls for mobile
    document.addEventListener('touchstart', () => {
        if (isGameRunning) {
            jump();
        }
    });

    // Click controls
    document.addEventListener('click', () => {
        if (isGameRunning) {
            jump();
        }
    });
}

function startGame() {
    // Hide menu and show game
    document.getElementById('mainMenu').classList.add('hidden');
    document.getElementById('gameOverScreen').classList.add('hidden');
    document.getElementById('lockerScreen').classList.add('hidden');

    // Reset variables
    isGameRunning = true;
    distance = 0;
    speed = 8;
    playerY = 0;
    playerVelocity = 0;
    currentCharacterIndex = 0;
    lastCollectedDistance = 0;

    // Reset UI
    document.getElementById('distance').textContent = '0';
    document.getElementById('character').textContent = characters[0];
    updatePlayerEmoji();

    // Clear obstacles
    document.getElementById('obstaclesContainer').innerHTML = '';

    // Start game loop
    gameLoop();
}

function gameLoop() {
    if (!isGameRunning) return;

    // Update player physics
    updatePlayer();

    // Update game elements
    distance += speed / 10;
    speed = Math.min(15, 8 + distance / 1000); // Speed increases over time

    // Update distance display
    document.getElementById('distance').textContent = Math.floor(distance);

    // Check for character milestone (every 100 meters)
    if (Math.floor(distance / 100) > currentCharacterIndex) {
        collectCharacter();
    }

    // Spawn obstacles
    if (Math.random() < 0.02 * (speed / 8)) {
        spawnObstacle();
    }

    // Update obstacles
    updateObstacles();

    // Check collisions
    checkCollisions();

    requestAnimationFrame(gameLoop);
}

function updatePlayer() {
    // Apply gravity
    playerVelocity += gravity;
    playerY += playerVelocity;

    // Ground collision
    if (playerY >= 0) {
        playerY = 0;
        playerVelocity = 0;
    }

    // Update player position
    const player = document.getElementById('player');
    player.style.transform = `translateY(${playerY}px)`;
}

function jump() {
    if (playerY === 0) {
        playerVelocity = jumpStrength;
        document.getElementById('player').classList.add('jump');
        setTimeout(() => {
            document.getElementById('player').classList.remove('jump');
        }, 600);
    }
}

function spawnObstacle() {
    const container = document.getElementById('obstaclesContainer');
    const obstacle = document.createElement('div');
    const obstacleType = obstacles[Math.floor(Math.random() * obstacles.length)];

    obstacle.className = 'obstacle';
    obstacle.textContent = obstacleType;
    obstacle.style.left = window.innerWidth + 'px';
    obstacle.id = 'obstacle-' + Date.now();

    container.appendChild(obstacle);

    // Remove obstacle after it goes off screen
    const moveInterval = setInterval(() => {
        let currentLeft = parseFloat(obstacle.style.left);
        currentLeft -= speed;
        obstacle.style.left = currentLeft + 'px';

        if (currentLeft < -100) {
            clearInterval(moveInterval);
            obstacle.remove();
        }
    }, 30);
}

function updateObstacles() {
    const obstacles = document.querySelectorAll('.obstacle');
    obstacles.forEach(obs => {
        let currentLeft = parseFloat(obs.style.left);
        currentLeft -= speed;
        obs.style.left = currentLeft + 'px';
    });
}

function checkCollisions() {
    const player = document.getElementById('player');
    const playerRect = player.getBoundingClientRect();
    const obstacles = document.querySelectorAll('.obstacle');

    obstacles.forEach(obstacle => {
        const obstacleRect = obstacle.getBoundingClientRect();

        if (
            playerRect.left < obstacleRect.right &&
            playerRect.right > obstacleRect.left &&
            playerRect.top < obstacleRect.bottom &&
            playerRect.bottom > obstacleRect.top
        ) {
            gameOver();
        }
    });
}

function collectCharacter() {
    currentCharacterIndex = Math.floor(distance / 100);

    if (currentCharacterIndex < characters.length) {
        const character = characters[currentCharacterIndex];

        // Add to collection
        if (!collectedCharacters[character]) {
            collectedCharacters[character] = true;
            saveCollectedCharacters();
        }

        // Update display
        document.getElementById('character').textContent = character;
        updatePlayerEmoji();

        // Show milestone alert
        showMilestoneAlert(`${character} UNLOCKED!`);
        lastCollectedDistance = distance;
    }
}

function updatePlayerEmoji() {
    const character = characters[currentCharacterIndex] || characters[0];
    document.getElementById('player').textContent = character;
}

function showMilestoneAlert(text) {
    const alert = document.getElementById('milestoneAlert');
    document.getElementById('milestoneText').textContent = text;
    alert.classList.remove('hidden');

    setTimeout(() => {
        alert.classList.add('hidden');
    }, 1500);
}

function gameOver() {
    isGameRunning = false;

    // Update high score
    if (distance > highScore) {
        highScore = distance;
        localStorage.setItem('emojiHighScore', highScore);
    }

    // Show game over screen
    document.getElementById('finalDistance').textContent = `Distance: ${Math.floor(distance)}m`;
    document.getElementById('finalCollected').textContent = `Characters Collected: ${Object.keys(collectedCharacters).length}/8`;
    document.getElementById('gameOverScreen').classList.remove('hidden');
}

function restartGame() {
    startGame();
}

function goToLocker() {
    document.getElementById('gameOverScreen').classList.add('hidden');
    showLocker();
}

function showLocker() {
    document.getElementById('lockerScreen').classList.remove('hidden');
    updateLockerDisplay();
}

function updateLockerDisplay() {
    const lockerGrid = document.getElementById('lockerGrid');
    lockerGrid.innerHTML = '';

    characters.forEach((character, index) => {
        const item = document.createElement('div');
        item.className = 'locker-item';

        if (collectedCharacters[character]) {
            item.classList.add('collected');
            item.textContent = character;
        } else {
            item.classList.add('locked');
            item.textContent = '🔒';
        }

        lockerGrid.appendChild(item);
    });

    document.getElementById('collectedCount').textContent = `Collected: ${Object.keys(collectedCharacters).length}/8`;
    document.getElementById('totalDistance').textContent = `Total Distance: ${Math.floor(highScore)}m`;
}

function backToMenu() {
    document.getElementById('lockerScreen').classList.add('hidden');
    document.getElementById('mainMenu').classList.remove('hidden');
}

function saveCollectedCharacters() {
    localStorage.setItem('collectedCharacters', JSON.stringify(collectedCharacters));
}

function loadCollectedCharacters() {
    collectedCharacters = JSON.parse(localStorage.getItem('collectedCharacters')) || {};
}

// Initialize locker on page load
document.addEventListener('DOMContentLoaded', () => {
    loadCollectedCharacters();
    updateLockerDisplay();
});
