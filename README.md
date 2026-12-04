<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>分數應用題大挑戰</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans TC', sans-serif;
            background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
            min-height: 100vh;
            user-select: none;
        }
        /* 分數顯示樣式 */
        .fraction {
            display: inline-flex;
            flex-direction: column;
            align-items: center;
            vertical-align: middle;
            margin: 0 4px;
            font-weight: 700;
            line-height: 1.1;
        }
        .fraction .num {
            border-bottom: 2px solid currentColor;
            padding: 0 4px;
        }
        .fraction .den {
            padding: 0 4px;
        }
        .mixed-num {
            display: inline-flex;
            align-items: center;
            vertical-align: middle;
            font-weight: 700;
        }
        /* 畫布樣式 */
        #scratchpad {
            touch-action: none;
            cursor: crosshair;
            background-image: radial-gradient(#cbd5e1 1px, transparent 1px);
            background-size: 20px 20px;
        }
        /* 動畫效果 */
        @keyframes popIn {
            0% { transform: scale(0.8); opacity: 0; }
            70% { transform: scale(1.05); opacity: 1; }
            100% { transform: scale(1); opacity: 1; }
        }
        .animate-pop {
            animation: popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }
        /* 按鈕立體感 */
        .btn-3d {
            transition: all 0.15s ease;
            box-shadow: 0 4px 0 rgba(0, 0, 0, 0.15);
        }
        .btn-3d:active {
            transform: translateY(3px);
            box-shadow: 0 1px 0 rgba(0, 0, 0, 0.15);
        }
        /* 趣味互動動畫 */
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-6px); }
        }
        .animate-float {
            animation: floatSlow 2.6s ease-in-out infinite;
        }
        @keyframes wiggle {
            0%, 100% { transform: rotate(0deg); }
            25% { transform: rotate(-8deg); }
            75% { transform: rotate(8deg); }
        }
        .animate-wiggle {
            animation: wiggle 0.5s ease-in-out 2;
        }
        @keyframes pulseGlow {
            0%, 100% { box-shadow: 0 0 0 0 rgba(245, 158, 11, 0.5); }
            50% { box-shadow: 0 0 0 10px rgba(245, 158, 11, 0); }
        }
        .combo-glow {
            animation: pulseGlow 1.5s infinite;
        }
    </style>
</head>
<body class="p-3 sm:p-6 flex flex-col items-center justify-center text-slate-800">

    <!-- 慶祝彩帶灑花畫布 -->
    <canvas id="confettiCanvas" class="fixed inset-0 pointer-events-none z-50 w-full h-full"></canvas>

    <!-- 主容器 -->
    <div id="app" class="w-full max-w-4xl bg-white rounded-3xl shadow-xl border-4 border-sky-200 overflow-hidden">
        
        <!-- 學校與課程資訊版頭 -->
        <div class="bg-sky-900 text-sky-50 px-4 sm:px-6 py-2.5 flex flex-wrap justify-between items-center gap-2 text-xs sm:text-sm border-b border-sky-700/60">
            <div class="flex items-center gap-2 font-bold tracking-wide">
                <span class="text-base sm:text-lg">🏫</span>
                <span class="text-amber-300 font-black">佛教林炳炎紀念學校</span>
            </div>
            <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
                <span class="bg-sky-800 border border-sky-600/80 px-2.5 py-0.5 rounded-full font-bold">🎓 級別：五年級</span>
                <span class="bg-sky-800 border border-sky-600/80 px-2.5 py-0.5 rounded-full font-bold">📖 課次：分數運算單元</span>
                <span class="bg-amber-400 text-sky-950 px-2.5 py-0.5 rounded-full font-black">📝 課題：分數應用題</span>
            </div>
        </div>

        <!-- 頂部標題欄 -->
        <header class="bg-gradient-to-r from-sky-500 via-blue-500 to-indigo-600 text-white p-4 sm:p-6 flex flex-wrap justify-between items-center gap-3">
            <div class="flex items-center gap-3">
                <span class="text-3xl sm:text-4xl animate-float inline-block">🦉</span>
                <div>
                    <h1 class="text-xl sm:text-2xl font-black tracking-wide drop-shadow-sm">分數應用題大挑戰</h1>
                    <p class="text-xs sm:text-sm text-sky-100">列算式、動手算、儲星星成為分數小博士！</p>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <!-- 累計星星顯示 -->
                <div class="bg-amber-400/95 text-amber-950 px-3 py-1.5 rounded-xl font-black text-sm shadow flex items-center gap-1">
                    <span>⭐</span> <span id="totalStarsDisplay">0</span>
                </div>
                <!-- 音效開關 -->
                <button id="soundToggleBtn" onclick="toggleSound()" class="bg-white/20 hover:bg-white/30 text-white px-3 py-1.5 rounded-xl font-bold text-sm transition flex items-center gap-1" title="開關遊戲音效">
                    <span id="soundIcon">🔊</span>
                </button>
                <button id="homeBtn" onclick="goHome()" class="hidden bg-white/20 hover:bg-white/30 text-white px-3.5 py-1.5 rounded-xl font-bold text-sm transition flex items-center gap-1">
                    <span>🏠</span> 返回選關
                </button>
            </div>
        </header>

        <!-- 畫面 1：關卡選擇首頁 -->
        <main id="menuScreen" class="p-6 sm:p-10">
            <!-- 趣味導言小精靈 -->
            <div class="bg-gradient-to-r from-amber-50 to-sky-50 border-2 border-amber-200 rounded-2xl p-4 mb-7 flex items-center gap-4 shadow-sm">
                <div class="text-4xl sm:text-5xl animate-float shrink-0">🦉</div>
                <div>
                    <div class="font-black text-amber-900 text-base sm:text-lg">歡迎來到分數冒險王國！</div>
                    <p class="text-slate-600 text-xs sm:text-sm mt-0.5">每關共有 5 題，答對可獲 ⭐ 星星和 🔥 連勝加分；答錯 3 題或以上需要重新挑戰喔！準備好就揀一關出發啦！</p>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- 第一關 -->
                <div onclick="startLevel(1)" class="cursor-pointer group bg-emerald-50 hover:bg-emerald-100 border-3 border-emerald-300 rounded-2xl p-6 transition transform hover:-translate-y-1.5 shadow-md flex flex-col justify-between relative overflow-hidden">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="w-14 h-14 bg-emerald-500 text-white rounded-2xl flex items-center justify-center text-3xl shadow-sm group-hover:scale-110 transition">🌲</div>
                            <span id="badge-level-1" class="text-xs font-black px-2.5 py-1 rounded-full bg-white/80 text-emerald-700 border border-emerald-200">未通關</span>
                        </div>
                        <h3 class="text-xl font-bold text-emerald-900 mb-2">第一關：加減森林營</h3>
                        <p class="text-sm text-emerald-700 leading-relaxed">練習分數加法、減法及加減混合應用題。計算時要注意通分和約簡至最簡分數！</p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-emerald-200 flex justify-between items-center text-emerald-800 font-bold text-sm">
                        <span>共 5 題</span>
                        <span class="bg-emerald-500 text-white px-3 py-1 rounded-lg group-hover:bg-emerald-600 transition">出發冒險 →</span>
                    </div>
                </div>

                <!-- 第二關 -->
                <div onclick="startLevel(2)" class="cursor-pointer group bg-amber-50 hover:bg-amber-100 border-3 border-amber-300 rounded-2xl p-6 transition transform hover:-translate-y-1.5 shadow-md flex flex-col justify-between relative overflow-hidden">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="w-14 h-14 bg-amber-500 text-white rounded-2xl flex items-center justify-center text-3xl shadow-sm group-hover:scale-110 transition">🚂</div>
                            <span id="badge-level-2" class="text-xs font-black px-2.5 py-1 rounded-full bg-white/80 text-amber-700 border border-amber-200">未通關</span>
                        </div>
                        <h3 class="text-xl font-bold text-amber-900 mb-2">第二關：乘法特快車</h3>
                        <p class="text-sm text-amber-700 leading-relaxed">練習分數與整數相乘、分數與分數相乘的應用題。記得先約簡再計算會更方便！</p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-amber-200 flex justify-between items-center text-amber-800 font-bold text-sm">
                        <span>共 5 題</span>
                        <span class="bg-amber-500 text-white px-3 py-1 rounded-lg group-hover:bg-amber-600 transition">出發冒險 →</span>
                    </div>
                </div>

                <!-- 第三關 -->
                <div onclick="startLevel(3)" class="cursor-pointer group bg-purple-50 hover:bg-purple-100 border-3 border-purple-300 rounded-2xl p-6 transition transform hover:-translate-y-1.5 shadow-md flex flex-col justify-between relative overflow-hidden">
                    <div>
                        <div class="flex justify-between items-start mb-4">
                            <div class="w-14 h-14 bg-purple-600 text-white rounded-2xl flex items-center justify-center text-3xl shadow-sm group-hover:scale-110 transition">🏰</div>
                            <span id="badge-level-3" class="text-xs font-black px-2.5 py-1 rounded-full bg-white/80 text-purple-700 border border-purple-200">未通關</span>
                        </div>
                        <h3 class="text-xl font-bold text-purple-900 mb-2">第三關：終極魔法城</h3>
                        <p class="text-sm text-purple-700 leading-relaxed">結合「分數加減」與「分數乘法」的綜合大考驗，考驗你的細心度！</p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-purple-200 flex justify-between items-center text-purple-800 font-bold text-sm">
                        <span>共 5 題</span>
                        <span class="bg-purple-600 text-white px-3 py-1 rounded-lg group-hover:bg-purple-700 transition">出發冒險 →</span>
                    </div>
                </div>
            </div>
        </main>

        <!-- 畫面 2：作答區 -->
        <section id="gameScreen" class="hidden p-4 sm:p-8">
            <!-- 進度與狀態列 -->
            <div class="flex flex-wrap justify-between items-center mb-4 gap-3 bg-slate-100 p-3.5 rounded-2xl border border-slate-200">
                <div class="flex items-center gap-2.5">
                    <span id="levelBadge" class="bg-sky-600 text-white px-3 py-1 rounded-xl font-bold text-sm shadow-sm">第一關</span>
                    <span class="font-bold text-slate-700 text-sm sm:text-base">第 <span id="qIndexDisplay" class="text-sky-600 text-xl font-black">1</span> / 5 題</span>
                    <!-- 連勝火焰徽章 -->
                    <span id="streakBadge" class="hidden bg-gradient-to-r from-orange-500 to-amber-500 text-white px-2.5 py-0.5 rounded-full text-xs font-black shadow combo-glow">
                        🔥 <span id="streakCount">0</span> 連勝！
                    </span>
                </div>
                <!-- 5 步冒險進度點 -->
                <div id="progressDots" class="flex items-center gap-1.5">
                    <!-- 動態生成 5 個進度泡泡 -->
                </div>
                <div class="flex items-center gap-3 text-sm font-bold">
                    <span class="text-emerald-600">✅ <span id="correctCountDisplay">0</span></span>
                    <span class="text-rose-600">❌ <span id="wrongCountDisplay">0</span></span>
                </div>
            </div>

            <!-- 小精靈即時打氣欄 -->
            <div class="flex items-center gap-3 mb-4 bg-amber-50/90 border border-amber-200 rounded-2xl px-4 py-2.5">
                <div id="mascotAvatar" class="text-3xl shrink-0 transition-transform">🦉</div>
                <p id="mascotSpeech" class="text-sm font-bold text-amber-900">細心讀清楚題目與單位，在左邊草稿板畫圖或通分會更易算喔！</p>
            </div>

            <!-- 題目卡片 -->
            <div class="bg-sky-50 border-2 border-sky-200 rounded-2xl p-5 sm:p-6 mb-6 shadow-sm">
                <div class="flex items-start gap-3">
                    <span class="bg-sky-500 text-white font-bold px-2.5 py-1 rounded-lg text-sm shrink-0 mt-0.5">題目</span>
                    <p id="questionText" class="text-lg sm:text-xl font-medium text-slate-800 leading-loose"></p>
                </div>
            </div>

            <!-- 兩欄式作答區：左邊手寫計算紙，右邊列式與答案輸入 -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                
                <!-- 手寫計算草稿板 (佔 7 欄) -->
                <div class="lg:col-span-7 flex flex-col">
                    <div class="flex justify-between items-center mb-2">
                        <label class="font-bold text-slate-700 flex items-center gap-1.5">
                            <span>✍️</span> 計算過程手寫區（可用滑鼠或手指書寫）
                        </label>
                        <div class="flex gap-1.5">
                            <button type="button" onclick="setPenColor('#1e293b')" class="w-6 h-6 rounded-full bg-slate-800 border-2 border-white shadow" title="黑筆"></button>
                            <button type="button" onclick="setPenColor('#2563eb')" class="w-6 h-6 rounded-full bg-blue-600 border-2 border-white shadow" title="藍筆"></button>
                            <button type="button" onclick="setPenColor('#dc2626')" class="w-6 h-6 rounded-full bg-red-600 border-2 border-white shadow" title="紅筆"></button>
                            <button type="button" onclick="toggleEraser()" id="eraserBtn" class="px-2.5 py-0.5 text-xs font-bold bg-slate-200 hover:bg-slate-300 rounded-lg text-slate-700 transition">橡皮擦</button>
                            <button type="button" onclick="clearCanvas()" class="px-2.5 py-0.5 text-xs font-bold bg-rose-100 hover:bg-rose-200 rounded-lg text-rose-700 transition">清空</button>
                        </div>
                    </div>
                        <div class="relative w-full h-64 sm:h-72 border-2 border-dashed border-slate-300 rounded-2xl bg-white overflow-hidden shadow-inner">
                        <canvas id="scratchpad" class="w-full h-full block"></canvas>
                        <div class="absolute bottom-2 right-3 text-xs text-slate-400 pointer-events-none">在此空白處寫下計算過程或約簡步驟</div>
                    </div>
                </div>

                <!-- 列式與答案輸入區 (佔 5 欄) -->
                <div class="lg:col-span-5 flex flex-col justify-between bg-slate-50 p-5 rounded-2xl border border-slate-200">
                    <div class="space-y-5">
                        <!-- 步驟 1：列算式 -->
                        <div>
                            <label class="block font-bold text-slate-700 mb-1.5">
                                <span class="bg-indigo-100 text-indigo-700 px-2 py-0.5 rounded text-xs mr-1">步驟 1</span>
                                列式
                            </label>
                            <input type="text" id="equationInput" placeholder="例如：1/2 + 1/3 或 3/4 × 2" 
                                class="w-full px-3 py-2.5 rounded-xl border-2 border-slate-300 focus:border-sky-500 focus:outline-none text-base font-mono bg-white">
                            <!-- 快捷符號按鈕 -->
                            <div class="flex flex-wrap gap-1.5 mt-2">
                                <button type="button" onclick="insertSymbol('+')" class="px-2.5 py-1 bg-white border border-slate-300 rounded-lg text-sm font-bold hover:bg-slate-100">+</button>
                                <button type="button" onclick="insertSymbol('-')" class="px-2.5 py-1 bg-white border border-slate-300 rounded-lg text-sm font-bold hover:bg-slate-100">-</button>
                                <button type="button" onclick="insertSymbol('×')" class="px-2.5 py-1 bg-white border border-slate-300 rounded-lg text-sm font-bold hover:bg-slate-100">×</button>
                                <button type="button" onclick="insertSymbol('/')" class="px-2.5 py-1 bg-white border border-slate-300 rounded-lg text-sm font-bold hover:bg-slate-100">/ (分數線)</button>
                                <button type="button" onclick="insertSymbol('(')" class="px-2.5 py-1 bg-white border border-slate-300 rounded-lg text-sm font-bold hover:bg-slate-100">(</button>
                                <button type="button" onclick="insertSymbol(')')" class="px-2.5 py-1 bg-white border border-slate-300 rounded-lg text-sm font-bold hover:bg-slate-100">)</button>
                            </div>
                        </div>

                        <!-- 步驟 2：輸入最終答案（支持帶分數/真分數/整數與手寫辨識輔助） -->
                        <div>
                            <div class="flex justify-between items-center mb-1.5">
                                <label class="font-bold text-slate-700">
                                    <span class="bg-indigo-100 text-indigo-700 px-2 py-0.5 rounded text-xs mr-1">步驟 2</span>
                                    計算答案 <span id="unitLabel" class="text-sky-600 font-bold"></span>
                                </label>
                                <button type="button" onclick="openHandwritingModal()" class="text-xs bg-amber-100 hover:bg-amber-200 text-amber-800 font-bold px-2.5 py-1 rounded-lg flex items-center gap-1 transition">
                                    <span>✏️</span> 手寫輸入數字
                                </button>
                            </div>

                            <!-- 分數輸入框組合 -->
                            <div class="flex items-center justify-center gap-3 bg-white p-3 rounded-xl border-2 border-slate-300">
                                <div class="flex flex-col items-center">
                                    <input type="number" id="ansWhole" placeholder="整數" class="w-16 text-center py-2 border border-slate-300 rounded-lg font-bold text-lg focus:border-sky-500 focus:outline-none">
                                    <span class="text-[11px] text-slate-400 mt-1">帶分數整數</span>
                                </div>
                                <div class="flex flex-col items-center gap-1">
                                    <input type="number" id="ansNum" placeholder="分子" class="w-16 text-center py-1.5 border border-slate-300 rounded-lg font-bold text-lg focus:border-sky-500 focus:outline-none">
                                    <div class="w-20 h-0.5 bg-slate-800"></div>
                                    <input type="number" id="ansDen" placeholder="分母" class="w-16 text-center py-1.5 border border-slate-300 rounded-lg font-bold text-lg focus:border-sky-500 focus:outline-none">
                                </div>
                            </div>
                            <p class="text-xs text-slate-500 mt-1.5 text-center">提示：若是整數答案，只需填寫左邊「整數」欄即可；假分數或帶分數皆可！</p>
                        </div>
                    </div>

                    <!-- 提交按鈕 -->
                    <button id="submitBtn" onclick="checkAnswer()" class="mt-6 w-full bg-sky-500 hover:bg-sky-600 text-white font-black text-lg py-3.5 rounded-2xl btn-3d">
                        提交並批改 ✨
                    </button>
                </div>
            </div>

            <!-- 批改結果回饋區 -->
            <div id="feedbackBox" class="hidden mt-6 p-5 rounded-2xl border-2 animate-pop">
                <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
                    <div>
                        <h4 id="feedbackTitle" class="text-xl font-black mb-1"></h4>
                        <div id="feedbackDetail" class="text-sm sm:text-base space-y-1"></div>
                    </div>
                    <button id="nextBtn" onclick="nextQuestion()" class="w-full sm:w-auto bg-slate-800 hover:bg-slate-900 text-white font-bold px-6 py-3 rounded-xl btn-3d shrink-0">
                        下一題 →
                    </button>
                </div>
            </div>
        </section>

        <!-- 畫面 3：結算畫面 -->
        <section id="resultScreen" class="hidden p-8 sm:p-12 text-center">
            <div id="resultIcon" class="text-6xl sm:text-7xl mb-4 animate-bounce">🏆</div>
            <h2 id="resultTitle" class="text-2xl sm:text-3xl font-black mb-2"></h2>
            <p id="resultMessage" class="text-slate-600 text-lg mb-6 max-w-lg mx-auto"></p>

            <div class="inline-flex gap-6 bg-slate-100 px-8 py-4 rounded-2xl mb-8 border border-slate-200">
                <div>
                    <div class="text-xs text-slate-500 font-bold">答對題數</div>
                    <div id="finalCorrect" class="text-3xl font-black text-emerald-600">5</div>
                </div>
                <div class="w-px bg-slate-300"></div>
                <div>
                    <div class="text-xs text-slate-500 font-bold">答錯題數</div>
                    <div id="finalWrong" class="text-3xl font-black text-rose-600">0</div>
                </div>
            </div>

            <div id="resultActions" class="flex flex-wrap justify-center gap-4">
                <!-- 動態生成按鈕 -->
            </div>
        </section>
    </div>

    <!-- 手寫數字輸入彈窗 -->
    <div id="hwModal" class="hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4 z-50">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border-2 border-sky-200 animate-pop">
            <div class="flex justify-between items-center mb-3">
                <h3 class="text-lg font-black text-slate-800">✏️ 手寫輸入答案數字</h3>
                <button onclick="closeHandwritingModal()" class="text-slate-400 hover:text-slate-700 font-bold text-xl">✕</button>
            </div>
            <p class="text-xs text-slate-500 mb-3">先選擇要填入的位置，再於下方框內手寫數字（0-9），系統會自動辨識填入！</p>
            
            <!-- 選擇目標欄位 -->
            <div class="grid grid-cols-3 gap-2 mb-3">
                <button type="button" onclick="selectHwTarget('ansWhole')" id="btn-ansWhole" class="hw-target-btn py-2 rounded-xl border-2 border-slate-200 font-bold text-sm">整數部分</button>
                <button type="button" onclick="selectHwTarget('ansNum')" id="btn-ansNum" class="hw-target-btn py-2 rounded-xl border-2 border-sky-500 bg-sky-50 text-sky-700 font-bold text-sm">分子</button>
                <button type="button" onclick="selectHwTarget('ansDen')" id="btn-ansDen" class="hw-target-btn py-2 rounded-xl border-2 border-slate-200 font-bold text-sm">分母</button>
            </div>

            <!-- 手寫辨識畫布 -->
            <div class="relative w-full h-48 border-2 border-sky-300 rounded-2xl bg-slate-50 overflow-hidden mb-3">
                <canvas id="hwCanvas" class="w-full h-full block touch-none cursor-crosshair"></canvas>
                <span class="absolute top-2 left-3 text-xs text-slate-400 pointer-events-none">請在此寫出單一數字 (0~9)</span>
            </div>

            <div class="flex justify-between items-center gap-2">
                <button type="button" onclick="clearHwCanvas()" class="px-4 py-2 bg-slate-200 hover:bg-slate-300 rounded-xl font-bold text-sm text-slate-700">清除重寫</button>
                <div class="flex gap-2">
                    <button type="button" onclick="recognizeDigit()" class="px-5 py-2 bg-sky-500 hover:bg-sky-600 text-white rounded-xl font-bold text-sm shadow">辨識並填入</button>
                    <button type="button" onclick="closeHandwritingModal()" class="px-4 py-2 bg-emerald-500 hover:bg-emerald-600 text-white rounded-xl font-bold text-sm shadow">完成</button>
                </div>
            </div>
            <div id="hwStatus" class="text-center text-xs font-bold text-sky-600 mt-2 h-4"></div>
        </div>
    </div>

    <script>
        // ================= 題庫資料 (香港小學數學課程語言及單位，每關 15 題) =================
        // 每關準備豐富題庫，每次挑戰抽取 5 題
        const questionBank = {
            // 第一關：分數加、減或加減混合應用題 (15 題)
            1: [
                {
                    text: "媽媽買了一瓶果汁，哥哥喝了 {1/4} 瓶，妹妹喝了 {2/5} 瓶，兩人共喝了果汁多少瓶？",
                    validEquations: ["1/4+2/5", "2/5+1/4"],
                    sampleEq: "1/4 + 2/5",
                    ansNum: 13, ansDen: 20, unit: "瓶",
                    explanation: "通分母為 20：1/4 = 5/20，2/5 = 8/20，相加得 13/20 瓶。"
                },
                {
                    text: "一條絲帶長 {7/8} 米，包裝禮物用去 {1/2} 米，還餘下絲帶多少米？",
                    validEquations: ["7/8-1/2"],
                    sampleEq: "7/8 - 1/2",
                    ansNum: 3, ansDen: 8, unit: "米",
                    explanation: "1/2 = 4/8，7/8 - 4/8 = 3/8 米。"
                },
                {
                    text: "水壺裏原有水 {5/6} 升，小華喝了 {1/3} 升後，再倒入 {1/4} 升，現在水壺裏有水多少升？",
                    validEquations: ["5/6-1/3+1/4", "5/6+1/4-1/3"],
                    sampleEq: "5/6 - 1/3 + 1/4",
                    ansNum: 3, ansDen: 4, unit: "升",
                    explanation: "通分母為 12：10/12 - 4/12 + 3/12 = 9/12，約簡後為 3/4 升。"
                },
                {
                    text: "一袋米重 {1 1/2} 公斤，吃去 {3/4} 公斤，還餘下米多少公斤？",
                    validEquations: ["1 1/2-3/4", "3/2-3/4", "1+1/2-3/4"],
                    sampleEq: "1 1/2 - 3/4",
                    ansNum: 3, ansDen: 4, unit: "公斤",
                    explanation: "1 1/2 = 6/4，6/4 - 3/4 = 3/4 公斤。"
                },
                {
                    text: "花圃種花的面積佔 {3/5} 平方米，種草的面積比種花多 {1/10} 平方米，種草的面積是多少平方米？",
                    validEquations: ["3/5+1/10", "1/10+3/5"],
                    sampleEq: "3/5 + 1/10",
                    ansNum: 7, ansDen: 10, unit: "平方米",
                    explanation: "3/5 = 6/10，6/10 + 1/10 = 7/10 平方米。"
                },
                {
                    text: "一本故事書，小明昨天看了全書的 {2/9}，今天看了全書的 {1/3}，還餘下全書的幾分之幾未看？",
                    validEquations: ["1-2/9-1/3", "1-(2/9+1/3)", "1-(1/3+2/9)"],
                    sampleEq: "1 - 2/9 - 1/3",
                    ansNum: 4, ansDen: 9, unit: "",
                    explanation: "1 - 2/9 - 3/9 = 4/9。"
                },
                {
                    text: "紅繩長 {2/3} 米，綠繩長 {3/4} 米，兩條繩子共長多少米？",
                    validEquations: ["2/3+3/4", "3/4+2/3"],
                    sampleEq: "2/3 + 3/4",
                    ansNum: 17, ansDen: 12, unit: "米",
                    explanation: "8/12 + 9/12 = 17/12（或 1 5/12）米。"
                },
                {
                    text: "西瓜一個重 {2 3/5} 公斤，密瓜一個重 {1 7/10} 公斤，西瓜比密瓜重多少公斤？",
                    validEquations: ["2 3/5-1 7/10", "13/5-17/10"],
                    sampleEq: "2 3/5 - 1 7/10",
                    ansNum: 9, ansDen: 10, unit: "公斤",
                    explanation: "2 6/10 - 1 7/10 = 1 16/10 - 1 7/10 = 9/10 公斤。"
                },
                {
                    text: "一盒積木，弟弟玩了 {1/6} 小時，比哥哥少玩了 {5/12} 小時，哥哥玩了積木多少小時？",
                    validEquations: ["1/6+5/12", "5/12+1/6"],
                    sampleEq: "1/6 + 5/12",
                    ansNum: 7, ansDen: 12, unit: "小時",
                    explanation: "2/12 + 5/12 = 7/12 小時。"
                },
                {
                    text: "爸爸駕車從甲地到乙地，第一小時行了全程的 {3/8}，第二小時行了全程的 {5/12}，兩小時共行了全程的幾分之幾？",
                    validEquations: ["3/8+5/12", "5/12+3/8"],
                    sampleEq: "3/8 + 5/12",
                    ansNum: 19, ansDen: 24, unit: "",
                    explanation: "通分母為 24：9/24 + 10/24 = 19/24。"
                },
                {
                    text: "媽媽買了 {1 3/4} 公斤蘋果和 {2 1/6} 公斤橙，媽媽共買了水果多少公斤？",
                    validEquations: ["1 3/4+2 1/6", "2 1/6+1 3/4"],
                    sampleEq: "1 3/4 + 2 1/6",
                    ansNum: 47, ansDen: 12, unit: "公斤",
                    explanation: "1 9/12 + 2 2/12 = 3 11/12（或 47/12）公斤。"
                },
                {
                    text: "一瓶花生油有 {2} 升，上星期用去 {3/5} 升，這星期用去 {3/4} 升，還餘下花生油多少升？",
                    validEquations: ["2-3/5-3/4", "2-(3/5+3/4)"],
                    sampleEq: "2 - 3/5 - 3/4",
                    ansNum: 13, ansDen: 20, unit: "升",
                    explanation: "2 - 12/20 - 15/20 = 40/20 - 27/20 = 13/20 升。"
                },
                {
                    text: "小玲做手工用去 {2/3} 張色紙，小美比小玲多用去 {1/4} 張，兩人共用去色紙多少張？",
                    validEquations: ["2/3+2/3+1/4", "2/3+(2/3+1/4)"],
                    sampleEq: "2/3 + 2/3 + 1/4",
                    ansNum: 19, ansDen: 12, unit: "張",
                    explanation: "小美用去 2/3 + 1/4 = 11/12 張，兩人共用去 8/12 + 11/12 = 19/12（或 1 7/12）張。"
                },
                {
                    text: "一條竹竿長 {3 1/5} 米，插入泥土的部分長 {4/5} 米，露出泥土的部分長多少米？",
                    validEquations: ["3 1/5-4/5", "16/5-4/5"],
                    sampleEq: "3 1/5 - 4/5",
                    ansNum: 12, ansDen: 5, unit: "米",
                    explanation: "3 1/5 - 4/5 = 2 6/5 - 4/5 = 2 2/5（或 12/5）米。"
                },
                {
                    text: "六年級學生參加興趣班，參加繪畫班的佔 {2/5}，參加書法班的佔 {3/10}，其餘的參加棋藝班，參加棋藝班的佔幾分之幾？",
                    validEquations: ["1-2/5-3/10", "1-(2/5+3/10)"],
                    sampleEq: "1 - 2/5 - 3/10",
                    ansNum: 3, ansDen: 10, unit: "",
                    explanation: "1 - 4/10 - 3/10 = 3/10。"
                }
            ],
            // 第二關：分數乘法 (15 題)
            2: [
                {
                    text: "一盒朱古力有 24 粒，小美吃了這盒朱古力的 {3/8}，她吃了朱古力多少粒？",
                    validEquations: ["24*3/8", "3/8*24"],
                    sampleEq: "24 × 3/8",
                    ansNum: 9, ansDen: 1, unit: "粒",
                    explanation: "24 × 3/8 = 3 × 3 = 9 粒。"
                },
                {
                    text: "一塊長方形木板長 {4/5} 米，闊 {3/4} 米，這塊木板的面積是多少平方米？",
                    validEquations: ["4/5*3/4", "3/4*4/5"],
                    sampleEq: "4/5 × 3/4",
                    ansNum: 3, ansDen: 5, unit: "平方米",
                    explanation: "4/5 × 3/4，分子與分母的 4 約簡後得 3/5 平方米。"
                },
                {
                    text: "一盒鮮奶有 {9/10} 升，爸爸早餐喝了這盒鮮奶的 {2/3}，爸爸喝了鮮奶多少升？",
                    validEquations: ["9/10*2/3", "2/3*9/10"],
                    sampleEq: "9/10 × 2/3",
                    ansNum: 3, ansDen: 5, unit: "升",
                    explanation: "9/10 × 2/3，約簡後得 3/5 升。"
                },
                {
                    text: "私家車平均每小時可行駛 {60} 公里，行駛了 {2/5} 小時，共行駛了多少公里？",
                    validEquations: ["60*2/5", "2/5*60"],
                    sampleEq: "60 × 2/5",
                    ansNum: 24, ansDen: 1, unit: "公里",
                    explanation: "60 × 2/5 = 12 × 2 = 24 公里。"
                },
                {
                    text: "一包糖果重 {1 1/4} 公斤，買了 {4/5} 包，共重多少公斤？",
                    validEquations: ["1 1/4*4/5", "5/4*4/5", "4/5*1 1/4", "4/5*5/4"],
                    sampleEq: "1 1/4 × 4/5",
                    ansNum: 1, ansDen: 1, unit: "公斤",
                    explanation: "1 1/4 = 5/4，5/4 × 4/5 = 1 公斤。"
                },
                {
                    text: "五年級有學生 120 人，其中 {3/10} 參加了田徑隊，參加田徑隊的學生有多少人？",
                    validEquations: ["120*3/10", "3/10*120"],
                    sampleEq: "120 × 3/10",
                    ansNum: 36, ansDen: 1, unit: "人",
                    explanation: "120 × 3/10 = 12 × 3 = 36 人。"
                },
                {
                    text: "正方形花圃的邊長是 {3/4} 米，這個花圃的周界是多少米？",
                    validEquations: ["3/4*4", "4*3/4"],
                    sampleEq: "3/4 × 4",
                    ansNum: 3, ansDen: 1, unit: "米",
                    explanation: "正方形周界 = 邊長 × 4 = 3/4 × 4 = 3 米。"
                },
                {
                    text: "一瓶豆漿有 {7/8} 升，妹妹喝了 {4/7} 瓶，她喝了豆漿多少升？",
                    validEquations: ["7/8*4/7", "4/7*7/8"],
                    sampleEq: "7/8 × 4/7",
                    ansNum: 1, ansDen: 2, unit: "升",
                    explanation: "7/8 × 4/7，7 和 7 約簡，4 和 8 約簡，得 1/2 升。"
                },
                {
                    text: "圖書館有故事書 450 本，科技書的數量是故事書的 {4/9}，科技書有多少本？",
                    validEquations: ["450*4/9", "4/9*450"],
                    sampleEq: "450 × 4/9",
                    ansNum: 200, ansDen: 1, unit: "本",
                    explanation: "450 × 4/9 = 50 × 4 = 200 本。"
                },
                {
                    text: "一袋麵粉重 {3 1/3} 公斤，做麵包用去了 {3/5} 袋，用去了麵粉多少公斤？",
                    validEquations: ["3 1/3*3/5", "10/3*3/5", "3/5*3 1/3"],
                    sampleEq: "3 1/3 × 3/5",
                    ansNum: 2, ansDen: 1, unit: "公斤",
                    explanation: "3 1/3 = 10/3，10/3 × 3/5 = 2 公斤。"
                },
                {
                    text: "小強每天溫習 {1 1/2} 小時，一星期（7 天）共溫習多少小時？",
                    validEquations: ["1 1/2*7", "3/2*7", "7*1 1/2"],
                    sampleEq: "1 1/2 × 7",
                    ansNum: 21, ansDen: 2, unit: "小時",
                    explanation: "3/2 × 7 = 21/2（或 10 1/2）小時。"
                },
                {
                    text: "一塊平行四邊形草地，底是 {2 2/5} 米，高是 {5/6} 米，草地的面積是多少平方米？",
                    validEquations: ["2 2/5*5/6", "12/5*5/6", "5/6*2 2/5"],
                    sampleEq: "2 2/5 × 5/6",
                    ansNum: 2, ansDen: 1, unit: "平方米",
                    explanation: "2 2/5 = 12/5，12/5 × 5/6 = 2 平方米。"
                },
                {
                    text: "水果店有 84 個雪梨，上午賣出了 {5/12}，上午賣出了雪梨多少個？",
                    validEquations: ["84*5/12", "5/12*84"],
                    sampleEq: "84 × 5/12",
                    ansNum: 35, ansDen: 1, unit: "個",
                    explanation: "84 × 5/12 = 7 × 5 = 35 個。"
                },
                {
                    text: "一條絲帶長 {5/6} 米，做蝴蝶結用去這條絲帶的 {3/10}，做蝴蝶結用去絲帶多少米？",
                    validEquations: ["5/6*3/10", "3/10*5/6"],
                    sampleEq: "5/6 × 3/10",
                    ansNum: 1, ansDen: 4, unit: "米",
                    explanation: "5/6 × 3/10，約簡後得 1/4 米。"
                },
                {
                    text: "陳先生每月的薪金是 24000 元，他把薪金的 {3/8} 儲蓄起來，他每月儲蓄多少元？",
                    validEquations: ["24000*3/8", "3/8*24000"],
                    sampleEq: "24000 × 3/8",
                    ansNum: 9000, ansDen: 1, unit: "元",
                    explanation: "24000 × 3/8 = 3000 × 3 = 9000 元。"
                }
            ],
            // 第三關：綜合關卡 (包含加減與乘法，15 題)
            3: [
                {
                    text: "一桶食油有 15 升，第一次用去 {1/3} 桶，第二次用去 {2/5} 桶，兩次共用去食油多少升？",
                    validEquations: ["15*(1/3+2/5)", "15*1/3+15*2/5", "(1/3+2/5)*15"],
                    sampleEq: "15 × (1/3 + 2/5)",
                    ansNum: 11, ansDen: 1, unit: "升",
                    explanation: "第一次用去 5 升，第二次用去 6 升，共 5 + 6 = 11 升。"
                },
                {
                    text: "一條公路全長 36 公里，工程隊第一星期修了全長的 {1/4}，第二星期修了全長的 {1/3}，還餘下多少公里未修？",
                    validEquations: ["36*(1-1/4-1/3)", "36-36*1/4-36*1/3", "36*(1-(1/4+1/3))"],
                    sampleEq: "36 × (1 - 1/4 - 1/3)",
                    ansNum: 15, ansDen: 1, unit: "公里",
                    explanation: "第一星期修 9 公里，第二星期修 12 公里，餘下 36 - 9 - 12 = 15 公里。"
                },
                {
                    text: "橙汁每瓶 {4/5} 升，檸檬茶每瓶 {3/4} 升，各買 2 瓶，共有飲品多少升？",
                    validEquations: ["(4/5+3/4)*2", "2*(4/5+3/4)", "4/5*2+3/4*2"],
                    sampleEq: "(4/5 + 3/4) × 2",
                    ansNum: 31, ansDen: 10, unit: "升",
                    explanation: "(16/20 + 15/20) × 2 = 31/20 × 2 = 31/10（或 3 1/10）升。"
                },
                {
                    text: "小華有零用錢 200 元，買文具用去 {2/5}，又買了一本 35 元的筆記簿，小華還餘下多少元？",
                    validEquations: ["200*(1-2/5)-35", "200-200*2/5-35"],
                    sampleEq: "200 - 200 × 2/5 - 35",
                    ansNum: 85, ansDen: 1, unit: "元",
                    explanation: "買文具用去 200 × 2/5 = 80 元，餘下 200 - 80 - 35 = 85 元。"
                },
                {
                    text: "甲數是 {5/6}，乙數是甲數的 {3/5}，甲、乙兩數之和是多少？",
                    validEquations: ["5/6+5/6*3/5", "5/6*(1+3/5)"],
                    sampleEq: "5/6 + 5/6 × 3/5",
                    ansNum: 4, ansDen: 3, unit: "",
                    explanation: "乙數 = 5/6 × 3/5 = 1/2；甲、乙兩數之和 = 5/6 + 3/6 = 8/6 = 4/3（或 1 1/3）。"
                },
                {
                    text: "一袋麵粉重 {2 1/2} 公斤，做蛋糕用去了 {3/5} 袋，還餘下麵粉多少公斤？",
                    validEquations: ["2 1/2*(1-3/5)", "5/2*(1-3/5)", "2 1/2-2 1/2*3/5", "5/2-5/2*3/5"],
                    sampleEq: "2 1/2 × (1 - 3/5)",
                    ansNum: 1, ansDen: 1, unit: "公斤",
                    explanation: "餘下 2/5 袋，5/2 × 2/5 = 1 公斤。"
                },
                {
                    text: "長方形畫紙長 {3/4} 米，闊 {1/2} 米，這張畫紙的周界是多少米？",
                    validEquations: ["(3/4+1/2)*2", "2*(3/4+1/2)", "3/4*2+1/2*2"],
                    sampleEq: "(3/4 + 1/2) × 2",
                    ansNum: 5, ansDen: 2, unit: "米",
                    explanation: "(3/4 + 2/4) × 2 = 5/4 × 2 = 5/2（或 2 1/2）米。"
                },
                {
                    text: "一盒貼紙有 40 張，弟弟分得 {3/8}，妹妹分得 {1/4}，弟弟比妹妹多分得貼紙多少張？",
                    validEquations: ["40*(3/8-1/4)", "40*3/8-40*1/4"],
                    sampleEq: "40 × (3/8 - 1/4)",
                    ansNum: 5, ansDen: 1, unit: "張",
                    explanation: "弟弟分得 15 張，妹妹分得 10 張，相差 15 - 10 = 5 張。"
                },
                {
                    text: "紅豆每公斤售 24 元，綠豆每公斤的售價是紅豆的 {5/6}，買紅豆和綠豆各 1 公斤，共需付多少元？",
                    validEquations: ["24+24*5/6", "24*(1+5/6)"],
                    sampleEq: "24 + 24 × 5/6",
                    ansNum: 44, ansDen: 1, unit: "元",
                    explanation: "綠豆每公斤 24 × 5/6 = 20 元，共需付 24 + 20 = 44 元。"
                },
                {
                    text: "一條繩子長 12 米，第一次剪去 {2 1/4} 米，第二次剪去餘下的 {1/3}，第二次剪去多少米？",
                    validEquations: ["(12-2 1/4)*1/3", "(12-9/4)*1/3"],
                    sampleEq: "(12 - 2 1/4) × 1/3",
                    ansNum: 13, ansDen: 4, unit: "米",
                    explanation: "第一次剪去後餘下 9 3/4 米（39/4 米），39/4 × 1/3 = 13/4（或 3 1/4）米。"
                },
                {
                    text: "六年級有學生 150 人，其中 {3/5} 是男生，男生中有 {2/9} 戴眼鏡，戴眼鏡的男生有多少人？",
                    validEquations: ["150*3/5*2/9"],
                    sampleEq: "150 × 3/5 × 2/9",
                    ansNum: 20, ansDen: 1, unit: "人",
                    explanation: "男生有 150 × 3/5 = 90 人，戴眼鏡的男生有 90 × 2/9 = 20 人。"
                },
                {
                    text: "水缸裏有水 48 升，先放去 {1/6}，再加入 {5 1/2} 升水，現在水缸裏有水多少升？",
                    validEquations: ["48*(1-1/6)+5 1/2", "48-48*1/6+5 1/2"],
                    sampleEq: "48 × (1 - 1/6) + 5 1/2",
                    ansNum: 91, ansDen: 2, unit: "升",
                    explanation: "放去 1/6 後餘下 40 升，再加上 5 1/2 升，共有 45 1/2（或 91/2）升。"
                },
                {
                    text: "一本小說有 180 頁，小欣第一天看了全書的 {1/5}，第二天看的頁數是第一天的 {3/4}，兩天共看了多少頁？",
                    validEquations: ["180*1/5+180*1/5*3/4", "180*(1/5+1/5*3/4)"],
                    sampleEq: "180 × 1/5 + 180 × 1/5 × 3/4",
                    ansNum: 63, ansDen: 1, unit: "頁",
                    explanation: "第一天看 36 頁，第二天看 36 × 3/4 = 27 頁，兩天共看 36 + 27 = 63 頁。"
                },
                {
                    text: "大米每袋重 {4 1/2} 公斤，小米每袋重 {2 3/4} 公斤，買大米 2 袋和小米 1 袋，共重多少公斤？",
                    validEquations: ["4 1/2*2+2 3/4", "9/2*2+11/4"],
                    sampleEq: "4 1/2 × 2 + 2 3/4",
                    ansNum: 47, ansDen: 4, unit: "公斤",
                    explanation: "大米 2 袋重 9 公斤，加上小米 2 3/4 公斤，共重 11 3/4（或 47/4）公斤。"
                },
                {
                    text: "農場養了雞和鴨共 96 隻，其中雞佔 {5/8}，農場養的雞比鴨多多少隻？",
                    validEquations: ["96*5/8-96*(1-5/8)", "96*(5/8-3/8)"],
                    sampleEq: "96 × 5/8 - 96 × (1 - 5/8)",
                    ansNum: 24, ansDen: 1, unit: "隻",
                    explanation: "雞有 60 隻，鴨有 36 隻，雞比鴨多 60 - 36 = 24 隻。"
                }
            ]
        };

        // 讚賞語庫
        const praiseMessages = [
            "太棒了！你的觀念非常清晰，計算完全正確！🌟",
            "厲害喔！列式精準、答案無誤，繼續保持！🎉",
            "哇！真是分數小達人，這題難不倒你！👏",
            "完全正確！你的細心和努力值得一個大大的讚！🏆",
            "神準無比！一步一步算得非常紮實！✨"
        ];

        // ================= 遊戲狀態變數 =================
        let currentLevel = 1;
        let currentQuestions = [];
        let currentIndex = 0;
        let correctCount = 0;
        let wrongCount = 0;
        let isAnswered = false;
        let streakCount = 0;
        let totalStars = 0;
        let soundEnabled = true;
        let questionResults = [null, null, null, null, null];
        const levelBestCorrect = { 1: 0, 2: 0, 3: 0 };
        const levelCleared = { 1: false, 2: false, 3: false };
        // 紀錄各關已做過的題目索引，避免過關後重玩時重複出題
        const usedQuestionIndices = {
            1: new Set(),
            2: new Set(),
            3: new Set()
        };

        // ================= 趣味遊戲音效 (Web Audio API，免外部音檔) =================
        let audioCtx = null;
        function getAudioCtx() {
            if (!audioCtx) {
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                if (AudioContextClass) audioCtx = new AudioContextClass();
            }
            if (audioCtx && audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
            return audioCtx;
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            document.getElementById('soundIcon').textContent = soundEnabled ? '🔊' : '🔇';
            if (soundEnabled) playSound('click');
        }

        function playSound(type) {
            if (!soundEnabled) return;
            const ctx = getAudioCtx();
            if (!ctx) return;

            const now = ctx.currentTime;
            if (type === 'click') {
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(520, now);
                osc.frequency.exponentialRampToValueAtTime(680, now + 0.06);
                gain.gain.setValueAtTime(0.08, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.07);
                osc.connect(gain);
                gain.connect(ctx.destination);
                osc.start(now);
                osc.stop(now + 0.07);
            } else if (type === 'correct') {
                // 清脆上升和弦
                [523.25, 659.25, 783.99, 1046.5].forEach((freq, idx) => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(freq, now + idx * 0.07);
                    gain.gain.setValueAtTime(0.14, now + idx * 0.07);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.07 + 0.25);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start(now + idx * 0.07);
                    osc.stop(now + idx * 0.07 + 0.26);
                });
            } else if (type === 'wrong') {
                // 溫和提醒低音
                [300, 240].forEach((freq, idx) => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(freq, now + idx * 0.14);
                    gain.gain.setValueAtTime(0.08, now + idx * 0.14);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.14 + 0.2);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start(now + idx * 0.14);
                    osc.stop(now + idx * 0.14 + 0.22);
                });
            } else if (type === 'win') {
                // 過關勝利號角
                const notes = [523.25, 659.25, 783.99, 1046.5, 783.99, 1046.5];
                const times = [0, 0.1, 0.2, 0.32, 0.48, 0.6];
                notes.forEach((freq, i) => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(freq, now + times[i]);
                    gain.gain.setValueAtTime(0.16, now + times[i]);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + times[i] + 0.35);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start(now + times[i]);
                    osc.stop(now + times[i] + 0.36);
                });
            }
        }

        // ================= 慶祝彩帶灑花特效 =================
        const confettiCanvas = document.getElementById('confettiCanvas');
        const confettiCtx = confettiCanvas.getContext('2d');
        let confettiParticles = [];
        let confettiAnimId = null;

        function launchConfetti(count = 45) {
            confettiCanvas.width = window.innerWidth;
            confettiCanvas.height = window.innerHeight;
            const colors = ['#f59e0b', '#10b981', '#3b82f6', '#ec4899', '#8b5cf6', '#f43f5e'];
            for (let i = 0; i < count; i++) {
                confettiParticles.push({
                    x: Math.random() * confettiCanvas.width,
                    y: -10 - Math.random() * 80,
                    w: 7 + Math.random() * 6,
                    h: 5 + Math.random() * 6,
                    color: colors[Math.floor(Math.random() * colors.length)],
                    vx: (Math.random() - 0.5) * 4,
                    vy: 2.5 + Math.random() * 4,
                    rot: Math.random() * 360,
                    vrot: (Math.random() - 0.5) * 10,
                    life: 1
                });
            }
            if (!confettiAnimId) animateConfetti();
        }

        function animateConfetti() {
            confettiCtx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
            confettiParticles.forEach(p => {
                p.x += p.vx;
                p.y += p.vy;
                p.rot += p.vrot;
                p.vy += 0.05;
                if (p.y > confettiCanvas.height) p.life = 0;

                confettiCtx.save();
                confettiCtx.translate(p.x, p.y);
                confettiCtx.rotate((p.rot * Math.PI) / 180);
                confettiCtx.fillStyle = p.color;
                confettiCtx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
                confettiCtx.restore();
            });
            confettiParticles = confettiParticles.filter(p => p.life > 0);
            if (confettiParticles.length > 0) {
                confettiAnimId = requestAnimationFrame(animateConfetti);
            } else {
                confettiAnimId = null;
                confettiCtx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
            }
        }

        // 更新小精靈表情與鼓勵說話
        function setMascotMood(mood, customMsg) {
            const avatar = document.getElementById('mascotAvatar');
            const speech = document.getElementById('mascotSpeech');
            avatar.classList.remove('animate-wiggle', 'animate-bounce');
            void avatar.offsetWidth; // 重新觸發動畫

            if (mood === 'happy') {
                avatar.textContent = '🤩';
                avatar.classList.add('animate-bounce');
            } else if (mood === 'encourage') {
                avatar.textContent = '💪';
                avatar.classList.add('animate-wiggle');
            } else {
                avatar.textContent = '🦉';
            }
            speech.textContent = customMsg;
        }

        // 更新首頁關卡獎章
        function updateMenuBadges() {
            [1, 2, 3].forEach(lvl => {
                const badge = document.getElementById(`badge-level-${lvl}`);
                if (!badge) return;
                if (levelCleared[lvl]) {
                    const stars = '⭐'.repeat(Math.min(levelBestCorrect[lvl], 5));
                    badge.textContent = `🏅 已過關 ${stars}`;
                    badge.classList.add('bg-amber-100', 'text-amber-800', 'border-amber-300');
                }
            });
        }

        // ================= 畫面切換與關卡控制 =================
        function goHome() {
            playSound('click');
            updateMenuBadges();
            document.getElementById('menuScreen').classList.remove('hidden');
            document.getElementById('gameScreen').classList.add('hidden');
            document.getElementById('resultScreen').classList.add('hidden');
            document.getElementById('homeBtn').classList.add('hidden');
        }

        // 啟動關卡：isRetrySameSet 為 true 時（太低分重做），重複使用上一輪的 5 題；否則抽取未做過的新題目
        function startLevel(level, isRetrySameSet = false) {
            playSound('click');
            currentLevel = level;
            const bank = questionBank[level];

            if (!isRetrySameSet || currentQuestions.length === 0) {
                // 找出尚未做過的題目索引
                let availableIndices = [];
                for (let i = 0; i < bank.length; i++) {
                    if (!usedQuestionIndices[level].has(i)) {
                        availableIndices.push(i);
                    }
                }

                // 若剩餘未做題目不足 5 題，先將未做過的全部納入，再重置已做紀錄補足 5 題（確保不與本輪重複）
                let selectedIndices = [];
                if (availableIndices.length >= 5) {
                    shuffleArray(availableIndices);
                    selectedIndices = availableIndices.slice(0, 5);
                } else {
                    selectedIndices = [...availableIndices];
                    usedQuestionIndices[level].clear();
                    let refillPool = [];
                    for (let i = 0; i < bank.length; i++) {
                        if (!selectedIndices.includes(i)) {
                            refillPool.push(i);
                        }
                    }
                    shuffleArray(refillPool);
                    selectedIndices = selectedIndices.concat(refillPool.slice(0, 5 - selectedIndices.length));
                }

                // 標記這 5 題為已做過
                selectedIndices.forEach(idx => usedQuestionIndices[level].add(idx));
                currentQuestions = selectedIndices.map(idx => bank[idx]);
            }

            currentIndex = 0;
            correctCount = 0;
            wrongCount = 0;
            streakCount = 0;
            questionResults = [null, null, null, null, null];

            // 更新關卡標籤
            const levelNames = { 1: "🌲 第一關：加減森林營", 2: "🚂 第二關：乘法特快車", 3: "🏰 第三關：終極魔法城" };
            document.getElementById('levelBadge').textContent = levelNames[level];
        // 更新計分板與冒險進度條顯示
        function updateScoreBoard() {
            document.getElementById('qIndexDisplay').textContent = currentIndex + 1;
            document.getElementById('correctCountDisplay').textContent = correctCount;
            document.getElementById('wrongCountDisplay').textContent = wrongCount;
            document.getElementById('totalStarsDisplay').textContent = totalStars;

            // 更新連勝徽章
            const streakBadge = document.getElementById('streakBadge');
            if (streakCount >= 2) {
                streakBadge.classList.remove('hidden');
                document.getElementById('streakCount').textContent = streakCount;
            } else {
                streakBadge.classList.add('hidden');
            }

            // 渲染 5 步冒險進度點
            const dotsContainer = document.getElementById('progressDots');
            dotsContainer.innerHTML = questionResults.map((res, idx) => {
                if (res === 'correct') {
                    return `<div class="w-7 h-7 rounded-full bg-emerald-500 text-white font-black text-xs flex items-center justify-center shadow-sm" title="第 ${idx + 1} 題答對">⭐</div>`;
                } else if (res === 'wrong') {
                    return `<div class="w-7 h-7 rounded-full bg-rose-400 text-white font-black text-xs flex items-center justify-center shadow-sm" title="第 ${idx + 1} 題答錯">✕</div>`;
                } else if (idx === currentIndex) {
                    return `<div class="w-7 h-7 rounded-full bg-sky-500 text-white font-black text-xs flex items-center justify-center ring-4 ring-sky-200 animate-pulse">${idx + 1}</div>`;
                } else {
                    return `<div class="w-7 h-7 rounded-full bg-white border-2 border-slate-300 text-slate-400 font-bold text-xs flex items-center justify-center">${idx + 1}</div>`;
                }
            }).join('');
        }

        function shuffleArray(arr) {
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
        }

        // 更新計分板顯示
        function updateScoreBoard() {
            document.getElementById('qIndexDisplay').textContent = currentIndex + 1;
            document.getElementById('correctCountDisplay').textContent = correctCount;
            document.getElementById('wrongCountDisplay').textContent = wrongCount;
        }

        // 將題目文字中的 {1/4} 或 {1 1/2} 轉換為美觀的 HTML 分數格式
        function formatQuestionText(rawText) {
            return rawText.replace(/\{(\d+)\s+(\d+)\/(\d+)\}/g, (_, whole, num, den) => {
                return `<span class="mixed-num"><span>${whole}</span><span class="fraction"><span class="num">${num}</span><span class="den">${den}</span></span></span>`;
            }).replace(/\{(\d+)\/(\d+)\}/g, (_, num, den) => {
                return `<span class="fraction"><span class="num">${num}</span><span class="den">${den}</span></span>`;
            });
        }

        // 載入當前題目並重置輸入區
        function loadQuestion() {
            isAnswered = false;
            const q = currentQuestions[currentIndex];
            document.getElementById('questionText').innerHTML = formatQuestionText(q.text);
            document.getElementById('unitLabel').textContent = q.unit ? `(${q.unit})` : '';

            // 清空輸入欄位
            document.getElementById('equationInput').value = '';
            document.getElementById('ansWhole').value = '';
            document.getElementById('ansNum').value = '';
            document.getElementById('ansDen').value = '';

            // 重置提交按鈕與回饋區
            const submitBtn = document.getElementById('submitBtn');
            submitBtn.disabled = false;
            submitBtn.classList.remove('opacity-50', 'cursor-not-allowed');
            document.getElementById('feedbackBox').classList.add('hidden');

            const tips = [
                "細心讀清楚題目與單位，在左邊草稿板畫圖或通分會更易算喔！",
                "列式時記得檢查要用「＋」、「－」還是「×」喔！",
                "計完答案記得檢查一下有沒有約簡至最簡分數！",
                "加油！用左邊的手寫草稿板一步步寫出步驟，準確度大增！",
                "最後一關的關鍵是細心，你一定做得到！"
            ];
            setMascotMood('normal', tips[currentIndex % tips.length]);

            updateScoreBoard();
            clearCanvas();
        }

        // 快捷鍵插入運算符號至列式框
        function insertSymbol(sym) {
            const input = document.getElementById('equationInput');
            const start = input.selectionStart || input.value.length;
            const end = input.selectionEnd || input.value.length;
            const val = input.value;
            input.value = val.slice(0, start) + sym + val.slice(end);
            input.focus();
            input.setSelectionRange(start + sym.length, start + sym.length);
        }

        // 安全計算學生輸入的數學算式（支援帶分數如 1 1/2、真分數 3/4 與 × ÷ 符號）
        function evaluateMathExpression(expr) {
            try {
                let normalized = expr
                    .replace(/×/g, '*')
                    .replace(/÷/g, '/')
                    .replace(/（/g, '(')
                    .replace(/）/g, ')')
                    .replace(/\s+/g, ' ')
                    .trim();

                // 將帶分數 "整數 分子/分母" 轉成 "(整數+分子/分母)"
                normalized = normalized.replace(/(\d+)\s+(\d+)\s*\/\s*(\d+)/g, '($1+$2/$3)');
                // 移除多餘空白
                normalized = normalized.replace(/\s+/g, '');

                // 僅允許數字與基本算術運算符，防止不安全字串執行
                if (!/^[0-9+\-*/().]+$/.test(normalized)) {
                    return null;
                }

                const result = Function('"use strict"; return (' + normalized + ');')();
                return (typeof result === 'number' && isFinite(result)) ? result : null;
            } catch (e) {
                return null;
            }
        }

        function checkAnswer() {
            if (isAnswered) return;

            const q = currentQuestions[currentIndex];
            const eqRaw = document.getElementById('equationInput').value.trim();
            const wholeVal = parseInt(document.getElementById('ansWhole').value, 10);
            const numVal = parseInt(document.getElementById('ansNum').value, 10);
            const denVal = parseInt(document.getElementById('ansDen').value, 10);

            // 檢查是否都有填寫列式與答案
            if (!eqRaw) {
                showToast("請先在「步驟 1」列式喔！");
                return;
            }
            if (isNaN(wholeVal) && (isNaN(numVal) || isNaN(denVal))) {
                showToast("請在「步驟 2」完整填寫計算答案！");
                return;
            }
            if (!isNaN(numVal) && denVal === 0) {
                showToast("分母不可以是 0 喔！");
                return;
            }

            // 1. 驗證算式是否正確（比對算式計算出的數值是否等於題目正確答案，並確認有使用運算符號）
            const targetValue = q.ansNum / q.ansDen;
            const eqEvaluated = evaluateMathExpression(eqRaw);
            const hasOperator = /[+\-*×/÷]/.test(eqRaw.replace(/^\d+\/\d+$/, ''));
            const isEquationCorrect = eqEvaluated !== null && Math.abs(eqEvaluated - targetValue) < 1e-5 && hasOperator;

            // 2. 驗證學生輸入的分數/整數答案是否正確
            const w = isNaN(wholeVal) ? 0 : wholeVal;
            const n = isNaN(numVal) ? 0 : numVal;
            const d = isNaN(denVal) ? 1 : denVal;
            const studentAnsValue = w + (n / d);
            const isAnswerCorrect = Math.abs(studentAnsValue - targetValue) < 1e-5;

            isAnswered = true;
            document.getElementById('submitBtn').disabled = true;
            document.getElementById('submitBtn').classList.add('opacity-50', 'cursor-not-allowed');

            const feedbackBox = document.getElementById('feedbackBox');
            const feedbackTitle = document.getElementById('feedbackTitle');
            const feedbackDetail = document.getElementById('feedbackDetail');
            const nextBtn = document.getElementById('nextBtn');

            feedbackBox.classList.remove('hidden', 'bg-emerald-50', 'border-emerald-300', 'text-emerald-900', 'bg-rose-50', 'border-rose-300', 'text-rose-900');

            // 格式化正確答案顯示
            const formattedCorrectAns = formatCorrectAnswerDisplay(q.ansNum, q.ansDen, q.unit);

            if (isEquationCorrect && isAnswerCorrect) {
                // 答對！給予讚賞、音效、星星與彩帶
                correctCount++;
                streakCount++;
                const earnedStars = streakCount >= 2 ? 2 : 1;
                totalStars += earnedStars;
                questionResults[currentIndex] = 'correct';

                playSound('correct');
                launchConfetti(streakCount >= 2 ? 60 : 30);

                const praise = praiseMessages[Math.floor(Math.random() * praiseMessages.length)];
                const comboText = streakCount >= 2 ? `（🔥 ${streakCount} 連勝！額外獲得 ⭐ +${earnedStars} 顆星星）` : `（獲得 ⭐ +1 顆星星）`;
                setMascotMood('happy', `太厲害了！${comboText}`);

                feedbackBox.classList.add('bg-emerald-50', 'border-emerald-300', 'text-emerald-900');
                feedbackTitle.innerHTML = `🎉 答對了！真棒！ ${streakCount >= 2 ? `<span class="text-sm bg-orange-500 text-white px-2 py-0.5 rounded-full ml-1">🔥 ${streakCount} 連勝</span>` : ''}`;
                feedbackDetail.innerHTML = `
                    <p class="font-bold text-emerald-700">${praise}</p>
                    <p>參考算式：<span class="font-mono font-bold">${q.sampleEq}</span>，正確答案：${formattedCorrectAns}</p>
                `;
            } else {
                // 答錯，指出哪裡錯了並重置連勝
                wrongCount++;
                streakCount = 0;
                questionResults[currentIndex] = 'wrong';
                playSound('wrong');
                setMascotMood('encourage', "沒關係！看看下面的解題步驟，下一題一定能答對！加油！");

                feedbackBox.classList.add('bg-rose-50', 'border-rose-300', 'text-rose-900');
                feedbackTitle.innerHTML = `💡 再接再厲！這題有點小錯誤喔`;
                
                let errorReason = "";
                if (!isEquationCorrect && !isAnswerCorrect) {
                    errorReason = "你的「列式」和「答案」都不太正確。";
                } else if (!isEquationCorrect) {
                    errorReason = "你的答案算對了，但「列式」寫法有誤或不完整喔！";
                } else {
                    errorReason = "你的「列式」正確！但在計算「答案」時算錯了。";
                }

                feedbackDetail.innerHTML = `
                    <p class="font-bold text-rose-700">${errorReason}</p>
                    <p>✅ 參考列式：<span class="font-mono font-bold">${q.sampleEq}</span></p>
                    <p>✅ 正確答案：${formattedCorrectAns}</p>
                    <p class="text-slate-600 text-xs mt-1">解題步驟：${q.explanation}</p>
                `;
            }

            updateScoreBoard();
            nextBtn.textContent = currentIndex === 4 ? "查看關卡成績 🏆" : "下一題 →";
        }

        function formatCorrectAnswerDisplay(num, den, unit) {
            if (den === 1) return `<span class="font-bold">${num}</span> ${unit}`;
            if (num > den) {
                const whole = Math.floor(num / den);
                const rem = num % den;
                return `<span class="font-bold">${num}/${den}</span>（或帶分數 <span class="font-bold">${whole} 又 ${rem}/${den}</span>）${unit}`;
            }
            return `<span class="font-bold">${num}/${den}</span> ${unit}`;
        }

        function nextQuestion() {
            if (currentIndex < 4) {
                currentIndex++;
                loadQuestion();
            } else {
                showResult();
            }
        }

        // ================= 結算與錯 3 題以上重做邏輯 =================
        function showResult() {
            document.getElementById('gameScreen').classList.add('hidden');
            document.getElementById('resultScreen').classList.remove('hidden');

            document.getElementById('finalCorrect').textContent = correctCount;
            document.getElementById('finalWrong').textContent = wrongCount;

            const resultIcon = document.getElementById('resultIcon');
            const resultTitle = document.getElementById('resultTitle');
            const resultMessage = document.getElementById('resultMessage');
            const resultActions = document.getElementById('resultActions');

            // 規則：如果學生 5 題錯 3 題以上（wrongCount >= 3），需重做（重複同一組題目以鞏固弱點）
            if (wrongCount >= 3) {
                playSound('wrong');
                resultIcon.textContent = "💪";
                resultTitle.textContent = "差一點點！本關需要重新挑戰喔";
                resultTitle.className = "text-2xl sm:text-3xl font-black mb-2 text-rose-600";
                resultMessage.textContent = `你在這 5 題中答錯了 ${wrongCount} 題（錯 3 題或以上需重做）。別氣餒，重新練習剛才這 5 題，把不熟的地方弄懂，你一定可以過關的！`;
                resultActions.innerHTML = `
                    <button onclick="startLevel(${currentLevel}, true)" class="bg-rose-500 hover:bg-rose-600 text-white font-black px-8 py-3.5 rounded-2xl btn-3d text-lg">
                        🔄 立即重做本關（原題練習）
                    </button>
                    <button onclick="goHome()" class="bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold px-6 py-3.5 rounded-2xl btn-3d">
                        返回選關
                    </button>
                `;
            } else {
                // 紀錄通關狀態與最佳星數
                levelCleared[currentLevel] = true;
                if (correctCount > levelBestCorrect[currentLevel]) {
                    levelBestCorrect[currentLevel] = correctCount;
                }
                playSound('win');
                launchConfetti(100);

                resultIcon.textContent = correctCount === 5 ? "👑" : "🎉";
                resultTitle.textContent = correctCount === 5 ? "太神啦！滿分全對過關！" : "恭喜挑戰成功！順利過關！";
                resultTitle.className = "text-2xl sm:text-3xl font-black mb-2 text-emerald-600";
                resultMessage.textContent = correctCount === 5 
                    ? "五題全部答對，你的分數運算能力已經爐火純青啦！" 
                    : `太棒了！你答對了 ${correctCount} 題，成功通過這一關的考驗！`;
                
                let nextLevelBtn = currentLevel < 3 
                    ? `<button onclick="startLevel(${currentLevel + 1}, false)" class="bg-emerald-500 hover:bg-emerald-600 text-white font-black px-8 py-3.5 rounded-2xl btn-3d text-lg">挑戰下一關 →</button>` 
                    : '';

                resultActions.innerHTML = `
                    ${nextLevelBtn}
                    <button onclick="startLevel(${currentLevel}, false)" class="bg-sky-500 hover:bg-sky-600 text-white font-bold px-6 py-3.5 rounded-2xl btn-3d">
                        再練習一次（不重複新題）
                    </button>
                    <button onclick="goHome()" class="bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold px-6 py-3.5 rounded-2xl btn-3d">
                        選擇其他關卡
                    </button>
                `;
            }
        }

        // 自訂提示訊息取代 alert()
        function showToast(msg) {
            const toast = document.createElement('div');
            toast.className = 'fixed top-5 left-1/2 -translate-x-1/2 bg-slate-800 text-white px-6 py-3 rounded-2xl shadow-xl font-bold text-sm z-50 animate-pop';
            toast.textContent = msg;
            document.body.appendChild(toast);
            setTimeout(() => toast.remove(), 2500);
        }

        // ================= 計算過程手寫草稿板 (Canvas) =================
        const canvas = document.getElementById('scratchpad');
        const ctx = canvas.getContext('2d');
        let isDrawing = false;
        let penColor = '#1e293b';
        let isEraser = false;

        function resizeCanvas() {
            const rect = canvas.getBoundingClientRect();
            if (!rect.width || !rect.height) return;
            // 保存現有筆跡
            const temp = document.createElement('canvas');
            temp.width = canvas.width;
            temp.height = canvas.height;
            if (canvas.width > 0 && canvas.height > 0) {
                temp.getContext('2d').drawImage(canvas, 0, 0);
            }

            canvas.width = rect.width;
            canvas.height = rect.height;
            ctx.lineCap = 'round';
            ctx.lineJoin = 'round';
            if (temp.width > 0 && temp.height > 0) {
                ctx.drawImage(temp, 0, 0);
            }
        }
        window.addEventListener('resize', resizeCanvas);

        function getPos(e, targetCanvas) {
            const rect = targetCanvas.getBoundingClientRect();
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const clientY = e.touches ? e.touches[0].clientY : e.clientY;
            // 依照實際畫布像素與顯示尺寸比例換算精準座標
            const scaleX = targetCanvas.width / rect.width;
            const scaleY = targetCanvas.height / rect.height;
            return {
                x: (clientX - rect.left) * scaleX,
                y: (clientY - rect.top) * scaleY
            };
        }

        canvas.addEventListener('mousedown', (e) => {
            // 若畫布尚未同步尺寸，開始書寫前先同步一次
            if (canvas.width !== Math.round(canvas.getBoundingClientRect().width)) {
                resizeCanvas();
            }
            isDrawing = true;
            const pos = getPos(e, canvas);
            ctx.beginPath();
            ctx.moveTo(pos.x, pos.y);
        });
        canvas.addEventListener('mousemove', (e) => {
            if (!isDrawing) return;
            const pos = getPos(e, canvas);
            ctx.strokeStyle = isEraser ? '#ffffff' : penColor;
            ctx.lineWidth = isEraser ? 20 : 3;
            ctx.lineTo(pos.x, pos.y);
            ctx.stroke();
        });
        window.addEventListener('mouseup', () => isDrawing = false);

        canvas.addEventListener('touchstart', (e) => {
            e.preventDefault();
            isDrawing = true;
            const pos = getPos(e, canvas);
            ctx.beginPath();
            ctx.moveTo(pos.x, pos.y);
        }, { passive: false });
        canvas.addEventListener('touchmove', (e) => {
            e.preventDefault();
            if (!isDrawing) return;
            const pos = getPos(e, canvas);
            ctx.strokeStyle = isEraser ? '#ffffff' : penColor;
            ctx.lineWidth = isEraser ? 20 : 3;
            ctx.lineTo(pos.x, pos.y);
            ctx.stroke();
        }, { passive: false });
        canvas.addEventListener('touchend', () => isDrawing = false);

        function setPenColor(color) {
            isEraser = false;
            penColor = color;
            document.getElementById('eraserBtn').classList.remove('bg-sky-500', 'text-white');
        }

        function toggleEraser() {
            isEraser = !isEraser;
            const btn = document.getElementById('eraserBtn');
            if (isEraser) {
                btn.classList.add('bg-sky-500', 'text-white');
            } else {
                btn.classList.remove('bg-sky-500', 'text-white');
            }
        }

        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }

        // ================= 手寫數字輸入彈窗與簡易筆跡特徵辨識 =================
        const hwCanvas = document.getElementById('hwCanvas');
        const hwCtx = hwCanvas.getContext('2d');
        let hwDrawing = false;
        let currentHwTarget = 'ansNum';
        let hwStrokes = [];
        let currentStroke = [];

        function openHandwritingModal() {
            document.getElementById('hwModal').classList.remove('hidden');
            setTimeout(() => {
                hwCanvas.width = hwCanvas.parentElement.clientWidth;
                hwCanvas.height = hwCanvas.parentElement.clientHeight;
                clearHwCanvas();
            }, 30);
        }

        function closeHandwritingModal() {
            document.getElementById('hwModal').classList.add('hidden');
        }

        function selectHwTarget(targetId) {
            currentHwTarget = targetId;
            document.querySelectorAll('.hw-target-btn').forEach(btn => {
                btn.classList.remove('border-sky-500', 'bg-sky-50', 'text-sky-700');
                btn.classList.add('border-slate-200');
            });
            const activeBtn = document.getElementById('btn-' + targetId);
            activeBtn.classList.remove('border-slate-200');
            activeBtn.classList.add('border-sky-500', 'bg-sky-50', 'text-sky-700');
            clearHwCanvas();
        }

        function clearHwCanvas() {
            hwCtx.clearRect(0, 0, hwCanvas.width, hwCanvas.height);
            hwStrokes = [];
            currentStroke = [];
            document.getElementById('hwStatus').textContent = '';
        }

        hwCanvas.addEventListener('mousedown', (e) => {
            hwDrawing = true;
            const pos = getPos(e, hwCanvas);
            currentStroke = [pos];
            hwCtx.beginPath();
            hwCtx.moveTo(pos.x, pos.y);
        });
        hwCanvas.addEventListener('mousemove', (e) => {
            if (!hwDrawing) return;
            const pos = getPos(e, hwCanvas);
            currentStroke.push(pos);
            hwCtx.strokeStyle = '#0f172a';
            hwCtx.lineWidth = 6;
            hwCtx.lineCap = 'round';
            hwCtx.lineTo(pos.x, pos.y);
            hwCtx.stroke();
        });
        window.addEventListener('mouseup', () => {
            if (hwDrawing && currentStroke.length > 0) {
                hwStrokes.push(currentStroke);
            }
            hwDrawing = false;
        });

        hwCanvas.addEventListener('touchstart', (e) => {
            e.preventDefault();
            hwDrawing = true;
            const pos = getPos(e, hwCanvas);
            currentStroke = [pos];
            hwCtx.beginPath();
            hwCtx.moveTo(pos.x, pos.y);
        }, { passive: false });
        hwCanvas.addEventListener('touchmove', (e) => {
            e.preventDefault();
            if (!hwDrawing) return;
            const pos = getPos(e, hwCanvas);
            currentStroke.push(pos);
            hwCtx.strokeStyle = '#0f172a';
            hwCtx.lineWidth = 6;
            hwCtx.lineCap = 'round';
            hwCtx.lineTo(pos.x, pos.y);
            hwCtx.stroke();
        }, { passive: false });
        hwCanvas.addEventListener('touchend', () => {
            if (hwDrawing && currentStroke.length > 0) {
                hwStrokes.push(currentStroke);
            }
            hwDrawing = false;
        });

        // 基於幾何與網格特徵的輕量手寫數字(0-9)辨識器
        function recognizeDigit() {
            if (hwStrokes.length === 0) {
                document.getElementById('hwStatus').textContent = '請先在框內寫出一個數字喔！';
                return;
            }

            // 收集所有點計算邊界框
            let minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity;
            const allPoints = [];
            hwStrokes.forEach(s => s.forEach(p => {
                allPoints.push(p);
                if (p.x < minX) minX = p.x;
                if (p.x > maxX) maxX = p.x;
                if (p.y < minY) minY = p.y;
                if (p.y > maxY) maxY = p.y;
            }));

            const w = Math.max(maxX - minX, 1);
            const h = Math.max(maxY - minY, 1);
            const aspect = w / h;

            const first = hwStrokes[0][0];
            const lastStroke = hwStrokes[hwStrokes.length - 1];
            const last = lastStroke[lastStroke.length - 1];
            const startEndDist = Math.hypot(first.x - last.x, first.y - last.y) / h;

            // 計算質心位置 (0~1)
            let sumX = 0, sumY = 0;
            allPoints.forEach(p => {
                sumX += (p.x - minX) / w;
                sumY += (p.y - minY) / h;
            });
            const cx = sumX / allPoints.length;
            const cy = sumY / allPoints.length;

            // 判斷方向轉折與特徴
            let digit = '1';
            if (aspect < 0.35 && hwStrokes.length === 1) {
                digit = '1';
            } else if (hwStrokes.length >= 2) {
                // 兩筆畫常見為 4, 5, 7
                if (cy < 0.45 && last.y > minY + h * 0.6) {
                    digit = '7';
                } else if (first.y < minY + h * 0.3 && last.x > minX + w * 0.6 && last.y < minY + h * 0.3) {
                    digit = '5';
                } else {
                    digit = '4';
                }
            } else {
                // 單筆畫數字：0, 2, 3, 6, 8, 9
                if (startEndDist < 0.22) {
                    // 起點與終點接近：0 或 8 或 9 或 6
                    if (cy > 0.56) digit = '6';
                    else if (cy < 0.44) digit = '9';
                    else digit = '0';
                } else {
                    // 起點在左上、終點在右下且底部偏平 -> 2
                    if (first.y < minY + h * 0.35 && last.y > minY + h * 0.75 && last.x > minX + w * 0.5) {
                        digit = '2';
                    } else if (first.x < minX + w * 0.4 && last.x < minX + w * 0.4 && cx > 0.52) {
                        digit = '3';
                    } else if (first.y < minY + h * 0.3 && last.y > minY + h * 0.7) {
                        digit = '7';
                    } else if (cy > 0.55) {
                        digit = '6';
                    } else {
                        digit = '8';
                    }
                }
            }

            // 將辨識出的數字附加到目標輸入框
            const targetInput = document.getElementById(currentHwTarget);
            targetInput.value = (targetInput.value || '') + digit;
            document.getElementById('hwStatus').textContent = `已辨識數字「${digit}」並填入！可繼續寫下一位數或按完成`;
            
            // 短暫延遲後清空畫布方便繼續輸入十位數
            setTimeout(() => {
                hwCtx.clearRect(0, 0, hwCanvas.width, hwCanvas.height);
                hwStrokes = [];
            }, 600);
        }
    </script>
</body>
</html>
