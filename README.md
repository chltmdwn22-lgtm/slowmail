[index.html](https://github.com/user-attachments/files/36707493/index.html)
<!DOCTYPE html>
<html lang="ko" data-theme="ivory">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>느린메일 — 미래로 보내는 편지</title>

  <!-- Open Graph / 카카오톡 공유 미리보기 메타 태그 -->
  <meta property="og:title" content="느린메일 — 지금 이 순간의 온도를 담아 보내세요." />
  <meta property="og:description" content="오늘 적은 이야기는 그날까지 안전하게 보관되어, 선택한 날짜에 도착해요." />
  <meta property="og:type" content="website" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Noto Sans KR (UI) & Gowun Batang (Title/Body) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Gowun+Batang:wght@400;700&family=Noto+Sans+KR:wght@300;400;500;600&display=swap" rel="stylesheet" />

  <style>
    /* =========================================
       Theme Design Tokens (Ivory / White / Dark)
       ========================================= */
    :root,
    html[data-theme="ivory"] {
      --bg-page: #F8F6F1;
      --bg-paper: #FDFBF7;
      --bg-subtle: #F1EDE4;
      --text-main: #2A2622;
      --text-muted: #6F685F;
      --text-faint: #9B9388;
      --border-line: #E2DDD3;
      --border-strong: #C9C1B3;
      --btn-bg: #2A2622;
      --btn-text: #FDFBF7;
      --btn-hover: #3F3933;
      --chip-active-bg: #2A2622;
      --chip-active-text: #FDFBF7;
      --badge-bg: #ECE7DC;
      --badge-text: #4F4840;
    }

    html[data-theme="white"] {
      --bg-page: #FFFFFF;
      --bg-paper: #FFFFFF;
      --bg-subtle: #F5F5F5;
      --text-main: #1F1F1F;
      --text-muted: #666666;
      --text-faint: #999999;
      --border-line: #E5E5E5;
      --border-strong: #CCCCCC;
      --btn-bg: #1F1F1F;
      --btn-text: #FFFFFF;
      --btn-hover: #3A3A3A;
      --chip-active-bg: #1F1F1F;
      --chip-active-text: #FFFFFF;
      --badge-bg: #F0F0F0;
      --badge-text: #444444;
    }

    html[data-theme="dark"] {
      --bg-page: #1E1E1E;
      --bg-paper: #242424;
      --bg-subtle: #2C2C2C;
      --text-main: #EAEAEA;
      --text-muted: #A6A6A6;
      --text-faint: #737373;
      --border-line: #343434;
      --border-strong: #4A4A4A;
      --btn-bg: #EAEAEA;
      --btn-text: #1E1E1E;
      --btn-hover: #FFFFFF;
      --chip-active-bg: #EAEAEA;
      --chip-active-text: #1E1E1E;
      --badge-bg: #303030;
      --badge-text: #CCCCCC;
    }

    /* =========================================
       Base Typography & Flat Analog Styling
       ========================================= */
    * {
      box-sizing: border-box;
    }

    body {
      background-color: var(--bg-page);
      color: var(--text-main);
      font-family: 'Noto Sans KR', -apple-system, BlinkMacSystemFont, sans-serif;
      transition: background-color 0.25s ease, color 0.25s ease;
      -webkit-font-smoothing: antialiased;
      margin: 0;
    }

    .font-serif-kr {
      font-family: 'Gowun Batang', Georgia, serif;
    }

    .t-bg-paper { background-color: var(--bg-paper); }
    .t-bg-subtle { background-color: var(--bg-subtle); }
    .t-text-main { color: var(--text-main); }
    .t-text-muted { color: var(--text-muted); }
    .t-text-faint { color: var(--text-faint); }
    .t-border { border-color: var(--border-line); }
    .t-border-strong { border-color: var(--border-strong); }

    .t-btn-primary {
      background-color: var(--btn-bg);
      color: var(--btn-text);
      transition: background-color 0.2s ease, opacity 0.2s ease;
    }
    .t-btn-primary:hover {
      background-color: var(--btn-hover);
    }

    /* Minimal Hairline Inputs (No shadows, no rounded boxes) */
    .composer-input {
      width: 100%;
      background: transparent;
      border: none;
      outline: none;
      color: var(--text-main);
      font-size: 14px;
      line-height: 1.5;
    }

    .composer-textarea {
      width: 100%;
      min-height: 300px;
      background: transparent;
      border: none;
      outline: none;
      resize: vertical;
      color: var(--text-main);
      font-family: 'Gowun Batang', Georgia, serif;
      font-size: 16px;
      line-height: 1.95;
    }

    /* Date input native icon alignment for dark theme */
    html[data-theme="dark"] input[type="date"] {
      color-scheme: dark;
    }

    /* Quick Date Chips */
    .date-chip {
      border: 1px solid var(--border-line);
      color: var(--text-muted);
      background-color: transparent;
      transition: all 0.18s ease;
      cursor: pointer;
    }
    .date-chip:hover {
      border-color: var(--border-strong);
      color: var(--text-main);
    }
    .date-chip.active {
      background-color: var(--chip-active-bg);
      color: var(--chip-active-text);
      border-color: var(--chip-active-bg);
    }

    /* Theme Swatches */
    .theme-swatch {
      width: 16px;
      height: 16px;
      border-radius: 9999px;
      border: 1px solid var(--border-strong);
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }
    .theme-swatch:hover {
      transform: scale(1.1);
    }
    .theme-swatch.active {
      box-shadow: 0 0 0 2px var(--bg-paper), 0 0 0 3px var(--text-main);
    }

    /* Subtle View Transition */
    .fade-in {
      animation: fadeIn 0.3s ease forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* =========================================
       Letter Folding & Sending Envelope Animation
       ========================================= */
    .send-overlay {
      background-color: var(--bg-page);
      transition: opacity 0.25s ease;
    }
    .envelope-stage {
      perspective: 900px;
    }
    .envelope-box {
      position: relative;
      width: 220px;
      height: 140px;
      transform-origin: center center;
    }
    .envelope-letter {
      position: absolute;
      left: 14px;
      right: 14px;
      top: -36px;
      height: 98px;
      background-color: var(--bg-paper);
      border: 1px solid var(--border-strong);
      border-bottom: none;
      padding: 14px 16px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      z-index: 1;
      animation: letterSlideIn 0.55s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
    .envelope-body {
      position: absolute;
      inset: 0;
      background-color: var(--bg-subtle);
      border: 1px solid var(--border-strong);
      z-index: 2;
      overflow: hidden;
    }
    .envelope-body::before,
    .envelope-body::after {
      content: '';
      position: absolute;
      bottom: 0;
      width: 0;
      height: 0;
      border-style: solid;
    }
    .envelope-body::before {
      left: 0;
      border-width: 72px 0 0 112px;
      border-color: transparent transparent transparent var(--bg-paper);
      opacity: 0.55;
    }
    .envelope-body::after {
      right: 0;
      border-width: 0 0 72px 112px;
      border-color: transparent transparent var(--bg-paper) transparent;
      opacity: 0.72;
    }
    .envelope-flap {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 0;
      border-left: 110px solid transparent;
      border-right: 110px solid transparent;
      border-top: 76px solid var(--bg-paper);
      transform-origin: top center;
      transform: rotateX(180deg);
      z-index: 3;
      filter: drop-shadow(0 1px 0 var(--border-strong));
      animation: flapClose 0.42s 0.48s cubic-bezier(0.4, 0, 0.2, 1) forwards;
    }
    .envelope-box.is-sending {
      animation: envelopeFlyUp 0.62s 0.85s cubic-bezier(0.45, 0, 0.2, 1) forwards;
    }

    @keyframes letterSlideIn {
      0% { transform: translateY(-28px); opacity: 0.9; }
      100% { transform: translateY(42px); opacity: 1; }
    }
    @keyframes flapClose {
      0% { transform: rotateX(180deg); z-index: 1; }
      100% { transform: rotateX(0deg); z-index: 4; }
    }
    @keyframes envelopeFlyUp {
      0% { transform: translateY(0) scale(1); opacity: 1; }
      100% { transform: translateY(-130px) scale(0.86); opacity: 0; }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- ================= HEADER ================= -->
  <header class="w-full border-b t-border">
    <div class="max-w-3xl mx-auto px-5 sm:px-6 h-14 flex items-center justify-between">
      <button type="button" onclick="switchView('write')" class="font-serif-kr text-lg font-bold tracking-tight t-text-main hover:opacity-75 transition-opacity">
        느린메일
      </button>
      <nav class="flex items-center gap-5 text-[13px]">
        <button type="button" id="tab-write" onclick="switchView('write')" class="py-1 border-b t-border-strong t-text-main font-medium transition-colors">
          편지 쓰기
        </button>
        <button type="button" id="tab-list" onclick="switchView('list')" class="py-1 border-b border-transparent t-text-muted hover:opacity-80 transition-colors flex items-center gap-1">
          <span>보낸 편지함</span>
          <span id="letter-count" class="text-[11px] t-text-faint">(0)</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- ================= MAIN CONTENT ================= -->
  <main class="flex-1 w-full max-w-3xl mx-auto px-5 sm:px-6 py-10 sm:py-14">

    <!-- ================= VIEW 1: WRITE LETTER ================= -->
    <section id="view-write" class="fade-in">
      <!-- Centered Slogan -->
      <div class="text-center mb-10 sm:mb-12">
        <h1 class="font-serif-kr text-2xl sm:text-[30px] font-bold tracking-tight t-text-main leading-snug">
          지금 이 순간의 온도를 담아 보내세요.
        </h1>
        <p class="mt-3 text-[13.5px] sm:text-sm t-text-muted leading-relaxed">
          오늘 적은 이야기는 그날까지 안전하게 보관되어, 선택한 날짜에 도착해요.
        </p>
      </div>

      <!-- Minimal Email Composer Sheet (No shadows, no rounded corners, 1px hairline borders) -->
      <form id="letter-form" novalidate class="t-bg-paper border t-border" onsubmit="handleSendLetter(event)">

        <!-- Row 1: Recipient Email -->
        <div class="flex flex-col sm:flex-row sm:items-center px-5 sm:px-6 py-3 border-b t-border gap-1 sm:gap-0">
          <label for="recipient-email" class="w-28 shrink-0 text-[13px] t-text-muted select-none">
            받는 사람
          </label>
          <input
            type="email"
            id="recipient-email"
            autocomplete="email"
            class="composer-input py-0.5"
            oninput="saveDraft()"
          />
        </div>

        <!-- Row 2: Sender Name (Optional) -->
        <div class="flex flex-col sm:flex-row sm:items-center px-5 sm:px-6 py-3 border-b t-border gap-1 sm:gap-0">
          <label for="sender-name" class="w-28 shrink-0 text-[13px] t-text-muted select-none">
            보내는 사람 <span class="text-[11px] t-text-faint">(선택)</span>
          </label>
          <input
            type="text"
            id="sender-name"
            maxlength="40"
            class="composer-input py-0.5"
            oninput="saveDraft()"
          />
        </div>

        <!-- Row 3: Delivery Date -->
        <div class="flex flex-col sm:flex-row sm:items-center px-5 sm:px-6 py-3 border-b t-border gap-2 sm:gap-0">
          <label for="delivery-date" class="w-28 shrink-0 text-[13px] t-text-muted select-none">
            도착 날짜
          </label>
          <div class="flex-1 flex flex-wrap items-center gap-2">
            <button type="button" data-months="6" onclick="selectQuickDate(6)" class="date-chip px-2.5 py-1 text-xs">
              6개월 뒤
            </button>
            <button type="button" data-months="12" onclick="selectQuickDate(12)" class="date-chip active px-2.5 py-1 text-xs">
              1년 뒤
            </button>
            <button type="button" data-months="36" onclick="selectQuickDate(36)" class="date-chip px-2.5 py-1 text-xs">
              3년 뒤
            </button>
            <input
              type="date"
              id="delivery-date"
              class="ml-0 sm:ml-auto bg-transparent border border-[var(--border-line)] px-2.5 py-1 text-xs t-text-main outline-none focus:border-[var(--border-strong)]"
              onchange="onManualDateChange()"
            />
          </div>
        </div>

        <!-- Row 4: Title -->
        <div class="flex flex-col sm:flex-row sm:items-center px-5 sm:px-6 py-3 border-b t-border gap-1 sm:gap-0">
          <label for="letter-title" class="w-28 shrink-0 text-[13px] t-text-muted select-none">
            제목
          </label>
          <input
            type="text"
            id="letter-title"
            maxlength="100"
            class="composer-input font-serif-kr text-[15px] py-0.5"
            oninput="saveDraft()"
          />
        </div>

        <!-- Body Area Header (Theme Swatches tucked top-right) -->
        <div class="flex items-center justify-between px-5 sm:px-6 pt-3.5 pb-1">
          <span class="text-[11px] t-text-faint select-none" id="writing-date-label"></span>
          <div class="flex items-center gap-2" role="group" aria-label="편지지 테마 선택">
            <button
              type="button"
              onclick="setTheme('ivory')"
              data-theme-btn="ivory"
              title="아이보리"
              aria-label="아이보리 테마"
              class="theme-swatch active"
              style="background-color: #F8F6F1;"
            ></button>
            <button
              type="button"
              onclick="setTheme('white')"
              data-theme-btn="white"
              title="화이트"
              aria-label="화이트 테마"
              class="theme-swatch"
              style="background-color: #FFFFFF;"
            ></button>
            <button
              type="button"
              onclick="setTheme('dark')"
              data-theme-btn="dark"
              title="다크"
              aria-label="다크 테마"
              class="theme-swatch"
              style="background-color: #1E1E1E;"
            ></button>
          </div>
        </div>

        <!-- Borderless Textarea (NO placeholder) -->
        <div class="px-5 sm:px-6 pb-5 pt-2">
          <textarea
            id="letter-content"
            class="composer-textarea"
            oninput="onBodyInput()"
          ></textarea>
        </div>

        <!-- Bottom Composer Footer Bar -->
        <div class="flex items-center justify-between px-5 sm:px-6 py-3 border-t t-border t-bg-subtle">
          <span id="draft-status" class="text-[11.5px] t-text-faint select-none">
            임시 저장됨
          </span>
          <div class="flex items-center gap-4">
            <span id="char-count" class="text-xs t-text-muted tabular-nums">0자</span>
            <button type="submit" class="px-5 py-2 text-[13px] font-medium t-btn-primary">
              보내기
            </button>
          </div>
        </div>
      </form>
    </section>

    <!-- ================= VIEW 2: COMPLETION SCREEN ================= -->
    <section id="view-complete" class="hidden fade-in">
      <div class="max-w-lg mx-auto text-center py-10 sm:py-16">
        <div class="inline-block border t-border-strong px-3 py-1 text-[11px] t-text-muted mb-6" id="complete-dday-badge">
          도착까지 D-365
        </div>
        <h2 class="font-serif-kr text-2xl sm:text-[28px] font-bold t-text-main">
          편지가 예약되었습니다.
        </h2>
        <p id="complete-delivery-info" class="mt-4 text-sm t-text-muted leading-relaxed">
          지정한 날짜에 안전하게 도착합니다.
        </p>

        <div class="mt-10 flex flex-col sm:flex-row items-center justify-center gap-2.5">
          <button type="button" onclick="switchView('write')" class="w-full sm:w-auto px-6 py-2.5 text-[13px] font-medium t-btn-primary">
            새 편지 쓰기
          </button>
          <button type="button" onclick="copyShareLink()" class="w-full sm:w-auto px-6 py-2.5 text-[13px] border t-border-strong t-text-main hover:opacity-75 transition-opacity">
            친구에게 링크 공유하기
          </button>
        </div>

        <button type="button" onclick="switchView('list')" class="mt-5 text-xs t-text-faint underline underline-offset-4 hover:opacity-75 transition-opacity">
          보낸 편지함 확인하기
        </button>

        <!-- Coupang Partners Banner Slot (Shown ONLY on completion screen) -->
        <div class="mt-16 pt-8 border-t t-border">
          <div class="border border-dashed t-border-strong py-6 px-4 text-xs t-text-faint">
            추천 배너 영역 (쿠팡 파트너스)
          </div>
          <p class="mt-2.5 text-[11px] t-text-faint leading-relaxed">
            이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
          </p>
        </div>
      </div>
    </section>

    <!-- ================= VIEW 3: SENT LETTERS (보낸 편지함) ================= -->
    <section id="view-list" class="hidden fade-in">
      <div class="pb-5 border-b t-border">
        <h2 class="font-serif-kr text-2xl font-bold t-text-main">보낸 편지함</h2>
        <p class="mt-1.5 text-[13px] t-text-muted">
          예약된 편지는 도착 예정일 전까지 열람할 수 없습니다.
        </p>
      </div>

      <div id="letter-list" class="divide-y divide-[var(--border-line)]"></div>
    </section>

  </main>

  <!-- Toast Notification -->
  <div id="toast" class="hidden fixed bottom-6 left-1/2 -translate-x-1/2 z-50 px-4 py-2 text-xs tracking-wide t-btn-primary"></div>

  <!-- Letter Sending Animation Overlay -->
  <div id="send-overlay" class="send-overlay hidden fixed inset-0 z-50 flex flex-col items-center justify-center px-6">
    <div class="envelope-stage">
      <div id="envelope-box" class="envelope-box">
        <div class="envelope-letter">
          <div class="h-[2px] w-12 bg-[var(--border-strong)]"></div>
          <div class="h-[2px] w-full bg-[var(--border-line)]"></div>
          <div class="h-[2px] w-4/5 bg-[var(--border-line)]"></div>
          <div class="h-[2px] w-2/3 bg-[var(--border-line)]"></div>
        </div>
        <div class="envelope-body"></div>
        <div class="envelope-flap"></div>
      </div>
    </div>
    <p class="mt-7 font-serif-kr text-sm t-text-muted tracking-wide">편지를 담는 중입니다…</p>
  </div>

  <script>
    const STORAGE_KEYS = {
      THEME: 'slowmail_theme_v1',
      DRAFT: 'slowmail_draft_v1',
      LETTERS: 'slowmail_letters_v1'
    };

    let draftTimer = null;
    let toastTimer = null;

    /* ---------------- Date Helpers ---------------- */
    function toDateInputValue(date) {
      const y = date.getFullYear();
      const m = String(date.getMonth() + 1).padStart(2, '0');
      const d = String(date.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function addMonths(baseDate, months) {
      const d = new Date(baseDate.getTime());
      d.setMonth(d.getMonth() + months);
      return d;
    }

    function formatKoreanDate(dateStr) {
      const [y, m, d] = dateStr.split('-').map(Number);
      return `${y}년 ${m}월 ${d}일`;
    }

    function calculateDDay(dateStr) {
      const today = new Date();
      today.setHours(0, 0, 0, 0);
      const target = new Date(dateStr + 'T00:00:00');
      const diffDays = Math.ceil((target - today) / (1000 * 60 * 60 * 24));
      return diffDays > 0 ? `D-${diffDays}` : '오늘';
    }

    function maskEmail(email) {
      const parts = email.split('@');
      if (parts.length !== 2) return email;
      const [id, domain] = parts;
      if (id.length <= 2) return `${id[0]}*@${domain}`;
      return `${id.slice(0, 2)}${'*'.repeat(Math.min(4, id.length - 2))}@${domain}`;
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    /* ---------------- Theme ---------------- */
    function setTheme(theme) {
      document.documentElement.setAttribute('data-theme', theme);
      try {
        localStorage.setItem(STORAGE_KEYS.THEME, theme);
      } catch (e) {}

      document.querySelectorAll('[data-theme-btn]').forEach((btn) => {
        btn.classList.toggle('active', btn.getAttribute('data-theme-btn') === theme);
      });
    }

    function initTheme() {
      let saved = 'ivory';
      try {
        saved = localStorage.getItem(STORAGE_KEYS.THEME) || 'ivory';
      } catch (e) {}
      if (!['ivory', 'white', 'dark'].includes(saved)) saved = 'ivory';
      setTheme(saved);
    }

    /* ---------------- Views ---------------- */
    function switchView(view) {
      const views = ['write', 'complete', 'list'];
      views.forEach((v) => {
        const el = document.getElementById(`view-${v}`);
        if (el) el.classList.toggle('hidden', v !== view);
      });

      const tabWrite = document.getElementById('tab-write');
      const tabList = document.getElementById('tab-list');

      if (view === 'list') {
        tabList.classList.add('t-border-strong', 't-text-main', 'font-medium');
        tabList.classList.remove('border-transparent', 't-text-muted');
        tabWrite.classList.remove('t-border-strong', 't-text-main', 'font-medium');
        tabWrite.classList.add('border-transparent', 't-text-muted');
        renderLetterList();
      } else {
        tabWrite.classList.add('t-border-strong', 't-text-main', 'font-medium');
        tabWrite.classList.remove('border-transparent', 't-text-muted');
        tabList.classList.remove('t-border-strong', 't-text-main', 'font-medium');
        tabList.classList.add('border-transparent', 't-text-muted');
      }
    }

    /* ---------------- Date Selection ---------------- */
    function selectQuickDate(months) {
      const target = addMonths(new Date(), months);
      document.getElementById('delivery-date').value = toDateInputValue(target);

      document.querySelectorAll('.date-chip').forEach((chip) => {
        chip.classList.toggle('active', Number(chip.getAttribute('data-months')) === months);
      });
      saveDraft();
    }

    function onManualDateChange() {
      document.querySelectorAll('.date-chip').forEach((chip) => {
        chip.classList.remove('active');
      });
      saveDraft();
    }

    /* ---------------- Char Count & Draft Auto-Save ---------------- */
    function updateCharCount() {
      const content = document.getElementById('letter-content').value;
      document.getElementById('char-count').textContent = `${content.length.toLocaleString()}자`;
    }

    function onBodyInput() {
      updateCharCount();
      saveDraft();
    }

    function saveDraft() {
      const statusEl = document.getElementById('draft-status');
      statusEl.textContent = '저장 중…';

      clearTimeout(draftTimer);
      draftTimer = setTimeout(() => {
        try {
          const draft = {
            email: document.getElementById('recipient-email').value,
            sender: document.getElementById('sender-name').value,
            date: document.getElementById('delivery-date').value,
            title: document.getElementById('letter-title').value,
            content: document.getElementById('letter-content').value
          };
          localStorage.setItem(STORAGE_KEYS.DRAFT, JSON.stringify(draft));
          statusEl.textContent = '임시 저장됨';
        } catch (e) {
          statusEl.textContent = '';
        }
      }, 250);
    }

    function loadDraft() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.DRAFT);
        if (!raw) return;
        const draft = JSON.parse(raw);
        if (draft.email) document.getElementById('recipient-email').value = draft.email;
        if (draft.sender) document.getElementById('sender-name').value = draft.sender;
        if (draft.date) {
          document.getElementById('delivery-date').value = draft.date;
          document.querySelectorAll('.date-chip').forEach((c) => c.classList.remove('active'));
        }
        if (draft.title) document.getElementById('letter-title').value = draft.title;
        if (draft.content) document.getElementById('letter-content').value = draft.content;
        updateCharCount();
      } catch (e) {}
    }

    /* ---------------- Storage (Letters) ---------------- */
    function getLetters() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.LETTERS);
        return raw ? JSON.parse(raw) : [];
      } catch (e) {
        return [];
      }
    }

    function saveLetters(letters) {
      try {
        localStorage.setItem(STORAGE_KEYS.LETTERS, JSON.stringify(letters));
      } catch (e) {}
      updateLetterCount();
    }

    function updateLetterCount() {
      const count = getLetters().length;
      document.getElementById('letter-count').textContent = `(${count})`;
    }

    /* ---------------- Toast ---------------- */
    function showToast(message) {
      const toast = document.getElementById('toast');
      toast.textContent = message;
      toast.classList.remove('hidden');

      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2200);
    }

    /* ---------------- Share Link ---------------- */
    function copyShareLink() {
      const url = window.location.href;
      const fallbackCopy = () => {
        const temp = document.createElement('textarea');
        temp.value = url;
        temp.style.position = 'fixed';
        temp.style.opacity = '0';
        document.body.appendChild(temp);
        temp.select();
        try {
          document.execCommand('copy');
          showToast('주소가 복사되었습니다.');
        } catch (e) {
          showToast('주소 복사에 실패했습니다.');
        }
        document.body.removeChild(temp);
      };

      if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(url)
          .then(() => showToast('주소가 복사되었습니다.'))
          .catch(fallbackCopy);
      } else {
        fallbackCopy();
      }
    }

    /* ---------------- Envelope Send Animation ---------------- */
    function playSendAnimation(onComplete) {
      const overlay = document.getElementById('send-overlay');
      const box = document.getElementById('envelope-box');

      const freshBox = box.cloneNode(true);
      box.parentNode.replaceChild(freshBox, box);
      freshBox.classList.add('is-sending');

      overlay.classList.remove('hidden');
      overlay.style.opacity = '1';

      setTimeout(() => {
        overlay.style.opacity = '0';
        setTimeout(() => {
          overlay.classList.add('hidden');
          onComplete();
        }, 240);
      }, 1350);
    }

    /* ---------------- Form Submit ---------------- */
    function handleSendLetter(e) {
      e.preventDefault();

      const email = document.getElementById('recipient-email').value.trim();
      const sender = document.getElementById('sender-name').value.trim();
      const deliveryDate = document.getElementById('delivery-date').value;
      const title = document.getElementById('letter-title').value.trim() || '제목 없는 편지';
      const content = document.getElementById('letter-content').value.trim();
      const minDate = document.getElementById('delivery-date').min;

      const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!email || !emailPattern.test(email)) {
        showToast('올바른 받는 사람 이메일을 입력해 주세요.');
        document.getElementById('recipient-email').focus();
        return;
      }
      if (!deliveryDate || deliveryDate < minDate) {
        showToast('도착 날짜는 내일 이후로 선택해 주세요.');
        return;
      }
      if (!content) {
        showToast('편지 내용을 입력해 주세요.');
        document.getElementById('letter-content').focus();
        return;
      }

      const letters = getLetters();
      letters.unshift({
        id: Date.now(),
        email,
        sender,
        deliveryDate,
        title,
        content,
        createdAt: toDateInputValue(new Date())
      });
      saveLetters(letters);

      try {
        localStorage.removeItem(STORAGE_KEYS.DRAFT);
      } catch (err) {}

      document.getElementById('letter-form').reset();
      selectQuickDate(12);
      updateCharCount();
      document.getElementById('draft-status').textContent = '임시 저장됨';

      const senderSuffix = sender ? ` (${sender}님 작성)` : '';
      document.getElementById('complete-delivery-info').textContent =
        `${formatKoreanDate(deliveryDate)}, ${maskEmail(email)}로 안전하게 도착합니다.${senderSuffix}`;
      document.getElementById('complete-dday-badge').textContent =
        `도착까지 ${calculateDDay(deliveryDate)}`;

      playSendAnimation(() => {
        switchView('complete');
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });
    }

    /* ---------------- Render Sent Letters List ---------------- */
    function renderLetterList() {
      const container = document.getElementById('letter-list');
      const letters = getLetters();

      if (letters.length === 0) {
        container.innerHTML = `
          <div class="py-16 text-center text-sm t-text-faint">
            아직 예약된 편지가 없습니다.
          </div>
        `;
        return;
      }

      container.innerHTML = letters.map((item) => {
        const senderText = item.sender ? ` · 보내는 사람: ${escapeHtml(item.sender)}` : '';
        return `
          <div class="py-5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="min-w-0">
              <div class="flex items-center gap-2 mb-1">
                <span class="px-2 py-0.5 text-[10.5px] font-medium" style="background-color: var(--badge-bg); color: var(--badge-text);">
                  예약됨
                </span>
                <span class="text-[11.5px] t-text-faint">${calculateDDay(item.deliveryDate)}</span>
              </div>
              <h3 class="font-serif-kr text-[16px] font-bold t-text-main truncate">
                ${escapeHtml(item.title)}
              </h3>
              <p class="mt-1 text-xs t-text-muted">
                받는 사람: ${escapeHtml(maskEmail(item.email))}${senderText}
              </p>
            </div>
            <div class="text-left sm:text-right shrink-0">
              <p class="text-xs t-text-main font-medium">${formatKoreanDate(item.deliveryDate)} 도착</p>
              <p class="mt-0.5 text-[11px] t-text-faint">${formatKoreanDate(item.createdAt)} 작성</p>
            </div>
          </div>
        `;
      }).join('');
    }

    /* ---------------- Initialize ---------------- */
    window.addEventListener('DOMContentLoaded', () => {
      initTheme();

      const today = new Date();
      document.getElementById('writing-date-label').textContent =
        `${today.getFullYear()}년 ${today.getMonth() + 1}월 ${today.getDate()}일`;

      const tomorrow = new Date();
      tomorrow.setDate(tomorrow.getDate() + 1);
      const dateInput = document.getElementById('delivery-date');
      dateInput.min = toDateInputValue(tomorrow);

      // Default to 1 year later
      selectQuickDate(12);
      loadDraft();
      updateLetterCount();
    });
  </script>
</body>
</html>
