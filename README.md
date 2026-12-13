# -```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="author" content="عبدالرحمن محمد رواس (d7v0)" />
  <title>رَصِد | Rasid — رصد الملاءة والميزانية</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    /* Theme tokens: default emerald system, dark emerald-black, and crisp light */
    :root {
      --bg-app: #062c22;
      --bg-nav: #093b2e;
      --bg-card: #0d4d3c;
      --bg-sub: #12614c;
      --bg-input: #073227;
      --border-line: rgba(52, 211, 153, 0.25);
      --text-main: #f0fdf4;
      --text-sub: #a7f3d0;
      --text-dim: #6ee7b7;
      --card-hero: linear-gradient(135deg, #0f6850 0%, #05281f 65%, #0b4f3d 100%);
    }

    [data-theme="dark"] {
      --bg-app: #040706;
      --bg-nav: #09100e;
      --bg-card: #0e1815;
      --bg-sub: #15241f;
      --bg-input: #080d0b;
      --border-line: rgba(16, 185, 129, 0.2);
      --text-main: #f8fafc;
      --text-sub: #cbd5e1;
      --text-dim: #64748b;
      --card-hero: linear-gradient(135deg, #0c241d 0%, #020403 70%, #102e25 100%);
    }

    [data-theme="light"] {
      --bg-app: #f3f6f5;
      --bg-nav: #ffffff;
      --bg-card: #ffffff;
      --bg-sub: #ecfdf5;
      --bg-input: #f8faf9;
      --border-line: #d1fae5;
      --text-main: #062c22;
      --text-sub: #374151;
      --text-dim: #6b7280;
      --card-hero: linear-gradient(135deg, #065f46 0%, #047857 60%, #064e3b 100%);
    }

    body {
      background-color: var(--bg-app);
      color: var(--text-main);
      font-family: 'Cairo', 'Plus Jakarta Sans', sans-serif;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    html[dir="ltr"] body {
      font-family: 'Plus Jakarta Sans', 'Cairo', sans-serif;
    }

    .s-nav { background-color: var(--bg-nav); border-color: var(--border-line); }
    .s-card { background-color: var(--bg-card); border: 1px solid var(--border-line); }
    .s-sub { background-color: var(--bg-sub); border: 1px solid var(--border-line); }
    .s-input { background-color: var(--bg-input); border: 1px solid var(--border-line); color: var(--text-main); }
    .s-input:focus { outline: none; border-color: #10b981; }
    .t-main { color: var(--text-main); }
    .t-sub { color: var(--text-sub); }
    .t-dim { color: var(--text-dim); }
    .hero-bank-card { background: var(--card-hero); }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toast Notification Container -->
  <div id="toast-box" class="fixed top-4 left-1/2 -translate-x-1/2 z-[100] flex flex-col gap-2 w-[92%] max-w-md pointer-events-none"></div>

  <!-- =========================================================
       MAIN APPLICATION SHELL (INSTANT PRESENTATION MODE)
  ========================================================= -->
  <div id="main-app" class="flex-1 flex flex-col pb-20 lg:pb-6">

    <!-- Presentation Mode Quick Bar (Zero-Login Demo Switcher & Reset) -->
    <div class="s-sub border-b px-4 sm:px-8 py-2 flex flex-wrap items-center justify-between gap-2 text-[11px]">
      <div class="flex items-center gap-2 font-bold t-main">
        <span class="px-2 py-0.5 rounded-full bg-amber-400 text-emerald-950 font-extrabold text-[10px]" data-t="presBadge">وضع العرض الفوري</span>
        <span id="pres-profile-tag" class="t-sub">ملف العرض: فهد السالم • 18,500 SAR</span>
      </div>
      <div class="flex flex-wrap items-center gap-2">
        <button type="button" onclick="switchDemoPersona('fahad')" class="px-2.5 py-1 rounded-lg bg-emerald-500/20 hover:bg-emerald-500/30 text-emerald-400 font-extrabold cursor-pointer">فهد السالم</button>
        <button type="button" onclick="switchDemoPersona('noura')" class="px-2.5 py-1 rounded-lg bg-emerald-500/20 hover:bg-emerald-500/30 text-emerald-400 font-extrabold cursor-pointer">نورة المنصور</button>
        <button type="button" onclick="shareLiveApp()" class="px-2.5 py-1 rounded-lg bg-emerald-500/20 hover:bg-emerald-500/30 text-emerald-300 font-extrabold cursor-pointer" data-t="btnShareLink">🔗 مشاركة رابط العرض</button>
        <button type="button" onclick="resetPresentationDemo()" class="px-2.5 py-1 rounded-lg bg-amber-400/20 hover:bg-amber-400/30 text-amber-300 font-extrabold cursor-pointer" data-t="btnResetDemo">↻ استعادة بيانات العرض</button>
      </div>
    </div>

    <!-- Top Navigation Bar -->
    <header class="sticky top-0 z-30 s-nav border-b px-4 sm:px-8 py-3 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-2xl bg-emerald-500 text-emerald-950 flex items-center justify-center font-extrabold shadow">
          <i data-lucide="scan-line" class="w-5 h-5"></i>
        </div>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="font-extrabold text-base sm:text-lg t-main leading-tight" data-t="brandName">رَصِد | Rasid</h1>
            <span id="plan-badge-top" onclick="openModal('modal-sub')" class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-amber-400 text-emerald-950 cursor-pointer">رَصِد بلس سنوي 👑</span>
          </div>
          <p class="text-[11px] t-dim" id="top-user-label" data-t="brandSubtitle">رَصِد | Rasid — رصد الملاءة والميزانية</p>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <button type="button" onclick="openModal('modal-sub')" class="px-3 py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-emerald-950 text-xs font-extrabold flex items-center gap-1 cursor-pointer">
          <i data-lucide="crown" class="w-3.5 h-3.5"></i>
          <span id="btn-upgrade-label" data-t="btnUpgrade">رَصِد بلس</span>
        </button>
        <button type="button" onclick="openModal('modal-tx')" class="px-3 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-emerald-950 text-xs font-extrabold flex items-center gap-1.5 cursor-pointer">
          <i data-lucide="plus" class="w-4 h-4"></i>
          <span class="hidden sm:inline" data-t="btnLogTx">قيد حركة</span>
        </button>
        <button type="button" onclick="openTour()" title="دليل الاستخدام" class="p-2 rounded-xl s-sub text-amber-400 cursor-pointer">
          <i data-lucide="help-circle" class="w-4 h-4"></i>
        </button>
        <button type="button" onclick="toggleLang()" class="px-2.5 py-2 rounded-xl s-sub text-xs font-extrabold t-main cursor-pointer flex items-center gap-1">
          <span id="top-flag">🇬🇧</span> <span id="top-lang">EN</span>
        </button>
      </div>
    </header>

    <!-- Desktop Tabs Bar -->
    <div class="hidden lg:block s-nav border-b px-8">
      <div class="max-w-6xl mx-auto flex items-center gap-2 py-2.5">
        <button type="button" onclick="switchView('home')" data-tab="home" class="tab-btn px-4 py-2 rounded-xl text-xs font-extrabold flex items-center gap-2 cursor-pointer">
          <i data-lucide="home" class="w-4 h-4"></i><span data-t="navHome">الملاءة الرئيسية</span>
        </button>
        <button type="button" onclick="switchView('spending')" data-tab="spending" class="tab-btn px-4 py-2 rounded-xl text-xs font-extrabold flex items-center gap-2 cursor-pointer">
          <i data-lucide="pie-chart" class="w-4 h-4"></i><span data-t="navSpending">تحليل المصروفات</span>
        </button>
        <button type="button" onclick="switchView('savings')" data-tab="savings" class="tab-btn px-4 py-2 rounded-xl text-xs font-extrabold flex items-center gap-2 cursor-pointer">
          <i data-lucide="piggy-bank" class="w-4 h-4"></i><span data-t="navSavings">الادخار والأهداف</span>
        </button>
        <button type="button" onclick="switchView('debts')" data-tab="debts" class="tab-btn px-4 py-2 rounded-xl text-xs font-extrabold flex items-center gap-2 cursor-pointer">
          <i data-lucide="calendar-clock" class="w-4 h-4"></i><span data-t="navDebts">الديون والأقساط</span>
        </button>
        <button type="button" onclick="switchView('ai')" data-tab="ai" class="tab-btn px-4 py-2 rounded-xl text-xs font-extrabold flex items-center gap-2 cursor-pointer">
          <i data-lucide="bot" class="w-4 h-4"></i><span data-t="navAI">المستشار الذكي AI</span>
        </button>
        <button type="button" onclick="switchView('account')" data-tab="account" class="tab-btn px-4 py-2 rounded-xl text-xs font-extrabold flex items-center gap-2 cursor-pointer">
          <i data-lucide="user-cog" class="w-4 h-4"></i><span data-t="navAccount">الإعدادات والبنوك</span>
        </button>
      </div>
    </div>

    <!-- Main Container -->
    <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-8 pt-5 space-y-6">

      <!-- =====================================================
           VIEW 1: HOME DASHBOARD
      ===================================================== -->
      <section id="view-home" class="app-view space-y-6">
        <!-- Read-Only Accounting Notice & Bank Sync -->
        <div class="s-card rounded-2xl p-3.5 flex flex-wrap items-center justify-between gap-3 border-r-4 border-r-emerald-400">
          <p class="text-xs t-sub font-bold" data-t="readOnlyBanner">🛡️ رصد محاسبي للقراءة فقط: تُسجل الإيداعات والقيود البنكية وتُحسب الملاءة تلقائياً دون أي عمليات تحويل أموال.</p>
          <button type="button" onclick="syncBankFeed()" class="px-3.5 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-emerald-950 text-xs font-extrabold flex items-center gap-1.5 cursor-pointer">
            <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i>
            <span data-t="btnSyncBank">تحديث كشف الرصد</span>
          </button>
        </div>

        <!-- Hero Total Balance Card Across Saudi Banks -->
        <div class="hero-bank-card rounded-3xl p-6 sm:p-7 text-white border border-emerald-400/25 shadow-xl space-y-5">
          <div class="flex flex-wrap items-start justify-between gap-4">
            <div>
              <p class="text-xs text-emerald-200 font-bold" data-t="totalBalTitle">إجمالي الرصيد المرصود عبر الحسابات</p>
              <div class="flex items-baseline gap-2 mt-1">
                <span id="ui-total-balance" class="text-3xl sm:text-4xl font-extrabold font-mono">0.00</span>
                <span class="text-sm font-bold text-emerald-300">SAR</span>
              </div>
              <p id="ui-primary-bank-label" class="text-[11px] text-emerald-200/80 mt-1"></p>
            </div>
            <button type="button" onclick="openModal('modal-bank')" class="px-4 py-2.5 rounded-2xl bg-white/15 hover:bg-white/25 text-white text-xs font-extrabold flex items-center gap-1.5 cursor-pointer">
              <i data-lucide="landmark" class="w-4 h-4"></i>
              <span data-t="btnAddBank">إضافة بنك سعودي</span>
            </button>
          </div>

          <div id="ui-hero-banks" class="flex flex-wrap gap-2"></div>

          <div class="pt-3 border-t border-white/15 flex flex-wrap items-center justify-between gap-3 text-xs">
            <div>
              <span class="text-emerald-200/70 block text-[10px]" data-t="lblHolder">مالك الحساب</span>
              <strong id="ui-holder-name" class="font-extrabold"></strong>
            </div>
            <div class="flex items-center gap-2">
              <span id="ui-iban-text" class="font-mono text-[11px] text-emerald-100" dir="ltr"></span>
              <button type="button" onclick="copyPrimaryIban()" class="px-2.5 py-1 rounded-lg bg-black/30 hover:bg-black/45 text-[11px] font-bold cursor-pointer" data-t="btnCopyIban">نسخ الآيبان</button>
            </div>
          </div>
        </div>

        <!-- 4 Key KPI Cards -->
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3.5">
          <div class="s-card rounded-2xl p-4 space-y-1">
            <span class="text-[11px] t-dim font-bold" data-t="kpiSalary">الراتب الشهري</span>
            <p id="ui-kpi-salary" class="text-lg sm:text-xl font-extrabold text-emerald-400"></p>
            <span class="text-[10px] t-sub" data-t="kpiSalarySub">الإيراد الشهري الثابت</span>
          </div>
          <div class="s-card rounded-2xl p-4 space-y-1">
            <span class="text-[11px] t-dim font-bold" data-t="kpiSpent">مصروفات الشهر</span>
            <p id="ui-kpi-spent" class="text-lg sm:text-xl font-extrabold text-rose-400"></p>
            <span id="ui-kpi-spent-pct" class="text-[10px] t-sub"></span>
          </div>
          <div class="s-card rounded-2xl p-4 space-y-1">
            <span class="text-[11px] t-dim font-bold" data-t="kpiDebts">الأقساط المجدولة</span>
            <p id="ui-kpi-debts" class="text-lg sm:text-xl font-extrabold text-amber-400"></p>
            <span id="ui-kpi-debt-pct" class="text-[10px] t-sub"></span>
          </div>
          <div class="s-card rounded-2xl p-4 space-y-1">
            <span class="text-[11px] t-dim font-bold" data-t="kpiSaved">المدخرات المرصودة</span>
            <p id="ui-kpi-saved" class="text-lg sm:text-xl font-extrabold text-emerald-300"></p>
            <span class="text-[10px] t-sub" data-t="kpiSavedSub">ضمن الأهداف</span>
          </div>
        </div>

        <!-- Next Month Savings Forecast Banner -->
        <div class="s-card rounded-3xl p-5 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
          <div class="space-y-1">
            <h3 class="font-extrabold text-sm sm:text-base t-main" data-t="nextMonthTitle">💡 حاسبة الادخار التنبؤية للشهر القادم</h3>
            <p id="ui-next-month-msg" class="text-xs sm:text-sm t-sub"></p>
          </div>
          <button type="button" onclick="switchView('ai')" class="px-4 py-2.5 rounded-2xl bg-amber-400 hover:bg-amber-300 text-emerald-950 text-xs font-extrabold shrink-0 cursor-pointer" data-t="btnAskAiPlan">
            استشر المستشار AI
          </button>
        </div>

        <!-- Goals & Scheduled Debts Summary -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <div class="s-card rounded-3xl p-5 space-y-3">
            <div class="flex items-center justify-between">
              <h3 class="font-extrabold text-sm t-main" data-t="homeGoalsTitle">🎯 ملخص أهداف الادخار</h3>
              <button type="button" onclick="switchView('savings')" class="text-xs font-extrabold text-emerald-400 cursor-pointer" data-t="btnManage">عرض الكل</button>
            </div>
            <div id="home-goals-list" class="space-y-2.5"></div>
          </div>

          <div class="s-card rounded-3xl p-5 space-y-3">
            <div class="flex items-center justify-between">
              <h3 class="font-extrabold text-sm t-main" data-t="homeDebtsTitle">📅 الالتزامات والأقساط الشهرية</h3>
              <button type="button" onclick="switchView('debts')" class="text-xs font-extrabold text-emerald-400 cursor-pointer" data-t="btnManage">عرض الكل</button>
            </div>
            <div id="home-debts-list" class="space-y-2.5"></div>
          </div>
        </div>

        <!-- Recent Transactions -->
        <div class="s-card rounded-3xl p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="font-extrabold text-sm t-main" data-t="recentTxHeader">🧾 أحدث القيود المرصودة</h3>
            <button type="button" onclick="switchView('spending')" class="text-xs font-extrabold text-emerald-400 cursor-pointer" data-t="btnViewAll">كشف الحساب</button>
          </div>
          <div id="home-tx-list" class="space-y-2"></div>
        </div>
      </section>

      <!-- =====================================================
           VIEW 2: WHERE MONEY GOES
      ===================================================== -->
      <section id="view-spending" class="app-view hidden space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-xl font-extrabold t-main" data-t="spendingHeader">تحليل المصروفات والميزانية</h2>
            <p class="text-xs t-sub" data-t="spendingSub">تصنيف القيود ومقارنة الشهر الحالي مع الشهر الماضي</p>
          </div>
          <button type="button" onclick="openModal('modal-tx')" class="px-4 py-2.5 rounded-2xl bg-emerald-500 text-emerald-950 text-xs font-extrabold cursor-pointer" data-t="btnAddExpense">+ قيد مصروف / إيداع</button>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5">
          <div class="s-card rounded-2xl p-4">
            <span class="text-[11px] t-dim font-bold" data-t="lblLastMonth">مصروفات الشهر الماضي</span>
            <p id="sp-last-month" class="text-lg font-extrabold t-main mt-1"></p>
          </div>
          <div class="s-card rounded-2xl p-4">
            <span class="text-[11px] t-dim font-bold" data-t="lblCurrMonth">مصروفات الشهر الحالي</span>
            <p id="sp-curr-month" class="text-lg font-extrabold text-rose-400 mt-1"></p>
          </div>
          <div class="s-card rounded-2xl p-4">
            <span class="text-[11px] t-dim font-bold" data-t="lblDiffMonth">الفرق مقارنة بالشهر الماضي</span>
            <p id="sp-diff-month" class="text-sm font-extrabold text-emerald-400 mt-2"></p>
          </div>
        </div>

        <div class="s-card rounded-3xl p-5 space-y-3">
          <h3 class="font-extrabold text-sm t-main" data-t="catBreakdownTitle">توزيع المصروفات حسب البنود</h3>
          <div id="spending-bars" class="space-y-3"></div>
        </div>

        <div class="s-card rounded-3xl p-5 space-y-3">
          <h3 class="font-extrabold text-sm t-main" data-t="fullLogTitle">سجل القيود الكامل</h3>
          <div id="full-tx-container" class="space-y-2"></div>
        </div>
      </section>

      <!-- =====================================================
           VIEW 3: SAVINGS & GOALS
      ===================================================== -->
      <section id="view-savings" class="app-view hidden space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-xl font-extrabold t-main" data-t="savingsHeader">الادخار والأهداف المالية</h2>
            <p class="text-xs t-sub" data-t="savingsSub">حدد مستهدفات الادخار وتابع الفائض المتوقع للشهر القادم</p>
          </div>
          <button type="button" onclick="openModal('modal-goal')" class="px-4 py-2.5 rounded-2xl bg-emerald-500 text-emerald-950 text-xs font-extrabold cursor-pointer" data-t="btnNewGoal">+ هدف ادخار جديد</button>
        </div>

        <div class="hero-bank-card rounded-3xl p-5 text-white space-y-1.5">
          <span class="px-2.5 py-0.5 rounded-full bg-white/15 text-[11px] font-bold" data-t="nextSaveBadge">حاسبة الادخار التنبؤية للشهر القادم</span>
          <h3 id="sav-next-headline" class="text-xl sm:text-2xl font-extrabold text-amber-300 pt-1"></h3>
          <p class="text-xs text-emerald-100/85" data-t="nextSaveNote">يُحتسب تلقائياً: الراتب الشهري مطروحاً منه مصروفات الشهر الماضي والأقساط المجدولة.</p>
        </div>

        <div id="goals-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </section>

      <!-- =====================================================
           VIEW 4: SCHEDULED DEBTS
      ===================================================== -->
      <section id="view-debts" class="app-view hidden space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-xl font-extrabold t-main" data-t="debtsHeader">جدولة الديون والأقساط الشهرية</h2>
            <p class="text-xs t-sub" data-t="debtsSub">متابعة الأقساط الشهرية ومؤشر الاستقطاع ضمن سقف 33%</p>
          </div>
          <button type="button" onclick="openModal('modal-debt')" class="px-4 py-2.5 rounded-2xl bg-emerald-500 text-emerald-950 text-xs font-extrabold cursor-pointer" data-t="btnNewDebt">+ إضافة قسط مجدول</button>
        </div>

        <div class="s-card rounded-3xl p-5 space-y-4">
          <div class="flex items-center justify-between text-xs font-extrabold">
            <span class="t-main" data-t="samaRuleTitle">نسبة استقطاع الأقساط من الراتب (حد 33%)</span>
            <span id="debt-ratio-pill" class="px-2.5 py-1 rounded-full bg-emerald-500/20 text-emerald-400"></span>
          </div>
          <div class="w-full h-3 rounded-full bg-black/25 overflow-hidden">
            <div id="debt-ratio-fill" class="h-full bg-emerald-400 transition-all" style="width:0%"></div>
          </div>
          <div class="grid grid-cols-3 gap-2 pt-1 text-center">
            <div class="p-3 rounded-2xl s-sub">
              <span class="text-[10px] t-dim block" data-t="lblRemDebt">إجمالي المتبقي</span>
              <strong id="debt-sum-rem" class="text-sm font-extrabold t-main"></strong>
            </div>
            <div class="p-3 rounded-2xl s-sub">
              <span class="text-[10px] t-dim block" data-t="lblMonthDebt">القسط الشهري</span>
              <strong id="debt-sum-month" class="text-sm font-extrabold text-amber-400"></strong>
            </div>
            <div class="p-3 rounded-2xl s-sub">
              <span class="text-[10px] t-dim block" data-t="lblSafeLimit">السقف المتبقي الآمن</span>
              <strong id="debt-sum-safe" class="text-sm font-extrabold text-emerald-400"></strong>
            </div>
          </div>
        </div>

        <div id="debts-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
      </section>

      <!-- =====================================================
           VIEW 5: AI FINANCIAL ADVISOR (WITH 2.5% ZAKAT)
      ===================================================== -->
      <section id="view-ai" class="app-view hidden space-y-4">
        <div class="s-card rounded-3xl p-5 flex flex-wrap items-center justify-between gap-3">
          <div>
            <div class="flex items-center gap-2">
              <h2 class="text-lg sm:text-xl font-extrabold t-main" data-t="aiTitle">🤖 المستشار المالي الذكي (AI)</h2>
              <span class="px-2.5 py-0.5 rounded-full bg-amber-400/20 text-amber-400 text-[10px] font-extrabold">PRO • رَصِد بلس</span>
            </div>
            <p class="text-xs t-sub" data-t="aiSub">يحلل مصروفات الشهر الماضي، يتوقع ادخار الشهر القادم، يحسب الزكاة 2.5% على الفائض فوق النصاب، ويقيم القدرة الائتمانية</p>
          </div>
          <button type="button" onclick="quickAiPrompt('audit')" class="px-4 py-2.5 rounded-2xl bg-amber-400 text-emerald-950 font-extrabold text-xs cursor-pointer" data-t="btnFullAudit">
            ✨ تقرير شامل للملاءة والزكاة
          </button>
        </div>

        <!-- Pro Lock Banner if Free User -->
        <div id="ai-pro-lock" class="hidden s-card rounded-3xl p-6 text-center space-y-3 border-2 border-amber-400/40">
          <div class="w-12 h-12 mx-auto rounded-2xl bg-amber-400/20 text-amber-400 flex items-center justify-center">
            <i data-lucide="lock" class="w-6 h-6"></i>
          </div>
          <h3 class="text-base font-extrabold t-main" data-t="aiLockTitle">المستشار المالي الذكي AI متاح لمشتركي رَصِد بلس</h3>
          <p class="text-xs t-sub max-w-md mx-auto" data-t="aiLockDesc">احصل على تحليل مصروفات الشهر الماضي، حساب الزكاة 2.5% فوق النصاب، توقعات الادخار، وتقييم الالتزامات باشتراك 23 ريال/شهر أو 220 ريال/سنة.</p>
          <button type="button" onclick="openModal('modal-sub')" class="px-6 py-3 rounded-2xl bg-amber-400 text-emerald-950 font-extrabold text-xs cursor-pointer" data-t="btnUnlockPro">
            تفعيل رَصِد بلس (23 SAR/شهر)
          </button>
        </div>

        <div id="ai-unlocked-area" class="space-y-4">
          <!-- Quick Questions -->
          <div class="flex flex-wrap gap-2">
            <button type="button" onclick="quickAiPrompt('lastMonth')" class="px-3.5 py-2 rounded-xl s-sub text-xs font-bold t-main hover:border-emerald-400 cursor-pointer" data-t="q1">📊 تحليل مصروفات الشهر الماضي</button>
            <button type="button" onclick="quickAiPrompt('nextSave')" class="px-3.5 py-2 rounded-xl s-sub text-xs font-bold t-main hover:border-emerald-400 cursor-pointer" data-t="q2">💰 توقع الادخار للشهر القادم</button>
            <button type="button" onclick="quickAiPrompt('loanAdvice')" class="px-3.5 py-2 rounded-xl s-sub text-xs font-bold t-main hover:border-emerald-400 cursor-pointer" data-t="q3">🏦 تقييم قدرة السداد (33%)</button>
            <button type="button" onclick="quickAiPrompt('zakat')" class="px-3.5 py-2 rounded-xl s-sub text-xs font-bold text-amber-300 hover:border-amber-400 cursor-pointer" data-t="q4">🕌 حساب الزكاة الشرعية (2.5%)</button>
          </div>

          <!-- Chat Area -->
          <div class="s-card rounded-3xl overflow-hidden flex flex-col h-[400px]">
            <div id="ai-messages" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
            <form onsubmit="sendAiMessage(event)" class="p-3 s-nav border-t flex gap-2">
              <input type="text" id="ai-input" data-p="aiPlaceholder" placeholder="اسألني عن الزكاة، الادخار، المصروفات، أو الأقساط..." class="flex-1 s-input px-4 py-2.5 rounded-2xl text-sm" />
              <button type="submit" class="px-5 py-2.5 rounded-2xl bg-emerald-500 text-emerald-950 font-extrabold text-xs cursor-pointer" data-t="btnSend">إرسال</button>
            </form>
          </div>
        </div>
      </section>

      <!-- =====================================================
           VIEW 6: ACCOUNT & SETTINGS
      ===================================================== -->
      <section id="view-account" class="app-view hidden space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <h2 class="text-xl font-extrabold t-main" data-t="accSettingsHeader">الإعدادات، الاشتراك، والبنوك المرصودة</h2>
          <button type="button" onclick="openModal('modal-bank')" class="px-4 py-2.5 rounded-2xl bg-emerald-500 text-emerald-950 font-extrabold text-xs cursor-pointer" data-t="btnLinkBank">+ ربط حساب بنكي سعودي</button>
        </div>

        <!-- Subscription Status Card -->
        <div class="s-card rounded-3xl p-5 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 border-r-4 border-r-amber-400">
          <div class="space-y-1">
            <div class="flex items-center gap-2">
              <i data-lucide="crown" class="w-5 h-5 text-amber-400"></i>
              <h3 class="font-extrabold text-base t-main" id="acc-sub-title">الباقة الحالية: رَصِد بلس السنوي (220 SAR/سنة) 👑</h3>
            </div>
            <p class="text-xs t-sub" id="acc-sub-desc">تشمل الرصد المحاسبي، المستشار الذكي AI وحساب الزكاة، وربط بنوك سعودية وأهداف ادخار غير محدودة.</p>
          </div>
          <button type="button" onclick="openModal('modal-sub')" class="px-5 py-2.5 rounded-2xl bg-amber-400 hover:bg-amber-300 text-emerald-950 font-extrabold text-xs shrink-0 cursor-pointer" data-t="btnManageSub">
            إدارة الباقة
          </button>
        </div>

        <!-- Demo User Identity Profile -->
        <div class="s-card rounded-3xl p-5 space-y-2">
          <div class="flex items-center justify-between">
            <h3 class="font-extrabold text-sm t-main" data-t="verifiedProfTitle">🪪 ملف العرض التوضيحي</h3>
            <span class="px-2.5 py-1 rounded-full bg-emerald-500/20 text-emerald-400 text-[11px] font-extrabold" data-t="verifiedBadge">جاهز للعرض ✓</span>
          </div>
          <div id="acc-profile-details" class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2 text-xs"></div>
        </div>

        <!-- Theme Selector -->
        <div class="s-card rounded-3xl p-5 space-y-3">
          <h3 class="font-extrabold text-base t-main" data-t="themeHeader">🎨 مظهر التطبيق</h3>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <button type="button" onclick="changeTheme('system')" id="th-system" class="p-4 rounded-2xl border-2 text-start bg-[#062c22] text-white cursor-pointer">
              <p class="font-extrabold text-sm" data-t="thSysTitle">النظام (أخضر غامق وأفتح)</p>
              <p class="text-[11px] text-emerald-200 mt-1" data-t="thSysDesc">الهوية الأساسية لتطبيق رَصِد</p>
            </button>
            <button type="button" onclick="changeTheme('dark')" id="th-dark" class="p-4 rounded-2xl border-2 text-start bg-[#040706] text-white cursor-pointer">
              <p class="font-extrabold text-sm" data-t="thDarkTitle">الداكن (أسود وأخضر)</p>
              <p class="text-[11px] text-slate-400 mt-1" data-t="thDarkDesc">أخضر داكن ممزوج بالأسود</p>
            </button>
            <button type="button" onclick="changeTheme('light')" id="th-light" class="p-4 rounded-2xl border-2 text-start bg-white text-[#062c22] cursor-pointer">
              <p class="font-extrabold text-sm" data-t="thLightTitle">الفاتح (أبيض ناصع)</p>
              <p class="text-[11px] text-gray-500 mt-1" data-t="thLightDesc">واجهة بيضاء واضحة ومشرقة</p>
            </button>
          </div>
        </div>

        <!-- Salary & Language Settings -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="s-card rounded-3xl p-5 space-y-3">
            <h3 class="font-extrabold text-sm t-main" data-t="langHeader">🌐 لغة الواجهة</h3>
            <div class="grid grid-cols-2 gap-2.5">
              <button type="button" onclick="chooseLang('ar')" class="p-3 rounded-xl s-sub font-extrabold text-xs flex items-center justify-center gap-2 cursor-pointer">🇸🇦 العربية</button>
              <button type="button" onclick="chooseLang('en')" class="p-3 rounded-xl s-sub font-extrabold text-xs flex items-center justify-center gap-2 cursor-pointer">🇬🇧 English</button>
            </div>
          </div>

          <div class="s-card rounded-3xl p-5 space-y-3">
            <h3 class="font-extrabold text-sm t-main" data-t="salHeader">💵 الراتب الشهري (SAR)</h3>
            <div class="flex gap-2">
              <input type="number" id="set-salary" class="flex-1 s-input px-3.5 py-2 rounded-xl text-sm font-bold" />
              <button type="button" onclick="saveNewSalary()" class="px-4 py-2 rounded-xl bg-emerald-500 text-emerald-950 font-extrabold text-xs cursor-pointer" data-t="btnSave">حفظ</button>
            </div>
          </div>
        </div>

        <!-- Linked Banks List -->
        <div class="s-card rounded-3xl p-5 space-y-3">
          <h3 class="font-extrabold text-base t-main" data-t="linkedBanksHeader">🏦 الحسابات البنكية السعودية المرصودة</h3>
          <div id="account-banks-list" class="grid grid-cols-1 md:grid-cols-2 gap-3.5"></div>
        </div>

        <!-- Tour & Reset -->
        <div class="flex flex-wrap gap-3">
          <button type="button" onclick="openTour()" class="px-4 py-2.5 rounded-xl s-card text-xs font-extrabold text-emerald-400 cursor-pointer" data-t="btnReplayTour">إعادة عرض دليل الاستخدام</button>
          <button type="button" onclick="resetPresentationDemo()" class="px-4 py-2.5 rounded-xl bg-amber-400/20 text-amber-300 text-xs font-extrabold cursor-pointer" data-t="btnResetDemo">↻ استعادة بيانات العرض</button>
        </div>

        <!-- Ownership & Rights Footer -->
        <footer class="s-card rounded-2xl p-4 text-center text-xs t-sub space-y-1">
          <p class="font-extrabold t-main" data-t="brandSubtitle">رَصِد | Rasid — رصد الملاءة والميزانية</p>
          <p data-t="copyrightLine">جميع الحقوق محفوظة © 2026 — عبدالرحمن محمد رواس (d7v0)</p>
        </footer>
      </section>

    </main>

    <!-- Mobile Bottom Navigation -->
    <nav class="lg:hidden fixed bottom-0 inset-x-0 z-30 s-nav border-t px-1 py-1.5 flex items-center justify-around">
      <button type="button" onclick="switchView('home')" data-tab="home" class="m-tab flex flex-col items-center gap-0.5 py-1 px-2 rounded-xl text-[10px] font-extrabold cursor-pointer">
        <i data-lucide="home" class="w-4 h-4"></i><span data-t="mHome">الملاءة</span>
      </button>
      <button type="button" onclick="switchView('spending')" data-tab="spending" class="m-tab flex flex-col items-center gap-0.5 py-1 px-2 rounded-xl text-[10px] font-extrabold cursor-pointer">
        <i data-lucide="pie-chart" class="w-4 h-4"></i><span data-t="mSpending">المصروفات</span>
      </button>
      <button type="button" onclick="switchView('savings')" data-tab="savings" class="m-tab flex flex-col items-center gap-0.5 py-1 px-2 rounded-xl text-[10px] font-extrabold cursor-pointer">
        <i data-lucide="piggy-bank" class="w-4 h-4"></i><span data-t="mSavings">الادخار</span>
      </button>
      <button type="button" onclick="switchView('debts')" data-tab="debts" class="m-tab flex flex-col items-center gap-0.5 py-1 px-2 rounded-xl text-[10px] font-extrabold cursor-pointer">
        <i data-lucide="calendar-clock" class="w-4 h-4"></i><span data-t="mDebts">الديون</span>
      </button>
      <button type="button" onclick="switchView('ai')" data-tab="ai" class="m-tab flex flex-col items-center gap-0.5 py-1 px-2 rounded-xl text-[10px] font-extrabold cursor-pointer">
        <i data-lucide="bot" class="w-4 h-4"></i><span data-t="mAI">AI</span>
      </button>
      <button type="button" onclick="switchView('account')" data-tab="account" class="m-tab flex flex-col items-center gap-0.5 py-1 px-2 rounded-xl text-[10px] font-extrabold cursor-pointer">
        <i data-lucide="user-cog" class="w-4 h-4"></i><span data-t="mAccount">الإعدادات</span>
      </button>
    </nav>
  </div>

  <!-- =========================================================
       MODALS (TOUR, SUBSCRIPTION, SAUDI BANK LINK, ADD TX, GOAL, DEBT)
  ========================================================= -->
  <!-- Modal: Interactive Tour -->
  <div id="modal-tour" class="hidden fixed inset-0 z-50 bg-black/80 flex items-center justify-center p-4">
    <div class="w-full max-w-md rounded-3xl s-card p-6 space-y-4">
      <div class="flex items-center justify-between">
        <span id="tour-badge" class="px-2.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-400 text-xs font-extrabold">1 / 4</span>
        <button type="button" onclick="closeTour()" class="text-xs font-bold t-dim cursor-pointer" data-t="btnSkip">تخطي ✕</button>
      </div>
      <h3 id="tour-title" class="text-lg font-extrabold t-main"></h3>
      <p id="tour-body" class="text-sm t-sub leading-relaxed"></p>
      <div class="flex items-center justify-between pt-2">
        <button type="button" id="tour-prev" onclick="moveTour(-1)" class="px-4 py-2 rounded-xl s-sub text-xs font-extrabold t-main cursor-pointer" data-t="btnPrev">السابق</button>
        <button type="button" id="tour-next" onclick="moveTour(1)" class="px-5 py-2.5 rounded-xl bg-emerald-500 text-emerald-950 text-xs font-extrabold cursor-pointer" data-t="btnNext">التالي</button>
      </div>
    </div>
  </div>

  <!-- Modal: Subscription Plans (23 SAR/mo & 220 SAR/yr) -->
  <div id="modal-sub" class="hidden fixed inset-0 z-50 bg-black/80 flex items-center justify-center p-4 overflow-y-auto">
    <div class="w-full max-w-2xl rounded-3xl s-card p-6 space-y-5 my-auto">
      <div class="flex items-center justify-between">
        <div>
          <h3 class="font-extrabold text-lg t-main" data-t="subModalTitle">👑 باقات اشتراك رَصِد بلس (Rasid Pro)</h3>
          <p class="text-xs t-sub" data-t="subModalSub">أدوات ذكية لمتابعة الملاءة، حساب الزكاة، وتخطيط الادخار والأقساط</p>
        </div>
        <button type="button" onclick="closeModal('modal-sub')" class="text-sm t-dim cursor-pointer">✕</button>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-3.5 text-xs">
        <!-- Free Plan -->
        <div class="p-4 rounded-2xl s-sub flex flex-col justify-between space-y-3">
          <div class="space-y-2">
            <span class="px-2.5 py-0.5 rounded-full bg-white/10 text-[10px] font-bold t-dim">الأساسية</span>
            <p class="text-2xl font-extrabold t-main">0 <span class="text-xs">SAR</span></p>
            <ul class="space-y-1.5 t-sub text-[11px]">
              <li>✓ رصد الرصيد والراتب الشهري</li>
              <li>✓ ربط حساب بنكي سعودي <strong>واحد (1)</strong></li>
              <li>✓ هدف ادخار <strong>واحد (1)</strong></li>
              <li>✓ تصنيف المصروفات الأساسي</li>
              <li class="opacity-50">✕ المستشار الذكي AI وحساب الزكاة</li>
            </ul>
          </div>
          <button type="button" onclick="selectPlan('free')" class="w-full py-2.5 rounded-xl border border-emerald-400/40 font-extrabold t-main cursor-pointer">الباقة المجانية</button>
        </div>

        <!-- Monthly Pro: 23 SAR -->
        <div class="p-4 rounded-2xl s-sub border-2 border-emerald-400 flex flex-col justify-between space-y-3">
          <div class="space-y-2">
            <span class="px-2.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-400 text-[10px] font-extrabold">اشتراك شهري</span>
            <p class="text-2xl font-extrabold text-emerald-400">23 <span class="text-xs">SAR / شهر</span></p>
            <ul class="space-y-1.5 t-main text-[11px]">
              <li>✓ <strong>المستشار المالي الذكي AI</strong> بالكامل</li>
              <li>✓ حساب الزكاة الشرعية (2.5% فوق النصاب)</li>
              <li>✓ ربط <strong>بنوك سعودية غير محدودة</strong></li>
              <li>✓ <strong>أهداف ادخار غير محدودة</strong></li>
              <li>✓ حاسبة الادخار للشهر القادم</li>
            </ul>
          </div>
          <button type="button" onclick="selectPlan('monthly')" class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-emerald-950 font-extrabold cursor-pointer">تفعيل الشهري • 23 SAR</button>
        </div>

        <!-- Annual Pro: 220 SAR -->
        <div class="p-4 rounded-2xl hero-bank-card text-white border-2 border-amber-400 flex flex-col justify-between space-y-3 relative">
          <span class="absolute -top-2.5 left-4 px-2.5 py-0.5 rounded-full bg-amber-400 text-emerald-950 text-[10px] font-extrabold">وفر 56 ريال سنويا</span>
          <div class="space-y-2">
            <span class="px-2.5 py-0.5 rounded-full bg-amber-400/20 text-amber-300 text-[10px] font-extrabold">السنوي الكامل</span>
            <p class="text-2xl font-extrabold text-amber-300">220 <span class="text-xs">SAR / سنة</span></p>
            <ul class="space-y-1.5 text-emerald-50 text-[11px]">
              <li>✓ <strong>كل مزايا رَصِد بلس لمدة سنة كاملة</strong></li>
              <li>✓ المستشار الذكي AI + الزكاة + الأقساط</li>
              <li>✓ ربط بنوك سعودية وأهداف غير محدودة</li>
              <li>✓ تقارير ملاءة تفصيلية</li>
              <li>✓ يعادل 18.3 ريال تقريباً شهرياً</li>
            </ul>
          </div>
          <button type="button" onclick="selectPlan('annual')" class="w-full py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-emerald-950 font-extrabold cursor-pointer">تفعيل السنوي • 220 SAR</button>
        </div>
      </div>
    </div>
  </div>

  <!-- Modal: Link Saudi Bank -->
  <div id="modal-bank" class="hidden fixed inset-0 z-50 bg-black/75 flex items-center justify-center p-4 overflow-y-auto">
    <div class="w-full max-w-md rounded-3xl s-card p-6 space-y-3.5 my-auto">
      <div class="flex items-center justify-between">
        <h3 class="font-extrabold text-base t-main" data-t="mBankTitle">ربط حساب بنكي سعودي 🇸🇦</h3>
        <button type="button" onclick="closeModal('modal-bank')" class="text-sm t-dim cursor-pointer">✕</button>
      </div>
      <p class="text-[11px] t-sub" data-t="mBankSub">يقبل البنوك السعودية فقط (رصد محاسبي للقراءة فقط بدون أي حوالات)</p>
      <form onsubmit="submitBankLink(event)" class="space-y-3">
        <div>
          <label class="block text-xs font-bold t-sub mb-1" data-t="lblBankSelect">البنك السعودي</label>
          <select id="b-key" onchange="updateIbanPrefix()" class="w-full s-input px-3 py-2.5 rounded-xl text-xs font-bold">
            <option value="alrajhi">مصرف الراجحي • Al Rajhi (80)</option>
            <option value="snb">البنك الأهلي السعودي • SNB (10)</option>
            <option value="alinma">مصرف الإنماء • Alinma (05)</option>
            <option value="riyad">بنك الرياض • Riyad Bank (20)</option>
            <option value="albilad">بنك البلاد • Albilad (15)</option>
            <option value="sab">البنك السعودي الأول • SAB (45)</option>
            <option value="stcbank">بنك إس تي سي • stc bank (78)</option>
            <option value="barq">برق الرقمي • barq (85)</option>
            <option value="neo">نيو الرقمي • neo (88)</option>
            <option value="d360">بنك دال 360 • D360 (90)</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-bold t-sub mb-1" data-t="lblIban">رقم الآيبان السعودي (SA + 22 رقماً)</label>
          <input type="text" id="b-iban" maxlength="24" dir="ltr" required value="SA4480000000608010167519" class="w-full s-input px-3 py-2.5 rounded-xl text-xs font-mono uppercase" />
        </div>
        <div class="grid grid-cols-2 gap-2.5">
          <div>
            <label class="block text-xs font-bold t-sub mb-1" data-t="lblAccNum">رقم الحساب</label>
            <input type="text" id="b-acc" required value="608010167519" dir="ltr" class="w-full s-input px-3 py-2 rounded-xl text-xs font-mono" />
          </div>
          <div>
            <label class="block text-xs font-bold t-sub mb-1" data-t="lblBal">الرصيد المرصود (SAR)</label>
            <input type="number" id="b-bal" required value="5200" class="w-full s-input px-3 py-2 rounded-xl text-xs font-bold" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-bold t-sub mb-1" data-t="lblBankHolder">اسم المالك كما في الحساب</label>
          <input type="text" id="b-holder" required value="فهد السالم • Fahad Al-Salem" class="w-full s-input px-3 py-2 rounded-xl text-xs" />
        </div>
        <div class="grid grid-cols-2 gap-2.5">
          <div>
            <label class="block text-xs font-bold t-sub mb-1" data-t="lblBankNid">رقم الهوية / الإقامة</label>
            <input type="text" id="b-nid" maxlength="10" required value="1084529104" class="w-full s-input px-3 py-2 rounded-xl text-xs font-mono" />
          </div>
          <div>
            <label class="block text-xs font-bold t-sub mb-1" data-t="lblBankPhone">الجوال المربوط بالحساب</label>
            <input type="tel" id="b-phone" maxlength="10" required value="0504481920" class="w-full s-input px-3 py-2 rounded-xl text-xs font-mono" />
          </div>
        </div>
        <button type="submit" class="w-full py-3 rounded-2xl bg-emerald-500 text-emerald-950 font-extrabold text-xs cursor-pointer" data-t="btnConfirmBank">حفظ الربط ورصد الرصيد</button>
      </form>
    </div>
  </div>

  <!-- Modal: Add Transaction -->
  <div id="modal-tx" class="hidden fixed inset-0 z-50 bg-black/75 flex items-center justify-center p-4">
    <div class="w-full max-w-md rounded-3xl s-card p-6 space-y-3.5">
      <div class="flex items-center justify-between">
        <h3 class="font-extrabold text-base t-main" data-t="mTxTitle">تسجيل قيد مالي</h3>
        <button type="button" onclick="closeModal('modal-tx')" class="text-sm t-dim cursor-pointer">✕</button>
      </div>
      <form onsubmit="submitTx(event)" class="space-y-3">
        <div class="grid grid-cols-2 gap-2">
          <select id="tx-type" class="s-input px-3 py-2.5 rounded-xl text-xs font-bold">
            <option value="expense">مصروف (-)</option>
            <option value="income">إيداع مسجل (+)</option>
          </select>
          <select id="tx-period" class="s-input px-3 py-2.5 rounded-xl text-xs font-bold">
            <option value="current">الشهر الحالي</option>
            <option value="last">الشهر الماضي</option>
          </select>
        </div>
        <input type="text" id="tx-title" required placeholder="بيان القيد (مثال: مقاضي غذائية / إيداع راتب)" class="w-full s-input px-3.5 py-2.5 rounded-xl text-xs" />
        <div class="grid grid-cols-2 gap-2">
          <input type="number" id="tx-amount" required min="1" placeholder="المبلغ (SAR)" class="w-full s-input px-3.5 py-2.5 rounded-xl text-xs font-bold" />
          <select id="tx-cat" class="s-input px-3 py-2.5 rounded-xl text-xs font-bold">
            <option value="food">مطاعم ومقاهي</option>
            <option value="shopping">تسوق ومستلزمات</option>
            <option value="bills">فواتير وخدمات</option>
            <option value="transport">وقود وتنقل</option>
            <option value="debt">أقساط والتزامات</option>
          </select>
        </div>
        <button type="submit" class="w-full py-3 rounded-2xl bg-emerald-500 text-emerald-950 font-extrabold text-xs cursor-pointer" data-t="btnSaveTx">حفظ القيد</button>
      </form>
    </div>
  </div>

  <!-- Modal: Add Goal -->
  <div id="modal-goal" class="hidden fixed inset-0 z-50 bg-black/75 flex items-center justify-center p-4">
    <div class="w-full max-w-md rounded-3xl s-card p-6 space-y-3.5">
      <div class="flex items-center justify-between">
        <h3 class="font-extrabold text-base t-main" data-t="mGoalTitle">هدف ادخار جديد</h3>
        <button type="button" onclick="closeModal('modal-goal')" class="text-sm t-dim cursor-pointer">✕</button>
      </div>
      <form onsubmit="submitGoal(event)" class="space-y-3">
        <input type="text" id="g-name" required placeholder="اسم الهدف (مثال: احتياطي طوارئ / مركبة)" class="w-full s-input px-3.5 py-2.5 rounded-xl text-xs" />
        <div class="grid grid-cols-2 gap-2">
          <input type="number" id="g-target" required min="100" placeholder="المبلغ المستهدف (SAR)" class="w-full s-input px-3.5 py-2.5 rounded-xl text-xs font-bold" />
          <input type="number" id="g-curr" required min="0" value="0" placeholder="المدخر حالياً" class="w-full s-input px-3.5 py-2.5 rounded-xl text-xs font-bold" />
        </div>
        <button type="submit" class="w-full py-3 rounded-2xl bg-emerald-500 text-emerald-950 font-extrabold text-xs cursor-pointer" data-t="btnSaveGoal">اعتماد الهدف</button>
      </form>
    </div>
  </div>

  <!-- Modal: Add Debt -->
  <div id="modal-debt" class="hidden fixed inset-0 z-50 bg-black/75 flex items-center justify-center p-4">
    <div class="w-full max-w-md rounded-3xl s-card p-6 space-y-3.5">
      <div class="flex items-center justify-between">
        <h3 class="font-extrabold text-base t-main" data-t="mDebtTitle">جدولة قسط / التزام شهري</h3>
        <button type="button" onclick="closeModal('modal-debt')" class="text-sm t-dim cursor-pointer">✕</button>
      </div>
      <form onsubmit="submitDebt(event)" class="space-y-3">
        <input type="text" id="d-title" required placeholder="بيان الالتزام أو القسط" class="w-full s-input px-3.5 py-2.5 rounded-xl text-xs" />
        <div class="grid grid-cols-2 gap-2">
          <input type="number" id="d-rem" required min="100" placeholder="الرصيد المتبقي (SAR)" class="w-full s-input px-3.5 py-2.5 rounded-xl text-xs font-bold" />
          <input type="number" id="d-month" required min="50" placeholder="القسط الشهري (SAR)" class="w-full s-input px-3.5 py-2.5 rounded-xl text-xs font-bold" />
        </div>
        <button type="submit" class="w-full py-3 rounded-2xl bg-emerald-500 text-emerald-950 font-extrabold text-xs cursor-pointer" data-t="btnSaveDebt">حفظ الجدولة</button>
      </form>
    </div>
  </div>

  <!-- =========================================================
       APPLICATION LOGIC & PRESENTATION DEMO CONTROLLER
  ========================================================= -->
  <script>
    const TEXTS = {
      ar: {
        presBadge: "وضع العرض الفوري",
        btnShareLink: "🔗 مشاركة رابط العرض",
        btnResetDemo: "↻ استعادة بيانات العرض",
        btnSkip: "تخطي ✕",
        btnPrev: "السابق",
        btnNext: "التالي",
        brandName: "رَصِد | Rasid",
        brandSubtitle: "رَصِد | Rasid — رصد الملاءة والميزانية",
        btnUpgrade: "رَصِد بلس",
        btnLogTx: "قيد حركة",
        navHome: "الملاءة الرئيسية",
        navSpending: "تحليل المصروفات",
        navSavings: "الادخار والأهداف",
        navDebts: "الديون والأقساط",
        navAI: "المستشار الذكي AI",
        navAccount: "الإعدادات والبنوك",
        mHome: "الملاءة",
        mSpending: "المصروفات",
        mSavings: "الادخار",
        mDebts: "الديون",
        mAI: "AI",
        mAccount: "الإعدادات",
        readOnlyBanner: "🛡️ رصد محاسبي للقراءة فقط: تُسجل الإيداعات والقيود البنكية وتُحسب الملاءة تلقائياً دون أي عمليات تحويل أموال.",
        btnSyncBank: "تحديث كشف الرصد",
        totalBalTitle: "إجمالي الرصيد المرصود عبر الحسابات",
        btnAddBank: "إضافة بنك سعودي",
        lblHolder: "مالك الحساب",
        btnCopyIban: "نسخ الآيبان",
        kpiSalary: "الراتب الشهري",
        kpiSalarySub: "الإيراد الشهري الثابت",
        kpiSpent: "مصروفات الشهر",
        kpiDebts: "الأقساط المجدولة",
        kpiSaved: "المدخرات المرصودة",
        kpiSavedSub: "ضمن الأهداف",
        nextMonthTitle: "💡 حاسبة الادخار التنبؤية للشهر القادم",
        btnAskAiPlan: "استشر المستشار AI",
        homeGoalsTitle: "🎯 ملخص أهداف الادخار",
        homeDebtsTitle: "📅 الالتزامات والأقساط الشهرية",
        btnManage: "عرض الكل",
        recentTxHeader: "🧾 أحدث القيود المرصودة",
        btnViewAll: "كشف الحساب",
        spendingHeader: "تحليل المصروفات والميزانية",
        spendingSub: "تصنيف القيود ومقارنة الشهر الحالي مع الشهر الماضي",
        btnAddExpense: "+ قيد مصروف / إيداع",
        lblLastMonth: "مصروفات الشهر الماضي",
        lblCurrMonth: "مصروفات الشهر الحالي",
        lblDiffMonth: "الفرق مقارنة بالشهر الماضي",
        catBreakdownTitle: "توزيع المصروفات حسب البنود",
        fullLogTitle: "سجل القيود الكامل",
        savingsHeader: "الادخار والأهداف المالية",
        savingsSub: "حدد مستهدفات الادخار وتابع الفائض المتوقع للشهر القادم",
        btnNewGoal: "+ هدف ادخار جديد",
        nextSaveBadge: "حاسبة الادخار التنبؤية للشهر القادم",
        nextSaveNote: "يُحتسب تلقائياً: الراتب الشهري مطروحاً منه مصروفات الشهر الماضي والأقساط المجدولة.",
        debtsHeader: "جدولة الديون والأقساط الشهرية",
        debtsSub: "متابعة الأقساط الشهرية ومؤشر الاستقطاع ضمن سقف 33%",
        btnNewDebt: "+ إضافة قسط مجدول",
        samaRuleTitle: "نسبة استقطاع الأقساط من الراتب (حد 33%)",
        lblRemDebt: "إجمالي المتبقي",
        lblMonthDebt: "القسط الشهري",
        lblSafeLimit: "السقف المتبقي الآمن",
        aiTitle: "🤖 المستشار المالي الذكي (AI)",
        aiSub: "يحلل مصروفات الشهر الماضي، يتوقع ادخار الشهر القادم، يحسب الزكاة 2.5% على الفائض فوق النصاب، ويقيم القدرة الائتمانية",
        btnFullAudit: "✨ تقرير شامل للملاءة والزكاة",
        q1: "📊 تحليل مصروفات الشهر الماضي",
        q2: "💰 توقع الادخار للشهر القادم",
        q3: "🏦 تقييم قدرة السداد (33%)",
        q4: "🕌 حساب الزكاة الشرعية (2.5%)",
        btnSend: "إرسال",
        accSettingsHeader: "الإعدادات، الاشتراك، والبنوك المرصودة",
        btnLinkBank: "+ ربط حساب بنكي سعودي",
        btnManageSub: "إدارة الباقة",
        verifiedProfTitle: "🪪 ملف العرض التوضيحي",
        verifiedBadge: "جاهز للعرض ✓",
        themeHeader: "🎨 مظهر التطبيق",
        thSysTitle: "النظام (أخضر غامق وأفتح)",
        thSysDesc: "الهوية الأساسية لتطبيق رَصِد",
        thDarkTitle: "الداكن (أسود وأخضر)",
        thDarkDesc: "أخضر داكن ممزوج بالأسود",
        thLightTitle: "الفاتح (أبيض ناصع)",
        thLightDesc: "واجهة بيضاء واضحة ومشرقة",
        langHeader: "🌐 لغة الواجهة",
        salHeader: "💵 الراتب الشهري (SAR)",
        btnSave: "حفظ",
        linkedBanksHeader: "🏦 الحسابات البنكية السعودية المرصودة",
        btnReplayTour: "إعادة عرض دليل الاستخدام",
        copyrightLine: "جميع الحقوق محفوظة © 2026 — عبدالرحمن محمد رواس (d7v0)",
        subModalTitle: "👑 باقات اشتراك رَصِد بلس (Rasid Pro)",
        subModalSub: "أدوات ذكية لمتابعة الملاءة، حساب الزكاة، وتخطيط الادخار والأقساط",
        mBankTitle: "ربط حساب بنكي سعودي 🇸🇦",
        mBankSub: "يقبل البنوك السعودية فقط (رصد محاسبي للقراءة فقط بدون أي حوالات)",
        lblBankSelect: "البنك السعودي",
        lblIban: "رقم الآيبان السعودي (SA + 22 رقماً)",
        lblAccNum: "رقم الحساب",
        lblBal: "الرصيد المرصود (SAR)",
        lblBankHolder: "اسم المالك كما في الحساب",
        lblBankNid: "رقم الهوية / الإقامة",
        lblBankPhone: "الجوال المربوط بالحساب",
        btnConfirmBank: "حفظ الربط ورصد الرصيد",
        mTxTitle: "تسجيل قيد مالي",
        btnSaveTx: "حفظ القيد",
        mGoalTitle: "هدف ادخار جديد",
        btnSaveGoal: "اعتماد الهدف",
        mDebtTitle: "جدولة قسط / التزام شهري",
        btnSaveDebt: "حفظ الجدولة"
      },
      en: {
        presBadge: "Instant Demo Mode",
        btnShareLink: "🔗 Share Demo Link",
        btnResetDemo: "↻ Reset Demo Data",
        btnSkip: "Skip ✕",
        btnPrev: "Previous",
        btnNext: "Next",
        brandName: "Rasid | رَصِد",
        brandSubtitle: "Rasid | رَصِد — Solvency & Budget Tracker",
        btnUpgrade: "Rasid Pro",
        btnLogTx: "Log Entry",
        navHome: "Overview",
        navSpending: "Expense Analysis",
        navSavings: "Savings & Goals",
        navDebts: "Debts & Installments",
        navAI: "AI Advisor",
        navAccount: "Settings & Banks",
        mHome: "Overview",
        mSpending: "Expenses",
        mSavings: "Savings",
        mDebts: "Debts",
        mAI: "AI",
        mAccount: "Settings",
        readOnlyBanner: "🛡️ Read-Only Accounting Mode: Bank deposits and entries are tracked automatically to compute solvency with zero transfer actions.",
        btnSyncBank: "Refresh Tracker Feed",
        totalBalTitle: "Total Tracked Balance Across Accounts",
        btnAddBank: "Add Saudi Bank",
        lblHolder: "Account Owner",
        btnCopyIban: "Copy IBAN",
        kpiSalary: "Monthly Salary",
        kpiSalarySub: "Fixed Monthly Income",
        kpiSpent: "Month Expenses",
        kpiDebts: "Scheduled Installments",
        kpiSaved: "Tracked Savings",
        kpiSavedSub: "Across Goals",
        nextMonthTitle: "💡 Predictive Savings Calculator for Next Month",
        btnAskAiPlan: "Ask AI Advisor",
        homeGoalsTitle: "🎯 Savings Goals Summary",
        homeDebtsTitle: "📅 Scheduled Monthly Installments",
        btnManage: "View All",
        recentTxHeader: "🧾 Recent Tracked Entries",
        btnViewAll: "Account Ledger",
        spendingHeader: "Expense Analysis & Budget",
        spendingSub: "Categorized ledger entries & comparison with last month",
        btnAddExpense: "+ Log Expense / Deposit",
        lblLastMonth: "Last Month Expenses",
        lblCurrMonth: "Current Month Expenses",
        lblDiffMonth: "Variance vs Last Month",
        catBreakdownTitle: "Expenses by Category",
        fullLogTitle: "Complete Entry Ledger",
        savingsHeader: "Savings & Financial Goals",
        savingsSub: "Set savings goals & view projected surplus for next month",
        btnNewGoal: "+ New Savings Goal",
        nextSaveBadge: "Predictive Savings Calculator for Next Month",
        nextSaveNote: "Auto-calculated: Monthly Salary minus last month's expenses and scheduled installments.",
        debtsHeader: "Scheduled Debts & Monthly Installments",
        debtsSub: "Track monthly installments & monitor the 33% deduction ceiling",
        btnNewDebt: "+ Add Scheduled Installment",
        samaRuleTitle: "Installment-to-Salary Ratio (33% Ceiling)",
        lblRemDebt: "Total Remaining",
        lblMonthDebt: "Monthly Installment",
        lblSafeLimit: "Safe Remaining Ceiling",
        aiTitle: "🤖 Smart AI Financial Advisor",
        aiSub: "Analyzes last month's expenses, forecasts next month's savings, calculates 2.5% Zakat on surplus over Nisab & evaluates debt capacity",
        btnFullAudit: "✨ Full Solvency & Zakat Report",
        q1: "📊 Analyze last month's expenses",
        q2: "💰 Forecast next month's savings",
        q3: "🏦 Evaluate installment capacity (33%)",
        q4: "🕌 Calculate Zakat (2.5%)",
        btnSend: "Send",
        accSettingsHeader: "Settings, Subscription & Tracked Banks",
        btnLinkBank: "+ Link Saudi Bank Account",
        btnManageSub: "Manage Plan",
        verifiedProfTitle: "🪪 Demo Presentation Profile",
        verifiedBadge: "Presentation Ready ✓",
        themeHeader: "🎨 App Theme",
        thSysTitle: "System (Deep & Light Green)",
        thSysDesc: "Default Rasid emerald theme",
        thDarkTitle: "Dark (Black & Emerald)",
        thDarkDesc: "Deep green blended with black",
        thLightTitle: "Light (Crisp White)",
        thLightDesc: "Bright white clean interface",
        langHeader: "🌐 Interface Language",
        salHeader: "💵 Monthly Salary (SAR)",
        btnSave: "Save",
        linkedBanksHeader: "🏦 Tracked Saudi Bank Accounts",
        btnReplayTour: "Replay User Guide",
        copyrightLine: "All Rights Reserved © 2026 — Abdulrahman Mohammed Rawwas (d7v0)",
        subModalTitle: "👑 Rasid Pro Subscription Plans",
        subModalSub: "Smart tools for solvency tracking, Zakat calculation & savings/installment planning",
        mBankTitle: "Link Saudi Bank Account 🇸🇦",
        mBankSub: "Saudi banks only (read-only accounting tracker, zero transfers)",
        lblBankSelect: "Saudi Bank",
        lblIban: "Saudi IBAN (SA + 22 digits)",
        lblAccNum: "Account Number",
        lblBal: "Tracked Balance (SAR)",
        lblBankHolder: "Account Owner Name",
        lblBankNid: "National ID / Iqama",
        lblBankPhone: "Linked Saudi Mobile",
        btnConfirmBank: "Save Link & Track Balance",
        mTxTitle: "Log Financial Entry",
        btnSaveTx: "Save Entry",
        mGoalTitle: "New Savings Goal",
        btnSaveGoal: "Save Goal",
        mDebtTitle: "Schedule Monthly Installment",
        btnSaveDebt: "Save Schedule"
      }
    };

    const DEMO_PERSONAS = {
      fahad: {
        user: {
          name: "فهد السالم • Fahad Al-Salem",
          email: "fahad.demo@rasid.sa",
          phone: "0504481920",
          nid: "1084529104",
          dob: "1994-03-18",
          age: 32,
          salary: 18500
        },
        banks: [
          {
            id: "b1",
            key: "alrajhi",
            iban: "SA4480000000608010167519",
            acc: "608010167519",
            holder: "فهد السالم • Fahad Al-Salem",
            nid: "1084529104",
            phone: "0504481920",
            balance: 24850,
            primary: true
          },
          {
            id: "b2",
            key: "snb",
            iban: "SA1910000001234567890123",
            acc: "1234567890123",
            holder: "فهد السالم • Fahad Al-Salem",
            nid: "1084529104",
            phone: "0504481920",
            balance: 9400,
            primary: false
          }
        ],
        txs: [
          { id: "t1", title: "إيداع الراتب الشهري • Monthly Salary", amount: 18500, type: "income", cat: "salary", period: "current", src: "bank", date: "2026-12-01" },
          { id: "t2", title: "أسواق التميمي - مستلزمات المنزل", amount: 1420, type: "expense", cat: "shopping", period: "current", src: "bank", date: "2026-12-04" },
          { id: "t3", title: "مطاعم ومقاهي - نهاية الأسبوع", amount: 1180, type: "expense", cat: "food", period: "current", src: "bank", date: "2026-12-07" },
          { id: "t4", title: "فاتورة الكهرباء والألياف البصرية", amount: 690, type: "expense", cat: "bills", period: "current", src: "bank", date: "2026-12-09" },
          { id: "t5", title: "وقود وتنقل", amount: 520, type: "expense", cat: "transport", period: "current", src: "manual", date: "2026-12-11" },
          { id: "t7", title: "مطاعم ومقاهي (الشهر الماضي)", amount: 2350, type: "expense", cat: "food", period: "last", src: "bank", date: "2026-11-15" },
          { id: "t8", title: "تسوق ومستلزمات (الشهر الماضي)", amount: 2400, type: "expense", cat: "shopping", period: "last", src: "bank", date: "2026-11-20" },
          { id: "t9", title: "فواتير ووقود (الشهر الماضي)", amount: 1150, type: "expense", cat: "bills", period: "last", src: "bank", date: "2026-11-25" }
        ],
        goals: [
          { id: "g1", name: "احتياطي الطوارئ • Emergency Fund", target: 40000, current: 16500 },
          { id: "g2", name: "ادخار مركبة عائلية • Family Vehicle", target: 60000, current: 21000 }
        ],
        debts: [
          { id: "d1", title: "قسط تمويل شخصي مجدول", rem: 36000, monthly: 1800, paid: false },
          { id: "d2", title: "التزام سنوي مجدول شهرياً", rem: 9600, monthly: 800, paid: false }
        ]
      },
      noura: {
        user: {
          name: "نورة المنصور • Noura Al-Mansour",
          email: "noura.demo@rasid.sa",
          phone: "0553198472",
          nid: "1092348811",
          dob: "1996-08-22",
          age: 30,
          salary: 15200
        },
        banks: [
          {
            id: "nb1",
            key: "alinma",
            iban: "SA8205000000001122334455",
            acc: "001122334455",
            holder: "نورة المنصور • Noura Al-Mansour",
            nid: "1092348811",
            phone: "0553198472",
            balance: 19800,
            primary: true
          }
        ],
        txs: [
          { id: "nt1", title: "إيداع الراتب الشهري", amount: 15200, type: "income", cat: "salary", period: "current", src: "bank", date: "2026-12-01" },
          { id: "nt2", title: "مستلزمات وتموينات", amount: 980, type: "expense", cat: "shopping", period: "current", src: "bank", date: "2026-12-05" },
          { id: "nt3", title: "مقاهي ومطاعم", amount: 640, type: "expense", cat: "food", period: "current", src: "bank", date: "2026-12-08" },
          { id: "nt4", title: "فواتير وخدمات", amount: 490, type: "expense", cat: "bills", period: "current", src: "manual", date: "2026-12-10" },
          { id: "nt5", title: "مصروفات الشهر الماضي", amount: 4600, type: "expense", cat: "shopping", period: "last", src: "bank", date: "2026-11-22" }
        ],
        goals: [
          { id: "ng1", name: "وعاء الادخار طويل المدى", target: 50000, current: 22500 }
        ],
        debts: [
          { id: "nd1", title: "قسط مجدول شهري", rem: 12000, monthly: 1000, paid: false }
        ]
      }
    };

    const BANKS = {
      alrajhi: { ar: "مصرف الراجحي", en: "Al Rajhi Bank", code: "80" },
      snb: { ar: "البنك الأهلي السعودي", en: "SNB", code: "10" },
      alinma: { ar: "مصرف الإنماء", en: "Alinma Bank", code: "05" },
      riyad: { ar: "بنك الرياض", en: "Riyad Bank", code: "20" },
      albilad: { ar: "بنك البلاد", en: "Bank Albilad", code: "15" },
      sab: { ar: "البنك السعودي الأول", en: "SAB", code: "45" },
      stcbank: { ar: "بنك إس تي سي", en: "stc bank", code: "78" },
      barq: { ar: "برق الرقمي", en: "barq", code: "85" },
      neo: { ar: "نيو الرقمي", en: "neo", code: "88" },
      d360: { ar: "بنك دال 360", en: "D360 Bank", code: "90" }
    };

    const CATS = {
      food: { ar: "مطاعم ومقاهي", en: "Restaurants & Cafes", color: "#f59e0b" },
      shopping: { ar: "تسوق ومستلزمات", en: "Shopping & Groceries", color: "#10b981" },
      bills: { ar: "فواتير وخدمات", en: "Bills & Utilities", color: "#3b82f6" },
      transport: { ar: "وقود وتنقل", en: "Fuel & Transport", color: "#8b5cf6" },
      debt: { ar: "أقساط والتزامات", en: "Scheduled Installments", color: "#ef4444" },
      salary: { ar: "راتب وإيداعات", en: "Salary & Deposits", color: "#22c55e" }
    };

    let state = {
      lang: "ar",
      theme: "system",
      plan: "annual",
      persona: "fahad",
      user: JSON.parse(JSON.stringify(DEMO_PERSONAS.fahad.user)),
      banks: JSON.parse(JSON.stringify(DEMO_PERSONAS.fahad.banks)),
      txs: JSON.parse(JSON.stringify(DEMO_PERSONAS.fahad.txs)),
      goals: JSON.parse(JSON.stringify(DEMO_PERSONAS.fahad.goals)),
      debts: JSON.parse(JSON.stringify(DEMO_PERSONAS.fahad.debts))
    };

    let tourIdx = 0;

    // Directly opens into the presentation dashboard with zero login screen
    window.addEventListener("DOMContentLoaded", () => {
      if (window.lucide) lucide.createIcons();
      changeTheme("system");
      applyLangTexts("ar");
      switchView("home");
      renderAll();
      initAiWelcome();
    });

    function switchDemoPersona(key) {
      const p = DEMO_PERSONAS[key] || DEMO_PERSONAS.fahad;
      state.persona = key;
      state.user = JSON.parse(JSON.stringify(p.user));
      state.banks = JSON.parse(JSON.stringify(p.banks));
      state.txs = JSON.parse(JSON.stringify(p.txs));
      state.goals = JSON.parse(JSON.stringify(p.goals));
      state.debts = JSON.parse(JSON.stringify(p.debts));
      document.getElementById("ai-messages").innerHTML = "";
      initAiWelcome();
      renderAll();
      toast(state.lang === "ar" ? `تم التبديل إلى ملف العرض: ${state.user.name}` : `Switched presentation profile: ${state.user.name}`);
    }

    function resetPresentationDemo() {
      switchDemoPersona(state.persona || "fahad");
      toast(state.lang === "ar" ? "تمت استعادة بيانات العرض التوضيحي" : "Presentation demo data restored");
    }

    function shareLiveApp() {
      const url = window.location.href || "";
      if (navigator.share && url.startsWith("http")) {
        navigator.share({ title: "رَصِد | Rasid — رصد الملاءة والميزانية", url }).catch(() => {});
        return;
      }
      const ta = document.createElement("textarea");
      ta.value = url;
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand("copy"); } catch (_) {}
      document.body.removeChild(ta);
      toast(state.lang === "ar"
        ? "تم نسخ رابط العرض! ارفعه على استضافة عامة ليفتحه أي شخص مباشرة"
        : "Demo link copied! Host on a public static host to open directly"
      );
    }

    function isPro() {
      return state.plan === "monthly" || state.plan === "annual";
    }

    function selectPlan(planType) {
      state.plan = planType;
      closeModal("modal-sub");
      renderAll();
      const L = state.lang;
      if (planType === "monthly") {
        toast(L === "ar" ? "🎉 تم تفعيل اشتراك رَصِد بلس الشهري (23 SAR/شهر)!" : "🎉 Rasid Pro Monthly (23 SAR/mo) activated!");
      } else if (planType === "annual") {
        toast(L === "ar" ? "👑 تم تفعيل اشتراك رَصِد بلس السنوي (220 SAR/سنة)!" : "👑 Rasid Pro Annual (220 SAR/yr) activated!");
      } else {
        toast(L === "ar" ? "تم التحويل للباقة الأساسية المجانية." : "Switched to Basic Free Plan.");
      }
    }

    function applyLangTexts(lang) {
      state.lang = lang;
      document.documentElement.lang = lang;
      document.documentElement.dir = lang === "ar" ? "rtl" : "ltr";

      const dict = TEXTS[lang];
      document.querySelectorAll("[data-t]").forEach(el => {
        const k = el.getAttribute("data-t");
        if (dict[k]) el.textContent = dict[k];
      });

      const aiIn = document.getElementById("ai-input");
      if (aiIn) aiIn.placeholder = lang === "ar" ? "اسألني عن الزكاة، الادخار، المصروفات، أو الأقساط..." : "Ask about Zakat, savings, expenses, or installments...";

      document.getElementById("top-flag").textContent = lang === "ar" ? "🇬🇧" : "🇸🇦";
      document.getElementById("top-lang").textContent = lang === "ar" ? "EN" : "عربي";
    }

    function chooseLang(lang) {
      applyLangTexts(lang);
      renderAll();
    }

    function toggleLang() {
      chooseLang(state.lang === "ar" ? "en" : "ar");
    }

    function changeTheme(theme) {
      state.theme = theme;
      if (theme === "system") {
        document.documentElement.removeAttribute("data-theme");
      } else {
        document.documentElement.setAttribute("data-theme", theme);
      }
      ["system", "dark", "light"].forEach(t => {
        const btn = document.getElementById("th-" + t);
        if (btn) btn.style.borderColor = t === theme ? "#10b981" : "rgba(16,185,129,0.2)";
      });
    }

    const TOUR_DATA = {
      ar: [
        { t: "1. رصد محاسبي للبنوك السعودية 🇸🇦", b: "رَصِد تطبيق محاسبي للرصد والمتابعة فقط دون أي عمليات تحويل أموال. أضف حسابك السعودي بالآيبان SA ورقم الحساب والهوية لمتابعة الرصيد والقيود." },
        { t: "2. تحليل المصروفات والميزانية", b: "يصنف القيود (مطاعم ومقاهي، تسوق ومستلزمات، فواتير وخدمات، وقود وتنقل، أقساط والتزامات) ويقارنها مع الشهر الماضي." },
        { t: "3. الادخار والأهداف وجدولة الأقساط", b: "تابع أهداف الادخار والالتزامات الشهرية ضمن سقف 33%، واحسب فائض الادخار المتوقع للشهر القادم." },
        { t: "4. المستشار الذكي AI وحساب الزكاة (2.5%)", b: "يحسب الزكاة الشرعية التقديرية (2.5%) على الفائض والمدخرات فوق النصاب، ويحلل المصروفات والادخار والأقساط." }
      ],
      en: [
        { t: "1. Read-Only Saudi Bank Tracking 🇸🇦", b: "Rasid is strictly a read-only accounting tracker with zero transfer actions. Add your Saudi bank via SA IBAN, account number & ID to monitor balances and entries." },
        { t: "2. Expense Analysis & Budget", b: "Categorizes entries (Restaurants & Cafes, Shopping & Groceries, Bills & Utilities, Fuel & Transport, Installments) and compares with last month." },
        { t: "3. Savings Goals & Installment Schedule", b: "Track savings goals and monthly installments within a 33% ceiling, and project next month's savings." },
        { t: "4. AI Advisor & 2.5% Zakat Calculator", b: "Calculates estimated 2.5% Zakat on surplus savings above Nisab, analyzes expenses, savings forecasts, and installment capacity." }
      ]
    };

    function openTour() {
      tourIdx = 0;
      document.getElementById("modal-tour").classList.remove("hidden");
      renderTour();
    }

    function closeTour() {
      document.getElementById("modal-tour").classList.add("hidden");
    }

    function moveTour(dir) {
      const list = TOUR_DATA[state.lang];
      tourIdx += dir;
      if (tourIdx >= list.length) {
        closeTour();
        return;
      }
      if (tourIdx < 0) tourIdx = 0;
      renderTour();
    }

    function renderTour() {
      const list = TOUR_DATA[state.lang];
      const item = list[tourIdx];
      document.getElementById("tour-badge").textContent = `${tourIdx + 1} / ${list.length}`;
      document.getElementById("tour-title").textContent = item.t;
      document.getElementById("tour-body").textContent = item.b;
      document.getElementById("tour-prev").classList.toggle("hidden", tourIdx === 0);
      document.getElementById("tour-next").textContent = tourIdx === list.length - 1
        ? (state.lang === "ar" ? "ابدأ الآن" : "Start Now")
        : (state.lang === "ar" ? "التالي" : "Next");
    }

    function switchView(viewId) {
      document.querySelectorAll(".app-view").forEach(v => v.classList.add("hidden"));
      const target = document.getElementById("view-" + viewId);
      if (target) target.classList.remove("hidden");

      document.querySelectorAll(".tab-btn").forEach(btn => {
        const active = btn.getAttribute("data-tab") === viewId;
        btn.className = active
          ? "tab-btn px-4 py-2 rounded-xl text-xs font-extrabold flex items-center gap-2 bg-emerald-500 text-emerald-950 cursor-pointer"
          : "tab-btn px-4 py-2 rounded-xl text-xs font-extrabold flex items-center gap-2 t-sub hover:text-emerald-400 cursor-pointer";
      });

      document.querySelectorAll(".m-tab").forEach(btn => {
        const active = btn.getAttribute("data-tab") === viewId;
        btn.className = active
          ? "m-tab flex flex-col items-center gap-0.5 py-1 px-2 rounded-xl text-[10px] font-extrabold text-emerald-400 bg-emerald-500/15 cursor-pointer"
          : "m-tab flex flex-col items-center gap-0.5 py-1 px-2 rounded-xl text-[10px] font-extrabold t-dim cursor-pointer";
      });
    }

    function openModal(id) {
      if (id === "modal-bank" && !isPro() && state.banks.length >= 1) {
        toast(state.lang === "ar" ? "الباقة الأساسية تسمح ببنك واحد. فعّل رَصِد بلس لربط بنوك غير محدودة!" : "Basic plan allows 1 bank. Upgrade to Rasid Pro for unlimited banks!", true);
        openModal("modal-sub");
        return;
      }
      if (id === "modal-goal" && !isPro() && state.goals.length >= 1) {
        toast(state.lang === "ar" ? "الباقة الأساسية تسمح بهدف واحد. فعّل رَصِد بلس لأهداف غير محدودة!" : "Basic plan allows 1 goal. Upgrade to Rasid Pro for unlimited goals!", true);
        openModal("modal-sub");
        return;
      }
      if (id === "modal-bank" && state.user.name) {
        document.getElementById("b-holder").value = state.user.name;
        document.getElementById("b-nid").value = state.user.nid;
        document.getElementById("b-phone").value = state.user.phone;
      }
      document.getElementById(id).classList.remove("hidden");
    }

    function closeModal(id) {
      document.getElementById(id).classList.add("hidden");
    }

    function toast(msg, isErr = false) {
      const box = document.getElementById("toast-box");
      const el = document.createElement("div");
      el.className = `${isErr ? "bg-rose-600 text-white" : "bg-emerald-500 text-emerald-950"} px-4 py-3 rounded-2xl shadow-xl font-extrabold text-xs text-center`;
      el.textContent = msg;
      box.appendChild(el);
      setTimeout(() => el.remove(), 3500);
    }

    function updateIbanPrefix() {
      const key = document.getElementById("b-key").value;
      const code = BANKS[key]?.code || "80";
      document.getElementById("b-iban").value = `SA44${code}000000608010167519`;
    }

    function submitBankLink(e) {
      e.preventDefault();
      const key = document.getElementById("b-key").value;
      const iban = document.getElementById("b-iban").value.trim().toUpperCase().replace(/\s+/g, "");
      const acc = document.getElementById("b-acc").value.trim();
      const bal = parseFloat(document.getElementById("b-bal").value) || 0;
      const holder = document.getElementById("b-holder").value.trim();
      const nid = document.getElementById("b-nid").value.trim();
      const phone = document.getElementById("b-phone").value.trim();

      if (!/^SA\d{22}$/.test(iban)) {
        toast(state.lang === "ar" ? "خطأ: يجب أن يبدأ الآيبان بـ SA ويتكون من 24 خانة (بنوك سعودية فقط)" : "Error: Must be a 24-char Saudi IBAN starting with SA", true);
        return;
      }
      if (!/^[12]\d{9}$/.test(nid)) {
        toast(state.lang === "ar" ? "خطأ: رقم الهوية/الإقامة يجب أن يكون 10 أرقام" : "Error: National ID/Iqama must be 10 digits", true);
        return;
      }

      state.banks.push({
        id: "b" + Date.now(),
        key, iban, acc, holder, nid, phone, balance: bal, primary: false
      });

      const bName = BANKS[key][state.lang];
      state.txs.unshift({
        id: "t" + Date.now(),
        title: state.lang === "ar" ? `رصد رصيد ${bName}` : `Tracked ${bName} Balance`,
        amount: bal,
        type: "income",
        cat: "salary",
        period: "current",
        src: "bank",
        date: "2026-12-13"
      });

      closeModal("modal-bank");
      renderAll();
      toast(state.lang === "ar" ? `تمت إضافة ${bName} ورصد الرصيد بنجاح!` : `Added ${bName} and tracked balance!`);
    }

    function syncBankFeed() {
      const samples = [
        { ar: "قيد مرصود - تموينات غذائية", en: "Tracked Entry - Grocery Market", amt: 185, type: "expense", cat: "shopping" },
        { ar: "إيداع مرصود - مكافأة أداء", en: "Tracked Deposit - Performance Bonus", amt: 250, type: "income", cat: "salary" },
        { ar: "قيد مرصود - مقهى", en: "Tracked Entry - Local Cafe", amt: 28, type: "expense", cat: "food" }
      ];
      const item = samples[Math.floor(Math.random() * samples.length)];
      state.txs.unshift({
        id: "t" + Date.now(),
        title: item[state.lang],
        amount: item.amt,
        type: item.type,
        cat: item.cat,
        period: "current",
        src: "bank",
        date: "2026-12-13"
      });
      if (state.banks[0]) {
        state.banks[0].balance += item.type === "income" ? item.amt : -item.amt;
      }
      renderAll();
      toast(state.lang === "ar" ? `تم تحديث كشف الرصد: ${item.ar}` : `Refreshed tracker feed: ${item.en}`);
    }

    function copyPrimaryIban() {
      const iban = state.banks[0]?.iban || "";
      const ta = document.createElement("textarea");
      ta.value = iban;
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand("copy"); } catch (_) {}
      document.body.removeChild(ta);
      toast(state.lang === "ar" ? "تم نسخ الآيبان السعودي" : "Saudi IBAN copied");
    }

    function submitTx(e) {
      e.preventDefault();
      const type = document.getElementById("tx-type").value;
      const period = document.getElementById("tx-period").value;
      const title = document.getElementById("tx-title").value.trim();
      const amount = parseFloat(document.getElementById("tx-amount").value) || 0;
      const cat = document.getElementById("tx-cat").value;

      state.txs.unshift({
        id: "t" + Date.now(),
        title, amount, type, cat, period, src: "manual", date: "2026-12-13"
      });
      if (period === "current" && state.banks[0]) {
        state.banks[0].balance += type === "income" ? amount : -amount;
      }
      e.target.reset();
      closeModal("modal-tx");
      renderAll();
      toast(state.lang === "ar" ? "تم حفظ القيد وتحديث الرصيد المرصود" : "Entry saved and balance updated");
    }

    function submitGoal(e) {
      e.preventDefault();
      const name = document.getElementById("g-name").value.trim();
      const target = parseFloat(document.getElementById("g-target").value) || 1000;
      const current = parseFloat(document.getElementById("g-curr").value) || 0;
      state.goals.push({ id: "g" + Date.now(), name, target, current });
      e.target.reset();
      closeModal("modal-goal");
      renderAll();
      toast(state.lang === "ar" ? "تم اعتماد هدف الادخار" : "Savings goal created");
    }

    function addToGoal(id) {
      const g = state.goals.find(x => x.id === id);
      if (!g) return;
      g.current = Math.min(g.target, g.current + 500);
      if (state.banks[0]) state.banks[0].balance = Math.max(0, state.banks[0].balance - 500);
      renderAll();
      toast(state.lang === "ar" ? "تم رصد 500 SAR إضافية للهدف" : "Added 500 SAR to goal");
    }

    function submitDebt(e) {
      e.preventDefault();
      const title = document.getElementById("d-title").value.trim();
      const rem = parseFloat(document.getElementById("d-rem").value) || 1000;
      const monthly = parseFloat(document.getElementById("d-month").value) || 200;
      state.debts.push({ id: "d" + Date.now(), title, rem, monthly, paid: false });
      e.target.reset();
      closeModal("modal-debt");
      renderAll();
      toast(state.lang === "ar" ? "تمت جدولة القسط الشهري" : "Installment scheduled");
    }

    function payDebt(id) {
      const d = state.debts.find(x => x.id === id);
      if (!d || d.paid) return;
      d.paid = true;
      d.rem = Math.max(0, d.rem - d.monthly);
      if (state.banks[0]) state.banks[0].balance = Math.max(0, state.banks[0].balance - d.monthly);
      state.txs.unshift({
        id: "t" + Date.now(),
        title: (state.lang === "ar" ? "قيد قسط شهري: " : "Monthly Installment: ") + d.title,
        amount: d.monthly, type: "expense", cat: "debt", period: "current", src: "bank", date: "2026-12-13"
      });
      renderAll();
      toast(state.lang === "ar" ? "تم تسجيل قسط الشهر" : "Monthly installment recorded");
    }

    function saveNewSalary() {
      const val = parseFloat(document.getElementById("set-salary").value);
      if (val > 0) {
        state.user.salary = val;
        renderAll();
        toast(state.lang === "ar" ? "تم تحديث الراتب الشهري" : "Monthly salary updated");
      }
    }

    function fmt(n) {
      return Number(n || 0).toLocaleString("en-US") + " SAR";
    }

    function calcStats() {
      const salary = state.user.salary || 12000;
      const totalBal = state.banks.reduce((s, b) => s + b.balance, 0);
      const currExp = state.txs.filter(t => t.type === "expense" && t.period === "current").reduce((s, t) => s + t.amount, 0);
      const lastExp = state.txs.filter(t => t.type === "expense" && t.period === "last").reduce((s, t) => s + t.amount, 0);
      const monthDebt = state.debts.reduce((s, d) => s + d.monthly, 0);
      const remDebt = state.debts.reduce((s, d) => s + d.rem, 0);
      const totalSaved = state.goals.reduce((s, g) => s + g.current, 0);
      const nonDebtLast = Math.max(500, lastExp - monthDebt);
      const nextMonthSave = Math.max(0, salary - nonDebtLast - monthDebt);
      const debtPct = Math.round((monthDebt / salary) * 100);
      const safeLoanCap = Math.max(0, Math.round(salary * 0.33 - monthDebt));

      return { salary, totalBal, currExp, lastExp, monthDebt, remDebt, totalSaved, nextMonthSave, debtPct, safeLoanCap };
    }

    function calcZakatEstimate(m) {
      // Zakatable pool estimate: tracked savings + surplus balance after current expenses and monthly installments, checked against approximate Nisab threshold (~4,250 SAR)
      const zakatableBase = Math.max(0, m.totalSaved + Math.max(0, m.totalBal - m.currExp - m.monthDebt));
      const nisabThreshold = 4250;
      const eligible = zakatableBase >= nisabThreshold;
      const zakatAmount = eligible ? Math.round(zakatableBase * 0.025) : 0;
      return { zakatableBase, nisabThreshold, eligible, zakatAmount };
    }

    function renderAll() {
      const L = state.lang;
      const m = calcStats();
      const proActive = isPro();

      document.getElementById("top-user-label").textContent = `${state.user.name} • ${TEXTS[L].brandSubtitle}`;
      document.getElementById("pres-profile-tag").textContent = `${L === "ar" ? "ملف العرض:" : "Demo Profile:"} ${state.user.name} • ${fmt(m.salary)}`;
      document.getElementById("set-salary").value = m.salary;

      const badgeTop = document.getElementById("plan-badge-top");
      badgeTop.textContent = proActive
        ? (state.plan === "annual" ? (L === "ar" ? "رَصِد بلس سنوي 👑" : "Pro Annual 👑") : (L === "ar" ? "رَصِد بلس شهري 👑" : "Pro Monthly 👑"))
        : (L === "ar" ? "الباقة الأساسية" : "Basic Plan");
      badgeTop.className = proActive
        ? "px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-amber-400 text-emerald-950 cursor-pointer"
        : "px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-emerald-500/20 text-emerald-400 border border-emerald-400/30 cursor-pointer";

      document.getElementById("acc-sub-title").textContent = proActive
        ? (state.plan === "annual"
            ? (L === "ar" ? "الباقة الحالية: رَصِد بلس السنوي (220 SAR/سنة) 👑" : "Current Plan: Rasid Pro Annual (220 SAR/yr) 👑")
            : (L === "ar" ? "الباقة الحالية: رَصِد بلس الشهري (23 SAR/شهر) 👑" : "Current Plan: Rasid Pro Monthly (23 SAR/mo) 👑"))
        : (L === "ar" ? "الباقة الحالية: الباقة الأساسية (مجاناً)" : "Current Plan: Basic Free Plan");

      document.getElementById("ai-pro-lock").classList.toggle("hidden", proActive);
      document.getElementById("ai-unlocked-area").classList.toggle("hidden", !proActive);

      document.getElementById("acc-profile-details").innerHTML = `
        <div class="p-2.5 rounded-xl s-sub"><span class="t-dim block text-[10px]">${L === "ar" ? "الاسم" : "Name"}</span><strong class="t-main">${state.user.name}</strong></div>
        <div class="p-2.5 rounded-xl s-sub"><span class="t-dim block text-[10px]">${L === "ar" ? "الهوية" : "ID"}</span><strong class="t-main font-mono">${state.user.nid}</strong></div>
        <div class="p-2.5 rounded-xl s-sub"><span class="t-dim block text-[10px]">${L === "ar" ? "العمر" : "Age"}</span><strong class="text-emerald-400">${state.user.age} ${L === "ar" ? "سنة" : "yrs"}</strong></div>
        <div class="p-2.5 rounded-xl s-sub"><span class="t-dim block text-[10px]">${L === "ar" ? "الجوال" : "Mobile"}</span><strong class="t-main font-mono" dir="ltr">${state.user.phone}</strong></div>
      `;

      document.getElementById("ui-total-balance").textContent = m.totalBal.toLocaleString("en-US", { minimumFractionDigits: 2 });
      const pBank = state.banks[0];
      if (pBank) {
        document.getElementById("ui-primary-bank-label").textContent = `${L === "ar" ? "الحساب الرئيسي:" : "Primary:"} ${BANKS[pBank.key][L]}`;
        document.getElementById("ui-holder-name").textContent = pBank.holder;
        document.getElementById("ui-iban-text").textContent = pBank.iban.replace(/(.{4})/g, "$1 ").trim();
      }

      document.getElementById("ui-hero-banks").innerHTML = state.banks.map(b => `
        <span class="px-2.5 py-1 rounded-xl bg-black/25 text-[11px] font-bold">
          ${BANKS[b.key][L]}: <strong>${fmt(b.balance)}</strong>
        </span>
      `).join("");

      document.getElementById("ui-kpi-salary").textContent = fmt(m.salary);
      document.getElementById("ui-kpi-spent").textContent = fmt(m.currExp);
      document.getElementById("ui-kpi-spent-pct").textContent = `${Math.round((m.currExp / m.salary) * 100)}% ${L === "ar" ? "من الراتب" : "of salary"}`;
      document.getElementById("ui-kpi-debts").textContent = fmt(m.monthDebt);
      document.getElementById("ui-kpi-debt-pct").textContent = `${m.debtPct}% ${L === "ar" ? "استقطاع" : "ratio"}`;
      document.getElementById("ui-kpi-saved").textContent = fmt(m.totalSaved);

      document.getElementById("ui-next-month-msg").innerHTML = L === "ar"
        ? `استناداً إلى مصروفات الشهر الماضي (${fmt(m.lastExp)}) وأقساطك المجدولة، يُتوقع ادخار <strong class="text-emerald-400">${fmt(m.nextMonthSave)}</strong> الشهر القادم.`
        : `Based on last month's expenses (${fmt(m.lastExp)}) & scheduled installments, projected savings next month is <strong class="text-emerald-400">${fmt(m.nextMonthSave)}</strong>.`;
      document.getElementById("sav-next-headline").textContent = L === "ar"
        ? `الادخار المتوقع للشهر القادم: ${fmt(m.nextMonthSave)}`
        : `Projected Next Month Savings: ${fmt(m.nextMonthSave)}`;

      document.getElementById("home-goals-list").innerHTML = state.goals.map(g => {
        const pct = Math.min(100, Math.round((g.current / g.target) * 100));
        return `
          <div class="p-3 rounded-2xl s-sub space-y-1.5">
            <div class="flex justify-between text-xs font-bold">
              <span class="t-main">${g.name}</span>
              <span class="text-emerald-400">${fmt(g.current)} / ${fmt(g.target)}</span>
            </div>
            <div class="w-full h-2 rounded-full bg-black/25 overflow-hidden">
              <div class="h-full bg-emerald-400" style="width:${pct}%"></div>
            </div>
          </div>
        `;
      }).join("");

      document.getElementById("home-debts-list").innerHTML = state.debts.map(d => `
        <div class="p-3 rounded-2xl s-sub flex items-center justify-between text-xs">
          <div>
            <p class="font-bold t-main">${d.title}</p>
            <span class="t-dim text-[11px]">${L === "ar" ? "القسط:" : "Monthly:"} ${fmt(d.monthly)}</span>
          </div>
          <span class="px-2.5 py-1 rounded-lg font-extrabold ${d.paid ? "bg-emerald-500/20 text-emerald-400" : "bg-amber-500/20 text-amber-400"}">
            ${d.paid ? (L === "ar" ? "مسجل ✓" : "Recorded ✓") : (L === "ar" ? "مجدول" : "Scheduled")}
          </span>
        </div>
      `).join("");

      const renderTxRow = (t) => {
        const isInc = t.type === "income";
        const badge = t.src === "bank"
          ? (L === "ar" ? "رصد بنكي" : "Bank Tracked")
          : (L === "ar" ? "قيد يدوي" : "Manual Entry");
        return `
          <div class="p-3 rounded-2xl s-sub flex items-center justify-between gap-2 text-xs">
            <div>
              <p class="font-bold t-main">${t.title}</p>
              <span class="text-[10px] t-dim">${CATS[t.cat]?.[L] || ""} • ${badge} • ${t.date}</span>
            </div>
            <span class="font-extrabold ${isInc ? "text-emerald-400" : "text-rose-400"}" dir="ltr">
              ${isInc ? "+" : "-"}${fmt(t.amount)}
            </span>
          </div>
        `;
      };

      document.getElementById("home-tx-list").innerHTML = state.txs.filter(t => t.period === "current").slice(0, 5).map(renderTxRow).join("");
      document.getElementById("full-tx-container").innerHTML = state.txs.map(renderTxRow).join("");

      document.getElementById("sp-last-month").textContent = fmt(m.lastExp);
      document.getElementById("sp-curr-month").textContent = fmt(m.currExp);
      const diff = m.lastExp - m.currExp;
      document.getElementById("sp-diff-month").textContent = diff >= 0
        ? (L === "ar" ? `أقل بـ ${fmt(diff)} عن الشهر الماضي` : `Lower by ${fmt(diff)} vs last month`)
        : (L === "ar" ? `أعلى بـ ${fmt(Math.abs(diff))}` : `Higher by ${fmt(Math.abs(diff))}`);

      const currExpList = state.txs.filter(t => t.type === "expense" && t.period === "current");
      const totExp = currExpList.reduce((s, t) => s + t.amount, 0) || 1;
      const byCat = {};
      currExpList.forEach(t => byCat[t.cat] = (byCat[t.cat] || 0) + t.amount);

      document.getElementById("spending-bars").innerHTML = Object.entries(byCat).map(([k, val]) => {
        const pct = Math.round((val / totExp) * 100);
        const c = CATS[k] || CATS.shopping;
        return `
          <div class="p-3.5 rounded-2xl s-sub space-y-2">
            <div class="flex justify-between text-xs font-extrabold">
              <span class="t-main">${c[L]}</span>
              <span class="t-main">${fmt(val)} (${pct}%)</span>
            </div>
            <div class="w-full h-2.5 rounded-full bg-black/25 overflow-hidden">
              <div class="h-full rounded-full" style="width:${pct}%; background:${c.color}"></div>
            </div>
          </div>
        `;
      }).join("");

      document.getElementById("goals-grid").innerHTML = state.goals.map(g => {
        const pct = Math.min(100, Math.round((g.current / g.target) * 100));
        return `
          <div class="s-card rounded-3xl p-5 space-y-3">
            <h4 class="font-extrabold text-base t-main">${g.name}</h4>
            <div class="flex justify-between text-xs font-bold">
              <span class="text-emerald-400">${fmt(g.current)}</span>
              <span class="t-dim">/ ${fmt(g.target)} (${pct}%)</span>
            </div>
            <div class="w-full h-3 rounded-full bg-black/25 overflow-hidden">
              <div class="h-full bg-emerald-400" style="width:${pct}%"></div>
            </div>
            <button type="button" onclick="addToGoal('${g.id}')" class="w-full py-2 rounded-xl bg-emerald-500/20 hover:bg-emerald-500 hover:text-emerald-950 text-emerald-400 font-extrabold text-xs cursor-pointer">
              + 500 SAR
            </button>
          </div>
        `;
      }).join("");

      document.getElementById("debt-ratio-pill").textContent = `${m.debtPct}% ${m.debtPct <= 33 ? (L === "ar" ? "ضمن الحد" : "Within Limit") : (L === "ar" ? "مرتفع" : "High")}`;
      document.getElementById("debt-ratio-fill").style.width = `${Math.min(100, m.debtPct * 2)}%`;
      document.getElementById("debt-sum-rem").textContent = fmt(m.remDebt);
      document.getElementById("debt-sum-month").textContent = fmt(m.monthDebt);
      document.getElementById("debt-sum-safe").textContent = `${fmt(m.safeLoanCap)}/${L === "ar" ? "ش" : "mo"}`;

      document.getElementById("debts-grid").innerHTML = state.debts.map(d => `
        <div class="s-card rounded-3xl p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h4 class="font-extrabold text-sm t-main">${d.title}</h4>
            <span class="px-2.5 py-1 rounded-lg text-[11px] font-extrabold ${d.paid ? "bg-emerald-500/20 text-emerald-400" : "bg-rose-500/20 text-rose-400"}">
              ${d.paid ? (L === "ar" ? "مسجل ✓" : "Recorded ✓") : (L === "ar" ? "مجدول" : "Scheduled")}
            </span>
          </div>
          <div class="flex justify-between text-xs p-3 rounded-xl s-sub">
            <span>${L === "ar" ? "القسط الشهري:" : "Monthly:"} <strong class="text-amber-400">${fmt(d.monthly)}</strong></span>
            <span>${L === "ar" ? "المتبقي:" : "Remaining:"} <strong class="t-main">${fmt(d.rem)}</strong></span>
          </div>
          ${!d.paid ? `<button type="button" onclick="payDebt('${d.id}')" class="w-full py-2.5 rounded-xl bg-emerald-500 text-emerald-950 font-extrabold text-xs cursor-pointer">${L === "ar" ? "تسجيل قسط الشهر" : "Record Monthly Installment"}</button>` : ""}
        </div>
      `).join("");

      document.getElementById("account-banks-list").innerHTML = state.banks.map(b => `
        <div class="p-4 rounded-2xl s-sub space-y-1.5 text-xs">
          <div class="flex justify-between font-extrabold">
            <span class="t-main">${BANKS[b.key][L]}</span>
            <span class="text-emerald-400">${fmt(b.balance)}</span>
          </div>
          <p class="font-mono t-dim text-[11px]" dir="ltr">${b.iban}</p>
          <p class="t-sub text-[11px]">${b.holder} • ${b.nid}</p>
        </div>
      `).join("");

      if (window.lucide) lucide.createIcons();
    }

    function initAiWelcome() {
      const box = document.getElementById("ai-messages");
      if (box.children.length > 0) return;
      addAiBubble("ai", state.lang === "ar"
        ? "مرحباً بك في رَصِد بلس! أنا مستشارك المالي الذكي AI. أقرأ أرقامك ومصروفات الشهر الماضي وأقساطك وأحسب الزكاة الشرعية التقديرية (2.5% على الفائض والمدخرات فوق النصاب). اسألني عن الزكاة أو الادخار أو الأقساط!"
        : "Welcome to Rasid Pro! I'm your AI Financial Advisor. I analyze your figures, last month's expenses, installments, and calculate estimated 2.5% Zakat on surplus savings above Nisab. Ask me about Zakat, savings, or installments!"
      );
    }

    function addAiBubble(who, text) {
      const box = document.getElementById("ai-messages");
      const div = document.createElement("div");
      div.className = who === "user" ? "flex justify-end" : "flex justify-start";
      div.innerHTML = `
        <div class="${who === "user" ? "bg-emerald-500 text-emerald-950 font-bold" : "s-sub t-main"} px-4 py-3 rounded-2xl max-w-[85%] text-xs sm:text-sm leading-relaxed">
          ${text.replace(/\n/g, "<br>")}
        </div>
      `;
      box.appendChild(div);
      box.scrollTop = box.scrollHeight;
    }

    function quickAiPrompt(type) {
      if (!isPro()) {
        openModal("modal-sub");
        return;
      }
      const m = calcStats();
      const L = state.lang;
      let q = "";
      let ans = "";

      if (type === "lastMonth") {
        q = L === "ar" ? "حلل مصروفات الشهر الماضي والشهر الحالي" : "Analyze last month vs current month expenses";
        ans = L === "ar"
          ? `📊 **تحليل المصروفات:**\n• مصروفات الشهر الماضي: **${fmt(m.lastExp)}**، ومصروفات الشهر الحالي: **${fmt(m.currExp)}**.\n• خفض بند المطاعم والمقاهي بنسبة 20% يوفر نحو **420 SAR** شهرياً.`
          : `📊 **Expense Analysis:**\n• Last month expenses: **${fmt(m.lastExp)}**, current month: **${fmt(m.currExp)}**.\n• Trimming dining out by 20% frees up about **420 SAR/mo**.`;
      } else if (type === "nextSave") {
        q = L === "ar" ? "كم يُتوقع ادخاره الشهر القادم؟" : "How much is projected to be saved next month?";
        ans = L === "ar"
          ? `💰 **توقع الادخار للشهر القادم:**\n• الراتب الشهري: **${fmt(m.salary)}**\n• بعد خصم صرف الشهر الماضي والأقساط المجدولة (**${fmt(m.monthDebt)}**)، الفائض التقديري للادخار الشهر القادم هو **${fmt(m.nextMonthSave)}**.`
          : `💰 **Next Month Savings Forecast:**\n• Monthly Salary: **${fmt(m.salary)}**\n• Projected savings next month is **${fmt(m.nextMonthSave)}**.`;
      } else if (type === "loanAdvice") {
        q = L === "ar" ? "ما وضع نسبة الأقساط مقارنة بسقف 33%؟" : "How do installments compare to the 33% ceiling?";
        ans = L === "ar"
          ? `🏦 **تقييم الالتزامات الشهرية (حد 33%):**\n• الأقساط المجدولة الحالية: **${fmt(m.monthDebt)}** (${m.debtPct}% من الراتب).\n• ` +
            (m.safeLoanCap > 300
              ? `السقف الشهري المتبقي ضمن حد 33% هو **${fmt(m.safeLoanCap)} شهرياً**.`
              : `نسبة الاستقطاع قريبة من الحد الأقصى أو متجاوزة له، ويُفضل عدم إضافة التزامات جديدة حالياً.`)
          : `🏦 **Installment Ratio Evaluation (33% Ceiling):**\n• Current installments: **${fmt(m.monthDebt)}** (${m.debtPct}% of salary).\n• Remaining safe monthly room: **${fmt(m.safeLoanCap)}/mo**.`;
      } else if (type === "zakat") {
        const z = calcZakatEstimate(m);
        q = L === "ar" ? "احسب الزكاة الشرعية (2.5%) على الفائض والمدخرات فوق النصاب" : "Calculate 2.5% Zakat on surplus savings above Nisab";
        ans = L === "ar"
          ? `🕌 **حساب الزكاة التقديري (2.5%):**\n• الوعاء الزكوي التقديري (المدخرات + الفائض): **${fmt(z.zakatableBase)}**\n• حد النصاب التقديري: **${fmt(z.nisabThreshold)}**\n• ` +
            (z.eligible
              ? `مقدار الزكاة التقديري (2.5%) عند تمام الحول: **${fmt(z.zakatAmount)}**.`
              : `الوعاء الزكوي دون النصاب التقديري حالياً ولا تجب الزكاة حتى بلوغ النصاب وحولان الحول.`)
          : `🕌 **Estimated Zakat Calculation (2.5%):**\n• Estimated Zakatable Pool: **${fmt(z.zakatableBase)}**\n• Approx. Nisab Threshold: **${fmt(z.nisabThreshold)}**\n• ` +
            (z.eligible
              ? `Estimated Zakat (2.5%) upon completion of a lunar year: **${fmt(z.zakatAmount)}**.`
              : `Below Nisab threshold; Zakat applies once Nisab is reached and a lunar year passes.`);
      } else {
        const z = calcZakatEstimate(m);
        q = L === "ar" ? "تقرير شامل للملاءة والادخار والأقساط والزكاة" : "Full solvency, savings, installment & zakat report";
        ans = L === "ar"
          ? `✨ **تقرير رَصِد الشامل:**\n1. **إجمالي الرصيد المرصود:** ${fmt(m.totalBal)}\n2. **الادخار المتوقع الشهر القادم:** ${fmt(m.nextMonthSave)}\n3. **نسبة الأقساط:** ${m.debtPct}% (المتبقي ضمن 33%: ${fmt(m.safeLoanCap)}/ش)\n4. **الزكاة التقديرية (2.5%):** ${fmt(z.zakatAmount)}`
          : `✨ **Full Rasid Report:**\n1. **Tracked Balance:** ${fmt(m.totalBal)}\n2. **Next Month Savings:** ${fmt(m.nextMonthSave)}\n3. **Installment Ratio:** ${m.debtPct}% (Room under 33%: ${fmt(m.safeLoanCap)}/mo)\n4. **Estimated Zakat (2.5%):** ${fmt(z.zakatAmount)}`;
      }

      addAiBubble("user", q);
      setTimeout(() => addAiBubble("ai", ans), 250);
    }

    function sendAiMessage(e) {
      e.preventDefault();
      if (!isPro()) {
        openModal("modal-sub");
        return;
      }
      const input = document.getElementById("ai-input");
      const txt = input.value.trim();
      if (!txt) return;
      input.value = "";
      addAiBubble("user", txt);

      const m = calcStats();
      const L = state.lang;
      const lower = txt.toLowerCase();

      let reply = "";
      if (lower.includes("زكاة") || lower.includes("زكات") || lower.includes("نصاب") || lower.includes("zakat")) {
        const z = calcZakatEstimate(m);
        reply = L === "ar"
          ? `الوعاء الزكوي التقديري لمدخراتك وفائض أرصدتك هو **${fmt(z.zakatableBase)}**، والزكاة التقديرية بنسبة 2.5% عند تمام الحول هي **${fmt(z.zakatAmount)}** (يُراعى النصاب وحولان الحول الشرعي).`
          : `Your estimated zakatable pool is **${fmt(z.zakatableBase)}**, and estimated Zakat at 2.5% is **${fmt(z.zakatAmount)}** (subject to Nisab and one lunar year).`;
      } else if (lower.includes("ادخار") || lower.includes("ادخر") || lower.includes("save") || lower.includes("القادم")) {
        reply = L === "ar"
          ? `بناءً على راتبك (${fmt(m.salary)}) ومصروفات الشهر الماضي (${fmt(m.lastExp)})، الفائض التقديري للادخار الشهر القادم هو **${fmt(m.nextMonthSave)}**.`
          : `Based on your salary (${fmt(m.salary)}) and last month's expenses (${fmt(m.lastExp)}), projected next-month savings is **${fmt(m.nextMonthSave)}**.`;
      } else if (lower.includes("قسط") || lower.includes("دين") || lower.includes("ديون") || lower.includes("33") || lower.includes("loan") || lower.includes("debt")) {
        reply = L === "ar"
          ? `الأقساط المجدولة حالياً **${fmt(m.monthDebt)}** (${m.debtPct}% من الراتب). السقف الشهري المتبقي ضمن حد 33% هو **${fmt(m.safeLoanCap)}**.`
          : `Scheduled installments are currently **${fmt(m.monthDebt)}** (${m.debtPct}% of salary). Remaining room under 33% is **${fmt(m.safeLoanCap)}/mo**.`;
      } else {
        reply = L === "ar"
          ? `الراتب **${fmt(m.salary)}**، مصروفات الشهر الحالي **${fmt(m.currExp)}** (مقابل **${fmt(m.lastExp)}** الشهر الماضي)، والادخار المتوقع الشهر القادم **${fmt(m.nextMonthSave)}**.`
          : `Salary is **${fmt(m.salary)}**, current expenses **${fmt(m.currExp)}** (vs **${fmt(m.lastExp)}** last month), and projected next-month savings is **${fmt(m.nextMonthSave)}**.`;
      }

      setTimeout(() => addAiBubble("ai", reply), 300);
    }
  </script>
</body>
</html>
```