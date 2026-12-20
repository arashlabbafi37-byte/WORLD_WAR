# WORLD_WAR
WORLDWAR_Persian Strategy Game
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WORLD WAR — Parsian Games</title>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <style>
    :root {
      --bg-dark: #070b14;
      --panel-bg: #0f172a;
      --panel-border: #d4af37;
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
      --accent-gold: #eab308;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Tahoma, system-ui, sans-serif;
      background: var(--bg-dark);
      color: var(--text-main);
      height: 100vh;
      overflow: hidden;
    }
    #introScreen {
      position: fixed;
      inset: 0;
      z-index: 9999;
      background: radial-gradient(circle at center, #1e293b, #020617 75%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 18px;
      padding: 20px;
      text-align: center;
    }
    .gold-title {
      color: var(--panel-border);
      font-size: 2rem;
      font-weight: 700;
      letter-spacing: 2px;
    }
    .btn {
      border: 1px solid var(--panel-border);
      background: #1e293b;
      color: #fff;
      padding: 10px 18px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
    }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .btn-danger { background: #7f1d1d; border-color: #ef4444; }
    .app-shell {
      display: grid;
      grid-template-columns: 320px 1fr 300px;
      height: 100vh;
    }
    .sidebar {
      background: var(--panel-bg);
      border-inline: 1px solid rgba(212, 175, 55, 0.35);
      padding: 14px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 12px;
      z-index: 500;
    }
    #worldMap { width: 100%; height: 100%; background: #0b1324; }
    .card {
      background: rgba(15, 23, 42, 0.98);
      border: 1px solid rgba(212, 175, 55, 0.3);
      border-radius: 10px;
      padding: 10px;
    }
    .status-pill {
      font-size: 12px;
      padding: 4px 8px;
      border-radius: 999px;
      background: rgba(234, 179, 8, 0.15);
      color: var(--accent-gold);
      display: inline-block;
    }
    .chat-log {
      height: 160px;
      overflow-y: auto;
      background: #020617;
      border-radius: 8px;
      padding: 8px;
      font-size: 12px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    .unit-marker {
      font-size: 20px;
      text-shadow: 0 0 8px rgba(0,0,0,0.9);
      pointer-events: none;
    }
    #banLockScreen {
      position: fixed;
      inset: 0;
      z-index: 10000;
      background: rgba(2, 6, 23, 0.97);
      display: none;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
    }
    @media (max-width: 900px) {
      .app-shell { grid-template-columns: 1fr; grid-template-rows: 52vh 48vh; }
      .sidebar:last-child { display: none; }
    }
  </style>
</head>
<body>
  <div id="introScreen">
    <div class="gold-title">PARSIAN GAMES</div>
    <div style="color: var(--text-muted)">WORLD WAR — راهبردی ژئوپلیتیک</div>
    <input id="commanderInput" placeholder="نام فرمانده..." style="padding:10px;border-radius:8px;border:1px solid #475569;background:#0f172a;color:#fff;max-width:280px;width:100%;" />
    <button class="btn" id="enterGameBtn">ورود به بازی</button>
  </div>

  <div id="banLockScreen">
    <div class="card" style="max-width:420px;">
      <h3 style="color:#ef4444;margin-top:0;">حساب شما مسدود شده است</h3>
      <p id="banReasonText"></p>
      <div id="banCountdownText" class="status-pill"></div>
    </div>
  </div>

  <div class="app-shell">
    <aside class="sidebar">
      <div class="card">
        <div style="display:flex;justify-content:space-between;align-items:center;">
          <strong id="commanderNameLabel">فرمانده</strong>
          <span id="warStatusBadge" class="status-pill">جنگ</span>
        </div>
        <div style="margin-top:8px;font-size:13px;">کشور انتخاب‌شده: <strong id="selectedCountryLabel">انتخاب نشده</strong></div>
        <div style="display:flex;gap:8px;margin-top:10px;">
          <button class="btn" id="claimCountryBtn">اشغال کشور</button>
          <button class="btn btn-danger" id="attackBtn">⚔️ حمله</button>
        </div>
      </div>

      <div class="card">
        <strong>بیانیه رسمی (۱۶:۰۰ تا ۲۰:۰۰)</strong>
        <div id="statementStatus" style="font-size:12px;color:var(--text-muted);margin:6px 0;"></div>
        <textarea id="statementInput" rows="2" placeholder="متن بیانیه..." style="width:100%;border-radius:8px;padding:6px;background:#020617;color:#fff;border:1px solid #334155;"></textarea>
        <button class="btn" id="sendStatementBtn" style="margin-top:6px;width:100%;">ارسال بیانیه</button>
      </div>

      <div class="card">
        <strong>چت صوتی (۱۳–۱۵ و ۱۷–۱۹)</strong>
        <div id="voiceStatus" style="font-size:12px;color:var(--text-muted);margin:6px 0;"></div>
        <button class="btn" id="toggleVoiceBtn" style="width:100%;">اتصال به میکروفون</button>
      </div>
    </aside>

    <main id="worldMap"></main>

    <aside class="sidebar">
      <div class="card" style="flex:1;display:flex;flex-direction:column;">
        <strong>چت و گزارش عملیات</strong>
        <div id="chatLog" class="chat-log" style="margin:8px 0;flex:1;"></div>
        <div style="display:flex;gap:6px;">
          <input id="chatInput" placeholder="پیام بفرستید..." style="flex:1;padding:8px;border-radius:8px;background:#020617;color:#fff;border:1px solid #334155;" />
          <button class="btn" id="sendChatBtn">ارسال</button>
        </div>
      </div>
    </aside>
  </div>

  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script>
    const COUNTRIES = [
      { id: 'IR', name: 'ایران', coords: [32.4, 53.6] },
      { id: 'TR', name: 'ترکیه', coords: [39.0, 35.2] },
      { id: 'SA', name: 'عربستان', coords: [23.8, 45.0] },
      { id: 'RU', name: 'روسیه', coords: [61.5, 95.0] },
      { id: 'US', name: 'آمریکا', coords: [38.0, -97.0] },
      { id: 'DE', name: 'آلمان', coords: [51.1, 10.4] },
      { id: 'CN', name: 'چین', coords: [35.8, 104.1] },
      { id: 'GB', name: 'بریتانیا', coords: [54.0, -2.5] }
    ];
    const STORAGE_KEY = 'ww_parsian_state_v1';
    const state = JSON.parse(localStorage.getItem(STORAGE_KEY) || 'null') || {
      commander: 'فرمانده', ownedCountry: null, claimed: {}, ban: null
    };
    let inspected = COUNTRIES[0], map, voiceStream = null;
    const markers = {};
    const saveState = () => localStorage.setItem(STORAGE_KEY, JSON.stringify({
      commander: state.commander, ownedCountry: state.ownedCountry, claimed: state.claimed, ban: state.ban
    }));
    const appendLog = (text) => {
      const el = document.getElementById('chatLog');
      const div = document.createElement('div');
      div.textContent = text;
      el.appendChild(div);
      el.scrollTop = el.scrollHeight;
    };
    function initMap() {
      map = L.map('worldMap', { worldCopyJump: true }).setView([30, 35], 2);
      L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png', { attribution: '&copy; OpenStreetMap' }).addTo(map);
      COUNTRIES.forEach(c => {
        const isClaimed = !!state.claimed[c.id];
        const marker = L.circleMarker(c.coords, { radius: 8, color: isClaimed ? '#ef4444' : '#eab308', fillOpacity: 0.78 }).addTo(map);
        marker.bindTooltip(`${c.name}${isClaimed ? ' 🔒 ' + state.claimed[c.id] : ''}`);
        marker.on('click', () => { inspected = c; document.getElementById('selectedCountryLabel').textContent = c.name; updateClaimButton(); });
        markers[c.id] = marker;
      });
      document.getElementById('selectedCountryLabel').textContent = inspected.name;
      updateClaimButton();
      setTimeout(() => map.invalidateSize(), 200);
    }
    function updateClaimButton() {
      const btn = document.getElementById('claimCountryBtn');
      const owner = state.claimed[inspected.id];
      btn.disabled = !!(owner && owner !== state.commander);
      btn.textContent = btn.disabled ? `🔒 ${owner}` : 'اشغال کشور';
    }
    function spawnMovement(from, to, emoji = '✈️') {
      const line = L.polyline([from.coords, to.coords], { color: '#eab308', dashArray: '6 6' }).addTo(map);
      const icon = L.divIcon({ className: 'unit-marker', html: emoji, iconSize: [24, 24] });
      const mover = L.marker(from.coords, { icon }).addTo(map);
      const start = performance.now(), duration = 2600;
      function step(now) {
        const t = Math.min((now - start) / duration, 1);
        mover.setLatLng([from.coords[0] + (to.coords[0] - from.coords[0]) * t, from.coords[1] + (to.coords[1] - from.coords[1]) * t]);
        if (t < 1) requestAnimationFrame(step);
        else { map.removeLayer(mover); map.removeLayer(line); }
      }
      requestAnimationFrame(step);
    }
    const isWarWindow = () => { const d = new Date(); return (d.getDay() === 0 || d.getDay() === 4) && d.getHours() >= 22; };
    const isStatementWindow = () => { const h = new Date().getHours(); return h >= 16 && h < 20; };
    const isVoiceWindow = () => { const h = new Date().getHours(); return (h >= 13 && h < 15) || (h >= 17 && h < 19); };
    function checkModeration(text) {
      const bad = ['فحش', 'تهدید', 'بی‌احترامی', 'فضاحت'];
      if (!bad.some(w => text.includes(w))) return null;
      if (text.includes('تهدید')) return { type: 'perm', label: 'بن همیشگی', until: null };
      if (text.includes('فضاحت')) return { type: '1y', label: 'بن یک‌ساله', until: Date.now() + 365 * 864e5 };
      if (text.includes('فحش')) return { type: '1m', label: 'بن یک‌ماهه', until: Date.now() + 30 * 864e5 };
      return { type: 'mute_1h', label: 'سکوتی ۱ ساعته', until: Date.now() + 3600e3 };
    }
    function enforceSchedulesAndBans() {
      const banScreen = document.getElementById('banLockScreen');
      const chatInput = document.getElementById('chatInput');
      if (state.ban) {
        if (state.ban.until && Date.now() > state.ban.until) { state.ban = null; saveState(); }
        else if (state.ban.type === 'mute_1h') { chatInput.disabled = true; chatInput.placeholder = 'شما ۱ ساعت سکوتی هستید'; }
        else {
          banScreen.style.display = 'flex';
          document.getElementById('banReasonText').textContent = `نوع مجازات: ${state.ban.label}`;
          document.getElementById('banCountdownText').textContent = state.ban.until ? `پایان: ${new Date(state.ban.until).toLocaleString('fa-IR')}` : 'دائمی';
          return;
        }
      }
      banScreen.style.display = 'none';
      chatInput.disabled = false;
      chatInput.placeholder = 'پیام بفرستید...';
      document.getElementById('warStatusBadge').textContent = isWarWindow() ? 'جنگ باز است' : 'جنگ بسته';
      document.getElementById('attackBtn').disabled = !isWarWindow();
      document.getElementById('statementStatus').textContent = isStatementWindow() ? 'فعال' : 'خارج از بازه ۱۶ تا ۲۰';
      document.getElementById('sendStatementBtn').disabled = !isStatementWindow();
      document.getElementById('voiceStatus').textContent = isVoiceWindow() ? 'میکروفون مجاز است' : 'خارج از بازه ۱۳–۱۵ و ۱۷–۱۹';
      document.getElementById('toggleVoiceBtn').disabled = !isVoiceWindow();
      if (!isVoiceWindow() && voiceStream) { voiceStream.getTracks().forEach(t => t.stop()); voiceStream = null; document.getElementById('toggleVoiceBtn').textContent = 'اتصال به میکروفون'; }
    }
    document.getElementById('enterGameBtn').onclick = () => {
      const name = document.getElementById('commanderInput').value.trim();
      if (name) state.commander = name;
      document.getElementById('commanderNameLabel').textContent = state.commander;
      document.getElementById('introScreen').style.display = 'none';
      saveState(); initMap(); enforceSchedulesAndBans();
    };
    document.getElementById('claimCountryBtn').onclick = () => {
      if (state.claimed[inspected.id] && state.claimed[inspected.id] !== state.commander) return;
      state.claimed[inspected.id] = state.commander; state.ownedCountry = inspected.id; saveState();
      markers[inspected.id].setStyle({ color: '#ef4444' });
      markers[inspected.id].bindTooltip(`${inspected.name} 🔒 ${state.commander}`);
      updateClaimButton(); appendLog(`🏴 ${state.commander} کشور ${inspected.name} را تصاحب کرد.`);
    };
    document.getElementById('attackBtn').onclick = () => {
      if (!isWarWindow()) return;
      const origin = COUNTRIES.find(c => c.id === state.ownedCountry) || COUNTRIES[0];
      spawnMovement(origin, inspected, '✈️');
      appendLog(`⚔️ حمله از ${origin.name} به ${inspected.name} آغاز شد.`);
    };
    document.getElementById('sendStatementBtn').onclick = () => {
      if (!isStatementWindow()) return;
      const txt = document.getElementById('statementInput').value.trim();
      if (!txt) return;
      appendLog(`📢 بیانیه ${state.commander}: ${txt}`);
      document.getElementById('statementInput').value = '';
    };
    document.getElementById('sendChatBtn').onclick = () => {
      const input = document.getElementById('chatInput');
      if (input.disabled) return;
      const txt = input.value.trim();
      if (!txt) return;
      const violation = checkModeration(txt);
      if (violation) { state.ban = violation; saveState(); enforceSchedulesAndBans(); return; }
      appendLog(`${state.commander}: ${txt}`); input.value = '';
    };
    document.getElementById('toggleVoiceBtn').onclick = async () => {
      if (!isVoiceWindow()) return;
      if (voiceStream) { voiceStream.getTracks().forEach(t => t.stop()); voiceStream = null; document.getElementById('toggleVoiceBtn').textContent = 'اتصال به میکروفون'; return; }
      try { voiceStream = await navigator.mediaDevices.getUserMedia({ audio: true }); document.getElementById('toggleVoiceBtn').textContent = 'قطع میکروفون'; }
      catch { appendLog('⚠️ دسترسی میکروفون رد شد یا نیاز به HTTPS است.'); }
    };
    enforceSchedulesAndBans();
    setInterval(enforceSchedulesAndBans, 1000);
  </script>
</body>
</html>
