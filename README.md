# imeche-builder
<!DOCTYPE html>
<html lang="zh-HK">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IMechE BSE 智能資源寫作助手</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #0b1120;
            color: #f1f5f9;
        }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #0f172a; }
        ::-webkit-scrollbar-thumb { background: #334155; border-radius: 3px; }
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-4px); }
        }
        .cute-float { animation: floatSlow 2.6s ease-in-out infinite; }
    </style>
</head>
<body class="min-h-screen flex flex-col bg-slate-950 text-slate-100">

    <!-- 遊戲化頂部導覽列 + RPG 工程師等級條 -->
    <header class="bg-slate-900/95 backdrop-blur border-b border-slate-800 px-4 py-3 sticky top-0 z-30 shadow-md">
        <div class="max-w-4xl mx-auto flex flex-col gap-2.5">
            <div class="flex flex-wrap items-center justify-between gap-3">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-amber-400 to-orange-500 flex items-center justify-center text-xl shadow-inner cute-float">
                        👷
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <h1 class="font-extrabold text-sm sm:text-base text-white tracking-tight">IMechE 3D 起樓寫作大冒險</h1>
                            <span id="player-rank-badge" class="text-[10px] font-bold bg-amber-500/20 text-amber-300 border border-amber-500/40 px-2 py-0.5 rounded-full">LV.1 荒地學徒</span>
                        </div>
                        <p class="text-[11px] text-slate-400">儲經驗派發 3D 工程資源，落筆起出你嘅 Minecraft 商廈！</p>
                    </div>
                </div>

                <!-- 兩階段核心切換掣 -->
                <div class="flex bg-slate-950 p-1 rounded-xl border border-slate-800">
                    <button onclick="switchPhase(1)" id="phase-btn-1" class="px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition bg-sky-600 text-white shadow">
                        1. 輸入工作經驗
                    </button>
                    <button onclick="switchPhase(2)" id="phase-btn-2" class="px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition text-slate-400 hover:text-white">
                        2. 正式寫文
                    </button>
                </div>
            </div>

            <!-- RPG 經驗值 EXP 進度條 -->
            <div class="flex items-center gap-2.5 bg-slate-950/90 px-3 py-1.5 rounded-xl border border-slate-800/80">
                <span class="text-[11px] font-extrabold text-amber-400 shrink-0">⭐ EXP</span>
                <div class="flex-1 h-2.5 bg-slate-800 rounded-full overflow-hidden p-0.5">
                    <div id="exp-bar-fill" class="h-full bg-gradient-to-r from-amber-400 via-emerald-400 to-sky-400 rounded-full transition-all duration-500" style="width: 5%"></div>
                </div>
                <span id="exp-text" class="text-[11px] font-bold text-slate-300 shrink-0">0 EXP</span>
            </div>
        </div>
    </header>

    <!-- 主內容區 (由上至下：Input 最高 -> 資源庫 -> Record & 3D Result 最低) -->
    <main class="flex-1 max-w-4xl w-full mx-auto p-4 flex flex-col gap-6">

        <!-- ======================================================= -->
        <!-- 1. 階段一：最頂部 INPUT 區 (加號按鈕 + 3 欄簡易輸入)      -->
        <!-- ======================================================= -->
        <section id="phase-1-view" class="flex flex-col gap-5">
            <!-- 頂部卡片：清晰 ➕ 新增按鈕 + 輸入表單 -->
            <div class="bg-slate-900 border-2 border-sky-500/40 rounded-3xl p-4 sm:p-6 shadow-xl">
                <div class="flex items-center justify-between gap-3 mb-4">
                    <div class="flex items-center gap-2.5">
                        <button onclick="toggleInputForm()" id="add-plus-btn" title="展開/收起輸入表單" class="w-10 h-10 rounded-2xl bg-gradient-to-br from-sky-400 to-blue-600 hover:from-sky-300 hover:to-blue-500 text-white font-black text-2xl flex items-center justify-center shadow-lg shadow-sky-500/30 active:scale-95 transition">
                            +
                        </button>
                        <div>
                            <h2 class="text-base sm:text-lg font-extrabold text-white">新增工作經驗 Point（自動歸類 ABCDE）</h2>
                            <p class="text-xs text-slate-400">填好下面 3 格並按「➕ 確認加入」，系統會自動派發對應工程資源！</p>
                        </div>
                    </div>
                    <button onclick="toggleInputForm()" id="toggle-form-text" class="text-xs bg-slate-800 hover:bg-slate-700 text-sky-300 px-3 py-1.5 rounded-xl border border-slate-700 font-semibold">
                        收起表單 ▲
                    </button>
                </div>

                <!-- 3 欄簡易輸入表單 -->
                <div id="input-form-body" class="grid grid-cols-1 gap-3.5">
                    <div>
                        <label class="block text-xs font-bold text-slate-300 mb-1">1️⃣ 做過咩工作經驗 / 工程項目？</label>
                        <input type="text" id="inp-exp" placeholder="例如：商業大廈 Chiller Plant 節能控制邏輯優化 / FSD 消防驗收" class="w-full bg-slate-950 border border-slate-700 focus:border-sky-500 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none">
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                        <div>
                            <label class="block text-xs font-bold text-slate-300 mb-1">2️⃣ 同咩人合作？</label>
                            <input type="text" id="inp-collab" placeholder="例如：機電判頭、Architect、FSD 消防處、Client" class="w-full bg-slate-950 border border-slate-700 focus:border-sky-500 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-300 mb-1">3️⃣ 你最重點負責什麼？</label>
                            <input type="text" id="inp-role" placeholder="例如：計算冷負荷、解決現場喉管撞位、主持安全會議" class="w-full bg-slate-950 border border-slate-700 focus:border-sky-500 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none">
                        </div>
                    </div>

                    <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
                        <span id="auto-classify-hint" class="text-xs text-amber-300/90 font-medium">💡 系統會自動分析內容並歸類入 Comp A – E</span>
                        <button onclick="addExperiencePoint()" class="w-full sm:w-auto bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-400 hover:to-teal-500 text-white font-extrabold text-sm px-6 py-3 rounded-2xl shadow-lg shadow-emerald-500/25 flex items-center justify-center gap-2 active:scale-95 transition">
                            <span class="text-lg leading-none">➕</span>
                            <span>加入工作經驗並獲得工程資源</span>
                        </button>
                    </div>
                </div>
            </div>

            <!-- 中間：五大 Competence 工程資源庫 -->
            <div class="bg-slate-900/80 border border-slate-800 rounded-3xl p-4 sm:p-5">
                <div class="flex items-center justify-between mb-3">
                    <h3 class="text-sm font-extrabold text-slate-200">🧰 已獲得工程資源庫（Competence A – E）</h3>
                    <button onclick="switchPhase(2)" class="text-xs bg-sky-600/20 hover:bg-sky-600/30 text-sky-300 border border-sky-500/40 px-3 py-1.5 rounded-xl font-bold">
                        去第二步寫文起樓 →
                    </button>
                </div>
                <div id="resources-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
                    <!-- JS 動態渲染 5 大資源卡 -->
                </div>
            </div>
        </section>

        <!-- ======================================================= -->
        <!-- 2. 階段二：正式寫文區 (對照已儲資源落筆寫報告)            -->
        <!-- ======================================================= -->
        <section id="phase-2-view" class="hidden flex-col gap-4">
            <div class="bg-slate-900 border border-slate-800 rounded-3xl p-4 sm:p-5 shadow-xl">
                <!-- A-E 分頁掣 -->
                <div class="flex flex-wrap gap-1.5 mb-4">
                    <button onclick="switchCompTab('A')" id="comp-tab-A" class="comp-tab px-3 py-2 rounded-xl text-xs font-bold bg-sky-600 text-white">📐 Comp A (<span id="tab-words-A">0</span>)</button>
                    <button onclick="switchCompTab('B')" id="comp-tab-B" class="comp-tab px-3 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-400">⚙️ Comp B (<span id="tab-words-B">0</span>)</button>
                    <button onclick="switchCompTab('C')" id="comp-tab-C" class="comp-tab px-3 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-400">👷 Comp C (<span id="tab-words-C">0</span>)</button>
                    <button onclick="switchCompTab('D')" id="comp-tab-D" class="comp-tab px-3 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-400">🤝 Comp D (<span id="tab-words-D">0</span>)</button>
                    <button onclick="switchCompTab('E')" id="comp-tab-E" class="comp-tab px-3 py-2 rounded-xl text-xs font-bold bg-slate-800 text-slate-400">🛡️ Comp E (<span id="tab-words-E">0</span>)</button>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
                    <!-- 左側：對應工作經驗提示卡 -->
                    <div class="bg-slate-950 border border-slate-800 rounded-2xl p-3.5 flex flex-col gap-2.5">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-extrabold text-amber-400" id="writer-comp-title">📐 Comp A: Engineering Knowledge</span>
                            <button onclick="switchPhase(1)" class="text-[11px] bg-slate-800 hover:bg-slate-700 text-sky-300 px-2 py-1 rounded-lg">➕ 加經驗</button>
                        </div>
                        <p class="text-[11px] text-slate-400">點擊項目可標記「已寫入報告 ✓」：</p>
                        <div id="writer-checklist" class="space-y-2 max-h-64 overflow-y-auto pr-1">
                            <!-- JS 動態列出該 Comp 經驗 -->
                        </div>
                    </div>

                    <!-- 右側：純淨寫作框 -->
                    <div class="lg:col-span-2 flex flex-col gap-2">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-bold text-slate-300">✍️ 撰寫 IMechE 報告內容（每寫夠字數，底部 3D 大廈就會自動起高！）</span>
                            <span class="text-xs font-extrabold text-emerald-400">本節字數：<span id="current-sec-words">0</span></span>
                        </div>
                        <textarea id="editor-textarea" oninput="onEditorInput()" rows="10" placeholder="喺度寫低你點樣應用工程知識、解決技術難題、協調團隊... 寫得越多，下面棟 3D 商廈越快完工交樓！" class="w-full bg-slate-950 border border-slate-700 focus:border-emerald-500 rounded-2xl p-4 text-sm text-slate-100 leading-relaxed focus:outline-none"></textarea>
                        <div class="flex justify-end gap-2">
                            <button onclick="copyCurrentSection()" class="text-xs bg-slate-800 hover:bg-slate-700 text-slate-200 px-3 py-1.5 rounded-xl border border-slate-700">📋 複製本節文字</button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ======================================================= -->
        <!-- 3. 最底部：個人 RECORD 與 3D MINECRAFT RESULT 總覽       -->
        <!-- ======================================================= -->
        <section class="border-t border-slate-800 pt-5 flex flex-col gap-5">
            <div class="flex items-center justify-between">
                <h3 class="text-sm font-extrabold text-slate-200 tracking-wide">🎮 個人 Record 與 3D 方塊地盤 Result</h3>
                <div class="flex items-center gap-2">
                    <button onclick="openSettingsModal()" class="text-xs bg-slate-800 hover:bg-slate-700 text-slate-300 px-2.5 py-1.5 rounded-lg border border-slate-700">⚙️ 目標字數</button>
                    <button onclick="exportReport()" class="text-xs bg-slate-800 hover:bg-slate-700 text-emerald-400 px-2.5 py-1.5 rounded-lg border border-slate-700 font-medium">📥 匯出報告</button>
                </div>
            </div>

            <!-- 個人 Record：已輸入的工作經驗明細表 -->
            <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4 sm:p-5">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                    <span class="text-xs sm:text-sm font-bold text-slate-200">🗂️ 個人工作經驗 Record (<span id="record-total-count">0</span> 項)</span>
                    <!-- 篩選按鈕 -->
                    <div class="flex flex-wrap gap-1">
                        <button onclick="filterRecords('ALL')" id="rec-filter-ALL" class="rec-filter px-2 py-1 rounded text-[11px] bg-slate-700 text-white font-medium">全部</button>
                        <button onclick="filterRecords('A')" id="rec-filter-A" class="rec-filter px-2 py-1 rounded text-[11px] bg-slate-900 text-slate-400">📐 Comp A</button>
                        <button onclick="filterRecords('B')" id="rec-filter-B" class="rec-filter px-2 py-1 rounded text-[11px] bg-slate-900 text-slate-400">⚙️ Comp B</button>
                        <button onclick="filterRecords('C')" id="rec-filter-C" class="rec-filter px-2 py-1 rounded text-[11px] bg-slate-900 text-slate-400">👷 Comp C</button>
                        <button onclick="filterRecords('D')" id="rec-filter-D" class="rec-filter px-2 py-1 rounded text-[11px] bg-slate-900 text-slate-400">🤝 Comp D</button>
                        <button onclick="filterRecords('E')" id="rec-filter-E" class="rec-filter px-2 py-1 rounded text-[11px] bg-slate-900 text-slate-400">🛡️ Comp E</button>
                    </div>
                </div>

                <div id="records-list-container" class="space-y-2.5">
                    <!-- JS 動態生成 -->
                </div>
            </div>

            <!-- 工程 Result：大型 3D Minecraft 立體世界 + 可愛監工數據面板 -->
            <div class="bg-slate-900 border-2 border-slate-800 rounded-3xl overflow-hidden shadow-2xl flex flex-col">
                <!-- 頂部狀態橫幅 -->
                <div class="bg-slate-950 px-4 py-2.5 border-b border-amber-500/30 flex flex-wrap items-center justify-between gap-2">
                    <div class="flex items-center gap-2">
                        <span class="inline-block w-2.5 h-2.5 rounded-full bg-amber-400 animate-ping"></span>
                        <span class="text-xs font-bold text-amber-300">3D 地盤實況：</span>
                        <span id="building-status-text" class="text-xs font-extrabold text-emerald-400">階段 1：荒廢爛地（未開工）</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <span class="text-[11px] text-slate-400 hidden sm:inline">👆 拖曳 360° 旋轉視角</span>
                        <button onclick="resetCameraView()" class="text-[11px] bg-slate-800 hover:bg-slate-700 text-amber-300 px-2.5 py-1 rounded-lg border border-amber-500/40 font-semibold">🔄 重設視角</button>
                    </div>
                </div>

                <!-- 3D Three.js 立體方塊畫布 (地道香港地盤風) -->
                <div id="canvas-container" class="w-full h-[360px] sm:h-[420px] relative bg-sky-950 cursor-grab active:cursor-grabbing select-none">
                    <canvas id="bse-canvas" class="w-full h-full block"></canvas>
                </div>

                <!-- 畫布下方獨立欄：發脾氣暴躁地盤佬監工對話框 (完全唔擋住 3D 畫面) -->
                <div class="bg-rose-950/50 border-t border-rose-500/40 px-4 py-3 flex items-center gap-3">
                    <div id="supervisor-avatar" class="w-11 h-11 rounded-2xl bg-rose-600/30 border-2 border-rose-500/60 flex items-center justify-center text-2xl sm:text-3xl shrink-0 cute-float">
                        🤬
                    </div>
                    <div class="min-w-0 flex-1">
                        <div class="flex items-center gap-2">
                            <span class="text-[11px] font-black text-rose-400 uppercase tracking-wider">暴躁地盤判頭 (Site Foreman)</span>
                            <span id="supervisor-mood-tag" class="text-[10px] font-bold bg-rose-600/30 text-rose-200 px-2 py-0.5 rounded-full">💢 燥底催貨中</span>
                        </div>
                        <p id="supervisor-msg" class="text-xs sm:text-sm font-bold text-rose-100 leading-relaxed mt-0.5">
                            「起貨未啊屌！塊地仲係爛地一塊，一粒石屎都未落，你想我哋成班兄弟食西北風定等 IMechE 肥佬啊？！快手去最頂入資料開工啦！」
                        </p>
                    </div>
                </div>

                <!-- 底部 RPG 數據卡與備份列 -->
                <div class="p-4 bg-slate-950/90 border-t border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div class="grid grid-cols-3 gap-2.5 flex-1">
                        <div class="bg-slate-900 border border-slate-800 p-2.5 rounded-xl text-center">
                            <div class="text-[10px] text-slate-400">📦 工程資源</div>
                            <div class="text-sm sm:text-base font-extrabold text-sky-400"><span id="res-items-count">0</span> 項</div>
                        </div>
                        <div class="bg-slate-900 border border-slate-800 p-2.5 rounded-xl text-center">
                            <div class="text-[10px] text-slate-400">✍️ 報告字數</div>
                            <div class="text-sm sm:text-base font-extrabold text-emerald-400"><span id="res-words-count">0</span> / <span id="res-target-words">3500</span></div>
                        </div>
                        <div class="bg-slate-900 border border-slate-800 p-2.5 rounded-xl text-center">
                            <div class="text-[10px] text-slate-400">🏆 工程進度</div>
                            <div class="text-sm sm:text-base font-extrabold text-amber-400"><span id="res-pct-count">0</span>%</div>
                        </div>
                    </div>

                    <div class="flex items-center justify-between sm:justify-end gap-3 text-[11px] text-slate-400 shrink-0">
                        <span id="save-status" class="text-emerald-400/80">✓ 自動儲存中</span>
                        <button onclick="downloadSaveFile()" class="bg-slate-800 hover:bg-slate-700 text-slate-200 px-2.5 py-1.5 rounded-lg border border-slate-700">💾 下載備份</button>
                        <label class="bg-slate-800 hover:bg-slate-700 text-slate-200 px-2.5 py-1.5 rounded-lg border border-slate-700 cursor-pointer">
                            📂 載入備份
                            <input type="file" accept=".json" class="hidden" onchange="uploadSaveFile(event)">
                        </label>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- 設定目標字數 Modal -->
    <div id="settings-modal" class="fixed inset-0 bg-black/75 hidden items-center justify-center z-50 p-4">
        <div class="bg-slate-800 border border-slate-700 rounded-2xl max-w-sm w-full p-5 shadow-2xl">
            <h2 class="text-base font-bold text-white mb-2">⚙️ 設定報告目標字數</h2>
            <p class="text-xs text-slate-400 mb-4">IMechE Professional Review Report 建議為 3,000 - 4,000 字：</p>
            <input type="number" id="target-words-input" min="200" max="20000" step="100" value="3500" class="w-full bg-slate-900 border border-slate-600 rounded-xl px-3 py-2 text-white font-bold mb-4 focus:border-sky-500 focus:outline-none">
            <div class="flex justify-end gap-2">
                <button onclick="closeSettingsModal()" class="px-4 py-2 rounded-xl bg-slate-700 text-xs font-semibold">取消</button>
                <button onclick="saveSettings()" class="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-xs font-semibold text-white">儲存</button>
            </div>
        </div>
    </div>

    <!-- 自訂提示窗 -->
    <div id="custom-alert-modal" class="fixed inset-0 bg-black/70 hidden items-center justify-center z-50 p-4">
        <div class="bg-slate-800 border border-slate-700 rounded-2xl max-w-sm w-full p-5 text-center shadow-2xl">
            <h3 class="font-bold text-base text-white mb-2" id="alert-title">提示</h3>
            <p class="text-xs text-slate-300 mb-4 leading-relaxed" id="alert-body"></p>
            <button onclick="closeCustomAlert()" class="w-full py-2 rounded-xl bg-sky-600 text-xs font-semibold text-white">確定</button>
        </div>
    </div>

    <script>
        // ==========================================
        // 1. 狀態管理與五大 Competence 工程資源定義
        // ==========================================
        const STORAGE_KEY = 'imeche_bse_3d_craft_v1';

        const compResources = {
            A: {
                compLabel: 'Comp A',
                title: 'Engineering Knowledge',
                cnTitle: '工程知識與應用',
                emoji: '📐',
                resName: '核心設計藍圖 Blueprints',
                color: 'sky'
            },
            B: {
                compLabel: 'Comp B',
                title: 'Design & Problem Solving',
                cnTitle: '設計與技術解難',
                emoji: '⚙️',
                resName: '高階機電設備 MEP Plant',
                color: 'amber'
            },
            C: {
                compLabel: 'Comp C',
                title: 'Management & Leadership',
                cnTitle: '專案管理與領導',
                emoji: '👷',
                resName: '前線施工團隊 Site Crew',
                color: 'emerald'
            },
            D: {
                compLabel: 'Comp D',
                title: 'Communication',
                cnTitle: '跨部門溝通協調',
                emoji: '🤝',
                resName: '跨部門協調專員 Coordinator',
                color: 'purple'
            },
            E: {
                compLabel: 'Comp E',
                title: 'Professional Commitment',
                cnTitle: '專業操守與安全合規',
                emoji: '🛡️',
                resName: '安全與合規認證 Safety & QA',
                color: 'rose'
            }
        };

        let appState = {
            phase: 1,
            currentComp: 'A',
            recordFilter: 'ALL',
            targetWords: 3500,
            records: [],
            sections: { A: '', B: '', C: '', D: '', E: '' }
        };

        // 頁面載入初始化
        window.addEventListener('DOMContentLoaded', () => {
            loadFromStorage();
            setupCanvas();
            switchPhase(appState.phase || 1, false);
            switchCompTab(appState.currentComp || 'A', false);
            renderAll();
            animateCanvas();
            startForemanNagging();
        });

        // 暴躁地盤佬定時發脾氣催貨計時器
        let lastActiveTime = Date.now();
        function startForemanNagging() {
            const idleInsults = [
                "「喂！你發緊夢定睇緊 YouTube 啊屌？！個鍵盤生鏽定你隻手抽筋？快啲寫文起貨啦！」",
                "「起貨未啊屌！隔壁地盤棟樓都封頂喇，你仲喺度磨磨蹭蹭，CEng 考官唔會可憐你㗎！」",
                "「屌你老味，停喺度成粒鐘唔郁，當呢度度假村啊？快啲寫多兩百字交貨！」",
                "「你再唔開工，信唔信我拆咗你棚架收工？！快手寫埋個 Competence 佢！」"
            ];
            setInterval(() => {
                const totalWords = getTotalWords();
                if (totalWords >= appState.targetWords) return;
                if (Date.now() - lastActiveTime > 20000) {
                    const supEl = document.getElementById('supervisor-msg');
                    const avEl = document.getElementById('supervisor-avatar');
                    const tagEl = document.getElementById('supervisor-mood-tag');
                    if (supEl) {
                        supEl.textContent = idleInsults[Math.floor(Math.random() * idleInsults.length)];
                    }
                    if (avEl) avEl.textContent = '🤬';
                    if (tagEl) tagEl.textContent = '🔥 爆粗催命';
                }
            }, 22000);
        }

        function loadFromStorage() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    appState = { ...appState, ...parsed };
                }
            } catch (e) {
                console.warn('讀取存檔失敗:', e);
            }
        }

        function saveToStorage() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
                const st = document.getElementById('save-status');
                if (st) {
                    st.textContent = '✓ 已自動儲存';
                    setTimeout(() => { st.textContent = '✓ 自動儲存中'; }, 1200);
                }
            } catch (e) {
                console.warn('儲存失敗:', e);
            }
        }

        // ==========================================
        // 2. 展開/收起輸入表單 + 自動判斷 ABCDE 分類
        // ==========================================
        let isFormOpen = true;
        function toggleInputForm() {
            isFormOpen = !isFormOpen;
            const body = document.getElementById('input-form-body');
            const btnText = document.getElementById('toggle-form-text');
            const plusBtn = document.getElementById('add-plus-btn');
            if (isFormOpen) {
                body.classList.remove('hidden');
                btnText.textContent = '收起表單 ▲';
                plusBtn.textContent = '+';
            } else {
                body.classList.add('hidden');
                btnText.textContent = '展開輸入 ▼';
                plusBtn.textContent = '+';
            }
        }

        function classifyCompetence(exp, collab, role) {
            const text = `${exp} ${collab} ${role}`.toLowerCase();

            // 關鍵字計分判斷
            const scores = { A: 0, B: 0, C: 0, D: 0, E: 0 };

            // Comp A: 工程原理、計算、規範、理論、分析
            if (/計算|負荷|load|原理|分析|理論|規範|standard|code|cop|ashrae|cibse|模擬|simulation|能耗|energy/.test(text)) scores.A += 3;
            // Comp B: 設計、解難、故障、改良、優化、系統
            if (/設計|design|解決|troubleshoot|故障|改良|優化|方案|系統|chiller|ahu|泵|pump|電掣|消防|lift|冷氣|水喉/.test(text)) scores.B += 3;
            // Comp C: 管理、進度、預算、判頭、驗收、領導、t&c
            if (/管理|進度|program|預算|cost|領導|lead|驗收|t&c|testing|commissioning|地盤|site|監督|supervis/.test(text)) scores.C += 3;
            // Comp D: 協調、溝通、會議、圖則、csd、architect、client
            if (/協調|coord|溝通|會議|meeting|圖則|csd|bim|匯報|present|報告|client|architect|業主|顧問/.test(text)) scores.D += 3;
            // Comp E: 安全、環保、倫理、cpd、iso、綠色建築、beam
            if (/安全|safety|風險|risk|環保|sustain|beam|綠色|倫理|ethic|操守|cpd|qa|qc|品質|法例|fsd|bd|emsd/.test(text)) scores.E += 3;

            let best = 'B';
            let maxScore = -1;
            for (const k of ['A', 'B', 'C', 'D', 'E']) {
                if (scores[k] > maxScore) {
                    maxScore = scores[k];
                    best = k;
                }
            }
            // 若完全冇命中特定關鍵字，根據合作對象給預設分類
            if (maxScore === 0) {
                if (/判頭|contractor|工人/.test(text)) best = 'C';
                else if (/architect|client|業主|顧問/.test(text)) best = 'D';
                else best = 'A';
            }
            return best;
        }

        function addExperiencePoint() {
            const expEl = document.getElementById('inp-exp');
            const collabEl = document.getElementById('inp-collab');
            const roleEl = document.getElementById('inp-role');

            const exp = expEl.value.trim();
            const collab = collabEl.value.trim();
            const role = roleEl.value.trim();

            if (!exp && !role) {
                showCustomAlert('請填寫資料', '請至少填寫「工作經驗項目」或「最重點負責什麼」，咁系統先可以幫你歸類並派發工程資源！');
                return;
            }

            const comp = classifyCompetence(exp, collab, role);
            const info = compResources[comp];

            const newRec = {
                id: Date.now().toString(),
                comp,
                exp: exp || '工程項目經驗',
                collab: collab || '工程團隊',
                role: role || '核心技術支援',
                usedInEssay: false
            };

            appState.records.unshift(newRec);
            expEl.value = '';
            collabEl.value = '';
            roleEl.value = '';

            // 確保表單保持展開方便連續加
            if (!isFormOpen) toggleInputForm();

            document.getElementById('auto-classify-hint').innerHTML =
                `🎉 已自動歸類為 <strong class="text-emerald-400">${info.emoji} ${info.compLabel}: ${info.title}</strong>，獲得【${info.resName}】+1！`;

            // 更新暴躁地盤佬台詞
            lastActiveTime = Date.now();
            const supEl = document.getElementById('supervisor-msg');
            const avEl = document.getElementById('supervisor-avatar');
            const tagEl = document.getElementById('supervisor-mood-tag');
            if (supEl) {
                supEl.textContent = `「算你仲有啲良心！收到【${newRec.exp}】歸入 ${info.compLabel}，班兄弟開始釘板落石屎喇，唔好停手快啲去寫文起貨啊屌！」`;
            }
            if (avEl) avEl.textContent = '😤';
            if (tagEl) tagEl.textContent = '⚡ 勉勉強強收貨';

            saveToStorage();
            renderAll();
        }

        function changeRecordComp(id, newComp) {
            const rec = appState.records.find(r => r.id === id);
            if (rec) {
                rec.comp = newComp;
                saveToStorage();
                renderAll();
            }
        }

        function deleteRecord(id) {
            appState.records = appState.records.filter(r => r.id !== id);
            saveToStorage();
            renderAll();
        }

        function toggleRecordUsed(id) {
            const rec = appState.records.find(r => r.id === id);
            if (rec) {
                rec.usedInEssay = !rec.usedInEssay;
                saveToStorage();
                renderAll();
            }
        }

        // ==========================================
        // 3. 渲染工程資源庫、個人 Record 與寫文清單
        // ==========================================
        function renderAll() {
            renderResourcesGrid();
            renderRecordsList();
            renderWriterChecklist();
            updateStatsAndResult();
        }

        function renderResourcesGrid() {
            const grid = document.getElementById('resources-grid');
            if (!grid) return;

            grid.innerHTML = ['A', 'B', 'C', 'D', 'E'].map(k => {
                const info = compResources[k];
                const count = appState.records.filter(r => r.comp === k).length;
                const activeBorder = count > 0 ? 'border-emerald-500/50 bg-slate-950' : 'border-slate-800 bg-slate-950/60 opacity-80';
                return `
                    <div class="border ${activeBorder} rounded-2xl p-3.5 flex items-center justify-between gap-3 transition">
                        <div class="flex items-center gap-3 min-w-0">
                            <div class="w-11 h-11 rounded-2xl bg-slate-900 border border-slate-700 flex items-center justify-center text-2xl shrink-0">
                                ${info.emoji}
                            </div>
                            <div class="min-w-0">
                                <div class="text-xs font-extrabold text-white truncate">${info.compLabel}: ${info.title}</div>
                                <div class="text-[11px] text-sky-400 font-semibold truncate">${info.resName}</div>
                                <div class="text-[10px] text-slate-400 truncate">${info.cnTitle}</div>
                            </div>
                        </div>
                        <div class="text-right shrink-0">
                            <span class="inline-block px-2.5 py-1 rounded-xl text-xs font-black ${count > 0 ? 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/40' : 'bg-slate-800 text-slate-500'}">
                                x${count}
                            </span>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function filterRecords(filter) {
            appState.recordFilter = filter;
            document.querySelectorAll('.rec-filter').forEach(btn => {
                btn.classList.remove('bg-slate-700', 'text-white');
                btn.classList.add('bg-slate-900', 'text-slate-400');
            });
            const active = document.getElementById(`rec-filter-${filter}`);
            if (active) {
                active.classList.remove('bg-slate-900', 'text-slate-400');
                active.classList.add('bg-slate-700', 'text-white');
            }
            renderRecordsList();
        }

        function renderRecordsList() {
            const container = document.getElementById('records-list-container');
            const totalEl = document.getElementById('record-total-count');
            if (!container) return;

            totalEl.textContent = appState.records.length;
            const list = appState.recordFilter === 'ALL'
                ? appState.records
                : appState.records.filter(r => r.comp === appState.recordFilter);

            if (list.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-6 bg-slate-950/60 border border-dashed border-slate-800 rounded-2xl">
                        <p class="text-xs text-slate-400 mb-2">暫時未有相關工作經驗 Record</p>
                        <button onclick="window.scrollTo({top: 0, behavior: 'smooth'})" class="text-xs bg-sky-600 hover:bg-sky-500 text-white font-bold px-3.5 py-1.5 rounded-xl">
                            ➕ 去最頂部新增第一項工作經驗
                        </button>
                    </div>
                `;
                return;
            }

            container.innerHTML = list.map(rec => {
                const info = compResources[rec.comp];
                return `
                    <div class="bg-slate-950 border border-slate-800 rounded-2xl p-3 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
                        <div class="space-y-1">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="text-xs font-extrabold px-2 py-0.5 rounded-lg bg-slate-800 text-amber-300 border border-slate-700">
                                    ${info.emoji} ${info.compLabel}: ${info.title}
                                </span>
                                <span class="text-xs font-bold text-white">${escapeHtml(rec.exp)}</span>
                            </div>
                            <div class="text-[11px] text-slate-400 flex flex-wrap gap-x-4 gap-y-1">
                                <span>🤝 合作對象：<strong class="text-slate-300">${escapeHtml(rec.collab)}</strong></span>
                                <span>🎯 重點負責：<strong class="text-emerald-300">${escapeHtml(rec.role)}</strong></span>
                            </div>
                        </div>
                        <div class="flex items-center gap-2 shrink-0 self-end sm:self-center">
                            <select onchange="changeRecordComp('${rec.id}', this.value)" title="手動微調分類" class="bg-slate-900 border border-slate-700 text-[11px] text-slate-300 rounded-lg px-2 py-1 focus:outline-none">
                                ${['A', 'B', 'C', 'D', 'E'].map(k => `<option value="${k}" ${rec.comp === k ? 'selected' : ''}>轉至 Comp ${k}</option>`).join('')}
                            </select>
                            <button onclick="deleteRecord('${rec.id}')" class="text-xs text-rose-400 hover:text-rose-300 bg-rose-950/40 hover:bg-rose-950/70 px-2.5 py-1 rounded-lg border border-rose-900/50">刪除</button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function renderWriterChecklist() {
            const box = document.getElementById('writer-checklist');
            const titleEl = document.getElementById('writer-comp-title');
            if (!box) return;

            const k = appState.currentComp;
            const info = compResources[k];
            if (titleEl) titleEl.textContent = `${info.emoji} ${info.compLabel}: ${info.title}`;

            const items = appState.records.filter(r => r.comp === k);
            if (items.length === 0) {
                box.innerHTML = `<div class="text-[11px] text-slate-500 py-4 text-center">呢科暫時未有工作經驗素材，可按右上角「➕ 加經驗」補充！</div>`;
                return;
            }

            box.innerHTML = items.map(rec => `
                <div onclick="toggleRecordUsed('${rec.id}')" class="cursor-pointer p-2.5 rounded-xl border transition ${rec.usedInEssay ? 'bg-emerald-950/30 border-emerald-500/40 opacity-70' : 'bg-slate-900 border-slate-800 hover:border-slate-700'}">
                    <div class="flex items-start justify-between gap-2">
                        <span class="text-xs font-bold ${rec.usedInEssay ? 'line-through text-emerald-300' : 'text-slate-200'}">${escapeHtml(rec.exp)}</span>
                        <span class="text-xs shrink-0">${rec.usedInEssay ? '✅' : '⬜'}</span>
                    </div>
                    <div class="text-[10px] text-slate-400 mt-1">負責：${escapeHtml(rec.role)}</div>
                </div>
            `).join('');
        }

        // ==========================================
        // 4. 階段切換與寫作輸入處理
        // ==========================================
        function switchPhase(phase, shouldSave = true) {
            appState.phase = phase;
            const p1 = document.getElementById('phase-1-view');
            const p2 = document.getElementById('phase-2-view');
            const b1 = document.getElementById('phase-btn-1');
            const b2 = document.getElementById('phase-btn-2');

            if (phase === 1) {
                p1.classList.remove('hidden');
                p2.classList.add('hidden');
                p2.classList.remove('flex');
                b1.className = 'px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition bg-sky-600 text-white shadow';
                b2.className = 'px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition text-slate-400 hover:text-white';
            } else {
                p1.classList.add('hidden');
                p2.classList.remove('hidden');
                p2.classList.add('flex');
                b2.className = 'px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition bg-emerald-600 text-white shadow';
                b1.className = 'px-3 sm:px-4 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition text-slate-400 hover:text-white';
                renderWriterChecklist();
            }
            if (shouldSave) saveToStorage();
        }

        function switchCompTab(comp, shouldSave = true) {
            appState.currentComp = comp;
            document.querySelectorAll('.comp-tab').forEach(btn => {
                btn.classList.remove('bg-sky-600', 'text-white');
                btn.classList.add('bg-slate-800', 'text-slate-400');
            });
            const activeTab = document.getElementById(`comp-tab-${comp}`);
            if (activeTab) {
                activeTab.classList.remove('bg-slate-800', 'text-slate-400');
                activeTab.classList.add('bg-sky-600', 'text-white');
            }
            const ta = document.getElementById('editor-textarea');
            if (ta) ta.value = appState.sections[comp] || '';
            renderWriterChecklist();
            updateStatsAndResult();
            if (shouldSave) saveToStorage();
        }

        function onEditorInput() {
            lastActiveTime = Date.now();
            const ta = document.getElementById('editor-textarea');
            appState.sections[appState.currentComp] = ta.value;
            saveToStorage();
            updateStatsAndResult();

            const totalWords = getTotalWords();
            const supEl = document.getElementById('supervisor-msg');
            const avEl = document.getElementById('supervisor-avatar');
            const tagEl = document.getElementById('supervisor-mood-tag');
            if (supEl && totalWords > 0) {
                if (totalWords >= appState.targetWords) {
                    supEl.textContent = '「掂啊屌！！終於起完交到貨啦！全棟商廈著晒燈放埋煙花，飲杯凍檸茶準備攞 CEng 牌啦兄弟！」';
                    if (avEl) avEl.textContent = '😎';
                    if (tagEl) tagEl.textContent = '🏆 完美交貨';
                } else {
                    supEl.textContent = `「寫咗 ${totalWords} 字咋？仲差 ${appState.targetWords - totalWords} 字先交到貨啊屌！手腳快啲，唔好畀我見到你停低！」`;
                    if (avEl) avEl.textContent = '🤬';
                    if (tagEl) tagEl.textContent = '💢 瘋狂催貨中';
                }
            }
        }

        function countWords(text) {
            if (!text || !text.trim()) return 0;
            const en = text.trim().match(/[a-zA-Z0-9_-]+/g);
            const cn = text.match(/[\u4e00-\u9fa5]/g);
            return (en ? en.length : 0) + (cn ? cn.length : 0);
        }

        function getTotalWords() {
            return ['A', 'B', 'C', 'D', 'E'].reduce((sum, k) => sum + countWords(appState.sections[k]), 0);
        }

        function updateStatsAndResult() {
            const totalWords = getTotalWords();
            const recCount = appState.records.length;
            const pct = Math.min(100, Math.round((totalWords / Math.max(200, appState.targetWords)) * 100));

            for (const k of ['A', 'B', 'C', 'D', 'E']) {
                const el = document.getElementById(`tab-words-${k}`);
                if (el) el.textContent = countWords(appState.sections[k]);
            }

            const curWordsEl = document.getElementById('current-sec-words');
            if (curWordsEl) curWordsEl.textContent = countWords(appState.sections[appState.currentComp]);

            document.getElementById('res-items-count').textContent = recCount;
            document.getElementById('res-words-count').textContent = totalWords;
            document.getElementById('res-target-words').textContent = appState.targetWords;
            document.getElementById('res-pct-count').textContent = pct;

            // 計算 RPG 經驗值與等級
            const exp = recCount * 100 + totalWords * 2;
            document.getElementById('exp-text').textContent = `${exp} EXP`;
            const barPct = Math.min(100, Math.max(5, Math.round((exp / (appState.targetWords * 2 + 500)) * 100)));
            document.getElementById('exp-bar-fill').style.width = `${barPct}%`;

            const badge = document.getElementById('player-rank-badge');
            const statusText = document.getElementById('building-status-text');

            if (recCount === 0 && totalWords === 0) {
                badge.textContent = 'LV.1 荒地學徒';
                statusText.textContent = '階段 1：荒廢爛地（未開工）';
            } else if (pct < 30) {
                badge.textContent = 'LV.2 地盤見習生';
                statusText.textContent = '階段 2：工人釘板＋田螺車落石屎';
            } else if (pct < 65) {
                badge.textContent = 'LV.3 結構工程師';
                statusText.textContent = '階段 3：石屎結構平頂＋天秤吊運';
            } else if (pct < 100) {
                badge.textContent = 'LV.4 屋宇設備工程師';
                statusText.textContent = '階段 4：玻璃幕牆裝修＋風火水電 Lift 安裝';
            } else {
                badge.textContent = 'LV.5 CEng 註冊工程師';
                statusText.textContent = '階段 5：大廈正式交樓（放煙花慶祝！）';
            }

            if (typeof rebuild3DWorld === 'function') rebuild3DWorld();
        }

        // --- Three.js 3D 地盤 Minecraft 世界變數 ---
        let scene, camera, renderer, worldGroup, animGroup;
        let tick = 0;
        let camAngleY = 0.65, camAngleX = 0.42, camDist = 24;
        let isDragging = false, prevMouse = { x: 0, y: 0 };
        let lastStageKey = '';

        // 動態物件引用 (每幀更新動畫)
        let dynLeaves = [], dynBird = null, dynWorkers = [], dynDrum = null;
        let dynCraneHook = null, dynCoolingFan = null, dynBeacon = null, dynLiftCar = null;
        let dynFireworks = [], dynClouds = [];

        function resetCameraView() {
            camAngleY = 0.65;
            camAngleX = 0.42;
            camDist = 24;
        }

        function setupCanvas() {
            const box = document.getElementById('canvas-container');
            const canvas = document.getElementById('bse-canvas');
            if (!box || !canvas || typeof THREE === 'undefined') return;

            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x7dd3fc);
            scene.fog = new THREE.FogExp2(0x7dd3fc, 0.011);

            camera = new THREE.PerspectiveCamera(42, box.clientWidth / box.clientHeight, 0.1, 200);
            renderer = new THREE.WebGLRenderer({ canvas: canvas, antialias: true });
            renderer.setSize(box.clientWidth, box.clientHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.shadowMap.enabled = true;
            renderer.shadowMap.type = THREE.PCFSoftShadowMap;

            // 自然陽光與環境光
            const hemiLight = new THREE.HemisphereLight(0xffffff, 0x78716c, 0.85);
            scene.add(hemiLight);

            const sunLight = new THREE.DirectionalLight(0xfffbeb, 0.95);
            sunLight.position.set(18, 28, 16);
            sunLight.castShadow = true;
            scene.add(sunLight);

            worldGroup = new THREE.Group();
            animGroup = new THREE.Group();
            scene.add(worldGroup);
            scene.add(animGroup);

            // 滑鼠與手機觸控 360 度旋轉視角
            const onStart = (x, y) => { isDragging = true; prevMouse = { x, y }; };
            const onMove = (x, y) => {
                if (!isDragging) return;
                camAngleY -= (x - prevMouse.x) * 0.01;
                camAngleX = Math.max(0.12, Math.min(1.15, camAngleX + (y - prevMouse.y) * 0.008));
                prevMouse = { x, y };
            };
            const onEnd = () => { isDragging = false; };

            canvas.addEventListener('mousedown', e => onStart(e.clientX, e.clientY));
            window.addEventListener('mousemove', e => onMove(e.clientX, e.clientY));
            window.addEventListener('mouseup', onEnd);

            canvas.addEventListener('touchstart', e => {
                if (e.touches.length === 1) onStart(e.touches[0].clientX, e.touches[0].clientY);
            }, { passive: true });
            canvas.addEventListener('touchmove', e => {
                if (e.touches.length === 1) onMove(e.touches[0].clientX, e.touches[0].clientY);
            }, { passive: true });
            canvas.addEventListener('touchend', onEnd);

            window.addEventListener('resize', () => {
                if (!box || !renderer || !camera) return;
                camera.aspect = box.clientWidth / box.clientHeight;
                camera.updateProjectionMatrix();
                renderer.setSize(box.clientWidth, box.clientHeight);
            });

            rebuild3DWorld();
        }

        // 建立 Minecraft 方塊輔助函數
        function addVoxel(parent, w, h, d, color, x, y, z, emissive = 0x000000, opacity = 1) {
            const geo = new THREE.BoxGeometry(w, h, d);
            const mat = new THREE.MeshLambertMaterial({
                color,
                emissive,
                transparent: opacity < 1,
                opacity
            });
            const mesh = new THREE.Mesh(geo, mat);
            mesh.position.set(x, y, z);
            mesh.castShadow = opacity === 1;
            mesh.receiveShadow = true;
            parent.add(mesh);
            return mesh;
        }

        // 建立 Minecraft 方塊地盤工人 / 工程師
        function createVoxelPerson(parent, x, y, z, opts) {
            const person = new THREE.Group();
            person.position.set(x, y, z);

            const { shirt = 0xf97316, pants = 0x1e3a8a, hat = 0xfacc15, vest = true, holdWood = false } = opts;

            // 雙腿
            const legL = addVoxel(person, 0.36, 0.72, 0.36, pants, -0.2, 0.36, 0);
            const legR = addVoxel(person, 0.36, 0.72, 0.36, pants, 0.2, 0.36, 0);

            // 身體 + 反光背心條紋
            addVoxel(person, 0.82, 0.88, 0.46, shirt, 0, 1.14, 0);
            if (vest) {
                addVoxel(person, 0.14, 0.88, 0.48, 0xfef08a, -0.24, 1.14, 0);
                addVoxel(person, 0.14, 0.88, 0.48, 0xfef08a, 0.24, 1.14, 0);
                addVoxel(person, 0.84, 0.14, 0.48, 0xe2e8f0, 0, 0.95, 0);
            }

            // 手臂
            const armL = addVoxel(person, 0.32, 0.82, 0.32, shirt, -0.58, 1.14, 0);
            const armR = addVoxel(person, 0.32, 0.82, 0.32, shirt, 0.58, 1.14, 0);

            // 頭顱 + 眼睛
            addVoxel(person, 0.82, 0.82, 0.82, 0xfed7aa, 0, 2.0, 0);
            addVoxel(person, 0.14, 0.14, 0.08, 0x1e293b, -0.18, 2.04, 0.41);
            addVoxel(person, 0.14, 0.14, 0.08, 0x1e293b, 0.18, 2.04, 0.41);

            // 安全帽 / 頭髮
            if (hat !== null) {
                addVoxel(person, 0.98, 0.22, 1.0, hat, 0, 2.44, 0.05);
                addVoxel(person, 0.78, 0.26, 0.78, hat, 0, 2.62, 0);
            } else {
                addVoxel(person, 0.86, 0.26, 0.86, 0x1e293b, 0, 2.44, 0);
            }

            // 手持木模板 (釘板用)
            if (holdWood) {
                addVoxel(person, 1.75, 0.16, 0.62, 0xd97706, 0, 1.48, 0.58);
            }

            parent.add(person);
            return { group: person, legL, legR, armL, armR };
        }

        // 建立方塊白雲
        function createVoxelCloud(parent, x, y, z) {
            const cloud = new THREE.Group();
            cloud.position.set(x, y, z);
            addVoxel(cloud, 2.4, 0.7, 1.6, 0xffffff, 0, 0, 0, 0x000000, 0.92);
            addVoxel(cloud, 1.4, 0.6, 1.2, 0xf8fafc, 0.4, 0.45, 0, 0x000000, 0.92);
            parent.add(cloud);
            return cloud;
        }

        function rebuild3DWorld() {
            if (!worldGroup || !animGroup) return;

            const totalWords = getTotalWords();
            const recCount = appState.records.length;
            const pct = Math.min(1, totalWords / Math.max(200, appState.targetWords));

            const hasRes = (k) => appState.records.some(r => r.comp === k);
            const hasWords = (k) => countWords(appState.sections[k]) >= 30;

            let stage = 1;
            if (recCount === 0 && totalWords === 0) stage = 1;
            else if (pct < 0.3) stage = 2;
            else if (pct < 0.65) stage = 3;
            else if (pct < 1) stage = 4;
            else stage = 5;

            const stateKey = `${stage}-${recCount}-${hasRes('A')||hasWords('A')}-${hasRes('B')||hasWords('B')}-${hasRes('C')||hasWords('C')}-${hasRes('D')||hasWords('D')}-${hasRes('E')||hasWords('E')}`;
            if (stateKey === lastStageKey) return;
            lastStageKey = stateKey;

            // 清空舊方塊
            while (worldGroup.children.length) worldGroup.remove(worldGroup.children[0]);
            while (animGroup.children.length) animGroup.remove(animGroup.children[0]);
            dynLeaves = []; dynBird = null; dynWorkers = []; dynDrum = null;
            dynCraneHook = null; dynCoolingFan = null; dynBeacon = null; dynLiftCar = null;
            dynFireworks = []; dynClouds = [];

            // 天空顏色隨階段變化
            if (stage === 1) {
                scene.background = new THREE.Color(0x94a3b8); // 陰天荒地灰藍
                scene.fog.color.setHex(0x94a3b8);
            } else {
                scene.background = new THREE.Color(0x38bdf8); // 晴朗藍天
                scene.fog.color.setHex(0x38bdf8);
                dynClouds.push(createVoxelCloud(animGroup, -6, 11.5, -5));
                dynClouds.push(createVoxelCloud(animGroup, 5, 12.5, 4));
            }

            // 地盤地皮與泥土層 (Stage 1 泥沙爛地 / Stage 2+ 整齊地盤石屎地台)
            const groundTopColor = stage === 1 ? 0xa1887f : (stage >= 4 ? 0x64748b : 0x78716c);
            addVoxel(worldGroup, 16, 0.8, 16, groundTopColor, 0, -0.4, 0);
            addVoxel(worldGroup, 15.6, 1.6, 15.6, 0x57534e, 0, -1.6, 0);

            // =====================================================================
            // 階段 1：荒廢爛地 (生鏽鐵皮圍板、垃圾桶、碎石雜草、落葉飄過、小麻雀)
            // =====================================================================
            if (stage === 1) {
                // 生鏽破舊鐵皮圍板
                for (let i = -6; i <= 6; i += 2) {
                    const h = i % 4 === 0 ? 1.5 : 1.1;
                    addVoxel(worldGroup, 1.9, h, 0.16, i % 4 === 0 ? 0x78350f : 0x64748b, i, h / 2, -6.5);
                }

                // 廢棄生鏽油桶、木箱垃圾、碎石、雜草叢
                addVoxel(worldGroup, 1.1, 1.3, 1.1, 0xb45309, -2.5, 0.65, 1.5); // 鏽油桶
                addVoxel(worldGroup, 0.95, 0.95, 0.95, 0x92400e, -1.4, 0.48, 2.2); // 破木箱
                addVoxel(worldGroup, 1.4, 0.45, 1.1, 0x57534e, 2.4, 0.22, -1.5); // 碎石堆
                addVoxel(worldGroup, 0.8, 0.35, 0.8, 0x78716c, 3.1, 0.18, -0.9);
                // 雜草叢
                [[-3.8, -2.5], [3.5, 2.6], [-0.8, -3.2], [4.2, -3.0]].forEach(([gx, gz]) => {
                    addVoxel(worldGroup, 0.8, 0.5, 0.8, 0x4d7c0f, gx, 0.25, gz);
                    addVoxel(worldGroup, 0.4, 0.8, 0.4, 0x65a30d, gx + 0.15, 0.4, gz - 0.1);
                });

                // 隨風飄舞嘅橙黃色方塊落葉
                for (let i = 0; i < 14; i++) {
                    const col = i % 2 === 0 ? 0xf59e0b : 0xd97706;
                    const leaf = addVoxel(animGroup, 0.35, 0.1, 0.35, col,
                        (Math.random() - 0.5) * 12, 1.4 + Math.random() * 4.5, (Math.random() - 0.5) * 12);
                    dynLeaves.push({ mesh: leaf, speed: 0.03 + Math.random() * 0.02, phase: Math.random() * 6 });
                }

                // 地上跳動嘅小麻雀
                const bird = new THREE.Group();
                addVoxel(bird, 0.5, 0.45, 0.6, 0x78350f, 0, 0.3, 0);
                addVoxel(bird, 0.22, 0.16, 0.25, 0xfacc15, 0, 0.32, 0.38);
                bird.position.set(0.5, 0, 2.8);
                animGroup.add(bird);
                dynBird = bird;
                return;
            }

            // =====================================================================
            // 階段 2：開工釘板與落石屎 (紅白水馬、橙黃木模板、田螺車、地盤工人)
            // =====================================================================
            if (stage === 2) {
                // 紅白相間膠水馬圍欄
                for (let i = -6; i <= 6; i += 2) {
                    const c = (i / 2) % 2 === 0 ? 0xef4444 : 0xf8fafc;
                    addVoxel(worldGroup, 1.85, 0.8, 0.4, c, i, 0.4, 6.5);
                }

                // 石屎柱與樓板結構
                const hLevels = Math.min(3, Math.max(1, Math.ceil(recCount / 2)));
                for (let lv = 0; lv < hLevels; lv++) {
                    const yBase = lv * 1.6;
                    [[-2.2, -2.2], [2.2, -2.2], [-2.2, 2.2], [2.2, 2.2]].forEach(([cx, cz]) => {
                        addVoxel(worldGroup, 0.72, 1.5, 0.72, 0x94a3b8, cx, yBase + 0.75, cz);
                    });
                    addVoxel(worldGroup, 5.4, 0.3, 5.4, 0xcbd5e1, 0, yBase + 1.5, 0);
                }

                // 頂層橙黃色木模板釘板 (Formwork)
                const topY = hLevels * 1.6;
                addVoxel(worldGroup, 5.6, 0.78, 0.2, 0xd97706, 0, topY + 0.39, 2.7);
                addVoxel(worldGroup, 5.6, 0.78, 0.2, 0xd97706, 0, topY + 0.39, -2.7);
                addVoxel(worldGroup, 0.2, 0.78, 5.6, 0xb45309, 2.7, topY + 0.39, 0);
                addVoxel(worldGroup, 0.2, 0.78, 5.6, 0xb45309, -2.7, topY + 0.39, 0);

                // 黃色石屎田螺車 (Concrete Mixer Truck)
                const truck = new THREE.Group();
                truck.position.set(5.2, 0, 2.0);
                addVoxel(truck, 1.6, 0.5, 3.6, 0x334155, 0, 0.55, 0);
                addVoxel(truck, 1.6, 1.4, 1.3, 0xfacc15, 0, 1.4, 1.15);
                addVoxel(truck, 1.45, 0.55, 0.2, 0xbae6fd, 0, 1.6, 1.75);
                const drum = addVoxel(truck, 1.65, 1.65, 2.2, 0xf97316, 0, 1.65, -0.6);
                addVoxel(drum, 1.72, 0.3, 2.25, 0xffffff, 0, 0, 0);
                dynDrum = drum;
                [[-0.85, 1.1], [0.85, 1.1], [-0.85, -1.0], [0.85, -1.0]].forEach(([wx, wz]) => {
                    addVoxel(truck, 0.3, 0.7, 0.7, 0x0f172a, wx, 0.35, wz);
                });
                worldGroup.add(truck);

                // 兩名地盤工人行嚟行去搬木板釘板
                const w1 = createVoxelPerson(animGroup, -4.5, 0, 3.2, { shirt: 0xf97316, hat: 0xfacc15, holdWood: true });
                const w2 = createVoxelPerson(animGroup, -4.2, 0, -2.5, { shirt: 0x0284c7, hat: 0xfacc15 });
                dynWorkers.push({ ...w1, axis: 'x', base: -4.5, range: 2.2, speed: 0.03, phase: 0 });
                dynWorkers.push({ ...w2, axis: 'z', base: -2.5, range: 2.5, speed: 0.025, phase: 1.5 });
                return;
            }

            // =====================================================================
            // 階段 3, 4, 5：石屎結構大樓 -> 玻璃幕牆裝修＋風火水電 Lift -> 正式交樓
            // =====================================================================
            const floors = stage === 3 ? 4 : (stage === 4 ? 6 : 7);
            const floorH = 1.35;
            const bW = 5.4, bD = 5.4;

            if (stage === 3) {
                // 【階段 3：清水石屎結構大樓 + 竹棚 + 天台天秤吊運】
                for (let f = 0; f < floors; f++) {
                    const fy = f * floorH;
                    [[-2.3, -2.3], [2.3, -2.3], [-2.3, 2.3], [2.3, 2.3], [0, 2.3], [0, -2.3]].forEach(([cx, cz]) => {
                        addVoxel(worldGroup, 0.6, floorH, 0.6, 0x94a3b8, cx, fy + floorH / 2, cz);
                    });
                    addVoxel(worldGroup, bW, 0.25, bD, 0xcbd5e1, 0, fy + floorH, 0);
                }
                const roofY = floors * floorH;
                addVoxel(worldGroup, bW + 0.3, 0.4, bD + 0.3, 0xd97706, 0, roofY + 0.2, 0); // 頂層釘板平頂

                // 香港特色竹棚架 (Bamboo Scaffolding)
                for (let sx = -2.4; sx <= 2.4; sx += 1.2) {
                    addVoxel(worldGroup, 0.1, roofY, 0.1, 0xa16207, sx, roofY / 2, bD / 2 + 0.25);
                }
                for (let sy = 1.2; sy <= roofY; sy += 1.35) {
                    addVoxel(worldGroup, bW + 0.2, 0.08, 0.08, 0xca8a04, 0, sy, bD / 2 + 0.25);
                }

                // 天台黃色天秤 (Tower Crane)
                addVoxel(worldGroup, 0.5, 4.4, 0.5, 0xeab308, -1.2, roofY + 2.2, -1.2);
                addVoxel(worldGroup, 6.8, 0.4, 0.4, 0xfacc15, 1.2, roofY + 4.2, -1.2);
                dynCraneHook = addVoxel(animGroup, 0.9, 0.9, 0.9, 0xef4444, 3.8, roofY + 2.2, -1.2);

            } else {
                // 【階段 4 & 5：玻璃幕牆大廈＋風火水電 Lift 設備安裝】
                const totalH = floors * floorH;
                addVoxel(worldGroup, bW, totalH, bD, 0x1e293b, 0, totalH / 2, 0);

                // 四面發光玻璃窗
                for (let f = 0; f < floors; f++) {
                    const wy = f * floorH + floorH * 0.55;
                    const winCol = stage === 5 ? 0xfef08a : 0x7dd3fc;
                    const emCol = stage === 5 ? 0x854d0e : 0x0369a1;
                    for (let c = -1.6; c <= 1.6; c += 1.6) {
                        addVoxel(worldGroup, 1.0, 0.75, 0.1, winCol, c, wy, bD / 2 + 0.04, emCol);
                        addVoxel(worldGroup, 1.0, 0.75, 0.1, winCol, c, wy, -bD / 2 - 0.04, emCol);
                        addVoxel(worldGroup, 0.1, 0.75, 1.0, winCol, bW / 2 + 0.04, wy, c, emCol);
                        addVoxel(worldGroup, 0.1, 0.75, 1.0, winCol, -bW / 2 - 0.04, wy, c, emCol);
                    }
                }

                const roofY = totalH;
                addVoxel(worldGroup, bW + 0.3, 0.3, bD + 0.3, 0x475569, 0, roofY + 0.15, 0);

                // Comp A：冷卻水塔 (風扇轉動)
                if (hasRes('A') || hasWords('A') || stage === 5) {
                    addVoxel(worldGroup, 1.6, 1.2, 1.6, 0x0ea5e9, -1.5, roofY + 0.8, -1.4);
                    dynCoolingFan = addVoxel(animGroup, 1.3, 0.15, 0.35, 0xf8fafc, -1.5, roofY + 1.48, -1.4);
                }

                // Comp B：天台避雷針閃燈
                if (hasRes('B') || hasWords('B') || stage === 5) {
                    addVoxel(worldGroup, 0.2, 2.4, 0.2, 0xeab308, 0, roofY + 1.3, 0);
                    dynBeacon = addVoxel(animGroup, 0.45, 0.45, 0.45, 0xfacc15, 0, roofY + 2.6, 0, 0xfacc15);
                }

                // Comp C：紅色消防水缸
                if (hasRes('C') || hasWords('C') || stage === 5) {
                    addVoxel(worldGroup, 1.6, 1.1, 1.4, 0xdc2626, 1.5, roofY + 0.75, -1.4);
                }

                // Comp D：藍色食水缸 + 外牆供水主喉
                if (hasRes('D') || hasWords('D') || stage === 5) {
                    addVoxel(worldGroup, 1.6, 1.1, 1.4, 0x2563eb, 1.5, roofY + 0.75, 1.3);
                    addVoxel(worldGroup, 0.26, totalH, 0.26, 0x3b82f6, -bW / 2 - 0.16, totalH / 2, 1.8);
                }

                // Comp E：外牆透明玻璃觀光升降機井 (Lift 轎廂上下郁動)
                if (hasRes('E') || hasWords('E') || stage === 5) {
                    const liftGeo = new THREE.BoxGeometry(1.1, totalH, 1.1);
                    const liftMat = new THREE.MeshLambertMaterial({ color: 0xbae6fd, transparent: true, opacity: 0.38 });
                    const shaft = new THREE.Mesh(liftGeo, liftMat);
                    shaft.position.set(bW / 2 + 0.55, totalH / 2, 0);
                    worldGroup.add(shaft);

                    dynLiftCar = addVoxel(animGroup, 0.85, 1.1, 0.85, 0xfacc15, bW / 2 + 0.55, 1.0, 0, 0x854d0e);
                    dynLiftCar.userData.maxH = totalH - 0.8;
                }
            }

            // 底部人物互動 (Stage 3-4 白安全帽工程師巡視 / Stage 5 正式交樓儀式)
            if (stage === 3 || stage === 4) {
                const eng = createVoxelPerson(animGroup, -4.5, 0, 3.8, { shirt: 0xf8fafc, hat: 0xffffff, vest: true });
                const worker = createVoxelPerson(animGroup, 4.2, 0, 4.2, { shirt: 0xf97316, hat: 0xfacc15, vest: true });
                dynWorkers.push({ ...eng, axis: 'x', base: -3.5, range: 2.5, speed: 0.025, phase: 0 });
                dynWorkers.push({ ...worker, axis: 'z', base: 2.5, range: 2.5, speed: 0.022, phase: 2.1 });
            } else if (stage === 5) {
                // 交樓紅地氈與金色拱門
                addVoxel(worldGroup, 1.8, 0.08, 3.6, 0xdc2626, 0, 0.04, 4.5);
                addVoxel(worldGroup, 0.3, 2.6, 0.3, 0xfacc15, -1.2, 1.3, 3.3);
                addVoxel(worldGroup, 0.3, 2.6, 0.3, 0xfacc15, 1.2, 1.3, 3.3);
                addVoxel(worldGroup, 3.0, 0.45, 0.4, 0xef4444, 0, 2.6, 3.3);

                // 西裝金色安全帽工程師 & 業主面對面交接鑰匙/合約！
                const boss = createVoxelPerson(animGroup, -0.75, 0, 5.2, { shirt: 0x0f172a, pants: 0x0f172a, hat: 0xfacc15, vest: false });
                boss.group.rotation.y = Math.PI / 2;
                const client = createVoxelPerson(animGroup, 0.75, 0, 5.2, { shirt: 0x2563eb, pants: 0x1e293b, hat: null, vest: false });
                client.group.rotation.y = -Math.PI / 2;
                addVoxel(animGroup, 0.55, 0.25, 0.25, 0xfacc15, 0, 1.2, 5.2);
            }
        }

        function animateCanvas() {
            requestAnimationFrame(animateCanvas);
            if (!renderer || !scene || !camera) return;
            tick++;

            // 緩慢自動微轉展示 3D 立體感 (唔拖曳時)
            if (!isDragging) {
                camAngleY += 0.0025;
            }
            camera.position.x = Math.sin(camAngleY) * Math.cos(camAngleX) * camDist;
            camera.position.y = Math.sin(camAngleX) * camDist + 2.5;
            camera.position.z = Math.cos(camAngleY) * Math.cos(camAngleX) * camDist;
            camera.lookAt(0, 3.2, 0);

            // 白雲緩慢飄過
            dynClouds.forEach(c => {
                c.position.x += 0.015;
                if (c.position.x > 14) c.position.x = -14;
            });

            // 1. 落葉飄舞 (Stage 1)
            dynLeaves.forEach(lf => {
                lf.mesh.position.x += lf.speed;
                if (lf.mesh.position.x > 7.5) lf.mesh.position.x = -7.5;
                lf.mesh.position.y = 1.6 + Math.sin(tick * 0.04 + lf.phase) * 1.1;
                lf.mesh.rotation.x += 0.04;
                lf.mesh.rotation.y += 0.05;
            });

            // 2. 小麻雀跳動 (Stage 1)
            if (dynBird) {
                dynBird.position.y = Math.abs(Math.sin(tick * 0.14)) * 0.35;
                dynBird.position.x = 0.5 + Math.sin(tick * 0.025) * 1.8;
                dynBird.rotation.y = Math.cos(tick * 0.025) >= 0 ? Math.PI / 2 : -Math.PI / 2;
            }

            // 3. 地盤工人/工程師行嚟行去擺動手腳
            dynWorkers.forEach(w => {
                const wave = Math.sin(tick * w.speed + w.phase);
                const dir = Math.cos(tick * w.speed + w.phase);
                if (w.axis === 'x') {
                    w.group.position.x = w.base + wave * w.range;
                    w.group.rotation.y = dir >= 0 ? Math.PI / 2 : -Math.PI / 2;
                } else {
                    w.group.position.z = w.base + wave * w.range;
                    w.group.rotation.y = dir >= 0 ? 0 : Math.PI;
                }
                const swing = Math.sin(tick * 0.22 + w.phase) * 0.55;
                w.legL.rotation.x = swing;
                w.legR.rotation.x = -swing;
                w.armL.rotation.x = -swing * 0.7;
                w.armR.rotation.x = swing * 0.7;
            });

            // 4. 田螺車滾筒旋轉
            if (dynDrum) dynDrum.rotation.z += 0.045;

            // 5. 天秤吊鉤上下郁動
            if (dynCraneHook) {
                dynCraneHook.position.y += Math.sin(tick * 0.04) * 0.015;
            }

            // 6. 冷卻水塔風扇旋轉
            if (dynCoolingFan) dynCoolingFan.rotation.y += 0.22;

            // 7. 避雷針閃燈
            if (dynBeacon) {
                dynBeacon.visible = Math.floor(tick / 18) % 2 === 0;
            }

            // 8. 觀光升降機上下穿梭
            if (dynLiftCar) {
                const maxH = dynLiftCar.userData.maxH || 6;
                dynLiftCar.position.y = 0.8 + ((Math.sin(tick * 0.028) + 1) / 2) * (maxH - 0.8);
            }

            // 9. Stage 5 交樓煙花爆開
            if (lastStageKey.startsWith('5-')) {
                if (tick % 42 === 0) {
                    const fx = (Math.random() - 0.5) * 10;
                    const fy = 9.5 + Math.random() * 4;
                    const fz = (Math.random() - 0.5) * 8;
                    const cols = [0xfacc15, 0xf43f5e, 0x38bdf8, 0x34d399];
                    const c = cols[Math.floor(Math.random() * cols.length)];
                    for (let i = 0; i < 16; i++) {
                        const p = addVoxel(animGroup, 0.25, 0.25, 0.25, c, fx, fy, fz, c);
                        dynFireworks.push({
                            mesh: p,
                            vx: (Math.random() - 0.5) * 0.24,
                            vy: (Math.random() - 0.2) * 0.24,
                            vz: (Math.random() - 0.5) * 0.24,
                            life: 42
                        });
                    }
                }
                for (let i = dynFireworks.length - 1; i >= 0; i--) {
                    const fw = dynFireworks[i];
                    fw.mesh.position.x += fw.vx;
                    fw.mesh.position.y += fw.vy;
                    fw.mesh.position.z += fw.vz;
                    fw.vy -= 0.006;
                    fw.life--;
                    if (fw.life <= 0) {
                        animGroup.remove(fw.mesh);
                        dynFireworks.splice(i, 1);
                    }
                }
            }

            renderer.render(scene, camera);
        }

        // ==========================================
        // 9. 匯出、備份與輔助工具
        // ==========================================
        function escapeHtml(str) {
            return String(str).replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
        }

        function copyCurrentSection() {
            const ta = document.getElementById('editor-textarea');
            ta.select();
            document.execCommand('copy');
            showCustomAlert('已複製', `Comp ${appState.currentComp} 文章內容已複製到剪貼簿。`);
        }

        function exportReport() {
            let out = `IMechE Professional Review Report Draft\nTotal Words: ${getTotalWords()}\n========================================\n\n`;
            for (const k of ['A', 'B', 'C', 'D', 'E']) {
                const info = compResources[k];
                out += `### ${info.compLabel}: ${info.title} (${countWords(appState.sections[k])} words) ###\n\n`;
                out += (appState.sections[k] || '[未填寫]') + `\n\n----------------------------------------\n\n`;
            }
            const blob = new Blob([out], { type: 'text/plain;charset=utf-8' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = `IMechE_Report_${new Date().toISOString().slice(0, 10)}.txt`;
            a.click();
        }

        function downloadSaveFile() {
            const blob = new Blob([JSON.stringify(appState, null, 2)], { type: 'application/json' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = `IMechE_Record_Backup_${new Date().toISOString().slice(0, 10)}.json`;
            a.click();
        }

        function uploadSaveFile(e) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function (ev) {
                try {
                    const data = JSON.parse(ev.target.result);
                    if (data && data.sections) {
                        appState = { ...appState, ...data };
                        saveToStorage();
                        switchPhase(appState.phase || 1, false);
                        switchCompTab(appState.currentComp || 'A', false);
                        renderAll();
                        showCustomAlert('載入成功', '個人 Record 同文章內容已成功還原！');
                    }
                } catch (err) {
                    showCustomAlert('載入失敗', '檔案格式不正確，請揀選正確嘅備份檔。');
                }
            };
            reader.readAsText(file);
            e.target.value = '';
        }

        function openSettingsModal() {
            document.getElementById('target-words-input').value = appState.targetWords;
            document.getElementById('settings-modal').classList.remove('hidden');
            document.getElementById('settings-modal').classList.add('flex');
        }

        function closeSettingsModal() {
            document.getElementById('settings-modal').classList.add('hidden');
            document.getElementById('settings-modal').classList.remove('flex');
        }

        function saveSettings() {
            const val = parseInt(document.getElementById('target-words-input').value, 10);
            if (val && val >= 200) {
                appState.targetWords = val;
                saveToStorage();
                updateStatsAndResult();
                closeSettingsModal();
            }
        }

        function showCustomAlert(title, body) {
            document.getElementById('alert-title').textContent = title;
            document.getElementById('alert-body').textContent = body;
            document.getElementById('custom-alert-modal').classList.remove('hidden');
            document.getElementById('custom-alert-modal').classList.add('flex');
        }

        function closeCustomAlert() {
            document.getElementById('custom-alert-modal').classList.add('hidden');
            document.getElementById('custom-alert-modal').classList.remove('flex');
        }
    </script>
</body>
</html>