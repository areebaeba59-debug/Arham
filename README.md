<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Arham ❤️</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;600&display=swap');

        :root {
            --primary: #ff4d6d;
            --secondary: #ff8fa3;
            --bg: #fff0f3;
        }

        body {
            margin: 0;
            padding: 0;
            background: var(--bg);
            font-family: 'Poppins', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
        }

        /* Floating Hearts Background */
        .bg-hearts {
            position: fixed;
            width: 100%;
            height: 100%;
            z-index: -1;
            top: 0;
            left: 0;
        }

        .heart-particle {
            position: absolute;
            color: rgba(255, 77, 109, 0.4);
            animation: float 6s infinite linear;
            pointer-events: none;
        }

        @keyframes float {
            0% { transform: translateY(110vh) scale(1); opacity: 1; }
            100% { transform: translateY(-10vh) scale(1.5); opacity: 0; }
        }

        /* NEW PREMIUM START PAGE */
        #step1 {
            text-align: center;
            cursor: pointer;
            padding: 40px;
            background: rgba(255, 255, 255, 0.4);
            backdrop-filter: blur(10px);
            border-radius: 50%;
            width: 250px;
            height: 250px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            border: 2px solid rgba(255, 77, 109, 0.2);
            box-shadow: 0 0 30px rgba(255, 77, 109, 0.3);
            transition: 0.5s;
        }

        #step1:hover {
            transform: scale(1.05);
            background: rgba(255, 255, 255, 0.6);
            box-shadow: 0 0 50px rgba(255, 77, 109, 0.5);
        }

        .main-heart {
            font-size: 80px;
            filter: drop-shadow(0 0 10px var(--primary));
            animation: pulse 1.5s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        .start-text {
            font-family: 'Dancing Script', cursive;
            font-size: 1.8rem;
            color: var(--primary);
            margin-top: 10px;
        }

        /* Card Styling */
        .glass-card {
            background: rgba(255, 255, 255, 0.95);
            padding: 40px;
            border-radius: 30px;
            box-shadow: 0 20px 50px rgba(255, 77, 109, 0.2);
            max-width: 400px;
            width: 85%;
            text-align: center;
            display: none;
            border: 2px solid white;
            animation: zoomIn 0.5s ease;
        }

        @keyframes zoomIn {
            from { transform: scale(0.5); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }

        h2 { color: var(--primary); font-family: 'Dancing Script', cursive; font-size: 2.5rem; margin-bottom: 15px; }
        .letter-text { color: #444; font-size: 1.1rem; line-height: 1.6; margin-bottom: 25px; }

        /* Buttons */
        .btn-main {
            background: var(--primary);
            color: white;
            border: none;
            padding: 14px 30px;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            font-size: 1rem;
            transition: 0.3s;
            min-width: 100px;
        }

        .btn-main:hover { transform: translateY(-3px); box-shadow: 0 5px 15px rgba(255, 77, 109, 0.4); }

        /* Quiz Buttons Row */
        .quiz-container {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 15px;
            margin-top: 20px;
            position: relative;
            min-height: 80px;
        }

        #no-btn {
            background: var(--primary); /* Same Pink Color */
            position: relative;
        }

        .hidden { display: none; }
    </style>
</head>
<body>

    <div class="bg-hearts" id="bgHearts"></div>

    <div id="step1" onclick="openLetter()">
        <div class="main-heart">💝</div>
        <div class="start-text">For Arham</div>
        <p style="font-size: 0.8rem; color: #666;">Tap to unlock</p>
    </div>

    <div id="step2" class="glass-card">
        <h2>Hi Arham! ✨</h2>
        <p class="letter-text">
            "Suno! Tum mere liye bohat khaas ho. Tumhari baatein, tumhari smile, sab kuch mere liye bohot precious hai. I just want to say..."
        </p>
        <button class="btn-main" onclick="startQuiz()">Continue ❤️</button>
    </div>

    <div id="step3" class="glass-card">
        <h2>Ek Baat Batao...</h2>
        <p>Do you love me as much as I love you?</p>
        <div class="quiz-container">
            <button class="btn-main" onclick="celebrate()">Yes!</button>
            <button class="btn-main" id="no-btn" onmouseover="dodge()">No</button>
        </div>
    </div>

    <div id="step4" class="glass-card">
        <div style="font-size: 70px; margin-bottom: 10px;">💖</div>
        <h2 style="font-size: 2rem;">I Knew It!</h2>
        <p style="color: var(--primary); font-weight: 600;">
            Arham, ab tum kahin nahi ja sakte! <br>
            You are officially MINE. 🥰
        </p>
    </div>

    <script>
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart-particle');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.fontSize = Math.random() * 20 + 15 + 'px';
            heart.style.animationDuration = Math.random() * 2 + 4 + 's';
            document.getElementById('bgHearts').appendChild(heart);
            setTimeout(() => heart.remove(), 6000);
        }
        setInterval(createHeart, 300);

        function openLetter() {
            document.getElementById('step1').style.display = 'none';
            document.getElementById('step2').style.display = 'block';
        }

        function startQuiz() {
            document.getElementById('step2').style.display = 'none';
            document.getElementById('step3').style.display = 'block';
        }

        function dodge() {
            const btn = document.getElementById('no-btn');
            const x = Math.random() * (window.innerWidth - 150);
            const y = Math.random() * (window.innerHeight - 100);
            btn.style.position = 'fixed';
            btn.style.left = x + 'px';
            btn.style.top = y + 'px';
        }

        function celebrate() {
            document.getElementById('step3').style.display = 'none';
            document.getElementById('step4').style.display = 'block';
            document.body.style.background = '#ffccd5';
            for(let i=0; i<40; i++) {
                setTimeout(createHeart, i * 100);
            }
        }
    </script>
</body>
</html># Arham
