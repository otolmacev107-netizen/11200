<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>DETECTIVE 2D · SIDE-VIEW CITY</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            image-rendering: pixelated;
            image-rendering: crisp-edges;
        }

        body {
            background: #0a0a0a;
            font-family: 'Courier New', monospace;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            touch-action: none;
        }

        #gameContainer {
            width: 1280px;
            height: 720px;
            position: relative;
            background: #1a1a1a;
            border: 4px solid #8b4513;
            overflow: hidden;
            box-shadow: 0 0 50px rgba(139, 69, 19, 0.5);
        }

        canvas {
            width: 100%;
            height: 100%;
            display: block;
            image-rendering: pixelated;
            background: #2a2a2a;
        }

        /* UI Overlay */
        .ui-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 10;
        }

        .top-bar {
            display: flex;
            justify-content: space-between;
            padding: 10px 20px;
            background: rgba(0,0,0,0.8);
            border-bottom: 2px solid #8b4513;
            pointer-events: auto;
            color: #e0e0e0;
            font-size: 14px;
        }

        .player-stats {
            display: flex;
            gap: 30px;
        }

        .stat {
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .stat-value {
            color: #8b4513;
            font-weight: bold;
        }

        .case-info {
            display: flex;
            gap: 20px;
        }

        .district-badge {
            background: #8b4513;
            color: white;
            padding: 2px 10px;
            border-radius: 0;
        }

        .inventory-bar {
            position: absolute;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 5px;
            background: rgba(0,0,0,0.8);
            padding: 10px;
            border: 2px solid #8b4513;
            pointer-events: auto;
        }

        .inventory-slot {
            width: 50px;
            height: 50px;
            background: #1a1a1a;
            border: 2px solid #333;
            position: relative;
        }

        .inventory-slot.selected {
            border-color: #8b4513;
            box-shadow: 0 0 10px #8b4513;
        }

        .inventory-slot.has-item {
            background: #2a2a2a;
        }

        .inventory-slot.has-item::after {
            content: "🔍";
            position: absolute;
            bottom: 2px;
            right: 2px;
            font-size: 10px;
            color: #8b4513;
        }

        /* Dialogue Box */
        .dialogue-box {
            position: absolute;
            bottom: 120px;
            left: 50%;
            transform: translateX(-50%);
            width: 600px;
            background: #0f0f0f;
            border: 4px solid #8b4513;
            padding: 20px;
            display: none;
            pointer-events: auto;
            z-index: 20;
            color: #e0e0e0;
        }

        .dialogue-box.active {
            display: block;
        }

        .dialogue-name {
            color: #8b4513;
            font-size: 18px;
            margin-bottom: 10px;
            border-bottom: 1px solid #333;
            padding-bottom: 5px;
        }

        .dialogue-text {
            font-size: 14px;
            line-height: 1.6;
            margin-bottom: 20px;
            min-height: 60px;
        }

        .dialogue-options {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .dialogue-option {
            background: #1a1a1a;
            border: 2px solid #333;
            padding: 12px;
            color: white;
            cursor: pointer;
            font-size: 13px;
            transition: 0.2s;
        }

        .dialogue-option:hover {
            border-color: #8b4513;
            background: #2a2a2a;
        }

        /* Notification */
        .notification {
            position: absolute;
            top: 80px;
            right: 20px;
            background: #0f0f0f;
            border: 2px solid #8b4513;
            padding: 10px 20px;
            z-index: 30;
            animation: slideIn 0.3s;
            pointer-events: none;
        }

        @keyframes slideIn {
            from { right: -100%; }
            to { right: 20px; }
        }

        /* Auth Screen */
        .auth-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #0a0a0a;
            z-index: 100;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .auth-box {
            background: #0f0f0f;
            border: 4px solid #8b4513;
            padding: 40px;
            width: 400px;
            text-align: center;
        }

        .auth-title {
            font-size: 32px;
            color: #8b4513;
            margin-bottom: 30px;
        }

        .auth-input {
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            background: #1a1a1a;
            border: 2px solid #333;
            color: #fff;
            font-family: 'Courier New', monospace;
            font-size: 16px;
        }

        .auth-button {
            width: 100%;
            padding: 15px;
            background: #8b4513;
            color: white;
            border: none;
            font-size: 18px;
            cursor: pointer;
            margin: 20px 0;
        }

        /* Case Solved */
        .solved-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.95);
            z-index: 200;
            display: none;
            justify-content: center;
            align-items: center;
        }

        .solved-box {
            background: #0f0f0f;
            border: 4px solid #8b4513;
            padding: 40px;
            text-align: center;
            max-width: 600px;
            color: #e0e0e0;
        }

        .solved-title {
            font-size: 48px;
            color: #8b4513;
            margin-bottom: 30px;
        }

        .solved-stats {
            font-size: 16px;
            line-height: 2;
            margin: 30px 0;
        }

        .solved-button {
            padding: 15px 30px;
            background: #8b4513;
            color: white;
            border: none;
            font-size: 18px;
            cursor: pointer;
        }

        /* Controls hint */
        .controls-hint {
            position: absolute;
            bottom: 100px;
            left: 20px;
            color: #666;
            font-size: 12px;
            background: rgba(0,0,0,0.5);
            padding: 5px 10px;
            border: 1px solid #333;
            pointer-events: none;
        }
    </style>
</head>
<body>
    <div id="gameContainer">
        <canvas id="gameCanvas" width="1280" height="720"></canvas>

        <!-- UI Overlay -->
        <div class="ui-overlay">
            <div class="top-bar">
                <div class="player-stats">
                    <div class="stat">🔍 <span class="stat-value" id="playerName">DETECTIVE</span></div>
                    <div class="stat">❤️ <span class="stat-value" id="playerHealth">100</span></div>
                    <div class="stat">⚡ <span class="stat-value" id="playerStamina">100</span></div>
                    <div class="stat">💰 <span class="stat-value" id="playerMoney">500</span></div>
                </div>
                <div class="case-info">
                    <span class="district-badge" id="currentDistrict">DOWNTOWN</span>
                    <span class="district-badge" id="currentTime">08:00</span>
                    <span class="district-badge" id="caseCount">0 CASES</span>
                </div>
            </div>

            <div class="inventory-bar" id="inventoryBar"></div>
            <div class="controls-hint">← → движение · E взаимодействие · 1-8 инвентарь</div>

            <div class="dialogue-box" id="dialogueBox">
                <div class="dialogue-name" id="dialogueName">Witness</div>
                <div class="dialogue-text" id="dialogueText">Hello, detective...</div>
                <div class="dialogue-options" id="dialogueOptions"></div>
            </div>
        </div>

        <!-- Auth Screen -->
        <div class="auth-screen" id="authScreen">
            <div class="auth-box">
                <div class="auth-title">DETECTIVE 2D</div>
                <input type="text" class="auth-input" id="authUsername" placeholder="YOUR NAME">
                <button class="auth-button" id="authButton">START</button>
            </div>
        </div>

        <!-- Case Solved Screen -->
        <div class="solved-screen" id="solvedScreen">
            <div class="solved-box">
                <div class="solved-title">CASE CLOSED</div>
                <div class="solved-stats" id="solvedStats"></div>
                <button class="solved-button" id="continueButton">CONTINUE</button>
            </div>
        </div>
    </div>

    <script>
        // ==================== CITY GENERATOR (SIDE-VIEW) ====================
        class CityGenerator {
            constructor() {
                this.groundLevel = 500; // Y position of ground
                this.tileSize = 32;
                
                // Districts (side-view layout)
                this.districts = [
                    { 
                        name: "DOWNTOWN", 
                        color: "#8b4513",
                        x: 0, 
                        width: 300,
                        buildings: [
                            { name: "Police HQ", type: "police", floors: 5, x: 50 },
                            { name: "City Hall", type: "government", floors: 8, x: 200 },
                            { name: "Central Bank", type: "bank", floors: 10, x: 400 }
                        ],
                        npcDensity: 0.8,
                        crimeRate: 40
                    },
                    { 
                        name: "INDUSTRIAL", 
                        color: "#555",
                        x: 300, 
                        width: 250,
                        buildings: [
                            { name: "Factory #1", type: "factory", floors: 3, x: 320 },
                            { name: "Warehouse", type: "warehouse", floors: 2, x: 450 },
                            { name: "Meat Plant", type: "factory", floors: 2, x: 550 }
                        ],
                        npcDensity: 0.4,
                        crimeRate: 85
                    },
                    { 
                        name: "RIVERSIDE", 
                        color: "#2a5a2a",
                        x: 550, 
                        width: 250,
                        buildings: [
                            { name: "Riverside Mansion", type: "mansion", floors: 4, x: 580 },
                            { name: "Yacht Club", type: "club", floors: 3, x: 700 },
                            { name: "Art Gallery", type: "gallery", floors: 2, x: 800 }
                        ],
                        npcDensity: 0.6,
                        crimeRate: 20
                    },
                    { 
                        name: "OLD TOWN", 
                        color: "#b8860b",
                        x: 800, 
                        width: 250,
                        buildings: [
                            { name: "Cathedral", type: "church", floors: 6, x: 820 },
                            { name: "Old Library", type: "library", floors: 3, x: 950 },
                            { name: "Theater", type: "theater", floors: 4, x: 1050 }
                        ],
                        npcDensity: 0.7,
                        crimeRate: 55
                    },
                    { 
                        name: "DOCKS", 
                        color: "#2a5a8b",
                        x: 1050, 
                        width: 230,
                        buildings: [
                            { name: "Harbor Master", type: "office", floors: 2, x: 1080 },
                            { name: "Fish Market", type: "market", floors: 1, x: 1150 },
                            { name: "Seaman's Bar", type: "bar", floors: 2, x: 1250 }
                        ],
                        npcDensity: 0.5,
                        crimeRate: 75
                    }
                ];
            }

            getDistrictAt(x) {
                return this.districts.find(d => x >= d.x && x < d.x + d.width) || this.districts[0];
            }

            getBuildingAt(x) {
                for (let district of this.districts) {
                    for (let building of district.buildings) {
                        if (x >= building.x && x < building.x + 100) {
                            return building;
                        }
                    }
                }
                return null;
            }
        }

        // ==================== MEGA DIALOGUE GENERATOR ====================
        class DialogueGenerator {
            constructor() {
                this.firstNames = [
                    "James", "Mary", "John", "Patricia", "Robert", "Jennifer", "Michael", "Linda",
                    "William", "Elizabeth", "David", "Barbara", "Richard", "Susan", "Joseph", "Jessica",
                    "Thomas", "Sarah", "Charles", "Karen", "Christopher", "Nancy", "Daniel", "Lisa",
                    "Matthew", "Betty", "Anthony", "Margaret", "Donald", "Sandra", "Mark", "Ashley",
                    "Paul", "Kimberly", "Steven", "Donna", "Andrew", "Michelle", "Kenneth", "Dorothy",
                    "George", "Carol", "Joshua", "Amanda", "Kevin", "Melissa", "Brian", "Deborah"
                ];

                this.lastNames = [
                    "Smith", "Johnson", "Williams", "Brown", "Jones", "Garcia", "Miller", "Davis",
                    "Rodriguez", "Martinez", "Hernandez", "Lopez", "Gonzalez", "Wilson", "Anderson",
                    "Thomas", "Taylor", "Moore", "Jackson", "Martin", "Lee", "Perez", "Thompson",
                    "White", "Harris", "Sanchez", "Clark", "Ramirez", "Lewis", "Robinson", "Walker",
                    "Young", "Allen", "King", "Wright", "Scott", "Torres", "Nguyen", "Hill"
                ];

                this.occupations = [
                    "detective", "journalist", "lawyer", "doctor", "teacher", "artist",
                    "musician", "chef", "driver", "security", "nurse", "engineer",
                    "architect", "photographer", "writer", "scientist", "professor",
                    "accountant", "business owner", "student", "retired", "bartender",
                    "sailor", "priest", "librarian", "factory worker", "clerk"
                ];

                this.relationships = [
                    "friend", "enemy", "lover", "spouse", "ex-spouse", "sibling",
                    "parent", "child", "cousin", "colleague", "boss", "employee",
                    "neighbor", "cellmate", "client", "stalker", "blackmailer"
                ];

                this.secrets = [
                    "having an affair", "hiding money", "lying about alibi",
                    "knows the killer", "was at the scene", "has the weapon",
                    "owes money", "was threatened", "is being blackmailed",
                    "has a criminal record", "is undercover cop", "is informant",
                    "witnessed everything", "was drugged", "lost memory",
                    "is actually the killer's relative", "works for the mafia"
                ];

                this.crimes = [
                    "MURDER", "ROBBERY", "ASSAULT", "BURGLARY", "FRAUD",
                    "KIDNAPPING", "ARSON", "POISONING", "STRANGLING", "SHOOTING"
                ];
            }

            generateNPC(id, district, building, floor) {
                const firstName = this.firstNames[Math.floor(Math.random() * this.firstNames.length)];
                const lastName = this.lastNames[Math.floor(Math.random() * this.lastNames.length)];
                const name = `${firstName} ${lastName}`;
                const occupation = this.occupations[Math.floor(Math.random() * this.occupations.length)];
                
                // Generate 10-15 dialogue questions
                const dialogue = [];
                for (let i = 0; i < 12 + Math.floor(Math.random() * 4); i++) {
                    const type = Math.floor(Math.random() * 8);
                    let question = "", answer = "";
                    
                    switch(type) {
                        case 0:
                            question = "Where were you last night?";
                            answer = Math.random() > 0.5 ? "At home, alone." : "At work, with colleagues.";
                            break;
                        case 1:
                            question = "Did you know the victim?";
                            answer = Math.random() > 0.5 ? "Yes, we were friends." : "No, never met them.";
                            break;
                        case 2:
                            question = "Did you see anything suspicious?";
                            answer = Math.random() > 0.5 ? "I saw someone running away." : "No, nothing unusual.";
                            break;
                        case 3:
                            question = "Do you have any secrets?";
                            answer = "I'm " + this.secrets[Math.floor(Math.random() * this.secrets.length)] + ".";
                            break;
                        case 4:
                            question = "Who do you suspect?";
                            answer = "Maybe " + this.firstNames[Math.floor(Math.random() * this.firstNames.length)] + "?";
                            break;
                        case 5:
                            question = "What do you do for a living?";
                            answer = "I'm a " + occupation + ".";
                            break;
                        case 6:
                            question = "How long have you lived here?";
                            answer = (Math.floor(Math.random() * 20) + 1) + " years.";
                            break;
                        case 7:
                            question = "Is there anything else?";
                            answer = ["No", "Be careful", "The killer is still out there"][Math.floor(Math.random() * 3)];
                            break;
                    }
                    dialogue.push({ question, answer });
                }
                
                return {
                    id,
                    name,
                    occupation,
                    district: district.name,
                    building: building.name,
                    floor,
                    x: building.x + 20 + Math.random() * 60,
                    y: 500 - (floor * 40) - 20,
                    dialogue,
                    interrogated: false,
                    trust: 50 + Math.floor(Math.random() * 50),
                    secrets: [],
                    isKiller: false
                };
            }

            generateCase(district) {
                const caseId = Math.floor(Math.random() * 10000).toString().padStart(4, '0');
                const victim = this.firstNames[Math.floor(Math.random() * this.firstNames.length)] + " " +
                              this.lastNames[Math.floor(Math.random() * this.lastNames.length)];
                const crime = this.crimes[Math.floor(Math.random() * this.crimes.length)];
                
                // Generate NPCs for this district (30-50 NPCs)
                const npcs = [];
                let npcId = 0;
                
                district.buildings.forEach(building => {
                    for (let floor = 0; floor < building.floors; floor++) {
                        // 2-4 NPCs per floor
                        const npcCount = 2 + Math.floor(Math.random() * 3);
                        for (let i = 0; i < npcCount; i++) {
                            const npc = this.generateNPC(npcId++, district, building, floor);
                            npcs.push(npc);
                        }
                    }
                });
                
                // Randomly select killer
                const killerIndex = Math.floor(Math.random() * npcs.length);
                npcs[killerIndex].isKiller = true;
                
                // Generate evidence
                const evidence = [];
                for (let i = 0; i < 8 + Math.floor(Math.random() * 5); i++) {
                    evidence.push({
                        id: i,
                        type: this.secrets[Math.floor(Math.random() * this.secrets.length)].toUpperCase(),
                        found: false,
                        x: district.x + Math.random() * district.width,
                        y: 450 + Math.random() * 50,
                        linkedNPC: Math.floor(Math.random() * npcs.length)
                    });
                }
                
                return {
                    id: caseId,
                    district: district.name,
                    victim,
                    crime,
                    npcs,
                    evidence,
                    killerId: killerIndex,
                    solved: false
                };
            }
        }

        // ==================== PLAYER CLASS ====================
        class Player {
            constructor(name, city) {
                this.name = name;
                this.x = 100;
                this.y = city.groundLevel - 40;
                this.width = 20;
                this.height = 40;
                this.health = 100;
                this.stamina = 100;
                this.money = 500;
                this.speed = 3;
                this.direction = 1; // 1 right, -1 left
                this.inventory = [];
                this.maxInventory = 8;
                this.activeCase = null;
                this.cases = [];
                this.solvedCases = 0;
                this.isOnGround = true;
                this.currentBuilding = null;
                this.currentFloor = 0;
            }

            move(dx, city) {
                const newX = this.x + dx * this.speed;
                
                // Check district boundaries
                if (newX >= 0 && newX < 1280 - this.width) {
                    this.x = newX;
                    if (dx > 0) this.direction = 1;
                    if (dx < 0) this.direction = -1;
                    
                    // Enter/exit buildings
                    const building = city.getBuildingAt(this.x);
                    if (building && !this.currentBuilding) {
                        this.currentBuilding = building;
                        this.y = 500 - 40; // Ground floor
                        this.currentFloor = 0;
                    } else if (!building) {
                        this.currentBuilding = null;
                        this.y = city.groundLevel - 40;
                    }
                }
            }

            goUp() {
                if (this.currentBuilding && this.currentFloor < this.currentBuilding.floors - 1) {
                    this.currentFloor++;
                    this.y -= 40;
                }
            }

            goDown() {
                if (this.currentBuilding && this.currentFloor > 0) {
                    this.currentFloor--;
                    this.y += 40;
                } else if (this.currentBuilding && this.currentFloor === 0) {
                    this.currentBuilding = null;
                    this.y = 500 - 40;
                }
            }

            addToInventory(item) {
                if (this.inventory.length < this.maxInventory) {
                    this.inventory.push(item);
                    return true;
                }
                return false;
            }
        }

        // ==================== GAME STATE ====================
        let canvas = document.getElementById('gameCanvas');
        let ctx = canvas.getContext('2d');
        ctx.imageSmoothingEnabled = false;
        
        let city = new CityGenerator();
        let dialogueGen = new DialogueGenerator();
        let player = null;
        let cases = [];
        let keys = {};
        
        // UI Elements
        let dialogueBox = document.getElementById('dialogueBox');
        let currentNPC = null;
        let dialogueIndex = 0;
        
        // Game time
        let gameHour = 8;
        let gameMinute = 0;

        // ==================== AUTH ====================
        document.getElementById('authButton').addEventListener('click', () => {
            let name = document.getElementById('authUsername').value.trim();
            if (!name) name = "DETECTIVE";
            
            player = new Player(name, city);
            document.getElementById('playerName').textContent = name;
            document.getElementById('authScreen').style.display = 'none';
            
            // Generate first case in random district
            let firstDistrict = city.districts[Math.floor(Math.random() * city.districts.length)];
            let firstCase = dialogueGen.generateCase(firstDistrict);
            cases.push(firstCase);
            player.activeCase = firstCase;
            
            updateUI();
            gameLoop();
        });

        // ==================== INPUT HANDLING ====================
        window.addEventListener('keydown', (e) => {
            const key = e.key.toLowerCase();
            keys[key] = true;
            
            if (key === 'e' && !dialogueBox.classList.contains('active')) {
                interact();
            }
            
            if (key === 'w' || key === 'arrowup') {
                player.goUp();
            }
            
            if (key === 's' || key === 'arrowdown') {
                player.goDown();
            }
            
            if (key >= '1' && key <= '8') {
                selectInventorySlot(parseInt(key) - 1);
            }
        });

        window.addEventListener('keyup', (e) => {
            keys[e.key.toLowerCase()] = false;
        });

        function handleMovement() {
            if (!player || dialogueBox.classList.contains('active')) return;
            
            if (keys['a'] || keys['arrowleft']) {
                player.move(-1, city);
            }
            if (keys['d'] || keys['arrowright']) {
                player.move(1, city);
            }
        }

        function interact() {
            if (!player || !player.activeCase) return;
            
            // Check for NPCs in current building/floor
            player.activeCase.npcs.forEach(npc => {
                if (npc.building === player.currentBuilding?.name && npc.floor === player.currentFloor) {
                    const dist = Math.abs(player.x - npc.x);
                    if (dist < 50) {
                        startDialogue(npc);
                    }
                }
            });
            
            // Check for evidence
            player.activeCase.evidence.forEach(evidence => {
                if (!evidence.found) {
                    const dist = Math.abs(player.x - evidence.x);
                    if (dist < 30 && Math.abs(player.y - evidence.y) < 30) {
                        evidence.found = true;
                        if (player.addToInventory(evidence)) {
                            showNotification("EVIDENCE FOUND", evidence.type);
                        }
                        updateUI();
                    }
                }
            });
        }

        // ==================== DIALOGUE ====================
        function startDialogue(npc) {
            currentNPC = npc;
            dialogueIndex = 0;
            
            document.getElementById('dialogueName').textContent = npc.name + " · " + npc.occupation;
            document.getElementById('dialogueText').textContent = "What do you want to ask?";
            
            showDialogueOptions();
            dialogueBox.classList.add('active');
        }

        function showDialogueOptions() {
            if (!currentNPC) return;
            
            const options = document.getElementById('dialogueOptions');
            options.innerHTML = '';
            
            // Show 5 questions at a time
            const startIdx = dialogueIndex * 5;
            for (let i = 0; i < 5; i++) {
                const q = currentNPC.dialogue[startIdx + i];
                if (!q) break;
                
                let opt = document.createElement('div');
                opt.className = 'dialogue-option';
                opt.textContent = '❓ ' + q.question;
                opt.addEventListener('click', () => {
                    document.getElementById('dialogueText').textContent = q.answer;
                    
                    // Update trust
                    currentNPC.trust += Math.random() * 5;
                    
                    // Chance for evidence
                    if (Math.random() > 0.8) {
                        let evidence = player.activeCase.evidence.find(e => !e.found && e.linkedNPC === currentNPC.id);
                        if (evidence) {
                            evidence.found = true;
                            player.addToInventory(evidence);
                            showNotification("EVIDENCE FOUND", evidence.type);
                        }
                    }
                    
                    setTimeout(() => {
                        dialogueIndex++;
                        if (dialogueIndex * 5 < currentNPC.dialogue.length) {
                            showDialogueOptions();
                        } else {
                            // End dialogue
                            document.getElementById('dialogueText').textContent = "That's all I know.";
                            let endOpt = document.createElement('div');
                            endOpt.className = 'dialogue-option';
                            endOpt.textContent = '🚪 END CONVERSATION';
                            endOpt.addEventListener('click', () => {
                                dialogueBox.classList.remove('active');
                            });
                            options.innerHTML = '';
                            options.appendChild(endOpt);
                        }
                    }, 800);
                });
                options.appendChild(opt);
            }
            
            // Add accuse option
            let accuseOpt = document.createElement('div');
            accuseOpt.className = 'dialogue-option';
            accuseOpt.textContent = '⚖️ ACCUSE';
            accuseOpt.addEventListener('click', () => {
                if (currentNPC.isKiller) {
                    solveCase(currentNPC);
                } else {
                    document.getElementById('dialogueText').textContent = "You're wrong! I'm innocent!";
                }
            });
            options.appendChild(accuseOpt);
            
            // Add leave option
            let leaveOpt = document.createElement('div');
            leaveOpt.className = 'dialogue-option';
            leaveOpt.textContent = '🚪 LEAVE';
            leaveOpt.addEventListener('click', () => {
                dialogueBox.classList.remove('active');
            });
            options.appendChild(leaveOpt);
        }

        // ==================== CASE SOLVING ====================
        function solveCase(killer) {
            let solved = document.getElementById('solvedScreen');
            let stats = document.getElementById('solvedStats');
            
            let evidenceFound = player.activeCase.evidence.filter(e => e.found).length;
            let totalEvidence = player.activeCase.evidence.length;
            
            stats.innerHTML = `
                KILLER: ${killer.name}<br>
                VICTIM: ${player.activeCase.victim}<br>
                CRIME: ${player.activeCase.crime}<br>
                EVIDENCE: ${evidenceFound}/${totalEvidence}<br>
                REWARD: $${500 + evidenceFound * 50}
            `;
            
            player.money += 500 + evidenceFound * 50;
            player.solvedCases++;
            
            solved.style.display = 'flex';
            
            // Remove solved case
            cases = cases.filter(c => c.id !== player.activeCase.id);
            
            if (cases.length === 0) {
                // Generate new case
                let district = city.districts[Math.floor(Math.random() * city.districts.length)];
                let newCase = dialogueGen.generateCase(district);
                cases.push(newCase);
                player.activeCase = newCase;
            } else {
                player.activeCase = cases[0];
            }
            
            updateUI();
        }

        document.getElementById('continueButton').addEventListener('click', () => {
            document.getElementById('solvedScreen').style.display = 'none';
        });

        // ==================== UI ====================
        function updateUI() {
            if (!player) return;
            
            document.getElementById('playerHealth').textContent = Math.floor(player.health);
            document.getElementById('playerStamina').textContent = Math.floor(player.stamina);
            document.getElementById('playerMoney').textContent = player.money;
            
            let district = city.getDistrictAt(player.x);
            document.getElementById('currentDistrict').textContent = district ? district.name : "?";
            
            document.getElementById('caseCount').textContent = cases.length + " CASES";
            
            // Update inventory
            let invBar = document.getElementById('inventoryBar');
            invBar.innerHTML = '';
            
            for (let i = 0; i < player.maxInventory; i++) {
                let slot = document.createElement('div');
                slot.className = 'inventory-slot';
                if (player.inventory[i]) {
                    slot.classList.add('has-item');
                }
                invBar.appendChild(slot);
            }
        }

        function selectInventorySlot(index) {
            let slots = document.querySelectorAll('.inventory-slot');
            slots.forEach((slot, i) => {
                if (i === index) {
                    slot.classList.add('selected');
                } else {
                    slot.classList.remove('selected');
                }
            });
        }

        function showNotification(title, message) {
            let notif = document.createElement('div');
            notif.className = 'notification';
            notif.innerHTML = `<strong>${title}</strong><br>${message}`;
            document.getElementById('gameContainer').appendChild(notif);
            
            setTimeout(() => {
                notif.remove();
            }, 3000);
        }

        // ==================== RENDERING ====================
        function render() {
            if (!player) return;
            
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Sky gradient
            let gradient = ctx.createLinearGradient(0, 0, 0, canvas.height);
            gradient.addColorStop(0, '#0a1a2a');
            gradient.addColorStop(0.7, '#2a2a2a');
            ctx.fillStyle = gradient;
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // Draw ground
            ctx.fillStyle = '#3a3a3a';
            ctx.fillRect(0, city.groundLevel, canvas.width, canvas.height - city.groundLevel);
            
            // Draw ground line
            ctx.strokeStyle = '#8b4513';
            ctx.lineWidth = 4;
            ctx.beginPath();
            ctx.moveTo(0, city.groundLevel);
            ctx.lineTo(canvas.width, city.groundLevel);
            ctx.stroke();
            
            // Draw districts and buildings
            city.districts.forEach(district => {
                // District background (sidewalk)
                ctx.fillStyle = district.color + '40';
                ctx.fillRect(district.x, city.groundLevel - 10, district.width, 10);
                
                // Draw buildings
                district.buildings.forEach(building => {
                    // Building base
                    ctx.fillStyle = '#4a4a4a';
                    ctx.fillRect(building.x, city.groundLevel - (building.floors * 40), 80, building.floors * 40);
                    
                    // Windows
                    ctx.fillStyle = '#ffd700';
                    for (let floor = 0; floor < building.floors; floor++) {
                        for (let w = 0; w < 3; w++) {
                            ctx.fillRect(building.x + 10 + w * 20, city.groundLevel - (floor * 40) - 30, 10, 10);
                        }
                    }
                    
                    // Building name
                    ctx.fillStyle = '#fff';
                    ctx.font = '10px Courier New';
                    ctx.fillText(building.name.substring(0, 8), building.x + 5, city.groundLevel - (building.floors * 40) - 5);
                });
            });
            
            // Draw NPCs
            if (player.activeCase) {
                player.activeCase.npcs.forEach(npc => {
                    // Only draw if in same building/floor or outside
                    if (player.currentBuilding && npc.building === player.currentBuilding.name && npc.floor === player.currentFloor) {
                        // Draw NPC
                        ctx.fillStyle = npc.isKiller ? '#8b0000' : '#8b4513';
                        ctx.fillRect(npc.x, npc.y, 20, 40);
                        
                        // Head
                        ctx.fillStyle = '#ffdbac';
                        ctx.fillRect(npc.x + 4, npc.y - 10, 12, 12);
                        
                        // Eyes
                        ctx.fillStyle = '#000';
                        ctx.fillRect(npc.x + 7, npc.y - 6, 2, 2);
                        ctx.fillRect(npc.x + 11, npc.y - 6, 2, 2);
                        
                        // Name
                        ctx.fillStyle = '#fff';
                        ctx.font = '8px Courier New';
                        ctx.fillText(npc.name.split(' ')[0], npc.x, npc.y - 15);
                    }
                });
                
                // Draw evidence
                player.activeCase.evidence.forEach(evidence => {
                    if (!evidence.found && Math.abs(player.y - evidence.y) < 100) {
                        ctx.fillStyle = '#ffd700';
                        ctx.beginPath();
                        ctx.arc(evidence.x, evidence.y, 8, 0, Math.PI * 2);
                        ctx.fill();
                        
                        ctx.fillStyle = '#000';
                        ctx.font = '12px Courier New';
                        ctx.fillText('?', evidence.x - 4, evidence.y + 4);
                    }
                });
            }
            
            // Draw player
            ctx.fillStyle = '#8b4513';
            ctx.fillRect(player.x, player.y, player.width, player.height);
            
            // Head
            ctx.fillStyle = '#ffdbac';
            ctx.fillRect(player.x + 4, player.y - 10, 12, 12);
            
            // Hat
            ctx.fillStyle = '#2a2a2a';
            ctx.fillRect(player.x, player.y - 15, 20, 5);
            
            // Eyes (direction)
            ctx.fillStyle = '#000';
            if (player.direction > 0) {
                ctx.fillRect(player.x + 7, player.y - 6, 2, 2);
                ctx.fillRect(player.x + 11, player.y - 6, 2, 2);
            } else {
                ctx.fillRect(player.x + 4, player.y - 6, 2, 2);
                ctx.fillRect(player.x + 8, player.y - 6, 2, 2);
            }
            
            // Update time
            gameMinute++;
            if (gameMinute >= 60) {
                gameMinute = 0;
                gameHour = (gameHour + 1) % 24;
            }
            document.getElementById('currentTime').textContent = 
                `${gameHour.toString().padStart(2,'0')}:${gameMinute.toString().padStart(2,'0')}`;
            
            updateUI();
        }

        // ==================== GAME LOOP ====================
        function gameLoop() {
            handleMovement();
            render();
            requestAnimationFrame(gameLoop);
        }
    </script>
</body>
</html>
