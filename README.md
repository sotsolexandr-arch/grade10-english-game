    # grade10-english-game
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Grade 10 English Quest</title>
  <style>
    :root {
      --bg: #0b1120;
      --card: #1e293b;
      --card-2: #334155;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --ok: #22c55e;
      --bad: #ef4444;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif; }
    body {
      margin: 0;
      min-height: 100vh;
      background: radial-gradient(circle at top, #0369a1 0%, var(--bg) 60%);
      color: var(--text);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .app {
      width: 100%;
      max-width: 760px;
      background: rgba(30, 41, 59, 0.96);
      border: 1px solid rgba(148, 163, 184, 0.25);
      border-radius: 20px;
      padding: 24px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
    }
    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 18px;
    }
    h1 { margin: 0; font-size: 1.45rem; }
    .stats { display: flex; gap: 8px; flex-wrap: wrap; }
    .pill {
      background: var(--card-2);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
    }
    .progress-wrap {
      height: 10px;
      background: var(--card-2);
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 20px;
    }
    .progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--accent), var(--ok));
      transition: width 0.3s ease;
    }
    .tag {
      display: inline-block;
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--accent);
      font-weight: 700;
      margin-bottom: 8px;
    }
    .prompt { font-size: 1.18rem; line-height: 1.5; margin: 0 0 16px; }
    .options { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    @media (max-width: 600px) { .options { grid-template-columns: 1fr; } }
    button.opt {
      background: var(--card-2);
      color: var(--text);
      border: 2px solid transparent;
      border-radius: 14px;
      padding: 13px 15px;
      text-align: left;
      font-size: 0.98rem;
      cursor: pointer;
      transition: 0.15s ease;
    }
    button.opt:hover:not(:disabled) { border-color: var(--accent); }
    button.opt.correct { background: rgba(34, 197, 94, 0.22); border-color: var(--ok); }
    button.opt.wrong { background: rgba(239, 68, 68, 0.22); border-color: var(--bad); }
    .feedback {
      margin-top: 14px;
      min-height: 52px;
      padding: 12px 14px;
      border-radius: 12px;
      background: rgba(15, 23, 42, 0.55);
      color: var(--muted);
      font-size: 0.93rem;
      line-height: 1.45;
    }
    .actions {
      margin-top: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }
    .btn {
      background: var(--accent);
      color: #0b1120;
      border: none;
      border-radius: 12px;
      padding: 12px 20px;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.98rem;
    }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .instructions {
      background: rgba(15, 23, 42, 0.55);
      border-radius: 14px;
      padding: 16px;
      margin-bottom: 18px;
      line-height: 1.6;
      color: #cbd5e1;
      font-size: 0.96rem;
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <h1>Grade 10 English Quest</h1>
      <div class="stats">
        <div class="pill" id="scorePill">Score: 0</div>
        <div class="pill" id="streakPill">Streak: 0</div>
        <div class="pill" id="livesPill">Lives: 4</div>
      </div>
    </header>

    <div class="progress-wrap"><div class="progress-bar" id="progressBar"></div></div>

    <div id="startScreen">
      <div class="tag">Instructions</div>
      <div class="instructions">
        <strong>Welcome to Grade 10 English Quest!</strong><br>
        Complete <strong>12 challenges</strong> based on the Grade 10 curriculum:
        Tenses, Passive Voice, Conditionals, Reported Speech, Modal Verbs, Gerund vs. Infinitive, Relative Clauses, and Environment/Technology vocabulary.<br><br>
        You have <strong>4 lives</strong>. Every correct answer earns <strong>100 points</strong> plus streak bonuses. Good luck!
      </div>
      <button class="btn" id="startBtn">Start Game</button>
    </div>

    <div id="gameScreen" style="display:none;">
      <div class="tag" id="categoryTag"></div>
      <p class="prompt" id="promptText"></p>
      <div class="options" id="optionsBox"></div>
      <div class="feedback" id="feedbackBox">Select an option to check your answer.</div>
      <div class="actions">
        <span id="questionCounter" style="color:var(--muted);font-size:0.9rem;"></span>
        <button class="btn" id="nextBtn" disabled>Next Question</button>
      </div>
    </div>

    <div id="endScreen" style="display:none;">
      <div class="tag">Game Complete</div>
      <h2 id="finalTitle" style="margin:0 0 10px;"></h2>
      <p id="finalSummary" style="color:#cbd5e1;line-height:1.6;"></p>
      <button class="btn" id="restartBtn">Play Again</button>
    </div>
  </div>

  <script>
    const QUESTIONS = [
      {
        category: "Passive Voice",
        prompt: "This historic museum _____ in 1925 and attracts thousands of tourists every year.",
        options: ["built", "was built", "has built", "is building"],
        answer: 1,
        explanation: "Use Past Simple Passive ('was built') because the action happened in 1925 and the museum receives the action."
      },
      {
        category: "Second Conditional",
        prompt: "If I _____ more free time, I would learn to play the electric guitar.",
        options: ["have", "will have", "had", "would have"],
        answer: 2,
        explanation: "The 2nd Conditional (unreal present situation) uses 'If + Past Simple', 'would + base verb'."
      },
      {
        category: "Reported Speech",
        prompt: "Mark said: 'I am preparing for my exams.' → Mark said that he _____ for his exams.",
        options: ["is preparing", "was preparing", "prepared", "has prepared"],
        answer: 1,
        explanation: "In Reported Speech, Present Continuous ('am preparing') shifts back to Past Continuous ('was preparing')."
      },
      {
        category: "Gerund vs. Infinitive",
        prompt: "She promised _____ me with the presentation after school.",
        options: ["helping", "help", "to help", "helped"],
        answer: 2,
        explanation: "The verb 'promise' is always followed by the full infinitive ('to + verb')."
      },
      {
        category: "Environment Vocabulary",
        prompt: "Solar and wind power are examples of _____ energy sources.",
        options: ["renewable", "disposable", "polluted", "exhausted"],
        answer: 0,
        explanation: "'Renewable energy' comes from natural sources that are constantly replenished."
      },
      {
        category: "Present Perfect vs. Past Simple",
        prompt: "I _____ this sci-fi series three times, and I still love it.",
        options: ["watched", "have watched", "was watching", "had watched"],
        answer: 1,
        explanation: "Use Present Perfect ('have watched') for life experiences without a specific past time."
      },
      {
        category: "Relative Clauses",
        prompt: "That's the software developer _____ created our school website.",
        options: ["which", "whose", "who", "where"],
        answer: 2,
        explanation: "Use 'who' to refer to people in relative clauses."
      },
      {
        category: "Modal Verbs (Deduction)",
        prompt: "The lights are off and nobody is answering the door. They _____ be out.",
        options: ["must", "can't", "shouldn't", "needn't"],
        answer: 0,
        explanation: "We use 'must' when we are almost certain that something is true."
      },
      {
        category: "Third Conditional",
        prompt: "If you had set an alarm, you _____ the first lesson.",
        options: ["wouldn't miss", "didn't miss", "wouldn't have missed", "won't miss"],
        answer: 2,
        explanation: "The 3rd Conditional (unreal past) uses 'If + Past Perfect', 'would have + past participle'."
      },
      {
        category: "Technology & Media",
        prompt: "Before clicking a suspicious link, always check the website's _____.",
        options: ["privacy", "security", "battery", "signal"],
        answer: 1,
        explanation: "Checking 'security' helps protect your device from phishing and malware."
      },
      {
        category: "Phrasal Verbs",
        prompt: "Our flight was _____ by two hours because of the heavy fog.",
        options: ["put off", "turned up", "given away", "looked after"],
        answer: 0,
        explanation: "'Put off' means to postpone or delay something."
      },
      {
        category: "Used to / Be used to",
        prompt: "When I lived in the countryside, I _____ walk to school every morning.",
        options: ["am used to", "used to", "get used to", "was used to"],
        answer: 1,
        explanation: "'Used to + base verb' describes a past habit or state that no longer happens."
      }
    ];

    let idx = 0, score = 0, streak = 0, lives = 4, answered = false;

    const $ = (id) => document.getElementById(id);

    function renderStats() {
      $("scorePill").textContent = `Score: ${score}`;
      $("streakPill").textContent = `Streak: ${streak}`;
      $("livesPill").textContent = `Lives: ${lives}`;
      $("progressBar").style.width = `${(idx / QUESTIONS.length) * 100}%`;
    }

    function loadQuestion() {
      answered = false;
      $("nextBtn").disabled = true;
      const q = QUESTIONS[idx];
      $("categoryTag").textContent = q.category;
      $("promptText").textContent = q.prompt;
      $("questionCounter").textContent = `Question ${idx + 1} of ${QUESTIONS.length}`;
      $("feedbackBox").textContent = "Select an option to see the explanation.";
      $("optionsBox").innerHTML = "";

      q.options.forEach((opt, i) => {
        const btn = document.createElement("button");
        btn.className = "opt";
        btn.textContent = opt;
        btn.onclick = () => selectOption(i, btn);
        $("optionsBox").appendChild(btn);
      });
      renderStats();
    }

    function selectOption(i, btn) {
      if (answered) return;
      answered = true;
      const q = QUESTIONS[idx];
      const buttons = [...$("optionsBox").children];
      buttons.forEach(b => b.disabled = true);

      if (i === q.answer) {
        btn.classList.add("correct");
        streak += 1;
        score += 100 + (streak - 1) * 20;
        $("feedbackBox").innerHTML = `<strong style="color:var(--ok)">Correct!</strong> ${q.explanation}`;
      } else {
        btn.classList.add("wrong");
        buttons[q.answer].classList.add("correct");
        streak = 0;
        lives -= 1;
        $("feedbackBox").innerHTML = `<strong style="color:var(--bad)">Not quite.</strong> ${q.explanation}`;
      }

      renderStats();
      $("nextBtn").disabled = false;
      if (lives <= 0) {
        $("nextBtn").textContent = "See Results";
      } else if (idx === QUESTIONS.length - 1) {
        $("nextBtn").textContent = "Finish Game";
      } else {
        $("nextBtn").textContent = "Next Question";
      }
    }

    function finishGame() {
      $("gameScreen").style.display = "none";
      $("endScreen").style.display = "block";
      $("progressBar").style.width = "100%";

      let level = "Keep Practicing!";
      if (score >= 1300) level = "Grade 10 Champion (B2)";
      else if (score >= 900) level = "Confident Learner (B1+)";
      else if (score >= 500) level = "Good Progress (B1)";

      $("finalTitle").textContent = `Result: ${level}`;
      $("finalSummary").textContent =
        `Final Score: ${score} points | Remaining Lives: ${Math.max(0, lives)} | Completed: ${Math.min(idx + 1, QUESTIONS.length)}/${QUESTIONS.length} questions.`;
    }

    $("startBtn").onclick = () => {
      idx = 0; score = 0; streak = 0; lives = 4;
      $("startScreen").style.display = "none";
      $("endScreen").style.display = "none";
      $("gameScreen").style.display = "block";
      loadQuestion();
    };

    $("nextBtn").onclick = () => {
      if (lives <= 0 || idx >= QUESTIONS.length - 1) {
        finishGame();
      } else {
        idx += 1;
        loadQuestion();
      }
    };

    $("restartBtn").onclick = () => $("startBtn").click();
  </script>
</body>
</html>