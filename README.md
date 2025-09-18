<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rajasthan PYQ Quiz</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f9fafb; }
    header { background: #1e3a8a; color: white; padding: 16px; text-align: center; }
    .container { max-width: 800px; margin: auto; padding: 20px; }
    .category, .paper, .question { margin: 16px 0; padding: 16px; border-radius: 8px; background: white; box-shadow: 0 2px 6px rgba(0,0,0,0.1); }
    button { display: block; margin: 8px 0; padding: 10px 14px; border: none; border-radius: 6px; background: #2563eb; color: white; cursor: pointer; width: 100%; text-align: left; }
    button:hover { background: #1d4ed8; }
    .correct { background: #16a34a !important; }
    .wrong { background: #dc2626 !important; }
  </style>
</head>
<body>
  <header>
    <h1>Rajasthan Previous Year Questions Quiz</h1>
  </header>
  <div class="container" id="app">
    <!-- Content will be injected here by JavaScript -->
  </div>

  <script>
    // Sample data structure
    const quizData = {
      "2020": {
        "RPSC 2nd Grade GK": [
          {
            question: "Who was the first woman Prime Minister of India?",
            options: ["Indira Gandhi", "Sarojini Naidu", "Pratibha Patil", "Sonia Gandhi"],
            answer: 0
          },
          {
            question: "In which year did Rajasthan come into existence?",
            options: ["1947", "1948", "1949", "1950"],
            answer: 2
          }
        ],
        "RPSC AEN Civil": [
          {
            question: "What is the unit of Force?",
            options: ["Joule", "Newton", "Pascal", "Watt"],
            answer: 1
          }
        ]
      },
      "2021": {
        "RPSC 1st Grade": [
          {
            question: "Which river is called 'Sorrow of Bihar'?",
            options: ["Ganga", "Kosi", "Yamuna", "Son"],
            answer: 1
          }
        ]
      }
    };

    const app = document.getElementById('app');

    function loadYears() {
      app.innerHTML = '<h2>Select Year</h2>';
      Object.keys(quizData).forEach(year => {
        const div = document.createElement('div');
        div.className = 'category';
        div.innerHTML = `<button onclick="loadPapers('${year}')">${year}</button>`;
        app.appendChild(div);
      });
    }

    function loadPapers(year) {
      app.innerHTML = `<h2>${year} - Select Paper</h2>`;
      Object.keys(quizData[year]).forEach(paper => {
        const div = document.createElement('div');
        div.className = 'paper';
        div.innerHTML = `<button onclick="loadQuestions('${year}','${paper}')">${paper}</button>`;
        app.appendChild(div);
      });
    }

    function loadQuestions(year, paper) {
      app.innerHTML = `<h2>${paper} (${year})</h2>`;
      quizData[year][paper].forEach((q, index) => {
        const div = document.createElement('div');
        div.className = 'question';
        let html = `<p><strong>Q${index+1}:</strong> ${q.question}</p>`;
        q.options.forEach((opt, i) => {
          html += `<button onclick="checkAnswer(this, ${i}, ${q.answer})">${opt}</button>`;
        });
        div.innerHTML = html;
        app.appendChild(div);
      });
    }

    function checkAnswer(btn, selected, correct) {
      if (selected === correct) {
        btn.classList.add('correct');
      } else {
        btn.classList.add('wrong');
      }
    }

    // Load initial years
    loadYears();
  </script>
</body>
</html>
