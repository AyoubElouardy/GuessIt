<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>GuessIt.com</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, system-ui, sans-serif;
        }

        body {
            min-height: 100vh;
            background: linear-gradient(145deg, #0b1120 0%, #1a2639 100%);
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 1.5rem;
            color: #f0f4ff;
        }

        header {
            width: 100%;
            max-width: 1000px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.8rem;
            margin-bottom: 2rem;
        }

        header h1 {
            font-size: 2.8rem;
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
            padding: 0.4rem;
            border-radius: 60px;
            backdrop-filter: blur(6px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        .tab {
            padding: 0.6rem 1.8rem;
            border: none;
            border-radius: 40px;
            background: transparent;
            color: #b0bedd;
            font-weight: 600;
            font-size: 1rem;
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

        main {
            width: 100%;
            max-width: 1000px;
            flex: 1;
        }

        #game {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(12px);
            border-radius: 40px;
            padding: 2rem 2rem 2.5rem;
            border: 1px solid rgba(255, 255, 255, 0.08);
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
            text-align: center;
        }

        .scoreboard {
            display: flex;
            justify-content: center;
            gap: 2.5rem;
            font-size: 1rem;
            font-weight: 500;
            color: #b0bedd;
            margin-bottom: 1.5rem;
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
            font-size: 1.8rem;
            font-weight: 700;
            margin-bottom: 2rem;
            color: #e8edff;
        }

        .options-container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 2.5rem;
            margin-bottom: 2rem;
        }

        .option {
            background: rgba(255, 255, 255, 0.04);
            border-radius: 28px;
            padding: 1.5rem 1rem 1.8rem;
            width: 200px;
            transition: all 0.3s ease;
            border: 2px solid transparent;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.6rem;
        }

        .option:hover:not(.disabled) {
            background: rgba(255, 255, 255, 0.08);
            transform: translateY(-6px);
            border-color: rgba(255, 255, 255, 0.15);
        }

        .option img {
            width: 130px;
            height: 130px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid rgba(255, 255, 255, 0.15);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            transition: 0.3s;
            background: #1f2a3f;
        }

        .option .name {
            font-size: 1.1rem;
            font-weight: 600;
            color: #f0f4ff;
        }

        .option .select-btn {
            background: #f39b7b;
            border: none;
            color: #0b1120;
            font-weight: 700;
            padding: 0.5rem 1.8rem;
            border-radius: 40px;
            font-size: 0.9rem;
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

        .option.reveal-correct {
            border-color: #4ade80;
            background: rgba(74, 222, 128, 0.05);
        }

        .option .result-badge {
            font-size: 0.85rem;
            font-weight: 600;
            margin-top: 0.2rem;
        }

        .option .result-badge.correct-text {
            color: #4ade80;
        }

        .option .result-badge.wrong-text {
            color: #f87171;
        }

        #result-message {
            font-size: 1.2rem;
            font-weight: 600;
            min-height: 2.8rem;
            margin-top: 0.2rem;
            margin-bottom: 1.2rem;
        }

        #next-btn {
            background: rgba(255, 255, 255, 0.06);
            border: 1px solid rgba(255, 255, 255, 0.15);
            color: #f0f4ff;
            padding: 0.7rem 2.8rem;
            border-radius: 60px;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: 0.3s;
            letter-spacing: 0.5px;
        }

        #next-btn:hover {
            background: rgba(255, 255, 255, 0.12);
            transform: scale(1.02);
        }

        footer {
            margin-top: 2.5rem;
            color: #556688;
            font-size: 0.85rem;
            letter-spacing: 0.3px;
        }

        /* Responsive */
        @media (max-width: 700px) {
            header h1 {
                font-size: 2.2rem;
            }
            .tab {
                padding: 0.4rem 1.2rem;
                font-size: 0.9rem;
            }
            #game {
                padding: 1.5rem 1rem;
            }
            .options-container {
                gap: 1.5rem;
            }
            .option {
                width: 160px;
                padding: 1rem 0.8rem;
            }
            .option img {
                width: 100px;
                height: 100px;
            }
            #question {
                font-size: 1.4rem;
            }
            .scoreboard {
                gap: 1.2rem;
                font-size: 0.9rem;
                flex-wrap: wrap;
            }
        }

        @media (max-width: 450px) {
            .option {
                width: 140px;
            }
            .option img {
                width: 80px;
                height: 80px;
            }
            .tab-bar {
                gap: 0.2rem;
                padding: 0.2rem;
            }
            .tab {
                padding: 0.3rem 0.9rem;
                font-size: 0.8rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>guessit.com</h1>
        <div class="tab-bar">
            <button class="tab active" data-category="sport">⚽ Sport</button>
            <button class="tab" data-category="business">💼 Business</button>
            <button class="tab" data-category="famous">🌟 Famous</button>
        </div>
    </header>

    <main>
        <section id="game">
            <div class="scoreboard">
                <span>🏆 Aciertos: <strong id="score-count">0</strong></span>
                <span>🎯 Rondas: <strong id="rounds-count">0</strong></span>
            </div>

            <div id="question">¿Quién tiene mayor valor?</div>

            <div class="options-container" id="options-container">
                <!-- Las opciones se generan con JS -->
            </div>

            <div id="result-message"></div>
            <button id="next-btn">Siguiente ➜</button>
        </section>
    </main>

    <footer>© 2026 GuessIt.com — Adivina quién tiene más valor</footer>

    <script>
        // --------------------------------------------------------------
        //  DATOS
        // --------------------------------------------------------------
        const categoriesData = {
            sport: {
                label: 'Sport',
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
        let currentCategory = 'sport';
        let currentItems = [];
        let roundItems = []; // dos objetos para la ronda actual
        let score = 0;
        let rounds = 0;
        let isAnswered = false;
        let correctIndex = -1;

        // --------------------------------------------------------------
        //  DOM REFS
        // --------------------------------------------------------------
        const optionsContainer = document.getElementById('options-container');
        const questionEl = document.getElementById('question');
        const resultMessage = document.getElementById('result-message');
        const scoreSpan = document.getElementById('score-count');
        const roundsSpan = document.getElementById('rounds-count');
        const nextBtn = document.getElementById('next-btn');
        const tabs = document.querySelectorAll('.tab');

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
        //  RENDER
        // --------------------------------------------------------------
        function renderRound() {
            const [a, b] = roundItems;
            correctIndex = a.value > b.value ? 0 : 1;

            // Limpiar contenedor
            optionsContainer.innerHTML = '';

            // Construir opciones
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

            // Eventos a los botones
            document.querySelectorAll('.select-btn').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    if (isAnswered) return;
                    const idx = parseInt(e.target.dataset.index);
                    handleSelection(idx);
                });
            });

            // Resetear mensaje
            resultMessage.textContent = '';
            isAnswered = false;

            // Habilitar botón siguiente (visible, pero se puede usar después de responder)
            nextBtn.style.display = 'inline-block';
            nextBtn.disabled = true;
            nextBtn.style.opacity = '0.5';
        }

        function handleSelection(selectedIndex) {
            if (isAnswered) return;
            isAnswered = true;
            rounds++;
            const isCorrect = (selectedIndex === correctIndex);
            if (isCorrect) score++;

            // Actualizar marcadores
            scoreSpan.textContent = score;
            roundsSpan.textContent = rounds;

            // Deshabilitar todos los botones
            document.querySelectorAll('.select-btn').forEach(b => b.disabled = true);

            // Marcar opciones
            const options = document.querySelectorAll('.option');
            options.forEach((opt, idx) => {
                const btn = opt.querySelector('.select-btn');
                btn.disabled = true;
                if (idx === correctIndex) {
                    opt.classList.add('correct');
                    // Añadir badge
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
                } else {
                    // opción no seleccionada y no correcta, pero revelamos la correcta si no se eligió
                    if (idx !== selectedIndex && idx !== correctIndex) {
                        // no añadir badge
                    }
                }
                // Añadir clase disabled para estilo
                opt.classList.add('disabled');
            });

            // Si el usuario seleccionó incorrectamente, la opción correcta ya tiene badge, pero no tiene el badge de "correcto" si no se seleccionó? Ya lo tiene.
            // Mostrar mensaje global
            if (isCorrect) {
                resultMessage.innerHTML = '🎉 ¡Correcto! Has acertado.';
            } else {
                const correctName = roundItems[correctIndex].name;
                resultMessage.innerHTML = `❌ Fallaste. La respuesta correcta era <strong>${correctName}</strong>.`;
            }

            // Habilitar botón siguiente
            nextBtn.disabled = false;
            nextBtn.style.opacity = '1';
        }

        function nextRound() {
            // Generar nuevos dos items de la categoría actual
            roundItems = getTwoRandomItems(currentItems);
            renderRound();
        }

        // --------------------------------------------------------------
        //  CAMBIAR CATEGORÍA
        // --------------------------------------------------------------
        function loadCategory(categoryKey) {
            currentCategory = categoryKey;
            currentItems = categoriesData[categoryKey].items;
            // Reiniciar puntuación y rondas
            score = 0;
            rounds = 0;
            scoreSpan.textContent = '0';
            roundsSpan.textContent = '0';

            // Generar primera ronda
            roundItems = getTwoRandomItems(currentItems);
            renderRound();

            // Actualizar pestañas
            tabs.forEach(tab => {
                tab.classList.toggle('active', tab.dataset.category === categoryKey);
            });

            // Cambiar pregunta según categoría
            const label = categoriesData[categoryKey].label;
            questionEl.textContent = `¿Quién tiene mayor valor en ${label}?`;
        }

        // --------------------------------------------------------------
        //  EVENTOS
        // --------------------------------------------------------------
        tabs.forEach(tab => {
            tab.addEventListener('click', () => {
                const cat = tab.dataset.category;
                if (cat !== currentCategory) {
                    loadCategory(cat);
                }
            });
        });

        nextBtn.addEventListener('click', nextRound);

        // --------------------------------------------------------------
        //  INICIO
        // --------------------------------------------------------------
        loadCategory('sport');
    </script>
</body>
</html>
