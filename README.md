# Birthday-Surprise
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday! ✨</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;700&family=Pacifico&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            background: #1a1a2e; color: #fff; font-family: 'Poppins', sans-serif;
            text-align: center; overflow: hidden; min-height: 100vh;
            display: flex; align-items: center; justify-content: center;
            transition: background 0.5s ease;
        }

        body.party-mode { background: linear-gradient(135deg, #2d004d, #5d005d, #b31b6d); }

        /* Flash Effect for the reveal */
        body.flash { background: #fff !important; transition: 0.1s; }

        .container {
            position: relative; z-index: 20; padding: 40px 20px;
            background: rgba(255, 255, 255, 0.1); border-radius: 30px;
            backdrop-filter: blur(15px); border: 1px solid rgba(255, 255, 255, 0.2);
            width: 90%; max-width: 400px; min-height: 450px;
        }

        .wishing-text { font-family: 'Pacifico', cursive; font-size: 2rem; margin-bottom: 20px; }
        .game-btn {
            background: #ffd700; color: #333; border: none; padding: 12px 25px;
            border-radius: 50px; font-weight: bold; cursor: pointer; margin: 10px; transition: 0.3s;
        }

        /* --- GIFT BOX MECHANISM --- */
        #gift-scene { display: none; flex-direction: column; align-items: center; justify-content: center; }
        
        .gift-box {
            font-size: 6.5rem; cursor: pointer; display: inline-block;
            transition: all 0.1s ease;
            filter: drop-shadow(0 0 0px gold);
        }

        /* The shaking gets faster via JS class */
        .shake-level { animation: wobble var(--speed) infinite ease-in-out; }

        @keyframes wobble {
            0%, 100% { transform: rotate(0) scale(1); }
            25% { transform: rotate(-5deg) scale(1.1); }
            75% { transform: rotate(5deg) scale(1.1); }
        }

        .tap-count { font-weight: bold; color: #ffd700; font-size: 1.2rem; margin-top: 15px; }

        /* --- CENTERED CAKE --- */
        .cake-wrapper { position: relative; display: flex; flex-direction: column; align-items: center; justify-content: center; margin: 50px auto 20px; width: fit-content; }
        .cake-emoji { font-size: 6.5rem; line-height: 1; z-index: 10; }
        .candle { width: 10px; height: 40px; background: #fff; border-radius: 3px; position: absolute; top: -25px; z-index: 15; }
        .flame {
            width: 16px; height: 26px; background: radial-gradient(circle at 50% 100%, #fff, #fffa00, #ff4500);
            border-radius: 50% 50% 20% 20%; position: absolute; top: -24px; left: 50%;
            transform: translateX(-50%); animation: flicker 0.1s infinite alternate; z-index: 16;
        }
        @keyframes flicker { 0% { transform: translateX(-50%) scale(1); } 100% { transform: translateX(-50%) scale(1.1); } }

        /* --- GOLDEN TICKET --- */
        #ticket-wrapper {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.9); z-index: 150; display: none;
            align-items: center; justify-content: center;
        }
        .golden-ticket {
            background: linear-gradient(135deg, #bf953f, #fcf6ba, #b38728, #fbf5b7, #aa771c);
            color: #4b3200; padding: 40px 30px; border-radius: 15px; width: 85%; max-width: 350px;
            box-shadow: 0 0 50px rgba(255, 215, 0, 0.8); border: 4px solid #fff;
            animation: ticketIn 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }
        @keyframes ticketIn { from { transform: scale(0.5) translateY(100px); opacity: 0; } to { transform: scale(1) translateY(0); opacity: 1; } }
        
        /* Ribbons & Balloons */
        .ribbon-container { position: fixed; top: 0; left: 0; width: 100%; height: 150px; pointer-events: none; z-index: 10; display: none; }
        .ribbon { position: absolute; top: -10px; width: 8px; height: 140px; border-radius: 0 0 5px 5px; animation: swing 3s infinite ease-in-out; transform-origin: top; }
        @keyframes swing { 0%, 100% { transform: rotate(-6deg); } 50% { transform: rotate(6deg); } }

        .balloon-container { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 5; }
        .balloon { position: absolute; bottom: -150px; width: 75px; height: 95px; border-radius: 50%; animation: floatUp 7s ease-in forwards; }
        @keyframes floatUp { 0% { transform: translateY(0); } 100% { transform: translateY(-130vh); } }
    </style>
</head>
<body id="body">

    <div class="ribbon-container" id="ribbon-box"></div>
    <div class="balloon-container" id="balloon-zone"></div>

    <div class="container" id="main-ui">
        <div id="game-content">
            <h1 class="wishing-text">Is it your Birthday?</h1>
            <button class="game-btn" onclick="startLoading()">Yes, it is! ✨</button>
        </div>

        <div id="gift-scene">
            <h1 class="wishing-text">Something's inside...</h1>
            <p>Tap fast to break it open!</p>
            <div class="gift-box shake-level" id="gift-box" style="--speed: 1.5s" onclick="tapGift()">🎁</div>
            <div class="tap-count" id="taps-left">10 Taps to go</div>
        </div>
    </div>

    <div id="ticket-wrapper">
        <div class="golden-ticket">
            <h2 style="font-family: 'Pacifico', cursive; font-size: 1.8rem; border-bottom: 2px dashed #4b3200; padding-bottom: 10px; margin-bottom: 20px;">Golden Ticket</h2>
            <p style="font-weight: 800; font-size: 1.2rem; line-height: 1.6;">
                Valid for everyday,<br>
                Unlimited Smiles & <br>
                Available for Listening.
            </p>
            <p style="font-size: 0.9rem; font-style: italic; margin-top: 25px; border-top: 1px solid rgba(75,50,0,0.2); padding-top: 10px;">No Expiration Date.</p>
            <button class="game-btn" style="margin-top: 30px; background: #4b3200; color: #fff;" onclick="location.reload()">Restart 🔄</button>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <script>
        let taps = 10;
        const box = document.getElementById('gift-box');

        function startLoading() {
            const btn = document.querySelector('.game-btn');
            btn.style.display = 'none';
            document.getElementById('game-content').innerHTML = `<h1 class="wishing-text">20 Years Later...</h1><button class="game-btn" onclick="doDecoration()">Decorate! 🎈</button>`;
        }

        function doDecoration() {
            document.getElementById('body').classList.add('party-mode');
            confetti({ particleCount: 100, spread: 70, origin: { y: 0.6 } });
            document.getElementById('game-content').innerHTML = `
                <div class="cake-wrapper"><div class="candle"><div class="flame" id="flame"></div></div><div class="cake-emoji">🎂</div></div><br>
                <button class="game-btn" id="ribbon-btn" onclick="addRibbons()">Hang Ribbons! 🎊</button>`;
        }

        function addRibbons() {
            document.getElementById('ribbon-box').style.display = 'block';
            for(let i=0; i<15; i++) {
                const r = document.createElement('div'); r.className = 'ribbon'; r.style.left = (i*7)+'%';
                r.style.backgroundColor = ['#FF4081','#FFD700','#03A9F4','#4CAF50'][i%4]; document.getElementById('ribbon-box').appendChild(r);
            }
            const btn = document.getElementById('ribbon-btn'); btn.innerHTML = "Blow Candle! 🌬️"; btn.onclick = blowCandle;
        }

        function blowCandle() {
            document.getElementById('flame').style.display = 'none';
            confetti({ particleCount: 150, spread: 70, origin: { y: 0.6 } });
            for (let i = 0; i < 30; i++) { setTimeout(() => { createBalloon(Math.random() * 90); }, i * 150); }
            setTimeout(() => {
                document.getElementById('game-content').style.display = 'none';
                document.getElementById('gift-scene').style.display = 'flex';
            }, 3000);
        }

        function createBalloon(leftPos) {
            const b = document.createElement('div'); b.className = 'balloon';
            b.style.backgroundColor = ['#FF4081','#7B1FA2','#03A9F4','#FFC107','#4CAF50'][Math.floor(Math.random()*5)];
            b.style.left = leftPos + '%';
            document.getElementById('balloon-zone').appendChild(b);
            setTimeout(() => b.remove(), 7000);
        }

        function tapGift() {
            taps--;
            
            // INCREASE MECHANISM: Faster shaking and more glow
            let newSpeed = (taps * 0.15) + 0.1; 
            box.style.setProperty('--speed', newSpeed + 's');
            box.style.filter = `drop-shadow(0 0 ${20 - taps * 2}px gold)`;
            
            document.getElementById('taps-left').innerText = `${taps} Taps to go`;
            confetti({ particleCount: 15, spread: 50, origin: { y: 0.7 } });

            if (taps <= 0) {
                // Grand Reveal Mechanism
                document.getElementById('body').classList.add('flash');
                setTimeout(() => {
                    document.getElementById('body').classList.remove('flash');
                    document.getElementById('gift-scene').style.display = 'none';
                    document.getElementById('ticket-wrapper').style.display = 'flex';
                    confetti({ particleCount: 400, spread: 120, origin: { y: 0.5 }, colors: ['#ffd700', '#ffffff', '#ff00ff'] });
                }, 150);
            }
        }
    </script>
</body>
</html>
