[sepahan-bors-dashboard.html](https://github.com/user-attachments/files/37007847/sepahan-bors-dashboard.html)
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>داشبورد پایش و سیگنال بورس</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    * { font-family: 'Vazirmatn', system-ui, -apple-system, sans-serif; }
    body { background-color: #0b1120; color: #e2e8f0; }
    .card { background-color: #111827; border: 1px solid #1f2937; }
    .toast-enter { animation: slideIn 0.25s ease-out; }
    @keyframes slideIn {
      from { transform: translateY(-10px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #0f172a; }
    ::-webkit-scrollbar-thumb { background: #334155; border-radius: 9999px; }
  </style>
</head>
<body class="min-h-screen antialiased selection:bg-sky-500/30">

  <!-- Toast Container -->
  <div id="toastContainer" class="fixed top-4 left-4 z-50 flex flex-col gap-2 w-80 max-w-[calc(100vw-2rem)]"></div>

  <!-- Login Screen -->
  <div id="loginScreen" class="min-h-screen flex items-center justify-center p-4">
    <div class="card w-full max-w-md rounded-2xl p-8 shadow-2xl">
      <div class="text-center mb-8">
        <div class="inline-flex items-center justify-center w-14 h-14 rounded-2xl bg-slate-800 border border-slate-700 text-sky-400 mb-4">
          <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 13.125C3 12.504 3.504 12 4.125 12h2.25c.621 0 1.125.504 1.125 1.125v6.75C7.5 20.496 6.996 21 6.375 21h-2.25A1.125 1.125 0 013 19.875v-6.75zM9.75 8.625c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125v11.25c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V8.625zM16.5 4.125c0-.621.504-1.125 1.125-1.125h2.25C20.496 3 21 3.504 21 4.125v15.75c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V4.125z" />
          </svg>
        </div>
        <h1 class="text-xl font-bold text-slate-100">داشبورد پایش و سیگنال بورس</h1>
        <p class="text-xs text-slate-400 mt-1.5">نسخه مستقل و اصلاح‌شده (حالت شبیه‌سازی)</p>
      </div>

      <form id="loginForm" class="space-y-4">
        <div>
          <label class="block text-xs font-medium text-slate-300 mb-1.5">نام کاربری</label>
          <input id="loginUser" type="text" value="admin" required
            class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3.5 py-2.5 text-sm text-slate-100 focus:outline-none focus:border-sky-500 transition" />
        </div>
        <div>
          <label class="block text-xs font-medium text-slate-300 mb-1.5">رمز عبور</label>
          <input id="loginPass" type="password" placeholder="Sepahan@1405" required
            class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3.5 py-2.5 text-sm text-slate-100 focus:outline-none focus:border-sky-500 transition" />
        </div>
        <div id="loginError" class="hidden text-xs text-rose-400 bg-rose-500/10 border border-rose-500/20 rounded-lg px-3 py-2">
          نام کاربری یا رمز عبور نادرست است.
        </div>
        <button type="submit"
          class="w-full rounded-xl bg-sky-600 hover:bg-sky-500 text-white font-semibold py-2.5 text-sm transition cursor-pointer">
          ورود به داشبورد
        </button>
      </form>
      <p class="text-[11px] text-slate-500 text-center mt-5">
        اطلاعات پیش‌فرض: <span class="text-slate-300 font-mono">admin</span> / <span class="text-slate-300 font-mono">Sepahan@1405</span>
      </p>
    </div>
  </div>

  <!-- Main App -->
  <div id="appScreen" class="hidden min-h-screen flex flex-col">
    <!-- Header -->
    <header class="border-b border-slate-800/80 bg-slate-900/70 backdrop-blur sticky top-0 z-30">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-slate-800 border border-slate-700 flex items-center justify-center text-sky-400">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
            </svg>
          </div>
          <div>
            <h1 class="text-sm sm:text-base font-bold text-slate-100 leading-tight">داشبورد پایش و سیگنال بورس</h1>
            <p class="text-[11px] text-slate-400">پایش لحظه‌ای شبیه‌سازی‌شده • ذخیره‌سازی محلی</p>
          </div>
        </div>

        <div class="flex items-center gap-2 flex-wrap justify-end">
          <button id="btnToggleMonitor"
            class="px-3.5 py-2 rounded-xl text-xs font-semibold bg-emerald-600 hover:bg-emerald-500 text-white transition cursor-pointer">
            شروع پایش
          </button>
          <button id="btnSimulateJump"
            class="px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 transition cursor-pointer">
            شبیه‌سازی یک جهش/الگو
          </button>
          <button id="btnNotif"
            class="px-3 py-2 rounded-xl text-xs font-medium bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-300 transition cursor-pointer">
            <span id="notifBtnLabel">فعال‌سازی نوتیفیکیشن</span>
          </button>
          <button id="btnLogout"
            class="px-3 py-2 rounded-xl text-xs font-medium text-rose-300 hover:bg-rose-500/10 border border-transparent hover:border-rose-500/20 transition cursor-pointer">
            خروج
          </button>
        </div>
      </div>
    </header>

    <main class="max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 space-y-6 flex-1">
      <!-- Stats Row -->
      <section class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="card rounded-2xl p-4">
          <div class="text-xs text-slate-400 mb-1">وضعیت پایش</div>
          <div class="flex items-center gap-2">
            <span id="monitorDot" class="w-2.5 h-2.5 rounded-full bg-slate-500"></span>
            <span id="statMonitorStatus" class="text-sm font-bold text-slate-200">متوقف</span>
          </div>
        </div>
        <div class="card rounded-2xl p-4">
          <div class="text-xs text-slate-400 mb-1">سیگنال‌های صادرشده امروز</div>
          <div class="text-lg font-bold text-sky-400">
            <span id="statTodaySignals">0</span>
            <span class="text-xs font-normal text-slate-500">/ <span id="statMaxSignals">5</span></span>
          </div>
        </div>
        <div class="card rounded-2xl p-4">
          <div class="text-xs text-slate-400 mb-1">تعداد نمادهای دیده‌بان</div>
          <div id="statWatchlistCount" class="text-lg font-bold text-slate-100">0</div>
        </div>
        <div class="card rounded-2xl p-4">
          <div class="text-xs text-slate-400 mb-1">وضعیت نوتیفیکیشن مرورگر</div>
          <div id="statNotifStatus" class="text-sm font-bold text-amber-400">در انتظار مجوز</div>
        </div>
      </section>

      <!-- Watchlist & Chart Grid -->
      <section class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- Watchlist -->
        <div class="lg:col-span-5 card rounded-2xl p-5 flex flex-col">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-sm font-bold text-slate-100">دیده‌بان نمادها</h2>
            <form id="addSymbolForm" class="flex items-center gap-1.5">
              <input id="newSymbolInput" type="text" placeholder="نام نماد (مثلاً فخوز)"
                class="w-36 rounded-lg bg-slate-900 border border-slate-700 px-2.5 py-1.5 text-xs text-slate-100 focus:outline-none focus:border-sky-500" />
              <button type="submit"
                class="px-2.5 py-1.5 rounded-lg bg-sky-600 hover:bg-sky-500 text-xs font-semibold text-white transition cursor-pointer">
                افزودن
              </button>
            </form>
          </div>

          <div class="overflow-x-auto flex-1">
            <table class="w-full text-right text-xs">
              <thead class="text-slate-400 border-b border-slate-800">
                <tr>
                  <th class="pb-2.5 font-medium">نماد</th>
                  <th class="pb-2.5 font-medium">آخرین قیمت</th>
                  <th class="pb-2.5 font-medium">تغییر</th>
                  <th class="pb-2.5 font-medium">حجم</th>
                  <th class="pb-2.5 font-medium text-left">وضعیت</th>
                </tr>
              </thead>
              <tbody id="watchlistBody" class="divide-y divide-slate-800/70"></tbody>
            </table>
          </div>
        </div>

        <!-- Selected Symbol Details & Chart -->
        <div class="lg:col-span-7 flex flex-col gap-6">
          <div class="card rounded-2xl p-5">
            <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
              <div>
                <h2 class="text-base font-bold text-slate-100" id="detailSymbol">—</h2>
                <p class="text-xs text-slate-400 mt-0.5" id="detailMeta">برای مشاهده جزئیات، روی یک نماد کلیک کنید.</p>
              </div>
              <div class="text-left">
                <div class="text-xl font-bold text-slate-100" id="detailPrice">0</div>
                <div class="text-xs font-semibold" id="detailChange">0.00%</div>
              </div>
            </div>
            <div class="h-44 w-full bg-slate-900/70 border border-slate-800 rounded-xl p-3 flex items-center justify-center">
              <svg id="sparklineSvg" viewBox="0 0 600 160" class="w-full h-full overflow-visible"></svg>
            </div>
          </div>

          <!-- Settings -->
          <div class="card rounded-2xl p-5">
            <h2 class="text-sm font-bold text-slate-100 mb-3">تنظیمات الگوریتم سیگنال‌دهی</h2>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
              <div>
                <label class="block text-[11px] text-slate-400 mb-1">حداقل جهش خرید (%)</label>
                <input id="setBuyJump" type="number" step="0.1" min="0.5" max="10"
                  class="w-full rounded-lg bg-slate-900 border border-slate-700 px-2.5 py-1.5 text-xs text-slate-100" />
              </div>
              <div>
                <label class="block text-[11px] text-slate-400 mb-1">نسبت حجم به میانگین (x)</label>
                <input id="setVolRatio" type="number" step="0.1" min="0.5" max="10"
                  class="w-full rounded-lg bg-slate-900 border border-slate-700 px-2.5 py-1.5 text-xs text-slate-100" />
              </div>
              <div>
                <label class="block text-[11px] text-slate-400 mb-1">حد ضرر فروش (%)</label>
                <input id="setStopLoss" type="number" step="0.1" min="0.5" max="10"
                  class="w-full rounded-lg bg-slate-900 border border-slate-700 px-2.5 py-1.5 text-xs text-slate-100" />
              </div>
              <div>
                <label class="block text-[11px] text-slate-400 mb-1">سقف سیگنال روزانه</label>
                <input id="setMaxSignals" type="number" step="1" min="1" max="50"
                  class="w-full rounded-lg bg-slate-900 border border-slate-700 px-2.5 py-1.5 text-xs text-slate-100" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Signal Log Table -->
      <section class="card rounded-2xl p-5">
        <div class="flex items-center justify-between mb-4">
          <h2 class="text-sm font-bold text-slate-100">دفترچه سیگنال‌ها</h2>
          <button id="btnClearSignals"
            class="px-3 py-1.5 rounded-lg text-xs text-slate-300 hover:text-rose-300 bg-slate-800 hover:bg-rose-500/10 border border-slate-700 transition cursor-pointer">
            پاک‌سازی تاریخچه
          </button>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-right text-xs">
            <thead class="text-slate-400 border-b border-slate-800">
              <tr>
                <th class="pb-2.5 font-medium">زمان</th>
                <th class="pb-2.5 font-medium">نماد</th>
                <th class="pb-2.5 font-medium">نوع</th>
                <th class="pb-2.5 font-medium">قیمت (ریال)</th>
                <th class="pb-2.5 font-medium">دلیل صدور</th>
                <th class="pb-2.5 font-medium">حالت</th>
              </tr>
            </thead>
            <tbody id="signalsBody" class="divide-y divide-slate-800/70"></tbody>
          </table>
        </div>
      </section>
    </main>
  </div>

  <script>
    const STORAGE_KEYS = {
      watchlist: 'sepahan_bors_watchlist_v1',
      settings: 'sepahan_bors_settings_v1',
      signals: 'sepahan_bors_signals_v1',
      selected: 'sepahan_bors_selected_v1',
    };

    const DEFAULT_WATCHLIST = [
      { id: 'sym_foolad', symbol: 'فولاد', closePrice: 4850, lastPrice: 4890, volume: 18500000, avgVolume20: 14000000, lastSignal: null, history: [4780, 4800, 4820, 4810, 4850, 4870, 4890] },
      { id: 'sym_femeli', symbol: 'فملی', closePrice: 6320, lastPrice: 6350, volume: 12400000, avgVolume20: 10500000, lastSignal: null, history: [6250, 6280, 6270, 6300, 6320, 6340, 6350] },
      { id: 'sym_zob', symbol: 'ذوب', closePrice: 920, lastPrice: 930, volume: 42000000, avgVolume20: 32000000, lastSignal: null, history: [905, 910, 915, 910, 920, 925, 930] },
      { id: 'sym_shabandar', symbol: 'شبندر', closePrice: 11200, lastPrice: 11140, volume: 5800000, avgVolume20: 6100000, lastSignal: null, history: [11320, 11280, 11250, 11210, 11200, 11180, 11140] },
      { id: 'sym_khodro', symbol: 'خودرو', closePrice: 2450, lastPrice: 2470, volume: 65000000, avgVolume20: 52000000, lastSignal: null, history: [2410, 2420, 2430, 2440, 2450, 2460, 2470] },
    ];

    const DEFAULT_SETTINGS = {
      buyJumpPct: 2.5,
      volRatio: 1.8,
      stopLossPct: 2.0,
      maxSignalsPerDay: 5,
    };

    let isLoggedIn = false;
    let isMonitoring = false;
    let monitorTimer = null;
    let watchlist = [];
    let settings = { ...DEFAULT_SETTINGS };
    let signals = [];
    let selectedSymbolId = null;

    function getTodayKey() {
      const d = new Date();
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
    }

    function loadState() {
      try {
        const w = localStorage.getItem(STORAGE_KEYS.watchlist);
        const s = localStorage.getItem(STORAGE_KEYS.settings);
        const sig = localStorage.getItem(STORAGE_KEYS.signals);
        const sel = localStorage.getItem(STORAGE_KEYS.selected);

        watchlist = w ? JSON.parse(w) : structuredClone(DEFAULT_WATCHLIST);
        settings = s ? { ...DEFAULT_SETTINGS, ...JSON.parse(s) } : { ...DEFAULT_SETTINGS };
        signals = sig ? JSON.parse(sig) : [];
        selectedSymbolId = sel && watchlist.some((x) => x.id === sel) ? sel : (watchlist[0]?.id || null);
      } catch (err) {
        watchlist = structuredClone(DEFAULT_WATCHLIST);
        settings = { ...DEFAULT_SETTINGS };
        signals = [];
        selectedSymbolId = watchlist[0]?.id || null;
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEYS.watchlist, JSON.stringify(watchlist));
        localStorage.setItem(STORAGE_KEYS.settings, JSON.stringify(settings));
        localStorage.setItem(STORAGE_KEYS.signals, JSON.stringify(signals));
        if (selectedSymbolId) {
          localStorage.setItem(STORAGE_KEYS.selected, selectedSymbolId);
        }
      } catch (err) {
        console.error('Save error:', err);
      }
    }

    function showToast(title, message = '', type = 'info') {
      const container = document.getElementById('toastContainer');
      if (!container) return;
      const colorMap = {
        buy: 'border-emerald-500/40 bg-emerald-950/90 text-emerald-200',
        sell: 'border-rose-500/40 bg-rose-950/90 text-rose-200',
        warn: 'border-amber-500/40 bg-amber-950/90 text-amber-200',
        info: 'border-sky-500/40 bg-sky-950/90 text-sky-200',
      };
      const el = document.createElement('div');
      el.className = `toast-enter rounded-xl border px-3.5 py-2.5 text-xs shadow-xl ${colorMap[type] || colorMap.info}`;
      el.innerHTML = `<div class="font-bold">${title}</div>${message ? `<div class="text-[11px] opacity-90 mt-0.5">${message}</div>` : ''}`;
      container.appendChild(el);
      setTimeout(() => el.remove(), 3500);
    }

    function updateNotifStatusUI() {
      const el = document.getElementById('statNotifStatus');
      const lbl = document.getElementById('notifBtnLabel');
      if (!('Notification' in window)) {
        if (el) { el.textContent = 'پشتیبانی نمی‌شود'; el.className = 'text-sm font-bold text-slate-400'; }
        return;
      }
      const perm = Notification.permission;
      if (el) {
        el.textContent = perm === 'granted' ? 'فعال' : perm === 'denied' ? 'مسدود' : 'در انتظار مجوز';
        el.className = `text-sm font-bold ${perm === 'granted' ? 'text-emerald-400' : perm === 'denied' ? 'text-rose-400' : 'text-amber-400'}`;
      }
      if (lbl) lbl.textContent = perm === 'granted' ? 'نوتیفیکیشن فعال است' : 'فعال‌سازی نوتیفیکیشن';
    }

    async function requestNotificationPermission() {
      if (!('Notification' in window)) {
        showToast('عدم پشتیبانی', 'مرورگر شما از نوتیفیکیشن پشتیبانی نمی‌کند.', 'warn');
        return;
      }
      try {
        await Notification.requestPermission();
      } finally {
        updateNotifStatusUI();
      }
    }

    function dispatchSignal(item, side, reason) {
      if (!isLoggedIn || !item) return;
      const todayKey = getTodayKey();
      const todayCount = signals.filter((s) => s.dateKey === todayKey).length;
      if (todayCount >= Number(settings.maxSignalsPerDay || 5)) {
        showToast('سقف سیگنال روزانه', 'تعداد سیگنال‌های امروز به حداکثر مجاز رسیده است.', 'warn');
        return;
      }

      const now = new Date();
      const entry = {
        id: `sig_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
        dateKey: todayKey,
        time: now.toLocaleTimeString('fa-IR', { hour: '2-digit', minute: '2-digit', second: '2-digit' }),
        symbol: item.symbol,
        side,
        price: item.lastPrice,
        reason,
        mode: 'PAPER',
      };

      signals.unshift(entry);
      item.lastSignal = side;
      showToast(side === 'BUY' ? `سیگنال خرید ${item.symbol}` : `هشدار فروش ${item.symbol}`, reason, side === 'BUY' ? 'buy' : 'sell');

      if ('Notification' in window && Notification.permission === 'granted') {
        new Notification(`${side} ${item.symbol}`, { body: reason });
      }
    }

    function simulatePatternJump() {
      if (!watchlist.length) return;
      const target = watchlist.find((x) => x.id === selectedSymbolId) || watchlist[0];
      const jumpPct = Math.max(Number(settings.buyJumpPct || 2.5) + 0.8, 3.2);
      target.lastPrice = Math.round(target.closePrice * (1 + jumpPct / 100));
      target.volume = Math.round(target.avgVolume20 * (Number(settings.volRatio || 1.8) + 0.5));
      target.history = [...(target.history || []), target.lastPrice].slice(-30);
      selectedSymbolId = target.id;
      dispatchSignal(target, 'BUY', `تست شبیه‌سازی جهش +${jumpPct.toFixed(1)}% با تایید حجم`);
      saveState();
      renderAll();
    }

    function simulateMarketTick() {
      if (!watchlist.length) return;
      watchlist.forEach((item) => {
        const deltaPct = (Math.random() - 0.48) * 1.4;
        item.lastPrice = Math.max(100, Math.round((item.lastPrice * (1 + deltaPct / 100)) / 10) * 10);
        item.volume = Math.max(0, Math.round(item.volume * (0.85 + Math.random() * 0.35)));
        item.history = [...(item.history || []), item.lastPrice].slice(-30);

        const changeFromClose = ((item.lastPrice - item.closePrice) / Math.max(item.closePrice, 1)) * 100;
        const volRatio = item.volume / Math.max(item.avgVolume20, 1);

        if (changeFromClose >= Number(settings.buyJumpPct) && volRatio >= Number(settings.volRatio) && item.lastSignal !== 'BUY') {
          dispatchSignal(item, 'BUY', `جهش ${changeFromClose.toFixed(2)}% با نسبت حجم ${volRatio.toFixed(1)}x`);
        } else if (changeFromClose <= -Number(settings.stopLossPct) && item.lastSignal !== 'SELL') {
          dispatchSignal(item, 'SELL', `افت ${changeFromClose.toFixed(2)}% (حد ضرر)`);
        }
      });
      saveState();
      renderAll();
    }

    function toggleMonitoring() {
      isMonitoring = !isMonitoring;
      const btn = document.getElementById('btnToggleMonitor');
      const statusEl = document.getElementById('statMonitorStatus');
      const dot = document.getElementById('monitorDot');

      if (isMonitoring) {
        btn.textContent = 'توقف پایش';
        btn.className = 'px-3.5 py-2 rounded-xl text-xs font-semibold bg-rose-600 hover:bg-rose-500 text-white transition cursor-pointer';
        statusEl.textContent = 'در حال پایش';
        dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse';
        monitorTimer = setInterval(simulateMarketTick, 3000);
        showToast('پایش فعال شد', 'تیک‌های شبیه‌سازی‌شده هر ۳ ثانیه بررسی می‌شوند.', 'info');
      } else {
        btn.textContent = 'شروع پایش';
        btn.className = 'px-3.5 py-2 rounded-xl text-xs font-semibold bg-emerald-600 hover:bg-emerald-500 text-white transition cursor-pointer';
        statusEl.textContent = 'متوقف';
        dot.className = 'w-2.5 h-2.5 rounded-full bg-slate-500';
        clearInterval(monitorTimer);
        monitorTimer = null;
      }
    }

    function renderSparkline(item) {
      const svg = document.getElementById('sparklineSvg');
      if (!svg || !item || !item.history?.length) {
        if (svg) svg.innerHTML = '';
        return;
      }
      const data = item.history;
      const min = Math.min(...data);
      const max = Math.max(...data);
      const range = Math.max(max - min, 1);
      const w = 600, h = 140, padY = 10;

      const points = data.map((val, i) => {
        const x = data.length === 1 ? w / 2 : (i / (data.length - 1)) * w;
        const y = h - ((val - min) / range) * (h - padY * 2) - padY;
        return `${x.toFixed(1)},${y.toFixed(1)}`;
      }).join(' ');

      const isUp = item.lastPrice >= item.closePrice;
      const stroke = isUp ? '#10b981' : '#f43f5e';
      const fill = isUp ? 'rgba(16,185,129,0.12)' : 'rgba(244,63,94,0.12)';
      const areaPoints = `0,${h} ${points} ${w},${h}`;

      svg.innerHTML = `
        <polygon points="${areaPoints}" fill="${fill}"></polygon>
        <polyline points="${points}" fill="none" stroke="${stroke}" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"></polyline>
      `;
    }

    function renderAll() {
      // Stats
      const todayKey = getTodayKey();
      const todayCount = signals.filter((s) => s.dateKey === todayKey).length;
      document.getElementById('statTodaySignals').textContent = todayCount;
      document.getElementById('statMaxSignals').textContent = settings.maxSignalsPerDay;
      document.getElementById('statWatchlistCount').textContent = watchlist.length;

      // Settings inputs
      document.getElementById('setBuyJump').value = settings.buyJumpPct;
      document.getElementById('setVolRatio').value = settings.volRatio;
      document.getElementById('setStopLoss').value = settings.stopLossPct;
      document.getElementById('setMaxSignals').value = settings.maxSignalsPerDay;

      // Watchlist table
      const wBody = document.getElementById('watchlistBody');
      wBody.innerHTML = watchlist.map((item) => {
        const pct = ((item.lastPrice - item.closePrice) / Math.max(item.closePrice, 1)) * 100;
        const isSelected = item.id === selectedSymbolId;
        const pctColor = pct >= 0 ? 'text-emerald-400' : 'text-rose-400';
        const badge = item.lastSignal === 'BUY'
          ? '<span class="px-2 py-0.5 rounded-md bg-emerald-500/15 text-emerald-300 text-[10px] font-bold">BUY</span>'
          : item.lastSignal === 'SELL'
            ? '<span class="px-2 py-0.5 rounded-md bg-rose-500/15 text-rose-300 text-[10px] font-bold">SELL</span>'
            : '<span class="text-slate-500 text-[10px]">عادی</span>';

        return `
          <tr data-id="${item.id}" class="cursor-pointer transition ${isSelected ? 'bg-sky-500/10' : 'hover:bg-slate-800/50'}">
            <td class="py-2.5 font-bold text-slate-100">${item.symbol}</td>
            <td class="py-2.5 font-mono text-slate-200">${item.lastPrice.toLocaleString('fa-IR')}</td>
            <td class="py-2.5 font-mono ${pctColor}" dir="ltr">${pct >= 0 ? '+' : ''}${pct.toFixed(2)}%</td>
            <td class="py-2.5 text-slate-400">${(item.volume / 1e6).toFixed(1)}M</td>
            <td class="py-2.5 text-left">${badge}</td>
          </tr>
        `;
      }).join('');

      wBody.querySelectorAll('tr').forEach((tr) => {
        tr.addEventListener('click', () => {
          selectedSymbolId = tr.dataset.id;
          saveState();
          renderAll();
        });
      });

      // Selected detail
      const selected = watchlist.find((x) => x.id === selectedSymbolId) || watchlist[0];
      if (selected) {
        const pct = ((selected.lastPrice - selected.closePrice) / Math.max(selected.closePrice, 1)) * 100;
        const volRatio = selected.volume / Math.max(selected.avgVolume20, 1);
        document.getElementById('detailSymbol').textContent = selected.symbol;
        document.getElementById('detailMeta').textContent = `پایانی دیروز: ${selected.closePrice.toLocaleString('fa-IR')} • نسبت حجم: ${volRatio.toFixed(2)}x`;
        document.getElementById('detailPrice').textContent = `${selected.lastPrice.toLocaleString('fa-IR')} ریال`;
        const chEl = document.getElementById('detailChange');
        chEl.textContent = `${pct >= 0 ? '+' : ''}${pct.toFixed(2)}%`;
        chEl.className = `text-xs font-semibold font-mono ${pct >= 0 ? 'text-emerald-400' : 'text-rose-400'}`;
        renderSparkline(selected);
      }

      // Signals table
      const sBody = document.getElementById('signalsBody');
      if (!signals.length) {
        sBody.innerHTML = '<tr><td colspan="6" class="py-6 text-center text-slate-500">هنوز سیگنالی ثبت نشده است.</td></tr>';
      } else {
        sBody.innerHTML = signals.map((s) => `
          <tr class="hover:bg-slate-800/40">
            <td class="py-2.5 text-slate-400 font-mono">${s.time}</td>
            <td class="py-2.5 font-bold text-slate-100">${s.symbol}</td>
            <td class="py-2.5">
              <span class="px-2 py-0.5 rounded-md text-[10px] font-bold ${s.side === 'BUY' ? 'bg-emerald-500/15 text-emerald-300' : 'bg-rose-500/15 text-rose-300'}">${s.side}</span>
            </td>
            <td class="py-2.5 font-mono text-slate-200">${Number(s.price).toLocaleString('fa-IR')}</td>
            <td class="py-2.5 text-slate-300">${s.reason}</td>
            <td class="py-2.5 text-slate-500 text-[10px] font-mono">${s.mode}</td>
          </tr>
        `).join('');
      }
    }

    // Bind Events
    document.getElementById('loginForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const u = document.getElementById('loginUser').value.trim();
      const p = document.getElementById('loginPass').value;
      const errEl = document.getElementById('loginError');
      if (u === 'admin' && p === 'Sepahan@1405') {
        isLoggedIn = true;
        errEl.classList.add('hidden');
        document.getElementById('loginScreen').classList.add('hidden');
        document.getElementById('appScreen').classList.remove('hidden');
        loadState();
        updateNotifStatusUI();
        renderAll();
      } else {
        errEl.classList.remove('hidden');
      }
    });

    document.getElementById('btnLogout').addEventListener('click', () => {
      if (isMonitoring) toggleMonitoring();
      isLoggedIn = false;
      document.getElementById('appScreen').classList.add('hidden');
      document.getElementById('loginScreen').classList.remove('hidden');
      document.getElementById('loginPass').value = '';
    });

    document.getElementById('btnToggleMonitor').addEventListener('click', toggleMonitoring);
    document.getElementById('btnSimulateJump').addEventListener('click', simulatePatternJump);
    document.getElementById('btnNotif').addEventListener('click', requestNotificationPermission);

    document.getElementById('btnClearSignals').addEventListener('click', () => {
      signals = [];
      watchlist.forEach((w) => { w.lastSignal = null; });
      saveState();
      renderAll();
      showToast('پاک‌سازی انجام شد', 'دفترچه سیگنال‌ها خالی شد.', 'info');
    });

    document.getElementById('addSymbolForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const input = document.getElementById('newSymbolInput');
      const name = input.value.trim();
      if (!name) return;
      if (watchlist.some((x) => x.symbol === name)) {
        showToast('نماد تکراری', 'این نماد در دیده‌بان وجود دارد.', 'warn');
        return;
      }
      const base = 1000 + Math.floor(Math.random() * 9000);
      const newItem = {
        id: `sym_${Date.now()}`,
        symbol: name,
        closePrice: base,
        lastPrice: base,
        volume: 8000000,
        avgVolume20: 7500000,
        lastSignal: null,
        history: [base, base],
      };
      watchlist.push(newItem);
      selectedSymbolId = newItem.id;
      input.value = '';
      saveState();
      renderAll();
      showToast('نماد اضافه شد', `${name} به دیده‌بان افزوده شد.`, 'info');
    });

    ['setBuyJump', 'setVolRatio', 'setStopLoss', 'setMaxSignals'].forEach((id) => {
      document.getElementById(id).addEventListener('change', () => {
        settings.buyJumpPct = Number(document.getElementById('setBuyJump').value) || DEFAULT_SETTINGS.buyJumpPct;
        settings.volRatio = Number(document.getElementById('setVolRatio').value) || DEFAULT_SETTINGS.volRatio;
        settings.stopLossPct = Number(document.getElementById('setStopLoss').value) || DEFAULT_SETTINGS.stopLossPct;
        settings.maxSignalsPerDay = Number(document.getElementById('setMaxSignals').value) || DEFAULT_SETTINGS.maxSignalsPerDay;
        saveState();
        renderAll();
      });
    });
  </script>
</body>
</html>
