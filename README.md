# ah
Birthaday page.com
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>শুভ জন্মদিনের চমক | মনসুর</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Inter Font -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f7f7;
            transition: background-color 0.5s ease;
        }

        #birthday-page {
            background-image: linear-gradient(135deg, #fce38a 0%, #f38181 100%);
        }

        .modal-content {
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5), 0 0 40px rgba(255, 255, 0, 0.6);
            border: 5px solid;
            border-image: linear-gradient(45deg, #FFD700, #FF69B4, #8A2BE2) 1;
            transform: scale(0.9) rotateX(10deg);
            animation: modal-in 0.8s forwards cubic-bezier(0.68, -0.55, 0.265, 1.55);
            max-height: 90vh;
            overflow-y: auto;
        }

        @keyframes modal-in {
            0% { opacity: 0; transform: scale(0.5) rotateX(30deg); }
            100% { opacity: 1; transform: scale(1) rotateX(0deg); }
        }

        .confetti-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
            z-index: 10;
        }

        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            background-color: transparent;
            border-radius: 50%;
            opacity: 0;
            animation: fall 5s linear infinite;
        }

        .confetti:nth-child(3n+1) { background-color: #FF69B4; animation-delay: 0s; left: 10%; }
        .confetti:nth-child(3n+2) { background-color: #FFD700; animation-delay: 1.5s; left: 45%; }
        .confetti:nth-child(3n+3) { background-color: #8A2BE2; animation-delay: 3s; left: 80%; }
        .confetti:nth-child(4n) { background-color: #3CB371; animation-delay: 0.5s; left: 25%; }
        .confetti:nth-child(5n) { background-color: #00BFFF; animation-delay: 2s; left: 60%; }

        @keyframes fall {
            0% { transform: translateY(-10vh) rotate(0deg); opacity: 1; }
            100% { transform: translateY(100vh) rotate(720deg); opacity: 0.5; }
        }

        .welcome-button {
            transition: all 0.3s ease;
            box-shadow: 0 10px 15px -3px rgba(255, 105, 180, 0.5), 0 4px 6px -2px rgba(255, 215, 0, 0.5);
            background-image: linear-gradient(45deg, #FF69B4, #FFD700);
            transform: scale(1);
        }

        .welcome-button:hover {
            transform: scale(1.05);
            box-shadow: 0 20px 25px -5px rgba(255, 105, 180, 0.7), 0 10px 10px -5px rgba(255, 215, 0, 0.7);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <div id="confetti-holder" class="confetti-container hidden"></div>

    <div id="welcome-page" class="flex-grow flex flex-col items-center justify-center p-4 bg-gray-100 transition-opacity duration-500">
        <div class="text-center p-8 bg-white shadow-xl rounded-3xl max-w-lg w-full">
            <h1 class="text-4xl font-extrabold text-gray-800 mb-4 animate-pulse">একটি বিশেষ চমক অপেক্ষা করছে!</h1>
            <p class="text-lg text-gray-600 mb-8">অনুগ্রহ করে নিচের বোতামে ক্লিক করো।</p>
            <button id="welcome-btn"
                class="welcome-button text-white font-bold py-4 px-10 rounded-full text-2xl tracking-wider uppercase focus:outline-none focus:ring-4 focus:ring-pink-300">
                স্বাগতম
            </button>
            <p class="text-sm text-gray-400 mt-6">এই বিশেষ মুহূর্তটি তোমার জন্য সাজানো হয়েছে।</p>
        </div>
    </div>

    <div id="birthday-page" class="flex-grow flex flex-col items-center justify-center p-4 min-h-screen hidden transition-opacity duration-500">
        <div id="birthday-modal" class="fixed inset-0 bg-black bg-opacity-70 flex items-center justify-center z-50 p-4 transition-all duration-300 opacity-0 pointer-events-none">
            <div class="modal-content bg-white w-full max-w-2xl rounded-3xl p-6 md:p-10 relative text-center">
                <button id="close-modal-btn" class="absolute top-4 right-4 text-gray-500 hover:text-gray-900 transition-colors text-3xl font-bold leading-none">&times;</button>
                
                <h2 class="text-5xl md:text-6xl font-black text-transparent bg-clip-text bg-gradient-to-r from-pink-600 via-yellow-500 to-purple-600 mb-2 mt-4 animate-bounce">
                    🎉 শুভ জন্মদিন, তারেক! 🎈
                </h2>
                <h3 class="text-2xl font-semibold text-gray-700 mb-6 border-b pb-4 border-pink-200">
                    তোমার দিনটি ঝলমলে হোক!
                </h3>

                <p class="text-xl italic text-gray-600 mb-8">
                    প্রিয় তারেক,
                    আমরা তোমার জন্য সবচেয়ে রঙিন, আনন্দময় এবং জাঁকজমকপূর্ণ জন্মদিনের শুভেচ্ছা জানাচ্ছি! তুমি পৃথিবীতে অনেক আলো এবং ইতিবাচকতা নিয়ে আসো, আর আজকের দিনটি শুধুই তোমাকে উদযাপন করার জন্য।
                </p>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-8">
                    <div class="p-4 bg-yellow-100 rounded-xl border-2 border-yellow-400 shadow-md transform hover:scale-[1.02] transition-transform duration-300">
                        <p class="text-3xl mb-2">☀️</p>
                        <h4 class="font-bold text-lg text-yellow-700">আলো ও উষ্ণতার সোনালী মুহূর্ত</h4>
                        <p class="text-sm text-yellow-800 mt-1">হাসি এবং উষ্ণতায় ভরা স্বর্ণালী মুহূর্তগুলি তোমার দিনটিকে আলোকিত করুক।</p>
                    </div>

                    <div class="p-4 bg-purple-100 rounded-xl border-2 border-purple-400 shadow-md transform hover:scale-[1.02] transition-transform duration-300">
                        <p class="text-3xl mb-2">💎</p>
                        <h4 class="font-bold text-lg text-purple-700">আনন্দের উজ্জ্বল চমক</h4>
                        <p class="text-sm text-purple-800 mt-1">উজ্জ্বল সব চমক তোমার মুখে হাসি এনে দিক।</p>
                    </div>

                    <div class="p-4 bg-green-100 rounded-xl border-2 border-green-400 shadow-md transform hover:scale-[1.02] transition-transform duration-300">
                        <p class="text-3xl mb-2">💚</p>
                        <h4 class="font-bold text-lg text-green-700">চিরস্থায়ী সতেজ সুখ</h4>
                        <p class="text-sm text-green-800 mt-1">সবুজ-সতেজ সুখ যা সারা বছর ধরে তোমার সাথে থাকবে।</p>
                    </div>

                    <div class="p-4 bg-pink-100 rounded-xl border-2 border-pink-400 shadow-md transform hover:scale-[1.02] transition-transform duration-300">
                        <p class="text-3xl mb-2">💜</p>
                        <h4 class="font-bold text-lg text-pink-700">রানীর জন্য রাজকীয় সম্মান</h4>
                        <p class="text-sm text-pink-800 mt-1">একজন রানীর জন্য উপযুক্ত রাজকীয় আতিথেয়তা ও সম্মান।</p>
                    </div>
                </div>

                <div class="bg-gray-50 p-6 rounded-2xl border-t-4 border-b-4 border-dashed border-gray-300 mt-8">
                    <p class="text-lg text-gray-800 font-medium mb-4">
                        এই দিনটি তোমার জন্য যত চমৎকার জিনিস নিয়ে আসতে পারে, তার সবকিছুর যোগ্য তুমি। এমন একজন অবিশ্বাস্য বন্ধু/ব্যক্তি হওয়ার জন্য তোমাকে ধন্যবাদ!
                    </p>
                    
                    <p class="text-xl font-extrabold text-pink-500 mb-2">
                        শুভকামনা ও বড় উদযাপনের শুভেচ্ছাসহ,
                    </p>
                    <p class="text-3xl font-black text-purple-700 mb-4">
                        মনসুরের পক্ষ থেকে অভিনন্দন
                    </p>

                    <p class="text-xl text-gray-700 mt-4">
                        🎂 আরও একটি বছর, আরও একটি নতুন অ্যাডভেঞ্চার অপেক্ষা করছে! 🎁
                    </p>
                </div>

            </div>
        </div>
    </div>

    <script>
        const welcomePage = document.getElementById('welcome-page');
        const birthdayPage = document.getElementById('birthday-page');
        const welcomeBtn = document.getElementById('welcome-btn');
        const birthdayModal = document.getElementById('birthday-modal');
        const closeModalBtn = document.getElementById('close-modal-btn');
        const confettiHolder = document.getElementById('confetti-holder');

        function createConfetti() {
            for (let i = 0; i < 50; i++) {
                const confetti = document.createElement('div');
                confetti.className = 'confetti';
                confetti.style.left = `${Math.random() * 100}vw`;
                confetti.style.animationDuration = `${Math.random() * 3 + 2}s`;
                confetti.style.width = `${Math.random() * 8 + 5}px`;
                confetti.style.height = confetti.style.width;
                const colors = ['#FF69B4', '#FFD700', '#8A2BE2', '#3CB371', '#00BFFF', '#FF4500'];
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confettiHolder.appendChild(confetti);
            }
        }

        welcomeBtn.addEventListener('click', () => {
            welcomePage.classList.remove('flex-grow', 'flex');
            welcomePage.classList.add('hidden', 'opacity-0');
            birthdayPage.classList.remove('hidden', 'opacity-0');
            birthdayPage.classList.add('flex-grow', 'flex');
            confettiHolder.classList.remove('hidden');
            createConfetti();
            setTimeout(() => {
                birthdayModal.classList.remove('opacity-0', 'pointer-events-none');
            }, 300);
        });

        closeModalBtn.addEventListener('click', () => {
            birthdayModal.classList.add('opacity-0', 'pointer-events-none');
            confettiHolder.classList.add('hidden');
            confettiHolder.innerHTML = '';
        });
    </script>

</body>
</html>
