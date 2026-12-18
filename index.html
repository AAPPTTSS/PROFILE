<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>LifeOS — Personal Life Dashboard</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js for visual finance charts -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <!-- Sarabun Font (supports crisp English & Thai notes) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Sarabun', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            base: '#F8FAFC',
            surface: '#FFFFFF',
            ink: '#0F172A',
            muted: '#64748B',
            limeAccent: '#A3E635',
            limeDark: '#4D7C0F',
            obsidian: '#0F172A',
          },
          boxShadow: {
            soft: '0 4px 24px -4px rgba(15, 23, 42, 0.06)',
            island: '0 20px 50px -12px rgba(15, 23, 42, 0.45)',
          }
        }
      }
    };
  </script>

  <style>
    html, body {
      font-family: 'Sarabun', system-ui, -apple-system, sans-serif;
      background-color: var(--custom-bg, #F8FAFC);
      background-image: var(--custom-bg-image, none);
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      color: var(--custom-text, #0F172A);
      -webkit-tap-highlight-color: transparent;
    }
    .glass-card {
      background: var(--custom-card-bg, #FFFFFF);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid #E2E8F0;
      box-shadow: 0 4px 20px -4px rgba(15, 23, 42, 0.05);
    }
    .island-bar {
      background: rgba(15, 23, 42, 0.96);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }
    .nav-pill {
      transition: all 0.28s cubic-bezier(0.34, 1.56, 0.64, 1);
    }
    .tab-panel {
      animation: fadeSlide 0.25s ease-out;
    }
    @keyframes fadeSlide {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="min-h-screen bg-base text-ink pb-36 selection:bg-lime-200 selection:text-slate-900">

  <!-- ==================== TOP HEADER ==================== -->
  <header class="sticky top-0 z-30 border-b border-slate-200/80 bg-white/85 backdrop-blur-md">
    <div class="mx-auto flex max-w-5xl items-center justify-between px-4 py-3 sm:px-6">
      <div class="flex items-center gap-3">
        <div class="flex h-9 w-9 items-center justify-center rounded-xl bg-slate-900 text-lime-400 shadow-sm">
          <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/></svg>
        </div>
        <div>
          <div id="header-brand-name" class="text-sm font-extrabold tracking-tight text-slate-900">LifeOS</div>
          <div id="header-date" class="text-[11px] font-medium text-slate-500">Loading date...</div>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <!-- Notifications Button -->
        <button id="btn-enable-notif" type="button" title="Toggle Notifications" class="flex items-center gap-1.5 rounded-xl border border-slate-200 bg-slate-50 px-2.5 py-1.5 text-xs font-semibold text-slate-700 transition hover:border-lime-500 hover:bg-lime-50 hover:text-lime-800">
          <svg class="h-3.5 w-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
          <span id="notif-label" class="hidden sm:inline">Alerts</span>
        </button>

        <!-- Focus Timer Trigger -->
        <button id="btn-toggle-timer-modal" type="button" title="Focus Timer" class="flex items-center gap-1.5 rounded-xl border border-slate-200 bg-slate-50 px-2.5 py-1.5 text-xs font-semibold text-slate-700 transition hover:border-slate-900 hover:bg-slate-900 hover:text-lime-400">
          <svg class="h-3.5 w-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
          <span class="hidden sm:inline">Focus</span>
        </button>

        <!-- Command Palette Trigger -->
        <button id="btn-open-cmd" type="button" class="flex items-center gap-2 rounded-xl border border-slate-200 bg-slate-50 px-3 py-1.5 text-xs font-medium text-slate-600 transition hover:border-slate-400 hover:bg-white hover:text-slate-900">
          <svg class="h-3.5 w-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
          <span class="hidden sm:inline">Search</span>
          <kbd class="hidden rounded bg-slate-200/80 px-1.5 py-0.5 text-[10px] font-bold text-slate-600 sm:inline">Ctrl+K</kbd>
        </button>

        <!-- Settings Trigger (Theme & Appearance) -->
        <button id="btn-open-settings" type="button" title="Settings & Appearance" class="flex items-center gap-1.5 rounded-xl border border-slate-200 bg-slate-50 px-2.5 py-1.5 text-xs font-semibold text-slate-700 transition hover:border-slate-900 hover:bg-slate-900 hover:text-lime-400">
          <svg class="h-3.5 w-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.604.852.997 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
          <span class="hidden sm:inline">Settings</span>
        </button>

        <!-- Account / Cloud Sync Button -->
        <button id="btn-open-auth" type="button" title="Account & Sync" class="flex items-center gap-1.5 rounded-xl border border-slate-200 bg-slate-900 px-2.5 py-1.5 text-xs font-bold text-lime-400 transition hover:bg-slate-800">
          <svg class="h-3.5 w-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
          <span id="auth-btn-label" class="hidden sm:inline">Sign In</span>
        </button>
      </div>
    </div>
  </header>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main class="mx-auto max-w-5xl px-4 py-6 sm:px-6">

    <!-- ========== TAB 1: HOME (CLEAN OVERVIEW) ========== -->
    <section id="tab-home" class="tab-panel space-y-6">
      <!-- Hero Command Center -->
      <div class="relative overflow-hidden rounded-3xl bg-slate-900 p-6 text-white shadow-xl sm:p-8">
        <div class="pointer-events-none absolute -right-16 -top-16 h-64 w-64 rounded-full bg-lime-400/20 blur-3xl"></div>
        <div class="pointer-events-none absolute -bottom-20 left-10 h-56 w-56 rounded-full bg-sky-400/15 blur-3xl"></div>

        <div class="relative z-10 flex flex-col gap-6 md:flex-row md:items-center md:justify-between">
          <div>
            <div class="mb-2 inline-flex items-center gap-2 rounded-full border border-lime-400/30 bg-lime-400/10 px-3 py-1 text-[11px] font-semibold uppercase tracking-wider text-lime-300">
              <span class="h-1.5 w-1.5 animate-pulse rounded-full bg-lime-400"></span>
              <span id="hero-status-badge">Active Overview</span>
            </div>
            <h1 id="hero-greeting" class="text-2xl font-extrabold tracking-tight sm:text-3xl">Good Afternoon</h1>
            <p class="mt-1 text-sm text-slate-300">Your clinical shift countdown, packing checklist, and activity snapshot.</p>
          </div>

          <!-- Shift Countdown Box (Remaining Time Until Shift Ends / Next Shift) -->
          <div class="rounded-2xl border border-white/10 bg-white/5 p-4 backdrop-blur-md md:min-w-[260px]">
            <div id="countdown-label" class="text-[11px] font-semibold uppercase tracking-wider text-lime-300">Checking Shift...</div>
            <div id="countdown-timer" class="mt-1 font-mono text-2xl font-extrabold tracking-tight text-white">--h --m --s</div>
            <div id="countdown-sub" class="mt-1 text-xs text-slate-300">No upcoming shift scheduled</div>
          </div>
        </div>
      </div>

      <!-- 3 Clean Bento Stat Cards (No Finance / No Research / No Daily Habits) -->
      <div class="grid grid-cols-1 gap-4 sm:grid-cols-3">
        <div class="glass-card rounded-2xl p-5">
          <div class="flex items-center justify-between">
            <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Today's Shift</span>
            <span class="rounded-lg bg-lime-100 p-1.5 text-lime-700">
              <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
            </span>
          </div>
          <div id="home-today-shift" class="mt-3 text-xl font-extrabold text-slate-900">Off Day</div>
          <div id="home-today-loc" class="mt-0.5 text-xs text-slate-500">Rest & review notes</div>
        </div>

        <div class="glass-card rounded-2xl p-5">
          <div class="flex items-center justify-between">
            <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Procedures Done</span>
            <span class="rounded-lg bg-sky-100 p-1.5 text-sky-700">
              <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>
            </span>
          </div>
          <div id="home-proc-count" class="mt-3 text-xl font-extrabold text-slate-900">0 / 0</div>
          <div class="mt-2 h-1.5 w-full overflow-hidden rounded-full bg-slate-100">
            <div id="home-proc-bar" class="h-full rounded-full bg-slate-900 transition-all" style="width: 0%"></div>
          </div>
        </div>

        <div class="glass-card rounded-2xl p-5">
          <div class="flex items-center justify-between">
            <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Needs Review</span>
            <span class="rounded-lg bg-amber-100 p-1.5 text-amber-700">
              <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>
            </span>
          </div>
          <div id="home-review-count" class="mt-3 text-xl font-extrabold text-slate-900">0 Topics</div>
          <div class="mt-0.5 text-xs text-slate-500">Flagged in Knowledge Base</div>
        </div>
      </div>

      <!-- Quick Notes Thread (Home) -->
      <aside class="glass-card rounded-3xl p-5">
        <div class="mb-4 flex items-center justify-between border-b border-slate-100 pb-3">
          <div>
            <h2 class="text-sm font-extrabold text-slate-900">Notes Thread</h2>
            <p class="text-[11px] text-slate-500">Post on the left and scroll your feed on the right.</p>
          </div>
          <span class="remark-count rounded-full bg-slate-100 px-2.5 py-0.5 text-[11px] font-bold text-slate-600">0 threads</span>
        </div>

        <div class="grid grid-cols-1 gap-5 lg:grid-cols-12">
          <!-- Left: Composer -->
          <div class="lg:col-span-5">
            <form class="form-remark space-y-2.5 rounded-2xl border border-slate-200/80 bg-slate-50/70 p-3.5 lg:sticky lg:top-20">
              <textarea rows="4" placeholder="What's happening or what did you learn today?" class="input-remark-text w-full resize-none rounded-xl border border-slate-200 bg-white px-3.5 py-2.5 text-xs text-slate-900 outline-none focus:border-slate-900" required></textarea>
              <div class="flex items-center gap-2">
                <input type="text" placeholder="Optional #tag" class="input-remark-tag flex-1 rounded-xl border border-slate-200 bg-white px-3 py-1.5 text-[11px] text-slate-700 outline-none focus:border-slate-900" />
                <button type="submit" class="shrink-0 rounded-full bg-slate-900 px-5 py-1.5 text-xs font-bold text-lime-400 transition hover:bg-slate-800">Post</button>
              </div>
            </form>
          </div>

          <!-- Right: Scrollable X-Style Feed -->
          <div class="lg:col-span-7 lg:border-l lg:border-slate-100 lg:pl-5">
            <div class="remark-feed max-h-[540px] divide-y divide-slate-100 overflow-y-auto pr-1"></div>
          </div>
        </div>
      </aside>

      <!-- Packing & Rotation Checklist -->
      <div class="glass-card rounded-3xl p-5 sm:p-6">
        <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">Packing & Rotation Checklist</h2>
            <p class="text-xs text-slate-500">Prepare essentials before hospital rotations or trips.</p>
          </div>
          <div class="flex items-center gap-3">
            <span id="pack-progress-text" class="text-xs font-bold text-slate-700">0 / 0 packed</span>
            <div class="h-2 w-24 overflow-hidden rounded-full bg-slate-100">
              <div id="pack-progress-bar" class="h-full rounded-full bg-lime-500 transition-all" style="width: 0%"></div>
            </div>
          </div>
        </div>

        <form id="form-pack" class="mt-4 flex gap-2">
          <input id="input-pack-item" type="text" placeholder="Add item (e.g., Stethoscope, Scrubs, Train Ticket)..." class="flex-1 rounded-xl border border-slate-200 bg-slate-50 px-3.5 py-2 text-xs text-slate-900 outline-none focus:border-slate-900 focus:bg-white" required />
          <button type="submit" class="rounded-xl bg-slate-900 px-4 py-2 text-xs font-bold text-lime-400 transition hover:bg-slate-800">Add</button>
        </form>

        <div id="pack-list" class="mt-4 grid grid-cols-1 gap-2 sm:grid-cols-2"></div>
      </div>

      <!-- Activity Heatmap (GitHub Style) -->
      <div class="glass-card rounded-3xl p-5 sm:p-6">
        <div class="mb-3 flex items-center justify-between">
          <div>
            <h2 class="text-sm font-extrabold text-slate-900">Activity Heatmap</h2>
            <p class="text-xs text-slate-500">Last 12 weeks of logged shifts, notes, and actions.</p>
          </div>
          <div class="flex items-center gap-1.5 text-[10px] font-medium text-slate-500">
            <span>Less</span>
            <span class="h-2.5 w-2.5 rounded-sm bg-slate-100"></span>
            <span class="h-2.5 w-2.5 rounded-sm bg-lime-200"></span>
            <span class="h-2.5 w-2.5 rounded-sm bg-lime-400"></span>
            <span class="h-2.5 w-2.5 rounded-sm bg-lime-600"></span>
            <span>More</span>
          </div>
        </div>
        <div id="activity-heatmap" class="flex gap-1 overflow-x-auto pb-1 no-scrollbar"></div>
      </div>
    </section>

    <!-- ========== TAB 2: SHIFTS, PROCEDURES & CASE REPORTS ========== -->
    <section id="tab-shifts" class="tab-panel hidden space-y-6">
      <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <h1 class="text-2xl font-extrabold tracking-tight text-slate-900">Shifts & Clinical Log</h1>
          <p class="text-xs text-slate-500">Monthly / Weekly duty calendar, procedure counter, and case reports.</p>
        </div>
        <div class="flex items-center gap-2">
          <div class="flex rounded-xl border border-slate-200 bg-white p-1">
            <button id="btn-shift-month" type="button" class="rounded-lg bg-slate-900 px-3 py-1.5 text-xs font-bold text-lime-400">Month</button>
            <button id="btn-shift-week" type="button" class="rounded-lg px-3 py-1.5 text-xs font-semibold text-slate-600">Week</button>
          </div>
          <button id="btn-toggle-shift-form" type="button" class="rounded-xl bg-slate-900 px-3.5 py-2 text-xs font-bold text-lime-400 transition hover:bg-slate-800">+ Add Shift</button>
        </div>
      </div>

      <!-- Shift Summary & Stipend Calculator -->
      <div class="grid grid-cols-1 gap-3 sm:grid-cols-3">
        <div class="glass-card rounded-2xl p-4">
          <div class="text-[11px] font-semibold uppercase tracking-wider text-slate-500">Total Duty Hours</div>
          <div id="shift-total-hours" class="mt-1 text-xl font-extrabold text-slate-900">0 hrs</div>
        </div>
        <div class="glass-card rounded-2xl p-4">
          <div class="text-[11px] font-semibold uppercase tracking-wider text-slate-500">Rate / Shift (THB)</div>
          <input id="input-shift-rate" type="number" min="0" step="50" class="mt-1 w-full rounded-lg border border-slate-200 bg-slate-50 px-2.5 py-1 text-sm font-bold text-slate-900 outline-none focus:border-slate-900" />
        </div>
        <div class="glass-card rounded-2xl p-4">
          <div class="text-[11px] font-semibold uppercase tracking-wider text-slate-500">Estimated Stipend</div>
          <div id="shift-total-pay" class="mt-1 text-xl font-extrabold text-lime-700">0 THB</div>
        </div>
      </div>

      <!-- Add Shift Form -->
      <form id="form-shift" class="glass-card hidden grid-cols-1 gap-3 rounded-2xl p-4 sm:grid-cols-6">
        <input id="input-shift-date" type="date" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs text-slate-900 outline-none focus:border-slate-900" required />
        <select id="input-shift-type" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs text-slate-900 outline-none focus:border-slate-900">
          <option value="Morning">Morning</option>
          <option value="Afternoon">Afternoon</option>
          <option value="Night">Night</option>
          <option value="Custom">Custom Time</option>
          <option value="Off">Off Day</option>
        </select>
        <input id="input-shift-start" type="time" value="08:00" title="Start Time" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs text-slate-900 outline-none focus:border-slate-900" />
        <input id="input-shift-end" type="time" value="16:00" title="End Time" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs text-slate-900 outline-none focus:border-slate-900" />
        <input id="input-shift-loc" type="text" placeholder="Ward / Hospital" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs text-slate-900 outline-none focus:border-slate-900" required />
        <button type="submit" class="rounded-xl bg-slate-900 px-4 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">Save Shift</button>
      </form>

      <!-- Calendar Card -->
      <div class="glass-card rounded-3xl p-4 sm:p-6">
        <div class="mb-4 flex items-center justify-between">
          <button id="btn-cal-prev" type="button" class="rounded-xl border border-slate-200 px-3 py-1.5 text-xs font-bold text-slate-700 hover:bg-slate-100">Prev</button>
          <h2 id="cal-title" class="text-sm font-extrabold text-slate-900">Month Year</h2>
          <button id="btn-cal-next" type="button" class="rounded-xl border border-slate-200 px-3 py-1.5 text-xs font-bold text-slate-700 hover:bg-slate-100">Next</button>
        </div>
        <div class="mb-2 grid grid-cols-7 gap-1 text-center text-[11px] font-bold text-slate-400">
          <div>Sun</div><div>Mon</div><div>Tue</div><div>Wed</div><div>Thu</div><div>Fri</div><div>Sat</div>
        </div>
        <div id="shift-calendar-grid" class="grid grid-cols-7 gap-1.5"></div>
      </div>

      <!-- Collapsible Clinical Procedures Log -->
      <div class="glass-card overflow-hidden rounded-3xl">
        <button id="btn-toggle-proc-panel" type="button" class="flex w-full items-center justify-between p-5 text-left transition hover:bg-slate-50">
          <div class="flex items-center gap-3">
            <span class="flex h-9 w-9 items-center justify-center rounded-xl bg-slate-900 text-lime-400">
              <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>
            </span>
            <div>
              <div class="text-sm font-extrabold text-slate-900">Clinical Procedures Log</div>
              <div id="proc-summary-text" class="text-xs text-slate-500">0 / 0 completed</div>
            </div>
          </div>
          <div class="flex items-center gap-3">
            <div class="hidden h-2 w-28 overflow-hidden rounded-full bg-slate-100 sm:block">
              <div id="proc-summary-bar" class="h-full rounded-full bg-lime-500 transition-all" style="width: 0%"></div>
            </div>
            <svg id="proc-chevron" class="h-4 w-4 text-slate-500 transition-transform" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"/></svg>
          </div>
        </button>

        <div id="proc-panel-body" class="hidden border-t border-slate-100 p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div id="proc-cat-filters" class="flex flex-wrap gap-1.5"></div>
            <button id="btn-toggle-proc-form" type="button" class="rounded-xl border border-slate-200 bg-white px-3 py-1.5 text-xs font-bold text-slate-800 hover:bg-slate-900 hover:text-lime-400">+ Add Procedure</button>
          </div>

          <form id="form-proc" class="hidden grid-cols-1 gap-2 rounded-2xl border border-slate-200 bg-slate-50 p-3 sm:grid-cols-12">
            <input id="input-proc-name" type="text" placeholder="Procedure name (e.g., Endotracheal Intubation)" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-5" required />
            <select id="input-proc-cat" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-3">
              <option value="Airway">Airway</option>
              <option value="IV/Access">IV/Access</option>
              <option value="Trauma">Trauma</option>
              <option value="Cardiac">Cardiac</option>
              <option value="Other">Other</option>
            </select>
            <input id="input-proc-target" type="number" min="1" value="10" placeholder="Target" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2" required />
            <button type="submit" class="rounded-xl bg-slate-900 px-3 py-2 text-xs font-bold text-lime-400 sm:col-span-2">Save</button>
          </form>

          <div id="proc-list" class="space-y-2.5"></div>
        </div>
      </div>

      <!-- Collapsible Case Reports & Attachments -->
      <div class="glass-card overflow-hidden rounded-3xl">
        <button id="btn-toggle-case-panel" type="button" class="flex w-full items-center justify-between p-5 text-left transition hover:bg-slate-50">
          <div class="flex items-center gap-3">
            <span class="flex h-9 w-9 items-center justify-center rounded-xl bg-sky-100 text-sky-700">
              <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>
            </span>
            <div>
              <div class="text-sm font-extrabold text-slate-900">Case Reports & Attachments</div>
              <div id="case-summary-text" class="text-xs text-slate-500">0 reports attached</div>
            </div>
          </div>
          <svg id="case-chevron" class="h-4 w-4 text-slate-500 transition-transform" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"/></svg>
        </button>

        <div id="case-panel-body" class="hidden border-t border-slate-100 p-5 space-y-4">
          <form id="form-case" class="grid grid-cols-1 gap-2.5 rounded-2xl border border-slate-200 bg-slate-50 p-3.5 sm:grid-cols-12">
            <input id="input-case-title" type="text" placeholder="Case title (e.g., Acute STEMI Transfer)" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-4" required />
            <select id="input-case-cat" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2">
              <option value="Trauma">Trauma</option>
              <option value="Cardiac">Cardiac</option>
              <option value="Medical">Medical</option>
              <option value="OB/GYN">OB/GYN</option>
              <option value="Pediatric">Pediatric</option>
            </select>
            <input id="input-case-date" type="date" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2" />
            <input id="input-case-link" type="url" placeholder="Drive / PDF URL (optional)" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-4" />
            <input id="input-case-file" type="file" accept=".pdf,.png,.jpg,.jpeg,.doc,.docx" class="text-xs text-slate-600 file:mr-3 file:rounded-lg file:border-0 file:bg-slate-200 file:px-3 file:py-1.5 file:text-xs file:font-semibold sm:col-span-9" />
            <button type="submit" class="rounded-xl bg-slate-900 px-4 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800 sm:col-span-3">Add Report</button>
          </form>

          <div id="case-list" class="space-y-2"></div>
        </div>
      </div>
    </section>

    <!-- ========== TAB 3: STUDY (PERSONAL KNOWLEDGE BASE) ========== -->
    <section id="tab-study" class="tab-panel hidden space-y-6">
      <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <h1 class="text-2xl font-extrabold tracking-tight text-slate-900">Knowledge Base</h1>
          <p class="text-xs text-slate-500">Save and update clinical guidelines, disease notes, and key takeaways.</p>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button id="btn-open-quiz" type="button" class="rounded-xl border border-lime-400 bg-lime-100 px-3 py-1.5 text-xs font-bold text-lime-900 transition hover:bg-lime-200">Quick Quiz</button>
          <button id="btn-filter-review" type="button" class="rounded-xl border border-amber-300 bg-amber-50 px-3 py-1.5 text-xs font-bold text-amber-800 transition hover:bg-amber-100">Needs Review</button>
          <button id="btn-toggle-study-form" type="button" class="rounded-xl bg-slate-900 px-3.5 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">+ Add Entry</button>
        </div>
      </div>

      <!-- Synced Notes Thread (Study) -->
      <aside class="glass-card rounded-3xl p-5">
        <div class="mb-4 flex items-center justify-between border-b border-slate-100 pb-3">
          <div>
            <h2 class="text-sm font-extrabold text-slate-900">Notes Thread</h2>
            <p class="text-[11px] text-slate-500">Synced with your Home screen — post and reply anytime.</p>
          </div>
          <span class="remark-count rounded-full bg-slate-100 px-2.5 py-0.5 text-[11px] font-bold text-slate-600">0 threads</span>
        </div>

        <div class="grid grid-cols-1 gap-5 lg:grid-cols-12">
          <!-- Left: Composer -->
          <div class="lg:col-span-5">
            <form class="form-remark space-y-2.5 rounded-2xl border border-slate-200/80 bg-slate-50/70 p-3.5 lg:sticky lg:top-20">
              <textarea rows="4" placeholder="What's happening or what did you learn today?" class="input-remark-text w-full resize-none rounded-xl border border-slate-200 bg-white px-3.5 py-2.5 text-xs text-slate-900 outline-none focus:border-slate-900" required></textarea>
              <div class="flex items-center gap-2">
                <input type="text" placeholder="Optional #tag" class="input-remark-tag flex-1 rounded-xl border border-slate-200 bg-white px-3 py-1.5 text-[11px] text-slate-700 outline-none focus:border-slate-900" />
                <button type="submit" class="shrink-0 rounded-full bg-slate-900 px-5 py-1.5 text-xs font-bold text-lime-400 transition hover:bg-slate-800">Post</button>
              </div>
            </form>
          </div>

          <!-- Right: Scrollable X-Style Feed -->
          <div class="lg:col-span-7 lg:border-l lg:border-slate-100 lg:pl-5">
            <div class="remark-feed max-h-[540px] divide-y divide-slate-100 overflow-y-auto pr-1"></div>
          </div>
        </div>
      </aside>

      <form id="form-study" class="glass-card hidden grid-cols-1 gap-3 rounded-2xl p-4 sm:grid-cols-2">
        <input id="input-study-topic" type="text" placeholder="Topic / Disease (e.g., Cardiac Arrest, Sepsis)" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs outline-none focus:border-slate-900" required />
        <input id="input-study-guideline" type="text" placeholder="Guideline / Version (e.g., Updated 2025)" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs outline-none focus:border-slate-900" />
        <textarea id="input-study-notes" rows="2" placeholder="Key takeaways, dosages, or clinical pearls..." class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2" required></textarea>
        <input id="input-study-link" type="url" placeholder="Reference URL (optional)" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs outline-none focus:border-slate-900" />
        <button type="submit" class="rounded-xl bg-slate-900 px-4 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">Save Entry</button>
      </form>

      <!-- Knowledge Base Entries -->
      <div id="study-list" class="grid grid-cols-1 gap-4 sm:grid-cols-2"></div>

      <!-- Search & Interactive Differential / Knowledge Map (Bottom) -->
      <div class="glass-card rounded-3xl p-5 space-y-4">
        <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
          <div>
            <h2 class="text-sm font-extrabold text-slate-900">Differential & Knowledge Map</h2>
            <p class="text-xs text-slate-500">Search a symptom, keyword, or disease to link matching notes and guidelines.</p>
          </div>
          <div class="relative w-full sm:w-72">
            <svg class="pointer-events-none absolute left-3 top-2.5 h-3.5 w-3.5 text-slate-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
            <input id="input-study-search" type="text" placeholder="Search (e.g., shock, airway, ECG)..." class="w-full rounded-xl border border-slate-200 bg-slate-50 py-2 pl-9 pr-3 text-xs text-slate-900 outline-none focus:border-slate-900 focus:bg-white" />
          </div>
        </div>

        <div class="grid grid-cols-1 gap-4 lg:grid-cols-12">
          <!-- Interactive SVG Map -->
          <div class="relative overflow-hidden rounded-2xl border border-slate-200 bg-slate-50/80 lg:col-span-8">
            <svg id="study-map-svg" viewBox="0 0 640 300" class="h-64 w-full select-none sm:h-72"></svg>
          </div>
          <!-- Selected Node Detail / Guideline Preview -->
          <div id="study-map-detail" class="flex flex-col justify-between rounded-2xl border border-slate-200 bg-white p-4 lg:col-span-4">
            <div>
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Selected Node</div>
              <div class="mt-2 text-xs text-slate-500">Click any disease node on the map to view its notes and updated guideline.</div>
            </div>
          </div>
        </div>

        <!-- Auto Summary Strip for Recent Knowledge Updates -->
        <div id="study-auto-summary" class="flex flex-wrap items-center justify-between gap-2 rounded-2xl border border-lime-200 bg-lime-50/60 px-4 py-2.5 text-xs text-slate-800">
          <div class="flex items-center gap-2">
            <span class="h-2 w-2 rounded-full bg-lime-500"></span>
            <span id="study-summary-text" class="font-semibold">Loading knowledge summary...</span>
          </div>
          <span id="study-summary-links" class="text-[11px] font-bold text-lime-800"></span>
        </div>
      </div>
    </section>

    <!-- ========== TAB 4: RESEARCH (KANBAN BOARD) ========== -->
    <section id="tab-research" class="tab-panel hidden space-y-6">
      <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <h1 class="text-2xl font-extrabold tracking-tight text-slate-900">Research Tracker</h1>
          <p class="text-xs text-slate-500">Manage milestones from data collection to final submission.</p>
        </div>
        <button id="btn-toggle-res-form" type="button" class="rounded-xl bg-slate-900 px-3.5 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">+ Add Task</button>
      </div>

      <form id="form-res" class="glass-card hidden grid-cols-1 gap-2.5 rounded-2xl p-4 sm:grid-cols-4">
        <input id="input-res-title" type="text" placeholder="Task title (e.g., Clean Excel dataset)" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2" required />
        <select id="input-res-status" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs outline-none focus:border-slate-900">
          <option value="To Do">To Do</option>
          <option value="In Progress">In Progress</option>
          <option value="Review">Review</option>
          <option value="Done">Done</option>
        </select>
        <button type="submit" class="rounded-xl bg-slate-900 px-4 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">Add Task</button>
      </form>

      <div id="research-board" class="grid grid-cols-1 gap-4 md:grid-cols-4"></div>

      <!-- Research File & Version Vault -->
      <div class="glass-card rounded-3xl p-5 sm:p-6 space-y-4">
        <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">Research File & Version Vault</h2>
            <p class="text-xs text-slate-500">Track versions, highlight the latest file, and filter by category.</p>
          </div>
          <button id="btn-toggle-rfile-form" type="button" class="rounded-xl border border-slate-200 bg-white px-3.5 py-2 text-xs font-bold text-slate-900 transition hover:bg-slate-900 hover:text-lime-400">+ Add File</button>
        </div>

        <!-- Add File Form -->
        <form id="form-rfile" class="hidden grid-cols-1 gap-2.5 rounded-2xl border border-slate-200 bg-slate-50 p-3.5 sm:grid-cols-12">
          <input id="input-rfile-name" type="text" placeholder="File name (e.g., Thesis_Chapter3_Clean)" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-4" required />
          <input id="input-rfile-ver" type="text" placeholder="Ver (e.g., v2.1)" value="v1.0" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2" />
          <select id="input-rfile-cat" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2">
            <option value="Proposal">Proposal</option>
            <option value="Data">Data</option>
            <option value="Manuscript">Manuscript</option>
            <option value="Slide">Slide</option>
            <option value="Ref">Ref</option>
          </select>
          <select id="input-rfile-status" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2">
            <option value="Draft">Draft</option>
            <option value="Final">Final</option>
            <option value="Submitted">Submitted</option>
            <option value="Archive">Archive</option>
          </select>
          <input id="input-rfile-date" type="date" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2" />
          <input id="input-rfile-link" type="url" placeholder="Google Drive / OneDrive / PDF URL (optional)" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-6" />
          <input id="input-rfile-note" type="text" placeholder="What changed in this version?" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-4" />
          <button type="submit" class="rounded-xl bg-slate-900 px-3 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800 sm:col-span-2">Save File</button>
        </form>

        <!-- Search & Category Filter -->
        <div class="flex flex-col gap-2 sm:flex-row sm:items-center sm:justify-between">
          <div id="rfile-cat-filters" class="flex flex-wrap gap-1.5"></div>
          <input id="input-rfile-search" type="text" placeholder="Search files..." class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-1.5 text-xs outline-none focus:border-slate-900 sm:w-52" />
        </div>

        <div id="rfile-list" class="space-y-2.5"></div>
      </div>
    </section>

    <!-- ========== TAB 5: FINANCE (VISUAL CHARTS) ========== -->
    <section id="tab-finance" class="tab-panel hidden space-y-6">
      <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <h1 class="text-2xl font-extrabold tracking-tight text-slate-900">Finance</h1>
          <p class="text-xs text-slate-500">Quick entries with visual spending breakdowns and monthly budget tracking.</p>
        </div>
        <div class="glass-card flex items-center gap-2 rounded-2xl px-3.5 py-2">
          <span class="text-[11px] font-bold uppercase tracking-wider text-slate-500">Monthly Budget</span>
          <input id="input-budget" type="number" min="0" step="100" class="w-28 rounded-lg border border-slate-200 bg-slate-50 px-2.5 py-1 text-right text-xs font-extrabold text-slate-900 outline-none focus:border-slate-900" />
          <span class="text-xs font-bold text-slate-500">THB</span>
        </div>
      </div>

      <!-- Budget Progress Bar -->
      <div class="glass-card rounded-2xl p-5">
        <div class="mb-2 flex items-center justify-between text-xs font-bold">
          <span class="text-slate-600">Budget Usage</span>
          <span id="fin-budget-text" class="text-slate-900">0 / 0 THB</span>
        </div>
        <div class="h-2.5 w-full overflow-hidden rounded-full bg-slate-100">
          <div id="fin-budget-bar" class="h-full rounded-full bg-lime-500 transition-all" style="width: 0%"></div>
        </div>
      </div>

      <!-- Quick Add Form -->
      <form id="form-fin" class="glass-card grid grid-cols-1 gap-2.5 rounded-2xl p-4 sm:grid-cols-12">
        <input id="input-fin-amount" type="number" min="1" step="any" placeholder="Amount" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-bold text-slate-900 outline-none focus:border-slate-900 sm:col-span-2" required />
        <select id="input-fin-type" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-semibold text-slate-900 outline-none focus:border-slate-900 sm:col-span-2">
          <option value="expense">Expense</option>
          <option value="income">Income</option>
        </select>
        <select id="input-fin-cat" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-semibold text-slate-900 outline-none focus:border-slate-900 sm:col-span-2">
          <option value="Food">Food</option>
          <option value="Transport">Transport</option>
          <option value="Supplies">Supplies</option>
          <option value="Bills">Bills</option>
          <option value="Other">Other</option>
        </select>
        <input id="input-fin-note" type="text" placeholder="Note (optional)" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs text-slate-900 outline-none focus:border-slate-900 sm:col-span-4" />
        <button type="submit" class="rounded-xl bg-slate-900 px-4 py-2 text-xs font-bold text-lime-400 transition hover:bg-slate-800 sm:col-span-2">Add</button>
      </form>

      <!-- Visual Charts -->
      <div class="grid grid-cols-1 gap-4 md:grid-cols-2">
        <div class="glass-card rounded-3xl p-5">
          <h2 class="mb-3 text-xs font-extrabold uppercase tracking-wider text-slate-500">Expenses by Category</h2>
          <div class="relative h-56 w-full">
            <canvas id="chart-cat"></canvas>
          </div>
        </div>
        <div class="glass-card rounded-3xl p-5">
          <h2 class="mb-3 text-xs font-extrabold uppercase tracking-wider text-slate-500">Income vs Expense</h2>
          <div class="relative h-56 w-full">
            <canvas id="chart-bar"></canvas>
          </div>
        </div>
      </div>

      <!-- Recent Entries -->
      <div class="glass-card rounded-3xl p-5">
        <h2 class="mb-3 text-xs font-extrabold uppercase tracking-wider text-slate-500">Recent Entries</h2>
        <div id="fin-list" class="space-y-2"></div>
      </div>
    </section>

    <!-- ========== TAB 6: PROFILE & PORTFOLIO ========== -->
    <section id="tab-profile" class="tab-panel hidden space-y-6">
      <!-- Profile Banner Card -->
      <div class="glass-card overflow-hidden rounded-3xl">
        <div class="relative bg-slate-900 px-6 py-7 text-white">
          <div class="pointer-events-none absolute -right-12 -top-12 h-44 w-44 rounded-full bg-lime-400/20 blur-2xl"></div>
          <div class="pointer-events-none absolute -bottom-16 left-8 h-40 w-40 rounded-full bg-sky-400/20 blur-2xl"></div>

          <div class="relative z-10 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
            <div class="flex items-center gap-4">
              <div id="prof-avatar" class="flex h-16 w-16 shrink-0 items-center justify-center rounded-2xl border border-white/15 bg-lime-400 text-xl font-extrabold text-slate-900 shadow-lg">
                OS
              </div>
              <div>
                <div class="flex flex-wrap items-center gap-2">
                  <h1 id="prof-display-name" class="text-xl font-extrabold tracking-tight text-white">Clinical Portfolio</h1>
                  <span id="prof-display-username" class="hidden rounded-full border border-white/15 bg-white/10 px-2.5 py-0.5 text-[11px] font-bold text-lime-300">@username</span>
                </div>
                <p id="prof-display-name-th" class="text-xs font-semibold text-lime-300"></p>
                <p id="prof-display-subtitle" class="mt-0.5 text-xs font-medium text-slate-300">Personal LifeOS • Shifts, Research & Achievements</p>
                <div id="prof-display-meta" class="mt-1.5 flex flex-wrap items-center gap-2 text-[11px] text-slate-300"></div>
              </div>
            </div>
            <div class="flex flex-wrap gap-2">
              <button id="btn-toggle-prof-edit" type="button" class="rounded-xl border border-lime-400/40 bg-lime-400/15 px-3.5 py-2 text-xs font-bold text-lime-300 backdrop-blur transition hover:bg-lime-400/25">Edit Profile</button>
            </div>
          </div>
          <p id="prof-display-bio" class="relative z-10 mt-4 hidden rounded-2xl border border-white/10 bg-white/5 px-4 py-3 text-xs leading-relaxed text-slate-200"></p>
        </div>

        <!-- Editable Profile Form (Collapsible) -->
        <form id="form-profile" class="hidden grid-cols-1 gap-3 border-b border-slate-100 bg-slate-50/90 p-5 sm:grid-cols-12">
          <div class="sm:col-span-3">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">App / Brand Name</label>
            <input id="input-prof-brand" type="text" placeholder="e.g., LifeOS / MyPortfolio" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-3">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Username (@handle)</label>
            <input id="input-prof-username" type="text" placeholder="e.g., dr.somchai" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-2">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Avatar Initials</label>
            <input id="input-prof-initials" type="text" maxlength="3" placeholder="OS" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs uppercase outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-4">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">License / ID No.</label>
            <input id="input-prof-license" type="text" placeholder="e.g., ว.12345 / Staff ID" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-6">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Full Name (English)</label>
            <input id="input-prof-name-en" type="text" placeholder="e.g., Firstname Lastname" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-6">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">ชื่อ - นามสกุล (ภาษาไทย)</label>
            <input id="input-prof-name-th" type="text" placeholder="เช่น ชื่อ นามสกุล" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-6">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Role / Specialty</label>
            <input id="input-prof-role" type="text" placeholder="e.g., Emergency Medicine Resident" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-6">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Hospital / Institution</label>
            <input id="input-prof-org" type="text" placeholder="e.g., Bangkok Hospital" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-4">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Email</label>
            <input id="input-prof-email" type="text" placeholder="email@example.com" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-4">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Phone</label>
            <input id="input-prof-phone" type="text" placeholder="e.g., 08X-XXX-XXXX" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-4">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Location / City</label>
            <input id="input-prof-location" type="text" placeholder="e.g., Bangkok, Thailand" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-5">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Portfolio / Website URL</label>
            <input id="input-prof-website" type="url" placeholder="https://..." class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="sm:col-span-7">
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Portfolio Bio / Summary</label>
            <input id="input-prof-bio" type="text" placeholder="Short clinical summary, interests, or career goal..." class="w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900" />
          </div>
          <div class="flex justify-end gap-2 sm:col-span-12">
            <button id="btn-cancel-prof-edit" type="button" class="rounded-xl border border-slate-200 bg-white px-4 py-2 text-xs font-bold text-slate-600 hover:bg-slate-100">Cancel</button>
            <button type="submit" class="rounded-xl bg-slate-900 px-5 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">Save Profile</button>
          </div>
        </form>

        <div class="p-6">
          <!-- Auto-synced Stats -->
          <div class="grid grid-cols-2 gap-3 sm:grid-cols-4">
            <div class="rounded-2xl border border-slate-100 bg-slate-50 p-4 text-center">
              <div id="prof-hours" class="text-2xl font-extrabold text-slate-900">0</div>
              <div class="mt-0.5 text-[11px] font-semibold uppercase tracking-wider text-slate-500">Duty Hours</div>
            </div>
            <div class="rounded-2xl border border-slate-100 bg-slate-50 p-4 text-center">
              <div id="prof-procs" class="text-2xl font-extrabold text-slate-900">0</div>
              <div class="mt-0.5 text-[11px] font-semibold uppercase tracking-wider text-slate-500">Procedures</div>
            </div>
            <div class="rounded-2xl border border-slate-100 bg-slate-50 p-4 text-center">
              <div id="prof-study" class="text-2xl font-extrabold text-slate-900">0</div>
              <div class="mt-0.5 text-[11px] font-semibold uppercase tracking-wider text-slate-500">KB Entries</div>
            </div>
            <div class="rounded-2xl border border-slate-100 bg-slate-50 p-4 text-center">
              <div id="prof-research" class="text-2xl font-extrabold text-slate-900">0</div>
              <div class="mt-0.5 text-[11px] font-semibold uppercase tracking-wider text-slate-500">Research Tasks</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Activity & Achievement Timeline -->
      <div class="glass-card rounded-3xl p-6 space-y-4">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">Activities & Achievements</h2>
            <p class="text-xs text-slate-500">Add events with optional reminder times for alerts.</p>
          </div>
          <button id="btn-toggle-ach-form" type="button" class="rounded-xl bg-slate-900 px-3.5 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">+ Add Activity</button>
        </div>

        <form id="form-ach" class="hidden grid-cols-1 gap-2.5 rounded-2xl border border-slate-200 bg-slate-50 p-3.5 sm:grid-cols-12">
          <input id="input-ach-title" type="text" placeholder="Title (e.g., Simulation Workshop)" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-4" required />
          <select id="input-ach-cat" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2">
            <option value="Clinical">Clinical</option>
            <option value="Research">Research</option>
            <option value="Leadership">Leadership</option>
            <option value="Award">Award</option>
          </select>
          <input id="input-ach-date" type="date" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2" />
          <input id="input-ach-time" type="time" title="Reminder time (optional)" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-2" />
          <button type="submit" class="rounded-xl bg-slate-900 px-3 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800 sm:col-span-2">Save</button>
        </form>

        <div id="ach-timeline" class="space-y-3"></div>
      </div>

      <!-- Certifications & License Renewals Tracker -->
      <div class="glass-card rounded-3xl p-6 space-y-4">
        <div class="flex flex-col gap-2 sm:flex-row sm:items-center sm:justify-between">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">Certifications & Renewals</h2>
            <p class="text-xs text-slate-500">Track license expiry dates (ACLS, PALS, NALS, BLS) with auto renewal alerts.</p>
          </div>
          <button id="btn-toggle-cert-form" type="button" class="rounded-xl bg-slate-900 px-3.5 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">+ Add Cert</button>
        </div>

        <form id="form-cert" class="hidden grid-cols-1 gap-2.5 rounded-2xl border border-slate-200 bg-slate-50 p-3.5 sm:grid-cols-12">
          <input id="input-cert-name" type="text" placeholder="Cert name (e.g., ACLS, PALS, NALS)" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-4" required />
          <input id="input-cert-issuer" type="text" placeholder="Issuer (e.g., AHA / Thai Resuscitation)" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-3" />
          <input id="input-cert-expiry" type="date" title="Expiry Date" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs outline-none focus:border-slate-900 sm:col-span-3" required />
          <button type="submit" class="rounded-xl bg-slate-900 px-3 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800 sm:col-span-2">Save</button>
        </form>

        <div id="cert-list" class="grid grid-cols-1 gap-3 sm:grid-cols-2"></div>
      </div>
    </section>
  </main>

  <!-- ==================== FLOATING DYNAMIC ISLAND BOTTOM DOCK ==================== -->
  <div class="fixed inset-x-0 bottom-4 z-40 flex flex-col items-center gap-2 px-3 pointer-events-none">
    <!-- Expandable Focus Timer Pill (visible when timer is active) -->
    <div id="island-timer-pill" class="pointer-events-auto hidden items-center gap-2.5 rounded-full bg-slate-900 px-4 py-1.5 text-xs font-bold text-white shadow-island border border-white/15">
      <span class="h-2 w-2 animate-pulse rounded-full bg-lime-400"></span>
      <span id="island-timer-display" class="font-mono text-lime-300">25:00</span>
      <button id="btn-island-timer-stop" type="button" class="text-[10px] font-bold uppercase text-slate-400 hover:text-white">Stop</button>
    </div>

    <!-- Main Dynamic Island Navigation Dock -->
    <nav class="island-bar pointer-events-auto flex items-center gap-1 rounded-full p-1.5 shadow-island" aria-label="Main Navigation">
      <button data-tab="home" class="nav-pill flex items-center gap-1.5 rounded-full px-3.5 py-2 text-xs font-bold text-slate-400 hover:text-white">
        <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
        <span class="nav-label hidden">Home</span>
      </button>
      <button data-tab="shifts" class="nav-pill flex items-center gap-1.5 rounded-full px-3.5 py-2 text-xs font-bold text-slate-400 hover:text-white">
        <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
        <span class="nav-label hidden">Shifts</span>
      </button>
      <button data-tab="study" class="nav-pill flex items-center gap-1.5 rounded-full px-3.5 py-2 text-xs font-bold text-slate-400 hover:text-white">
        <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>
        <span class="nav-label hidden">Study</span>
      </button>
      <button data-tab="research" class="nav-pill flex items-center gap-1.5 rounded-full px-3.5 py-2 text-xs font-bold text-slate-400 hover:text-white">
        <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>
        <span class="nav-label hidden">Research</span>
      </button>
      <button data-tab="finance" class="nav-pill flex items-center gap-1.5 rounded-full px-3.5 py-2 text-xs font-bold text-slate-400 hover:text-white">
        <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 12V7H5a2 2 0 0 1 0-4h14v4"/><path d="M3 5v14a2 2 0 0 0 2 2h16v-5"/><path d="M18 12a2 2 0 0 0 0 4h4v-4Z"/></svg>
        <span class="nav-label hidden">Finance</span>
      </button>
      <button data-tab="profile" class="nav-pill flex items-center gap-1.5 rounded-full px-3.5 py-2 text-xs font-bold text-slate-400 hover:text-white">
        <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
        <span class="nav-label hidden">Profile</span>
      </button>
    </nav>
  </div>

  <!-- Floating Quick Scratchpad Button -->
  <button id="btn-open-pad" type="button" title="Quick Scratchpad" class="fixed bottom-24 right-4 z-30 flex h-11 w-11 items-center justify-center rounded-full border border-slate-200 bg-white text-slate-800 shadow-lg transition hover:scale-105 hover:bg-slate-900 hover:text-lime-400 sm:bottom-6 sm:right-6">
    <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 20h9"/><path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"/></svg>
  </button>

  <!-- ==================== MODALS ==================== -->
  <!-- Quick Quiz Modal (On-demand from Study Knowledge Base) -->
  <div id="modal-quiz" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 p-4 backdrop-blur-sm">
    <div class="w-full max-w-lg rounded-3xl bg-white p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <div>
          <h3 class="text-base font-extrabold text-slate-900">Knowledge Quick Quiz</h3>
          <p id="quiz-progress" class="text-[11px] font-medium text-slate-500">Generated from your Study notes</p>
        </div>
        <button id="btn-close-quiz" type="button" class="rounded-lg px-2.5 py-1 text-xs font-bold text-slate-400 hover:bg-slate-100 hover:text-slate-900">Close</button>
      </div>
      <div id="quiz-body" class="space-y-4"></div>
    </div>
  </div>

  <!-- Quick Scratchpad Modal -->
  <div id="modal-pad" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/40 p-4 backdrop-blur-sm">
    <div class="w-full max-w-md rounded-3xl bg-white p-5 shadow-2xl">
      <div class="mb-3 flex items-center justify-between">
        <h3 class="text-sm font-extrabold text-slate-900">Quick Capture Scratchpad</h3>
        <button id="btn-close-pad" type="button" class="text-xs font-bold text-slate-400 hover:text-slate-900">Close</button>
      </div>
      <textarea id="input-scratchpad" rows="6" placeholder="Jot down quick notes, doses, or ideas during shift..." class="w-full rounded-2xl border border-slate-200 bg-slate-50 p-3 text-xs text-slate-900 outline-none focus:border-slate-900"></textarea>
      <div class="mt-2 text-right text-[11px] text-slate-400">Auto-saved locally</div>
    </div>
  </div>

  <!-- Focus Timer Modal -->
  <div id="modal-timer" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/40 p-4 backdrop-blur-sm">
    <div class="w-full max-w-xs rounded-3xl bg-white p-6 text-center shadow-2xl">
      <h3 class="text-sm font-extrabold text-slate-900">Focus Timer</h3>
      <p class="mt-1 text-xs text-slate-500">Runs live inside your Dynamic Island.</p>
      <div class="mt-4 flex justify-center gap-2">
        <button data-mins="25" class="btn-start-timer rounded-xl bg-slate-900 px-4 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">25 min</button>
        <button data-mins="50" class="btn-start-timer rounded-xl border border-slate-200 bg-slate-50 px-4 py-2 text-xs font-bold text-slate-800 hover:bg-slate-100">50 min</button>
      </div>
      <button id="btn-close-timer" type="button" class="mt-4 text-xs font-semibold text-slate-400 hover:text-slate-800">Cancel</button>
    </div>
  </div>

  <!-- Command Palette Modal -->
  <div id="modal-cmd" class="fixed inset-0 z-50 hidden items-start justify-center bg-slate-900/40 p-4 pt-24 backdrop-blur-sm">
    <div class="w-full max-w-md overflow-hidden rounded-3xl bg-white shadow-2xl">
      <input id="input-cmd" type="text" placeholder="Jump to tab or search notes..." class="w-full border-b border-slate-100 px-5 py-3.5 text-sm text-slate-900 outline-none" />
      <div id="cmd-results" class="max-h-64 overflow-y-auto p-2 space-y-1"></div>
    </div>
  </div>

  <!-- Settings & Appearance Modal -->
  <div id="modal-settings" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/40 p-4 backdrop-blur-sm">
    <div class="w-full max-w-2xl rounded-3xl bg-white p-6 shadow-2xl space-y-4 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <div>
          <h3 class="text-base font-extrabold text-slate-900">Settings & Appearance</h3>
          <p class="text-xs text-slate-500">Customize background color, wallpaper image, card opacity, and text colors.</p>
        </div>
        <button id="btn-close-settings" type="button" class="rounded-lg px-2.5 py-1 text-xs font-bold text-slate-400 hover:bg-slate-100 hover:text-slate-900">Close</button>
      </div>

      <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
        <div class="rounded-2xl border border-slate-200 bg-slate-50/70 p-3">
          <label class="block text-[10px] font-bold uppercase tracking-wider text-slate-500">Background Color</label>
          <div class="mt-2 flex items-center gap-2">
            <input id="input-theme-bg" type="color" value="#F8FAFC" class="h-8 w-10 cursor-pointer rounded border border-slate-200 bg-white p-0.5" />
            <span id="label-theme-bg" class="font-mono text-xs font-bold text-slate-700">#F8FAFC</span>
          </div>
        </div>

        <div class="rounded-2xl border border-slate-200 bg-slate-50/70 p-3">
          <label class="block text-[10px] font-bold uppercase tracking-wider text-slate-500">Text Color</label>
          <div class="mt-2 flex items-center gap-2">
            <input id="input-theme-text" type="color" value="#0F172A" class="h-8 w-10 cursor-pointer rounded border border-slate-200 bg-white p-0.5" />
            <span id="label-theme-text" class="font-mono text-xs font-bold text-slate-700">#0F172A</span>
          </div>
        </div>

        <div class="rounded-2xl border border-slate-200 bg-slate-50/70 p-3">
          <label class="block text-[10px] font-bold uppercase tracking-wider text-slate-500">Card Color</label>
          <div class="mt-2 flex items-center gap-2">
            <input id="input-theme-card" type="color" value="#FFFFFF" class="h-8 w-10 cursor-pointer rounded border border-slate-200 bg-white p-0.5" />
            <span id="label-theme-card" class="font-mono text-xs font-bold text-slate-700">#FFFFFF</span>
          </div>
        </div>

        <div class="rounded-2xl border border-slate-200 bg-slate-50/70 p-3">
          <label class="block text-[10px] font-bold uppercase tracking-wider text-slate-500">Card Opacity (<span id="label-theme-opacity">100%</span>)</label>
          <input id="input-theme-opacity" type="range" min="40" max="100" value="100" class="mt-3 w-full accent-slate-900" />
        </div>
      </div>

      <div class="flex flex-col gap-3 rounded-2xl border border-slate-200 bg-slate-50/70 p-4 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <div class="text-xs font-extrabold text-slate-900">Background Wallpaper Image</div>
          <div class="text-[11px] text-slate-500">Upload a JPG/PNG/WebP image (max 10MB) to use as your dashboard background.</div>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <label class="cursor-pointer rounded-xl bg-slate-900 px-3.5 py-2 text-xs font-bold text-lime-400 transition hover:bg-slate-800">
            Upload Image
            <input id="input-theme-bg-img" type="file" accept="image/*" class="hidden" />
          </label>
          <button id="btn-clear-bg-img" type="button" class="rounded-xl border border-slate-200 bg-white px-3.5 py-2 text-xs font-bold text-slate-600 hover:bg-rose-50 hover:text-rose-600">Clear Image</button>
        </div>
      </div>

      <div class="flex justify-end border-t border-slate-100 pt-3">
        <button id="btn-reset-theme" type="button" class="rounded-xl border border-slate-200 bg-white px-4 py-2 text-xs font-bold text-slate-700 hover:bg-slate-100">Reset Default Theme</button>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="pointer-events-none fixed left-1/2 top-20 z-50 hidden -translate-x-1/2 rounded-full bg-slate-900 px-4 py-2 text-xs font-bold text-lime-300 shadow-xl"></div>

  <!-- Firebase SDK (Cloud Auth & Firestore Sync) -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import {
      getAuth,
      signInWithEmailAndPassword,
      createUserWithEmailAndPassword,
      signOut,
      onAuthStateChanged
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import {
      getFirestore,
      doc,
      getDoc,
      setDoc
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    const appId = typeof __app_id !== 'undefined' ? __app_id : 'lifeos-default';
    let fbConfig = null;
    try {
      if (typeof __firebase_config !== 'undefined' && __firebase_config) {
        fbConfig = JSON.parse(__firebase_config);
      }
    } catch {}

    // If Firebase config is present, enable real cross-device cloud sync
    if (fbConfig && fbConfig.apiKey) {
      try {
        const app = initializeApp(fbConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);
        window.__lifeosCloud = {
          enabled: true,
          async signUp(email, password) {
            const cred = await createUserWithEmailAndPassword(auth, email, password);
            return { id: cred.user.uid, email: cred.user.email };
          },
          async signIn(email, password) {
            const cred = await signInWithEmailAndPassword(auth, email, password);
            return { id: cred.user.uid, email: cred.user.email };
          },
          async logOut() {
            await signOut(auth);
          },
          async saveState(userId, data) {
            if (!userId) return false;
            const ref = doc(db, 'artifacts', appId, 'users', userId, 'lifeos', 'main');
            await setDoc(ref, { payload: JSON.stringify(data), updatedAt: Date.now() });
            return true;
          },
          async loadState(userId) {
            if (!userId) return null;
            const ref = doc(db, 'artifacts', appId, 'users', userId, 'lifeos', 'main');
            const snap = await getDoc(ref);
            if (!snap.exists()) return null;
            const raw = snap.data()?.payload;
            return raw ? JSON.parse(raw) : null;
          },
          onUser(cb) {
            return onAuthStateChanged(auth, (u) => {
              cb(u ? { id: u.uid, email: u.email || 'user' } : null);
            });
          }
        };
        window.dispatchEvent(new Event('lifeos-cloud-ready'));
      } catch (err) {
        console.warn('Cloud sync init failed, falling back to local mode:', err);
      }
    }
  </script>

  <!-- Account / Login Modal (Cloud Sync) -->
  <div id="modal-auth" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 p-4 backdrop-blur-sm">
    <div class="w-full max-w-sm rounded-3xl bg-white p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <div>
          <h3 class="text-base font-extrabold text-slate-900">Account & Sync</h3>
          <p class="text-[11px] text-slate-500">Sign in to sync across your PC, iPad, and phone.</p>
        </div>
        <button id="btn-close-auth" type="button" class="rounded-lg px-2.5 py-1 text-xs font-bold text-slate-400 hover:bg-slate-100 hover:text-slate-900">Close</button>
      </div>

      <!-- Signed-out View -->
      <div id="auth-view-login" class="space-y-3">
        <div id="auth-mode-banner" class="rounded-xl bg-amber-50 px-3 py-2 text-[11px] font-semibold text-amber-800">
          Checking sync connection...
        </div>
        <div class="flex rounded-xl border border-slate-200 bg-slate-50 p-1">
          <button id="btn-auth-tab-login" type="button" class="flex-1 rounded-lg bg-slate-900 py-1.5 text-xs font-bold text-lime-400">Sign In</button>
          <button id="btn-auth-tab-signup" type="button" class="flex-1 rounded-lg py-1.5 text-xs font-semibold text-slate-600">Create Account</button>
        </div>
        <form id="form-auth" class="space-y-2.5">
          <div>
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Email</label>
            <input id="input-auth-email" type="email" placeholder="you@example.com" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs text-slate-900 outline-none focus:border-slate-900 focus:bg-white" required />
          </div>
          <div>
            <label class="mb-1 block text-[10px] font-bold uppercase tracking-wider text-slate-500">Password</label>
            <input id="input-auth-password" type="password" minlength="6" placeholder="At least 6 characters" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs text-slate-900 outline-none focus:border-slate-900 focus:bg-white" required />
          </div>
          <div id="auth-error" class="hidden rounded-xl bg-rose-50 px-3 py-2 text-[11px] font-semibold text-rose-700"></div>
          <button id="btn-auth-submit" type="submit" class="w-full rounded-xl bg-slate-900 py-2.5 text-xs font-bold text-lime-400 transition hover:bg-slate-800">Sign In & Sync</button>
        </form>
        <p class="text-center text-[10px] text-slate-400">Each account has its own private workspace. Data stays separated from other users.</p>
      </div>

      <!-- Signed-in View -->
      <div id="auth-view-account" class="hidden space-y-3">
        <div class="rounded-2xl border border-lime-200 bg-lime-50/70 p-4">
          <div class="flex items-center gap-2">
            <span class="h-2 w-2 animate-pulse rounded-full bg-lime-500"></span>
            <span class="text-[11px] font-bold uppercase tracking-wider text-lime-800">Connected & Syncing</span>
          </div>
          <div id="auth-user-email" class="mt-1 truncate text-sm font-extrabold text-slate-900">user@example.com</div>
          <div id="auth-user-id" class="mt-0.5 truncate font-mono text-[10px] text-slate-500"></div>
        </div>
        <div class="flex flex-col gap-2">
          <button id="btn-auth-sync-now" type="button" class="w-full rounded-xl bg-slate-900 py-2 text-xs font-bold text-lime-400 transition hover:bg-slate-800">Sync Now</button>
          <button id="btn-auth-logout" type="button" class="w-full rounded-xl border border-slate-200 bg-white py-2 text-xs font-bold text-rose-600 transition hover:bg-rose-50">Sign Out</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== SCRIPT ==================== -->
  <script>
    (() => {
      const STORAGE_KEY = 'lifeos_dashboard_v2';
      const todayDate = new Date();
      const toYMD = (d) => `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
      const todayStr = toYMD(todayDate);
      const uid = (p = 'id') => `${p}_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;

      const defaultState = {
        profile: {
          brandName: 'LifeOS',
          username: '',
          initials: 'OS',
          nameEn: 'Clinical Portfolio',
          nameTh: '',
          role: 'Personal LifeOS • Shifts, Research & Achievements',
          org: '',
          license: '',
          email: '',
          phone: '',
          location: '',
          website: '',
          bio: ''
        },
        theme: {
          bgColor: '#F8FAFC',
          textColor: '#0F172A',
          cardColor: '#FFFFFF',
          cardOpacity: 100,
          bgImage: ''
        },
        shifts: [
          { id: 's1', date: todayStr, type: 'Morning', location: 'ER Ward' }
        ],
        shiftRate: 1500,
        procedures: [
          { id: 'pr1', name: 'Endotracheal Intubation', category: 'Airway', done: 3, target: 10 },
          { id: 'pr2', name: 'Central Venous Line', category: 'IV/Access', done: 2, target: 10 }
        ],
        cases: [],
        packing: [
          { id: 'p1', label: 'Stethoscope', done: true },
          { id: 'p2', label: 'ID Badge & Access Card', done: false }
        ],
        study: [
          { id: 'st1', topic: 'Sepsis Management', guideline: 'SSC 2021', notes: 'Lactate, blood cultures, broad-spectrum antibiotics, 30 mL/kg crystalloid.', link: '', needsReview: true, updated: todayStr },
          { id: 'st2', topic: 'Anaphylactic Shock', guideline: 'WSO / AHA', notes: 'IM Epinephrine 0.3-0.5 mg early, airway assessment, fluid resuscitation.', link: '', needsReview: false, updated: todayStr }
        ],
        remarks: [
          { id: 'rm1', text: 'Always re-check airway edema early in suspected anaphylaxis before stridor worsens.', tag: '#airway', createdAt: new Date().toLocaleString('en-US', { month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' }) }
        ],
        research: [
          { id: 'r1', title: 'Finalize methodology section', status: 'In Progress' }
        ],
        researchFiles: [],
        finance: [
          { id: 'f1', amount: 250, type: 'expense', category: 'Food', note: 'Lunch', date: todayStr }
        ],
        budget: 15000,
        achievements: [],
        certifications: [
          { id: 'c1', name: 'ACLS', issuer: 'AHA', expiry: '2027-06-30' },
          { id: 'c2', name: 'PALS', issuer: 'AHA', expiry: '2027-01-15' }
        ],
        heatmap: { [todayStr]: 2 },
        scratchpad: ''
      };

      let state = (() => {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return structuredClone(defaultState);
          const parsed = JSON.parse(raw);
          return {
            ...structuredClone(defaultState),
            ...parsed,
            profile: { ...defaultState.profile, ...(parsed.profile || {}) },
            theme: { ...defaultState.theme, ...(parsed.theme || {}) }
          };
        } catch {
          return structuredClone(defaultState);
        }
      })();

      let currentTab = 'home';
      let shiftView = 'month';
      let calCursor = new Date(todayDate.getFullYear(), todayDate.getMonth(), 1);
      let procCatFilter = 'All';
      let rfileCatFilter = 'All';
      let rfileSearch = '';
      let studyReviewOnly = false;
      let studySearchQuery = '';
      let selectedStudyId = null;
      let chartCat = null;
      let chartBar = null;
      let timerInterval = null;
      let timerSecondsLeft = 0;

      function saveState(bumpHeat = false) {
        if (bumpHeat) {
          state.heatmap[todayStr] = (state.heatmap[todayStr] || 0) + 1;
        }
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch {}
        if (typeof scheduleCloudSync === 'function') scheduleCloudSync();
      }

      let toastTimer = null;
      function showToast(msg) {
        const t = document.getElementById('toast');
        if (!t) return;
        t.textContent = msg;
        t.classList.remove('hidden');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => t.classList.add('hidden'), 2600);
      }

      // Header Date & Greeting
      const headerDateEl = document.getElementById('header-date');
      if (headerDateEl) {
        headerDateEl.textContent = todayDate.toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric', year: 'numeric' });
      }
      const hr = todayDate.getHours();
      const greetEl = document.getElementById('hero-greeting');
      if (greetEl) {
        greetEl.textContent = hr < 12 ? 'Good Morning' : hr < 17 ? 'Good Afternoon' : 'Good Evening';
      }

      function switchTab(tab) {
        currentTab = tab;
        document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
        const activePanel = document.getElementById(`tab-${tab}`);
        if (activePanel) activePanel.classList.remove('hidden');

        document.querySelectorAll('.nav-pill').forEach(btn => {
          const isActive = btn.dataset.tab === tab;
          btn.className = isActive
            ? 'nav-pill flex items-center gap-1.5 rounded-full bg-lime-400 px-3.5 py-2 text-xs font-extrabold text-slate-900 shadow-sm'
            : 'nav-pill flex items-center gap-1.5 rounded-full px-3.5 py-2 text-xs font-bold text-slate-400 hover:text-white';
          const lbl = btn.querySelector('.nav-label');
          if (lbl) lbl.classList.toggle('hidden', !isActive);
        });

        if (tab === 'home') renderHome();
        else if (tab === 'shifts') renderShifts();
        else if (tab === 'study') renderStudy();
        else if (tab === 'research') renderResearch();
        else if (tab === 'finance') renderFinance();
        else if (tab === 'profile') renderProfile();
      }

      document.querySelectorAll('.nav-pill').forEach(btn => {
        btn.addEventListener('click', () => switchTab(btn.dataset.tab));
      });

      function getShiftRange(shift) {
        const start = new Date(`${shift.date}T00:00:00`);
        if (shift.startTime && shift.endTime) {
          const [sh, sm] = shift.startTime.split(':').map(Number);
          const [eh, em] = shift.endTime.split(':').map(Number);
          start.setHours(sh || 0, sm || 0, 0, 0);
          const end = new Date(`${shift.date}T00:00:00`);
          end.setHours(eh || 0, em || 0, 0, 0);
          if (end <= start) end.setDate(end.getDate() + 1); // Handle overnight shift
          return { start, end };
        }
        if (shift.type === 'Morning') start.setHours(8, 0, 0, 0);
        else if (shift.type === 'Afternoon') start.setHours(16, 0, 0, 0);
        else if (shift.type === 'Night') start.setHours(0, 0, 0, 0);
        const end = new Date(start.getTime() + 8 * 3600000);
        return { start, end };
      }

      function updateShiftCountdown() {
        const labelEl = document.getElementById('countdown-label');
        const timerEl = document.getElementById('countdown-timer');
        const subEl = document.getElementById('countdown-sub');
        if (!labelEl || !timerEl || !subEl) return;

        const now = new Date();
        const activeShifts = (state.shifts || [])
          .filter(s => s.type !== 'Off')
          .map(s => ({ shift: s, ...getShiftRange(s) }))
          .sort((a, b) => a.start - b.start);

        const current = activeShifts.find(x => now >= x.start && now < x.end);
        const next = activeShifts.find(x => x.start > now);

        const fmt = (ms) => {
          const totalSec = Math.max(0, Math.floor(ms / 1000));
          const h = Math.floor(totalSec / 3600);
          const m = Math.floor((totalSec % 3600) / 60);
          const s = totalSec % 60;
          return `${String(h).padStart(2, '0')}h ${String(m).padStart(2, '0')}m ${String(s).padStart(2, '0')}s`;
        };

        if (current) {
          labelEl.textContent = 'On Shift Now • Ends In';
          timerEl.textContent = fmt(current.end - now);
          subEl.textContent = `${current.shift.type} • ${current.shift.location || 'Ward'}`;
        } else if (next) {
          labelEl.textContent = 'Next Shift Starts In';
          timerEl.textContent = fmt(next.start - now);
          subEl.textContent = `${next.shift.date} • ${next.shift.type} (${next.shift.location || 'Ward'})`;
        } else {
          labelEl.textContent = 'No Upcoming Shift';
          timerEl.textContent = '--h --m --s';
          subEl.textContent = 'Add a shift in the Shifts tab';
        }
      }

      function renderPacking() {
        const list = document.getElementById('pack-list');
        const textEl = document.getElementById('pack-progress-text');
        const barEl = document.getElementById('pack-progress-bar');
        if (!list || !textEl || !barEl) return;
        const items = Array.isArray(state.packing) ? state.packing : [];
        const doneCount = items.filter(i => i.done).length;
        textEl.textContent = `${doneCount} / ${items.length} packed`;
        barEl.style.width = items.length ? `${Math.round((doneCount / items.length) * 100)}%` : '0%';

        list.innerHTML = items.map(item => `
          <div class="flex items-center justify-between gap-2 rounded-xl border border-slate-200 bg-slate-50/70 px-3 py-2">
            <label class="flex flex-1 cursor-pointer items-center gap-2 text-xs font-semibold ${item.done ? 'line-through text-slate-400' : 'text-slate-800'}">
              <input data-ptoggle="${item.id}" type="checkbox" ${item.done ? 'checked' : ''} class="h-3.5 w-3.5 rounded accent-slate-900" />
              <span>${escapeHtml(item.label)}</span>
            </label>
            <button data-pdel="${item.id}" type="button" class="text-xs font-bold text-slate-400 hover:text-rose-600">×</button>
          </div>
        `).join('') || '<div class="col-span-2 text-xs text-slate-400">No items in checklist yet.</div>';

        list.querySelectorAll('[data-ptoggle]').forEach(cb => cb.addEventListener('change', () => {
          const it = state.packing.find(x => x.id === cb.dataset.ptoggle);
          if (it) it.done = cb.checked;
          saveState(); renderPacking();
        }));
        list.querySelectorAll('[data-pdel]').forEach(btn => btn.addEventListener('click', () => {
          state.packing = state.packing.filter(x => x.id !== btn.dataset.pdel);
          saveState(); renderPacking();
        }));
      }

      function renderHome() {
        const todayShift = (state.shifts || []).find(s => s.date === todayStr);
        document.getElementById('home-today-shift').textContent = todayShift ? todayShift.type : 'Off Day';
        document.getElementById('home-today-loc').textContent = todayShift ? (todayShift.location || 'Scheduled Ward') : 'Rest & review notes';

        const totalDone = (state.procedures || []).reduce((a, p) => a + (p.done || 0), 0);
        const totalTarget = (state.procedures || []).reduce((a, p) => a + (p.target || 0), 0);
        document.getElementById('home-proc-count').textContent = `${totalDone} / ${totalTarget}`;
        document.getElementById('home-proc-bar').style.width = totalTarget ? `${Math.min(100, Math.round((totalDone / totalTarget) * 100))}%` : '0%';

        const reviewCount = (state.study || []).filter(s => s.needsReview).length;
        document.getElementById('home-review-count').textContent = `${reviewCount} Topic${reviewCount === 1 ? '' : 's'}`;

        updateShiftCountdown();
        renderRemarks();
        renderPacking();
        renderHeatmap();
      }

      document.querySelectorAll('.form-remark').forEach(form => {
        form.addEventListener('submit', (e) => {
          e.preventDefault();
          const textEl = form.querySelector('.input-remark-text');
          const tagEl = form.querySelector('.input-remark-tag');
          const text = textEl.value.trim();
          if (!text) return;
          let tag = tagEl.value.trim();
          if (tag && !tag.startsWith('#')) tag = '#' + tag;
          if (!Array.isArray(state.remarks)) state.remarks = [];
          state.remarks.unshift({
            id: uid('rm'),
            text,
            tag,
            createdAt: new Date().toLocaleString('en-US', { month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' })
          });
          textEl.value = '';
          tagEl.value = '';
          saveState(true);
          renderRemarks();
          showToast('Remark posted');
        });
      });

      function renderRemarks() {
        const feeds = document.querySelectorAll('.remark-feed');
        const countEls = document.querySelectorAll('.remark-count');
        if (!feeds.length) return;
        const items = Array.isArray(state.remarks) ? state.remarks : [];
        countEls.forEach(el => {
          el.textContent = `${items.length} thread${items.length === 1 ? '' : 's'}`;
        });
        const p = state.profile || defaultState.profile;
        const handle = (p.username || '').replace(/^@+/, '').trim() || (p.initials || 'OS').toLowerCase();
        const initials = (p.initials || 'OS').toUpperCase().slice(0, 2);

        const html = items.map(r => {
          const replies = Array.isArray(r.replies) ? r.replies : [];
          return `
          <div class="py-3.5 first:pt-0 transition hover:bg-slate-50/60 px-2 rounded-xl">
            <!-- Parent Post -->
            <div class="flex items-start gap-3">
              <div class="flex flex-col items-center">
                <div class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-slate-900 text-[11px] font-extrabold text-lime-400">${escapeHtml(initials)}</div>
                ${replies.length ? '<div class="mt-1.5 w-0.5 flex-1 bg-slate-200 min-h-[16px]"></div>' : ''}
              </div>
              <div class="min-w-0 flex-1">
                <div class="flex items-center justify-between gap-2">
                  <div class="flex items-center gap-1.5">
                    <span class="text-xs font-extrabold text-slate-900">@${escapeHtml(handle)}</span>
                    <span class="text-[10px] font-medium text-slate-400">· ${escapeHtml(r.createdAt || '')}</span>
                  </div>
                  <button data-rmdel="${r.id}" type="button" class="text-[11px] font-bold text-slate-400 hover:text-rose-600">×</button>
                </div>
                <p class="mt-1 whitespace-pre-line text-xs leading-relaxed text-slate-800">${escapeHtml(r.text)}</p>
                <div class="mt-2 flex flex-wrap items-center gap-3">
                  ${r.tag ? `<span class="rounded-md bg-lime-100 px-2 py-0.5 text-[10px] font-bold text-lime-800">${escapeHtml(r.tag)}</span>` : ''}
                  <button data-rmreply-toggle="${r.id}" type="button" class="text-[11px] font-semibold text-slate-500 hover:text-slate-900">Reply${replies.length ? ` (${replies.length})` : ''}</button>
                </div>
              </div>
            </div>

            <!-- Thread Replies -->
            ${replies.length ? `
              <div class="mt-2.5 space-y-2 border-l-2 border-slate-200 pl-3 ml-4">
                ${replies.map(rep => `
                  <div class="rounded-xl bg-slate-50 px-3 py-2">
                    <div class="flex items-center justify-between gap-2">
                      <span class="text-[10px] font-medium text-slate-400">${escapeHtml(rep.createdAt || '')}</span>
                      <button data-rmrepdel="${r.id}:${rep.id}" type="button" class="text-[10px] font-bold text-slate-400 hover:text-rose-600">×</button>
                    </div>
                    <p class="mt-0.5 whitespace-pre-line text-xs leading-relaxed text-slate-700">${escapeHtml(rep.text)}</p>
                  </div>
                `).join('')}
              </div>` : ''}

            <!-- Inline Reply Form -->
            <form data-rmreply-form="${r.id}" class="mt-2.5 hidden gap-1.5 pl-11">
              <input type="text" placeholder="Post your reply..." class="flex-1 rounded-full border border-slate-200 bg-white px-3 py-1.5 text-[11px] text-slate-900 outline-none focus:border-slate-900" required />
              <button type="submit" class="rounded-full bg-slate-900 px-3.5 py-1.5 text-[10px] font-bold text-lime-400 hover:bg-slate-800">Reply</button>
            </form>
          </div>`;
        }).join('') || '<div class="py-8 text-center text-xs text-slate-400">No posts yet. Write something on the left to start your feed.</div>';

        feeds.forEach(feed => {
          feed.innerHTML = html;

          feed.querySelectorAll('[data-rmdel]').forEach(btn => btn.addEventListener('click', () => {
            state.remarks = (state.remarks || []).filter(x => x.id !== btn.dataset.rmdel);
            saveState();
            renderRemarks();
          }));

          feed.querySelectorAll('[data-rmreply-toggle]').forEach(btn => btn.addEventListener('click', () => {
            const form = feed.querySelector(`[data-rmreply-form="${btn.dataset.rmreplyToggle}"]`);
            if (!form) return;
            form.classList.toggle('hidden');
            form.classList.toggle('flex');
            if (!form.classList.contains('hidden')) form.querySelector('input')?.focus();
          }));

          feed.querySelectorAll('[data-rmreply-form]').forEach(form => form.addEventListener('submit', (e) => {
            e.preventDefault();
            const input = form.querySelector('input');
            const text = input.value.trim();
            if (!text) return;
            const parent = (state.remarks || []).find(x => x.id === form.dataset.rmreplyForm);
            if (!parent) return;
            if (!Array.isArray(parent.replies)) parent.replies = [];
            parent.replies.push({
              id: uid('rep'),
              text,
              createdAt: new Date().toLocaleString('en-US', { month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' })
            });
            saveState(true);
            renderRemarks();
          }));

          feed.querySelectorAll('[data-rmrepdel]').forEach(btn => btn.addEventListener('click', () => {
            const [parentId, repId] = btn.dataset.rmrepdel.split(':');
            const parent = (state.remarks || []).find(x => x.id === parentId);
            if (parent && Array.isArray(parent.replies)) {
              parent.replies = parent.replies.filter(rep => rep.id !== repId);
              saveState();
              renderRemarks();
            }
          }));
        });
      }

      document.getElementById('form-pack').addEventListener('submit', (e) => {
        e.preventDefault();
        const input = document.getElementById('input-pack-item');
        const val = input.value.trim();
        if (!val) return;
        state.packing.unshift({ id: uid('p'), label: val, done: false });
        input.value = '';
        saveState(true);
        renderPacking();
      });

      function renderHeatmap() {
        const container = document.getElementById('activity-heatmap');
        container.innerHTML = '';
        const cols = 12;
        for (let c = cols - 1; c >= 0; c--) {
          const col = document.createElement('div');
          col.className = 'flex flex-col gap-1';
          for (let r = 6; r >= 0; r--) {
            const d = new Date(todayDate.getTime() - (c * 7 + r) * 86400000);
            const key = toYMD(d);
            const count = state.heatmap[key] || 0;
            const cell = document.createElement('div');
            cell.title = `${key}: ${count} actions`;
            const bg = count >= 5 ? 'bg-lime-600' : count >= 3 ? 'bg-lime-400' : count >= 1 ? 'bg-lime-200' : 'bg-slate-100';
            cell.className = `h-3.5 w-3.5 rounded-sm ${bg}`;
            col.appendChild(cell);
          }
          container.appendChild(col);
        }
      }

      // ==================== SHIFTS, PROCEDURES & CASE REPORTS ====================
      function renderShifts() {
        const activeShifts = state.shifts.filter(s => s.type !== 'Off');
        const hours = activeShifts.reduce((total, s) => {
          const { start, end } = getShiftRange(s);
          return total + Math.max(0, (end - start) / 3600000);
        }, 0);
        document.getElementById('shift-total-hours').textContent = `${Number.isInteger(hours) ? hours : hours.toFixed(1)} hrs`;
        document.getElementById('input-shift-rate').value = state.shiftRate;
        document.getElementById('shift-total-pay').textContent = `${(activeShifts.length * state.shiftRate).toLocaleString()} THB`;

        const grid = document.getElementById('shift-calendar-grid');
        const titleEl = document.getElementById('cal-title');
        grid.innerHTML = '';

        const y = calCursor.getFullYear();
        const m = calCursor.getMonth();

        if (shiftView === 'month') {
          titleEl.textContent = calCursor.toLocaleDateString('en-US', { month: 'long', year: 'numeric' });
          const firstDay = new Date(y, m, 1).getDay();
          const daysInMonth = new Date(y, m + 1, 0).getDate();
          for (let i = 0; i < firstDay; i++) grid.innerHTML += '<div></div>';
          for (let d = 1; d <= daysInMonth; d++) {
            const ds = toYMD(new Date(y, m, d));
            grid.appendChild(buildDayCell(ds, d));
          }
        } else {
          const startOfWeek = new Date(calCursor);
          startOfWeek.setDate(startOfWeek.getDate() - startOfWeek.getDay());
          const endOfWeek = new Date(startOfWeek);
          endOfWeek.setDate(endOfWeek.getDate() + 6);
          titleEl.textContent = `${startOfWeek.toLocaleDateString('en-US', { month: 'short', day: 'numeric' })} - ${endOfWeek.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' })}`;
          for (let i = 0; i < 7; i++) {
            const dObj = new Date(startOfWeek);
            dObj.setDate(startOfWeek.getDate() + i);
            grid.appendChild(buildDayCell(toYMD(dObj), dObj.getDate()));
          }
        }

        renderProcedures();
        renderCases();
      }

      function buildDayCell(dateStr, dayNum) {
        const shifts = state.shifts.filter(s => s.date === dateStr);
        const isToday = dateStr === todayStr;
        const cell = document.createElement('div');
        cell.className = `min-h-[68px] rounded-xl border p-1.5 text-left transition ${isToday ? 'border-slate-900 bg-lime-50/70' : 'border-slate-100 bg-slate-50/50 hover:border-slate-300'}`;
        cell.innerHTML = `<div class="text-[11px] font-bold ${isToday ? 'text-slate-900' : 'text-slate-500'}">${dayNum}</div>` +
          shifts.map(s => {
            const cls = s.type === 'Morning' ? 'bg-lime-200 text-slate-900'
              : s.type === 'Afternoon' ? 'bg-sky-200 text-slate-900'
              : s.type === 'Night' ? 'bg-slate-900 text-lime-300'
              : s.type === 'Custom' ? 'bg-violet-200 text-violet-950'
              : 'bg-slate-200 text-slate-600';
            const timeTag = s.type !== 'Off' && s.startTime && s.endTime ? ` ${s.startTime}-${s.endTime}` : '';
            return `<div class="mt-1 flex items-center justify-between gap-1 rounded-md px-1.5 py-0.5 text-[10px] font-bold ${cls}">
              <span class="truncate" title="${escapeHtml(s.type + timeTag)}">${s.type}${timeTag ? `<span class="hidden sm:inline font-semibold opacity-80">${timeTag}</span>` : ''}</span>
              <button data-shift-del="${s.id}" type="button" class="opacity-60 hover:opacity-100">×</button>
            </div>`;
          }).join('');
        cell.querySelectorAll('[data-shift-del]').forEach(btn => {
          btn.addEventListener('click', (e) => {
            e.stopPropagation();
            state.shifts = state.shifts.filter(x => x.id !== btn.dataset.shiftDel);
            saveState();
            renderShifts();
          });
        });
        return cell;
      }

      document.getElementById('btn-shift-month').addEventListener('click', () => {
        shiftView = 'month';
        document.getElementById('btn-shift-month').className = 'rounded-lg bg-slate-900 px-3 py-1.5 text-xs font-bold text-lime-400';
        document.getElementById('btn-shift-week').className = 'rounded-lg px-3 py-1.5 text-xs font-semibold text-slate-600';
        renderShifts();
      });
      document.getElementById('btn-shift-week').addEventListener('click', () => {
        shiftView = 'week';
        document.getElementById('btn-shift-week').className = 'rounded-lg bg-slate-900 px-3 py-1.5 text-xs font-bold text-lime-400';
        document.getElementById('btn-shift-month').className = 'rounded-lg px-3 py-1.5 text-xs font-semibold text-slate-600';
        renderShifts();
      });
      document.getElementById('btn-cal-prev').addEventListener('click', () => {
        shiftView === 'month' ? calCursor.setMonth(calCursor.getMonth() - 1) : calCursor.setDate(calCursor.getDate() - 7);
        renderShifts();
      });
      document.getElementById('btn-cal-next').addEventListener('click', () => {
        shiftView === 'month' ? calCursor.setMonth(calCursor.getMonth() + 1) : calCursor.setDate(calCursor.getDate() + 7);
        renderShifts();
      });
      document.getElementById('input-shift-rate').addEventListener('change', (e) => {
        state.shiftRate = Math.max(0, Number(e.target.value) || 0);
        saveState();
        renderShifts();
      });
      document.getElementById('btn-toggle-shift-form').addEventListener('click', () => {
        const f = document.getElementById('form-shift');
        f.classList.toggle('hidden');
        f.classList.toggle('grid');
        document.getElementById('input-shift-date').value = todayStr;
      });
      document.getElementById('input-shift-type').addEventListener('change', (e) => {
        const startEl = document.getElementById('input-shift-start');
        const endEl = document.getElementById('input-shift-end');
        if (e.target.value === 'Morning') { startEl.value = '08:00'; endEl.value = '16:00'; }
        else if (e.target.value === 'Afternoon') { startEl.value = '16:00'; endEl.value = '00:00'; }
        else if (e.target.value === 'Night') { startEl.value = '00:00'; endEl.value = '08:00'; }
      });
      document.getElementById('form-shift').addEventListener('submit', (e) => {
        e.preventDefault();
        const type = document.getElementById('input-shift-type').value;
        state.shifts.push({
          id: uid('s'),
          date: document.getElementById('input-shift-date').value,
          type,
          startTime: type === 'Off' ? '' : (document.getElementById('input-shift-start').value || ''),
          endTime: type === 'Off' ? '' : (document.getElementById('input-shift-end').value || ''),
          location: document.getElementById('input-shift-loc').value.trim()
        });
        e.target.reset();
        e.target.classList.add('hidden');
        e.target.classList.remove('grid');
        saveState(true);
        renderShifts();
        showToast('Shift added');
      });

      // Clinical Procedures Log (Collapsible)
      document.getElementById('btn-toggle-proc-panel').addEventListener('click', () => {
        document.getElementById('proc-panel-body').classList.toggle('hidden');
        document.getElementById('proc-chevron').classList.toggle('rotate-180');
      });
      document.getElementById('btn-toggle-proc-form').addEventListener('click', () => {
        const f = document.getElementById('form-proc');
        f.classList.toggle('hidden');
        f.classList.toggle('grid');
      });
      document.getElementById('form-proc').addEventListener('submit', (e) => {
        e.preventDefault();
        state.procedures.unshift({
          id: uid('pr'),
          name: document.getElementById('input-proc-name').value.trim(),
          category: document.getElementById('input-proc-cat').value,
          done: 0,
          target: Math.max(1, Number(document.getElementById('input-proc-target').value) || 10)
        });
        e.target.reset();
        e.target.classList.add('hidden');
        e.target.classList.remove('grid');
        saveState(true);
        renderProcedures();
      });

      function renderProcedures() {
        const totalDone = state.procedures.reduce((a, p) => a + (p.done || 0), 0);
        const totalTarget = state.procedures.reduce((a, p) => a + (p.target || 0), 0);
        document.getElementById('proc-summary-text').textContent = `${totalDone} / ${totalTarget} completed`;
        document.getElementById('proc-summary-bar').style.width = totalTarget ? `${Math.min(100, Math.round(totalDone/totalTarget*100))}%` : '0%';

        const cats = ['All', 'Airway', 'IV/Access', 'Trauma', 'Cardiac', 'Other'];
        const filterBox = document.getElementById('proc-cat-filters');
        filterBox.innerHTML = cats.map(c => `
          <button data-pcat="${c}" type="button" class="rounded-lg px-2.5 py-1 text-[11px] font-bold ${procCatFilter === c ? 'bg-slate-900 text-lime-400' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}">${c}</button>
        `).join('');
        filterBox.querySelectorAll('[data-pcat]').forEach(btn => {
          btn.addEventListener('click', () => { procCatFilter = btn.dataset.pcat; renderProcedures(); });
        });

        const items = procCatFilter === 'All' ? state.procedures : state.procedures.filter(p => p.category === procCatFilter);
        const list = document.getElementById('proc-list');
        list.innerHTML = items.map(p => {
          const pct = p.target ? Math.min(100, Math.round((p.done / p.target) * 100)) : 0;
          return `
            <div class="rounded-2xl border border-slate-200 bg-slate-50/70 p-3">
              <div class="flex items-center justify-between gap-2">
                <div>
                  <span class="text-xs font-extrabold text-slate-900">${escapeHtml(p.name)}</span>
                  <span class="ml-2 rounded bg-slate-200 px-1.5 py-0.5 text-[10px] font-bold text-slate-600">${p.category}</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <span class="mr-1 text-xs font-bold text-slate-700">${p.done} / ${p.target}</span>
                  <button data-pdec="${p.id}" type="button" class="h-7 w-7 rounded-lg border border-slate-300 bg-white text-xs font-bold text-slate-700 hover:bg-slate-100">-</button>
                  <button data-pinc="${p.id}" type="button" class="h-7 rounded-lg bg-slate-900 px-2.5 text-xs font-bold text-lime-400 hover:bg-slate-800">+1</button>
                  <button data-pdel="${p.id}" type="button" class="ml-1 text-[11px] font-bold text-slate-400 hover:text-rose-600">×</button>
                </div>
              </div>
              <div class="mt-2 h-1.5 w-full overflow-hidden rounded-full bg-slate-200">
                <div class="h-full rounded-full bg-lime-500 transition-all" style="width:${pct}%"></div>
              </div>
            </div>`;
        }).join('') || '<div class="text-xs text-slate-400">No procedures in this category.</div>';

        list.querySelectorAll('[data-pinc]').forEach(btn => btn.addEventListener('click', () => {
          const p = state.procedures.find(x => x.id === btn.dataset.pinc);
          if (p) p.done += 1;
          saveState(true); renderProcedures();
        }));
        list.querySelectorAll('[data-pdec]').forEach(btn => btn.addEventListener('click', () => {
          const p = state.procedures.find(x => x.id === btn.dataset.pdec);
          if (p && p.done > 0) p.done -= 1;
          saveState(); renderProcedures();
        }));
        list.querySelectorAll('[data-pdel]').forEach(btn => btn.addEventListener('click', () => {
          state.procedures = state.procedures.filter(x => x.id !== btn.dataset.pdel);
          saveState(); renderProcedures();
        }));
      }

      // Case Reports & Attachments (Collapsible)
      document.getElementById('btn-toggle-case-panel').addEventListener('click', () => {
        document.getElementById('case-panel-body').classList.toggle('hidden');
        document.getElementById('case-chevron').classList.toggle('rotate-180');
      });

      document.getElementById('form-case').addEventListener('submit', (e) => {
        e.preventDefault();
        const fileInput = document.getElementById('input-case-file');
        const file = fileInput.files[0];
        const saveCase = (fileName = '', fileData = '') => {
          state.cases.unshift({
            id: uid('c'),
            title: document.getElementById('input-case-title').value.trim(),
            category: document.getElementById('input-case-cat').value,
            date: document.getElementById('input-case-date').value || todayStr,
            link: document.getElementById('input-case-link').value.trim(),
            fileName,
            fileData
          });
          e.target.reset();
          saveState(true);
          renderCases();
          showToast('Case report saved');
        };

        if (file) {
          if (file.size > 2 * 1024 * 1024) {
            showToast('File too large (max 2MB)');
            return;
          }
          const reader = new FileReader();
          reader.onload = () => saveCase(file.name, reader.result);
          reader.readAsDataURL(file);
        } else {
          saveCase();
        }
      });

      function renderCases() {
        const list = document.getElementById('case-list');
        const summary = document.getElementById('case-summary-text');
        if (!list || !summary) return;
        const cases = Array.isArray(state.cases) ? state.cases : [];
        summary.textContent = `${cases.length} report${cases.length === 1 ? '' : 's'} attached`;
        list.innerHTML = cases.map(c => `
          <div class="flex flex-col gap-2 rounded-2xl border border-slate-200 bg-slate-50/70 p-3 sm:flex-row sm:items-center sm:justify-between">
            <div>
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="text-xs font-extrabold text-slate-900">${escapeHtml(c.title)}</span>
                <span class="rounded bg-sky-100 px-1.5 py-0.5 text-[10px] font-bold text-sky-800">${escapeHtml(c.category)}</span>
              </div>
              <div class="mt-0.5 text-[11px] text-slate-500">${escapeHtml(c.date || todayStr)}${c.fileName ? ' • ' + escapeHtml(c.fileName) : ''}</div>
            </div>
            <div class="flex shrink-0 items-center gap-2">
              ${c.fileData ? `<a href="${c.fileData}" download="${escapeHtml(c.fileName || 'case-report')}" class="rounded-lg border border-slate-300 bg-white px-2.5 py-1 text-[11px] font-bold text-slate-700 hover:bg-slate-100">Download</a>` : ''}
              ${c.link ? `<a href="${escapeHtml(c.link)}" target="_blank" rel="noopener" class="rounded-lg border border-slate-300 bg-white px-2.5 py-1 text-[11px] font-bold text-sky-700 hover:bg-sky-50">Open Link</a>` : ''}
              <button data-cdel="${c.id}" type="button" class="text-[11px] font-bold text-slate-400 hover:text-rose-600">×</button>
            </div>
          </div>
        `).join('') || '<div class="text-xs text-slate-400">No case reports attached yet.</div>';

        list.querySelectorAll('[data-cdel]').forEach(btn => btn.addEventListener('click', () => {
          state.cases = state.cases.filter(x => x.id !== btn.dataset.cdel);
          saveState();
          renderCases();
        }));
      }

      // ==================== ON-DEMAND STUDY QUICK QUIZ ====================
      const modalQuiz = document.getElementById('modal-quiz');
      const quizBody = document.getElementById('quiz-body');
      const quizProgress = document.getElementById('quiz-progress');
      let quizQuestions = [];
      let quizIndex = 0;
      let quizScore = 0;
      let quizAnswered = false;

      function buildQuizFromStudy() {
        const items = (state.study || []).filter(s => s && s.topic && s.notes);
        if (items.length === 0) return [];
        const pool = [...items].sort(() => Math.random() - 0.5).slice(0, Math.min(5, items.length));
        return pool.map(item => {
          const others = items.filter(o => o.id !== item.id).sort(() => Math.random() - 0.5).slice(0, 3);
          const choices = [item, ...others].map(c => ({ id: c.id, text: c.topic, isCorrect: c.id === item.id })).sort(() => Math.random() - 0.5);
          return {
            prompt: item.notes,
            guideline: item.guideline || 'Personal Note',
            correctTopic: item.topic,
            choices
          };
        });
      }

      function renderQuizStep() {
        if (!quizBody || !quizProgress) return;
        if (quizQuestions.length === 0) {
          quizProgress.textContent = 'No study notes available';
          quizBody.innerHTML = `<div class="rounded-2xl bg-slate-50 p-4 text-xs text-slate-600">Add at least 1 entry in your Knowledge Base to generate a quiz.</div>`;
          return;
        }
        if (quizIndex >= quizQuestions.length) {
          quizProgress.textContent = 'Quiz Complete';
          quizBody.innerHTML = `
            <div class="rounded-2xl bg-slate-900 p-6 text-center text-white space-y-2">
              <div class="text-xs font-bold uppercase tracking-wider text-lime-300">Your Score</div>
              <div class="text-3xl font-extrabold">${quizScore} / ${quizQuestions.length}</div>
              <div class="text-xs text-slate-300">${quizScore === quizQuestions.length ? 'Perfect score! Great recall.' : 'Nice review! Keep sharpening your notes.'}</div>
            </div>
            <div class="flex justify-end gap-2">
              <button id="btn-quiz-restart" type="button" class="rounded-xl bg-slate-900 px-4 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">Play Again</button>
            </div>`;
          document.getElementById('btn-quiz-restart')?.addEventListener('click', startQuiz);
          return;
        }
        const q = quizQuestions[quizIndex];
        quizProgress.textContent = `Question ${quizIndex + 1} of ${quizQuestions.length}`;
        quizBody.innerHTML = `
          <div class="rounded-2xl border border-slate-200 bg-slate-50 p-4">
            <div class="mb-1.5 inline-block rounded-md bg-lime-100 px-2 py-0.5 text-[10px] font-bold text-lime-800">${escapeHtml(q.guideline)}</div>
            <p class="text-sm font-bold leading-relaxed text-slate-900">${escapeHtml(q.prompt)}</p>
            <p class="mt-2 text-[11px] font-medium text-slate-500">Which topic matches this note?</p>
          </div>
          <div class="grid grid-cols-1 gap-2">
            ${q.choices.map((c, idx) => `
              <button data-qchoice="${idx}" type="button" class="rounded-xl border border-slate-200 bg-white px-4 py-2.5 text-left text-xs font-bold text-slate-800 transition hover:border-slate-900 hover:bg-slate-50">${escapeHtml(c.text)}</button>
            `).join('')}
          </div>
          <div id="quiz-feedback" class="hidden rounded-xl px-3.5 py-2 text-xs font-semibold"></div>
          <div class="flex justify-end">
            <button id="btn-quiz-next" type="button" class="hidden rounded-xl bg-slate-900 px-4 py-2 text-xs font-bold text-lime-400 hover:bg-slate-800">${quizIndex === quizQuestions.length - 1 ? 'View Score' : 'Next Question'}</button>
          </div>`;

        quizBody.querySelectorAll('[data-qchoice]').forEach(btn => {
          btn.addEventListener('click', () => {
            if (quizAnswered) return;
            quizAnswered = true;
            const picked = q.choices[Number(btn.dataset.qchoice)];
            const fb = document.getElementById('quiz-feedback');
            if (picked.isCorrect) {
              quizScore += 1;
              btn.className = 'rounded-xl border border-lime-500 bg-lime-100 px-4 py-2.5 text-left text-xs font-bold text-lime-900';
              if (fb) { fb.className = 'rounded-xl bg-lime-50 px-3.5 py-2 text-xs font-semibold text-lime-800'; fb.textContent = 'Correct!'; }
            } else {
              btn.className = 'rounded-xl border border-rose-400 bg-rose-50 px-4 py-2.5 text-left text-xs font-bold text-rose-800';
              if (fb) { fb.className = 'rounded-xl bg-rose-50 px-3.5 py-2 text-xs font-semibold text-rose-700'; fb.textContent = `Correct answer: ${q.correctTopic}`; }
            }
            document.getElementById('btn-quiz-next')?.classList.remove('hidden');
          });
        });

        document.getElementById('btn-quiz-next')?.addEventListener('click', () => {
          quizIndex += 1;
          quizAnswered = false;
          renderQuizStep();
        });
      }

      function startQuiz() {
        quizQuestions = buildQuizFromStudy();
        quizIndex = 0;
        quizScore = 0;
        quizAnswered = false;
        renderQuizStep();
      }

      document.getElementById('btn-open-quiz')?.addEventListener('click', () => {
        if (!modalQuiz) return;
        modalQuiz.classList.remove('hidden');
        modalQuiz.classList.add('flex');
        quizProgress.textContent = `${(state.study || []).length} notes ready`;
        quizBody.innerHTML = `
          <div class="rounded-2xl bg-slate-50 p-5 text-center space-y-2">
            <div class="text-sm font-extrabold text-slate-900">Ready to test your Knowledge Base?</div>
            <p class="text-xs text-slate-500">Pulls random topics from your Study notes and turns them into a quick multiple-choice quiz.</p>
          </div>
          <div class="flex justify-center">
            <button id="btn-quiz-start" type="button" class="rounded-xl bg-slate-900 px-6 py-2.5 text-xs font-bold text-lime-400 transition hover:bg-slate-800">Start Quiz</button>
          </div>`;
        document.getElementById('btn-quiz-start')?.addEventListener('click', startQuiz);
      });

      document.getElementById('btn-close-quiz')?.addEventListener('click', () => {
        modalQuiz?.classList.add('hidden');
        modalQuiz?.classList.remove('flex');
      });
      modalQuiz?.addEventListener('click', (e) => {
        if (e.target === modalQuiz) {
          modalQuiz.classList.add('hidden');
          modalQuiz.classList.remove('flex');
        }
      });

      // Study controls
      document.getElementById('btn-toggle-study-form').addEventListener('click', () => {
        const f = document.getElementById('form-study');
        f.classList.toggle('hidden');
        f.classList.toggle('grid');
      });
      document.getElementById('btn-filter-review').addEventListener('click', (e) => {
        studyReviewOnly = !studyReviewOnly;
        e.currentTarget.classList.toggle('bg-amber-200', studyReviewOnly);
        e.currentTarget.classList.toggle('bg-amber-50', !studyReviewOnly);
        renderStudy();
      });
      document.getElementById('input-study-search').addEventListener('input', (e) => {
        studySearchQuery = e.target.value.trim().toLowerCase();
        renderStudy();
      });

      function getRelatedStudyEntries(entry) {
        const stopWords = new Set(['with','from','that','this','have','your','into','when','then','also','note','notes','guideline','updated','clinical','personal','summary']);
        const tokenize = (s) => `${s.topic} ${s.guideline || ''} ${s.notes || ''}`
          .toLowerCase()
          .split(/[^a-z0-9\u0E00-\u0E7F]+/)
          .filter(w => w.length >= 3 && !stopWords.has(w));
        const baseTokens = new Set(tokenize(entry));
        return state.study
          .filter(other => other.id !== entry.id)
          .map(other => {
            const shared = [...new Set(tokenize(other).filter(t => baseTokens.has(t)))];
            return { entry: other, shared };
          })
          .filter(x => x.shared.length > 0)
          .sort((a, b) => b.shared.length - a.shared.length)
          .slice(0, 3);
      }

      function renderStudySummary(latestEntry = null) {
        const sumEl = document.getElementById('study-summary-text');
        const linksEl = document.getElementById('study-summary-links');
        if (!sumEl || !linksEl) return;

        const total = state.study.length;
        const reviewCount = state.study.filter(s => s.needsReview).length;
        const updatedToday = state.study.filter(s => s.updated === todayStr).length;
        const target = latestEntry || state.study[0];
        const related = target ? getRelatedStudyEntries(target) : [];

        sumEl.textContent = `Summary: ${total} entries • ${updatedToday} updated today • ${reviewCount} flagged for review`;
        linksEl.textContent = target && related.length
          ? `Linked to "${target.topic}": ${related.map(r => r.entry.topic).join(', ')}`
          : (target ? `Latest: ${target.topic}` : 'Add your first note to build links');
      }

      document.getElementById('form-study').addEventListener('submit', (e) => {
        e.preventDefault();
        const newEntry = {
          id: uid('st'),
          topic: document.getElementById('input-study-topic').value.trim(),
          guideline: document.getElementById('input-study-guideline').value.trim() || 'Personal Note',
          notes: document.getElementById('input-study-notes').value.trim(),
          link: document.getElementById('input-study-link').value.trim(),
          needsReview: false,
          updated: todayStr
        };
        state.study.unshift(newEntry);
        selectedStudyId = newEntry.id;
        const related = getRelatedStudyEntries(newEntry);
        e.target.reset();
        e.target.classList.add('hidden');
        e.target.classList.remove('grid');
        saveState(true);
        renderStudy();
        showToast(related.length
          ? `Saved "${newEntry.topic}" • Linked to ${related.length} topic${related.length > 1 ? 's' : ''}`
          : `Saved "${newEntry.topic}"`);
      });

      function renderStudy() {
        const baseItems = studyReviewOnly ? state.study.filter(s => s.needsReview) : state.study;
        const items = studySearchQuery
          ? baseItems.filter(s =>
              s.topic.toLowerCase().includes(studySearchQuery) ||
              (s.guideline || '').toLowerCase().includes(studySearchQuery) ||
              (s.notes || '').toLowerCase().includes(studySearchQuery)
            )
          : baseItems;

        renderStudySummary();
        renderStudyMap(items);
        renderRemarks();

        const list = document.getElementById('study-list');
        list.innerHTML = items.map(s => {
          const related = getRelatedStudyEntries(s);
          return `
          <div class="glass-card flex flex-col justify-between rounded-2xl p-5 ${s.needsReview ? 'border-amber-300 bg-amber-50/40' : ''}">
            <div>
              <div class="flex items-start justify-between gap-2">
                <h3 class="text-sm font-extrabold text-slate-900">${escapeHtml(s.topic)}</h3>
                <span class="shrink-0 rounded-lg bg-slate-100 px-2 py-0.5 text-[10px] font-bold text-slate-600">${escapeHtml(s.guideline)}</span>
              </div>
              <p class="mt-2 whitespace-pre-line text-xs leading-relaxed text-slate-600">${escapeHtml(s.notes)}</p>
              ${related.length ? `
                <div class="mt-3 flex flex-wrap items-center gap-1.5">
                  <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Related:</span>
                  ${related.map(r => `<button data-stjump="${r.entry.id}" type="button" class="rounded-md bg-lime-100 px-2 py-0.5 text-[10px] font-bold text-lime-900 hover:bg-lime-200">${escapeHtml(r.entry.topic)}</button>`).join('')}
                </div>` : ''}
            </div>
            <div class="mt-4 flex items-center justify-between border-t border-slate-100 pt-3">
              <span class="text-[10px] font-medium text-slate-400">Updated ${s.updated}</span>
              <div class="flex items-center gap-2">
                ${s.link ? `<a href="${escapeHtml(s.link)}" target="_blank" rel="noopener" class="text-[11px] font-bold text-sky-600 hover:underline">Link</a>` : ''}
                <button data-strev="${s.id}" type="button" class="rounded-lg px-2 py-1 text-[10px] font-bold ${s.needsReview ? 'bg-amber-200 text-amber-900' : 'bg-slate-100 text-slate-600'}">${s.needsReview ? 'Reviewed' : 'Flag Review'}</button>
                <button data-stdel="${s.id}" type="button" class="text-[11px] font-bold text-slate-400 hover:text-rose-600">×</button>
              </div>
            </div>
          </div>`;
        }).join('') || '<div class="col-span-2 text-xs text-slate-400">No entries found.</div>';

        list.querySelectorAll('[data-stjump]').forEach(btn => btn.addEventListener('click', () => {
          selectedStudyId = btn.dataset.stjump;
          renderStudyMap(items);
          document.getElementById('study-map-svg')?.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }));
        list.querySelectorAll('[data-strev]').forEach(btn => btn.addEventListener('click', () => {
          const it = state.study.find(x => x.id === btn.dataset.strev);
          if (it) it.needsReview = !it.needsReview;
          saveState(); renderStudy();
        }));
        list.querySelectorAll('[data-stdel]').forEach(btn => btn.addEventListener('click', () => {
          state.study = state.study.filter(x => x.id !== btn.dataset.stdel);
          saveState(); renderStudy();
        }));
      }

      function renderStudyMap(items) {
        const svg = document.getElementById('study-map-svg');
        const detail = document.getElementById('study-map-detail');
        if (!svg || !detail) return;

        const cx = 320, cy = 150;
        const centerLabel = studySearchQuery ? `Search: ${studySearchQuery}` : 'Knowledge Hub';
        const nodes = items.slice(0, 8);
        const radiusX = nodes.length <= 3 ? 175 : 215;
        const radiusY = 98;

        let edgesHtml = '';
        let nodesHtml = '';

        nodes.forEach((n, idx) => {
          const angle = (Math.PI * 2 * idx) / Math.max(nodes.length, 1) - Math.PI / 2;
          const x = Math.round(cx + radiusX * Math.cos(angle));
          const y = Math.round(cy + radiusY * Math.sin(angle));
          const isSelected = selectedStudyId === n.id;
          const shortTitle = n.topic.length > 20 ? n.topic.slice(0, 18) + '…' : n.topic;
          const shortGuide = (n.guideline || 'Note').length > 18 ? (n.guideline || 'Note').slice(0, 16) + '…' : (n.guideline || 'Note');

          edgesHtml += `<line x1="${cx}" y1="${cy}" x2="${x}" y2="${y}" stroke="${isSelected ? '#65A30D' : '#CBD5E1'}" stroke-width="${isSelected ? 2.5 : 1.5}" stroke-dasharray="${studySearchQuery ? '0' : '4 3'}" />`;

          nodesHtml += `
            <g data-map-node="${n.id}" class="cursor-pointer">
              <rect x="${x - 74}" y="${y - 24}" width="148" height="48" rx="14"
                fill="${isSelected ? '#0F172A' : (n.needsReview ? '#FFFBEB' : '#FFFFFF')}"
                stroke="${isSelected ? '#A3E635' : (n.needsReview ? '#F59E0B' : '#CBD5E1')}"
                stroke-width="${isSelected ? 2.5 : 1.5}" />
              <text x="${x}" y="${y - 4}" text-anchor="middle" font-size="11" font-weight="800" fill="${isSelected ? '#FFFFFF' : '#0F172A'}">${escapeHtml(shortTitle)}</text>
              <text x="${x}" y="${y + 12}" text-anchor="middle" font-size="9.5" font-weight="600" fill="${isSelected ? '#A3E635' : '#64748B'}">${escapeHtml(shortGuide)}</text>
            </g>`;
        });

        const centerHtml = `
          <g>
            <rect x="${cx - 72}" y="${cy - 22}" width="144" height="44" rx="22" fill="#0F172A" />
            <text x="${cx}" y="${cy + 4}" text-anchor="middle" font-size="11" font-weight="800" fill="#A3E635">${escapeHtml(centerLabel.length > 20 ? centerLabel.slice(0, 18) + '…' : centerLabel)}</text>
          </g>`;

        svg.innerHTML = nodes.length
          ? edgesHtml + centerHtml + nodesHtml
          : centerHtml + `<text x="${cx}" y="${cy + 48}" text-anchor="middle" font-size="11" fill="#64748B">No matching diseases or notes found.</text>`;

        svg.querySelectorAll('[data-map-node]').forEach(g => {
          g.addEventListener('click', () => {
            selectedStudyId = g.dataset.mapNode;
            renderStudyMap(items);
          });
        });

        const active = items.find(i => i.id === selectedStudyId) || items[0];
        if (active) {
          const related = getRelatedStudyEntries(active);
          detail.innerHTML = `
            <div>
              <div class="flex items-center justify-between gap-2">
                <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Linked Guideline</span>
                ${active.needsReview ? '<span class="rounded bg-amber-100 px-1.5 py-0.5 text-[10px] font-bold text-amber-800">Review</span>' : ''}
              </div>
              <h3 class="mt-1 text-sm font-extrabold text-slate-900">${escapeHtml(active.topic)}</h3>
              <div class="mt-1 inline-block rounded-lg bg-lime-100 px-2 py-0.5 text-[10px] font-bold text-lime-800">${escapeHtml(active.guideline || 'Personal Note')}</div>
              <p class="mt-2.5 whitespace-pre-line text-xs leading-relaxed text-slate-600">${escapeHtml(active.notes)}</p>
              ${related.length ? `
                <div class="mt-3 border-t border-slate-100 pt-2.5">
                  <div class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Auto-Linked Topics</div>
                  <div class="mt-1.5 flex flex-wrap gap-1.5">
                    ${related.map(r => `<button data-detail-jump="${r.entry.id}" type="button" class="rounded-lg bg-slate-100 px-2 py-1 text-[10px] font-bold text-slate-800 hover:bg-slate-900 hover:text-lime-400">${escapeHtml(r.entry.topic)}</button>`).join('')}
                  </div>
                </div>` : ''}
            </div>
            <div class="mt-3 flex items-center justify-between border-t border-slate-100 pt-2.5 text-[10px]">
              <span class="text-slate-400">Updated ${active.updated}</span>
              ${active.link ? `<a href="${escapeHtml(active.link)}" target="_blank" rel="noopener" class="font-bold text-sky-600 hover:underline">Open Reference</a>` : ''}
            </div>`;
          detail.querySelectorAll('[data-detail-jump]').forEach(btn => btn.addEventListener('click', () => {
            selectedStudyId = btn.dataset.detailJump;
            renderStudyMap(items);
          }));
        } else {
          detail.innerHTML = `
            <div>
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Selected Node</div>
              <div class="mt-2 text-xs text-slate-500">No entries match your search. Try another keyword or add a new entry.</div>
            </div>`;
        }
      }

      // ==================== RESEARCH (KANBAN) ====================
      document.getElementById('btn-toggle-res-form').addEventListener('click', () => {
        const f = document.getElementById('form-res');
        f.classList.toggle('hidden');
        f.classList.toggle('grid');
      });
      document.getElementById('form-res').addEventListener('submit', (e) => {
        e.preventDefault();
        state.research.unshift({
          id: uid('r'),
          title: document.getElementById('input-res-title').value.trim(),
          status: document.getElementById('input-res-status').value
        });
        e.target.reset();
        e.target.classList.add('hidden');
        e.target.classList.remove('grid');
        saveState(true);
        renderResearch();
      });

      function renderResearch() {
        const cols = ['To Do', 'In Progress', 'Review', 'Done'];
        const board = document.getElementById('research-board');
        board.innerHTML = cols.map(col => {
          const tasks = state.research.filter(r => r.status === col);
          return `
            <div class="glass-card rounded-2xl p-4 space-y-2.5">
              <div class="flex items-center justify-between">
                <span class="text-xs font-extrabold uppercase tracking-wider text-slate-700">${col}</span>
                <span class="rounded-full bg-slate-100 px-2 py-0.5 text-[10px] font-bold text-slate-600">${tasks.length}</span>
              </div>
              <div class="space-y-2">
                ${tasks.map(t => `
                  <div class="rounded-xl border border-slate-200 bg-slate-50 p-3">
                    <div class="text-xs font-bold text-slate-800">${escapeHtml(t.title)}</div>
                    <div class="mt-2 flex items-center justify-between">
                      <select data-rmove="${t.id}" class="rounded bg-white px-1.5 py-0.5 text-[10px] font-semibold text-slate-600 border border-slate-200">
                        ${cols.map(c => `<option value="${c}" ${c===t.status?'selected':''}>${c}</option>`).join('')}
                      </select>
                      <button data-rdel="${t.id}" type="button" class="text-[11px] font-bold text-slate-400 hover:text-rose-600">×</button>
                    </div>
                  </div>
                `).join('') || '<div class="text-[11px] text-slate-400">Empty</div>'}
              </div>
            </div>`;
        }).join('');

        board.querySelectorAll('[data-rmove]').forEach(sel => sel.addEventListener('change', () => {
          const t = state.research.find(x => x.id === sel.dataset.rmove);
          if (t) t.status = sel.value;
          saveState(true); renderResearch();
        }));
        board.querySelectorAll('[data-rdel]').forEach(btn => btn.addEventListener('click', () => {
          state.research = state.research.filter(x => x.id !== btn.dataset.rdel);
          saveState(); renderResearch();
        }));

        renderResearchFiles();
      }

      // Research File & Version Vault
      document.getElementById('btn-toggle-rfile-form').addEventListener('click', () => {
        const f = document.getElementById('form-rfile');
        f.classList.toggle('hidden');
        f.classList.toggle('grid');
        document.getElementById('input-rfile-date').value = todayStr;
      });
      document.getElementById('input-rfile-search').addEventListener('input', (e) => {
        rfileSearch = e.target.value.trim().toLowerCase();
        renderResearchFiles();
      });
      document.getElementById('form-rfile').addEventListener('submit', (e) => {
        e.preventDefault();
        state.researchFiles.unshift({
          id: uid('rf'),
          name: document.getElementById('input-rfile-name').value.trim(),
          version: document.getElementById('input-rfile-ver').value.trim() || 'v1.0',
          category: document.getElementById('input-rfile-cat').value,
          status: document.getElementById('input-rfile-status').value,
          date: document.getElementById('input-rfile-date').value || todayStr,
          link: document.getElementById('input-rfile-link').value.trim(),
          note: document.getElementById('input-rfile-note').value.trim(),
          isLatest: false
        });
        e.target.reset();
        e.target.classList.add('hidden');
        e.target.classList.remove('grid');
        saveState(true);
        renderResearchFiles();
        showToast('Research file saved');
      });

      function renderResearchFiles() {
        const cats = ['All', 'Proposal', 'Data', 'Manuscript', 'Slide', 'Ref'];
        const filterBox = document.getElementById('rfile-cat-filters');
        filterBox.innerHTML = cats.map(c => `
          <button data-rfcat="${c}" type="button" class="rounded-lg px-2.5 py-1 text-[11px] font-bold ${rfileCatFilter === c ? 'bg-slate-900 text-lime-400' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}">${c}</button>
        `).join('');
        filterBox.querySelectorAll('[data-rfcat]').forEach(btn => {
          btn.addEventListener('click', () => { rfileCatFilter = btn.dataset.rfcat; renderResearchFiles(); });
        });

        const items = (state.researchFiles || [])
          .filter(f => (rfileCatFilter === 'All' || f.category === rfileCatFilter))
          .filter(f => !rfileSearch || f.name.toLowerCase().includes(rfileSearch) || (f.note || '').toLowerCase().includes(rfileSearch))
          .sort((a, b) => (b.isLatest ? 1 : 0) - (a.isLatest ? 1 : 0) || (b.date || '').localeCompare(a.date || ''));

        const list = document.getElementById('rfile-list');
        const statusCls = (st) => st === 'Final' ? 'bg-lime-200 text-lime-900'
          : st === 'Submitted' ? 'bg-sky-200 text-sky-900'
          : st === 'Archive' ? 'bg-slate-200 text-slate-500'
          : 'bg-amber-100 text-amber-800';

        list.innerHTML = items.map(f => `
          <div class="flex flex-col gap-2 rounded-2xl border p-3.5 transition sm:flex-row sm:items-center sm:justify-between ${f.isLatest ? 'border-lime-500 bg-lime-50/50' : 'border-slate-200 bg-slate-50/70'}">
            <div class="min-w-0 flex-1">
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="truncate text-xs font-extrabold text-slate-900">${escapeHtml(f.name)}</span>
                <span class="rounded bg-slate-900 px-1.5 py-0.5 text-[10px] font-bold text-lime-300">${escapeHtml(f.version)}</span>
                <span class="rounded bg-slate-200 px-1.5 py-0.5 text-[10px] font-bold text-slate-700">${f.category}</span>
                <span class="rounded px-1.5 py-0.5 text-[10px] font-bold ${statusCls(f.status)}">${f.status}</span>
                ${f.isLatest ? '<span class="rounded bg-lime-500 px-1.5 py-0.5 text-[10px] font-extrabold text-slate-900">LATEST</span>' : ''}
              </div>
              <div class="mt-1 text-[11px] text-slate-500">Updated ${f.date}${f.note ? ' • ' + escapeHtml(f.note) : ''}</div>
            </div>
            <div class="flex shrink-0 items-center gap-1.5">
              ${f.link ? `<a href="${escapeHtml(f.link)}" target="_blank" rel="noopener" class="rounded-lg border border-slate-300 bg-white px-2.5 py-1 text-[11px] font-bold text-slate-700 hover:bg-slate-100">Open</a>` : ''}
              <button data-rflatest="${f.id}" type="button" class="rounded-lg px-2.5 py-1 text-[11px] font-bold ${f.isLatest ? 'bg-lime-200 text-lime-900' : 'bg-white border border-slate-300 text-slate-700 hover:bg-slate-900 hover:text-lime-400'}">${f.isLatest ? 'Unpin' : 'Set Latest'}</button>
              <button data-rfdel="${f.id}" type="button" class="ml-1 text-xs font-bold text-slate-400 hover:text-rose-600">×</button>
            </div>
          </div>
        `).join('') || '<div class="text-xs text-slate-400">No files match your filter.</div>';

        list.querySelectorAll('[data-rflatest]').forEach(btn => btn.addEventListener('click', () => {
          const it = state.researchFiles.find(x => x.id === btn.dataset.rflatest);
          if (it) it.isLatest = !it.isLatest;
          saveState(true); renderResearchFiles();
        }));
        list.querySelectorAll('[data-rfdel]').forEach(btn => btn.addEventListener('click', () => {
          state.researchFiles = state.researchFiles.filter(x => x.id !== btn.dataset.rfdel);
          saveState(); renderResearchFiles();
        }));
      }

      // ==================== FINANCE (VISUAL CHARTS) ====================
      document.getElementById('input-budget').addEventListener('change', (e) => {
        state.budget = Math.max(0, Number(e.target.value) || 0);
        saveState(); renderFinance();
      });
      document.getElementById('form-fin').addEventListener('submit', (e) => {
        e.preventDefault();
        state.finance.unshift({
          id: uid('f'),
          amount: Math.max(1, Number(document.getElementById('input-fin-amount').value) || 0),
          type: document.getElementById('input-fin-type').value,
          category: document.getElementById('input-fin-cat').value,
          note: document.getElementById('input-fin-note').value.trim(),
          date: todayStr
        });
        e.target.reset();
        saveState(true);
        renderFinance();
      });

      function renderFinance() {
        document.getElementById('input-budget').value = state.budget;
        const expenses = state.finance.filter(f => f.type === 'expense');
        const incomes = state.finance.filter(f => f.type === 'income');
        const totalExp = expenses.reduce((a, b) => a + b.amount, 0);
        const totalInc = incomes.reduce((a, b) => a + b.amount, 0);

        document.getElementById('fin-budget-text').textContent = `${totalExp.toLocaleString()} / ${state.budget.toLocaleString()} THB`;
        const pct = state.budget ? Math.min(100, Math.round((totalExp / state.budget) * 100)) : 0;
        const bar = document.getElementById('fin-budget-bar');
        bar.style.width = `${pct}%`;
        bar.className = `h-full rounded-full transition-all ${pct >= 100 ? 'bg-rose-500' : pct >= 75 ? 'bg-amber-400' : 'bg-lime-500'}`;

        // Category Donut Chart
        const catMap = {};
        expenses.forEach(e => { catMap[e.category] = (catMap[e.category] || 0) + e.amount; });
        const catCtx = document.getElementById('chart-cat').getContext('2d');
        if (chartCat) chartCat.destroy();
        chartCat = new Chart(catCtx, {
          type: 'doughnut',
          data: {
            labels: Object.keys(catMap).length ? Object.keys(catMap) : ['No Data'],
            datasets: [{
              data: Object.values(catMap).length ? Object.values(catMap) : [1],
              backgroundColor: ['#0F172A', '#84CC16', '#38BDF8', '#F59E0B', '#94A3B8'],
              borderWidth: 2,
              borderColor: '#FFFFFF'
            }]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            cutout: '66%',
            plugins: { legend: { position: 'bottom', labels: { color: '#475569', font: { size: 11 } } } }
          }
        });

        // Income vs Expense Bar Chart
        const barCtx = document.getElementById('chart-bar').getContext('2d');
        if (chartBar) chartBar.destroy();
        chartBar = new Chart(barCtx, {
          type: 'bar',
          data: {
            labels: ['Income', 'Expense'],
            datasets: [{
              data: [totalInc, totalExp],
              backgroundColor: ['#84CC16', '#0F172A'],
              borderRadius: 10
            }]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: { legend: { display: false } },
            scales: {
              y: { ticks: { color: '#64748B', font: { size: 11 } }, grid: { color: '#F1F5F9' } },
              x: { ticks: { color: '#334155', font: { size: 12, weight: 'bold' } }, grid: { display: false } }
            }
          }
        });

        // Recent Entries
        const list = document.getElementById('fin-list');
        list.innerHTML = state.finance.slice(0, 10).map(f => `
          <div class="flex items-center justify-between rounded-xl border border-slate-100 bg-slate-50 px-3 py-2 text-xs">
            <div>
              <span class="font-bold text-slate-900">${f.category}</span>
              <span class="ml-1.5 text-slate-500">${escapeHtml(f.note || f.date)}</span>
            </div>
            <div class="flex items-center gap-3">
              <span class="font-extrabold ${f.type==='income' ? 'text-lime-700' : 'text-slate-900'}">${f.type==='income'?'+':'-'}${f.amount.toLocaleString()}</span>
              <button data-fdel="${f.id}" type="button" class="text-slate-400 hover:text-rose-600 font-bold">×</button>
            </div>
          </div>
        `).join('') || '<div class="text-xs text-slate-400">No entries yet.</div>';
        list.querySelectorAll('[data-fdel]').forEach(btn => btn.addEventListener('click', () => {
          state.finance = state.finance.filter(x => x.id !== btn.dataset.fdel);
          saveState(); renderFinance();
        }));
      }

      // ==================== PROFILE & PORTFOLIO ====================
      function applyProfileBranding() {
        const p = state.profile || defaultState.profile;
        const brand = (p.brandName || 'LifeOS').trim();
        const headerBrand = document.getElementById('header-brand-name');
        if (headerBrand) headerBrand.textContent = brand;
        document.title = `${brand} — ${p.nameEn || 'Personal Life Dashboard'}`;

        const avatar = document.getElementById('prof-avatar');
        const nameEnEl = document.getElementById('prof-display-name');
        const usernameEl = document.getElementById('prof-display-username');
        const nameThEl = document.getElementById('prof-display-name-th');
        const subEl = document.getElementById('prof-display-subtitle');
        const metaEl = document.getElementById('prof-display-meta');
        const bioEl = document.getElementById('prof-display-bio');

        if (avatar) avatar.textContent = (p.initials || 'OS').toUpperCase().slice(0, 3);
        const cleanUser = (p.username || '').replace(/^@+/, '').trim();
        if (nameEnEl) nameEnEl.textContent = cleanUser ? `@${cleanUser}` : (p.nameEn || 'Clinical Portfolio');
        if (usernameEl) {
          usernameEl.textContent = cleanUser && p.nameEn && p.nameEn !== 'Clinical Portfolio' ? p.nameEn : '';
          usernameEl.classList.toggle('hidden', !usernameEl.textContent);
        }
        if (nameThEl) {
          nameThEl.textContent = p.nameTh || '';
          nameThEl.classList.toggle('hidden', !p.nameTh);
        }
        if (subEl) {
          const parts = [p.role, p.org].filter(Boolean);
          subEl.textContent = parts.length ? parts.join(' • ') : 'Personal LifeOS • Shifts, Research & Achievements';
        }
        if (metaEl) {
          const badges = [];
          if (p.license) badges.push(`<span class="rounded-md bg-white/10 px-2 py-0.5 font-semibold text-white">ID: ${escapeHtml(p.license)}</span>`);
          if (p.location) badges.push(`<span class="rounded-md bg-white/10 px-2 py-0.5">${escapeHtml(p.location)}</span>`);
          if (p.email) badges.push(`<span class="rounded-md bg-white/10 px-2 py-0.5">${escapeHtml(p.email)}</span>`);
          if (p.phone) badges.push(`<span class="rounded-md bg-white/10 px-2 py-0.5">${escapeHtml(p.phone)}</span>`);
          if (p.website) badges.push(`<a href="${escapeHtml(p.website)}" target="_blank" rel="noopener" class="rounded-md bg-lime-400/20 px-2 py-0.5 font-bold text-lime-300 hover:bg-lime-400/30">Portfolio Link ↗</a>`);
          metaEl.innerHTML = badges.join('');
        }
        if (bioEl) {
          bioEl.textContent = p.bio || '';
          bioEl.classList.toggle('hidden', !p.bio);
        }
      }

      // ==================== THEME & APPEARANCE STUDIO ====================
      function hexToRgba(hex, alpha) {
        const clean = (hex || '#FFFFFF').replace('#', '');
        const r = parseInt(clean.substring(0, 2), 16) || 255;
        const g = parseInt(clean.substring(2, 4), 16) || 255;
        const b = parseInt(clean.substring(4, 6), 16) || 255;
        return `rgba(${r}, ${g}, ${b}, ${alpha})`;
      }

      function applyTheme() {
        const t = state.theme || defaultState.theme;
        const root = document.documentElement;
        root.style.setProperty('--custom-bg', t.bgColor || '#F8FAFC');
        root.style.setProperty('--custom-text', t.textColor || '#0F172A');
        const alpha = Math.max(0.4, Math.min(1, (Number(t.cardOpacity) || 100) / 100));
        root.style.setProperty('--custom-card-bg', hexToRgba(t.cardColor || '#FFFFFF', alpha));
        root.style.setProperty('--custom-bg-image', t.bgImage ? `url("${t.bgImage}")` : 'none');

        const bgIn = document.getElementById('input-theme-bg');
        const txIn = document.getElementById('input-theme-text');
        const cdIn = document.getElementById('input-theme-card');
        const opIn = document.getElementById('input-theme-opacity');
        if (bgIn) { bgIn.value = t.bgColor || '#F8FAFC'; document.getElementById('label-theme-bg').textContent = bgIn.value.toUpperCase(); }
        if (txIn) { txIn.value = t.textColor || '#0F172A'; document.getElementById('label-theme-text').textContent = txIn.value.toUpperCase(); }
        if (cdIn) { cdIn.value = t.cardColor || '#FFFFFF'; document.getElementById('label-theme-card').textContent = cdIn.value.toUpperCase(); }
        if (opIn) { opIn.value = t.cardOpacity ?? 100; document.getElementById('label-theme-opacity').textContent = `${opIn.value}%`; }
      }

      document.getElementById('input-theme-bg')?.addEventListener('input', (e) => {
        state.theme.bgColor = e.target.value; saveState(); applyTheme();
      });
      document.getElementById('input-theme-text')?.addEventListener('input', (e) => {
        state.theme.textColor = e.target.value; saveState(); applyTheme();
      });
      document.getElementById('input-theme-card')?.addEventListener('input', (e) => {
        state.theme.cardColor = e.target.value; saveState(); applyTheme();
      });
      document.getElementById('input-theme-opacity')?.addEventListener('input', (e) => {
        state.theme.cardOpacity = Number(e.target.value); saveState(); applyTheme();
      });
      document.getElementById('input-theme-bg-img')?.addEventListener('change', (e) => {
        const file = e.target.files[0];
        if (!file) return;
        if (file.size > 10 * 1024 * 1024) {
          showToast('Image too large (max 10MB)');
          return;
        }
        const reader = new FileReader();
        reader.onload = () => {
          const img = new Image();
          img.onload = () => {
            try {
              const canvas = document.createElement('canvas');
              const maxDim = 1440;
              let w = img.width;
              let h = img.height;
              if (w > maxDim || h > maxDim) {
                const ratio = Math.min(maxDim / w, maxDim / h);
                w = Math.round(w * ratio);
                h = Math.round(h * ratio);
              }
              canvas.width = w;
              canvas.height = h;
              const ctx = canvas.getContext('2d');
              ctx.drawImage(img, 0, 0, w, h);
              state.theme.bgImage = canvas.toDataURL('image/jpeg', 0.72);
            } catch {
              state.theme.bgImage = reader.result;
            }
            saveState();
            if (currentUser) saveAccountDataNow();
            applyTheme();
            showToast('Wallpaper saved & synced');
          };
          img.onerror = () => {
            state.theme.bgImage = reader.result;
            saveState();
            applyTheme();
            showToast('Wallpaper updated');
          };
          img.src = reader.result;
        };
        reader.readAsDataURL(file);
      });
      document.getElementById('btn-clear-bg-img')?.addEventListener('click', () => {
        state.theme.bgImage = '';
        saveState();
        applyTheme();
        showToast('Wallpaper cleared');
      });
      document.getElementById('btn-reset-theme')?.addEventListener('click', () => {
        state.theme = { ...defaultState.theme };
        saveState();
        applyTheme();
        showToast('Theme reset to default');
      });

      document.getElementById('btn-toggle-prof-edit').addEventListener('click', () => {
        const f = document.getElementById('form-profile');
        const p = state.profile || defaultState.profile;
        const willShow = f.classList.contains('hidden');
        if (willShow) {
          document.getElementById('input-prof-brand').value = p.brandName || 'LifeOS';
          document.getElementById('input-prof-username').value = p.username || '';
          document.getElementById('input-prof-initials').value = p.initials || 'OS';
          document.getElementById('input-prof-license').value = p.license || '';
          document.getElementById('input-prof-name-en').value = p.nameEn || '';
          document.getElementById('input-prof-name-th').value = p.nameTh || '';
          document.getElementById('input-prof-role').value = p.role || '';
          document.getElementById('input-prof-org').value = p.org || '';
          document.getElementById('input-prof-email').value = p.email || '';
          document.getElementById('input-prof-phone').value = p.phone || '';
          document.getElementById('input-prof-location').value = p.location || '';
          document.getElementById('input-prof-website').value = p.website || '';
          document.getElementById('input-prof-bio').value = p.bio || '';
        }
        f.classList.toggle('hidden');
        f.classList.toggle('grid');
      });

      document.getElementById('btn-cancel-prof-edit').addEventListener('click', () => {
        const f = document.getElementById('form-profile');
        f.classList.add('hidden');
        f.classList.remove('grid');
      });

      document.getElementById('form-profile').addEventListener('submit', (e) => {
        e.preventDefault();
        state.profile = {
          brandName: document.getElementById('input-prof-brand').value.trim() || 'LifeOS',
          username: document.getElementById('input-prof-username').value.replace(/^@+/, '').trim(),
          initials: (document.getElementById('input-prof-initials').value.trim() || 'OS').toUpperCase(),
          license: document.getElementById('input-prof-license').value.trim(),
          nameEn: document.getElementById('input-prof-name-en').value.trim() || 'Clinical Portfolio',
          nameTh: document.getElementById('input-prof-name-th').value.trim(),
          role: document.getElementById('input-prof-role').value.trim(),
          org: document.getElementById('input-prof-org').value.trim(),
          email: document.getElementById('input-prof-email').value.trim(),
          phone: document.getElementById('input-prof-phone').value.trim(),
          location: document.getElementById('input-prof-location').value.trim(),
          website: document.getElementById('input-prof-website').value.trim(),
          bio: document.getElementById('input-prof-bio').value.trim()
        };
        saveState(true);
        applyProfileBranding();
        e.target.classList.add('hidden');
        e.target.classList.remove('grid');
        showToast('Profile & portfolio updated');
      });

      document.getElementById('btn-toggle-ach-form').addEventListener('click', () => {
        const f = document.getElementById('form-ach');
        f.classList.toggle('hidden');
        f.classList.toggle('grid');
      });

      document.getElementById('form-ach').addEventListener('submit', (e) => {
        e.preventDefault();
        state.achievements.unshift({
          id: uid('a'),
          title: document.getElementById('input-ach-title').value.trim(),
          category: document.getElementById('input-ach-cat').value,
          date: document.getElementById('input-ach-date').value || todayStr,
          time: document.getElementById('input-ach-time').value || '',
          notified: false
        });
        e.target.reset();
        e.target.classList.add('hidden');
        e.target.classList.remove('grid');
        saveState(true);
        renderProfile();
        showToast('Activity saved with reminder');
      });

      function renderProfile() {
        applyProfileBranding();
        document.getElementById('prof-hours').textContent = state.shifts.filter(s => s.type !== 'Off').length * 8;
        document.getElementById('prof-procs').textContent = state.procedures.reduce((a, p) => a + (p.done || 0), 0);
        document.getElementById('prof-study').textContent = state.study.length;
        document.getElementById('prof-research').textContent = state.research.length;

        const tl = document.getElementById('ach-timeline');
        tl.innerHTML = state.achievements.map(a => {
          const dot = a.category === 'Clinical' ? 'bg-lime-500' : a.category === 'Research' ? 'bg-sky-500' : a.category === 'Award' ? 'bg-amber-500' : 'bg-slate-900';
          return `
            <div class="flex items-start gap-3">
              <div class="mt-3.5 flex flex-col items-center">
                <span class="h-3 w-3 shrink-0 rounded-full ring-4 ring-slate-100 ${dot}"></span>
              </div>
              <div class="flex flex-1 items-start justify-between gap-2 rounded-2xl border border-slate-200/80 bg-slate-50/70 p-3.5">
                <div>
                  <div class="text-xs font-extrabold text-slate-900">${escapeHtml(a.title)}</div>
                  <div class="mt-0.5 text-[11px] font-medium text-slate-500">${a.category} • ${a.date}${a.time ? ' • ' + a.time : ''}</div>
                </div>
                <button data-adel="${a.id}" type="button" class="text-[11px] font-bold text-slate-400 hover:text-rose-600">×</button>
              </div>
            </div>`;
        }).join('') || '<div class="text-xs text-slate-400">No activities recorded yet.</div>';

        tl.querySelectorAll('[data-adel]').forEach(btn => btn.addEventListener('click', () => {
          state.achievements = state.achievements.filter(x => x.id !== btn.dataset.adel);
          saveState(); renderProfile();
        }));

        renderCertifications();
      }

      // Certifications & Renewals
      document.getElementById('btn-toggle-cert-form').addEventListener('click', () => {
        const f = document.getElementById('form-cert');
        f.classList.toggle('hidden');
        f.classList.toggle('grid');
      });

      document.getElementById('form-cert').addEventListener('submit', (e) => {
        e.preventDefault();
        state.certifications.unshift({
          id: uid('cert'),
          name: document.getElementById('input-cert-name').value.trim(),
          issuer: document.getElementById('input-cert-issuer').value.trim() || 'Issuer',
          expiry: document.getElementById('input-cert-expiry').value
        });
        e.target.reset();
        e.target.classList.add('hidden');
        e.target.classList.remove('grid');
        saveState(true);
        renderCertifications();
        showToast('Certification added');
      });

      function renderCertifications() {
        const list = document.getElementById('cert-list');
        if (!list) return;
        const certs = (Array.isArray(state.certifications) ? state.certifications : [])
          .slice()
          .sort((a, b) => (a.expiry || '').localeCompare(b.expiry || ''));

        list.innerHTML = certs.map(c => {
          const daysLeft = Math.ceil((new Date(c.expiry + 'T00:00:00') - new Date(todayStr + 'T00:00:00')) / 86400000);
          let badge = '<span class="rounded-lg bg-lime-100 px-2 py-0.5 text-[10px] font-bold text-lime-800">Valid</span>';
          let cardCls = 'border-slate-200 bg-slate-50/70';
          let subText = `${daysLeft} days left`;

          if (daysLeft < 0) {
            badge = '<span class="rounded-lg bg-rose-100 px-2 py-0.5 text-[10px] font-bold text-rose-700">Expired</span>';
            cardCls = 'border-rose-300 bg-rose-50/60';
            subText = `Expired ${Math.abs(daysLeft)} days ago`;
          } else if (daysLeft <= 60) {
            badge = '<span class="rounded-lg bg-amber-100 px-2 py-0.5 text-[10px] font-bold text-amber-800">Renew Soon</span>';
            cardCls = 'border-amber-300 bg-amber-50/60';
            subText = `Due in ${daysLeft} days`;
          }

          return `
            <div class="flex flex-col justify-between rounded-2xl border p-4 ${cardCls}">
              <div class="flex items-start justify-between gap-2">
                <div>
                  <div class="text-sm font-extrabold text-slate-900">${escapeHtml(c.name)}</div>
                  <div class="text-[11px] font-medium text-slate-500">${escapeHtml(c.issuer || '')}</div>
                </div>
                ${badge}
              </div>
              <div class="mt-3 flex items-center justify-between border-t border-slate-200/70 pt-2.5 text-[11px]">
                <span class="font-semibold text-slate-700">Exp: ${escapeHtml(c.expiry)} • ${subText}</span>
                <button data-certdel="${c.id}" type="button" class="font-bold text-slate-400 hover:text-rose-600">×</button>
              </div>
            </div>`;
        }).join('') || '<div class="col-span-2 text-xs text-slate-400">No certifications added yet.</div>';

        list.querySelectorAll('[data-certdel]').forEach(btn => btn.addEventListener('click', () => {
          state.certifications = state.certifications.filter(x => x.id !== btn.dataset.certdel);
          saveState();
          renderCertifications();
        }));
      }

      // Quick Scratchpad Modal
      const modalPad = document.getElementById('modal-pad');
      const inputScratchpad = document.getElementById('input-scratchpad');
      inputScratchpad.value = state.scratchpad || '';
      document.getElementById('btn-open-pad').addEventListener('click', () => {
        modalPad.classList.remove('hidden');
        modalPad.classList.add('flex');
      });
      document.getElementById('btn-close-pad').addEventListener('click', () => {
        modalPad.classList.add('hidden');
        modalPad.classList.remove('flex');
      });
      modalPad.addEventListener('click', (e) => {
        if (e.target === modalPad) { modalPad.classList.add('hidden'); modalPad.classList.remove('flex'); }
      });
      inputScratchpad.addEventListener('input', () => {
        state.scratchpad = inputScratchpad.value;
        saveState();
      });

      // Focus Timer Modal (Dynamic Island)
      const modalTimer = document.getElementById('modal-timer');
      const modalSettings = document.getElementById('modal-settings');
      document.getElementById('btn-open-settings')?.addEventListener('click', () => {
        applyTheme();
        modalSettings.classList.remove('hidden');
        modalSettings.classList.add('flex');
      });
      document.getElementById('btn-close-settings')?.addEventListener('click', () => {
        modalSettings.classList.add('hidden');
        modalSettings.classList.remove('flex');
      });
      modalSettings?.addEventListener('click', (e) => {
        if (e.target === modalSettings) {
          modalSettings.classList.add('hidden');
          modalSettings.classList.remove('flex');
        }
      });

      // ==================== NOTIFICATIONS ====================
      const notifBtn = document.getElementById('btn-enable-notif');
      const notifLabel = document.getElementById('notif-label');
      const notifiedKeys = new Set();

      function updateNotifButton() {
        if (!('Notification' in window)) {
          notifLabel.textContent = 'In-App';
          return;
        }
        if (Notification.permission === 'granted') {
          notifLabel.textContent = 'Alerts On';
          notifBtn.classList.add('border-lime-500', 'bg-lime-50', 'text-lime-800');
        } else if (Notification.permission === 'denied') {
          notifLabel.textContent = 'Blocked';
          notifBtn.classList.remove('border-lime-500', 'bg-lime-50', 'text-lime-800');
        } else {
          notifLabel.textContent = 'Alerts';
        }
      }

      function sendNotification(title, body) {
        showToast(`${title}: ${body}`);
        if ('Notification' in window && Notification.permission === 'granted') {
          try { new Notification(title, { body }); } catch {}
        }
      }

      notifBtn.addEventListener('click', () => {
        if (!('Notification' in window)) {
          showToast('Browser notifications not supported; using in-app alerts');
          return;
        }
        if (Notification.permission === 'granted') {
          sendNotification('LifeOS Alerts Active', 'You will be notified for shifts and scheduled activities.');
          return;
        }
        Notification.requestPermission().then(() => updateNotifButton());
      });

      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          modalQuiz?.classList.add('hidden'); modalQuiz?.classList.remove('flex');
          modalPad?.classList.add('hidden'); modalPad?.classList.remove('flex');
          modalTimer?.classList.add('hidden'); modalTimer?.classList.remove('flex');
          modalSettings?.classList.add('hidden'); modalSettings?.classList.remove('flex');
          document.getElementById('modal-auth')?.classList.add('hidden');
          document.getElementById('modal-auth')?.classList.remove('flex');
          document.getElementById('modal-cmd')?.classList.add('hidden');
          document.getElementById('modal-cmd')?.classList.remove('flex');
        }
      });

      function checkScheduledNotifications() {
        const now = new Date();
        (state.achievements || []).forEach(a => {
          if (a.notified || !a.date) return;
          if (a.date === todayStr) {
            if (a.time) {
              const target = new Date(`${a.date}T${a.time}:00`);
              const diffMin = (target - now) / 60000;
              if (diffMin <= 0 && diffMin >= -15) {
                a.notified = true; saveState();
                sendNotification('Activity Reminder', `${a.title} (${a.time})`);
              }
            } else {
              const key = `ach_${a.id}_${todayStr}`;
              if (!notifiedKeys.has(key)) {
                notifiedKeys.add(key); a.notified = true; saveState();
                sendNotification("Today's Activity", `${a.title} (${a.category})`);
              }
            }
          }
        });
        (state.shifts || []).filter(s => s.type !== 'Off').forEach(s => {
          const { start } = getShiftRange(s);
          const diffMin = (start - now) / 60000;
          const key = `shift_${s.id}_${s.date}`;
          if (diffMin > 0 && diffMin <= 30 && !notifiedKeys.has(key)) {
            notifiedKeys.add(key);
            sendNotification('Upcoming Shift', `${s.type} at ${s.location} starts in ${Math.round(diffMin)} min`);
          }
        });
        (state.certifications || []).forEach(c => {
          if (!c.expiry) return;
          const daysLeft = Math.ceil((new Date(c.expiry + 'T00:00:00') - new Date(todayStr + 'T00:00:00')) / 86400000);
          const key = `cert_${c.id}_${todayStr}`;
          if (daysLeft <= 60 && !notifiedKeys.has(key)) {
            notifiedKeys.add(key);
            sendNotification(
              daysLeft < 0 ? 'Certificate Expired' : 'Renewal Reminder',
              daysLeft < 0 ? `${c.name} expired on ${c.expiry}` : `${c.name} expires in ${daysLeft} days (${c.expiry})`
            );
          }
        });
      }

      function escapeHtml(str) {
        return String(str).replace(/[&<>"']/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m]));
      }

      // ==================== ACCOUNT & SYNC UI ====================
      const modalAuth = document.getElementById('modal-auth');
      const authBtnLabel = document.getElementById('auth-btn-label');
      const authViewLogin = document.getElementById('auth-view-login');
      const authViewAccount = document.getElementById('auth-view-account');
      const authErrorEl = document.getElementById('auth-error');
      const authSubmitBtn = document.getElementById('btn-auth-submit');
      let authMode = 'login';
      let currentUser = null;
      let syncDebounceTimer = null;

      function updateAuthUI() {
        if (!authBtnLabel || !authViewLogin || !authViewAccount) return;
        const banner = document.getElementById('auth-mode-banner');
        if (banner) {
          if (window.__lifeosCloud?.enabled) {
            banner.className = 'rounded-xl bg-lime-50 px-3 py-2 text-[11px] font-semibold text-lime-800';
            banner.textContent = 'Cloud Sync Active — data syncs across all devices.';
          } else {
            banner.className = 'rounded-xl bg-amber-50 px-3 py-2 text-[11px] font-semibold text-amber-800';
            banner.textContent = 'Local Mode Only — no cloud config found, so data stays on this device.';
          }
        }
        if (currentUser) {
          authBtnLabel.textContent = currentUser.email.split('@')[0];
          authViewLogin.classList.add('hidden');
          authViewAccount.classList.remove('hidden');
          document.getElementById('auth-user-email').textContent = currentUser.email;
          document.getElementById('auth-user-id').textContent = `Account ID: ${currentUser.id}`;
        } else {
          authBtnLabel.textContent = 'Sign In';
          authViewLogin.classList.remove('hidden');
          authViewAccount.classList.add('hidden');
        }
      }

      function scheduleCloudSync() {
        if (!currentUser) return;
        clearTimeout(syncDebounceTimer);
        syncDebounceTimer = setTimeout(async () => {
          try {
            localStorage.setItem(`lifeos_cloud_${currentUser.id}`, JSON.stringify(state));
            if (window.__lifeosCloud?.enabled) {
              await window.__lifeosCloud.saveState(currentUser.id, state);
            }
          } catch (err) {
            showToast('Sync warning: image may be too large.');
          }
        }, 250);
      }

      async function saveAccountDataNow() {
        if (!currentUser) return false;
        try {
          const payload = JSON.stringify(state);
          localStorage.setItem(STORAGE_KEY, payload);
          localStorage.setItem(`lifeos_cloud_${currentUser.id}`, payload);
          if (window.__lifeosCloud?.enabled) {
            await window.__lifeosCloud.saveState(currentUser.id, state);
          }
          return true;
        } catch (err) {
          showToast('Storage full! Some data (like large images) could not be saved.');
          return false;
        }
      }

      async function loadAccountData(userId) {
        if (!userId) return false;
        let parsed = null;
        if (window.__lifeosCloud?.enabled) {
          try {
            parsed = await window.__lifeosCloud.loadState(userId);
          } catch {}
        }
        if (!parsed) {
          const saved = localStorage.getItem(`lifeos_cloud_${userId}`);
          if (saved) {
            try { parsed = JSON.parse(saved); } catch {}
          }
        }
        if (!parsed) return false;
        try {
          state = {
            ...structuredClone(defaultState),
            ...parsed,
            profile: { ...defaultState.profile, ...(parsed.profile || {}) },
            theme: { ...defaultState.theme, ...(parsed.theme || {}) }
          };
          try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch {}
          applyProfileBranding();
          applyTheme();
          if (typeof inputScratchpad !== 'undefined' && inputScratchpad) {
            inputScratchpad.value = state.scratchpad || '';
          }
          switchTab(currentTab);
          return true;
        } catch {
          return false;
        }
      }

      document.getElementById('btn-open-auth')?.addEventListener('click', () => {
        if (!modalAuth) return;
        authErrorEl?.classList.add('hidden');
        updateAuthUI();
        modalAuth.classList.remove('hidden');
        modalAuth.classList.add('flex');
      });
      document.getElementById('btn-auth-tab-login')?.addEventListener('click', () => {
        authMode = 'login';
        document.getElementById('btn-auth-tab-login').className = 'flex-1 rounded-lg bg-slate-900 py-1.5 text-xs font-bold text-lime-400';
        document.getElementById('btn-auth-tab-signup').className = 'flex-1 rounded-lg py-1.5 text-xs font-semibold text-slate-600';
        if (authSubmitBtn) authSubmitBtn.textContent = 'Sign In & Sync';
        authErrorEl?.classList.add('hidden');
      });
      document.getElementById('btn-auth-tab-signup')?.addEventListener('click', () => {
        authMode = 'signup';
        document.getElementById('btn-auth-tab-signup').className = 'flex-1 rounded-lg bg-slate-900 py-1.5 text-xs font-bold text-lime-400';
        document.getElementById('btn-auth-tab-login').className = 'flex-1 rounded-lg py-1.5 text-xs font-semibold text-slate-600';
        if (authSubmitBtn) authSubmitBtn.textContent = 'Create Account & Sync';
        authErrorEl?.classList.add('hidden');
      });
      document.getElementById('btn-close-auth')?.addEventListener('click', () => {
        modalAuth?.classList.add('hidden');
        modalAuth?.classList.remove('flex');
      });
      modalAuth?.addEventListener('click', (e) => {
        if (e.target === modalAuth) {
          modalAuth.classList.add('hidden');
          modalAuth.classList.remove('flex');
        }
      });

      document.getElementById('form-auth')?.addEventListener('submit', async (e) => {
        e.preventDefault();
        const email = document.getElementById('input-auth-email').value.trim().toLowerCase();
        const password = document.getElementById('input-auth-password').value.trim();
        authErrorEl.classList.add('hidden');

        if (!email || !password) {
          authErrorEl.textContent = 'Please enter both email and password.';
          authErrorEl.classList.remove('hidden');
          return;
        }

        // Real Cloud Sync path when Firebase is available
        if (window.__lifeosCloud?.enabled) {
          try {
            if (authMode === 'signup') {
              currentUser = await window.__lifeosCloud.signUp(email, password);
              await saveAccountDataNow();
              showToast('Cloud account created & synced');
            } else {
              currentUser = await window.__lifeosCloud.signIn(email, password);
              await loadAccountData(currentUser.id);
              showToast('Signed in & synced from cloud');
            }
            e.target.reset();
            updateAuthUI();
          } catch (err) {
            authErrorEl.textContent = err?.message || 'Authentication failed. Check email/password.';
            authErrorEl.classList.remove('hidden');
          }
          return;
        }

        // Local fallback when running offline without cloud config
        let accounts = {};
        try {
          accounts = JSON.parse(localStorage.getItem('lifeos_accounts_v1') || '{}') || {};
        } catch {
          accounts = {};
        }

        if (authMode === 'signup') {
          if (accounts[email]) {
            authErrorEl.textContent = 'This email is already registered. Please switch to Sign In.';
            authErrorEl.classList.remove('hidden');
            return;
          }
          const id = 'u_' + btoa(unescape(encodeURIComponent(email))).replace(/[^a-zA-Z0-9]/g, '').slice(0, 12);
          accounts[email] = { id, email, pass: password };
          localStorage.setItem('lifeos_accounts_v1', JSON.stringify(accounts));
          currentUser = { id, email };
          localStorage.setItem('lifeos_active_user', JSON.stringify(currentUser));
          try { localStorage.setItem(`lifeos_cloud_${id}`, JSON.stringify(state)); } catch {}
          showToast('Account created & signed in');
        } else {
          const acc = accounts[email];
          if (!acc) {
            authErrorEl.textContent = 'No account found with this email. Please Create Account first.';
            authErrorEl.classList.remove('hidden');
            return;
          }
          if (String(acc.pass || '').trim() !== password) {
            authErrorEl.textContent = 'Incorrect password for this email.';
            authErrorEl.classList.remove('hidden');
            return;
          }
          currentUser = { id: acc.id, email: acc.email };
          localStorage.setItem('lifeos_active_user', JSON.stringify(currentUser));
          await loadAccountData(acc.id);
          showToast('Signed in successfully');
        }
        e.target.reset();
        updateAuthUI();
      });

      document.getElementById('btn-auth-sync-now')?.addEventListener('click', async () => {
        if (!currentUser) return;
        const pushed = await saveAccountDataNow();
        await loadAccountData(currentUser.id);
        if (pushed) showToast('All data synced & refreshed (100%)');
      });

      document.getElementById('btn-auth-logout')?.addEventListener('click', async () => {
        if (window.__lifeosCloud?.enabled) {
          try { await window.__lifeosCloud.logOut(); } catch {}
        }
        currentUser = null;
        localStorage.removeItem('lifeos_active_user');
        updateAuthUI();
        showToast('Signed out');
      });

      window.addEventListener('lifeos-cloud-ready', () => {
        window.__lifeosCloud?.onUser(async (u) => {
          if (u) {
            currentUser = u;
            updateAuthUI();
            await loadAccountData(u.id);
          }
        });
      });

      try {
        const activeRaw = localStorage.getItem('lifeos_active_user');
        if (activeRaw) {
          currentUser = JSON.parse(activeRaw);
          if (currentUser?.id) loadAccountData(currentUser.id);
        }
      } catch {}
      updateAuthUI();

      updateNotifButton();
      applyProfileBranding();
      applyTheme();
      setInterval(updateShiftCountdown, 1000);
      setInterval(checkScheduledNotifications, 30000);
      switchTab('home');
    })();
  </script>
</body>
</html>
