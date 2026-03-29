<!DOCTYPE html>
<html lang="mn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Хүндэт гишүүдээ!❤💐</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Comfortaa:wght@300;400;700&family=Montserrat:ital,wght@0,300;1,400&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Montserrat', sans-serif;
            background: radial-gradient(circle at center, #1e1b4b 0%, #020617 100%);
            overflow: hidden; /* Скролл хийхгүй */
        }
        /* Хөвөх хөдөлгөөн */
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(3deg); }
        }
        .animate-float { animation: float 4s ease-in-out infinite; }
        /* Зурагны гэрэлтэх эффект */
        .image-glow {
            filter: drop-shadow(0 0 15px rgba(255, 255, 255, 0.6));
            transition: all 0.5s ease;
        }
        .image-glow:hover {
            filter: drop-shadow(0 0 30px rgba(255, 255, 255, 0.9));
            transform: scale(1.05);
        }
        /* Од харвах эффект (Захианы дараах) */
        .shooting-star {
            position: absolute;
            width: 3px;
            height: 3px;
            background: white;
            border-radius: 50%;
            box-shadow: 0 0 15px 3px white;
            opacity: 0;
        }
        /* Захианы цаасны эффект */
        .paper-texture {
            background-color: #fffaf0;
            background-image: radial-gradient(#f0e6d2 1px, transparent 0);
            background-size: 20px 20px;
        }
        /* Цэцэг ургах эффект */
        @keyframes bloomUp {
            0% { transform: translateY(100px) scale(0); opacity: 0; }
            100% { transform: translateY(-20px) scale(1.5); opacity: 1; }
        }
        .flower-bloom {
            position: absolute;
            bottom: -50px;
            animation: bloomUp 2.5s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }
        /* Гар бичмэл фонт */
        .handwritten {
            font-family: 'Comfortaa', cursive;
            line-height: 1.8;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center relative selection:bg-rose-400">
    <div id="stars-container" class="absolute inset-0 pointer-events-none z-0"></div>
    <div id="initialScene" class="relative z-30 flex flex-col items-center text-center px-4 transition-all duration-700">
        <div class="mb-10 animate-float">
            <img id="mainFlower" src="ssssss.jpg" alt="Special Request" class="w-64 h-64 object-contain cursor-pointer image-glow select-none rounded-2xl shadow-2xl">
        </div>
        <h2 class="text-rose-100 text-2xl tracking-[0.2em] font-light uppercase animate-pulse">
            Над дээр дараарай 💖
        </h2>
    </div>
    <div id="letterScene" class="fixed inset-0 bg-black/85 backdrop-blur-lg z-40 hidden flex items-center justify-center p-4 opacity-0 transition-opacity duration-1000">
        <div id="letterBox" class="paper-texture max-w-lg w-full rounded-2xl shadow-[0_25px_60px_rgba(0,0,0,0.6)] p-10 transform scale-90 transition-all duration-700 relative overflow-hidden">
            <div class="absolute top-0 left-0 w-full h-3 bg-gradient-to-r from-rose-300 via-rose-500 to-rose-300"></div>
            <div class="text-center mb-8">
                <span class="text-6xl">💌</span>
            </div>
            <div class="handwritten text-slate-800 text-xl md:text-2xl space-y-5">
                <p class="font-bold text-3xl text-rose-600 mb-4">Уулзалтаа мартаагүй биз дээ!</p>
                <p>
                    Сайн уу? Манайхан клубийн уулзалтаа мартаагүй биз дээ! 😊
                </p>
                <p>
                    Бид нар нь 03-р сарын 31-ний 17:30-д та бүхнийг 
                    <span class="font-bold text-rose-700">МУИС-ийн 2-р байрны 446 тоотод</span> 
                    хүлээж байгаа шүү! 
                </p>
                <p class="text-rose-600 font-medium">
                    Хоцролгүй ирээрэй манайхаан! ✨
                </p>
                <p class="text-lg italic text-slate-600 mt-6 pt-4 border-t border-slate-200">
                    Ирнэ биз дээ тэ? 🥺😞
                </p>
            </div>
            <div class="mt-12 flex flex-wrap justify-center gap-6 relative" id="btnContainer">
                <button id="yesBtn" class="bg-rose-500 hover:bg-rose-600 text-white px-10 py-4 rounded-full text-xl font-bold shadow-lg shadow-rose-500/40 transition-all hover:scale-110 active:scale-95 z-10">
                    Тийм, очно! ✅
                </button>
                <button id="noBtn" class="bg-slate-300 text-slate-700 px-10 py-4 rounded-full text-xl font-bold transition-all duration-300 ease-out hover:bg-slate-400">
                    Үгүй 😢
                </button>
            </div>
        </div>
    </div>
    <div id="garden" class="absolute bottom-0 w-full h-40 pointer-events-none flex items-end justify-center z-20"></div>
    <script>
        // --- 1. Фоны од үүсгэх ---
        const starsContainer = document.getElementById('stars-container');
        for (let i = 0; i < 200; i++) {
            const star = document.createElement('div');
            // CSS анги ашиглахын оронд шууд стиль өгье
            star.style.position = 'absolute';
            star.style.background = 'white';
            star.style.borderRadius = '50%';
            const size = Math.random() * 2.5;
            star.style.width = `${size}px`;
            star.style.height = `${size}px`;
            star.style.top = `${Math.random() * 100}%`;
            star.style.left = `${Math.random() * 100}%`;
            // Гялалзах хөдөлгөөн
            star.style.animation = `twinkle ${Math.random() * 3 + 2}s infinite`;
            // Twinkle анимацийг динамикаар нэмэх
            if (i === 0) {
                const sheet = document.styleSheets[0];
                sheet.insertRule('@keyframes twinkle { 0%, 100% { opacity: 0.3; transform: scale(1); } 50% { opacity: 1; transform: scale(1.2); } }', sheet.cssRules.length);
            }
            starsContainer.appendChild(star);
        }
        // --- 2. Хувьсагчууд ---
        const mainFlower = document.getElementById('mainFlower');
        const initialScene = document.getElementById('initialScene');
        const letterScene = document.getElementById('letterScene');
        const letterBox = document.getElementById('letterBox');
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        // --- 3. Зураг дээр дарах үйлдэл ---
        mainFlower.addEventListener('click', () => {
            // Эхний хэсгийг алга болгох
            initialScene.style.opacity = '0';
            initialScene.style.transform = 'scale(0.7)';
            setTimeout(() => {
                initialScene.classList.add('hidden');
                // Захиаг гаргаж ирэх
                letterScene.classList.remove('hidden');
                setTimeout(() => {
                    letterScene.classList.add('opacity-100');
                    letterBox.classList.remove('scale-90');
                    letterBox.classList.add('scale-100');
                }, 100);
            }, 700);
        });
        // --- 4. "Үгүй" товчлуур зугтах үйлдэл ---
        noBtn.addEventListener('mouseover', () => {
            // Захианы хайрцаг доторх санамсаргүй байрлал
            const maxX = letterBox.clientWidth - noBtn.clientWidth - 40;
            const maxY = letterBox.clientHeight - noBtn.clientHeight - 40;
            const x = Math.random() * maxX - maxX/2;
            const y = Math.random() * maxY - maxY/2;
            noBtn.style.transform = `translate(${x}px, ${y}px)`;
        });
        // --- 5. "Тийм" товчлуур дарах үйлдэл ---
        yesBtn.addEventListener('click', () => {
            // Захиаг алга болгох
            letterBox.style.transform = 'scale(0) rotate(-20deg)';
            letterScene.style.opacity = '0';
            setTimeout(() => {
                letterScene.classList.add('hidden');
                startFinale(); // Төгсгөлийн эффект
            }, 800);
        });
        // --- 6. Төгсгөлийн эффектүүд ---
        function startFinale() {
            // А. Салют / Од харвах эффект
            for (let i = 0; i < 35; i++) {
                setTimeout(createShootingStar, i * 150);
            }
            // Б. Цэцэгс ургах
            const emojis = ['🌹', '🌸', '🌺', '🌷', '✨', '💖', '🌼', '🦋'];
            for (let i = 0; i < 60; i++) {
                setTimeout(() => {
                    const flower = document.createElement('div');
                    flower.className = 'flower-bloom text-5xl';
                    flower.style.left = `${Math.random() * 100}%`;      
                    // Санамсаргүй эможи сонгох
                    flower.innerText = emojis[Math.floor(Math.random() * emojis.length)];
                    document.getElementById('garden').appendChild(flower);
                }, i * 80);
            }
            // В. Төгсгөлийн бичиг
            setTimeout(() => {
                const msg = document.createElement('div');
                msg.className = 'fixed inset-0 flex flex-col items-center justify-center text-white font-bold handwritten z-50 animate-pulse text-center px-10';
                msg.style.textShadow = '0 0 20px rgba(255,255,255,0.7)';
                msg.innerHTML = `
                    <span class="text-6xl mb-6">Баярлалаа... ❤️</span>
                    <span class="text-3xl font-light">Уулзалтандаа заавал ирээрэй! 💐✨</span>
                `;
                document.body.appendChild(msg);
                // Зургийг жижиг хэлбэрээр буцааж гаргах (Төгсгөлд нь)
                const smallImg = mainFlower.cloneNode(true);
                smallImg.classList.remove('w-64', 'h-64', 'cursor-pointer', 'image-glow', 'animate-float');
                smallImg.classList.add('w-24', 'h-24', 'mt-10', 'opacity-80', 'rounded-full', 'border-4', 'border-rose-300');
                msg.appendChild(smallImg);
            }, 2500);
        }
        // --- Туслах функц: Од харвах ---
        function createShootingStar() {
            const star = document.createElement('div');
            star.className = 'shooting-star';
            // Санамсаргүй эхлэх цэг (Дээд хэсгээс)
            star.style.top = Math.random() * 40 + '%';
            star.style.left = Math.random() * 100 + '%';
            // Анимаци
            const anim = star.animate([
                { transform: 'translate(0, 0) scale(1)', opacity: 1 },
                { transform: `translate(${(Math.random()-0.5)*800}px, 600px) scale(0)`, opacity: 0 }
            ], { 
                duration: Math.random() * 1000 + 1000, 
                easing: 'cubic-bezier(0.1, 0.5, 0.3, 1)' 
            });
            document.body.appendChild(star);
            anim.onfinish = () => star.remove();
        }
    </script>
</body>
</html>
