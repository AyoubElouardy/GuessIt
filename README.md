<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>GuessIt - Juega Juegos de Adivinanzas y Trivia Gratis</title>
    <style>
        /* Reset & base */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            min-height: 100vh;
            background: radial-gradient(circle at 20% 30%, #1a1a2e, #0f0f1a);
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 16px;
        }

        .app {
            max-width: 560px;
            width: 100%;
            background: rgba(255, 255, 255, 0.06);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border-radius: 48px 48px 32px 32px;
            padding: 24px 22px 32px;
            box-shadow: 0 25px 50px -8px rgba(0, 0, 0, 0.8), inset 0 1px 0 rgba(255, 255, 255, 0.08);
            border: 1px solid rgba(255, 255, 255, 0.04);
            transition: all 0.2s;
        }

        /* Header */
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
            gap: 8px 0;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 6px;
            font-weight: 800;
            font-size: 1.5rem;
            letter-spacing: -0.5px;
            color: #fff;
            text-shadow: 0 2px 12px rgba(99, 102, 241, 0.3);
        }

        .logo span {
            background: linear-gradient(135deg, #818cf8, #a78bfa);
            padding: 2px 12px 2px 10px;
            border-radius: 40px;
            font-size: 0.9rem;
            color: #fff;
        }

        .stats {
            display: flex;
            align-items: center;
            gap: 14px;
            flex-wrap: wrap;
        }

        .stat-badge {
            display: flex;
            align-items: center;
            gap: 4px;
            background: rgba(255, 255, 255, 0.07);
            padding: 4px 12px 4px 8px;
            border-radius: 30px;
            font-size: 0.8rem;
            font-weight: 600;
            color: #e2e8f0;
            border: 1px solid rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(4px);
        }

        .stat-badge .icon {
            font-size: 1rem;
        }

        .stat-badge .value {
            color: #fff;
            font-weight: 700;
        }

        .stat-badge.xp .value {
            color: #a78bfa;
        }
        .stat-badge.coins .value {
            color: #fbbf24;
        }
        .stat-badge.streak .value {
            color: #f472b6;
        }

        .level-badge {
            background: linear-gradient(135deg, #7c3aed, #6d28d9);
            padding: 4px 14px 4px 12px;
            border-radius: 30px;
            font-size: 0.75rem;
            font-weight: 700;
            color: #fff;
            box-shadow: 0 4px 12px rgba(124, 58, 237, 0.3);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        /* Category selector */
        .category-bar {
            display: flex;
            gap: 8px;
            overflow-x: auto;
            padding: 4px 0 16px 0;
            scrollbar-width: thin;
            scrollbar-color: rgba(255, 255, 255, 0.1) transparent;
            -webkit-overflow-scrolling: touch;
        }

        .category-bar::-webkit-scrollbar {
            height: 3px;
        }
        .category-bar::-webkit-scrollbar-thumb {
            background: rgba(255, 255, 255, 0.15);
            border-radius: 10px;
        }

        .cat-btn {
            flex: 0 0 auto;
            padding: 6px 16px 6px 12px;
            border-radius: 40px;
            border: 1px solid rgba(255, 255, 255, 0.08);
            background: rgba(255, 255, 255, 0.04);
            color: #94a3b8;
            font-weight: 600;
            font-size: 0.8rem;
            display: flex;
            align-items: center;
            gap: 6px;
            cursor: pointer;
            transition: all 0.2s;
            backdrop-filter: blur(4px);
            white-space: nowrap;
        }

        .cat-btn:hover {
            background: rgba(255, 255, 255, 0.08);
            color: #e2e8f0;
        }

        .cat-btn.active {
            background: rgba(99, 102, 241, 0.2);
            border-color: rgba(99, 102, 241, 0.4);
            color: #fff;
            box-shadow: 0 0 20px rgba(99, 102, 241, 0.08);
        }

        /* Game card */
        .game-card {
            background: rgba(0, 0, 0, 0.3);
            border-radius: 32px;
            padding: 28px 20px 24px;
            margin-top: 4px;
            border: 1px solid rgba(255, 255, 255, 0.04);
            box-shadow: inset 0 2px 20px rgba(0, 0, 0, 0.3);
            text-align: center;
        }

        .image-container {
            position: relative;
            width: 100%;
            aspect-ratio: 1 / 1;
            max-height: 260px;
            margin: 0 auto 18px;
            border-radius: 24px;
            overflow: hidden;
            background: rgba(0, 0, 0, 0.4);
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px solid rgba(255, 255, 255, 0.04);
        }

        .image-container .emoji-display {
            font-size: 7rem;
            line-height: 1;
            filter: blur(20px);
            transition: filter 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            user-select: none;
        }

        .image-container .emoji-display.reveal-1 {
            filter: blur(12px);
        }
        .image-container .emoji-display.reveal-2 {
            filter: blur(6px);
        }
        .image-container .emoji-display.reveal-3 {
            filter: blur(2px);
        }
        .image-container .emoji-display.reveal-4 {
            filter: blur(0px);
        }

        .image-container .hint-overlay {
            position: absolute;
            bottom: 12px;
            left: 12px;
            background: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(8px);
            padding: 4px 14px;
            border-radius: 30px;
            font-size: 0.7rem;
            color: #94a3b8;
            border: 1px solid rgba(255, 255, 255, 0.06);
        }

        .guess-input-area {
            display: flex;
            gap: 10px;
            margin: 6px 0 12px;
        }

        .guess-input-area input {
            flex: 1;
            padding: 12px 18px;
            border-radius: 40px;
            border: 1px solid rgba(255, 255, 255, 0.08);
            background: rgba(0, 0, 0, 0.35);
            color: #fff;
            font-size: 1rem;
            font-weight: 500;
            outline: none;
            transition: all 0.2s;
            backdrop-filter: blur(4px);
        }

        .guess-input-area input::placeholder {
            color: #475569;
            font-weight: 400;
        }

        .guess-input-area input:focus {
            border-color: rgba(99, 102, 241, 0.5);
            box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
        }

        .guess-input-area input:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .btn-primary {
            padding: 12px 24px;
            border-radius: 40px;
            border: none;
            background: linear-gradient(135deg, #818cf8, #7c3aed);
            color: #fff;
            font-weight: 700;
            font-size: 0.95rem;
            cursor: pointer;
            transition: all 0.2s;
            box-shadow: 0 4px 16px rgba(99, 102, 241, 0.25);
            white-space: nowrap;
        }

        .btn-primary:hover:not(:disabled) {
            transform: scale(1.02);
            box-shadow: 0 6px 24px rgba(99, 102, 241, 0.35);
        }

        .btn-primary:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }

        .btn-secondary {
            padding: 10px 18px;
            border-radius: 40px;
            border: 1px solid rgba(255, 255, 255, 0.08);
            background: rgba(255, 255, 255, 0.04);
            color: #94a3b8;
            font-weight: 600;
            font-size: 0.85rem;
            cursor: pointer;
            transition: all 0.2s;
            backdrop-filter: blur(4px);
        }

        .btn-secondary:hover:not(:disabled) {
            background: rgba(255, 255, 255, 0.08);
            color: #e2e8f0;
        }

        .btn-secondary:disabled {
            opacity: 0.3;
            cursor: not-allowed;
        }

        .action-row {
            display: flex;
            gap: 10px;
            justify-content: center;
            flex-wrap: wrap;
        }

        /* Feedback */
        .feedback {
            margin-top: 16px;
            min-height: 2.4rem;
            font-weight: 600;
            font-size: 0.95rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            border-radius: 20px;
            padding: 4px 12px;
            transition: all 0.2s;
        }

        .feedback.correct {
            color: #4ade80;
        }
        .feedback.wrong {
            color: #f87171;
        }
        .feedback.info {
            color: #94a3b8;
        }
        .feedback.waiting {
            color: #475569;
        }

        /* XP bar */
        .xp-bar-wrap {
            margin-top: 18px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .xp-bar-track {
            flex: 1;
            height: 6px;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.06);
            overflow: hidden;
        }

        .xp-bar-fill {
            height: 100%;
            width: 0%;
            border-radius: 10px;
            background: linear-gradient(90deg, #818cf8, #a78bfa);
            transition: width 0.4s ease;
        }

        .xp-label {
            font-size: 0.7rem;
            font-weight: 600;
            color: #64748b;
            white-space: nowrap;
        }

        /* New game button */
        .new-game-btn {
            margin-top: 14px;
            background: transparent;
            border: 1px dashed rgba(255, 255, 255, 0.08);
            color: #475569;
            padding: 8px;
            border-radius: 30px;
            width: 100%;
            font-weight: 500;
            font-size: 0.8rem;
            cursor: pointer;
            transition: all 0.2s;
        }

        .new-game-btn:hover {
            border-color: rgba(255, 255, 255, 0.15);
            color: #94a3b8;
        }

        /* Responsive */
        @media (max-width: 480px) {
            .app {
                padding: 16px 14px 24px;
                border-radius: 32px;
            }
            .logo {
                font-size: 1.2rem;
            }
            .stat-badge {
                font-size: 0.7rem;
                padding: 3px 10px 3px 6px;
            }
            .image-container .emoji-display {
                font-size: 5rem;
            }
            .guess-input-area input {
                font-size: 0.9rem;
                padding: 10px 14px;
            }
            .btn-primary {
                padding: 10px 18px;
                font-size: 0.85rem;
            }
            .game-card {
                padding: 20px 14px 18px;
            }
        }

        @media (max-width: 400px) {
            .stats {
                gap: 6px;
            }
            .stat-badge {
                font-size: 0.65rem;
                padding: 2px 8px 2px 5px;
            }
            .level-badge {
                font-size: 0.65rem;
                padding: 2px 10px;
            }
        }
    </style>
</head>
<body>

    <div class="app" id="app">
        <!-- Header -->
        <header class="header">
            <div class="logo">
                🎯 Guess<span>It</span>
            </div>
            <div class="stats">
                <div class="stat-badge coins">
                    <span class="icon">🪙</span>
                    <span class="value" id="coinsDisplay">0</span>
                </div>
                <div class="stat-badge streak">
                    <span class="icon">🔥</span>
                    <span class="value" id="streakDisplay">0</span>
                </div>
                <div class="stat-badge xp">
                    <span class="icon">⭐</span>
                    <span class="value" id="xpDisplay">0</span>
                </div>
                <div class="level-badge" id="levelDisplay">Nivel 1</div>
            </div>
        </header>

        <!-- Category bar -->
        <div class="category-bar" id="categoryBar"></div>

        <!-- Game -->
        <div class="game-card">
            <div class="image-container">
                <div class="emoji-display" id="emojiDisplay">❓</div>
                <div class="hint-overlay" id="hintCounter">🔍 0 pistas</div>
            </div>

            <div class="guess-input-area">
                <input type="text" id="guessInput" placeholder="Escribe tu respuesta..." autocomplete="off" />
                <button class="btn-primary" id="guessBtn">Adivinar</button>
            </div>

            <div class="action-row">
                <button class="btn-secondary" id="hintBtn">💡 Pista</button>
                <button class="btn-secondary" id="skipBtn">⏭ Saltar</button>
            </div>

            <div class="feedback waiting" id="feedback">🔮 Adivina lo que ves</div>

            <!-- XP bar -->
            <div class="xp-bar-wrap">
                <div class="xp-bar-track">
                    <div class="xp-bar-fill" id="xpBarFill" style="width:0%;"></div>
                </div>
                <span class="xp-label" id="xpLabel">0 / 100 XP</span>
            </div>

            <button class="new-game-btn" id="newGameBtn">🔄 Nueva partida</button>
        </div>
    </div>

    <script>
        // --------------------------------------------------------------
        // DATA
        // --------------------------------------------------------------
        const CATEGORIES = {
            logos: {
                label: 'Logotipos',
                icon: '🏷️',
                items: [
                    { name: 'Apple', emoji: '🍎' },
                    { name: 'Google', emoji: '🔍' },
                    { name: 'Microsoft', emoji: '🪟' },
                    { name: 'Amazon', emoji: '📦' },
                    { name: 'Tesla', emoji: '🚗' },
                    { name: 'Nike', emoji: '✓' },
                    { name: 'Coca-Cola', emoji: '🥤' },
                    { name: 'Starbucks', emoji: '☕' },
                    { name: 'McDonald\'s', emoji: '🍟' },
                    { name: 'Disney', emoji: '🏰' },
                ]
            },
            flags: {
                label: 'Banderas',
                icon: '🏴',
                items: [
                    { name: 'Estados Unidos', emoji: '🇺🇸' },
                    { name: 'Reino Unido', emoji: '🇬🇧' },
                    { name: 'Francia', emoji: '🇫🇷' },
                    { name: 'Alemania', emoji: '🇩🇪' },
                    { name: 'Italia', emoji: '🇮🇹' },
                    { name: 'España', emoji: '🇪🇸' },
                    { name: 'Japón', emoji: '🇯🇵' },
                    { name: 'Brasil', emoji: '🇧🇷' },
                    { name: 'México', emoji: '🇲🇽' },
                    { name: 'Argentina', emoji: '🇦🇷' },
                ]
            },
            pokemon: {
                label: 'Pokémon',
                icon: '⚡',
                items: [
                    { name: 'Pikachu', emoji: '⚡' },
                    { name: 'Charizard', emoji: '🐉' },
                    { name: 'Bulbasaur', emoji: '🌱' },
                    { name: 'Squirtle', emoji: '🐢' },
                    { name: 'Jigglypuff', emoji: '🎤' },
                    { name: 'Mewtwo', emoji: '🧬' },
                    { name: 'Eevee', emoji: '🦊' },
                    { name: 'Snorlax', emoji: '💤' },
                    { name: 'Gengar', emoji: '👻' },
                    { name: 'Lucario', emoji: '🐺' },
                ]
            },
            food: {
                label: 'Comida',
                icon: '🍕',
                items: [
                    { name: 'Pizza', emoji: '🍕' },
                    { name: 'Hamburguesa', emoji: '🍔' },
                    { name: 'Sushi', emoji: '🍣' },
                    { name: 'Taco', emoji: '🌮' },
                    { name: 'Pasta', emoji: '🍝' },
                    { name: 'Helado', emoji: '🍦' },
                    { name: 'Pastel', emoji: '🎂' },
                    { name: 'Donut', emoji: '🍩' },
                    { name: 'Sandwich', emoji: '🥪' },
                    { name: 'Fruta', emoji: '🍇' },
                ]
            },
            games: {
                label: 'Videojuegos',
                icon: '🎮',
                items: [
                    { name: 'Mario', emoji: '🍄' },
                    { name: 'Zelda', emoji: '🗡️' },
                    { name: 'Pokémon', emoji: '⚡' },
                    { name: 'Minecraft', emoji: '⛏️' },
                    { name: 'Fortnite', emoji: '🪂' },
                    { name: 'Sonic', emoji: '💨' },
                    { name: 'Call of Duty', emoji: '🔫' },
                    { name: 'Grand Theft Auto', emoji: '🚔' },
                    { name: 'League of Legends', emoji: '🏆' },
                    { name: 'Among Us', emoji: '🛸' },
                ]
            },
            artists: {
                label: 'Artistas',
                icon: '🎵',
                items: [
                    { name: 'Taylor Swift', emoji: '🎤' },
                    { name: 'Bad Bunny', emoji: '🐰' },
                    { name: 'BTS', emoji: '💜' },
                    { name: 'Drake', emoji: '🦉' },
                    { name: 'Ariana Grande', emoji: '☁️' },
                    { name: 'Ed Sheeran', emoji: '🎸' },
                    { name: 'Shakira', emoji: '💃' },
                    { name: 'The Weeknd', emoji: '🌙' },
                    { name: 'Rosalía', emoji: '🌹' },
                    { name: 'Queen', emoji: '👑' },
                ]
            }
        };

        // --------------------------------------------------------------
        // STATE
        // --------------------------------------------------------------
        const state = {
            coins: 0,
            streak: 0,
            xp: 0,
            level: 1,
            category: 'logos',
            currentItem: null,
            hintLevel: 0, // 0 = max blur, 4 = no blur
            isAnswered: false,
            usedItems: [], // indices used in current category
        };

        // --------------------------------------------------------------
        // DOM REFS
        // --------------------------------------------------------------
        const $ = (id) => document.getElementById(id);
        const coinsDisplay = $('coinsDisplay');
        const streakDisplay = $('streakDisplay');
        const xpDisplay = $('xpDisplay');
        const levelDisplay = $('levelDisplay');
        const categoryBar = $('categoryBar');
        const emojiDisplay = $('emojiDisplay');
        const hintCounter = $('hintCounter');
        const guessInput = $('guessInput');
        const guessBtn = $('guessBtn');
        const hintBtn = $('hintBtn');
        const skipBtn = $('skipBtn');
        const feedback = $('feedback');
        const xpBarFill = $('xpBarFill');
        const xpLabel = $('xpLabel');
        const newGameBtn = $('newGameBtn');

        // --------------------------------------------------------------
        // PERSISTENCE
        // --------------------------------------------------------------
        function saveState() {
            const data = {
                coins: state.coins,
                streak: state.streak,
                xp: state.xp,
                level: state.level,
                category: state.category,
            };
            localStorage.setItem('guessit_data', JSON.stringify(data));
        }

        function loadState() {
            try {
                const raw = localStorage.getItem('guessit_data');
                if (!raw) return;
                const data = JSON.parse(raw);
                state.coins = data.coins ?? 0;
                state.streak = data.streak ?? 0;
                state.xp = data.xp ?? 0;
                state.level = data.level ?? 1;
                state.category = data.category ?? 'logos';
            } catch (_) { /* ignore */ }
        }

        // --------------------------------------------------------------
        // XP / LEVEL
        // --------------------------------------------------------------
        function xpForLevel(level) {
            return level * 100;
        }

        function addXP(amount) {
            state.xp += amount;
            while (state.xp >= xpForLevel(state.level)) {
                state.xp -= xpForLevel(state.level);
                state.level += 1;
            }
            saveState();
            updateUI();
        }

        function xpProgress() {
            return state.xp / xpForLevel(state.level);
        }

        // --------------------------------------------------------------
        // GAME LOGIC
        // --------------------------------------------------------------
        function getCategoryItems() {
            return CATEGORIES[state.category]?.items || [];
        }

        function pickItem() {
            const items = getCategoryItems();
            if (!items.length) return null;

            // If all items used, reset
            if (state.usedItems.length >= items.length) {
                state.usedItems = [];
            }

            // Find an unused index
            let available = [];
            for (let i = 0; i < items.length; i++) {
                if (!state.usedItems.includes(i)) available.push(i);
            }
            if (available.length === 0) {
                state.usedItems = [];
                available = items.map((_, i) => i);
            }

            const idx = available[Math.floor(Math.random() * available.length)];
            state.usedItems.push(idx);
            return items[idx];
        }

        function startNewRound() {
            const item = pickItem();
            if (!item) {
                feedback.textContent = '❌ No hay más elementos en esta categoría.';
                feedback.className = 'feedback wrong';
                guessInput.disabled = true;
                guessBtn.disabled = true;
                hintBtn.disabled = true;
                skipBtn.disabled = true;
                emojiDisplay.textContent = '😵';
                emojiDisplay.className = 'emoji-display';
                hintCounter.textContent = '🔍 0 pistas';
                return;
            }

            state.currentItem = item;
            state.hintLevel = 0;
            state.isAnswered = false;

            emojiDisplay.textContent = item.emoji;
            emojiDisplay.className = 'emoji-display'; // max blur
            hintCounter.textContent = '🔍 0 pistas';

            guessInput.disabled = false;
            guessBtn.disabled = false;
            hintBtn.disabled = false;
            skipBtn.disabled = false;
            guessInput.value = '';
            guessInput.focus();

            feedback.textContent = '🔮 Adivina lo que ves';
            feedback.className = 'feedback waiting';
        }

        function applyHint() {
            if (state.isAnswered) return;
            if (state.hintLevel >= 4) {
                feedback.textContent = '💡 Ya no hay más pistas.';
                feedback.className = 'feedback info';
                return;
            }
            state.hintLevel += 1;
            const classes = ['emoji-display', 'reveal-1', 'reveal-2', 'reveal-3', 'reveal-4'];
            emojiDisplay.className = classes[state.hintLevel] || 'emoji-display';
            hintCounter.textContent = `🔍 ${state.hintLevel} pistas`;

            if (state.hintLevel === 4) {
                feedback.textContent = '👀 Respuesta revelada. ¡Usa "Saltar" para continuar!';
                feedback.className = 'feedback info';
                hintBtn.disabled = true;
            } else {
                feedback.textContent = `💡 Pista ${state.hintLevel} de 4`;
                feedback.className = 'feedback info';
            }
        }

        function handleGuess() {
            if (state.isAnswered) return;
            if (!state.currentItem) return;

            const input = guessInput.value.trim();
            if (!input) {
                feedback.textContent = '✏️ Escribe algo primero.';
                feedback.className = 'feedback info';
                return;
            }

            const normalizedInput = input.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '');
            const normalizedAnswer = state.currentItem.name.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '');

            if (normalizedInput === normalizedAnswer) {
                // CORRECT
                state.isAnswered = true;
                const bonus = Math.max(0, 4 - state.hintLevel); // 4 = full blur -> +4 bonus
                const earnedCoins = 10 + bonus;
                const earnedXP = 5 + bonus;

                state.coins += earnedCoins;
                state.streak += 1;
                addXP(earnedXP);

                feedback.textContent = `✅ ¡Correcto! +${earnedCoins} 🪙 +${earnedXP} ⭐ (Racha ${state.streak})`;
                feedback.className = 'feedback correct';

                // Fully reveal
                emojiDisplay.className = 'emoji-display reveal-4';
                hintCounter.textContent = '🔍 ¡Acertaste!';

                guessInput.disabled = true;
                guessBtn.disabled = true;
                hintBtn.disabled = true;
                skipBtn.disabled = true;

                saveState();
                updateUI();

                // Auto next after delay
                setTimeout(() => {
                    if (!state.isAnswered) return;
                    startNewRound();
                }, 1800);

            } else {
                // WRONG
                state.streak = 0;
                saveState();
                updateUI();

                feedback.textContent = `❌ " ${input} " no es correcto. Intenta de nuevo.`;
                feedback.className = 'feedback wrong';
                guessInput.value = '';
                guessInput.focus();
            }
        }

        function handleSkip() {
            if (state.isAnswered) return;
            if (!state.currentItem) return;

            state.isAnswered = true;
            state.streak = 0;
            saveState();
            updateUI();

            feedback.textContent = `⏭ Era "${state.currentItem.name}". ¡Sigue así!`;
            feedback.className = 'feedback info';

            emojiDisplay.className = 'emoji-display reveal-4';
            hintCounter.textContent = '🔍 Respuesta mostrada';

            guessInput.disabled = true;
            guessBtn.disabled = true;
            hintBtn.disabled = true;
            skipBtn.disabled = true;

            setTimeout(() => {
                if (!state.isAnswered) return;
                startNewRound();
            }, 1500);
        }

        // --------------------------------------------------------------
        // UI UPDATE
        // --------------------------------------------------------------
        function updateUI() {
            coinsDisplay.textContent = state.coins;
            streakDisplay.textContent = state.streak;
            xpDisplay.textContent = state.xp;
            levelDisplay.textContent = `Nivel ${state.level}`;

            const progress = xpProgress();
            xpBarFill.style.width = `${Math.min(100, progress * 100)}%`;
            xpLabel.textContent = `${state.xp} / ${xpForLevel(state.level)} XP`;
        }

        // --------------------------------------------------------------
        // CATEGORY RENDER
        // --------------------------------------------------------------
        function renderCategories() {
            categoryBar.innerHTML = '';
            const entries = Object.entries(CATEGORIES);
            entries.forEach(([key, cat]) => {
                const btn = document.createElement('button');
                btn.className = `cat-btn ${key === state.category ? 'active' : ''}`;
                btn.innerHTML = `${cat.icon} ${cat.label}`;
                btn.dataset.cat = key;
                btn.addEventListener('click', () => {
                    if (key === state.category) return;
                    state.category = key;
                    state.usedItems = [];
                    saveState();
                    renderCategories();
                    startNewRound();
                    updateUI();
                });
                categoryBar.appendChild(btn);
            });
        }

        // --------------------------------------------------------------
        // EVENT BINDING
        // --------------------------------------------------------------
        function bindEvents() {
            guessBtn.addEventListener('click', handleGuess);
            guessInput.addEventListener('keydown', (e) => {
                if (e.key === 'Enter') handleGuess();
            });
            hintBtn.addEventListener('click', applyHint);
            skipBtn.addEventListener('click', handleSkip);
            newGameBtn.addEventListener('click', () => {
                state.usedItems = [];
                startNewRound();
                updateUI();
            });
        }

        // --------------------------------------------------------------
        // INIT
        // --------------------------------------------------------------
        function init() {
            loadState();
            renderCategories();
            bindEvents();
            startNewRound();
            updateUI();
        }

        init();
    </script>

</body>
</html>
