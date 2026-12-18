<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>星際霓虹防衛戰 — Neon Star Defender</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }
    #startOverlay, #startOverlay *, #upgradeOverlay, #upgradeOverlay *, #settingsOverlay, #settingsOverlay *, #achieveOverlay, #achieveOverlay *, #codexOverlay, #codexOverlay * {
      touch-action: auto;
    }
    #topHud, #topHud * {
      touch-action: pan-x;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #050814;
      color: #f8fafc;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
    }
    #gameCanvas {
      display: block;
      width: 100%;
      height: 100%;
    }
    .glass-panel {
      background: rgba(10, 15, 35, 0.82);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(56, 189, 248, 0.25);
      box-shadow: 0 0 32px rgba(14, 165, 233, 0.18);
    }
    .neon-text {
      text-shadow: 0 0 12px rgba(56, 189, 248, 0.7), 0 0 28px rgba(168, 85, 247, 0.45);
    }
  </style>
</head>
<body class="flex flex-col h-screen w-screen overflow-hidden bg-[#050814]">

  <!-- Top HUD -->
  <header id="topHud" class="relative z-20 flex items-center justify-between gap-3 px-3 py-2 sm:px-5 sm:py-2.5 bg-slate-950/80 border-b border-sky-500/20 shrink-0 overflow-x-auto no-scrollbar">
    <div class="flex items-center gap-3 sm:gap-5 shrink-0">
      <div class="shrink-0">
        <div class="text-[10px] uppercase tracking-wider text-sky-400/80 font-semibold">分數</div>
        <div id="scoreEl" class="text-base sm:text-xl font-extrabold tabular-nums text-white">0</div>
      </div>
      <div class="shrink-0">
        <div class="text-[10px] uppercase tracking-wider text-purple-400/80 font-semibold">最高分</div>
        <div id="highScoreEl" class="text-base sm:text-xl font-extrabold tabular-nums text-purple-300">0</div>
      </div>
      <div class="shrink-0">
        <div class="text-[10px] uppercase tracking-wider text-emerald-400/80 font-semibold">波數</div>
        <div id="waveEl" class="text-base sm:text-xl font-extrabold tabular-nums text-emerald-300">1</div>
      </div>
      <div class="shrink-0">
        <div class="text-[10px] uppercase tracking-wider text-amber-400/80 font-semibold">能量晶</div>
        <div id="creditsEl" class="text-base sm:text-xl font-extrabold tabular-nums text-amber-300">💎 0</div>
      </div>
    </div>

    <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
      <div id="livesEl" class="flex items-center gap-1 mr-1 shrink-0" aria-label="生命值"></div>
      <button id="upgradeBtn" type="button" title="戰機升級" aria-label="戰機升級" class="w-9 h-9 flex items-center justify-center rounded-lg text-base border border-amber-500/40 bg-amber-500/15 text-amber-200 hover:bg-amber-500/25 transition shrink-0">
        🛠️
      </button>
      <button id="gachaBtn" type="button" title="抽獎與寵物" aria-label="抽獎與寵物" class="w-9 h-9 flex items-center justify-center rounded-lg text-base border border-fuchsia-500/40 bg-fuchsia-500/15 text-fuchsia-200 hover:bg-fuchsia-500/25 transition shrink-0">
        🎰
      </button>
      <button id="achieveBtn" type="button" title="成就與戰績" aria-label="成就與戰績" class="w-9 h-9 flex items-center justify-center rounded-lg text-base border border-emerald-500/40 bg-emerald-500/15 text-emerald-200 hover:bg-emerald-500/25 transition shrink-0">
        🏆
      </button>
      <button id="codexBtn" type="button" title="敵機圖鑑" aria-label="敵機圖鑑" class="w-9 h-9 flex items-center justify-center rounded-lg text-base border border-rose-500/40 bg-rose-500/15 text-rose-200 hover:bg-rose-500/25 transition shrink-0">
        👾
      </button>
      <button id="autoFireBtn" type="button" title="自動射擊" aria-label="自動射擊" class="w-9 h-9 flex items-center justify-center rounded-lg text-base border border-sky-500/40 bg-sky-500/20 text-sky-200 hover:bg-sky-500/30 transition shrink-0">
        🎯
      </button>
      <button id="muteBtn" type="button" title="音效開關" aria-label="音效開關" class="w-9 h-9 flex items-center justify-center rounded-lg text-base border border-slate-700 bg-slate-800/80 text-slate-200 hover:bg-slate-700 transition shrink-0">
        🔊
      </button>
      <button id="settingsBtn" type="button" title="遊戲設定" aria-label="遊戲設定" class="w-9 h-9 flex items-center justify-center rounded-lg text-base border border-slate-700 bg-slate-800/80 text-slate-200 hover:bg-slate-700 transition shrink-0">
        ⚙️
      </button>
      <button id="pauseBtn" type="button" title="暫停 / 繼續" aria-label="暫停或繼續" class="w-9 h-9 flex items-center justify-center rounded-lg text-base border border-slate-700 bg-slate-800/80 text-slate-200 hover:bg-slate-700 transition disabled:opacity-40 shrink-0" disabled>
        ⏸️
      </button>
    </div>
  </header>

  <!-- Main Canvas Stage -->
  <main id="stageWrap" class="relative flex-1 w-full overflow-hidden">
    <canvas id="gameCanvas"></canvas>

    <!-- Active Power-up, Bounty Mission & Combo Badges -->
    <div class="pointer-events-none absolute top-3 left-3 z-10 flex flex-col gap-1.5">
      <div id="bountyHud" class="hidden px-2.5 py-1 rounded-lg bg-slate-950/80 border border-amber-400/35 text-amber-200 text-[11px] font-semibold shadow-md"></div>
      <div id="powerupHud" class="flex flex-col gap-1.5"></div>
    </div>
    <div id="comboHud" class="pointer-events-none hidden absolute top-3 right-3 z-10 px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/50 text-amber-200 text-xs sm:text-sm font-extrabold shadow-lg shadow-amber-500/15"></div>

    <!-- Boss Top HP Bar -->
    <div id="bossHud" class="pointer-events-none hidden absolute top-3 left-1/2 -translate-x-1/2 z-10 w-64 sm:w-80 bg-slate-950/85 border border-amber-500/45 rounded-xl px-3 py-1.5 shadow-lg">
      <div class="flex items-center justify-between text-[11px] font-bold text-amber-300 mb-1">
        <span>⚠️ 巨型首領</span>
        <span id="bossHpText" class="tabular-nums">100%</span>
      </div>
      <div class="w-full h-2 rounded-full bg-slate-800 overflow-hidden">
        <div id="bossHpBar" class="h-full bg-gradient-to-r from-amber-500 to-rose-500 transition-all duration-100" style="width:100%"></div>
      </div>
    </div>

    <!-- Start Overlay -->
    <div id="startOverlay" class="absolute inset-0 z-30 flex items-center justify-center p-4 bg-slate-950/70">
      <div class="glass-panel rounded-2xl p-5 sm:p-7 max-w-lg w-full max-h-[92vh] overflow-y-auto text-center">
        <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-500/15 border border-sky-400/30 text-sky-300 text-xs font-semibold mb-3">
          ARCADE SHOOTER
        </div>
        <h1 class="text-2xl sm:text-4xl font-extrabold tracking-tight text-white neon-text mb-2">
          星際霓虹防衛戰
        </h1>
        <p class="text-sm text-slate-300 mb-5 leading-relaxed">
          駕駛戰機擊退敵方艦隊，收集能量道具強化火力，並在每 5 波迎戰巨型首領！
        </p>

        <div class="grid grid-cols-2 gap-2.5 text-left text-xs bg-slate-900/70 rounded-xl p-3.5 mb-6 border border-slate-800">
          <div>
            <div class="text-sky-400 font-semibold mb-0.5">鍵盤操作</div>
            <div class="text-slate-300">方向鍵 / WASD 移動</div>
            <div class="text-slate-300">空白鍵 射擊 · C 閃避 · E 技能 · Q 光波</div>
          </div>
          <div>
            <div class="text-purple-400 font-semibold mb-0.5">觸控 / 滑鼠</div>
            <div class="text-slate-300">拖曳畫面移動戰機</div>
            <div class="text-slate-300">支援自動射擊切換</div>
          </div>
        </div>

        <div class="mb-3.5 text-left">
          <div class="flex items-center justify-between mb-1.5">
            <span class="text-[11px] font-semibold text-slate-400">選擇或解鎖戰機</span>
            <span id="shipUnlockHint" class="text-[11px] font-semibold text-amber-300"></span>
          </div>
          <div class="grid grid-cols-2 sm:grid-cols-3 gap-2" id="startShipGroup"></div>
        </div>

        <div class="mb-4 text-left">
          <div class="text-[11px] font-semibold text-slate-400 mb-1.5">進入難度</div>
          <div class="grid grid-cols-3 gap-2" id="startDifficultyGroup">
            <button type="button" data-diff="easy" class="diff-chip py-1.5 rounded-lg text-xs font-semibold border border-slate-700 bg-slate-900/80 text-slate-300 hover:border-sky-400/50 transition">簡單</button>
            <button type="button" data-diff="normal" class="diff-chip py-1.5 rounded-lg text-xs font-semibold border border-sky-400 bg-sky-500/20 text-sky-200 transition">普通</button>
            <button type="button" data-diff="hard" class="diff-chip py-1.5 rounded-lg text-xs font-semibold border border-slate-700 bg-slate-900/80 text-slate-300 hover:border-sky-400/50 transition">困難</button>
          </div>
        </div>

        <div class="flex flex-col gap-2">
          <button id="startBtn" type="button" class="w-full py-3 px-6 rounded-xl font-bold text-base bg-gradient-to-r from-sky-500 to-indigo-500 hover:from-sky-400 hover:to-indigo-400 text-white shadow-lg shadow-sky-500/25 transition transform active:scale-[0.98]">
            開始任務
          </button>
          <div class="grid grid-cols-3 gap-2">
            <button id="startUpgradeBtn" type="button" class="py-2.5 px-2 rounded-xl font-semibold text-xs sm:text-sm bg-amber-500/20 hover:bg-amber-500/30 text-amber-200 border border-amber-500/40 transition whitespace-nowrap">
              🛠️ 戰機升級
            </button>
            <button id="startGachaBtn" type="button" class="py-2.5 px-2 rounded-xl font-semibold text-xs sm:text-sm bg-fuchsia-500/20 hover:bg-fuchsia-500/30 text-fuchsia-200 border border-fuchsia-500/40 transition whitespace-nowrap">
              🎰 抽獎＆寵物
            </button>
            <button id="startSettingsBtn" type="button" class="py-2.5 px-2 rounded-xl font-semibold text-xs sm:text-sm bg-slate-800/90 hover:bg-slate-700 text-slate-200 border border-slate-700 transition whitespace-nowrap">
              ⚙️ 設定
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Pause Overlay -->
    <div id="pauseOverlay" class="hidden absolute inset-0 z-30 flex items-center justify-center p-4 bg-slate-950/70">
      <div class="glass-panel rounded-2xl p-6 max-w-xs w-full text-center">
        <h2 class="text-2xl font-extrabold text-white mb-2">遊戲暫停</h2>
        <p class="text-xs text-slate-400 mb-5">按 P 鍵或點擊下方按鈕繼續</p>
        <div class="flex flex-col gap-2.5">
          <button id="resumeBtn" type="button" class="w-full py-2.5 rounded-xl font-bold bg-sky-500 hover:bg-sky-400 text-white transition">
            繼續遊戲
          </button>
          <button id="pauseUpgradeBtn" type="button" class="w-full py-2.5 rounded-xl font-semibold bg-amber-500/20 hover:bg-amber-500/30 text-amber-200 border border-amber-500/40 transition">
            🛠️ 戰機升級
          </button>
          <button id="pauseSettingsBtn" type="button" class="w-full py-2.5 rounded-xl font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition">
            ⚙️ 遊戲設定
          </button>
          <button id="restartFromPauseBtn" type="button" class="w-full py-2.5 rounded-xl font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition">
            重新開始
          </button>
          <button id="menuFromPauseBtn" type="button" class="w-full py-2 rounded-xl font-semibold text-xs text-slate-400 hover:text-slate-200 transition">
            返回主選單
          </button>
        </div>
      </div>
    </div>

    <!-- Game Over Overlay -->
    <div id="gameOverOverlay" class="hidden absolute inset-0 z-30 flex items-center justify-center p-4 bg-slate-950/75">
      <div class="glass-panel rounded-2xl p-6 sm:p-8 max-w-sm w-full text-center">
        <div class="text-xs font-bold uppercase tracking-widest text-rose-400 mb-1">Mission Failed</div>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-white mb-4">戰機已被擊毀</h2>
        <div class="grid grid-cols-2 gap-2.5 mb-5">
          <div class="bg-slate-900/80 rounded-xl p-3 border border-slate-800">
            <div class="text-[11px] text-slate-400">最終分數</div>
            <div id="finalScoreEl" class="text-xl sm:text-2xl font-extrabold text-sky-300 tabular-nums">0</div>
          </div>
          <div class="bg-slate-900/80 rounded-xl p-3 border border-slate-800">
            <div class="text-[11px] text-slate-400">抵達波數</div>
            <div id="finalWaveEl" class="text-xl sm:text-2xl font-extrabold text-emerald-300 tabular-nums">1</div>
          </div>
          <div class="bg-slate-900/80 rounded-xl p-2.5 border border-slate-800">
            <div class="text-[11px] text-slate-400">擊毀敵機</div>
            <div id="finalKillsEl" class="text-lg font-extrabold text-purple-300 tabular-nums">0</div>
          </div>
          <div class="bg-slate-900/80 rounded-xl p-2.5 border border-slate-800">
            <div class="text-[11px] text-slate-400">最高連擊</div>
            <div id="finalComboEl" class="text-lg font-extrabold text-amber-300 tabular-nums">0</div>
          </div>
        </div>
        <div class="flex flex-col gap-2.5">
          <button id="reviveBtn" type="button" class="w-full py-2.5 px-6 rounded-xl font-bold text-sm bg-gradient-to-r from-emerald-500 to-cyan-500 hover:from-emerald-400 hover:to-cyan-400 text-slate-950 shadow-lg shadow-emerald-500/25 transition disabled:opacity-45 disabled:cursor-not-allowed">
            💎 緊急修復復活 (💎 50)
          </button>
          <button id="restartBtn" type="button" class="w-full py-3 px-6 rounded-xl font-bold text-base bg-gradient-to-r from-sky-500 to-indigo-500 hover:from-sky-400 hover:to-indigo-400 text-white shadow-lg shadow-sky-500/25 transition">
            再玩一次
          </button>
          <button id="overUpgradeBtn" type="button" class="w-full py-2.5 rounded-xl font-semibold text-sm bg-amber-500/20 hover:bg-amber-500/30 text-amber-200 border border-amber-500/40 transition">
            🛠️ 戰機升級
          </button>
          <button id="menuFromOverBtn" type="button" class="w-full py-2 rounded-xl font-semibold text-xs text-slate-400 hover:text-slate-200 transition">
            返回主選單
          </button>
        </div>
      </div>
    </div>

    <!-- Roguelite Wave Perk Draft Overlay -->
    <div id="perkOverlay" class="hidden absolute inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/82">
      <div class="glass-panel rounded-2xl p-5 sm:p-6 max-w-xl w-full text-center">
        <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-400/35 text-emerald-300 text-xs font-semibold mb-2">
          WAVE CLEAR · 戰術補給
        </div>
        <h2 class="text-xl sm:text-2xl font-extrabold text-white mb-1">選擇本局強化模組</h2>
        <p class="text-xs text-slate-400 mb-4">挑選 1 項即時增益效果，立即迎戰下一波敵軍</p>
        <div id="perkCardsEl" class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-left"></div>
      </div>
    </div>

    <!-- Enemy Codex Modal Overlay -->
    <div id="codexOverlay" class="hidden absolute inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/82">
      <div class="glass-panel rounded-2xl p-5 sm:p-6 max-w-lg w-full text-left max-h-[90vh] overflow-y-auto">
        <div class="flex items-center justify-between mb-3">
          <div>
            <h2 class="text-xl font-extrabold text-white">👾 敵軍戰機圖鑑</h2>
            <p class="text-xs text-slate-400">掌握各類敵機的造型特徵與攻擊技能</p>
          </div>
          <button id="closeCodexBtn" type="button" class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition">
            ✕
          </button>
        </div>
        <div id="codexListEl" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mb-4"></div>
        <button id="doneCodexBtn" type="button" class="w-full py-2.5 rounded-xl font-bold text-sm bg-gradient-to-r from-rose-500 to-purple-500 hover:from-rose-400 hover:to-purple-400 text-white transition">
          返回
        </button>
      </div>
    </div>

    <!-- Achievements & Career Stats Modal Overlay -->
    <div id="achieveOverlay" class="hidden absolute inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/82">
      <div class="glass-panel rounded-2xl p-5 sm:p-6 max-w-lg w-full text-left max-h-[90vh] overflow-y-auto">
        <div class="flex items-center justify-between mb-3">
          <div>
            <h2 class="text-xl font-extrabold text-white">🏆 成就與生涯戰績</h2>
            <p class="text-xs text-slate-400">達成里程碑即可領取一次性 💎 能量晶獎勵</p>
          </div>
          <button id="closeAchieveBtn" type="button" class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition">
            ✕
          </button>
        </div>

        <div id="careerStatsEl" class="grid grid-cols-4 gap-2 mb-4 text-center"></div>
        <div id="achieveListEl" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mb-4"></div>

        <button id="doneAchieveBtn" type="button" class="w-full py-2.5 rounded-xl font-bold text-sm bg-gradient-to-r from-emerald-500 to-teal-500 hover:from-emerald-400 hover:to-teal-400 text-white transition">
          返回
        </button>
      </div>
    </div>

    <!-- Gacha & Companion PET Modal Overlay -->
    <div id="gachaOverlay" class="hidden absolute inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/85">
      <div class="glass-panel rounded-2xl p-5 sm:p-6 max-w-xl w-full text-left max-h-[90vh] overflow-y-auto">
        <div class="flex items-center justify-between mb-3">
          <div>
            <h2 class="text-xl font-extrabold text-white">🎰 星際量子抽獎 &amp; 🐾 戰寵機庫</h2>
            <p class="text-xs text-slate-400">抽取補給、戰機解鎖與可出戰的僚機寵物（每 15 抽必中傳說）</p>
          </div>
          <div class="flex items-center gap-2">
            <span id="gachaCreditsEl" class="px-3 py-1 rounded-lg bg-amber-500/20 border border-amber-400/40 text-amber-200 text-sm font-extrabold tabular-nums">💎 0</span>
            <button id="closeGachaBtn" type="button" class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition">
              ✕
            </button>
          </div>
        </div>

        <div class="rounded-xl p-3.5 bg-slate-900/90 border border-fuchsia-500/30 mb-4">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div class="text-xs text-slate-300">
              累計抽獎：<span id="gachaTotalEl" class="font-bold text-white tabular-nums">0</span> 次
              <span class="mx-1.5 text-slate-600">|</span>
              距傳說保底：<span id="gachaPityEl" class="font-bold text-amber-300 tabular-nums">15</span> 抽
            </div>
            <div class="text-[11px] text-fuchsia-300">機率：傳說 4% · 史詩 16% · 稀有 32% · 普通 48%</div>
          </div>

          <div class="grid grid-cols-2 gap-2.5">
            <button id="pull1Btn" type="button" class="py-2.5 px-4 rounded-xl font-bold text-sm bg-gradient-to-r from-fuchsia-500 to-purple-500 hover:from-fuchsia-400 hover:to-purple-400 text-white shadow-lg shadow-fuchsia-500/20 transition disabled:opacity-45 disabled:cursor-not-allowed">
              🎲 單抽 (💎 45)
            </button>
            <button id="pull10Btn" type="button" class="py-2.5 px-4 rounded-xl font-bold text-sm bg-gradient-to-r from-amber-500 to-rose-500 hover:from-amber-400 hover:to-rose-400 text-slate-950 shadow-lg shadow-amber-500/20 transition disabled:opacity-45 disabled:cursor-not-allowed">
              ✨ 十連抽 (💎 400)
            </button>
          </div>

          <div id="gachaResultsEl" class="hidden mt-3 pt-3 border-t border-slate-800 grid grid-cols-2 sm:grid-cols-5 gap-2"></div>
        </div>

        <div class="mb-4">
          <div class="flex items-center justify-between mb-2">
            <div>
              <h3 class="text-sm font-extrabold text-emerald-300">🐾 戰機僚機寵物（PET）</h3>
              <p class="text-[11px] text-slate-400">出戰寵物會緊跟戰機並自動攻擊或提供專屬增益，重複抽中可升至 ★5</p>
            </div>
          </div>
          <div id="petListEl" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
        </div>

        <button id="doneGachaBtn" type="button" class="w-full py-2.5 rounded-xl font-bold text-sm bg-gradient-to-r from-fuchsia-500 to-indigo-500 hover:from-fuchsia-400 hover:to-indigo-400 text-white transition">
          完成並返回
        </button>
      </div>
    </div>

    <!-- Upgrade Hangar Modal Overlay -->
    <div id="upgradeOverlay" class="hidden absolute inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/82">
      <div class="glass-panel rounded-2xl p-5 sm:p-6 max-w-lg w-full text-left max-h-[90vh] overflow-y-auto">
        <div class="flex items-center justify-between mb-3">
          <div>
            <h2 class="text-xl font-extrabold text-white">戰機升級機庫</h2>
            <p class="text-xs text-slate-400">擊毀敵機收集能量晶，永久強化戰機性能</p>
          </div>
          <div class="flex items-center gap-2">
            <span id="hangarCreditsEl" class="px-3 py-1 rounded-lg bg-amber-500/20 border border-amber-400/40 text-amber-200 text-sm font-extrabold tabular-nums">💎 0</span>
            <button id="closeUpgradeBtn" type="button" class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition">
              ✕
            </button>
          </div>
        </div>

        <div id="upgradeListEl" class="grid grid-cols-1 sm:grid-cols-2 gap-3 my-4"></div>

        <div class="mt-4 pt-4 border-t border-slate-800">
          <div class="flex items-center justify-between mb-2">
            <div>
              <h3 class="text-sm font-extrabold text-cyan-300">🎯 戰術補給庫</h3>
              <p class="text-[11px] text-slate-400">可重複購買的單局消耗品與戰鬥信標</p>
            </div>
          </div>
          <div id="consumableListEl" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5"></div>
        </div>

        <div class="mt-4 pt-4 border-t border-slate-800 mb-4">
          <div class="flex items-center justify-between mb-2">
            <div>
              <h3 class="text-sm font-extrabold text-amber-300">🌌 無限星核超頻</h3>
              <p class="text-[11px] text-slate-400">全 6 項基礎強化達 Lv.10 後解鎖無限等級</p>
            </div>
            <span id="overclockBadgeEl" class="text-[11px] font-bold px-2 py-0.5 rounded bg-slate-800 text-slate-300">0/6 滿級</span>
          </div>
          <div id="overclockListEl" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5"></div>
        </div>

        <button id="doneUpgradeBtn" type="button" class="w-full py-2.5 rounded-xl font-bold text-sm bg-gradient-to-r from-sky-500 to-indigo-500 hover:from-sky-400 hover:to-indigo-400 text-white transition">
          完成並返回
        </button>
      </div>
    </div>

    <!-- Settings Modal Overlay -->
    <div id="settingsOverlay" class="hidden absolute inset-0 z-40 flex items-center justify-center p-4 bg-slate-950/80">
      <div class="glass-panel rounded-2xl p-5 sm:p-6 max-w-md w-full text-left">
        <div class="flex items-center justify-between mb-4">
          <h2 class="text-xl font-extrabold text-white">遊戲設定</h2>
          <button id="closeSettingsBtn" type="button" class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition">
            ✕ 關閉
          </button>
        </div>

        <div class="space-y-4 text-sm">
          <!-- Difficulty -->
          <div>
            <div class="text-xs font-semibold text-slate-300 mb-1.5">遊戲難度</div>
            <div class="grid grid-cols-3 gap-2" id="settingsDifficultyGroup">
              <button type="button" data-diff="easy" class="settings-diff-btn py-2 rounded-lg text-xs font-semibold border border-slate-700 bg-slate-900/80 text-slate-300 transition">簡單</button>
              <button type="button" data-diff="normal" class="settings-diff-btn py-2 rounded-lg text-xs font-semibold border border-sky-400 bg-sky-500/20 text-sky-200 transition">普通</button>
              <button type="button" data-diff="hard" class="settings-diff-btn py-2 rounded-lg text-xs font-semibold border border-slate-700 bg-slate-900/80 text-slate-300 transition">困難</button>
            </div>
          </div>

          <!-- Volume -->
          <div>
            <div class="flex items-center justify-between text-xs font-semibold text-slate-300 mb-1.5">
              <span>音效音量</span>
              <span id="volumeValEl" class="text-sky-300 tabular-nums">80%</span>
            </div>
            <input id="volumeSlider" type="range" min="0" max="100" step="5" value="80" class="w-full accent-sky-400 cursor-pointer" />
          </div>

          <!-- Ship Speed -->
          <div>
            <div class="flex items-center justify-between text-xs font-semibold text-slate-300 mb-1.5">
              <span>戰機移動速度</span>
              <span id="speedValEl" class="text-purple-300">標準</span>
            </div>
            <input id="speedSlider" type="range" min="280" max="520" step="30" value="390" class="w-full accent-purple-400 cursor-pointer" />
          </div>

          <!-- Toggles -->
          <div class="flex items-center justify-between py-1">
            <div>
              <div class="text-xs font-semibold text-slate-200">自動射擊</div>
              <div class="text-[11px] text-slate-400">開啟後無需長按空白鍵或開火鈕</div>
            </div>
            <button id="settingsAutoFireBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs font-semibold border border-sky-500/40 bg-sky-500/20 text-sky-200 transition">
              開啟
            </button>
          </div>

          <div class="flex items-center justify-between py-1">
            <div>
              <div class="text-xs font-semibold text-slate-200">背景合成節拍</div>
              <div class="text-[11px] text-slate-400">戰鬥時播放低音脈衝電子節拍</div>
            </div>
            <button id="settingsBgmBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs font-semibold border border-sky-500/40 bg-sky-500/20 text-sky-200 transition">
              開啟
            </button>
          </div>

          <div class="flex items-center justify-between py-1">
            <div>
              <div class="text-xs font-semibold text-slate-200">螢幕觸控按鍵</div>
              <div class="text-[11px] text-slate-400">在畫面下方顯示左右移動與開火鈕</div>
            </div>
            <button id="settingsTouchBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-700 bg-slate-800 text-slate-200 transition">
              自動
            </button>
          </div>

          <!-- Reset High Score -->
          <div class="pt-2 border-t border-slate-800 flex items-center justify-between">
            <span class="text-xs text-slate-400">清除本地最高分紀錄</span>
            <button id="resetScoreBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs font-semibold border border-rose-500/35 bg-rose-500/15 text-rose-300 hover:bg-rose-500/25 transition">
              重設紀錄
            </button>
          </div>
        </div>

        <button id="saveSettingsBtn" type="button" class="mt-5 w-full py-2.5 rounded-xl font-bold text-sm bg-gradient-to-r from-sky-500 to-indigo-500 hover:from-sky-400 hover:to-indigo-400 text-white transition">
          完成並返回
        </button>
      </div>
    </div>

    <!-- Active Ship & Energy Wave Skill Buttons -->
    <div id="skillBar" class="hidden absolute bottom-16 sm:bottom-5 right-3 sm:right-4 z-20 flex items-center gap-1.5 sm:gap-2">
      <button id="orbitalBtn" type="button" class="hidden px-2.5 py-2 rounded-xl font-bold text-xs sm:text-sm border border-amber-400/70 bg-slate-900/90 text-amber-200 shadow-lg shadow-amber-500/20 hover:bg-amber-500/25 transition active:scale-95">
        ☄️ 轟炸 [R]
      </button>
      <button id="dashBtn" type="button" class="px-2.5 py-2 rounded-xl font-bold text-xs sm:text-sm border border-purple-400/60 bg-slate-900/90 text-purple-200 shadow-lg hover:bg-purple-500/25 transition active:scale-95">
        💨 閃避 [C]
      </button>
      <button id="waveSkillBtn" type="button" class="px-3 py-2 rounded-xl font-bold text-xs sm:text-sm border border-cyan-400/60 bg-slate-900/90 text-cyan-200 shadow-lg shadow-cyan-500/20 hover:bg-cyan-500/25 transition active:scale-95">
        🌊 能量光波 [Q]
      </button>
      <button id="skillBtn" type="button" class="px-3.5 py-2 rounded-xl font-bold text-xs sm:text-sm border border-sky-400/60 bg-slate-900/90 text-sky-200 shadow-lg shadow-sky-500/20 hover:bg-sky-500/25 transition active:scale-95">
        ⚡ 技能就緒 [E]
      </button>
    </div>

    <!-- Mobile / Touch On-Screen Controls -->
    <div id="touchBar" class="sm:hidden pointer-events-none absolute bottom-3 left-3 right-3 z-20 flex items-end justify-between">
      <div class="pointer-events-auto flex items-center gap-2">
        <button id="touchLeft" type="button" class="w-12 h-12 rounded-full bg-slate-900/75 border border-sky-500/35 text-sky-200 font-bold text-lg active:bg-sky-500/40" aria-label="向左移動">◀</button>
        <button id="touchRight" type="button" class="w-12 h-12 rounded-full bg-slate-900/75 border border-sky-500/35 text-sky-200 font-bold text-lg active:bg-sky-500/40" aria-label="向右移動">▶</button>
      </div>
      <button id="touchFire" type="button" class="pointer-events-auto px-4 h-12 rounded-full bg-rose-500/30 border border-rose-400/50 text-rose-100 font-bold text-sm active:bg-rose-500/60">
        開火
      </button>
    </div>
  </main>

  <script>
    (() => {
      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');
      const stageWrap = document.getElementById('stageWrap');

      const scoreEl = document.getElementById('scoreEl');
      const highScoreEl = document.getElementById('highScoreEl');
      const waveEl = document.getElementById('waveEl');
      const creditsEl = document.getElementById('creditsEl');
      const livesEl = document.getElementById('livesEl');
      const powerupHud = document.getElementById('powerupHud');
      const bountyHud = document.getElementById('bountyHud');
      const comboHud = document.getElementById('comboHud');
      const bossHud = document.getElementById('bossHud');
      const bossHpText = document.getElementById('bossHpText');
      const bossHpBar = document.getElementById('bossHpBar');
      const perkOverlay = document.getElementById('perkOverlay');
      const perkCardsEl = document.getElementById('perkCardsEl');

      const startOverlay = document.getElementById('startOverlay');
      const pauseOverlay = document.getElementById('pauseOverlay');
      const gameOverOverlay = document.getElementById('gameOverOverlay');
      const finalScoreEl = document.getElementById('finalScoreEl');
      const finalWaveEl = document.getElementById('finalWaveEl');
      const finalKillsEl = document.getElementById('finalKillsEl');
      const finalComboEl = document.getElementById('finalComboEl');

      const startBtn = document.getElementById('startBtn');
      const startUpgradeBtn = document.getElementById('startUpgradeBtn');
      const startSettingsBtn = document.getElementById('startSettingsBtn');
      const upgradeBtn = document.getElementById('upgradeBtn');
      const achieveBtn = document.getElementById('achieveBtn');
      const codexBtn = document.getElementById('codexBtn');
      const codexOverlay = document.getElementById('codexOverlay');
      const codexListEl = document.getElementById('codexListEl');
      const closeCodexBtn = document.getElementById('closeCodexBtn');
      const doneCodexBtn = document.getElementById('doneCodexBtn');
      const settingsBtn = document.getElementById('settingsBtn');
      const achieveOverlay = document.getElementById('achieveOverlay');
      const careerStatsEl = document.getElementById('careerStatsEl');
      const achieveListEl = document.getElementById('achieveListEl');
      const closeAchieveBtn = document.getElementById('closeAchieveBtn');
      const doneAchieveBtn = document.getElementById('doneAchieveBtn');
      const settingsBgmBtn = document.getElementById('settingsBgmBtn');
      const pauseBtn = document.getElementById('pauseBtn');
      const resumeBtn = document.getElementById('resumeBtn');
      const pauseUpgradeBtn = document.getElementById('pauseUpgradeBtn');
      const pauseSettingsBtn = document.getElementById('pauseSettingsBtn');
      const restartFromPauseBtn = document.getElementById('restartFromPauseBtn');
      const menuFromPauseBtn = document.getElementById('menuFromPauseBtn');
      const restartBtn = document.getElementById('restartBtn');
      const overUpgradeBtn = document.getElementById('overUpgradeBtn');
      const menuFromOverBtn = document.getElementById('menuFromOverBtn');

      const upgradeOverlay = document.getElementById('upgradeOverlay');
      const hangarCreditsEl = document.getElementById('hangarCreditsEl');
      const upgradeListEl = document.getElementById('upgradeListEl');
      const consumableListEl = document.getElementById('consumableListEl');
      const overclockListEl = document.getElementById('overclockListEl');
      const overclockBadgeEl = document.getElementById('overclockBadgeEl');
      const reviveBtn = document.getElementById('reviveBtn');
      const orbitalBtn = document.getElementById('orbitalBtn');
      const gachaBtn = document.getElementById('gachaBtn');
      const startGachaBtn = document.getElementById('startGachaBtn');
      const gachaOverlay = document.getElementById('gachaOverlay');
      const closeGachaBtn = document.getElementById('closeGachaBtn');
      const doneGachaBtn = document.getElementById('doneGachaBtn');
      const gachaCreditsEl = document.getElementById('gachaCreditsEl');
      const gachaTotalEl = document.getElementById('gachaTotalEl');
      const gachaPityEl = document.getElementById('gachaPityEl');
      const pull1Btn = document.getElementById('pull1Btn');
      const pull10Btn = document.getElementById('pull10Btn');
      const gachaResultsEl = document.getElementById('gachaResultsEl');
      const petListEl = document.getElementById('petListEl');
      const closeUpgradeBtn = document.getElementById('closeUpgradeBtn');
      const doneUpgradeBtn = document.getElementById('doneUpgradeBtn');
      const muteBtn = document.getElementById('muteBtn');
      const autoFireBtn = document.getElementById('autoFireBtn');

      const settingsOverlay = document.getElementById('settingsOverlay');
      const closeSettingsBtn = document.getElementById('closeSettingsBtn');
      const saveSettingsBtn = document.getElementById('saveSettingsBtn');
      const volumeSlider = document.getElementById('volumeSlider');
      const volumeValEl = document.getElementById('volumeValEl');
      const speedSlider = document.getElementById('speedSlider');
      const speedValEl = document.getElementById('speedValEl');
      const settingsAutoFireBtn = document.getElementById('settingsAutoFireBtn');
      const settingsTouchBtn = document.getElementById('settingsTouchBtn');
      const resetScoreBtn = document.getElementById('resetScoreBtn');
      const touchBar = document.getElementById('touchBar');
      const skillBar = document.getElementById('skillBar');
      const dashBtn = document.getElementById('dashBtn');
      const waveSkillBtn = document.getElementById('waveSkillBtn');
      const skillBtn = document.getElementById('skillBtn');

      const touchLeft = document.getElementById('touchLeft');
      const touchRight = document.getElementById('touchRight');
      const touchFire = document.getElementById('touchFire');

      const STORAGE_KEY = 'neon_star_defender_high_score';
      const SETTINGS_KEY = 'neon_star_defender_settings';
      const HANGAR_KEY = 'neon_star_defender_hangar';
      const CAREER_KEY = 'neon_star_defender_career';

      const CODEX_DEFS = [
        { name: '紅翼截擊機', wave: '第 1 波起', color: '#fb7185', desc: '基礎編隊戰機，會進行橫向閃避並發射電漿彈。' },
        { name: '閃電無人機', wave: '第 2 波起', color: '#fb923c', desc: '高速之字形穿梭，具備積極閃避子彈的靈巧 AI。' },
        { name: '分裂護衛艦', wave: '第 3 波起', color: '#2dd4bf', desc: '擊毀後會分裂成兩架高速小型無人機俯衝。' },
        { name: '雙體重裝艦', wave: '第 3 波起', color: '#c084fc', desc: '自帶藍色能量護盾，並會投擲可擊毀的引信炸彈。' },
        { name: '翡翠狙擊機', wave: '第 4 波起', color: '#34d399', desc: '懸停鎖定玩家位置，雷射預警後發射高速狙擊彈。' },
        { name: '引力干擾機', wave: '第 5 波起', color: '#818cf8', desc: '旋轉六角脈衝核心，定期釋放四向斜角彈幕。' },
        { name: '疾速星體', wave: '第 6 波起', color: '#f472b6', desc: '旋轉四角飛鏢造型，會持續追蹤玩家橫軸衝撞。' },
        { name: '黃金無畏首領', wave: '每 5 波', color: '#f59e0b', desc: '具備厚重護盾與雙階段狂暴，能蓄能發射 2 傷高能光波與炸彈。' }
      ];

      const ACHIEVE_DEFS = [
        { id: 'kills50', name: '新銳獵手', desc: '累計擊毀 50 架敵機', reward: 15, check: (c) => c.totalKills >= 50 },
        { id: 'kills300', name: '王牌殲滅者', desc: '累計擊毀 300 架敵機', reward: 40, check: (c) => c.totalKills >= 300 },
        { id: 'wave5', name: '首領討伐者', desc: '擊敗 1 位巨型首領', reward: 20, check: (c) => c.bossesDefeated >= 1 },
        { id: 'wave10', name: '深空傳奇', desc: '單局抵達第 10 波', reward: 45, check: (c) => c.bestWave >= 10 },
        { id: 'combo20', name: '連擊大師', desc: '達成 20 連擊', reward: 20, check: (c) => c.bestCombo >= 20 },
        { id: 'ships3', name: '艦隊指揮官', desc: '解鎖至少 3 架戰機', reward: 30, check: (c, s) => s.unlockedShips.length >= 3 },
        { id: 'maxUp', name: '極限改裝', desc: '將任一強化升至 Lv.10', reward: 50, check: (c, s) => Object.values(s.upgrades).some((v) => v >= 10) },
        { id: 'games5', name: '星際老兵', desc: '完成 5 場防衛任務', reward: 15, check: (c) => c.totalGames >= 5 }
      ];

      const SHIP_DEFS = {
        striker: {
          name: '蒼穹遊俠',
          trait: '均衡型',
          skillName: '全彈齊射',
          skillCd: 10,
          unlockCost: 0,
          svgPoints: '24,4 31,18 44,34 41,40 32,35 29,39 19,39 16,35 7,40 4,34 17,18',
          primary: '#38bdf8',
          light: '#f0f9ff',
          dark: '#1e3a8a',
          cockpit: '#67e8f9',
          dmgMult: 1.0,
          speedMult: 1.0,
          rateMult: 1.0,
          bonusLives: 0,
          startShield: false,
          hitbox: 0.38
        },
        falcon: {
          name: '烈焰隼號',
          trait: '+15% 傷害',
          skillName: '烈焰消彈波',
          skillCd: 11,
          unlockCost: 80,
          svgPoints: '24,3 29,18 42,11 45,31 33,38 28,34 20,34 15,38 3,31 6,11 19,18',
          primary: '#fb7185',
          light: '#fff1f2',
          dark: '#881337',
          cockpit: '#fdba74',
          dmgMult: 1.15,
          speedMult: 1.05,
          rateMult: 1.0,
          bonusLives: 0,
          startShield: false,
          hitbox: 0.38
        },
        phantom: {
          name: '幽影幻翼',
          trait: '+18% 速度',
          skillName: '相位閃現',
          skillCd: 8.5,
          unlockCost: 140,
          svgPoints: '24,2 34,20 43,32 31,40 24,34 17,40 5,32 14,20',
          primary: '#c084fc',
          light: '#faf5ff',
          dark: '#4c1d95',
          cockpit: '#f0abfc',
          dmgMult: 1.0,
          speedMult: 1.18,
          rateMult: 0.92,
          bonusLives: 0,
          startShield: false,
          hitbox: 0.32
        },
        rail: {
          name: '翡翠雷射',
          trait: '+15% 射速',
          skillName: '貫穿雷射砲',
          skillCd: 10,
          unlockCost: 180,
          svgPoints: '20,3 20,17 6,28 9,39 21,34 24,41 27,34 39,39 42,28 28,17 28,3 24,11',
          primary: '#34d399',
          light: '#ecfdf5',
          dark: '#064e3b',
          cockpit: '#6ee7b7',
          dmgMult: 1.05,
          speedMult: 1.02,
          rateMult: 0.85,
          bonusLives: 0,
          startShield: false,
          hitbox: 0.36
        },
        aegis: {
          name: '黃金聖盾',
          trait: '+1命+護盾',
          skillName: '絕對防壁',
          skillCd: 12,
          unlockCost: 250,
          svgPoints: '24,5 33,13 46,26 44,39 34,39 31,34 17,34 14,39 4,39 2,26 15,13',
          primary: '#fbbf24',
          light: '#fefce8',
          dark: '#78350f',
          cockpit: '#fde047',
          dmgMult: 1.05,
          speedMult: 0.95,
          rateMult: 1.0,
          bonusLives: 1,
          startShield: true,
          hitbox: 0.40
        },
        aurora: {
          name: '極光風暴',
          trait: '全能攔截',
          skillName: '時空凍結場',
          skillCd: 13,
          unlockCost: 320,
          svgPoints: '24,2 30,15 45,18 37,29 41,40 24,35 7,40 11,29 3,18 18,15',
          primary: '#2dd4bf',
          light: '#f0fdfa',
          dark: '#134e4a',
          cockpit: '#99f6e4',
          dmgMult: 1.1,
          speedMult: 1.1,
          rateMult: 0.92,
          bonusLives: 0,
          startShield: true,
          hitbox: 0.36
        }
      };

      const PERK_POOL = [
        { id: 'dmg', icon: '🔥', title: '電漿增幅', desc: '本局所有武器傷害 +20%', apply: (s) => { s.runPerks.dmgMult += 0.20; } },
        { id: 'rate', icon: '⚡', title: '射控超頻', desc: '本局射擊冷卻縮短 15%', apply: (s) => { s.runPerks.rateMult *= 0.85; } },
        { id: 'cd', icon: '🌊', title: '極速充能', desc: '本局光波與戰機技能冷卻 -20%', apply: (s) => { s.runPerks.cdMult *= 0.80; } },
        { id: 'shield', icon: '🛡️', title: '緊急護盾', desc: '立即啟動護盾並恢復 1 點生命', apply: (s) => { s.player.shield = true; s.lives = Math.min(s.lives + 1, 9); } },
        { id: 'crit', icon: '🎯', title: '精準鎖定', desc: '本局雙倍爆擊率 +12%', apply: (s) => { s.runPerks.bonusCrit += 12; } },
        { id: 'gems', icon: '💎', title: '星際補給', desc: '立即獲得 💎 +10 能量晶', apply: (s) => { s.credits += 10; saveHangar(); } }
      ];

      const BOUNTY_POOL = [
        { id: 'kills', label: '擊毀敵機', target: 15, reward: 8 },
        { id: 'combo', label: '達成連擊', target: 10, reward: 10 },
        { id: 'bombs', label: '攔截炸彈', target: 3, reward: 10 },
        { id: 'wave', label: '無傷通過當前波次', target: 1, reward: 12 }
      ];

      const PET_DEFS = {
        drone: {
          id: 'drone',
          name: '🤖 浮游砲機',
          rarity: 'common',
          rarityLabel: '普通',
          color: '#38bdf8',
          adoptCost: 60,
          desc: '自動發射雷射彈支援攻擊，升星提升傷害與射速'
        },
        fox: {
          id: 'fox',
          name: '🦊 星狐靈',
          rarity: 'rare',
          rarityLabel: '稀有',
          color: '#f472b6',
          adoptCost: 110,
          desc: '擴大能量晶與道具磁吸範圍 (+70~145px) 並發射雙發星光彈'
        },
        guardian: {
          id: 'guardian',
          name: '🛡️ 聖盾精靈',
          rarity: 'epic',
          rarityLabel: '史詩',
          color: '#fbbf24',
          adoptCost: 0,
          desc: '定期補充戰機能量護盾，並自動攔截靠近的敵方子彈'
        },
        dragon: {
          id: 'dragon',
          name: '🐉 霓虹幼龍',
          rarity: 'epic',
          rarityLabel: '史詩',
          color: '#34d399',
          adoptCost: 0,
          desc: '噴射可貫穿敵陣的高傷害電漿火球，專剋重裝艦與首領'
        },
        nova: {
          id: 'nova',
          name: '🌟 量子星靈',
          rarity: 'legendary',
          rarityLabel: '傳說',
          color: '#c084fc',
          adoptCost: 0,
          desc: '得分 +15%、技能冷卻 -10%，並自動發射鎖敵量子光束'
        }
      };

      const GACHA_SINGLE_COST = 45;
      const GACHA_TEN_COST = 400;
      const GACHA_PITY_MAX = 15;

      const CONSUMABLE_DEFS = [
        { id: 'shieldPack', name: '🛡️ 強化出擊包', desc: '下局開局 +1 生命與護盾', cost: 25, max: 9 },
        { id: 'overdrivePack', name: '⚡ 狂暴火力包', desc: '下局開局 20 秒三連發+極速', cost: 30, max: 9 },
        { id: 'orbital', name: '☄️ 軌道轟炸信標', desc: '戰時按 [R] 全螢幕雷射清場', cost: 40, max: 5 }
      ];

      const OVERCLOCK_DEFS = [
        { id: 'dmg', name: '⚔️ 星核增幅', desc: '每級永久 +5% 全武器與光波傷害', baseCost: 120, stepCost: 60, format: (lv) => `+${lv * 5}% 傷害` },
        { id: 'cd', name: '💠 充能壓縮', desc: '每級永久 -3% 技能冷卻（最低40%）', baseCost: 120, stepCost: 60, format: (lv) => `-${Math.min(60, lv * 3)}% 冷卻` },
        { id: 'score', name: '✨ 賞金超頻', desc: '每級永久 +10% 分數與 +3% 爆擊', baseCost: 120, stepCost: 60, format: (lv) => `+${lv * 10}% 分 / +${lv * 3}% 爆` }
      ];

      const MAX_UPGRADE_LV = 10;
      const UPGRADE_DEFS = [
        {
          id: 'damage',
          name: '🔥 武器傷害',
          desc: '大幅提升電漿彈威力並進化光束色彩',
          costs: [35, 70, 115, 175, 250, 340, 450, 580, 740],
          values: [1, 1.4, 1.9, 2.5, 3.2, 4.0, 5.0, 6.2, 7.6, 9.5],
          format: (v) => `${v} 傷害`
        },
        {
          id: 'fireRate',
          name: '⚡ 射擊速度',
          desc: '縮短開火冷卻時間，最高可達 250% 射速',
          costs: [35, 70, 115, 175, 250, 340, 450, 580, 740],
          values: [1.0, 0.88, 0.78, 0.69, 0.61, 0.54, 0.49, 0.45, 0.42, 0.40],
          format: (v) => `${Math.round((1 / v) * 100)}% 射速`
        },
        {
          id: 'speed',
          name: '🚀 推進速度',
          desc: '強化引擎推力，高速穿梭彈幕',
          costs: [30, 60, 100, 150, 210, 285, 370, 470, 600],
          values: [0, 35, 70, 105, 140, 175, 210, 245, 280, 315],
          format: (v) => `+${v} 速度`
        },
        {
          id: 'hull',
          name: '🛡️ 裝甲與護盾',
          desc: '增加生命上限；Lv.3 開局護盾，Lv.7 每 2 波自動充能',
          costs: [45, 90, 145, 215, 300, 400, 520, 660, 820],
          values: [0, 1, 1, 2, 2, 3, 3, 4, 4, 5],
          format: (v, lv) => `+${v} 生命${lv >= 7 ? ' + 自動護盾' : lv >= 3 ? ' + 開局護盾' : ''}`
        },
        {
          id: 'multishot',
          name: '🔱 多重彈道',
          desc: '永久解鎖並列與扇形彈道（最多 5 連發）',
          costs: [60, 110, 170, 250, 350, 470, 610, 780, 980],
          values: [1, 1, 2, 2, 3, 3, 4, 4, 5, 5],
          format: (v) => `${v} 連發`
        },
        {
          id: 'magnet',
          name: '🧲 磁力與爆擊',
          desc: '自動吸附道具並提升雙倍爆擊率',
          costs: [40, 80, 130, 190, 265, 355, 460, 585, 730],
          values: [0, 4, 8, 12, 16, 20, 24, 28, 32, 36],
          format: (v, lv) => `${v}% 爆擊${lv >= 2 ? ` · ${lv * 28}px 磁吸` : ''}`
        }
      ];

      const DIFFICULTY_CFG = {
        easy: { label: '簡單', speedMult: 0.8, fireMult: 1.3, lives: 4, scoreMult: 0.85 },
        normal: { label: '普通', speedMult: 1.0, fireMult: 1.0, lives: 3, scoreMult: 1.0 },
        hard: { label: '困難', speedMult: 1.28, fireMult: 0.72, lives: 2, scoreMult: 1.4 }
      };

      let width = 800;
      let height = 600;
      let dpr = 1;
      let rafId = null;
      let lastTime = 0;

      // Audio engine (Web Audio API)
      let audioCtx = null;
      let isMuted = false;
      let masterVolume = 0.8;
      let settingsReturnMode = 'start';
      let upgradeReturnMode = 'start';
      let achieveReturnMode = 'start';
      let codexReturnMode = 'start';
      let gachaReturnMode = 'start';
      let bgmEnabled = true;
      let bgmTimer = 0;
      let bgmStep = 0;
      let resetConfirmPending = false;

      function ensureAudio() {
        if (!audioCtx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) audioCtx = new AudioCtx();
        }
        if (audioCtx && audioCtx.state === 'suspended') {
          audioCtx.resume().catch(() => {});
        }
      }

      function playTone(freq, endFreq, duration, type = 'sine', gainVal = 0.08) {
        if (isMuted || !audioCtx) return;
        try {
          const now = audioCtx.currentTime;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          osc.frequency.exponentialRampToValueAtTime(Math.max(20, endFreq), now + duration);
          gain.gain.setValueAtTime(gainVal * masterVolume, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(now);
          osc.stop(now + duration);
        } catch {}
      }

      function sfxShoot() { playTone(760, 260, 0.09, 'triangle', 0.06); }
      function sfxExplosion() { playTone(180, 42, 0.22, 'sawtooth', 0.11); }
      function sfxHit() { playTone(240, 80, 0.18, 'square', 0.1); }
      function sfxPowerup() {
        playTone(520, 880, 0.12, 'sine', 0.09);
        setTimeout(() => playTone(780, 1240, 0.14, 'sine', 0.08), 70);
      }

      function loadHighScore() {
        try {
          return parseInt(localStorage.getItem(STORAGE_KEY) || '0', 10) || 0;
        } catch {
          return 0;
        }
      }

      function saveHighScore(val) {
        try {
          localStorage.setItem(STORAGE_KEY, String(val));
        } catch {}
      }

      const state = {
        mode: 'start', // 'start' | 'playing' | 'paused' | 'gameover'
        score: 0,
        highScore: loadHighScore(),
        kills: 0,
        combo: 0,
        maxCombo: 0,
        comboTimer: 0,
        feverTimer: 0,
        tookDamageThisWave: false,
        bounty: null,
        career: { totalKills: 0, totalGames: 0, bestWave: 1, bestCombo: 0, bossesDefeated: 0, claimedAchieves: [] },
        runPerks: { dmgMult: 1, rateMult: 1, cdMult: 1, bonusCrit: 0 },
        shipId: 'striker',
        unlockedShips: ['striker'],
        credits: 0,
        upgrades: { damage: 1, fireRate: 1, speed: 1, hull: 1, multishot: 1, magnet: 1 },
        overclock: { dmg: 0, cd: 0, score: 0 },
        consumables: { shieldPack: 0, overdrivePack: 0, orbital: 0 },
        petId: null,
        pets: {},
        gacha: { totalPulls: 0, pityCount: 0 },
        petState: { x: 0, y: 0, fireTimer: 0.8, shieldTimer: 12, zapTimer: 1.5 },
        revivesUsed: 0,
        orbitalBeamTimer: 0,
        wave: 1,
        lives: 3,
        difficulty: 'normal',
        touchMode: 'auto', // 'auto' | 'show' | 'hide'
        autoFire: true,
        shootCooldown: 0,
        skillCooldown: 0,
        waveSkillCooldown: 0,
        dashCooldown: 0,
        dashTimer: 0,
        dashVx: 0,
        dashVy: 0,
        phaseTimer: 0,
        freezeTimer: 0,
        railBeamTimer: 0,
        railBeamX: 0,
        waveBannerTimer: 0,
        enemiesToSpawn: 0,
        spawnTimer: 0,
        bossActive: false,
        time: 0,
        shake: 0,
        nebulae: [],
        stars: [],
        bullets: [],
        playerWaves: [],
        enemyBullets: [],
        enemyWaves: [],
        enemyBombs: [],
        enemies: [],
        particles: [],
        afterimages: [],
        shockwaves: [],
        popups: [],
        powerups: [],
        gems: [],
        keys: {},
        touch: { left: false, right: false, fire: false, dragging: false, dragX: 0, dragY: 0 },
        player: {
          x: 400,
          y: 520,
          w: 40,
          h: 44,
          speed: 390,
          tilt: 0,
          muzzleFlash: 0,
          invuln: 0,
          tripleTimer: 0,
          rapidTimer: 0,
          shield: false
        }
      };

      function initStars() {
        state.stars = [];
        const count = Math.min(180, Math.max(85, Math.floor((width * height) / 5500)));
        for (let i = 0; i < count; i++) {
          const layer = Math.random();
          const depth = layer < 0.55 ? 0 : layer < 0.85 ? 1 : 2;
          state.stars.push({
            x: Math.random() * width,
            y: Math.random() * height,
            r: depth === 0 ? 0.8 : depth === 1 ? 1.4 : 2.1,
            speed: depth === 0 ? 22 : depth === 1 ? 58 : 115,
            alpha: depth === 0 ? 0.35 : depth === 1 ? 0.65 : 0.95,
            twinkle: Math.random() * Math.PI * 2,
            tint: depth === 2 ? '#bae6fd' : depth === 1 ? '#e0e7ff' : '#cbd5e1',
            depth
          });
        }

        state.nebulae = [
          { x: width * 0.22, y: height * 0.28, r: Math.max(width, height) * 0.42, color: 'rgba(56, 189, 248, 0.11)', vy: 8 },
          { x: width * 0.78, y: height * 0.62, r: Math.max(width, height) * 0.46, color: 'rgba(168, 85, 247, 0.10)', vy: 11 },
          { x: width * 0.5, y: height * 0.12, r: Math.max(width, height) * 0.36, color: 'rgba(14, 165, 233, 0.08)', vy: 6 }
        ];
      }

      function resizeCanvas() {
        const rect = stageWrap.getBoundingClientRect();
        width = Math.max(280, Math.floor(rect.width));
        height = Math.max(280, Math.floor(rect.height));
        dpr = Math.min(window.devicePixelRatio || 1, 2);
        canvas.width = width * dpr;
        canvas.height = height * dpr;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

        state.player.x = Math.min(Math.max(state.player.x, 28), width - 28);
        state.player.y = Math.min(Math.max(state.player.y, 40), height - 48);
        if (state.stars.length === 0) initStars();
        render();
      }

      function getUpgradeValue(id) {
        const def = UPGRADE_DEFS.find((d) => d.id === id);
        const lv = Math.min(MAX_UPGRADE_LV, Math.max(1, state.upgrades[id] || 1));
        return def.values[lv - 1];
      }

      function getOverclockDmgMult() {
        return 1 + (state.overclock?.dmg || 0) * 0.05;
      }

      function getOverclockCdMult() {
        const petCd = state.petId === 'nova' && (state.pets.nova || 0) > 0 ? 0.90 : 1.0;
        return Math.max(0.36, (1 - (state.overclock?.cd || 0) * 0.03) * petCd);
      }

      function getOverclockScoreMult() {
        const petScore = state.petId === 'nova' && (state.pets.nova || 0) > 0 ? 1.15 : 1.0;
        return (1 + (state.overclock?.score || 0) * 0.10) * petScore;
      }

      function getOverclockCritBonus() {
        return (state.overclock?.score || 0) * 3;
      }

      function isAllBaseMaxed() {
        return UPGRADE_DEFS.every((d) => (state.upgrades[d.id] || 1) >= MAX_UPGRADE_LV);
      }

      function loadHangar() {
        try {
          const raw = localStorage.getItem(HANGAR_KEY);
          if (!raw) return;
          const h = JSON.parse(raw);
          if (Array.isArray(h.unlockedShips)) {
            const valid = h.unlockedShips.filter((id) => SHIP_DEFS[id]);
            if (!valid.includes('striker')) valid.unshift('striker');
            state.unlockedShips = valid;
          }
          if (h.shipId && SHIP_DEFS[h.shipId] && state.unlockedShips.includes(h.shipId)) {
            state.shipId = h.shipId;
          }
          if (typeof h.credits === 'number' && h.credits >= 0) state.credits = Math.floor(h.credits);
          if (h.upgrades) {
            for (const def of UPGRADE_DEFS) {
              const lv = parseInt(h.upgrades[def.id] || 1, 10);
              state.upgrades[def.id] = Math.min(MAX_UPGRADE_LV, Math.max(1, lv || 1));
            }
          }
          if (h.overclock) {
            for (const def of OVERCLOCK_DEFS) {
              const lv = parseInt(h.overclock[def.id] || 0, 10);
              state.overclock[def.id] = Math.max(0, lv || 0);
            }
          }
          if (h.consumables) {
            for (const def of CONSUMABLE_DEFS) {
              const cnt = parseInt(h.consumables[def.id] || 0, 10);
              state.consumables[def.id] = Math.min(def.max, Math.max(0, cnt || 0));
            }
          }
          if (h.pets && typeof h.pets === 'object') {
            for (const pid of Object.keys(PET_DEFS)) {
              const lv = parseInt(h.pets[pid] || 0, 10);
              if (lv > 0) state.pets[pid] = Math.min(5, lv);
            }
          }
          if (h.petId && PET_DEFS[h.petId] && state.pets[h.petId]) {
            state.petId = h.petId;
          }
          if (h.gacha) {
            state.gacha.totalPulls = Math.max(0, parseInt(h.gacha.totalPulls || 0, 10) || 0);
            state.gacha.pityCount = Math.max(0, Math.min(GACHA_PITY_MAX - 1, parseInt(h.gacha.pityCount || 0, 10) || 0));
          }
        } catch {}
      }

      function saveHangar() {
        try {
          localStorage.setItem(HANGAR_KEY, JSON.stringify({
            shipId: state.shipId,
            unlockedShips: state.unlockedShips,
            credits: state.credits,
            upgrades: state.upgrades,
            overclock: state.overclock,
            consumables: state.consumables,
            petId: state.petId,
            pets: state.pets,
            gacha: state.gacha
          }));
        } catch {}
      }

      function renderUpgradeShop() {
        hangarCreditsEl.textContent = `💎 ${state.credits.toLocaleString()}`;
        upgradeListEl.innerHTML = '';
        for (const def of UPGRADE_DEFS) {
          const lv = state.upgrades[def.id] || 1;
          const isMax = lv >= MAX_UPGRADE_LV;
          const cost = isMax ? 0 : def.costs[lv - 1];
          const canBuy = !isMax && state.credits >= cost;
          const curText = def.format(def.values[lv - 1], lv);
          const nextText = isMax ? '已達最高等級' : def.format(def.values[lv], lv + 1);

          const card = document.createElement('div');
          card.className = 'rounded-xl p-3.5 bg-slate-900/85 border border-slate-800 flex flex-col justify-between gap-2.5';
          card.innerHTML = `
            <div>
              <div class="flex items-center justify-between mb-1">
                <span class="font-bold text-sm text-white">${def.name}</span>
                <span class="text-xs font-extrabold px-2 py-0.5 rounded bg-sky-500/20 text-sky-300">Lv.${lv}/${MAX_UPGRADE_LV}</span>
              </div>
              <p class="text-[11px] text-slate-400 leading-snug mb-2">${def.desc}</p>
              <div class="w-full h-1.5 rounded-full bg-slate-800 overflow-hidden mb-1.5">
                <div class="h-full bg-gradient-to-r from-sky-400 to-amber-400" style="width:${(lv / MAX_UPGRADE_LV) * 100}%"></div>
              </div>
              <div class="text-[11px] text-slate-300">目前：<span class="text-sky-300 font-semibold">${curText}</span></div>
              ${isMax ? '' : `<div class="text-[11px] text-slate-400">下一級：<span class="text-amber-300 font-semibold">${nextText}</span></div>`}
            </div>
            <button type="button" data-upgrade-id="${def.id}" ${canBuy ? '' : 'disabled'}
              class="upgrade-buy-btn w-full py-2 rounded-lg text-xs font-bold transition ${
                isMax
                  ? 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 cursor-default'
                  : canBuy
                    ? 'bg-amber-500 hover:bg-amber-400 text-slate-950 shadow-md shadow-amber-500/20'
                    : 'bg-slate-800 text-slate-500 border border-slate-700 cursor-not-allowed'
              }">
              ${isMax ? '✓ 已滿級' : `升級 (💎 ${cost})`}
            </button>
          `;
          upgradeListEl.appendChild(card);
        }

        upgradeListEl.querySelectorAll('.upgrade-buy-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            const id = btn.dataset.upgradeId;
            const def = UPGRADE_DEFS.find((d) => d.id === id);
            const lv = state.upgrades[id] || 1;
            if (!def || lv >= MAX_UPGRADE_LV) return;
            const cost = def.costs[lv - 1];
            if (state.credits < cost) return;
            state.credits -= cost;
            state.upgrades[id] = lv + 1;
            if (id === 'hull' && state.mode !== 'start') {
              state.lives += 1;
            }
            sfxPowerup();
            saveHangar();
            updateHud();
            renderShipSelector();
            renderUpgradeShop();
          });
        });

        // Render consumables
        if (consumableListEl) {
          consumableListEl.innerHTML = '';
          for (const def of CONSUMABLE_DEFS) {
            const count = state.consumables[def.id] || 0;
            const isFull = count >= def.max;
            const canBuy = !isFull && state.credits >= def.cost;
            const card = document.createElement('div');
            card.className = 'rounded-xl p-3 bg-slate-900/85 border border-slate-800 flex flex-col justify-between gap-2';
            card.innerHTML = `
              <div>
                <div class="flex items-center justify-between mb-1">
                  <span class="font-bold text-xs text-white">${def.name}</span>
                  <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-300 tabular-nums">${count}/${def.max}</span>
                </div>
                <p class="text-[11px] text-slate-400 leading-snug">${def.desc}</p>
              </div>
              <button type="button" data-consumable-id="${def.id}" ${canBuy ? '' : 'disabled'}
                class="consumable-buy-btn w-full py-1.5 rounded-lg text-[11px] font-bold transition ${
                  isFull
                    ? 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 cursor-default'
                    : canBuy
                      ? 'bg-cyan-500 hover:bg-cyan-400 text-slate-950'
                      : 'bg-slate-800 text-slate-500 border border-slate-700 cursor-not-allowed'
                }">
                ${isFull ? '✓ 已備滿' : `購買 (💎 ${def.cost})`}
              </button>
            `;
            consumableListEl.appendChild(card);
          }

          consumableListEl.querySelectorAll('.consumable-buy-btn').forEach((btn) => {
            btn.addEventListener('click', () => {
              const id = btn.dataset.consumableId;
              const def = CONSUMABLE_DEFS.find((d) => d.id === id);
              if (!def) return;
              const count = state.consumables[id] || 0;
              if (count >= def.max || state.credits < def.cost) return;
              state.credits -= def.cost;
              state.consumables[id] = count + 1;
              sfxPowerup();
              saveHangar();
              updateHud();
              updateSkillBtn();
              renderUpgradeShop();
            });
          });
        }

        // Render infinite overclock
        if (overclockListEl && overclockBadgeEl) {
          const maxedCount = UPGRADE_DEFS.filter((d) => (state.upgrades[d.id] || 1) >= MAX_UPGRADE_LV).length;
          const unlocked = maxedCount >= UPGRADE_DEFS.length;
          overclockBadgeEl.textContent = unlocked ? '✨ 已解鎖 · 無限強化' : `${maxedCount}/${UPGRADE_DEFS.length} 滿級`;
          overclockBadgeEl.className = unlocked
            ? 'text-[11px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-400/30'
            : 'text-[11px] font-bold px-2 py-0.5 rounded bg-slate-800 text-slate-400';

          overclockListEl.innerHTML = '';
          for (const def of OVERCLOCK_DEFS) {
            const lv = state.overclock[def.id] || 0;
            const cost = def.baseCost + lv * def.stepCost;
            const canBuy = unlocked && state.credits >= cost;
            const card = document.createElement('div');
            card.className = `rounded-xl p-3 bg-slate-900/85 border ${unlocked ? 'border-amber-500/30' : 'border-slate-800 opacity-70'} flex flex-col justify-between gap-2`;
            card.innerHTML = `
              <div>
                <div class="flex items-center justify-between mb-1">
                  <span class="font-bold text-xs text-white">${def.name}</span>
                  <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-amber-500/20 text-amber-300 tabular-nums">Lv.${lv}</span>
                </div>
                <p class="text-[11px] text-slate-400 leading-snug mb-1">${def.desc}</p>
                <div class="text-[11px] text-amber-300 font-semibold">${def.format(lv)}</div>
              </div>
              <button type="button" data-overclock-id="${def.id}" ${canBuy ? '' : 'disabled'}
                class="overclock-buy-btn w-full py-1.5 rounded-lg text-[11px] font-bold transition ${
                  !unlocked
                    ? 'bg-slate-800 text-slate-500 border border-slate-700 cursor-not-allowed'
                    : canBuy
                      ? 'bg-amber-500 hover:bg-amber-400 text-slate-950'
                      : 'bg-slate-800 text-slate-500 border border-slate-700 cursor-not-allowed'
                }">
                ${!unlocked ? '🔒 尚未解鎖' : `超頻 (💎 ${cost})`}
              </button>
            `;
            overclockListEl.appendChild(card);
          }

          overclockListEl.querySelectorAll('.overclock-buy-btn').forEach((btn) => {
            btn.addEventListener('click', () => {
              if (!isAllBaseMaxed()) return;
              const id = btn.dataset.overclockId;
              const def = OVERCLOCK_DEFS.find((d) => d.id === id);
              if (!def) return;
              const lv = state.overclock[id] || 0;
              const cost = def.baseCost + lv * def.stepCost;
              if (state.credits < cost) return;
              state.credits -= cost;
              state.overclock[id] = lv + 1;
              sfxPowerup();
              saveHangar();
              updateHud();
              renderUpgradeShop();
            });
          });
        }
      }

      function grantPetOrUpgrade(pid) {
        const pet = PET_DEFS[pid];
        if (!pet) return { title: '💎 +40 能量晶', sub: '補償', rarity: 'rare' };
        const curStar = state.pets[pid] || 0;
        if (curStar === 0) {
          state.pets[pid] = 1;
          if (!state.petId) state.petId = pid;
          return { title: `${pet.name}`, sub: '新戰寵解鎖 ★1', rarity: pet.rarity };
        }
        if (curStar < 5) {
          state.pets[pid] = curStar + 1;
          return { title: `${pet.name}`, sub: `升星 ★${curStar + 1}`, rarity: pet.rarity };
        }
        state.credits += 80;
        return { title: `${pet.name}`, sub: '滿星轉換 💎+80', rarity: pet.rarity };
      }

      function rollSingleGacha(forceRareOrBetter = false) {
        state.gacha.totalPulls += 1;
        state.gacha.pityCount += 1;
        let roll = Math.random() * 100;
        if (state.gacha.pityCount >= GACHA_PITY_MAX) {
          roll = 0; // Guaranteed legendary
        } else if (forceRareOrBetter && roll >= 52) {
          roll = 20 + Math.random() * 32; // At least Rare
        }

        // Legendary (4% or pity)
        if (roll < 4) {
          state.gacha.pityCount = 0;
          const lockedShips = Object.keys(SHIP_DEFS).filter((id) => !state.unlockedShips.includes(id));
          if (lockedShips.length > 0 && Math.random() < 0.5) {
            const sid = lockedShips[Math.floor(Math.random() * lockedShips.length)];
            state.unlockedShips.push(sid);
            return { title: `🚀 ${SHIP_DEFS[sid].name}`, sub: '傳說戰機解鎖！', rarity: 'legendary' };
          }
          if (Math.random() < 0.7 || (state.pets.nova || 0) < 5) {
            return grantPetOrUpgrade('nova');
          }
          state.credits += 180;
          state.consumables.orbital = Math.min(5, (state.consumables.orbital || 0) + 1);
          return { title: '💎 +180 能量晶', sub: '傳說大獎 +1信標', rarity: 'legendary' };
        }

        // Epic (16%)
        if (roll < 20) {
          const pick = Math.random();
          if (pick < 0.36) return grantPetOrUpgrade('guardian');
          if (pick < 0.72) return grantPetOrUpgrade('dragon');
          if (pick < 0.88) {
            state.consumables.orbital = Math.min(5, (state.consumables.orbital || 0) + 2);
            return { title: '☄️ 軌道信標 x2', sub: '史詩戰術補給', rarity: 'epic' };
          }
          const ocKeys = ['dmg', 'cd', 'score'];
          const ocId = ocKeys[Math.floor(Math.random() * ocKeys.length)];
          state.overclock[ocId] = (state.overclock[ocId] || 0) + 1;
          const ocDef = OVERCLOCK_DEFS.find((d) => d.id === ocId);
          return { title: `${ocDef.name}`, sub: '史詩超頻 +1級', rarity: 'epic' };
        }

        // Rare (32%)
        if (roll < 52) {
          const pick = Math.random();
          if (pick < 0.42) return grantPetOrUpgrade('fox');
          if (pick < 0.68) {
            state.consumables.orbital = Math.min(5, (state.consumables.orbital || 0) + 1);
            return { title: '☄️ 軌道信標 x1', sub: '稀有戰鬥信標', rarity: 'rare' };
          }
          state.credits += 55;
          return { title: '💎 +55 能量晶', sub: '稀有能量暴擊', rarity: 'rare' };
        }

        // Common (48%)
        const pick = Math.random();
        if (pick < 0.35) return grantPetOrUpgrade('drone');
        if (pick < 0.60) {
          state.consumables.shieldPack = Math.min(9, (state.consumables.shieldPack || 0) + 1);
          return { title: '🛡️ 出擊包 x1', sub: '開局+1命+護盾', rarity: 'common' };
        }
        if (pick < 0.82) {
          state.consumables.overdrivePack = Math.min(9, (state.consumables.overdrivePack || 0) + 1);
          return { title: '⚡ 火力包 x1', sub: '開局20秒狂暴', rarity: 'common' };
        }
        state.credits += 25;
        return { title: '💎 +25 能量晶', sub: '能量回饋', rarity: 'common' };
      }

      function renderGachaModal(results = null) {
        if (!gachaOverlay) return;
        gachaCreditsEl.textContent = `💎 ${state.credits.toLocaleString()}`;
        gachaTotalEl.textContent = state.gacha.totalPulls;
        gachaPityEl.textContent = Math.max(1, GACHA_PITY_MAX - state.gacha.pityCount);
        pull1Btn.disabled = state.credits < GACHA_SINGLE_COST;
        pull10Btn.disabled = state.credits < GACHA_TEN_COST;

        if (results && results.length > 0) {
          const rarityStyles = {
            legendary: 'border-amber-400 bg-gradient-to-br from-amber-500/25 to-rose-500/20 text-amber-200',
            epic: 'border-purple-400 bg-purple-500/20 text-purple-200',
            rare: 'border-sky-400 bg-sky-500/15 text-sky-200',
            common: 'border-slate-700 bg-slate-800/80 text-slate-200'
          };
          const rarityNames = { legendary: '傳說', epic: '史詩', rare: '稀有', common: '普通' };
          gachaResultsEl.classList.remove('hidden');
          gachaResultsEl.innerHTML = results.map((r) => `
            <div class="rounded-lg p-2 border ${rarityStyles[r.rarity] || rarityStyles.common} text-center">
              <div class="text-[9px] font-extrabold uppercase tracking-wider opacity-85 mb-0.5">${rarityNames[r.rarity] || '普通'}</div>
              <div class="text-[11px] font-bold leading-tight">${r.title}</div>
              <div class="text-[10px] opacity-80 mt-0.5">${r.sub}</div>
            </div>
          `).join('');
        }

        if (petListEl) {
          petListEl.innerHTML = '';
          for (const pet of Object.values(PET_DEFS)) {
            const star = state.pets[pet.id] || 0;
            const unlocked = star > 0;
            const equipped = state.petId === pet.id;
            const canAdopt = !unlocked && pet.adoptCost > 0 && state.credits >= pet.adoptCost;
            const starsText = unlocked ? '★'.repeat(star) + '☆'.repeat(5 - star) : '未獲得';
            const card = document.createElement('div');
            card.className = `rounded-xl p-3 border transition flex flex-col justify-between gap-2 ${
              equipped
                ? 'bg-emerald-500/12 border-emerald-400 shadow-md shadow-emerald-500/15'
                : unlocked
                  ? 'bg-slate-900/85 border-slate-700'
                  : 'bg-slate-900/50 border-slate-800 opacity-80'
            }`;
            card.innerHTML = `
              <div>
                <div class="flex items-center justify-between mb-1">
                  <span class="font-bold text-xs text-white">${pet.name}</span>
                  <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-slate-800" style="color:${pet.color}">${pet.rarityLabel} · ${starsText}</span>
                </div>
                <p class="text-[11px] text-slate-400 leading-snug">${pet.desc}</p>
              </div>
              ${unlocked
                ? `<button type="button" data-pet-equip="${pet.id}" class="pet-action-btn w-full py-1.5 rounded-lg text-[11px] font-bold transition ${
                    equipped
                      ? 'bg-emerald-500 text-slate-950 hover:bg-emerald-400'
                      : 'bg-sky-500/20 text-sky-200 border border-sky-400/40 hover:bg-sky-500/30'
                  }">${equipped ? '✓ 出戰中（點擊卸下）' : '設為出戰戰寵'}</button>`
                : pet.adoptCost > 0
                  ? `<button type="button" data-pet-adopt="${pet.id}" ${canAdopt ? '' : 'disabled'} class="pet-action-btn w-full py-1.5 rounded-lg text-[11px] font-bold transition ${
                      canAdopt
                        ? 'bg-amber-500 hover:bg-amber-400 text-slate-950'
                        : 'bg-slate-800 text-slate-500 border border-slate-700 cursor-not-allowed'
                    }">領養 (${'💎 ' + pet.adoptCost}) / 抽獎取得</button>`
                  : `<div class="w-full py-1.5 rounded-lg text-[11px] font-semibold text-center bg-slate-800/70 text-fuchsia-300 border border-slate-700">🎰 透過量子抽獎獲得</div>`
              }
            `;
            petListEl.appendChild(card);
          }

          petListEl.querySelectorAll('[data-pet-equip]').forEach((btn) => {
            btn.addEventListener('click', () => {
              const pid = btn.dataset.petEquip;
              state.petId = state.petId === pid ? null : pid;
              sfxPowerup();
              saveHangar();
              renderGachaModal();
            });
          });

          petListEl.querySelectorAll('[data-pet-adopt]').forEach((btn) => {
            btn.addEventListener('click', () => {
              const pid = btn.dataset.petAdopt;
              const pet = PET_DEFS[pid];
              if (!pet || state.pets[pid] || state.credits < pet.adoptCost) return;
              state.credits -= pet.adoptCost;
              state.pets[pid] = 1;
              state.petId = pid;
              sfxPowerup();
              saveHangar();
              updateHud();
              renderGachaModal();
            });
          });
        }
      }

      function openGacha() {
        ensureAudio();
        if (!gachaOverlay.classList.contains('hidden')) {
          closeGacha();
          return;
        }
        gachaReturnMode = state.mode;
        if (state.mode === 'playing') state.mode = 'paused';
        clearActiveInputs();
        gachaResultsEl.classList.add('hidden');
        renderGachaModal();
        gachaOverlay.classList.remove('hidden');
      }

      function closeGacha() {
        gachaOverlay.classList.add('hidden');
        clearActiveInputs();
        renderShipSelector();
        if (gachaReturnMode === 'playing') {
          state.mode = 'playing';
          pauseOverlay.classList.add('hidden');
          pauseBtn.textContent = '⏸️';
          lastTime = performance.now();
        }
      }

      function clearActiveInputs() {
        state.keys = {};
        state.touch.left = false;
        state.touch.right = false;
        state.touch.fire = false;
        state.touch.dragging = false;
      }

      function loadCareer() {
        try {
          const raw = localStorage.getItem(CAREER_KEY);
          if (!raw) return;
          const c = JSON.parse(raw);
          state.career = {
            totalKills: c.totalKills || 0,
            totalGames: c.totalGames || 0,
            bestWave: c.bestWave || 1,
            bestCombo: c.bestCombo || 0,
            bossesDefeated: c.bossesDefeated || 0,
            claimedAchieves: Array.isArray(c.claimedAchieves) ? c.claimedAchieves : []
          };
        } catch {}
      }

      function saveCareer() {
        try {
          localStorage.setItem(CAREER_KEY, JSON.stringify(state.career));
        } catch {}
      }

      function checkAchievements() {
        let unlockedAny = false;
        for (const ach of ACHIEVE_DEFS) {
          if (state.career.claimedAchieves.includes(ach.id)) continue;
          if (ach.check(state.career, state)) {
            state.career.claimedAchieves.push(ach.id);
            state.credits += ach.reward;
            unlockedAny = true;
            spawnPopup(state.player.x, state.player.y - 54, `🏆 ${ach.name} 💎+${ach.reward}`, '#34d399');
            sfxPowerup();
          }
        }
        if (unlockedAny) {
          saveCareer();
          saveHangar();
          updateHud();
        }
      }

      function renderAchievements() {
        careerStatsEl.innerHTML = `
          <div class="bg-slate-900/80 rounded-xl p-2 border border-slate-800">
            <div class="text-[10px] text-slate-400">累計擊毀</div>
            <div class="text-sm font-extrabold text-sky-300 tabular-nums">${state.career.totalKills}</div>
          </div>
          <div class="bg-slate-900/80 rounded-xl p-2 border border-slate-800">
            <div class="text-[10px] text-slate-400">最高波數</div>
            <div class="text-sm font-extrabold text-emerald-300 tabular-nums">${state.career.bestWave}</div>
          </div>
          <div class="bg-slate-900/80 rounded-xl p-2 border border-slate-800">
            <div class="text-[10px] text-slate-400">擊敗首領</div>
            <div class="text-sm font-extrabold text-amber-300 tabular-nums">${state.career.bossesDefeated}</div>
          </div>
          <div class="bg-slate-900/80 rounded-xl p-2 border border-slate-800">
            <div class="text-[10px] text-slate-400">最高連擊</div>
            <div class="text-sm font-extrabold text-purple-300 tabular-nums">${state.career.bestCombo}</div>
          </div>
        `;
        achieveListEl.innerHTML = '';
        for (const ach of ACHIEVE_DEFS) {
          const done = state.career.claimedAchieves.includes(ach.id);
          const card = document.createElement('div');
          card.className = `rounded-xl p-3 border ${done ? 'bg-emerald-950/35 border-emerald-500/40' : 'bg-slate-900/80 border-slate-800'}`;
          card.innerHTML = `
            <div class="flex items-center justify-between mb-1">
              <span class="font-bold text-xs ${done ? 'text-emerald-300' : 'text-white'}">${done ? '✓ ' : ''}${ach.name}</span>
              <span class="text-[10px] font-bold px-1.5 py-0.5 rounded ${done ? 'bg-emerald-500/20 text-emerald-300' : 'bg-amber-500/15 text-amber-300'}">${done ? '已領取' : `💎 +${ach.reward}`}</span>
            </div>
            <div class="text-[11px] text-slate-400">${ach.desc}</div>
          `;
          achieveListEl.appendChild(card);
        }
      }

      function renderCodex() {
        codexListEl.innerHTML = '';
        for (const item of CODEX_DEFS) {
          const card = document.createElement('div');
          card.className = 'rounded-xl p-3 bg-slate-900/85 border border-slate-800';
          card.innerHTML = `
            <div class="flex items-center justify-between mb-1">
              <span class="font-bold text-xs text-white flex items-center gap-1.5">
                <span class="inline-block w-2.5 h-2.5 rounded-full" style="background:${item.color};box-shadow:0 0 8px ${item.color}"></span>
                ${item.name}
              </span>
              <span class="text-[10px] font-semibold px-1.5 py-0.5 rounded bg-slate-800 text-slate-300">${item.wave}</span>
            </div>
            <div class="text-[11px] text-slate-400 leading-relaxed">${item.desc}</div>
          `;
          codexListEl.appendChild(card);
        }
      }

      function openCodex() {
        ensureAudio();
        if (!codexOverlay.classList.contains('hidden')) {
          closeCodex();
          return;
        }
        if (!upgradeOverlay.classList.contains('hidden')) {
          upgradeOverlay.classList.add('hidden');
          codexReturnMode = upgradeReturnMode;
        } else if (!settingsOverlay.classList.contains('hidden')) {
          settingsOverlay.classList.add('hidden');
          codexReturnMode = settingsReturnMode;
        } else if (!achieveOverlay.classList.contains('hidden') || !codexOverlay.classList.contains('hidden')) {
          achieveOverlay.classList.add('hidden');
        if (gachaOverlay) gachaOverlay.classList.add('hidden');
        codexOverlay.classList.add('hidden');
        codexOverlay.classList.add('hidden');
          codexReturnMode = achieveReturnMode;
        } else {
          codexReturnMode = state.mode;
        }
        if (state.mode === 'playing') state.mode = 'paused';
        clearActiveInputs();
        renderCodex();
        codexOverlay.classList.remove('hidden');
      }

      function closeCodex() {
        codexOverlay.classList.add('hidden');
        clearActiveInputs();
        if (codexReturnMode === 'playing') {
          state.mode = 'playing';
          pauseOverlay.classList.add('hidden');
          pauseBtn.textContent = '⏸️';
          lastTime = performance.now();
        }
      }

      function openAchievements() {
        ensureAudio();
        if (!achieveOverlay.classList.contains('hidden')) {
          closeAchievements();
          return;
        }
        if (!upgradeOverlay.classList.contains('hidden')) {
          upgradeOverlay.classList.add('hidden');
          achieveReturnMode = upgradeReturnMode;
        } else if (!settingsOverlay.classList.contains('hidden')) {
          settingsOverlay.classList.add('hidden');
          achieveReturnMode = settingsReturnMode;
        } else {
          achieveReturnMode = state.mode;
        }
        if (state.mode === 'playing') state.mode = 'paused';
        clearActiveInputs();
        renderAchievements();
        achieveOverlay.classList.remove('hidden');
      }

      function closeAchievements() {
        achieveOverlay.classList.add('hidden');
        clearActiveInputs();
        if (achieveReturnMode === 'playing') {
          state.mode = 'playing';
          pauseOverlay.classList.add('hidden');
          pauseBtn.textContent = '⏸️';
          lastTime = performance.now();
        }
      }

      function openUpgradeShop() {
        ensureAudio();
        if (!upgradeOverlay.classList.contains('hidden')) {
          closeUpgradeShop();
          return;
        }
        if (!settingsOverlay.classList.contains('hidden')) {
          settingsOverlay.classList.add('hidden');
          upgradeReturnMode = settingsReturnMode;
        } else {
          upgradeReturnMode = state.mode;
        }
        if (state.mode === 'playing') {
          state.mode = 'paused';
        }
        clearActiveInputs();
        renderUpgradeShop();
        upgradeOverlay.classList.remove('hidden');
      }

      function closeUpgradeShop() {
        upgradeOverlay.classList.add('hidden');
        clearActiveInputs();
        if (upgradeReturnMode === 'playing') {
          state.mode = 'playing';
          pauseOverlay.classList.add('hidden');
          pauseBtn.textContent = '⏸️';
          lastTime = performance.now();
        }
        saveHangar();
      }

      function updateHud() {
        scoreEl.textContent = state.score.toLocaleString();
        highScoreEl.textContent = state.highScore.toLocaleString();
        waveEl.textContent = state.wave;
        creditsEl.textContent = `💎 ${state.credits.toLocaleString()}`;

        livesEl.innerHTML = '';
        const ship = SHIP_DEFS[state.shipId] || SHIP_DEFS.striker;
        const hullBonus = getUpgradeValue('hull') + ship.bonusLives;
        const maxLives = Math.max(3, (DIFFICULTY_CFG[state.difficulty] || DIFFICULTY_CFG.normal).lives + hullBonus);
        if (maxLives <= 5) {
          for (let i = 0; i < maxLives; i++) {
            const span = document.createElement('span');
            span.className = i < state.lives
              ? 'inline-block w-3 h-3 rounded-full bg-rose-400 shadow-[0_0_8px_rgba(251,113,133,0.9)]'
              : 'inline-block w-3 h-3 rounded-full bg-slate-700';
            livesEl.appendChild(span);
          }
        } else {
          const badge = document.createElement('span');
          badge.className = 'px-2 py-0.5 rounded-md bg-rose-500/20 border border-rose-400/40 text-rose-200 text-xs font-extrabold tabular-nums';
          badge.textContent = `❤️ ${state.lives}/${maxLives}`;
          livesEl.appendChild(badge);
        }

        const badges = [];
        if (state.player.shield) badges.push('<span class="px-2 py-0.5 rounded-md bg-cyan-500/20 border border-cyan-400/40 text-cyan-200 text-[11px] font-semibold">🛡️ 護盾啟動</span>');
        if (state.player.tripleTimer > 0) badges.push(`<span class="px-2 py-0.5 rounded-md bg-purple-500/20 border border-purple-400/40 text-purple-200 text-[11px] font-semibold">🔱 三向火力 ${Math.ceil(state.player.tripleTimer)}s</span>`);
        if (state.player.rapidTimer > 0) badges.push(`<span class="px-2 py-0.5 rounded-md bg-amber-500/20 border border-amber-400/40 text-amber-200 text-[11px] font-semibold">⚡ 急速射擊 ${Math.ceil(state.player.rapidTimer)}s</span>`);
        powerupHud.innerHTML = badges.join('');
      }

      function updateBountyHud() {
        if (!bountyHud) return;
        if ((state.mode !== 'playing' && state.mode !== 'paused') || !state.bounty) {
          bountyHud.classList.add('hidden');
          return;
        }
        bountyHud.classList.remove('hidden');
        bountyHud.textContent = `🎯 懸賞：${state.bounty.label} (${state.bounty.progress}/${state.bounty.target}) · 💎+${state.bounty.reward}`;
      }

      function rollBounty() {
        const pick = BOUNTY_POOL[Math.floor(Math.random() * BOUNTY_POOL.length)];
        state.bounty = { ...pick, progress: 0 };
        updateBountyHud();
      }

      function progressBounty(id, amount = 1, setExact = false) {
        if (!state.bounty || state.bounty.id !== id) return;
        state.bounty.progress = setExact ? Math.max(state.bounty.progress, amount) : state.bounty.progress + amount;
        if (state.bounty.progress >= state.bounty.target) {
          const rew = state.bounty.reward;
          state.credits += rew;
          saveHangar();
          spawnPopup(state.player.x, state.player.y - 48, `🎯 懸賞達成! 💎+${rew}`, '#fbbf24');
          sfxPowerup();
          updateHud();
          rollBounty();
        } else {
          updateBountyHud();
        }
      }

      function openPerkDraft(nextWave) {
        state.mode = 'paused';
        clearActiveInputs();
        const shuffled = [...PERK_POOL].sort(() => Math.random() - 0.5).slice(0, 3);
        perkCardsEl.innerHTML = '';
        for (const perk of shuffled) {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = 'p-4 rounded-xl bg-slate-900/90 hover:bg-slate-800 border border-slate-700 hover:border-emerald-400/70 transition flex flex-col gap-1.5 text-left group';
          btn.innerHTML = `
            <div class="text-2xl">${perk.icon}</div>
            <div class="font-bold text-sm text-white group-hover:text-emerald-300 transition">${perk.title}</div>
            <div class="text-xs text-slate-400 leading-relaxed">${perk.desc}</div>
          `;
          btn.addEventListener('click', () => {
            ensureAudio();
            perk.apply(state);
            sfxPowerup();
            perkOverlay.classList.add('hidden');
            state.mode = 'playing';
            lastTime = performance.now();
            setupWave(nextWave, true);
          });
          perkCardsEl.appendChild(btn);
        }
        perkOverlay.classList.remove('hidden');
      }

      function setupWave(waveNum, skipDraft = false) {
        if (waveNum > 1 && !skipDraft) {
          if (!state.tookDamageThisWave) progressBounty('wave', 1);
          state.tookDamageThisWave = false;
          const waveBonus = 3 + Math.floor(waveNum / 2);
          state.credits += waveBonus;
          saveHangar();
          spawnPopup(state.player.x, state.player.y - 44, `過關獎勵 💎+${waveBonus}`, '#fbbf24');
          if (waveNum % 2 === 0) {
            openPerkDraft(waveNum);
            return;
          }
        }
        state.wave = waveNum;
        if (waveNum > state.career.bestWave) {
          state.career.bestWave = waveNum;
          saveCareer();
        }
        state.tookDamageThisWave = false;
        state.waveBannerTimer = 2.2;
        if ((state.upgrades.hull || 1) >= 7 && waveNum > 1 && waveNum % 2 === 1 && !state.player.shield) {
          state.player.shield = true;
          spawnPopup(state.player.x, state.player.y - 24, '🛡️ 護盾自動充能', '#22d3ee');
        }
        if (waveNum % 5 === 0) {
          state.bossActive = true;
          state.enemiesToSpawn = 0;
          spawnBoss(waveNum);
        } else {
          state.bossActive = false;
          state.enemiesToSpawn = 7 + Math.floor(waveNum * 2.8);
          state.spawnTimer = 0.4;
        }
        updateHud();
      }

      function spawnBoss(waveNum) {
        const diff = DIFFICULTY_CFG[state.difficulty] || DIFFICULTY_CFG.normal;
        const tier = Math.floor(waveNum / 5);
        const hp = Math.round((62 + waveNum * 18 + tier * tier * 14) * diff.speedMult);
        state.enemies.push({
          type: 'boss',
          x: width / 2,
          y: -60,
          targetY: 88,
          w: 102,
          h: 62,
          vx: (118 + Math.min(95, waveNum * 6)) * diff.speedMult,
          hp,
          maxHp: hp,
          shield: 6 + tier * 4,
          maxShield: 6 + tier * 4,
          shootTimer: 0.95,
          skillTimer: 3.0,
          beamCharge: 0,
          beamX: 0,
          hitFlash: 0,
          scoreVal: Math.round((500 + waveNum * 140) * diff.scoreMult * getOverclockScoreMult())
        });
      }

      function spawnEnemy(customX = null, customY = -36) {
        const diff = DIFFICULTY_CFG[state.difficulty] || DIFFICULTY_CFG.normal;
        const wv = state.wave;
        const hpScale = 1 + Math.max(0, wv - 1) * 0.16 + (wv >= 8 ? (wv - 7) * 0.12 : 0);
        const spdScale = (1 + Math.min(0.85, (wv - 1) * 0.055)) * diff.speedMult;
        const isElite = wv >= 6 && Math.random() < Math.min(0.4, (wv - 5) * 0.07);

        const roll = Math.random();
        let type = 'grunt';
        let w = 32, h = 30, baseHp = 1.6;
        let speed = (105 + Math.random() * 35) * spdScale;
        let scoreVal = 30;

        if (wv >= 6 && roll > 0.87) {
          type = 'kamikaze';
          w = 34; h = 34;
          baseHp = 2.0;
          speed = 175 * spdScale;
          scoreVal = 70;
        } else if (wv >= 5 && roll > 0.75) {
          type = 'disruptor';
          w = 38; h = 36;
          baseHp = 3.2;
          speed = 86 * spdScale;
          scoreVal = 85;
        } else if (wv >= 4 && roll > 0.62) {
          type = 'sniper';
          w = 34; h = 38;
          baseHp = 2.8;
          speed = 98 * spdScale;
          scoreVal = 75;
        } else if (wv >= 3 && roll > 0.48) {
          type = 'splitter';
          w = 38; h = 32;
          baseHp = 3.0;
          speed = 88 * spdScale;
          scoreVal = 65;
        } else if (wv >= 3 && roll > 0.34) {
          type = 'tank';
          w = 46; h = 40;
          baseHp = 5.2;
          speed = 68 * spdScale;
          scoreVal = 95;
        } else if (wv >= 2 && roll > 0.18) {
          type = 'zig';
          w = 34; h = 32;
          baseHp = 2.2;
          speed = 128 * spdScale;
          scoreVal = 50;
        }

        const finalHp = Math.max(1, Math.round(baseHp * hpScale * (isElite ? 1.5 : 1)));
        const enemyShield = (type === 'tank' && wv >= 3) ? (2 + Math.floor(wv / 3)) : (isElite ? 3 : 0);
        state.enemies.push({
          type,
          elite: isElite,
          x: customX !== null ? Math.min(Math.max(30, customX), width - 30) : (30 + Math.random() * (width - 60)),
          y: customY,
          w,
          h,
          vx: type === 'zig' ? (Math.random() < 0.5 ? -155 * spdScale : 155 * spdScale) : (type === 'grunt' ? (Math.random() - 0.5) * 70 : 0),
          vy: speed,
          hp: finalHp,
          maxHp: finalHp,
          shield: enemyShield,
          maxShield: enemyShield,
          dodgeCooldown: 0,
          aimTimer: 0,
          targetY: type === 'sniper' ? (75 + Math.random() * (height * 0.25)) : 0,
          shootTimer: (0.95 + Math.random() * 1.2) * diff.fireMult,
          skillTimer: 2.2 + Math.random() * 1.6,
          hitFlash: 0,
          scoreVal: Math.round(scoreVal * (1 + (wv - 1) * 0.12) * (isElite ? 1.6 : 1) * diff.scoreMult * getOverclockScoreMult())
        });
      }

      function spawnPopup(x, y, text, color = '#f8fafc') {
        state.popups.push({ x, y, text, color, life: 0.85, maxLife: 0.85 });
      }

      function spawnExplosion(x, y, color, count = 16, shockRadius = 36) {
        if (shockRadius > 0) {
          state.shockwaves.push({
            x, y,
            r: 6,
            maxR: shockRadius,
            life: 0.32,
            maxLife: 0.32,
            color
          });
        }
        for (let i = 0; i < count; i++) {
          const angle = Math.random() * Math.PI * 2;
          const speed = 65 + Math.random() * 250;
          const life = 0.28 + Math.random() * 0.4;
          state.particles.push({
            x,
            y,
            vx: Math.cos(angle) * speed,
            vy: Math.sin(angle) * speed,
            life,
            maxLife: life,
            r: 1.5 + Math.random() * 2.6,
            color,
            streak: i % 2 === 0
          });
        }
      }

      function maybeDropPowerup(x, y) {
        if (Math.random() > 0.18) return;
        const kinds = ['triple', 'rapid', 'shield'];
        const kind = kinds[Math.floor(Math.random() * kinds.length)];
        state.powerups.push({
          x,
          y,
          vy: 110,
          r: 13,
          kind
        });
      }

      function firePlayerBullets() {
        const p = state.player;
        const ship = SHIP_DEFS[state.shipId] || SHIP_DEFS.striker;
        const isRapid = p.rapidTimer > 0;
        const feverMult = state.feverTimer > 0 ? 0.75 : 1;
        const rateMult = getUpgradeValue('fireRate') * ship.rateMult * state.runPerks.rateMult * feverMult;
        const dmg = +(getUpgradeValue('damage') * ship.dmgMult * state.runPerks.dmgMult * getOverclockDmgMult()).toFixed(2);
        const baseShots = getUpgradeValue('multishot');
        const totalShots = Math.min(7, baseShots + (p.tripleTimer > 0 ? 2 : 0));
        state.shootCooldown = (isRapid ? 0.11 : 0.21) * rateMult;
        p.muzzleFlash = 0.07;

        const baseBullet = { y: p.y - p.h / 2, vy: -670, r: 4, dmg };
        if (totalShots === 1) {
          state.bullets.push({ ...baseBullet, x: p.x, vx: 0 });
        } else if (totalShots === 2) {
          state.bullets.push({ ...baseBullet, x: p.x - 9, vx: 0 });
          state.bullets.push({ ...baseBullet, x: p.x + 9, vx: 0 });
        } else {
          const mid = (totalShots - 1) / 2;
          for (let s = 0; s < totalShots; s++) {
            const offset = s - mid;
            state.bullets.push({
              ...baseBullet,
              x: p.x + offset * 7,
              vx: offset * 78
            });
          }
        }
        sfxShoot();
      }

      function updateSkillBtn() {
        if (!skillBar || !skillBtn || !waveSkillBtn) return;
        if (orbitalBtn) {
          const orbCount = state.consumables?.orbital || 0;
          if (orbCount > 0) {
            orbitalBtn.classList.remove('hidden');
            orbitalBtn.textContent = `☄️ 轟炸 x${orbCount} [R]`;
          } else {
            orbitalBtn.classList.add('hidden');
          }
        }
        if (state.mode !== 'playing' && state.mode !== 'paused') {
          skillBar.classList.add('hidden');
          return;
        }
        skillBar.classList.remove('hidden');

        if (dashBtn) {
          if (state.dashCooldown <= 0) {
            dashBtn.disabled = false;
            dashBtn.textContent = '💨 閃避 [C]';
            dashBtn.className = 'px-2.5 py-2 rounded-xl font-bold text-xs sm:text-sm border border-purple-400 bg-slate-900/90 text-purple-200 shadow-lg hover:bg-purple-500/25 transition active:scale-95';
          } else {
            dashBtn.disabled = true;
            dashBtn.textContent = `💨 ${Math.ceil(state.dashCooldown)}s`;
            dashBtn.className = 'px-2.5 py-2 rounded-xl font-semibold text-xs sm:text-sm border border-slate-700 bg-slate-950/75 text-slate-400 cursor-not-allowed';
          }
        }

        if (state.waveSkillCooldown <= 0) {
          waveSkillBtn.disabled = false;
          waveSkillBtn.textContent = '🌊 能量光波 [Q]';
          waveSkillBtn.className = 'px-3 py-2 rounded-xl font-bold text-xs sm:text-sm border border-cyan-400 bg-slate-900/90 text-cyan-200 shadow-lg shadow-cyan-500/20 hover:bg-cyan-500/25 transition active:scale-95';
        } else {
          waveSkillBtn.disabled = true;
          waveSkillBtn.textContent = `⏳ 光波 (${Math.ceil(state.waveSkillCooldown)}s)`;
          waveSkillBtn.className = 'px-3 py-2 rounded-xl font-semibold text-xs sm:text-sm border border-slate-700 bg-slate-950/75 text-slate-400 cursor-not-allowed';
        }

        const ship = SHIP_DEFS[state.shipId] || SHIP_DEFS.striker;
        if (state.skillCooldown <= 0) {
          skillBtn.disabled = false;
          skillBtn.textContent = `⚡ ${ship.skillName} [E]`;
          skillBtn.style.borderColor = ship.primary;
          skillBtn.className = 'px-3.5 py-2 rounded-xl font-bold text-xs sm:text-sm border bg-slate-900/90 text-white shadow-lg transition active:scale-95';
        } else {
          skillBtn.disabled = true;
          skillBtn.textContent = `⏳ ${ship.skillName} (${Math.ceil(state.skillCooldown)}s)`;
          skillBtn.style.borderColor = '';
          skillBtn.className = 'px-3.5 py-2 rounded-xl font-semibold text-xs sm:text-sm border border-slate-700 bg-slate-950/75 text-slate-400 cursor-not-allowed';
        }
      }

      function activateDash() {
        if (state.mode !== 'playing' || state.dashCooldown > 0) return;
        const p = state.player;
        let dx = 0;
        let dy = 0;
        if (state.keys['ArrowLeft'] || state.keys['KeyA'] || state.touch.left) dx -= 1;
        if (state.keys['ArrowRight'] || state.keys['KeyD'] || state.touch.right) dx += 1;
        if (state.keys['ArrowUp'] || state.keys['KeyW']) dy -= 1;
        if (state.keys['ArrowDown'] || state.keys['KeyS']) dy += 1;
        if (dx === 0 && dy === 0) {
          dx = p.tilt >= 0 ? 1 : -1;
        }
        const len = Math.hypot(dx, dy) || 1;
        state.dashVx = (dx / len) * 920;
        state.dashVy = (dy / len) * 920;
        state.dashTimer = 0.22;
        state.dashCooldown = 3.2;
        p.invuln = Math.max(p.invuln, 0.32);
        playTone(420, 960, 0.12, 'sine', 0.07);
        updateSkillBtn();
      }

      function activateOrbitalStrike() {
        if (state.mode !== 'playing' || (state.consumables?.orbital || 0) <= 0) return;
        ensureAudio();
        state.consumables.orbital -= 1;
        saveHangar();
        updateSkillBtn();
        state.orbitalBeamTimer = 0.75;
        state.shake = 16;
        state.enemyBullets = [];
        state.enemyWaves = [];
        state.enemyBombs = [];
        spawnShockwave(width / 2, height / 2, '#fbbf24', Math.max(width, height) * 0.45);
        spawnPopup(state.player.x, state.player.y - 48, '☄️ 軌道雷射轟炸！', '#fbbf24');
        playTone(180, 960, 0.35, 'sawtooth', 0.14);
        const dmg = Math.round(14 * getOverclockDmgMult());
        for (const e of state.enemies) {
          e.shield = 0;
          e.hp -= dmg;
          e.hitFlash = 0.25;
          spawnExplosion(e.x, e.y, '#fbbf24', 10);
        }
      }

      function activateWaveSkill() {
        if (state.mode !== 'playing' || state.waveSkillCooldown > 0) return;
        const p = state.player;
        const ship = SHIP_DEFS[state.shipId] || SHIP_DEFS.striker;
        state.waveSkillCooldown = +(7 * state.runPerks.cdMult * getOverclockCdMult()).toFixed(1);
        const dmg = Math.max(3.5, +(getUpgradeValue('damage') * ship.dmgMult * state.runPerks.dmgMult * getOverclockDmgMult() * 2.5).toFixed(2));
        state.playerWaves.push({
          x: p.x,
          y: p.y - 24,
          vy: -460,
          w: 148,
          h: 28,
          dmg,
          hitIds: new Set(),
          color: '#22d3ee'
        });
        state.shake = Math.max(state.shake, 5);
        spawnPopup(p.x, p.y - 34, '🌊 能量光波!', '#22d3ee');
        sfxPowerup();
        updateSkillBtn();
      }

      function activateShipSkill() {
        if (state.mode !== 'playing' || state.skillCooldown > 0) return;
        const p = state.player;
        const ship = SHIP_DEFS[state.shipId] || SHIP_DEFS.striker;
        state.skillCooldown = +(ship.skillCd * state.runPerks.cdMult * getOverclockCdMult()).toFixed(1);
        sfxPowerup();
        spawnPopup(p.x, p.y - 34, `⚡ ${ship.skillName}!`, ship.primary);

        if (state.shipId === 'striker') {
          // 9-way Overdrive Volley
          const dmg = +(getUpgradeValue('damage') * 1.35).toFixed(2);
          for (let k = -4; k <= 4; k++) {
            state.bullets.push({
              x: p.x + k * 5,
              y: p.y - 20,
              vx: k * 68,
              vy: -720,
              r: 5,
              dmg
            });
          }
          spawnExplosion(p.x, p.y - 16, ship.primary, 16, 40);
        } else if (state.shipId === 'falcon') {
          // Crimson Nova: clear enemy bullets/bombs + heavy AoE damage
          state.enemyBullets = [];
          state.enemyBombs = [];
          state.shake = Math.max(state.shake, 10);
          spawnExplosion(p.x, p.y, '#fb7185', 36, 170);
          for (let i = state.enemies.length - 1; i >= 0; i--) {
            const e = state.enemies[i];
            if (Math.hypot(e.x - p.x, e.y - p.y) < 220) {
              const dmg = Math.max(4, getUpgradeValue('damage') * 3);
              e.shield = 0;
              e.hp -= dmg;
              e.hitFlash = 0.14;
              if (e.hp <= 0) {
                state.kills += 1;
                state.career.totalKills += 1;
                if (e.type === 'boss') {
                  state.career.bossesDefeated += 1;
                  // Boss guarantees a powerup drop!
                  state.powerups.push({ x: e.x, y: e.y, vy: 100, r: 14, kind: ['triple', 'rapid', 'shield'][Math.floor(Math.random() * 3)] });
                }
                state.combo += 1;
                state.comboTimer = 2.6;
                if (state.combo > state.maxCombo) state.maxCombo = state.combo;
                if (state.combo > state.career.bestCombo) state.career.bestCombo = state.combo;
                if (state.combo > 0 && state.combo % 15 === 0 && state.feverTimer <= 0) {
                  state.feverTimer = 5.0;
                  spawnPopup(p.x, p.y - 36, '🔥 狂熱超載 FEVER!', '#f59e0b');
                  sfxPowerup();
                }
                progressBounty('kills', 1);
                progressBounty('combo', state.combo, true);
                const comboMult = 1 + Math.min(1.5, Math.floor(state.combo / 5) * 0.25);
                state.score += Math.round(e.scoreVal * comboMult);
                spawnExplosion(e.x, e.y, '#fb7185', 22, 42);
                state.enemies.splice(i, 1);
              }
            }
          }
          updateHud();
        } else if (state.shipId === 'phantom') {
          // Phase Blink: 2.4s invulnerability + hyper speed
          state.phaseTimer = 2.4;
          p.invuln = Math.max(p.invuln, 2.4);
          spawnExplosion(p.x, p.y, '#c084fc', 22, 52);
        } else if (state.shipId === 'rail') {
          // Piercing Railbeam straight up the screen
          state.railBeamTimer = 0.45;
          state.railBeamX = p.x;
          state.shake = Math.max(state.shake, 8);
          const dmg = Math.max(5, getUpgradeValue('damage') * 3.5);
          for (let i = state.enemies.length - 1; i >= 0; i--) {
            const e = state.enemies[i];
            if (e.y < p.y && Math.abs(e.x - p.x) < e.w * 0.55 + 24) {
              e.shield = 0;
              e.hp -= dmg;
              e.hitFlash = 0.16;
              spawnExplosion(e.x, e.y, '#34d399', 14, 30);
              if (e.hp <= 0) {
                state.score += e.scoreVal;
                state.enemies.splice(i, 1);
              }
            }
          }
          updateHud();
        } else if (state.shipId === 'aegis') {
          // Aegis Bastion: 3.5s invulnerability + shield restore
          p.shield = true;
          p.invuln = Math.max(p.invuln, 3.5);
          spawnExplosion(p.x, p.y, '#fbbf24', 24, 65);
          updateHud();
        } else if (state.shipId === 'aurora') {
          // Cryo Time-Freeze: slow all enemies & enemy bullets 80% for 3.8s
          state.freezeTimer = 3.8;
          spawnExplosion(p.x, p.y, '#2dd4bf', 28, 130);
        }
        updateSkillBtn();
      }

      function damagePlayer(amount = 1) {
        const p = state.player;
        if (p.invuln > 0) return;
        if (p.shield) {
          p.shield = false;
          p.invuln = 1.2;
          spawnExplosion(p.x, p.y, '#22d3ee', 22, 42);
          spawnPopup(p.x, p.y - 20, '🛡️ 護盾碎裂', '#22d3ee');
          sfxHit();
          updateHud();
          return;
        }
        state.tookDamageThisWave = true;
        state.lives = Math.max(0, state.lives - amount);
        p.invuln = 1.6;
        state.shake = Math.max(state.shake, 10);
        spawnExplosion(p.x, p.y, '#fb7185', 28, 56);
        sfxHit();
        updateHud();

        if (state.lives <= 0) {
          endGame();
        }
      }

      function loadSettings() {
        try {
          const raw = localStorage.getItem(SETTINGS_KEY);
          if (!raw) return;
          const s = JSON.parse(raw);
          if (s.difficulty && DIFFICULTY_CFG[s.difficulty]) state.difficulty = s.difficulty;
          if (typeof s.volume === 'number') masterVolume = Math.min(1, Math.max(0, s.volume));
          if (typeof s.muted === 'boolean') isMuted = s.muted;
          if (typeof s.autoFire === 'boolean') state.autoFire = s.autoFire;
          if (typeof s.speed === 'number') state.player.speed = Math.min(520, Math.max(280, s.speed));
          if (['auto', 'show', 'hide'].includes(s.touchMode)) state.touchMode = s.touchMode;
          if (typeof s.bgmEnabled === 'boolean') bgmEnabled = s.bgmEnabled;
        } catch {}
      }

      function saveSettings() {
        try {
          localStorage.setItem(SETTINGS_KEY, JSON.stringify({
            difficulty: state.difficulty,
            volume: masterVolume,
            muted: isMuted,
            autoFire: state.autoFire,
            speed: state.player.speed,
            touchMode: state.touchMode,
            bgmEnabled
          }));
        } catch {}
      }

      function renderShipSelector() {
        const group = document.getElementById('startShipGroup');
        const hintEl = document.getElementById('shipUnlockHint');
        if (!group) return;
        group.innerHTML = '';

        for (const [id, ship] of Object.entries(SHIP_DEFS)) {
          const unlocked = state.unlockedShips.includes(id);
          const active = state.shipId === id;
          const canAfford = state.credits >= ship.unlockCost;

          const btn = document.createElement('button');
          btn.type = 'button';
          btn.dataset.ship = id;
          btn.className = `ship-chip flex flex-col items-center justify-between p-2 rounded-xl border transition text-center ${
            active
              ? 'bg-slate-800/95 text-white shadow-md'
              : unlocked
                ? 'border-slate-700 bg-slate-900/80 text-slate-200 hover:bg-slate-800/70'
                : 'border-slate-800 bg-slate-950/75 text-slate-400 hover:border-amber-500/40'
          }`;
          if (active) {
            btn.style.borderColor = ship.primary;
            btn.style.boxShadow = `0 0 14px ${ship.primary}33`;
          }

          btn.innerHTML = `
            <svg viewBox="0 0 48 44" class="w-9 h-9 mb-1 ${unlocked ? '' : 'opacity-70'}" aria-hidden="true">
              <polygon points="${ship.svgPoints}" fill="${ship.primary}" fill-opacity="0.88" stroke="${ship.light}" stroke-width="2" stroke-linejoin="round" />
              <ellipse cx="24" cy="20" rx="2.8" ry="5.5" fill="${ship.cockpit}" />
            </svg>
            <div class="text-xs font-bold leading-tight text-white">${ship.name}</div>
            <div class="text-[10px] text-slate-400 mt-0.5">${ship.trait}</div>
            <div class="text-[10px] font-semibold mt-0.5" style="color:${ship.primary}">⚡ ${ship.skillName}</div>
            <div class="mt-1.5 text-[10px] font-bold px-1.5 py-0.5 rounded ${
              active
                ? 'bg-sky-500/20 text-sky-200'
                : unlocked
                  ? 'bg-emerald-500/15 text-emerald-300'
                  : canAfford
                    ? 'bg-amber-500/25 text-amber-200 border border-amber-400/40'
                    : 'bg-slate-800 text-slate-400'
            }">
              ${active ? '✓ 出戰中' : unlocked ? '已解鎖' : `💎 ${ship.unlockCost} 解鎖`}
            </div>
          `;

          btn.addEventListener('click', () => {
            ensureAudio();
            if (unlocked) {
              state.shipId = id;
              if (hintEl) hintEl.textContent = '';
              sfxShoot();
            } else if (state.credits >= ship.unlockCost) {
              state.credits -= ship.unlockCost;
              state.unlockedShips.push(id);
              state.shipId = id;
              if (hintEl) hintEl.textContent = `已解鎖 ${ship.name}！`;
              sfxPowerup();
            } else {
              if (hintEl) hintEl.textContent = `需 💎 ${ship.unlockCost} 才能解鎖 ${ship.name}`;
              sfxHit();
              return;
            }
            saveHangar();
            updateHud();
            renderShipSelector();
          });

          group.appendChild(btn);
        }
      }

      function syncSettingsUI() {
        renderShipSelector();

  

      document.querySelectorAll('.diff-chip, .settings-diff-btn').forEach((btn) => {
          const active = btn.dataset.diff === state.difficulty;
          btn.className = btn.classList.contains('diff-chip')
            ? `diff-chip py-1.5 rounded-lg text-xs font-semibold border transition ${active ? 'border-sky-400 bg-sky-500/20 text-sky-200' : 'border-slate-700 bg-slate-900/80 text-slate-300 hover:border-sky-400/50'}`
            : `settings-diff-btn py-2 rounded-lg text-xs font-semibold border transition ${active ? 'border-sky-400 bg-sky-500/20 text-sky-200' : 'border-slate-700 bg-slate-900/80 text-slate-300'}`;
        });

        const pct = Math.round(masterVolume * 100);
        volumeSlider.value = pct;
        volumeValEl.textContent = isMuted ? '靜音' : `${pct}%`;
        muteBtn.textContent = isMuted ? '🔇' : '🔊';

        speedSlider.value = state.player.speed;
        speedValEl.textContent = state.player.speed <= 320 ? '精準' : state.player.speed >= 460 ? '高速' : '標準';

        autoFireBtn.textContent = state.autoFire ? '🎯' : '✋';
        autoFireBtn.title = state.autoFire ? '自動射擊：開啟' : '自動射擊：關閉';
        autoFireBtn.className = state.autoFire
          ? 'w-9 h-9 flex items-center justify-center rounded-lg text-base border border-sky-500/40 bg-sky-500/20 text-sky-200 hover:bg-sky-500/30 transition shrink-0'
          : 'w-9 h-9 flex items-center justify-center rounded-lg text-base border border-slate-700 bg-slate-800/80 text-slate-400 hover:bg-slate-700 transition shrink-0';
        settingsAutoFireBtn.textContent = state.autoFire ? '開啟' : '關閉';
        settingsBgmBtn.textContent = bgmEnabled ? '開啟' : '關閉';
        settingsBgmBtn.className = bgmEnabled
          ? 'px-3 py-1.5 rounded-lg text-xs font-semibold border border-sky-500/40 bg-sky-500/20 text-sky-200 transition'
          : 'px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-700 bg-slate-800 text-slate-300 transition';

        settingsAutoFireBtn.className = state.autoFire
          ? 'px-3 py-1.5 rounded-lg text-xs font-semibold border border-sky-500/40 bg-sky-500/20 text-sky-200 transition'
          : 'px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-700 bg-slate-800 text-slate-300 transition';

        const touchLabels = { auto: '自動', show: '永遠顯示', hide: '隱藏' };
        settingsTouchBtn.textContent = touchLabels[state.touchMode] || '自動';
        if (state.touchMode === 'show') {
          touchBar.classList.remove('sm:hidden', 'hidden');
        } else if (state.touchMode === 'hide') {
          touchBar.classList.add('hidden');
        } else {
          touchBar.classList.remove('hidden');
          touchBar.classList.add('sm:hidden');
        }
      }

      function openSettings() {
        ensureAudio();
        if (!settingsOverlay.classList.contains('hidden')) {
          closeSettings();
          return;
        }
        if (!upgradeOverlay.classList.contains('hidden')) {
          upgradeOverlay.classList.add('hidden');
          settingsReturnMode = upgradeReturnMode;
        } else {
          settingsReturnMode = state.mode;
        }
        if (state.mode === 'playing') {
          state.mode = 'paused';
        }
        clearActiveInputs();
        resetConfirmPending = false;
        resetScoreBtn.textContent = '重設紀錄';
        syncSettingsUI();
        settingsOverlay.classList.remove('hidden');
      }

      function closeSettings() {
        settingsOverlay.classList.add('hidden');
        clearActiveInputs();
        if (settingsReturnMode === 'playing') {
          state.mode = 'playing';
          pauseOverlay.classList.add('hidden');
          pauseBtn.textContent = '⏸️';
          lastTime = performance.now();
        }
        saveSettings();
      }

      function returnToMenu() {
        state.mode = 'start';
        state.bullets = [];
        state.playerWaves = [];
        state.enemyBullets = [];
        state.enemyWaves = [];
        state.enemyBombs = [];
        state.enemies = [];
        state.particles = [];
        state.afterimages = [];
        state.shockwaves = [];
        state.popups = [];
        state.powerups = [];
        state.gems = [];
        state.gems = [];
        state.shake = 0;
        pauseBtn.disabled = true;
        pauseBtn.textContent = '⏸️';
        pauseOverlay.classList.add('hidden');
        gameOverOverlay.classList.add('hidden');
        upgradeOverlay.classList.add('hidden');
        settingsOverlay.classList.add('hidden');
        achieveOverlay.classList.add('hidden');
        perkOverlay.classList.add('hidden');
        comboHud.classList.add('hidden');
        bossHud.classList.add('hidden');
        bountyHud.classList.add('hidden');
        state.feverTimer = 0;
        state.skillCooldown = 0;
        state.waveSkillCooldown = 0;
        state.dashCooldown = 0;
        state.dashTimer = 0;
        state.phaseTimer = 0;
        state.freezeTimer = 0;
        state.railBeamTimer = 0;
        updateSkillBtn();
        clearActiveInputs();
        renderShipSelector();
        startOverlay.classList.remove('hidden');
      }

      function startGame() {
        ensureAudio();
        const diff = DIFFICULTY_CFG[state.difficulty] || DIFFICULTY_CFG.normal;
        state.mode = 'playing';
        state.score = 0;
        state.kills = 0;
        state.combo = 0;
        state.maxCombo = 0;
        state.comboTimer = 0;
        state.feverTimer = 0;
        state.tookDamageThisWave = false;
        state.runPerks = { dmgMult: 1, rateMult: 1, cdMult: 1, bonusCrit: 0 };
        rollBounty();
        perkOverlay.classList.add('hidden');
        comboHud.classList.add('hidden');
        bossHud.classList.add('hidden');
        const ship = SHIP_DEFS[state.shipId] || SHIP_DEFS.striker;
        state.lives = diff.lives + getUpgradeValue('hull') + ship.bonusLives;
        state.bullets = [];
        state.playerWaves = [];
        state.enemyBullets = [];
        state.enemyWaves = [];
        state.enemyBombs = [];
        state.enemies = [];
        state.particles = [];
        state.powerups = [];
        state.shootCooldown = 0;
        state.skillCooldown = 0;
        state.waveSkillCooldown = 0;
        state.dashCooldown = 0;
        state.dashTimer = 0;
        state.phaseTimer = 0;
        state.freezeTimer = 0;
        state.railBeamTimer = 0;
        updateSkillBtn();

        state.player.x = width / 2;
        state.player.y = height - 64;
        state.petState = { x: width / 2 - 44, y: height - 54, fireTimer: 0.7, shieldTimer: 14, zapTimer: 1.4 };
        state.player.invuln = 1.0;
        state.player.tripleTimer = 0;
        state.player.rapidTimer = 0;
        state.revivesUsed = 0;
        state.orbitalBeamTimer = 0;
        state.player.shield = ship.startShield || (state.upgrades.hull || 1) >= 3;
        let usedPack = false;
        if ((state.consumables?.shieldPack || 0) > 0) {
          state.consumables.shieldPack -= 1;
          state.lives += 1;
          state.player.shield = true;
          usedPack = true;
          spawnPopup(width / 2, height - 110, '🛡️ 強化出擊包啟動！', '#38bdf8');
        }
        if ((state.consumables?.overdrivePack || 0) > 0) {
          state.consumables.overdrivePack -= 1;
          state.player.tripleTimer = 20;
          state.player.rapidTimer = 20;
          usedPack = true;
          spawnPopup(width / 2, height - 140, '⚡ 狂暴火力包啟動！', '#fbbf24');
        }
        if (usedPack) {
          saveHangar();
          updateSkillBtn();
        }

        startOverlay.classList.add('hidden');
        pauseOverlay.classList.add('hidden');
        gameOverOverlay.classList.add('hidden');
        upgradeOverlay.classList.add('hidden');
        settingsOverlay.classList.add('hidden');
        clearActiveInputs();
        pauseBtn.disabled = false;
        pauseBtn.textContent = '⏸️';

        setupWave(1);
      }

      function togglePause() {
        if (!upgradeOverlay.classList.contains('hidden') || !settingsOverlay.classList.contains('hidden') || !perkOverlay.classList.contains('hidden') || !achieveOverlay.classList.contains('hidden')) {
          return;
        }
        if (state.mode === 'playing') {
          state.mode = 'paused';
          clearActiveInputs();
          pauseOverlay.classList.remove('hidden');
          pauseBtn.textContent = '▶️';
        } else if (state.mode === 'paused') {
          state.mode = 'playing';
          clearActiveInputs();
          pauseOverlay.classList.add('hidden');
          pauseBtn.textContent = '⏸️';
          lastTime = performance.now();
        }
      }

      function endGame() {
        state.mode = 'gameover';
        state.career.totalGames += 1;
        saveCareer();
        checkAchievements();
        pauseBtn.disabled = true;
        if (state.score > state.highScore) {
          state.highScore = state.score;
          saveHighScore(state.highScore);
        }
        updateHud();
        bossHud.classList.add('hidden');
        comboHud.classList.add('hidden');
        bountyHud.classList.add('hidden');
        finalScoreEl.textContent = state.score.toLocaleString();
        finalWaveEl.textContent = state.wave;
        finalKillsEl.textContent = state.kills.toLocaleString();
        finalComboEl.textContent = state.maxCombo.toLocaleString();
        if (reviveBtn) {
          const reviveCost = 50 * ((state.revivesUsed || 0) + 1);
          reviveBtn.textContent = `💎 緊急修復復活 (💎 ${reviveCost})`;
          reviveBtn.disabled = state.credits < reviveCost;
        }
        gameOverOverlay.classList.remove('hidden');
      }

      function update(dt) {
        state.time += dt;
        if (state.shake > 0) state.shake = Math.max(0, state.shake - dt * 28);
        if (state.orbitalBeamTimer > 0) state.orbitalBeamTimer = Math.max(0, state.orbitalBeamTimer - dt);

        for (const n of state.nebulae) {
          n.y += n.vy * dt;
          if (n.y - n.r > height) {
            n.y = -n.r;
            n.x = width * (0.15 + Math.random() * 0.7);
          }
        }

        // Stars always drift gently
        for (const s of state.stars) {
          s.y += s.speed * dt;
          s.twinkle += dt * 3;
          if (s.y > height + 6) {
            s.y = -6;
            s.x = Math.random() * width;
          }
        }

        if (state.mode !== 'playing') return;

        // Subtle synthwave bassline pulse
        if (bgmEnabled && !isMuted && audioCtx) {
          bgmTimer -= dt;
          if (bgmTimer <= 0) {
            bgmTimer = state.feverTimer > 0 ? 0.19 : 0.24;
            const bassNotes = [110, 110, 130.81, 146.83, 110, 110, 164.81, 146.83];
            const note = bassNotes[bgmStep % bassNotes.length];
            bgmStep += 1;
            playTone(note, note * 0.96, 0.14, 'triangle', 0.025);
          }
        }

        const p = state.player;
        if (p.invuln > 0) p.invuln = Math.max(0, p.invuln - dt);
        if (p.muzzleFlash > 0) p.muzzleFlash = Math.max(0, p.muzzleFlash - dt);
        if (state.skillCooldown > 0 || state.waveSkillCooldown > 0 || state.dashCooldown > 0) {
          if (state.skillCooldown > 0) state.skillCooldown = Math.max(0, state.skillCooldown - dt);
          if (state.waveSkillCooldown > 0) state.waveSkillCooldown = Math.max(0, state.waveSkillCooldown - dt);
          if (state.dashCooldown > 0) state.dashCooldown = Math.max(0, state.dashCooldown - dt);
          updateSkillBtn();
        }
        if (state.feverTimer > 0) state.feverTimer = Math.max(0, state.feverTimer - dt);
        if (state.phaseTimer > 0) state.phaseTimer = Math.max(0, state.phaseTimer - dt);
        if (state.freezeTimer > 0) state.freezeTimer = Math.max(0, state.freezeTimer - dt);
        if (state.railBeamTimer > 0) state.railBeamTimer = Math.max(0, state.railBeamTimer - dt);
        if (p.tripleTimer > 0) p.tripleTimer = Math.max(0, p.tripleTimer - dt);
        if (p.rapidTimer > 0) p.rapidTimer = Math.max(0, p.rapidTimer - dt);
        if (state.waveBannerTimer > 0) state.waveBannerTimer = Math.max(0, state.waveBannerTimer - dt);

        // Movement
        let dx = 0;
        let dy = 0;
        if (state.keys['ArrowLeft'] || state.keys['KeyA'] || state.touch.left) dx -= 1;
        if (state.keys['ArrowRight'] || state.keys['KeyD'] || state.touch.right) dx += 1;
        if (state.keys['ArrowUp'] || state.keys['KeyW']) dy -= 1;
        if (state.keys['ArrowDown'] || state.keys['KeyS']) dy += 1;

        const ship = SHIP_DEFS[state.shipId] || SHIP_DEFS.striker;
        const effectiveSpeed = (p.speed + getUpgradeValue('speed')) * ship.speedMult * (state.phaseTimer > 0 ? 1.45 : 1);
        let targetTilt = 0;
        if (state.dashTimer > 0) {
          state.dashTimer = Math.max(0, state.dashTimer - dt);
          p.x += state.dashVx * dt;
          p.y += state.dashVy * dt;
          targetTilt = Math.sign(state.dashVx) * 0.36;
          state.afterimages.push({ x: p.x, y: p.y, tilt: p.tilt, life: 0.22, maxLife: 0.22, color: ship.primary });
        } else if (dx !== 0 || dy !== 0) {
          const len = Math.hypot(dx, dy);
          p.x += (dx / len) * effectiveSpeed * dt;
          p.y += (dy / len) * effectiveSpeed * dt;
          targetTilt = dx * 0.28;
        } else if (state.touch.dragging) {
          const diffX = state.touch.dragX - p.x;
          p.x += diffX * Math.min(1, dt * 16);
          p.y += (state.touch.dragY - p.y) * Math.min(1, dt * 16);
          targetTilt = Math.max(-0.32, Math.min(0.32, diffX * 0.015));
        }
        if (state.phaseTimer > 0 && Math.random() < 0.6) {
          state.afterimages.push({ x: p.x, y: p.y, tilt: p.tilt, life: 0.18, maxLife: 0.18, color: '#c084fc' });
        }
        p.tilt += (targetTilt - p.tilt) * Math.min(1, dt * 14);

        p.x = Math.min(Math.max(p.x, 26), width - 26);
        p.y = Math.min(Math.max(p.y, 44), height - 38);

        // Subtle engine ion trail
        if (Math.random() < 0.7) {
          state.particles.push({
            x: p.x + (Math.random() - 0.5) * 10,
            y: p.y + 18,
            vx: (Math.random() - 0.5) * 18,
            vy: 90 + Math.random() * 55,
            life: 0.22,
            maxLife: 0.22,
            r: 1.6 + Math.random() * 1.4,
            color: p.rapidTimer > 0 ? '#fbbf24' : '#38bdf8',
            streak: false
          });
        }

        // Shooting
        state.shootCooldown = Math.max(0, state.shootCooldown - dt);
        const wantsShoot = state.autoFire || state.keys['Space'] || state.touch.fire;
        if (wantsShoot && state.shootCooldown <= 0) {
          firePlayerBullets();
        }

        // Spawn enemies
        if (state.enemiesToSpawn > 0) {
          state.spawnTimer -= dt;
          if (state.spawnTimer <= 0) {
            if (state.wave >= 3 && state.enemiesToSpawn >= 3 && Math.random() < 0.25) {
              // V-formation squadron!
              const cx = 60 + Math.random() * (width - 120);
              for (let f = -1; f <= 1; f++) {
                spawnEnemy(cx + f * 34, -36 - Math.abs(f) * 22);
              }
              state.enemiesToSpawn -= 3;
              state.spawnTimer = Math.max(0.55, 1.3 - state.wave * 0.04);
            } else {
              spawnEnemy();
              state.enemiesToSpawn -= 1;
              state.spawnTimer = Math.max(0.28, 0.95 - state.wave * 0.05);
            }
          }
        } else if (state.enemies.length === 0) {
          setupWave(state.wave + 1);
        }

        // Update player Energy Waves (光波: clears enemy bullets/bombs + pierces enemies)
        for (let i = state.playerWaves.length - 1; i >= 0; i--) {
          const pw = state.playerWaves[i];
          pw.y += pw.vy * dt;
          if (pw.y < -50) {
            state.playerWaves.splice(i, 1);
            continue;
          }

          // Clear enemy bullets & bombs inside the wave
          for (let j = state.enemyBullets.length - 1; j >= 0; j--) {
            const eb = state.enemyBullets[j];
            if (Math.abs(eb.x - pw.x) < pw.w * 0.54 && Math.abs(eb.y - pw.y) < pw.h) {
              state.enemyBullets.splice(j, 1);
            }
          }
          for (let j = state.enemyBombs.length - 1; j >= 0; j--) {
            const bm = state.enemyBombs[j];
            if (Math.abs(bm.x - pw.x) < pw.w * 0.54 && Math.abs(bm.y - pw.y) < pw.h) {
              spawnExplosion(bm.x, bm.y, '#22d3ee', 10, 22);
              state.enemyBombs.splice(j, 1);
            }
          }

          // Hit enemies once per wave pass
          for (let j = state.enemies.length - 1; j >= 0; j--) {
            const e = state.enemies[j];
            if (pw.hitIds.has(e)) continue;
            if (Math.abs(e.x - pw.x) < pw.w * 0.52 + e.w * 0.4 && Math.abs(e.y - pw.y) < pw.h * 0.65 + e.h * 0.4) {
              pw.hitIds.add(e);
              e.shield = 0;
              e.hp -= pw.dmg;
              e.hitFlash = 0.14;
              spawnExplosion(e.x, e.y, '#22d3ee', 10, 26);
              if (e.hp <= 0) {
                state.score += e.scoreVal;
                const color = e.type === 'boss' ? '#f59e0b' : '#22d3ee';
                spawnExplosion(e.x, e.y, color, e.type === 'boss' ? 56 : 20, e.type === 'boss' ? 95 : 38);
                spawnPopup(e.x, e.y - 10, `+${e.scoreVal}`, color);
                sfxExplosion();
                state.enemies.splice(j, 1);
                updateHud();
              }
            }
          }
        }

        // Update active companion PET
        if (state.petId && state.pets[state.petId]) {
          const petStar = state.pets[state.petId];
          const ps = state.petState;
          const tx = state.player.x - 42 + Math.cos(state.time * 3.0) * 6;
          const ty = state.player.y + 8 + Math.sin(state.time * 4.2) * 5;
          ps.x += (tx - ps.x) * Math.min(1, dt * 10);
          ps.y += (ty - ps.y) * Math.min(1, dt * 10);
          ps.fireTimer -= dt;

          if (state.petId === 'guardian') {
            ps.shieldTimer -= dt;
            if (ps.shieldTimer <= 0) {
              ps.shieldTimer = Math.max(8, 20 - petStar * 2);
              if (!state.player.shield) {
                state.player.shield = true;
                spawnPopup(ps.x, ps.y - 18, '🛡️ 聖盾精靈充能！', '#fbbf24');
              }
            }
            ps.zapTimer -= dt;
            if (ps.zapTimer <= 0) {
              ps.zapTimer = Math.max(0.7, 1.8 - petStar * 0.2);
              for (let bi = state.enemyBullets.length - 1; bi >= 0; bi--) {
                const eb = state.enemyBullets[bi];
                if (Math.hypot(eb.x - state.player.x, eb.y - state.player.y) < 115) {
                  spawnExplosion(eb.x, eb.y, '#fbbf24', 5);
                  state.enemyBullets.splice(bi, 1);
                  break;
                }
              }
            }
          }

          if (ps.fireTimer <= 0 && state.enemies.length > 0) {
            if (state.petId === 'drone') {
              ps.fireTimer = Math.max(0.45, 1.1 - petStar * 0.12);
              state.bullets.push({ x: ps.x, y: ps.y - 10, vx: 0, vy: -700, w: 3.5, h: 14, color: '#38bdf8', dmg: +(1.1 + petStar * 0.45).toFixed(2) });
            } else if (state.petId === 'fox') {
              ps.fireTimer = Math.max(0.55, 1.25 - petStar * 0.12);
              const fdmg = +(0.9 + petStar * 0.35).toFixed(2);
              state.bullets.push({ x: ps.x - 4, y: ps.y - 8, vx: -45, vy: -680, w: 3.5, h: 13, color: '#f472b6', dmg: fdmg });
              state.bullets.push({ x: ps.x + 4, y: ps.y - 8, vx: 45, vy: -680, w: 3.5, h: 13, color: '#f472b6', dmg: fdmg });
            } else if (state.petId === 'dragon') {
              ps.fireTimer = Math.max(0.75, 1.55 - petStar * 0.14);
              state.bullets.push({ x: ps.x, y: ps.y - 12, vx: 0, vy: -560, w: 8, h: 18, color: '#34d399', dmg: +(2.0 + petStar * 0.75).toFixed(2), pierce: 2 });
            } else if (state.petId === 'nova') {
              ps.fireTimer = Math.max(0.45, 0.95 - petStar * 0.09);
              let target = state.enemies[0];
              let bestD = Infinity;
              for (const en of state.enemies) {
                const d = Math.hypot(en.x - ps.x, en.y - ps.y);
                if (d < bestD) { bestD = d; target = en; }
              }
              const ang = Math.atan2(target.y - ps.y, target.x - ps.x);
              const spd = 760;
              state.bullets.push({ x: ps.x, y: ps.y - 8, vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd, w: 4.5, h: 15, color: '#c084fc', dmg: +(1.5 + petStar * 0.55).toFixed(2) });
            } else if (state.petId === 'guardian') {
              ps.fireTimer = Math.max(0.8, 1.5 - petStar * 0.12);
              state.bullets.push({ x: ps.x, y: ps.y - 10, vx: 0, vy: -660, w: 4, h: 13, color: '#fbbf24', dmg: +(1.0 + petStar * 0.4).toFixed(2) });
            }
          }
        }

        // Update player bullets
        for (let i = state.bullets.length - 1; i >= 0; i--) {
          const b = state.bullets[i];
          b.x += b.vx * dt;
          b.y += b.vy * dt;
          if (b.y < -20 || b.x < -20 || b.x > width + 20) {
            state.bullets.splice(i, 1);
          }
        }

        // Update enemy bullets (slowed during Cryo Time-Freeze)
        const enemyDt = state.freezeTimer > 0 ? dt * 0.2 : dt;
        for (let i = state.enemyBullets.length - 1; i >= 0; i--) {
          const eb = state.enemyBullets[i];
          eb.x += eb.vx * enemyDt;
          eb.y += eb.vy * enemyDt;
          if (eb.y > height + 20 || eb.x < -20 || eb.x > width + 20) {
            state.enemyBullets.splice(i, 1);
            continue;
          }
          if (Math.hypot(eb.x - p.x, eb.y - p.y) < eb.r + 14) {
            state.enemyBullets.splice(i, 1);
            damagePlayer(1);
          }
        }

        // Update High-Damage Energy Waves (光波)
        for (let i = state.enemyWaves.length - 1; i >= 0; i--) {
          const wv = state.enemyWaves[i];
          wv.y += wv.vy * dt;
          if (wv.y > height + 40) {
            state.enemyWaves.splice(i, 1);
            continue;
          }
          if (Math.abs(wv.x - p.x) < wv.w * 0.46 + 12 && Math.abs(wv.y - p.y) < wv.h * 0.5 + 14) {
            state.enemyWaves.splice(i, 1);
            spawnPopup(p.x, p.y - 24, '💥 光波重擊!', '#fb7185');
            state.shake = Math.max(state.shake, 10);
            damagePlayer(wv.dmg || 2);
          }
        }

        // Update Shootable Plasma Bombs (炸彈)
        for (let i = state.enemyBombs.length - 1; i >= 0; i--) {
          const bm = state.enemyBombs[i];
          bm.x += bm.vx * dt;
          bm.y += bm.vy * dt;
          bm.fuse -= dt;

          let destroyedByPlayer = false;
          for (let j = state.bullets.length - 1; j >= 0; j--) {
            const b = state.bullets[j];
            if (Math.hypot(b.x - bm.x, b.y - bm.y) < bm.r + 8) {
              state.bullets.splice(j, 1);
              bm.hp -= (b.dmg || 1);
              if (bm.hp <= 0) {
                destroyedByPlayer = true;
                state.score += 15;
                progressBounty('bombs', 1);
                spawnExplosion(bm.x, bm.y, '#fb923c', 12, 26);
                spawnPopup(bm.x, bm.y - 8, '攔截 +15', '#fdba74');
                state.enemyBombs.splice(i, 1);
                updateHud();
              }
              break;
            }
          }
          if (destroyedByPlayer) continue;

          if (bm.fuse <= 0 || Math.hypot(bm.x - p.x, bm.y - p.y) < bm.r + 18) {
            state.enemyBombs.splice(i, 1);
            spawnExplosion(bm.x, bm.y, '#ef4444', 22, 58);
            sfxExplosion();
            for (let k = 0; k < 6; k++) {
              const ang = (k / 6) * Math.PI * 2;
              state.enemyBullets.push({
                x: bm.x,
                y: bm.y,
                vx: Math.cos(ang) * 195,
                vy: Math.sin(ang) * 195,
                r: 4.5
              });
            }
            if (Math.hypot(bm.x - p.x, bm.y - p.y) < 58) {
              damagePlayer(1);
            }
            continue;
          }
          if (bm.y > height + 30) state.enemyBombs.splice(i, 1);
        }

        // Update enemies & enemy skills
        const diffCfg = DIFFICULTY_CFG[state.difficulty] || DIFFICULTY_CFG.normal;
        for (let i = state.enemies.length - 1; i >= 0; i--) {
          const e = state.enemies[i];
          if (e.hitFlash > 0) e.hitFlash = Math.max(0, e.hitFlash - dt);
          if (e.type === 'boss') {
            const enraged = e.hp < e.maxHp * 0.5;
            if (e.y < e.targetY) {
              e.y += 90 * enemyDt;
            } else {
              if (e.beamCharge > 0) {
                e.beamCharge -= enemyDt;
                if (e.beamCharge <= 0) {
                  state.enemyWaves.push({
                    x: e.x,
                    y: e.y + e.h * 0.45,
                    vy: 330,
                    w: 110,
                    h: 24,
                    dmg: 2,
                    color: '#f59e0b'
                  });
                  state.shake = Math.max(state.shake, 6);
                  sfxHit();
                }
              } else {
                e.x += e.vx * (enraged ? 1.35 : 1) * enemyDt;
                if (e.x > width - e.w / 2 - 12 || e.x < e.w / 2 + 12) {
                  e.vx *= -1;
                }
              }

              e.shootTimer -= dt;
              if (e.shootTimer <= 0 && e.beamCharge <= 0) {
                e.shootTimer = Math.max(0.45, (enraged ? 0.65 : 0.9) * diffCfg.fireMult);
                const spread = enraged || state.wave >= 10 ? 2 : 1;
                for (let k = -spread; k <= spread; k++) {
                  state.enemyBullets.push({
                    x: e.x + k * 20,
                    y: e.y + e.h / 2,
                    vx: k * 78,
                    vy: 265 + state.wave * 6,
                    r: 5.5
                  });
                }
              }

              e.skillTimer -= dt;
              if (e.skillTimer <= 0 && e.beamCharge <= 0) {
                e.skillTimer = enraged ? 2.6 : 3.6;
                if (Math.random() < 0.55) {
                  e.beamCharge = 0.95;
                  e.beamX = e.x;
                  spawnPopup(e.x, e.y + 42, '⚠️ 光波蓄能!', '#fbbf24');
                } else {
                  for (const bx of [-34, 34]) {
                    state.enemyBombs.push({
                      x: e.x + bx,
                      y: e.y + 20,
                      vx: bx * 1.1,
                      vy: 120,
                      r: 12,
                      hp: 2,
                      fuse: 1.75
                    });
                  }
                }
              }
            }
          } else if (e.type === 'sniper') {
            if (e.y < e.targetY) {
              e.y += e.vy * dt;
            } else {
              e.aimTimer += dt;
              e.shootTimer -= dt;
              if (e.shootTimer <= 0) {
                e.shootTimer = Math.max(1.1, 2.0 * diffCfg.fireMult);
                const ang = Math.atan2(p.y - e.y, p.x - e.x);
                const bSpd = Math.min(460, 310 + state.wave * 8);
                state.enemyBullets.push({
                  x: e.x,
                  y: e.y + e.h * 0.4,
                  vx: Math.cos(ang) * bSpd,
                  vy: Math.sin(ang) * bSpd,
                  r: 5
                });
              }
              if (e.aimTimer > 7.5) {
                e.y += e.vy * 1.4 * dt;
              }
            }
          } else if (e.type === 'kamikaze') {
            const dxP = p.x - e.x;
            e.vx += Math.sign(dxP) * 280 * dt;
            e.vx = Math.max(-220, Math.min(220, e.vx));
            e.x += e.vx * enemyDt;
            e.y += e.vy * enemyDt;
          } else {
            // Evasive dodge when player bullets approach (makes enemies harder to hit!)
            if (e.dodgeCooldown > 0) e.dodgeCooldown -= dt;
            if ((e.type === 'zig' || e.type === 'grunt' || e.elite) && e.dodgeCooldown <= 0 && e.y > 10 && e.y < height * 0.72) {
              for (let k = 0; k < state.bullets.length; k++) {
                const b = state.bullets[k];
                if (b.y > e.y && b.y - e.y < 110 && Math.abs(b.x - e.x) < e.w * 0.75) {
                  const dodgeDir = e.x < b.x ? -1 : 1;
                  e.vx = dodgeDir * (145 + state.wave * 8);
                  e.dodgeCooldown = 0.65;
                  break;
                }
              }
            }

            e.x += e.vx * dt;
            e.y += e.vy * dt;
            if (e.x < 24) { e.x = 24; e.vx = Math.abs(e.vx); }
            if (e.x > width - 24) { e.x = width - 24; e.vx = -Math.abs(e.vx); }
            if (e.type === 'grunt') e.vx *= 0.985;

            if (e.type === 'tank' || e.type === 'zig' || e.elite || state.wave >= 2) {
              e.shootTimer -= dt;
              if (e.shootTimer <= 0 && e.y > 20 && e.y < height * 0.68) {
                e.shootTimer = Math.max(0.75, (1.85 - Math.min(0.8, state.wave * 0.06)) * diffCfg.fireMult) + Math.random() * 0.7;
                state.enemyBullets.push({
                  x: e.x,
                  y: e.y + e.h / 2,
                  vx: e.type === 'zig' ? e.vx * 0.35 : e.elite ? (p.x - e.x) * 0.25 : 0,
                  vy: Math.min(400, 230 + state.wave * 8),
                  r: 4.5
                });
              }
            }
            if (e.type === 'disruptor' && e.y > 30 && e.y < height * 0.6) {
              e.skillTimer -= dt;
              if (e.skillTimer <= 0) {
                e.skillTimer = Math.max(1.8, 2.8 * diffCfg.fireMult);
                for (const ang of [Math.PI * 0.25, Math.PI * 0.75, -Math.PI * 0.25, -Math.PI * 0.75]) {
                  state.enemyBullets.push({
                    x: e.x,
                    y: e.y,
                    vx: Math.cos(ang) * 210,
                    vy: Math.sin(ang) * 210,
                    r: 4.5
                  });
                }
                spawnExplosion(e.x, e.y, '#818cf8', 8, 28);
              }
            }
            if ((e.type === 'tank' || e.elite) && e.y > 30 && e.y < height * 0.55) {
              e.skillTimer -= dt;
              if (e.skillTimer <= 0) {
                e.skillTimer = 3.2 + Math.random() * 1.6;
                if (e.type === 'tank') {
                  state.enemyBombs.push({
                    x: e.x,
                    y: e.y + e.h * 0.45,
                    vx: (p.x - e.x) * 0.25,
                    vy: 115,
                    r: 11,
                    hp: 2,
                    fuse: 1.65
                  });
                } else {
                  state.enemyWaves.push({
                    x: e.x,
                    y: e.y + e.h * 0.4,
                    vy: 280,
                    w: 66,
                    h: 18,
                    dmg: 2,
                    color: '#c084fc'
                  });
                }
              }
            }
          }

          // Offscreen
          if (e.y > height + 50) {
            state.enemies.splice(i, 1);
            continue;
          }

          // Player collision (fair hitbox per ship)
          const hitFactor = (SHIP_DEFS[state.shipId] || SHIP_DEFS.striker).hitbox;
          if (Math.abs(e.x - p.x) < (e.w + p.w) * hitFactor && Math.abs(e.y - p.y) < (e.h + p.h) * hitFactor) {
            if (e.type !== 'boss') {
              state.enemies.splice(i, 1);
            }
            damagePlayer();
            continue;
          }

          // Bullet hits
          for (let j = state.bullets.length - 1; j >= 0; j--) {
            const b = state.bullets[j];
            if (Math.abs(b.x - e.x) < e.w * 0.52 && Math.abs(b.y - e.y) < e.h * 0.52) {
              state.bullets.splice(j, 1);
              const critChance = (getUpgradeValue('magnet') + state.runPerks.bonusCrit + getOverclockCritBonus()) / 100;
              const isCrit = critChance > 0 && Math.random() < critChance;
              const hitDmg = (b.dmg || 1) * (isCrit ? 2 : 1);
              if (e.shield > 0) {
                e.shield = Math.max(0, e.shield - hitDmg);
                e.hitFlash = 0.05;
                spawnExplosion(b.x, b.y, '#22d3ee', 6, 0);
              } else {
                e.hp -= hitDmg;
                e.hitFlash = 0.08;
                spawnExplosion(b.x, b.y, isCrit ? '#fbbf24' : '#7dd3fc', isCrit ? 8 : 5, 0);
                if (isCrit && e.hp > 0) spawnPopup(b.x, b.y - 8, 'CRIT!', '#fbbf24');
              }
              if (isCrit && e.hp > 0) spawnPopup(b.x, b.y - 8, 'CRIT!', '#fbbf24');
              if (e.hp <= 0) {
                state.score += e.scoreVal;
                let creditGain = 0;
                if (e.type === 'boss') creditGain = 22 + Math.floor(state.wave / 5) * 4;
                else if (e.elite) creditGain = 3;
                else if (e.type === 'tank') creditGain = 2;
                else if (e.type === 'sniper' || e.type === 'kamikaze') creditGain = Math.random() < 0.45 ? 1 : 0;
                else if (Math.random() < 0.16) creditGain = 1;

                if (creditGain > 0) {
                  const gemCount = Math.min(6, creditGain);
                  const perGem = Math.max(1, Math.floor(creditGain / gemCount));
                  for (let g = 0; g < gemCount; g++) {
                    state.gems.push({
                      x: e.x + (Math.random() - 0.5) * 24,
                      y: e.y + (Math.random() - 0.5) * 16,
                      vx: (Math.random() - 0.5) * 90,
                      vy: 75 + Math.random() * 45,
                      val: g === 0 ? creditGain - perGem * (gemCount - 1) : perGem
                    });
                  }
                }
                if (state.score > state.highScore) {
                  state.highScore = state.score;
                  saveHighScore(state.highScore);
                }
                if (e.type === 'splitter') {
                  for (const dir of [-1, 1]) {
                    state.enemies.push({
                      type: 'mini',
                      elite: false,
                      x: e.x + dir * 12,
                      y: e.y,
                      w: 22,
                      h: 22,
                      vx: dir * 135,
                      vy: 175 + state.wave * 6,
                      hp: 1,
                      maxHp: 1,
                      shield: 0,
                      maxShield: 0,
                      dodgeCooldown: 0,
                      aimTimer: 0,
                      targetY: 0,
                      shootTimer: 9,
                      skillTimer: 9,
                      hitFlash: 0,
                      scoreVal: 20
                    });
                  }
                }
                const color = e.type === 'boss' ? '#f59e0b' : e.type === 'tank' ? '#c084fc' : e.type === 'disruptor' ? '#818cf8' : e.type === 'splitter' || e.type === 'mini' ? '#2dd4bf' : e.type === 'sniper' ? '#34d399' : e.type === 'kamikaze' ? '#f472b6' : e.type === 'zig' ? '#fb923c' : '#fb7185';
                if (e.type === 'boss') state.shake = 14;
                else if (e.type === 'tank') state.shake = Math.max(state.shake, 4);
                spawnExplosion(e.x, e.y, color, e.type === 'boss' ? 56 : 20, e.type === 'boss' ? 95 : 38);
                spawnPopup(e.x, e.y - 10, creditGain > 0 ? `+${e.scoreVal}  💎+${creditGain}` : `+${e.scoreVal}`, color);
                sfxExplosion();
                maybeDropPowerup(e.x, e.y);
                state.enemies.splice(i, 1);
                updateHud();
              }
              break;
            }
          }
        }

        // Update powerups (with magnet pull)
        const magnetLv = state.upgrades.magnet || 1;
        const magnetR = magnetLv >= 2 ? magnetLv * 28 : 0;
        for (let i = state.powerups.length - 1; i >= 0; i--) {
          const pw = state.powerups[i];
          pw.y += pw.vy * dt;
          if (magnetR > 0) {
            const dist = Math.hypot(p.x - pw.x, p.y - pw.y);
            if (dist < magnetR && dist > 1) {
              pw.x += ((p.x - pw.x) / dist) * 260 * dt;
              pw.y += ((p.y - pw.y) / dist) * 260 * dt;
            }
          }
          if (pw.y > height + 30) {
            state.powerups.splice(i, 1);
            continue;
          }
          if (Math.hypot(pw.x - p.x, pw.y - p.y) < pw.r + 22) {
            if (pw.kind === 'triple') { p.tripleTimer = 10; spawnPopup(p.x, p.y - 24, '🔱 三向火力!', '#c084fc'); }
            else if (pw.kind === 'rapid') { p.rapidTimer = 9; spawnPopup(p.x, p.y - 24, '⚡ 急速射擊!', '#fbbf24'); }
            else if (pw.kind === 'shield') { p.shield = true; spawnPopup(p.x, p.y - 24, '🛡️ 能量護盾!', '#22d3ee'); }
            spawnExplosion(pw.x, pw.y, '#38bdf8', 12, 32);
            sfxPowerup();
            state.powerups.splice(i, 1);
            updateHud();
          }
        }

        // Update collectible physical 💎 gems (pulled by magnet!)
        const foxBonus = state.petId === 'fox' && (state.pets.fox || 0) > 0 ? (70 + (state.pets.fox - 1) * 18) : 0;
        const gemPullR = Math.max(70, magnetLv * 34) + foxBonus;
        for (let i = state.gems.length - 1; i >= 0; i--) {
          const gm = state.gems[i];
          gm.x += gm.vx * dt;
          gm.y += gm.vy * dt;
          gm.vx *= 0.96;
          const dist = Math.hypot(p.x - gm.x, p.y - gm.y);
          if (dist < gemPullR && dist > 1) {
            gm.x += ((p.x - gm.x) / dist) * 340 * dt;
            gm.y += ((p.y - gm.y) / dist) * 340 * dt;
          }
          if (dist < 24) {
            state.credits += gm.val;
            saveHangar();
            updateHud();
            playTone(880, 1320, 0.08, 'sine', 0.05);
            state.gems.splice(i, 1);
            continue;
          }
          if (gm.y > height + 30) state.gems.splice(i, 1);
        }

        // Update particles
        for (let i = state.particles.length - 1; i >= 0; i--) {
          const pt = state.particles[i];
          pt.x += pt.vx * dt;
          pt.y += pt.vy * dt;
          pt.vx *= 0.985;
          pt.vy *= 0.985;
          pt.life -= dt;
          if (pt.life <= 0) state.particles.splice(i, 1);
        }

        // Update dash/phase afterimages
        for (let i = state.afterimages.length - 1; i >= 0; i--) {
          state.afterimages[i].life -= dt;
          if (state.afterimages[i].life <= 0) state.afterimages.splice(i, 1);
        }

        // Update shockwaves
        for (let i = state.shockwaves.length - 1; i >= 0; i--) {
          const sw = state.shockwaves[i];
          sw.life -= dt;
          const prog = 1 - Math.max(0, sw.life / sw.maxLife);
          sw.r = 6 + (sw.maxR - 6) * (1 - Math.pow(1 - prog, 2));
          if (sw.life <= 0) state.shockwaves.splice(i, 1);
        }

        // Update floating popups
        for (let i = state.popups.length - 1; i >= 0; i--) {
          const pop = state.popups[i];
          pop.y -= 38 * dt;
          pop.life -= dt;
          if (pop.life <= 0) state.popups.splice(i, 1);
        }

        // Update combo decay & boss HUD
        if (state.comboTimer > 0) {
          state.comboTimer -= dt;
          if (state.comboTimer <= 0) {
            state.combo = 0;
          }
        }
        if (state.combo >= 2) {
          comboHud.classList.remove('hidden');
          const mult = (1 + Math.min(1.5, Math.floor(state.combo / 5) * 0.25)).toFixed(2);
          comboHud.textContent = `🔥 ${state.combo} COMBO (×${mult})`;
        } else {
          comboHud.classList.add('hidden');
        }

        const activeBoss = state.enemies.find((en) => en.type === 'boss');
        if (activeBoss) {
          bossHud.classList.remove('hidden');
          const pct = Math.max(0, Math.round((activeBoss.hp / activeBoss.maxHp) * 100));
          bossHpText.textContent = `${pct}%`;
          bossHpBar.style.width = `${pct}%`;
        } else {
          bossHud.classList.add('hidden');
        }

        // Refresh active timer badges smoothly
        if (p.tripleTimer > 0 || p.rapidTimer > 0) {
          updateHud();
        }
      }

      function drawPlayer() {
        const p = state.player;
        if (p.invuln > 0 && Math.floor(p.invuln * 14) % 2 === 0) return;

        const ship = SHIP_DEFS[state.shipId] || SHIP_DEFS.striker;
        ctx.save();
        ctx.translate(p.x, p.y);
        ctx.rotate(p.tilt);

        // Shield aura (rotating energy ring)
        if (p.shield) {
          const pulse = 31 + Math.sin(state.time * 6) * 2;
          const sg = ctx.createRadialGradient(0, 0, 18, 0, 0, pulse);
          sg.addColorStop(0, 'rgba(34, 211, 238, 0)');
          sg.addColorStop(0.75, 'rgba(34, 211, 238, 0.14)');
          sg.addColorStop(1, 'rgba(34, 211, 238, 0.55)');
          ctx.fillStyle = sg;
          ctx.beginPath();
          ctx.arc(0, 0, pulse, 0, Math.PI * 2);
          ctx.fill();

          ctx.save();
          ctx.rotate(state.time * 1.8);
          ctx.setLineDash([10, 6]);
          ctx.strokeStyle = 'rgba(103, 232, 249, 0.9)';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.arc(0, 0, pulse, 0, Math.PI * 2);
          ctx.stroke();
          ctx.restore();
        }

        // Dual plasma thrusters
        const flameH = 12 + Math.random() * 9;
        for (const tx of [-7, 7]) {
          const fg = ctx.createLinearGradient(tx, 14, tx, 14 + flameH);
          fg.addColorStop(0, '#ffffff');
          fg.addColorStop(0.35, p.rapidTimer > 0 ? '#fbbf24' : ship.primary);
          fg.addColorStop(1, 'rgba(56, 189, 248, 0)');
          ctx.fillStyle = fg;
          ctx.beginPath();
          ctx.moveTo(tx - 3.5, 14);
          ctx.lineTo(tx, 14 + flameH);
          ctx.lineTo(tx + 3.5, 14);
          ctx.closePath();
          ctx.fill();
        }

        // Muzzle flash
        if (p.muzzleFlash > 0) {
          ctx.fillStyle = ship.light;
          ctx.beginPath();
          ctx.arc(0, -24, 6, 0, Math.PI * 2);
          ctx.fill();
        }

        ctx.shadowColor = ship.primary;
        ctx.shadowBlur = 16;
        const wingGrad = ctx.createLinearGradient(0, -22, 0, 18);
        wingGrad.addColorStop(0, ship.light);
        wingGrad.addColorStop(0.55, ship.primary);
        wingGrad.addColorStop(1, ship.dark);

        ctx.beginPath();
        if (state.shipId === 'falcon') {
          // Forward-swept twin-blade Crimson Falcon
          ctx.moveTo(0, -24);
          ctx.lineTo(6, -6);
          ctx.lineTo(20, -14);
          ctx.lineTo(23, 8);
          ctx.lineTo(10, 15);
          ctx.lineTo(5, 11);
          ctx.lineTo(-5, 11);
          ctx.lineTo(-10, 15);
          ctx.lineTo(-23, 8);
          ctx.lineTo(-20, -14);
          ctx.lineTo(-6, -6);
        } else if (state.shipId === 'phantom') {
          // Sleek diamond stealth Phantom Violet
          ctx.moveTo(0, -25);
          ctx.lineTo(11, -3);
          ctx.lineTo(21, 9);
          ctx.lineTo(8, 17);
          ctx.lineTo(0, 11);
          ctx.lineTo(-8, 17);
          ctx.lineTo(-21, 9);
          ctx.lineTo(-11, -3);
        } else if (state.shipId === 'rail') {
          // Twin-rail Emerald Railgun Fighter
          ctx.moveTo(-4, -24);
          ctx.lineTo(-4, -8);
          ctx.lineTo(-21, 5);
          ctx.lineTo(-17, 17);
          ctx.lineTo(-4, 12);
          ctx.lineTo(0, 18);
          ctx.lineTo(4, 12);
          ctx.lineTo(17, 17);
          ctx.lineTo(21, 5);
          ctx.lineTo(4, -8);
          ctx.lineTo(4, -24);
          ctx.lineTo(0, -14);
        } else if (state.shipId === 'aurora') {
          // Tri-wing Aurora Tempest Interceptor
          ctx.moveTo(0, -24);
          ctx.lineTo(7, -10);
          ctx.lineTo(23, -6);
          ctx.lineTo(14, 6);
          ctx.lineTo(19, 17);
          ctx.lineTo(0, 12);
          ctx.lineTo(-19, 17);
          ctx.lineTo(-14, 6);
          ctx.lineTo(-23, -6);
          ctx.lineTo(-7, -10);
        } else if (state.shipId === 'aegis') {
          // Heavy armored Solar Aegis
          ctx.moveTo(0, -21);
          ctx.lineTo(10, -12);
          ctx.lineTo(24, 2);
          ctx.lineTo(22, 16);
          ctx.lineTo(11, 16);
          ctx.lineTo(8, 11);
          ctx.lineTo(-8, 11);
          ctx.lineTo(-11, 16);
          ctx.lineTo(-22, 16);
          ctx.lineTo(-24, 2);
          ctx.lineTo(-10, -12);
        } else {
          // Classic Sky Striker
          ctx.moveTo(0, -23);
          ctx.lineTo(8, -6);
          ctx.lineTo(22, 11);
          ctx.lineTo(19, 17);
          ctx.lineTo(9, 12);
          ctx.lineTo(6, 16);
          ctx.lineTo(-6, 16);
          ctx.lineTo(-9, 12);
          ctx.lineTo(-19, 17);
          ctx.lineTo(-22, 11);
          ctx.lineTo(-8, -6);
        }
        ctx.closePath();
        ctx.fillStyle = wingGrad;
        ctx.fill();
        ctx.lineWidth = 1.8;
        ctx.strokeStyle = ship.light;
        ctx.stroke();
        ctx.shadowBlur = 0;

        // Wingtip cannons
        ctx.fillStyle = ship.light;
        ctx.fillRect(-19, 1, 2.5, 9);
        ctx.fillRect(16.5, 1, 2.5, 9);

        // Glowing cockpit
        ctx.beginPath();
        ctx.ellipse(0, -4, 3.2, 6.5, 0, 0, Math.PI * 2);
        ctx.fillStyle = ship.cockpit;
        ctx.fill();

        ctx.restore();
      }

      function drawEnemyThruster(x, y, color, len = 10) {
        const g = ctx.createLinearGradient(x, y, x, y - len);
        g.addColorStop(0, '#ffffff');
        g.addColorStop(0.4, color);
        g.addColorStop(1, 'rgba(0,0,0,0)');
        ctx.fillStyle = g;
        ctx.beginPath();
        ctx.moveTo(x - 2.6, y);
        ctx.lineTo(x, y - len - Math.random() * 4);
        ctx.lineTo(x + 2.6, y);
        ctx.closePath();
        ctx.fill();
      }

      function drawEnemies() {
        const p = state.player;
        for (const e of state.enemies) {
          ctx.save();
          ctx.translate(e.x, e.y);
          const flash = e.hitFlash > 0;

          if (e.type === 'boss') {
            drawEnemyThruster(-22, -e.h * 0.48, '#f59e0b', 18);
            drawEnemyThruster(22, -e.h * 0.48, '#f59e0b', 18);

            ctx.shadowColor = flash ? '#ffffff' : '#f59e0b';
            ctx.shadowBlur = 24;

            // Outer armored wings
            const wingG = ctx.createLinearGradient(0, -e.h / 2, 0, e.h / 2);
            wingG.addColorStop(0, flash ? '#fef3c7' : '#92400e');
            wingG.addColorStop(0.5, flash ? '#fde68a' : '#451a03');
            wingG.addColorStop(1, '#1e1b4b');

            ctx.beginPath();
            ctx.moveTo(-e.w * 0.54, -8);
            ctx.lineTo(-e.w * 0.36, -e.h * 0.5);
            ctx.lineTo(-e.w * 0.14, -e.h * 0.35);
            ctx.lineTo(0, -e.h * 0.55);
            ctx.lineTo(e.w * 0.14, -e.h * 0.35);
            ctx.lineTo(e.w * 0.36, -e.h * 0.5);
            ctx.lineTo(e.w * 0.54, -8);
            ctx.lineTo(e.w * 0.45, e.h * 0.38);
            ctx.lineTo(e.w * 0.24, e.h * 0.24);
            ctx.lineTo(e.w * 0.12, e.h * 0.56);
            ctx.lineTo(-e.w * 0.12, e.h * 0.56);
            ctx.lineTo(-e.w * 0.24, e.h * 0.24);
            ctx.lineTo(-e.w * 0.45, e.h * 0.38);
            ctx.closePath();
            ctx.fillStyle = wingG;
            ctx.fill();
            ctx.lineWidth = 2.2;
            ctx.strokeStyle = flash ? '#ffffff' : '#fbbf24';
            ctx.stroke();

            // Inner metallic carapace
            ctx.fillStyle = 'rgba(251, 191, 36, 0.16)';
            ctx.beginPath();
            ctx.moveTo(0, -e.h * 0.4);
            ctx.lineTo(e.w * 0.24, 0);
            ctx.lineTo(0, e.h * 0.42);
            ctx.lineTo(-e.w * 0.24, 0);
            ctx.closePath();
            ctx.fill();
            ctx.stroke();

            // Wing turret barrels
            ctx.fillStyle = '#fde68a';
            ctx.fillRect(-34, 8, 5, 15);
            ctx.fillRect(29, 8, 5, 15);
            ctx.fillRect(-16, 18, 4, 12);
            ctx.fillRect(12, 18, 4, 12);

            // Beam charge telegraph warning
            if (e.beamCharge > 0) {
              ctx.save();
              ctx.fillStyle = `rgba(251, 191, 36, ${0.14 + (1 - e.beamCharge) * 0.25})`;
              ctx.fillRect(-55, e.h * 0.4, 110, height);
              ctx.strokeStyle = '#fbbf24';
              ctx.lineWidth = 2;
              ctx.setLineDash([8, 6]);
              ctx.strokeRect(-55, e.h * 0.4, 110, height);
              ctx.restore();
            }

            // Pulsing plasma reactor core
            const corePulse = 7 + Math.sin(state.time * 8) * 2;
            const rg = ctx.createRadialGradient(0, 2, 1, 0, 2, corePulse * 1.8);
            rg.addColorStop(0, '#ffffff');
            rg.addColorStop(0.4, '#fbbf24');
            rg.addColorStop(1, 'rgba(245, 158, 11, 0)');
            ctx.fillStyle = rg;
            ctx.beginPath();
            ctx.arc(0, 2, corePulse * 1.8, 0, Math.PI * 2);
            ctx.fill();
            ctx.shadowBlur = 0;

            // Boss HP bar
            const barW = 116;
            const ratio = Math.max(0, e.hp / e.maxHp);
            ctx.fillStyle = 'rgba(15, 23, 42, 0.9)';
            ctx.strokeStyle = 'rgba(251, 191, 36, 0.55)';
            ctx.lineWidth = 1;
            ctx.beginPath();
            ctx.roundRect(-barW / 2, -e.h / 2 - 20, barW, 8, 4);
            ctx.fill();
            ctx.stroke();
            ctx.fillStyle = '#f59e0b';
            ctx.beginPath();
            ctx.roundRect(-barW / 2 + 1, -e.h / 2 - 19, Math.max(0, (barW - 2) * ratio), 6, 3);
            ctx.fill();
          } else if (e.type === 'tank') {
            drawEnemyThruster(-10, -e.h * 0.42, '#c084fc', 10);
            drawEnemyThruster(10, -e.h * 0.42, '#c084fc', 10);

            ctx.shadowColor = flash ? '#ffffff' : '#c084fc';
            ctx.shadowBlur = 14;
            const tg = ctx.createLinearGradient(0, -e.h / 2, 0, e.h / 2);
            tg.addColorStop(0, flash ? '#f3e8ff' : '#7e22ce');
            tg.addColorStop(0.6, flash ? '#e9d5ff' : '#3b0764');
            tg.addColorStop(1, '#1e1b4b');

            // Heavy twin-hull gunship
            ctx.beginPath();
            ctx.moveTo(-e.w * 0.5, -e.h * 0.25);
            ctx.lineTo(-e.w * 0.34, -e.h * 0.48);
            ctx.lineTo(-e.w * 0.14, -e.h * 0.3);
            ctx.lineTo(0, -e.h * 0.46);
            ctx.lineTo(e.w * 0.14, -e.h * 0.3);
            ctx.lineTo(e.w * 0.34, -e.h * 0.48);
            ctx.lineTo(e.w * 0.5, -e.h * 0.25);
            ctx.lineTo(e.w * 0.42, e.h * 0.34);
            ctx.lineTo(e.w * 0.16, e.h * 0.52);
            ctx.lineTo(-e.w * 0.16, e.h * 0.52);
            ctx.lineTo(-e.w * 0.42, e.h * 0.34);
            ctx.closePath();
            ctx.fillStyle = tg;
            ctx.fill();
            ctx.lineWidth = 1.8;
            ctx.strokeStyle = flash ? '#ffffff' : '#d8b4fe';
            ctx.stroke();

            // Side cannons & glowing visor core
            ctx.fillStyle = '#e9d5ff';
            ctx.fillRect(-16, 4, 3, 11);
            ctx.fillRect(13, 4, 3, 11);
            ctx.fillStyle = '#f0abfc';
            ctx.beginPath();
            ctx.ellipse(0, 4, 5, 3.5, 0, 0, Math.PI * 2);
            ctx.fill();
            ctx.shadowBlur = 0;


          } else if (e.type === 'zig') {
            drawEnemyThruster(0, -e.h * 0.38, '#fb923c', 10);

            ctx.shadowColor = flash ? '#ffffff' : '#fb923c';
            ctx.shadowBlur = 13;
            const zg = ctx.createLinearGradient(0, -e.h / 2, 0, e.h / 2);
            zg.addColorStop(0, flash ? '#ffedd5' : '#ea580c');
            zg.addColorStop(1, '#431407');

            // Agile swept-blade interceptor
            ctx.beginPath();
            ctx.moveTo(0, e.h * 0.56);
            ctx.lineTo(e.w * 0.24, e.h * 0.05);
            ctx.lineTo(e.w * 0.54, -e.h * 0.18);
            ctx.lineTo(e.w * 0.3, -e.h * 0.52);
            ctx.lineTo(e.w * 0.1, -e.h * 0.22);
            ctx.lineTo(-e.w * 0.1, -e.h * 0.22);
            ctx.lineTo(-e.w * 0.3, -e.h * 0.52);
            ctx.lineTo(-e.w * 0.54, -e.h * 0.18);
            ctx.lineTo(-e.w * 0.24, e.h * 0.05);
            ctx.closePath();
            ctx.fillStyle = zg;
            ctx.fill();
            ctx.lineWidth = 1.7;
            ctx.strokeStyle = flash ? '#ffffff' : '#fdba74';
            ctx.stroke();

            ctx.fillStyle = '#fed7aa';
            ctx.beginPath();
            ctx.ellipse(0, 3, 2.8, 5, 0, 0, Math.PI * 2);
            ctx.fill();
            ctx.shadowBlur = 0;
          } else if (e.type === 'sniper') {
            if (e.y >= e.targetY && e.shootTimer < 0.75) {
              ctx.save();
              ctx.strokeStyle = `rgba(52, 211, 153, ${0.25 + (0.75 - e.shootTimer) * 0.5})`;
              ctx.lineWidth = 1.4;
              ctx.setLineDash([6, 6]);
              ctx.beginPath();
              ctx.moveTo(0, e.h * 0.45);
              ctx.lineTo(p.x - e.x, p.y - e.y);
              ctx.stroke();
              ctx.restore();
            }
            drawEnemyThruster(0, -e.h * 0.36, '#34d399', 11);

            ctx.shadowColor = flash ? '#ffffff' : '#34d399';
            ctx.shadowBlur = 14;
            const sg = ctx.createLinearGradient(0, -e.h / 2, 0, e.h / 2);
            sg.addColorStop(0, flash ? '#d1fae5' : '#059669');
            sg.addColorStop(1, '#022c22');

            // Twin-rail stealth sniper fighter
            ctx.beginPath();
            ctx.moveTo(-3.5, e.h * 0.58);
            ctx.lineTo(-5, e.h * 0.1);
            ctx.lineTo(-e.w * 0.5, -e.h * 0.25);
            ctx.lineTo(-e.w * 0.36, -e.h * 0.5);
            ctx.lineTo(0, -e.h * 0.3);
            ctx.lineTo(e.w * 0.36, -e.h * 0.5);
            ctx.lineTo(e.w * 0.5, -e.h * 0.25);
            ctx.lineTo(5, e.h * 0.1);
            ctx.lineTo(3.5, e.h * 0.58);
            ctx.lineTo(0, e.h * 0.35);
            ctx.closePath();
            ctx.fillStyle = sg;
            ctx.fill();
            ctx.lineWidth = 1.8;
            ctx.strokeStyle = flash ? '#ffffff' : '#6ee7b7';
            ctx.stroke();

            ctx.fillStyle = '#a7f3d0';
            ctx.beginPath();
            ctx.arc(0, 4, 3.6, 0, Math.PI * 2);
            ctx.fill();
            ctx.shadowBlur = 0;
          } else if (e.type === 'kamikaze') {
            ctx.save();
            ctx.rotate(state.time * 6.5);
            ctx.shadowColor = flash ? '#ffffff' : '#f472b6';
            ctx.shadowBlur = 15;
            ctx.beginPath();
            for (let k = 0; k < 8; k++) {
              const ang = (k * Math.PI) / 4;
              const rad = k % 2 === 0 ? e.w * 0.54 : e.w * 0.22;
              const px = Math.cos(ang) * rad;
              const py = Math.sin(ang) * rad;
              if (k === 0) ctx.moveTo(px, py);
              else ctx.lineTo(px, py);
            }
            ctx.closePath();
            ctx.fillStyle = flash ? '#fce7f3' : '#9d174d';
            ctx.fill();
            ctx.lineWidth = 1.8;
            ctx.strokeStyle = flash ? '#ffffff' : '#f9a8d4';
            ctx.stroke();

            ctx.strokeStyle = '#fbcfe8';
            ctx.lineWidth = 1.2;
            ctx.beginPath();
            ctx.arc(0, 0, e.w * 0.24, 0, Math.PI * 2);
            ctx.stroke();
            ctx.fillStyle = '#ffffff';
            ctx.beginPath();
            ctx.arc(0, 0, 3.2, 0, Math.PI * 2);
            ctx.fill();
            ctx.restore();
            ctx.shadowBlur = 0;
          } else if (e.type === 'disruptor') {
            drawEnemyThruster(0, -e.h * 0.42, '#818cf8', 10);
            ctx.shadowColor = flash ? '#ffffff' : '#818cf8';
            ctx.shadowBlur = 15;
            ctx.save();
            ctx.rotate(state.time * 2.2);
            ctx.strokeStyle = flash ? '#ffffff' : '#a5b4fc';
            ctx.lineWidth = 2;
            ctx.setLineDash([7, 5]);
            ctx.beginPath();
            ctx.arc(0, 0, e.w * 0.48, 0, Math.PI * 2);
            ctx.stroke();
            ctx.restore();

            ctx.beginPath();
            for (let k = 0; k < 6; k++) {
              const ang = (k * Math.PI) / 3;
              const px = Math.cos(ang) * e.w * 0.36;
              const py = Math.sin(ang) * e.w * 0.36;
              if (k === 0) ctx.moveTo(px, py);
              else ctx.lineTo(px, py);
            }
            ctx.closePath();
            ctx.fillStyle = flash ? '#e0e7ff' : '#312e81';
            ctx.fill();
            ctx.strokeStyle = flash ? '#ffffff' : '#818cf8';
            ctx.lineWidth = 1.8;
            ctx.stroke();
            ctx.fillStyle = '#c7d2fe';
            ctx.beginPath();
            ctx.arc(0, 0, 4.5, 0, Math.PI * 2);
            ctx.fill();
            ctx.shadowBlur = 0;
          } else if (e.type === 'splitter') {
            drawEnemyThruster(-10, -e.h * 0.35, '#2dd4bf', 9);
            drawEnemyThruster(10, -e.h * 0.35, '#2dd4bf', 9);
            ctx.shadowColor = flash ? '#ffffff' : '#2dd4bf';
            ctx.shadowBlur = 13;
            ctx.beginPath();
            ctx.moveTo(-e.w * 0.5, -e.h * 0.3);
            ctx.lineTo(-e.w * 0.2, -e.h * 0.45);
            ctx.lineTo(0, -e.h * 0.15);
            ctx.lineTo(e.w * 0.2, -e.h * 0.45);
            ctx.lineTo(e.w * 0.5, -e.h * 0.3);
            ctx.lineTo(e.w * 0.38, e.h * 0.45);
            ctx.lineTo(e.w * 0.12, e.h * 0.2);
            ctx.lineTo(-e.w * 0.12, e.h * 0.2);
            ctx.lineTo(-e.w * 0.38, e.h * 0.45);
            ctx.closePath();
            ctx.fillStyle = flash ? '#ccfbf1' : '#134e4a';
            ctx.fill();
            ctx.lineWidth = 1.8;
            ctx.strokeStyle = flash ? '#ffffff' : '#5eead4';
            ctx.stroke();
            ctx.shadowBlur = 0;
          } else if (e.type === 'mini') {
            ctx.shadowColor = '#2dd4bf';
            ctx.shadowBlur = 8;
            ctx.beginPath();
            ctx.moveTo(0, e.h * 0.5);
            ctx.lineTo(e.w * 0.45, -e.h * 0.4);
            ctx.lineTo(0, -e.h * 0.15);
            ctx.lineTo(-e.w * 0.45, -e.h * 0.4);
            ctx.closePath();
            ctx.fillStyle = '#0f766e';
            ctx.fill();
            ctx.strokeStyle = '#5eead4';
            ctx.lineWidth = 1.5;
            ctx.stroke();
            ctx.shadowBlur = 0;
          } else {
            // Sleek Crimson Interceptor (Grunt)
            drawEnemyThruster(-5, -e.h * 0.36, '#fb7185', 9);
            drawEnemyThruster(5, -e.h * 0.36, '#fb7185', 9);

            ctx.shadowColor = flash ? '#ffffff' : '#fb7185';
            ctx.shadowBlur = 12;
            const gg = ctx.createLinearGradient(0, -e.h / 2, 0, e.h / 2);
            gg.addColorStop(0, flash ? '#ffe4e6' : '#e11d48');
            gg.addColorStop(0.65, flash ? '#fecdd3' : '#881337');
            gg.addColorStop(1, '#1f2937');

            ctx.beginPath();
            ctx.moveTo(0, e.h * 0.56);
            ctx.lineTo(e.w * 0.18, e.h * 0.08);
            ctx.lineTo(e.w * 0.52, -e.h * 0.16);
            ctx.lineTo(e.w * 0.42, -e.h * 0.46);
            ctx.lineTo(e.w * 0.16, -e.h * 0.28);
            ctx.lineTo(0, -e.h * 0.44);
            ctx.lineTo(-e.w * 0.16, -e.h * 0.28);
            ctx.lineTo(-e.w * 0.42, -e.h * 0.46);
            ctx.lineTo(-e.w * 0.52, -e.h * 0.16);
            ctx.lineTo(-e.w * 0.18, e.h * 0.08);
            ctx.closePath();
            ctx.fillStyle = gg;
            ctx.fill();
            ctx.lineWidth = 1.7;
            ctx.strokeStyle = flash ? '#ffffff' : '#fda4af';
            ctx.stroke();

            ctx.fillStyle = '#fecdd3';
            ctx.beginPath();
            ctx.ellipse(0, 4, 2.8, 4.8, 0, 0, Math.PI * 2);
            ctx.fill();
            ctx.shadowBlur = 0;
          }

          if (e.type !== 'boss' && e.hp < e.maxHp) {
            const barW = Math.max(24, e.w * 0.72);
            const barColor = e.type === 'tank' ? '#c084fc' : e.type === 'sniper' ? '#34d399' : e.type === 'kamikaze' ? '#f472b6' : e.type === 'zig' ? '#fb923c' : '#fb7185';
            ctx.fillStyle = 'rgba(15, 23, 42, 0.85)';
            ctx.beginPath();
            ctx.roundRect(-barW / 2, -e.h / 2 - 10, barW, 4, 2);
            ctx.fill();
            ctx.fillStyle = barColor;
            ctx.beginPath();
            ctx.roundRect(-barW / 2, -e.h / 2 - 10, barW * Math.max(0, e.hp / e.maxHp), 4, 2);
            ctx.fill();
          }

          if (e.shield > 0) {
            ctx.save();
            ctx.strokeStyle = 'rgba(34, 211, 238, 0.8)';
            ctx.fillStyle = 'rgba(34, 211, 238, 0.10)';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.arc(0, 0, Math.max(e.w, e.h) * 0.58, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();
            ctx.restore();
          }

          if (e.elite) {
            ctx.strokeStyle = 'rgba(250, 204, 21, 0.75)';
            ctx.lineWidth = 1.6;
            ctx.setLineDash([4, 4]);
            ctx.beginPath();
            ctx.arc(0, 0, Math.max(e.w, e.h) * 0.62, 0, Math.PI * 2);
            ctx.stroke();
          }

          ctx.restore();
        }
      }

      function render() {
        ctx.save();
        if (state.shake > 0.2) {
          ctx.translate((Math.random() - 0.5) * state.shake, (Math.random() - 0.5) * state.shake);
        }

        // Deep space base gradient
        const bgGrad = ctx.createLinearGradient(0, 0, 0, height);
        bgGrad.addColorStop(0, '#040713');
        bgGrad.addColorStop(0.55, '#070b1e');
        bgGrad.addColorStop(1, '#0a0f29');
        ctx.fillStyle = bgGrad;
        ctx.fillRect(0, 0, width, height);

        // Cosmic nebulae
        for (const n of state.nebulae) {
          const ng = ctx.createRadialGradient(n.x, n.y, 0, n.x, n.y, n.r);
          ng.addColorStop(0, n.color);
          ng.addColorStop(1, 'rgba(5, 8, 20, 0)');
          ctx.fillStyle = ng;
          ctx.beginPath();
          ctx.arc(n.x, n.y, n.r, 0, Math.PI * 2);
          ctx.fill();
        }

        // Parallax stars with twinkle
        for (const s of state.stars) {
          const tw = 0.72 + 0.28 * Math.sin(s.twinkle);
          ctx.globalAlpha = s.alpha * tw;
          ctx.fillStyle = s.tint;
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.globalAlpha = 1;

        // Collectible 💎 Gems
        for (const gm of state.gems) {
          ctx.save();
          ctx.translate(gm.x, gm.y);
          ctx.shadowColor = '#fbbf24';
          ctx.shadowBlur = 10;
          ctx.fillStyle = '#38bdf8';
          ctx.strokeStyle = '#e0f2fe';
          ctx.lineWidth = 1.4;
          ctx.beginPath();
          ctx.moveTo(0, -7);
          ctx.lineTo(6, 0);
          ctx.lineTo(0, 7);
          ctx.lineTo(-6, 0);
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
          ctx.restore();
        }

        // Active companion PET
        if (state.mode !== 'start' && state.petId && state.pets[state.petId]) {
          const pet = PET_DEFS[state.petId];
          const ps = state.petState;
          ctx.save();
          ctx.translate(ps.x, ps.y);
          ctx.shadowColor = pet.color;
          ctx.shadowBlur = 12;
          ctx.fillStyle = pet.color;
          ctx.strokeStyle = '#ffffff';
          ctx.lineWidth = 1.2;
          ctx.beginPath();
          if (state.petId === 'fox') {
            ctx.moveTo(0, -9);
            ctx.lineTo(8, -13);
            ctx.lineTo(10, 4);
            ctx.lineTo(0, 10);
            ctx.lineTo(-10, 4);
            ctx.lineTo(-8, -13);
          } else if (state.petId === 'guardian') {
            for (let k = 0; k < 6; k++) {
              const a = (Math.PI / 3) * k + state.time * 2;
              const px = Math.cos(a) * 10;
              const py = Math.sin(a) * 10;
              if (k === 0) ctx.moveTo(px, py); else ctx.lineTo(px, py);
            }
          } else if (state.petId === 'dragon') {
            ctx.moveTo(0, -12);
            ctx.lineTo(12, 2);
            ctx.lineTo(5, 10);
            ctx.lineTo(0, 5);
            ctx.lineTo(-5, 10);
            ctx.lineTo(-12, 2);
          } else if (state.petId === 'nova') {
            for (let k = 0; k < 8; k++) {
              const a = (Math.PI / 4) * k - state.time * 3;
              const r = k % 2 === 0 ? 12 : 5;
              const px = Math.cos(a) * r;
              const py = Math.sin(a) * r;
              if (k === 0) ctx.moveTo(px, py); else ctx.lineTo(px, py);
            }
          } else {
            ctx.moveTo(0, -10);
            ctx.lineTo(9, 4);
            ctx.lineTo(0, 9);
            ctx.lineTo(-9, 4);
          }
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
          ctx.restore();
        }

        // Powerups with rotating halo
        for (const pw of state.powerups) {
          ctx.save();
          ctx.translate(pw.x, pw.y);
          const color = pw.kind === 'shield' ? '#22d3ee' : pw.kind === 'triple' ? '#c084fc' : '#fbbf24';
          ctx.shadowColor = color;
          ctx.shadowBlur = 16;

          ctx.save();
          ctx.rotate(state.time * 2.5);
          ctx.setLineDash([5, 4]);
          ctx.strokeStyle = color;
          ctx.lineWidth = 1.8;
          ctx.beginPath();
          ctx.arc(0, 0, pw.r + 4, 0, Math.PI * 2);
          ctx.stroke();
          ctx.restore();

          ctx.fillStyle = 'rgba(15, 23, 42, 0.92)';
          ctx.strokeStyle = color;
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.arc(0, 0, pw.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();

          ctx.fillStyle = color;
          ctx.font = 'bold 12px Inter, sans-serif';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillText(pw.kind === 'shield' ? 'S' : pw.kind === 'triple' ? '3X' : '⚡', 0, 1);
          ctx.restore();
        }

        // Player Energy Waves (光波)
        for (const pw of state.playerWaves) {
          ctx.save();
          ctx.translate(pw.x, pw.y);
          ctx.shadowColor = pw.color;
          ctx.shadowBlur = 22;
          ctx.strokeStyle = pw.color;
          ctx.lineWidth = 8;
          ctx.beginPath();
          ctx.moveTo(-pw.w * 0.5, 10);
          ctx.quadraticCurveTo(0, -18, pw.w * 0.5, 10);
          ctx.stroke();
          ctx.strokeStyle = '#ffffff';
          ctx.lineWidth = 3;
          ctx.beginPath();
          ctx.moveTo(-pw.w * 0.45, 8);
          ctx.quadraticCurveTo(0, -15, pw.w * 0.45, 8);
          ctx.stroke();
          ctx.restore();
        }

        // Player plasma bolts (color & width scale with weapon damage level)
        const dmgLv = state.upgrades.damage || 1;
        const shipColor = (SHIP_DEFS[state.shipId] || SHIP_DEFS.striker).primary;
        const boltColor = state.feverTimer > 0 ? '#fde047' : dmgLv >= 7 ? '#fb7185' : dmgLv >= 5 ? '#f59e0b' : dmgLv >= 3 ? '#c084fc' : shipColor;
        const boltW = dmgLv >= 4 ? 7 : dmgLv >= 2 ? 6 : 5;
        for (const b of state.bullets) {
          ctx.shadowColor = boltColor;
          ctx.shadowBlur = 12 + dmgLv * 2;
          ctx.fillStyle = boltColor;
          ctx.beginPath();
          ctx.roundRect(b.x - boltW / 2, b.y - 11, boltW, 17, boltW / 2);
          ctx.fill();
          ctx.fillStyle = '#ffffff';
          ctx.beginPath();
          ctx.roundRect(b.x - 1.2, b.y - 9, 2.4, 12, 1.2);
          ctx.fill();
        }
        ctx.shadowBlur = 0;

        // Enemy plasma orbs
        for (const eb of state.enemyBullets) {
          ctx.shadowColor = '#fb7185';
          ctx.shadowBlur = 10;
          ctx.fillStyle = '#fb7185';
          ctx.beginPath();
          ctx.arc(eb.x, eb.y, eb.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = '#ffe4e6';
          ctx.beginPath();
          ctx.arc(eb.x, eb.y, eb.r * 0.45, 0, Math.PI * 2);
          ctx.fill();
        }

        // High-damage Energy Waves (光波)
        for (const wv of state.enemyWaves) {
          ctx.save();
          ctx.translate(wv.x, wv.y);
          ctx.shadowColor = wv.color;
          ctx.shadowBlur = 18;
          ctx.strokeStyle = wv.color;
          ctx.lineWidth = 6;
          ctx.beginPath();
          ctx.moveTo(-wv.w * 0.5, -6);
          ctx.quadraticCurveTo(0, 14, wv.w * 0.5, -6);
          ctx.stroke();
          ctx.strokeStyle = '#ffffff';
          ctx.lineWidth = 2.2;
          ctx.beginPath();
          ctx.moveTo(-wv.w * 0.44, -4);
          ctx.quadraticCurveTo(0, 12, wv.w * 0.44, -4);
          ctx.stroke();
          ctx.restore();
        }

        // Blinking Plasma Bombs (炸彈)
        for (const bm of state.enemyBombs) {
          ctx.save();
          ctx.translate(bm.x, bm.y);
          const blink = Math.floor(bm.fuse * (bm.fuse < 0.7 ? 16 : 7)) % 2 === 0;
          ctx.shadowColor = blink ? '#ef4444' : '#f97316';
          ctx.shadowBlur = 14;
          ctx.fillStyle = blink ? '#dc2626' : '#450a0a';
          ctx.strokeStyle = '#fca5a5';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.arc(0, 0, bm.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
          ctx.fillStyle = '#fef2f2';
          ctx.font = 'bold 10px Inter, sans-serif';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillText('💣', 0, 1);
          ctx.restore();
        }
        ctx.shadowBlur = 0;

        if (state.freezeTimer > 0) {
          ctx.fillStyle = 'rgba(45, 212, 191, 0.08)';
          ctx.fillRect(0, 0, width, height);
        }

        if (state.mode === 'playing' && state.lives === 1) {
          ctx.save();
          ctx.strokeStyle = `rgba(244, 63, 94, ${0.22 + Math.abs(Math.sin(state.time * 6)) * 0.28})`;
          ctx.lineWidth = 10;
          ctx.strokeRect(5, 5, width - 10, height - 10);
          ctx.restore();
        }

        if (state.feverTimer > 0) {
          ctx.save();
          ctx.strokeStyle = `rgba(251, 191, 36, ${0.35 + Math.sin(state.time * 12) * 0.2})`;
          ctx.lineWidth = 6;
          ctx.strokeRect(3, 3, width - 6, height - 6);
          ctx.restore();
        }

        if (state.railBeamTimer > 0) {
          const alpha = Math.min(1, state.railBeamTimer / 0.45);
          ctx.save();
          ctx.globalAlpha = alpha;
          ctx.shadowColor = '#34d399';
          ctx.shadowBlur = 24;
          ctx.fillStyle = '#34d399';
          ctx.fillRect(state.railBeamX - 18, 0, 36, state.player.y);
          ctx.fillStyle = '#ffffff';
          ctx.fillRect(state.railBeamX - 6, 0, 12, state.player.y);
          ctx.restore();
        }

        // Dash / Phase Ghost Afterimages
        for (const af of state.afterimages) {
          ctx.save();
          ctx.translate(af.x, af.y);
          ctx.rotate(af.tilt);
          ctx.globalAlpha = Math.max(0, af.life / af.maxLife) * 0.45;
          ctx.fillStyle = af.color;
          ctx.beginPath();
          ctx.moveTo(0, -20);
          ctx.lineTo(18, 12);
          ctx.lineTo(0, 6);
          ctx.lineTo(-18, 12);
          ctx.closePath();
          ctx.fill();
          ctx.restore();
        }
        ctx.globalAlpha = 1;

        drawEnemies();
        if (state.mode !== 'start') drawPlayer();

        // Shockwaves
        for (const sw of state.shockwaves) {
          ctx.globalAlpha = Math.max(0, sw.life / sw.maxLife) * 0.85;
          ctx.strokeStyle = sw.color;
          ctx.lineWidth = 2.5;
          ctx.beginPath();
          ctx.arc(sw.x, sw.y, sw.r, 0, Math.PI * 2);
          ctx.stroke();
        }
        ctx.globalAlpha = 1;

        // Particles & spark streaks
        for (const pt of state.particles) {
          ctx.globalAlpha = Math.max(0, pt.life / pt.maxLife);
          if (pt.streak) {
            ctx.strokeStyle = pt.color;
            ctx.lineWidth = pt.r * 0.8;
            ctx.beginPath();
            ctx.moveTo(pt.x, pt.y);
            ctx.lineTo(pt.x - pt.vx * 0.035, pt.y - pt.vy * 0.035);
            ctx.stroke();
          } else {
            ctx.fillStyle = pt.color;
            ctx.beginPath();
            ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2);
            ctx.fill();
          }
        }
        ctx.globalAlpha = 1;

        // Floating score / powerup popups
        for (const pop of state.popups) {
          ctx.globalAlpha = Math.max(0, pop.life / pop.maxLife);
          ctx.fillStyle = pop.color;
          ctx.font = 'bold 13px Inter, sans-serif';
          ctx.textAlign = 'center';
          ctx.fillText(pop.text, pop.x, pop.y);
        }
        ctx.globalAlpha = 1;

        // Orbital laser strike beams
        if (state.orbitalBeamTimer > 0) {
          const alpha = Math.min(1, state.orbitalBeamTimer / 0.75);
          ctx.save();
          for (let b = 0; b < 5; b++) {
            const bx = width * (0.14 + b * 0.18);
            const bw = 28 * alpha;
            const grad = ctx.createLinearGradient(bx - bw, 0, bx + bw, 0);
            grad.addColorStop(0, 'rgba(251, 191, 36, 0)');
            grad.addColorStop(0.5, `rgba(254, 240, 138, ${0.85 * alpha})`);
            grad.addColorStop(1, 'rgba(251, 191, 36, 0)');
            ctx.fillStyle = grad;
            ctx.fillRect(bx - bw, 0, bw * 2, height);
          }
          ctx.restore();
        }

        // Wave banner
        if (state.mode === 'playing' && state.waveBannerTimer > 0 && state.wave % 5 === 0) {
          ctx.save();
          ctx.fillStyle = `rgba(239, 68, 68, ${0.10 + Math.abs(Math.sin(state.time * 10)) * 0.12})`;
          ctx.fillRect(0, 0, width, height);
          ctx.restore();
        }
        if (state.mode === 'playing' && state.waveBannerTimer > 0) {
          ctx.save();
          ctx.globalAlpha = Math.min(1, state.waveBannerTimer);
          ctx.shadowColor = state.wave % 5 === 0 ? '#f59e0b' : '#38bdf8';
          ctx.shadowBlur = 18;
          ctx.fillStyle = '#f8fafc';
          ctx.font = '800 28px Inter, sans-serif';
          ctx.textAlign = 'center';
          const bannerMsg = state.wave % 5 === 0
            ? `⚠️ 第 ${state.wave} 波 — 首領來襲！`
            : state.wave === 4
              ? '第 4 波 — 狙擊機登場！'
              : state.wave === 6
                ? '第 6 波 — 疾速星體來襲！'
                : state.wave >= 8
                  ? `第 ${state.wave} 波 — 菁英強化軍團`
                  : `第 ${state.wave} 波`;
          ctx.fillText(bannerMsg, width / 2, height * 0.38);
          ctx.restore();
        }

        ctx.restore();
      }

      function loop(now) {
        const dt = Math.min(0.05, (now - lastTime) / 1000 || 0.016);
        lastTime = now;
        update(dt);
        render();
        rafId = requestAnimationFrame(loop);
      }

      // Event Listeners
      window.addEventListener('resize', resizeCanvas);

      window.addEventListener('keydown', (e) => {
        if (e.code === 'Escape') {
          if (!upgradeOverlay.classList.contains('hidden')) {
            closeUpgradeShop();
            return;
          }
          if (!settingsOverlay.classList.contains('hidden')) {
            closeSettings();
            return;
          }
          if (!achieveOverlay.classList.contains('hidden')) {
            closeAchievements();
            return;
          }
          if (!codexOverlay.classList.contains('hidden')) {
            closeCodex();
            return;
          }
        }
        state.keys[e.code] = true;
        if (e.code === 'KeyP' || e.code === 'Escape') {
          if (state.mode === 'playing' || state.mode === 'paused') togglePause();
        }
        if ((e.code === 'KeyE' || e.code === 'ShiftLeft' || e.code === 'ShiftRight') && state.mode === 'playing') {
          activateShipSkill();
        }
        if (e.code === 'KeyQ' && state.mode === 'playing') {
          activateWaveSkill();
        }
        if (e.code === 'KeyC' && state.mode === 'playing') {
          activateDash();
        }
        if (e.code === 'KeyR' && state.mode === 'playing') {
          activateOrbitalStrike();
        }
        if (!perkOverlay.classList.contains('hidden')) {
          const idx = e.code === 'Digit1' ? 0 : e.code === 'Digit2' ? 1 : e.code === 'Digit3' ? 2 : -1;
          if (idx >= 0 && perkCardsEl.children[idx]) {
            perkCardsEl.children[idx].click();
            return;
          }
        }
        if ((e.code === 'KeyR' || e.code === 'Enter') && state.mode === 'gameover') {
          startGame();
          return;
        }
        if (e.code === 'Space' && state.mode === 'playing') {
          e.preventDefault();
        }
      });

      window.addEventListener('keyup', (e) => {
        state.keys[e.code] = false;
      });

      // Pointer drag on canvas
      canvas.addEventListener('pointerdown', (e) => {
        ensureAudio();
        if (state.mode !== 'playing') return;
        const rect = canvas.getBoundingClientRect();
        state.touch.dragging = true;
        state.touch.dragX = e.clientX - rect.left;
        state.touch.dragY = e.clientY - rect.top - 24;
      });

      canvas.addEventListener('pointermove', (e) => {
        if (!state.touch.dragging || state.mode !== 'playing') return;
        const rect = canvas.getBoundingClientRect();
        state.touch.dragX = e.clientX - rect.left;
        state.touch.dragY = e.clientY - rect.top - 24;
      });

      window.addEventListener('pointerup', () => {
        state.touch.dragging = false;
      });

      // Touch buttons
      function bindHold(el, key) {
        el.addEventListener('pointerdown', (e) => {
          e.preventDefault();
          ensureAudio();
          state.touch[key] = true;
        });
        const release = () => { state.touch[key] = false; };
        el.addEventListener('pointerup', release);
        el.addEventListener('pointercancel', release);
        el.addEventListener('pointerleave', release);
      }
      bindHold(touchLeft, 'left');
      bindHold(touchRight, 'right');
      bindHold(touchFire, 'fire');

      startBtn.addEventListener('click', startGame);
      skillBtn.addEventListener('click', activateShipSkill);
      waveSkillBtn.addEventListener('click', activateWaveSkill);
      dashBtn.addEventListener('click', activateDash);
      if (orbitalBtn) orbitalBtn.addEventListener('click', activateOrbitalStrike);
      if (reviveBtn) {
        reviveBtn.addEventListener('click', () => {
          const reviveCost = 50 * ((state.revivesUsed || 0) + 1);
          if (state.mode !== 'gameover' || state.credits < reviveCost) return;
          ensureAudio();
          state.credits -= reviveCost;
          state.revivesUsed = (state.revivesUsed || 0) + 1;
          saveHangar();
          state.mode = 'playing';
          state.lives = 2;
          state.player.shield = true;
          state.player.invuln = 2.6;
          state.enemyBullets = [];
          state.enemyWaves = [];
          state.enemyBombs = [];
          gameOverOverlay.classList.add('hidden');
          pauseBtn.disabled = false;
          pauseBtn.textContent = '⏸️';
          if (state.bossActive) bossHud.classList.remove('hidden');
          updateHud();
          updateSkillBtn();
          spawnShockwave(state.player.x, state.player.y, '#34d399', 180);
          spawnPopup(state.player.x, state.player.y - 40, '💎 緊急修復復活！', '#34d399');
          sfxPowerup();
          lastTime = performance.now();
        });
      }
      startUpgradeBtn.addEventListener('click', openUpgradeShop);
      upgradeBtn.addEventListener('click', openUpgradeShop);
      achieveBtn.addEventListener('click', openAchievements);
      codexBtn.addEventListener('click', openCodex);
      closeCodexBtn.addEventListener('click', closeCodex);
      doneCodexBtn.addEventListener('click', closeCodex);
      closeAchieveBtn.addEventListener('click', closeAchievements);
      doneAchieveBtn.addEventListener('click', closeAchievements);
      settingsBgmBtn.addEventListener('click', () => {
        ensureAudio();
        bgmEnabled = !bgmEnabled;
        saveSettings();
        syncSettingsUI();
      });
      pauseUpgradeBtn.addEventListener('click', openUpgradeShop);
      overUpgradeBtn.addEventListener('click', openUpgradeShop);
      if (gachaBtn) gachaBtn.addEventListener('click', openGacha);
      if (startGachaBtn) startGachaBtn.addEventListener('click', openGacha);
      if (closeGachaBtn) closeGachaBtn.addEventListener('click', closeGacha);
      if (doneGachaBtn) doneGachaBtn.addEventListener('click', closeGacha);
      if (pull1Btn) {
        pull1Btn.addEventListener('click', () => {
          if (state.credits < GACHA_SINGLE_COST) return;
          ensureAudio();
          state.credits -= GACHA_SINGLE_COST;
          const res = [rollSingleGacha(false)];
          sfxPowerup();
          saveHangar();
          updateHud();
          updateSkillBtn();
          renderGachaModal(res);
        });
      }
      if (pull10Btn) {
        pull10Btn.addEventListener('click', () => {
          if (state.credits < GACHA_TEN_COST) return;
          ensureAudio();
          state.credits -= GACHA_TEN_COST;
          const res = [];
          for (let i = 0; i < 10; i++) {
            res.push(rollSingleGacha(i === 9));
          }
          sfxPowerup();
          saveHangar();
          updateHud();
          updateSkillBtn();
          renderGachaModal(res);
        });
      }
      closeUpgradeBtn.addEventListener('click', closeUpgradeShop);
      doneUpgradeBtn.addEventListener('click', closeUpgradeShop);
      startSettingsBtn.addEventListener('click', openSettings);
      settingsBtn.addEventListener('click', openSettings);
      pauseSettingsBtn.addEventListener('click', openSettings);
      closeSettingsBtn.addEventListener('click', closeSettings);
      saveSettingsBtn.addEventListener('click', closeSettings);
      restartBtn.addEventListener('click', startGame);
      restartFromPauseBtn.addEventListener('click', startGame);
      menuFromPauseBtn.addEventListener('click', returnToMenu);
      menuFromOverBtn.addEventListener('click', returnToMenu);
      pauseBtn.addEventListener('click', togglePause);
      resumeBtn.addEventListener('click', togglePause);

      document.querySelectorAll('.diff-chip, .settings-diff-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.difficulty = btn.dataset.diff;
          saveSettings();
          syncSettingsUI();
          updateHud();
        });
      });

      volumeSlider.addEventListener('input', () => {
        ensureAudio();
        const val = parseInt(volumeSlider.value, 10) || 0;
        masterVolume = val / 100;
        isMuted = val === 0;
        saveSettings();
        syncSettingsUI();
      });

      speedSlider.addEventListener('input', () => {
        state.player.speed = parseInt(speedSlider.value, 10) || 390;
        saveSettings();
        syncSettingsUI();
      });

      settingsAutoFireBtn.addEventListener('click', () => {
        ensureAudio();
        state.autoFire = !state.autoFire;
        saveSettings();
        syncSettingsUI();
      });

      settingsTouchBtn.addEventListener('click', () => {
        const order = ['auto', 'show', 'hide'];
        state.touchMode = order[(order.indexOf(state.touchMode) + 1) % order.length];
        saveSettings();
        syncSettingsUI();
      });

      resetScoreBtn.addEventListener('click', () => {
        if (!resetConfirmPending) {
          resetConfirmPending = true;
          resetScoreBtn.textContent = '確定重設？';
          return;
        }
        state.highScore = 0;
        saveHighScore(0);
        resetConfirmPending = false;
        resetScoreBtn.textContent = '已重設';
        updateHud();
      });

      muteBtn.addEventListener('click', () => {
        ensureAudio();
        isMuted = !isMuted;
        if (!isMuted && masterVolume === 0) masterVolume = 0.8;
        saveSettings();
        syncSettingsUI();
      });

      autoFireBtn.addEventListener('click', () => {
        ensureAudio();
        state.autoFire = !state.autoFire;
        saveSettings();
        syncSettingsUI();
      });

      window.onload = () => {
        loadSettings();
        loadHangar();
        loadCareer();
        syncSettingsUI();
        updateHud();
        resizeCanvas();
        lastTime = performance.now();
        if (rafId) cancelAnimationFrame(rafId);
        rafId = requestAnimationFrame(loop);
      };
    })();
  </script>
</body>
</html>
