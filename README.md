<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday, Tripti! ❤️ - With Love, Jatin</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', 'Times New Roman', serif;
            background: linear-gradient(135deg, #fce4ec 0%, #f8bbd0 30%, #f48fb1 60%, #ec407a 100%);
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }

        /* Floating Hearts */
        .hearts-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .heart {
            position: absolute;
            animation: floatUp 7s ease-in infinite;
            opacity: 0;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(105vh) scale(0) rotate(0deg);
                opacity: 0;
            }
            15% {
                opacity: 0.8;
            }
            50% {
                transform: translateY(50vh) scale(1.3) rotate(180deg);
                opacity: 0.5;
            }
            85% {
                opacity: 0.1;
            }
            100% {
                transform: translateY(-10vh) scale(0.3) rotate(360deg);
                opacity: 0;
            }
        }

        .sparkle-burst {
            position: fixed;
            pointer-events: none;
            z-index: 1000;
            animation: sparkleOut 1.2s ease-out forwards;
        }

        @keyframes sparkleOut {
            0% {
                transform: scale(1) translate(0, 0);
                opacity: 1;
            }
            100% {
                transform: scale(0) translate(var(--dx), var(--dy));
                opacity: 0;
            }
        }

        .container {
            position: relative;
            z-index: 2;
            max-width: 850px;
            margin: 0 auto;
            padding: 30px 20px;
        }

        .hero {
            text-align: center;
            padding: 50px 20px 30px;
            animation: fadeInDown 1.5s ease;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero .cake {
            font-size: 90px;
            animation: bounceCake 2s ease infinite;
            display: inline-block;
            cursor: pointer;
            user-select: none;
        }

        .hero .cake:active {
            transform: scale(1.3);
        }

        @keyframes bounceCake {
            0%,
            100% {
                transform: translateY(0) rotate(0deg);
            }
            25% {
                transform: translateY(-25px) rotate(-5deg);
            }
            50% {
                transform: translateY(0) rotate(0deg);
            }
            75% {
                transform: translateY(-15px) rotate(5deg);
            }
        }

        @keyframes pulse {
            0%,
            100% {
                transform: scale(1);
                box-shadow: 0 0 0 0 rgba(194, 24, 91, 0.6);
            }
            50% {
                transform: scale(1.05);
                box-shadow: 0 0 0 15px rgba(194, 24, 91, 0);
            }
        }

        .hero h1 {
            font-size: 3.8em;
            color: #c2185b;
            text-shadow: 3px 3px 6px rgba(0, 0, 0, 0.1);
            margin-bottom: 10px;
            letter-spacing: 2px;
        }

        .hero .subtitle {
            font-size: 1.4em;
            color: #880e4f;
            font-style: italic;
            margin-top: 5px;
        }

        .hero .kareja-tag {
            display: inline-block;
            background: #c2185b;
            color: white;
            padding: 8px 20px;
            border-radius: 25px;
            font-size: 1.1em;
            margin-top: 15px;
            animation: pulse 2s ease infinite;
            letter-spacing: 1px;
        }

        .countdown-section {
            background: rgba(255, 255, 255, 0.35);
            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);
            border-radius: 25px;
            padding: 35px 25px;
            margin: 30px 0;
            text-align: center;
            border: 2px solid rgba(255, 255, 255, 0.5);
            animation: fadeIn 2s ease 0.5s both;
        }

        .countdown-section h2 {
            color: #6a1b3a;
            margin-bottom: 10px;
            font-size: 1.5em;
        }

        .countdown-section .meet-date {
            color: #c2185b;
            font-size: 1.2em;
            font-weight: bold;
            margin-bottom: 20px;
        }

        .countdown-timer {
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
        }

        .time-block {
            background: linear-gradient(135deg, #c2185b, #880e4f);
            color: white;
            padding: 22px 18px;
            border-radius: 18px;
            min-width: 85px;
            box-shadow: 0 6px 20px rgba(194, 24, 91, 0.45);
            transition: transform 0.3s ease;
        }

        .time-block:hover {
            transform: translateY(-5px);
        }

        .time-block .number {
            font-size: 2.8em;
            font-weight: bold;
            display: block;
            line-height: 1;
        }

        .time-block .label {
            font-size: 0.85em;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-top: 5px;
        }

        .love-letter {
            background: rgba(255, 255, 255, 0.92);
            border-radius: 25px;
            padding: 45px 35px;
            margin: 30px 0;
            box-shadow: 0 15px 50px rgba(0, 0, 0, 0.12);
            animation: fadeIn 2s ease 1s both;
            border-left: 6px solid #c2185b;
            position: relative;
            overflow: hidden;
        }

        .love-letter::before {
            content: '💌';
            position: absolute;
            top: -30px;
            right: -20px;
            font-size: 100px;
            opacity: 0.15;
            transform: rotate(20deg);
        }

        .love-letter h2 {
            color: #c2185b;
            margin-bottom: 25px;
            text-align: center;
            font-size: 2em;
        }

        .love-letter .dear {
            font-size: 1.2em;
            color: #880e4f;
            font-weight: bold;
            margin-bottom: 15px;
        }

        .love-letter p {
            line-height: 2;
            color: #4e342e;
            font-size: 1.1em;
        }

        .love-letter .highlight {
            color: #c2185b;
            font-weight: bold;
        }

        .signature {
            text-align: right;
            margin-top: 25px;
            font-style: italic;
            color: #c2185b;
            font-size: 1.3em;
        }

        .signature .kareja {
            font-size: 0.8em;
            display: block;
            color: #f06292;
            margin-top: 3px;
        }

        /* Gallery with upload functionality */
        .gallery {
            animation: fadeIn 2s ease 1.5s both;
        }

        .gallery h2 {
            text-align: center;
            color: #c2185b;
            margin-bottom: 10px;
            font-size: 2em;
        }

        .gallery .gallery-subtitle {
            text-align: center;
            color: #6a1b3a;
            margin-bottom: 20px;
            font-style: italic;
        }

        .photos {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 15px;
        }

        .photo-card {
            background: white;
            border-radius: 18px;
            overflow: hidden;
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.1);
            transition: all 0.4s ease;
            cursor: pointer;
            aspect-ratio: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            border: 3px dashed #f48fb1;
        }

        .photo-card.has-photo {
            border: 3px solid #c2185b;
        }

        .photo-card:hover {
            transform: scale(1.05) rotate(-2deg);
            box-shadow: 0 12px 35px rgba(194, 24, 91, 0.35);
        }

        .photo-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .photo-card .upload-label {
            text-align: center;
            color: #c2185b;
            font-size: 0.9em;
            padding: 10px;
            pointer-events: none;
        }

        .photo-card .upload-icon {
            font-size: 50px;
            display: block;
            margin-bottom: 5px;
        }

        .photo-card .photo-caption {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(194, 24, 91, 0.9);
            color: white;
            text-align: center;
            padding: 8px;
            font-size: 0.8em;
            transform: translateY(100%);
            transition: transform 0.3s ease;
            pointer-events: none;
        }

        .photo-card:hover .photo-caption {
            transform: translateY(0);
        }

        .photo-card input[type="file"] {
            position: absolute;
            width: 100%;
            height: 100%;
            opacity: 0;
            cursor: pointer;
        }

        /* Reasons Section */
        .reasons {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 25px;
            padding: 40px 35px;
            margin: 30px 0;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
            animation: fadeIn 2s ease 2s both;
        }

        .reasons h2 {
            color: #c2185b;
            text-align: center;
            margin-bottom: 25px;
            font-size: 2em;
        }

        .reasons-list {
            list-style: none;
            padding: 0;
        }

        .reasons-list li {
            padding: 16px 20px;
            margin: 12px 0;
            background: linear-gradient(135deg, #fce4ec, #f8bbd0);
            border-radius: 35px;
            color: #4e0040;
            font-size: 1.1em;
            transition: all 0.3s ease;
            cursor: default;
            border-left: 4px solid #c2185b;
        }

        .reasons-list li:hover {
            transform: translateX(12px);
            background: linear-gradient(135deg, #f8bbd0, #f48fb1);
            box-shadow: 0 4px 15px rgba(194, 24, 91, 0.25);
        }

        /* Kareja Section */
        .kareja-section {
            background: linear-gradient(135deg, #c2185b, #880e4f);
            color: white;
            border-radius: 25px;
            padding: 35px;
            margin: 30px 0;
            text-align: center;
            animation: fadeIn 2s ease 2.3s both;
            box-shadow: 0 10px 40px rgba(194, 24, 91, 0.4);
        }

        .kareja-section h2 {
            font-size: 2em;
            margin-bottom: 10px;
        }

        .kareja-section .big-kareja {
            font-size: 3.5em;
            font-weight: bold;
            letter-spacing: 3px;
            animation: pulse 1.5s ease infinite;
        }

        .kareja-section p {
            font-size: 1.2em;
            margin-top: 10px;
            opacity: 0.9;
        }

        /* Hug Button */
        .hug-section {
            text-align: center;
            padding: 20px;
            animation: fadeIn 2s ease 2.6s both;
        }

        .hug-btn {
            background: linear-gradient(135deg, #c2185b, #e91e63);
            color: white;
            border: none;
            padding: 18px 40px;
            border-radius: 50px;
            font-size: 1.3em;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 8px 25px rgba(194, 24, 91, 0.5);
            font-family: 'Georgia', serif;
            letter-spacing: 1px;
        }

        .hug-btn:hover {
            background: linear-gradient(135deg, #880e4f, #c2185b);
            transform: translateY(-5px);
            box-shadow: 0 14px 35px rgba(194, 24, 91, 0.65);
        }

        .hug-btn:active {
            transform: scale(0.95);
        }

        .hug-message {
            margin-top: 15px;
            font-size: 1.1em;
            color: #c2185b;
            min-height: 30px;
            font-style: italic;
        }

        /* Save Button */
        .save-section {
            text-align: center;
            padding: 15px;
            animation: fadeIn 2s ease 2.8s both;
        }

        .save-btn {
            background: #4caf50;
            color: white;
            border: none;
            padding: 14px 35px;
            border-radius: 30px;
            font-size: 1.1em;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Georgia', serif;
            box-shadow: 0 4px 15px rgba(76, 175, 80, 0.4);
        }

        .save-btn:hover {
            background: #388e3c;
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(76, 175, 80, 0.6);
        }

        footer {
            text-align: center;
            padding: 40px 20px 30px;
            color: #c2185b;
            font-size: 1.1em;
            animation: fadeIn 2s ease 3s both;
        }

        .confetti-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 999;
            pointer-events: none;
        }

        .confetti-overlay.active {
            display: block;
        }

        .confetti-piece {
            position: absolute;
            top: -20px;
            animation: confettiFall 3s ease-in forwards;
        }

        @keyframes confettiFall {
            0% {
                transform: translateY(0) rotate(0deg) scale(1);
                opacity: 1;
            }
            80% {
                opacity: 1;
            }
            100% {
                transform: translateY(105vh) rotate(720deg) scale(0.3);
                opacity: 0;
            }
        }

        @media (max-width: 600px) {
            .hero h1 {
                font-size: 2.3em;
            }
            .hero .cake {
                font-size: 60px;
            }
            .love-letter {
                padding: 25px 20px;
            }
            .photos {
                grid-template-columns: repeat(2, 1fr);
            }
            .time-block {
                min-width: 65px;
                padding: 15px 10px;
            }
            .time-block .number {
                font-size: 2em;
            }
            .kareja-section .big-kareja {
                font-size: 2.5em;
            }
        }
    </style>
</head>
<body>
    <div class="hearts-container" id="heartsContainer"></div>
    <div class="confetti-overlay" id="confettiOverlay"></div>

    <div class="container">
        <!-- Hero -->
        <div class="hero">
            <div class="cake" id="cakeIcon" title="Click me! 🎂">🎂</div>
            <h1>Happy Birthday, Tripti!</h1>
            <p class="subtitle">The day the world became more beautiful ✨</p>
            <div class="kareja-tag">💖 My Kareja 💖</div>
        </div>

        <!-- Countdown -->
        <div class="countdown-section">
            <h2>⏰ Counting Down To Hold You Again...</h2>
            <p class="meet-date">📅 November 21, 2026</p>
            <div class="countdown-timer" id="countdown"></div>
        </div>

        <!-- Love Letter -->
        <div class="love-letter">
            <h2>💌 A Letter From My Heart</h2>
            <p class="dear">My dearest Tripti, my <span class="highlight">Kareja</span> 💕</p>
            <p>
                On this beautiful day — <span class="highlight">your birthday</span> — I find myself wishing
                I could be right there beside you, holding your hand and seeing that gorgeous smile of yours.
                But even from afar, my heart beats only for you.<br><br>

                Tripti, you are the most incredible person I've ever known. The way you light up every room,
                the kindness in your soul, the way you make even ordinary moments feel magical — that's why
                I call you my <span class="highlight">Kareja</span>. You're not just in my heart; you
                <em>are</em> my heart.<br><br>

                Every day without you makes me realize just how much you mean to me. But knowing I'll
                see you on <span class="highlight">November 21st</span> keeps me going. Until then, I'm
                sending you all my love wrapped in this little website.<br><br>

                Happy birthday, my love. May this year bring you everything your beautiful heart desires.
                I can't wait to celebrate many, many more birthdays with you.<br><br>

                <em>Tu meri duniya hai, Tripti. Meri Kareja. ❤️</em>
            </p>
            <div class="signature">
                — Yours always & forever,<br>
                <strong>Jatin</strong>
                <span class="kareja">(Your Kareja ka rakhwala 😘)</span>
            </div>
        </div>

        <!-- Photo Gallery with Upload -->
        <div class="gallery">
            <h2>📸 Our Beautiful Memories</h2>
            <p class="gallery-subtitle">👆 Click or Drag Photos to Add Them!</p>
            <div class="photos" id="photoGrid">
                <!-- Photo slots generated by JS -->
            </div>
        </div>

        <!-- Reasons -->
        <div class="reasons">
            <h2>💖 10 Reasons Tripti Is My Kareja</h2>
            <ul class="reasons-list">
                <li>✨ <strong>Your smile</strong> — it can brighten even my darkest days</li>
                <li>😂 <strong>Your laugh</strong> — the sweetest sound I've ever heard</li>
                <li>💪 <strong>Your strength</strong> — you inspire me every single day</li>
                <li>🌸 <strong>Your kindness</strong> — the way you care for everyone around you</li>
                <li>🧠 <strong>Your mind</strong> — I love our conversations and your perspective</li>
                <li>🎯 <strong>Your passion</strong> — you chase your dreams fearlessly</li>
                <li>🤗 <strong>Your hugs</strong> — counting days until November 21st for the next one!</li>
                <li>👀 <strong>Those eyes</strong> — I get lost in them every time</li>
                <li>🎵 <strong>Your voice</strong> — even a phone call makes my day complete</li>
                <li>❤️ <strong>Because you're YOU</strong> — Tripti, meri Kareja, there's no one like you</li>
            </ul>
        </div>

        <!-- Kareja Shoutout -->
        <div class="kareja-section">
            <h2>💝 A Special Message for My Kareja 💝</h2>
            <div class="big-kareja">KAREJA ❤️</div>
            <p>
                Tripti, tu sirf mera pyaar nahi, tu meri <strong>Kareja</strong> hai.<br>
                Jaan se bhi zyada pyaar karta hoon tujhe.<br>
                Happy Birthday, meri jaan! 🎂
            </p>
            <p style="font-size: 0.9em; margin-top: 15px; opacity: 0.8;">
                — Tera apna, Jatin 💕
            </p>
        </div>

        <!-- Virtual Hug -->
        <div class="hug-section">
            <button class="hug-btn" onclick="sendVirtualHug()">🤗 Send a Virtual Hug to Tripti</button>
            <p class="hug-message" id="hugMessage"></p>
        </div>

        <!-- Save Button -->
        <div class="save-section">
            <button class="save-btn" onclick="saveWithPhotos()">💾 Save This Page With Photos</button>
            <p style="font-size:0.8em; color:#888; margin-top:8px;">Saves as a new HTML file with all your photos embedded!</p>
        </div>

        <footer>
            <span style="font-size: 1.5em; display: block; animation: pulse 1.5s ease infinite;">❤️</span><br>
            <p>Made with infinite love for <strong>Tripti</strong></p>
            <p>By <strong>Jatin</strong> — Your Kareja 🥰</p>
            <p style="font-size: 0.85em; margin-top: 8px; opacity: 0.7;">See you on November 21, 2026! 🗓️</p>
        </footer>
    </div>

    <script>
        // ============ PHOTO DATA STORAGE ============
        const photoSlots = [
            { id: 1, caption: 'Our First Pic Together 🥰', emoji: '📷', data: null },
            { id: 2, caption: 'Your Beautiful Smile 💕', emoji: '🌟', data: null },
            { id: 3, caption: 'Us Together — Perfect 💑', emoji: '💑', data: null },
            { id: 4, caption: 'Counting Down to Nov 21! 🗓️', emoji: '🎯', data: null },
            { id: 5, caption: 'You Looking Stunning 😍', emoji: '👗', data: null },
            { id: 6, caption: 'More Adventures Coming! 🚀', emoji: '🌈', data: null },
        ];

        // Load saved photos from localStorage
        function loadSavedPhotos() {
            const saved = localStorage.getItem('triptiBirthdayPhotos');
            if (saved) {
                try {
                    const savedData = JSON.parse(saved);
                    savedData.forEach((savedPhoto, index) => {
                        if (index < photoSlots.length && savedPhoto.data) {
                            photoSlots[index].data = savedPhoto.data;
                        }
                    });
                } catch (e) {
                    console.log('No saved photos found');
                }
            }
        }

        // Save photos to localStorage
        function savePhotosToStorage() {
            const toSave = photoSlots.map(slot => ({
                id: slot.id,
                data: slot.data
            }));
            localStorage.setItem('triptiBirthdayPhotos', JSON.stringify(toSave));
        }

        // ============ BUILD PHOTO GRID ============
        function buildPhotoGrid() {
            const grid = document.getElementById('photoGrid');
            grid.innerHTML = '';

            photoSlots.forEach((slot, index) => {
                const card = document.createElement('div');
                card.className = 'photo-card' + (slot.data ? ' has-photo' : '');
                card.id = 'photoCard' + slot.id;

                if (slot.data) {
                    const img = document.createElement('img');
                    img.src = slot.data;
                    img.alt = slot.caption;
                    card.appendChild(img);
                } else {
                    const label = document.createElement('div');
                    label.className = 'upload-label';
                    label.innerHTML = `<span class="upload-icon">${slot.emoji}</span>Click or Drop Photo`;
                    card.appendChild(label);
                }

                // Caption
                const caption = document.createElement('div');
                caption.className = 'photo-caption';
                caption.textContent = slot.caption;
                card.appendChild(caption);

                // File input
                const input = document.createElement('input');
                input.type = 'file';
                input.accept = 'image/*';
                input.title = 'Upload photo for: ' + slot.caption;
                input.addEventListener('change', function(e) {
                    handleFileSelect(e, index);
                });
                card.appendChild(input);

                // Drag and drop
                card.addEventListener('dragover', function(e) {
                    e.preventDefault();
                    card.style.borderColor = '#ff4081';
                    card.style.borderWidth = '4px';
                });
                card.addEventListener('dragleave', function(e) {
                    e.preventDefault();
                    card.style.borderColor = slot.data ? '#c2185b' : '#f48fb1';
                    card.style.borderWidth = '3px';
                });
                card.addEventListener('drop', function(e) {
                    e.preventDefault();
                    card.style.borderColor = slot.data ? '#c2185b' : '#f48fb1';
                    card.style.borderWidth = '3px';
                    const file = e.dataTransfer.files[0];
                    if (file && file.type.startsWith('image/')) {
                        processImageFile(file, index);
                    }
                });

                // Click to view full
                card.addEventListener('click', function(e) {
                    if (e.target.tagName === 'INPUT') return; // Don't trigger on input click
                    if (slot.data) {
                        showPhotoPopup(slot.data, slot.caption);
                    }
                });

                grid.appendChild(card);
            });
        }

        function handleFileSelect(event, index) {
            const file = event.target.files[0];
            if (file) {
                processImageFile(file, index);
            }
        }

        function processImageFile(file, index) {
            const reader = new FileReader();
            reader.onload = function(e) {
                // Resize image to save space
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement('canvas');
                    const maxSize = 800;
                    let width = img.width;
                    let height = img.height;

                    if (width > height) {
                        if (width > maxSize) {
                            height *= maxSize / width;
                            width = maxSize;
                        }
                    } else {
                        if (height > maxSize) {
                            width *= maxSize / height;
                            height = maxSize;
                        }
                    }

                    canvas.width = width;
                    canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);

                    const resizedData = canvas.toDataURL('image/jpeg', 0.85);
                    photoSlots[index].data = resizedData;
                    savePhotosToStorage();
                    buildPhotoGrid();
                    triggerMiniConfetti();
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function showPhotoPopup(imageData, caption) {
            const overlay = document.createElement('div');
            overlay.style.cssText = `
                position: fixed; top: 0; left: 0; width: 100%; height: 100%;
                background: rgba(0,0,0,0.85); z-index: 3000;
                display: flex; align-items: center; justify-content: center;
                animation: fadeIn 0.3s ease; cursor: pointer;
            `;

            const container = document.createElement('div');
            container.style.cssText = `
                max-width: 90vw; max-height: 90vh; text-align: center;
                animation: fadeInDown 0.4s ease;
            `;

            const img = document.createElement('img');
            img.src = imageData;
            img.style.cssText = `
                max-width: 90vw; max-height: 75vh; border-radius: 15px;
                box-shadow: 0 20px 60px rgba(0,0,0,0.5);
            `;

            const capEl = document.createElement('p');
            capEl.textContent = caption;
            capEl.style.cssText = `
                color: white; font-size: 1.3em; margin-top: 15px;
                font-family: Georgia, serif;
            `;

            container.appendChild(img);
            container.appendChild(capEl);
            overlay.appendChild(container);
            document.body.appendChild(overlay);

            overlay.addEventListener('click', () => overlay.remove());
        }

        // ============ SAVE AS HTML FILE ============
        function saveWithPhotos() {
            const htmlContent = document.documentElement.outerHTML;
            const blob = new Blob(['<!DOCTYPE html>\n' + htmlContent], { type: 'text/html' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'tripti-birthday-with-photos.html';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);

            alert('✅ Saved! The file "tripti-birthday-with-photos.html" has all your photos embedded inside. You can share this one file with Tripti!');
        }

        // ============ FLOATING HEARTS ============
        function createHearts() {
            const container = document.getElementById('heartsContainer');
            const hearts = ['❤️', '💕', '💖', '💗', '💝', '✨', '🌸', '🎀', '💘', '💓', '🩷'];
            for (let i = 0; i < 35; i++) {
                const heart = document.createElement('span');
                heart.className = 'heart';
                heart.innerHTML = hearts[Math.floor(Math.random() * hearts.length)];
                heart.style.left = Math.random() * 100 + '%';
                heart.style.fontSize = (Math.random() * 28 + 14) + 'px';
                heart.style.animationDuration = (Math.random() * 7 + 5) + 's';
                heart.style.animationDelay = Math.random() * 6 + 's';
                container.appendChild(heart);
            }
        }

        // ============ COUNTDOWN ============
        function updateCountdown() {
            const targetDate = new Date(2026, 10, 21, 0, 0, 0);

            function update() {
                const now = new Date();
                const diff = targetDate - now;
                const el = document.getElementById('countdown');
                if (diff <= 0) {
                    el.innerHTML =
                        '<div class="time-block" style="background:linear-gradient(135deg,#ff6f00,#e65100);"><span class="number">🎉</span><span class="label">TODAY!</span></div>';
                    return;
                }
                const days = Math.floor(diff / (1000 * 60 * 60 * 24));
                const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
                const seconds = Math.floor((diff % (1000 * 60)) / 1000);
                el.innerHTML = `
                    <div class="time-block"><span class="number">${days}</span><span class="label">Days</span></div>
                    <div class="time-block"><span class="number">${String(hours).padStart(2,'0')}</span><span class="label">Hours</span></div>
                    <div class="time-block"><span class="number">${String(minutes).padStart(2,'0')}</span><span class="label">Minutes</span></div>
                    <div class="time-block"><span class="number">${String(seconds).padStart(2,'0')}</span><span class="label">Seconds</span></div>
                `;
            }
            update();
            setInterval(update, 1000);
        }

        // ============ VIRTUAL HUG ============
        const hugMessages = [
            "🤗 Sending you the warmest hug across the miles, Tripti! 💕",
            "🫂 One virtual hug for my Kareja! Until November 21st! ❤️",
            "💝 HUG DELIVERED! Tripti, this hug carries all my love! 🥰",
            "🤗💕 *SQUEEZE* — Jatin-special hug for you, Tripti! 😘",
            "🌈 A magical hug flying to you, Tripti! Can you feel it? 💖"
        ];

        function sendVirtualHug() {
            const msgEl = document.getElementById('hugMessage');
            msgEl.textContent = hugMessages[Math.floor(Math.random() * hugMessages.length)];
            msgEl.style.animation = 'none';
            msgEl.offsetHeight;
            msgEl.style.animation = 'fadeInDown 0.5s ease';
            triggerMiniConfetti();
            const btn = document.querySelector('.hug-btn');
            btn.textContent = '🤗 Hug Sent! Send Another?';
            setTimeout(() => { btn.textContent = '🤗 Send a Virtual Hug to Tripti'; }, 2000);
        }

        // ============ CONFETTI ============
        function triggerMiniConfetti() {
            const overlay = document.getElementById('confettiOverlay');
            overlay.innerHTML = '';
            overlay.classList.add('active');
            const colors = ['#c2185b', '#f48fb1', '#f06292', '#ff80ab', '#ff4081', '#e91e63',
                '#ff5252', '#ffab40', '#ffd740', '#b2ff59', '#40c4ff', '#ea80fc'
            ];
            for (let i = 0; i < 80; i++) {
                const piece = document.createElement('div');
                piece.className = 'confetti-piece';
                piece.style.left = Math.random() * 100 + '%';
                piece.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                piece.style.animationDuration = (Math.random() * 2 + 2) + 's';
                piece.style.animationDelay = Math.random() * 0.5 + 's';
                piece.style.width = (Math.random() * 12 + 6) + 'px';
                piece.style.height = (Math.random() * 12 + 6) + 'px';
                piece.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';
                overlay.appendChild(piece);
            }
            setTimeout(() => {
                overlay.classList.remove('active');
                overlay.innerHTML = '';
            }, 3500);
        }

        // ============ CAKE CLICK ============
        document.getElementById('cakeIcon').addEventListener('click', function() {
            triggerMiniConfetti();
            setTimeout(() => triggerMiniConfetti(), 300);
        });

        // ============ CLICK SPARKLES ============
        document.addEventListener('click', function(e) {
            if (e.target.closest('button') || e.target.closest('input') || e.target.closest('#cakeIcon'))
                return;
            const container = document.createElement('div');
            container.style.cssText = `
                position:fixed; left:${e.clientX}px; top:${e.clientY}px;
                pointer-events:none; z-index:1500;
            `;
            const emojis = ['✨', '💕', '💖', '🌟', '💫', '🩷'];
            for (let i = 0; i < 6; i++) {
                const s = document.createElement('span');
                s.className = 'sparkle-burst';
                s.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                s.style.cssText = `
                    position:absolute; font-size:${Math.random()*16+14}px;
                    --dx:${(Math.random()-0.5)*120}px;
                    --dy:${(Math.random()-0.5)*120}px;
                    animation-delay:${Math.random()*0.2}s;
                `;
                container.appendChild(s);
            }
            document.body.appendChild(container);
            setTimeout(() => container.remove(), 1500);
        });

        // ============ INIT ============
        loadSavedPhotos();
        buildPhotoGrid();
        createHearts();
        updateCountdown();
        setTimeout(() => triggerMiniConfetti(), 1500);

        console.log('💖 Happy Birthday, Tripti! With love from Jatin! 💖');
        console.log('📸 Click on any photo slot to upload your pictures!');
    </script>
</body>
</html>
