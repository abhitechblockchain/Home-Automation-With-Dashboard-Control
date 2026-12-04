<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ESP32 IoT Smart Home Automation Dashboard</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Firebase JS SDK v8.10.1 (Compat for Direct Browser Execution) -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        dark: {
                            950: '#060a12',
                            900: '#0b1324',
                            850: '#111b33',
                            800: '#182747',
                            700: '#233762',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Ambient Backgrounds */
        body {
            background-color: #060a12;
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            background-repeat: no-repeat;
            transition: background-image 0.5s ease-in-out, background-color 0.5s ease;
        }

        /* Default: Cyber Smart Bedroom (Futuristic neon luxury bedroom) */
        body.theme-cyber {
            background-image: 
                radial-gradient(circle at 15% 20%, rgba(6, 182, 212, 0.22) 0%, transparent 45%),
                radial-gradient(circle at 85% 75%, rgba(168, 85, 247, 0.24) 0%, transparent 50%),
                linear-gradient(180deg, rgba(6, 10, 18, 0.78) 0%, rgba(6, 10, 18, 0.94) 100%),
                url('https://images.unsplash.com/photo-1618221195710-dd6b41faaea6?auto=format&fit=crop&w=2000&q=85');
        }

        /* Warm Luxury Suite (High-end architectural smart suite with warm cove lighting) */
        body.theme-luxury {
            background-image: 
                radial-gradient(circle at 20% 15%, rgba(245, 158, 11, 0.2) 0%, transparent 45%),
                radial-gradient(circle at 80% 85%, rgba(14, 165, 233, 0.16) 0%, transparent 50%),
                linear-gradient(180deg, rgba(8, 11, 19, 0.82) 0%, rgba(8, 11, 19, 0.96) 100%),
                url('https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&w=2000&q=85');
        }

        /* High-Tech Dark IoT Grid (Minimalist cybernetic network) */
        body.theme-grid {
            background-color: #050811;
            background-image: 
                radial-gradient(circle at 50% 50%, rgba(6, 182, 212, 0.15) 0%, transparent 65%),
                linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
                linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
                linear-gradient(180deg, #050811 0%, #0a1020 100%);
            background-size: 100% 100%, 48px 48px, 48px 48px, 100% 100%;
        }

        /* Premium Frosted Glassmorphism */
        .glass-panel {
            background: rgba(12, 20, 36, 0.72);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 20px 45px -12px rgba(0, 0, 0, 0.75), inset 0 1px 0 rgba(255, 255, 255, 0.08);
        }

        .card-active {
            border-color: rgba(6, 182, 212, 0.65) !important;
            background: rgba(12, 28, 52, 0.85) !important;
            box-shadow: 0 0 28px rgba(6, 182, 212, 0.25), 0 18px 36px -10px rgba(0, 0, 0, 0.8), inset 0 1px 0 rgba(6, 182, 212, 0.3) !important;
        }

        /* Fan spin animation */
        @keyframes fanSpin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .fan-spinning {
            animation: fanSpin 0.7s linear infinite;
        }

        /* Terminal scrollbar */
        .term-scroll::-webkit-scrollbar {
            width: 5px;
        }
        .term-scroll::-webkit-scrollbar-track {
            background: #060b14;
        }
        .term-scroll::-webkit-scrollbar-thumb {
            background: #1e2c47;
            border-radius: 4px;
        }
    </style>
</head>
<body class="theme-cyber text-slate-100 min-h-screen font-sans antialiased selection:bg-cyan-500 selection:text-white p-4 md:p-6 lg:p-8 flex flex-col items-center">

    <!-- Ambient Glow Orbs -->
    <div class="fixed top-0 left-1/4 -translate-x-1/2 w-[30rem] h-[30rem] bg-cyan-500/15 blur-[160px] pointer-events-none rounded-full"></div>
    <div class="fixed bottom-10 right-1/4 w-[30rem] h-[30rem] bg-purple-500/15 blur-[160px] pointer-events-none rounded-full"></div>

    <div class="w-full max-w-6xl space-y-6 relative z-10">

        <!-- Header -->
        <header class="glass-panel rounded-2xl p-4 md:p-6 flex flex-col lg:flex-row items-center justify-between gap-4 border">
            <div class="flex items-center gap-4 w-full lg:w-auto">
                <div class="w-13 h-13 p-2.5 rounded-2xl bg-gradient-to-tr from-cyan-600 via-indigo-600 to-purple-600 flex items-center justify-center text-white shadow-lg shadow-cyan-500/30 shrink-0 ring-1 ring-white/20">
                    <!-- Microchip SVG Icon -->
                    <svg class="w-7 h-7" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <rect x="4" y="4" width="16" height="16" rx="2"></rect>
                        <rect x="9" y="9" width="6" height="6"></rect>
                        <path d="M9 1v3M15 1v3M9 20v3M15 20v3M20 9h3M20 15h3M1 9h3M1 15h3"></path>
                    </svg>
                </div>
                <div>
                    <div class="flex flex-wrap items-center gap-2">
                        <h1 class="text-xl md:text-2xl font-black tracking-tight text-white drop-shadow">Smart Home Automation </h1>
                        <span class="text-[10px] font-mono font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-md bg-cyan-950/90 border border-cyan-500/50 text-cyan-300 shadow-sm">ESP32 Dev Board</span>
                    </div>
                    <div class="flex flex-wrap items-center gap-2 mt-1">
                        <span id="fb-conn-dot" class="inline-block w-2 h-2 rounded-full bg-amber-400 animate-ping"></span>
                        <p id="fb-conn-text" class="text-xs text-slate-300 font-mono">Connecting to DB: <strong class="text-cyan-300">home-automation-dcd45</strong></p>
                    </div>
                </div>
            </div>

            <!-- Background Theme Switcher & Actions -->
            <div class="flex flex-wrap items-center gap-2.5 w-full lg:w-auto justify-start lg:justify-end">
                
                <!-- Background Theme Picker -->
                <div class="flex items-center gap-1 bg-dark-900/90 backdrop-blur p-1 rounded-xl border border-slate-700/80 text-xs shadow-md">
                    <span class="text-[11px] font-semibold text-slate-400 px-2 flex items-center gap-1.5">
                        <svg class="w-3.5 h-3.5 text-cyan-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <rect x="3" y="3" width="18" height="18" rx="2"/>
                            <circle cx="8.5" cy="8.5" r="1.5"/>
                            <polyline points="21 15 16 10 5 21"/>
                        </svg>
                        Theme:
                    </span>
                    <button onclick="setTheme('cyber')" id="btn-theme-cyber" class="px-2.5 py-1 rounded-lg font-bold text-[11px] bg-cyan-500/25 text-cyan-300 border border-cyan-500/40 transition">
                        Cyber Neon Bedroom
                    </button>
                    <button onclick="setTheme('luxury')" id="btn-theme-luxury" class="px-2.5 py-1 rounded-lg font-medium text-[11px] text-slate-300 hover:text-white transition">
                        Warm Luxury Suite
                    </button>
                    <button onclick="setTheme('grid')" id="btn-theme-grid" class="px-2.5 py-1 rounded-lg font-medium text-[11px] text-slate-300 hover:text-white transition">
                        Dark IoT Matrix
                    </button>
                </div>

                <div class="flex flex-wrap items-center gap-1.5">
                    <button onclick="applyPreset('night')" class="px-2.5 py-1.5 rounded-xl text-xs font-semibold bg-dark-900/90 hover:bg-dark-800 text-slate-200 border border-slate-700/80 transition flex items-center gap-1 shadow-sm">
                        🌙 Night Mode
                    </button>
                    <button onclick="applyPreset('study')" class="px-2.5 py-1.5 rounded-xl text-xs font-semibold bg-dark-900/90 hover:bg-dark-800 text-slate-200 border border-slate-700/80 transition flex items-center gap-1 shadow-sm">
                        📖 Study Mode
                    </button>
                    <button onclick="applyPreset('eco')" class="px-2.5 py-1.5 rounded-xl text-xs font-semibold bg-emerald-950/80 hover:bg-emerald-900/80 text-emerald-300 border border-emerald-500/40 transition flex items-center gap-1 shadow-sm">
                        🌿 Eco Mode
                    </button>
                    <button onclick="masterPower(true)" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-cyan-600/30 text-cyan-200 hover:bg-cyan-600 hover:text-white border border-cyan-500/50 transition shadow-sm">
                        All ON
                    </button>
                    <button onclick="masterPower(false)" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-rose-500/30 text-rose-200 hover:bg-rose-600 hover:text-white border border-rose-500/50 transition shadow-sm">
                        All OFF
                    </button>
                </div>
            </div>
        </header>

        <!-- Live Room Telemetry Metrics -->
        <section class="grid grid-cols-2 md:grid-cols-4 gap-3.5">
            <!-- Room Temperature -->
            <div class="glass-panel rounded-2xl p-4 flex items-center justify-between border">
                <div>
                    <div class="flex items-center gap-1.5">
                        <span class="text-[11px] font-semibold text-slate-300 uppercase tracking-wider">Room Temp</span>
                        <button onclick="pushTestSensorData()" title="Push simulated DHT11 reading to Firebase" class="text-[10px] font-mono bg-cyan-500/20 hover:bg-cyan-500/40 text-cyan-300 px-1.5 py-0.5 rounded border border-cyan-500/40 transition">
                            Test Sensor Push
                        </button>
                    </div>
                    <div class="flex items-baseline gap-1 mt-1">
                        <span id="temp-val" class="text-2xl font-black text-cyan-400 font-mono drop-shadow">26.5</span>
                        <span class="text-xs font-semibold text-slate-300">°C</span>
                    </div>
                    <span class="text-[10px] text-emerald-400 font-semibold block mt-0.5">DHT11 &bull; GPIO 4</span>
                </div>
                <div class="w-10 h-10 rounded-xl bg-cyan-500/15 border border-cyan-500/30 flex items-center justify-center text-cyan-400 shadow-inner shrink-0">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <path d="M14 14.76V3.5a2.5 2.5 0 0 0-5 0v11.26a4.5 4.5 0 1 0 5 0z"></path>
                    </svg>
                </div>
            </div>

            <!-- Room Humidity -->
            <div class="glass-panel rounded-2xl p-4 flex items-center justify-between border">
                <div>
                    <span class="text-[11px] font-semibold text-slate-300 uppercase tracking-wider block">Humidity</span>
                    <div class="flex items-baseline gap-1 mt-1">
                        <span id="hum-val" class="text-2xl font-black text-sky-400 font-mono drop-shadow">52</span>
                        <span class="text-xs font-semibold text-slate-300">%</span>
                    </div>
                    <span class="text-[10px] text-slate-300 font-medium block mt-0.5">DHT11 &bull; GPIO 4</span>
                </div>
                <div class="w-10 h-10 rounded-xl bg-sky-500/15 border border-sky-500/30 flex items-center justify-center text-sky-400 shadow-inner shrink-0">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <path d="M12 2.69l5.66 5.66a8 8 0 1 1-11.31 0z"></path>
                    </svg>
                </div>
            </div>

            <!-- Power Draw (Watts) -->
            <div class="glass-panel rounded-2xl p-4 flex items-center justify-between border">
                <div>
                    <span class="text-[11px] font-semibold text-slate-300 uppercase tracking-wider block">Power Load</span>
                    <div class="flex items-baseline gap-1 mt-1">
                        <span id="power-val" class="text-2xl font-black text-amber-300 font-mono drop-shadow">1,605</span>
                        <span class="text-xs font-semibold text-slate-300">Watts</span>
                    </div>
                    <span class="text-[10px] text-slate-300 font-medium block mt-0.5" id="cost-estimate">~₹12.8/hr (Est.)</span>
                </div>
                <div class="w-10 h-10 rounded-xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400 shadow-inner shrink-0">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon>
                    </svg>
                </div>
            </div>

            <!-- Active Relays -->
            <div class="glass-panel rounded-2xl p-4 flex items-center justify-between border">
                <div>
                    <span class="text-[11px] font-semibold text-slate-300 uppercase tracking-wider block">Active Relays</span>
                    <div class="flex items-baseline gap-1 mt-1">
                        <span id="active-relays-val" class="text-2xl font-black text-emerald-400 font-mono drop-shadow">3</span>
                        <span class="text-xs font-semibold text-slate-300">/ 4 ON</span>
                    </div>
                    <span class="text-[10px] text-emerald-400 font-semibold block mt-0.5">Live Cloud Sync</span>
                </div>
                <div class="w-10 h-10 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400 shadow-inner shrink-0">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"></path>
                        <polyline points="22 4 12 14.01 9 11.01"></polyline>
                    </svg>
                </div>
            </div>
        </section>

        <!-- 4-Channel Single Room Appliance Cards -->
        <section class="space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
                <h2 class="text-xs font-extrabold text-slate-200 uppercase tracking-widest flex items-center gap-2 drop-shadow">
                    <span class="w-2.5 h-2.5 rounded-full bg-cyan-400 shadow-sm shadow-cyan-400/50"></span> 4-Channel Relay Controls (Single Room)
                </h2>
                <div class="flex items-center gap-2">
                    <span id="sync-badge-dot" class="inline-block w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    <span id="sync-badge-text" class="text-[11px] text-cyan-300 font-mono bg-dark-900/80 px-2.5 py-0.5 rounded-md border border-cyan-500/30">RTDB Path: /smart_room/relays</span>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">

                <!-- Relay 1: Main Ceiling Light (GPIO 23, 40W) -->
                <div id="card-light" onclick="cardClick('light', event)" class="glass-panel card-active rounded-2xl p-5 flex flex-col justify-between transition-all duration-300 border cursor-pointer hover:-translate-y-0.5">
                    <div>
                        <div class="flex items-start justify-between">
                            <div class="w-11 h-11 rounded-xl bg-cyan-500/20 text-cyan-400 flex items-center justify-center text-xl transition-colors ring-1 ring-cyan-500/30" id="icon-light">
                                <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <path d="M9 18h6M10 22h4M12 2a7 7 0 0 0-7 7c0 2.38 1.19 4.47 3 5.74V17a1 1 0 0 0 1 1h6a1 1 0 0 0 1-1v-2.26c1.81-1.27 3-3.36 3-5.74a7 7 0 0 0-7-7z"></path>
                                </svg>
                            </div>
                            <label class="relative inline-flex items-center cursor-pointer" onclick="event.stopPropagation()">
                                <input type="checkbox" id="toggle-light" checked onchange="toggleRelay('light', this.checked)" class="sr-only peer">
                                <div class="w-11 h-6 bg-slate-700 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-cyan-500 shadow-inner"></div>
                            </label>
                        </div>
                        <div class="mt-4">
                            <span class="text-[10px] font-mono font-bold tracking-wider px-2 py-0.5 rounded bg-cyan-500/15 text-cyan-300 border border-cyan-500/35">RELAY 1 &bull; GPIO 23</span>
                            <h3 class="font-bold text-sm text-white mt-1.5">Main Ceiling Light</h3>
                            <p class="text-xs text-slate-300">Warm White LED Panel</p>
                        </div>
                    </div>
                    <div class="mt-4 pt-3 border-t border-slate-700/60 flex justify-between items-center text-xs">
                        <span id="status-light" class="font-semibold text-cyan-400">State: ON</span>
                        <span class="text-slate-300 font-mono">40 Watts</span>
                    </div>
                </div>

                <!-- Relay 2: BLDC Ceiling Fan (GPIO 22, 65W) -->
                <div id="card-fan" onclick="cardClick('fan', event)" class="glass-panel card-active rounded-2xl p-5 flex flex-col justify-between transition-all duration-300 border cursor-pointer hover:-translate-y-0.5">
                    <div>
                        <div class="flex items-start justify-between">
                            <div class="w-11 h-11 rounded-xl bg-cyan-500/20 text-cyan-400 flex items-center justify-center text-xl transition-colors ring-1 ring-cyan-500/30" id="icon-fan">
                                <svg class="w-6 h-6 fan-spinning" id="svg-fan" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <circle cx="12" cy="12" r="3"></circle>
                                    <path d="M12 9V3a3 3 0 0 1 3 3v3h-3zM15 12h6a3 3 0 0 1-3 3h-3v-3zM12 15v6a3 3 0 0 1-3-3v-3h3zM9 12H3a3 3 0 0 1 3-3h3v3z"></path>
                                </svg>
                            </div>
                            <label class="relative inline-flex items-center cursor-pointer" onclick="event.stopPropagation()">
                                <input type="checkbox" id="toggle-fan" checked onchange="toggleRelay('fan', this.checked)" class="sr-only peer">
                                <div class="w-11 h-6 bg-slate-700 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-cyan-500 shadow-inner"></div>
                            </label>
                        </div>
                        <div class="mt-4">
                            <span class="text-[10px] font-mono font-bold tracking-wider px-2 py-0.5 rounded bg-cyan-500/15 text-cyan-300 border border-cyan-500/35">RELAY 2 &bull; GPIO 22</span>
                            <h3 class="font-bold text-sm text-white mt-1.5">BLDC Ceiling Fan</h3>
                            <p class="text-xs text-slate-300">High-Speed Silent Motor</p>
                        </div>
                    </div>
                    <div class="mt-4 pt-3 border-t border-slate-700/60 flex justify-between items-center text-xs">
                        <span id="status-fan" class="font-semibold text-cyan-400">State: RUNNING</span>
                        <span class="text-slate-300 font-mono">65 Watts</span>
                    </div>
                </div>

                <!-- Relay 3: Room AC / 16A Heavy Socket (GPIO 19, 1500W) -->
                <div id="card-ac" onclick="cardClick('ac', event)" class="glass-panel card-active rounded-2xl p-5 flex flex-col justify-between transition-all duration-300 border cursor-pointer hover:-translate-y-0.5">
                    <div>
                        <div class="flex items-start justify-between">
                            <div class="w-11 h-11 rounded-xl bg-cyan-500/20 text-cyan-400 flex items-center justify-center text-xl transition-colors ring-1 ring-cyan-500/30" id="icon-ac">
                                <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <path d="M20 7H4a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2zM6 13h12M6 10h2M16 10h2"></path>
                                </svg>
                            </div>
                            <label class="relative inline-flex items-center cursor-pointer" onclick="event.stopPropagation()">
                                <input type="checkbox" id="toggle-ac" checked onchange="toggleRelay('ac', this.checked)" class="sr-only peer">
                                <div class="w-11 h-6 bg-slate-700 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-cyan-500 shadow-inner"></div>
                            </label>
                        </div>
                        <div class="mt-4">
                            <span class="text-[10px] font-mono font-bold tracking-wider px-2 py-0.5 rounded bg-cyan-500/15 text-cyan-300 border border-cyan-500/35">RELAY 3 &bull; GPIO 19</span>
                            <h3 class="font-bold text-sm text-white mt-1.5">Room AC / 16A Socket</h3>
                            <p class="text-xs text-slate-300">Heavy Power Contactor</p>
                        </div>
                    </div>
                    <div class="mt-4 pt-3 border-t border-slate-700/60 flex justify-between items-center text-xs">
                        <span id="status-ac" class="font-semibold text-cyan-400">State: COOLING</span>
                        <span class="text-amber-400 font-mono font-bold">1,500 Watts</span>
                    </div>
                </div>

                <!-- Relay 4: Study Desk Lamp (GPIO 21, 15W) -->
                <div id="card-lamp" onclick="cardClick('lamp', event)" class="glass-panel rounded-2xl p-5 flex flex-col justify-between transition-all duration-300 border cursor-pointer hover:-translate-y-0.5">
                    <div>
                        <div class="flex items-start justify-between">
                            <div class="w-11 h-11 rounded-xl bg-dark-900/90 text-slate-500 flex items-center justify-center text-xl transition-colors ring-1 ring-slate-700" id="icon-lamp">
                                <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <path d="M8 2h8l3 9H5l3-9zM12 11v9M8 20h8"></path>
                                </svg>
                            </div>
                            <label class="relative inline-flex items-center cursor-pointer" onclick="event.stopPropagation()">
                                <input type="checkbox" id="toggle-lamp" onchange="toggleRelay('lamp', this.checked)" class="sr-only peer">
                                <div class="w-11 h-6 bg-slate-700 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-cyan-500 shadow-inner"></div>
                            </label>
                        </div>
                        <div class="mt-4">
                            <span class="text-[10px] font-mono font-bold tracking-wider px-2 py-0.5 rounded bg-slate-800 text-slate-300 border border-slate-700">RELAY 4 &bull; GPIO 21</span>
                            <h3 class="font-bold text-sm text-white mt-1.5">Study Desk Lamp</h3>
                            <p class="text-xs text-slate-300">Warm Reading Spotlight</p>
                        </div>
                    </div>
                    <div class="mt-4 pt-3 border-t border-slate-700/60 flex justify-between items-center text-xs">
                        <span id="status-lamp" class="font-semibold text-slate-400">State: OFF</span>
                        <span class="text-slate-300 font-mono">15 Watts</span>
                    </div>
                </div>

            </div>
        </section>

        <!-- Hardware Pin Mapping & Live Terminal Monitor -->
        <section class="grid grid-cols-1 lg:grid-cols-2 gap-4">
            
            <!-- Pinout & Viva Reference Table -->
            <div class="glass-panel rounded-2xl p-5 border">
                <div class="flex items-center justify-between mb-3">
                    <h3 class="text-xs font-bold text-slate-200 uppercase tracking-wider flex items-center gap-2">
                        <svg class="w-4 h-4 text-cyan-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <path d="M12 20h9M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"></path>
                        </svg>
                        ESP32 Pinout & Viva Reference
                    </h3>
                    <span class="text-[10px] font-mono px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/40">Active-LOW Logic</span>
                </div>

                <div class="overflow-x-auto">
                    <table class="w-full text-left text-xs font-mono">
                        <thead class="text-slate-400 border-b border-slate-700/70">
                            <tr>
                                <th class="pb-2">Component</th>
                                <th class="pb-2">ESP32 Pin</th>
                                <th class="pb-2">Pin Type</th>
                                <th class="pb-2 text-right">Relay Logic</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-800/80 text-slate-200">
                            <tr>
                                <td class="py-2 text-white font-sans font-semibold">Relay 1 (Main Light)</td>
                                <td class="py-2 text-cyan-400 font-bold">GPIO 23</td>
                                <td class="py-2 text-slate-300">OUTPUT</td>
                                <td class="py-2 text-right text-emerald-400">LOW = ON</td>
                            </tr>
                            <tr>
                                <td class="py-2 text-white font-sans font-semibold">Relay 2 (Ceiling Fan)</td>
                                <td class="py-2 text-cyan-400 font-bold">GPIO 22</td>
                                <td class="py-2 text-slate-300">OUTPUT</td>
                                <td class="py-2 text-right text-emerald-400">LOW = ON</td>
                            </tr>
                            <tr>
                                <td class="py-2 text-white font-sans font-semibold">Relay 3 (AC / Socket)</td>
                                <td class="py-2 text-cyan-400 font-bold">GPIO 19</td>
                                <td class="py-2 text-slate-300">OUTPUT</td>
                                <td class="py-2 text-right text-emerald-400">LOW = ON</td>
                            </tr>
                            <tr>
                                <td class="py-2 text-white font-sans font-semibold">Relay 4 (Study Lamp)</td>
                                <td class="py-2 text-cyan-400 font-bold">GPIO 21</td>
                                <td class="py-2 text-slate-300">OUTPUT</td>
                                <td class="py-2 text-right text-emerald-400">LOW = ON</td>
                            </tr>
                            <tr>
                                <td class="py-2 text-white font-sans font-semibold">DHT11 (Temp & Humidity)</td>
                                <td class="py-2 text-amber-400 font-bold">GPIO 4</td>
                                <td class="py-2 text-slate-300">1-Wire Bus</td>
                                <td class="py-2 text-right text-sky-400">Pull-Up 10k</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- Live Terminal / Serial Monitor Log -->
            <div class="glass-panel rounded-2xl p-5 border flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-xs font-bold text-slate-200 uppercase tracking-wider flex items-center gap-2">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                            Live Serial & Firebase Cloud Event Console
                        </h3>
                        <button onclick="clearLogs()" class="text-[11px] text-slate-300 hover:text-white transition">Clear Console</button>
                    </div>

                    <div id="term-logs" class="term-scroll bg-black/80 backdrop-blur-sm p-3 rounded-xl border border-slate-800 font-mono text-[11px] h-40 overflow-y-auto space-y-1.5 text-slate-300">
                        <div class="text-emerald-400">[BOOT] ESP32-WROOM-32 Dev Board Ready (240MHz)</div>
                        <div class="text-cyan-400">[FIREBASE] Connecting to home-automation-dcd45-default-rtdb...</div>
                    </div>
                </div>

                <div class="pt-3 border-t border-slate-700/60 flex items-center justify-between text-[11px] text-slate-300 mt-2">
                    <span>Database: <strong class="text-cyan-300 font-mono">asia-southeast1.firebasedatabase.app</strong></span>
                    <span id="footer-status" class="text-emerald-400 font-mono font-semibold">Status: LIVE SYNC</span>
                </div>
            </div>

        </section>

    </div>
    <!-- Interactive Script with Real Firebase Integration -->
    <script>
        // 1. User's Live Firebase Configuration
        const firebaseConfig = {
            apiKey: "AIzaSyBxeZsSLsNJVbdlb5Uh5LxzfA_bmHHh4IQ",
            authDomain: "home-automation-26cc8.firebaseapp.com",
            databaseURL: "https://home-automation-26cc8-default-rtdb.asia-southeast1.firebasedatabase.app",
            projectId: "home-automation-26cc8",
            storageBucket: "home-automation-26cc8.firebasestorage.app",
            messagingSenderId: "213703469217",
            appId: "1:213703469217:web:f8f2d7408566d1e6eca8e0",
            measurementId: "G-F6095TNZKG"
        };

        let db = null;
        let isFirebaseConnected = false;

        const state = {
            light: { on: true, pin: 23, watts: 40, name: "Main Ceiling Light" },
            fan:   { on: true, pin: 22, watts: 65, name: "BLDC Ceiling Fan" },
            ac:    { on: true, pin: 19, watts: 1500, name: "Room AC / 16A Socket" },
            lamp:  { on: false, pin: 21, watts: 15, name: "Study Desk Lamp" }
        };

        // Initialize Firebase Realtime Database
        function initFirebase() {
            try {
                if (!firebase.apps.length) {
                    firebase.initializeApp(firebaseConfig);
                }
                db = firebase.database();

                // Monitor connection state
                const connectedRef = db.ref(".info/connected");
                connectedRef.on("value", (snap) => {
                    const dot = document.getElementById("fb-conn-dot");
                    const text = document.getElementById("fb-conn-text");
                    const footerStatus = document.getElementById("footer-status");

                    if (snap.val() === true) {
                        isFirebaseConnected = true;
                        dot.className = "inline-block w-2.5 h-2.5 rounded-full bg-emerald-400 shadow-sm shadow-emerald-400";
                        text.innerHTML = `Connected to Firebase: <strong class="text-emerald-400">home-automation-dcd45</strong>`;
                        footerStatus.innerText = "Status: CLOUD CONNECTED";
                        footerStatus.className = "text-emerald-400 font-mono font-semibold";
                        appendLog("FIREBASE CONNECTED: Live WebSocket stream active on /smart_room", "emerald");
                    } else {
                        isFirebaseConnected = false;
                        dot.className = "inline-block w-2 h-2 rounded-full bg-amber-400 animate-ping";
                        text.innerHTML = `Syncing with Firebase: <strong class="text-amber-300">home-automation-dcd45</strong>`;
                    }
                });

                // Listen to Relays Path: smart_room/relays
                db.ref("smart_room/relays").on("value", (snapshot) => {
                    const data = snapshot.val();
                    if (data === null) {
                        // First-time database initialization if empty
                        const initialRelays = {
                            light: state.light.on,
                            fan: state.fan.on,
                            ac: state.ac.on,
                            lamp: state.lamp.on
                        };
                        db.ref("smart_room/relays").set(initialRelays);
                        appendLog("FIREBASE INIT: Created /smart_room/relays node with default states", "cyan");
                    } else {
                        // Update UI from Firebase live values
                        ["light", "fan", "ac", "lamp"].forEach((key) => {
                            if (typeof data[key] === "boolean") {
                                applyUIState(key, data[key], false);
                            }
                        });
                        appendLog(`CLOUD SYNC <- /smart_room/relays: ${JSON.stringify(data)}`, "cyan");
                    }
                }, (error) => {
                    appendLog(`FIREBASE READ ERROR: ${error.message} (Check DB Rules = true)`, "rose");
                });

                // Listen to Sensors Path: smart_room/sensors
                db.ref("smart_room/sensors").on("value", (snapshot) => {
                    const sensorData = snapshot.val();
                    if (sensorData === null) {
                        db.ref("smart_room/sensors").set({
                            temperature: 26.5,
                            humidity: 52
                        });
                    } else {
                        if (sensorData.temperature !== undefined) {
                            document.getElementById("temp-val").innerText = Number(sensorData.temperature).toFixed(1);
                        }
                        if (sensorData.humidity !== undefined) {
                            document.getElementById("hum-val").innerText = Math.round(Number(sensorData.humidity));
                        }
                        appendLog(`DHT11 TELEMETRY <- /smart_room/sensors: ${sensorData.temperature}°C, ${sensorData.humidity}%`, "emerald");
                    }
                });

            } catch (err) {
                appendLog(`FIREBASE INIT ERROR: ${err.message}`, "rose");
            }
        }

        // Theme Switcher Logic
        function setTheme(theme) {
            document.body.className = `theme-${theme} text-slate-100 min-h-screen font-sans antialiased selection:bg-cyan-500 selection:text-white p-4 md:p-6 lg:p-8 flex flex-col items-center`;
            
            const btnCyber = document.getElementById('btn-theme-cyber');
            const btnLuxury = document.getElementById('btn-theme-luxury');
            const btnGrid = document.getElementById('btn-theme-grid');

            [btnCyber, btnLuxury, btnGrid].forEach(btn => {
                btn.className = "px-2.5 py-1 rounded-lg font-medium text-[11px] text-slate-300 hover:text-white transition";
            });

            if (theme === 'cyber') {
                btnCyber.className = "px-2.5 py-1 rounded-lg font-bold text-[11px] bg-cyan-500/25 text-cyan-300 border border-cyan-500/40 transition";
            } else if (theme === 'luxury') {
                btnLuxury.className = "px-2.5 py-1 rounded-lg font-bold text-[11px] bg-amber-500/25 text-amber-300 border border-amber-500/40 transition";
            } else if (theme === 'grid') {
                btnGrid.className = "px-2.5 py-1 rounded-lg font-bold text-[11px] bg-purple-500/25 text-purple-300 border border-purple-500/40 transition";
            }

            appendLog(`UI Theme switched to: ${theme.toUpperCase()}`, 'cyan');
        }

        function updateTelemetry() {
            let active = 0;
            let totalWatts = 0;

            for (const key in state) {
                if (state[key].on) {
                    active++;
                    totalWatts += state[key].watts;
                }
            }

            document.getElementById('active-relays-val').innerText = active;
            document.getElementById('power-val').innerText = totalWatts.toLocaleString();
            
            // Electricity estimate assuming ₹8 per kWh
            const cost = ((totalWatts / 1000) * 8).toFixed(1);
            document.getElementById('cost-estimate').innerText = `~₹${cost}/hr (Est.)`;
        }

        function appendLog(text, color = 'slate') {
            const container = document.getElementById('term-logs');
            const time = new Date().toLocaleTimeString('en-US', { hour12: false });
            const line = document.createElement('div');
            
            let colorClass = 'text-slate-300';
            if (color === 'cyan') colorClass = 'text-cyan-400';
            if (color === 'emerald') colorClass = 'text-emerald-400';
            if (color === 'rose') colorClass = 'text-rose-400';
            if (color === 'amber') colorClass = 'text-amber-400';

            line.className = colorClass;
            line.innerText = `[${time}] ${text}`;
            container.appendChild(line);
            container.scrollTop = container.scrollHeight;
        }

        function clearLogs() {
            document.getElementById('term-logs').innerHTML = `
                <div class="text-slate-500 font-mono">[CONSOLE CLEARED]</div>
            `;
        }

        // Handle clicking anywhere on the appliance card
        function cardClick(key, event) {
            const checkbox = document.getElementById(`toggle-${key}`);
            if (checkbox) {
                checkbox.checked = !checkbox.checked;
                toggleRelay(key, checkbox.checked);
            }
        }

        // Update visual DOM state
        function applyUIState(key, isChecked, logChange = true) {
            state[key].on = isChecked;
            const checkbox = document.getElementById(`toggle-${key}`);
            if (checkbox && checkbox.checked !== isChecked) {
                checkbox.checked = isChecked;
            }

            const card = document.getElementById(`card-${key}`);
            const icon = document.getElementById(`icon-${key}`);
            const status = document.getElementById(`status-${key}`);
            const pin = state[key].pin;

            if (isChecked) {
                card.classList.add('card-active');
                icon.className = 'w-11 h-11 rounded-xl bg-cyan-500/20 text-cyan-400 flex items-center justify-center text-xl transition-colors ring-1 ring-cyan-500/30';
                
                if (key === 'fan') {
                    status.innerText = 'State: RUNNING';
                    document.getElementById('svg-fan').classList.add('fan-spinning');
                } else if (key === 'ac') {
                    status.innerText = 'State: COOLING';
                } else {
                    status.innerText = 'State: ON';
                }
                status.className = 'font-semibold text-cyan-400';

                if (logChange) {
                    appendLog(`WRITE -> /smart_room/relays/${key}: true | GPIO ${pin} LOW (ON)`, 'cyan');
                }
            } else {
                card.classList.remove('card-active');
                icon.className = 'w-11 h-11 rounded-xl bg-dark-900/90 text-slate-500 flex items-center justify-center text-xl transition-colors ring-1 ring-slate-700';
                
                status.innerText = 'State: OFF';
                status.className = 'font-semibold text-slate-400';

                if (key === 'fan') {
                    document.getElementById('svg-fan').classList.remove('fan-spinning');
                }

                if (logChange) {
                    appendLog(`WRITE -> /smart_room/relays/${key}: false | GPIO ${pin} HIGH (OFF)`, 'rose');
                }
            }

            updateTelemetry();
        }

        // Toggle Relay and Write to Live Firebase RTDB
        function toggleRelay(key, isChecked) {
            applyUIState(key, isChecked, true);

            if (db) {
                db.ref(`smart_room/relays/${key}`).set(isChecked).catch((err) => {
                    appendLog(`FIREBASE WRITE ERROR (${key}): ${err.message}`, 'rose');
                });
            }
        }

        // Master All ON / All OFF
        function masterPower(turnOn) {
            const batch = {};
            for (const key in state) {
                applyUIState(key, turnOn, false);
                batch[key] = turnOn;
            }
            if (db) {
                db.ref('smart_room/relays').set(batch);
            }
            appendLog(`MASTER WRITE -> /smart_room/relays: All channels set to ${turnOn ? 'ON' : 'OFF'}`, turnOn ? 'emerald' : 'rose');
        }

        // Scene Presets
        function applyPreset(mode) {
            let presetState = {};
            if (mode === 'night') {
                presetState = { light: false, lamp: false, fan: true, ac: true };
                appendLog(`PRESET -> Night Mode (Fan & AC ON, Lights OFF)`, 'amber');
            } else if (mode === 'study') {
                presetState = { light: true, lamp: true, fan: true, ac: false };
                appendLog(`PRESET -> Study Mode (Light, Desk Lamp & Fan ON)`, 'cyan');
            } else if (mode === 'eco') {
                presetState = { light: false, lamp: true, fan: true, ac: false };
                appendLog(`PRESET -> Eco Mode (Low Power 80W: Fan & Study Lamp ON)`, 'emerald');
            }

            for (const key in presetState) {
                applyUIState(key, presetState[key], false);
            }
            if (db) {
                db.ref('smart_room/relays').set(presetState);
            }
        }

        // Test pushing simulated DHT11 reading to Firebase
        function pushTestSensorData() {
            const simTemp = Number((25.0 + Math.random() * 3.5).toFixed(1));
            const simHum = Math.floor(46 + Math.random() * 16);

            document.getElementById('temp-val').innerText = simTemp.toFixed(1);
            document.getElementById('hum-val').innerText = simHum;

            if (db) {
                db.ref('smart_room/sensors').set({
                    temperature: simTemp,
                    humidity: simHum
                }).then(() => {
                    appendLog(`TEST PUSH -> /smart_room/sensors: ${simTemp}°C, ${simHum}% RH`, 'emerald');
                }).catch((err) => {
                    appendLog(`SENSOR PUSH ERROR: ${err.message}`, 'rose');
                });
            }
        }

        // Init on load
        window.onload = function() {
            updateTelemetry();
            initFirebase();
        };
    </script>
</body>
</html>
