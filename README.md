<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title><meta name="description" content="CBSE VALOR: ASCENSION — An interactive Class 10 Board RPG to master CBSE Science, Maths, and Social Science through tactical quests." />
<meta name="robots" content="index, follow" />
CBSE VALOR: ASCENSION — Class 10 Board RPG</title>
    <meta name="description" content="CBSE VALOR: ASCENSION is an interactive Class 10 Board RPG with PYQ battles, NCERT notes, flashcards, and 3D heroes." />
<meta name="robots" content="index, follow" />

    <style>
        /* =========================================================================
           1. DESIGN TOKENS & CYBERPUNK-TACTICAL THEME
           ========================================================================= */
        :root {
            --bg-void: #070b14;
            --bg-surface: #0d1424;
            --bg-card: #111b30;
            --bg-elevated: #17233d;
            --border-subtle: rgba(148, 163, 184, 0.22);
            --accent-crimson: #ff2a55;
            --accent-crimson-glow: rgba(255, 42, 85, 0.45);
            --accent-gold: #ffb800;
            --accent-cyan: #00f0ff;
            --accent-violet: #a855f7;
            --accent-emerald: #34d399;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --font-display: 'Trebuchet MS', 'Segoe UI', system-ui, -apple-system, sans-serif;
            --font-body: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html, body {
            min-height: 100%;
            background-color: var(--bg-void);
            background-image:
                radial-gradient(circle at 14% 12%, rgba(0, 240, 255, 0.14), transparent 42%),
                radial-gradient(circle at 86% 16%, rgba(255, 42, 85, 0.15), transparent 44%),
                radial-gradient(circle at 52% 88%, rgba(168, 85, 247, 0.12), transparent 50%),
                linear-gradient(180deg, #070b14 0%, #0d1424 56%, #060911 100%);
            color: var(--text-main);
            font-family: var(--font-body);
            line-height: 1.5;
            overflow-x: hidden;
        }

        .font-display {
            font-family: var(--font-display);
            letter-spacing: 0.04em;
        }

        /* Tactical Chamfered Clips */
        .clip-valor {
            clip-path: polygon(0 0, calc(100% - 14px) 0, 100% 14px, 100% 100%, 14px 100%, 0 calc(100% - 14px));
        }

        .tactical-card {
            background: linear-gradient(160deg, rgba(19, 30, 52, 0.94) 0%, rgba(13, 20, 36, 0.97) 100%);
            border: 1px solid rgba(255, 184, 0, 0.28);
            box-shadow: 0 14px 32px rgba(0, 0, 0, 0.58), inset 0 1px 0 rgba(255, 255, 255, 0.08);
            border-radius: 10px;
        }

        .anime-3d-frame {
            background: radial-gradient(circle at 30% 20%, rgba(255, 255, 255, 0.16), rgba(7, 11, 20, 0.96) 72%);
            box-shadow:
                inset 0 1px 0 rgba(255, 255, 255, 0.28),
                inset 0 -10px 22px rgba(0, 0, 0, 0.8),
                0 10px 24px rgba(0, 0, 0, 0.65);
        }

        /* Interactive Buttons */
        .btn {
            cursor: pointer;
            border: none;
            font-family: var(--font-display);
            font-weight: 700;
            text-transform: uppercase;
            transition: transform 0.14s ease, filter 0.16s ease, box-shadow 0.16s ease;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
        }

        .btn:hover:not(:disabled) {
            transform: translateY(-2px);
            filter: brightness(1.08);
        }

        .btn:active:not(:disabled) {
            transform: translateY(0) scale(0.98);
        }

        .btn:disabled {
            opacity: 0.45;
            cursor: not-allowed;
        }

        .btn-primary {
            background: linear-gradient(135deg, #ff2a55 0%, #be123c 100%);
            color: #ffffff;
            box-shadow: 0 6px 18px var(--accent-crimson-glow);
        }

        .btn-gold {
            background: linear-gradient(135deg, #fde08d 0%, #ffb800 100%);
            color: #070b14;
            box-shadow: 0 6px 18px rgba(255, 184, 0, 0.35);
        }

        .btn-cyan {
            background: linear-gradient(135deg, #00f0ff 0%, #0284c7 100%);
            color: #051120;
        }

        .btn-violet {
            background: linear-gradient(135deg, #c084fc 0%, #7e22ce 100%);
            color: #ffffff;
        }

        .btn-ghost {
            background: rgba(13, 20, 36, 0.92);
            color: #e2e8f0;
            border: 1px solid rgba(148, 163, 184, 0.3);
        }

        /* Header & Navigation */
        .top-hud {
            position: sticky;
            top: 0;
            z-index: 40;
            background: rgba(7, 11, 20, 0.92);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid rgba(255, 42, 85, 0.3);
        }

        .hud-container {
            max-width: 1240px;
            margin: 0 auto;
            padding: 10px 16px;
        }

        .hud-top-row {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
        }

        .brand-box {
            display: flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
        }

        .brand-badge {
            width: 38px;
            height: 38px;
            background: linear-gradient(135deg, #ff2a55, #ffb800);
            color: #070b14;
            font-weight: 900;
            font-size: 18px;
            display: grid;
            place-items: center;
            border-radius: 8px;
        }

        .stats-strip {
            position: relative;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        /* Single full-width, bold, faded silver-armory royal VALOR watermark centered across the whole screen */
        .top-hud {
            position: sticky;
            top: 0;
            z-index: 40;
            background: rgba(7, 11, 20, 0.92);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid rgba(255, 42, 85, 0.3);
            overflow: hidden;
        }

        .top-hud::before {
            content: 'VALOR';
            position: absolute;
            left: 50%;
            top: 50%;
            transform: translate(-50%, -50%);
            width: 100vw;
            text-align: center;
            font-family: 'Arial Black', Impact, var(--font-display), sans-serif;
            font-size: clamp(54px, 11vw, 130px);
            font-weight: 900;
            letter-spacing: 0.42em;
            padding-left: 0.42em;
            line-height: 1;
            white-space: nowrap;
            pointer-events: none;
            z-index: 0;
            background: linear-gradient(
                105deg,
                rgba(226, 232, 240, 0.24) 0%,
                rgba(203, 213, 225, 0.19) 34%,
                rgba(255, 255, 255, 0.56) 46%,
                rgba(226, 232, 240, 0.20) 58%,
                rgba(148, 163, 184, 0.025) 100%
            );
            background-size: 220% 100%;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            filter: drop-shadow(0 2px 10px rgba(226, 232, 240, 0.14));
            animation: valorShineSweep 5.5s ease-in-out infinite;
        }

        @keyframes valorShineSweep {
            0%, 100% {
                background-position: 15% 50%;
            }
            50% {
                background-position: 85% 50%;
            }
        }

        .hud-container {
            position: relative;
            z-index: 1;
            max-width: 1240px;
            margin: 0 auto;
            padding: 10px 16px;
        }

        .stats-strip > * {
            position: relative;
            z-index: 1;
        }

        .stat-pill {
            background: rgba(13, 20, 36, 0.78);
            border: 1px solid rgba(148, 163, 184, 0.25);
            border-radius: 8px;
            padding: 5px 10px;
            font-size: 12px;
        }

        .stat-label {
            font-size: 10px;
            text-transform: uppercase;
            color: var(--text-muted);
            font-weight: 700;
        }

        .stat-value {
            font-weight: 800;
            font-size: 13px;
        }

        .xp-bar-track {
            width: 78px;
            height: 6px;
            background: #1e293b;
            border-radius: 999px;
            overflow: hidden;
            margin-top: 2px;
        }

        .xp-bar-fill {
            height: 100%;
            background: linear-gradient(90deg, #00f0ff, #a855f7);
            transition: width 0.3s ease;
        }

        .nav-grid {
            display: grid;
            grid-template-columns: repeat(5, minmax(0, 1fr));
            gap: 6px;
            margin-top: 10px;
            padding-top: 8px;
            border-top: 1px solid rgba(148, 163, 184, 0.16);
        }

        .nav-btn {
            padding: 8px 6px;
            font-size: 12px;
            border-radius: 7px;
            background: rgba(13, 20, 36, 0.9);
            color: #94a3b8;
            border: 1px solid transparent;
        }

        .nav-btn.active {
            background: #ff2a55;
            color: #ffffff;
            box-shadow: 0 0 14px rgba(255, 42, 85, 0.45);
        }

        .main-wrap {
            max-width: 1240px;
            margin: 0 auto;
            padding: 20px 16px 56px;
        }

        /* Layout Helpers */
        .grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
            gap: 18px;
        }

        .grid-2 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 18px;
        }

        .grid-5-diag {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
            gap: 10px;
        }

        .arena-2col {
            display: grid;
            grid-template-columns: 1fr;
            gap: 20px;
        }

        @media (min-width: 900px) {
            .arena-2col {
                grid-template-columns: 1.55fr 1fr;
            }
        }

        /* Gear Pills */
        .gear-row {
            display: grid;
            grid-template-columns: repeat(3, minmax(0, 1fr));
            gap: 6px;
            margin: 10px 0;
        }

        .gear-chip {
            background: #070b14;
            border: 1px solid rgba(148, 163, 184, 0.24);
            border-radius: 8px;
            padding: 6px 7px;
            text-align: center;
        }

        /* Combat Stage & VFX */
        .battle-stage {
            position: relative;
            background:
                radial-gradient(circle at 25% 30%, rgba(0, 240, 255, 0.18), transparent 45%),
                radial-gradient(circle at 78% 35%, rgba(255, 42, 85, 0.22), transparent 48%),
                linear-gradient(180deg, #0d1424 0%, #070b14 100%);
            border: 1px solid rgba(255, 184, 0, 0.35);
            border-radius: 12px;
            padding: 18px;
            overflow: hidden;
        }

        .combatants-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 14px;
            margin: 14px 0;
        }

        .hp-track {
            width: 100%;
            height: 11px;
            background: rgba(7, 11, 20, 0.95);
            border: 1px solid rgba(148, 163, 184, 0.3);
            border-radius: 999px;
            overflow: hidden;
            margin-top: 6px;
        }

        .hp-fill-hero {
            height: 100%;
            background: linear-gradient(90deg, #00f0ff, #34d399);
            transition: width 0.35s ease;
        }

        .hp-fill-boss {
            height: 100%;
            background: linear-gradient(90deg, #ff2a55, #ffb800);
            transition: width 0.35s ease;
        }

        .vfx-slash {
            position: absolute;
            inset: 0;
            pointer-events: none;
            opacity: 0;
            background: linear-gradient(125deg, transparent 40%, rgba(255, 245, 160, 0.9) 50%, transparent 60%);
            transform: translateX(-100%) rotate(-8deg);
        }

        .vfx-slash.active {
            animation: slashSweep 0.45s ease-out;
        }

        @keyframes slashSweep {
            0% { opacity: 1; transform: translateX(-90%) rotate(-8deg); }
            100% { opacity: 0; transform: translateX(95%) rotate(-8deg); }
        }

        .vfx-shield {
            position: absolute;
            left: 16%;
            top: 22%;
            width: 82px;
            height: 82px;
            border-radius: 50%;
            border: 3px solid #00f0ff;
            box-shadow: 0 0 24px rgba(0, 240, 255, 0.75), inset 0 0 16px rgba(0, 240, 255, 0.45);
            pointer-events: none;
            opacity: 0;
        }

        .vfx-shield.active {
            animation: shieldPulse 0.55s ease-out;
        }

        @keyframes shieldPulse {
            0% { opacity: 1; transform: scale(0.75); }
            70% { opacity: 0.9; transform: scale(1.12); }
            100% { opacity: 0; transform: scale(1.25); }
        }

        .shake-hit {
            animation: hitShake 0.36s ease;
        }

        @keyframes hitShake {
            0%, 100% { transform: translateX(0); }
            20% { transform: translateX(-8px); }
            40% { transform: translateX(8px); }
            60% { transform: translateX(-5px); }
            80% { transform: translateX(5px); }
        }

        .floating-dmg {
            position: absolute;
            top: 26%;
            right: 20%;
            font-weight: 900;
            font-size: 21px;
            color: #ffb800;
            text-shadow: 0 2px 10px rgba(255, 42, 85, 0.9);
            pointer-events: none;
            animation: floatUp 0.9s ease-out forwards;
        }

        @keyframes floatUp {
            0% { opacity: 1; transform: translateY(0) scale(0.85); }
            60% { opacity: 1; transform: translateY(-22px) scale(1.12); }
            100% { opacity: 0; transform: translateY(-42px) scale(1); }
        }

        /* Flashcard 3D Flip */
        .flashcard-scene {
            perspective: 1000px;
            min-height: 300px;
            cursor: pointer;
        }

        .flashcard-inner {
            position: relative;
            width: 100%;
            min-height: 300px;
            transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
            transform-style: preserve-3d;
        }

        .flashcard-inner.flipped {
            transform: rotateY(180deg);
        }

        .flashcard-face {
            position: absolute;
            inset: 0;
            backface-visibility: hidden;
            -webkit-backface-visibility: hidden;
            border-radius: 12px;
            padding: 18px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .flashcard-back {
            transform: rotateY(180deg);
        }

        /* Toast & Modal */
        #toast-container {
            position: fixed;
            bottom: 18px;
            right: 18px;
            z-index: 60;
            display: flex;
            flex-direction: column;
            gap: 8px;
            max-width: 340px;
        }

        .toast-msg {
            background: rgba(13, 20, 36, 0.96);
            border-left: 4px solid var(--accent-gold);
            color: #f8fafc;
            padding: 10px 14px;
            border-radius: 8px;
            font-size: 13px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.6);
        }

        .modal-backdrop {
            position: fixed;
            inset: 0;
            z-index: 70;
            background: rgba(2, 6, 15, 0.82);
            backdrop-filter: blur(6px);
            display: none;
            align-items: center;
            justify-content: center;
            padding: 16px;
        }

        .modal-backdrop.open {
            display: flex;
        }

        .modal-box {
            max-width: 440px;
            width: 100%;
            padding: 24px;
            text-align: center;
        }

        .input-dark {
            width: 100%;
            background: #070b14;
            border: 1px solid rgba(148, 163, 184, 0.35);
            color: #f8fafc;
            border-radius: 8px;
            padding: 10px 12px;
            font-size: 13px;
        }

        .input-dark:focus {
            outline: none;
            border-color: var(--accent-cyan);
        }

        .badge {
            display: inline-block;
            font-size: 10px;
            font-weight: 800;
            text-transform: uppercase;
            padding: 3px 8px;
            border-radius: 5px;
            letter-spacing: 0.05em;
        }

        .muted { color: var(--text-muted); }
        .gold { color: var(--accent-gold); }
        .cyan { color: var(--accent-cyan); }
        .violet { color: var(--accent-violet); }
        .emerald { color: var(--accent-emerald); }
        .crimson { color: var(--accent-crimson); }
    </style>
</head>
<body>
    <!-- TOP TACTICAL HUD -->
    <header class="top-hud">
        <div class="hud-container">
            <div class="hud-top-row">
                <div class="brand-box" onclick="navigateTo('arena')">
                    <div class="brand-badge font-display">V</div>
                    <div>
                        <div class="font-display" style="font-size:17px; font-weight:900; color:#fff;">
                            CBSE VALOR <span class="crimson">//</span> <span class="gold">ASCENSION</span>
                        </div>
                        <div style="font-size:11px; color:#94a3b8; font-weight:600;">
                            Class 10 Board RPG • Sword, Shield &amp; Crown Gear • PYQ Battles &amp; NCERT Notes
                        </div>
                    </div>
                </div>

                <div class="stats-strip">
                    <div class="stat-pill">
                        <div class="stat-label">Rank Level</div>
                        <div id="hud-level" class="stat-value cyan">LVL 1</div>
                        <div class="xp-bar-track"><div id="hud-xp-bar" class="xp-bar-fill" style="width:0%"></div></div>
                    </div>

                    <div class="stat-pill">
                        <div class="stat-label">Valor Points</div>
                        <div id="hud-points" class="stat-value gold">0 PTS</div>
                    </div>

                    <div class="stat-pill">
                        <div class="stat-label">Streak</div>
                        <div id="hud-streak" class="stat-value emerald">0x</div>
                    </div>

                    <button onclick="openAccountModal()" class="stat-pill btn" style="background:rgba(13,20,36,0.95); gap:8px; text-transform:none;" title="Username, Password Vault &amp; Custom Avatar">
                        <div id="hud-custom-avatar" style="width:30px; height:30px; border-radius:50%; overflow:hidden; border:1px solid #00f0ff;"></div>
                        <div style="text-align:left;">
                            <div id="hud-player-username" style="font-size:11px; font-weight:800; color:#00f0ff;">Cadet_Valor</div>
                            <div style="font-size:10px; color:#94a3b8; font-weight:700;">ID &amp; Avatar</div>
                        </div>
                    </button>

                    <button id="hud-sound-btn" onclick="toggleSound()" class="btn btn-ghost" style="padding:7px 10px; font-size:11px; border-radius:8px;" title="Toggle Synth Sound">
                        SFX: ON
                    </button>

                    <button onclick="navigateTo('agents')" class="stat-pill btn" style="background:rgba(13,20,36,0.95); gap:8px; text-transform:none;" title="Switch 3D Hero & Gear">
                        <div id="hud-hero-avatar" style="width:30px; height:30px; border-radius:50%; overflow:hidden; border:1px solid #ffb800;"></div>
                        <div style="text-align:left;">
                            <div id="hud-hero-name" style="font-size:11px; font-weight:800; color:#ffb800;">Kaelen Vance</div>
                            <div id="hud-hero-atk" style="font-size:10px; color:#00f0ff; font-weight:700;">LV.10 • ATK 100</div>
                        </div>
                    </button>
                </div>
            </div>

            <nav class="nav-grid" aria-label="Primary Game Navigation">
                <button id="nav-arena" class="nav-btn btn active" onclick="navigateTo('arena')">Battle Arena</button>
                <button id="nav-multiplayer" class="nav-btn btn" onclick="navigateTo('multiplayer')">Multiplayer</button>
                <button id="nav-agents" class="nav-btn btn" onclick="navigateTo('agents')">3D Heroes</button>
                <button id="nav-flashcards" class="nav-btn btn" onclick="navigateTo('flashcards')">Flashcards</button>
                <button id="nav-codex" class="nav-btn btn" onclick="navigateTo('codex')">NCERT Notes</button>
            </nav>
        </div>
    </header>

    <!-- MAIN DYNAMIC VIEWPORT -->
    <main id="app-container" class="main-wrap"></main>

    <!-- INITIAL LOGIN GATE (GMAIL ID, USERNAME CHECK + SUGGESTIONS, PASSWORD) -->
    <div id="login-gate-modal" class="modal-backdrop" style="z-index:80;">
        <div class="tactical-card modal-box" style="max-width:470px; text-align:left; border:1.5px solid #ffb800;">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
                <div>
                    <div class="gold font-display" style="font-size:11px; font-weight:800;">CBSE VALOR // OPERATOR ENTRY</div>
                    <h2 class="font-display" style="font-size:22px; font-weight:900; color:#fff;">Sign In &amp; Claim Username</h2>
                </div>
                <span class="badge" style="background:rgba(0,240,255,0.16); color:#00f0ff; border:1px solid #00f0ff;">GATE</span>
            </div>

            <p class="muted" style="font-size:12px; margin-bottom:14px;">
                Sign in with your Gmail ID, choose an available username, and set your password to enter the arena.
            </p>

            <div style="margin-bottom:12px;">
                <label class="stat-label" style="display:block; margin-bottom:4px;">Gmail ID</label>
                <div style="display:flex; gap:8px; flex-wrap:wrap;">
                    <input id="gate-gmail-input" type="email" class="input-dark" style="flex:1; min-width:180px;" placeholder="student.name@gmail.com" />
                    <button type="button" onclick="quickFillDemoGmail()" class="btn btn-cyan" style="padding:9px 12px; border-radius:8px; font-size:11px;">
                        Login with Gmail
                    </button>
                </div>
                <div id="gate-gmail-badge" class="emerald" style="font-size:11px; font-weight:700; margin-top:4px; display:none;"></div>
            </div>

            <div style="margin-bottom:12px;">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:4px;">
                    <label class="stat-label">Username</label>
                    <span id="gate-username-status" style="font-size:11px; font-weight:800;"></span>
                </div>
                <input id="gate-username-input" type="text" maxlength="20" class="input-dark" placeholder="Enter your username (e.g. Aryan_X10)" oninput="onGateUsernameInput()" />
                <div id="gate-username-suggestions" style="display:none; margin-top:8px; background:#070b14; border:1px solid rgba(255,184,0,0.35); border-radius:8px; padding:9px 10px;">
                    <div class="gold" style="font-size:11px; font-weight:800; margin-bottom:6px;">Username already taken! Try an available one:</div>
                    <div id="gate-suggestion-chips" style="display:flex; flex-wrap:wrap; gap:6px;"></div>
                </div>
            </div>

            <div style="margin-bottom:16px;">
                <label class="stat-label" style="display:block; margin-bottom:4px;">Password</label>
                <input id="gate-password-input" type="password" maxlength="32" class="input-dark" placeholder="Create or enter your password" />
            </div>

            <button type="button" onclick="submitLoginGate()" class="btn btn-primary" style="width:100%; padding:11px; border-radius:8px; font-size:12px;">
                Enter CBSE Valor Arena →
            </button>
        </div>
    </div>

    <!-- TOAST NOTIFICATIONS -->
    <div id="toast-container" aria-live="polite"></div>

    <!-- HERO UNLOCK MODAL -->
    <div id="unlock-modal" class="modal-backdrop" onclick="if(event.target===this) closeUnlockModal()">
        <div class="tactical-card modal-box" style="border:2px solid #ffb800;">
            <div class="badge" style="background:#ffb800; color:#070b14; margin-bottom:8px;">NEW 3D HERO UNLOCKED</div>
            <div id="unlock-modal-avatar" class="anime-3d-frame" style="width:112px; height:112px; margin:10px auto; border-radius:16px; border:2px solid #ffb800; overflow:hidden;"></div>
            <h2 id="unlock-modal-name" class="font-display" style="font-size:22px; font-weight:900; color:#fff;"></h2>
            <p id="unlock-modal-ability" style="font-size:13px; color:#cbd5e1; margin:10px 0 18px;"></p>
            <div style="display:flex; gap:10px; justify-content:center; flex-wrap:wrap;">
                <button id="unlock-equip-btn" class="btn btn-gold" style="padding:10px 16px; border-radius:8px; font-size:12px;">Equip Hero</button>
                <button onclick="closeUnlockModal()" class="btn btn-ghost" style="padding:10px 16px; border-radius:8px; font-size:12px;">Continue</button>
            </div>
        </div>
    </div>

    <!-- ACCOUNT & CUSTOM AVATAR BUILDER MODAL -->
    <div id="account-modal" class="modal-backdrop" onclick="if(event.target===this) closeAccountModal()">
        <div class="tactical-card modal-box" style="max-width:540px; text-align:left; border:1.5px solid #00f0ff; max-height:90vh; overflow-y:auto;">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
                <div>
                    <div class="cyan font-display" style="font-size:11px; font-weight:800;">PLAYER VAULT &amp; AVATAR STUDIO</div>
                    <h2 class="font-display" style="font-size:20px; font-weight:900;">Username, Password &amp; Avatar</h2>
                </div>
                <button onclick="closeAccountModal()" class="btn btn-ghost" style="padding:6px 10px; border-radius:7px; font-size:11px;">Close</button>
            </div>

            <div style="display:flex; align-items:center; gap:14px; background:#070b14; border:1px solid rgba(0,240,255,0.3); border-radius:10px; padding:12px; margin-bottom:14px;">
                <div id="modal-avatar-preview" style="width:74px; height:74px; border-radius:50%; overflow:hidden; border:2px solid #ffb800; flex-shrink:0;"></div>
                <div style="min-width:0; flex:1;">
                    <div id="modal-preview-username" class="font-display" style="font-size:16px; font-weight:900; color:#fff;">Cadet_Valor</div>
                    <div id="modal-preview-id" class="muted" style="font-size:11px; word-break:break-all;">Player ID: --</div>
                    <div id="modal-vault-status" style="font-size:11px; font-weight:700; color:#34d399; margin-top:3px;">Vault Ready</div>
                </div>
            </div>

            <div class="grid-2" style="gap:10px; margin-bottom:16px;">
                <div>
                    <label class="stat-label" style="display:block; margin-bottom:4px;">Original Username</label>
                    <input id="acc-username-input" type="text" maxlength="20" class="input-dark" placeholder="Your original name" />
                </div>
                <div>
                    <label class="stat-label" style="display:block; margin-bottom:4px;">Vault Password (Protects ID)</label>
                    <input id="acc-password-input" type="password" maxlength="32" class="input-dark" placeholder="Set or enter password" />
                </div>
            </div>

            <div style="display:flex; flex-wrap:wrap; gap:8px; margin-bottom:18px;">
                <button onclick="saveOrUnlockAccount()" class="btn btn-cyan" style="padding:9px 14px; border-radius:8px; font-size:11px;">Save Name &amp; Lock ID</button>
                <button onclick="lockVaultSession()" class="btn btn-ghost" style="padding:9px 14px; border-radius:8px; font-size:11px;">Lock Vault</button>
                <button onclick="generateNewPlayerId()" class="btn btn-ghost" style="padding:9px 14px; border-radius:8px; font-size:11px;">New Player ID</button>
            </div>

            <div style="border-top:1px solid rgba(148,163,184,0.2); padding-top:14px;">
                <div class="gold font-display" style="font-size:11px; font-weight:800; margin-bottom:8px;">BUILD YOUR OWN AVATAR</div>
                <div id="avatar-builder-controls"></div>
            </div>
        </div>
    </div>

    <script>
        /* =========================================================================
           2. WEB AUDIO SYNTHESIZER (SOUND EFFECTS)
           ========================================================================= */
        const SoundFX = (() => {
            let enabled = true;
            let ctx = null;

            function ensureCtx() {
                if (!enabled) return null;
                if (!ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) ctx = new AudioCtx();
                }
                if (ctx && ctx.state === 'suspended') {
                    ctx.resume().catch(() => {});
                }
                return ctx;
            }

            function tone(freq, duration, type = 'triangle', volume = 0.08, delay = 0) {
                try {
                    const c = ensureCtx();
                    if (!c) return;
                    const osc = c.createOscillator();
                    const gain = c.createGain();
                    osc.type = type;
                    osc.frequency.setValueAtTime(freq, c.currentTime + delay);
                    gain.gain.setValueAtTime(volume, c.currentTime + delay);
                    gain.gain.exponentialRampToValueAtTime(0.0008, c.currentTime + delay + duration);
                    osc.connect(gain);
                    gain.connect(c.destination);
                    osc.start(c.currentTime + delay);
                    osc.stop(c.currentTime + delay + duration);
                } catch (_) {}
            }

            return {
                isEnabled: () => enabled,
                toggle: () => {
                    enabled = !enabled;
                    return enabled;
                },
                click: () => tone(520, 0.06, 'sine', 0.05),
                hit: () => {
                    tone(320, 0.09, 'sawtooth', 0.07, 0);
                    tone(640, 0.14, 'triangle', 0.08, 0.05);
                },
                shieldBlock: () => {
                    tone(240, 0.12, 'square', 0.05, 0);
                    tone(180, 0.14, 'triangle', 0.06, 0.06);
                },
                miss: () => {
                    tone(220, 0.14, 'sawtooth', 0.06, 0);
                    tone(150, 0.18, 'sawtooth', 0.06, 0.09);
                },
                unlock: () => {
                    tone(440, 0.1, 'triangle', 0.07, 0);
                    tone(554, 0.1, 'triangle', 0.07, 0.08);
                    tone(659, 0.18, 'triangle', 0.08, 0.16);
                }
            };
        })();

        /* =========================================================================
           5. ELEMENTAL FLASHCARDS (15 CARDS PER NCERT CHAPTER + CHAPTER FILTER)
           ========================================================================= */
        const CHAPTER_FLASHCARD_BANK = {
            maths: [
                {
                    ch: 'Ch 01: Real Numbers',
                    agentId: 'kaelen',
                    cards: [
                        ['Fundamental Theorem of Arithmetic', 'Every composite number can be expressed uniquely as a product of primes, apart from order.', 'Is prime factorisation unique up to order? (yes/no)', ['yes']],
                        ['HCF × LCM Identity', 'For any two positive integers a and b, HCF(a, b) × LCM(a, b) = a × b.', 'HCF(12, 18) × LCM(12, 18) equals ___?', ['216']],
                        ['Prime Divisibility Lemma', 'If a prime p divides a², then p divides a, where a is a positive integer.', 'If prime 5 divides a², it also divides ___?', ['a']],
                        ['HCF from Prime Powers', 'HCF is the product of the smallest power of each common prime factor in the numbers.', 'HCF uses smallest or greatest power of common primes?', ['smallest']],
                        ['LCM from Prime Powers', 'LCM is the product of the greatest power of each prime factor involved in the numbers.', 'LCM uses smallest or greatest power of primes?', ['greatest']],
                        ['Does 6ⁿ End with Digit 0?', 'No, because 6ⁿ = (2 × 3)ⁿ lacks factor 5; ending in 0 requires both 2 and 5.', 'Which prime factor is missing in 6ⁿ to end in 0? (2 or 5)', ['5', 'five']],
                        ['Irrationality of √2', 'Proved by contradiction assuming √2 = p/q (coprime), showing 2 divides both p and q.', 'What proof method proves √2 is irrational? (1 word: contradiction)', ['contradiction']],
                        ['Sum of Rational & Irrational', 'The sum or difference of a non-zero rational and an irrational number is always irrational.', 'Is 3 + √5 rational or irrational?', ['irrational']],
                        ['Product of Non-zero Rational & Irrational', 'The product or quotient of a non-zero rational and an irrational number is always irrational.', 'Is 2√3 rational or irrational?', ['irrational']],
                        ['Three-Number HCF & LCM Trap', 'HCF(a,b,c) × LCM(a,b,c) is NOT generally equal to a × b × c for three numbers.', 'Does HCF×LCM = product hold for 3 numbers? (yes/no)', ['no']],
                        ['Smallest Composite Number', '4 is the smallest composite number; 2 is the smallest prime number.', 'What is the smallest composite number? (digit)', ['4', 'four']],
                        ['HCF of Two Coprime Numbers', 'Coprime numbers share no prime factor other than 1, so their HCF is 1.', 'What is the HCF of two coprime numbers?', ['1', 'one']],
                        ['LCM of Two Coprime Numbers', 'If a and b are coprime, then LCM(a, b) = a × b.', 'LCM of coprime numbers p and q is ___? (pq)', ['pq', 'p*q']],
                        ['Composite Expression Check', '7 × 11 × 13 + 13 = 13 × (77 + 1) = 13 × 78, which has >2 factors so it is composite.', 'Is 7×11×13 + 13 prime or composite?', ['composite']],
                        ['Decimal Expansion of Rational', 'Every rational number has either a terminating or a non-terminating repeating decimal expansion.', 'Can a rational number have non-terminating non-repeating decimal? (yes/no)', ['no']]
                    ]
                },
                {
                    ch: 'Ch 02: Polynomials',
                    agentId: 'kaelen',
                    cards: [
                        ['Degree of a Polynomial', 'The highest power of the variable x in p(x) is called the degree of the polynomial.', 'What is the degree of a quadratic polynomial? (digit)', ['2', 'two']],
                        ['Geometrical Meaning of Zeroes', 'Zeroes of y = p(x) are the x-coordinates of points where its graph intersects the x-axis.', 'Zeroes correspond to intercepts on which axis? (x or y)', ['x', 'x-axis']],
                        ['Max Zeroes of Degree n', 'A polynomial of degree n can have at most n real zeroes.', 'At most how many zeroes can a cubic polynomial have? (digit)', ['3', 'three']],
                        ['Parabola Opening Direction', 'For y = ax² + bx + c, the parabola opens upwards if a > 0 and downwards if a < 0.', 'If a < 0, parabola opens upwards or downwards?', ['downwards', 'down']],
                        ['Sum of Zeroes (Quadratic)', 'For p(x) = ax² + bx + c, sum of zeroes α + β = -b / a.', 'Formula for α + β is -b / ___?', ['a']],
                        ['Product of Zeroes (Quadratic)', 'For p(x) = ax² + bx + c, product of zeroes αβ = c / a.', 'Formula for αβ is ___ / a?', ['c']],
                        ['Forming Quadratic from Zeroes', 'A quadratic polynomial with zeroes α and β is k[x² - (α + β)x + αβ], k ≠ 0.', 'Sign before (α + β)x in x² - (α+β)x + αβ is plus or minus?', ['minus', '-']],
                        ['Sum of Zeroes (Cubic)', 'For ax³ + bx² + cx + d, α + β + γ = -b / a.', 'In a cubic polynomial, α + β + γ = -b / ___?', ['a']],
                        ['Pairwise Product Sum (Cubic)', 'For ax³ + bx² + cx + d, αβ + βγ + γα = c / a.', 'In a cubic polynomial, αβ + βγ + γα = ___ / a?', ['c']],
                        ['Product of Zeroes (Cubic)', 'For ax³ + bx² + cx + d, αβγ = -d / a.', 'In a cubic polynomial, αβγ = -d / ___?', ['a']],
                        ['Reciprocal Zeroes Sum', '1/α + 1/β = (α + β) / (αβ) = (-b/a) / (c/a) = -b / c.', '1/α + 1/β simplifies to -b / ___?', ['c']],
                        ['Sum of Squares of Zeroes', 'α² + β² = (α + β)² - 2αβ.', 'α² + β² = (α + β)² - ___αβ? (digit)', ['2', 'two']],
                        ['Reciprocal Zeroes Condition', 'If one zero is reciprocal of the other (β = 1/α), then αβ = 1 ⇒ c = a.', 'If zeroes are reciprocals, then c equals ___?', ['a']],
                        ['Negative Zeroes Condition', 'If one zero is negative of the other (β = -α), then α + β = 0 ⇒ b = 0.', 'If zeroes are equal and opposite, b equals ___?', ['0', 'zero']],
                        ['Zero Polynomial Degree', 'The degree of the zero polynomial p(x) = 0 is not defined.', 'Is the degree of zero polynomial defined? (yes/no)', ['no']]
                    ]
                },
                {
                    ch: 'Ch 03: Linear Equations',
                    agentId: 'lyra',
                    cards: [
                        ['Standard Pair Form', 'a₁x + b₁y + c₁ = 0 and a₂x + b₂y + c₂ = 0 where a₁² + b₁² ≠ 0, a₂² + b₂² ≠ 0.', 'How many variables are in a linear equation in two variables? (digit)', ['2', 'two']],
                        ['Intersecting Lines Condition', 'If a₁/a₂ ≠ b₁/b₂, lines intersect at one point giving a unique solution (consistent).', 'Intersecting lines give how many solutions? (1 word: unique/one)', ['unique', 'one', '1']],
                        ['Coincident Lines Condition', 'If a₁/a₂ = b₁/b₂ = c₁/c₂, lines coincide giving infinitely many solutions (dependent).', 'Coincident lines have infinitely many solutions: consistent or inconsistent?', ['consistent']],
                        ['Parallel Lines Condition', 'If a₁/a₂ = b₁/b₂ ≠ c₁/c₂, lines are parallel and have no solution (inconsistent).', 'Parallel lines give how many solutions? (0 or none)', ['0', 'none', 'zero']],
                        ['Consistent System Definition', 'A pair of linear equations is consistent if it has at least one solution.', 'Does a consistent pair have at least one solution? (yes/no)', ['yes']],
                        ['Inconsistent System Definition', 'A pair of linear equations is inconsistent if it has no solution (parallel lines).', 'Parallel lines form a consistent or inconsistent pair?', ['inconsistent']],
                        ['Substitution Method Core', 'Express one variable in terms of the other from one equation and substitute into the second.', 'Which algebraic method isolates one variable first? (substitution)', ['substitution']],
                        ['Elimination Method Core', 'Multiply equations by suitable constants to make coefficients of one variable equal, then add/subtract.', 'Elimination removes one variable by adding or ___?', ['subtracting', 'subtraction']],
                        ['Symmetric Coefficients Trick', 'For ax + by = p and bx + ay = q, add both to get (x + y) and subtract to get (x - y).', 'For 37x+43y=123 & 43x+37y=117, first add and ___?', ['subtract']],
                        ['Upstream Boat Speed', 'If boat speed in still water is x and stream is y, upstream speed = (x - y) km/h.', 'Upstream speed is x - y or x + y?', ['x - y', 'x-y']],
                        ['Downstream Boat Speed', 'If boat speed in still water is x and stream is y, downstream speed = (x + y) km/h.', 'Downstream speed is x - y or x + y?', ['x + y', 'x+y']],
                        ['Two-Digit Number Representation', 'A two-digit number with tens digit x and units digit y is 10x + y; reversed is 10y + x.', 'Two-digit number with tens x and units y is 10x + ___?', ['y']],
                        ['Fixed + Variable Charge Model', 'Total charge = Fixed charge (x) + (Distance × Per-km rate y).', 'In taxi fare problems, x + 10y models fixed charge plus ___ km?', ['10', 'ten']],
                        ['Lines Passing Through Origin', 'Equations of the form a₁x + b₁y = 0 and a₂x + b₂y = 0 always pass through (0, 0).', 'Both a₁x+b₁y=0 and a₂x+b₂y=0 pass through which point? (origin)', ['origin', '0,0', '(0,0)']],
                        ['x = a and y = b Graph', 'x = a is parallel to y-axis, y = b is parallel to x-axis; they intersect at (a, b).', 'Graph of x = 5 is parallel to which axis? (x or y)', ['y', 'y-axis']]
                    ]
                },
                {
                    ch: 'Ch 04: Quadratic Equations',
                    agentId: 'lyra',
                    cards: [
                        ['Standard Quadratic Form', 'ax² + bx + c = 0, where a, b, c are real numbers and a ≠ 0.', 'In ax² + bx + c = 0, which coefficient cannot be zero? (a/b/c)', ['a']],
                        ['Quadratic Formula', 'x = [ -b ± √(b² - 4ac) ] / (2a), valid when b² - 4ac ≥ 0.', 'Denominator of the quadratic formula is 2___?', ['a']],
                        ['Discriminant Formula', 'D = b² - 4ac determines the nature of roots of ax² + bx + c = 0.', 'D equals b² - ___ac? (digit)', ['4', 'four']],
                        ['Two Distinct Real Roots', 'When D = b² - 4ac > 0, the equation has two distinct real roots.', 'For distinct real roots, D must be greater or less than 0?', ['greater']],
                        ['Two Equal Real Roots', 'When D = b² - 4ac = 0, the equation has two equal real roots, each equal to -b/(2a).', 'When D = 0, each equal root is -b / (___)?', ['2a']],
                        ['No Real Roots Condition', 'When D = b² - 4ac < 0, the quadratic equation has no real roots.', 'If D = -7, how many real roots exist? (digit)', ['0', 'zero', 'none']],
                        ['Factorisation (Middle-Term Split)', 'Split bx into px + qx such that p + q = b and p × q = a × c.', 'In splitting bx, product pq equals a × ___?', ['c']],
                        ['Consecutive Integers Setup', 'Two consecutive positive integers are represented as x and x + 1.', 'Consecutive odd/even integers are represented as x and x + ___? (digit)', ['2', 'two']],
                        ['Speed-Time Difference Equation', 'Time = Distance / Speed; slower speed takes more time: D/(x - s) - D/x = Δt.', 'Time equals Distance divided by ___?', ['speed']],
                        ['Pipe Filling Work Rate', 'If a tap fills a tank in x hours, part filled in 1 hour is 1/x.', 'If a tap takes x hours, 1-hour work fraction is 1 / ___?', ['x']],
                        ['Right Triangle Hypotenuse Setup', 'By Pythagoras: Base² + Altitude² = Hypotenuse².', 'In a right triangle, h² = p² + ___²?', ['b']],
                        ['Root Verification Rule', 'α is a root of ax² + bx + c = 0 if and only if aα² + bα + c = 0.', 'Substituting a root into p(x) gives what value? (digit)', ['0', 'zero']],
                        ['Pure Quadratic Equation', 'An equation of the form ax² + c = 0 (b = 0) has roots ±√(-c/a) when -c/a ≥ 0.', 'In ax² + c = 0, what is the value of b?', ['0', 'zero']],
                        ['Zero Constant Term', 'ax² + bx = 0 factorises as x(ax + b) = 0, so one root is always 0.', 'If c = 0 in ax²+bx+c=0, one root is always ___? (digit)', ['0', 'zero']],
                        ['Real Roots Combined Condition', 'A quadratic equation has real roots whenever D ≥ 0 (either > 0 or = 0).', 'Real roots exist whenever D is ≥ ___? (digit)', ['0', 'zero']]
                    ]
                },
                {
                    ch: 'Ch 05: Arithmetic Progressions',
                    agentId: 'orion',
                    cards: [
                        ['Common Difference Definition', 'd = a₂ - a₁ = aₙ - aₙ₋₁; d can be positive, negative, or zero.', 'Can common difference d be negative? (yes/no)', ['yes']],
                        ['General (nth) Term Formula', 'aₙ = a + (n - 1)d, where a is first term and d is common difference.', 'Coefficient of d in aₙ is (n - ___)? (digit)', ['1', 'one']],
                        ['nth Term from the End', 'If l is the last term, nth term from the end is l - (n - 1)d.', 'nth term from end uses plus or minus (n - 1)d from l?', ['minus', '-']],
                        ['Sum of First n Terms (with d)', 'Sₙ = (n / 2) [ 2a + (n - 1)d ].', 'Multiplier outside the bracket in Sₙ is n / ___? (digit)', ['2', 'two']],
                        ['Sum of First n Terms (with l)', 'Sₙ = (n / 2) (a + l), where l = aₙ is the last term.', 'When first and last terms are known, Sₙ = (n/2)(a + ___)?', ['l']],
                        ['Recovering aₙ from Sₙ', 'aₙ = Sₙ - Sₙ₋₁ for n ≥ 2, and a₁ = S₁.', 'aₙ equals Sₙ minus ___? (Sₙ₋₁)', ['sn-1', 's_{n-1}', 'sn₋₁']],
                        ['Three Terms in AP', 'Convenient symmetric choice for 3 terms in AP: (a - d), a, (a + d).', 'Sum of (a - d), a, (a + d) equals ___a? (digit)', ['3', 'three']],
                        ['Four Terms in AP', 'Convenient choice for 4 terms in AP: (a - 3d), (a - d), (a + d), (a + 3d).', 'Common difference in (a-3d), (a-d), (a+d), (a+3d) is ___d? (digit)', ['2', 'two']],
                        ['Arithmetic Mean Property', 'If a, b, c are in AP, then 2b = a + c, i.e., b = (a + c)/2.', 'If a, b, c are in AP, 2b equals a + ___?', ['c']],
                        ['Sum of First n Natural Numbers', '1 + 2 + 3 + ... + n = n(n + 1) / 2.', 'Sum of first n natural numbers is n(n + 1) / ___? (digit)', ['2', 'two']],
                        ['Sum of First n Odd Numbers', '1 + 3 + 5 + ... + (2n - 1) = n².', 'Sum of first n odd natural numbers is ___? (n²)', ['n²', 'n^2']],
                        ['First Negative Term Condition', 'To find the first negative term of a decreasing AP, solve aₙ < 0 for smallest integer n.', 'For first negative term, set aₙ < ___? (digit)', ['0', 'zero']],
                        ['n Must Be a Natural Number', 'In AP problems, n (term number) must always be a positive integer.', 'Can n = 7.5 be a valid term position in an AP? (yes/no)', ['no']],
                        ['Constant Sequence as AP', 'A constant list like 5, 5, 5, 5 is an AP with common difference d = 0.', 'What is d for the AP 8, 8, 8, 8?', ['0', 'zero']],
                        ['Middle Term of Odd-Length AP', 'If an AP has 2k + 1 terms, the middle term is the (k + 1)th term.', 'Middle term of an AP with 11 terms is which term? (digit)', ['6', '6th']]
                    ]
                },
                {
                    ch: 'Ch 06: Triangles',
                    agentId: 'orion',
                    cards: [
                        ['Similar vs Congruent Figures', 'Similar figures have the same shape (equal angles, proportional sides); congruent have same shape & size.', 'Are all congruent triangles similar? (yes/no)', ['yes']],
                        ['Basic Proportionality Theorem (Thales)', 'A line parallel to one side of a triangle intersecting the other two sides divides them in the same ratio.', 'Who is BPT named after? (1 word: Thales)', ['thales']],
                        ['Converse of BPT', 'If a line divides any two sides of a triangle in the same ratio, the line is parallel to the third side.', 'If AD/DB = AE/EC, then DE is ___ to BC?', ['parallel']],
                        ['BPT Corollary Ratios', 'If DE ∥ BC, then AD/DB = AE/EC, AD/AB = AE/AC, and DB/AB = EC/AC.', 'If DE ∥ BC, AD/AB equals AE / ___?', ['ac']],
                        ['AAA / AA Similarity Criterion', 'If two angles of one triangle equal two angles of another, the triangles are similar.', 'Is AA sufficient for triangle similarity? (yes/no)', ['yes']],
                        ['SSS Similarity Criterion', 'If sides of one triangle are proportional to sides of another, their corresponding angles are equal (similar).', 'In SSS similarity, corresponding sides are equal or proportional?', ['proportional']],
                        ['SAS Similarity Criterion', 'If one angle equals one angle and sides including these angles are proportional, triangles are similar.', 'In SAS similarity, the equal angle must be ___ between the proportional sides?', ['included']],
                        ['Vertex Order Rule', 'Always write similarity △ABC ~ △DEF matching equal angles: ∠A=∠D, ∠B=∠E, ∠C=∠F.', 'If ∠A=∠P, ∠B=∠Q, ∠C=∠R, △ABC ~ △___?', ['pqr']],
                        ['Perpendicular in Right Triangle', 'Perpendicular from right-angle vertex to hypotenuse forms two triangles similar to the whole and each other.', 'How many smaller triangles are formed by altitude to hypotenuse? (digit)', ['2', 'two']],
                        ['Trapezium Diagonals Property', 'Diagonals of a trapezium with AB ∥ DC divide each other proportionally: AO/OC = BO/OD.', 'In trapezium ABCD (AB∥DC), AO/BO equals CO / ___?', ['do', 'od']],
                        ['Perimeter Ratio of Similar Triangles', 'Ratio of perimeters of two similar triangles equals the ratio of their corresponding sides.', 'Perimeter ratio of similar triangles equals ratio of corresponding ___?', ['sides']],
                        ['Median Ratio of Similar Triangles', 'Ratio of corresponding medians of similar triangles equals the ratio of their corresponding sides.', 'Ratio of corresponding altitudes equals ratio of corresponding ___?', ['sides']],
                        ['All Equilateral Triangles', 'All equilateral triangles have 60° angles, so they are always similar.', 'Are all equilateral triangles similar? (yes/no)', ['yes']],
                        ['All Circles & Squares', 'All circles are similar to each other, and all squares are similar to each other.', 'Are all rectangles similar? (yes/no)', ['no']],
                        ['Midpoint Theorem Connection', 'Line joining midpoints of two sides of a triangle is parallel to the third side and half its length.', 'By converse of BPT, line joining midpoints is ___ to third side?', ['parallel']]
                    ]
                },
                {
                    ch: 'Ch 07: Coordinate Geometry',
                    agentId: 'orion',
                    cards: [
                        ['Distance Formula', 'Distance between P(x₁, y₁) and Q(x₂, y₂) is √[(x₂ - x₁)² + (y₂ - y₁)²].', 'Distance formula is derived using which theorem? (Pythagoras)', ['pythagoras']],
                        ['Distance from Origin', 'Distance of P(x, y) from origin O(0, 0) is √(x² + y²).', 'Distance of (3, 4) from origin is ___? (digit)', ['5', 'five']],
                        ['Point on X-axis', 'Any point on the x-axis has y-coordinate 0, i.e., (x, 0).', 'Ordinate of every point on the x-axis is ___? (digit)', ['0', 'zero']],
                        ['Point on Y-axis', 'Any point on the y-axis has x-coordinate 0, i.e., (0, y).', 'Abscissa of every point on the y-axis is ___? (digit)', ['0', 'zero']],
                        ['Section Formula (Internal)', 'Point dividing (x₁,y₁) and (x₂,y₂) internally in m₁:m₂ is ((m₁x₂+m₂x₁)/(m₁+m₂), (m₁y₂+m₂y₁)/(m₁+m₂)).', 'Denominator in internal section formula is m₁ + ___?', ['m2', 'm₂']],
                        ['Midpoint Formula', 'Midpoint of (x₁, y₁) and (x₂, y₂) is ((x₁ + x₂)/2, (y₁ + y₂)/2).', 'Midpoint divides a segment in the ratio 1 : ___? (digit)', ['1', 'one']],
                        ['Trisection Ratios', 'Points of trisection divide a line segment in ratios 1:2 and 2:1.', 'First trisection point divides segment in ratio 1 : ___? (digit)', ['2', 'two']],
                        ['Centroid of a Triangle', 'Centroid of triangle with vertices (x₁,y₁), (x₂,y₂), (x₃,y₃) is ((x₁+x₂+x₃)/3, (y₁+y₂+y₃)/3).', 'Denominator in centroid coordinates is ___? (digit)', ['3', 'three']],
                        ['Parallelogram Diagonals Property', 'Diagonals of a parallelogram bisect each other, so their midpoints coincide.', 'In parallelogram ABCD, midpoint of AC equals midpoint of ___?', ['bd']],
                        ['Collinearity via Distance', 'Three points A, B, C are collinear if AB + BC = AC (sum of two smaller distances equals largest).', 'If AB + BC = AC, points A, B, C are ___?', ['collinear']],
                        ['Equidistant Point Setup', 'If P(x, y) is equidistant from A and B, set PA² = PB² to avoid square roots.', 'Squaring PA = PB gives PA² = ___?', ['pb2', 'pb²']],
                        ['Quadrant Sign Rules', 'Q1:(+,+), Q2:(-,+), Q3:(-,-), Q4:(+,-).', 'Point (-4, 7) lies in which quadrant? (digit: 2)', ['2', 'ii', 'second']],
                        ['Abscissa & Ordinate', 'x-coordinate is called abscissa; y-coordinate is called ordinate.', 'What is the x-coordinate called? (abscissa)', ['abscissa']],
                        ['Distance of Point from X-axis', 'Perpendicular distance of (x, y) from x-axis is |y|.', 'Distance of (4, -6) from x-axis is ___? (digit)', ['6', 'six']],
                        ['Distance of Point from Y-axis', 'Perpendicular distance of (x, y) from y-axis is |x|.', 'Distance of (-5, 9) from y-axis is ___? (digit)', ['5', 'five']]
                    ]
                },
                {
                    ch: 'Ch 08: Intro to Trigonometry',
                    agentId: 'vespera',
                    cards: [
                        ['Basic Sine & Cosine Ratios', 'sin θ = Perpendicular / Hypotenuse | cos θ = Base / Hypotenuse.', 'sin θ equals Perpendicular divided by ___?', ['hypotenuse']],
                        ['Tangent & Cotangent Ratios', 'tan θ = P / B = sin θ / cos θ | cot θ = B / P = cos θ / sin θ.', 'tan θ equals sin θ divided by ___?', ['cos', 'cos θ']],
                        ['Reciprocal Identities', 'cosec θ = 1/sin θ | sec θ = 1/cos θ | cot θ = 1/tan θ.', 'Reciprocal of cos θ is ___ θ?', ['sec', 'secant']],
                        ['Standard Values at 0° & 90°', 'sin 0° = 0, cos 0° = 1 | sin 90° = 1, cos 90° = 0 | tan 90° = not defined.', 'Value of cos 0° is ___? (digit)', ['1', 'one']],
                        ['Standard Values at 30°', 'sin 30° = 1/2, cos 30° = √3/2, tan 30° = 1/√3.', 'Value of sin 30° is ___? (1/2 or 0.5)', ['1/2', '0.5']],
                        ['Standard Values at 45°', 'sin 45° = 1/√2, cos 45° = 1/√2, tan 45° = 1.', 'Value of tan 45° is ___? (digit)', ['1', 'one']],
                        ['Standard Values at 60°', 'sin 60° = √3/2, cos 60° = 1/2, tan 60° = √3.', 'Value of cos 60° is ___? (1/2 or 0.5)', ['1/2', '0.5']],
                        ['Pythagorean Identity 1', 'sin²θ + cos²θ = 1 ⇒ sin²θ = 1 - cos²θ and cos²θ = 1 - sin²θ.', 'sin²θ + cos²θ equals ___? (digit)', ['1', 'one']],
                        ['Pythagorean Identity 2', '1 + tan²θ = sec²θ ⇒ sec²θ - tan²θ = 1.', 'sec²θ - tan²θ equals ___? (digit)', ['1', 'one']],
                        ['Pythagorean Identity 3', '1 + cot²θ = cosec²θ ⇒ cosec²θ - cot²θ = 1.', 'cosec²θ - cot²θ equals ___? (digit)', ['1', 'one']],
                        ['Difference of Squares in Sec/Tan', '(sec θ - tan θ)(sec θ + tan θ) = sec²θ - tan²θ = 1 ⇒ sec θ - tan θ = 1/(sec θ + tan θ).', 'If sec θ + tan θ = p, then sec θ - tan θ = 1 / ___?', ['p']],
                        ['Difference of Squares in Cosec/Cot', '(cosec θ - cot θ)(cosec θ + cot θ) = 1.', 'Product of (cosec θ - cot θ) and (cosec θ + cot θ) is ___? (digit)', ['1', 'one']],
                        ['Sine & Cosine Range (Acute)', 'For 0° ≤ θ ≤ 90°, 0 ≤ sin θ ≤ 1 and 0 ≤ cos θ ≤ 1.', 'As θ increases from 0° to 90°, sin θ increases or decreases?', ['increases', 'increase']],
                        ['Cosine Trend (0° to 90°)', 'As θ increases from 0° to 90°, cos θ decreases from 1 to 0.', 'As θ increases from 0° to 90°, cos θ increases or decreases?', ['decreases', 'decrease']],
                        ['sin(A + B) ≠ sin A + sin B', 'Trigonometric ratios are functions, not multiplication: sin(A + B) ≠ sin A + sin B.', 'Does sin(30° + 60°) equal sin 30° + sin 60°? (yes/no)', ['no']]
                    ]
                },
                {
                    ch: 'Ch 09: Applications of Trigonometry',
                    agentId: 'vespera',
                    cards: [
                        ['Line of Sight Definition', 'The line drawn from the eye of an observer to the point in the object viewed.', 'Line from observer eye to object is called line of ___?', ['sight']],
                        ['Angle of Elevation', 'Angle above the horizontal line when looking upwards at an object.', 'Looking upward creates angle of ___?', ['elevation']],
                        ['Angle of Depression', 'Angle below the horizontal line when looking downwards at an object.', 'Looking downward creates angle of ___?', ['depression']],
                        ['Elevation = Depression Rule', 'By alternate interior angles between parallel horizontal lines, angle of depression equals angle of elevation.', 'Angle of depression equals angle of elevation by ___ interior angles?', ['alternate']],
                        ['45° Shadow Equality Rule', 'When sun’s altitude is 45°, tan 45° = 1 ⇒ Height of tower = Length of shadow.', 'At 45° elevation, tower height equals its ___?', ['shadow']],
                        ['30° Elevation Ratio', 'tan 30° = 1/√3 ⇒ Base = Height × √3 (shadow is longer than height).', 'At 30° elevation, shadow is longer or shorter than tower?', ['longer']],
                        ['60° Elevation Ratio', 'tan 60° = √3 ⇒ Height = Base × √3 (tower is taller than shadow length).', 'At 60° elevation, height is √3 times the ___?', ['base', 'shadow']],
                        ['Steeper Angle Closer Distance', 'As an observer moves closer to a tower, the angle of elevation increases.', 'Moving closer to a building increases or decreases angle of elevation?', ['increases', 'increase']],
                        ['Observer Height Adjustment', 'If observer height is h₀ and top angle is θ, effective opposite side = Total Height - h₀.', 'Subtract observer height from total height before using tan θ: true or false?', ['true']],
                        ['Two-Position Distance Formula', 'When angle changes from 30° to 60° over distance d, height h = d√3 / 2.', 'For 30° to 60° shift by d, h = d√3 / ___? (digit)', ['2', 'two']],
                        ['Kite String Geometry', 'Kite string acts as the hypotenuse; vertical height = String length × sin θ.', 'Kite string length corresponds to which side of right triangle? (hypotenuse)', ['hypotenuse']],
                        ['Broken Tree Geometry', 'Original tree height = Standing vertical part + Slanted broken hypotenuse part.', 'Total tree height = Perpendicular + ___?', ['hypotenuse']],
                        ['Choosing sin, cos, or tan', 'Use tan θ for P & B; use sin θ for P & H; use cos θ for B & H.', 'Which ratio connects Perpendicular and Hypotenuse? (sin/cos/tan)', ['sin']],
                        ['√3 Approximation Value', 'When instructed by CBSE, substitute √3 ≈ 1.732 (or 1.73).', 'Standard 3-decimal value of √3 is ___? (1.732)', ['1.732', '1.73']],
                        ['Horizontal Eye-Level Reference', 'Angles of elevation and depression are always measured with the horizontal line, never the vertical.', 'Elevation/depression angles are measured from horizontal or vertical?', ['horizontal']]
                    ]
                },
                {
                    ch: 'Ch 10: Circles',
                    agentId: 'ignis',
                    cards: [
                        ['Secant vs Tangent', 'A secant intersects a circle at 2 distinct points; a tangent touches a circle at exactly 1 point.', 'At how many points does a tangent intersect a circle? (digit)', ['1', 'one']],
                        ['Point of Contact', 'The common point where a tangent touches the circle is called the point of contact.', 'Common point of tangent and circle is point of ___?', ['contact']],
                        ['Theorem 10.1 (Radius ⊥ Tangent)', 'The tangent at any point of a circle is perpendicular to the radius through the point of contact.', 'Angle between tangent and radius at point of contact is ___°?', ['90']],
                        ['Theorem 10.2 (Equal Tangents)', 'The lengths of tangents drawn from an external point to a circle are equal (PA = PB).', 'Tangents from an external point to a circle are ___ in length?', ['equal']],
                        ['Number of Tangents from Interior Point', 'Zero tangents can be drawn from a point inside a circle.', 'How many tangents can be drawn from a point inside a circle? (digit)', ['0', 'zero']],
                        ['Number of Tangents on Circle', 'Exactly 1 tangent can be drawn at a point lying on the circle.', 'How many tangents pass through a point on the circle? (digit)', ['1', 'one']],
                        ['Number of Tangents from External Point', 'Exactly 2 tangents can be drawn from a point outside a circle.', 'How many tangents can be drawn from an external point? (digit)', ['2', 'two']],
                        ['Max Parallel Tangents to a Circle', 'A circle can have at most 2 parallel tangents (at endpoints of a diameter).', 'At most how many parallel tangents can a circle have? (digit)', ['2', 'two']],
                        ['Tangent Length via Pythagoras', 'If external point is at distance d and radius is r, tangent length L = √(d² - r²).', 'If d = 13 cm and r = 5 cm, tangent length is ___ cm? (digit)', ['12']],
                        ['Supplementary Centre-External Angles', 'Angle between two tangents from P and angle subtended by radii at centre O sum to 180°.', 'If ∠APB = 70°, then central angle ∠AOB = ___°?', ['110']],
                        ['Centre Bisects External Angle', 'Line OP bisects both ∠APB and ∠AOB, and is perpendicular bisector of chord AB.', 'Line OP bisects the angle between the two ___?', ['tangents']],
                        ['Circumscribed Quadrilateral Property', 'If a quadrilateral ABCD circumscribes a circle, opposite sides sum equally: AB + CD = BC + AD.', 'In circumscribed ABCD, AB + CD equals BC + ___?', ['ad']],
                        ['Parallelogram Circumscribing Circle', 'A parallelogram circumscribing a circle must be a rhombus (all sides equal).', 'A parallelogram circumscribing a circle is always a ___?', ['rhombus']],
                        ['Concentric Circles Chord Property', 'In concentric circles, a chord of the larger circle touching the smaller circle is bisected at point of contact.', 'Point of contact ___ the chord of the larger circle?', ['bisects']],
                        ['Opposite Sides at Centre (Quad)', 'Opposite sides of a quadrilateral circumscribing a circle subtend supplementary angles (180°) at the centre.', 'Opposite sides subtend angles summing to ___° at the centre?', ['180']]
                    ]
                },
                {
                    ch: 'Ch 11: Areas Related to Circles',
                    agentId: 'ignis',
                    cards: [
                        ['Circumference & Area of Circle', 'Circumference = 2πr = πd | Area = πr².', 'Area of a circle of radius r is ___? (πr²)', ['πr²', 'pir^2', 'pi r^2']],
                        ['Length of an Arc of Sector', 'Length of an arc of sector with central angle θ is (θ / 360°) × 2πr.', 'Arc length formula multiplies 2πr by θ / ___?', ['360', '360°']],
                        ['Area of a Sector', 'Area of a sector with central angle θ is (θ / 360°) × πr².', 'Sector area formula multiplies πr² by θ / ___?', ['360', '360°']],
                        ['Sector Area via Arc Length', 'Area of sector = ½ × l × r, where l is arc length and r is radius.', 'Sector area in terms of arc length l and radius r is ½ × ___ × r?', ['l']],
                        ['Area of Major Sector', 'Area of major sector = πr² - Area of minor sector = ((360° - θ)/360°)πr².', 'Major sector angle equals 360° minus ___?', ['θ', 'theta']],
                        ['Area of Minor Segment', 'Area of minor segment = Area of minor sector - Area of corresponding triangle △OAB.', 'Segment area = Sector area minus area of ___?', ['triangle']],
                        ['Area of Major Segment', 'Area of major segment = πr² - Area of minor segment.', 'Major segment area = Circle area minus minor ___?', ['segment']],
                        ['Clock Minute Hand Angle per Minute', 'Minute hand sweeps 360° in 60 min ⇒ 6° per minute.', 'Angle swept by minute hand in 1 minute is ___°? (digit)', ['6', 'six']],
                        ['Clock Hour Hand Angle per Minute', 'Hour hand sweeps 360° in 12 hours (720 min) ⇒ 0.5° per minute (30° per hour).', 'Angle swept by hour hand in 1 hour is ___°? (digit)', ['30']],
                        ['Area of Quadrant', 'A quadrant has θ = 90°, so its area is (1/4)πr².', 'Central angle of a quadrant is ___°?', ['90']],
                        ['Equilateral Triangle Area (θ = 60°)', 'When θ = 60° in a sector, △OAB is equilateral with area (√3 / 4)r².', 'Area of equilateral triangle of side r is (√3 / ___)r²? (digit)', ['4', 'four']],
                        ['Right Triangle Area (θ = 90°)', 'When θ = 90° in a sector, △OAB is right-angled with area ½ r².', 'When θ = 90°, area of △OAB is ½ ___?', ['r²', 'r^2']],
                        ['Area of Circular Ring', 'Area between concentric circles of radii R and r is π(R² - r²) = π(R + r)(R - r).', 'Area of ring between radii R and r is π(R² - ___)?', ['r²', 'r^2']],
                        ['Wheel Revolutions Formula', 'Number of revolutions = Total distance travelled / Circumference (2πr).', 'Distance covered in 1 wheel revolution equals its ___?', ['circumference']],
                        ['Semicircle Perimeter Trap', 'Perimeter of a semicircle = πr + 2r (curved arc + diameter), NOT just πr.', 'Perimeter of semicircle includes πr plus diameter ___?', ['2r', 'd']]
                    ]
                },
                {
                    ch: 'Ch 12: Surface Areas & Volumes',
                    agentId: 'ignis',
                    cards: [
                        ['Cuboid SA & Volume', 'TSA = 2(lb + bh + hl) | CSA (4 walls) = 2(l + b)h | Volume = l × b × h.', 'Area of 4 walls of a room is 2(l + b)___?', ['h']],
                        ['Cube SA & Volume', 'TSA = 6a² | LSA = 4a² | Volume = a³.', 'Total surface area of a cube of edge a is ___a²? (digit)', ['6', 'six']],
                        ['Right Circular Cylinder', 'CSA = 2πrh | TSA = 2πr(r + h) | Volume = πr²h.', 'Curved surface area of a cylinder is 2π___?', ['rh']],
                        ['Right Circular Cone', 'Slant height l = √(r² + h²) | CSA = πrl | TSA = πr(r + l) | Volume = (1/3)πr²h.', 'Cone volume is ___ of cylinder volume with same r and h? (1/3)', ['1/3', 'one-third']],
                        ['Sphere SA & Volume', 'Surface Area = 4πr² | Volume = (4/3)πr³.', 'Surface area of a sphere of radius r is ___πr²? (digit)', ['4', 'four']],
                        ['Solid Hemisphere SA & Volume', 'CSA = 2πr² | TSA = 3πr² | Volume = (2/3)πr³.', 'Total surface area of a solid hemisphere is ___πr²? (digit)', ['3', 'three']],
                        ['Hollow Hemispherical Bowl', 'Open bowl has only curved surfaces (no flat circular lid): CSA = 2πr².', 'Curved surface area of a hemisphere is ___πr²? (digit)', ['2', 'two']],
                        ['Combined Solid Surface Area Rule', 'Add only visible outer curved/flat surfaces; do NOT include hidden joined faces.', 'Should hidden joined faces be added in combined TSA? (yes/no)', ['no']],
                        ['Combined Solid Volume Rule', 'Total volume of a combined solid equals the sum of volumes of its individual parts.', 'Combined volume equals ___ of individual volumes? (sum)', ['sum', 'addition']],
                        ['Hemispherical Depression on Cube', 'Remaining SA = 6a² - πr² (removed circle) + 2πr² (inner bowl) = 6a² + πr².', 'Carving a hemisphere from a cube increases TSA by ___?', ['πr²', 'pir^2', 'pi r^2']],
                        ['Hemisphere Surmounted on Cube', 'Visible SA = 6a² - πr² + 2πr² = 6a² + πr² (max diameter 2r = a).', 'Max diameter of hemisphere on cube of side a is ___?', ['a']],
                        ['Capsule (Cylinder + 2 Hemispheres)', 'Total SA = Cylinder CSA (2πrh) + 2 × Hemisphere CSA (2πr²) = 2πr(h + 2r).', 'Two hemispheres at ends of a cylinder together have CSA = ___πr²? (digit)', ['4', 'four']],
                        ['Conical Cavity in Cylinder', 'Remaining TSA = Cylinder CSA + Base area + Cone CSA = 2πrh + πr² + πrl.', 'Does hollowing a cone add cone CSA to remaining surface area? (yes/no)', ['yes']],
                        ['Water Flow Rate Volume', 'Volume flowing in time t = Cross-sectional area × Speed × Time.', 'Volume of water through pipe = Area × Speed × ___?', ['time', 't']],
                        ['Ice-Cream Cone + Hemisphere', 'Total volume = Cone volume (1/3 πr²h) + Hemisphere volume (2/3 πr³).', 'Volume of hemisphere is ___/3 πr³? (digit)', ['2', 'two']]
                    ]
                },
                {
                    ch: 'Ch 13: Statistics',
                    agentId: 'lyra',
                    cards: [
                        ['Class Mark Formula', 'Class mark (xᵢ) = (Upper class limit + Lower class limit) / 2.', 'Class mark of interval 10–20 is ___? (digit)', ['15']],
                        ['Direct Mean Formula', 'Mean (x̄) = Σfᵢxᵢ / Σfᵢ.', 'In direct mean, Σfᵢxᵢ is divided by ___?', ['Σfᵢ', 'n', 'sum of frequencies']],
                        ['Assumed Mean Formula', 'x̄ = a + (Σfᵢdᵢ / Σfᵢ), where deviation dᵢ = xᵢ - a.', 'In assumed mean method, dᵢ = xᵢ - ___?', ['a']],
                        ['Step-Deviation Mean Formula', 'x̄ = a + h × (Σfᵢuᵢ / Σfᵢ), where uᵢ = (xᵢ - a) / h.', 'In step-deviation, uᵢ = (xᵢ - a) / ___?', ['h']],
                        ['Modal Class Identification', 'The modal class is the class interval with the maximum frequency (f₁).', 'Modal class has the minimum or maximum frequency?', ['maximum', 'max']],
                        ['Mode Formula (Grouped Data)', 'Mode = l + [ (f₁ - f₀) / (2f₁ - f₀ - f₂) ] × h.', 'Denominator of mode formula is 2f₁ - f₀ - ___?', ['f2', 'f₂']],
                        ['Median Class Identification', 'Locate N/2 (where N = Σfᵢ); median class is the first class with cumulative frequency ≥ N/2.', 'Median class has cumulative frequency just greater than or equal to ___?', ['n/2']],
                        ['Median Formula (Grouped Data)', 'Median = l + [ (N/2 - cf) / f ] × h, where cf is cumulative frequency of preceding class.', 'In median formula, cf belongs to the median class or preceding class?', ['preceding']],
                        ['Empirical Relationship', '3 Median = Mode + 2 Mean ⇒ Mode = 3 Median - 2 Mean.', '3 Median = Mode + ___ Mean? (digit)', ['2', 'two']],
                        ['Continuous Interval Adjustment', 'For inclusive intervals (e.g., 1–10, 11–20), subtract 0.5 from lower limit and add 0.5 to upper limit.', 'Adjustment factor for gap of 1 between classes is ___? (0.5)', ['0.5', '1/2']],
                        ['Less-Than Cumulative Frequency', 'Less-than cf adds frequencies from top to bottom; last cf equals total N.', 'Last cumulative frequency equals total ___? (N)', ['n', 'Σfᵢ']],
                        ['Recovering Frequencies from Less-Than Table', 'f₁ = cf₁, and for k ≥ 2, fₖ = cfₖ - cfₖ₋₁.', 'From less-than cf table, f₂ = cf₂ - ___?', ['cf1', 'cf₁']],
                        ['Effect of Shifting Data on Mean', 'Adding constant k to every observation increases the mean by k.', 'If 5 is added to every observation, mean increases by ___? (digit)', ['5', 'five']],
                        ['Class Size (h)', 'Class size h = Upper limit - Lower limit of a continuous class interval.', 'Class size of 20–35 is ___? (digit)', ['15']],
                        ['Finding Missing Frequency (f)', 'Substitute given Mean/Median into its formula and solve the linear equation for missing f.', 'Missing frequency is found using given Mean or ___?', ['median']]
                    ]
                },
                {
                    ch: 'Ch 14: Probability',
                    agentId: 'kaelen',
                    cards: [
                        ['Theoretical Probability Formula', 'P(E) = Number of outcomes favourable to E / Total number of possible outcomes.', 'Denominator of P(E) is ___ possible outcomes?', ['total']],
                        ['Range of Probability', 'For any event E, 0 ≤ P(E) ≤ 1. Probability is never negative or > 1.', 'Can probability of an event be 1.05? (yes/no)', ['no']],
                        ['Sure (Certain) Event', 'An event guaranteed to happen has probability 1.', 'Probability of a sure event is ___? (digit)', ['1', 'one']],
                        ['Impossible Event', 'An event that cannot happen has probability 0.', 'Probability of an impossible event is ___? (digit)', ['0', 'zero']],
                        ['Complementary Events Identity', 'P(E) + P(not E) = 1 ⇒ P(not E) = 1 - P(E).', 'If P(E) = 0.37, then P(not E) = ___?', ['0.63']],
                        ['Elementary Events Sum', 'The sum of probabilities of all elementary events of an experiment is 1.', 'Sum of probabilities of all elementary events equals ___? (digit)', ['1', 'one']],
                        ['Single Coin Toss Sample Space', 'Outcomes: {H, T} (2 outcomes); P(H) = 1/2, P(T) = 1/2.', 'Total outcomes when tossing 1 coin is ___? (digit)', ['2', 'two']],
                        ['Two Coins Toss Sample Space', 'Outcomes: {HH, HT, TH, TT} (4 outcomes); P(at least 1 head) = 3/4.', 'Total outcomes when tossing 2 coins is ___? (digit)', ['4', 'four']],
                        ['Three Coins Toss Sample Space', 'Total outcomes = 2³ = 8; P(all 3 heads) = 1/8; P(at least 1 tail) = 7/8.', 'Total outcomes when tossing 3 coins is ___? (digit)', ['8', 'eight']],
                        ['Single Die Throw Outcomes', 'Outcomes: {1, 2, 3, 4, 5, 6}; primes {2,3,5} ⇒ P(prime) = 3/6 = 1/2.', 'Is 1 a prime number on a die? (yes/no)', ['no']],
                        ['Two Dice Throw Outcomes', 'Total outcomes = 6 × 6 = 36; doublet {(1,1)...(6,6)} has 6 outcomes ⇒ P(doublet) = 6/36 = 1/6.', 'Total outcomes when throwing two dice is ___? (digit)', ['36']],
                        ['Standard Deck Card Count', '52 cards: 26 red (13 Hearts, 13 Diamonds) + 26 black (13 Spades, 13 Clubs).', 'How many red cards are in a 52-card deck? (digit)', ['26']],
                        ['Face Cards in a Deck', '12 face cards: 4 Kings, 4 Queens, 4 Jacks (Aces are NOT face cards).', 'How many face cards are in a standard 52-card deck? (digit)', ['12']],
                        ['Leap Year 53 Sundays Trap', 'Leap year has 366 days = 52 weeks + 2 extra days (7 pairs); P(53 Sundays) = 2/7.', 'Probability of 53 Sundays in a leap year is ___/7? (digit)', ['2', 'two']],
                        ['Non-Leap Year 53 Sundays', 'Non-leap year has 365 days = 52 weeks + 1 extra day; P(53 Sundays) = 1/7.', 'Probability of 53 Sundays in a non-leap year is ___/7? (digit)', ['1', 'one']]
                    ]
                }
            ],
            science: [
                {
                    ch: 'Ch 01: Chemical Reactions',
                    agentId: 'lyra',
                    cards: [
                        ['Law of Conservation of Mass', 'Mass can neither be created nor destroyed in a chemical reaction, so equations must be balanced.', 'Balancing equations satisfies conservation of ___?', ['mass']],
                        ['Magnesium Ribbon Burning', '2Mg + O₂ → 2MgO (white dazzling flame forming white MgO powder); cleaned with sandpaper to remove oxide layer.', 'Colour of MgO ash formed on burning magnesium is ___?', ['white']],
                        ['Combination Reaction', 'Two or more reactants combine to form a single product, e.g., CaO + H₂O → Ca(OH)₂ + Heat (exothermic).', 'Slaking of quicklime (CaO + H₂O) is exothermic or endothermic?', ['exothermic']],
                        ['Thermal Decomposition of FeSO₄', '2FeSO₄(s) → Fe₂O₃(s) + SO₂(g) + SO₃(g); green crystals turn reddish-brown with burning sulphur smell.', 'Heating ferrous sulphate releases SO₂ and ___ gases?', ['so3', 'so₃']],
                        ['Thermal Decomposition of Pb(NO₃)₂', '2Pb(NO₃)₂(s) → 2PbO(s) + 4NO₂(g) + O₂(g); brown fumes of nitrogen dioxide (NO₂) evolve.', 'Colour of NO₂ fumes evolved on heating lead nitrate is ___?', ['brown']],
                        ['Electrolytic Decomposition of Water', '2H₂O(l) → 2H₂(g) + O₂(g); volume of H₂ at cathode is double that of O₂ at anode (2:1).', 'Volume ratio of H₂ to O₂ in electrolysis of water is ___:1? (digit)', ['2', 'two']],
                        ['Photolytic Decomposition (AgCl / AgBr)', '2AgCl(s) → 2Ag(s) + Cl₂(g) in sunlight; white AgCl turns grey; used in black-and-white photography.', 'White silver chloride turns ___ in sunlight?', ['grey', 'gray']],
                        ['Displacement Reaction', 'More reactive element displaces less reactive element: Fe(s) + CuSO₄(aq) → FeSO₄(aq) + Cu(s) (blue fades to pale green).', 'Iron nail in blue CuSO₄ turns solution pale ___?', ['green']],
                        ['Double Displacement & Precipitation', 'Exchange of ions forming an insoluble precipitate: Na₂SO₄ + BaCl₂ → BaSO₄↓ (white ppt) + 2NaCl.', 'Colour of BaSO₄ precipitate is ___?', ['white']],
                        ['Lead Iodide Yellow Precipitate', 'Pb(NO₃)₂(aq) + 2KI(aq) → PbI₂↓ (yellow precipitate) + 2KNO₃(aq).', 'Colour of lead iodide (PbI₂) precipitate is ___?', ['yellow']],
                        ['Oxidation vs Reduction', 'Oxidation: gain of O or loss of H; Reduction: loss of O or gain of H.', 'Gain of oxygen is called oxidation or reduction?', ['oxidation']],
                        ['Oxidising vs Reducing Agent', 'Substance reduced acts as oxidising agent; substance oxidised acts as reducing agent.', 'In CuO + H₂ → Cu + H₂O, which substance is oxidised? (H2)', ['h2', 'h₂', 'hydrogen']],
                        ['Respiration as Exothermic', 'C₆H₁₂O₆ + 6O₂ → 6CO₂ + 6H₂O + Energy; respiration releases energy so it is exothermic.', 'Is respiration exothermic or endothermic?', ['exothermic']],
                        ['Corrosion Examples', 'Rusting of iron (Fe₂O₃·xH₂O), black coating on silver (Ag₂S), green coating on copper (basic copper carbonate).', 'Black coating on tarnished silver is silver ___?', ['sulphide', 'sulfide', 'ag2s']],
                        ['Rancidity Prevention', 'Oxidation of fats/oils prevented by antioxidants, airtight containers, refrigeration, or flushing chips bags with Nitrogen.', 'Which inert gas flushes potato chips bags? (nitrogen)', ['nitrogen', 'n2']]
                    ]
                },
                {
                    ch: 'Ch 02: Acids, Bases & Salts',
                    agentId: 'lyra',
                    cards: [
                        ['Olfactory Indicators', 'Substances whose odour changes in acidic or basic media: onion, vanilla essence, and clove oil.', 'Name one olfactory indicator (onion/vanilla/clove):', ['onion', 'vanilla', 'clove']],
                        ['Acid + Metal Reaction', 'Acid + Active Metal → Salt + H₂(g); hydrogen gas burns with a pop sound.', 'Which gas burns with a pop sound? (hydrogen)', ['hydrogen', 'h2']],
                        ['Base + Zinc Reaction', '2NaOH + Zn → Na₂ZnO₂ (Sodium zincate) + H₂(g).', 'Salt formed when Zn reacts with NaOH is sodium ___?', ['zincate']],
                        ['Acid + Carbonate / Bicarbonate', 'Produces Salt + CO₂ + H₂O; CO₂ turns lime water milky due to insoluble CaCO₃.', 'Milky precipitate in lime water test is calcium ___?', ['carbonate', 'caco3']],
                        ['Excess CO₂ in Lime Water', 'Passing excess CO₂ dissolves CaCO₃ forming soluble calcium hydrogencarbonate Ca(HCO₃)₂ (milkiness disappears).', 'Excess CO₂ makes milky lime water become ___?', ['colourless', 'colorless', 'clear']],
                        ['Neutralisation Reaction', 'Acid + Base → Salt + Water (H⁺ + OH⁻ → H₂O), exothermic in nature.', 'Reaction between an acid and a base is called ___?', ['neutralisation', 'neutralization']],
                        ['Diluting Concentrated Acid', 'Always add acid slowly to water with constant stirring—never water to acid (prevents exothermic splashing).', 'Add acid to water or water to acid? (acid to water)', ['acid to water']],
                        ['pH Scale Range', 'pH < 7 is acidic, pH = 7 is neutral, pH > 7 is basic; lower pH means higher [H⁺].', 'Which is more acidic: pH 2 or pH 5? (2)', ['2', 'ph 2']],
                        ['Tooth Decay pH Threshold', 'Tooth enamel (calcium hydroxyapatite) corrodes when mouth pH falls below 5.5.', 'Tooth decay starts when mouth pH drops below ___? (5.5)', ['5.5']],
                        ['Antacid & Bee Sting Relief', 'Mild bases like Mg(OH)₂ (milk of magnesia) or baking soda neutralise excess stomach acid or methanoic acid stings.', 'Acid injected by bee or nettle sting is ___ acid?', ['methanoic', 'formic']],
                        ['Chlor-Alkali Process', '2NaCl(aq) + 2H₂O(l) → 2NaOH(aq) + Cl₂(g) [anode] + H₂(g) [cathode].', 'In chlor-alkali process, Cl₂ is released at which electrode? (anode/cathode)', ['anode']],
                        ['Bleaching Powder Preparation', 'Ca(OH)₂ + Cl₂ → CaOCl₂ + H₂O; used for disinfecting drinking water and bleaching cotton.', 'Chemical formula of bleaching powder is ___? (CaOCl2)', ['caocl2']],
                        ['Baking Soda & Baking Powder', 'NaHCO₃ (baking soda) + mild edible acid (tartaric acid) = baking powder; releases CO₂ making cake spongy.', 'Formula of baking soda is ___? (NaHCO3)', ['nahco3']],
                        ['Washing Soda Formula', 'Na₂CO₃·10H₂O (sodium carbonate decahydrate); removes permanent hardness of water.', 'How many water of crystallisation molecules are in washing soda? (digit)', ['10', 'ten']],
                        ['Plaster of Paris & Gypsum', 'CaSO₄·2H₂O (Gypsum) heated at 373 K → CaSO₄·½H₂O (Plaster of Paris) + 1½ H₂O.', 'Heating gypsum at ___ K produces Plaster of Paris?', ['373']]
                    ]
                },
                {
                    ch: 'Ch 03: Metals & Non-Metals',
                    agentId: 'orion',
                    cards: [
                        ['Physical Exceptions in Metals', 'Mercury is liquid at room temp; Na & K are soft; Ga & Cs melt on palm; Lead & Mercury are poor heat conductors.', 'Which metal is liquid at room temperature? (mercury)', ['mercury', 'hg']],
                        ['Physical Exceptions in Non-Metals', 'Bromine is liquid; Iodine is lustrous; Diamond is hardest natural substance; Graphite conducts electricity.', 'Which non-metal conducts electricity? (graphite)', ['graphite']],
                        ['Amphoteric Oxides', 'Metal oxides that react with both acids and bases to produce salt and water: Al₂O₃ and ZnO.', 'Name one amphoteric oxide (Al2O3 or ZnO):', ['al2o3', 'zno', 'aluminium oxide', 'zinc oxide']],
                        ['Anodising of Aluminium', 'Electrolytic formation of a thick protective oxide layer on aluminium to resist corrosion.', 'Anodising forms a thick protective oxide layer on which metal? (aluminium)', ['aluminium', 'aluminum']],
                        ['Reaction with Cold / Hot / Steam Water', 'Na/K react violently with cold water; Mg reacts with hot water; Al/Fe/Zn react only with steam.', 'Magnesium reacts with cold water or hot water?', ['hot', 'hot water']],
                        ['Dilute HNO₃ Hydrogen Exception', 'HNO₃ is a strong oxidising agent and oxidises H₂ to H₂O, except with very dilute HNO₃ + Mg or Mn.', 'Which two metals evolve H₂ with very dilute HNO₃? (Mg and Mn)', ['mg and mn', 'magnesium and manganese', 'mg, mn']],
                        ['Aqua Regia Composition', 'Freshly prepared mixture of concentrated HCl and concentrated HNO₃ in ratio 3 : 1; dissolves gold & platinum.', 'Ratio of conc. HCl to conc. HNO₃ in aqua regia is ___:1? (digit)', ['3', 'three']],
                        ['Reactivity Series Order', 'K > Na > Ca > Mg > Al > Zn > Fe > Pb > [H] > Cu > Hg > Ag > Au.', 'Which is more reactive: Zinc or Copper? (zinc)', ['zinc', 'zn']],
                        ['Ionic Compound Properties', 'High melting/boiling points (strong electrostatic attraction), soluble in water, conduct electricity only in molten/aqueous state.', 'Do solid ionic compounds conduct electricity? (yes/no)', ['no']],
                        ['Roasting vs Calcination', 'Roasting heats sulphide ores in excess air; Calcination heats carbonate ores in limited air.', 'Which process heats carbonate ores in limited air? (calcination)', ['calcination']],
                        ['Thermit Reaction', 'Fe₂O₃(s) + 2Al(s) → 2Fe(l) + Al₂O₃(s) + Heat; used to join railway tracks.', 'Which metal reduces Fe₂O₃ in the thermit reaction? (aluminium)', ['aluminium', 'aluminum', 'al']],
                        ['Electrolytic Refining of Copper', 'Impure Cu = Anode, Pure thin Cu strip = Cathode, Acidified CuSO₄ = Electrolyte; anode mud collects below anode.', 'In electrolytic refining, pure metal deposits at anode or cathode?', ['cathode']],
                        ['Galvanisation', 'Coating steel and iron with a thin layer of zinc to prevent rusting even if scratched.', 'Galvanisation coats iron with which metal? (zinc)', ['zinc', 'zn']],
                        ['Alloys: Brass, Bronze & Solder', 'Brass (Cu + Zn), Bronze (Cu + Sn), Solder (Pb + Sn — low melting point for welding wires).', 'Solder is an alloy of lead and ___? (tin)', ['tin', 'sn']],
                        ['22-Carat Gold Composition', '24-carat gold is soft; 22-carat gold contains 22 parts pure gold + 2 parts copper or silver.', 'How many parts pure gold are in 22-carat gold? (digit)', ['22']]
                    ]
                },
                {
                    ch: 'Ch 04: Carbon & its Compounds',
                    agentId: 'orion',
                    cards: [
                        ['Catenation & Tetravalency', 'Carbon forms covalent bonds because C⁴⁺/C⁴⁻ require too much energy; self-linking ability is catenation.', 'Self-linking property of carbon atoms is called ___?', ['catenation']],
                        ['Allotropes of Carbon', 'Diamond (rigid 3D tetrahedral, insulator), Graphite (hexagonal layers, conductor), Buckminsterfullerene (C₆₀ football shape).', 'How many carbon atoms are in Buckminsterfullerene? (digit)', ['60']],
                        ['Alkane, Alkene & Alkyne Formulas', 'Alkanes: CₙH₂ₙ₊₂ | Alkenes: CₙH₂ₙ | Alkynes: CₙH₂ₙ₋₂.', 'General formula of alkenes is ___? (CnH2n)', ['cnh2n']],
                        ['Homologous Series Difference', 'Consecutive members of a homologous series differ by a -CH₂- unit and 14 u molecular mass.', 'Molecular mass difference between consecutive homologues is ___ u? (digit)', ['14']],
                        ['Functional Group Suffixes', 'Alcohol (-ol), Aldehyde (-al), Ketone (-one), Carboxylic acid (-oic acid).', 'IUPAC suffix for ketone functional group is -___?', ['one']],
                        ['Structural Isomers of Butane & Pentane', 'Butane (C₄H₁₀) has 2 isomers; Pentane (C₅H₁₂) has 3 isomers.', 'How many structural isomers does butane (C₄H₁₀) have? (digit)', ['2', 'two']],
                        ['Clean vs Sooty Flame', 'Saturated hydrocarbons burn with clean blue flame; unsaturated burn with yellow sooty flame.', 'Unsaturated hydrocarbons burn with a yellow ___ flame?', ['sooty']],
                        ['Oxidation of Ethanol', 'CH₃CH₂OH + Alkaline KMnO₄ (or Acidified K₂Cr₂O₇) + Heat → CH₃COOH (ethanoic acid).', 'Alkaline KMnO₄ oxidises ethanol to ___ acid?', ['ethanoic', 'acetic']],
                        ['Addition Reaction (Hydrogenation)', 'Unsaturated vegetable oils + H₂ (Ni/Pd catalyst) → Saturated vegetable ghee.', 'Catalyst used in hydrogenation of vegetable oils is ___? (nickel)', ['nickel', 'ni', 'palladium']],
                        ['Substitution Reaction', 'CH₄ + Cl₂ → CH₃Cl + HCl in presence of sunlight.', 'Methane reacts with chlorine in presence of ___?', ['sunlight']],
                        ['Ethanol + Sodium Reaction', '2Na + 2CH₃CH₂OH → 2CH₃CH₂ONa (Sodium ethoxide) + H₂(g).', 'Gas evolved when sodium reacts with ethanol is ___?', ['hydrogen', 'h2']],
                        ['Dehydration of Ethanol', 'CH₃CH₂OH heated at 443 K with excess conc. H₂SO₄ → CH₂=CH₂ (ethene) + H₂O.', 'Dehydration of ethanol at 443 K forms ___?', ['ethene']],
                        ['Glacial Acetic Acid', 'Pure ethanoic acid freezes at 290 K during winter into ice-like crystals, called glacial acetic acid.', 'Freezing point of pure ethanoic acid is ___ K?', ['290']],
                        ['Esterification vs Saponification', 'Acid + Alcohol → Ester + H₂O (sweet smell); Ester + NaOH → Soap + Alcohol (saponification).', 'Alkaline hydrolysis of an ester to make soap is called ___?', ['saponification']],
                        ['Soap Micelle & Hard Water Scum', 'Soap hydrophobic tail traps oil while hydrophilic ionic head faces water; Ca²⁺/Mg²⁺ in hard water form insoluble scum (detergents do not).', 'Which part of soap molecule attaches to oil/dirt? (hydrophobic tail)', ['hydrophobic', 'tail']]
                    ]
                },
                {
                    ch: 'Ch 05: Life Processes',
                    agentId: 'lyra',
                    cards: [
                        ['Photosynthesis Equation & Steps', '6CO₂ + 12H₂O → C₆H₁₂O₆ + 6O₂ + 6H₂O; light absorption, water splitting, and CO₂ reduction to carbohydrate.', 'Oxygen released in photosynthesis comes from CO₂ or H₂O?', ['h2o', 'water']],
                        ['Guard Cells & Stomata', 'Guard cells swell when water enters (stomata open) and shrink when water leaves (stomata close).', 'Opening and closing of stomatal pore is controlled by ___ cells?', ['guard']],
                        ['Salivary Amylase Function', 'Salivary amylase (ptyalin) in mouth breaks down complex starch into simple sugars.', 'Salivary amylase digests which nutrient? (starch)', ['starch']],
                        ['Gastric Juice Components', 'HCl (acidic medium for pepsin & kills germs), Pepsin (digests protein), Mucus (protects stomach lining).', 'Which gastric enzyme digests proteins? (pepsin)', ['pepsin']],
                        ['Bile Juice & Emulsification', 'Bile from liver makes chyme alkaline for pancreatic enzymes and emulsifies large fat globules.', 'Bile breaks large fat globules into smaller globules by ___?', ['emulsification']],
                        ['Pancreatic & Intestinal Enzymes', 'Trypsin (proteins), Lipase (emulsified fats); intestinal juice converts proteins→amino acids, carbs→glucose, fats→fatty acids + glycerol.', 'Villi in small intestine increase surface area for ___?', ['absorption']],
                        ['Three Pyruvate Breakdown Pathways', 'Yeast (anaerobic): Ethanol + CO₂; Muscle (lack of O₂): Lactic acid; Mitochondria (aerobic): CO₂ + H₂O + 38 ATP.', 'Aerobic breakdown of pyruvate takes place in ___?', ['mitochondria']],
                        ['ATP Energy Currency', 'Breaking terminal phosphate bond of ATP releases ~30.5 kJ/mol of energy.', 'Energy released per mole of ATP is ___ kJ/mol? (30.5)', ['30.5']],
                        ['Alveoli & Haemoglobin', 'Alveoli maximize gas exchange surface; haemoglobin in RBCs carries O₂ while CO₂ dissolves mainly in blood plasma.', 'Respiratory pigment in human RBCs is ___?', ['haemoglobin', 'hemoglobin']],
                        ['Double Circulation in Humans', 'Blood passes through heart twice per cycle: Pulmonary (heart→lungs→heart) and Systemic (heart→body→heart); prevents mixing of oxygenated & deoxygenated blood.', 'Left side of human heart holds oxygenated or deoxygenated blood?', ['oxygenated']],
                        ['Arteries vs Veins vs Platelets', 'Arteries carry blood away from heart (thick elastic walls, no valves); Veins have valves; Platelets clot blood at injuries.', 'Which blood vessels possess valves to prevent backflow? (veins)', ['veins']],
                        ['Lymph (Tissue Fluid)', 'Colourless fluid containing less protein than plasma; carries digested fat from intestine and drains excess tissue fluid.', 'Lymph carries digested ___ from the intestine?', ['fat', 'fats']],
                        ['Xylem vs Phloem Transport', 'Xylem conducts water/minerals upwards (transpiration pull + root pressure); Phloem translocates sucrose/amino acids bidirectionally using ATP.', 'Upward suction pull of water in plants is driven by ___?', ['transpiration']],
                        ['Nephron Filtration & Reabsorption', 'Bowman’s capsule + glomerulus filter blood; tubule selectively reabsorbs glucose, amino acids, salts, and water.', 'Structural and functional filtration unit of kidney is ___?', ['nephron']],
                        ['Plant Excretion Mechanisms', 'Plants excrete O₂/CO₂ via stomata, excess water by transpiration, and store wastes in vacuoles, shedding leaves, resins, and gums.', 'Gums and resins in old plants are stored in old ___?', ['xylem']]
                    ]
                },
                {
                    ch: 'Ch 06: Control & Coordination',
                    agentId: 'vespera',
                    cards: [
                        ['Neuron Impulse Pathway', 'Dendrite → Cell body (Cyton) → Axon → Nerve ending → Synapse (chemical neurotransmitter transmission).', 'Gap between two neurons is called a ___?', ['synapse']],
                        ['Reflex Arc Pathway', 'Receptor → Sensory neuron → Spinal cord (Relay neuron) → Motor neuron → Effector (muscle/gland).', 'Reflex arcs are primarily formed in the ___ cord?', ['spinal']],
                        ['Forebrain (Cerebrum)', 'Main thinking part of brain; controls voluntary actions, memory, intelligence, and sensory reception.', 'Which part of brain is the main thinking centre? (forebrain/cerebrum)', ['forebrain', 'cerebrum']],
                        ['Midbrain & Hindbrain Parts', 'Hindbrain has Cerebellum (posture & balance), Pons (respiration relay), and Medulla (involuntary BP, salivation, vomiting).', 'Which hindbrain part maintains body posture and balance? (cerebellum)', ['cerebellum']],
                        ['Medulla Oblongata Functions', 'Controls involuntary actions like blood pressure, salivation, heartbeat, and vomiting.', 'Involuntary actions like salivation and vomiting are controlled by ___?', ['medulla']],
                        ['Protection of CNS', 'Brain is protected inside bony cranium + 3 meninges + cerebrospinal fluid (CSF); spinal cord inside vertebral column.', 'Fluid cushioning the brain against mechanical shocks is ___ fluid?', ['cerebrospinal', 'csf']],
                        ['Tropic vs Nastic Movements', 'Tropic movements are directional growth responses (phototropism, geotropism, hydrotropism, chemotropism); Nastic (Mimosa) are non-directional turgor changes.', 'Growth of pollen tube toward ovule is an example of ___?', ['chemotropism']],
                        ['Auxin & Phototropism', 'Auxin diffuses toward the shady side of shoot tips, stimulating cell elongation so shoot bends toward light.', 'Auxin accumulates on the illuminated or shady side of a shoot?', ['shady']],
                        ['Plant Growth Hormones', 'Auxin (cell elongation), Gibberellins (stem growth), Cytokinins (cell division in fruits/seeds), Abscisic Acid (inhibits growth, wilting).', 'Which plant hormone inhibits growth and causes leaf wilting? (abscisic acid)', ['abscisic acid', 'aba']],
                        ['Thyroxine & Goitre', 'Thyroid gland needs iodine to make thyroxine (regulates carbohydrate, protein, fat metabolism); deficiency causes goitre.', 'Deficiency of iodine in diet causes which disease? (goitre)', ['goitre', 'goiter']],
                        ['Growth Hormone & Pituitary', 'Pituitary gland secretes Growth Hormone; deficiency causes dwarfism, excess causes gigantism.', 'Pituitary gland is located just below which brain region? (hypothalamus)', ['hypothalamus']],
                        ['Insulin & Diabetes', 'Pancreas secretes insulin to lower blood glucose; deficiency causes diabetes mellitus.', 'Which hormone lowers blood sugar levels? (insulin)', ['insulin']],
                        ['Adrenaline Fight-or-Flight', 'Adrenal gland secretes adrenaline during stress, increasing heart rate, breathing, and blood flow to skeletal muscles.', 'Emergency fight-or-flight hormone is ___?', ['adrenaline']],
                        ['Testosterone & Oestrogen', 'Testes secrete testosterone (male puberty); Ovaries secrete oestrogen (female puberty & menstrual cycle).', 'Female sex hormone secreted by ovaries is ___?', ['oestrogen', 'estrogen']],
                        ['Feedback Mechanism', 'Hormone timing and amount are regulated by feedback loops (e.g., rising blood sugar triggers insulin release).', 'Secretion of hormones is regulated by ___ mechanism?', ['feedback']]
                    ]
                },
                {
                    ch: 'Ch 07: How Organisms Reproduce',
                    agentId: 'vespera',
                    cards: [
                        ['Role of DNA Copying', 'DNA replication creates blueprints for proteins; slight variations during copying drive evolution and species survival.', 'Minor errors during DNA copying generate ___?', ['variation', 'variations']],
                        ['Binary vs Multiple Fission', 'Amoeba divides in any plane; Leishmania divides longitudinally; Plasmodium (malaria) undergoes multiple fission.', 'Which organism causes kala-azar and divides longitudinally? (leishmania)', ['leishmania']],
                        ['Fragmentation vs Regeneration', 'Spirogyra breaks into fragments on maturation; Planaria and Hydra regenerate whole bodies via specialised cells.', 'Is regeneration identical to reproduction in all organisms? (yes/no)', ['no']],
                        ['Budding in Hydra & Yeast', 'Outgrowth (bud) develops via repeated cell division at a specific site and detaches when mature.', 'Hydra reproduces asexually by regeneration and ___?', ['budding']],
                        ['Vegetative Propagation Benefits', 'Plants grown from roots/stems/leaves bear flowers/fruits earlier and produce genetically identical clones.', 'Bryophyllum propagates vegetatively through notches on its ___?', ['leaves', 'leaf']],
                        ['Spore Formation in Rhizopus', 'Sporangia produce thick-walled spores that survive unfavourable conditions until landing on moist bread.', 'Thick-walled reproductive structures in Rhizopus are called ___?', ['spores']],
                        ['Flower Parts (Bisexual vs Unisexual)', 'Stamen (anther + filament) is male; Pistil/Carpel (stigma + style + ovary) is female; papaya/watermelon are unisexual.', 'Name a unisexual flower plant (papaya or watermelon):', ['papaya', 'watermelon']],
                        ['Pollination vs Fertilisation', 'Pollination transfers pollen from anther to stigma; Double fertilisation fuses male gamete with egg (zygote) and polar nuclei (endosperm).', 'After fertilisation, ovule becomes seed and ovary becomes ___?', ['fruit']],
                        ['Seed Germination Parts', 'Plumule develops into future shoot, Radicle develops into future root, Cotyledons store food.', 'Which part of embryo develops into the root? (radicle)', ['radicle']],
                        ['Male Reproductive System', 'Testes in scrotum (2–2.5°C cooler for sperm) → Vas deferens → Seminal vesicle & Prostate fluid → Urethra.', 'Why are testes located outside abdominal cavity in scrotum? (lower temperature)', ['temperature', 'lower temperature']],
                        ['Female Reproductive System', 'Ovaries release egg → Oviduct/Fallopian tube (site of fertilisation) → Uterus (implantation) → Cervix & Vagina.', 'Where does fertilisation occur in human females? (oviduct/fallopian tube)', ['oviduct', 'fallopian tube']],
                        ['Placenta Function', 'Disc-shaped tissue embedded in uterine wall with villi; supplies glucose & O₂ to embryo and removes wastes.', 'Embryo gets nutrition from mother’s blood via ___?', ['placenta']],
                        ['Menstruation Cycle', 'If egg is not fertilised, thick spongy uterine lining breaks down and discharges as blood/mucus for 2–8 days.', 'Menstruation occurs when the egg is not ___?', ['fertilised', 'fertilized']],
                        ['Contraceptive Methods', 'Mechanical barrier (condoms — also prevents STDs), Hormonal pills (prevent ovulation), IUCD (Copper-T), Surgical (vasectomy/tubectomy).', 'Which contraceptive method also protects against STDs? (condom)', ['condom', 'condoms']],
                        ['Sexually Transmitted Diseases (STDs)', 'Bacterial: Gonorrhoea, Syphilis; Viral: Warts, HIV-AIDS.', 'Name one bacterial STD (gonorrhoea or syphilis):', ['gonorrhoea', 'syphilis']]
                    ]
                },
                {
                    ch: 'Ch 08: Heredity',
                    agentId: 'kaelen',
                    cards: [
                        ['Heredity vs Variation', 'Heredity is transmission of traits from parents to offspring; sexual reproduction generates maximum variation.', 'Which mode of reproduction produces greater variation? (sexual)', ['sexual']],
                        ['Mendel’s Pea Plant Contrasting Traits', '7 pairs: Tall/Dwarf, Round/Wrinkled seed, Yellow/Green seed, Purple/White flower, Inflated/Constricted pod, Green/Yellow pod, Axial/Terminal flower.', 'Which seed shape was dominant in Mendel’s pea plants? (round)', ['round']],
                        ['Law of Dominance', 'In a heterozygous pair (Tt), the dominant allele (T) expresses itself while the recessive allele (t) stays masked.', 'In Tt pea plant, which allele is recessive? (t)', ['t']],
                        ['Monohybrid Cross F₁ & F₂ Ratios', 'F₁: 100% Tall (Tt); F₂ Phenotypic ratio = 3 Tall : 1 Dwarf; F₂ Genotypic ratio = 1 TT : 2 Tt : 1 tt.', 'Monohybrid F₂ phenotypic ratio is ___:1? (digit)', ['3', 'three']],
                        ['Monohybrid F₂ Genotypic Ratio', '1 homozygous tall (TT) : 2 heterozygous tall (Tt) : 1 homozygous dwarf (tt).', 'Monohybrid F₂ genotypic ratio is 1 : ___ : 1? (digit)', ['2', 'two']],
                        ['Law of Segregation', 'Allele pairs separate (segregate) during gamete formation so each gamete carries only one allele.', 'How many alleles of a gene does each gamete receive? (digit)', ['1', 'one']],
                        ['Dihybrid Cross F₂ Phenotypic Ratio', 'Round Yellow (9) : Round Green (3) : Wrinkled Yellow (3) : Wrinkled Green (1) = 9 : 3 : 3 : 1.', 'Dihybrid F₂ phenotypic ratio is 9 : 3 : 3 : ___? (digit)', ['1', 'one']],
                        ['Law of Independent Assortment', 'Different pairs of traits (e.g., seed shape and seed colour) assort independently during gamete formation, creating new combinations.', 'New combinations like Round-Green prove ___ assortment?', ['independent']],
                        ['Recessive Trait Expression Rule', 'A recessive trait (like tt or wrinkled seed) expresses only when both alleles are recessive.', 'Can a recessive trait express in heterozygous Tt? (yes/no)', ['no']],
                        ['Genes & Protein Synthesis', 'A gene is a functional DNA segment coding for a specific enzyme/protein that controls a trait (e.g., plant height hormone).', 'Section of DNA providing information for one protein is a ___?', ['gene']],
                        ['Chromosome Number Restoration', 'Germ cells undergo meiosis to halve chromosomes (23 in humans); fertilisation restores diploid number (46).', 'How many chromosomes are in a human gamete? (digit)', ['23']],
                        ['Human Sex Chromosomes', 'Females have XX (homogametic, all ova carry X); Males have XY (heterogametic, 50% sperm carry X, 50% carry Y).', 'Which parent determines the biological sex of a human child? (father)', ['father', 'male']],
                        ['Probability of Boy or Girl', '50% chance of XX (girl) and 50% chance of XY (boy) in every pregnancy.', 'Probability of inheriting Y chromosome from father is ___%? (50)', ['50', '50%']],
                        ['Environmental Sex Determination', 'In some reptiles (like turtles/crocodiles), incubation temperature of fertilised eggs determines sex.', 'In turtles, sex is determined by incubation ___?', ['temperature']],
                        ['Acquired vs Inherited Traits', 'Acquired traits (bodybuilding, low weight from starvation) do not alter germ-cell DNA and are not inherited.', 'Are acquired traits inherited by offspring? (yes/no)', ['no']]
                    ]
                },
                {
                    ch: 'Ch 09: Light — Reflection & Refraction',
                    agentId: 'lyra',
                    cards: [
                        ['Laws of Reflection', '1) ∠i = ∠r; 2) Incident ray, reflected ray, and normal at point of incidence lie in the same plane.', 'If incident ray makes 30° with mirror surface, ∠i = ___°?', ['60']],
                        ['Plane Mirror Image Properties', 'Virtual, erect, same size, laterally inverted, and image distance equals object distance.', 'Is a plane mirror image real or virtual?', ['virtual']],
                        ['Radius of Curvature & Focal Length', 'For spherical mirrors of small aperture, R = 2f ⇒ f = R / 2.', 'If R = 32 cm, focal length f = ___ cm? (digit)', ['16']],
                        ['Concave Mirror Image Cases', 'Real & inverted for all positions except between P and F (where image is virtual, erect, and magnified).', 'Where is object placed for a concave mirror to form a virtual image? (between P and F)', ['p and f', 'between p and f', 'focus and pole']],
                        ['Convex Mirror Image Properties', 'Always forms a virtual, erect, and diminished image between P and F; used as rear-view mirrors for wide field of view.', 'Rear-view mirrors in vehicles use concave or convex mirror?', ['convex']],
                        ['Mirror Formula', '1/f = 1/v + 1/u (Note the PLUS sign between 1/v and 1/u).', 'Sign between 1/v and 1/u in mirror formula is plus or minus?', ['plus', '+']],
                        ['Mirror Magnification Formula', 'm = h′/h = -v/u; negative m means real & inverted, positive m means virtual & erect.', 'If m = -2.5 for a mirror, image is real or virtual?', ['real']],
                        ['Cartesian Sign Convention', 'Object distance u is always negative; concave f is negative; convex f is positive.', 'Focal length of a concave mirror/lens is positive or negative?', ['negative', '-']],
                        ['Snell’s Law of Refraction', 'sin i / sin r = constant = n₂₁ (refractive index of medium 2 with respect to medium 1).', 'Ratio sin i / sin r is given by ___ law?', ['snell', 'snells']],
                        ['Absolute Refractive Index', 'n = c / v (speed of light in vacuum 3×10⁸ m/s divided by speed in medium); diamond has highest n = 2.42.', 'Refractive index of diamond is ___? (2.42)', ['2.42']],
                        ['Optically Denser vs Rarer Bending', 'Rarer to denser bends TOWARD normal; denser to rarer bends AWAY from normal.', 'Light going from water to air bends toward or away from normal?', ['away']],
                        ['Rectangular Glass Slab Displacement', 'Emergent ray is parallel to incident ray (∠i = ∠e) because equal opposite bending occurs at parallel faces, causing lateral shift.', 'In a glass slab, angle of emergence equals angle of ___?', ['incidence', 'i']],
                        ['Lens Formula', '1/f = 1/v - 1/u (Note the MINUS sign between 1/v and 1/u).', 'Sign between 1/v and 1/u in lens formula is plus or minus?', ['minus', '-']],
                        ['Lens Magnification Formula', 'm = h′/h = +v/u; concave lens always forms virtual, erect, diminished image (0 < m < +1).', 'Which lens always forms a diminished virtual image? (concave)', ['concave']],
                        ['Power of a Lens & Combination', 'P = 1 / f (f in metres), SI unit Dioptre (D); net power of lenses in contact P = P₁ + P₂.', 'Focal length of a -2.5 D lens is ___ cm? (-40)', ['-40', '-40 cm']]
                    ]
                },
                {
                    ch: 'Ch 10: Human Eye & Colourful World',
                    agentId: 'vespera',
                    cards: [
                        ['Cornea, Iris & Pupil', 'Cornea does most refraction; Iris controls pupil size; Pupil regulates amount of light entering eye; Retina forms real inverted image.', 'Which part controls the size of the pupil? (iris)', ['iris']],
                        ['Power of Accommodation', 'Ciliary muscles adjust eye lens focal length; Near point = 25 cm, Far point = infinity for normal eye.', 'Least distance of distinct vision for a normal young adult is ___ cm? (digit)', ['25']],
                        ['Myopia (Near-Sightedness)', 'Can see near objects clearly, distant objects blurry; image forms IN FRONT of retina; corrected using concave lens.', 'Myopia is corrected using a ___ lens?', ['concave']],
                        ['Hypermetropia (Far-Sightedness)', 'Can see distant objects clearly, near objects blurry; image forms BEHIND retina; corrected using convex lens.', 'Hypermetropia is corrected using a ___ lens?', ['convex']],
                        ['Presbyopia & Bifocal Lenses', 'Weakening ciliary muscles & lens flexibility with age; corrected using bifocal lenses (upper concave, lower convex).', 'Lower part of a bifocal lens is concave or convex?', ['convex']],
                        ['Dispersion of White Light', 'Splitting of white light into VIBGYOR by a glass prism because different colours bend at different angles (violet bends most, red least).', 'Which colour bends the least through a glass prism? (red)', ['red']],
                        ['Newton’s Recombination Experiment', 'Placing a second identical inverted prism recombines the spectrum back into white light.', 'How is the second prism placed to recombine spectrum into white light? (inverted)', ['inverted']],
                        ['Rainbow Formation', 'Natural spectrum formed opposite the sun by refraction, internal reflection, and dispersion in water droplets.', 'Rainbow is always formed in a direction ___ to the sun?', ['opposite']],
                        ['Atmospheric Refraction: Twinkling Stars', 'Starlight undergoes continuous refraction through changing air density; stars act as point sources so apparent brightness fluctuates (planets do not twinkle).', 'Why do planets not twinkle? (extended sources)', ['extended', 'closer']],
                        ['Advance Sunrise & Delayed Sunset', 'Atmospheric refraction bends sunlight above the horizon, making sun visible 2 min early and 2 min late (+4 min total).', 'Total extra daylight from advance sunrise & delayed sunset is ___ minutes? (digit)', ['4', 'four']],
                        ['Tyndall Effect', 'Scattering of a light beam by colloidal particles (smoke, mist, canopy sunlight); colour depends on scatterer size.', 'Scattering of light by colloidal particles is called ___ effect?', ['tyndall']],
                        ['Why Sky Appears Blue', 'Fine air molecules scatter shorter blue wavelengths ~16× more strongly than longer red wavelengths.', 'Which colour scatters more strongly in the atmosphere: red or blue?', ['blue']],
                        ['Sky Colour for Astronauts', 'In space there is no atmosphere to scatter light, so the sky appears dark/black to astronauts.', 'What colour does the sky appear to an astronaut in space? (black/dark)', ['black', 'dark']],
                        ['Red Danger Signals', 'Red light has the longest wavelength, so it is least scattered by fog or smoke and travels farthest.', 'Why are danger signals red? (least scattered)', ['least scattered', 'longest wavelength']],
                        ['Angle of Deviation in Prism', 'Angle between incident ray and emergent ray in a prism is called angle of deviation (∠D).', 'Angle between incident ray and emergent ray in a prism is angle of ___?', ['deviation']]
                    ]
                },
                {
                    ch: 'Ch 11: Electricity',
                    agentId: 'kaelen',
                    cards: [
                        ['Electric Current & Charge', 'I = Q / t, where Q = n × e (e = 1.6 × 10⁻¹⁹ C); 1 Ampere = 1 Coulomb / 1 Second; measured by series Ammeter.', 'How is an ammeter connected in a circuit? (series/parallel)', ['series']],
                        ['Potential Difference & Voltmeter', 'V = W / Q; 1 Volt = 1 Joule / 1 Coulomb; measured by parallel Voltmeter (high resistance).', 'How is a voltmeter connected across a component? (series/parallel)', ['parallel']],
                        ['Ohm’s Law & V-I Graph', 'At constant temperature, V ∝ I ⇒ V = IR; slope of V-I graph (V on y-axis) gives Resistance R.', 'Slope of V-I graph (V on y-axis) equals ___?', ['resistance', 'r']],
                        ['Factors Affecting Resistance', 'R = ρ (l / A); directly proportional to length l, inversely proportional to area A, depends on material & temperature.', 'If wire length is doubled at same area, resistance becomes ___ times? (digit)', ['2', 'two']],
                        ['Stretching Wire Resistance Trap', 'If a wire is stretched to n times its length (volume constant, area becomes A/n), new resistance R′ = n²R.', 'Stretching a wire to double its length makes resistance ___ times? (digit)', ['4', 'four']],
                        ['Resistivity (ρ) Property', 'SI unit is ohm-metre (Ω·m); depends ONLY on material and temperature—independent of length or thickness.', 'Does resistivity change if wire length is doubled? (yes/no)', ['no']],
                        ['Alloys in Heating Devices', 'Alloys like Nichrome have high resistivity and do not oxidise (burn) readily at high temperatures.', 'Which alloy is commonly used in electric iron heating elements? (nichrome)', ['nichrome']],
                        ['Resistors in Series', 'Same current I flows through all; V = V₁ + V₂ + V₃; Rₛ = R₁ + R₂ + R₃ (greater than largest individual resistor).', 'In a series circuit, which quantity remains same in all resistors? (current)', ['current', 'i']],
                        ['Resistors in Parallel', 'Same potential difference V across all; I = I₁ + I₂ + I₃; 1/Rₚ = 1/R₁ + 1/R₂ + 1/R₃ (smaller than smallest resistor).', 'In a parallel circuit, which quantity remains same across branches? (voltage/potential difference)', ['voltage', 'potential difference', 'v']],
                        ['Why Domestic Wiring is Parallel', 'Each appliance gets full 220V, independent on/off switches, and total circuit resistance stays low.', 'Household circuits are wired in series or parallel?', ['parallel']],
                        ['Joule’s Law of Heating', 'H = I²Rt = VIt = (V²/R)t; heat is proportional to I², R, and t.', 'In Joule’s law H = I²Rt, heat is proportional to which power of current? (2/square)', ['2', 'square', 'i²']],
                        ['Electric Bulb & Fuse', 'Tungsten filament (melting point 3380°C) filled with inert N₂/Ar; Fuse wire has low melting point and connects in series with live wire.', 'Which gas fills electric bulbs to prolong tungsten filament life? (nitrogen/argon)', ['nitrogen', 'argon']],
                        ['Electric Power Formulas', 'P = VI = I²R = V²/R; SI unit is Watt (1 W = 1 V × 1 A).', 'SI unit of electric power is ___?', ['watt', 'w']],
                        ['Commercial Unit of Energy (kWh)', '1 kilowatt-hour (1 unit) = 1000 W × 3600 s = 3.6 × 10⁶ Joules.', '1 kWh equals ___ × 10⁶ Joules? (3.6)', ['3.6']],
                        ['Bulb Brightness Comparison', 'In series (same I), higher R bulb glows brighter (P = I²R); in parallel (same V), lower R (higher rated W) bulb glows brighter (P = V²/R).', 'In parallel across 220V, which bulb glows brighter: 100W or 60W? (100W)', ['100w', '100']]
                    ]
                },
                {
                    ch: 'Ch 12: Magnetic Effects of Current',
                    agentId: 'ignis',
                    cards: [
                        ['Magnetic Field Lines Properties', 'Emerge from North to South outside magnet (South to North inside), form closed continuous curves, never intersect, crowding shows strength.', 'Do magnetic field lines ever intersect each other? (yes/no)', ['no']],
                        ['Oersted’s Discovery', 'A current-carrying conductor produces a magnetic field around it, deflecting a nearby compass needle.', 'Who discovered that electric current produces a magnetic field? (oersted)', ['oersted']],
                        ['Right-Hand Thumb Rule', 'Point right thumb in direction of current; curled fingers show direction of concentric magnetic field lines.', 'Which rule gives magnetic field direction around a straight wire? (right-hand thumb rule)', ['right-hand thumb rule', 'right hand thumb rule']],
                        ['Circular Loop Magnetic Field', 'Field strength increases with current I, number of turns n, and decreases with radius r; field at centre is straight & perpendicular.', 'Increasing turns in a circular coil increases or decreases magnetic field?', ['increases', 'increase']],
                        ['Solenoid Magnetic Field', 'A long coil of many turns acts like a bar magnet; field inside is uniform (parallel equidistant lines).', 'Magnetic field lines inside a current-carrying solenoid are ___?', ['parallel', 'uniform']],
                        ['Electromagnet vs Permanent Magnet', 'Soft iron core inside a solenoid forms a strong temporary electromagnet whose polarity reverses when current reverses.', 'Which core material is used to make an electromagnet? (soft iron)', ['soft iron', 'iron']],
                        ['Force on Current-Carrying Conductor', 'Maximum when current is perpendicular (90°) to magnetic field; zero when parallel (0° or 180°).', 'Force on conductor is maximum at what angle to magnetic field? (90°)', ['90', '90°']],
                        ['Fleming’s Left-Hand Rule', 'Forefinger = Magnetic Field (B), Middle finger = Current (I), Thumb = Force / Motion (F) — all mutually perpendicular.', 'In Fleming’s left-hand rule, thumb points in direction of ___?', ['force', 'motion']],
                        ['Alpha / Proton / Electron Deflection', 'Positively charged protons/alpha particles move in direction of conventional current; electrons move opposite to conventional current.', 'Conventional current direction is same or opposite to electron flow?', ['opposite']],
                        ['AC vs DC Supply in India', 'India domestic AC supply is 220 V at frequency 50 Hz (reverses direction every 1/100 s, i.e., 100 times per second).', 'Frequency of domestic AC supply in India is ___ Hz? (digit)', ['50']],
                        ['Domestic Wire Colour Code', 'Live wire = Red insulation (220V), Neutral wire = Black insulation (0V), Earth wire = Green insulation.', 'Insulation colour of the earth wire is ___?', ['green']],
                        ['Role of Earth Wire', 'Provides a low-resistance conducting path to ground so metallic appliance bodies stay at earth potential, preventing electric shock.', 'Earth wire connects metallic body of appliances to ___?', ['earth', 'ground']],
                        ['Overloading Causes', 'Occurs when live and neutral wires touch (short-circuit), supply voltage hikes, or too many high-power appliances run on one socket.', 'Direct contact between live and neutral wires causes ___?', ['short-circuit', 'short circuit']],
                        ['Electric Fuse Safety Mechanism', 'Connected in series with live wire; high current melts low-melting-point alloy wire via Joule heating, breaking the circuit.', 'Fuse wire is connected in series with which wire? (live)', ['live']],
                        ['Advantage of AC over DC', 'Alternating Current can be transmitted over long distances with minimal energy loss.', 'Which current is better for long-distance power transmission: AC or DC?', ['ac']]
                    ]
                },
                {
                    ch: 'Ch 13: Our Environment',
                    agentId: 'orion',
                    cards: [
                        ['Biotic & Abiotic Ecosystem Components', 'Biotic: producers, consumers, decomposers; Abiotic: temperature, rainfall, wind, soil, minerals.', 'Are decomposers biotic or abiotic components? (biotic)', ['biotic']],
                        ['Natural vs Artificial Ecosystems', 'Natural: forest, pond, lake; Artificial (man-made): crop field, aquarium, garden.', 'Is an aquarium a natural or artificial ecosystem?', ['artificial', 'man-made']],
                        ['Role of Decomposers', 'Bacteria and fungi break down dead organic matter into simple inorganic nutrients, replenishing soil fertility.', 'Decomposers convert complex organic waste into simple ___ substances?', ['inorganic']],
                        ['Unidirectional Energy Flow', 'Solar energy captured by plants flows from producers → herbivores → carnivores and never reverts back to the sun.', 'Energy flow in a food chain is unidirectional or cyclic?', ['unidirectional']],
                        ['1% Solar Capture & 10% Transfer Law', 'Green plants capture ~1% of incident sunlight; only ~10% of energy transfers to the next trophic level (90% lost as heat/life processes).', 'What percentage of energy transfers from one trophic level to the next? (10%)', ['10', '10%']],
                        ['Why Food Chains Have Only 3–4 Levels', 'Because 90% energy is lost at each step, very little usable energy remains after 3 or 4 trophic levels.', 'How many trophic levels do food chains typically have? (3 or 4)', ['3', '4', '3-4', '3 or 4']],
                        ['Food Web Stability', 'Interconnected food chains form a food web, providing alternative food sources and greater ecosystem stability.', 'Interconnected food chains form a food ___?', ['web']],
                        ['Biological Magnification (Biomagnification)', 'Non-biodegradable pesticides like DDT accumulate progressively at higher trophic levels, peaking in humans.', 'Which trophic level has the highest concentration of biomagnified toxins? (top/humans)', ['top', 'humans', 'tertiary']],
                        ['Stratospheric Ozone (O₃) Formation', 'UV splits O₂ → O + O; free oxygen atom combines with O₂ → O₃; shields Earth from skin-cancer-causing UV radiation.', 'Ozone layer protects Earth from harmful ___ radiation?', ['uv', 'ultraviolet']],
                        ['Ozone Depletion & CFCs', 'Chlorofluorocarbons (CFCs) from refrigerants/aerosols destroy ozone; 1987 Montreal Protocol froze CFC production.', 'Which chemicals primarily deplete the ozone layer? (CFCs)', ['cfc', 'cfcs', 'chlorofluorocarbons']],
                        ['Biodegradable vs Non-Biodegradable', 'Biodegradable wastes (paper, peels) are broken down by microbial enzymes; plastics persist because enzymes are specific.', 'Why are plastics non-biodegradable? (enzymes are specific)', ['specific', 'enzymes']],
                        ['Producers (Autotrophs)', 'Green plants and photosynthetic bacteria convert solar energy into chemical energy (glucose).', 'Which trophic level do autotrophs occupy? (first/1st)', ['first', '1st', '1']],
                        ['Primary, Secondary & Tertiary Consumers', 'Herbivores = Primary consumers (2nd trophic level); Small carnivores = Secondary; Top carnivores = Tertiary.', 'Herbivores belong to which trophic level? (second/2nd)', ['second', '2nd', '2']],
                        ['Aquarium Cleaning Requirement', 'Aquariums lack natural decomposers and self-sustaining nutrient cycles, so they need regular cleaning.', 'Why must an aquarium be cleaned periodically? (no decomposers)', ['decomposers', 'no decomposers']],
                        ['Eco-Friendly Waste Management', 'Segregating biodegradable/non-biodegradable waste, composting, recycling, and replacing single-use plastics with cloth/kulhads.', 'Converting organic kitchen waste into manure is called ___?', ['composting']]
                    ]
                }
            ],
            sst: [
                {
                    ch: 'Hist 01: Nationalism in Europe',
                    agentId: 'orion',
                    cards: [
                        ['Frédéric Sorrieu’s 1848 Prints', 'Visualised democratic and social republics marching past the Statue of Liberty holding national flags.', 'In which year did Frédéric Sorrieu prepare his utopian prints? (1848)', ['1848']],
                        ['French Revolution 1789 Measures', 'Introduced la patrie (fatherland) & le citoyen, tricolour flag, Estates General renamed National Assembly, uniform weights.', 'What does "la patrie" mean in French? (fatherland)', ['fatherland']],
                        ['Napoleonic Code (Civil Code of 1804)', 'Abolished birth privileges, established equality before law, secured right to property, abolished feudalism.', 'Civil Code of 1804 is also known as the ___ Code?', ['napoleonic']],
                        ['Zollverein (1834)', 'Prussian-led customs union that abolished tariff barriers and reduced German currencies from over 30 to 2.', 'Zollverein reduced German currencies from over 30 to ___? (digit)', ['2', 'two']],
                        ['Treaty of Vienna (1815)', 'Hosted by Austrian Chancellor Duke Metternich; restored Bourbon dynasty in France and redrew conservative European borders.', 'Who hosted the Congress of Vienna in 1815? (metternich)', ['metternich', 'duke metternich']],
                        ['Giuseppe Mazzini & Young Italy', 'Italian revolutionary who founded Young Italy (Marseilles) and Young Europe (Berne); Metternich called him "most dangerous enemy".', 'Name one secret society founded by Giuseppe Mazzini (Young Italy / Young Europe):', ['young italy', 'young europe']],
                        ['Greek War of Independence (1821–1832)', 'Mobilised European poets/artists (Lord Byron); Treaty of Constantinople (1832) recognised Greece as an independent nation.', 'Which treaty in 1832 recognised Greece as independent? (Constantinople)', ['constantinople', 'treaty of constantinople']],
                        ['Romanticism & Volksgeist', 'Cultural movement glorifying emotion/folk culture; Johann Gottfried Herder claimed true German spirit (volksgeist) lived in common people.', 'German philosopher who coined "volksgeist" was Johann Gottfried ___?', ['herder']],
                        ['1848 Frankfurt Parliament', '831 elected German representatives drafted a constitution in St. Paul Church, but King Friedrich Wilhelm IV rejected the crown.', 'Where did the all-German National Assembly meet in May 1848? (frankfurt)', ['frankfurt']],
                        ['Unification of Germany (1871)', 'Led by Prussian Chief Minister Otto von Bismarck through 3 wars (Austria, Denmark, France); Kaiser William I proclaimed Emperor at Versailles.', 'Who was the architect of German unification? (bismarck)', ['bismarck', 'otto von bismarck']],
                        ['Unification of Italy (1861)', 'Led by Cavour (diplomacy + France alliance), Mazzini (ideology), and Garibaldi (Red Shirts in South Italy); Victor Emmanuel II became King.', 'Who led the Red Shirts volunteers in Southern Italy? (garibaldi)', ['garibaldi']],
                        ['Strange Case of Britain', 'Formed gradually via Acts of Union (1707 with Scotland; 1801 forcible incorporation of Ireland) rather than sudden revolution.', 'Which Act united England and Scotland in 1707? (act of union)', ['act of union', '1707']],
                        ['Female Allegories: Marianne & Germania', 'Marianne symbolised France (red cap, tricolour); Germania symbolised Germany wearing a crown of oak leaves (heroism).', 'What do oak leaves on Germania’s crown symbolise? (heroism)', ['heroism']],
                        ['Balkan Nationalism & WWI', 'Balkans (under weakening Ottoman Empire) became an explosive area of Slavic rivalries and big-power competition leading to WWI (1914).', 'Which empire controlled much of the Balkans before its disintegration? (ottoman)', ['ottoman']],
                        ['1830 & 1848 Economic Hardship', 'Rapid population rise, unemployment, bad harvests, and cheap English machine goods sparked weavers’ revolt in Silesia (1845).', 'In which region did weavers revolt against contractors in 1845? (silesia)', ['silesia']]
                    ]
                },
                {
                    ch: 'Hist 02: Nationalism in India',
                    agentId: 'orion',
                    cards: [
                        ['Gandhi’s Return & Early Satyagrahas', 'Returned Jan 1915; led Champaran (1917 indigo), Kheda (1917 peasant tax), and Ahmedabad (1918 cotton mill workers).', 'Where did Gandhi lead the 1917 indigo planters satyagraha? (champaran)', ['champaran']],
                        ['Rowlatt Act (1919)', 'Allowed detention of political prisoners without trial for 2 years; Gandhi called a nationwide hartal on 6 April 1919.', 'For how many years did Rowlatt Act allow detention without trial? (digit)', ['2', 'two']],
                        ['Jallianwala Bagh Massacre (13 April 1919)', 'General Dyer blocked exits and fired on peaceful Baisakhi crowd in Amritsar; Rabindranath Tagore renounced his Knighthood.', 'On which date did the Jallianwala Bagh massacre occur? (13 April 1919)', ['13 april 1919', '13 april']],
                        ['Khilafat Movement (1919–1920)', 'Led by Muhammad Ali and Shaukat Ali to defend Ottoman Khalifa’s temporal powers; united Hindus and Muslims with Non-Cooperation.', 'Name the Ali brothers who led the Khilafat Committee (Muhammad & Shaukat):', ['muhammad ali', 'shaukat ali', 'ali brothers']],
                        ['Non-Cooperation Adoption & Withdrawal', 'Adopted at Nagpur Congress (Dec 1920); withdrawn in Feb 1922 after violent Chauri Chaura police station burning in Gorakhpur.', 'Which incident led Gandhi to call off Non-Cooperation in Feb 1922? (chauri chaura)', ['chauri chaura']],
                        ['Awadh Peasant Movement', 'Led by Baba Ramchandra against high rents and begar (forced unpaid labour); Oudh Kisan Sabha formed in 1920.', 'Who led the Awadh peasant movement? (baba ramchandra)', ['baba ramchandra', 'ramchandra']],
                        ['Gudem Hills Tribal Revolt', 'Led by Alluri Sitaram Raju in Andhra Pradesh; inspired by Gandhi’s non-cooperation message yet believed swaraj needed force.', 'Who led the Gudem Hills tribal rebellion? (alluri sitaram raju)', ['alluri sitaram raju', 'sitaram raju']],
                        ['Assam Plantation Workers & Swaraj', 'Under Inland Emigration Act (1859), workers couldn’t leave tea gardens without permission; defied authorities shouting "Gandhi Raj".', 'Which 1859 Act restricted tea plantation workers in Assam? (inland emigration act)', ['inland emigration act']],
                        ['Simon Commission (1928)', 'All-British statutory commission without a single Indian member; greeted with black flags and "Go Back Simon" slogans.', 'How many Indian members were on the Simon Commission? (digit)', ['0', 'zero', 'none']],
                        ['Lahore Congress & Purna Swaraj (Dec 1929)', 'Presided by Jawaharlal Nehru; declared Purna Swaraj (complete independence) and fixed 26 January 1930 as Independence Day.', 'Who presided over the Dec 1929 Lahore Congress session? (jawaharlal nehru)', ['jawaharlal nehru', 'nehru']],
                        ['Dandi Salt March (1930)', '240 miles from Sabarmati Ashram to Dandi (12 March – 6 April 1930) with 78 volunteers; launched Civil Disobedience Movement.', 'How many miles did Gandhi march from Sabarmati to Dandi? (240)', ['240']],
                        ['Gandhi-Irwin Pact (5 March 1931)', 'Gandhi agreed to attend Second Round Table Conference in London; British agreed to release political prisoners.', 'In which year was the Gandhi-Irwin Pact signed? (1931)', ['1931']],
                        ['Poona Pact (September 1932)', 'Between Dr. B.R. Ambedkar and Mahatma Gandhi; gave Depressed Classes reserved seats in provincial & central councils via general electorate.', 'Who signed the Poona Pact with Mahatma Gandhi in Sept 1932? (ambedkar)', ['ambedkar', 'b.r. ambedkar', 'dr ambedkar']],
                        ['Bharat Mata & Vande Mataram', 'Bankim Chandra Chattopadhyay wrote Vande Mataram (Anandamath); Abanindranath Tagore painted Bharat Mata as an ascetic figure.', 'Who painted the famous ascetic image of Bharat Mata? (abanindranath tagore)', ['abanindranath tagore', 'abanindranath']],
                        ['Swadeshi & Swaraj Flags', '1921 Swaraj flag designed by Gandhi had red, green, and white bands with a spinning wheel (charkha) in the centre.', 'What symbol was in the centre of Gandhi’s 1921 Swaraj flag? (spinning wheel/charkha)', ['spinning wheel', 'charkha']]
                    ]
                },
                {
                    ch: 'Hist 03–05: Global World, Industry & Print',
                    agentId: 'ignis',
                    cards: [
                        ['Silk Routes Connectivity', 'Pre-modern overland & sea trade routes linking Asia with Europe and North Africa; carried silk, spices, pottery, Buddhism & Islam.', 'Silk routes connected Asia with Europe and North ___?', ['africa']],
                        ['Columbian Crop Exchange', 'Potatoes, soya, groundnuts, maize, tomatoes, chillies came to Europe/Asia after Columbus reached Americas; Irish Potato Famine (1845–49).', 'Which crop’s blight caused mass starvation in 1840s Ireland? (potato)', ['potato']],
                        ['Spanish Conquest via Smallpox', 'Germs like smallpox carried by European conquerors decimated indigenous American populations who lacked immunity.', 'Which disease helped Spanish conquerors decimate America? (smallpox)', ['smallpox']],
                        ['Proto-Industrialisation', 'Large-scale rural production for international markets BEFORE factories existed, organised by urban merchants.', 'Pre-factory rural production for global markets is called ___-industrialisation?', ['proto']],
                        ['Spinning Jenny (1764)', 'Invented by James Hargreaves; sped up spinning process and reduced labour demand, triggering attacks by hand-spinners.', 'Who invented the Spinning Jenny in 1764? (james hargreaves)', ['james hargreaves', 'hargreaves']],
                        ['Gomasthas & Jobbers', 'East India Company appointed paid supervisors called gomasthas to control weavers; factory industrialists hired jobbers to recruit workers.', 'Paid EIC supervisors controlling Indian weavers were called ___?', ['gomasthas', 'gomastha']],
                        ['Early Indian Industrialists', 'Dwarkanath Tagore (Bengal), Dinshaw Petit & Jamsetjee Nusserwanjee Tata (Bombay), Seth Hukumchand (first Indian jute mill 1917).', 'Who set up the first Indian jute mill in Calcutta in 1917? (seth hukumchand)', ['seth hukumchand', 'hukumchand']],
                        ['Swadeshi Manchester Labels', 'Manufacturers printed images of Indian gods/goddesses and "Made in Manchester" labels to build consumer trust.', 'Manchester cloth bundles carried labels reading "Made in ___"?', ['manchester']],
                        ['Hand-Printing in East Asia', 'Originated in China (AD 594 woodblock rubbing); Buddhist Diamond Sutra (AD 868) is oldest Japanese printed book.', 'Name the oldest Japanese printed book from AD 868 (Diamond Sutra):', ['diamond sutra']],
                        ['Gutenberg’s Printing Press (1448)', 'Johann Gutenberg adapted olive press & metal moulds in Strasbourg, Germany; first major book printed was the Bible.', 'First major book printed on Gutenberg’s press was the ___?', ['bible']],
                        ['Martin Luther & Protestant Reformation', 'In 1517, Luther wrote Ninety-Five Theses criticising Roman Catholic Church; called printing "the ultimate gift of God".', 'Who wrote the Ninety-Five Theses in 1517? (martin luther)', ['martin luther', 'luther']],
                        ['Menocchio & Index of Prohibited Books', 'Italian miller Menocchio was executed by Inquisition for reinterpreting Bible; Rome maintained Index of Prohibited Books from 1558.', 'Which Italian miller was executed by the Inquisition for heretical reading? (menocchio)', ['menocchio']],
                        ['Early Print in India', 'First brought to Goa by Portuguese missionaries (mid-16th century); James Augustus Hickey started Bengal Gazette in 1780.', 'Who started the weekly Bengal Gazette in 1780? (james augustus hickey)', ['hickey', 'james augustus hickey']],
                        ['Indian Social Reformers & Print', 'Rammohun Roy published Sambad Kaumudi (1821); Jyotiba Phule wrote Gulamgiri (1871) against caste injustice.', 'Who wrote Gulamgiri in 1871 against caste discrimination? (jyotiba phule)', ['jyotiba phule', 'phule']],
                        ['Vernacular Press Act (1878)', 'Modelled on Irish Press Laws; empowered colonial government to censor reports/editorials and confiscate presses of vernacular newspapers.', 'In which year was the Vernacular Press Act passed? (1878)', ['1878']]
                    ]
                },
                {
                    ch: 'Geo 01–03: Resources, Forest & Water',
                    agentId: 'lyra',
                    cards: [
                        ['Rio Earth Summit & Agenda 21 (1992)', '100+ heads of state met in Rio de Janeiro (1992) to adopt Agenda 21 for sustainable development and combating environmental damage.', 'In which city was the 1992 Earth Summit held? (rio de janeiro)', ['rio', 'rio de janeiro']],
                        ['Gandhi on Resource Conservation', '"There is enough for everybody’s need and not for any body’s greed."', 'Gandhi said there is enough for everybody’s need, not ___?', ['greed']],
                        ['Alluvial Soil (Khadar vs Bangar)', 'Most widespread fertile soil in northern plains; Bangar = old alluvial (kankar nodules), Khadar = new alluvial (more fertile).', 'Which alluvial soil is newer and more fertile: Khadar or Bangar?', ['khadar']],
                        ['Black Soil (Regur)', 'Ideal for cotton; made of clayey lava material in Deccan plateau; holds moisture and develops deep cracks in hot weather.', 'Black soil is also known as ___ soil?', ['regur']],
                        ['Laterite & Arid Soils', 'Laterite develops under high temp & heavy rainfall (leaching; good for tea/coffee/cashew with manure); Arid soil is sandy & saline.', 'Intense leaching due to heavy rain forms which soil? (laterite)', ['laterite']],
                        ['Soil Erosion Types & Conservation', 'Gully erosion forms ravines (Chambal); Sheet erosion washes topsoil; prevented by contour ploughing, terrace farming, strip cropping, shelter belts.', 'Planting rows of trees to break wind speed is called ___ belts?', ['shelter']],
                        ['Indian Wildlife (Protection) Act (1972)', 'Banned hunting, gave legal protection to habitats, and restricted wildlife trade; Project Tiger launched in 1973.', 'In which year was Project Tiger launched? (1973)', ['1973']],
                        ['Reserved, Protected & Unclassed Forests', 'Reserved (>50% forest land, most valuable) & Protected (~1/3) are permanent forest estates; Unclassed belong to govt & private communities.', 'Which forest category covers more than half of total forest land? (reserved)', ['reserved']],
                        ['Community Conservation & Chipko', 'Chipko Movement resisted Himalayan deforestation; Joint Forest Management (JFM) started formally in Odisha (1988); Beej Bachao Andolan in Tehri.', 'Which state first passed the Joint Forest Management resolution in 1988? (odisha)', ['odisha', 'orissa']],
                        ['Sacred Groves', 'Virgin forest patches preserved by tribal/local communities out of religious reverence (e.g., mahua, kadamba, tamarind, mango).', 'Forest patches protected due to religious beliefs are called ___ groves?', ['sacred']],
                        ['Multi-Purpose River Projects Critique', 'Nehru called dams "Temples of Modern India", yet dams cause sedimentation, aquatic habitat fragmentation, displacement, and soil salinisation.', 'Who called dams the "Temples of Modern India"? (jawaharlal nehru)', ['nehru', 'jawaharlal nehru']],
                        ['Atal Bhujal Yojana & Jal Jeevan Mission', 'Jal Jeevan Mission aims to provide 55 litres per capita per day potable piped water to every rural household.', 'Jal Jeevan Mission targets ___ litres per capita per day? (55)', ['55']],
                        ['Traditional Rainwater Harvesting', 'Guls/Kuls (Western Himalayas), Khadins (Jaisalmer) & Johads (Rajasthan), Tankas (Bikaner/Phalodi/Barmer), Inundation channels (Bengal).', 'Diversion channels in Western Himalayas are called guls or ___?', ['kuls']],
                        ['Bamboo Drip Irrigation', '200-year-old system in Meghalaya tapping hill stream/spring water using bamboo pipes to deliver 20–80 drops/min to plant roots.', 'Which state uses the 200-year-old bamboo drip irrigation system? (meghalaya)', ['meghalaya']],
                        ['Mandatory Rooftop Rainwater State', 'Tamil Nadu is the first state in India to make rooftop rainwater harvesting structures compulsory for all houses.', 'Which Indian state made rooftop rainwater harvesting mandatory? (tamil nadu)', ['tamil nadu']]
                    ]
                },
                {
                    ch: 'Geo 04–07: Agriculture, Minerals & Industry',
                    agentId: 'orion',
                    cards: [
                        ['Primitive Subsistence (Slash & Burn)', 'Known as Jhumming in NE India, Milpa in Mexico, Roca in Brazil, Ladang in Indonesia.', 'Slash-and-burn agriculture in NE India is called ___?', ['jhumming', 'jhum']],
                        ['Rabi, Kharif & Zaid Seasons', 'Rabi (winter sow, summer harvest: wheat, barley, peas, gram, mustard); Kharif (monsoon: paddy, maize, jowar, bajra, cotton); Zaid (watermelon, cucumber).', 'Wheat and mustard belong to which cropping season? (rabi)', ['rabi']],
                        ['Major Crops: Rice, Wheat & Millets', 'Rice (>25°C, >100 cm rain); Wheat (cool growing, bright ripening, 50–75 cm rain); Ragi (rich in iron & calcium).', 'Which millet is rich in iron, calcium, and roughage? (ragi)', ['ragi']],
                        ['Pulses & Leguminous Nitrogen Fixation', 'India is largest producer & consumer of pulses; all pulses EXCEPT arhar (tur) fix atmospheric nitrogen in soil.', 'Which pulse does NOT fix atmospheric nitrogen? (arhar/tur)', ['arhar', 'tur']],
                        ['Golden Fibre & Beverage Crops', 'Jute is Golden Fibre (West Bengal/Hooghly basin); Tea requires warm moist frost-free climate & well-drained slopes; Arabica coffee in Karnataka.', 'Which crop is known as the Golden Fibre? (jute)', ['jute']],
                        ['Bhoodan-Gramdan Movement', 'Initiated by Vinoba Bhave at Pochampally (Telangana); known as the Blood-less Revolution.', 'Who initiated the Bhoodan-Gramdan movement? (vinoba bhave)', ['vinoba bhave']],
                        ['Ferrous & Non-Ferrous Minerals', 'Magnetite (70% iron, magnetic) & Hematite (50–60% iron, industrial); Bailadila (Chhattisgarh) & Kudremukh (Karnataka); Bauxite yields Aluminium.', 'Which iron ore has the highest iron content up to 70%? (magnetite)', ['magnetite']],
                        ['Mica & Limestone Properties', 'Mica splits into thin sheets, has high dielectric strength (Koderma-Gaya-Hazaribagh belt); Limestone is essential for cement & iron smelting.', 'Which mineral is indispensable in electrical/electronic industries due to dielectric strength? (mica)', ['mica']],
                        ['Conventional vs Non-Conventional Energy', 'Coal types: Peat, Lignite (Neyveli), Bituminous (commercial), Anthracite (highest quality); Mumbai High is offshore oil; Solar/Wind/Biogas/Tidal.', 'Which is the highest-quality hard coal? (anthracite)', ['anthracite']],
                        ['Manufacturing & Agro vs Mineral Industries', 'Manufacturing adds value to raw materials; Agro-based (cotton, jute, sugar); Mineral-based (iron & steel, cement, aluminium).', 'Is iron and steel a basic/key industry? (yes/no)', ['yes']],
                        ['Cotton & Jute Textile Location Factors', 'Cotton concentrated in Maharashtra/Gujarat (raw cotton, humid climate, port); Jute in Hooghly basin (water transport, cheap labour, Kolkata port).', 'Jute mills in India are concentrated along which river basin? (hooghly)', ['hooghly']],
                        ['Chhotanagpur Iron & Steel Hub', 'Has maximum concentration of iron & steel plants due to low-cost iron ore, high-grade coking coal, cheap labour, and market.', 'Which plateau has maximum concentration of iron and steel industries? (chhotanagpur)', ['chhotanagpur']],
                        ['IT & Electronics Capital', 'Bengaluru has emerged as the electronic capital of India; Software Technology Parks boost exports.', 'Which city is known as the electronic capital of India? (bengaluru)', ['bengaluru', 'bangalore']],
                        ['Industrial Pollution Control', 'Treating hot water/effluents before discharge, electrostatic precipitators/scrubbers for smoke, silencers for noise, and using gas/oil instead of coal.', 'Equipment used to trap particulate matter from factory smoke is electrostatic ___?', ['precipitator', 'precipitators']],
                        ['Lifelines: Transport, Pipelines & Ports', 'Golden Quadrilateral (6-lane superhighways); HVJ gas pipeline; Kandla (tidal port), Mumbai (biggest), Vishakhapatnam (deepest landlocked), Kolkata (inland riverine).', 'Which is the deepest landlocked and well-protected port in India? (vishakhapatnam)', ['vishakhapatnam', 'visakhapatnam']]
                    ]
                },
                {
                    ch: 'Civ 01–05: Political Science (Civics)',
                    agentId: 'kaelen',
                    cards: [
                        ['Belgium Accommodation Model', 'Equal Dutch & French ministers in central govt, powers shared with state govts, separate Brussels govt, and Community Government for culture/language.', 'What was the third kind of government in Belgium called? (community government)', ['community', 'community government']],
                        ['Sri Lankan Majoritarianism (1956 Act)', '1956 Act made Sinhala the sole official language and favoured Sinhalas in jobs/universities, alienating Sri Lankan Tamils and sparking civil war.', 'In which year was Sinhala recognised as Sri Lanka’s sole official language? (1956)', ['1956']],
                        ['Prudential vs Moral Power Sharing', 'Prudential reduces social conflict and ensures political stability; Moral upholds the very spirit of democracy (people’s right to be consulted).', 'Reducing social conflict is a prudential or moral reason for power sharing?', ['prudential']],
                        ['Horizontal vs Vertical Power Sharing', 'Horizontal: Legislature, Executive, Judiciary (checks & balances); Vertical: Union, State, Local governments (federalism).', 'Checks and balances exist in horizontal or vertical power sharing?', ['horizontal']],
                        ['Key Features of Federalism', '2+ tiers of government, constitutionally guaranteed jurisdiction, courts interpret constitution, dual objective (unity + regional diversity).', 'Which institution resolves disputes between Centre and States? (supreme court/courts)', ['supreme court', 'courts', 'judiciary']],
                        ['Coming Together vs Holding Together', 'Coming Together (USA, Switzerland, Australia — equal state power); Holding Together (India, Spain, Belgium — strong Centre).', 'India is an example of which type of federation? (holding together)', ['holding together']],
                        ['Three Lists of Indian Constitution', 'Union List (defence, banking, foreign affairs), State List (police, agriculture, trade), Concurrent List (education, forests, marriage); Residuary = Union.', 'Education and forests fall under which constitutional list? (concurrent)', ['concurrent', 'concurrent list']],
                        ['1992 Decentralisation Amendments', 'Mandatory regular local elections, seats reserved for SC/ST/OBC, at least 1/3rd seats reserved for women, independent State Election Commission.', 'Minimum fraction of seats reserved for women in local bodies is ___? (1/3)', ['1/3', 'one-third']],
                        ['Gram Panchayat, Panchayat Samiti & Zilla Parishad', 'Village council (Gram Panchayat) → Block level (Panchayat Samiti/Mandal) → District level (Zilla Parishad); Mayor heads Municipal Corporation.', 'Who is the political head of a Municipal Corporation? (mayor)', ['mayor']],
                        ['Gender Division & Women’s Representation', 'Sexual division of labour undervalues unpaid housework; Equal Remuneration Act (1976); Nari Shakti Vandan Adhiniyam (2023) reserves 33% seats in Lok Sabha & Assemblies.', 'Equal Remuneration Act was passed in which year? (1976)', ['1976']],
                        ['Secular State Features in India', 'No official religion, freedom to profess/practice/propagate any religion, prohibits religious discrimination, allows state intervention to ban untouchability.', 'Does India have an official state religion? (yes/no)', ['no']],
                        ['Caste in Politics vs Politics in Caste', 'Caste influences candidate selection, yet no constituency has a single caste majority; politics also reshapes castes into broader coalitions.', 'Does any parliamentary constituency in India have a clear majority of one single caste? (yes/no)', ['no']],
                        ['Components & Functions of Political Parties', '3 components: Leaders, Active Members, Followers; Functions: contest elections, form policies/govts, play opposition role, shape public opinion.', 'What are the three components of a political party? (leaders, active members, followers)', ['leaders', 'active members', 'followers']],
                        ['Party Systems & Challenges', 'One-party (China), Two-party (USA/UK), Multi-party (India); Challenges: lack of internal democracy, dynastic succession, money & muscle power, lack of meaningful choice.', 'Which type of party system does India follow? (multi-party)', ['multi-party', 'multiparty']],
                        ['Outcomes of Democracy', 'Produces an accountable, responsive, and legitimate government; slower decision-making is outweighed by transparency and citizen dignity.', 'Democracy produces an accountable, responsive, and ___ government?', ['legitimate']]
                    ]
                },
                {
                    ch: 'Eco 01–04: Economics',
                    agentId: 'vespera',
                    cards: [
                        ['Conflicting Developmental Goals', 'Different people have different or even conflicting goals (e.g., industrialists want dams, displaced tribals oppose them).', 'Can development for one group be destructive for another? (yes/no)', ['yes']],
                        ['Per Capita Income & World Bank Criteria', 'Per Capita Income = Total National Income / Total Population; World Bank classifies countries using Per Capita Income.', 'Per capita income is also called ___ income? (average)', ['average']],
                        ['UNDP Human Development Report (HDI)', 'Compares countries on Educational levels, Health status (life expectancy), and Per Capita Income.', 'Which organisation publishes the Human Development Report? (undp)', ['undp']],
                        ['IMR, Literacy Rate & Net Attendance Ratio', 'Infant Mortality Rate (IMR): deaths before age 1 per 1,000 live births; Kerala has low IMR due to strong public health & education.', 'IMR measures deaths of children before age ___ per 1000 live births? (digit)', ['1', 'one']],
                        ['Sustainability of Development', 'Using resources so present needs are met without compromising future generations (e.g., preventing groundwater overuse).', 'Groundwater is a renewable or non-renewable resource? (renewable)', ['renewable']],
                        ['Primary, Secondary & Tertiary Sectors', 'Primary (agriculture/mining), Secondary (manufacturing/industrial), Tertiary (services supporting primary & secondary).', 'Banking, transport, and teaching belong to which sector? (tertiary)', ['tertiary']],
                        ['Gross Domestic Product (GDP)', 'Value of all FINAL goods and services produced within a country during a particular year (intermediate goods excluded to avoid double counting).', 'Does GDP include intermediate goods separately? (yes/no)', ['no']],
                        ['Disguised Unemployment (Underemployment)', 'More people work than required (especially in agriculture); removing extra workers does not reduce total output.', 'Hidden unemployment where marginal productivity is zero is called ___ unemployment?', ['disguised']],
                        ['MGNREGA 2005 Right to Work', 'Guarantees 100 days of wage employment per year to rural households; if govt fails, it pays unemployment allowance.', 'How many days of guaranteed rural work does MGNREGA 2005 provide? (100)', ['100']],
                        ['Organised vs Unorganised Sector', 'Organised: registered, fixed hours, paid leave, PF/gratuity; Unorganised: small scattered units, low irregular pay, no job security.', 'In which sector do workers get paid leave and provident fund? (organised)', ['organised', 'organized']],
                        ['Money & Double Coincidence of Wants', 'Money acts as a medium of exchange, eliminating the barter problem of double coincidence of wants.', 'Barter system requires double coincidence of ___?', ['wants']],
                        ['Demand Deposits & Cheques', 'Bank deposits withdrawable on demand; a cheque instructs the bank to pay a specific amount from payer’s account without cash.', 'Deposits in banks withdrawable on demand are called ___ deposits?', ['demand']],
                        ['RBI & Terms of Credit', 'RBI supervises formal banks and sets Cash Reserve Ratio (~15% kept as cash); Terms of credit = interest rate, collateral, documentation, repayment mode.', 'Asset pledged by borrower as guarantee until loan repayment is called ___?', ['collateral']],
                        ['Formal vs Informal Credit & SHGs', 'Formal (banks/cooperatives — low interest, RBI-monitored); Informal (moneylenders — high interest, debt trap); Self-Help Groups (15–20 members) pool savings.', 'Self-Help Groups typically have ___ to 20 members? (digit)', ['15']],
                        ['Globalisation, MNCs & WTO', 'MNCs integrate production across countries; removing trade barriers is liberalisation; WTO sets international trade rules; COPRA protects consumers.', 'Removing government-set barriers on foreign trade is called ___?', ['liberalisation', 'liberalization']]
                    ]
                }
            ],
            english: [
                {
                    ch: 'FF Prose 01–04: Letter to Nelson, Flying & Anne',
                    agentId: 'vespera',
                    cards: [
                        ['A Letter to God: Hailstorm & Pesos', 'Lencho’s cornfield is destroyed by hailstones; he asks God for 100 pesos, postmaster collects 70 pesos, Lencho calls staff "a bunch of crooks".', 'How many pesos did the postmaster manage to collect for Lencho? (digit)', ['70']],
                        ['A Letter to God: Central Irony', 'Lencho suspects the very post-office employees who donated their own salaries to help him.', 'Who did Lencho call "a bunch of crooks"? (post office employees)', ['post office', 'employees', 'staff']],
                        ['Nelson Mandela: Twin Obligations', 'Every man has obligations to his family and to his community/country; apartheid prevented Black South Africans from fulfilling both.', 'On which date was South Africa’s democratic inauguration held? (10 May 1994)', ['10 may', '10 may 1994']],
                        ['Nelson Mandela: Meaning of Courage', 'Mandela learned that courage is not the absence of fear, but the triumph over it; both oppressor and oppressed are robbed of humanity.', 'According to Mandela, courage is triumph over ___?', ['fear']],
                        ['His First Flight: Young Seagull’s Catalyst', 'Paralyzed by fear of falling, the young seagull finally dives when maddened by hunger seeing his mother tear a piece of fish.', 'What emotion drove the young seagull to dive for fish? (hunger)', ['hunger']],
                        ['The Black Aeroplane: Mystery Pilot', 'Lost in black storm clouds in old Dakota DS 088, narrator follows a mysterious black aeroplane without lights; radar shows no other plane.', 'What was the registration number of the narrator’s Dakota plane? (DS 088)', ['ds 088', 'ds088']],
                        ['Anne Frank: "Paper Has More Patience"', 'Anne names her diary "Kitty" because she lacked a true confidante; Mr. Keesing assigns essays on "A Chatterbox" until her duckling poem wins him over.', 'What name did Anne Frank give to her diary? (kitty)', ['kitty']],
                        ['Anne Frank: Quack Quack Poem', 'Anne writes a humorous poem about three baby ducklings bitten to death by a father swan for quacking too much; Mr. Keesing takes the joke positively.', 'Who was Anne Frank’s strict maths teacher? (mr keesing)', ['keesing', 'mr keesing']],
                        ['Lencho’s Metaphor for Raindrops', 'Lencho compares big raindrops to ten-cent pieces and little ones to five-cent pieces before the hailstorm.', 'Lencho compared big raindrops to ___ cent pieces? (digit)', ['10', 'ten']],
                        ['Mandela’s Two National Anthems', 'On inauguration day, whites sang "Nkosi Sikelel –iAfrika" and blacks sang "Die Stem" symbolising racial unity.', 'How many national anthems were sung at Mandela’s inauguration? (digit)', ['2', 'two']],
                        ['Seagull Family’s Taunting', 'For 24 hours the seagull was alone on the ledge while his family taunted him for his cowardice.', 'For how many hours was the young seagull left alone on the ledge? (24)', ['24']],
                        ['Dakota Compass & Radio Failure', 'Inside the storm clouds, the narrator’s compass spun round and round and his radio went dead.', 'Which instrument went dead inside the storm clouds besides compass? (radio)', ['radio']],
                        ['Anne’s Family Migration', 'Anne’s parents Otto and Edith Frank emigrated to Holland in 1933 to escape Nazi persecution.', 'To which country did Anne Frank’s family emigrate in 1933? (holland/netherlands)', ['holland', 'netherlands']],
                        ['Mr. Keesing’s Reaction', 'After reading Anne’s poem, Mr. Keesing read it to the class and allowed Anne to talk without extra homework.', 'Did Mr. Keesing punish Anne after her duckling poem? (yes/no)', ['no']],
                        ['Postmaster’s Motive', 'The postmaster answered Lencho’s letter so as not to shake the writer’s unshakeable faith in God.', 'Why did the postmaster answer Lencho’s letter? (faith in god)', ['faith', 'faith in god']]
                    ]
                },
                {
                    ch: 'FF Prose 05–09: Glimpses, Mijbil, Bus, Sermon & Proposal',
                    agentId: 'vespera',
                    cards: [
                        ['A Baker from Goa (Pader)', 'Portuguese bread-making tradition; baker’s bamboo thud-jingle; sweet bread "bol" at marriages; kabai single-piece frock.', 'What were Goan bakers traditionally called? (pader)', ['pader']],
                        ['Coorg (Kodagu): Heritage & River', 'Land of rolling hills, coffee & spices; Kodavus of Greek or Arabic descent; River Kaveri originates here; General Cariappa was Coorgi.', 'Which major river obtains its water from the hills of Coorg? (kaveri)', ['kaveri', 'cauvery']],
                        ['Tea from Assam: Legends', 'Rajvir shares Chinese emperor legend (boiled leaves) and Indian Buddhist ascetic Bodhidharma legend (cut eyelids); Assam has largest tea concentration.', 'Who cut off his eyelids in the Indian tea legend? (bodhidharma)', ['bodhidharma']],
                        ['Mijbil the Otter: Camusfearna to London', 'Gavin Maxwell adopts Lutrogale perspicillata maxwelli in Basra; Mijbil loves juggling marbles on his belly and inventing ping-pong suitcase games.', 'In which Iraqi city did Gavin Maxwell get Mijbil? (basra)', ['basra']],
                        ['Madam Rides the Bus: Valli’s Journey', '8-year-old Valliammai saves 60 paise for a 30-paise-each-way bus ride; seeing the dead cow on the return trip sobers her view of life and death.', 'How much was the one-way bus fare Valli paid? (30 paise)', ['30', '30 paise']],
                        ['The Sermon at Benares: Kisa Gotami', 'Buddha asks Kisa Gotami for mustard seeds from a house where no loved one has died, teaching that death is common to all and peace comes by surrendering selfishness.', 'What did Buddha ask Kisa Gotami to bring from a death-free house? (mustard seeds)', ['mustard', 'mustard seeds']],
                        ['The Proposal: Lomov, Natalya & Chubukov', 'Chekhov’s farce; Lomov’s marriage proposal derails into absurd quarrels over Oxen Meadows and hunting dogs (Guess vs Squeezer).', 'What land dispute interrupted Lomov’s marriage proposal? (oxen meadows)', ['oxen meadows']],
                        ['Coorg’s Regimental Honour', 'The Coorg Regiment is one of the most decorated in the Indian Army; Kodavus are permitted to carry firearms without a licence.', 'Which Indian community can carry firearms without a licence? (kodavus/coorgis)', ['kodavus', 'coorgis']],
                        ['Valli’s Favourite Pastime', 'Standing in the front doorway watching the street outside gave Valli experiences as fascinating as any game.', 'How old was Valli in "Madam Rides the Bus"? (digit)', ['8', 'eight']],
                        ['Buddha’s Four Sights', 'Prince Siddhartha Gautama saw a sick man, an aged man, a funeral procession, and a monk begging for alms.', 'At what age did Siddhartha leave his palace for enlightenment? (25)', ['25']],
                        ['Kisa Gotami’s Flickering Lights', 'Watching city lights flicker up and extinguish helped Kisa Gotami realise human lives flicker and end similarly.', 'Buddha compares mortal life to ripe fruits in danger of ___?', ['falling']],
                        ['Lomov’s Physical Ailments', 'Hypochondriac Lomov suffers from palpitations, twitching eyebrows, and cold numbness whenever excited.', 'What are the names of the two hunting dogs in The Proposal? (Guess and Squeezer)', ['guess', 'squeezer']],
                        ['Bakers’ Financial Prosperity', 'Bakers and their families never starved; their plump physique was an open testimony to prosperity.', 'Baking was a profitable profession in old Goa: true or false?', ['true']],
                        ['Mijbil on the Flight', 'Mijbil escaped from his box on the flight to London, causing panic before returning to Maxwell’s knees.', 'What toy did Mijbil roll back and forth on a sloped suitcase? (ping-pong ball)', ['ping-pong', 'ball']],
                        ['Chubukov’s Comedic Role', 'Chubukov shifts rapidly from affectionate host to abusive quarreller and finally forces the exhausted pair to kiss and marry.', 'Who wrote the one-act farce "The Proposal"? (anton chekhov)', ['chekhov', 'anton chekhov']]
                    ]
                },
                {
                    ch: 'FF Poems: Dust of Snow to Anne Gregory',
                    agentId: 'vespera',
                    cards: [
                        ['Dust of Snow (Robert Frost)', 'A crow shakes snow dust from a hemlock tree onto the poet, transforming his sorrowful mood and saving the rest of his day.', 'Name the poisonous tree in "Dust of Snow" (hemlock):', ['hemlock']],
                        ['Fire and Ice (Robert Frost)', 'Fire symbolises endless desire/greed; Ice symbolises cold hatred—either emotion is sufficient to destroy the world.', 'In "Fire and Ice", what does "ice" symbolise? (hatred)', ['hatred', 'hate']],
                        ['A Tiger in the Zoo (Leslie Norris)', 'Contrasts the caged tiger’s quiet rage in a concrete cell with his natural majesty stalking deer near water holes in the jungle.', 'Where should the tiger be lurking in shadow according to the poem? (jungle/long grass)', ['jungle', 'long grass']],
                        ['How to Tell Wild Animals (Carolyn Wells)', 'Humorous guide identifying Asian Lion (roars as you die), Bengal Tiger (eats you), Leopard (leaps again), Bear (hugs), Hyena (smiles), Crocodile (weeps).', 'Which animal weeps while eating its prey in the poem? (crocodile)', ['crocodile']],
                        ['The Ball Poem (John Berryman)', 'Boy loses his ball in the harbour and learns the "epistemology of loss"—how to stand up and accept responsibility in a world of possessions.', 'What does Berryman call "the epistemology of loss"? (understanding loss)', ['loss', 'understanding loss']],
                        ['Amanda! (Robin Klein)', 'Constant nagging makes Amanda escape into imaginative daydreams as a mermaid, an orphan roaming streets, and Rapunzel in a tower.', 'Which fairy-tale character does Amanda imagine herself as in a tower? (rapunzel)', ['rapunzel']],
                        ['The Trees (Adrienne Rich)', 'Indoor trees strain to break out of glass houses back into the empty forest, symbolising nature and women reclaiming freedom.', 'Where are the trees moving out to in Adrienne Rich’s poem? (forest)', ['forest']],
                        ['Fog (Carl Sandburg)', 'Extended metaphor comparing fog to a silent cat arriving on "little cat feet", sitting looking over harbour and city, then moving on.', 'To which animal does Carl Sandburg compare fog? (cat)', ['cat']],
                        ['The Tale of Custard the Dragon (Ogden Nash)', 'Cowardly Custard cries for a nice safe cage, yet bravely devours a pirate when Ink, Blink, and Mustard flee.', 'What was the name of Belinda’s supposedly cowardly dragon? (custard)', ['custard']],
                        ['For Anne Gregory (W.B. Yeats)', 'Yellow hair attracts superficial love for outer beauty; an old religious man declares only God loves us for ourselves alone.', 'According to the old religious man, who alone loves Anne for herself? (god)', ['god']],
                        ['Poetic Device in "Amanda!"', 'Repeated "Don’t bite your nails, Amanda! Don’t hunch your shoulders, Amanda!" uses Anaphora.', 'Repetition of "Don’t" at start of consecutive lines is ___?', ['anaphora']],
                        ['Poetic Device in "Fog"', 'Comparing fog directly to a cat without using "like" or "as" is an extended Metaphor.', 'Does "Fog" use simile or metaphor? (metaphor)', ['metaphor']],
                        ['Chameleon Identification', 'Small lizard-like creature with no ears or wings; if nothing is on the tree, you see the chameleon.', 'Which creature has no ears or wings in "How to Tell Wild Animals"? (chameleon)', ['chameleon']],
                        ['Ball Poem: "Money is External"', 'Money can buy a new ball, but it cannot buy back childhood memories or the emotional bond with the lost ball.', 'Why doesn’t the poet offer money for a new ball? (money is external)', ['external', 'money is external']],
                        ['Custard’s Post-Battle Humility', 'Even after eating the pirate, Custard agrees everyone else is braver and still cries for a nice safe cage.', 'Who killed the pirate in Belinda’s house? (custard)', ['custard']]
                    ]
                },
                {
                    ch: 'FWF 01–09: Supplementary Reader',
                    agentId: 'ignis',
                    cards: [
                        ['A Triumph of Surgery: Tricki’s Cure', 'Overfed by Mrs. Pumphrey, obese Tricki recovers at Dr. Herriot’s surgery through 2 days of water-only fasting and exercise—no medicine.', 'How did Dr. Herriot cure Tricki? (diet and exercise/no medicine)', ['exercise', 'diet', 'fasting', 'no medicine']],
                        ['The Thief’s Story: Hari Singh’s Transformation', '15-year-old thief Hari Singh steals Anil’s ₹600, pauses at the station, and returns for the value of education and Anil’s trust.', 'How much money did Hari Singh steal from Anil’s mattress? (600)', ['600']],
                        ['The Midnight Visitor: Ausable’s Wit', 'Secret agent Ausable outsmarts armed rival Max by inventing a non-existent balcony and police knock, causing Max to jump out.', 'Did Ausable’s room actually have a balcony? (yes/no)', ['no']],
                        ['A Question of Trust: Horace Danby', 'Meticulous safe-cracker Horace Danby is tricked into opening a safe without gloves by a young woman pretending to be the house owner.', 'Why did Horace Danby rob one safe every year? (buy rare books)', ['books', 'rare books']],
                        ['Footprints Without Feet: Griffin', 'Brilliant but lawless scientist Griffin discovers an invisibility drug, burns his landlord’s house, and terrorises Iping village.', 'In which village did Griffin stay at Mrs. Hall’s inn? (iping)', ['iping']],
                        ['The Making of a Scientist: Richard Ebright', 'Curiosity, butterfly tagging ("Travels of Monarch X"), and Dr. Urquhart’s mentorship led Ebright to discover cell DNA blueprint theory.', 'Which book inspired young Richard Ebright’s butterfly research? (travels of monarch x)', ['travels of monarch x', 'monarch x']],
                        ['The Necklace: Matilda Loisel’s 10 Years', 'Matilda loses Mme Forestier’s borrowed diamond necklace, spends 10 years in poverty repaying 36,000 francs, only to learn it was fake (500 francs).', 'How many years did the Loisels work to repay the necklace debt? (digit)', ['10', 'ten']],
                        ['Bholi: Sulekha’s Self-Respect', 'Neglected due to pockmarks and stammer, Sulekha gains confidence from her kind teacher and rejects greedy Bishamber’s 5,000-rupee dowry demand.', 'What was Bholi’s real childhood name? (sulekha)', ['sulekha']],
                        ['The Book That Saved the Earth', '25th-century Martian invasion led by Think-Tank is aborted when Mother Goose nursery rhymes ("Humpty Dumpty") make Martians think Earthlings are invincible.', 'Which nursery rhyme book scared Think-Tank away from Earth? (mother goose)', ['mother goose']],
                        ['Anil’s Silent Forgiveness', 'Anil knew the ₹50 notes were damp from rain, yet gave Hari Singh a ₹50 note and continued teaching him to write.', 'How did Anil know Hari Singh had stolen and returned the money? (damp notes)', ['damp', 'wet']],
                        ['Fowler’s Disappointment & Surprise', 'Writer Fowler expected a thrilling spy, found fat Ausable dull, and was amazed by Ausable’s calm mental agility.', 'Who was the intruder holding a pistol in Ausable’s room? (max)', ['max']],
                        ['Horace Danby’s Fatal Mistake', 'Horace removed his cigarette lighter and opened the safe without gloves, leaving his fingerprints everywhere.', 'What gave Horace Danby hay fever during the Shotover Grange robbery? (flowers)', ['flowers']],
                        ['Ebright’s Winning Ingredients', 'First-rate mind + curiosity + the will to win for the right reasons make a true scientist.', 'What insect species did Richard Ebright tag? (monarch butterflies)', ['monarch', 'butterflies']],
                        ['Bholi’s Teacher’s Role', 'Her teacher’s affectionate encouragement cured Bholi’s stammer and transformed her from a "dumb cow" into a bold young woman.', 'Who transformed Bholi’s life with kindness and education? (teacher)', ['teacher', 'her teacher']],
                        ['Think-Tank’s Misinterpretation', 'Think-Tank misread "Mistress Mary" as Earthlings growing rare metals and high explosives in gardens.', 'Who was Think-Tank’s clever apprentice who read the rhymes? (noodle)', ['noodle']]
                    ]
                }
            ],
            hindi: [
                {
                    ch: 'क्षितिज काव्य: सूरदास, तुलसीदास व जयशंकर प्रसाद',
                    agentId: 'vespera',
                    cards: [
                        ['सूरदास: उद्धव बड़भागी व्यंग्य', 'गोपियाँ उद्धव को व्यंग्यपूर्वक "बड़भागी" कहती हैं क्योंकि कृष्ण के पास रहकर भी वे प्रेम से अछूते हैं।', 'गोपियों ने उद्धव की तुलना किस पत्ते से की है? (कमल)', ['कमल', 'कमल का पत्ता']],
                        ['सूरदास: हारिल की लकड़ी', 'हारिल पक्षी सदैव लकड़ी पकड़े रहता है; गोपियों ने मन-क्रम-वचन से श्रीकृष्ण को दृढ़ता से थाम रखा है।', 'गोपियों ने अपने प्रेम की तुलना किस पक्षी से की है? (हारिल)', ['हारिल']],
                        ['सूरदास: राजधर्म का संदेश', 'सूरदास के अनुसार राजा का धर्म है कि प्रजा को सताया न जाए ("राजा धरम तो यहै सूर जो प्रजा न जाहिं सताए")।', 'गोपियों के अनुसार राजा का मुख्य धर्म क्या है? (प्रजा की रक्षा/न सताना)', ['प्रजा', 'रक्षा']],
                        ['तुलसीदास: शिव-धनुष भंग प्रसंग', 'राम-लक्ष्मण-परशुराम संवाद "रामचरितमानस" के बालकांड से अवध भाषा में लिया गया है।', 'राम-लक्ष्मण-परशुराम संवाद किस भाषा में रचित है? (अवधी)', ['अवधी']],
                        ['परशुराम का क्रोध व लक्ष्मण के व्यंग्य', 'लक्ष्मण धनुष टूटने पर कहते हैं कि बचपन में अनेक धनुहियाँ तोड़ीं, पर ऐसा क्रोध पहले नहीं देखा।', 'परशुराम के फरसे का नाम क्या था? (परशु)', ['परशु', 'फरसा']],
                        ['विश्वामित्र की भूमिका', 'विश्वामित्र मन-ही-मन हँसते हैं कि मुनि परशुराम को चारों ओर हरा-ही-हरा सूझ रहा है (वे राम-लक्ष्मण को साधारण क्षत्रिय समझ रहे हैं)।', 'परशुराम को किस मुनि ने शांत करने का प्रयास किया? (विश्वामित्र)', ['विश्वामित्र']],
                        ['जयशंकर प्रसाद: आत्मकथ्य की विनम्रता', 'कवि आत्मकथा लिखने से बचते हैं क्योंकि उनका जीवन सरल, अभावग्रस्त और सामान्य है ("गागर रीती")।', '"गागर रीती" किसका प्रतीक है? (कवि का खाली/अभावग्रस्त जीवन)', ['जीवन', 'खाली जीवन']],
                        ['उत्साह (निराला): बादल का आह्वान', 'बादल एक ओर प्यासी धरती की आकांक्षा पूरी करते हैं, तो दूसरी ओर नई कल्पना व क्रांति के अंकुर जगाते हैं।', '"उत्साह" कविता में बादल किसका प्रतीक हैं? (क्रांति/नवजीवन)', ['क्रांति', 'नवजीवन']],
                        ['अट नहीं रही है: फागुन की सुंदरता', 'फागुन मास की मादक सुंदरता इतनी व्यापक है कि वह प्रकृति में कहीं समा नहीं पा रही है।', '"अट नहीं रही है" में किस ऋतु/मास का वर्णन है? (फागुन)', ['फागुन', 'वसंत']],
                        ['यह दंतुरित मुस्कान (नागार्जुन)', 'शिशु के नए दाँतों की मुस्कान मृतक में भी जान डाल देती है और कठोर हृदय को पिघला देती है।', 'कवि ने शिशु की मुस्कान को क्या नाम दिया है? (दंतुरित मुस्कान)', ['दंतुरित मुस्कान', 'दंतुरित']],
                        ['फसल कविता का संदेश', 'फसल केवल पानी या मिट्टी नहीं, बल्कि नदियों के पानी, लाखों हाथों के स्पर्श, मिट्टी के गुणधर्म और सूर्य की किरणों का परिणाम है।', 'फसल किसके परिश्रम का परिणाम है? (किसानों/हाथों के स्पर्श)', ['किसान', 'किसानों', 'हाथों']],
                        ['संगतकार (मंगलेश डबराल)', 'मुख्य गायक के स्वर को बल देने वाला संगतकार जानबूझकर अपना स्वर मुख्य गायक से ऊँचा नहीं उठाता—यह उसकी मानवीयता है।', 'संगतकार अपना स्वर मुख्य गायक से नीचे क्यों रखता है? (मानवीयता/सम्मान)', ['मानवीयता', 'सम्मान']],
                        ['गोपियों की योग-संदेश पर प्रतिक्रिया', 'गोपियों को उद्धव का निर्गुण योग संदेश "कड़वी ककड़ी" के समान अरुचिकर लगता है।', 'गोपियों को योग संदेश किसके समान लगा? (कड़वी ककड़ी)', ['कड़वी ककड़ी', 'ककड़ी']],
                        ['आत्मकथ्य में मधुप का अर्थ', '"मधुप गुन-गुना कर कह जाता कौन कहानी यह अपनी" में मधुप मन रूपी भौंरे का प्रतीक है।', '"मधुप" शब्द का अर्थ क्या है? (भौंरा)', ['भौंरा', 'मन']],
                        ['परशुराम संवाद में विनयशीलता', 'श्रीराम विनम्रतापूर्वक कहते हैं कि शिवधनुष तोड़ने वाला आपका ही कोई दास होगा।', 'श्रीराम ने स्वयं को परशुराम का क्या बताया? (दास)', ['दास']]
                    ]
                },
                {
                    ch: 'क्षितिज गद्य: नेताजी का चश्मा से संस्कृति तक',
                    agentId: 'ignis',
                    cards: [
                        ['नेताजी का चश्मा: कैप्टन चश्मेवाला', 'चश्मेवाला देशभक्त फेरीवाला बिना चश्मे वाली नेताजी की मूर्ति पर रोज़ नया फ्रेम लगाता था; लोग उसे कैप्टन कहते थे।', 'मूर्ति पर चश्मा कौन बदलता था? (कैप्टन चश्मेवाला)', ['कैप्टन', 'चश्मेवाला']],
                        ['सरकंडे का चश्मा', 'कैप्टन की मृत्यु के बाद बच्चों द्वारा बनाया गया सरकंडे का चश्मा बताता है कि नई पीढ़ी में देशभक्ति जीवित है।', 'अंत में मूर्ति पर किस चीज़ का चश्मा लगा था? (सरकंडे)', ['सरकंडे', 'सरकंडे का']],
                        ['बालगोबिन भगत: कबीरपंथी गृहस्थ', 'गृहस्थ होते हुए भी बालगोबिन भगत साधु जैसा आचरण करते थे; कबीर को "साहब" मानते और फसल कबीर मठ ले जाते।', 'बालगोबिन भगत किसे अपना "साहब" मानते थे? (कबीर)', ['कबीर', 'कबीरदास']],
                        ['भगत का पुत्र-मृत्यु पर दृष्टिकोण', 'पुत्र की मृत्यु को भगत ने आत्मा का परमात्मा से मिलन (उत्सव) माना और पतोहू को पुनर्विवाह के लिए भेजा।', 'भगत ने पतोहू के भाई को बुलाकर क्या आदेश दिया? (पुनर्विवाह)', ['पुनर्विवाह', 'दूसरी शादी']],
                        ['लखनवी अंदाज़ (यशपाल)', 'पतनशील सामंती वर्ग पर व्यंग्य—नवाब साहब खीरा काटकर, नमक-मिर्च लगाकर बिना खाए सूँघकर खिड़की से बाहर फेंक देते हैं।', 'नवाब साहब ने खीरे के साथ क्या किया? (सूँघकर फेंक दिया)', ['सूँघकर फेंक दिया', 'फेंक दिया']],
                        ['एक कहानी यह भी (मन्नू भंडारी)', 'अजमेर के ब्रह्मपुरी मोहल्ले, पिता के अंतर्विरोधी स्वभाव और प्राध्यापिका शीला अग्रवाल के प्रेरक प्रभाव की आत्मकथात्मक झलक।', 'मन्नू भंडारी की किस प्राध्यापिका ने उन्हें साहित्य व आंदोलन से जोड़ा? (शीला अग्रवाल)', ['शीला अग्रवाल']],
                        ['नौबतखाने में इबादत (बिस्मिल्ला खाँ)', 'काशी की गंगा-जमुनी तहज़ीब; भारतरत्न बिस्मिल्ला खाँ पाँचों वक़्त नमाज़ में सच्चे सुर की दुआ माँगते थे।', 'बिस्मिल्ला खाँ कौन-सा वाद्य यंत्र बजाते थे? (शहनाई)', ['शहनाई']],
                        ['संस्कृति vs सभ्यता (भदंत आनंद कौसल्यायन)', 'संस्कृति वह योग्यता/प्रेरणा है जो नया आविष्कार कराती है (जैसे आग व सुई-धागे की खोज), जबकि सभ्यता उसका परिणाम है।', 'आग और सुई-धागे का आविष्कार किसका परिणाम है? (संस्कृति)', ['संस्कृति']],
                        ['संस्कृति का असभ्य रूप', 'जब मानव कल्याण की भावना टूटती है और विनाशकारी हथियार बनते हैं, तब संस्कृति असंस्कृति बन जाती है।', 'कल्याण की भावना के बिना संस्कृति क्या बन जाती है? (असंस्कृति)', ['असंस्कृति']],
                        ['हालदार साहब की भावुकता', 'सरकंडे का चश्मा देखकर हालदार साहब की आँखें भर आईं और वे जीप रुकवाकर मूर्ति के सामने अटेंशन में खड़े हो गए।', 'मूर्ति किस चौराहे पर लगी थी? (कस्बे के मुख्य चौराहे)', ['चौराहे', 'मुख्य चौराहे']],
                        ['भगत की प्रभाती व संगीत साधना', 'कार्तिक से फागुन तक भगत की प्रभातियाँ चलती थीं; आषाढ़ की रिमझिम में उनके गीत समूचे गाँव को झूमने पर मजबूर कर देते।', 'भगत के संगीत का जादू किस ऋतु में चरम पर होता था? (आषाढ़/वर्षा)', ['आषाढ़', 'वर्षा']],
                        ['यशपाल का नई कहानी पर कटाक्ष', 'लेखक सोचता है कि बिना खाए पेट भर सकता है तो बिना विचार, घटना और पात्रों के नई कहानी भी लिखी जा सकती है।', '"लखनवी अंदाज़" किस विधा की रचना है? (व्यंग्य)', ['व्यंग्य']],
                        ['मन्नू भंडारी का स्वतंत्रता आंदोलन', '1946–47 की हड़तालों और प्रभातफेरियों में मन्नू भंडारी ने निडर होकर भाषण दिया जिससे पिता को गर्व हुआ।', 'मन्नू भंडारी का बचपन किस शहर में बीता? (अजमेर)', ['अजमेर']],
                        ['काशी को संस्कृति की पाठशाला क्यों कहा गया?', 'काशी में कला, संगीत, साहित्य और हिंदू-मुस्लिम एकता की जीवंत परंपरा पीढ़ियों से चली आ रही है।', 'बिस्मिल्ला खाँ काशी के किस मंदिर की ओर मुँह करके रियाज़ करते थे? (बालाजी)', ['बालाजी', 'विश्वनाथ']],
                        ['तथ्य और सत्य का अंतर (संस्कृति)', 'पेट भरा और तन ढका होने पर भी जो मनुष्य आकाश के तारों को देखकर नहीं सो पाता, वही वास्तविक संस्कृत व्यक्ति है।', 'न्यूटन किसका आविष्कारक था? (गुरुत्वाकर्षण)', ['गुरुत्वाकर्षण']]
                    ]
                },
                {
                    ch: 'कृतिका: माता का अँचल, साना-साना हाथ जोड़ि व मैं क्यों लिखता हूँ',
                    agentId: 'kaelen',
                    cards: [
                        ['माता का अँचल (शिवपूजन सहाय)', 'भोलानाथ का बचपन पिता के साथ बीतता है, पर साँप से डरकर भागने पर वह पिता की गोद छोड़कर माँ के आँचल में ही शरण लेता है।', 'भोलानाथ का वास्तविक नाम क्या था? (तारकेश्वरनाथ)', ['तारकेश्वरनाथ']],
                        ['पिता-पुत्र का स्नेह (माता का अँचल)', 'पिता भोलानाथ को अपने साथ सुलाते, नहलाते, रामायण पाठ कराते और आटे की गोलियाँ मछलियों को खिलाने ले जाते।', 'भोलानाथ और पिता आटे की गोलियाँ किसे खिलाते थे? (मछलियों)', ['मछलियों', 'मछली']],
                        ['चूहे के बिल में पानी डालना', 'मूसन तिवारी को चिढ़ाने के बाद बच्चे चूहे के बिल में पानी डालते हैं, जिससे साँप निकल आता है और बच्चे गिरते-पड़ते भागते हैं।', 'बिल में पानी डालने पर अंदर से क्या निकला? (साँप)', ['साँप']],
                        ['साना-साना हाथ जोड़ि (मधु कांकरिया)', 'गंगटोक (मेहनतकश बादशाहों का शहर) से यूमथांग और कटाओ तक की हिमालय यात्रा, पर्यावरण व पहाड़ी श्रमिकों की पीड़ा।', 'लेखिका ने किस शहर को "मेहनतकश बादशाहों का शहर" कहा? (गंगटोक)', ['गंगटोक']],
                        ['सफेद व रंगीन पताकाओं का महत्व', 'बौद्ध मान्यता में श्वेत पताकाएँ किसी बुद्धिस्ट की मृत्यु पर (अहिंसा/शांति), और रंगीन पताकाएँ किसी नए शुभ कार्य के आरंभ में फहराई जाती हैं।', 'किसी नए कार्य की शुरुआत में कैसी पताकाएँ फहराई जाती हैं? (रंगीन)', ['रंगीन']],
                        ['कटाओ: भारत का स्विट्ज़रलैंड', 'कटाओ टूरिस्ट स्पॉट न बनने के कारण स्वच्छ और प्राकृतिक रूप से सुरक्षित बचा रहा।', 'किस स्थान को "भारत का स्विट्ज़रलैंड" कहा गया? (कटाओ)', ['कटाओ']],
                        ['जितेन नार्गे की भूमिका', 'गाइड-कम-ड्राइवर जितेन नार्गे ने लेखिका को सिक्किम की लोककथाओं, धर्मचक्र और पहाड़ी जीवन से परिचित कराया।', 'लेखिका के गाइड-कम-ड्राइवर का नाम क्या था? (जितेन नार्गे)', ['जितेन नार्गे', 'जितेन']],
                        ['पहाड़ी महिलाओं की कठोर दिनचर्या', 'पीठ पर बच्चों को बाँधे पत्थर तोड़ती पहाड़ी महिलाओं को देखकर लेखिका को समाज के ऋण का बोध हुआ।', 'पहाड़ी स्त्रियाँ पीठ पर बच्चों को बाँधकर क्या तोड़ रही थीं? (पत्थर)', ['पत्थर']],
                        ['मैं क्यों लिखता हूँ (अज्ञेय)', 'लेखक अपनी भीतरी विवशता से मुक्त होने और स्वयं को जानने के लिए लिखता है; बाहरी दबाव केवल सहायक होते हैं।', '"मैं क्यों लिखता हूँ" के लेखक कौन हैं? (अज्ञेय)', ['अज्ञेय', 'सच्चिदानंद हीरानंद वात्स्यायन अज्ञेय']],
                        ['अज्ञेय की हिरोशिमा कविता का जन्म', 'जापान यात्रा में हिरोशिमा के जले पत्थर पर मानव छाया देखकर अज्ञेय ने अनुभूति की तीव्रता से रेलगाड़ी में "हिरोशिमा" कविता लिखी।', 'हिरोशिमा किस देश में स्थित है? (जापान)', ['जापान']],
                        ['प्रत्यक्ष अनुभव vs अनुभूति', 'अज्ञेय के अनुसार अनुभव घटित होता है, जबकि अनुभूति संवेदना और कल्पना के सहारे सत्य को आत्मसात करती है।', 'रचना के लिए अनुभव से अधिक गहरा क्या होता है? (अनुभूति)', ['अनुभूति']],
                        ['भोलानाथ के ग्रामीण खेल', 'मिठाई की दुकान, घरौंदा बनाना, बारात का जुलूस और खेती करने जैसे सामूहिक खेल बचपन की सादगी दिखाते हैं।', 'भोलानाथ का मुँह चूमकर कौन मूँछें चुभाता था? (पिताजी)', ['पिताजी', 'पिता']],
                        ['माँ की ममता का अँचल', 'विपदा के समय बच्चे को पिता की तुलना में माँ की गोद और आँचल में अधिक सुरक्षा व शांति मिलती है।', 'संकट के समय भोलानाथ किसकी शरण में गया? (माँ के आँचल)', ['माँ', 'माँ के आँचल']],
                        ['सिक्किम की कवयित्री की प्रार्थना', '"साना-साना हाथ जोड़ि गर्दहु प्रार्थना..." का अर्थ है—छोटे-छोटे हाथ जोड़कर प्रार्थना करती हूँ कि मेरा सारा जीवन अच्छाइयों को समर्पित हो।', '"साना-साना हाथ जोड़ि" प्रार्थना किस भाषा से ली गई है? (नेपाली)', ['नेपाली']],
                        ['प्रदूषण और हिमपात की चिंता', 'बढ़ते पर्यटन और प्रदूषण के कारण लायुंग में हिमपात कम होने पर लेखिका को पर्यावरण संरक्षण की चिंता होती है।', 'यूमथांग किस राज्य में स्थित है? (सिक्किम)', ['सिक्किम']]
                    ]
                }
            ]
        };

        const FLASHCARDS = (() => {
            const list = [];
            Object.entries(CHAPTER_FLASHCARD_BANK).forEach(([subject, chapters]) => {
                chapters.forEach((group, chIdx) => {
                    group.cards.forEach((item, cardIdx) => {
                        const baseReward = 35 + ((chIdx + cardIdx) % 4) * 5;
                        list.push({
                            id: `fc_${subject}_${chIdx}_${cardIdx}`,
                            subject,
                            chapter: group.ch,
                            agentId: group.agentId,
                            reward: baseReward,
                            front: item[0],
                            back: item[1],
                            checkQ: item[2],
                            checkAns: item[3]
                        });
                    });
                });
            });
            return list;
        })();

        /* =========================================================================
           3. CUSTOM VECTOR SWORD, SHIELD & CROWN ICONS + 3D ANIME HEROES
           ========================================================================= */
        function getGearIconSVG(type, color = '#ffb800') {
            if (type === 'sword') {
                return `<svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="${color}" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <polyline points="14.5 17.5 3 6 3 3 6 3 17.5 14.5"/>
                    <line x1="13" y1="19" x2="19" y2="13"/>
                    <line x1="16" y1="16" x2="20" y2="20"/>
                    <line x1="19" y1="21" x2="21" y2="19"/>
                </svg>`;
            }
            if (type === 'shield') {
                return `<svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="${color}" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
                    <path d="M12 7v10"/>
                </svg>`;
            }
            return `<svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="${color}" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M2 18h20l-2-11-5 5-3-7-3 7-5-5-2 11z"/>
                <line x1="2" y1="21" x2="22" y2="21"/>
            </svg>`;
        }

        const AGENTS = [
            {
                id: 'kaelen',
                name: 'Kaelen Vance',
                combatLevel: 10,
                tierTitle: 'LV.10 VANGUARD',
                role: 'Kinetic Vanguard',
                element: 'ELECTRO',
                color: '#00f0ff',
                unlockPoints: 0,
                baseAtk: 100,
                baseDef: 35,
                swordName: 'Arc Sabre',
                swordAtk: 25,
                shieldName: 'Volt Buckler',
                shieldDef: 20,
                crownName: 'Spark Crest',
                crownMult: 1.05,
                abilityName: 'Overclock Surge',
                abilityDesc: '+15% combat strike damage and +10 bonus Duel points per active streak.',
                quote: '"Spot the CBSE trap first—precision beats panic every single round."'
            },
            {
                id: 'lyra',
                name: 'Lyra Sterling',
                combatLevel: 22,
                tierTitle: 'LV.22 TACTICIAN',
                role: 'Astral Alchemist',
                element: 'HYDRO',
                color: '#22d3ee',
                unlockPoints: 350,
                baseAtk: 145,
                baseDef: 55,
                swordName: 'Tide Rapier',
                swordAtk: 40,
                shieldName: 'Aegis Ward',
                shieldDef: 35,
                crownName: 'Tide Circlet',
                crownMult: 1.10,
                abilityName: 'Catalyst Reveal',
                abilityDesc: 'Unlocks a CBSE Marking Scheme keyword hint in Subjective Boss fights.',
                quote: '"Every formula and reaction follows a clear law—never guess blindly."'
            },
            {
                id: 'orion',
                name: 'Orion Thorne',
                combatLevel: 36,
                tierTitle: 'LV.36 SENTINEL',
                role: 'Chrono Strategist',
                element: 'GEO',
                color: '#ffb800',
                unlockPoints: 850,
                baseAtk: 195,
                baseDef: 85,
                swordName: 'Bastion Greatsword',
                swordAtk: 60,
                shieldName: 'Monolith Aegis',
                shieldDef: 60,
                crownName: 'Bastion Diadem',
                crownMult: 1.15,
                abilityName: 'Tactical Scan',
                abilityDesc: 'Eliminates 2 decoy choices automatically in tricky Objective PYQ duels.',
                quote: '"Dates, theorems, and sign conventions align when you read carefully."'
            },
            {
                id: 'vespera',
                name: 'Vespera Skye',
                combatLevel: 52,
                tierTitle: 'LV.52 WARDEN',
                role: 'Phantom Lexicon',
                element: 'ANEMO',
                color: '#a855f7',
                unlockPoints: 1500,
                baseAtk: 260,
                baseDef: 110,
                swordName: 'Gale Katana',
                swordAtk: 85,
                shieldName: 'Zephyr Barrier',
                shieldDef: 80,
                crownName: 'Zephyr Coronet',
                crownMult: 1.22,
                abilityName: 'Krillion Phantom',
                abilityDesc: '+30% Bonus Valor Points on 1-Word Krillion Strikes and Flashcards.',
                quote: '"One exact word. One clean strike. Zero hesitation."'
            },
            {
                id: 'ignis',
                name: 'Ignis Mercer',
                combatLevel: 75,
                tierTitle: 'LV.75 SOVEREIGN',
                role: 'Sovereign of Boards',
                element: 'PYRO APEX',
                color: '#ff2a55',
                unlockPoints: 2400,
                baseAtk: 350,
                baseDef: 150,
                swordName: 'Solaris Claymore',
                swordAtk: 125,
                shieldName: 'Inferno Bulwark',
                shieldDef: 115,
                crownName: 'Sovereign Crown',
                crownMult: 1.35,
                abilityName: 'Celestial Ascension',
                abilityDesc: 'Unleashes 1.5x Apex Damage, +30% XP, and +20% Multiplayer points.',
                quote: '"Board exams are not a wall—they are my proving ground."'
            }
        ];

        function getHeroCombatStats(agentId, gearUpgrades = {}) {
            const ag = AGENTS.find(a => a.id === agentId) || AGENTS[0];
            const g = gearUpgrades[ag.id] || { sword: 0, shield: 0, crown: 0 };
            const swordLvl = g.sword || 0;
            const shieldLvl = g.shield || 0;
            const crownLvl = g.crown || 0;

            const totalAtk = Math.round((ag.baseAtk + ag.swordAtk + swordLvl * 18) * (ag.crownMult + crownLvl * 0.05));
            const totalDef = ag.baseDef + ag.shieldDef + shieldLvl * 15;
            const blockPct = Math.min(75, Math.round(18 + totalDef * 0.22));
            const crownBonusPct = Math.round((ag.crownMult + crownLvl * 0.05 - 1) * 100);
            const effectiveLevel = ag.combatLevel + swordLvl * 2 + shieldLvl * 2 + crownLvl * 3;

            return {
                agent: ag,
                swordLvl,
                shieldLvl,
                crownLvl,
                totalAtk,
                totalDef,
                blockPct,
                crownBonusPct,
                effectiveLevel
            };
        }

        function getAgentSVG(agentId) {
            const portraits = {
                kaelen: `<svg viewBox="0 0 140 140" width="100%" height="100%">
                    <defs>
                        <radialGradient id="g-kaelen" cx="50%" cy="40%" r="58%">
                            <stop offset="0%" stop-color="#00f0ff" stop-opacity="0.55"/>
                            <stop offset="65%" stop-color="#1e3a8a" stop-opacity="0.24"/>
                            <stop offset="100%" stop-color="#070b14" stop-opacity="1"/>
                        </radialGradient>
                        <linearGradient id="s-kaelen" x1="0.1" y1="0.1" x2="0.9" y2="0.95">
                            <stop offset="0%" stop-color="#ffe8d2"/>
                            <stop offset="65%" stop-color="#f0bc8e"/>
                            <stop offset="100%" stop-color="#b06d44"/>
                        </linearGradient>
                        <linearGradient id="h-kaelen" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="#00f0ff"/>
                            <stop offset="45%" stop-color="#1e293b"/>
                            <stop offset="100%" stop-color="#070b14"/>
                        </linearGradient>
                    </defs>
                    <rect width="140" height="140" fill="url(#g-kaelen)"/>
                    <circle cx="70" cy="64" r="46" fill="none" stroke="#00f0ff" stroke-width="1.5" stroke-dasharray="9 5" opacity="0.65"/>
                    <path d="M22,140 L36,96 L104,96 L118,140 Z" fill="#0d1424" stroke="#00f0ff" stroke-width="1.2" stroke-opacity="0.55"/>
                    <path d="M46,96 L70,124 L94,96" fill="none" stroke="#00f0ff" stroke-width="3"/>
                    <rect x="60" y="81" width="20" height="20" rx="5" fill="url(#s-kaelen)"/>
                    <path d="M45,54 C45,80 56,91 70,91 C84,91 95,80 95,54 C95,34 45,34 45,54 Z" fill="url(#s-kaelen)"/>
                    <path d="M47,50 C47,69 52,80 59,86" fill="none" stroke="#fff7ed" stroke-width="2" opacity="0.65"/>
                    <path d="M39,58 L33,34 L52,42 L58,18 L72,38 L88,20 L92,42 L107,36 L99,60 L84,46 L70,50 L54,46 Z" fill="url(#h-kaelen)"/>
                    <ellipse cx="56" cy="60" rx="6" ry="4.5" fill="#082f49"/>
                    <ellipse cx="56" cy="60" rx="4.2" ry="3" fill="#00f0ff"/>
                    <circle cx="54.2" cy="58.5" r="1.7" fill="#ffffff"/>
                    <ellipse cx="84" cy="60" rx="6" ry="4.5" fill="#082f49"/>
                    <ellipse cx="84" cy="60" rx="4.2" ry="3" fill="#00f0ff"/>
                    <circle cx="82.2" cy="58.5" r="1.7" fill="#ffffff"/>
                    <path d="M64,77 Q71,80 77,75" fill="none" stroke="#8c4327" stroke-width="2.2" stroke-linecap="round"/>
                </svg>`,
                lyra: `<svg viewBox="0 0 140 140" width="100%" height="100%">
                    <defs>
                        <radialGradient id="g-lyra" cx="50%" cy="40%" r="58%">
                            <stop offset="0%" stop-color="#22d3ee" stop-opacity="0.5"/>
                            <stop offset="65%" stop-color="#0f766e" stop-opacity="0.22"/>
                            <stop offset="100%" stop-color="#070b14" stop-opacity="1"/>
                        </radialGradient>
                        <linearGradient id="s-lyra" x1="0.2" y1="0.1" x2="0.85" y2="0.95">
                            <stop offset="0%" stop-color="#fff1f2"/>
                            <stop offset="65%" stop-color="#ffd5be"/>
                            <stop offset="100%" stop-color="#d49678"/>
                        </linearGradient>
                        <linearGradient id="h-lyra" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="#67e8f9"/>
                            <stop offset="50%" stop-color="#312e81"/>
                            <stop offset="100%" stop-color="#0d1424"/>
                        </linearGradient>
                    </defs>
                    <rect width="140" height="140" fill="url(#g-lyra)"/>
                    <circle cx="70" cy="64" r="46" fill="none" stroke="#22d3ee" stroke-width="1.5" opacity="0.55"/>
                    <path d="M35,48 C25,76 31,105 44,115 L54,95 L86,95 L96,115 C109,105 115,76 105,48 Z" fill="url(#h-lyra)"/>
                    <path d="M24,140 L38,97 L102,97 L116,140 Z" fill="#134e4a" stroke="#67e8f9" stroke-width="1.2" stroke-opacity="0.5"/>
                    <circle cx="70" cy="112" r="7.5" fill="#06b6d4" stroke="#ffb800" stroke-width="2"/>
                    <rect x="61" y="81" width="18" height="20" rx="5" fill="url(#s-lyra)"/>
                    <path d="M46,55 C46,80 56,90 70,90 C84,90 94,80 94,55 C94,35 46,35 46,55 Z" fill="url(#s-lyra)"/>
                    <path d="M42,54 Q55,28 70,42 Q85,28 98,54 Q84,42 70,48 Q56,42 42,54 Z" fill="url(#h-lyra)"/>
                    <polygon points="89,37 94,30 99,37 94,44" fill="#ffb800"/>
                    <ellipse cx="57" cy="61" rx="6" ry="4.8" fill="#164e63"/>
                    <ellipse cx="57" cy="61" rx="4.2" ry="3.4" fill="#22d3ee"/>
                    <circle cx="55.2" cy="59.2" r="1.8" fill="#ffffff"/>
                    <ellipse cx="83" cy="61" rx="6" ry="4.8" fill="#164e63"/>
                    <ellipse cx="83" cy="61" rx="4.2" ry="3.4" fill="#22d3ee"/>
                    <circle cx="81.2" cy="59.2" r="1.8" fill="#ffffff"/>
                    <path d="M65,76 Q70,79 75,76" fill="none" stroke="#be185d" stroke-width="2" stroke-linecap="round"/>
                </svg>`,
                orion: `<svg viewBox="0 0 140 140" width="100%" height="100%">
                    <defs>
                        <radialGradient id="g-orion" cx="50%" cy="40%" r="58%">
                            <stop offset="0%" stop-color="#ffb800" stop-opacity="0.5"/>
                            <stop offset="65%" stop-color="#92400e" stop-opacity="0.25"/>
                            <stop offset="100%" stop-color="#070b14" stop-opacity="1"/>
                        </radialGradient>
                        <linearGradient id="s-orion" x1="0.1" y1="0.1" x2="0.9" y2="0.95">
                            <stop offset="0%" stop-color="#fde6c4"/>
                            <stop offset="65%" stop-color="#e0a97d"/>
                            <stop offset="100%" stop-color="#9c5d33"/>
                        </linearGradient>
                        <linearGradient id="h-orion" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="#ffb800"/>
                            <stop offset="45%" stop-color="#44403c"/>
                            <stop offset="100%" stop-color="#1c1917"/>
                        </linearGradient>
                    </defs>
                    <rect width="140" height="140" fill="url(#g-orion)"/>
                    <polygon points="70,15 118,70 70,125 22,70" fill="none" stroke="#ffb800" stroke-width="1.4" opacity="0.45"/>
                    <path d="M20,140 L36,96 L104,96 L120,140 Z" fill="#292524" stroke="#ffb800" stroke-width="1.3" stroke-opacity="0.6"/>
                    <path d="M36,96 L70,128 L104,96" fill="none" stroke="#ffb800" stroke-width="3"/>
                    <rect x="60" y="81" width="20" height="20" rx="5" fill="url(#s-orion)"/>
                    <path d="M45,54 C45,80 56,91 70,91 C84,91 95,80 95,54 C95,34 45,34 45,54 Z" fill="url(#s-orion)"/>
                    <path d="M40,54 C38,26 98,22 100,56 C88,40 68,42 52,48 Z" fill="url(#h-orion)"/>
                    <rect x="48" y="54" width="18" height="10" rx="2" fill="rgba(7,11,20,0.65)" stroke="#ffb800" stroke-width="2"/>
                    <rect x="74" y="54" width="18" height="10" rx="2" fill="rgba(7,11,20,0.65)" stroke="#ffb800" stroke-width="2"/>
                    <line x1="66" y1="59" x2="74" y2="59" stroke="#ffb800" stroke-width="2.2"/>
                    <circle cx="57" cy="59" r="3" fill="#ffb800"/>
                    <circle cx="83" cy="59" r="3" fill="#ffb800"/>
                    <line x1="64" y1="78" x2="76" y2="78" stroke="#7c2d12" stroke-width="2.2" stroke-linecap="round"/>
                </svg>`,
                vespera: `<svg viewBox="0 0 140 140" width="100%" height="100%">
                    <defs>
                        <radialGradient id="g-vespera" cx="50%" cy="40%" r="58%">
                            <stop offset="0%" stop-color="#a855f7" stop-opacity="0.55"/>
                            <stop offset="65%" stop-color="#701a75" stop-opacity="0.25"/>
                            <stop offset="100%" stop-color="#070b14" stop-opacity="1"/>
                        </radialGradient>
                        <linearGradient id="s-vespera" x1="0.2" y1="0.1" x2="0.85" y2="0.95">
                            <stop offset="0%" stop-color="#fff1f2"/>
                            <stop offset="65%" stop-color="#fcd5ce"/>
                            <stop offset="100%" stop-color="#d18b78"/>
                        </linearGradient>
                        <linearGradient id="h-vespera" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="#f8fafc"/>
                            <stop offset="50%" stop-color="#c084fc"/>
                            <stop offset="100%" stop-color="#581c87"/>
                        </linearGradient>
                    </defs>
                    <rect width="140" height="140" fill="url(#g-vespera)"/>
                    <circle cx="70" cy="64" r="45" fill="none" stroke="#a855f7" stroke-width="1.5" stroke-dasharray="5 5" opacity="0.6"/>
                    <path d="M22,140 Q70,88 118,140 Z" fill="#1e1b4b" stroke="#a855f7" stroke-width="1.2" stroke-opacity="0.5"/>
                    <path d="M36,97 Q70,113 104,97 L96,113 Q70,125 44,113 Z" fill="#a855f7"/>
                    <rect x="61" y="81" width="18" height="20" rx="5" fill="url(#s-vespera)"/>
                    <path d="M46,55 C46,80 56,90 70,90 C84,90 94,80 94,55 C94,35 46,35 46,55 Z" fill="url(#s-vespera)"/>
                    <path d="M38,62 L42,28 L70,36 L98,28 L102,62 L88,46 L70,50 L52,46 Z" fill="url(#h-vespera)"/>
                    <ellipse cx="57" cy="60" rx="6" ry="4.5" fill="#4a044e"/>
                    <ellipse cx="57" cy="60" rx="4.2" ry="3.2" fill="#c084fc"/>
                    <circle cx="55.3" cy="58.5" r="1.8" fill="#ffffff"/>
                    <ellipse cx="83" cy="60" rx="6" ry="4.5" fill="#4a044e"/>
                    <ellipse cx="83" cy="60" rx="4.2" ry="3.2" fill="#c084fc"/>
                    <circle cx="81.3" cy="58.5" r="1.8" fill="#ffffff"/>
                    <path d="M64,76 Q70,79 76,76" fill="none" stroke="#9d174d" stroke-width="2" stroke-linecap="round"/>
                </svg>`,
                ignis: `<svg viewBox="0 0 140 140" width="100%" height="100%">
                    <defs>
                        <radialGradient id="g-ignis" cx="50%" cy="40%" r="58%">
                            <stop offset="0%" stop-color="#ff2a55" stop-opacity="0.65"/>
                            <stop offset="55%" stop-color="#ffb800" stop-opacity="0.28"/>
                            <stop offset="100%" stop-color="#070b14" stop-opacity="1"/>
                        </radialGradient>
                        <linearGradient id="s-ignis" x1="0.15" y1="0.1" x2="0.88" y2="0.95">
                            <stop offset="0%" stop-color="#ffe7cf"/>
                            <stop offset="65%" stop-color="#f0b688"/>
                            <stop offset="100%" stop-color="#a85d34"/>
                        </linearGradient>
                        <linearGradient id="h-ignis" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="#ffb800"/>
                            <stop offset="45%" stop-color="#ff2a55"/>
                            <stop offset="100%" stop-color="#7f1d1d"/>
                        </linearGradient>
                    </defs>
                    <rect width="140" height="140" fill="url(#g-ignis)"/>
                    <path d="M44,32 L52,18 L62,28 L70,14 L78,28 L88,18 L96,32 Z" fill="#ffb800" stroke="#78350f" stroke-width="1.2"/>
                    <path d="M18,140 L34,94 L106,94 L122,140 Z" fill="#070b14" stroke="#ff2a55" stroke-width="1.5"/>
                    <polygon points="70,96 56,120 70,134 84,120" fill="#ff2a55" stroke="#ffb800" stroke-width="1.8"/>
                    <rect x="60" y="81" width="20" height="20" rx="5" fill="url(#s-ignis)"/>
                    <path d="M45,54 C45,80 56,91 70,91 C84,91 95,80 95,54 C95,34 45,34 45,54 Z" fill="url(#s-ignis)"/>
                    <path d="M36,56 L32,32 L52,40 L70,26 L88,40 L108,32 L104,56 L88,44 L70,48 L52,44 Z" fill="url(#h-ignis)"/>
                    <rect x="49" y="57" width="14" height="6" rx="2.5" fill="#450a0a"/>
                    <rect x="50.5" y="58.2" width="11" height="3.6" rx="1.5" fill="#ff2a55"/>
                    <rect x="77" y="57" width="14" height="6" rx="2.5" fill="#450a0a"/>
                    <rect x="78.5" y="58.2" width="11" height="3.6" rx="1.5" fill="#ff2a55"/>
                    <path d="M63,78 Q70,82 77,78" fill="none" stroke="#7f1d1d" stroke-width="2.2" stroke-linecap="round"/>
                </svg>`
            };
            return portraits[agentId] || portraits.kaelen;
        }

        function buildCustomAvatarSVG(av = {}) {
            const cfg = {
                skin: av.skin || '#f4c7a1',
                hairStyle: av.hairStyle || 'spiky',
                hairColor: av.hairColor || '#00f0ff',
                mood: av.mood || 'confident',
                outfitColor: av.outfitColor || '#ff2a55',
                badge: av.badge || 'star'
            };

            const hairPaths = {
                spiky: `<path d="M22,44 L17,20 L34,27 L42,10 L54,25 L68,14 L65,36 L53,31 L42,35 L30,31 Z" fill="${cfg.hairColor}"/>`,
                bob: `<path d="M19,46 C19,17 65,17 65,46 L66,60 L56,57 L55,36 L29,36 L28,57 L18,60 Z" fill="${cfg.hairColor}"/>`,
                ponytail: `<circle cx="65" cy="24" r="10" fill="${cfg.hairColor}"/><path d="M21,45 C21,16 63,16 63,45 L55,34 L29,34 Z" fill="${cfg.hairColor}"/>`,
                waves: `<path d="M18,48 C15,24 30,12 43,14 C56,12 71,24 68,48 L60,44 C61,29 52,22 43,23 C34,22 25,29 26,44 Z" fill="${cfg.hairColor}"/>`
            };

            const eyePaths = cfg.mood === 'focused'
                ? `<line x1="29" y1="44" x2="38" y2="44" stroke="#070b14" stroke-width="2.6" stroke-linecap="round"/><line x1="48" y1="44" x2="57" y2="44" stroke="#070b14" stroke-width="2.6" stroke-linecap="round"/><circle cx="33.5" cy="46.5" r="2.2" fill="#070b14"/><circle cx="52.5" cy="46.5" r="2.2" fill="#070b14"/>`
                : cfg.mood === 'cheerful'
                    ? `<path d="M29,45 Q33.5,40 38,45" fill="none" stroke="#070b14" stroke-width="2.5" stroke-linecap="round"/><path d="M48,45 Q52.5,40 57,45" fill="none" stroke="#070b14" stroke-width="2.5" stroke-linecap="round"/>`
                    : `<circle cx="33.5" cy="45" r="3" fill="#070b14"/><circle cx="52.5" cy="45" r="3" fill="#070b14"/><circle cx="32.5" cy="43.8" r="1.1" fill="#ffffff"/><circle cx="51.5" cy="43.8" r="1.1" fill="#ffffff"/>`;

            const mouthPath = cfg.mood === 'cheerful'
                ? `<path d="M38,54 Q43,60 48,54" fill="none" stroke="#7c2d12" stroke-width="2.2" stroke-linecap="round"/>`
                : cfg.mood === 'focused'
                    ? `<line x1="39" y1="55" x2="47" y2="55" stroke="#7c2d12" stroke-width="2.2" stroke-linecap="round"/>`
                    : `<path d="M38,55 Q43,58 48,54" fill="none" stroke="#7c2d12" stroke-width="2.2" stroke-linecap="round"/>`;

            const badgeEl = cfg.badge === 'crown'
                ? `<polygon points="34,14 38,7 43,12 48,7 52,14" fill="#ffb800" stroke="#070b14" stroke-width="1"/>`
                : cfg.badge === 'flame'
                    ? `<circle cx="71" cy="71" r="7" fill="#ff2a55" stroke="#ffb800" stroke-width="1.5"/>`
                    : `<circle cx="71" cy="71" r="7" fill="#00f0ff" stroke="#070b14" stroke-width="1.5"/>`;

            return `<svg viewBox="0 0 86 86" width="100%" height="100%">
                <defs>
                    <radialGradient id="av-bg-${cfg.outfitColor.replace('#','')}" cx="50%" cy="35%" r="65%">
                        <stop offset="0%" stop-color="${cfg.hairColor}" stop-opacity="0.38"/>
                        <stop offset="100%" stop-color="#070b14" stop-opacity="1"/>
                    </radialGradient>
                </defs>
                <rect width="86" height="86" fill="url(#av-bg-${cfg.outfitColor.replace('#','')})"/>
                <path d="M14,86 Q43,62 72,86 Z" fill="${cfg.outfitColor}"/>
                <rect x="37" y="59" width="12" height="10" rx="3" fill="${cfg.skin}"/>
                <ellipse cx="43" cy="44" rx="18" ry="20" fill="${cfg.skin}"/>
                ${eyePaths}
                ${mouthPath}
                ${hairPaths[cfg.hairStyle] || hairPaths.spiky}
                ${badgeEl}
            </svg>`;
        }

        function getBossSVG(subjectId) {
            const palette = {
                maths: { main: '#00f0ff', core: '#1d4ed8', eye: '#ffb800' },
                science: { main: '#34d399', core: '#047857', eye: '#00f0ff' },
                sst: { main: '#ffb800', core: '#92400e', eye: '#fde68a' },
                english: { main: '#a855f7', core: '#6b21a8', eye: '#fdf4ff' },
                hindi: { main: '#ff2a55', core: '#881337', eye: '#ffb800' }
            };
            const p = palette[subjectId] || palette.maths;
            return `<svg viewBox="0 0 140 140" width="100%" height="100%">
                <defs>
                    <radialGradient id="b-bg-${subjectId}" cx="50%" cy="45%" r="60%">
                        <stop offset="0%" stop-color="${p.main}" stop-opacity="0.45"/>
                        <stop offset="100%" stop-color="#070b14" stop-opacity="1"/>
                    </radialGradient>
                </defs>
                <rect width="140" height="140" fill="url(#b-bg-${subjectId})"/>
                <polygon points="70,12 114,44 98,108 42,108 26,44" fill="${p.core}" stroke="${p.main}" stroke-width="2.5"/>
                <polygon points="70,24 98,48 88,92 52,92 42,48" fill="#0d1424" stroke="${p.main}" stroke-width="1.5"/>
                <path d="M36,34 L18,16 L46,24 Z" fill="${p.main}"/>
                <path d="M104,34 L122,16 L94,24 Z" fill="${p.main}"/>
                <ellipse cx="55" cy="60" rx="8" ry="5" fill="${p.eye}"/>
                <ellipse cx="85" cy="60" rx="8" ry="5" fill="${p.eye}"/>
                <circle cx="55" cy="60" r="2.8" fill="#070b14"/>
                <circle cx="85" cy="60" r="2.8" fill="#070b14"/>
                <path d="M52,80 L62,74 L70,82 L78,74 L88,80" fill="none" stroke="${p.main}" stroke-width="2.5"/>
            </svg>`;
        }

        /* =========================================================================
           4. TRICKY CBSE PYQ LEVELS (OBJECTIVE, KRILLION 1-WORD & SUBJECTIVE)
           ========================================================================= */
        const SUBJECTS = {
            maths: {
                id: 'maths',
                name: 'Mathematics',
                code: 'MATH-041',
                color: '#00f0ff',
                bossName: 'Quadratic & Trig Warden',
                levels: [
                    {
                        levelNum: 1,
                        mode: 'mcq',
                        modeLabel: 'TRAP OBJECTIVE DUEL',
                        title: 'Quadratic Distinct Real Roots Trap',
                        tag: 'CBSE PYQ • SIGN TRAP',
                        bossHp: 220,
                        points: 45,
                        xp: 60,
                        question: 'For which values of k does 2x² + kx + 3 = 0 have TWO DISTINCT REAL ROOTS?',
                        options: [
                            'k = ±2√6',
                            'k > 2√6 or k < -2√6',
                            '-2√6 < k < 2√6',
                            'k ≥ 2√6'
                        ],
                        correctIndex: 1,
                        explanation: 'Two distinct real roots require D = b² - 4ac > 0 ⇒ k² - 24 > 0 ⇒ |k| > 2√6, so k > 2√6 or k < -2√6.',
                        trapAnalysis: 'D = 0 gives equal roots (±2√6), while -2√6 < k < 2√6 corresponds to imaginary roots (D < 0).'
                    },
                    {
                        levelNum: 2,
                        mode: 'krillion',
                        modeLabel: 'KRILLION 1-WORD STRIKE',
                        title: 'Polynomial Zeroes Reciprocal Blitz',
                        tag: 'CBSE PYQ • 1-WORD STRIKE',
                        bossHp: 280,
                        points: 55,
                        xp: 75,
                        hint: 'Enter exact fraction or integer (e.g., -7/3)',
                        question: 'If α and β are zeroes of 6x² - 7x - 3, strike with the exact value of (1/α + 1/β).',
                        accepted: ['-7/3', '-2.33'],
                        displayAnswer: '-7/3',
                        explanation: '1/α + 1/β = (α + β)/(αβ) = (7/6) ÷ (-3/6) = -7/3.'
                    },
                    {
                        levelNum: 3,
                        mode: 'krillion',
                        modeLabel: 'KRILLION 1-WORD STRIKE',
                        title: 'Secant-Tangent Identity Strike',
                        tag: 'CBSE PYQ • 1-WORD STRIKE',
                        bossHp: 330,
                        points: 65,
                        xp: 85,
                        hint: 'Enter exact number',
                        question: 'Evaluate in one word/number: 9sec²A - 9tan²A.',
                        accepted: ['9', 'nine'],
                        displayAnswer: '9',
                        explanation: '9(sec²A - tan²A) = 9 × 1 = 9.'
                    },
                    {
                        levelNum: 4,
                        mode: 'subjective',
                        modeLabel: 'BOSS FINISHER (3M)',
                        title: 'AP Sum Sₙ to nth Term aₙ',
                        tag: 'CBSE PYQ • 3 MARKS',
                        bossHp: 460,
                        points: 80,
                        xp: 110,
                        question: 'If the sum of first n terms of an AP is Sₙ = 3n² + 5n and its mth term is 164, show how aₙ is found and find m.',
                        keywords: ['164', '6n', '27', 'sn', 'common difference'],
                        minMatchRatio: 0.4,
                        markingScheme: '• aₙ = Sₙ - Sₙ₋₁ = (3n² + 5n) - [3(n-1)² + 5(n-1)] = 6n + 2 (with common difference d = 6).\n• Given aₘ = 6m + 2 = 164 ⇒ 6m = 162 ⇒ m = 27.',
                        trapAnalysis: 'Never treat Sₙ itself as the nth term; always use aₙ = Sₙ - Sₙ₋₁ or find a₁ = S₁ and d.'
                    }
                ]
            },
            science: {
                id: 'science',
                name: 'Science',
                code: 'SCI-086',
                color: '#34d399',
                bossName: 'Lenses & Carbon Chimera',
                levels: [
                    {
                        levelNum: 1,
                        mode: 'mcq',
                        modeLabel: 'TRAP OBJECTIVE DUEL',
                        title: 'Zero Net Power Lens Trap',
                        tag: 'CBSE PYQ • ASSERTION-REASON',
                        bossHp: 220,
                        points: 45,
                        xp: 60,
                        question: 'A convex lens (+5D) and concave lens (-5D) are in contact. Which statement is accurate?',
                        options: [
                            'Net focal length is 0 cm',
                            'Net power is 0D and focal length is infinite (acts like a thin plane glass slab)',
                            'It behaves like a strong converging lens of +10D',
                            'Refraction never occurs at the surfaces'
                        ],
                        correctIndex: 1,
                        explanation: 'P = P₁ + P₂ = +5D - 5D = 0D. Since f = 1/P, zero power corresponds to infinite focal length.',
                        trapAnalysis: 'Zero power does NOT mean zero focal length—it means f = ∞.'
                    },
                    {
                        levelNum: 2,
                        mode: 'krillion',
                        modeLabel: 'KRILLION 1-WORD STRIKE',
                        title: 'Amphoteric Metal Oxide Strike',
                        tag: 'CBSE PYQ • 1-WORD STRIKE',
                        bossHp: 280,
                        points: 55,
                        xp: 75,
                        hint: 'Type 1 metal name (e.g., Aluminium)',
                        question: 'Besides zinc oxide, which common metal oxide reacts with BOTH acids and bases to form salt and water?',
                        accepted: ['aluminium', 'aluminum', 'al'],
                        displayAnswer: 'Aluminium (Al₂O₃)',
                        explanation: 'Al₂O₃ and ZnO are amphoteric oxides.'
                    },
                    {
                        levelNum: 3,
                        mode: 'krillion',
                        modeLabel: 'KRILLION 1-WORD STRIKE',
                        title: 'Muscle Fatigue Acid Strike',
                        tag: 'CBSE PYQ • 1-WORD STRIKE',
                        bossHp: 330,
                        points: 65,
                        xp: 85,
                        hint: 'Type 1-word acid name',
                        question: 'Sudden vigorous exercise in oxygen deficit converts pyruvate into which acid in human muscle cells?',
                        accepted: ['lactic', 'lactic acid'],
                        displayAnswer: 'Lactic (acid)',
                        explanation: 'Anaerobic breakdown in muscle cells produces lactic acid.'
                    },
                    {
                        levelNum: 4,
                        mode: 'subjective',
                        modeLabel: 'BOSS FINISHER (3M)',
                        title: 'Esterification vs Saponification',
                        tag: 'CBSE PYQ • 3 MARKS',
                        bossHp: 460,
                        points: 80,
                        xp: 110,
                        question: 'Distinguish between Esterification and Saponification with reactants, products, and one use of each.',
                        keywords: ['carboxylic', 'alcohol', 'ester', 'naoh', 'soap'],
                        minMatchRatio: 0.4,
                        markingScheme: '• Esterification: Carboxylic acid + Alcohol (acid catalyst) → Sweet-smelling Ester + Water; used in perfumes/flavoring.\n• Saponification: Ester + NaOH → Soap (sodium salt of fatty acid) + Alcohol; used in soap making.',
                        trapAnalysis: 'Do not confuse ester formation (acid + alcohol) with soap formation (ester + alkali).'
                    }
                ]
            },
            sst: {
                id: 'sst',
                name: 'Social Science',
                code: 'SST-087',
                color: '#ffb800',
                bossName: 'Federalism & Pact Warden',
                levels: [
                    {
                        levelNum: 1,
                        mode: 'mcq',
                        modeLabel: 'TRAP OBJECTIVE DUEL',
                        title: 'Civil Disobedience Relaunch Trap',
                        tag: 'CBSE PYQ • CHRONOLOGY TRAP',
                        bossHp: 220,
                        points: 45,
                        xp: 60,
                        question: 'Why did Mahatma Gandhi relaunch the Civil Disobedience Movement after returning from London in late 1931?',
                        options: [
                            'Salt tax was abolished in 1930',
                            'Negotiations failed, harsh ordinances resumed, and key leaders like Ghaffar Khan & Nehru were imprisoned',
                            'Chauri Chaura happened in December 1931',
                            'The Simon Commission supported Purna Swaraj'
                        ],
                        correctIndex: 1,
                        explanation: 'After the Second Round Table Conference broke down, British repression intensified, leading to the relaunch in 1932.',
                        trapAnalysis: 'Chauri Chaura (1922) ended Non-Cooperation, not Civil Disobedience.'
                    },
                    {
                        levelNum: 2,
                        mode: 'krillion',
                        modeLabel: 'KRILLION 1-WORD STRIKE',
                        title: 'Zollverein Union Strike',
                        tag: 'CBSE PYQ • 1-WORD STRIKE',
                        bossHp: 280,
                        points: 55,
                        xp: 75,
                        hint: 'Type 1-word country name',
                        question: 'Formed in 1834 under Prussian initiative, the Zollverein abolished customs barriers across which nation?',
                        accepted: ['germany', 'german'],
                        displayAnswer: 'Germany',
                        explanation: 'The Zollverein reduced currencies and strengthened economic unity across German states.'
                    },
                    {
                        levelNum: 3,
                        mode: 'krillion',
                        modeLabel: 'KRILLION 1-WORD STRIKE',
                        title: 'Formal Banking Supervisor Strike',
                        tag: 'CBSE PYQ • 1-WORD STRIKE',
                        bossHp: 330,
                        points: 65,
                        xp: 85,
                        hint: 'Type RBI or Reserve Bank',
                        question: 'Which central bank institution supervises formal credit sources and cash reserve rules in India?',
                        accepted: ['rbi', 'reserve bank', 'reserve bank of india'],
                        displayAnswer: 'RBI',
                        explanation: 'The Reserve Bank of India (RBI) monitors commercial banks and credit policies.'
                    },
                    {
                        levelNum: 4,
                        mode: 'subjective',
                        modeLabel: 'BOSS FINISHER (3M)',
                        title: 'Coming Together vs Holding Together Federation',
                        tag: 'CBSE PYQ • 3 MARKS',
                        bossHp: 460,
                        points: 80,
                        xp: 110,
                        question: 'Differentiate between Coming Together and Holding Together federations with one example and power-sharing contrast.',
                        keywords: ['usa', 'india', 'equal', 'centre', 'states'],
                        minMatchRatio: 0.4,
                        markingScheme: '• Coming Together (e.g., USA): Independent states unite; constituent units generally have equal power.\n• Holding Together (e.g., India): Large nation divides power with states; Central government often holds greater power.',
                        trapAnalysis: 'India is a Holding Together federation, while the USA is a Coming Together federation.'
                    }
                ]
            },
            english: {
                id: 'english',
                name: 'English',
                code: 'ENG-184',
                color: '#a855f7',
                bossName: 'Irony & Concord Specter',
                levels: [
                    {
                        levelNum: 1,
                        mode: 'mcq',
                        modeLabel: 'TRAP OBJECTIVE DUEL',
                        title: 'A Letter to God: Situational Irony',
                        tag: 'CBSE PYQ • LITERATURE TRAP',
                        bossHp: 220,
                        points: 45,
                        xp: 60,
                        question: 'What creates the central irony at the end of "A Letter to God"?',
                        options: [
                            'Lencho secretly kept the remaining 30 pesos',
                            'Lencho calls the helpful post-office workers "crooks" despite their selfless 70-peso collection',
                            'The hailstorm was predicted by the postmaster',
                            'Lencho never mailed the first letter'
                        ],
                        correctIndex: 1,
                        explanation: 'The postmaster and clerks pooled money to help Lencho, yet he accuses them of stealing from his letter.',
                        trapAnalysis: 'The post office staff did not steal the missing 30 pesos.'
                    },
                    {
                        levelNum: 2,
                        mode: 'krillion',
                        modeLabel: 'KRILLION 1-WORD STRIKE',
                        title: 'Fire and Ice Device Strike',
                        tag: 'CBSE PYQ • 1-WORD STRIKE',
                        bossHp: 280,
                        points: 55,
                        xp: 75,
                        hint: 'Type 1-word literary device',
                        question: 'In Frost’s "Fire and Ice", desire and hatred are represented through fire and ice. Name the device in one word.',
                        accepted: ['symbolism', 'metaphor'],
                        displayAnswer: 'Symbolism',
                        explanation: 'Fire symbolizes desire and ice symbolizes hatred.'
                    },
                    {
                        levelNum: 3,
                        mode: 'krillion',
                        modeLabel: 'KRILLION 1-WORD STRIKE',
                        title: 'Subject-Verb Concord Strike',
                        tag: 'CBSE GRAMMAR • 1-WORD STRIKE',
                        bossHp: 330,
                        points: 65,
                        xp: 85,
                        hint: 'Type "is" or "are"',
                        question: 'Fill the verb: "The quality of these apples ____ poor." (Type: is or are)',
                        accepted: ['is'],
                        displayAnswer: 'is',
                        explanation: 'The singular head noun "quality" governs the verb "is".'
                    },
                    {
                        levelNum: 4,
                        mode: 'subjective',
                        modeLabel: 'BOSS FINISHER (3M)',
                        title: 'The Ball Poem: Loss & External Money',
                        tag: 'CBSE PYQ • 3 MARKS',
                        bossHp: 460,
                        points: 80,
                        xp: 110,
                        question: 'Why does the poet call money "external" and refrain from buying the boy another ball in "The Ball Poem"?',
                        keywords: ['external', 'loss', 'grief', 'responsibility', 'money'],
                        minMatchRatio: 0.4,
                        markingScheme: '• Money is "external" because it cannot replace emotional memories or heal inner grief.\n• Experiencing loss helps the boy grow up and understand responsibility.',
                        trapAnalysis: 'Do not portray the poet as uncaring; letting the boy grieve fosters maturity.'
                    }
                ]
            },
            hindi: {
                id: 'hindi',
                name: 'Hindi (Course A)',
                code: 'HIN-002',
                color: '#ff2a55',
                bossName: 'Kavya & Vyakaran Ronin',
                levels: [
                    {
                        levelNum: 1,
                        mode: 'mcq',
                        modeLabel: 'TRAP OBJECTIVE DUEL',
                        title: 'सूरदास के पद: हारिल की लकड़ी',
                        tag: 'CBSE PYQ • भावार्थ ट्रैप',
                        bossHp: 220,
                        points: 45,
                        xp: 60,
                        question: 'गोपियों ने खुद को "हारिल की लकड़ी" क्यों कहा है?',
                        options: [
                            'क्योंकि वे निर्गुण योग चाहती हैं',
                            'क्योंकि जिस तरह हारिल लकड़ी को नहीं छोड़ता, वैसे ही गोपियाँ श्रीकृष्ण को दृढ़ता से थामे हैं',
                            'क्योंकि वे मथुरा जाना चाहती हैं',
                            'क्योंकि लकड़ी सूख चुकी है'
                        ],
                        correctIndex: 1,
                        explanation: 'यह गोपियों के अनन्य व अटूट प्रेम को दर्शाता है।',
                        trapAnalysis: 'यह योग स्वीकार करने का नहीं, बल्कि अटूट प्रेम का प्रतीक है।'
                    },
                    {
                        levelNum: 2,
                        mode: 'krillion',
                        modeLabel: 'KRILLION 1-WORD STRIKE',
                        title: 'वाक्य भेद: मिश्र वाक्य',
                        tag: 'CBSE व्याकरण • 1-WORD STRIKE',
                        bossHp: 280,
                        points: 55,
                        xp: 75,
                        hint: 'एक शब्द लिखें: सरल / संयुक्त / मिश्र',
                        question: '"जब वर्षा हुई तब मोर नाचने लगे।" — यह किस प्रकार का वाक्य है? (एक शब्द)',
                        accepted: ['मिश्र', 'मिश्र वाक्य', 'mishra'],
                        displayAnswer: 'मिश्र',
                        explanation: '"जब... तब..." आश्रित उपवाक्य होने से यह मिश्र वाक्य है।'
                    },
                    {
                        levelNum: 3,
                        mode: 'krillion',
                        modeLabel: 'KRILLION 1-WORD STRIKE',
                        title: 'लखनवी अंदाज़ लेखक',
                        tag: 'CBSE PYQ • 1-WORD STRIKE',
                        bossHp: 330,
                        points: 65,
                        xp: 85,
                        hint: 'एक शब्द में लेखक का नाम लिखें',
                        question: '"लखनवी अंदाज़" के लेखक का नाम एक शब्द में लिखें।',
                        accepted: ['यशपाल', 'yashpal'],
                        displayAnswer: 'यशपाल',
                        explanation: '"लखनवी अंदाज़" व्यंग्य के लेखक यशपाल हैं।'
                    },
                    {
                        levelNum: 4,
                        mode: 'subjective',
                        modeLabel: 'BOSS FINISHER (3M)',
                        title: 'नेताजी का चश्मा: सरकंडे का चश्मा',
                        tag: 'CBSE PYQ • 3 MARKS',
                        bossHp: 460,
                        points: 80,
                        xp: 110,
                        question: '"नेताजी का चश्मा" में मूर्ति पर सरकंडे का चश्मा लगना क्या संदेश देता है?',
                        keywords: ['देशभक्ति', 'बच्चों', 'पीढ़ी', 'भविष्य', 'चश्मा'],
                        minMatchRatio: 0.4,
                        markingScheme: '• मूर्ति पर सरकंडे का चश्मा यह दर्शाता है कि आने वाली पीढ़ी (बच्चों) में देशभक्ति जीवित है।\n• संसाधनों के अभाव में भी सच्ची भावना से देशप्रेम प्रकट किया जा सकता है।',
                        trapAnalysis: 'केवल घटना न लिखें; भावी पीढ़ी की देशभक्ति का प्रतीकार्थ अवश्य लिखें।'
                    }
                ]
            }
        };

        /* =========================================================================
           5. ELEMENTAL FLASHCARDS (CHARACTER-THEMED + POINTS REWARD)
           ========================================================================= */
        const LEGACY_FLASHCARDS = [
            { id: 'fc1', subject: 'maths', agentId: 'kaelen', reward: 35, front: 'Quadratic Discriminant Formula & Equal Root Condition', back: 'D = b² - 4ac. Equal real roots occur when D = 0; two distinct real roots when D > 0.', checkQ: 'Equal real roots occur when D is ___ zero? (Type: equal or greater)', checkAns: ['equal', 'zero', '0'] },
            { id: 'fc2', subject: 'maths', agentId: 'orion', reward: 40, front: 'Section Formula (Internal Division in ratio m:n)', back: 'P(x, y) = [ (mx₂ + nx₁)/(m + n) , (my₂ + ny₁)/(m + n) ]', checkQ: 'Midpoint is internal division in ratio 1 : ___?', checkAns: ['1', 'one'] },
            { id: 'fc3', subject: 'science', agentId: 'lyra', reward: 40, front: 'Lens Formula & Magnification Sign Rule', back: '1/f = 1/v - 1/u | m = h′/h = +v/u (for lenses). Power P = 1/f (f in metres).', checkQ: 'SI unit of lens power is ___?', checkAns: ['dioptre', 'diopter', 'd'] },
            { id: 'fc4', subject: 'science', agentId: 'kaelen', reward: 40, front: 'Joule’s Law of Heating & Commercial Energy Unit', back: 'H = I²Rt | 1 kWh = 3.6 × 10⁶ Joules.', checkQ: '1 kWh equals how many million joules? (Type: 3.6)', checkAns: ['3.6'] },
            { id: 'fc5', subject: 'sst', agentId: 'orion', reward: 45, front: 'Napoleonic Code (1804) & Zollverein (1834)', back: '1804 Civil Code established equality before law & abolished feudal privileges; 1834 Zollverein removed German tariff barriers.', checkQ: 'Which year did the Zollverein form? (Type: 1834)', checkAns: ['1834'] },
            { id: 'fc6', subject: 'sst', agentId: 'ignis', reward: 50, front: '73rd & 74th Amendments (1992) Decentralisation', back: 'Mandated regular local elections, reserved seats for SC/ST/women, and created State Election Commissions.', checkQ: 'Which body conducts panchayat & municipal elections? (1 word: state)', checkAns: ['state', 'state election commission'] },
            { id: 'fc7', subject: 'english', agentId: 'vespera', reward: 40, front: 'Poetic Device: Anaphora vs Personification', back: 'Anaphora repeats opening words across lines; Personification gives human traits to non-human things.', checkQ: 'Giving human traits to non-human things is called ___?', checkAns: ['personification'] },
            { id: 'fc8', subject: 'hindi', agentId: 'vespera', reward: 45, front: 'संयुक्त वाक्य vs मिश्र वाक्य पहचान', back: 'संयुक्त में स्वतंत्र उपवाक्य (और, परंतु, लेकिन) जुड़ते हैं; मिश्र में मुख्य व आश्रित उपवाक्य (जब... तब..., जो... वह...) होते हैं।', checkQ: '"जब... तब..." किस वाक्य का संकेत है? (एक शब्द: मिश्र)', checkAns: ['मिश्र', 'mishra'] }
        ];

        /* =========================================================================
           6. NCERT ONE-PAGE NOTES (ALL CHAPTERS ACROSS SUBJECTS)
           ========================================================================= */
        const NCERT_NOTES = {
            maths: [
                { ch: 'Ch 01', title: 'Real Numbers', key: 'Fundamental Theorem of Arithmetic; HCF × LCM = a × b (for 2 positive integers); irrationality proof of √2, √3, √5.', tip: 'State clearly that if prime p divides a², then p divides a.' },
                { ch: 'Ch 02', title: 'Polynomials', key: 'Zeroes = x-intercepts of y = p(x). For ax² + bx + c: α + β = -b/a, αβ = c/a.', tip: 'Check missing linear or constant terms (set coefficient to 0).' },
                { ch: 'Ch 03', title: 'Pair of Linear Equations in Two Variables', key: 'Unique sol: a₁/a₂ ≠ b₁/b₂ | Infinitely many: a₁/a₂ = b₁/b₂ = c₁/c₂ | No sol: a₁/a₂ = b₁/b₂ ≠ c₁/c₂.', tip: 'Define x and y with exact units before forming equations.' },
                { ch: 'Ch 04', title: 'Quadratic Equations', key: 'x = [-b ± √(b² - 4ac)] / 2a | D > 0 (distinct real), D = 0 (equal real), D < 0 (no real roots).', tip: 'Verify whether the question asks for equal roots or distinct real roots.' },
                { ch: 'Ch 05', title: 'Arithmetic Progressions', key: 'aₙ = a + (n - 1)d | Sₙ = (n/2)[2a + (n - 1)d] | aₙ = Sₙ - Sₙ₋₁.', tip: 'Use a₁ = S₁ and a₂ = S₂ - S₁ when sum formula is given.' },
                { ch: 'Ch 06', title: 'Triangles', key: 'BPT (Thales): line parallel to one side divides other two sides proportionally. Criteria: AA, SSS, SAS.', tip: 'Write similar triangle vertices in exact corresponding order.' },
                { ch: 'Ch 07', title: 'Coordinate Geometry', key: 'Distance = √[(x₂-x₁)² + (y₂-y₁)²] | Section formula & Midpoint ((x₁+x₂)/2, (y₁+y₂)/2).', tip: 'Point on X-axis is (x, 0) and on Y-axis is (0, y).' },
                { ch: 'Ch 08', title: 'Introduction to Trigonometry', key: 'sin²θ + cos²θ = 1 | 1 + tan²θ = sec²θ | 1 + cot²θ = cosec²θ.', tip: 'Reduce complex identities to sin θ and cos θ.' },
                { ch: 'Ch 09', title: 'Some Applications of Trigonometry', key: 'Use tan θ = Perpendicular / Base for towers, cliffs, and shadows; angle of elevation = angle of depression.', tip: 'Draw a clean right-angled triangle diagram first.' },
                { ch: 'Ch 10', title: 'Circles', key: 'Tangent ⊥ radius at point of contact; tangents from an external point are equal in length.', tip: 'Apply Pythagoras theorem in the radius-tangent right triangle.' },
                { ch: 'Ch 11', title: 'Areas Related to Circles', key: 'Sector area = (θ/360°)πr² | Arc length = (θ/360°)2πr | Segment = Sector - Triangle.', tip: 'Subtract triangle area when finding a minor segment.' },
                { ch: 'Ch 12', title: 'Surface Areas & Volumes', key: 'Cone CSA = πrl, Vol = ⅓πr²h | Sphere SA = 4πr², Vol = 4/3πr³ | Cylinder Vol = πr²h.', tip: 'Exclude internal joined faces when computing combined surface area.' },
                { ch: 'Ch 13', title: 'Statistics', key: 'Mean, Mode = l + [(f₁-f₀)/(2f₁-f₀-f₂)]×h, Median = l + [(N/2 - cf)/f]×h; 3 Median = Mode + 2 Mean.', tip: 'Convert inclusive class intervals into continuous intervals first.' },
                { ch: 'Ch 14', title: 'Probability', key: 'P(E) = Favourable outcomes / Total outcomes; 0 ≤ P(E) ≤ 1; P(E) + P(not E) = 1.', tip: 'Probability can never exceed 1 or be negative.' }
            ],
            science: [
                { ch: 'Ch 01', title: 'Chemical Reactions & Equations', key: 'Combination, Decomposition, Displacement, Double Displacement, Redox; corrosion & rancidity prevention.', tip: 'Balance equations and write physical states (s, l, g, aq).' },
                { ch: 'Ch 02', title: 'Acids, Bases & Salts', key: 'pH scale (0–14); tooth decay < 5.5; NaHCO₃, Na₂CO₃·10H₂O, CaOCl₂, and Plaster of Paris (CaSO₄·½H₂O).', tip: 'Add acid slowly to water with stirring to prevent splashing.' },
                { ch: 'Ch 03', title: 'Metals & Non-Metals', key: 'Reactivity series; roasting (sulphide in excess air) vs calcination (carbonate in limited air); ionic properties.', tip: 'Thermit reaction reduces metal oxides using aluminium.' },
                { ch: 'Ch 04', title: 'Carbon & its Compounds', key: 'Catenation & tetravalency; esterification, saponification (soap), and micelle cleansing action.', tip: 'Ethanoic acid reacts with carbonates/hydrogencarbonates to release CO₂.' },
                { ch: 'Ch 05', title: 'Life Processes', key: 'Photosynthesis, cellular/muscle respiration, double circulation, xylem/phloem transport, and nephron filtration.', tip: 'Contrast aerobic (mitochondria) vs anaerobic pathways.' },
                { ch: 'Ch 06', title: 'Control & Coordination', key: 'Reflex arc (spinal cord), brain lobes, plant hormones (auxin, gibberellins, cytokinins, ABA), endocrine glands.', tip: 'Link thyroxine to iodine and insulin to blood glucose.' },
                { ch: 'Ch 07', title: 'How do Organisms Reproduce?', key: 'Asexual modes, sexual reproduction, pollination/fertilisation in plants, human reproductive health & sex determination.', tip: 'Father’s sperm (X or Y) determines biological sex.' },
                { ch: 'Ch 08', title: 'Heredity', key: 'Monohybrid F₂ phenotypic ratio 3:1 (genotypic 1:2:1); dihybrid 9:3:3:1; dominant vs recessive traits.', tip: 'DNA segments (genes) code for proteins that shape traits.' },
                { ch: 'Ch 09', title: 'Light — Reflection & Refraction', key: '1/f = 1/v + 1/u (mirror) | 1/f = 1/v - 1/u (lens) | n = c/v | Power P = 1/f.', tip: 'Apply Cartesian sign convention consistently.' },
                { ch: 'Ch 10', title: 'Human Eye & Colourful World', key: 'Myopia (concave lens), Hypermetropia (convex lens), dispersion, scattering, blue sky & Tyndall effect.', tip: 'Shorter wavelengths scatter more strongly than red light.' },
                { ch: 'Ch 11', title: 'Electricity', key: 'V = IR | R = ρl/A | Series Rₛ = ΣR | Parallel 1/Rₚ = Σ(1/R) | P = VI = I²R = V²/R | H = I²Rt.', tip: '1 kWh = 3.6 × 10⁶ J.' },
                { ch: 'Ch 12', title: 'Magnetic Effects of Electric Current', key: 'Right-hand thumb rule, solenoid magnetic field, Fleming’s left-hand rule, domestic AC & fuse safety.', tip: 'Magnetic field lines never intersect.' },
                { ch: 'Ch 13', title: 'Our Environment', key: 'Food chains, 10% energy transfer law, biomagnification, and stratospheric ozone protection.', tip: 'Explain why food chains stay short (3–4 trophic levels).' }
            ],
            sst: [
                { ch: 'Hist 01', title: 'Rise of Nationalism in Europe', key: '1804 Napoleonic Code, 1815 Treaty of Vienna, 1834 Zollverein, 1848 liberal revolutions, unification of Italy & Germany.', tip: 'Connect economic customs union (Zollverein) to German unity.' },
                { ch: 'Hist 02', title: 'Nationalism in India', key: '1917–18 satyagrahas, Rowlatt & Jallianwala Bagh, Non-Cooperation, Salt March & Civil Disobedience, Poona Pact.', tip: 'Practice historical map centers and dates.' },
                { ch: 'Hist 03', title: 'Making of a Global World', key: 'Pre-modern Silk Routes, trade, cultural exchange, and crop/disease movement across regions.', tip: 'Give specific examples of food and idea exchange.' },
                { ch: 'Hist 04', title: 'Age of Industrialisation', key: 'Proto-industrialisation, factory rise, Indian textiles, jobbers, and market strategies.', tip: 'Explain why handloom survived alongside factory cloth.' },
                { ch: 'Hist 05', title: 'Print Culture & Modern World', key: 'Gutenberg press, print revolution, reform debates, and Vernacular Press Act in colonial India.', tip: 'Link print access to wider literacy and public debate.' },
                { ch: 'Geo 01–07', title: 'Geography (Resources to Lifelines)', key: 'Soil types, wildlife & JFM, dams & rainwater harvesting, Kharif/Rabi/Zaid crops, minerals, manufacturing & transport/ports.', tip: 'Match climatic conditions (rainfall/temperature) to crops and soils.' },
                { ch: 'Civ 01–05', title: 'Political Science (Power Sharing to Democracy)', key: 'Horizontal/vertical power sharing, Union/State/Concurrent lists, 1992 local govt, parties & democratic outcomes.', tip: 'Give both prudential and moral reasons for power sharing.' },
                { ch: 'Eco 01–04', title: 'Economics (Development to Globalisation)', key: 'HDI & per capita income, Primary/Secondary/Tertiary sectors, GDP, formal/informal credit, SHGs & globalisation.', tip: 'Contrast bank loans (lower interest, collateral) with informal credit.' }
            ],
            english: [
                { ch: 'FF Prose', title: 'First Flight Prose (Ch 01–09)', key: 'A Letter to God, Long Walk to Freedom, Two Stories about Flying, Anne Frank, Glimpses of India, Mijbil, Madam Rides Bus, Sermon at Benares, Proposal.', tip: 'Focus on character motivation, turning points, and irony.' },
                { ch: 'FF Poems', title: 'First Flight Poems', key: 'Dust of Snow, Fire and Ice, Tiger in the Zoo, Ball Poem, Amanda, Animals, Trees, Fog, Custard the Dragon, For Anne Gregory.', tip: 'Identify poetic devices and central imagery in every stanza.' },
                { ch: 'FWF 01–09', title: 'Footprints Without Feet (Supplementary)', key: 'Triumph of Surgery, Thief’s Story, Midnight Visitor, Question of Trust, Footprints Without Feet, Making of Scientist, Necklace, Bholi, Book That Saved Earth.', tip: 'Highlight character growth (especially Hari Singh and Bholi).' }
            ],
            hindi: [
                { ch: 'क्षितिज काव्य', title: 'काव्य खंड (सूरदास से संगतकार तक)', key: 'सूरदास के पद, राम-लक्ष्मण-परशुराम संवाद, आत्मकथ्य, उत्साह व अट नहीं रही है, यह दंतुरित मुस्कान व फसल, संगतकार।', tip: 'काव्य का मूल भाव, प्रतीकार्थ और शिल्प सौंदर्य स्पष्ट लिखें।' },
                { ch: 'क्षितिज गद्य', title: 'गद्य खंड (नेताजी का चश्मा से संस्कृति तक)', key: 'नेताजी का चश्मा, बालगोबिन भगत, लखनवी अंदाज़, एक कहानी यह भी, नौबतखाने में इबादत, संस्कृति।', tip: 'व्यंग्य, संदेश व पात्रों की चारित्रिक विशेषताओं पर ध्यान दें।' },
                { ch: 'कृतिका', title: 'कृतिका पूरक पाठ्यपुस्तक', key: 'माता का अँचल, साना-साना हाथ जोड़ि, मैं क्यों लिखता हूँ।', tip: 'घटनाक्रम व संवेदनशील संदेश को सुव्यवस्थित रूप में प्रस्तुत करें।' }
            ]
        };

        /* =========================================================================
           7. STATE MANAGEMENT & PERSISTENCE
           ========================================================================= */
        const STORAGE_KEY = 'cbse_valor_ascension_gear_v2';
        const REGISTRY_KEY = 'cbse_valor_username_registry_v1';
        const USERS_DB_KEY = 'cbse_valor_real_users_v1';
        const DAY_MS = 24 * 60 * 60 * 1000;

        const RESERVED_USERNAMES = [
            'admin',
            'valor',
            'moderator',
            'system'
        ];

        const DEFAULT_STATE = {
            gmailId: '',
            hasLoggedIn: false,
            username: 'Cadet_Valor',
            passwordHash: '',
            vaultLocked: false,
            playerId: 'VLR-' + Math.random().toString(36).substring(2, 8).toUpperCase(),
            lastLoginAt: 0,
            last24hRewardAt: 0,
            loginStreak: 0,
            customAvatar: {
                skin: '#f4c7a1',
                hairStyle: 'spiky',
                hairColor: '#00f0ff',
                mood: 'confident',
                outfitColor: '#ff2a55',
                badge: 'star'
            },
            xp: 0,
            points: 0,
            streak: 0,
            equippedAgent: 'kaelen',
            unlockedAgents: ['kaelen'],
            gearUpgrades: {
                kaelen: { sword: 0, shield: 0, crown: 0 },
                lyra: { sword: 0, shield: 0, crown: 0 },
                orion: { sword: 0, shield: 0, crown: 0 },
                vespera: { sword: 0, shield: 0, crown: 0 },
                ignis: { sword: 0, shield: 0, crown: 0 }
            },
            unlockedLevels: { maths: 1, science: 1, sst: 1, english: 1, hindi: 1 },
            completedLevels: {},
            attemptedLevels: {},
            claimedFlashcards: {},
            attemptedFlashcards: {},
            statsBySubj: {
                maths: { attempts: 0, correct: 0, weakTopics: [] },
                science: { attempts: 0, correct: 0, weakTopics: [] },
                sst: { attempts: 0, correct: 0, weakTopics: [] },
                english: { attempts: 0, correct: 0, weakTopics: [] },
                hindi: { attempts: 0, correct: 0, weakTopics: [] }
            }
        };

        const RIVAL_TEMPLATES = [
            { id: 'r1', name: 'Aryan_X10', tag: 'RIVAL', agentId: 'orion', score: 110 },
            { id: 'r2', name: 'Riya_Ace', tag: 'RIVAL', agentId: 'lyra', score: 145 },
            { id: 'r3', name: 'Dev_Vanguard', tag: 'SQUAD', agentId: 'vespera', score: 85 }
        ];

        let state = loadState();
        let route = {
            tab: 'arena',
            subjectId: null,
            levelIndex: null,
            questionAnswered: false,
            flashSubj: 'all',
            flashChapter: 'all',
            flashAgent: 'all',
            flippedCards: {},
            codexSubj: 'maths',
            codexSearch: ''
        };

        let mp = {
            active: false,
            mode: 'quick',
            roomCode: '',
            duelMode: true,
            subjectFilter: 'all',
            questions: [],
            qIdx: 0,
            playerScore: 0,
            playerCorrect: 0,
            qStart: 0,
            answered: false,
            finished: false,
            rivals: [],
            log: 'Ready for live points race or friend room duel.'
        };

        let mpTicker = null;

        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return JSON.parse(JSON.stringify(DEFAULT_STATE));
                const p = JSON.parse(raw);
                const mergedGear = JSON.parse(JSON.stringify(DEFAULT_STATE.gearUpgrades));
                if (p.gearUpgrades && typeof p.gearUpgrades === 'object') {
                    Object.keys(mergedGear).forEach(k => {
                        if (p.gearUpgrades[k]) {
                            mergedGear[k] = { ...mergedGear[k], ...p.gearUpgrades[k] };
                        }
                    });
                }
                return {
                    ...DEFAULT_STATE,
                    ...p,
                    gmailId: typeof p.gmailId === 'string' ? p.gmailId.trim() : '',
                    hasLoggedIn: Boolean(p.hasLoggedIn),
                    username: typeof p.username === 'string' && p.username.trim() ? p.username.trim() : DEFAULT_STATE.username,
                    passwordHash: typeof p.passwordHash === 'string' ? p.passwordHash : '',
                    vaultLocked: Boolean(p.vaultLocked && p.passwordHash),
                    playerId: typeof p.playerId === 'string' && p.playerId.trim() ? p.playerId.trim() : DEFAULT_STATE.playerId,
                    lastLoginAt: Number(p.lastLoginAt) || 0,
                    last24hRewardAt: Number(p.last24hRewardAt) || 0,
                    loginStreak: Number(p.loginStreak) || 0,
                    customAvatar: { ...DEFAULT_STATE.customAvatar, ...(p.customAvatar || {}) },
                    gearUpgrades: mergedGear,
                    unlockedAgents: Array.isArray(p.unlockedAgents) && p.unlockedAgents.length ? p.unlockedAgents : ['kaelen'],
                    unlockedLevels: { ...DEFAULT_STATE.unlockedLevels, ...(p.unlockedLevels || {}) },
                    completedLevels: p.completedLevels || {},
                    attemptedLevels: p.attemptedLevels || {},
                    claimedFlashcards: p.claimedFlashcards || {},
                    attemptedFlashcards: p.attemptedFlashcards || {},
                    statsBySubj: { ...DEFAULT_STATE.statsBySubj, ...(p.statsBySubj || {}) }
                };
            } catch (_) {
                return JSON.parse(JSON.stringify(DEFAULT_STATE));
            }
        }

        // Backend username registry helper (checks reserved & registered usernames and suggests alternatives)
        const UsernameBackend = (() => {
            function readRegistry() {
                try {
                    const raw = localStorage.getItem(REGISTRY_KEY);
                    const parsed = raw ? JSON.parse(raw) : {};
                    return parsed && typeof parsed === 'object' ? parsed : {};
                } catch (_) {
                    return {};
                }
            }

            function writeRegistry(reg) {
                try {
                    localStorage.setItem(REGISTRY_KEY, JSON.stringify(reg));
                } catch (_) {}
            }

            function isTaken(candidate, currentPlayerId) {
                const norm = (candidate || '').trim().toLowerCase();
                if (!norm) return false;
                if (RESERVED_USERNAMES.includes(norm)) return true;
                const reg = readRegistry();
                const ownerId = reg[norm];
                if (ownerId && ownerId !== currentPlayerId) return true;
                return false;
            }

            function suggestAlternatives(baseName) {
                const clean = (baseName || 'ValorPlayer').trim().replace(/[^a-zA-Z0-9_]/g, '') || 'ValorPlayer';
                const pool = [
                    `${clean}_10`,
                    `${clean}_Pro`,
                    `Ace_${clean}`,
                    `${clean}_99`,
                    `The_${clean}`
                ];
                const unique = [];
                for (const s of pool) {
                    const trimmed = s.slice(0, 20);
                    if (!isTaken(trimmed, state.playerId) && !unique.includes(trimmed)) {
                        unique.push(trimmed);
                    }
                    if (unique.length >= 3) break;
                }
                while (unique.length < 3) {
                    const randCand = `${clean.slice(0, 13)}_${Math.floor(100 + Math.random() * 899)}`;
                    if (!isTaken(randCand, state.playerId) && !unique.includes(randCand)) {
                        unique.push(randCand);
                    }
                }
                return unique;
            }

            function claimUsername(username, playerId) {
                const norm = (username || '').trim().toLowerCase();
                if (!norm) return false;
                const reg = readRegistry();
                Object.keys(reg).forEach(k => {
                    if (reg[k] === playerId) delete reg[k];
                });
                reg[norm] = playerId;
                writeRegistry(reg);
                return true;
            }

            return { isTaken, suggestAlternatives, claimUsername };
        })();

        // Real-user directory & daily 24-hour login / streak tracker
        const RealUsersStore = (() => {
            function readUsers() {
                try {
                    const raw = localStorage.getItem(USERS_DB_KEY);
                    const arr = raw ? JSON.parse(raw) : [];
                    return Array.isArray(arr) ? arr : [];
                } catch (_) {
                    return [];
                }
            }

            function writeUsers(arr) {
                try {
                    localStorage.setItem(USERS_DB_KEY, JSON.stringify(arr));
                } catch (_) {}
            }

            function syncCurrentUser(userState) {
                if (!userState || !userState.hasLoggedIn) return;
                const users = readUsers();
                const profile = {
                    playerId: userState.playerId,
                    username: userState.username || 'Cadet_Valor',
                    gmailId: userState.gmailId || '',
                    points: Number(userState.points) || 0,
                    xp: Number(userState.xp) || 0,
                    loginStreak: Number(userState.loginStreak) || 0,
                    lastLoginAt: Number(userState.lastLoginAt) || Date.now(),
                    customAvatar: { ...(userState.customAvatar || DEFAULT_STATE.customAvatar) }
                };
                const idx = users.findIndex(u => u.playerId === profile.playerId);
                if (idx >= 0) {
                    users[idx] = profile;
                } else {
                    users.push(profile);
                }
                writeUsers(users);
            }

            function getRankedUsers(userState) {
                const users = readUsers();
                const map = new Map();
                users.forEach(u => {
                    if (u && u.playerId) map.set(u.playerId, { ...u, isCurrent: u.playerId === userState.playerId });
                });
                if (userState && userState.hasLoggedIn) {
                    map.set(userState.playerId, {
                        playerId: userState.playerId,
                        username: userState.username || 'Cadet_Valor',
                        gmailId: userState.gmailId || '',
                        points: Number(userState.points) || 0,
                        xp: Number(userState.xp) || 0,
                        loginStreak: Number(userState.loginStreak) || 0,
                        lastLoginAt: Number(userState.lastLoginAt) || Date.now(),
                        customAvatar: { ...(userState.customAvatar || DEFAULT_STATE.customAvatar) },
                        isCurrent: true
                    });
                }
                return Array.from(map.values()).sort((a, b) => {
                    if (b.points !== a.points) return b.points - a.points;
                    return (b.loginStreak || 0) - (a.loginStreak || 0);
                });
            }

            return { syncCurrentUser, getRankedUsers };
        })();

        function evaluateLoginStreakAnd24hBonus(userState, nowMs = Date.now(), isExplicitSignIn = false) {
            if (!userState || !userState.hasLoggedIn) return { bonusAwarded: false, streakLost: false };
            let bonusAwarded = false;
            let streakLost = false;

            if (!userState.lastLoginAt) {
                userState.lastLoginAt = nowMs;
                userState.last24hRewardAt = nowMs;
                userState.loginStreak = Math.max(1, Number(userState.loginStreak) || 1);
                return { bonusAwarded: false, streakLost: false };
            }

            const elapsedSinceLastLogin = nowMs - userState.lastLoginAt;
            // If user did not open the website for 1 full day (> 48 hours gap), streak is lost
            if (elapsedSinceLastLogin > 2 * DAY_MS) {
                if (userState.loginStreak > 0) streakLost = true;
                userState.loginStreak = isExplicitSignIn ? 1 : 0;
            } else if (elapsedSinceLastLogin >= DAY_MS && isExplicitSignIn) {
                userState.loginStreak = (Number(userState.loginStreak) || 0) + 1;
            } else if (!userState.loginStreak) {
                userState.loginStreak = 1;
            }

            const elapsedSince24hReward = nowMs - (userState.last24hRewardAt || userState.lastLoginAt);
            if (elapsedSince24hReward >= DAY_MS) {
                userState.points = (Number(userState.points) || 0) + 10;
                userState.last24hRewardAt = nowMs;
                bonusAwarded = true;
            }

            userState.lastLoginAt = nowMs;
            return { bonusAwarded, streakLost };
        }

        function openLoginGate() {
            try {
                const modal = document.getElementById('login-gate-modal');
                if (!modal) return;
                const gInp = document.getElementById('gate-gmail-input');
                const uInp = document.getElementById('gate-username-input');
                const pInp = document.getElementById('gate-password-input');
                if (gInp) gInp.value = state.gmailId || '';
                if (uInp) uInp.value = state.username === 'Cadet_Valor' ? '' : state.username;
                if (pInp) pInp.value = '';
                onGateUsernameInput();
                modal.classList.add('open');
            } catch (_) {}
        }

        function closeLoginGate() {
            try {
                const modal = document.getElementById('login-gate-modal');
                if (modal) modal.classList.remove('open');
            } catch (_) {}
        }

        function quickFillDemoGmail() {
            try {
                SoundFX.click();
                const gInp = document.getElementById('gate-gmail-input');
                const badge = document.getElementById('gate-gmail-badge');
                const chosen = (gInp && gInp.value.trim()) ? gInp.value.trim() : 'board.scholar10@gmail.com';
                if (gInp) gInp.value = chosen;
                if (badge) {
                    badge.textContent = `Gmail connected: ${chosen}`;
                    badge.style.display = 'block';
                }
                showToast(`Connected with ${chosen}`, 'cyan');
            } catch (_) {}
        }

        function applySuggestedUsername(name) {
            SoundFX.click();
            const uInp = document.getElementById('gate-username-input');
            if (uInp) uInp.value = name;
            onGateUsernameInput();
        }

        function onGateUsernameInput() {
            try {
                const uInp = document.getElementById('gate-username-input');
                const statusEl = document.getElementById('gate-username-status');
                const sugBox = document.getElementById('gate-username-suggestions');
                const chipsEl = document.getElementById('gate-suggestion-chips');
                const raw = (uInp ? uInp.value : '').trim();

                if (!raw) {
                    if (statusEl) { statusEl.textContent = ''; }
                    if (sugBox) sugBox.style.display = 'none';
                    return;
                }

                if (UsernameBackend.isTaken(raw, state.playerId)) {
                    if (statusEl) {
                        statusEl.textContent = 'ALREADY TAKEN';
                        statusEl.style.color = '#ff2a55';
                    }
                    const suggestions = UsernameBackend.suggestAlternatives(raw);
                    if (sugBox && chipsEl) {
                        chipsEl.innerHTML = suggestions.map(s => `<button type="button" onclick="applySuggestedUsername('${s.replace(/'/g, '')}')" class="btn btn-gold" style="padding:5px 9px; border-radius:6px; font-size:11px; text-transform:none;">${s}</button>`).join('');
                        sugBox.style.display = 'block';
                    }
                } else {
                    if (statusEl) {
                        statusEl.textContent = 'AVAILABLE';
                        statusEl.style.color = '#34d399';
                    }
                    if (sugBox) sugBox.style.display = 'none';
                }
            } catch (_) {}
        }

        function submitLoginGate() {
            try {
                const gInp = document.getElementById('gate-gmail-input');
                const uInp = document.getElementById('gate-username-input');
                const pInp = document.getElementById('gate-password-input');

                const gmail = (gInp ? gInp.value : '').trim();
                const uname = (uInp ? uInp.value : '').trim();
                const pass = pInp ? pInp.value : '';

                if (!gmail || !gmail.includes('@')) {
                    SoundFX.miss();
                    showToast('Please enter a valid Gmail ID to login.', 'error');
                    return;
                }
                if (!uname) {
                    SoundFX.miss();
                    showToast('Please enter your username.', 'error');
                    return;
                }
                if (UsernameBackend.isTaken(uname, state.playerId)) {
                    SoundFX.miss();
                    onGateUsernameInput();
                    showToast('That username is already taken. Pick one of the suggested names!', 'error');
                    return;
                }
                if (pass.trim().length < 4) {
                    SoundFX.miss();
                    showToast('Please enter a password (at least 4 characters).', 'error');
                    return;
                }

                SoundFX.unlock();
                state.gmailId = gmail;
                state.username = uname;
                state.passwordHash = simpleHash(pass.trim());
                state.vaultLocked = false;
                state.hasLoggedIn = true;
                const loginCheck = evaluateLoginStreakAnd24hBonus(state, Date.now(), true);
                UsernameBackend.claimUsername(uname, state.playerId);
                saveState();
                updateHUD();
                renderView();
                closeLoginGate();
                if (loginCheck.streakLost) {
                    showToast('Missed a full day — previous login streak reset to 1 day.', 'error');
                }
                if (loginCheck.bonusAwarded) {
                    showToast(`24h Login Bonus: +10 Valor Points! Streak: ${state.loginStreak}d`, 'success');
                } else {
                    showToast(`Logged in as ${uname} (${gmail}) • Streak: ${state.loginStreak}d`, 'success');
                }
            } catch (_) {}
        }

        function setAvatarField(field, val) {
            SoundFX.click();
            state.customAvatar[field] = val;
            saveState();
            renderAccountModalDetails();
            renderView();
        }

        function saveOrUnlockAccount() {
            try {
                const uInp = document.getElementById('acc-username-input');
                const pInp = document.getElementById('acc-password-input');
                const rawName = (uInp ? uInp.value : '').trim();
                const rawPass = pInp ? pInp.value : '';

                if (!rawName) {
                    showToast('Please enter a username.', 'error');
                    return;
                }

                if (UsernameBackend.isTaken(rawName, state.playerId)) {
                    const alts = UsernameBackend.suggestAlternatives(rawName);
                    showToast(`"${rawName}" is taken! Try: ${alts.join(', ')}`, 'error');
                    return;
                }

                if (state.vaultLocked && state.passwordHash) {
                    if (simpleHash(rawPass) !== state.passwordHash) {
                        SoundFX.miss();
                        showToast('Incorrect password to unlock your ID.', 'error');
                        return;
                    }
                    state.vaultLocked = false;
                    state.username = rawName;
                    UsernameBackend.claimUsername(rawName, state.playerId);
                    saveState();
                    renderAccountModalDetails();
                    renderView();
                    showToast(`Welcome back, ${state.username}!`, 'success');
                    return;
                }

                state.username = rawName;
                UsernameBackend.claimUsername(rawName, state.playerId);
                if (rawPass.trim().length > 0) {
                    state.passwordHash = simpleHash(rawPass.trim());
                }
                state.vaultLocked = false;
                state.hasLoggedIn = true;
                saveState();
                renderAccountModalDetails();
                renderView();
                showToast(`Saved username "${state.username}" & Player ID ${state.playerId}`, 'success');
            } catch (_) {}
        }

        function lockVaultSession() {
            if (!state.passwordHash) {
                showToast('Set a password first to lock your Player ID.', 'error');
                return;
            }
            SoundFX.click();
            state.vaultLocked = true;
            saveState();
            renderAccountModalDetails();
            showToast('Vault locked. Enter your password to edit ID/profile.', 'gold');
        }

        function generateNewPlayerId() {
            if (state.vaultLocked) {
                showToast('Unlock your vault with your password first.', 'error');
                return;
            }
            SoundFX.click();
            state.playerId = 'VLR-' + Math.random().toString(36).substring(2, 8).toUpperCase();
            saveState();
            renderAccountModalDetails();
            showToast(`New Player ID generated: ${state.playerId}`, 'cyan');
        }

        function simpleHash(str) {
            let h = 2166136261;
            for (let i = 0; i < str.length; i++) {
                h ^= str.charCodeAt(i);
                h = Math.imul(h, 16777619);
            }
            return (h >>> 0).toString(16);
        }

        function saveState() {
            let newlyUnlocked = null;
            AGENTS.forEach(a => {
                if (state.points >= a.unlockPoints && !state.unlockedAgents.includes(a.id)) {
                    state.unlockedAgents.push(a.id);
                    newlyUnlocked = a;
                }
            });
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
                RealUsersStore.syncCurrentUser(state);
            } catch (_) {}
            updateHUD();
            if (newlyUnlocked) {
                openUnlockModal(newlyUnlocked);
            }
        }

        function getPlayerLevel() {
            return Math.floor(state.xp / 200) + 1;
        }

        function getEquippedAgent() {
            return AGENTS.find(a => a.id === state.equippedAgent) || AGENTS[0];
        }

        function equipAgent(agentId) {
            try {
                if (!state.unlockedAgents.includes(agentId)) {
                    showToast('Earn enough Valor Points to unlock this hero first.', 'error');
                    return;
                }
                SoundFX.click();
                state.equippedAgent = agentId;
                saveState();
                const stats = getHeroCombatStats(agentId, state.gearUpgrades);
                showToast(`${stats.agent.name} (${stats.agent.tierTitle} • ATK ${stats.totalAtk}) equipped!`, 'gold');
                renderView();
            } catch (_) {}
        }

        function upgradeGearPiece(agentId, slot) {
            try {
                if (!state.unlockedAgents.includes(agentId)) {
                    showToast('Unlock this hero before upgrading gear.', 'error');
                    return;
                }
                if (!state.gearUpgrades[agentId]) {
                    state.gearUpgrades[agentId] = { sword: 0, shield: 0, crown: 0 };
                }
                const curLvl = state.gearUpgrades[agentId][slot] || 0;
                const cost = 80 + curLvl * 60;
                if (state.points < cost) {
                    showToast(`Need ${cost} Valor Points to upgrade ${slot.toUpperCase()}.`, 'error');
                    return;
                }
                SoundFX.unlock();
                state.points -= cost;
                state.gearUpgrades[agentId][slot] = curLvl + 1;
                state.xp += 25;
                saveState();
                showToast(`${slot.toUpperCase()} upgraded to +${curLvl + 1}!`, 'success');
                renderView();
            } catch (_) {}
        }

        function recordDiagnostic(subjectId, topicTitle, isCorrect) {
            try {
                if (!state.statsBySubj[subjectId]) {
                    state.statsBySubj[subjectId] = { attempts: 0, correct: 0, weakTopics: [] };
                }
                const s = state.statsBySubj[subjectId];
                s.attempts += 1;
                if (isCorrect) {
                    s.correct += 1;
                    s.weakTopics = s.weakTopics.filter(t => t !== topicTitle);
                } else if (!s.weakTopics.includes(topicTitle)) {
                    s.weakTopics.push(topicTitle);
                }
            } catch (_) {}
        }

        function updateHUD() {
            try {
                const lvl = getPlayerLevel();
                const xpInLvl = state.xp % 200;
                const stats = getHeroCombatStats(state.equippedAgent, state.gearUpgrades);

                document.getElementById('hud-level').textContent = `LVL ${lvl}`;
                document.getElementById('hud-xp-bar').style.width = `${Math.round((xpInLvl / 200) * 100)}%`;
                document.getElementById('hud-points').textContent = `${state.points} PTS`;
                document.getElementById('hud-streak').textContent = `${state.streak}x`;
                document.getElementById('hud-hero-name').textContent = stats.agent.name;
                document.getElementById('hud-hero-atk').textContent = `LV.${stats.effectiveLevel} • ATK ${stats.totalAtk}`;
                document.getElementById('hud-hero-avatar').innerHTML = getAgentSVG(stats.agent.id);
                document.getElementById('hud-player-username').textContent = state.username || 'Cadet_Valor';
                document.getElementById('hud-custom-avatar').innerHTML = buildCustomAvatarSVG(state.customAvatar);
                document.getElementById('hud-sound-btn').textContent = SoundFX.isEnabled() ? 'SFX: ON' : 'SFX: OFF';
            } catch (_) {}
        }

        function toggleSound() {
            const on = SoundFX.toggle();
            updateHUD();
            showToast(on ? 'Sound effects enabled' : 'Sound effects muted');
        }

        function showToast(msg, type = 'gold') {
            try {
                const container = document.getElementById('toast-container');
                if (!container) return;
                const el = document.createElement('div');
                el.className = 'toast-msg';
                if (type === 'error') el.style.borderLeftColor = '#ff2a55';
                if (type === 'success') el.style.borderLeftColor = '#34d399';
                el.textContent = msg;
                container.appendChild(el);
                setTimeout(() => {
                    if (el.parentNode) el.parentNode.removeChild(el);
                }, 3000);
            } catch (_) {}
        }

        function openUnlockModal(agent) {
            try {
                SoundFX.unlock();
                const stats = getHeroCombatStats(agent.id, state.gearUpgrades);
                document.getElementById('unlock-modal-avatar').innerHTML = getAgentSVG(agent.id);
                document.getElementById('unlock-modal-name').textContent = `${agent.name} (${agent.tierTitle} • ATK ${stats.totalAtk})`;
                document.getElementById('unlock-modal-ability').textContent = `${agent.abilityName}: ${agent.abilityDesc}`;
                document.getElementById('unlock-equip-btn').onclick = () => {
                    equipAgent(agent.id);
                    closeUnlockModal();
                };
                document.getElementById('unlock-modal').classList.add('open');
            } catch (_) {}
        }

        function closeUnlockModal() {
            try {
                document.getElementById('unlock-modal').classList.remove('open');
            } catch (_) {}
        }

        function navigateTo(tab, arg1 = null, arg2 = null) {
            try {
                SoundFX.click();
                route.tab = tab;
                if (tab === 'arena') {
                    route.subjectId = arg1;
                    route.levelIndex = arg2;
                    route.questionAnswered = false;
                } else if (tab === 'codex' && arg1) {
                    route.codexSubj = arg1;
                }
                ['arena', 'multiplayer', 'agents', 'flashcards', 'codex'].forEach(t => {
                    const btn = document.getElementById(`nav-${t}`);
                    if (btn) btn.classList.toggle('active', t === tab);
                });
                renderView();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            } catch (_) {}
        }

        /* =========================================================================
           8. VIEW RENDERERS: BATTLE ARENA, MULTIPLAYER, HEROES, FLASHCARDS, NOTES
           ========================================================================= */
        function renderArenaLoadoutStrip() {
            const hero = getEquippedAgent();
            const stats = getHeroCombatStats(hero.id, state.gearUpgrades);
            const quickPicks = AGENTS.map(a => {
                const unlocked = state.unlockedAgents.includes(a.id);
                const active = a.id === hero.id;
                const st = getHeroCombatStats(a.id, state.gearUpgrades);
                return `<button ${unlocked ? '' : 'disabled'} onclick="equipAgent('${a.id}')" class="btn ${active ? 'btn-gold' : 'btn-ghost'}" style="padding:6px 10px; border-radius:7px; font-size:11px;">
                    <span>${a.name.split(' ')[0]}</span>
                    <span>(LV.${st.effectiveLevel} • ATK ${st.totalAtk})</span>
                </button>`;
            }).join('');

            return `<div class="tactical-card" style="padding:14px 16px; margin-bottom:20px; border-color:rgba(0,240,255,0.35);">
                <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:10px; margin-bottom:10px;">
                    <div style="display:flex; align-items:center; gap:10px;">
                        <div class="anime-3d-frame" style="width:46px; height:46px; border-radius:10px; border:1.5px solid ${hero.color}; overflow:hidden; flex-shrink:0;">
                            ${getAgentSVG(hero.id)}
                        </div>
                        <div>
                            <div style="font-size:13px; font-weight:800; color:#fff;">${hero.name} <span class="badge" style="background:rgba(255,184,0,0.16); color:#ffb800; border:1px solid #ffb800; margin-left:4px;">${hero.tierTitle}</span></div>
                            <div style="font-size:11px; color:#cbd5e1; display:flex; flex-wrap:wrap; gap:10px; margin-top:2px;">
                                <span style="display:inline-flex; align-items:center; gap:4px; color:#00f0ff;">${getGearIconSVG('sword', '#00f0ff')} ATK ${stats.totalAtk} (${hero.swordName} +${stats.swordLvl})</span>
                                <span style="display:inline-flex; align-items:center; gap:4px; color:#34d399;">${getGearIconSVG('shield', '#34d399')} DEF ${stats.totalDef} / Block ${stats.blockPct}% (${hero.shieldName} +${stats.shieldLvl})</span>
                                <span style="display:inline-flex; align-items:center; gap:4px; color:#ffb800;">${getGearIconSVG('crown', '#ffb800')} +${stats.crownBonusPct}% Bonus (${hero.crownName} +${stats.crownLvl})</span>
                            </div>
                        </div>
                    </div>
                    <button onclick="navigateTo('agents')" class="btn btn-violet" style="padding:7px 12px; border-radius:7px; font-size:11px;">
                        Upgrade Sword / Shield / Crown
                    </button>
                </div>
                <div style="display:flex; flex-wrap:wrap; gap:6px; align-items:center;">
                    <span class="muted" style="font-size:11px; font-weight:700; margin-right:4px;">ATK TIER SWITCH:</span>
                    ${quickPicks}
                </div>
            </div>`;
        }

        function renderArenaHub() {
            const subjectCards = Object.values(SUBJECTS).map(s => {
                const unlocked = state.unlockedLevels[s.id] || 1;
                const cleared = Object.keys(state.completedLevels).filter(k => k.startsWith(s.id + '_')).length;
                return `<div class="tactical-card clip-valor" style="padding:18px; display:flex; flex-direction:column; justify-content:space-between;">
                    <div>
                        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
                            <span class="badge" style="background:rgba(7,11,20,0.9); color:${s.color}; border:1px solid ${s.color};">${s.code}</span>
                            <span style="font-size:12px; font-weight:700; color:#cbd5e1;">${cleared}/${s.levels.length} Cleared</span>
                        </div>
                        <h3 class="font-display" style="font-size:20px; font-weight:800; color:#fff;">${s.name}</h3>
                        <p class="muted" style="font-size:12px; margin:4px 0 14px;">Boss: <strong style="color:#ffb800;">${s.bossName}</strong> • Unlocked Stage: ${unlocked}</p>
                    </div>
                    <button onclick="navigateTo('arena', '${s.id}')" class="btn btn-primary" style="width:100%; padding:10px; border-radius:8px; font-size:12px;">
                        Enter ${s.name} Sector
                    </button>
                </div>`;
            }).join('');

            const diagCards = Object.values(SUBJECTS).map(s => {
                const st = state.statsBySubj[s.id] || { attempts: 0, correct: 0, weakTopics: [] };
                const acc = st.attempts > 0 ? Math.round((st.correct / st.attempts) * 100) : 0;
                const weakList = st.weakTopics.length ? st.weakTopics.join(', ') : 'No weak traps flagged';
                return `<div style="background:#070b14; border:1px solid rgba(148,163,184,0.22); border-radius:8px; padding:12px;">
                    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
                        <span style="font-size:12px; font-weight:800; color:${s.color};">${s.name}</span>
                        <span style="font-size:12px; font-weight:900; color:${acc >= 70 ? '#34d399' : '#ffb800'};">${acc}%</span>
                    </div>
                    <div class="muted" style="font-size:11px; margin-bottom:4px;">Attempts: ${st.attempts} • Correct: ${st.correct}</div>
                    <div style="font-size:11px; color:#cbd5e1;">Focus: ${weakList}</div>
                </div>`;
            }).join('');

            const leaderboardEntries = RealUsersStore.getRankedUsers(state);
            const totalUsers = leaderboardEntries.length;
            const myRankIndex = leaderboardEntries.findIndex(u => u.isCurrent);
            const myRankDisplay = myRankIndex >= 0 ? `#${myRankIndex + 1} of ${totalUsers} ${totalUsers === 1 ? 'user' : 'users'}` : `0 of ${totalUsers} users`;

            const topLeader = leaderboardEntries[0] || null;

            const leaderboardRows = totalUsers === 0
                ? `<div class="muted" style="font-size:12px; padding:12px;">No registered real users yet. Sign in to claim your spot on the leaderboard.</div>`
                : leaderboardEntries.map((entry, idx) => {
                    const avatarSvg = buildCustomAvatarSVG(entry.customAvatar);
                    return `<div style="display:flex; justify-content:space-between; align-items:center; gap:10px; padding:10px 12px; border-radius:8px; margin-bottom:8px; background:${entry.isCurrent ? 'rgba(0,240,255,0.12)' : '#070b14'}; border:1px solid ${idx === 0 ? '#ffb800' : entry.isCurrent ? '#00f0ff' : 'rgba(148,163,184,0.2)'};">
                        <div style="display:flex; align-items:center; gap:10px; min-width:0;">
                            <span class="font-display" style="font-size:12px; font-weight:900; color:${idx === 0 ? '#ffb800' : '#94a3b8'}; min-width:74px;">#${idx + 1} / ${totalUsers}</span>
                            <div style="width:40px; height:40px; border-radius:50%; overflow:hidden; border:1.5px solid ${idx === 0 ? '#ffb800' : '#00f0ff'}; flex-shrink:0;">
                                ${avatarSvg}
                            </div>
                            <div style="min-width:0;">
                                <div style="font-size:13px; font-weight:800; color:#fff; display:flex; align-items:center; gap:6px; flex-wrap:wrap;">
                                    <span>${entry.username}</span>
                                    ${entry.isCurrent ? '<span class="badge" style="background:rgba(0,240,255,0.18); color:#00f0ff;">YOU</span>' : ''}
                                    ${idx === 0 ? '<span class="badge" style="background:#ffb800; color:#070b14;">TOP MARKS</span>' : ''}
                                </div>
                                <div class="muted" style="font-size:11px;">ID: ${entry.playerId}</div>
                            </div>
                        </div>
                        <div class="font-display gold" style="font-size:15px; font-weight:900; white-space:nowrap;">${entry.points} PTS</div>
                    </div>`;
                }).join('');

            const streakSorted = [...leaderboardEntries].sort((a, b) => {
                if ((b.loginStreak || 0) !== (a.loginStreak || 0)) return (b.loginStreak || 0) - (a.loginStreak || 0);
                return b.points - a.points;
            });

            const streakBoardRows = totalUsers === 0
                ? `<div class="muted" style="font-size:12px; padding:10px;">Sign in to start your daily login streak (+10 PTS every 24h).</div>`
                : streakSorted.map((entry, idx) => `<div style="display:flex; justify-content:space-between; align-items:center; gap:10px; padding:9px 12px; border-radius:8px; margin-bottom:8px; background:${entry.isCurrent ? 'rgba(52,211,153,0.1)' : '#070b14'}; border:1px solid ${entry.isCurrent ? '#34d399' : 'rgba(148,163,184,0.2)'};">
                    <div style="display:flex; align-items:center; gap:10px; min-width:0;">
                        <span class="font-display emerald" style="font-size:12px; font-weight:900; min-width:28px;">#${idx + 1}</span>
                        <div style="width:34px; height:34px; border-radius:50%; overflow:hidden; border:1px solid #34d399; flex-shrink:0;">
                            ${buildCustomAvatarSVG(entry.customAvatar)}
                        </div>
                        <div style="min-width:0;">
                            <div style="font-size:12px; font-weight:800; color:#fff;">${entry.username} ${entry.isCurrent ? '<span class="emerald">(You)</span>' : ''}</div>
                            <div class="muted" style="font-size:10px;">Resets if missed for 1 day</div>
                        </div>
                    </div>
                    <div class="font-display emerald" style="font-size:13px; font-weight:900; white-space:nowrap;">${entry.loginStreak || 0} DAYS</div>
                </div>`).join('');

            return `
                <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:flex-end; gap:12px; margin-bottom:16px;">
                    <div>
                        <div class="crimson font-display" style="font-size:11px; font-weight:800;">TACTICAL BOARD CAMPAIGN</div>
                        <h1 class="font-display" style="font-size:28px; font-weight:900;">Select Subject Battle Sector</h1>
                        <p class="muted" style="font-size:13px;">Clear Objective traps, Krillion 1-Word strikes, and Subjective CBSE marking-scheme bosses using Sword, Shield &amp; Crown power.</p>
                    </div>
                    <div style="display:flex; gap:8px; flex-wrap:wrap;">
                        <button onclick="openAccountModal()" class="btn btn-gold" style="padding:10px 14px; border-radius:8px; font-size:12px;">
                            Edit Username &amp; Avatar
                        </button>
                        <button onclick="navigateTo('multiplayer')" class="btn btn-cyan" style="padding:10px 16px; border-radius:8px; font-size:12px;">
                            Live Multiplayer Arena
                        </button>
                    </div>
                </div>

                ${renderArenaLoadoutStrip()}

                <div class="grid-3">${subjectCards}</div>

                <div class="grid-2" style="margin-top:24px;">
                    <div class="tactical-card" style="padding:18px; border-color:rgba(255,184,0,0.45);">
                        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:10px; margin-bottom:14px;">
                            <div>
                                <div class="gold font-display" style="font-size:11px; font-weight:800;">REAL USERS • YOUR PLACE: ${myRankDisplay.toUpperCase()}</div>
                                <h2 class="font-display" style="font-size:20px; font-weight:900;">Valor Leaderboard</h2>
                            </div>
                            ${topLeader ? `<div style="display:flex; align-items:center; gap:10px; background:#070b14; border:1px solid #ffb800; border-radius:10px; padding:7px 11px;">
                                <div style="width:38px; height:38px; border-radius:50%; overflow:hidden; border:1.5px solid #ffb800;">${buildCustomAvatarSVG(topLeader.customAvatar)}</div>
                                <div>
                                    <div style="font-size:10px; color:#ffb800; font-weight:800; text-transform:uppercase;">#1 of ${totalUsers}</div>
                                    <div style="font-size:12px; font-weight:900; color:#fff;">${topLeader.username} • ${topLeader.points} PTS</div>
                                </div>
                            </div>` : ''}
                        </div>
                        ${leaderboardRows}
                    </div>

                    <div class="tactical-card" style="padding:18px; border-color:rgba(52,211,153,0.4);">
                        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:8px; margin-bottom:14px;">
                            <div>
                                <div class="emerald font-display" style="font-size:11px; font-weight:800;">+10 PTS EVERY 24H LOGIN • 1-DAY MISS RESETS</div>
                                <h2 class="font-display" style="font-size:20px; font-weight:900;">Streak Board</h2>
                            </div>
                            <span class="badge" style="background:rgba(52,211,153,0.15); color:#34d399; border:1px solid #34d399;">${state.loginStreak || 0}d Active</span>
                        </div>
                        ${streakBoardRows}
                    </div>
                </div>

                <div class="tactical-card" style="padding:18px; margin-top:20px;">
                    <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:8px; margin-bottom:12px;">
                        <div>
                            <div class="cyan font-display" style="font-size:11px; font-weight:800;">DEEP PREP DIAGNOSTIC</div>
                            <h2 class="font-display" style="font-size:20px; font-weight:900;">Board Readiness &amp; Trap Analysis</h2>
                        </div>
                        <span class="muted" style="font-size:12px;">Tracks accuracy &amp; weak concepts across attempted PYQs</span>
                    </div>
                    <div class="grid-5-diag">${diagCards}</div>
                </div>
            `;
        }

        function renderSubjectLevels(subjectId) {
            const s = SUBJECTS[subjectId];
            if (!s) return renderArenaHub();
            const unlocked = state.unlockedLevels[subjectId] || 1;

            const cards = s.levels.map((lvl, idx) => {
                const isUnlocked = lvl.levelNum <= unlocked;
                const isCleared = Boolean(state.completedLevels[`${subjectId}_${idx}`]);
                const isAttempted = Boolean(state.attemptedLevels[`${subjectId}_${idx}`]);
                const badgeColor = lvl.mode === 'mcq' ? '#00f0ff' : lvl.mode === 'krillion' ? '#ffb800' : '#ff2a55';

                return `<div class="tactical-card" style="padding:18px; display:flex; flex-direction:column; justify-content:space-between; opacity:${isUnlocked ? '1' : '0.62'};">
                    <div>
                        <div style="display:flex; justify-content:space-between; align-items:center; gap:6px; margin-bottom:8px;">
                            <span class="badge" style="background:rgba(7,11,20,0.92); color:${badgeColor}; border:1px solid ${badgeColor};">STAGE ${lvl.levelNum} • ${lvl.modeLabel}</span>
                            <span style="font-size:11px; font-weight:800; color:${isCleared ? '#34d399' : isAttempted ? '#ff2a55' : '#ffb800'};">
                                ${isCleared ? 'CLEARED' : isAttempted ? 'ATTEMPTED' : `+${lvl.points} PTS`}
                            </span>
                        </div>
                        <h3 class="font-display" style="font-size:18px; font-weight:800; margin-bottom:6px;">${lvl.title}</h3>
                        <p class="muted" style="font-size:12px; margin-bottom:14px;">${lvl.tag} • Boss HP: ${lvl.bossHp}</p>
                    </div>
                    <button ${isUnlocked ? '' : 'disabled'} onclick="navigateTo('arena', '${subjectId}', ${idx})" class="btn ${isUnlocked ? 'btn-primary' : 'btn-ghost'}" style="width:100%; padding:10px; border-radius:8px; font-size:12px;">
                        ${isUnlocked ? (isAttempted ? 'Review Encounter (0 PTS)' : 'Engage Boss') : `Clear Stage ${lvl.levelNum - 1} First`}
                    </button>
                </div>`;
            }).join('');

            return `
                <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:10px; margin-bottom:16px;">
                    <div>
                        <div class="font-display" style="font-size:11px; font-weight:800; color:${s.color};">${s.code} • BOSS: ${s.bossName}</div>
                        <h1 class="font-display" style="font-size:26px; font-weight:900;">${s.name} Stage Ladder</h1>
                    </div>
                    <button onclick="navigateTo('arena')" class="btn btn-ghost" style="padding:8px 14px; border-radius:8px; font-size:12px;">
                        ← All Subjects
                    </button>
                </div>
                ${renderArenaLoadoutStrip()}
                <div class="grid-2">${cards}</div>
            `;
        }

        function triggerCombatVfx(kind, dmgText) {
            try {
                const stage = document.getElementById('combat-stage');
                const slash = document.getElementById('combat-slash');
                const shield = document.getElementById('combat-shield');
                const bossUnit = document.getElementById('boss-unit');
                const heroUnit = document.getElementById('hero-unit');

                if (kind === 'sword' && slash) {
                    slash.classList.remove('active');
                    void slash.offsetWidth;
                    slash.classList.add('active');
                    if (bossUnit) {
                        bossUnit.classList.remove('shake-hit');
                        void bossUnit.offsetWidth;
                        bossUnit.classList.add('shake-hit');
                    }
                } else if (kind === 'shield' && shield) {
                    shield.classList.remove('active');
                    void shield.offsetWidth;
                    shield.classList.add('active');
                    if (heroUnit) {
                        heroUnit.classList.remove('shake-hit');
                        void heroUnit.offsetWidth;
                        heroUnit.classList.add('shake-hit');
                    }
                }

                if (stage && dmgText) {
                    const pop = document.createElement('div');
                    pop.className = 'floating-dmg';
                    pop.textContent = dmgText;
                    stage.appendChild(pop);
                    setTimeout(() => {
                        if (pop.parentNode) pop.parentNode.removeChild(pop);
                    }, 950);
                }
            } catch (_) {}
        }

        function renderCombatEncounter(subjectId, levelIndex) {
            const s = SUBJECTS[subjectId];
            const lvl = s && s.levels[levelIndex];
            if (!s || !lvl) return renderArenaHub();

            const hero = getEquippedAgent();
            const stats = getHeroCombatStats(hero.id, state.gearUpgrades);
            const heroMaxHp = 200;
            const bossMaxHp = lvl.bossHp;

            let disabledMcqIndices = [];
            if (lvl.mode === 'mcq' && hero.id === 'orion') {
                const wrongIndices = [0, 1, 2, 3].filter(i => i !== lvl.correctIndex);
                disabledMcqIndices = wrongIndices.slice(0, 2);
            }

            let interactionHtml = '';
            if (lvl.mode === 'mcq') {
                interactionHtml = `<div id="encounter-controls" class="grid-2" style="gap:10px;">
                    ${lvl.options.map((opt, idx) => {
                        const scannedOut = disabledMcqIndices.includes(idx);
                        return `<button id="mcq-opt-${idx}" ${scannedOut ? 'disabled' : ''} onclick="submitMcq('${subjectId}', ${levelIndex}, ${idx})" class="btn btn-ghost mcq-opt-btn" style="justify-content:flex-start; text-align:left; text-transform:none; padding:12px; border-radius:8px; font-size:13px;">
                            <strong class="gold">${['A', 'B', 'C', 'D'][idx]}.</strong>
                            <span>${opt}${scannedOut ? ' [Scanned Out]' : ''}</span>
                        </button>`;
                    }).join('')}
                </div>`;
            } else if (lvl.mode === 'krillion') {
                interactionHtml = `<div id="encounter-controls" style="display:flex; flex-wrap:wrap; gap:10px;">
                    <input id="krillion-input" type="text" class="input-dark" style="flex:1; min-width:200px;" placeholder="${lvl.hint}" onkeydown="if(event.key==='Enter') submitKrillion('${subjectId}', ${levelIndex})" />
                    <button id="krillion-submit-btn" onclick="submitKrillion('${subjectId}', ${levelIndex})" class="btn btn-gold" style="padding:10px 18px; border-radius:8px; font-size:12px;">
                        ${getGearIconSVG('sword', '#070b14')} Fire 1-Word Strike
                    </button>
                </div>`;
            } else {
                const catalystHint = hero.id === 'lyra'
                    ? `<div class="cyan" style="font-size:12px; font-weight:700; margin-bottom:8px;">Lyra Catalyst Scan Active — Key marking terms include: ${lvl.keywords.slice(0, 3).join(', ')}</div>`
                    : '';
                interactionHtml = `${catalystHint}
                    <textarea id="subjective-input" rows="4" class="input-dark" placeholder="Write key CBSE marking-scheme points, steps, or terms..."></textarea>
                    <div style="margin-top:10px; display:flex; justify-content:flex-end;">
                        <button id="subjective-submit-btn" onclick="submitSubjective('${subjectId}', ${levelIndex})" class="btn btn-primary" style="padding:10px 18px; border-radius:8px; font-size:12px;">
                            ${getGearIconSVG('sword', '#ffffff')} Execute Marking-Scheme Finisher
                        </button>
                    </div>`;
            }

            return `
                <div style="margin-bottom:14px;">
                    <button onclick="navigateTo('arena', '${subjectId}')" class="btn btn-ghost" style="padding:8px 14px; border-radius:8px; font-size:12px;">
                        ← Back to ${s.name} Stages
                    </button>
                </div>

                <div id="combat-stage" class="battle-stage">
                    <div id="combat-slash" class="vfx-slash"></div>
                    <div id="combat-shield" class="vfx-shield"></div>

                    <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:8px;">
                        <span class="badge" style="background:rgba(255,42,85,0.2); color:#ff2a55; border:1px solid #ff2a55;">STAGE ${lvl.levelNum} • ${lvl.modeLabel}</span>
                        <span class="gold font-display" style="font-size:12px; font-weight:800;">${lvl.tag} • +${lvl.points} PTS (1-ATTEMPT)</span>
                    </div>

                    <div class="combatants-row">
                        <div id="hero-unit" style="display:flex; align-items:center; gap:10px; flex:1;">
                            <div class="anime-3d-frame" style="width:68px; height:68px; border-radius:14px; border:2px solid ${hero.color}; overflow:hidden; flex-shrink:0;">
                                ${getAgentSVG(hero.id)}
                            </div>
                            <div style="flex:1; min-width:0;">
                                <div style="font-size:13px; font-weight:800;">${hero.name} <span class="gold" style="font-size:11px;">(LV.${stats.effectiveLevel})</span></div>
                                <div style="font-size:11px; color:#cbd5e1;">ATK ${stats.totalAtk} • Shield Block ${stats.blockPct}%</div>
                                <div class="hp-track"><div id="hero-hp-bar" class="hp-fill-hero" style="width:100%;"></div></div>
                                <div id="hero-hp-text" style="font-size:11px; color:#34d399; font-weight:700; margin-top:2px;">${heroMaxHp}/${heroMaxHp} HP</div>
                            </div>
                        </div>

                        <div class="font-display crimson" style="font-size:20px; font-weight:900;">VS</div>

                        <div id="boss-unit" style="display:flex; align-items:center; gap:10px; flex:1; flex-direction:row-reverse; text-align:right;">
                            <div class="anime-3d-frame" style="width:68px; height:68px; border-radius:14px; border:2px solid ${s.color}; overflow:hidden; flex-shrink:0;">
                                ${getBossSVG(subjectId)}
                            </div>
                            <div style="flex:1; min-width:0;">
                                <div style="font-size:13px; font-weight:800; color:${s.color};">${s.bossName}</div>
                                <div class="muted" style="font-size:11px;">${lvl.title}</div>
                                <div class="hp-track"><div id="boss-hp-bar" class="hp-fill-boss" style="width:100%;"></div></div>
                                <div id="boss-hp-text" style="font-size:11px; color:#ffb800; font-weight:700; margin-top:2px;">${bossMaxHp}/${bossMaxHp} HP</div>
                            </div>
                        </div>
                    </div>

                    <div class="tactical-card" style="padding:18px; margin-top:12px;">
                        <h2 class="font-display" style="font-size:19px; font-weight:800; margin-bottom:14px; color:#fff;">${lvl.question}</h2>
                        ${interactionHtml}
                    </div>

                    <div id="combat-result" style="display:none; margin-top:14px;"></div>
                </div>
            `;
        }

        function setHpBars(heroPct, bossPct, maxBossHp) {
            const hBar = document.getElementById('hero-hp-bar');
            const bBar = document.getElementById('boss-hp-bar');
            const hTxt = document.getElementById('hero-hp-text');
            const bTxt = document.getElementById('boss-hp-text');
            const hClamped = Math.max(0, Math.min(100, heroPct));
            const bClamped = Math.max(0, Math.min(100, bossPct));
            if (hBar) hBar.style.width = `${hClamped}%`;
            if (bBar) bBar.style.width = `${bClamped}%`;
            if (hTxt) hTxt.textContent = `${Math.round((hClamped / 100) * 200)}/200 HP`;
            if (bTxt) bTxt.textContent = `${Math.round((bClamped / 100) * maxBossHp)}/${maxBossHp} HP`;
        }

        function lockEncounterInputs(chosenMcqIdx = null, correctMcqIdx = null) {
            try {
                document.querySelectorAll('.mcq-opt-btn').forEach((btn, idx) => {
                    btn.disabled = true;
                    btn.onclick = null;
                    if (correctMcqIdx !== null && idx === correctMcqIdx) {
                        btn.style.borderColor = '#34d399';
                        btn.style.background = 'rgba(52, 211, 153, 0.16)';
                    } else if (chosenMcqIdx !== null && idx === chosenMcqIdx && chosenMcqIdx !== correctMcqIdx) {
                        btn.style.borderColor = '#ff2a55';
                        btn.style.background = 'rgba(255, 42, 85, 0.18)';
                    }
                });
                const kInp = document.getElementById('krillion-input');
                const kBtn = document.getElementById('krillion-submit-btn');
                if (kInp) kInp.disabled = true;
                if (kBtn) { kBtn.disabled = true; kBtn.onclick = null; }

                const sInp = document.getElementById('subjective-input');
                const sBtn = document.getElementById('subjective-submit-btn');
                if (sInp) sInp.disabled = true;
                if (sBtn) { sBtn.disabled = true; sBtn.onclick = null; }
            } catch (_) {}
        }

        function finishCombatEncounter(subjectId, levelIndex, won, detailHtml, chosenMcqIdx = null) {
            try {
                if (route.questionAnswered) return;
                route.questionAnswered = true;

                const s = SUBJECTS[subjectId];
                const lvl = s.levels[levelIndex];
                const hero = getEquippedAgent();
                const stats = getHeroCombatStats(hero.id, state.gearUpgrades);
                const box = document.getElementById('combat-result');
                if (!box) return;

                lockEncounterInputs(chosenMcqIdx, lvl.mode === 'mcq' ? lvl.correctIndex : null);

                const levelKey = `${subjectId}_${levelIndex}`;
                const alreadyCleared = Boolean(state.completedLevels[levelKey]);
                const alreadyAttempted = Boolean(state.attemptedLevels[levelKey]);
                state.attemptedLevels[levelKey] = true;

                recordDiagnostic(subjectId, lvl.title, won);

                let rewardLine = '';
                if (won) {
                    SoundFX.hit();
                    const strikeDmg = Math.max(lvl.bossHp, Math.round(stats.totalAtk * (1 + (lvl.levelNum - 1) * 0.15)));
                    setHpBars(100, 0, lvl.bossHp);
                    triggerCombatVfx('sword', `-${strikeDmg} SLASH!`);

                    if (alreadyCleared || alreadyAttempted) {
                        saveState();
                        rewardLine = `<div class="cyan" style="font-weight:800; font-size:13px; margin-bottom:6px;">Stage already attempted/cleared — 0 duplicate Valor Points awarded (anti-farm lock).</div>`;
                    } else {
                        const streakMult = hero.id === 'kaelen' && state.streak > 0 ? 1.15 : 1.0;
                        const apexMult = hero.id === 'ignis' ? 1.35 : 1.0;
                        const krillionMult = hero.id === 'vespera' && lvl.mode === 'krillion' ? 1.3 : 1.0;
                        const crownMult = 1 + stats.crownBonusPct / 100;
                        const earnedPts = Math.round(lvl.points * streakMult * apexMult * krillionMult * crownMult);
                        const earnedXp = Math.round(lvl.xp * (hero.id === 'ignis' ? 1.3 : 1.0));

                        state.points += earnedPts;
                        state.xp += earnedXp;
                        state.streak += 1;
                        state.completedLevels[levelKey] = true;
                        if (lvl.levelNum + 1 > (state.unlockedLevels[subjectId] || 1) && lvl.levelNum < s.levels.length) {
                            state.unlockedLevels[subjectId] = lvl.levelNum + 1;
                        }
                        saveState();
                        rewardLine = `<div class="gold" style="font-weight:800; font-size:14px; margin-bottom:6px;">+${earnedPts} Valor Points • +${earnedXp} XP • Streak ${state.streak}x</div>`;
                    }
                } else {
                    SoundFX.shieldBlock();
                    state.streak = 0;
                    const mitigatedHpPct = Math.min(92, Math.max(35, 35 + Math.round(stats.blockPct * 0.7)));
                    setHpBars(mitigatedHpPct, 65, lvl.bossHp);
                    triggerCombatVfx('shield', `SHIELD ${stats.blockPct}%`);
                    saveState();
                    rewardLine = `<div class="crimson" style="font-weight:800; font-size:13px; margin-bottom:6px;">WRONG ANSWER — 0 Valor Points &amp; 0 XP • Streak Reset (0x). ${hero.shieldName} blocked ${stats.blockPct}% counter-strike.</div>`;
                }

                const canAdvance = levelIndex + 1 < s.levels.length && (won || lvl.levelNum + 1 <= (state.unlockedLevels[subjectId] || 1));
                const nextBtn = canAdvance
                    ? `<button onclick="navigateTo('arena', '${subjectId}', ${levelIndex + 1})" class="btn btn-gold" style="padding:9px 14px; border-radius:8px; font-size:12px;">Next Encounter →</button>`
                    : `<button onclick="navigateTo('arena', '${subjectId}')" class="btn btn-cyan" style="padding:9px 14px; border-radius:8px; font-size:12px;">Return to Stage Ladder →</button>`;

                box.style.display = 'block';
                box.innerHTML = `<div class="tactical-card" style="padding:18px; border-color:${won ? '#34d399' : '#ff2a55'};">
                    <div class="font-display" style="font-size:18px; font-weight:900; color:${won ? '#34d399' : '#ff2a55'}; margin-bottom:4px;">
                        ${won ? 'BOSS DEFEATED — STAGE CLEARED' : 'INCORRECT STRIKE — LOCKED'}
                    </div>
                    ${rewardLine}
                    <p style="font-size:13px; color:#e2e8f0; margin-bottom:10px;">${detailHtml}</p>
                    ${lvl.trapAnalysis ? `<div style="background:#070b14; border-left:3px solid #ffb800; padding:10px 12px; border-radius:6px; font-size:12px; color:#fde68a; margin-bottom:12px;"><strong>CBSE Trap Breakdown:</strong> ${lvl.trapAnalysis}</div>` : ''}
                    <div style="display:flex; flex-wrap:wrap; gap:8px; justify-content:flex-end;">
                        ${nextBtn}
                    </div>
                </div>`;
            } catch (_) {}
        }

        function submitMcq(subjectId, levelIndex, chosenIdx) {
            if (route.questionAnswered) return;
            const lvl = SUBJECTS[subjectId].levels[levelIndex];
            const ok = chosenIdx === lvl.correctIndex;
            const chosenText = lvl.options[chosenIdx] || '';
            const correctText = lvl.options[lvl.correctIndex] || '';
            const detail = ok
                ? `Correct (${chosenText})! ${lvl.explanation}`
                : `You selected <strong>${chosenText}</strong>. Correct Answer: <strong>${correctText}</strong>.<br>${lvl.explanation}`;
            finishCombatEncounter(subjectId, levelIndex, ok, detail, chosenIdx);
        }

        function submitKrillion(subjectId, levelIndex) {
            if (route.questionAnswered) return;
            const lvl = SUBJECTS[subjectId].levels[levelIndex];
            const inp = document.getElementById('krillion-input');
            const val = (inp ? inp.value : '').trim().toLowerCase().replace(/\s+/g, ' ');
            if (!val) {
                showToast('Type a 1-word strike answer first.', 'error');
                return;
            }
            const ok = lvl.accepted.some(ans => val === ans.toLowerCase());
            finishCombatEncounter(subjectId, levelIndex, ok, `Key Answer: <strong>${lvl.displayAnswer}</strong> — ${lvl.explanation}`, null);
        }

        function submitSubjective(subjectId, levelIndex) {
            if (route.questionAnswered) return;
            const lvl = SUBJECTS[subjectId].levels[levelIndex];
            const ta = document.getElementById('subjective-input');
            const text = (ta ? ta.value : '').trim().toLowerCase();
            if (text.length < 8) {
                showToast('Write a fuller CBSE answer before executing.', 'error');
                return;
            }
            const matched = lvl.keywords.filter(kw => text.includes(kw.toLowerCase()));
            const ratio = matched.length / Math.max(1, lvl.keywords.length);
            const ok = ratio >= (lvl.minMatchRatio || 0.4);
            const detail = `Matched ${matched.length}/${lvl.keywords.length} CBSE key terms${matched.length ? ` (${matched.join(', ')})` : ''}.<br><br><strong>CBSE Marking Scheme:</strong><br>${lvl.markingScheme.replace(/\n/g, '<br>')}`;
            finishCombatEncounter(subjectId, levelIndex, ok, detail, null);
        }

        /* =========================================================================
           9. MULTIPLAYER LOBBY & LIVE CHALLENGE DUEL
           ========================================================================= */
        function buildMpPool(filterSubj) {
            const items = [];
            Object.values(SUBJECTS).forEach(s => {
                if (filterSubj !== 'all' && s.id !== filterSubj) return;
                s.levels.forEach(l => {
                    if (l.mode === 'mcq' || l.mode === 'krillion') {
                        items.push({ ...l, subjectId: s.id, subjectName: s.name });
                    }
                });
            });
            return items.sort(() => Math.random() - 0.5).slice(0, 6);
        }

        function startMpMatch(mode) {
            try {
                SoundFX.hit();
                const codeInput = document.getElementById('mp-code-input');
                const entered = codeInput ? codeInput.value.trim().toUpperCase() : '';
                const code = entered || `ROOM-${Math.random().toString(36).substring(2, 6).toUpperCase()}`;

                mp.active = true;
                mp.mode = mode;
                mp.roomCode = code;
                mp.duelMode = Boolean(document.getElementById('mp-duel-check') ? document.getElementById('mp-duel-check').checked : true);
                mp.subjectFilter = document.getElementById('mp-subj-filter') ? document.getElementById('mp-subj-filter').value : 'all';
                mp.questions = buildMpPool(mp.subjectFilter);
                mp.qIdx = 0;
                mp.playerScore = 0;
                mp.playerCorrect = 0;
                mp.qStart = Date.now();
                mp.answered = false;
                mp.finished = false;
                mp.rivals = RIVAL_TEMPLATES.map(r => ({
                    ...r,
                    score: mode === 'room' ? 40 : 75,
                    tag: mode === 'room' ? 'FRIEND / ROOM' : 'PUBLIC RIVAL'
                }));
                mp.log = mode === 'room'
                    ? `Room ${code} active! Share code with friends or race opponents.`
                    : `Quick Match joined in lobby ${code}! Highest points wins.`;

                if (mpTicker) clearInterval(mpTicker);
                mpTicker = setInterval(() => {
                    if (!mp.active || mp.finished || mp.answered) return;
                    mp.rivals.forEach(r => {
                        if (Math.random() < 0.45) r.score += Math.random() < 0.65 ? 35 : 65;
                    });
                    const lb = document.getElementById('mp-scoreboard');
                    if (lb) lb.innerHTML = renderMpScoreboardRows();
                }, 2500);

                showToast(`${mode === 'room' ? 'Hosted ' + code : 'Quick Match ' + code}`, 'gold');
                renderView();
            } catch (_) {}
        }

        function copyMpCode(code) {
            try {
                const helper = document.createElement('textarea');
                helper.value = code;
                document.body.appendChild(helper);
                helper.select();
                document.execCommand('copy');
                document.body.removeChild(helper);
                showToast(`Copied code ${code}`, 'success');
            } catch (_) {
                showToast(`Room Code: ${code}`);
            }
        }

        function submitMpAnswer(mcqIdx = null) {
            try {
                if (!mp.active || mp.finished || mp.answered) return;
                const q = mp.questions[mp.qIdx];
                if (!q) return;

                let ok = false;
                if (q.mode === 'mcq') {
                    if (mcqIdx === null) return;
                    ok = mcqIdx === q.correctIndex;
                } else {
                    const inp = document.getElementById('mp-krillion-inp');
                    const raw = (inp ? inp.value : '').trim().toLowerCase().replace(/\s+/g, ' ');
                    if (!raw) {
                        showToast('Enter a 1-word answer first.', 'error');
                        return;
                    }
                    ok = q.accepted.some(a => raw === a.toLowerCase());
                }

                mp.answered = true;
                const sec = Math.max(1, (Date.now() - mp.qStart) / 1000);
                const speedPts = ok && mp.duelMode ? Math.max(15, Math.round((16 - Math.min(12, sec)) * 8)) : 0;
                const hero = getEquippedAgent();
                const stats = getHeroCombatStats(hero.id, state.gearUpgrades);
                const streakPts = ok && hero.id === 'kaelen' ? state.streak * 15 : 0;
                const apexMult = hero.id === 'ignis' ? 1.25 : 1.0;
                const crownMult = 1 + stats.crownBonusPct / 100;

                recordDiagnostic(q.subjectId, q.title, ok);

                if (ok) {
                    SoundFX.hit();
                    const pts = Math.round((120 + speedPts + streakPts) * apexMult * crownMult);
                    mp.playerScore += pts;
                    mp.playerCorrect += 1;
                    state.points += Math.round(pts * 0.35);
                    state.xp += 30;
                    state.streak += 1;
                    saveState();
                    mp.log = `Hit! +${pts} Match Points (${speedPts} Speed Duel bonus) & +${Math.round(pts * 0.35)} Valor Points.`;
                } else {
                    SoundFX.shieldBlock();
                    state.streak = 0;
                    saveState();
                    const ans = q.mode === 'mcq' ? q.options[q.correctIndex] : q.displayAnswer;
                    mp.log = `${hero.shieldName} absorbed ${stats.blockPct}% impact! Key Answer: ${ans} — ${q.explanation}`;
                }

                mp.rivals.forEach(r => {
                    if (Math.random() < 0.65) r.score += mp.duelMode ? 90 : 65;
                });
                renderView();
            } catch (_) {}
        }

        function nextMpQuestion() {
            SoundFX.click();
            if (mp.qIdx + 1 < mp.questions.length) {
                mp.qIdx += 1;
                mp.answered = false;
                mp.qStart = Date.now();
            } else {
                mp.finished = true;
                if (mpTicker) clearInterval(mpTicker);
                const topRival = [...mp.rivals].sort((a, b) => b.score - a.score)[0];
                if (mp.playerScore >= (topRival ? topRival.score : 0)) {
                    state.points += 90;
                    state.xp += 70;
                    saveState();
                }
            }
            renderView();
        }

        function exitMpMatch() {
            SoundFX.click();
            if (mpTicker) clearInterval(mpTicker);
            mp.active = false;
            mp.finished = false;
            renderView();
        }

        function renderMpScoreboardRows() {
            const hero = getEquippedAgent();
            const rows = [
                { name: `YOU (${hero.name.split(' ')[0]})`, tag: hero.tierTitle, agentId: hero.id, score: mp.playerScore, isYou: true },
                ...mp.rivals.map(r => ({ ...r, isYou: false }))
            ].sort((a, b) => b.score - a.score);

            return rows.map((r, i) => `<div style="display:flex; justify-content:space-between; align-items:center; padding:8px 10px; border-radius:8px; margin-bottom:8px; background:${r.isYou ? 'rgba(0,240,255,0.14)' : '#070b14'}; border:1px solid ${r.isYou ? '#00f0ff' : 'rgba(148,163,184,0.2)'};">
                <div style="display:flex; align-items:center; gap:8px;">
                    <span class="font-display" style="font-size:12px; font-weight:900; color:${i === 0 ? '#ffb800' : '#94a3b8'};">#${i + 1}</span>
                    <div style="width:30px; height:30px; border-radius:8px; overflow:hidden; border:1px solid #334155;">${getAgentSVG(r.agentId)}</div>
                    <div>
                        <div style="font-size:12px; font-weight:800;">${r.name}</div>
                        <div style="font-size:10px; color:#94a3b8;">${r.tag}</div>
                    </div>
                </div>
                <span class="font-display" style="font-size:14px; font-weight:900; color:${r.isYou ? '#00f0ff' : '#ffb800'};">${r.score}</span>
            </div>`).join('');
        }

        function renderMultiplayerView() {
            if (!mp.active) {
                return `
                    <div style="margin-bottom:20px;">
                        <div class="crimson font-display" style="font-size:11px; font-weight:800;">LIVE POINTS RACE &amp; CHALLENGE DUEL</div>
                        <h1 class="font-display" style="font-size:28px; font-weight:900;">Multiplayer Lobby</h1>
                        <p class="muted" style="font-size:13px;">Host a Room Code for friends or jump into Quick Match against public rivals. Highest score wins! (Rivals use local real-time simulation in this standalone preview; share your Room Code with friends or play side-by-side.)</p>
                    </div>

                    <div class="grid-2">
                        <div class="tactical-card" style="padding:20px;">
                            <div class="gold font-display" style="font-size:11px; font-weight:800; margin-bottom:4px;">PRIVATE / FRIEND ROOM</div>
                            <h2 class="font-display" style="font-size:20px; font-weight:800; margin-bottom:8px;">Host Room with Code</h2>
                            <p class="muted" style="font-size:12px; margin-bottom:12px;">Create a Room Code and challenge friends in a live points race.</p>
                            <input id="mp-code-input" type="text" maxlength="12" class="input-dark" placeholder="Optional custom Room Code (e.g. BOARD10)" style="margin-bottom:12px;" />
                            <button onclick="startMpMatch('room')" class="btn btn-gold" style="width:100%; padding:11px; border-radius:8px; font-size:12px;">
                                Create &amp; Enter Room
                            </button>
                        </div>

                        <div class="tactical-card" style="padding:20px;">
                            <div class="cyan font-display" style="font-size:11px; font-weight:800; margin-bottom:4px;">PUBLIC LOBBY</div>
                            <h2 class="font-display" style="font-size:20px; font-weight:800; margin-bottom:8px;">Quick Match</h2>
                            <p class="muted" style="font-size:12px; margin-bottom:12px;">Race against public rivals across tricky CBSE PYQs &amp; 1-word Krillion strikes.</p>
                            <div class="grid-2" style="gap:10px; margin-bottom:12px;">
                                <select id="mp-subj-filter" class="input-dark">
                                    <option value="all">All Subjects</option>
                                    <option value="maths">Mathematics</option>
                                    <option value="science">Science</option>
                                    <option value="sst">Social Science</option>
                                    <option value="english">English</option>
                                    <option value="hindi">Hindi</option>
                                </select>
                                <label style="display:flex; align-items:center; gap:8px; background:#070b14; border:1px solid rgba(148,163,184,0.3); border-radius:8px; padding:8px 10px; font-size:12px; font-weight:700; color:#ffb800; cursor:pointer;">
                                    <input id="mp-duel-check" type="checkbox" checked />
                                    <span>Challenge Duel (Speed Bonus)</span>
                                </label>
                            </div>
                            <button onclick="startMpMatch('quick')" class="btn btn-primary" style="width:100%; padding:11px; border-radius:8px; font-size:12px;">
                                Launch Quick Match
                            </button>
                        </div>
                    </div>
                `;
            }

            if (mp.finished) {
                const sorted = [
                    { name: 'YOU', score: mp.playerScore },
                    ...mp.rivals.map(r => ({ name: r.name, score: r.score }))
                ].sort((a, b) => b.score - a.score);
                const won = sorted[0] && sorted[0].name === 'YOU';

                return `<div class="tactical-card" style="max-width:640px; margin:0 auto; padding:24px; text-align:center;">
                    <div class="gold font-display" style="font-size:12px; font-weight:800;">${won ? 'CHAMPION — HIGHEST SCORE' : 'MATCH COMPLETE'}</div>
                    <h2 class="font-display" style="font-size:26px; font-weight:900; margin:6px 0;">
                        ${won ? 'You Won the Points Race!' : `${sorted[0].name} Won (${sorted[0].score} PTS)`}
                    </h2>
                    <p class="muted" style="font-size:13px; margin-bottom:16px;">Your Score: <strong>${mp.playerScore} PTS</strong> • Correct Strikes: <strong>${mp.playerCorrect}/${mp.questions.length}</strong></p>
                    <div id="mp-scoreboard" style="text-align:left; margin-bottom:18px;">${renderMpScoreboardRows()}</div>
                    <div style="display:flex; gap:10px; justify-content:center; flex-wrap:wrap;">
                        <button onclick="startMpMatch(mp.mode)" class="btn btn-primary" style="padding:10px 16px; border-radius:8px; font-size:12px;">Play Again</button>
                        <button onclick="exitMpMatch()" class="btn btn-ghost" style="padding:10px 16px; border-radius:8px; font-size:12px;">Back to Lobby</button>
                    </div>
                </div>`;
            }

            const q = mp.questions[mp.qIdx];
            const inputBlock = q.mode === 'mcq'
                ? `<div class="grid-2" style="gap:10px;">
                    ${q.options.map((opt, idx) => `<button ${mp.answered ? 'disabled' : ''} onclick="submitMpAnswer(${idx})" class="btn btn-ghost" style="justify-content:flex-start; text-align:left; text-transform:none; padding:12px; border-radius:8px; font-size:13px;">
                        <strong class="gold">${['A', 'B', 'C', 'D'][idx]}.</strong> <span>${opt}</span>
                    </button>`).join('')}
                </div>`
                : `<div style="display:flex; flex-wrap:wrap; gap:10px;">
                    <input id="mp-krillion-inp" type="text" ${mp.answered ? 'disabled' : ''} class="input-dark" style="flex:1; min-width:190px;" placeholder="${q.hint}" onkeydown="if(event.key==='Enter') submitMpAnswer()" />
                    <button ${mp.answered ? 'disabled' : ''} onclick="submitMpAnswer()" class="btn btn-gold" style="padding:10px 16px; border-radius:8px; font-size:12px;">Strike!</button>
                </div>`;

            return `
                <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:10px; margin-bottom:16px;">
                    <div style="display:flex; flex-wrap:wrap; align-items:center; gap:8px;">
                        <span class="badge" style="background:#ff2a55; color:#fff; font-size:11px;">${mp.roomCode}</span>
                        <button onclick="copyMpCode('${mp.roomCode}')" class="btn btn-ghost" style="padding:6px 10px; border-radius:7px; font-size:11px;">Copy Code</button>
                        <span class="gold font-display" style="font-size:12px; font-weight:800;">Q ${mp.qIdx + 1}/${mp.questions.length}</span>
                    </div>
                    <button onclick="exitMpMatch()" class="btn btn-ghost" style="padding:7px 12px; border-radius:7px; font-size:11px;">Leave Match</button>
                </div>

                <div class="arena-2col">
                    <div class="tactical-card" style="padding:20px;">
                        <div class="cyan font-display" style="font-size:11px; font-weight:800; margin-bottom:6px;">${q.subjectName} • ${q.modeLabel}</div>
                        <h2 class="font-display" style="font-size:19px; font-weight:800; margin-bottom:14px;">${q.question}</h2>
                        ${inputBlock}
                        <div style="margin-top:14px; background:#070b14; border-left:3px solid #ffb800; padding:10px 12px; border-radius:6px; font-size:12px; color:#e2e8f0;">
                            ${mp.log}
                        </div>
                        ${mp.answered ? `<div style="margin-top:14px; display:flex; justify-content:flex-end;">
                            <button onclick="nextMpQuestion()" class="btn btn-cyan" style="padding:10px 16px; border-radius:8px; font-size:12px;">
                                ${mp.qIdx + 1 < mp.questions.length ? 'Next Question →' : 'See Final Winner →'}
                            </button>
                        </div>` : ''}
                    </div>

                    <div class="tactical-card" style="padding:18px; align-self:start;">
                        <div class="gold font-display" style="font-size:12px; font-weight:800; margin-bottom:10px;">LIVE SCOREBOARD</div>
                        <div id="mp-scoreboard">${renderMpScoreboardRows()}</div>
                    </div>
                </div>
            `;
        }

        /* =========================================================================
           10. 3D HERO ROSTER (WITH LEVELS, ATK COMPARISON & SWORD/SHIELD/CROWN)
           ========================================================================= */
        function renderAgentsRoster() {
            const cards = AGENTS.map(a => {
                const unlocked = state.unlockedAgents.includes(a.id);
                const equipped = state.equippedAgent === a.id;
                const st = getHeroCombatStats(a.id, state.gearUpgrades);
                const nextCost = 80 + st.swordLvl * 60;
                const shieldCost = 80 + st.shieldLvl * 60;
                const crownCost = 80 + st.crownLvl * 60;

                return `<div class="tactical-card clip-valor" style="padding:18px; border-color:${equipped ? '#ffb800' : 'rgba(255,184,0,0.22)'};">
                    <div style="display:flex; justify-content:space-between; align-items:center; gap:6px;">
                        <span class="badge" style="background:rgba(7,11,20,0.9); color:${a.color}; border:1px solid ${a.color};">${a.tierTitle}</span>
                        <span style="font-size:11px; font-weight:800; color:${unlocked ? '#34d399' : '#ffb800'};">${unlocked ? `LV.${st.effectiveLevel}` : `${a.unlockPoints} PTS`}</span>
                    </div>

                    <div class="anime-3d-frame" style="width:104px; height:104px; margin:12px auto; border-radius:16px; border:2px solid ${unlocked ? a.color : '#475569'}; overflow:hidden; filter:${unlocked ? 'none' : 'grayscale(0.75) opacity(0.72)'};">
                        ${getAgentSVG(a.id)}
                    </div>

                    <h3 class="font-display" style="font-size:19px; font-weight:900; text-align:center;">${a.name}</h3>
                    <div style="text-align:center; font-size:12px; color:${a.color}; font-weight:800; margin-bottom:8px;">
                        ${a.role} • ATK ${st.totalAtk} • DEF ${st.totalDef}
                    </div>

                    <div class="gear-row">
                        <div class="gear-chip">
                            <div style="display:flex; align-items:center; justify-content:center; gap:3px; color:#00f0ff; font-size:10px; font-weight:800;">
                                ${getGearIconSVG('sword', '#00f0ff')} SWORD +${st.swordLvl}
                            </div>
                            <div style="font-size:10px; color:#cbd5e1; margin:2px 0 4px;">${a.swordName}</div>
                            <button ${unlocked && state.points >= nextCost ? '' : 'disabled'} onclick="upgradeGearPiece('${a.id}', 'sword')" class="btn btn-cyan" style="width:100%; padding:4px; border-radius:5px; font-size:9px;">
                                +1 (${nextCost}P)
                            </button>
                        </div>

                        <div class="gear-chip">
                            <div style="display:flex; align-items:center; justify-content:center; gap:3px; color:#34d399; font-size:10px; font-weight:800;">
                                ${getGearIconSVG('shield', '#34d399')} SHIELD +${st.shieldLvl}
                            </div>
                            <div style="font-size:10px; color:#cbd5e1; margin:2px 0 4px;">${st.blockPct}% Block</div>
                            <button ${unlocked && state.points >= shieldCost ? '' : 'disabled'} onclick="upgradeGearPiece('${a.id}', 'shield')" class="btn btn-ghost" style="width:100%; padding:4px; border-radius:5px; font-size:9px; border-color:#34d399; color:#34d399;">
                                +1 (${shieldCost}P)
                            </button>
                        </div>

                        <div class="gear-chip">
                            <div style="display:flex; align-items:center; justify-content:center; gap:3px; color:#ffb800; font-size:10px; font-weight:800;">
                                ${getGearIconSVG('crown', '#ffb800')} CROWN +${st.crownLvl}
                            </div>
                            <div style="font-size:10px; color:#cbd5e1; margin:2px 0 4px;">+${st.crownBonusPct}% Mult</div>
                            <button ${unlocked && state.points >= crownCost ? '' : 'disabled'} onclick="upgradeGearPiece('${a.id}', 'crown')" class="btn btn-gold" style="width:100%; padding:4px; border-radius:5px; font-size:9px;">
                                +1 (${crownCost}P)
                            </button>
                        </div>
                    </div>

                    <p style="font-size:12px; color:#e2e8f0; background:#070b14; padding:9px; border-radius:8px; margin-bottom:8px;">
                        <strong class="gold">${a.abilityName}:</strong> ${a.abilityDesc}
                    </p>
                    <p class="muted" style="font-size:11px; font-style:italic; margin-bottom:12px;">${a.quote}</p>

                    ${equipped
                        ? `<button disabled class="btn btn-gold" style="width:100%; padding:10px; border-radius:8px; font-size:12px;">Equipped</button>`
                        : unlocked
                            ? `<button onclick="equipAgent('${a.id}')" class="btn btn-cyan" style="width:100%; padding:10px; border-radius:8px; font-size:12px;">Equip Hero (ATK ${st.totalAtk})</button>`
                            : `<button disabled class="btn btn-ghost" style="width:100%; padding:10px; border-radius:8px; font-size:12px;">Unlock at ${a.unlockPoints} PTS (${Math.max(0, a.unlockPoints - state.points)} left)</button>`}
                </div>`;
            }).join('');

            return `
                <div style="margin-bottom:20px;">
                    <div class="gold font-display" style="font-size:11px; font-weight:800;">ATTACK TIER HIERARCHY &amp; GEAR FORGE</div>
                    <h1 class="font-display" style="font-size:28px; font-weight:900;">3D Heroes, Levels &amp; Sword / Shield / Crown Gear</h1>
                    <p class="muted" style="font-size:13px;">Compare lower vs. higher attack heroes (LV.10 Kaelen ATK 100 → LV.75 Ignis ATK 350+) and spend Valor Points (<strong class="gold">${state.points} PTS</strong>) to forge Sword, Shield, and Crown upgrades.</p>
                </div>
                <div class="grid-3">${cards}</div>
            `;
        }

        /* =========================================================================
           11. ELEMENTAL FLASHCARDS & NCERT ONE-PAGE NOTES
           ========================================================================= */
        function toggleFlipCard(cardId, ev) {
            if (ev && ev.target && (ev.target.tagName === 'INPUT' || ev.target.tagName === 'BUTTON')) return;
            const fc = FLASHCARDS.find(c => c.id === cardId);
            if (!fc) return;
            if (!state.unlockedAgents.includes(fc.agentId)) {
                const ag = AGENTS.find(a => a.id === fc.agentId) || AGENTS[0];
                SoundFX.miss();
                showToast(`Locked! Reach ${ag.unlockPoints} PTS to unlock ${ag.name} and open this flashcard.`, 'error');
                return;
            }
            SoundFX.click();
            route.flippedCards[cardId] = !route.flippedCards[cardId];
            renderView();
        }

        function claimFlashcardReward(cardId) {
            try {
                const fc = FLASHCARDS.find(c => c.id === cardId);
                if (!fc) return;
                if (!state.unlockedAgents.includes(fc.agentId)) {
                    const ag = AGENTS.find(a => a.id === fc.agentId) || AGENTS[0];
                    SoundFX.miss();
                    showToast(`Unlock ${ag.name} (${ag.unlockPoints} PTS) before answering this flashcard.`, 'error');
                    return;
                }
                if (state.claimedFlashcards[cardId] || state.attemptedFlashcards[cardId]) {
                    showToast('One-attempt recall check already locked for this card.');
                    return;
                }
                const inp = document.getElementById(`fc-inp-${cardId}`);
                const ans = (inp ? inp.value : '').trim().toLowerCase();
                if (!ans) {
                    showToast('Answer the recall check first to earn points.', 'error');
                    return;
                }
                state.attemptedFlashcards[cardId] = true;
                const ok = fc.checkAns.some(a => ans.includes(a.toLowerCase()));
                if (!ok) {
                    SoundFX.miss();
                    state.streak = 0;
                    saveState();
                    showToast('Incorrect recall! 0 points awarded & check locked.', 'error');
                    renderView();
                    return;
                }

                SoundFX.hit();
                const hero = getEquippedAgent();
                const stats = getHeroCombatStats(hero.id, state.gearUpgrades);
                const krillionMult = hero.id === 'vespera' ? 1.3 : 1.0;
                const crownMult = 1 + stats.crownBonusPct / 100;
                const bonus = Math.round(fc.reward * krillionMult * crownMult);
                state.points += bonus;
                state.xp += 30;
                state.streak += 1;
                state.claimedFlashcards[cardId] = true;
                saveState();
                showToast(`+${bonus} Valor Points earned!`, 'success');
                renderView();
            } catch (_) {}
        }

        function renderFlashcardsView() {
            const chapterOptions = FLASHCARDS
                .filter(c => route.flashSubj === 'all' || c.subject === route.flashSubj)
                .map(c => c.chapter)
                .filter((ch, idx, arr) => arr.indexOf(ch) === idx);

            if (route.flashChapter !== 'all' && !chapterOptions.includes(route.flashChapter)) {
                route.flashChapter = 'all';
            }

            const filtered = FLASHCARDS.filter(c => {
                const subOk = route.flashSubj === 'all' || c.subject === route.flashSubj;
                const chOk = route.flashChapter === 'all' || c.chapter === route.flashChapter;
                const agOk = route.flashAgent === 'all' || c.agentId === route.flashAgent;
                return subOk && chOk && agOk;
            });

            const cardsHtml = filtered.map(fc => {
                const ag = AGENTS.find(a => a.id === fc.agentId) || AGENTS[0];
                const st = getHeroCombatStats(ag.id, state.gearUpgrades);
                const subj = SUBJECTS[fc.subject] || SUBJECTS.maths;
                const heroUnlocked = state.unlockedAgents.includes(ag.id);
                const flipped = heroUnlocked && Boolean(route.flippedCards[fc.id]);
                const claimed = Boolean(state.claimedFlashcards[fc.id]);
                const failedLock = Boolean(state.attemptedFlashcards[fc.id]) && !claimed;

                if (!heroUnlocked) {
                    const ptsNeeded = Math.max(0, ag.unlockPoints - state.points);
                    return `<div class="flashcard-scene" onclick="toggleFlipCard('${fc.id}', event)" style="opacity:0.78;">
                        <div class="flashcard-inner">
                            <div class="tactical-card flashcard-face" style="border-color:#475569; background:linear-gradient(160deg, rgba(15,23,42,0.96) 0%, rgba(7,11,20,0.98) 100%);">
                                <div style="display:flex; justify-content:space-between; align-items:center; gap:6px; flex-wrap:wrap;">
                                    <span class="badge" style="background:rgba(7,11,20,0.9); color:#94a3b8; border:1px solid #475569;">${fc.chapter}</span>
                                    <span class="badge" style="background:rgba(255,42,85,0.16); color:#ff2a55; border:1px solid #ff2a55;">LOCKED CARD</span>
                                    <span class="muted" style="font-size:11px; font-weight:800;">+${fc.reward} PTS</span>
                                </div>

                                <div style="display:flex; align-items:center; gap:12px; margin:10px 0;">
                                    <div class="anime-3d-frame" style="width:62px; height:62px; border-radius:12px; border:1.5px solid #475569; overflow:hidden; flex-shrink:0; filter:grayscale(0.85) opacity(0.65);">
                                        ${getAgentSVG(ag.id)}
                                    </div>
                                    <div>
                                        <div style="font-size:11px; color:#ff2a55; font-weight:800; display:flex; align-items:center; gap:4px;">
                                            ${getGearIconSVG('shield', '#ff2a55')} Requires ${ag.name} (${ag.tierTitle})
                                        </div>
                                        <h3 class="font-display" style="font-size:16px; font-weight:800; color:#cbd5e1;">${fc.front}</h3>
                                    </div>
                                </div>

                                <div style="background:#070b14; border:1px solid rgba(255,42,85,0.35); border-radius:8px; padding:8px 10px; font-size:11px; color:#fda4af; text-align:center; font-weight:700;">
                                    Locked — Earn ${ptsNeeded} more Valor Points (${ag.unlockPoints} PTS total) to unlock ${ag.name} &amp; open this deck.
                                </div>
                            </div>
                        </div>
                    </div>`;
                }

                return `<div class="flashcard-scene" onclick="toggleFlipCard('${fc.id}', event)">
                    <div class="flashcard-inner ${flipped ? 'flipped' : ''}">
                        <div class="tactical-card flashcard-face" style="border-color:${ag.color};">
                            <div style="display:flex; justify-content:space-between; align-items:center; gap:6px; flex-wrap:wrap;">
                                <span class="badge" style="background:rgba(7,11,20,0.9); color:${subj.color};">${fc.chapter}</span>
                                <span class="badge" style="background:rgba(255,184,0,0.14); color:#ffb800; border:1px solid #ffb800;">${ag.tierTitle} • ATK ${st.totalAtk}</span>
                                <span class="gold" style="font-size:11px; font-weight:800;">+${fc.reward} PTS</span>
                            </div>

                            <div style="display:flex; align-items:center; gap:12px; margin:10px 0;">
                                <div class="anime-3d-frame" style="width:62px; height:62px; border-radius:12px; border:1.5px solid ${ag.color}; overflow:hidden; flex-shrink:0;">
                                    ${getAgentSVG(ag.id)}
                                </div>
                                <div>
                                    <div style="font-size:11px; color:${ag.color}; font-weight:800;">${ag.name} • ${subj.name}</div>
                                    <h3 class="font-display" style="font-size:16px; font-weight:800;">${fc.front}</h3>
                                </div>
                            </div>

                            <div style="font-size:11px; color:#94a3b8; text-align:center;">Click card to flip for concept &amp; 1-attempt point check</div>
                        </div>

                        <div class="tactical-card flashcard-face flashcard-back" style="border-color:#ffb800;">
                            <div>
                                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
                                    <span class="gold font-display" style="font-size:11px; font-weight:800;">${fc.chapter}</span>
                                    <span style="font-size:11px; color:${claimed ? '#34d399' : failedLock ? '#ff2a55' : '#00f0ff'}; font-weight:800;">${claimed ? 'CLAIMED' : failedLock ? 'LOCKED (0 PTS)' : '1-ATTEMPT CHECK'}</span>
                                </div>
                                <p style="font-size:12px; color:#f8fafc; margin-bottom:10px;">${fc.back}</p>
                                <p style="font-size:12px; color:#fde68a; font-weight:700; margin-bottom:6px;">${fc.checkQ}</p>
                            </div>

                            ${claimed
                                ? `<div class="emerald" style="font-size:12px; font-weight:800; text-align:center;">Points Claimed!</div>`
                                : failedLock
                                    ? `<div class="crimson" style="font-size:12px; font-weight:800; text-align:center;">Incorrect attempt — 0 points awarded (locked).</div>`
                                    : `<div style="display:flex; gap:6px;">
                                        <input id="fc-inp-${fc.id}" type="text" class="input-dark" style="padding:7px 9px; font-size:12px;" placeholder="Type 1-attempt answer..." onkeydown="if(event.key==='Enter') claimFlashcardReward('${fc.id}')" />
                                        <button onclick="claimFlashcardReward('${fc.id}')" class="btn btn-gold" style="padding:7px 11px; border-radius:7px; font-size:11px;">Submit</button>
                                    </div>`}
                        </div>
                    </div>
                </div>`;
            }).join('');

            return `
                <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:flex-end; gap:12px; margin-bottom:18px;">
                    <div>
                        <div class="gold font-display" style="font-size:11px; font-weight:800;">15 CARDS PER CHAPTER • ${FLASHCARDS.length} TOTAL DECK</div>
                        <h1 class="font-display" style="font-size:28px; font-weight:900;">Elemental Flashcards</h1>
                        <p class="muted" style="font-size:13px;">Showing <strong class="cyan">${filtered.length}</strong> cards (15 per NCERT chapter). Unlock higher-tier 3D heroes with Valor Points to open their chapter decks!</p>
                    </div>
                    <div style="display:flex; flex-wrap:wrap; gap:8px;">
                        <select class="input-dark" style="width:auto;" onchange="route.flashSubj=this.value; route.flashChapter='all'; renderView();">
                            <option value="all" ${route.flashSubj === 'all' ? 'selected' : ''}>All Subjects</option>
                            ${Object.values(SUBJECTS).map(s => `<option value="${s.id}" ${route.flashSubj === s.id ? 'selected' : ''}>${s.name}</option>`).join('')}
                        </select>
                        <select class="input-dark" style="width:auto; max-width:240px;" onchange="route.flashChapter=this.value; renderView();">
                            <option value="all" ${route.flashChapter === 'all' ? 'selected' : ''}>All Chapters (${chapterOptions.length})</option>
                            ${chapterOptions.map(ch => `<option value="${ch}" ${route.flashChapter === ch ? 'selected' : ''}>${ch} (15)</option>`).join('')}
                        </select>
                        <select class="input-dark" style="width:auto;" onchange="route.flashAgent=this.value; renderView();">
                            <option value="all" ${route.flashAgent === 'all' ? 'selected' : ''}>All 3D Heroes</option>
                            ${AGENTS.map(a => `<option value="${a.id}" ${route.flashAgent === a.id ? 'selected' : ''}>${a.name} (${a.tierTitle})</option>`).join('')}
                        </select>
                    </div>
                </div>

                <div class="grid-2">${cardsHtml || '<div class="tactical-card" style="padding:20px;">No flashcards match this filter.</div>'}</div>
            `;
        }

        function renderCodexView() {
            const subj = SUBJECTS[route.codexSubj] || SUBJECTS.maths;
            const list = NCERT_NOTES[subj.id] || [];
            const q = (route.codexSearch || '').trim().toLowerCase();
            const filtered = q
                ? list.filter(n => n.title.toLowerCase().includes(q) || n.ch.toLowerCase().includes(q) || n.key.toLowerCase().includes(q) || n.tip.toLowerCase().includes(q))
                : list;

            const tabs = Object.values(SUBJECTS).map(s => {
                const count = (NCERT_NOTES[s.id] || []).length;
                const active = s.id === subj.id;
                return `<button onclick="navigateTo('codex', '${s.id}')" class="btn ${active ? 'btn-primary' : 'btn-ghost'}" style="padding:8px 13px; border-radius:8px; font-size:11px;">
                    ${s.name} (${count})
                </button>`;
            }).join('');

            const notesHtml = filtered.map(n => `<div class="tactical-card" style="padding:18px; margin-bottom:14px;">
                <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:8px; margin-bottom:8px;">
                    <span class="badge" style="background:#ffb800; color:#070b14;">${n.ch} • 1-PAGE NCERT NOTE</span>
                    <span style="font-size:11px; color:${subj.color}; font-weight:800;">${subj.name}</span>
                </div>
                <h3 class="font-display" style="font-size:19px; font-weight:800; margin-bottom:8px;">${n.title}</h3>
                <p style="font-size:13px; color:#f1f5f9; background:#070b14; padding:11px 13px; border-left:3px solid ${subj.color}; border-radius:6px; margin-bottom:10px;">
                    ${n.key}
                </p>
                <div style="font-size:12px; color:#fde68a;">
                    <strong class="gold">Board Exam Tip:</strong> ${n.tip}
                </div>
            </div>`).join('');

            return `
                <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:flex-end; gap:12px; margin-bottom:16px;">
                    <div>
                        <div class="gold font-display" style="font-size:11px; font-weight:800;">ONE-PAGE REVISION SHEETS</div>
                        <h1 class="font-display" style="font-size:28px; font-weight:900;">NCERT Chapter Notes</h1>
                        <p class="muted" style="font-size:13px;">Concise chapter summaries, formulas, and board exam tips across Class 10 subjects.</p>
                    </div>
                    <input type="text" class="input-dark" style="width:240px;" value="${route.codexSearch.replace(/"/g, '&quot;')}" placeholder="Filter chapter or concept..." oninput="route.codexSearch=this.value; renderView();" />
                </div>

                <div style="display:flex; flex-wrap:wrap; gap:8px; margin-bottom:18px;">${tabs}</div>
                ${notesHtml || '<div class="tactical-card" style="padding:20px;">No chapter note matched your filter.</div>'}
            `;
        }

        function renderView() {
            const container = document.getElementById('app-container');
            if (!container) return;
            try {
                if (route.tab === 'arena') {
                    if (route.subjectId !== null && route.levelIndex !== null) {
                        container.innerHTML = renderCombatEncounter(route.subjectId, route.levelIndex);
                    } else if (route.subjectId !== null) {
                        container.innerHTML = renderSubjectLevels(route.subjectId);
                    } else {
                        container.innerHTML = renderArenaHub();
                    }
                } else if (route.tab === 'multiplayer') {
                    container.innerHTML = renderMultiplayerView();
                } else if (route.tab === 'agents') {
                    container.innerHTML = renderAgentsRoster();
                } else if (route.tab === 'flashcards') {
                    container.innerHTML = renderFlashcardsView();
                } else if (route.tab === 'codex') {
                    container.innerHTML = renderCodexView();
                }
            } catch (err) {
                container.innerHTML = `<div class="tactical-card" style="padding:20px; border-color:#ff2a55;">
                    <h2 class="crimson font-display" style="font-size:18px; font-weight:800;">Render Recovery</h2>
                    <p class="muted" style="font-size:13px; margin:8px 0;">${err && err.message ? err.message : 'An unexpected display issue occurred.'}</p>
                    <button onclick="route.tab='arena'; route.subjectId=null; route.levelIndex=null; renderView();" class="btn btn-primary" style="padding:8px 14px; border-radius:8px; font-size:12px;">Return to Arena</button>
                </div>`;
            }
        }

        window.addEventListener('DOMContentLoaded', () => {
            if (state.hasLoggedIn) {
                const loginCheck = evaluateLoginStreakAnd24hBonus(state, Date.now(), false);
                saveState();
                if (loginCheck.streakLost) {
                    showToast('Website was not opened for a full day — streak reset to 0.', 'error');
                }
                if (loginCheck.bonusAwarded) {
                    showToast('24 hours passed since last login reward: +10 Valor Points!', 'success');
                }
            } else {
                RealUsersStore.syncCurrentUser(state);
            }
            updateHUD();
            renderView();
            if (!state.hasLoggedIn) {
                openLoginGate();
                setTimeout(() => {
                    const gInp = document.getElementById('gate-gmail-input');
                    if (gInp) {
                        gInp.removeAttribute('disabled');
                        gInp.removeAttribute('readonly');
                        gInp.focus();
                    }
                }, 60);
            }
        });
    </script>
</body>
</html>
