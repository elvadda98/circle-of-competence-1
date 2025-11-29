<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Circle of Competence – Interactive Practice</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 900px;
      margin: 20px auto;
      line-height: 1.5;
      padding: 0 10px;
    }
    h1, h2 {
      margin-top: 1.4em;
    }
    .card {
      border: 1px solid #bbb;
      border-radius: 8px;
      padding: 14px;
      margin: 14px 0;
      background: #f8f8f8;
    }
    .question-title {
      font-weight: bold;
      margin-bottom: 8px;
      font-size: 1.1em;
    }
    .feedback {
      margin-top: 8px;
      padding: 8px;
      border-radius: 6px;
      background: #fff;
      border-left: 4px solid #888;
      display: none;
    }
    .correct {
      border-left-color: green;
      color: green;
    }
    .incorrect {
      border-left-color: darkred;
      color: darkred;
    }
    button {
      margin-top: 6px;
      padding: 6px 10px;
      border-radius: 6px;
      border: 1px solid #666;
      cursor: pointer;
    }
    textarea {
      width: 100%;
      min-height: 90px;
      margin-top: 8px;
    }
  </style>
</head>
<body>

<h1>Circle of Competence – Interactive Practice (Intermediate Level)</h1>
<p>
  This exercise helps you identify when you're inside your Circle of Competence,
  when you're outside it, and how to use the model to make smarter decisions.
  If you choose the wrong answer, a detailed explanation will appear.
</p>

<h2>Part A – Multiple Choice (Intermediate Difficulty)</h2>

<!-- Q1 -->
<div class="card">
  <div class="question-title">1. Evaluating a Tech Investment</div>
  <p>
    An investor with deep knowledge in retail businesses is offered a chance
    to buy shares in a new AI semiconductor startup. The pitch sounds exciting,
    but she doesn’t fully understand how the technology works or how the market behaves.
    <br><br>
    What should she conclude?
  </p>
  <label><input type="radio" name="q1" value="A"> A) She is inside her circle: investing principles apply everywhere.</label><br>
  <label><input type="radio" name="q1" value="B"> B) She is outside her circle: different industries require industry-specific competence.</label><br>
  <label><input type="radio" name="q1" value="C"> C) It doesn’t matter; excitement is a good substitute for expertise.</label><br>
  <button onclick="checkQ(1)">Check</button>
  <div id="fb1" class="feedback"></div>
</div>

<!-- Q2 -->
<div class="card">
  <div class="question-title">2. Teacher Evaluating Marketing Data</div>
  <p>
    A language teacher wants to run Facebook ads. He reads a few blog posts,
    learns some terminology, and quickly sets up a campaign. It performs poorly.
    He blames Facebook’s algorithm.
    <br><br>
    What is the best Circle-of-Competence interpretation?
  </p>
  <label><input type="radio" name="q2" value="A"> A) He acted outside his circle; superficial knowledge isn’t competence.</label><br>
  <label><input type="radio" name="q2" value="B"> B) This is inside his circle because teaching and marketing are similar.</label><br>
  <label><input type="radio" name="q2" value="C"> C) If the ads failed, the problem is always the algorithm.</label><br>
  <button onclick="checkQ(2)">Check</button>
  <div id="fb2" class="feedback"></div>
</div>

<!-- Q3 -->
<div class="card">
  <div class="question-title">3. “I Can Learn This Quickly” Bias</div>
  <p>
    A freelancer wants to add “professional video editing” to their services.
    They watch a few YouTube tutorials and immediately take paying clients.
    The quality is inconsistent, and clients complain.
    <br><br>
    What happened?
  </p>
  <label><input type="radio" name="q3" value="A"> A) They overestimated their circle by confusing exposure with competence.</label><br>
  <label><input type="radio" name="q3" value="B"> B) They are fully competent because they “learn fast.”</label><br>
  <label><input type="radio" name="q3" value="C"> C) The complaints are irrelevant to competence.</label><br>
  <button onclick="checkQ(3)">Check</button>
  <div id="fb3" class="feedback"></div>
</div>

<!-- Q4 -->
<div class="card">
  <div class="question-title">4. Expanding the Circle Intelligently</div>
  <p>
    A tutor wants to learn how to sell corporate English training.
    She reads books, watches experts, and then seeks 1–2 small companies
    to practice real sales calls with low risk.
    <br><br>
    How is she applying the model?
  </p>
  <label><input type="radio" name="q4" value="A"> A) She is staying inside her circle and expanding it through real practice.</label><br>
  <label><input type="radio" name="q4" value="B"> B) She is ignoring the model completely.</label><br>
  <label><input type="radio" name="q4" value="C"> C) She is reducing her circle intentionally.</label><br>
  <button onclick="checkQ(4)">Check</button>
  <div id="fb4" class="feedback"></div>
</div>

<!-- Q5 -->
<div class="card">
  <div class="question-title">5. Confusing Confidence with Competence</div>
  <p>
    A manager feels confident analyzing financial statements
    because he studied accounting 10 years ago.
    However, he has not kept up with modern reporting standards,
    and he confidently misinterprets several items.
    <br><br>
    What does the model say?
  </p>
  <label><input type="radio" name="q5" value="A"> A) Feeling confident ≠ being competent; circles can shrink over time.</label><br>
  <label><input type="radio" name="q5" value="B"> B) Once learned, competence lasts forever.</label><br>
  <label><input type="radio" name="q5" value="C"> C) Accounting is simple; updates don’t matter.</label><br>
  <button onclick="checkQ(5)">Check</button>
  <div id="fb5" class="feedback"></div>
</div>

<h2>Part B – Written Reasoning</h2>
<p>
  Here you must <strong>explain your reasoning</strong>.
  The page checks whether you mention key elements:
  competence, boundaries, consequences, and deliberate learning.
</p>

<!-- Reasoning 1 -->
<div class="card">
  <div class="question-title">6. Explain a Circle-of-Competence Error</div>
  <p>
    Someone starts crypto day-trading because “everyone else is doing it,”
    despite having no background in finance, probability, or market dynamics.
    <br><br>
    Explain in 3–5 sentences why this is a Circle-of-Competence problem.
  </p>
  <textarea id="reason1" placeholder="Write your explanation here..."></textarea>
  <button onclick="evaluateReasoning('reason1','fb6')">Evaluate my reasoning</button>
  <div id="fb6" class="feedback"></div>
</div>

<!-- Reasoning 2 -->
<div class="card">
  <div class="question-title">7. Teaching the Concept</div>
  <p>
    Write a short explanation (3–6 sentences) you could tell a friend:
    <br>
    <em>“How do you know if you are inside or outside your Circle of Competence?”</em>
  </p>
  <textarea id="reason2" placeholder="Explain it as if you were helping a friend understand the idea..."></textarea>
  <button onclick="evaluateReasoning('reason2','fb7')">Evaluate my explanation</button>
  <div id="fb7" class="feedback"></div>
</div>

<script>
  const answers = {
    1: "B",
    2: "A",
    3: "A",
    4: "A",
    5: "A"
  };

  const explanations = {
    1: {
      A: "Incorrect. Investing principles are transferable, but industries require specific knowledge. She lacks that.",
      B: "Correct. Retail competence does not automatically transfer to AI chip design or semiconductor markets.",
      C: "Definitely incorrect. Excitement is not competence."
    },
    2: {
      A: "Correct. A few articles ≠ competence. He acted outside his circle and misdiagnosed the failure.",
      B: "Incorrect. Teaching ≠ marketing. Completely different competencies.",
      C: "Incorrect. Algorithms are rarely the main issue. Mistaking this is itself a competence error."
    },
    3: {
      A: "Correct. Knowing 'the basics' from tutorials doesn't create competence.",
      B: "Incorrect. Overconfidence is not competence.",
      C: "Incorrect. Complaints absolutely reflect competence gaps."
    },
    4: {
      A: "Correct. She recognizes she is outside her circle—then expands it deliberately through low-risk practice.",
      B: "Incorrect. She is very much using the model properly.",
      C: "Incorrect. She is expanding, not shrinking."
    },
    5: {
      A: "Correct. Competence can decay. Confidence hides the boundary.",
      B: "Incorrect. Competence requires updating.",
      C: "Incorrect. Accounting evolves constantly."
    }
  };

  function checkQ(num) {
    const radios = document.getElementsByName("q" + num);
    let choice = null;

    for (const r of radios) if (r.checked) choice = r.value;

    const fb = document.getElementById("fb" + num);
    fb.style.display = "block";

    if (!choice) {
      fb.className = "feedback incorrect";
      fb.innerHTML = "Choose an answer first.";
      return;
    }

    if (choice === answers[num]) {
      fb.className = "feedback correct";
    } else {
      fb.className = "feedback incorrect";
    }

    fb.innerHTML = explanations[num][choice];
  }

  function evaluateReasoning(id, fbId) {
    const text = document.getElementById(id).value.trim();
    const fb = document.getElementById(fbId);
    fb.style.display = "block";

    if (!text) {
      fb.className = "feedback incorrect";
      fb.innerHTML = "Write at least a few sentences 🙂";
      return;
    }

    const t = text.toLowerCase();
    const hasCompetence = t.includes("competence") || t.includes("competenza");
    const hasBoundary = t.includes("limit") || t.includes("boundary") || t.includes("confine");
    const hasMistake = t.includes("error") || t.includes("mistake") || t.includes("sbaglio");
    const hasWhy = t.includes("because") || t.includes("perché");
    const longEnough = text.length >= 120;

    let notes = [];

    if (hasCompetence && hasBoundary && hasMistake && hasWhy && longEnough) {
      fb.className = "feedback correct";
      notes.push("Strong explanation! You covered competence, boundaries, the consequences, and your logic.");
    } else {
      fb.className = "feedback incorrect";
      notes.push("Good start, but improve by mentioning:");
      if (!hasCompetence) notes.push("- The idea of *competence* explicitly.");
      if (!hasBoundary) notes.push("- The idea of *boundaries* or limits.");
      if (!hasMistake) notes.push("- The *risk or mistake* from going outside the circle.");
      if (!hasWhy) notes.push("- Explain *why* it matters.");
      if (!longEnough) notes.push("- Add another 1–2 sentences for depth.");
    }

    fb.innerHTML = notes.join("<br>");
  }
</script>

</body>
</html>
