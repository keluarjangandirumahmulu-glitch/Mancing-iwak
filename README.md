```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Fishing Iwak Legenda - Pixel Adventure</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap" rel="stylesheet">
    <style>
        /* ==========================================================================
           GAYA PIXEL ART MODERN (ALA CITAMPI STORIES & MINECRAFT UI)
           ========================================================================== */
        :root {
            --pixel-bg: #1e293b;
            --pixel-border-light: #94a3b8;
            --pixel-border-dark: #0f172a;
            --mc-btn-bg: #787878;
            --mc-btn-hover: #5b8731;
            --mc-btn-shadow: #3b3b3b;
        }

        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            touch-action: manipulation;
        }

        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #0c1424;
            font-family: 'VT323', monospace;
            color: #f8fafc;
        }

        .font-pixel-title {
            font-family: 'Press Start 2P', cursive;
        }

        .font-pixel-body {
            font-family: 'VT323', monospace;
        }

        /* Bingkai Kotak Pixel Art Modern */
        .pixel-panel {
            background: rgba(24, 34, 52, 0.96);
            border: 4px solid #0f172a;
            box-shadow: 
                inset 0 0 0 3px #475569,
                0 10px 25px rgba(0, 0, 0, 0.75);
            border-radius: 6px;
        }

        .pixel-card {
            background: #1e293b;
            border: 3px solid #0f172a;
            box-shadow: inset 0 0 0 2px #334155;
            border-radius: 4px;
            transition: transform 0.1s, border-color 0.15s;
        }

        .pixel-card:hover {
            border-color: #38bdf8;
        }

        /* Tombol Ala Minecraft Menu */
        .mc-button {
            position: relative;
            background: linear-gradient(180deg, #8b8b8b 0%, #6d6d6d 100%);
            border: 3px solid #000000;
            box-shadow: 
                inset 2px 2px 0px rgba(255, 255, 255, 0.45),
                inset -2px -4px 0px rgba(0, 0, 0, 0.45),
                0 4px 0 #1e1e1e;
            color: #ffffff;
            text-shadow: 2px 2px 0px #222222;
            font-family: 'Press Start 2P', cursive;
            cursor: pointer;
            transition: all 0.08s ease;
        }

        .mc-button:hover:not(:disabled) {
            background: linear-gradient(180deg, #6ba338 0%, #4e7a25 100%);
            box-shadow: 
                inset 2px 2px 0px rgba(255, 255, 255, 0.55),
                inset -2px -4px 0px rgba(0, 0, 0, 0.45),
                0 4px 0 #1e330b;
        }

        .mc-button:active:not(:disabled) {
            transform: translateY(3px);
            box-shadow: 
                inset 2px 2px 0px rgba(0, 0, 0, 0.4),
                0 1px 0 #1e1e1e;
        }

        .mc-button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        /* Tombol Aksi Pixel Bulat / Kotak untuk HUD */
        .hud-btn {
            background: #1e293b;
            border: 3px solid #0f172a;
            box-shadow: inset 0 2px 0 #64748b, 0 4px 0 #090d16;
            color: #f8fafc;
            transition: transform 0.08s;
        }
        .hud-btn:active {
            transform: translateY(3px);
            box-shadow: inset 0 2px 0 #475569, 0 1px 0 #090d16;
        }

        /* Animasi Judul Minecraft Splash Text */
        @keyframes splashPulse {
            0%, 100% { transform: rotate(-12deg) scale(1); }
            50% { transform: rotate(-12deg) scale(1.12); }
        }
        .splash-text {
            animation: splashPulse 1.4s infinite ease-in-out;
            text-shadow: 2px 2px 0 #3f3f00;
        }

        /* Aura Kelangkaan Ikan (Fisch It Style) */
        @keyframes auraGlowRare {
            0%, 100% { box-shadow: 0 0 8px #38bdf8, inset 0 0 8px rgba(56, 189, 248, 0.4); }
            50% { box-shadow: 0 0 18px #0284c7, inset 0 0 14px rgba(56, 189, 248, 0.7); }
        }
        @keyframes auraGlowEpic {
            0%, 100% { box-shadow: 0 0 10px #c084fc, inset 0 0 10px rgba(192, 132, 252, 0.5); }
            50% { box-shadow: 0 0 22px #9333ea, inset 0 0 16px rgba(192, 132, 252, 0.85); }
        }
        @keyframes auraGlowMythic {
            0% { box-shadow: 0 0 14px #f59e0b, 0 0 25px #ef4444, inset 0 0 14px rgba(251, 191, 36, 0.7); border-color: #fde047; }
            50% { box-shadow: 0 0 24px #fde047, 0 0 38px #f97316, inset 0 0 22px rgba(254, 240, 138, 0.95); border-color: #ffffff; }
            100% { box-shadow: 0 0 14px #f59e0b, 0 0 25px #ef4444, inset 0 0 14px rgba(251, 191, 36, 0.7); border-color: #fde047; }
        }

        .aura-normal { border-color: #64748b; }
        .aura-uncommon { border-color: #4ade80; box-shadow: 0 0 8px rgba(74, 222, 128, 0.35); }
        .aura-rare { border-color: #38bdf8; animation: auraGlowRare 2s infinite; }
        .aura-mythic { border-color: #fbbf24; animation: auraGlowMythic 1.5s infinite; }
        .aura-very-common { border-color: #94a3b8; }
        .aura-common { border-color: #34d399; box-shadow: 0 0 6px rgba(52, 211, 153, 0.3); }
        .aura-legendary { border-color: #f43f5e; animation: auraGlowMythic 1.3s infinite; }

        /* Peringatan Mode Landscape untuk Layar Portrait */
        #landscape-warning {
            display: none;
        }
        @media screen and (orientation: portrait) and (max-width: 900px) {
            #landscape-warning {
                display: flex;
            }
        }

        /* Canvas Pixel Rendering */
        canvas {
            image-rendering: pixelated;
            image-rendering: crisp-edges;
            display: block;
        }

        /* Custom Scrollbar untuk Modal */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0f172a;
        }
        ::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }
    </style>
</head>
<body class="relative w-full h-full overflow-hidden">

    <!-- Peringatan Putar Layar ke Mode Landscape -->
    <div id="landscape-warning" class="fixed inset-0 z-[100] bg-slate-950/95 flex-col items-center justify-center p-6 text-center">
        <div class="text-6xl mb-4 animate-bounce">📱🔄</div>
        <h2 class="font-pixel-title text-base sm:text-xl text-amber-400 mb-3 leading-relaxed">PUTAR LAYAR KE MODE LANDSCAPE</h2>
        <p class="text-slate-300 text-xl max-w-md">
            Game <span class="text-sky-400 font-bold">Fishing Iwak Legenda</span> dirancang khusus dalam tampilan mendatar (Landscape) agar pemandangan kampung pantai & kontrol memancing lebih luas!
        </p>
    </div>

    <!-- ======================================================================
         1. LAYAR UTAMA ALA MINECRAFT ("FISHING IWAK LEGENDA")
         ====================================================================== -->
    <div id="main-menu-screen" class="fixed inset-0 z-50 flex flex-col items-center justify-between px-4 py-2 sm:py-3 overflow-hidden select-none">
        <!-- Canvas Latar Panorama Kampung Pantai Senja Bergerak -->
        <canvas id="menu-bg-canvas" class="fixed inset-0 w-full h-full -z-10"></canvas>
        <div class="fixed inset-0 bg-gradient-to-b from-indigo-950/35 via-amber-900/20 to-slate-950/75 -z-10"></div>

        <!-- Status Multiplayer / Cloud di Pojok Atas -->
        <div class="w-full max-w-5xl flex items-center justify-between gap-2 text-sm sm:text-base shrink-0">
            <div class="bg-slate-900/80 border-2 border-slate-700 px-2.5 py-0.5 rounded flex items-center gap-2">
                <span id="online-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
                <span id="online-count-text" class="text-emerald-300">Pemain Online: 1</span>
            </div>
            <div class="bg-slate-900/80 border-2 border-slate-700 px-2.5 py-0.5 rounded text-amber-300">
                ID: <span id="menu-player-id" class="text-slate-300 text-xs sm:text-sm">Memuat...</span>
            </div>
        </div>

        <!-- Logo Judul Ala Minecraft (Proporsional untuk Layar Landscape) -->
        <div class="relative text-center select-none shrink-0 my-0.5">
            <div class="inline-block relative">
                <h1 class="font-pixel-title text-lg sm:text-2xl md:text-3xl text-amber-300 tracking-wider leading-tight"
                    style="text-shadow: 3px 3px 0px #78350f, -2px -2px 0px #000, 2px -2px 0px #000, -2px 2px 0px #000, 0px 4px 0px #000;">
                    FISHING IWAK LEGENDA
                </h1>
                <span class="splash-text absolute -bottom-2.5 -right-2 sm:-right-6 font-pixel-title text-[8px] sm:text-[10px] text-yellow-200 bg-indigo-950/85 border border-amber-400/50 px-1.5 py-0.5 rounded">
                    Senja Kampung Pantai!
                </span>
            </div>
            <p class="mt-2.5 text-amber-100 text-sm sm:text-lg tracking-wide drop-shadow">
                Petualangan Memancing Kampung Pantai &bull; Multiplayer Online
            </p>
        </div>

        <!-- Tumpukan Tombol Menu Ala Minecraft (Proporsional & Terlihat Semua) -->
        <div class="w-full max-w-sm flex flex-col gap-1.5 sm:gap-2 z-10 shrink-0">
            <!-- Info Karakter Aktif Singkat -->
            <div class="bg-slate-900/85 border-2 border-slate-600 rounded px-2.5 py-1.5 flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                    <canvas id="menu-char-preview" width="48" height="48" class="w-9 h-9 sm:w-10 sm:h-10 bg-sky-950/80 border border-slate-500 rounded"></canvas>
                    <div>
                        <div id="menu-char-name" class="font-pixel-title text-[10px] sm:text-xs text-white leading-tight">Nelayan Baru</div>
                        <div class="text-amber-400 text-sm sm:text-base leading-tight">
                            Koin: <span id="menu-char-coins">50</span> &bull; Poin: <span id="menu-char-points">0</span>
                        </div>
                    </div>
                </div>
                <span id="menu-char-gender-badge" class="px-2 py-0.5 text-xs sm:text-sm bg-sky-800 border border-sky-400 rounded text-sky-100">Cowok</span>
            </div>

            <!-- 1. Tombol MULAI -->
            <button id="btn-start-game" class="mc-button w-full py-2 sm:py-2.5 text-[11px] sm:text-xs tracking-wider">
                MULAI BERMAIN
            </button>

            <!-- 2. Tombol KOSTUM KARAKTER -->
            <button id="btn-open-customize" class="mc-button w-full py-2 sm:py-2.5 text-[11px] sm:text-xs tracking-wider">
                KOSTUM KARAKTER
            </button>

            <!-- 3. Tombol LEADERBOARD -->
            <button id="btn-open-menu-leaderboard" class="mc-button w-full py-2 sm:py-2.5 text-[11px] sm:text-xs tracking-wider">
                PAPAN PERINGKAT
            </button>
        </div>

        <!-- Footer Menu -->
        <div class="w-full max-w-5xl flex justify-between items-center text-slate-300 text-xs sm:text-sm shrink-0">
            <span>Petualangan Nelayan &bull; Koleksi Iwak Langka</span>
            <span>v2.8 Multiplayer</span>
        </div>
    </div>

    <!-- ======================================================================
         2. MODAL KOSTUM KARAKTER (LENGKAP COWOK & CEWEK, BAJU, CELANA/ROK)
         ====================================================================== -->
    <div id="customize-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 p-3 sm:p-6 overflow-y-auto">
        <div class="pixel-panel w-full max-w-2xl p-4 sm:p-6 max-h-[92vh] overflow-y-auto">
            <div class="flex items-center justify-between border-b-2 border-slate-700 pb-3 mb-4">
                <h2 class="font-pixel-title text-sm sm:text-lg text-amber-400">KOSTUM KARAKTER</h2>
                <button id="btn-close-customize" class="hud-btn px-3 py-1 font-pixel-title text-xs text-rose-400">X</button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-12 gap-5">
                <!-- Kolom Kiri: Pratinjau Karakter Besar -->
                <div class="md:col-span-5 flex flex-col items-center justify-center bg-slate-900/90 border-2 border-slate-700 rounded-lg p-4">
                    <div class="relative w-36 h-36 sm:w-44 sm:h-44 bg-gradient-to-b from-sky-400/20 to-emerald-500/20 border-2 border-slate-600 rounded-lg flex items-center justify-center mb-3">
                        <canvas id="customize-preview-canvas" width="96" height="96" class="w-32 h-32 sm:w-40 sm:h-40"></canvas>
                    </div>
                    <div class="w-full">
                        <label class="block text-slate-300 text-lg mb-1">Nama Karakter:</label>
                        <input id="input-player-name" type="text" maxlength="16" placeholder="Masukkan nama..."
                            class="w-full bg-slate-800 border-2 border-slate-500 focus:border-amber-400 outline-none px-3 py-1.5 rounded text-xl text-white font-pixel-body">
                    </div>
                    <!-- Pilihan Gender -->
                    <div class="w-full mt-3">
                        <label class="block text-slate-300 text-lg mb-1">Gender Karakter:</label>
                        <div class="grid grid-cols-2 gap-2">
                            <button id="btn-gender-boy" class="py-2 rounded border-2 font-pixel-title text-xs bg-sky-700 border-sky-300 text-white">
                                COWOK
                            </button>
                            <button id="btn-gender-girl" class="py-2 rounded border-2 font-pixel-title text-xs bg-slate-800 border-slate-600 text-slate-300">
                                CEWEK
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Kolom Kanan: Pilihan Baju, Celana/Rok, Rambut, Topi -->
                <div class="md:col-span-7 flex flex-col gap-3.5 text-lg">
                    <!-- Pilihan Model Baju (Berbeda antara Cowok & Cewek) -->
                    <div>
                        <label class="block text-amber-300 mb-1">Model & Warna Baju (<span id="label-shirt-gender">Cowok</span>):</label>
                        <div id="shirt-options-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
                    </div>

                    <!-- Pilihan Bawahan (Celana untuk Cowok; Rok / Celana untuk Cewek) -->
                    <div>
                        <label class="block text-amber-300 mb-1">Bawahan (<span id="label-bottom-gender">Celana</span>):</label>
                        <div id="bottom-options-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
                    </div>

                    <!-- Warna Rambut -->
                    <div>
                        <label class="block text-amber-300 mb-1">Warna Rambut:</label>
                        <div id="hair-color-grid" class="flex flex-wrap gap-2"></div>
                    </div>

                    <!-- Model Topi / Aksesoris Kepala -->
                    <div>
                        <label class="block text-amber-300 mb-1">Topi & Aksesoris Kepala:</label>
                        <div id="hat-options-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-2"></div>
                    </div>
                </div>
            </div>

            <div class="mt-6 flex justify-end gap-3 border-t-2 border-slate-700 pt-4">
                <button id="btn-save-customize" class="mc-button px-6 py-3 text-xs sm:text-sm">
                    SIMPAN TAMPILAN
                </button>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         3. LAYAR PERMAINAN UTAMA (DUNIA KAMPUNG PINGGIR PANTAI)
         ====================================================================== -->
    <div id="game-screen" class="fixed inset-0 hidden">
        <!-- Canvas Utama Game -->
        <canvas id="game-canvas" class="w-full h-full"></canvas>

        <!-- HUD Atas: Profil, Koin, Poin, Tombol Menu -->
        <div class="fixed top-0 left-0 right-0 p-2 sm:p-3 flex flex-wrap items-start justify-between gap-2 pointer-events-none z-20">
            <!-- Info Pemain & Pancing Aktif -->
            <div class="pixel-panel px-3 py-2 flex items-center gap-3 pointer-events-auto">
                <canvas id="hud-char-avatar" width="40" height="40" class="w-10 h-10 bg-slate-800 border border-slate-600 rounded"></canvas>
                <div>
                    <div class="flex items-center gap-2">
                        <span id="hud-player-name" class="font-pixel-title text-[10px] sm:text-xs text-white">Pemain</span>
                        <span id="hud-online-badge" class="text-xs bg-emerald-900/90 text-emerald-300 border border-emerald-500 px-1.5 rounded">Online: 1</span>
                    </div>
                    <div class="flex items-center gap-3 text-lg sm:text-xl leading-none mt-1">
                        <span class="text-amber-400">💰 <span id="hud-coins">50</span></span>
                        <span class="text-sky-300">⭐ <span id="hud-points">0</span></span>
                    </div>
                    <div class="text-sm text-emerald-300 mt-0.5">
                        🎣 <span id="hud-rod-name">Pancing Bambu</span>
                    </div>
                </div>
            </div>

            <!-- Tombol Navigasi Cepat (Tas, Toko, Peringkat, Menu Utama) -->
            <div class="flex items-center gap-1.5 sm:gap-2 pointer-events-auto">
                <button id="btn-hud-bag" class="hud-btn px-2.5 py-2 sm:px-3.5 sm:py-2 rounded flex flex-col items-center">
                    <span class="text-lg sm:text-xl leading-none">🎒</span>
                    <span class="font-pixel-title text-[8px] sm:text-[10px] mt-1">TAS (<span id="hud-bag-count">0</span>)</span>
                </button>
                <button id="btn-hud-shop" class="hud-btn px-2.5 py-2 sm:px-3.5 sm:py-2 rounded flex flex-col items-center">
                    <span class="text-lg sm:text-xl leading-none">🏪</span>
                    <span class="font-pixel-title text-[8px] sm:text-[10px] mt-1">TOKO</span>
                </button>
                <button id="btn-hud-leaderboard" class="hud-btn px-2.5 py-2 sm:px-3.5 sm:py-2 rounded flex flex-col items-center">
                    <span class="text-lg sm:text-xl leading-none">🏆</span>
                    <span class="font-pixel-title text-[8px] sm:text-[10px] mt-1">SKOR</span>
                </button>
                <button id="btn-hud-menu" class="hud-btn px-2.5 py-2 sm:px-3.5 sm:py-2 rounded flex flex-col items-center">
                    <span class="text-lg sm:text-xl leading-none">🏠</span>
                    <span class="font-pixel-title text-[8px] sm:text-[10px] mt-1">MENU</span>
                </button>
            </div>
        </div>

        <!-- BAR TOMBOL INTERAKSI NPC DI BAGIAN ATAS LAYAR (AGAR TERLIHAT JELAS & TIDAK TERTUTUP KONTROL BAWAH) -->
        <div class="fixed top-20 sm:top-24 left-1/2 -translate-x-1/2 z-30 flex flex-wrap items-center justify-center gap-2 pointer-events-none px-3 w-full max-w-xl">
            <button id="btn-interact-npc" class="hidden pointer-events-auto px-4 py-2.5 rounded-lg bg-gradient-to-b from-amber-300 to-amber-500 border-3 border-slate-950 shadow-[0_4px_0_#0f172a] text-slate-950 font-pixel-title text-[10px] sm:text-xs animate-bounce">
                💰 JUAL IKAN KE KAWI
            </button>
            <button id="btn-talk-villager" class="hidden pointer-events-auto px-4 py-2.5 rounded-lg bg-gradient-to-b from-emerald-300 to-teal-500 border-3 border-slate-950 shadow-[0_4px_0_#0f172a] text-slate-950 font-pixel-title text-[10px] sm:text-xs animate-bounce">
                💬 SAPA WARGA
            </button>
        </div>

        <!-- Notifikasi Melayang (Toast) -->
        <div id="toast-container" class="fixed top-32 sm:top-36 left-1/2 -translate-x-1/2 z-30 flex flex-col items-center gap-2 pointer-events-none w-full max-w-md px-4"></div>

        <!-- Mini-Game Bar Ketepatan Waktu Saat Ikan Menyambar -->
        <div id="fishing-minigame-overlay" class="fixed inset-x-0 bottom-36 sm:bottom-32 z-30 hidden flex-col items-center justify-center pointer-events-none px-4">
            <div class="pixel-panel p-4 w-full max-w-md pointer-events-auto text-center">
                <div class="font-pixel-title text-xs sm:text-sm text-amber-300 mb-2 animate-bounce">
                    IWAK MENYAMBAR! TEKAN TARIK!
                </div>
                <div class="relative w-full h-8 bg-slate-900 border-3 border-slate-600 rounded overflow-hidden">
                    <!-- Zona Hijau Target -->
                    <div id="minigame-target-zone" class="absolute top-0 bottom-0 bg-emerald-500/80 border-x-2 border-emerald-200" style="left: 35%; width: 30%;"></div>
                    <!-- Zona Emas Kritikal -->
                    <div id="minigame-crit-zone" class="absolute top-0 bottom-0 bg-amber-400/90" style="left: 46%; width: 8%;"></div>
                    <!-- Jarum Bergerak -->
                    <div id="minigame-cursor" class="absolute top-0 bottom-0 w-2 bg-white shadow-[0_0_8px_#fff]" style="left: 0%;"></div>
                </div>
                <p class="text-slate-300 text-base mt-1.5">Hentikan garis putih di area hijau/emas!</p>
            </div>
        </div>

        <!-- KONTROL ALA MOBILE LEGENDS (JOYSTICK KIRI + TOMBOL AKSI KANAN) -->
        <div class="fixed bottom-4 left-4 right-4 sm:bottom-6 sm:left-8 sm:right-8 flex items-end justify-between pointer-events-none z-20">
            <!-- Analog Joystick Kiri (Seperti Mobile Legends) -->
            <div id="ml-joystick-zone" class="relative w-32 h-32 sm:w-36 sm:h-36 rounded-full bg-slate-900/55 border-4 border-slate-500/60 backdrop-blur-xs pointer-events-auto flex items-center justify-center shadow-lg">
                <div class="w-16 h-16 rounded-full border border-dashed border-slate-400/40 pointer-events-none"></div>
                <div id="ml-joystick-knob" class="absolute w-14 h-14 sm:w-16 sm:h-16 rounded-full bg-gradient-to-b from-slate-200 to-slate-400 border-4 border-slate-800 shadow-xl pointer-events-none transition-transform duration-75"></div>
            </div>

            <!-- Tombol Aksi Utama Kanan (Pancing / Tarik) -->
            <div class="flex flex-col items-end gap-3 pointer-events-auto">
                <!-- Tombol Pancing Besar Ala Skill Utama ML -->
                <button id="btn-action-fish" class="w-20 h-20 sm:w-24 sm:h-24 rounded-full bg-gradient-to-b from-sky-400 to-blue-600 border-4 border-slate-900 shadow-[0_6px_0_#0f172a] active:translate-y-1 flex flex-col items-center justify-center text-white">
                    <span id="action-fish-icon" class="text-2xl sm:text-3xl">🎣</span>
                    <span id="action-fish-label" class="font-pixel-title text-[9px] sm:text-[10px] mt-1">PANCING</span>
                </button>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         4. MODAL TAS IKAN & PERALATAN (DENGAN GAMBAR PIXEL & AURA KELANGKAAN)
         ====================================================================== -->
    <div id="bag-modal" class="fixed inset-0 z-40 hidden items-center justify-center bg-black/80 p-3 sm:p-6">
        <div class="pixel-panel w-full max-w-3xl p-4 sm:p-6 max-h-[90vh] flex flex-col">
            <div class="flex items-center justify-between border-b-2 border-slate-700 pb-3 mb-3">
                <div>
                    <h2 class="font-pixel-title text-sm sm:text-lg text-amber-400">TAS & KOLEKSI IWAK</h2>
                    <p class="text-slate-300 text-lg">Ikan langka memancarkan aura khusus! Jual ke Kawi (Pengepul Ikan) di dermaga.</p>
                </div>
                <button id="btn-close-bag" class="hud-btn px-3 py-1 font-pixel-title text-xs text-rose-400">X</button>
            </div>

            <!-- Tab Kategori Tas -->
            <div class="flex gap-2 mb-4">
                <button id="tab-bag-fish" class="px-4 py-1.5 rounded font-pixel-title text-xs bg-sky-700 border-2 border-sky-300 text-white">
                    IWAK TANGKAPAN (<span id="bag-fish-total">0</span>)
                </button>
                <button id="tab-bag-rods" class="px-4 py-1.5 rounded font-pixel-title text-xs bg-slate-800 border-2 border-slate-600 text-slate-300">
                    ALAT PANCING (<span id="bag-rod-total">1</span>)
                </button>
            </div>

            <!-- Isi Grid Tas Ikan -->
            <div id="bag-fish-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3 overflow-y-auto pr-1 flex-1 min-h-[220px]"></div>

            <!-- Isi Grid Alat Pancing Dimiliki -->
            <div id="bag-rods-grid" class="hidden grid-cols-1 sm:grid-cols-2 gap-3 overflow-y-auto pr-1 flex-1 min-h-[220px]"></div>

            <div class="mt-4 pt-3 border-t-2 border-slate-700 flex flex-wrap items-center justify-between gap-2 text-lg">
                <span class="text-slate-300">Total Estimasi Harga Tas: <strong id="bag-total-value" class="text-amber-400">0 Koin</strong></span>
                <span class="text-sm text-sky-300">Temui Kawi (Pengepul Ikan) di Kampung Pantai untuk menjual ikan!</span>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         5. MODAL NPC KAWI PENGEPUL IKAN (MENERIMA SEMUA JENIS IKAN)
         ====================================================================== -->
    <div id="merchant-modal" class="fixed inset-0 z-40 hidden items-center justify-center bg-black/80 p-3 sm:p-6">
        <div class="pixel-panel w-full max-w-2xl p-4 sm:p-6 max-h-[90vh] flex flex-col">
            <div class="flex items-center justify-between border-b-2 border-slate-700 pb-3 mb-3">
                <div class="flex items-center gap-3">
                    <div class="w-12 h-12 bg-amber-900/60 border-2 border-amber-400 rounded flex items-center justify-center text-2xl">
                        🤠
                    </div>
                    <div>
                        <h2 class="font-pixel-title text-xs sm:text-base text-amber-400">KAWI &bull; PENGEPUL IKAN</h2>
                        <p class="text-slate-200 text-lg leading-tight">"Bawa semua hasil pancinganmu ke sini! Makin langka auranya, makin mahal kubayar!"</p>
                    </div>
                </div>
                <button id="btn-close-merchant" class="hud-btn px-3 py-1 font-pixel-title text-xs text-rose-400">X</button>
            </div>

            <!-- Daftar Ikan di Tas yang Bisa Dijual -->
            <div id="merchant-fish-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 overflow-y-auto pr-1 flex-1 min-h-[200px]"></div>

            <!-- Tombol Jual Semua -->
            <div class="mt-4 pt-3 border-t-2 border-slate-700 flex flex-wrap items-center justify-between gap-3">
                <div class="text-xl">
                    Total Jual Semua: <span id="merchant-sell-all-total" class="text-amber-400 font-bold">0 Koin</span>
                </div>
                <button id="btn-sell-all-fish" class="mc-button px-5 py-3 text-xs">
                    JUAL SEMUA IWAK
                </button>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         6. MODAL TOKO ALAT PANCING (DENGAN GAMBAR VISUAL TIAP PANCING)
         ====================================================================== -->
    <div id="shop-modal" class="fixed inset-0 z-40 hidden items-center justify-center bg-black/80 p-3 sm:p-6">
        <div class="pixel-panel w-full max-w-3xl p-4 sm:p-6 max-h-[90vh] flex flex-col">
            <div class="flex items-center justify-between border-b-2 border-slate-700 pb-3 mb-3">
                <div>
                    <h2 class="font-pixel-title text-sm sm:text-lg text-emerald-400">TOKO ALAT PANCING KAMPUNG</h2>
                    <p class="text-slate-300 text-lg">Upgrade joranmu untuk mempercepat sambaran & memperbesar peluang Iwak Mistik!</p>
                </div>
                <button id="btn-close-shop" class="hud-btn px-3 py-1 font-pixel-title text-xs text-rose-400">X</button>
            </div>

            <div id="shop-rods-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3 overflow-y-auto pr-1 flex-1"></div>
        </div>
    </div>

    <!-- ======================================================================
         7. MODAL PAPAN PERINGKAT (LEADERBOARD PEMAIN YANG PERNAH MASUK GAME)
         ====================================================================== -->
    <div id="leaderboard-modal" class="fixed inset-0 z-40 hidden items-center justify-center bg-black/80 p-3 sm:p-6">
        <div class="pixel-panel w-full max-w-2xl p-4 sm:p-6 max-h-[90vh] flex flex-col">
            <div class="flex items-center justify-between border-b-2 border-slate-700 pb-3 mb-3">
                <div>
                    <h2 class="font-pixel-title text-sm sm:text-lg text-amber-400">PAPAN PERINGKAT NELAYAN</h2>
                    <p class="text-slate-300 text-lg">Daftar semua pemain yang pernah bergabung ke Kampung Pantai</p>
                </div>
                <button id="btn-close-leaderboard" class="hud-btn px-3 py-1 font-pixel-title text-xs text-rose-400">X</button>
            </div>

            <div id="leaderboard-list" class="flex flex-col gap-2 overflow-y-auto pr-1 flex-1 min-h-[240px]">
                <div class="text-center text-slate-400 text-xl py-8">Memuat data peringkat pemain...</div>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         7B. MODAL DIALOG SAPA WARGA KAMPUNG NELAYAN
         ====================================================================== -->
    <div id="villager-dialog-modal" class="fixed inset-0 z-40 hidden items-end sm:items-center justify-center bg-black/60 p-4">
        <div class="pixel-panel w-full max-w-xl p-4 sm:p-6 mb-4 sm:mb-0">
            <div class="flex items-start gap-4">
                <div id="villager-avatar-emoji" class="w-16 h-16 bg-slate-800 border-2 border-emerald-400 rounded-lg flex items-center justify-center text-4xl shrink-0">
                    🧑‍🌾
                </div>
                <div class="flex-1">
                    <div class="flex items-center justify-between">
                        <h3 id="villager-dialog-name" class="font-pixel-title text-xs sm:text-sm text-emerald-400">Warga Kampung</h3>
                        <span id="villager-dialog-role" class="text-sm bg-slate-800 px-2 py-0.5 rounded text-slate-300 border border-slate-600">Penduduk</span>
                    </div>
                    <p id="villager-dialog-text" class="text-white text-xl sm:text-2xl mt-2 leading-snug">
                        "Halo! Semangat memancing hari ini ya!"
                    </p>
                </div>
            </div>
            <div class="mt-4 flex justify-end gap-2">
                <button id="btn-next-villager-quote" class="hud-btn px-4 py-2 font-pixel-title text-[10px] text-amber-300">
                    OBROLAN LAIN
                </button>
                <button id="btn-close-villager-dialog" class="mc-button px-5 py-2 text-[10px]">
                    TUTUP
                </button>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         8. LOGIKA UTAMA GAME, AUDIO 8-BIT, RENDER PIXEL CITAMPI, & MULTIPLAYER
         ====================================================================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, getDoc, setDoc, onSnapshot, collection } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // ======================================================================
        // A. INISIALISASI FIREBASE (MULTIPLAYER REALTIME, AUTO-SAVE & LEADERBOARD)
        // ======================================================================
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'fishing-iwak-langka-v2';
        let db = null;
        let auth = null;
        let currentUserId = null;
        let isFirebaseReady = false;
        let isInitialLoadDone = false;

        // Menyimpan data pemain lain yang sedang online & data leaderboard semua pemain
        const remotePlayers = new Map();
        let globalLeaderboardData = [];

        // Memuat progres tersimpan milik pemain saat masuk kembali (Auto-Load)
        async function loadSavedPlayerProgress() {
            if (!isFirebaseReady || !currentUserId || !db) return;
            try {
                // Muat dari profil publik pemain
                const publicPlayerRef = doc(db, 'artifacts', appId, 'public', 'data', 'players', currentUserId);
                const publicSnap = await getDoc(publicPlayerRef);

                // Muat juga data lengkap (tas & joran) dari penyimpanan privat pengguna
                const privateSaveRef = doc(db, 'artifacts', appId, 'users', currentUserId, 'savedata', 'profile');
                const privateSnap = await getDoc(privateSaveRef);

                const savedData = privateSnap.exists() ? privateSnap.data() : (publicSnap.exists() ? publicSnap.data() : null);

                if (savedData) {
                    gameState.player.name = savedData.name || gameState.player.name;
                    gameState.player.gender = savedData.gender || gameState.player.gender;
                    gameState.player.shirtId = savedData.shirtId || gameState.player.shirtId;
                    gameState.player.bottomId = savedData.bottomId || gameState.player.bottomId;
                    gameState.player.hairColor = savedData.hairColor || gameState.player.hairColor;
                    gameState.player.hatId = savedData.hatId || gameState.player.hatId;
                    gameState.player.coins = typeof savedData.coins === 'number' ? savedData.coins : gameState.player.coins;
                    gameState.player.points = typeof savedData.points === 'number' ? savedData.points : gameState.player.points;
                    gameState.player.equippedRodId = savedData.equippedRodId || savedData.rodId || gameState.player.equippedRodId;

                    if (Array.isArray(savedData.ownedRods) && savedData.ownedRods.length > 0) {
                        gameState.player.ownedRods = savedData.ownedRods;
                    }
                    if (typeof savedData.inventoryJson === 'string') {
                        try {
                            gameState.player.inventory = JSON.parse(savedData.inventoryJson);
                        } catch (e) {}
                    } else if (Array.isArray(savedData.inventory)) {
                        gameState.player.inventory = savedData.inventory;
                    }

                    if (typeof savedData.x === 'number' && typeof savedData.y === 'number') {
                        playerEntity.x = savedData.x;
                        playerEntity.y = savedData.y;
                    }

                    updateAllHUD();
                    showToast(`Selamat datang kembali, ${gameState.player.name}! Progres otomatis dimuat.`, 'success');
                }
            } catch (err) {
                console.warn("Gagal memuat auto-save:", err);
            } finally {
                isInitialLoadDone = true;
            }
        }

        async function initMultiplayerAndCloud() {
            try {
                if (typeof __firebase_config !== 'undefined' && __firebase_config) {
                    const firebaseConfig = JSON.parse(__firebase_config);
                    const app = initializeApp(firebaseConfig);
                    auth = getAuth(app);
                    db = getFirestore(app);

                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        await signInWithCustomToken(auth, __initial_auth_token);
                    } else {
                        await signInAnonymously(auth);
                    }

                    currentUserId = auth.currentUser?.uid || ('player_' + Math.random().toString(36).substring(2, 10));
                    isFirebaseReady = true;
                    document.getElementById('menu-player-id').textContent = currentUserId.substring(0, 10) + '...';

                    // Muat data lama pemain terlebih dahulu agar tidak mulai dari 0!
                    await loadSavedPlayerProgress();

                    // Dengarkan daftar pemain yang pernah masuk game (Leaderboard & Presence)
                    const playersCol = collection(db, 'artifacts', appId, 'public', 'data', 'players');
                    onSnapshot(playersCol, (snapshot) => {
                        const now = Date.now();
                        let onlineCount = 1; // Diri sendiri
                        const allPlayers = [];

                        snapshot.forEach((docSnap) => {
                            const data = docSnap.data();
                            const pid = docSnap.id;
                            allPlayers.push({ id: pid, ...data });

                            if (pid !== currentUserId) {
                                // Pemain dianggap aktif di peta jika update < 25 detik terakhir
                                if (data.lastSeen && (now - data.lastSeen) < 25000) {
                                    onlineCount++;
                                    remotePlayers.set(pid, data);
                                } else {
                                    remotePlayers.delete(pid);
                                }
                            }
                        });

                        // Urutkan leaderboard berdasarkan poin tertinggi
                        allPlayers.sort((a, b) => (b.points || 0) - (a.points || 0));
                        globalLeaderboardData = allPlayers;

                        document.getElementById('online-count-text').textContent = `Pemain Online: ${onlineCount}`;
                        document.getElementById('hud-online-badge').textContent = `Online: ${onlineCount}`;

                        if (!document.getElementById('leaderboard-modal').classList.contains('hidden')) {
                            renderLeaderboardModal();
                        }
                    }, (err) => {
                        console.warn("Firestore listener error:", err);
                    });

                    // Simpan / sinkronkan status terkini
                    await syncPlayerToCloud();
                } else {
                    currentUserId = 'local_' + Math.random().toString(36).substring(2, 9);
                    document.getElementById('menu-player-id').textContent = 'Mode Lokal';
                    isInitialLoadDone = true;
                }
            } catch (error) {
                console.warn("Berjalan dalam mode offline/lokal:", error);
                currentUserId = 'local_' + Math.random().toString(36).substring(2, 9);
                document.getElementById('menu-player-id').textContent = 'Mode Lokal';
                isInitialLoadDone = true;
            }
        }

        async function syncPlayerToCloud() {
            if (!isFirebaseReady || !currentUserId || !db || !isInitialLoadDone) return;
            try {
                const payload = {
                    name: gameState.player.name,
                    gender: gameState.player.gender,
                    shirtId: gameState.player.shirtId,
                    bottomId: gameState.player.bottomId,
                    hairColor: gameState.player.hairColor,
                    hatId: gameState.player.hatId,
                    points: gameState.player.points,
                    coins: gameState.player.coins,
                    rodId: gameState.player.equippedRodId,
                    equippedRodId: gameState.player.equippedRodId,
                    ownedRods: gameState.player.ownedRods,
                    inventoryJson: JSON.stringify(gameState.player.inventory),
                    x: Math.round(playerEntity.x),
                    y: Math.round(playerEntity.y),
                    dir: playerEntity.dir,
                    isFishing: fishingState.status !== 'idle',
                    lastSeen: Date.now()
                };

                // Simpan ke data publik (untuk multiplayer & leaderboard)
                const playerRef = doc(db, 'artifacts', appId, 'public', 'data', 'players', currentUserId);
                await setDoc(playerRef, payload, { merge: true });

                // Simpan ke penyimpanan privat pengguna (untuk auto-save penuh saat keluar/login kembali)
                const privateSaveRef = doc(db, 'artifacts', appId, 'users', currentUserId, 'savedata', 'profile');
                await setDoc(privateSaveRef, payload, { merge: true });
            } catch (e) {
                // Abaikan error sinkronisasi sementara
            }
        }

        // Auto-save saat pemain menutup atau meninggalkan tab browser
        window.addEventListener('visibilitychange', () => {
            if (document.visibilityState === 'hidden') {
                syncPlayerToCloud();
            }
        });
        window.addEventListener('beforeunload', () => {
            syncPlayerToCloud();
        });

        // ======================================================================
        // B. EFEK SUARA RETRO 8-BIT (WEB AUDIO API TANPA FILE EKSTERNAL)
        // ======================================================================
        const AudioEngine = {
            ctx: null,
            init() {
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) this.ctx = new AudioCtx();
                }
                if (this.ctx && this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            },
            playTone(freq, type, duration, delay = 0, vol = 0.12) {
                try {
                    this.init();
                    if (!this.ctx) return;
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = type;
                    osc.frequency.setValueAtTime(freq, this.ctx.currentTime + delay);
                    gain.gain.setValueAtTime(vol, this.ctx.currentTime + delay);
                    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + delay + duration);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(this.ctx.currentTime + delay);
                    osc.stop(this.ctx.currentTime + delay + duration);
                } catch (e) {}
            },
            cast() {
                this.playTone(320, 'square', 0.08, 0);
                this.playTone(540, 'square', 0.12, 0.06);
                this.playTone(180, 'triangle', 0.18, 0.14);
            },
            bite() {
                this.playTone(880, 'square', 0.09, 0, 0.16);
                this.playTone(1174, 'square', 0.14, 0.09, 0.16);
            },
            catchNormal() {
                this.playTone(523, 'triangle', 0.1, 0);
                this.playTone(659, 'triangle', 0.15, 0.1);
            },
            catchRare() {
                this.playTone(523, 'square', 0.09, 0);
                this.playTone(659, 'square', 0.09, 0.09);
                this.playTone(784, 'square', 0.09, 0.18);
                this.playTone(1046, 'square', 0.25, 0.27);
            },
            catchMythic() {
                const notes = [523, 659, 784, 1046, 1318, 1568];
                notes.forEach((n, idx) => {
                    this.playTone(n, 'sawtooth', 0.14, idx * 0.07, 0.15);
                });
            },
            coin() {
                this.playTone(987, 'square', 0.07, 0, 0.12);
                this.playTone(1318, 'square', 0.2, 0.07, 0.12);
            },
            talk() {
                this.playTone(440, 'triangle', 0.06, 0, 0.09);
                this.playTone(580, 'triangle', 0.06, 0.05, 0.09);
            },
            fail() {
                this.playTone(240, 'sawtooth', 0.15, 0);
                this.playTone(170, 'sawtooth', 0.22, 0.14);
            }
        };

        // ======================================================================
        // C. DATA KOSTUMISASI KARAKTER, 25 IKAN LAUT (5 TIER + AURA), & PANCING
        // ======================================================================
        // C. DATA KOSTUMISASI KARAKTER, DAFTAR IKAN (4 TIER + AURA), & ALAT PANCING
        // ======================================================================
        const SHIRT_OPTIONS = {
            boy: [
                { id: 'boy_flannel', name: 'Kemeja Kotak Biru', primary: '#2563eb', secondary: '#93c5fd', style: 'flannel' },
                { id: 'boy_hoodie', name: 'Jaket Hoodie Merah', primary: '#dc2626', secondary: '#fca5a5', style: 'hoodie' },
                { id: 'boy_vest', name: 'Rompi Nelayan Hijau', primary: '#15803d', secondary: '#fef08a', style: 'vest' },
                { id: 'boy_stripe', name: 'Kaos Pelaut Putih', primary: '#f8fafc', secondary: '#0284c7', style: 'stripe' },
                { id: 'boy_black', name: 'Kaos Santai Hitam', primary: '#1e293b', secondary: '#f59e0b', style: 'tee' },
                { id: 'boy_orange', name: 'Kemeja Pantai Senja', primary: '#ea580c', secondary: '#fde047', style: 'flannel' }
            ],
            girl: [
                { id: 'girl_blouse', name: 'Blus Pita Pink', primary: '#ec4899', secondary: '#fbcfe8', style: 'blouse' },
                { id: 'girl_cardigan', name: 'Kardigan Kuning', primary: '#eab308', secondary: '#ffffff', style: 'cardigan' },
                { id: 'girl_sailor', name: 'Baju Pelaut Biru', primary: '#0284c7', secondary: '#ffffff', style: 'sailor' },
                { id: 'girl_lavender', name: 'Atasan Ungu Manis', primary: '#9333ea', secondary: '#e9d5ff', style: 'blouse' },
                { id: 'girl_mint', name: 'Sweater Mint Segar', primary: '#10b981', secondary: '#d1fae5', style: 'cardigan' },
                { id: 'girl_coral', name: 'Kaos Crop Coral', primary: '#f43f5e', secondary: '#ffe4e6', style: 'tee' }
            ]
        };

        const BOTTOM_OPTIONS = {
            boy: [
                { id: 'boy_jeans', name: 'Celana Jeans Biru', color: '#1d4ed8', type: 'pants' },
                { id: 'boy_cargo', name: 'Celana Cargo Coklat', color: '#78350f', type: 'pants' },
                { id: 'boy_shorts', name: 'Celana Pendek Abu', color: '#475569', type: 'shorts' },
                { id: 'boy_blackpants', name: 'Celana Panjang Hitam', color: '#0f172a', type: 'pants' }
            ],
            girl: [
                { id: 'girl_skirt_pink', name: 'Rok Lipit Pink', color: '#db2777', type: 'skirt' },
                { id: 'girl_skirt_blue', name: 'Rok Denim Biru', color: '#2563eb', type: 'skirt' },
                { id: 'girl_skirt_cream', name: 'Rok Panjang Krem', color: '#d97706', type: 'skirt' },
                { id: 'girl_pants_jeans', name: 'Celana Jeans Cewek', color: '#3b82f6', type: 'pants' },
                { id: 'girl_pants_white', name: 'Celana Santai Putih', color: '#e2e8f0', type: 'pants' }
            ]
        };

        const HAIR_COLORS = [
            { id: 'black', name: 'Hitam', hex: '#18181b' },
            { id: 'brown', name: 'Coklat', hex: '#713f12' },
            { id: 'blonde', name: 'Pirang', hex: '#eab308' },
            { id: 'red', name: 'Merah', hex: '#b91c1c' },
            { id: 'blue', name: 'Biru Laut', hex: '#0369a1' },
            { id: 'pink', name: 'Merah Muda', hex: '#db2777' }
        ];

        const HAT_OPTIONS = [
            { id: 'none', name: 'Tanpa Topi' },
            { id: 'straw', name: 'Caping Jerami' },
            { id: 'cap', name: 'Topi Pet Biru' },
            { id: 'beanie', name: 'Kupluk Hangat' },
            { id: 'ribbon', name: 'Pita Besar' }
        ];

        // Database 25 Ikan Laut Asli (5 Tingkat Kelangkaan & Harga Realistis Pasaran)
        const FISH_CATALOG = [
            // 1. SANGAT UMUM (Very Common - Ikan Konsumsi Harian Nelayan)
            { id: 'teri', name: 'Ikan Teri', tier: 'very-common', tierLabel: 'Sangat Umum', price: 15, points: 10, bodyColor: '#cbd5e1', finColor: '#94a3b8', pattern: 'slim', auraColor: null, desc: 'Ikan kecil bergerombol di perairan pesisir kampung.' },
            { id: 'kembung', name: 'Ikan Kembung', tier: 'very-common', tierLabel: 'Sangat Umum', price: 32, points: 18, bodyColor: '#38bdf8', finColor: '#fde047', pattern: 'stripe', auraColor: null, desc: 'Ikan pelagis favorit warga pesisir untuk digoreng.' },
            { id: 'tongkol', name: 'Ikan Tongkol', tier: 'very-common', tierLabel: 'Sangat Umum', price: 38, points: 22, bodyColor: '#1e3a8a', finColor: '#94a3b8', pattern: 'torpedo', auraColor: null, desc: 'Perenang cepat dengan daging gurih khas laut tropis.' },
            { id: 'cakalang', name: 'Ikan Cakalang', tier: 'very-common', tierLabel: 'Sangat Umum', price: 45, points: 25, bodyColor: '#0284c7', finColor: '#e2e8f0', pattern: 'stripe', auraColor: null, desc: 'Kerabat tuna dengan garis gelap di bagian perutnya.' },
            { id: 'tenggiri', name: 'Ikan Tenggiri', tier: 'very-common', tierLabel: 'Sangat Umum', price: 65, points: 35, bodyColor: '#64748b', finColor: '#38bdf8', pattern: 'slim', auraColor: null, desc: 'Bertubuh memanjang dengan gigi tajam, bahan utama pempek.' },

            // 2. UMUM (Common - Ikan Pasar & Karang Populer)
            { id: 'baronang', name: 'Ikan Baronang', tier: 'common', tierLabel: 'Umum', price: 75, points: 45, bodyColor: '#84cc16', finColor: '#fde047', pattern: 'spots', auraColor: '#34d399', desc: 'Penghuni padang lamun dengan duri sirip yang tajam.' },
            { id: 'bawal_laut', name: 'Ikan Bawal Laut', tier: 'common', tierLabel: 'Umum', price: 95, points: 55, bodyColor: '#94a3b8', finColor: '#f8fafc', pattern: 'round', auraColor: '#34d399', desc: 'Bertubuh pipih keperakan, harganya stabil di pelelangan.' },
            { id: 'kue', name: 'Ikan Kue', tier: 'common', tierLabel: 'Umum', price: 110, points: 65, bodyColor: '#eab308', finColor: '#fef08a', pattern: 'round', auraColor: '#34d399', desc: 'Ikan karang bertenaga besar yang sering diburu pemancing.' },
            { id: 'kakap_merah', name: 'Ikan Kakap Merah', tier: 'common', tierLabel: 'Umum', price: 135, points: 80, bodyColor: '#ef4444', finColor: '#fca5a5', pattern: 'scales', auraColor: '#34d399', desc: 'Sisik merah menyala, sangat dicari restoran hidangan laut.' },
            { id: 'kerapu', name: 'Ikan Kerapu', tier: 'common', tierLabel: 'Umum', price: 160, points: 95, bodyColor: '#b45309', finColor: '#fcd34d', pattern: 'spots', auraColor: '#34d399', desc: 'Predator penyergap di sela-sela terumbu karang.' },

            // 3. TIDAK UMUM (Uncommon - Ikan Unik & Pelagis Menengah)
            { id: 'sebelah', name: 'Ikan Sebelah', tier: 'uncommon', tierLabel: 'Tidak Umum', price: 195, points: 130, bodyColor: '#a16207', finColor: '#fde68a', pattern: 'flat', auraColor: '#4ade80', desc: 'Ikan pipih unik dengan kedua mata berada di satu sisi kepala.' },
            { id: 'terbang', name: 'Ikan Terbang', tier: 'uncommon', tierLabel: 'Tidak Umum', price: 220, points: 150, bodyColor: '#0ea5e9', finColor: '#bae6fd', pattern: 'wing', auraColor: '#4ade80', desc: 'Memiliki sirip dada lebar bagai sayap untuk meluncur di atas ombak.' },
            { id: 'buntal', name: 'Ikan Buntal', tier: 'uncommon', tierLabel: 'Tidak Umum', price: 250, points: 170, bodyColor: '#f59e0b', finColor: '#fef3c7', pattern: 'puffer', auraColor: '#4ade80', desc: 'Bisa menggembungkan tubuhnya seperti bola berduri saat terkejut.' },
            { id: 'lepu_ayam', name: 'Ikan Lepu Ayam', tier: 'uncommon', tierLabel: 'Tidak Umum', price: 310, points: 210, bodyColor: '#dc2626', finColor: '#ffffff', pattern: 'lion', auraColor: '#4ade80', desc: 'Siripnya menjuntai indah bagai kipas, namun berduri beracun.' },
            { id: 'layaran', name: 'Ikan Layaran', tier: 'uncommon', tierLabel: 'Tidak Umum', price: 420, points: 280, bodyColor: '#1d4ed8', finColor: '#38bdf8', pattern: 'sail', auraColor: '#4ade80', desc: 'Memiliki sirip punggung megah menyerupai layar perahu nelayan.' },

            // 4. LANGKA (Rare - Penghuni Samudera & Raksasa Laut)
            { id: 'todak', name: 'Ikan Todak', tier: 'rare', tierLabel: 'Langka', price: 680, points: 450, bodyColor: '#2563eb', finColor: '#93c5fd', pattern: 'sword', auraColor: '#38bdf8', desc: 'Bermoncong panjang tajam bagai pedang, perenang super cepat.' },
            { id: 'napoleon', name: 'Ikan Napoleon', tier: 'rare', tierLabel: 'Langka', price: 950, points: 620, bodyColor: '#0d9488', finColor: '#5eead4', pattern: 'hump', auraColor: '#38bdf8', desc: 'Ikan karang raksasa berdahi menonjol yang dilindungi & bernilai tinggi.' },
            { id: 'mola_mola', name: 'Ikan Mola-Mola', tier: 'rare', tierLabel: 'Langka', price: 1250, points: 800, bodyColor: '#94a3b8', finColor: '#e2e8f0', pattern: 'mola', auraColor: '#38bdf8', desc: 'Ikan bertulang sejati terberat di dunia yang sering berjemur di permukaan.' },
            { id: 'oarfish', name: 'Ikan Oarfish', tier: 'rare', tierLabel: 'Langka', price: 1600, points: 1050, bodyColor: '#e2e8f0', finColor: '#ef4444', pattern: 'ribbon', auraColor: '#38bdf8', desc: 'Ikan pita raksasa penghuni laut dalam dengan jambul merah menyala.' },
            { id: 'hiu_paus', name: 'Hiu Paus', tier: 'rare', tierLabel: 'Langka', price: 2200, points: 1400, bodyColor: '#1e293b', finColor: '#bae6fd', pattern: 'whaleshark', auraColor: '#38bdf8', desc: 'Raksasa lembut lautan berbintik putih yang memakan plankton.' },

            // 5. SANGAT LANGKA (Legendary / Very Rare - Fosil Hidup & Misteri Laut Dalam)
            { id: 'hiu_berjalan', name: 'Hiu Berjalan', tier: 'legendary', tierLabel: 'Sangat Langka', price: 3200, points: 2100, bodyColor: '#d97706', finColor: '#fef08a', pattern: 'shark', auraColor: '#fbbf24', desc: 'Hiu endemik unik yang menggunakan siripnya untuk berjalan di dasar karang.' },
            { id: 'pari_manta', name: 'Ikan Pari Manta', tier: 'legendary', tierLabel: 'Sangat Langka', price: 4200, points: 2800, bodyColor: '#0f172a', finColor: '#38bdf8', pattern: 'ray', auraColor: '#fbbf24', desc: 'Raksasa anggun bersayap lebar yang melayang bagai burung di lautan.' },
            { id: 'hiu_gergaji', name: 'Hiu Gergaji', tier: 'legendary', tierLabel: 'Sangat Langka', price: 5500, points: 3600, bodyColor: '#64748b', finColor: '#cbd5e1', pattern: 'sawshark', auraColor: '#f43f5e', desc: 'Predator langka dengan moncong bergerigi tajam untuk mendeteksi mangsa.' },
            { id: 'anglerfish', name: 'Anglerfish Laut Dalam', tier: 'legendary', tierLabel: 'Sangat Langka', price: 7000, points: 4800, bodyColor: '#312e81', finColor: '#fde047', pattern: 'angler', auraColor: '#f43f5e', desc: 'Monster palung gelap yang memikat mangsa dengan lentera bioluminesensi.' },
            { id: 'coelacanth', name: 'Ikan Coelacanth', tier: 'legendary', tierLabel: 'Sangat Langka', price: 9500, points: 6500, bodyColor: '#1d4ed8', finColor: '#93c5fd', pattern: 'coelacanth', auraColor: '#fde047', desc: 'Fosil hidup purba dari zaman dinosaurus yang dianggap punah jutaan tahun lalu!' }
        ];

        // Database Alat Pancing (Makin bagus pancingan, makin mudah menangkap ikan susah!)
        const ROD_CATALOG = [
            { id: 'rod_bamboo', name: 'Pancing Bambu', price: 0, speedBonus: 0, luckBonus: 0, easeBonus: 0, color: '#a3e635', handleColor: '#65a30d', reelColor: '#cbd5e1', desc: 'Pancing tradisional buatan warga kampung.' },
            { id: 'rod_wood', name: 'Pancing Kayu Jati', price: 450, speedBonus: 0.16, luckBonus: 0.12, easeBonus: 0.18, color: '#b45309', handleColor: '#78350f', reelColor: '#fbbf24', desc: 'Lebih kokoh, tarikan lebih stabil untuk ikan Umum & Tidak Umum.' },
            { id: 'rod_fiber', name: 'Pancing Fiber Biru', price: 1650, speedBonus: 0.30, luckBonus: 0.25, easeBonus: 0.36, color: '#0284c7', handleColor: '#1e293b', reelColor: '#38bdf8', desc: 'Lentur & presisi, mempermudah penaklukan ikan Langka.' },
            { id: 'rod_carbon', name: 'Pancing Karbon Pro', price: 4800, speedBonus: 0.46, luckBonus: 0.42, easeBonus: 0.56, color: '#334155', handleColor: '#ef4444', reelColor: '#f8fafc', desc: 'Kontrol gulungan canggih, ikan susah jauh lebih mudah ditarik!' },
            { id: 'rod_mythic', name: 'Joran Trisula Samudera', price: 12500, speedBonus: 0.65, luckBonus: 0.65, easeBonus: 0.78, color: '#f59e0b', handleColor: '#7e22ce', reelColor: '#fde047', desc: 'Joran legendaris! Sangat mudah menaklukkan Iwak Sangat Langka!' }
        ];

        // ======================================================================
        // D. PENYIMPANAN STATE GAME (IN-MEMORY + AUTO-SAVE CLOUD)
        // ======================================================================
        // D. PENYIMPANAN STATE GAME (IN-MEMORY + CLOUD SYNC)
        // ======================================================================
        const gameState = {
            player: {
                name: 'Nelayan Pantai',
                gender: 'boy',
                shirtId: 'boy_flannel',
                bottomId: 'boy_jeans',
                hairColor: '#18181b',
                hatId: 'straw',
                coins: 50,
                points: 0,
                equippedRodId: 'rod_bamboo',
                ownedRods: ['rod_bamboo'],
                inventory: [] // Array berisi { uid, fishId, caughtAt }
            }
        };

        // ======================================================================
        // E. RENDERER SPRITE PIXEL ART ALA CITAMPI STORIES (KARAKTER, IKAN, PANCING)
        // ======================================================================
        function drawPixelCharacter(ctx, cx, cy, scale, charData, animFrame = 0, dir = 'down', isFishing = false) {
            ctx.save();
            ctx.translate(Math.round(cx), Math.round(cy));
            ctx.scale(scale, scale);

            const isGirl = charData.gender === 'girl';
            const shirt = (SHIRT_OPTIONS[charData.gender] || SHIRT_OPTIONS.boy).find(s => s.id === charData.shirtId) || SHIRT_OPTIONS[charData.gender][0];
            const bottom = (BOTTOM_OPTIONS[charData.gender] || BOTTOM_OPTIONS.boy).find(b => b.id === charData.bottomId) || BOTTOM_OPTIONS[charData.gender][0];
            const hairHex = charData.hairColor || '#18181b';
            const skinHex = '#fed7aa';
            const skinShadow = '#fdba74';

            // Bayangan di bawah kaki
            ctx.fillStyle = 'rgba(0, 0, 0, 0.32)';
            ctx.beginPath();
            ctx.ellipse(0, 14, 9, 4, 0, 0, Math.PI * 2);
            ctx.fill();

            // Efek ayunan langkah kaki
            const walkOffset = Math.sin(animFrame * 0.25) * 2;
            const leftLegY = isFishing ? 7 : 7 + walkOffset;
            const rightLegY = isFishing ? 7 : 7 - walkOffset;

            // 1. Kaki & Sepatu
            ctx.fillStyle = skinShadow;
            ctx.fillRect(-5, leftLegY, 4, 6);
            ctx.fillRect(1, rightLegY, 4, 6);
            // Sepatu
            ctx.fillStyle = isGirl ? '#be185d' : '#334155';
            ctx.fillRect(-5, leftLegY + 4, 4, 3);
            ctx.fillRect(1, rightLegY + 4, 4, 3);

            // 2. Bawahan (Celana atau Rok)
            ctx.fillStyle = bottom.color;
            if (bottom.type === 'skirt') {
                // Model Rok Melebar Cantik untuk Cewek
                ctx.fillRect(-6, 2, 12, 4);
                ctx.fillRect(-7, 5, 14, 3);
                ctx.fillStyle = 'rgba(255,255,255,0.2)';
                ctx.fillRect(-3, 2, 2, 6);
                ctx.fillRect(2, 2, 2, 6);
            } else if (bottom.type === 'shorts') {
                ctx.fillRect(-5, 2, 10, 4);
                ctx.fillRect(-5, 5, 4, 2);
                ctx.fillRect(1, 5, 4, 2);
            } else {
                // Celana Panjang
                ctx.fillRect(-5, 2, 10, 4);
                ctx.fillRect(-5, 5, 4, 4);
                ctx.fillRect(1, 5, 4, 4);
            }

            // 3. Baju / Atasan (Berbeda gaya antara Cowok dan Cewek)
            ctx.fillStyle = shirt.primary;
            ctx.fillRect(-6, -6, 12, 9);
            // Detail motif baju
            ctx.fillStyle = shirt.secondary;
            if (shirt.style === 'flannel' || shirt.style === 'vest') {
                ctx.fillRect(-1, -6, 2, 9);
                ctx.fillRect(-6, -2, 12, 2);
            } else if (shirt.style === 'stripe' || shirt.style === 'sailor') {
                ctx.fillRect(-6, -4, 12, 2);
                ctx.fillRect(-6, 0, 12, 2);
            } else if (shirt.style === 'blouse' || shirt.style === 'cardigan') {
                ctx.fillRect(-2, -6, 4, 9);
                ctx.fillStyle = '#f43f5e';
                ctx.fillRect(-1, -5, 2, 2); // Pita kecil
            } else {
                ctx.fillRect(-3, -4, 6, 4);
            }

            // Tangan
            ctx.fillStyle = shirt.primary;
            ctx.fillRect(-8, -5, 2, 5);
            ctx.fillRect(6, -5, 2, 5);
            ctx.fillStyle = skinHex;
            ctx.fillRect(-8, 0, 2, 3);
            ctx.fillRect(6, 0, 2, 3);

            // 4. Rambut Belakang (Jika Cewek, rambut lebih panjang ke bahu)
            ctx.fillStyle = hairHex;
            if (isGirl) {
                ctx.fillRect(-8, -15, 16, 14);
            }

            // 5. Kepala & Wajah Ala Citampi
            ctx.fillStyle = skinHex;
            ctx.fillRect(-6, -16, 12, 10);

            // Mata & Pipi
            if (dir !== 'up') {
                const eyeShift = dir === 'left' ? -2 : (dir === 'right' ? 2 : 0);
                ctx.fillStyle = '#0f172a';
                ctx.fillRect(-4 + eyeShift, -12, 2, 3);
                ctx.fillRect(2 + eyeShift, -12, 2, 3);
                // Kilau mata putih ala anime/Citampi
                ctx.fillStyle = '#ffffff';
                ctx.fillRect(-4 + eyeShift, -12, 1, 1);
                ctx.fillRect(2 + eyeShift, -12, 1, 1);

                // Rona pipi merah muda untuk cewek
                if (isGirl) {
                    ctx.fillStyle = 'rgba(244, 63, 94, 0.45)';
                    ctx.fillRect(-5 + eyeShift, -9, 2, 1);
                    ctx.fillRect(3 + eyeShift, -9, 2, 1);
                }
            }

            // 6. Poni Rambut Atas
            ctx.fillStyle = hairHex;
            ctx.fillRect(-7, -18, 14, 4);
            ctx.fillRect(-7, -15, 2, 4);
            ctx.fillRect(5, -15, 2, 4);

            // 7. Topi / Aksesoris Kepala
            if (charData.hatId === 'straw') {
                ctx.fillStyle = '#eab308';
                ctx.fillRect(-10, -18, 20, 2);
                ctx.fillRect(-6, -22, 12, 4);
                ctx.fillStyle = '#dc2626';
                ctx.fillRect(-6, -19, 12, 1);
            } else if (charData.hatId === 'cap') {
                ctx.fillStyle = '#0284c7';
                ctx.fillRect(-7, -21, 14, 4);
                ctx.fillRect(-5, -18, 13, 2);
            } else if (charData.hatId === 'beanie') {
                ctx.fillStyle = '#e11d48';
                ctx.fillRect(-7, -22, 14, 5);
                ctx.fillStyle = '#fda4af';
                ctx.fillRect(-2, -24, 4, 2);
            } else if (charData.hatId === 'ribbon') {
                ctx.fillStyle = '#f43f5e';
                ctx.fillRect(-6, -21, 4, 3);
                ctx.fillRect(2, -21, 4, 3);
                ctx.fillStyle = '#ffe4e6';
                ctx.fillRect(-2, -20, 4, 2);
            }

            ctx.restore();
        }

        // Menggambar Sprite Ikan Pixel + Aura Kelangkaan (Untuk Tas & Notifikasi)
        function drawFishSpriteToCanvas(canvas, fish, time = 0) {
            const ctx = canvas.getContext('2d');
            const w = canvas.width;
            const h = canvas.height;
            ctx.clearRect(0, 0, w, h);

            ctx.save();
            ctx.translate(w / 2, h / 2);

            // Efek Aura Berdenyut di Belakang Ikan Sesuai Kelangkaan
            if (fish.auraColor) {
                const pulse = 1 + Math.sin(time * 0.006) * 0.14;
                const grad = ctx.createRadialGradient(0, 0, 4, 0, 0, (w * 0.42) * pulse);
                grad.addColorStop(0, fish.auraColor);
                grad.addColorStop(1, 'rgba(0,0,0,0)');
                ctx.fillStyle = grad;
                ctx.beginPath();
                ctx.arc(0, 0, (w * 0.45) * pulse, 0, Math.PI * 2);
                ctx.fill();
            }

            const s = Math.floor(w / 24);
            ctx.scale(s, s);

            // Ekor Ikan
            ctx.fillStyle = fish.finColor;
            ctx.fillRect(-10, -4, 4, 8);
            ctx.fillRect(-12, -6, 3, 4);
            ctx.fillRect(-12, 2, 3, 4);

            // Badan Utama Ikan
            ctx.fillStyle = fish.bodyColor;
            if (fish.pattern === 'round' || fish.pattern === 'ray' || fish.pattern === 'puffer' || fish.pattern === 'mola') {
                ctx.fillRect(-6, -6, 12, 12);
                ctx.fillRect(-8, -4, 16, 8);
                if (fish.pattern === 'mola') {
                    ctx.fillRect(-2, -11, 4, 22); // Sirip tinggi khas Mola-Mola
                }
            } else if (fish.pattern === 'ribbon' || fish.pattern === 'slim') {
                ctx.fillRect(-9, -3, 18, 6);
                if (fish.pattern === 'ribbon') {
                    ctx.fillStyle = fish.finColor;
                    ctx.fillRect(-8, -5, 16, 2); // Jambul merah Oarfish
                }
            } else if (fish.pattern === 'lion' || fish.pattern === 'sail' || fish.pattern === 'angler' || fish.pattern === 'coelacanth') {
                ctx.fillRect(-8, -5, 16, 10);
                ctx.fillRect(-4, -8, 8, 16);
                if (fish.pattern === 'angler') {
                    // Lentera menyala di kepala Anglerfish
                    ctx.fillStyle = '#fde047';
                    ctx.fillRect(4, -10, 2, 4);
                    ctx.fillRect(6, -10, 3, 3);
                } else if (fish.pattern === 'sail') {
                    // Sirip layar lebar
                    ctx.fillStyle = fish.finColor;
                    ctx.fillRect(-5, -11, 10, 4);
                }
            } else {
                ctx.fillRect(-7, -4, 14, 8);
                ctx.fillRect(-5, -6, 10, 12);
            }

            // Sirip Atas & Bawah
            ctx.fillStyle = fish.finColor;
            ctx.fillRect(-2, -8, 5, 2);
            ctx.fillRect(-1, 6, 4, 2);

            // Moncong Pedang / Gergaji untuk Todak & Hiu Gergaji
            if (fish.pattern === 'sword' || fish.pattern === 'sawshark') {
                ctx.fillStyle = '#e2e8f0';
                ctx.fillRect(7, -1, 6, 2);
                if (fish.pattern === 'sawshark') {
                    ctx.fillRect(8, -2, 1, 4);
                    ctx.fillRect(10, -2, 1, 4);
                    ctx.fillRect(12, -2, 1, 4);
                }
            }

            // Bintik putih untuk Hiu Paus & Kerapu
            if (fish.pattern === 'whaleshark' || fish.pattern === 'spots') {
                ctx.fillStyle = '#ffffff';
                ctx.fillRect(-4, -2, 2, 2);
                ctx.fillRect(0, 1, 2, 2);
                ctx.fillRect(-2, 2, 2, 2);
            }

            // Mata Ikan
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(3, -3, 3, 3);
            ctx.fillStyle = '#0f172a';
            ctx.fillRect(4, -2, 2, 2);

            ctx.restore();
        }

        // Menggambar Sprite Alat Pancing Pixel (Untuk Tas & Toko)
        function drawRodSpriteToCanvas(canvas, rod) {
            const ctx = canvas.getContext('2d');
            const w = canvas.width;
            const h = canvas.height;
            ctx.clearRect(0, 0, w, h);

            ctx.save();
            ctx.translate(w / 2, h / 2);
            const s = Math.floor(w / 24);
            ctx.scale(s, s);

            // Batang Joran Diagonal
            ctx.fillStyle = rod.color;
            for (let i = -8; i <= 8; i++) {
                ctx.fillRect(i, -i, 2, 2);
            }
            // Pegangan Joran
            ctx.fillStyle = rod.handleColor;
            for (let i = -9; i <= -5; i++) {
                ctx.fillRect(i, -i, 3, 3);
            }
            // Reel Gulungan Senar
            ctx.fillStyle = rod.reelColor;
            ctx.fillRect(-4, 2, 4, 4);

            // Senar & Kail
            ctx.fillStyle = '#f8fafc';
            ctx.fillRect(9, -8, 1, 11);
            ctx.fillStyle = '#fbbf24';
            ctx.fillRect(8, 3, 2, 2);

            ctx.restore();
        }

        // ======================================================================
        // F. DUNIA GAME KAMPUNG PINGGIR PANTAI (LEBIH HIDUP, NATURAL & RAMAI NPC)
        // ======================================================================
        const WORLD = {
            width: 1920,
            height: 1200,
            beachLineY: 690,
            waterLineY: 820,
            // Dermaga kayu menjorok ke laut
            docks: [
                { x: 540, y: 780, w: 130, h: 190 },
                { x: 1180, y: 780, w: 120, h: 180 }
            ],
            // Bangunan Kampung Pantai (Diperbesar agar lebih megah & natural)
            buildings: [
                { x: 140, y: 195, w: 265, h: 195, roofColor: '#991b1b', wallColor: '#fef3c7', label: 'RUMAH NELAYAN' },
                { x: 525, y: 170, w: 300, h: 215, roofColor: '#1e40af', wallColor: '#e0f2fe', label: 'TOKO ALAT PANCING', isShop: true },
                { x: 1010, y: 205, w: 285, h: 205, roofColor: '#92400e', wallColor: '#fde68a', label: 'BALAI KAMPUNG' },
                { x: 1425, y: 255, w: 255, h: 185, roofColor: '#166534', wallColor: '#dcfce7', label: 'WARUNG KOPI BU SITI' }
            ],
            // NPC Kawi (Pengepul Ikan di Dekat Dermaga Utama)
            merchantNpc: {
                x: 580,
                y: 725,
                name: 'Kawi',
                title: 'Pengepul Ikan'
            },
            // Warga Kampung Nelayan yang Ramai untuk Menyapa & Memberi Semangat
            villagers: [
                {
                    id: 'pak_rt',
                    name: 'Pak RT Hendra',
                    role: 'Kepala Kampung',
                    emoji: '👴',
                    x: 920,
                    y: 470,
                    homeX: 920,
                    homeY: 470,
                    gender: 'boy',
                    shirtId: 'boy_flannel',
                    bottomId: 'boy_blackpants',
                    hairColor: '#94a3b8',
                    hatId: 'cap',
                    quotes: [
                        'Selamat datang di Kampung Pantai! Jangan lupa nikmati angin laut senja ini ya!',
                        'Warga di sini ramah-ramah. Kalau capek memancing, mampir dulu ke balai kampung!',
                        'Semangat terus! Siapa tahu hari ini kamu bisa memecahkan rekor tangkapan desa!'
                    ]
                },
                {
                    id: 'bu_siti',
                    name: 'Bu Siti',
                    role: 'Pemilik Warung',
                    emoji: '👩‍🍳',
                    x: 1510,
                    y: 500,
                    homeX: 1510,
                    homeY: 500,
                    gender: 'girl',
                    shirtId: 'girl_cardigan',
                    bottomId: 'girl_skirt_cream',
                    hairColor: '#18181b',
                    hatId: 'none',
                    quotes: [
                        'Halo Nak! Ikan Kakap Merah sama Kerapu hasil pancingan di sini segar-segar lho!',
                        'Jangan menyerah kalau ikannya lepas, namanya juga memancing di laut lepas!',
                        'Kopi hangat dan gorengan selalu siap menemani perjuangan para pemancing!'
                    ]
                },
                {
                    id: 'bang_udin',
                    name: 'Bang Udin',
                    role: 'Nelayan Senior',
                    emoji: '🧔',
                    x: 1255,
                    y: 960,
                    homeX: 1255,
                    homeY: 960,
                    gender: 'boy',
                    shirtId: 'boy_stripe',
                    bottomId: 'boy_shorts',
                    hairColor: '#713f12',
                    hatId: 'beanie',
                    quotes: [
                        'Ombak senja ini tenang, cocok banget buat berburu Ikan Layaran atau Todak!',
                        'Kuncinya sabar dan upgrade joranmu pelan-pelan. Ikan Coelacanth pasti terpancing!',
                        'Mantap! Terus lempar kailmu, lautan luas menyimpan kejutan tak terduga!'
                    ]
                },
                {
                    id: 'neng_ayu',
                    name: 'Neng Ayu',
                    role: 'Anak Pantai',
                    emoji: '👧',
                    x: 310,
                    y: 670,
                    homeX: 310,
                    homeY: 670,
                    gender: 'girl',
                    shirtId: 'girl_sailor',
                    bottomId: 'girl_skirt_blue',
                    hairColor: '#713f12',
                    hatId: 'ribbon',
                    quotes: [
                        'Wah, joranmu keren! Aku tadi lihat bayangan Hiu Paus besar di dekat dermaga!',
                        'Semangat Kak! Aku dukung Kakak jadi pemancing nomor satu di papan peringkat!',
                        'Kalau dapat Pari Manta atau Anglerfish, kasih lihat aku ya!'
                    ]
                },
                {
                    id: 'kang_asep',
                    name: 'Kang Asep',
                    role: 'Pengrajin Perahu',
                    emoji: '👷',
                    x: 760,
                    y: 620,
                    homeX: 760,
                    homeY: 620,
                    gender: 'boy',
                    shirtId: 'boy_orange',
                    bottomId: 'boy_cargo',
                    hairColor: '#18181b',
                    hatId: 'straw',
                    quotes: [
                        'Kayu dermaga baru saja kubetulkan supaya kamu nyaman berdiri saat memancing!',
                        'Jangan lupa jual ikan tangkapanmu ke Kawi si Pengepul Ikan biar koinmu cepat terkumpul!',
                        'Tetap semangat kawan! Pemancing sejati tidak pernah takut ombak!'
                    ]
                }
            ],
            // Dekorasi Pohon Kelapa Besar & Pohon Rimbun Kampung
            trees: [
                { x: 90, y: 530, type: 'palm', scale: 1.55 },
                { x: 245, y: 615, type: 'palm', scale: 1.65 },
                { x: 875, y: 555, type: 'palm', scale: 1.6 },
                { x: 985, y: 675, type: 'palm', scale: 1.5 },
                { x: 1365, y: 590, type: 'palm', scale: 1.65 },
                { x: 1745, y: 540, type: 'palm', scale: 1.7 },
                { x: 105, y: 165, type: 'bushy', scale: 1.65 },
                { x: 455, y: 155, type: 'bushy', scale: 1.55 },
                { x: 915, y: 150, type: 'bushy', scale: 1.7 },
                { x: 1350, y: 175, type: 'bushy', scale: 1.6 },
                { x: 1720, y: 175, type: 'bushy', scale: 1.65 }
            ],
            rocks: [
                { x: 190, y: 810, size: 22 }, { x: 230, y: 830, size: 14 },
                { x: 860, y: 820, size: 26 }, { x: 1560, y: 805, size: 24 },
                { x: 1620, y: 830, size: 16 }, { x: 1020, y: 1080, size: 30 }
            ],
            boats: [
                { x: 240, y: 950, color: '#dc2626', sailColor: '#fef08a' },
                { x: 1510, y: 980, color: '#0284c7', sailColor: '#ffffff' }
            ],
            crabs: [
                { x: 280, y: 785, dir: 1 },
                { x: 820, y: 795, dir: -1 },
                { x: 1440, y: 780, dir: 1 }
            ],
            seagulls: [
                { x: 300, y: 320, speed: 1.1 },
                { x: 950, y: 240, speed: 0.9 },
                { x: 1450, y: 410, speed: 1.3 }
            ]
        };

        // Posisi & Status Pemain di Dunia
        const playerEntity = {
            x: 680,
            y: 650,
            speed: 3.4,
            dir: 'down',
            animFrame: 0,
            vx: 0,
            vy: 0
        };

        // Status Memancing
        const fishingState = {
            status: 'idle', // 'idle' | 'casting' | 'waiting' | 'bite' | 'minigame'
            bobberX: 0,
            bobberY: 0,
            waitTimer: 0,
            biteTimer: 0,
            cursorPos: 0,
            cursorDir: 1,
            cursorSpeed: 1.8,
            targetStart: 35,
            targetWidth: 30,
            selectedFish: null
        };

        // Input Keyboard & Analog Joystick Ala Mobile Legends
        const keysPressed = {};
        const joystickInput = { active: false, dx: 0, dy: 0 };

        window.addEventListener('keydown', (e) => {
            keysPressed[e.key.toLowerCase()] = true;
            if (e.code === 'Space' && !document.getElementById('game-screen').classList.contains('hidden')) {
                e.preventDefault();
                handleFishingActionButton();
            }
        });
        window.addEventListener('keyup', (e) => {
            keysPressed[e.key.toLowerCase()] = false;
        });

        // Setup Analog Joystick Virtual (Mobile Legends Style)
        function setupMobileLegendsJoystick() {
            const zone = document.getElementById('ml-joystick-zone');
            const knob = document.getElementById('ml-joystick-knob');
            let touchId = null;

            const updateJoystick = (clientX, clientY) => {
                const rect = zone.getBoundingClientRect();
                const centerX = rect.left + rect.width / 2;
                const centerY = rect.top + rect.height / 2;
                const maxRadius = rect.width * 0.36;

                let dx = clientX - centerX;
                let dy = clientY - centerY;
                const dist = Math.hypot(dx, dy);

                if (dist > maxRadius) {
                    dx = (dx / dist) * maxRadius;
                    dy = (dy / dist) * maxRadius;
                }

                knob.style.transform = `translate(${dx}px, ${dy}px)`;
                joystickInput.active = true;
                joystickInput.dx = dx / maxRadius;
                joystickInput.dy = dy / maxRadius;
            };

            const resetJoystick = () => {
                touchId = null;
                joystickInput.active = false;
                joystickInput.dx = 0;
                joystickInput.dy = 0;
                knob.style.transform = `translate(0px, 0px)`;
            };

            zone.addEventListener('touchstart', (e) => {
                e.preventDefault();
                const t = e.changedTouches[0];
                touchId = t.identifier;
                updateJoystick(t.clientX, t.clientY);
            }, { passive: false });

            zone.addEventListener('touchmove', (e) => {
                e.preventDefault();
                for (let i = 0; i < e.changedTouches.length; i++) {
                    if (e.changedTouches[i].identifier === touchId) {
                        updateJoystick(e.changedTouches[i].clientX, e.changedTouches[i].clientY);
                    }
                }
            }, { passive: false });

            zone.addEventListener('touchend', (e) => {
                for (let i = 0; i < e.changedTouches.length; i++) {
                    if (e.changedTouches[i].identifier === touchId) resetJoystick();
                }
            });
            zone.addEventListener('touchcancel', resetJoystick);

            // Dukungan Drag Mouse pada Joystick di Desktop
            let mouseDown = false;
            zone.addEventListener('mousedown', (e) => {
                mouseDown = true;
                updateJoystick(e.clientX, e.clientY);
            });
            window.addEventListener('mousemove', (e) => {
                if (mouseDown) updateJoystick(e.clientX, e.clientY);
            });
            window.addEventListener('mouseup', () => {
                if (mouseDown) {
                    mouseDown = false;
                    resetJoystick();
                }
            });
        }

        // ======================================================================
        // G. MEKANIK MEMANCING & SISTEM PELUANG TIER + AURA
        // ======================================================================
        function isOnDock(x, y) {
            return WORLD.docks.some(d => x >= d.x && x <= d.x + d.w && y >= d.y && y <= d.y + d.h);
        }

        function isWaterAt(x, y) {
            if (y < WORLD.waterLineY) return false;
            if (isOnDock(x, y)) return false;
            return true;
        }

        function canWalkTo(nx, ny) {
            if (nx < 30 || nx > WORLD.width - 30 || ny < 130 || ny > WORLD.height - 30) return false;
            // Tidak bisa berjalan ke tengah laut kecuali di atas dermaga kayu
            if (ny > WORLD.waterLineY + 12 && !isOnDock(nx, ny)) return false;

            // Cek tabrakan dengan bangunan kampung
            for (const b of WORLD.buildings) {
                if (nx > b.x - 14 && nx < b.x + b.w + 14 && ny > b.y + 30 && ny < b.y + b.h + 10) {
                    return false;
                }
            }
            return true;
        }

        function rollRandomFish() {
            const rod = ROD_CATALOG.find(r => r.id === gameState.player.equippedRodId) || ROD_CATALOG[0];
            const luck = rod.luckBonus; // 0.0 hingga 0.52

            // Peluang 5 Tingkat Kelangkaan Ikan Laut:
            // 1. Sangat Umum (very-common)
            // 2. Umum (common)
            // 3. Tidak Umum (uncommon)
            // 4. Langka (rare)
            // 5. Sangat Langka (legendary)
            const legendaryChance = 0.015 + luck * 0.14;  // 1.5% -> hingga ~8.8%
            const rareChance = 0.075 + luck * 0.24;       // 7.5% -> hingga ~20%
            const uncommonChance = 0.18 + luck * 0.22;    // 18% -> hingga ~29.4%
            const commonChance = 0.33 + luck * 0.05;      // 33% -> hingga ~35.6%

            const r = Math.random();
            let chosenTier = 'very-common';
            if (r < legendaryChance) chosenTier = 'legendary';
            else if (r < legendaryChance + rareChance) chosenTier = 'rare';
            else if (r < legendaryChance + rareChance + uncommonChance) chosenTier = 'uncommon';
            else if (r < legendaryChance + rareChance + uncommonChance + commonChance) chosenTier = 'common';

            const pool = FISH_CATALOG.filter(f => f.tier === chosenTier);
            return pool[Math.floor(Math.random() * pool.length)];
        }

        function handleFishingActionButton() {
            AudioEngine.init();

            if (fishingState.status === 'idle') {
                // Tentukan titik jatuhnya pelampung di depan pemain
                let targetX = playerEntity.x;
                let targetY = playerEntity.y + 75;
                if (playerEntity.dir === 'left') { targetX -= 80; targetY = playerEntity.y + 10; }
                else if (playerEntity.dir === 'right') { targetX += 80; targetY = playerEntity.y + 10; }
                else if (playerEntity.dir === 'up') { targetY -= 80; }

                // Pastikan pelampung jatuh di air (atau arahkan otomatis ke laut jika menghadap pantai)
                if (!isWaterAt(targetX, targetY)) {
                    if (isWaterAt(playerEntity.x, playerEntity.y + 85)) {
                        targetX = playerEntity.x;
                        targetY = playerEntity.y + 85;
                        playerEntity.dir = 'down';
                    } else if (isWaterAt(playerEntity.x - 85, playerEntity.y)) {
                        targetX = playerEntity.x - 85;
                        targetY = playerEntity.y;
                        playerEntity.dir = 'left';
                    } else if (isWaterAt(playerEntity.x + 85, playerEntity.y)) {
                        targetX = playerEntity.x + 85;
                        targetY = playerEntity.y;
                        playerEntity.dir = 'right';
                    } else {
                        showToast('Dekati bibir pantai atau ujung dermaga kayu untuk memancing!', 'warning');
                        return;
                    }
                }

                const rod = ROD_CATALOG.find(r => r.id === gameState.player.equippedRodId) || ROD_CATALOG[0];
                fishingState.status = 'waiting';
                fishingState.bobberX = targetX;
                fishingState.bobberY = targetY;
                // Semakin tinggi level pancing, semakin cepat ikan menyambar
                const baseWait = 140 + Math.random() * 140;
                fishingState.waitTimer = Math.max(45, Math.floor(baseWait * (1 - rod.speedBonus)));
                AudioEngine.cast();
                updateFishingButtonUI();
                syncPlayerToCloud();
            }
            else if (fishingState.status === 'waiting') {
                // Ditarik terlalu cepat sebelum ikan menggigit
                fishingState.status = 'idle';
                showToast('Umpan ditarik terlalu cepat!', 'info');
                updateFishingButtonUI();
                syncPlayerToCloud();
            }
            else if (fishingState.status === 'bite' || fishingState.status === 'minigame') {
                if (fishingState.status === 'bite') {
                    // Mulai mini-game bar ketepatan waktu
                    startFishingMinigame();
                } else {
                    // Evaluasi ketepatan posisi jarum
                    evaluateMinigameCatch();
                }
            }
        }

        function startFishingMinigame() {
            fishingState.status = 'minigame';
            const fish = fishingState.selectedFish;
            const rod = ROD_CATALOG.find(r => r.id === gameState.player.equippedRodId) || ROD_CATALOG[0];
            const ease = rod.easeBonus || 0; // 0.0 (Bambu) -> 0.78 (Trisula Samudera)

            // Semakin bagus pancingan, semakin pelan jarum & semakin lebar zona hijau ikan susah!
            const baseSpeed = fish.tier === 'legendary' ? 2.85 : (fish.tier === 'rare' ? 2.4 : (fish.tier === 'uncommon' ? 2.05 : 1.7));
            const baseWidth = fish.tier === 'legendary' ? 18 : (fish.tier === 'rare' ? 23 : (fish.tier === 'uncommon' ? 28 : 34));

            fishingState.cursorPos = 0;
            fishingState.cursorDir = 1;
            fishingState.cursorSpeed = Math.max(1.15, baseSpeed * (1 - ease * 0.42));
            fishingState.targetWidth = Math.min(56, Math.round(baseWidth + ease * 24));
            fishingState.targetStart = 50 - fishingState.targetWidth / 2;

            const overlay = document.getElementById('fishing-minigame-overlay');
            const targetZone = document.getElementById('minigame-target-zone');
            const critZone = document.getElementById('minigame-crit-zone');
            targetZone.style.left = fishingState.targetStart + '%';
            targetZone.style.width = fishingState.targetWidth + '%';
            const critWidth = Math.max(8, Math.round(fishingState.targetWidth * 0.28));
            critZone.style.left = (50 - critWidth / 2) + '%';
            critZone.style.width = critWidth + '%';

            overlay.classList.remove('hidden');
            overlay.classList.add('flex');
            updateFishingButtonUI();
        }

        function evaluateMinigameCatch() {
            const overlay = document.getElementById('fishing-minigame-overlay');
            overlay.classList.add('hidden');
            overlay.classList.remove('flex');

            const pos = fishingState.cursorPos;
            const inGreen = pos >= (fishingState.targetStart - 2) && pos <= (fishingState.targetStart + fishingState.targetWidth + 2);
            const fish = fishingState.selectedFish;

            if (inGreen && fish) {
                gameState.player.inventory.push({
                    uid: Date.now() + '_' + Math.random().toString(36).substring(2, 6),
                    fishId: fish.id,
                    caughtAt: Date.now()
                });
                gameState.player.points += fish.points;

                if (fish.tier === 'legendary') {
                    AudioEngine.catchMythic();
                    showToast(`✨ LUAR BIASA! Dapat ${fish.name} [${fish.tierLabel}] (+${fish.points} Poin)!`, 'mythic');
                } else if (fish.tier === 'rare') {
                    AudioEngine.catchRare();
                    showToast(`🌟 MANTAP! Dapat ${fish.name} [${fish.tierLabel}] (+${fish.points} Poin)!`, 'rare');
                } else {
                    AudioEngine.catchNormal();
                    showToast(`🎣 Dapat ${fish.name} [${fish.tierLabel}] (+${fish.points} Poin)!`, 'success');
                }
                updateAllHUD();
                syncPlayerToCloud();
            } else {
                AudioEngine.fail();
                showToast('Yah! Ikannya lepas dari kail!', 'danger');
            }

            fishingState.status = 'idle';
            fishingState.selectedFish = null;
            updateFishingButtonUI();
        }

        function updateFishingButtonUI() {
            const btn = document.getElementById('btn-action-fish');
            const icon = document.getElementById('action-fish-icon');
            const label = document.getElementById('action-fish-label');
            if (!btn || !icon || !label) return;

            if (fishingState.status === 'idle') {
                btn.className = 'w-20 h-20 sm:w-24 sm:h-24 rounded-full bg-gradient-to-b from-sky-400 to-blue-600 border-4 border-slate-900 shadow-[0_6px_0_#0f172a] active:translate-y-1 flex flex-col items-center justify-center text-white';
                icon.textContent = '🎣';
                label.textContent = 'PANCING';
            } else if (fishingState.status === 'waiting') {
                btn.className = 'w-20 h-20 sm:w-24 sm:h-24 rounded-full bg-gradient-to-b from-slate-500 to-slate-700 border-4 border-slate-900 shadow-[0_6px_0_#0f172a] active:translate-y-1 flex flex-col items-center justify-center text-white';
                icon.textContent = '⏳';
                label.textContent = 'TUNGGU';
            } else if (fishingState.status === 'bite' || fishingState.status === 'minigame') {
                btn.className = 'w-20 h-20 sm:w-24 sm:h-24 rounded-full bg-gradient-to-b from-amber-400 to-rose-600 border-4 border-yellow-200 shadow-[0_6px_0_#0f172a] animate-pulse flex flex-col items-center justify-center text-white';
                icon.textContent = '❗';
                label.textContent = 'TARIK!';
            }
        }

        function drawPalmTree(ctx, x, y, tick, scale = 1.55, type = 'palm') {
            ctx.save();
            ctx.translate(x, y);
            ctx.scale(scale, scale);

            const sway = Math.sin(tick * 0.03 + x) * 2.5;
            // Bayangan pohon besar
            ctx.fillStyle = 'rgba(15, 23, 42, 0.32)';
            ctx.fillRect(-20, 2, 40, 8);

            if (type === 'bushy') {
                // Pohon Rimbun Gaya Pixel Art Senja
                ctx.fillStyle = '#3f2312';
                ctx.fillRect(-6, -38, 12, 42);
                ctx.fillStyle = '#5c3419';
                ctx.fillRect(-3, -38, 5, 42);

                ctx.fillStyle = '#14261c';
                ctx.fillRect(-28, -68, 56, 34);
                ctx.fillRect(-20, -82, 40, 18);

                ctx.fillStyle = '#263d26';
                ctx.fillRect(-24, -72, 48, 26);
                ctx.fillRect(-16, -86, 32, 14);

                ctx.fillStyle = '#556b2f';
                ctx.fillRect(-18, -76, 36, 10);
                ctx.fillStyle = '#eab308';
                ctx.fillRect(-12, -84, 24, 4);
            } else {
                // Batang Pohon Kelapa Beruas Besar
                for (let i = 0; i < 7; i++) {
                    ctx.fillStyle = i % 2 === 0 ? '#6b3410' : '#4a2208';
                    ctx.fillRect(-5 + (i * sway * 0.14), -(i * 11) - 11, 10, 11);
                }
                const topX = sway;
                const topY = -78;

                // Buah Kelapa
                ctx.fillStyle = '#365314';
                ctx.fillRect(topX - 6, topY + 2, 5, 5);
                ctx.fillRect(topX + 2, topY + 2, 5, 5);

                // Pelepah Daun Kelapa Besar Berlapis Pixel
                ctx.fillStyle = '#14261c';
                ctx.fillRect(topX - 34, topY - 4, 68, 8);
                ctx.fillRect(topX - 26, topY - 12, 52, 8);
                ctx.fillRect(topX - 30, topY + 2, 20, 9);
                ctx.fillRect(topX + 10, topY + 2, 20, 9);

                ctx.fillStyle = '#2d4a22';
                ctx.fillRect(topX - 30, topY - 6, 60, 6);
                ctx.fillRect(topX - 20, topY - 14, 40, 6);

                ctx.fillStyle = '#ca8a04';
                ctx.fillRect(topX - 22, topY - 12, 44, 3);
            }

            ctx.restore();
        }

        function showToast(msg, type = 'info') {
            const container = document.getElementById('toast-container');
            const el = document.createElement('div');
            let style = 'bg-slate-900/95 border-slate-400 text-white';
            if (type === 'success') style = 'bg-emerald-950/95 border-emerald-400 text-emerald-200';
            if (type === 'rare') style = 'bg-sky-950/95 border-sky-400 text-sky-200 shadow-[0_0_15px_#38bdf8]';
            if (type === 'mythic') style = 'bg-amber-950/95 border-yellow-300 text-yellow-200 shadow-[0_0_22px_#f59e0b]';
            if (type === 'danger' || type === 'warning') style = 'bg-rose-950/95 border-rose-400 text-rose-200';

            el.className = `px-4 py-2 rounded border-2 ${style} text-lg sm:text-xl text-center shadow-lg transition-opacity duration-300`;
            el.textContent = msg;
            container.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                setTimeout(() => el.remove(), 300);
            }, 2600);
        }

        // ======================================================================
        // H. RENDER DUNIA PIXEL KAMPUNG PANTAI & MULTIPLAYER
        // ======================================================================
        const gameCanvas = document.getElementById('game-canvas');
        const gameCtx = gameCanvas.getContext('2d');
        let globalTick = 0;

        function resizeCanvases() {
            gameCanvas.width = window.innerWidth;
            gameCanvas.height = window.innerHeight;
            const menuBg = document.getElementById('menu-bg-canvas');
            menuBg.width = window.innerWidth;
            menuBg.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvases);
        resizeCanvases();

        function drawVillageBuilding(ctx, b) {
            // Bayangan bangunan
            ctx.fillStyle = 'rgba(0,0,0,0.28)';
            ctx.fillRect(b.x + 8, b.y + 12, b.w, b.h);

            // Dinding Bangunan
            ctx.fillStyle = b.wallColor;
            ctx.fillRect(b.x, b.y + 50, b.w, b.h - 50);
            ctx.strokeStyle = '#1e293b';
            ctx.lineWidth = 3;
            ctx.strokeRect(b.x, b.y + 50, b.w, b.h - 50);

            // Atap Genteng Pixel
            ctx.fillStyle = b.roofColor;
            ctx.beginPath();
            ctx.moveTo(b.x - 14, b.y + 55);
            ctx.lineTo(b.x + 20, b.y);
            ctx.lineTo(b.x + b.w - 20, b.y);
            ctx.lineTo(b.x + b.w + 14, b.y + 55);
            ctx.closePath();
            ctx.fill();
            ctx.stroke();

            // Pintu Kayu
            const doorX = b.x + b.w / 2 - 18;
            ctx.fillStyle = '#78350f';
            ctx.fillRect(doorX, b.y + b.h - 52, 36, 52);
            ctx.strokeRect(doorX, b.y + b.h - 52, 36, 52);

            // Jendela
            ctx.fillStyle = '#38bdf8';
            ctx.fillRect(b.x + 26, b.y + 85, 34, 34);
            ctx.strokeRect(b.x + 26, b.y + 85, 34, 34);
            ctx.fillRect(b.x + b.w - 60, b.y + 85, 34, 34);
            ctx.strokeRect(b.x + b.w - 60, b.y + 85, 34, 34);

            // Papan Nama Bangunan
            ctx.fillStyle = '#0f172a';
            ctx.fillRect(b.x + b.w / 2 - 75, b.y + 42, 150, 22);
            ctx.fillStyle = '#fde047';
            ctx.font = '14px "VT323", monospace';
            ctx.textAlign = 'center';
            ctx.fillText(b.label, b.x + b.w / 2, b.y + 57);
        }

        function renderGameWorld() {
            globalTick++;
            const w = gameCanvas.width;
            const h = gameCanvas.height;

            // Update Pergerakan Pemain (Jika tidak sedang memancing)
            if (fishingState.status === 'idle') {
                let mx = 0;
                let my = 0;
                if (keysPressed['w'] || keysPressed['arrowup']) my -= 1;
                if (keysPressed['s'] || keysPressed['arrowdown']) my += 1;
                if (keysPressed['a'] || keysPressed['arrowleft']) mx -= 1;
                if (keysPressed['d'] || keysPressed['arrowright']) mx += 1;

                if (joystickInput.active) {
                    mx = joystickInput.dx;
                    my = joystickInput.dy;
                }

                const mag = Math.hypot(mx, my);
                if (mag > 0.1) {
                    const normX = mx / Math.max(1, mag);
                    const normY = my / Math.max(1, mag);
                    const nextX = playerEntity.x + normX * playerEntity.speed;
                    const nextY = playerEntity.y + normY * playerEntity.speed;

                    if (canWalkTo(nextX, playerEntity.y)) playerEntity.x = nextX;
                    if (canWalkTo(playerEntity.x, nextY)) playerEntity.y = nextY;

                    playerEntity.animFrame++;
                    if (Math.abs(normX) > Math.abs(normY)) {
                        playerEntity.dir = normX < 0 ? 'left' : 'right';
                    } else {
                        playerEntity.dir = normY < 0 ? 'up' : 'down';
                    }
                } else {
                    playerEntity.animFrame = 0;
                }
            } else {
                // Logika Timer Memancing & Mini-Game
                if (fishingState.status === 'waiting') {
                    fishingState.waitTimer--;
                    if (fishingState.waitTimer <= 0) {
                        fishingState.status = 'bite';
                        fishingState.biteTimer = 110; // ~1.8 detik untuk merespons
                        fishingState.selectedFish = rollRandomFish();
                        AudioEngine.bite();
                        updateFishingButtonUI();
                    }
                } else if (fishingState.status === 'bite') {
                    fishingState.biteTimer--;
                    if (fishingState.biteTimer <= 0) {
                        fishingState.status = 'idle';
                        fishingState.selectedFish = null;
                        AudioEngine.fail();
                        showToast('Terlambat menarik! Ikannya kabur!', 'danger');
                        updateFishingButtonUI();
                    }
                } else if (fishingState.status === 'minigame') {
                    fishingState.cursorPos += fishingState.cursorDir * fishingState.cursorSpeed;
                    if (fishingState.cursorPos >= 98) {
                        fishingState.cursorPos = 98;
                        fishingState.cursorDir = -1;
                    } else if (fishingState.cursorPos <= 0) {
                        fishingState.cursorPos = 0;
                        fishingState.cursorDir = 1;
                    }
                    document.getElementById('minigame-cursor').style.left = fishingState.cursorPos + '%';
                }
            }

            // Cek kedekatan pemain dengan NPC Juragan Darmo
            const distToMerchant = Math.hypot(playerEntity.x - WORLD.merchantNpc.x, playerEntity.y - WORLD.merchantNpc.y);
            const npcBtn = document.getElementById('btn-interact-npc');
            if (distToMerchant < 95) {
                npcBtn.classList.remove('hidden');
            } else {
                npcBtn.classList.add('hidden');
            }

            // Cek kedekatan pemain dengan Warga Kampung Nelayan
            let nearestVillager = null;
            let nearestDist = 95;
            for (const v of WORLD.villagers) {
                const d = Math.hypot(playerEntity.x - v.x, playerEntity.y - v.y);
                if (d < nearestDist) {
                    nearestDist = d;
                    nearestVillager = v;
                }
            }
            activeNearbyVillager = nearestVillager;
            const talkBtn = document.getElementById('btn-talk-villager');
            if (nearestVillager) {
                talkBtn.classList.remove('hidden');
                talkBtn.textContent = `💬 SAPA ${nearestVillager.name.split(' ')[0].toUpperCase()}`;
            } else {
                talkBtn.classList.add('hidden');
            }

            // Kamera Mengikuti Pemain secara Halus
            const camX = Math.max(0, Math.min(WORLD.width - w, playerEntity.x - w / 2));
            const camY = Math.max(0, Math.min(WORLD.height - h, playerEntity.y - h / 2));

            gameCtx.clearRect(0, 0, w, h);
            gameCtx.save();
            gameCtx.translate(-Math.round(camX), -Math.round(camY));

            // 1. Hamparan Rumput Kampung Bernuansa Senja Hangat (Seperti Gambar Referensi)
            gameCtx.fillStyle = '#4d5d2a'; // Hijau zaitun hangat senja
            gameCtx.fillRect(0, 0, WORLD.width, WORLD.beachLineY);

            // Tekstur Blok Pixel Rumput, Tanah Coklat & Semak Ungu-Biru Senja
            for (let gx = 20; gx < WORLD.width; gx += 96) {
                for (let gy = 30; gy < WORLD.beachLineY - 25; gy += 88) {
                    // Bercak rumput gelap & zaitun terang
                    gameCtx.fillStyle = '#3b4a1e';
                    gameCtx.fillRect(gx, gy, 24, 8);
                    gameCtx.fillRect(gx + 40, gy + 36, 20, 8);

                    gameCtx.fillStyle = '#6b7c32';
                    gameCtx.fillRect(gx + 16, gy + 16, 20, 6);

                    // Bercak tanah coklat hangat
                    if ((gx + gy) % 4 === 0) {
                        gameCtx.fillStyle = '#6b3e26';
                        gameCtx.fillRect(gx + 48, gy + 12, 28, 8);
                    }

                    // Bunga pixel putih & ungu senja seperti di gambar referensi
                    if ((gx + gy) % 3 === 0) {
                        gameCtx.fillStyle = '#fef9c3';
                        gameCtx.fillRect(gx + 18, gy + 24, 5, 5);
                        gameCtx.fillStyle = '#3b3355';
                        gameCtx.fillRect(gx + 64, gy + 54, 14, 6);
                    }
                }
            }

            // Jalan Setapak Kampung Berbatu Natural Menuju Dermaga
            gameCtx.fillStyle = '#d6c7b2';
            gameCtx.fillRect(440, 390, 70, 400);
            gameCtx.fillRect(440, 455, 840, 60);
            gameCtx.fillRect(1220, 455, 72, 335);
            gameCtx.fillStyle = '#9c8c74';
            for (let ry = 405; ry < 780; ry += 28) {
                gameCtx.fillRect(452, ry, 20, 10);
                gameCtx.fillRect(478, ry + 12, 18, 10);
                gameCtx.fillRect(1234, ry + 45, 20, 10);
            }

            // 2. Pasir Pantai Keemasan Senja & Kerang Laut
            gameCtx.fillStyle = '#d99b52';
            gameCtx.fillRect(0, WORLD.beachLineY, WORLD.width, WORLD.waterLineY - WORLD.beachLineY + 25);
            for (let sx = 30; sx < WORLD.width; sx += 85) {
                gameCtx.fillStyle = '#b87a35';
                gameCtx.fillRect(sx, WORLD.beachLineY + 35, 24, 6);
                gameCtx.fillRect(sx + 40, WORLD.beachLineY + 70, 20, 6);
                if (sx % 170 === 30) {
                    gameCtx.fillStyle = '#fde68a';
                    gameCtx.fillRect(sx + 20, WORLD.beachLineY + 52, 7, 7);
                }
            }

            // 3. Laut Biru Senja dengan Pantulan Cahaya Matahari Oranye-Emas (Sesuai Gambar!)
            gameCtx.fillStyle = '#3b4d7a'; // Biru senja keunguan di tepi pantai
            gameCtx.fillRect(0, WORLD.waterLineY, WORLD.width, 95);
            gameCtx.fillStyle = '#2d3b63';
            gameCtx.fillRect(0, WORLD.waterLineY + 95, WORLD.width, 195);
            gameCtx.fillStyle = '#1e294b';
            gameCtx.fillRect(0, WORLD.waterLineY + 290, WORLD.width, WORLD.height - WORLD.waterLineY - 290);

            // Pantulan Cahaya Senja Oranye & Kuning Keemasan di Permukaan Laut
            const waveShift = Math.sin(globalTick * 0.04) * 12;
            gameCtx.fillStyle = '#f59e0b';
            gameCtx.fillRect(0, WORLD.waterLineY + waveShift, WORLD.width, 10);
            gameCtx.fillStyle = '#fde68a';
            gameCtx.fillRect(0, WORLD.waterLineY + waveShift + 2, WORLD.width, 4);

            // Riak ombak senja (perpaduan oranye lembut & biru langit senja)
            for (let wx = 30; wx < WORLD.width; wx += 120) {
                const wy = WORLD.waterLineY + 60 + ((wx * 7) % 380);
                gameCtx.fillStyle = (wx % 240 === 30) ? 'rgba(251, 191, 36, 0.45)' : 'rgba(147, 197, 253, 0.35)';
                gameCtx.fillRect(wx + waveShift, wy, 56, 6);
                gameCtx.fillRect(wx + 16 - waveShift, wy + 12, 32, 4);
            }

            // Batu Karang Pesisir Natural (Lebih Besar)
            for (const rock of WORLD.rocks) {
                gameCtx.fillStyle = '#334155';
                gameCtx.fillRect(rock.x - rock.size * 1.2, rock.y - rock.size * 0.7, rock.size * 2.4, rock.size * 1.4);
                gameCtx.fillStyle = '#475569';
                gameCtx.fillRect(rock.x - rock.size * 0.9, rock.y - rock.size * 0.9, rock.size * 1.8, rock.size * 0.9);
                gameCtx.fillStyle = '#94a3b8';
                gameCtx.fillRect(rock.x - rock.size * 0.6, rock.y - rock.size * 0.9, rock.size * 0.8, 4);
            }

            // Perahu Nelayan Berlabuh Mengapung di Laut
            for (const boat of WORLD.boats) {
                const bobY = boat.y + Math.sin(globalTick * 0.04 + boat.x) * 4;
                gameCtx.fillStyle = boat.color;
                gameCtx.beginPath();
                gameCtx.moveTo(boat.x - 45, bobY);
                gameCtx.lineTo(boat.x + 45, bobY);
                gameCtx.lineTo(boat.x + 30, bobY + 20);
                gameCtx.lineTo(boat.x - 30, bobY + 20);
                gameCtx.closePath();
                gameCtx.fill();
                gameCtx.fillStyle = '#78350f';
                gameCtx.fillRect(boat.x - 2, bobY - 45, 4, 45);
                gameCtx.fillStyle = boat.sailColor;
                gameCtx.beginPath();
                gameCtx.moveTo(boat.x + 2, bobY - 42);
                gameCtx.lineTo(boat.x + 34, bobY - 12);
                gameCtx.lineTo(boat.x + 2, bobY - 8);
                gameCtx.closePath();
                gameCtx.fill();
            }

            // Kepiting Pantai Kecil Berjalan di Pasir
            for (const crab of WORLD.crabs) {
                crab.x += crab.dir * 0.45;
                if (Math.abs(crab.x % 200) < 2) crab.dir *= -1;
                gameCtx.fillStyle = '#ef4444';
                gameCtx.fillRect(crab.x - 6, crab.y - 4, 12, 8);
                gameCtx.fillRect(crab.x - 9, crab.y - 7, 3, 4);
                gameCtx.fillRect(crab.x + 6, crab.y - 7, 3, 4);
            }

            // 4. Dermaga Kayu
            for (const dock of WORLD.docks) {
                gameCtx.fillStyle = '#451a03';
                gameCtx.fillRect(dock.x + 8, dock.y + dock.h - 10, 12, 24);
                gameCtx.fillRect(dock.x + dock.w - 20, dock.y + dock.h - 10, 12, 24);

                for (let py = dock.y; py < dock.y + dock.h; py += 16) {
                    gameCtx.fillStyle = (py % 32 === 0) ? '#92400e' : '#b45309';
                    gameCtx.fillRect(dock.x, py, dock.w, 14);
                    gameCtx.fillStyle = '#451a03';
                    gameCtx.fillRect(dock.x, py + 14, dock.w, 2);
                }
            }

            // 5. Bangunan Kampung Pantai
            for (const b of WORLD.buildings) {
                drawVillageBuilding(gameCtx, b);
            }

            // 6. Pohon Kelapa Besar & Mercusuar Kampung di Ujung Timur
            for (const t of WORLD.trees) {
                drawPalmTree(gameCtx, t.x, t.y, globalTick, t.scale || 1.6, t.type || 'palm');
            }

            // Mercusuar Besar di Pojok Kanan Pantai
            const lhX = 1785;
            const lhY = 710;
            gameCtx.fillStyle = '#f8fafc';
            gameCtx.fillRect(lhX - 26, lhY - 145, 52, 145);
            gameCtx.fillStyle = '#b91c1c';
            gameCtx.fillRect(lhX - 26, lhY - 115, 52, 28);
            gameCtx.fillRect(lhX - 26, lhY - 55, 52, 28);
            gameCtx.fillStyle = '#fef08a';
            gameCtx.fillRect(lhX - 18, lhY - 170, 36, 25);
            gameCtx.fillStyle = '#1e293b';
            gameCtx.fillRect(lhX - 24, lhY - 182, 48, 12);

            // 7. NPC Kawi (Pengepul Ikan)
            drawPixelCharacter(gameCtx, WORLD.merchantNpc.x, WORLD.merchantNpc.y, 2.25, {
                gender: 'boy',
                shirtId: 'boy_vest',
                bottomId: 'boy_cargo',
                hairColor: '#713f12',
                hatId: 'straw'
            }, globalTick * 0.2, 'down', false);
            // Label Nama Kawi & Titel Pengepul Ikan di Bawah Namanya
            gameCtx.fillStyle = 'rgba(15, 23, 42, 0.88)';
            gameCtx.fillRect(WORLD.merchantNpc.x - 68, WORLD.merchantNpc.y - 84, 136, 36);
            gameCtx.strokeStyle = '#fbbf24';
            gameCtx.lineWidth = 2;
            gameCtx.strokeRect(WORLD.merchantNpc.x - 68, WORLD.merchantNpc.y - 84, 136, 36);
            gameCtx.fillStyle = '#fde047';
            gameCtx.font = 'bold 17px "VT323", monospace';
            gameCtx.textAlign = 'center';
            gameCtx.fillText('Kawi', WORLD.merchantNpc.x, WORLD.merchantNpc.y - 68);
            gameCtx.fillStyle = '#38bdf8';
            gameCtx.font = '14px "VT323", monospace';
            gameCtx.fillText('Pengepul Ikan', WORLD.merchantNpc.x, WORLD.merchantNpc.y - 53);

            // 7B. Render Warga Kampung Nelayan (Bergerak santai di sekitar posnya)
            for (const v of WORLD.villagers) {
                const wanderX = v.homeX + Math.sin(globalTick * 0.015 + v.homeY) * 18;
                v.x = wanderX;
                const vDir = Math.cos(globalTick * 0.015 + v.homeY) >= 0 ? 'right' : 'left';
                drawPixelCharacter(gameCtx, v.x, v.y, 2.05, v, globalTick * 0.35, vDir, false);

                gameCtx.fillStyle = 'rgba(15, 23, 42, 0.78)';
                gameCtx.fillRect(v.x - 65, v.y - 62, 130, 20);
                gameCtx.fillStyle = '#6ee7b7';
                gameCtx.font = '14px "VT323", monospace';
                gameCtx.textAlign = 'center';
                gameCtx.fillText(`${v.emoji} ${v.name}`, v.x, v.y - 47);
            }

            // 8. Pemain Lain yang Sedang Online (Multiplayer)
            remotePlayers.forEach((rp) => {
                drawPixelCharacter(gameCtx, rp.x || 700, rp.y || 650, 2.1, rp, globalTick * 0.5, rp.dir || 'down', rp.isFishing);
                gameCtx.fillStyle = 'rgba(15, 23, 42, 0.78)';
                gameCtx.fillRect((rp.x || 700) - 55, (rp.y || 650) - 62, 110, 20);
                gameCtx.fillStyle = '#38bdf8';
                gameCtx.font = '14px "VT323", monospace';
                gameCtx.textAlign = 'center';
                gameCtx.fillText(rp.name || 'Nelayan', rp.x || 700, (rp.y || 650) - 47);
            });

            // 9. Karakter Pemain Utama
            drawPixelCharacter(
                gameCtx,
                playerEntity.x,
                playerEntity.y,
                2.1,
                gameState.player,
                playerEntity.animFrame,
                playerEntity.dir,
                fishingState.status !== 'idle'
            );

            // Nama Pemain Utama di Atas Kepala
            gameCtx.fillStyle = 'rgba(15, 23, 42, 0.85)';
            gameCtx.fillRect(playerEntity.x - 60, playerEntity.y - 64, 120, 20);
            gameCtx.fillStyle = '#ffffff';
            gameCtx.font = '15px "VT323", monospace';
            gameCtx.textAlign = 'center';
            gameCtx.fillText(gameState.player.name, playerEntity.x, playerEntity.y - 49);

            // 10. Garis Pancing & Pelampung Saat Memancing
            if (fishingState.status !== 'idle') {
                const rodTipX = playerEntity.x + (playerEntity.dir === 'left' ? -24 : 24);
                const rodTipY = playerEntity.y - 26;
                const bobY = fishingState.bobberY + Math.sin(globalTick * 0.15) * 3;

                // Joran di tangan pemain
                const equippedRod = ROD_CATALOG.find(r => r.id === gameState.player.equippedRodId) || ROD_CATALOG[0];
                gameCtx.strokeStyle = equippedRod.color;
                gameCtx.lineWidth = 4;
                gameCtx.beginPath();
                gameCtx.moveTo(playerEntity.x + 8, playerEntity.y - 6);
                gameCtx.lineTo(rodTipX, rodTipY);
                gameCtx.stroke();

                // Senar pancing ke air
                gameCtx.strokeStyle = '#f8fafc';
                gameCtx.lineWidth = 1.5;
                gameCtx.beginPath();
                gameCtx.moveTo(rodTipX, rodTipY);
                gameCtx.lineTo(fishingState.bobberX, bobY);
                gameCtx.stroke();

                // Pelampung Merah-Putih
                gameCtx.fillStyle = '#ef4444';
                gameCtx.fillRect(fishingState.bobberX - 5, bobY - 5, 10, 5);
                gameCtx.fillStyle = '#ffffff';
                gameCtx.fillRect(fishingState.bobberX - 5, bobY, 10, 5);

                // Tanda Seru "!" Saat Ikan Menggigit
                if (fishingState.status === 'bite' || fishingState.status === 'minigame') {
                    gameCtx.fillStyle = '#fde047';
                    gameCtx.font = 'bold 28px "Press Start 2P", monospace';
                    gameCtx.textAlign = 'center';
                    gameCtx.fillText('!', fishingState.bobberX, bobY - 16 + Math.sin(globalTick * 0.4) * 4);
                }
            }

            gameCtx.restore();
            requestAnimationFrame(renderGameWorld);
        }

        // Animasi Latar Menu Utama Ala Panorama Senja Pixel Art (Seperti Gambar Referensi)
        function renderMenuPanorama() {
            const bgCanvas = document.getElementById('menu-bg-canvas');
            if (!document.getElementById('main-menu-screen').classList.contains('hidden')) {
                const ctx = bgCanvas.getContext('2d');
                const w = bgCanvas.width;
                const h = bgCanvas.height;
                const t = Date.now() * 0.001;

                // Gradasi Langit Senja Bertingkat (Biru Malam Atas -> Ungu Senja -> Oranye Emas)
                const skyBands = [
                    { y: 0, h: h * 0.22, color: '#3b4d7a' },
                    { y: h * 0.22, h: h * 0.16, color: '#5b6891' },
                    { y: h * 0.38, h: h * 0.12, color: '#b47b68' },
                    { y: h * 0.50, h: h * 0.10, color: '#e59866' },
                    { y: h * 0.60, h: h * 0.08, color: '#f8c471' }
                ];
                skyBands.forEach(b => {
                    ctx.fillStyle = b.color;
                    ctx.fillRect(0, b.y, w, b.h + 2);
                });

                // Bintang-bintang Kecil di Langit Atas (Seperti di Gambar)
                ctx.fillStyle = '#fef9c3';
                const stars = [[0.2, 0.12], [0.42, 0.08], [0.52, 0.13], [0.55, 0.13], [0.65, 0.06], [0.71, 0.17], [0.11, 0.26], [0.74, 0.26]];
                stars.forEach(([sx, sy]) => {
                    ctx.fillRect(w * sx, h * sy, 4, 4);
                });

                // Matahari Besar Terbenam di Cakrawala
                const sunX = w * 0.5;
                const sunY = h * 0.64;
                ctx.fillStyle = '#fef9c3';
                ctx.beginPath();
                ctx.arc(sunX, sunY, Math.min(w, h) * 0.09, Math.PI, 0);
                ctx.fill();

                // Awan Pixel Jingga Keemasan Bergerak
                const cloudShift = (t * 14) % (w + 260) - 130;
                ctx.fillStyle = '#d98a5b';
                ctx.fillRect(cloudShift, h * 0.28, 160, 24);
                ctx.fillRect(cloudShift + 30, h * 0.25, 110, 18);
                ctx.fillStyle = '#f5cba7';
                ctx.fillRect(cloudShift + 20, h * 0.30, 120, 10);

                const cloud2X = w - ((t * 10) % (w + 300));
                ctx.fillStyle = '#d98a5b';
                ctx.fillRect(cloud2X, h * 0.35, 210, 28);
                ctx.fillRect(cloud2X + 40, h * 0.31, 140, 22);

                // Siluet Bukit Biru Keunguan di Cakrawala
                ctx.fillStyle = '#485680';
                ctx.fillRect(0, h * 0.62, w, h * 0.05);
                ctx.fillRect(w * 0.35, h * 0.60, w * 0.3, h * 0.04);

                // Laut & Pantulan Cahaya Matahari di Air
                ctx.fillStyle = '#526594';
                ctx.fillRect(0, h * 0.65, w, h * 0.14);
                for (let ry = 0; ry < 7; ry++) {
                    const barY = h * 0.66 + ry * 12;
                    const barW = (90 - ry * 8) + Math.sin(t * 3 + ry) * 14;
                    ctx.fillStyle = ry % 2 === 0 ? '#f8c471' : '#e59866';
                    ctx.fillRect(sunX - barW / 2, barY, barW, 7);
                }

                // Hamparan Padang Rumput Zaitun & Bunga Senja di Bawah (Seperti Gambar)
                ctx.fillStyle = '#4d5d2a';
                ctx.fillRect(0, h * 0.77, w, h * 0.23);
                ctx.fillStyle = '#35421b';
                ctx.fillRect(0, h * 0.86, w, h * 0.14);
                ctx.fillStyle = '#6e3b23';
                ctx.fillRect(w * 0.25, h * 0.81, w * 0.45, 12);

                // Pepohonan Rimbun Besar di Kiri & Kanan Panorama
                drawPalmTree(ctx, w * 0.11, h * 0.77, t * 20, 1.85, 'bushy');
                drawPalmTree(ctx, w * 0.89, h * 0.77, t * 20, 1.95, 'bushy');
                drawPalmTree(ctx, w * 0.26, h * 0.79, t * 20, 1.45, 'palm');

                // Dermaga Kayu & Karakter Berdiri di Menu
                ctx.fillStyle = '#4a2208';
                ctx.fillRect(w * 0.14, h * 0.73, 175, 22);
                drawPixelCharacter(ctx, w * 0.22, h * 0.70, 2.4, gameState.player, t * 8, 'right', true);
            }
            requestAnimationFrame(renderMenuPanorama);
        }

        // ======================================================================
        // I. KONTROL UI MODAL (KOSTUMISASI, TAS VISUAL, PENGEPUL, TOKO, SKOR)
        // ======================================================================
        function updateAllHUD() {
            const p = gameState.player;
            const rod = ROD_CATALOG.find(r => r.id === p.equippedRodId) || ROD_CATALOG[0];

            // Menu Utama
            document.getElementById('menu-char-name').textContent = p.name;
            document.getElementById('menu-char-coins').textContent = p.coins;
            document.getElementById('menu-char-points').textContent = p.points;
            document.getElementById('menu-char-gender-badge').textContent = p.gender === 'girl' ? 'Cewek' : 'Cowok';

            const menuPreview = document.getElementById('menu-char-preview');
            const mCtx = menuPreview.getContext('2d');
            mCtx.clearRect(0, 0, 48, 48);
            drawPixelCharacter(mCtx, 24, 30, 1.35, p, 0, 'down', false);

            // HUD Game
            document.getElementById('hud-player-name').textContent = p.name;
            document.getElementById('hud-coins').textContent = p.coins;
            document.getElementById('hud-points').textContent = p.points;
            document.getElementById('hud-rod-name').textContent = rod.name;
            document.getElementById('hud-bag-count').textContent = p.inventory.length;

            const hudAvatar = document.getElementById('hud-char-avatar');
            const hCtx = hudAvatar.getContext('2d');
            hCtx.clearRect(0, 0, 40, 40);
            drawPixelCharacter(hCtx, 20, 26, 1.15, p, 0, 'down', false);
        }

        // --- 1. Logika Kostumisasi Karakter ---
        let tempCustomize = { ...gameState.player };

        function openCustomizeModal() {
            tempCustomize = { ...gameState.player };
            document.getElementById('input-player-name').value = tempCustomize.name;
            renderCustomizeOptions();
            document.getElementById('customize-modal').classList.remove('hidden');
            document.getElementById('customize-modal').classList.add('flex');
        }

        function renderCustomizeOptions() {
            const isGirl = tempCustomize.gender === 'girl';
            const btnBoy = document.getElementById('btn-gender-boy');
            const btnGirl = document.getElementById('btn-gender-girl');

            btnBoy.className = !isGirl
                ? 'py-2 rounded border-2 font-pixel-title text-xs bg-sky-700 border-sky-300 text-white'
                : 'py-2 rounded border-2 font-pixel-title text-xs bg-slate-800 border-slate-600 text-slate-300';
            btnGirl.className = isGirl
                ? 'py-2 rounded border-2 font-pixel-title text-xs bg-pink-700 border-pink-300 text-white'
                : 'py-2 rounded border-2 font-pixel-title text-xs bg-slate-800 border-slate-600 text-slate-300';

            document.getElementById('label-shirt-gender').textContent = isGirl ? 'Cewek' : 'Cowok';
            document.getElementById('label-bottom-gender').textContent = isGirl ? 'Rok / Celana Cewek' : 'Celana Cowok';

            // Render Pilihan Baju
            const shirtGrid = document.getElementById('shirt-options-grid');
            shirtGrid.innerHTML = '';
            const shirts = SHIRT_OPTIONS[tempCustomize.gender];
            if (!shirts.some(s => s.id === tempCustomize.shirtId)) {
                tempCustomize.shirtId = shirts[0].id;
            }
            shirts.forEach(s => {
                const active = tempCustomize.shirtId === s.id;
                const btn = document.createElement('button');
                btn.className = `p-2 rounded border-2 text-left flex items-center gap-2 ${active ? 'bg-slate-700 border-amber-400 text-white' : 'bg-slate-900 border-slate-700 text-slate-300'}`;
                btn.innerHTML = `<span class="w-4 h-4 rounded-xs shrink-0 border border-black" style="background:${s.primary}"></span><span class="truncate text-base">${s.name}</span>`;
                btn.onclick = () => { tempCustomize.shirtId = s.id; renderCustomizeOptions(); };
                shirtGrid.appendChild(btn);
            });

            // Render Pilihan Bawahan (Celana / Rok)
            const bottomGrid = document.getElementById('bottom-options-grid');
            bottomGrid.innerHTML = '';
            const bottoms = BOTTOM_OPTIONS[tempCustomize.gender];
            if (!bottoms.some(b => b.id === tempCustomize.bottomId)) {
                tempCustomize.bottomId = bottoms[0].id;
            }
            bottoms.forEach(b => {
                const active = tempCustomize.bottomId === b.id;
                const btn = document.createElement('button');
                btn.className = `p-2 rounded border-2 text-left flex items-center gap-2 ${active ? 'bg-slate-700 border-amber-400 text-white' : 'bg-slate-900 border-slate-700 text-slate-300'}`;
                btn.innerHTML = `<span class="w-4 h-4 rounded-xs shrink-0 border border-black" style="background:${b.color}"></span><span class="truncate text-base">${b.name}</span>`;
                btn.onclick = () => { tempCustomize.bottomId = b.id; renderCustomizeOptions(); };
                bottomGrid.appendChild(btn);
            });

            // Render Warna Rambut
            const hairGrid = document.getElementById('hair-color-grid');
            hairGrid.innerHTML = '';
            HAIR_COLORS.forEach(h => {
                const active = tempCustomize.hairColor === h.hex;
                const btn = document.createElement('button');
                btn.className = `px-3 py-1.5 rounded border-2 flex items-center gap-2 ${active ? 'bg-slate-700 border-amber-400 text-white' : 'bg-slate-900 border-slate-700 text-slate-300'}`;
                btn.innerHTML = `<span class="w-4 h-4 rounded-full border border-white/40" style="background:${h.hex}"></span><span>${h.name}</span>`;
                btn.onclick = () => { tempCustomize.hairColor = h.hex; renderCustomizeOptions(); };
                hairGrid.appendChild(btn);
            });

            // Render Topi
            const hatGrid = document.getElementById('hat-options-grid');
            hatGrid.innerHTML = '';
            HAT_OPTIONS.forEach(hat => {
                const active = tempCustomize.hatId === hat.id;
                const btn = document.createElement('button');
                btn.className = `p-2 rounded border-2 text-center ${active ? 'bg-slate-700 border-amber-400 text-white' : 'bg-slate-900 border-slate-700 text-slate-300'}`;
                btn.textContent = hat.name;
                btn.onclick = () => { tempCustomize.hatId = hat.id; renderCustomizeOptions(); };
                hatGrid.appendChild(btn);
            });

            // Gambar Pratinjau Karakter Besar
            const prevCanvas = document.getElementById('customize-preview-canvas');
            const pCtx = prevCanvas.getContext('2d');
            pCtx.clearRect(0, 0, 96, 96);
            drawPixelCharacter(pCtx, 48, 60, 2.7, tempCustomize, 0, 'down', false);
        }

        // --- 2. Logika Tas Ikan & Alat Pancing Visual (Dengan Gambar & Aura) ---
        let bagAnimTimer = null;

        function openBagModal() {
            document.getElementById('bag-modal').classList.remove('hidden');
            document.getElementById('bag-modal').classList.add('flex');
            renderBagContents();
        }

        function renderBagContents() {
            const inv = gameState.player.inventory;
            document.getElementById('bag-fish-total').textContent = inv.length;
            document.getElementById('bag-rod-total').textContent = gameState.player.ownedRods.length;

            const fishGrid = document.getElementById('bag-fish-grid');
            fishGrid.innerHTML = '';
            let totalPrice = 0;

            if (inv.length === 0) {
                fishGrid.innerHTML = `<div class="col-span-full text-center text-slate-400 text-xl py-10">Tas masih kosong. Ayo memancing di dermaga!</div>`;
            } else {
                inv.forEach((item) => {
                    const fish = FISH_CATALOG.find(f => f.id === item.fishId) || FISH_CATALOG[0];
                    totalPrice += fish.price;

                    const auraClass = `aura-${fish.tier}`;
                    let tierBadgeColor = 'bg-slate-700 text-slate-200';
                    if (fish.tier === 'very-common') tierBadgeColor = 'bg-slate-700 text-slate-200 border border-slate-500';
                    if (fish.tier === 'common') tierBadgeColor = 'bg-teal-900 text-teal-200 border border-teal-500';
                    if (fish.tier === 'uncommon') tierBadgeColor = 'bg-emerald-900 text-emerald-300 border border-emerald-500';
                    if (fish.tier === 'rare') tierBadgeColor = 'bg-sky-900 text-sky-300 border border-sky-400';
                    if (fish.tier === 'legendary') tierBadgeColor = 'bg-rose-950 text-yellow-300 border border-yellow-400';

                    const card = document.createElement('div');
                    card.className = `pixel-card p-3 flex flex-col items-center text-center ${auraClass}`;
                    card.innerHTML = `
                        <span class="px-2 py-0.5 rounded text-sm mb-1 ${tierBadgeColor}">${fish.tierLabel}</span>
                        <canvas width="72" height="72" class="w-16 h-16 my-1 fish-bag-canvas" data-fish-id="${fish.id}"></canvas>
                        <div class="font-bold text-xl text-white leading-tight">${fish.name}</div>
                        <div class="text-amber-400 text-lg">💰 ${fish.price} Koin</div>
                    `;
                    fishGrid.appendChild(card);
                });
            }

            document.getElementById('bag-total-value').textContent = `${totalPrice} Koin`;

            // Render Alat Pancing yang Dimiliki
            const rodsGrid = document.getElementById('bag-rods-grid');
            rodsGrid.innerHTML = '';
            gameState.player.ownedRods.forEach((rodId) => {
                const rod = ROD_CATALOG.find(r => r.id === rodId);
                if (!rod) return;
                const isEquipped = gameState.player.equippedRodId === rod.id;

                const card = document.createElement('div');
                card.className = `pixel-card p-3 flex items-center gap-3 ${isEquipped ? 'border-emerald-400 bg-slate-800' : ''}`;
                card.innerHTML = `
                    <canvas width="64" height="64" class="w-16 h-16 bg-slate-900 border border-slate-600 rounded shrink-0 rod-bag-canvas" data-rod-id="${rod.id}"></canvas>
                    <div class="flex-1">
                        <div class="font-bold text-xl text-white">${rod.name}</div>
                        <div class="text-sm text-sky-300">Cepat: +${Math.round(rod.speedBonus * 100)}% &bull; Hoki: +${Math.round(rod.luckBonus * 100)}%</div>
                        <button class="mt-1.5 px-3 py-1 rounded text-sm font-pixel-title ${isEquipped ? 'bg-emerald-700 text-white' : 'bg-amber-600 hover:bg-amber-500 text-black'}">
                            ${isEquipped ? 'DIPAKAI' : 'PAKAI JORAN'}
                        </button>
                    </div>
                `;
                card.querySelector('button').onclick = () => {
                    gameState.player.equippedRodId = rod.id;
                    updateAllHUD();
                    renderBagContents();
                    syncPlayerToCloud();
                };
                rodsGrid.appendChild(card);
            });

            // Gambar sprite ikan & joran di dalam canvas tas
            document.querySelectorAll('.fish-bag-canvas').forEach(c => {
                const f = FISH_CATALOG.find(item => item.id === c.dataset.fishId);
                if (f) drawFishSpriteToCanvas(c, f, Date.now());
            });
            document.querySelectorAll('.rod-bag-canvas').forEach(c => {
                const r = ROD_CATALOG.find(item => item.id === c.dataset.rodId);
                if (r) drawRodSpriteToCanvas(c, r);
            });
        }

        // --- 3. Logika NPC Juragan Darmo (Menerima Semua Ikan dengan Harga Berbeda) ---
        function openMerchantModal() {
            document.getElementById('merchant-modal').classList.remove('hidden');
            document.getElementById('merchant-modal').classList.add('flex');
            renderMerchantList();
        }

        function renderMerchantList() {
            const list = document.getElementById('merchant-fish-list');
            list.innerHTML = '';
            const inv = gameState.player.inventory;
            let totalSell = 0;

            if (inv.length === 0) {
                list.innerHTML = `<div class="col-span-full text-center text-slate-400 text-xl py-8">Kamu belum membawa ikan di tas. Tangkap ikan dulu di laut!</div>`;
            } else {
                inv.forEach((item, index) => {
                    const fish = FISH_CATALOG.find(f => f.id === item.fishId) || FISH_CATALOG[0];
                    totalSell += fish.price;

                    const row = document.createElement('div');
                    row.className = `pixel-card p-2.5 flex items-center justify-between gap-2 aura-${fish.tier}`;
                    row.innerHTML = `
                        <div class="flex items-center gap-2.5">
                            <canvas width="52" height="52" class="w-12 h-12 shrink-0 merchant-fish-canvas" data-fish-id="${fish.id}"></canvas>
                            <div>
                                <div class="text-white font-bold text-lg leading-tight">${fish.name}</div>
                                <div class="text-sm text-slate-300">${fish.tierLabel} &bull; <span class="text-amber-400">${fish.price} Koin</span></div>
                            </div>
                        </div>
                        <button class="px-3 py-1.5 bg-amber-500 hover:bg-amber-400 text-slate-950 font-pixel-title text-[10px] rounded">
                            JUAL
                        </button>
                    `;
                    row.querySelector('button').onclick = () => {
                        gameState.player.inventory.splice(index, 1);
                        gameState.player.coins += fish.price;
                        AudioEngine.coin();
                        showToast(`Menjual ${fish.name} seharga +${fish.price} Koin!`, 'success');
                        updateAllHUD();
                        renderMerchantList();
                        syncPlayerToCloud();
                    };
                    list.appendChild(row);
                });
            }

            document.getElementById('merchant-sell-all-total').textContent = `${totalSell} Koin`;
            document.getElementById('btn-sell-all-fish').disabled = inv.length === 0;

            document.querySelectorAll('.merchant-fish-canvas').forEach(c => {
                const f = FISH_CATALOG.find(item => item.id === c.dataset.fishId);
                if (f) drawFishSpriteToCanvas(c, f, Date.now());
            });
        }

        // --- 4. Logika Toko Alat Pancing (Dengan Gambar Joran) ---
        function openShopModal() {
            document.getElementById('shop-modal').classList.remove('hidden');
            document.getElementById('shop-modal').classList.add('flex');
            renderShopRods();
        }

        function renderShopRods() {
            const list = document.getElementById('shop-rods-list');
            list.innerHTML = '';

            ROD_CATALOG.forEach(rod => {
                const owned = gameState.player.ownedRods.includes(rod.id);
                const equipped = gameState.player.equippedRodId === rod.id;
                const canAfford = gameState.player.coins >= rod.price;

                const card = document.createElement('div');
                card.className = `pixel-card p-3.5 flex flex-col justify-between gap-2 ${equipped ? 'border-emerald-400' : ''}`;
                card.innerHTML = `
                    <div class="flex items-center gap-3">
                        <canvas width="64" height="64" class="w-16 h-16 bg-slate-900 border-2 border-slate-700 rounded shrink-0 shop-rod-canvas" data-rod-id="${rod.id}"></canvas>
                        <div>
                            <div class="font-bold text-xl text-white">${rod.name}</div>
                            <div class="text-sm text-emerald-300">Kecepatan & Kendali Tarik: +${Math.round(rod.easeBonus * 100)}%</div>
                            <div class="text-sm text-amber-300">Peluang Iwak Langka: +${Math.round(rod.luckBonus * 100)}%</div>
                        </div>
                    </div>
                    <p class="text-slate-300 text-base leading-snug">${rod.desc}</p>
                    <div class="flex items-center justify-between pt-2 border-t border-slate-700">
                        <span class="text-amber-400 text-lg font-bold">${rod.price === 0 ? 'GRATIS' : '💰 ' + rod.price + ' Koin'}</span>
                        <button class="px-3.5 py-1.5 rounded font-pixel-title text-[10px] ${
                            equipped ? 'bg-emerald-700 text-white' :
                            owned ? 'bg-sky-600 text-white' :
                            canAfford ? 'bg-amber-500 text-slate-950' : 'bg-slate-700 text-slate-400 opacity-60'
                        }">
                            ${equipped ? 'DIPAKAI' : owned ? 'PAKAI' : 'BELI'}
                        </button>
                    </div>
                `;
                card.querySelector('button').onclick = () => {
                    if (owned) {
                        gameState.player.equippedRodId = rod.id;
                        updateAllHUD();
                        renderShopRods();
                        syncPlayerToCloud();
                    } else if (canAfford) {
                        gameState.player.coins -= rod.price;
                        gameState.player.ownedRods.push(rod.id);
                        gameState.player.equippedRodId = rod.id;
                        AudioEngine.coin();
                        showToast(`Berhasil membeli ${rod.name}!`, 'success');
                        updateAllHUD();
                        renderShopRods();
                        syncPlayerToCloud();
                    } else {
                        AudioEngine.fail();
                        showToast('Koin belum cukup! Jual ikan tangkapanmu ke Kawi (Pengepul Ikan).', 'warning');
                    }
                };
                list.appendChild(card);
            });

            document.querySelectorAll('.shop-rod-canvas').forEach(c => {
                const r = ROD_CATALOG.find(item => item.id === c.dataset.rodId);
                if (r) drawRodSpriteToCanvas(c, r);
            });
        }

        // --- 5. Logika Papan Peringkat Pemain (Semua Pemain yang Pernah Masuk Game) ---
        function openLeaderboardModal() {
            document.getElementById('leaderboard-modal').classList.remove('hidden');
            document.getElementById('leaderboard-modal').classList.add('flex');
            renderLeaderboardModal();
        }

        function renderLeaderboardModal() {
            const list = document.getElementById('leaderboard-list');
            list.innerHTML = '';

            // Gabungkan data cloud dengan data pemain saat ini jika belum tersinkron
            let entries = [...globalLeaderboardData];
            if (currentUserId && !entries.some(e => e.id === currentUserId)) {
                entries.push({
                    id: currentUserId,
                    name: gameState.player.name,
                    gender: gameState.player.gender,
                    points: gameState.player.points,
                    coins: gameState.player.coins,
                    lastSeen: Date.now()
                });
            }
            entries.sort((a, b) => (b.points || 0) - (a.points || 0));

            if (entries.length === 0) {
                list.innerHTML = `<div class="text-center text-slate-400 text-xl py-8">Belum ada data pemain tercatat.</div>`;
                return;
            }

            const now = Date.now();
            entries.forEach((p, idx) => {
                const isMe = p.id === currentUserId;
                const isOnline = p.lastSeen && (now - p.lastSeen) < 25000;
                const rankIcon = idx === 0 ? '👑 #1' : idx === 1 ? '🥈 #2' : idx === 2 ? '🥉 #3' : `#${idx + 1}`;

                const row = document.createElement('div');
                row.className = `pixel-card p-3 flex items-center justify-between ${isMe ? 'border-amber-400 bg-slate-800/95' : ''}`;
                row.innerHTML = `
                    <div class="flex items-center gap-3">
                        <span class="font-pixel-title text-xs sm:text-sm ${idx === 0 ? 'text-amber-400' : 'text-slate-300'} w-14">${rankIcon}</span>
                        <div>
                            <div class="flex items-center gap-2">
                                <span class="text-xl font-bold text-white">${p.name || 'Nelayan'}</span>
                                ${isMe ? '<span class="text-xs bg-amber-500 text-black px-1.5 rounded font-bold">KAMU</span>' : ''}
                                ${isOnline ? '<span class="w-2.5 h-2.5 rounded-full bg-emerald-400" title="Sedang Online"></span>' : ''}
                            </div>
                            <div class="text-sm text-slate-400">${p.gender === 'girl' ? 'Nelayan Cewek' : 'Nelayan Cowok'} &bull; 💰 ${p.coins || 0} Koin</div>
                        </div>
                    </div>
                    <div class="text-right">
                        <div class="font-pixel-title text-xs sm:text-sm text-sky-300">${p.points || 0} PTS</div>
                    </div>
                `;
                list.appendChild(row);
            });
        }

        // ======================================================================
        // J. EVENT LISTENER TOMBOL MENU & NAVIGASI
        // ======================================================================
        document.getElementById('btn-start-game').onclick = () => {
            AudioEngine.init();
            AudioEngine.coin();
            document.getElementById('main-menu-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('hidden');
            updateAllHUD();
            syncPlayerToCloud();
        };

        document.getElementById('btn-hud-menu').onclick = () => {
            document.getElementById('game-screen').classList.add('hidden');
            document.getElementById('main-menu-screen').classList.remove('hidden');
            updateAllHUD();
        };

        // Kostum Karakter
        document.getElementById('btn-open-customize').onclick = openCustomizeModal;
        document.getElementById('btn-close-customize').onclick = () => {
            document.getElementById('customize-modal').classList.add('hidden');
            document.getElementById('customize-modal').classList.remove('flex');
        };
        document.getElementById('btn-gender-boy').onclick = () => {
            tempCustomize.gender = 'boy';
            renderCustomizeOptions();
        };
        document.getElementById('btn-gender-girl').onclick = () => {
            tempCustomize.gender = 'girl';
            renderCustomizeOptions();
        };
        document.getElementById('btn-save-customize').onclick = () => {
            const rawName = document.getElementById('input-player-name').value.trim();
            tempCustomize.name = rawName || 'Nelayan Pantai';
            gameState.player = { ...gameState.player, ...tempCustomize };
            document.getElementById('customize-modal').classList.add('hidden');
            document.getElementById('customize-modal').classList.remove('flex');
            updateAllHUD();
            syncPlayerToCloud();
            AudioEngine.coin();
        };

        // Tas Ikan & Peralatan
        document.getElementById('btn-hud-bag').onclick = openBagModal;
        document.getElementById('btn-close-bag').onclick = () => {
            document.getElementById('bag-modal').classList.add('hidden');
            document.getElementById('bag-modal').classList.remove('flex');
        };
        document.getElementById('tab-bag-fish').onclick = () => {
            document.getElementById('tab-bag-fish').className = 'px-4 py-1.5 rounded font-pixel-title text-xs bg-sky-700 border-2 border-sky-300 text-white';
            document.getElementById('tab-bag-rods').className = 'px-4 py-1.5 rounded font-pixel-title text-xs bg-slate-800 border-2 border-slate-600 text-slate-300';
            document.getElementById('bag-fish-grid').classList.remove('hidden');
            document.getElementById('bag-rods-grid').classList.add('hidden');
        };
        document.getElementById('tab-bag-rods').onclick = () => {
            document.getElementById('tab-bag-rods').className = 'px-4 py-1.5 rounded font-pixel-title text-xs bg-sky-700 border-2 border-sky-300 text-white';
            document.getElementById('tab-bag-fish').className = 'px-4 py-1.5 rounded font-pixel-title text-xs bg-slate-800 border-2 border-slate-600 text-slate-300';
            document.getElementById('bag-rods-grid').classList.remove('hidden');
            document.getElementById('bag-fish-grid').classList.add('hidden');
        };

        // NPC Pengepul Ikan (Menerima Semua Ikan)
        document.getElementById('btn-interact-npc').onclick = openMerchantModal;
        document.getElementById('btn-close-merchant').onclick = () => {
            document.getElementById('merchant-modal').classList.add('hidden');
            document.getElementById('merchant-modal').classList.remove('flex');
        };
        document.getElementById('btn-sell-all-fish').onclick = () => {
            const inv = gameState.player.inventory;
            if (inv.length === 0) return;
            let totalEarned = 0;
            inv.forEach(item => {
                const f = FISH_CATALOG.find(fish => fish.id === item.fishId);
                if (f) totalEarned += f.price;
            });
            gameState.player.inventory = [];
            gameState.player.coins += totalEarned;
            AudioEngine.coin();
            showToast(`Semua iwak terjual! Dapat +${totalEarned} Koin!`, 'success');
            updateAllHUD();
            renderMerchantList();
            syncPlayerToCloud();
        };

        // NPC Warga Kampung (Menyapa & Memberi Semangat)
        let activeNearbyVillager = null;
        let currentTalkingVillager = null;
        let currentQuoteIndex = 0;

        function openVillagerDialog(villager) {
            if (!villager) return;
            currentTalkingVillager = villager;
            currentQuoteIndex = Math.floor(Math.random() * villager.quotes.length);
            AudioEngine.talk();
            document.getElementById('villager-avatar-emoji').textContent = villager.emoji;
            document.getElementById('villager-dialog-name').textContent = villager.name;
            document.getElementById('villager-dialog-role').textContent = villager.role;
            document.getElementById('villager-dialog-text').textContent = `"${villager.quotes[currentQuoteIndex]}"`;
            document.getElementById('villager-dialog-modal').classList.remove('hidden');
            document.getElementById('villager-dialog-modal').classList.add('flex');
        }

        document.getElementById('btn-talk-villager').onclick = () => {
            openVillagerDialog(activeNearbyVillager);
        };
        document.getElementById('btn-next-villager-quote').onclick = () => {
            if (!currentTalkingVillager) return;
            currentQuoteIndex = (currentQuoteIndex + 1) % currentTalkingVillager.quotes.length;
            AudioEngine.talk();
            document.getElementById('villager-dialog-text').textContent = `"${currentTalkingVillager.quotes[currentQuoteIndex]}"`;
        };
        document.getElementById('btn-close-villager-dialog').onclick = () => {
            document.getElementById('villager-dialog-modal').classList.add('hidden');
            document.getElementById('villager-dialog-modal').classList.remove('flex');
        };

        // Toko Alat Pancing
        document.getElementById('btn-hud-shop').onclick = openShopModal;
        document.getElementById('btn-close-shop').onclick = () => {
            document.getElementById('shop-modal').classList.add('hidden');
            document.getElementById('shop-modal').classList.remove('flex');
        };

        // Leaderboard
        document.getElementById('btn-open-menu-leaderboard').onclick = openLeaderboardModal;
        document.getElementById('btn-hud-leaderboard').onclick = openLeaderboardModal;
        document.getElementById('btn-close-leaderboard').onclick = () => {
            document.getElementById('leaderboard-modal').classList.add('hidden');
            document.getElementById('leaderboard-modal').classList.remove('flex');
        };

        // Tombol Utama Pancing / Tarik
        document.getElementById('btn-action-fish').onclick = handleFishingActionButton;

        // Sinkronisasi posisi & status pemain setiap 2.5 detik saat di dalam game
        setInterval(() => {
            if (!document.getElementById('game-screen').classList.contains('hidden')) {
                syncPlayerToCloud();
            }
        }, 2500);

        // ======================================================================
        // K. INISIALISASI SAAT HALAMAN DIMUAT
        // ======================================================================
        window.onload = async function () {
            setupMobileLegendsJoystick();
            updateAllHUD();
            renderMenuPanorama();
            renderGameWorld();
            await initMultiplayerAndCloud();
        };
    </script>
</body>
</html>
```# Mancing-iwak
