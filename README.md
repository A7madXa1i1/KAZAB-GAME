# KAZAB-GAME
its a game website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kadhab (Liar) - The Card Game</title>
    <style>
        /* Modern Dark Theme & Smooth CSS */
        :root {
            --table-green: #0b4a26;
            --card-white: #f8f9fa;
            --accent-gold: #ffc107;
            --dark-panel: #1e1e1e;
            --text-light: #e0e0e0;
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #121212;
            color: var(--text-light);
            display: flex;
            height: 100vh;
            overflow: hidden;
        }

        /* Sidebar: Profile & Friends */
        .sidebar {
            width: 250px;
            background-color: var(--dark-panel);
            padding: 20px;
            display: flex;
            flex-direction: column;
            box-shadow: 2px 0 10px rgba(0,0,0,0.5);
            z-index: 10;
        }

        .profile-section {
            text-align: center;
            margin-bottom: 30px;
            border-bottom: 1px solid #333;
            padding-bottom: 20px;
        }

        .google-btn {
            background-color: #4285F4;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            width: 100%;
            transition: 0.3s;
        }

        .google-btn:hover { background-color: #357ae8; }

        .friends-list h3 { color: var(--accent-gold); }
        .friend {
            padding: 10px;
            background: #2a2a2a;
            margin-bottom: 5px;
            border-radius: 5px;
            cursor: pointer;
        }

        /* Main Game Table */
        .game-area {
            flex-grow: 1;
            background: radial-gradient(circle, #1a743b, var(--table-green));
            position: relative;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            align-items: center;
            padding: 20px;
        }

        /* Opponents (Top) */
        .opponents {
            display: flex;
            gap: 20px;
        }
        .opponent {
            background: rgba(0,0,0,0.4);
            padding: 10px 20px;
            border-radius: 10px;
            text-align: center;
        }

        /* Center Table (Draw Pile & Played Cards) */
        .center-table {
            display: flex;
            gap: 40px;
            align-items: center;
        }

        .card-pile {
            width: 100px;
            height: 140px;
            background: repeating-linear-gradient(45deg, #b02a2a, #b02a2a 10px, #8b1e1e 10px, #8b1e1e 20px);
            border-radius: 8px;
            border: 2px solid white;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            cursor: pointer;
        }

        .played-pile {
            width: 100px;
            height: 140px;
            background-color: var(--card-white);
            border-radius: 8px;
            color: black;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
        }

        /* Player Hand (Bottom) */
        .player-hand {
            display: flex;
            gap: -30px; /* Overlap cards */
            margin-bottom: 20px;
        }

        .card {
            width: 90px;
            height: 130px;
            background-color: var(--card-white);
            color: black;
            border-radius: 8px;
            border: 1px solid #ccc;
            box-shadow: -2px 0 5px rgba(0,0,0,0.2);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s ease, margin-top 0.2s;
            margin-left: -40px; /* Overlap effect */
        }
        
        .card:first-child { margin-left: 0; }

        .card:hover {
            transform: translateY(-20px);
            z-index: 100;
        }

        .card.selected {
            transform: translateY(-30px);
            border: 3px solid var(--accent-gold);
        }

        /* Action Buttons */
        .action-bar {
            display: flex;
            gap: 15px;
        }
        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
        }
        .btn-play { background-color: var(--accent-gold); color: black; }
        .btn-liar { background-color: #d32f2f; color: white; }
        
        .btn:hover { filter: brightness(1.1); transform: scale(1.05); }

    </style>
</head>
<body>

    <div class="sidebar">
        <div class="profile-section">
            <h2 id="usernameDisplay">Guest Player</h2>
            <button class="google-btn" onclick="loginWithGoogle()">Login with Gmail</button>
        </div>
        <div class="friends-list">
            <h3>Friends Online</h3>
            <div class="friend">🟢 Ahmed (In Game)</div>
            <div class="friend">🟢 Sarah (Lobby)</div>
            <div class="friend" style="color: gray;">⚪ Ali (Offline)</div>
        </div>
    </div>

    <div class="game-area">
        
        <div class="opponents">
            <div class="opponent">Player 2<br>🃏 5 Cards</div>
            <div class="opponent">Player 3<br>🃏 8 Cards</div>
        </div>

        <div class="center-table">
            <div class="card-pile" title="Draw Card">Draw</div>
            <div class="played-pile" id="centerPile">?</div>
        </div>

        <div style="text-align: center;">
            <div class="action-bar" style="justify-content: center; margin-bottom: 20px;">
                <button class="btn btn-play" onclick="playSelectedCards()">Play Cards</button>
                <button class="btn btn-liar" onclick="callLiar()">Call "KADHAB"!</button>
            </div>
            
            <div class="player-hand" id="myHand">
                <div class="card" onclick="toggleCard(this)">5 ♠</div>
                <div class="card" onclick="toggleCard(this)">5 ♦</div>
                <div class="card" onclick="toggleCard(this)">Action: Safe Lie</div>
                <div class="card" onclick="toggleCard(this)">8 ♣</div>
                <div class="card" onclick="toggleCard(this)">K ♥</div>
            </div>
        </div>
    </div>

    <script>
        // --- Basic UI Interactivity ---

        // Toggle card selection
        function toggleCard(cardElement) {
            cardElement.classList.toggle('selected');
        }

        // Mock Play Function
        function playSelectedCards() {
            const selected = document.querySelectorAll('.card.selected');
            if(selected.length === 0) {
                alert("Select at least one card to play!");
                return;
            }
            // Move selected cards visually (simplified)
            document.getElementById('centerPile').innerText = `x${selected.length}`;
            selected.forEach(card => card.remove());
        }

        // Mock Call Liar
        function callLiar() {
            alert("You called KADHAB! Now the backend checks if they lied...");
        }

        // Mock Google Login
        function loginWithGoogle() {
            alert("This button will connect to Firebase Authentication to sign you in securely via Gmail.");
            document.getElementById('usernameDisplay').innerText = "Real Name";
            document.querySelector('.google-btn').innerText = "Change Username";
        }
    </script>
</body>
</html>
