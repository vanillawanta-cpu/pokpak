<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KarGwen - สมดุลคานทะเล</title>
    <link href="https://fonts.googleapis.com/css2?family=Mitr:wght@300;500;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #4fc3f7;
            --mansion-gold: #d4af37;
            --mercury: #e74c3c;
            --sand: #f4d03f;
        }

        body, html {
            margin: 0; padding: 0;
            font-family: 'Mitr', sans-serif;
            overflow: hidden;
            background: #1a1a2e;
        }

        /* --- 1. หน้า Welcome (Login Screen) --- */
        #welcome-screen {
            position: fixed;
            width: 100%; height: 100vh;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            display: flex; flex-direction: column;
            justify-content: center; align-items: center;
            z-index: 1000; transition: transform 0.8s cubic-bezier(0.65, 0, 0.35, 1);
        }

        .text-3d-wrapper {
            perspective: 1000px;
            margin-bottom: 20px;
        }

        .text-3d {
            font-size: 100px; font-weight: 600;
            color: var(--primary);
            text-shadow: 0 1px 0 #398cb1, 0 2px 0 #3582a4, 0 3px 0 #2e718f, 
                         0 4px 0 #275f78, 0 10px 20px rgba(0,0,0,0.5);
            animation: float 3s infinite ease-in-out;
            letter-spacing: 5px;
        }

        .welcome-msg { color: white; font-size: 1.5rem; margin-bottom: 30px; opacity: 0.8; }

        .btn-start {
            padding: 15px 50px; font-size: 1.2rem;
            background: var(--primary); color: white;
            border: none; border-radius: 50px; cursor: pointer;
            box-shadow: 0 10px 20px rgba(79, 195, 247, 0.3);
            transition: 0.3s;
        }

        .btn-start:hover { transform: scale(1.1); background: #81d4fa; }

        /* --- 2. หน้า Simulator (Beach Theme) --- */
        #sim-screen {
            display: none; width: 100%; height: 100vh;
            background: linear-gradient(to bottom, #87CEEB 0%, #87CEEB 50%, #0077be 50%, #005a91 75%, var(--sand) 75%, #d4a373 100%);
            position: relative;
        }

        /* ของตกแต่ง */
        .palm { position: absolute; bottom: 25%; left: 30px; font-size: 180px; z-index: 2; }
        .castle { position: absolute; bottom: 25%; right: 50px; font-size: 100px; }
        .crab { position: absolute; bottom: 5%; left: 20%; font-size: 40px; animation: crabMove 10s infinite linear; }
        .yacht { position: absolute; top: 52%; right: -150px; font-size: 80px; animation: yachtSailing 25s infinite linear; }

        /* ระบบคาน (เสาคฤหาสน์) */
        .fulcrum-container {
            position: absolute; bottom: 25%; left: 50%; transform: translateX(-50%);
            width: 120px; height: 120px;
            background: linear-gradient(to right, #e0e0e0, #ffffff, #bdbdbd);
            border: 4px solid var(--mansion-gold); border-radius: 10px 10px 0 0;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .beam {
            position: absolute; bottom: calc(25% + 120px); left: 10%;
            width: 80%; height: 25px;
            background: var(--mansion-gold);
            border: 4px solid #b8860b; border-radius: 5px;
            transition: transform 0.3s ease-out;
            transform-origin: center center;
            z-index: 10;
        }

        .object {
            position: absolute; bottom: 25px;
            font-size: 60px; text-align: center;
            transition: left 0.3s, transform 0.3s;
        }

        /* --- 3. ม่านดึงลง (Pull-down Curtain Control) --- */
        .curtain-panel {
            position: absolute; top: 0; left: 50%;
            transform: translateX(-50%) translateY(-92%);
            width: 600px; background: rgba(255, 255, 255, 0.95);
            border-radius: 0 0 30px 30px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.3);
            transition: transform 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            z-index: 100; padding: 20px;
        }

        .curtain-panel.open { transform: translateX(-50%) translateY(0); }

        .pull-tab {
            position: absolute; bottom: -40px; left: 50%;
            transform: translateX(-50%);
            background: var(--mansion-gold); color: white;
            padding: 5px 25px; border-radius: 0 0 15px 15px;
            cursor: pointer; font-weight: bold; font-size: 14px;
        }

        .control-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }

        /* สไตล์แท่งปรอท (Mercury Sliders) */
        .mercury-group { margin-bottom: 15px; }
        .slider-container { display: flex; align-items: center; gap: 10px; }
        
        input[type="range"] {
            -webkit-appearance: none; width: 100%; height: 12px;
            background: #ddd; border-radius: 10px; outline: none;
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none; width: 20px; height: 20px;
            background: var(--mercury); border-radius: 50%; cursor: pointer;
            border: 2px solid white;
        }

        input[type="number"] {
            width: 60px; padding: 5px; border: 2px solid var(--primary);
            border-radius: 8px; font-family: 'Mitr';
        }

        select {
            width: 100%; padding: 8px; border-radius: 8px;
            border: 2px solid var(--mansion-gold); margin-bottom: 10px;
        }

        .reset-btn {
            grid-column: span 2; padding: 10px;
            background: #e74c3c; color: white; border: none;
            border-radius: 10px; cursor: pointer; font-size: 16px;
        }

        /* Animations */
        @keyframes float { 0%, 100% { transform: translateY(0) rotateX(10deg); } 50% { transform: translateY(-20px) rotateX(20deg); } }
        @keyframes crabMove { 0% { left: 10%; transform: scaleX(1); } 50% { left: 80%; transform: scaleX(-1); } 100% { left: 10%; transform: scaleX(1); } }
        @keyframes yachtSailing { from { right: -200px; } to { right: 110%; } }

    </style>
</head>
<body>

    <div id="welcome-screen">
        <div class="text-3d-wrapper">
            <div class="text-3d">KarGwen</div>
        </div>
        <div class="welcome-msg">ยินดีต้อนรับสู่สมดุลคานทะเล</div>
        <button class="btn-start" onclick="enterApp()">เริ่มต้นการจำลอง</button>
    </div>

    <div id="sim-screen">
        <div class="yacht">🛥️</div>
        <div class="palm">🌴</div>
        <div class="castle">🏰</div>
        <div class="crab">🦀</div>

        <div class="fulcrum-container"></div>
        <div class="beam" id="beam">
            <div id="obj1" class="object">🐱</div>
            <div id="obj2" class="object">📦</div>
        </div>

        <div class="curtain-panel" id="curtain">
            <div class="pull-tab" onclick="toggleCurtain()">ดึงเพื่อตั้งค่า ▼</div>
            <h3 style="text-align: center; margin-top: 0; color: #2c3e50;">แผงควบคุมสมดุล</h3>
            
            <div class="control-grid">
                <div class="mercury-group">
                    <strong>วัตถุที่ 1</strong>
                    <select id="type1" onchange="updateSim()">
                        <option value="cat">🐱 Cat</option><option value="dog">🐶 Dog</option>
                        <option value="glass">🍷 Glass</option><option value="lion">🦁 Lion</option>
                        <option value="frog">🐸 Frog</option><option value="chicken">🐔 Chicken</option>
                        <option value="box">📦 Box</option><option value="pig">🐷 Pig</option>
                    </select>
                    <label>มวล (kg):</label>
                    <div class="slider-container">
                        <input type="range" id="m1-s" min="1" max="100" value="20" oninput="sync(this, 'm1-n')">
                        <input type="number" id="m1-n" value="20" oninput="sync(this, 'm1-s')">
                    </div>
                    <label>ระยะวาง (m):</label>
                    <div class="slider-container">
                        <input type="range" id="d1-s" min="-40" max="40" value="-25" oninput="sync(this, 'd1-n')">
                        <input type="number" id="d1-n" value="-25" oninput="sync(this, 'd1-s')">
                    </div>
                </div>

                <div class="mercury-group">
                    <strong>วัตถุที่ 2</strong>
                    <select id="type2" onchange="updateSim()">
                        <option value="cat">🐱 Cat</option><option value="dog">🐶 Dog</option>
                        <option value="lion">🦁 Lion</option><option value="box" selected>📦 Box</option>
                        <option value="pig">🐷 Pig</option>
                    </select>
                    <label>มวล (kg):</label>
                    <div class="slider-container">
                        <input type="range" id="m2-s" min="1" max="100" value="20" oninput="sync(this, 'm2-n')">
                        <input type="number" id="m2-n" value="20" oninput="sync(this, 'm2-s')">
                    </div>
                    <label>ระยะวาง (m):</label>
                    <div class="slider-container">
                        <input type="range" id="d2-s" min="-40" max="40" value="25" oninput="sync(this, 'd2-n')">
                        <input type="number" id="d2-n" value="25" oninput="sync(this, 'd2-s')">
                    </div>
                </div>

                <button class="reset-btn" onclick="resetAll()">รีเซ็ตการเล่น</button>
            </div>
        </div>
    </div>

    <script>
        const emojis = { cat:'🐱', dog:'🐶', glass:'🍷', lion:'🦁', frog:'🐸', chicken:'🐔', box:'📦', pig:'🐷' };

        function enterApp() {
            document.getElementById('welcome-screen').style.transform = 'translateY(-100%)';
            document.getElementById('sim-screen').style.display = 'block';
            setTimeout(() => toggleCurtain(), 1000); // เปิดม่านโชว์ตอนเริ่ม
            updateSim();
        }

        function toggleCurtain() {
            const curtain = document.getElementById('curtain');
            curtain.classList.toggle('open');
            const tab = document.querySelector('.pull-tab');
            tab.innerHTML = curtain.classList.contains('open') ? 'เก็บแผงควบคุม ▲' : 'ดึงเพื่อตั้งค่า ▼';
        }

        function sync(el, targetId) {
            document.getElementById(targetId).value = el.value;
            updateSim();
        }

        function updateSim() {
            const m1 = parseFloat(document.getElementById('m1-n').value);
            const d1 = parseFloat(document.getElementById('d1-n').value);
            const m2 = parseFloat(document.getElementById('m2-n').value);
            const d2 = parseFloat(document.getElementById('d2-n').value);

            // อัปเดตรูปสัตว์
            document.getElementById('obj1').innerText = emojis[document.getElementById('type1').value];
            document.getElementById('obj2').innerText = emojis[document.getElementById('type2').value];

            // วางตำแหน่งวัตถุบนคาน (0 คือกึ่งกลาง)
            document.getElementById('obj1').style.left = (50 + d1) + '%';
            document.getElementById('obj2').style.left = (50 + d2) + '%';

            // ขนาดวัตถุตามมวล
            document.getElementById('obj1').style.transform = `scale(${0.5 + m1/50})`;
            document.getElementById('obj2').style.transform = `scale(${0.5 + m2/50})`;

            // คำนวณสมดุล (Torque = Mass * Distance)
            const torque = (m1 * d1) + (m2 * d2);
            // ปรับองศาการเอียงสูงสุดไม่เกิน 15 องศา
            const angle = Math.max(-15, Math.min(15, torque / 50));
            document.getElementById('beam').style.transform = `rotate(${angle}deg)`;
        }

        function resetAll() {
            document.getElementById('m1-s').value = 20; document.getElementById('m1-n').value = 20;
            document.getElementById('m2-s').value = 20; document.getElementById('m2-n').value = 20;
            document.getElementById('d1-s').value = -25; document.getElementById('d1-n').value = -25;
            document.getElementById('d2-s').value = 25; document.getElementById('d2-n').value = 25;
            updateSim();
        }
    </script>
</body>
</html>

