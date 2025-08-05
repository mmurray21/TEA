<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TEA Framework - Interactive Games</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            overflow: hidden;
            min-height: 80vh;
        }
        
        .header {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }
        
        .header h1 {
            font-size: 2.2em;
            margin-bottom: 10px;
            font-weight: 300;
        }
        
        .header p {
            font-size: 1.1em;
            opacity: 0.9;
        }
        
        .content {
            padding: 30px;
        }
        
        .screen {
            display: none;
        }
        
        .screen.active {
            display: block;
        }
        
        .home-screen {
            text-align: center;
        }
        
        .player-setup {
            background: #f8f9fa;
            padding: 30px;
            border-radius: 10px;
            margin-bottom: 30px;
        }
        
        .play-style-buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }
        
        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 16px;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        
        .btn-success {
            background: linear-gradient(135deg, #00b894 0%, #00a085 100%);
            color: white;
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }
        
        .setup-form {
            display: none;
            margin-top: 20px;
        }
        
        .setup-form.active {
            display: block;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-group input, .form-group select {
            padding: 12px 20px;
            border: 2px solid #e1e5e9;
            border-radius: 25px;
            font-size: 16px;
            min-width: 200px;
            margin-right: 10px;
        }
        
        .team-info {
            background: #e8f4fd;
            padding: 15px;
            border-radius: 8px;
            margin-top: 15px;
            font-size: 14px;
            color: #333;
        }
        
        .games-grid {
            display: none;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }
        
        .games-grid.active {
            display: grid;
        }
        
        .game-card {
            background: linear-gradient(135deg, #74b9ff 0%, #0984e3 100%);
            color: white;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            cursor: pointer;
            transition: transform 0.3s;
        }
        
        .game-card:hover {
            transform: translateY(-5px);
        }
        
        .game-card h3 {
            font-size: 1.5em;
            margin-bottom: 15px;
        }
        
        .game-card p {
            opacity: 0.9;
            margin-bottom: 20px;
        }
        
        .welcome-message {
            display: none;
            background: #d5f4e6;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            text-align: center;
            color: #2c3e50;
        }
        
        .welcome-message.active {
            display: block;
        }
        
        /* Game Screens */
        .game-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            flex-wrap: wrap;
            gap: 15px;
        }
        
        .player-info {
            background: linear-gradient(135deg, #fd79a8 0%, #e84393 100%);
            color: white;
            padding: 15px 25px;
            border-radius: 25px;
            font-weight: 600;
        }
        
        .score-info {
            background: linear-gradient(135deg, #00b894 0%, #00a085 100%);
            color: white;
            padding: 15px 25px;
            border-radius: 25px;
            font-weight: 600;
        }
        
        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin: 20px 0;
        }
        
        .match-column {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
        }
        
        .match-item {
            background: white;
            padding: 15px;
            margin: 10px 0;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            border: 2px solid transparent;
            font-size: 14px;
            line-height: 1.4;
        }
        
        .match-item:hover {
            transform: translateX(5px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .match-item.selected {
            border-color: #3498db;
            background: #e3f2fd;
        }
        
        .match-item.correct {
            border-color: #27ae60;
            background: #d5f4e6;
        }
        
        .match-item.incorrect {
            border-color: #e74c3c;
            background: #fdeaea;
        }
        
        .match-item.disabled {
            opacity: 0.5;
            cursor: not-allowed;
            background: #f5f5f5;
        }
        
        .progress-bar {
            background: #ecf0f1;
            border-radius: 10px;
            height: 20px;
            margin: 20px 0;
            overflow: hidden;
        }
        
        .progress-fill {
            background: linear-gradient(135deg, #00b894 0%, #00a085 100%);
            height: 100%;
            transition: width 0.3s;
            border-radius: 10px;
            width: 0%;
        }
        
        /* Results Screen */
        .results-container {
            text-align: center;
        }
        
        .final-score {
            background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
            color: white;
            padding: 30px;
            border-radius: 15px;
            margin: 20px 0;
        }
        
        .final-score h2 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }
        
        .leaderboard {
            background: #f8f9fa;
            border-radius: 10px;
            padding: 25px;
            margin: 20px 0;
            text-align: left;
        }
        
        .leaderboard h3 {
            color: #2c3e50;
            margin-bottom: 20px;
            font-size: 1.5em;
            text-align: center;
        }
        
        .leaderboard-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            margin: 10px 0;
            background: white;
            border-radius: 8px;
            border-left: 4px solid #3498db;
        }
        
        .leaderboard-item.top-score {
            border-left-color: #f39c12;
            background: linear-gradient(135deg, #fff5e6 0%, #ffecd2 100%);
        }
        
        @media (max-width: 768px) {
            .content {
                padding: 15px;
            }
            
            .matching-container {
                grid-template-columns: 1fr;
            }
            
            .game-header {
                flex-direction: column;
                text-align: center;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>TEA Framework Interactive Games</h1>
            <p>Multiplayer Learning Activities - Play Independently and Compare Scores!</p>
        </div>
        
        <div class="content">
            <!-- Home Screen -->
            <div id="homeScreen" class="screen active">
                <div class="home-screen">
                    <div class="player-setup">
                        <h2>Welcome! Choose Your Play Style</h2>
                        
                        <div class="play-style-buttons">
                            <button class="btn btn-primary" onclick="showIndividualSetup()">Play as Individual</button>
                            <button class="btn btn-success" onclick="showTeamSetup()">Play as Team</button>
                        </div>
                        
                        <!-- Individual Setup -->
                        <div id="individualSetup" class="setup-form">
                            <h3>Individual Player Setup</h3>
                            <div class="form-group">
                                <input type="text" id="playerName" placeholder="Enter your name..." maxlength="20">
                                <button class="btn btn-primary" onclick="setPlayerName()">Start Playing</button>
                            </div>
                        </div>
                        
                        <!-- Team Setup -->
                        <div id="teamSetup" class="setup-form">
                            <h3>Team Player Setup</h3>
                            <div class="form-group">
                                <select id="teamSelect">
                                    <option value="">Select Your Team</option>
                                    <option value="Table 5: Brittany">Table 5: Brittany</option>
                                    <option value="Table 9: Holly & Yo">Table 9: Holly & Yo</option>
                                </select>
                                <input type="text" id="teamPlayerName" placeholder="Your name..." maxlength="20">
                                <button class="btn btn-success" onclick="setTeamPlayer()">Join Team</button>
                            </div>
                            <div id="teamInfo" class="team-info" style="display: none;"></div>
                        </div>
                        
                        <div id="welcomeMessage" class="welcome-message">
                            <h3>Welcome, <span id="currentPlayerName"></span>!</h3>
                            <p>Choose a game to play:</p>
                        </div>
                    </div>
                    
                    <div id="gamesGrid" class="games-grid">
                        <div class="game-card" onclick="startGame('matching')">
                            <h3>🎯 Term Matching</h3>
                            <p>Match TEA Framework terms with their definitions</p>
                            <div class="btn btn-success">Play Now</div>
                        </div>
                        
                        <div class="game-card" onclick="startGame('frameworkQuestions')">
                            <h3>❓ Framework Questions</h3>
                            <p>Match essential questions to their framework areas</p>
                            <div class="btn btn-success">Play Now</div>
                        </div>
                        
                        <div class="game-card" onclick="showLeaderboard()">
                            <h3>🏆 Leaderboard</h3>
                            <p>See top scores and correct answers</p>
                            <div class="btn btn-primary">View Results</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Matching Game Screen -->
            <div id="matchingScreen" class="screen">
                <div class="game-header">
                    <div class="player-info">Player: <span id="matchingPlayerName"></span></div>
                    <div class="score-info">Score: <span id="matchingScore">0</span></div>
                    <button class="btn btn-primary" onclick="goHome()">Back to Games</button>
                </div>
                
                <div class="progress-bar">
                    <div class="progress-fill" id="matchingProgress"></div>
                </div>
                
                <h2 id="gameTitle">Match Terms with Definitions</h2>
                <p>Click a term, then click its matching definition. You have 2 attempts per pair.</p>
                
                <div class="matching-container">
                    <div class="match-column">
                        <h3 id="leftColumnTitle">Terms</h3>
                        <div id="leftColumn"></div>
                    </div>
                    <div class="match-column">
                        <h3 id="rightColumnTitle">Definitions</h3>
                        <div id="rightColumn"></div>
                    </div>
                </div>
                
                <div style="text-align: center; margin-top: 20px;">
                    <button class="btn btn-primary" id="submitBtn" onclick="submitGame()" disabled>Submit Answers</button>
                </div>
            </div>
            
            <!-- Results Screen -->
            <div id="resultsScreen" class="screen">
                <div class="results-container">
                    <div class="final-score" id="finalScoreSection">
                        <h2>Game Complete!</h2>
                        <div>Your Score: <span id="finalScore"></span>%</div>
                        <div>Game: <span id="gameType"></span></div>
                    </div>
                    
                    <div class="leaderboard">
                        <h3>🏆 Leaderboard</h3>
                        <div id="leaderboardContainer">
                            <p style="text-align: center; color: #666;">No scores yet. Play a game to get started!</p>
                        </div>
                    </div>
                    
                    <div style="text-align: center; margin-top: 30px;">
                        <button class="btn btn-primary" onclick="goHome()">Back to Games</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Game data
        const gameData = {
            matching: [
                { term: "Academic Feedback", definition: "Feedback provided to students that is timely, accurate, and specific, used to assess progress and improve understanding" },
                { term: "Differentiation", definition: "Tailoring instruction to meet the needs of all students by varying content, process, products, or learning environment" },
                { term: "Behavior Management", definition: "Clear rules and expectations for learning and behavior that are explicitly established and positively reinforced" },
                { term: "Questioning", definition: "Purposeful, differentiated questions aligned to objectives and varied in level to elicit student thinking" },
                { term: "Science of Reading", definition: "Research-based approach supporting explicit, systematic, and sequential instruction in all five reading components" },
                { term: "Student Engagement", definition: "Students actively contributing to learning through discussion, questioning, and meaningful participation" },
                { term: "Assessment", definition: "Formative and summative evaluation used to inform instructional decisions and guide student learning" },
                { term: "High-Quality Feedback", definition: "Timely, accurate, and specific feedback that focuses on learning rather than being 'right' or 'wrong'" }
            ],
            
            frameworkQuestions: [
                { term: "Preparation for Effective Instruction", definition: "To what extent does EPP coursework strategically incorporate key components that foster strong preparation and delivery?" },
                { term: "Content Pedagogy Knowledge in Reading", definition: "To what extent does the EPP provide comprehensive training in literacy content pedagogy and Science of Teaching Reading?" },
                { term: "Content Pedagogy Knowledge in Math", definition: "To what extent does the EPP provide comprehensive training in math content pedagogy?" },
                { term: "Pedagogical Preparation for All Learners", definition: "To what extent does EPP coursework equip candidates with knowledge, strategies, and mindsets to reach all learners?" },
                { term: "Selection of Field Personnel", definition: "To what extent does the EPP uphold high standards by implementing rigorous selection process for supervisors and teachers?" },
                { term: "Practice-Based Experiences", definition: "To what extent does the EPP ensure high-quality preparation through structured, practice-based experiences?" },
                { term: "Quality of Clinical Placements", definition: "To what extent does the EPP ensure clinical placements are collaboratively designed, appropriately matched, and sufficiently timed?" },
                { term: "Data Driven Decision-Making", definition: "To what extent does the EPP systematically collaborate with P-12 partners to ensure high-quality placements?" }
            ]
        };

        // Game state
        let currentPlayer = '';
        let currentTeam = '';
        let isTeamMode = false;
        let gameState = {
            selectedLeft: null,
            selectedRight: null,
            matches: new Map(),
            score: 0,
            currentGame: null,
            attempts: new Map(),
            maxAttempts: 2
        };

        // Team data
        const teamData = {
            "Table 5: Brittany": ["Amy Barrios", "Victor Favela", "Teresa Hinojos", "Liza LaRue", "Bethany LaPla"],
            "Table 9: Holly & Yo": ["Erica Orozco", "Shaleka Boone", "Jessica McLoughin"]
        };

        // Setup functions
        function showIndividualSetup() {
            document.getElementById('individualSetup').classList.add('active');
            document.getElementById('teamSetup').classList.remove('active');
            isTeamMode = false;
            document.getElementById('playerName').focus();
        }

        function showTeamSetup() {
            document.getElementById('teamSetup').classList.add('active');
            document.getElementById('individualSetup').classList.remove('active');
            isTeamMode = true;
        }

        function setPlayerName() {
            const name = document.getElementById('playerName').value.trim();
            if (!name) {
                alert('Please enter your name!');
                return;
            }
            currentPlayer = name;
            currentTeam = '';
            showGames();
        }

        function setTeamPlayer() {
            const team = document.getElementById('teamSelect').value;
            const name = document.getElementById('teamPlayerName').value.trim();
            
            if (!team) {
                alert('Please select your team!');
                return;
            }
            if (!name) {
                alert('Please enter your name!');
                return;
            }
            
            currentPlayer = name;
            currentTeam = team;
            showGames();
        }

        function showGames() {
            const displayName = isTeamMode ? `${currentPlayer} (${currentTeam})` : currentPlayer;
            document.getElementById('currentPlayerName').textContent = displayName;
            document.getElementById('welcomeMessage').classList.add('active');
            document.getElementById('gamesGrid').classList.add('active');
        }

        // Team selection handler
        document.getElementById('teamSelect').addEventListener('change', function() {
            const team = this.value;
            const teamInfo = document.getElementById('teamInfo');
            
            if (team && teamData[team]) {
                teamInfo.innerHTML = `<strong>Team Members:</strong><br>${teamData[team].map(member => `• ${member}`).join('<br>')}`;
                teamInfo.style.display = 'block';
            } else {
                teamInfo.style.display = 'none';
            }
        });

        // Game functions
        function startGame(gameType) {
            if (!currentPlayer) {
                alert('Please enter your name first!');
                return;
            }
            
            resetGameState();
            gameState.currentGame = gameType;
            
            if (gameType === 'matching') {
                startMatchingGame();
            } else if (gameType === 'frameworkQuestions') {
                startFrameworkQuestionsGame();
            }
        }

        function resetGameState() {
            gameState = {
                selectedLeft: null,
                selectedRight: null,
                matches: new Map(),
                score: 0,
                currentGame: null,
                attempts: new Map(),
                maxAttempts: 2
            };
        }

        function startMatchingGame() {
            showScreen('matchingScreen');
            document.getElementById('matchingPlayerName').textContent = currentPlayer;
            document.getElementById('matchingScore').textContent = '0';
            document.getElementById('gameTitle').textContent = 'Match Terms with Definitions';
            document.getElementById('leftColumnTitle').textContent = 'Terms';
            document.getElementById('rightColumnTitle').textContent = 'Definitions';
            
            setupMatchingGame(gameData.matching);
        }

        function startFrameworkQuestionsGame() {
            showScreen('matchingScreen');
            document.getElementById('matchingPlayerName').textContent = currentPlayer;
            document.getElementById('matchingScore').textContent = '0';
            document.getElementById('gameTitle').textContent = 'Match Framework Areas with Essential Questions';
            document.getElementById('leftColumnTitle').textContent = 'Framework Areas';
            document.getElementById('rightColumnTitle').textContent = 'Essential Questions';
            
            setupMatchingGame(gameData.frameworkQuestions);
        }

        function setupMatchingGame(data) {
            const leftColumn = document.getElementById('leftColumn');
            const rightColumn = document.getElementById('rightColumn');
            
            leftColumn.innerHTML = '';
            rightColumn.innerHTML = '';
            
            const leftItems = [...data];
            const rightItems = [...data];
            shuffleArray(leftItems);
            shuffleArray(rightItems);
            
            leftItems.forEach(item => {
                const element = document.createElement('div');
                element.className = 'match-item';
                element.textContent = item.term;
                element.dataset.term = item.term;
                element.onclick = () => selectLeft(element);
                leftColumn.appendChild(element);
            });
            
            rightItems.forEach(item => {
                const element = document.createElement('div');
                element.className = 'match-item';
                element.textContent = item.definition;
                element.dataset.term = item.term;
                element.onclick = () => selectRight(element);
                rightColumn.appendChild(element);
            });
        }

        function selectLeft(element) {
            document.querySelectorAll('#leftColumn .match-item').forEach(item => {
                item.classList.remove('selected');
            });
            element.classList.add('selected');
            gameState.selectedLeft = element.dataset.term;
            checkForMatch();
        }

        function selectRight(element) {
            document.querySelectorAll('#rightColumn .match-item').forEach(item => {
                item.classList.remove('selected');
            });
            element.classList.add('selected');
            gameState.selectedRight = element.dataset.term;
            checkForMatch();
        }

        function checkForMatch() {
            if (gameState.selectedLeft && gameState.selectedRight) {
                const leftElement = document.querySelector(`#leftColumn [data-term="${gameState.selectedLeft}"]`);
                const rightElement = document.querySelector(`#rightColumn [data-term="${gameState.selectedRight}"]`);
                
                const attemptKey = `${gameState.selectedLeft}-${gameState.selectedRight}`;
                
                if (gameState.selectedLeft === gameState.selectedRight) {
                    // Correct match
                    leftElement.classList.remove('selected');
                    leftElement.classList.add('correct');
                    rightElement.classList.remove('selected');
                    rightElement.classList.add('correct');
                    
                    gameState.matches.set(gameState.selectedLeft, gameState.selectedRight);
                    gameState.score++;
                    
                    leftElement.onclick = null;
                    rightElement.onclick = null;
                } else {
                    // Incorrect match
                    const currentAttempts = gameState.attempts.get(attemptKey) || 0;
                    gameState.attempts.set(attemptKey, currentAttempts + 1);
                    
                    leftElement.classList.add('incorrect');
                    rightElement.classList.add('incorrect');
                    
                    setTimeout(() => {
                        leftElement.classList.remove('incorrect', 'selected');
                        rightElement.classList.remove('incorrect', 'selected');
                        
                        if (currentAttempts + 1 >= gameState.maxAttempts) {
                            leftElement.classList.add('disabled');
                            rightElement.classList.add('disabled');
                            leftElement.onclick = null;
                            rightElement.onclick = null;
                        }
                    }, 1000);
                }
                
                gameState.selectedLeft = null;
                gameState.selectedRight = null;
                updateProgress();
            }
        }

        function updateProgress() {
            const currentData = gameState.currentGame === 'frameworkQuestions' ? 
                gameData.frameworkQuestions : gameData.matching;
            
            const progress = (gameState.score / currentData.length) * 100;
            document.getElementById('matchingProgress').style.width = progress + '%';
            document.getElementById('matchingScore').textContent = gameState.score;
            
            if (gameState.score === currentData.length) {
                setTimeout(() => {
                    finishGame();
                }, 1000);
            }
            
            document.getElementById('submitBtn').disabled = gameState.score === 0;
        }

        function submitGame() {
            finishGame();
        }

        function finishGame() {
            const currentData = gameState.currentGame === 'frameworkQuestions' ? 
                gameData.frameworkQuestions : gameData.matching;
            
            const percentage = Math.round((gameState.score / currentData.length) * 100);
            
            saveScore(percentage);
            showResults(percentage);
        }

        function saveScore(percentage) {
            const scores = getScores();
            const playerDisplay = isTeamMode ? `${currentPlayer} (${currentTeam})` : currentPlayer;
            
            scores.push({
                player: playerDisplay,
                team: currentTeam,
                game: gameState.currentGame,
                score: percentage,
                date: new Date().toISOString(),
                isTeam: isTeamMode
            });
            
            localStorage.setItem('teaFrameworkScores', JSON.stringify(scores));
        }

        function getScores() {
            return JSON.parse(localStorage.getItem('teaFrameworkScores')) || [];
        }

        function showResults(percentage) {
            document.getElementById('finalScore').textContent = percentage;
            document.getElementById('gameType').textContent = 
                gameState.currentGame === 'frameworkQuestions' ? 'Framework Questions' : 'Term Matching';
            
            updateLeaderboard();
            showScreen('resultsScreen');
        }

        function updateLeaderboard() {
            const scores = getScores();
            scores.sort((a, b) => b.score - a.score);
            
            const container = document.getElementById('leaderboardContainer');
            container.innerHTML = '';
            
            if (scores.length === 0) {
                container.innerHTML = '<p style="text-align: center; color: #666;">No scores yet. Play a game to get started!</p>';
                return;
            }
            
            // Separate team and individual scores
            const teamScores = scores.filter(score => score.isTeam);
            const individualScores = scores.filter(score => !score.isTeam);
            
            if (teamScores.length > 0) {
                const teamHeader = document.createElement('h4');
                teamHeader.textContent = '👥 Team Scores';
                teamHeader.style.color = '#2c3e50';
                teamHeader.style.marginBottom = '15px';
                container.appendChild(teamHeader);
                
                teamScores.slice(0, 10).forEach((score, index) => {
                    const item = document.createElement('div');
                    item.className = `leaderboard-item ${index === 0 ? 'top-score' : ''}`;
                    item.innerHTML = `
                        <span style="font-weight: bold;">#${index + 1}</span>
                        <span>${score.player}</span>
                        <span style="font-size: 0.9em; color: #666;">${score.game}</span>
                        <span style="font-weight: bold; color: #27ae60;">${score.score}%</span>
                    `;
                    container.appendChild(item);
                });
            }
            
            if (individualScores.length > 0) {
                const individualHeader = document.createElement('h4');
                individualHeader.textContent = '👤 Individual Scores';
                individualHeader.style.color = '#2c3e50';
                individualHeader.style.marginTop = teamScores.length > 0 ? '30px' : '0';
                individualHeader.style.marginBottom = '15px';
                container.appendChild(individualHeader);
                
                individualScores.slice(0, 10).forEach((score, index) => {
                    const item = document.createElement('div');
                    item.className = `leaderboard-item ${index === 0 ? 'top-score' : ''}`;
                    item.innerHTML = `
                        <span style="font-weight: bold;">#${index + 1}</span>
                        <span>${score.player}</span>
                        <span style="font-size: 0.9em; color: #666;">${score.game}</span>
                        <span style="font-weight: bold; color: #27ae60;">${score.score}%</span>
                    `;
                    container.appendChild(item);
                });
            }
        }

        function showLeaderboard() {
            updateLeaderboard();
            document.getElementById('finalScoreSection').style.display = 'none';
            showScreen('resultsScreen');
        }

        function showScreen(screenId) {
            document.querySelectorAll('.screen').forEach(screen => {
                screen.classList.remove('active');
            });
            document.getElementById(screenId).classList.add('active');
        }

        function goHome() {
            document.getElementById('finalScoreSection').style.display = 'block';
            showScreen('homeScreen');
            resetGameState();
        }

        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
        }

        // Initialize event listeners
        document.addEventListener('DOMContentLoaded', function() {
            // Enter key handlers
            document.getElementById('playerName').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    setPlayerName();
                }
            });
            
            document.getElementById('teamPlayerName').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    setTeamPlayer();
                }
            });
        });# TEA
