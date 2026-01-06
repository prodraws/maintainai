<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Industrial Maintenance Assistant - Prototyp</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        /* Einheitliche Schriftart Arial für das gesamte Dokument */
        body {
            font-family: Arial, Helvetica, sans-serif;
            background-color: #0f172a;
        }
        
        /* Mono-Klasse auf Arial umgestellt, um die Einheitlichkeit zu wahren */
        .mono {
            font-family: Arial, Helvetica, sans-serif;
            font-weight: 500;
            letter-spacing: -0.01em;
        }

        .custom-scrollbar::-webkit-scrollbar {
            width: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #1e293b;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 10px;
        }
        .status-blink {
            animation: pulse-red 2s infinite;
        }
        @keyframes pulse-red {
            0% { background-color: rgba(220, 38, 38, 0.2); }
            50% { background-color: rgba(220, 38, 38, 0.6); }
            100% { background-color: rgba(220, 38, 38, 0.2); }
        }
        .chat-container {
            scroll-behavior: smooth;
        }
        .loading-dots:after {
            content: '.';
            animation: dots 1.5s steps(5, end) infinite;
        }
        @keyframes dots {
            0%, 20% { color: rgba(0,0,0,0); text-shadow: .5em 0 0 rgba(0,0,0,0), 1em 0 0 rgba(0,0,0,0); }
            40% { color: white; text-shadow: .5em 0 0 rgba(0,0,0,0), 1em 0 0 rgba(0,0,0,0); }
            60% { text-shadow: .5em 0 0 white, 1em 0 0 rgba(0,0,0,0); }
            80%, 100% { text-shadow: .5em 0 0 white, 1em 0 0 white; }
        }
    </style>
</head>
<body class="text-slate-200 overflow-hidden h-screen flex flex-col">

    <!-- Top Navigation Bar -->
    <nav class="bg-slate-800 border-b border-slate-700 px-6 py-3 flex justify-between items-center shrink-0">
        <div class="flex items-center space-x-4">
            <div class="bg-blue-600 p-2 rounded-lg">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                </svg>
            </div>
            <div>
                <h1 class="text-lg font-bold tracking-tight">MAINTAIN-AI <span class="text-blue-500 font-normal">v2.2</span></h1>
                <p class="text-xs text-slate-400" id="nav-station">Station: OP50 AG110 | Werk: 04</p>
            </div>
        </div>
        
        <div class="flex items-center space-x-4">
            <!-- Language Toggle -->
            <button onclick="toggleLanguage()" class="bg-slate-700 hover:bg-slate-600 border border-slate-600 px-3 py-1.5 rounded-lg text-xs font-bold transition flex items-center space-x-2">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5h12M9 3v2m1.048 9.5A18.022 18.022 0 016.412 9m6.088 9h7M11 21l5-10 5 10M12.751 5C11.783 10.77 8.07 15.61 3 18.129" />
                </svg>
                <span id="lang-label">EN</span>
            </button>

            <div id="connection-status" class="flex items-center space-x-2 bg-slate-900 px-3 py-1.5 rounded-full border border-green-500/30">
                <div class="h-2 w-2 rounded-full bg-green-500 animate-pulse"></div>
                <span class="text-[10px] font-medium text-green-500 uppercase tracking-widest" id="status-text">TwinCAT Online</span>
            </div>
            <div class="flex items-center space-x-3 border-l border-slate-700 pl-4">
                <div class="text-right hidden sm:block">
                    <p class="text-xs font-semibold" id="user-name">Matthias</p>
                    <p class="text-[10px] text-slate-400" id="user-role">Schichtleiter</p>
                </div>
                <div class="h-10 w-10 rounded-full bg-slate-700 flex items-center justify-center border border-slate-600 cursor-pointer hover:bg-slate-600 transition">
                    <span class="font-bold text-sm">M</span>
                </div>
            </div>
        </div>
    </nav>

    <!-- Main Content Area -->
    <main class="flex-1 flex flex-col md:flex-row overflow-hidden p-4 gap-4">
        
        <!-- Left Panel: PLC Live Telemetry -->
        <aside class="hidden lg:flex w-72 bg-slate-800/50 rounded-2xl border border-slate-700 flex-col">
            <div class="p-4 border-b border-slate-700 flex justify-between items-center">
                <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest" id="panel-plc-title">TwinCAT Variablen</h2>
                <span class="text-[10px] bg-slate-700 px-2 py-0.5 rounded text-slate-300">Live</span>
            </div>
            <div id="plc-data" class="flex-1 overflow-y-auto p-4 space-y-4 mono text-[11px] custom-scrollbar">
                <section>
                    <h3 class="text-blue-400 mb-2 border-b border-blue-400/20 pb-1" id="section-seq">Schrittkette</h3>
                    <div class="space-y-1 font-bold italic">
                        <div class="flex justify-between"><span>Active_Step:</span> <span class="text-yellow-500" data-var="step">110</span></div>
                        <div class="flex justify-between"><span>Step_Name:</span> <span class="text-yellow-500" data-var="step_name">Press_Kugel</span></div>
                        <div class="flex justify-between"><span>Timer_Step:</span> <span class="text-red-500 font-bold" id="plc-timer">48.2s</span></div>
                    </div>
                </section>
                
                <section>
                    <h3 class="text-blue-400 mb-2 border-b border-blue-400/20 pb-1" id="section-inputs">Eingänge (Digital)</h3>
                    <div class="space-y-1 font-bold">
                        <div class="flex justify-between"><span>I_13S1_GS:</span> <span class="text-green-500 italic" data-var="i13s1">TRUE</span></div>
                        <div class="flex justify-between"><span>I_13S2_AS:</span> <span class="text-red-500 italic font-bold" data-var="i13s2">FALSE</span></div>
                        <div class="flex justify-between"><span>I_14S1_Check:</span> <span class="text-green-500 italic" data-var="i14s1">TRUE</span></div>
                        <div class="flex justify-between"><span>I_Safety_OK:</span> <span class="text-green-500 italic" data-var="safety">TRUE</span></div>
                    </div>
                </section>

                <section>
                    <h3 class="text-blue-400 mb-2 border-b border-blue-400/20 pb-1" id="section-metrics">Messwerte</h3>
                    <div class="space-y-1">
                        <div class="flex justify-between"><span>Force_Peak:</span> <span data-var="force">0.00 kN</span></div>
                        <div class="flex justify-between"><span>Distance_End:</span> <span data-var="dist">12.4 mm</span></div>
                    </div>
                </section>
                
                <div class="bg-red-900/20 border border-red-500/50 p-3 rounded-lg mt-8 status-blink">
                    <p class="text-[10px] text-red-500 font-bold uppercase mb-1" id="error-title">Störungsmeldung</p>
                    <p class="text-red-200" id="current-alarm">ID 4022: Zeitüberschreitung AG110. Fehlende Bedingung: 13S2</p>
                </div>
            </div>
        </aside>

        <!-- Center: AI Chat Assistant -->
        <section class="flex-1 flex flex-col bg-slate-800 rounded-2xl border border-slate-700 shadow-2xl relative overflow-hidden">
            
            <!-- Chat Header -->
            <div class="p-4 border-b border-slate-700 flex items-center justify-between bg-slate-800/80 backdrop-blur-sm sticky top-0 z-10">
                <div class="flex items-center space-x-3">
                    <div class="h-3 w-3 rounded-full bg-blue-500 shadow-[0_0_10px_rgba(59,130,246,0.5)]"></div>
                    <span class="font-bold" id="ai-assistant-name">KI-Assistent</span>
                </div>
                <div class="flex items-center space-x-2">
                    <button onclick="simulateImageUpload()" class="text-[10px] border border-slate-600 px-3 py-1 rounded hover:bg-slate-700 transition uppercase" id="btn-photo">
                        Foto Analyse
                    </button>
                    <button onclick="toggleAdmin()" id="admin-btn" class="text-[10px] border border-slate-600 px-3 py-1 rounded hover:bg-slate-700 transition uppercase tracking-wider">
                        Ingenieur-Modus
                    </button>
                </div>
            </div>

            <!-- Messages Container -->
            <div id="chat-box" class="flex-1 overflow-y-auto p-6 space-y-6 custom-scrollbar chat-container">
                <!-- AI Greeting -->
                <div class="flex flex-col items-start max-w-[90%] sm:max-w-[85%]">
                    <div class="bg-slate-700 text-slate-100 p-4 rounded-2xl rounded-tl-none border border-slate-600 shadow-sm">
                        <p class="text-sm leading-relaxed" id="ai-greeting">
                            System bereit. Ich analysiere die aktuellen Telemetriedaten...
                        </p>
                    </div>
                </div>
            </div>

            <!-- Input / Actions Area -->
            <div class="p-4 sm:p-6 border-t border-slate-700 bg-slate-800/50">
                <div id="suggested-actions" class="flex flex-wrap gap-2 mb-4 font-bold">
                    <button onclick="handleAskI18n('reason')" class="text-[10px] sm:text-xs bg-slate-700 border border-slate-600 px-3 py-1.5 rounded-full hover:bg-blue-600 hover:border-blue-500 transition" id="action-cause">🔍 Ursache analysieren</button>
                    <button onclick="handleAskI18n('locate')" class="text-[10px] sm:text-xs bg-slate-700 border border-slate-600 px-3 py-1.5 rounded-full hover:bg-blue-600 hover:border-blue-500 transition" id="action-sensor">📍 Sensor lokalisieren</button>
                    <button onclick="handleAskI18n('inventory')" class="text-[10px] sm:text-xs bg-slate-700 border border-slate-600 px-3 py-1.5 rounded-full hover:bg-blue-600 hover:border-blue-500 transition" id="action-stock">📦 Lager prüfen</button>
                </div>
                <div class="relative">
                    <input type="text" id="chat-input" placeholder="Frage die KI nach Plänen oder Hilfe..." 
                           class="w-full bg-slate-900 border border-slate-700 rounded-xl px-5 py-3.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500/50 focus:border-blue-500 transition shadow-inner">
                    <button onclick="submitChat()" class="absolute right-3 top-2.5 text-slate-500 hover:text-blue-500 p-1.5 bg-slate-800 rounded-lg transition">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3" />
                        </svg>
                    </button>
                </div>
            </div>
        </section>

        <!-- Right Panel: Contextual Visuals -->
        <aside class="w-full md:w-80 flex flex-col gap-4">
            
            <!-- Dynamic Document Viewer -->
            <div class="flex-1 bg-slate-800 rounded-2xl border border-slate-700 flex flex-col overflow-hidden shadow-lg min-h-[300px]">
                <div class="p-4 border-b border-slate-700 bg-slate-800/80 flex justify-between items-center">
                    <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest" id="monitor-title">Kontext-Monitor</h2>
                    <span id="doc-type" class="text-[9px] bg-slate-700 text-slate-400 px-1.5 py-0.5 rounded border border-slate-600 uppercase">Idle</span>
                </div>
                <div id="monitor-content" class="flex-1 flex items-center justify-center p-4 bg-slate-900 overflow-hidden relative">
                    <!-- Default State -->
                    <div id="empty-state" class="text-center space-y-3 opacity-30">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 mx-auto" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
                        </svg>
                        <p class="text-xs" id="monitor-wait">Warte auf KI-Kontext...</p>
                    </div>

                    <!-- CAD View -->
                    <div id="cad-view" class="hidden w-full h-full flex flex-col">
                        <div class="flex-1 bg-slate-800 rounded-lg flex flex-col items-center justify-center relative border border-blue-500/30">
                            <div class="absolute inset-0 opacity-10 pointer-events-none" style="background-image: linear-gradient(#3b82f6 1px, transparent 1px), linear-gradient(90deg, #3b82f6 1px, transparent 1px); background-size: 20px 20px;"></div>
                            <p class="text-[10px] text-blue-400 font-bold mb-4 uppercase tracking-tighter" id="cad-label">Schnittmodell AG110 - Zylinder Z2</p>
                            <svg width="120" height="180" viewBox="0 0 100 150" class="drop-shadow-xl">
                                <rect x="30" y="20" width="40" height="100" fill="none" stroke="#475569" stroke-width="2" rx="2" />
                                <rect x="45" y="0" width="10" height="120" fill="#94a3b8" rx="2" class="animate-pulse" />
                                <circle cx="50" cy="130" r="10" fill="#334155" stroke="#475569" />
                                <circle cx="75" cy="110" r="6" fill="#ef4444" class="status-blink" />
                                <text x="85" y="115" fill="#ef4444" font-size="8" font-weight="bold">13S2</text>
                            </svg>
                        </div>
                        <p class="text-[10px] mt-2 text-slate-500 italic text-center">station_op50_v3.step</p>
                    </div>

                    <!-- Inventory View -->
                    <div id="inv-view" class="hidden w-full h-full flex flex-col p-2 space-y-4">
                        <div class="bg-blue-600 p-3 rounded-lg flex justify-between items-center shadow-lg">
                            <div class="text-xs">
                                <p class="font-bold">Balluff BMF 235</p>
                                <p class="text-[10px] opacity-80 uppercase">Ref: 7-256885-5</p>
                            </div>
                            <div class="text-right">
                                <p class="text-lg font-bold">3x</p>
                                <p class="text-[8px] uppercase" id="inv-stock-label">Bestand</p>
                            </div>
                        </div>
                        <div class="flex-1 bg-slate-800 rounded border border-slate-700 p-3 flex flex-col">
                            <div class="grid grid-cols-4 gap-2 flex-1 items-center font-bold italic">
                                <div class="h-8 bg-slate-700 rounded flex items-center justify-center">A1</div><div class="h-8 bg-slate-700 rounded"></div><div class="h-8 bg-slate-700 rounded"></div><div class="h-8 bg-slate-700 rounded"></div>
                                <div class="h-8 bg-slate-700 rounded"></div><div class="h-8 bg-red-500 rounded animate-pulse shadow-[0_0_10px_rgba(239,68,68,0.5)]"></div><div class="h-8 bg-slate-700 rounded"></div><div class="h-8 bg-slate-700 rounded"></div>
                            </div>
                        </div>
                    </div>

                    <!-- Chart View -->
                    <div id="chart-view" class="hidden w-full h-full flex flex-col p-2">
                        <div class="flex-1 bg-slate-800/50 rounded-lg p-4 flex flex-col">
                            <canvas id="kpiChart"></canvas>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Knowledge Repository (Admin Feed) -->
            <div id="knowledge-card" class="h-48 bg-slate-800 rounded-2xl border border-slate-700 flex flex-col p-4 shadow-lg transition-all duration-300">
                <div class="flex justify-between items-center mb-3 shrink-0">
                    <h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest" id="kb-title">Wissensbasis</h2>
                </div>
                <div class="flex-1 overflow-y-auto space-y-2 text-[10px] custom-scrollbar pr-1">
                    <div class="p-2.5 bg-slate-900/50 rounded-lg border-l-2 border-blue-500">
                        <p class="text-blue-300 font-bold mb-1" id="kb-entry-title">Ingenieur Notiz (05.12.23)</p>
                        <p class="text-slate-400 italic" id="kb-entry-text">"An Station OP50 lockert sich die Madenschraube an 13S2 durch Vibrationen des Hubwerks."</p>
                    </div>
                </div>
                <!-- Admin input -->
                <div id="admin-input-box" class="hidden mt-3 pt-3 border-t border-slate-700 flex flex-col gap-2">
                    <textarea id="admin-note" placeholder="Neues Expertenwissen hinzufügen..." class="w-full bg-slate-900 border border-slate-700 rounded p-2 text-[10px] text-white focus:outline-none focus:ring-1 focus:ring-blue-500 min-h-[50px] resize-none"></textarea>
                    <button onclick="saveNote()" class="w-full bg-blue-600 hover:bg-blue-500 py-1.5 rounded text-[9px] font-bold transition" id="btn-save">SPEICHERN</button>
                </div>
            </div>
        </aside>
    </main>

    <!-- Footer Stats Bar -->
    <footer class="bg-slate-900 border-t border-slate-800 px-6 py-2.5 flex justify-between items-center shrink-0">
        <div class="flex flex-wrap space-x-4 sm:space-x-8 text-[9px] sm:text-[10px] font-bold tracking-wide">
            <div class="flex items-center space-x-2">
                <span class="text-slate-500 uppercase" id="foot-shift">Schicht:</span>
                <span class="text-slate-200 uppercase">Früh (06:00-14:00)</span>
            </div>
            <!-- Clickable KPIs -->
            <div onclick="showKpiChart('cycle')" class="flex items-center space-x-2 border-l border-slate-800 pl-4 sm:pl-8 cursor-pointer hover:bg-slate-800 px-2 py-1 rounded transition group">
                <span class="text-slate-500 uppercase group-hover:text-blue-400" id="foot-cycle">Taktzeit:</span>
                <span class="text-blue-400 mono">14.8s</span>
            </div>
            <div onclick="showKpiChart('avail')" class="flex items-center space-x-2 border-l border-slate-800 pl-4 sm:pl-8 cursor-pointer hover:bg-slate-800 px-2 py-1 rounded transition group">
                <span class="text-slate-500 uppercase group-hover:text-green-400" id="foot-avail">Verfügbarkeit:</span>
                <span class="text-green-500">98.2%</span>
            </div>
            <div onclick="showKpiChart('qual')" class="flex items-center space-x-2 border-l border-slate-800 pl-4 sm:pl-8 cursor-pointer hover:bg-slate-800 px-2 py-1 rounded transition group">
                <span class="text-slate-500 uppercase group-hover:text-blue-500" id="foot-qual">Qualität:</span>
                <span class="text-blue-500">99.1%</span>
            </div>
            <div onclick="showKpiChart('oee')" class="flex items-center space-x-2 border-l border-slate-800 pl-4 sm:pl-8 cursor-pointer hover:bg-slate-800 px-2 py-1 rounded transition group">
                <span class="text-slate-500 uppercase group-hover:text-yellow-500" id="foot-oee">OEE:</span>
                <span class="text-yellow-500 font-bold">84.2%</span>
            </div>
        </div>
        <div class="text-[10px] text-slate-500 hidden md:block italic">
            System: <span id="clock" class="mono text-slate-300">10:42:15</span>
        </div>
    </footer>

    <script>
        const apiKey = ""; // Provided by environment
        let currentLang = 'de';
        let kpiChartInstance = null;

        // Chart.js Default Font Update
        Chart.defaults.font.family = 'Arial, Helvetica, sans-serif';

        const i18n = {
            de: {
                station: "Station: OP50 AG110 | Werk: 04",
                online: "TwinCAT Online",
                role: "Schichtleiter",
                plcTitle: "TwinCAT Variablen",
                seq: "Schrittkette",
                inputs: "Eingänge (Digital)",
                metrics: "Messwerte",
                error: "Störungsmeldung",
                photo: "Foto Analyse",
                engineerMode: "Ingenieur-Modus",
                userMode: "Nutzer-Modus",
                aiName: "KI-Assistent",
                greeting: "System bereit. Ich analysiere die aktuellen Telemetriedaten...",
                cause: "🔍 Ursache analysieren",
                locate: "📍 Sensor lokalisieren",
                stock: "📦 Lager prüfen",
                monitor: "Kontext-Monitor",
                wait: "Warte auf KI-Kontext...",
                cad: "Schnittmodell AG110 - Zylinder Z2",
                invStock: "Bestand",
                kb: "Wissensbasis",
                kbNote: "Ingenieur Notiz (05.12.23)",
                kbText: "\"An Station OP50 lockert sich die Madenschraube an 13S2 durch Vibrationen des Hubwerks.\"",
                save: "SPEICHERN",
                shift: "Schicht:",
                cycle: "Taktzeit:",
                avail: "Verfügbarkeit:",
                qual: "Qualität:",
                oee: "OEE:",
                loading: "Analysiere Daten",
                loadingImg: "KI analysiert Bildmaterial",
                aiRole: "Du bist ein hochqualifizierter KI-Wartungsassistent für die industrielle Produktion. Aktueller Kontext: Station OP50 AG110, Fehler ID 4022 (Timeout 13S2). Antworte in Deutsch.",
                actions: {
                    reason: "Was ist die Ursache der Störung?",
                    locate: "Wo ist der Sensor 13S2?",
                    inventory: "Lagerbestand prüfen"
                },
                chartLabels: {
                    cycle: "Taktzeit (Sekunden)",
                    avail: "Verfügbarkeit (%)",
                    qual: "Qualitätsrate (%)",
                    oee: "OEE (%)",
                    xAxis: "Letzte 10 Zyklen"
                }
            },
            en: {
                station: "Station: OP50 AG110 | Plant: 04",
                online: "TwinCAT Online",
                role: "Shift Supervisor",
                plcTitle: "TwinCAT Variables",
                seq: "Sequence",
                inputs: "Inputs (Digital)",
                metrics: "Measurements",
                error: "Fault Message",
                photo: "Photo Analysis",
                engineerMode: "Engineer Mode",
                userMode: "User Mode",
                aiName: "AI Assistant",
                greeting: "System ready. Analyzing current telemetry data...",
                cause: "🔍 Analyze Cause",
                locate: "📍 Locate Sensor",
                stock: "📦 Check Stock",
                monitor: "Context Monitor",
                wait: "Waiting for AI context...",
                cad: "Section Model AG110 - Section Z2",
                invStock: "Stock",
                kb: "Knowledge Base",
                kbNote: "Engineer Note (Dec 05, 2023)",
                kbText: "\"At station OP50, the set screw on 13S2 often loosens due to hoist vibrations.\"",
                save: "SAVE",
                shift: "Shift:",
                cycle: "Cycle Time:",
                avail: "Availability:",
                qual: "Quality:",
                oee: "OEE:",
                loading: "Analyzing data",
                loadingImg: "AI analyzing visual data",
                aiRole: "You are a highly qualified AI maintenance assistant for industrial production. Current context: Station OP50 AG110, Error ID 4022 (Timeout 13S2). Respond in English.",
                actions: {
                    reason: "What is the cause of the fault?",
                    locate: "Where is sensor 13S2?",
                    inventory: "Check stock levels"
                },
                chartLabels: {
                    cycle: "Cycle Time (Seconds)",
                    avail: "Availability (%)",
                    qual: "Quality Rate (%)",
                    oee: "OEE (%)",
                    xAxis: "Last 10 Cycles"
                }
            }
        };

        const chatBox = document.getElementById('chat-box');
        const chatInput = document.getElementById('chat-input');
        const docType = document.getElementById('doc-type');
        
        const views = {
            empty: document.getElementById('empty-state'),
            cad: document.getElementById('cad-view'),
            inv: document.getElementById('inv-view'),
            chart: document.getElementById('chart-view')
        };

        function toggleLanguage() {
            currentLang = currentLang === 'de' ? 'en' : 'de';
            updateUI();
        }

        function updateUI() {
            const t = i18n[currentLang];
            document.getElementById('lang-label').innerText = currentLang === 'de' ? 'EN' : 'DE';
            document.getElementById('nav-station').innerText = t.station;
            document.getElementById('status-text').innerText = t.online;
            document.getElementById('user-role').innerText = t.role;
            document.getElementById('panel-plc-title').innerText = t.plcTitle;
            document.getElementById('section-seq').innerText = t.seq;
            document.getElementById('section-inputs').innerText = t.inputs;
            document.getElementById('section-metrics').innerText = t.metrics;
            document.getElementById('error-title').innerText = t.error;
            document.getElementById('btn-photo').innerText = t.photo;
            document.getElementById('ai-assistant-name').innerText = t.aiName;
            document.getElementById('action-cause').innerText = t.cause;
            document.getElementById('action-sensor').innerText = t.locate;
            document.getElementById('action-stock').innerText = t.stock;
            document.getElementById('monitor-title').innerText = t.monitor;
            document.getElementById('monitor-wait').innerText = t.wait;
            document.getElementById('cad-label').innerText = t.cad;
            document.getElementById('inv-stock-label').innerText = t.invStock;
            document.getElementById('kb-title').innerText = t.kb;
            document.getElementById('kb-entry-title').innerText = t.kbNote;
            document.getElementById('kb-entry-text').innerText = t.kbText;
            document.getElementById('btn-save').innerText = t.save;
            document.getElementById('foot-shift').innerText = t.shift;
            document.getElementById('foot-cycle').innerText = t.cycle;
            document.getElementById('foot-avail').innerText = t.avail;
            document.getElementById('foot-qual').innerText = t.qual;
            document.getElementById('foot-oee').innerText = t.oee;
            
            const adminBtn = document.getElementById('admin-btn');
            const isEngineer = document.getElementById('admin-input-box').classList.contains('hidden');
            adminBtn.innerText = isEngineer ? t.engineerMode : t.userMode;
        }

        // --- Chart Logic ---

        function showKpiChart(type) {
            Object.values(views).forEach(v => v.classList.add('hidden'));
            views.chart.classList.remove('hidden');
            
            const t = i18n[currentLang];
            docType.innerText = "LIVE CHART";
            
            const ctx = document.getElementById('kpiChart').getContext('2d');
            
            // Cleanup existing chart
            if (kpiChartInstance) {
                kpiChartInstance.destroy();
            }

            // Mock Data Generation
            const labels = Array.from({length: 10}, (_, i) => `T-${9-i}`);
            let data = [];
            let color = '#3b82f6';
            let label = '';

            switch(type) {
                case 'cycle':
                    data = [14.2, 14.5, 14.8, 15.1, 14.7, 14.8, 14.6, 15.0, 14.8, 14.8];
                    label = t.chartLabels.cycle;
                    color = '#60a5fa';
                    break;
                case 'avail':
                    data = [99.0, 98.5, 98.2, 98.2, 98.2, 98.2, 98.2, 98.2, 98.2, 98.2];
                    label = t.chartLabels.avail;
                    color = '#22c55e';
                    break;
                case 'qual':
                    data = [99.5, 99.4, 99.1, 99.1, 99.1, 99.1, 99.1, 99.1, 99.1, 99.1];
                    label = t.chartLabels.qual;
                    color = '#3b82f6';
                    break;
                case 'oee':
                    data = [88.2, 86.5, 84.2, 84.2, 84.2, 84.2, 84.2, 84.2, 84.2, 84.2];
                    label = t.chartLabels.oee;
                    color = '#eab308';
                    break;
            }

            kpiChartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: labels,
                    datasets: [{
                        label: label,
                        data: data,
                        borderColor: color,
                        backgroundColor: color + '22',
                        fill: true,
                        tension: 0.3,
                        pointBackgroundColor: color,
                        borderWidth: 2
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            display: true,
                            labels: { 
                                color: '#94a3b8', 
                                font: { size: 10, family: 'Arial' } 
                            }
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: false,
                            grid: { color: '#334155' },
                            ticks: { 
                                color: '#64748b', 
                                font: { size: 9, family: 'Arial' } 
                            }
                        },
                        x: {
                            grid: { display: false },
                            ticks: { 
                                color: '#64748b', 
                                font: { size: 9, family: 'Arial' } 
                            }
                        }
                    }
                }
            });
        }

        // --- Gemini API Utilities ---

        async function callGemini(prompt, isImage = false, base64Data = null) {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
            const t = i18n[currentLang];

            const contents = isImage 
                ? [{ role: "user", parts: [{ text: prompt }, { inlineData: { mimeType: "image/png", data: base64Data } }] }]
                : [{ parts: [{ text: prompt }] }];

            const payload = {
                contents: contents,
                systemInstruction: { parts: [{ text: t.aiRole }] }
            };

            for (let i = 0; i < 5; i++) {
                try {
                    const response = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!response.ok) throw new Error('API request failed');
                    const data = await response.json();
                    return data.candidates?.[0]?.content?.parts?.[0]?.text || "Error generating response.";
                } catch (err) {
                    const delay = Math.pow(2, i) * 1000;
                    await new Promise(resolve => setTimeout(resolve, delay));
                }
            }
            return currentLang === 'de' ? "Verbindung fehlgeschlagen." : "Connection failed.";
        }

        // --- UI Logic ---

        chatInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') submitChat();
        });

        function toggleAdmin() {
            const adminBtn = document.getElementById('admin-btn');
            const knowledgeCard = document.getElementById('knowledge-card');
            const adminInputBox = document.getElementById('admin-input-box');
            const isAdmin = !adminInputBox.classList.contains('hidden');
            const t = i18n[currentLang];
            
            if (!isAdmin) {
                adminInputBox.classList.remove('hidden');
                adminBtn.innerHTML = t.userMode;
                knowledgeCard.classList.replace('h-48', 'h-72');
            } else {
                adminInputBox.classList.add('hidden');
                adminBtn.innerHTML = t.engineerMode;
                knowledgeCard.classList.replace('h-72', 'h-48');
            }
        }

        async function submitChat() {
            const val = chatInput.value.trim();
            if (val) {
                handleAsk(val);
                chatInput.value = '';
            }
        }

        function handleAskI18n(key) {
            const text = i18n[currentLang].actions[key];
            handleAsk(text);
        }

        async function handleAsk(text) {
            const t = i18n[currentLang];
            addMessage(text, true);

            const loadingId = 'loading-' + Date.now();
            addMessage(`<span class="loading-dots">${t.loading}</span>`, false, loadingId);

            const plcState = Array.from(document.querySelectorAll('[data-var]'))
                .map(el => `${el.getAttribute('data-var')}: ${el.innerText}`)
                .join(', ');
            
            const prompt = `User asks: "${text}". Current PLC: ${plcState}. Alarm: ${document.getElementById('current-alarm').innerText}`;

            const response = await callGemini(prompt);
            
            const msgEl = document.getElementById(loadingId);
            msgEl.querySelector('p').innerHTML = formatAIResponse(response);
            
            updateVisuals(text, response);
            chatBox.scrollTop = chatBox.scrollHeight;
        }

        function addMessage(text, isUser, id = null) {
            const msg = document.createElement('div');
            msg.id = id;
            msg.className = isUser ? 'flex flex-col items-end max-w-[90%] self-end' : 'flex flex-col items-start max-w-[90%]';
            msg.innerHTML = `
                <div class="${isUser ? 'bg-blue-600 text-white' : 'bg-slate-700 text-slate-100'} p-4 rounded-2xl ${isUser ? 'rounded-tr-none' : 'rounded-tl-none'} border border-slate-600 shadow-sm">
                    <p class="text-sm leading-relaxed">${text}</p>
                </div>
                <span class="text-[10px] text-slate-500 mt-2 ${isUser ? 'mr-1' : 'ml-1'}">${isUser ? (currentLang === 'de' ? 'Matthias' : 'Matthew') : i18n[currentLang].aiName}</span>
            `;
            chatBox.appendChild(msg);
            chatBox.scrollTop = chatBox.scrollHeight;
            return msg;
        }

        function formatAIResponse(text) {
            return text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')
                       .replace(/\n/g, '<br>');
        }

        function updateVisuals(query, response) {
            Object.values(views).forEach(v => v.classList.add('hidden'));
            const q = query.toLowerCase();
            const r = response.toLowerCase();

            if (q.includes('wo') || q.includes('sensor') || q.includes('locate') || r.includes('cad')) {
                views.cad.classList.remove('hidden');
                docType.innerText = "CAD-MODELL";
            } else if (q.includes('lager') || q.includes('stock') || r.includes('inventory')) {
                views.inv.classList.remove('hidden');
                docType.innerText = "SAP-INVENTUR";
            } else {
                views.empty.classList.remove('hidden');
                docType.innerText = "Idle";
            }
        }

        async function simulateImageUpload() {
            const t = i18n[currentLang];
            const msgText = currentLang === 'de' ? "Foto von Sensor 13S2 hochgeladen." : "Photo of sensor 13S2 uploaded.";
            addMessage(msgText, true);
            
            const loadingId = 'loading-img-' + Date.now();
            addMessage(`<span class="loading-dots">${t.loadingImg}</span>`, false, loadingId);

            const base64Data = "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mP8/x8AAwMCAO+ip1sAAAAASUVORK5CYII=";
            const prompt = "Analyze image. Check for damage or dirt on 13S2.";
            
            const analysis = await callGemini(prompt, true, base64Data);
            document.getElementById(loadingId).querySelector('p').innerHTML = formatAIResponse(analysis);
        }

        function saveNote() {
            const noteText = document.getElementById('admin-note').value;
            if (!noteText) return;
            const container = document.querySelector('#knowledge-card .space-y-2');
            const newNote = document.createElement('div');
            newNote.className = 'p-2.5 bg-slate-900/50 rounded-lg border-l-2 border-green-500';
            const label = currentLang === 'de' ? 'Neu (Schichtnotiz)' : 'New (Shift Note)';
            newNote.innerHTML = `<p class="text-green-300 font-bold mb-1">${label}</p><p class="text-slate-400 italic">"${noteText}"</p>`;
            container.prepend(newNote);
            document.getElementById('admin-note').value = '';
        }

        setInterval(() => {
            const now = new Date();
            document.getElementById('clock').innerText = now.toLocaleTimeString(currentLang === 'de' ? 'de-DE' : 'en-US');
            const timer = document.getElementById('plc-timer');
            let current = parseFloat(timer.innerText);
            timer.innerText = (current + 0.1).toFixed(1) + 's';
        }, 1000);

        // Init UI
        updateUI();
    </script>
</body>
</html>
