<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>GuessIt.com</title>
  <style>
    /* Reset y fullscreen */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Roboto, system-ui, sans-serif;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #0b1120;
      color: #f0f4ff;
    }

    #app {
      width: 100vw;
      height: 100vh;
      display: flex;
      flex-direction: column;
      background: linear-gradient(145deg, #0b1120 0%, #1a2639 100%);
      padding: 1rem;
      overflow: hidden;
    }

    /* Header */
    header {
      flex-shrink: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0.6rem;
      padding-bottom: 0.6rem;
    }

    header h1 {
      font-size: clamp(2rem, 6vw, 3.5rem);
      font-weight: 800;
      letter-spacing: 2px;
      background: linear-gradient(135deg, #f9d976, #f39b7b);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      text-shadow: 0 0 30px rgba(243, 155, 123, 0.2);
    }

    .tab-bar {
      display: flex;
      gap: 0.5rem;
      background: rgba(255, 255, 255, 0.06);
      padding: 0.3rem;
      border-radius: 60px;
      backdrop-filter: blur(6px);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    .tab {
      padding: 0.5rem 1.5rem;
      border: none;
      border-radius: 40px;
      background: transparent;
      color: #b0bedd;
      font-weight: 600;
      font-size: clamp(0.8rem, 1.5vw, 1.1rem);
      cursor: pointer;
      transition: all 0.3s ease;
      letter-spacing: 0.5px;
    }

    .tab:hover {
      color: #fff;
      background: rgba(255, 255, 255, 0.05);
    }

    .tab.active {
      background: #f39b7b;
      color: #0b1120;
      box-shadow: 0 4px 20px rgba(243, 155, 123, 0.35);
    }

    /* Contenido principal: ocupa todo el espacio restante */
    main {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      min-height: 0;
      width: 100%;
    }

    /* Pantallas */
    .screen {
      display: none;
      width: 100%;
      max-width: 1000px;
      height: 100%;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 0.5rem;
    }

    .screen.active {
      display: flex;
    }

    /* Pantalla de bienvenida */
    #welcome-screen {
      gap: 2rem;
    }

    #welcome-screen h2 {
      font-size: clamp(1.8rem, 4vw, 3rem);
      font-weight: 600;
      text-align: center;
      color: #e8edff;
    }

    .welcome-grid {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 2rem;
    }

    .welcome-btn {
      background: rgba(255, 255, 255, 0.06);
      border: 2px solid rgba(255, 255, 255, 0.1);
      border-radius: 50px;
      padding: 1.2rem 2.8rem;
      font-size: clamp(1.4rem, 3vw, 2.2rem);
      font-weight: 700;
      color: #f0f4ff;
      cursor: pointer;
      transition: all 0.3s ease;
      backdrop-filter: blur(4px);
      min-width: 180px;
      text-align: center;
      box-shadow: 0 8px 30px rgba(0, 0, 0, 0.3);
    }

    .welcome-btn:hover {
      background: rgba(255, 255, 255, 0.12);
      border-color: #f39b7b;
      transform: translateY(-6px) scale(1.02);
      box-shadow: 0 15px 40px rgba(243, 155, 123, 0.2);
    }

    .welcome-btn .icon {
      display: block;
      font-size: clamp(2.5rem, 5vw, 4rem);
      margin-bottom: 0.3rem;
    }

    /* Pantalla de selección de subcategoría (para Sport) */
    #subcategory-screen {
      gap: 1.5rem;
    }

    #subcategory-screen h2 {
      font-size: clamp(1.5rem, 4vw, 2.5rem);
      font-weight: 600;
      color: #e8edff;
      text-align: center;
    }

    .subcategory-grid {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 1.5rem;
      margin-top: 1rem;
    }

    .subcategory-btn {
      background: rgba(255, 255, 255, 0.06);
      border: 2px solid rgba(255, 255, 255, 0.08);
      border-radius: 40px;
      padding: 0.8rem 2rem;
      font-size: clamp(1rem, 2vw, 1.4rem);
      font-weight: 700;
      color: #f0f4ff;
      cursor: pointer;
      transition: all 0.3s ease;
      backdrop-filter: blur(4px);
      min-width: 140px;
      text-align: center;
    }

    .subcategory-btn:hover {
      background: rgba(255, 255, 255, 0.12);
      border-color: #f39b7b;
      transform: translateY(-4px);
      box-shadow: 0 10px 30px rgba(243, 155, 123, 0.15);
    }

    /* Pantalla de juego */
    #game-screen {
      gap: 0.5rem;
    }

    .scoreboard {
      display: flex;
      justify-content: center;
      gap: 2.5rem;
      font-size: clamp(0.9rem, 1.5vw, 1.1rem);
      font-weight: 500;
      color: #b0bedd;
      margin-bottom: 0.5rem;
      flex-wrap: wrap;
    }

    .scoreboard span {
      background: rgba(255, 255, 255, 0.04);
      padding: 0.3rem 1.2rem;
      border-radius: 40px;
      border: 1px solid rgba(255, 255, 255, 0.04);
    }

    .scoreboard strong {
      color: #f0f4ff;
      font-weight: 700;
    }

    #question {
      font-size: clamp(1.2rem, 3vw, 2.2rem);
      font-weight: 700;
      margin-bottom: 0.8rem;
      color: #e8edff;
      text-align: center;
    }

    .options-container {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: clamp(1rem, 3vw, 2.5rem);
      margin-bottom: 0.8rem;
      width: 100%;
    }

    .option {
      background: rgba(255, 255, 255, 0.04);
      border-radius: 28px;
      padding: 1rem 0.8rem 1.2rem;
      width: clamp(140px, 20vw, 220px);
      transition: all 0.3s ease;
      border: 2px solid transparent;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0.4rem;
    }

    .option:hover:not(.disabled) {
      background: rgba(255, 255, 255, 0.08);
      transform: translateY(-4px);
      border-color: rgba(255, 255, 255, 0.15);
    }

    .option img {
      width: clamp(80px, 12vw, 130px);
      height: clamp(80px, 12vw, 130px);
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid rgba(255, 255, 255, 0.15);
      box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
      transition: 0.3s;
      background: #1f2a3f;
    }

    .option .name {
      font-size: clamp(0.9rem, 1.2vw, 1.1rem);
      font-weight: 600;
      color: #f0f4ff;
      text-align: center;
    }

    .option .select-btn {
      background: #f39b7b;
      border: none;
      color: #0b1120;
      font-weight: 700;
      padding: 0.4rem 1.2rem;
      border-radius: 40px;
      font-size: clamp(0.7rem, 1vw, 0.9rem);
      cursor: pointer;
      transition: 0.2s;
      letter-spacing: 0.3px;
      box-shadow: 0 4px 15px rgba(243, 155, 123, 0.25);
    }

    .option .select-btn:hover:not(:disabled) {
      background: #f7b094;
      transform: scale(1.04);
    }

    .option .select-btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
      transform: none;
      box-shadow: none;
    }

    .option.correct {
      border-color: #4ade80;
      background: rgba(74, 222, 128, 0.08);
    }

    .option.wrong {
      border-color: #f87171;
      background: rgba(248, 113, 113, 0.08);
    }

    .option .result-badge {
      font-size: clamp(0.7rem, 1vw, 0.85rem);
      font-weight: 600;
      margin-top: 0.1rem;
    }

    .option .result-badge.correct-text {
      color: #4ade80;
    }

    .option .result-badge.wrong-text {
      color: #f87171;
    }

    #result-message {
      font-size: clamp(1rem, 1.8vw, 1.4rem);
      font-weight: 600;
      min-height: 2.2rem;
      text-align: center;
    }

    #next-btn {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.15);
      color: #f0f4ff;
      padding: 0.6rem 2.5rem;
      border-radius: 60px;
      font-weight: 600;
      font-size: clamp(0.9rem, 1.2vw, 1rem);
      cursor: pointer;
      transition: 0.3s;
      letter-spacing: 0.5px;
      margin-top: 0.2rem;
    }

    #next-btn:hover {
      background: rgba(255, 255, 255, 0.12);
      transform: scale(1.02);
    }

    footer {
      flex-shrink: 0;
      text-align: center;
      color: #556688;
      font-size: clamp(0.6rem, 0.8vw, 0.85rem);
      padding-top: 0.4rem;
      letter-spacing: 0.3px;
    }

    /* Responsive */
    @media (max-width: 600px) {
      .welcome-grid {
        gap: 1rem;
      }
      .welcome-btn {
        min-width: 130px;
        padding: 0.8rem 1.5rem;
        font-size: 1.2rem;
      }
      .subcategory-grid {
        gap: 0.8rem;
      }
      .subcategory-btn {
        min-width: 100px;
        padding: 0.6rem 1rem;
        font-size: 0.9rem;
      }
      .option {
        width: 140px;
        padding: 0.8rem 0.5rem;
      }
      .option img {
        width: 80px;
        height: 80px;
      }
      .scoreboard {
        gap: 1rem;
        font-size: 0.8rem;
      }
      .tab {
        padding: 0.3rem 1rem;
        font-size: 0.75rem;
      }
    }

    @media (max-width: 400px) {
      .option {
        width: 120px;
      }
      .option img {
        width: 70px;
        height: 70px;
      }
    }
  </style>
</head>
<body>
  <div id="app">
    <header>
      <h1>guessit.com</h1>
      <div class="tab-bar">
        <button class="tab" data-category="sport">⚽ Sport</button>
        <button class="tab" data-category="business">💼 Business</button>
        <button class="tab" data-category="famous">🌟 Famous</button>
      </div>
    </header>

    <main>
      <!-- Pantalla de bienvenida -->
      <div id="welcome-screen" class="screen active">
        <h2>Elige una categoría</h2>
        <div class="welcome-grid">
          <button class="welcome-btn" data-category="sport">
            <span class="icon">⚽</span> Sport
          </button>
          <button class="welcome-btn" data-category="business">
            <span class="icon">💼</span> Business
          </button>
          <button class="welcome-btn" data-category="famous">
            <span class="icon">🌟</span> Famous
          </button>
        </div>
      </div>

      <!-- Pantalla de selección de subcategoría (solo para Sport) -->
      <div id="subcategory-screen" class="screen">
        <h2>Elige un deporte</h2>
        <div class="subcategory-grid">
          <button class="subcategory-btn" data-sport="football">⚽ Fútbol</button>
          <button class="subcategory-btn" data-sport="basketball">🏀 Baloncesto</button>
          <button class="subcategory-btn" data-sport="icehockey">🏒 Hockey Hielo</button>
        </div>
      </div>

      <!-- Pantalla de juego -->
      <div id="game-screen" class="screen">
        <div class="scoreboard">
          <span>🏆 Aciertos: <strong id="score-count">0</strong></span>
          <span>🎯 Rondas: <strong id="rounds-count">0</strong></span>
        </div>
        <div id="question">¿Quién tiene mayor valor?</div>
        <div class="options-container" id="options-container"></div>
        <div id="result-message"></div>
        <button id="next-btn">Siguiente ➜</button>
      </div>
    </main>

    <footer>© 2026 GuessIt.com — Adivina quién tiene más valor</footer>
  </div>

  <script>
    // --------------------------------------------------------------
    //  DATOS CON SUBCATEGORÍAS PARA SPORT
    // --------------------------------------------------------------
    const categoriesData = {
      sport: {
        label: 'Sport',
        subcategories: {
          football: {
            label: 'Fútbol',
            items: [
              { name: 'Lionel Messi', value: 100, image: 'https://upload.wikimedia.org/wikipedia/commons/b/b4/Lionel-Messi-Argentina-2022-FIFA-World-Cup_%28cropped%29.jpg' },
              { name: 'Cristiano Ronaldo', value: 75, image: 'https://upload.wikimedia.org/wikipedia/commons/8/8c/Cristiano_Ronaldo_2018.jpg' },
              { name: 'Kylian Mbappé', value: 180, image: 'https://upload.wikimedia.org/wikipedia/commons/6/6f/Kylian_Mbapp%C3%A9_2018.jpg' },
              { name: 'Neymar Jr.', value: 90, image: 'https://upload.wikimedia.org/wikipedia/commons/3/3b/Neymar_2018.jpg' },
              { name: 'Robert Lewandowski', value: 60, image: 'https://upload.wikimedia.org/wikipedia/commons/6/6a/Robert_Lewandowski_2022.jpg' },
              { name: 'Kevin De Bruyne', value: 120, image: 'https://upload.wikimedia.org/wikipedia/commons/6/62/Kevin_De_Bruyne_2018.jpg' },
              { name: 'Virgil van Dijk', value: 70, image: 'https://upload.wikimedia.org/wikipedia/commons/2/2b/Virgil_van_Dijk_2018.jpg' },
              { name: 'Mohamed Salah', value: 100, image: 'https://upload.wikimedia.org/wikipedia/commons/5/5c/Mohamed_Salah_2018.jpg' }
            ]
          },
          basketball: {
            label: 'Baloncesto',
            items: [
              { name: 'LeBron James', value: 100, image: 'https://upload.wikimedia.org/wikipedia/commons/c/cf/LeBron_James_2023_%28cropped%29.jpg' },
              { name: 'Michael Jordan', value: 80, image: 'https://upload.wikimedia.org/wikipedia/commons/a/a1/Michael_Jordan_in_2014.jpg' },
              { name: 'Stephen Curry', value: 160, image: 'https://upload.wikimedia.org/wikipedia/commons/0/02/Stephen_Curry_2021.jpg' },
              { name: 'Kevin Durant', value: 140, image: 'https://upload.wikimedia.org/wikipedia/commons/4/4f/Kevin_Durant_2023.jpg' },
              { name: 'Giannis Antetokounmpo', value: 120, image: 'https://upload.wikimedia.org/wikipedia/commons/6/6a/Giannis_Antetokounmpo_2021.jpg' },
              { name: 'Kobe Bryant', value: 70, image: 'https://upload.wikimedia.org/wikipedia/commons/2/2a/Kobe_Bryant_2014.jpg' },
              { name: 'Shaquille O\'Neal', value: 60, image: 'https://upload.wikimedia.org/wikipedia/commons/0/04/Shaquille_O%27Neal_2022.jpg' },
              { name: 'Luka Dončić', value: 110, image: 'https://upload.wikimedia.org/wikipedia/commons/2/2e/Luka_Don%C4%8Di%C4%87_2021.jpg' }
            ]
          },
          icehockey: {
            label: 'Hockey Hielo',
            items: [
              { name: 'Wayne Gretzky', value: 150, image: 'https://upload.wikimedia.org/wikipedia/commons/0/02/Wayne_Gretzky_2012.jpg' },
              { name: 'Sidney Crosby', value: 100, image: 'https://upload.wikimedia.org/wikipedia/commons/8/8e/Sidney_Crosby_2022.jpg' },
              { name: 'Alex Ovechkin', value: 110, image: 'https://upload.wikimedia.org/wikipedia/commons/3/3c/Alex_Ovechkin_2023.jpg' },
              { name: 'Connor McDavid', value: 140, image: 'https://upload.wikimedia.org/wikipedia/commons/0/0f/Connor_McDavid_2022.jpg' },
              { name: 'Mario Lemieux', value: 90, image: 'https://upload.wikimedia.org/wikipedia/commons/2/2f/Mario_Lemieux_2017.jpg' },
              { name: 'Patrick Kane', value: 80, image: 'https://upload.wikimedia.org/wikipedia/commons/9/9d/Patrick_Kane_2022.jpg' },
              { name: 'Nathan MacKinnon', value: 95, image: 'https://upload.wikimedia.org/wikipedia/commons/2/2c/Nathan_MacKinnon_2022.jpg' },
              { name: 'Auston Matthews', value: 105, image: 'https://upload.wikimedia.org/wikipedia/commons/1/1a/Auston_Matthews_2022.jpg' }
            ]
          }
        }
      },
      business: {
        label: 'Business',
        items: [
          { name: 'Elon Musk', value: 200, image: 'https://upload.wikimedia.org/wikipedia/commons/8/85/Elon_Musk_Royal_Society_%28crop1%29.jpg' },
          { name: 'Jeff Bezos', value: 180, image: 'https://upload.wikimedia.org/wikipedia/commons/6/6c/Jeff_Bezos_2016.jpg' },
          { name: 'Bernard Arnault', value: 210, image: 'https://upload.wikimedia.org/wikipedia/commons/1/1a/Bernard_Arnault_%28cropped%29.jpg' },
          { name: 'Bill Gates', value: 130, image: 'https://upload.wikimedia.org/wikipedia/commons/a/a8/Bill_Gates_2017_%28cropped%29.jpg' },
          { name: 'Warren Buffett', value: 110, image: 'https://upload.wikimedia.org/wikipedia/commons/8/8a/Warren_Buffett_2015.jpg' },
          { name: 'Mark Zuckerberg', value: 100, image: 'https://upload.wikimedia.org/wikipedia/commons/1/18/Mark_Zuckerberg_F8_2019_Keynote_%28cropped%29.jpg' },
          { name: 'Amancio Ortega', value: 80, image: 'https://upload.wikimedia.org/wikipedia/commons/2/2b/Amancio_Ortega_2015.jpg' },
          { name: 'Larry Ellison', value: 90, image: 'https://upload.wikimedia.org/wikipedia/commons/3/3d/Larry_Ellison_2015.jpg' }
        ]
      },
      famous: {
        label: 'Famous',
        items: [
          { name: 'Dwayne Johnson', value: 800, image: 'https://upload.wikimedia.org/wikipedia/commons/1/1f/Dwayne_Johnson_2014_%28cropped%29.jpg' },
          { name: 'Taylor Swift', value: 740, image: 'https://upload.wikimedia.org/wikipedia/commons/1/1a/Taylor_Swift_at_2023_MTV_Video_Music_Awards_%283%29.jpg' },
          { name: 'Rihanna', value: 1700, image: 'https://upload.wikimedia.org/wikipedia/commons/7/7f/Rihanna_2018.jpg' },
          { name: 'Kanye West', value: 1800, image: 'https://upload.wikimedia.org/wikipedia/commons/1/1d/Kanye_West_2015.jpg' },
          { name: 'Jay-Z', value: 1400, image: 'https://upload.wikimedia.org/wikipedia/commons/0/0b/Jay-Z_%40_2011_MTV_Video_Music_Awards.jpg' },
          { name: 'Oprah Winfrey', value: 2600, image: 'https://upload.wikimedia.org/wikipedia/commons/4/4e/Oprah_Winfrey_2014.jpg' },
          { name: 'George Clooney', value: 500, image: 'https://upload.wikimedia.org/wikipedia/commons/8/86/George_Clooney_2016.jpg' },
          { name: 'Shah Rukh Khan', value: 600, image: 'https://upload.wikimedia.org/wikipedia/commons/6/6d/Shah_Rukh_Khan_2017.jpg' }
        ]
      }
    };

    // --------------------------------------------------------------
    //  ESTADO
    // --------------------------------------------------------------
    let currentCategory = null;
    let currentSubcategory = null;
    let currentItems = [];
    let roundItems = [];
    let score = 0;
    let rounds = 0;
    let isAnswered = false;
    let correctIndex = -1;

    // --------------------------------------------------------------
    //  DOM REFS
    // --------------------------------------------------------------
    const tabs = document.querySelectorAll('.tab');
    const welcomeScreen = document.getElementById('welcome-screen');
    const subcategoryScreen = document.getElementById('subcategory-screen');
    const gameScreen = document.getElementById('game-screen');
    const optionsContainer = document.getElementById('options-container');
    const questionEl = document.getElementById('question');
    const resultMessage = document.getElementById('result-message');
    const scoreSpan = document.getElementById('score-count');
    const roundsSpan = document.getElementById('rounds-count');
    const nextBtn = document.getElementById('next-btn');
    const subBtns = document.querySelectorAll('.subcategory-btn');
    const welcomeBtns = document.querySelectorAll('.welcome-btn');

    // --------------------------------------------------------------
    //  FUNCIONES AUXILIARES
    // --------------------------------------------------------------
    function shuffleArray(arr) {
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    function getTwoRandomItems(items) {
      const shuffled = shuffleArray([...items]);
      return [shuffled[0], shuffled[1]];
    }

    // --------------------------------------------------------------
    //  RENDER JUEGO
    // --------------------------------------------------------------
    function renderRound() {
      const [a, b] = roundItems;
      correctIndex = a.value > b.value ? 0 : 1;

      optionsContainer.innerHTML = '';

      [a, b].forEach((item, idx) => {
        const div = document.createElement('div');
        div.className = 'option';
        div.dataset.index = idx;

        const img = document.createElement('img');
        img.src = item.image;
        img.alt = item.name;
        img.loading = 'lazy';
        img.onerror = function() {
          this.src = 'https://ui-avatars.com/api/?name=' + encodeURIComponent(item.name) + '&size=130&background=1a2639&color=f39b7b';
        };

        const nameP = document.createElement('p');
        nameP.className = 'name';
        nameP.textContent = item.name;

        const btn = document.createElement('button');
        btn.className = 'select-btn';
        btn.textContent = 'Seleccionar';
        btn.dataset.index = idx;

        div.appendChild(img);
        div.appendChild(nameP);
        div.appendChild(btn);
        optionsContainer.appendChild(div);
      });

      document.querySelectorAll('.select-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
          if (isAnswered) return;
          const idx = parseInt(e.target.dataset.index);
          handleSelection(idx);
        });
      });

      resultMessage.textContent = '';
      isAnswered = false;
      nextBtn.disabled = true;
      nextBtn.style.opacity = '0.5';
    }

    function handleSelection(selectedIndex) {
      if (isAnswered) return;
      isAnswered = true;
      rounds++;
      const isCorrect = (selectedIndex === correctIndex);
      if (isCorrect) score++;

      scoreSpan.textContent = score;
      roundsSpan.textContent = rounds;

      document.querySelectorAll('.select-btn').forEach(b => b.disabled = true);

      const options = document.querySelectorAll('.option');
      options.forEach((opt, idx) => {
        const btn = opt.querySelector('.select-btn');
        btn.disabled = true;
        if (idx === correctIndex) {
          opt.classList.add('correct');
          const badge = document.createElement('div');
          badge.className = 'result-badge correct-text';
          badge.textContent = '✅ Correcto';
          opt.appendChild(badge);
        } else if (idx === selectedIndex && !isCorrect) {
          opt.classList.add('wrong');
          const badge = document.createElement('div');
          badge.className = 'result-badge wrong-text';
          badge.textContent = '❌ Incorrecto';
          opt.appendChild(badge);
        }
        opt.classList.add('disabled');
      });

      if (isCorrect) {
        resultMessage.innerHTML = '🎉 ¡Correcto! Has acertado.';
      } else {
        const correctName = roundItems[correctIndex].name;
        resultMessage.innerHTML = `❌ Fallaste. La respuesta correcta era <strong>${correctName}</strong>.`;
      }

      nextBtn.disabled = false;
      nextBtn.style.opacity = '1';
    }

    function nextRound() {
      roundItems = getTwoRandomItems(currentItems);
      renderRound();
    }

    // --------------------------------------------------------------
    //  CAMBIAR CATEGORÍA / SUBCATEGORÍA
    // --------------------------------------------------------------
    function startGameWithItems(items, categoryLabel) {
      currentItems = items;
      score = 0;
      rounds = 0;
      scoreSpan.textContent = '0';
      roundsSpan.textContent = '0';
      roundItems = getTwoRandomItems(currentItems);
      renderRound();
      questionEl.textContent = `¿Quién tiene mayor valor en ${categoryLabel}?`;
      // Mostrar pantalla de juego
      welcomeScreen.classList.remove('active');
      subcategoryScreen.classList.remove('active');
      gameScreen.classList.add('active');
    }

    function loadCategory(categoryKey) {
      currentCategory = categoryKey;
      // Actualizar pestañas
      tabs.forEach(tab => {
        tab.classList.toggle('active', tab.dataset.category === categoryKey);
      });

      // Ocultar welcome
      welcomeScreen.classList.remove('active');

      if (categoryKey === 'sport') {
        // Mostrar pantalla de selección de subcategoría
        gameScreen.classList.remove('active');
        subcategoryScreen.classList.add('active');
        return;
      }

      // Business o Famous
      const data = categoriesData[categoryKey];
      if (data && data.items) {
        startGameWithItems(data.items, data.label);
      }
    }

    function loadSubcategory(sportKey) {
      const sportData = categoriesData.sport.subcategories[sportKey];
      if (sportData) {
        currentSubcategory = sportKey;
        startGameWithItems(sportData.items, sportData.label);
      }
    }

    // --------------------------------------------------------------
    //  EVENTOS
    // --------------------------------------------------------------
    // Botones de bienvenida
    welcomeBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        const cat = btn.dataset.category;
        loadCategory(cat);
      });
    });

    // Pestañas superiores
    tabs.forEach(tab => {
      tab.addEventListener('click', () => {
        const cat = tab.dataset.category;
        if (cat !== currentCategory) {
          loadCategory(cat);
        }
      });
    });

    // Botones de subcategoría
    subBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        const sport = btn.dataset.sport;
        loadSubcategory(sport);
      });
    });

    // Botón siguiente
    nextBtn.addEventListener('click', nextRound);

    // --------------------------------------------------------------
    //  INICIO: mostrar pantalla de bienvenida
    // --------------------------------------------------------------
    // Aseguramos que solo welcome esté activa
    welcomeScreen.classList.add('active');
    subcategoryScreen.classList.remove('active');
    gameScreen.classList.remove('active');
    // Ninguna pestaña activa
    tabs.forEach(tab => tab.classList.remove('active'));
    currentCategory = null;
  </script>
</body>
</html>
