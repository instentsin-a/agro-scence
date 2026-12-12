# agro-scence
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, viewport-fit=cover" />
  <meta name="theme-color" content="#14532d" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>AgriSense IDTL — Smart Agriculture Prototype (Android &amp; Browser)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            agri: {
              50: '#f0fdf4',
              100: '#dcfce7',
              200: '#bbf7d0',
              600: '#16a34a',
              700: '#15803d',
              800: '#166534',
              900: '#14532d',
            }
          }
        }
      }
    };
  </script>
  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }
    html,
    body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans", "Noto Sans Kannada", "Noto Sans Devanagari", "Noto Sans Tamil", sans-serif;
      background-color: #f4f7f5;
      color: #111827;
      padding-bottom: env(safe-area-inset-bottom, 16px);
      overflow-x: clip;
    }
    main,
    section,
    .tab-panel {
      max-width: 100%;
      overflow-x: clip;
    }
    .tab-btn {
      min-height: 44px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      white-space: nowrap;
      flex-shrink: 0;
      transition: background-color 0.15s ease, color 0.15s ease, box-shadow 0.15s ease;
    }
    .tab-btn.active {
      background-color: #15803d;
      color: #ffffff;
      box-shadow: 0 2px 8px rgba(21, 128, 61, 0.28);
    }
    .nav-scroll {
      max-width: 100%;
      overflow-x: auto;
      overflow-y: hidden;
      -webkit-overflow-scrolling: touch;
      overscroll-behavior-x: contain;
    }
    .nav-scroll::-webkit-scrollbar {
      height: 4px;
    }
    .nav-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    select,
    input,
    button,
    textarea {
      font-size: 16px; /* Prevents automatic zoom on Android/mobile browsers */
      max-width: 100%;
    }
    @media (min-width: 768px) {
      select,
      input,
      button,
      textarea {
        font-size: 14px;
      }
    }
    .chat-scroll {
      overflow-x: hidden;
      overflow-y: auto;
      overscroll-behavior: contain;
    }
    .chat-scroll::-webkit-scrollbar {
      width: 6px;
    }
    .chat-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Header -->
  <header class="bg-gradient-to-r from-agri-900 via-agri-800 to-agri-700 text-white shadow-md sticky top-0 z-30 w-full">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-2.5 min-w-0">
      <div class="flex items-center gap-2.5 min-w-0 flex-1">
        <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-white/15 border border-white/25 flex items-center justify-center text-xl sm:text-2xl shrink-0">
          🌾
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2 flex-wrap">
            <h1 id="app-title" class="text-base sm:text-xl font-bold tracking-tight truncate">AgriSense IDTL</h1>
            <span class="text-[10px] sm:text-xs font-semibold px-2 py-0.5 rounded-full bg-amber-300 text-slate-900 shrink-0">
              IDTL Prototype • Mobile &amp; Web
            </span>
          </div>
          <p id="app-subtitle" class="text-[11px] sm:text-xs text-agri-100 truncate">
            AI Crop Care • All-India APMC Mandi • Live Weather • Assistant
          </p>
        </div>
      </div>

      <!-- Language Selector -->
      <div class="flex items-center gap-2 bg-white/10 border border-white/20 rounded-xl px-2.5 py-1.5 shrink-0">
        <span class="text-sm" aria-hidden="true">🌐</span>
        <label for="lang-select" class="sr-only">Language</label>
        <select id="lang-select" onchange="changeLanguage(this.value)" class="bg-transparent text-white text-xs sm:text-sm font-medium focus:outline-none cursor-pointer pr-1">
          <option value="en" class="text-slate-900">English</option>
          <option value="hi" class="text-slate-900">हिन्दी (Hindi)</option>
          <option value="kn" class="text-slate-900">ಕನ್ನಡ (Kannada)</option>
          <option value="ta" class="text-slate-900">தமிழ் (Tamil)</option>
        </select>
      </div>
    </div>

    <!-- Navigation Tabs (Swipeable on Android / Mobile, Full Bar on Desktop) -->
    <nav class="bg-white/95 backdrop-blur border-t border-agri-900/10 text-slate-700 w-full" aria-label="Primary features">
      <div class="max-w-7xl mx-auto px-2 sm:px-6 py-2 flex items-center gap-1.5 sm:gap-2 nav-scroll">
        <button type="button" data-tab="disease" class="tab-btn active px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold">
          🔬 <span data-i18n="tab_disease">AI Disease Check</span>
        </button>
        <button type="button" data-tab="mandi" class="tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold hover:bg-agri-50">
          🏪 <span data-i18n="tab_mandi">APMC Mandi Prices</span>
        </button>
        <button type="button" data-tab="weather" class="tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold hover:bg-agri-50">
          🌦️ <span data-i18n="tab_weather">Live Weather</span>
        </button>
        <button type="button" data-tab="assistant" class="tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold hover:bg-agri-50">
          🤖 <span data-i18n="tab_assistant">AI Assistant</span>
        </button>
        <button type="button" data-tab="crops" class="tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold hover:bg-agri-50">
          🌱 <span data-i18n="tab_crops">Crop Guide</span>
        </button>
        <button type="button" data-tab="recommend" class="tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold hover:bg-agri-50">
          🧭 <span data-i18n="tab_recommend">Crop Advisor</span>
        </button>
      </div>
    </nav>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 py-4 sm:py-6 space-y-6 min-w-0">

    <!-- 1. AI CROP DISEASE DETECTION -->
    <section id="panel-disease" class="tab-panel space-y-4">
      <!-- Prominent Expert Confirmation Warning Banner -->
      <div role="alert" class="bg-red-50 border-2 border-red-400 rounded-2xl p-3.5 sm:p-4 shadow-sm flex items-start gap-3 min-w-0">
        <span class="text-2xl shrink-0 leading-none mt-0.5">⚠️</span>
        <div class="space-y-1 min-w-0">
          <h2 id="disease-warning-title" class="text-sm sm:text-base font-extrabold text-red-900">
            Important Warning: Do Not Trust This Prototype Completely!
          </h2>
          <p id="disease-warning-text" class="text-xs sm:text-sm text-red-800 leading-relaxed font-medium">
            This IDTL prototype uses experimental visual pixel analysis and may make mistakes or miss actual field diseases. Never rely on this tool alone before spraying chemicals or making crop decisions — please consult a certified agricultural officer, agronomist, or your nearest Krishi Vigyan Kendra (KVK) for expert confirmation.
          </p>
        </div>
      </div>

      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-6 min-w-0">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 pb-4 border-b border-slate-100">
          <div class="min-w-0">
            <h2 id="disease-heading" class="text-lg sm:text-xl font-bold text-slate-900">AI Crop Disease Detection</h2>
            <p id="disease-desc" class="text-xs sm:text-sm text-slate-600 mt-0.5">
              Capture or upload a crop leaf photo on Android or desktop, or test with sample leaf patterns.
            </p>
          </div>
          <span class="inline-flex items-center gap-1.5 text-xs font-semibold bg-agri-50 text-agri-800 border border-agri-200 px-3 py-1 rounded-full self-start sm:self-auto shrink-0">
            📱 Camera &amp; Gallery Supported
          </span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-5 sm:gap-6 mt-5 min-w-0">
          <!-- Left: Upload / Camera & Canvas Preview -->
          <div class="space-y-4 min-w-0">
            <label for="leaf-input" class="block cursor-pointer border-2 border-dashed border-agri-300 hover:border-agri-600 active:bg-agri-100/60 bg-agri-50/50 rounded-2xl p-5 text-center transition">
              <div class="text-3xl mb-1.5">📷🍃</div>
              <p id="upload-label" class="text-sm font-semibold text-agri-900">Tap to take photo or choose leaf image</p>
              <p id="upload-hint" class="text-xs text-slate-500 mt-1">Supports Android camera, gallery, PNG, JPG, WEBP</p>
              <input id="leaf-input" type="file" accept="image/*" capture="environment" class="hidden" onchange="handleImageUpload(event)" />
            </label>

            <div>
              <p id="sample-label" class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-2">
                Or test with sample leaf patterns:
              </p>
              <div class="grid grid-cols-2 gap-2">
                <button type="button" onclick="loadSampleLeaf('healthy')" class="min-h-[44px] px-3 py-2 rounded-xl bg-emerald-50 hover:bg-emerald-100 active:bg-emerald-200 text-emerald-900 border border-emerald-200 text-xs sm:text-sm font-semibold text-left">
                  ✅ Healthy Leaf
                </button>
                <button type="button" onclick="loadSampleLeaf('blight')" class="min-h-[44px] px-3 py-2 rounded-xl bg-amber-50 hover:bg-amber-100 active:bg-amber-200 text-amber-900 border border-amber-200 text-xs sm:text-sm font-semibold text-left">
                  🟤 Early Blight
                </button>
                <button type="button" onclick="loadSampleLeaf('rust')" class="min-h-[44px] px-3 py-2 rounded-xl bg-orange-50 hover:bg-orange-100 active:bg-orange-200 text-orange-900 border border-orange-200 text-xs sm:text-sm font-semibold text-left">
                  🟠 Leaf Rust
                </button>
                <button type="button" onclick="loadSampleLeaf('mildew')" class="min-h-[44px] px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 active:bg-slate-300 text-slate-800 border border-slate-300 text-xs sm:text-sm font-semibold text-left">
                  ⚪ Powdery Mildew
                </button>
              </div>
            </div>

            <div class="bg-slate-900 rounded-2xl p-3 flex items-center justify-center min-h-[220px] sm:min-h-[250px] overflow-hidden">
              <canvas id="leaf-canvas" width="320" height="220" class="max-w-full h-auto rounded-xl"></canvas>
            </div>

            <button type="button" id="analyze-btn" onclick="analyzeLeaf()" class="w-full min-h-[46px] py-3 px-4 rounded-xl bg-agri-700 hover:bg-agri-800 active:bg-agri-900 text-white font-semibold shadow-sm transition">
              🔍 Run Prototype Leaf Scan
            </button>
          </div>

          <!-- Right: Diagnostic Result -->
          <div id="disease-result" class="bg-slate-50 border border-slate-200 rounded-2xl p-4 sm:p-5 flex flex-col justify-between space-y-4 min-w-0">
            <div class="space-y-3">
              <div class="flex items-center justify-between gap-2 flex-wrap">
                <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Prototype Diagnostic Output</span>
                <span id="disease-badge" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-slate-200 text-slate-700">Ready</span>
              </div>
              <h3 id="disease-name" class="text-lg sm:text-xl font-bold text-slate-900 break-words">No leaf scanned yet</h3>
              <p id="disease-confidence" class="text-xs sm:text-sm text-slate-600">Select a sample leaf or upload a leaf image to start.</p>

              <div class="pt-2 space-y-2.5">
                <div>
                  <h4 id="symptoms-title" class="text-xs font-bold uppercase text-slate-500">Observed Visual Indicators</h4>
                  <p id="disease-symptoms" class="text-xs sm:text-sm text-slate-700 mt-0.5">—</p>
                </div>
                <div>
                  <h4 id="treatment-title" class="text-xs font-bold uppercase text-slate-500">General Advisory Notes</h4>
                  <p id="disease-treatment" class="text-xs sm:text-sm text-slate-700 mt-0.5">—</p>
                </div>
              </div>
            </div>

            <!-- Inline reminder inside card as well -->
            <div class="bg-amber-50 border border-amber-300 rounded-xl p-3 text-xs text-amber-950 leading-relaxed">
              <strong id="inline-expert-label">👨‍🌾 Expert Confirmation Required:</strong>
              <span id="inline-expert-msg">
                Do not trust this prototype completely. Please verify symptoms with a qualified agriculture expert or KVK specialist before taking action.
              </span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. ALL-INDIA APMC MANDI PRICES -->
    <section id="panel-mandi" class="tab-panel hidden space-y-5">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-6 space-y-5 min-w-0">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3 border-b border-slate-100 pb-4">
          <div class="min-w-0">
            <h2 id="mandi-heading" class="text-lg sm:text-xl font-bold text-slate-900">All-India APMC Mandi Prices</h2>
            <p id="mandi-desc" class="text-xs sm:text-sm text-slate-600 mt-0.5">
              Select any Indian State / UT, District, and APMC Market Yard to view modal, min, and max rates (₹/Quintal).
            </p>
          </div>
          <div class="flex items-center gap-2 flex-wrap">
            <span id="mandi-coverage-badge" class="text-xs font-semibold bg-agri-50 text-agri-800 border border-agri-200 px-2.5 py-1 rounded-full">
              28 States &amp; 8 UTs Covered
            </span>
            <button type="button" onclick="refreshMandiPrices()" class="min-h-[40px] px-3.5 py-2 rounded-xl bg-agri-700 hover:bg-agri-800 active:bg-agri-900 text-white text-xs sm:text-sm font-semibold">
              🔄 Refresh Rates
            </button>
          </div>
        </div>

        <!-- Cascading State -> District -> APMC Yard + Crop Search -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 min-w-0">
          <div class="min-w-0">
            <label for="mandi-state" class="block text-xs font-bold uppercase text-slate-600 mb-1">1. State / Union Territory</label>
            <select id="mandi-state" onchange="onStateChange()" class="w-full min-h-[44px] rounded-xl border border-slate-300 bg-white px-3 py-2 text-slate-900 focus:border-agri-600 focus:outline-none"></select>
          </div>
          <div class="min-w-0">
            <label for="mandi-district" class="block text-xs font-bold uppercase text-slate-600 mb-1">2. District</label>
            <select id="mandi-district" onchange="onDistrictChange()" class="w-full min-h-[44px] rounded-xl border border-slate-300 bg-white px-3 py-2 text-slate-900 focus:border-agri-600 focus:outline-none"></select>
          </div>
          <div class="min-w-0">
            <label for="mandi-apmc" class="block text-xs font-bold uppercase text-slate-600 mb-1">3. APMC / Market Yard</label>
            <select id="mandi-apmc" onchange="renderMandiTable()" class="w-full min-h-[44px] rounded-xl border border-slate-300 bg-white px-3 py-2 text-slate-900 focus:border-agri-600 focus:outline-none"></select>
          </div>
          <div class="min-w-0">
            <label for="mandi-search" class="block text-xs font-bold uppercase text-slate-600 mb-1">4. Search Crop / Commodity</label>
            <input id="mandi-search" type="text" oninput="renderMandiTable()" placeholder="e.g. Cotton, Onion, Paddy, Chilli..." class="w-full min-h-[44px] rounded-xl border border-slate-300 bg-white px-3 py-2 text-slate-900 focus:border-agri-600 focus:outline-none" />
          </div>
        </div>

        <!-- Active Selection Summary -->
        <div id="mandi-selection-banner" class="bg-agri-50 border border-agri-200 rounded-xl px-3.5 py-2.5 text-xs sm:text-sm text-agri-950 font-medium flex flex-wrap items-center justify-between gap-2">
          <span id="mandi-path-text" class="break-words">Showing APMC rates</span>
          <span id="mandi-yard-count" class="text-xs font-semibold text-agri-800"></span>
        </div>

        <!-- Desktop Table View -->
        <div class="hidden md:block overflow-x-auto rounded-xl border border-slate-200">
          <table class="w-full text-left border-collapse">
            <thead class="bg-slate-100 text-slate-700 text-xs uppercase">
              <tr>
                <th class="py-3 px-4">Crop / Commodity</th>
                <th class="py-3 px-4">APMC Yard</th>
                <th class="py-3 px-4">Min (₹/q)</th>
                <th class="py-3 px-4">Max (₹/q)</th>
                <th class="py-3 px-4">Modal Rate (₹/q)</th>
                <th class="py-3 px-4">Trend</th>
              </tr>
            </thead>
            <tbody id="mandi-tbody" class="divide-y divide-slate-100 text-sm"></tbody>
          </table>
        </div>

        <!-- Android / Mobile Card View -->
        <div id="mandi-cards" class="grid grid-cols-1 gap-3 md:hidden"></div>

        <p class="text-[11px] sm:text-xs text-slate-500">
          * Prototype APMC simulation dataset covering all 28 States &amp; 8 Union Territories, districts, and APMC yards for IDTL demonstration. Connect to an official Agmarknet/eNAM API for live daily auction feeds.
        </p>
      </div>
    </section>

    <!-- 3. LIVE WEATHER INFORMATION -->
    <section id="panel-weather" class="tab-panel hidden space-y-5">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-6 space-y-5 min-w-0">
        <div>
          <h2 id="weather-heading" class="text-lg sm:text-xl font-bold text-slate-900">Live Weather Information</h2>
          <p id="weather-desc" class="text-xs sm:text-sm text-slate-600 mt-0.5">
            Enter any city, town, taluk, or village in India to fetch real-time weather and farm advisories.
          </p>
        </div>

        <form onsubmit="fetchWeather(event)" class="flex flex-col sm:flex-row gap-3">
          <input id="weather-location-input" type="text" value="Hubballi" placeholder="Enter location (e.g. Hubballi, Bengaluru, Pune, Ludhiana)..." class="flex-1 min-h-[44px] rounded-xl border border-slate-300 px-4 py-2 text-slate-900 focus:border-agri-600 focus:outline-none" required />
          <button type="submit" class="min-h-[44px] px-5 py-2.5 rounded-xl bg-agri-700 hover:bg-agri-800 active:bg-agri-900 text-white font-semibold shrink-0">
            🌦️ Get Live Weather
          </button>
        </form>

        <div class="flex items-center gap-2 flex-wrap text-xs">
          <span class="text-slate-500 font-medium">Quick locations:</span>
          <button type="button" onclick="quickWeather('Hubballi')" class="min-h-[34px] px-3 py-1 rounded-full bg-slate-100 hover:bg-agri-100 text-slate-700 font-medium">Hubballi</button>
          <button type="button" onclick="quickWeather('Bengaluru')" class="min-h-[34px] px-3 py-1 rounded-full bg-slate-100 hover:bg-agri-100 text-slate-700 font-medium">Bengaluru</button>
          <button type="button" oncl