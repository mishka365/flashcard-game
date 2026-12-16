
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Flashcard Game</title>
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: #fff;
    }

    .game {
      width: min(92vw, 500px);
      text-align: center;
    }

    .stats {
      display: flex;
      justify-content: space-between;
      margin-bottom: 12px;
      font-weight: bold;
    }

    .card {
      width: 100%;
      height: 300px;
      border: 0;
      border-radius: 20px;
      background: #fff;
      color: #333;
      font-size: 28px;
      cursor: pointer;
      box-shadow: 0 15px 35px rgba(0, 0, 0, 0.25);
      transition: transform 0.15s ease, background 0.15s ease;
    }

    .card:active {
      transform: scale(0.98);
    }

    .controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-top: 16px;
    }

    button {
      font: inherit;
    }

    .control {
      padding: 14px;
      border: 0;
      border-radius: 10px;
      color: #fff;
      font-weight: bold;
      cursor: pointer;
    }

    .wrong {
      background: #ef4444;
    }

    .correct {
      background: #22c55e;
    }

    .hint {
      margin-top: 14px;
      opacity: 0.85;
    }

    .finished {
      padding: 30px 20px;
      border-radius: 20px;
      background: #fff;
      color: #333;
    }

    .finished button {
      margin-top: 12px;
      padding: 12px 20px;
      border: 0;
      border-radius: 8px;
      background: #667eea;
      color: #fff;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <main class="game">
    <div id="stats" class="stats">
      <span id="progress">Card 1 of 5</span>
      <span id="score">Score: 0</span>
    </div>

    <button id="card" class="card" aria-label="Flashcard">
      What is HTML?
    </button>

    <div id="controls" class="controls">
      <button id="wrong" class="control wrong">I Didn't Know</button>
      <button id="correct" class="control correct">I Knew It</button>
    </div>

    <div class="hint">Tap the card to reveal the answer</div>
  </main>

  <script>
    const flashcards = [
      {
        question: "What does HTML stand for?",
        answer: "HyperText Markup Language"
      },
      {
        question: "What does CSS do?",
        answer: "It styles web pages"
      },
      {
        question: "What is JavaScript used for?",
        answer: "It adds behavior and interactivity"
      },
      {
        question: "Which HTML tag creates a link?",
        answer: "<a>"
      },
      {
        question: "Which tag contains the visible page content?",
        answer: "<body>"
      }
    ];

    let currentIndex = 0;
    let score = 0;
    let showingAnswer = false;

    const card = document.getElementById("card");
    const progress = document.getElementById("progress");
    const scoreText = document.getElementById("score");
    const controls = document.getElementById("controls");

    function showCard() {
      showingAnswer = false;
      card.textContent = flashcards[currentIndex].question;
      progress.textContent =
        `Card ${currentIndex + 1} of ${flashcards.length}`;
      scoreText.textContent = `Score: ${score}`;
    }

    card.addEventListener("click", () => {
      showingAnswer = !showingAnswer;

      card.textContent = showingAnswer
        ? flashcards[currentIndex].answer
        : flashcards[currentIndex].question;
    });

    document.getElementById("correct").addEventListener("click", () => {
      score++;
      nextCard();
    });

    document.getElementById("wrong").addEventListener("click", nextCard);

    function nextCard() {
      currentIndex++;

      if (currentIndex < flashcards.length) {
        showCard();
      } else {
        document.querySelector(".game").innerHTML = `
          <div class="finished">
            <h1>Game Over!</h1>
            <p>You got ${score} out of ${flashcards.length} correct.</p>
            <button onclick="location.reload()">Play Again</button>
          </div>
        `;
      }
    }

    showCard();
  </script>
</body>
</html>
