<html lang="te">
<head>
    <meta charset="UTF-8">
    <title>Ugadi Wishes with Sound</title>
    <style>
        :root {
            --gold: #FFD700;
            --maroon: #800000;
        }
        body, html { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background: #fffde7; font-family: 'Gautami', sans-serif; }

        /* --- Curtain Layer --- */
        .curtain-container { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 100; display: flex; transition: 2s ease-in-out; }
        .curtain { width: 50%; height: 100%; background: var(--gold); background-image: repeating-linear-gradient(to right, #FFD700, #f1c40f 40px, #FFD700 80px); box-shadow: inset 0 0 50px rgba(0,0,0,0.3); border-bottom: 8px solid #b8860b; }
        .open .left { transform: translateX(-100%); }
        .open .right { transform: translateX(100%); }

        #start-btn { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 100px; height: 100px; border-radius: 50%; border: 5px solid white; background: var(--maroon); color: gold; font-weight: bold; cursor: pointer; z-index: 101; transition: 0.3s; }

        /* --- Main Stage --- */
        .stage { width: 100%; height: 100%; display: flex; flex-direction: column; align-items: center; justify-content: center; position: relative; background: radial-gradient(circle, #fff9c4, #ffecb3); }
        
        .wishes-box { text-align: center; color: var(--maroon); padding: 30px; border: 10px double var(--gold); background: rgba(255,255,255,0.6); border-radius: 20px; z-index: 10; width: 80%; }
        h1 { font-size: 2.5rem; margin: 10px 0; }

        /* --- Interactive Bell --- */
        .bell-container { cursor: pointer; position: absolute; top: 120px; z-index: 20; animation: swing 2s ease-in-out infinite; transform-origin: top center; }
        .bell { font-size: 60px; filter: drop-shadow(0 5px 5px rgba(0,0,0,0.2)); }
        @keyframes swing { 0%, 100% { transform: rotate(-10deg); } 50% { transform: rotate(10deg); } }

        /* --- Animations --- */
        .cuckoo { position: absolute; font-size: 50px; left: -100px; top: 30%; animation: fly 8s linear infinite; z-index: 15; }
        @keyframes fly { 0% { left: -100px; transform: scaleX(1); } 50% { left: 110%; transform: scaleX(1); } 51% { transform: scaleX(-1); } 100% { left: -100px; transform: scaleX(-1); } }

        .mango { position: absolute; top: -50px; font-size: 35px; animation: fall linear forwards; }
        @keyframes fall { to { transform: translateY(110vh) rotate(360deg); } }

        .leaves-bottom { position: absolute; bottom: 0; width: 100%; display: flex; justify-content: space-around; font-size: 30px; padding: 10px; }
    </style>
</head>
<body>

    <audio id="cuckooSound" src="https://assets.mixkit.co/active_storage/sfx/1018/1018-preview.mp3" loop></audio>
    <audio id="bellSound" src="https://assets.mixkit.co/active_storage/sfx/2034/2034-preview.mp3"></audio>

    <div class="curtain-container" id="curtainBox">
        <div class="curtain left"></div>
        <button id="start-btn" onclick="openShow()">ప్రారంభం<br>(OPEN)</button>
        <div class="curtain right"></div>
    </div>

    <div class="stage">
        <div class="bell-container" onclick="ringBell()">
            <div class="bell">🔔</div>
            <p style="color: brown; font-weight: bold; margin: 0;">Tap the Bell!</p>
        </div>

        <div class="cuckoo">🐦‍⬛</div>

        <div class="wishes-box">
            <h1>నీకు మరియు మీ కుటుంబ సభ్యులకు</h1>
            <h1 style="color: #2E7D32;">శ్రీ పరాభవ నామ ఉగాది శుభాకాంక్షలు!</h1>
            <p style="font-size: 40px;">🥭 🌸 🥭</p>
        </div>

        <div class="leaves-bottom">
            🍃 🍂 🍃 🍂 🍃 🍂 🍃 🍂 🍃
        </div>
    </div>

    <script>
        function openShow() {
            // Open Curtains
            document.getElementById('curtainBox').classList.add('open');
            document.getElementById('start-btn').style.display = 'none';
            
            // Play Cuckoo Sound
            const bird = document.getElementById('cuckooSound');
            bird.volume = 0.4;
            bird.play();
        }

        function ringBell() {
            // Play Bell Sound
            const bell = document.getElementById('bellSound');
            bell.currentTime = 0;
            bell.play();

            // Drop Mangoes
            for (let i = 0; i < 10; i++) {
                setTimeout(createMango, i * 200);
            }
        }

        function createMango() {
            const m = document.createElement('div');
            m.className = 'mango';
            m.innerText = '🥭';
            m.style.left = Math.random() * 95 + 'vw';
            m.style.animationDuration = (Math.random() * 2 + 3) + 's';
            document.body.appendChild(m);
            
            // Cleanup
            setTimeout(() => m.remove(), 5000);
        }
    </script>
</body>
</html>
