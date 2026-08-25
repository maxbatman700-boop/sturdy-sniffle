<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>تدشين شعار أسرة ذو النورين</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Aref+Ruqaa:wght@400;700&family=Tajawal:wght@400;500;700;900&family=JetBrains+Mono:wght@500&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jsQR/1.4.0/jsQR.js"></script>
<style>
  :root{
    --bg:#0a0d13;
    --surface:#141a26;
    --surface-2:#1c2333;
    --gold:#c9a227;
    --gold-soft:#e2c265;
    --light2:#8fb8c9;
    --cream:#efe8d8;
    --muted:#7c8494;
    --line:#2a3244;
    --warn:#b4423a;
    --ok:#4f9d69;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:var(--bg);
    color:var(--cream);
    font-family:'Tajawal',sans-serif;
    min-height:100vh;
  }
  .mono{font-family:'JetBrains Mono',monospace;}
  .display{font-family:'Aref Ruqaa',serif;}

  /* ---------- nav ---------- */
  .topbar{
    position:sticky; top:0; z-index:50;
    background:rgba(10,13,19,.9);
    backdrop-filter:blur(8px);
    border-bottom:1px solid var(--line);
    display:flex; align-items:center; justify-content:space-between;
    padding:12px 18px;
  }
  .topbar .brand{font-family:'Aref Ruqaa',serif; font-size:20px; color:var(--gold-soft);}
  .tabs{display:flex; gap:6px;}
  .tab{
    background:transparent; border:1px solid var(--line); color:var(--muted);
    padding:8px 16px; border-radius:999px; font-family:'Tajawal',sans-serif; font-size:14px;
    cursor:pointer; transition:.2s;
  }
  .tab.active{background:var(--gold); color:#1a1406; border-color:var(--gold); font-weight:700;}
  .tab:hover:not(.active){border-color:var(--gold); color:var(--gold-soft);}

  .view{display:none; padding:28px 18px 60px;}
  .view.active{display:block;}
  .wrap{max-width:1100px; margin:0 auto;}

  /* ---------- hero / signature ---------- */
  .hero{
    position:relative; text-align:center; padding:50px 10px 30px; overflow:hidden;
    border-radius:20px; margin-bottom:36px;
    background:radial-gradient(circle at 30% 30%, rgba(201,162,39,.14), transparent 55%),
               radial-gradient(circle at 70% 65%, rgba(143,184,201,.14), transparent 55%),
               var(--surface);
    border:1px solid var(--line);
  }
  .glow{
    position:absolute; width:260px; height:260px; border-radius:50%;
    filter:blur(60px); opacity:.55; top:18%;
    animation:drift 9s ease-in-out infinite alternate;
  }
  .glow.gold{background:var(--gold); left:28%;}
  .glow.blue{background:var(--light2); right:28%; animation-delay:1.2s;}
  @keyframes drift{ from{transform:translateY(-8px) scale(1);} to{transform:translateY(10px) scale(1.08);} }
  @media (prefers-reduced-motion: reduce){ .glow{animation:none;} }

  .eyebrow{position:relative; letter-spacing:3px; color:var(--muted); font-size:13px; margin-bottom:10px;}
  .hero h1{position:relative; font-family:'Aref Ruqaa',serif; font-size:clamp(32px,5vw,52px); margin:0 0 12px; color:var(--cream);}
  .hero h1 span{color:var(--gold-soft);}
  .hero .meta{position:relative; color:var(--muted); font-size:15px; display:flex; gap:22px; justify-content:center; flex-wrap:wrap;}
  .hero .meta b{color:var(--cream); font-weight:700;}

  .actions{display:flex; gap:10px; justify-content:center; margin-top:22px; flex-wrap:wrap; position:relative;}
  .btn{
    border:none; border-radius:10px; padding:11px 22px; font-family:'Tajawal',sans-serif;
    font-size:14px; font-weight:700; cursor:pointer; transition:.15s;
  }
  .btn.primary{background:var(--gold); color:#1a1406;}
  .btn.primary:hover{background:var(--gold-soft);}
  .btn.ghost{background:transparent; border:1px solid var(--line); color:var(--cream);}
  .btn.ghost:hover{border-color:var(--gold);}
  .btn.danger{background:transparent; color:var(--warn); border:1px solid var(--warn); font-size:13px;}
  .note{color:var(--muted); font-size:12.5px; margin-top:10px; position:relative;}

  /* ---------- cards ---------- */
  .cards-grid{display:grid; grid-template-columns:repeat(auto-fill,minmax(300px,1fr)); gap:22px;}
  .page-frame{display:contents;}
  .card{
    background:linear-gradient(180deg,var(--surface),var(--surface-2));
    border:1px solid var(--line); border-radius:16px; padding:22px;
    text-align:center; position:relative; break-inside:avoid;
  }
  .card::before, .card::after{content:''; position:absolute; width:26px; height:26px; border:2px solid var(--gold); opacity:.6;}
  .card::before{top:10px; right:10px; border-left:none; border-bottom:none;}
  .card::after{bottom:10px; left:10px; border-right:none; border-top:none;}
  .card .eyebrow{margin-bottom:6px; font-size:11px;}
  .card .title{font-family:'Aref Ruqaa',serif; font-size:22px; color:var(--gold-soft); margin:0 0 4px;}
  .card .subtitle{font-size:12px; color:var(--muted); margin-bottom:16px;}
  .card hr{border:none; border-top:1px solid var(--line); margin:14px 0;}
  .card .to{font-size:12px; color:var(--muted); margin-bottom:4px;}
  .card .name{font-size:20px; font-weight:900; color:var(--cream); margin-bottom:14px;}
  .card .details{font-size:13px; color:var(--cream); display:flex; flex-direction:column; gap:5px; margin-bottom:16px;}
  .card .details b{color:var(--gold-soft); font-weight:700;}
  .qr-box{background:#fff; display:inline-block; padding:10px; border-radius:10px; line-height:0;}
  .card .code{margin-top:8px; font-size:11px; letter-spacing:1px; color:var(--muted);}
  .card .single-use{font-size:10.5px; color:var(--muted); margin-top:6px;}

  /* ---------- scan ---------- */
  .scan-wrap{max-width:480px; margin:0 auto; text-align:center;}
  .scan-frame{
    position:relative; width:100%; aspect-ratio:1/1; border-radius:18px; overflow:hidden;
    background:#000; border:1px solid var(--line);
  }
  .scan-frame video{width:100%; height:100%; object-fit:cover;}
  .reticle{
    position:absolute; inset:14%; border:2px solid var(--gold); border-radius:16px;
    box-shadow:0 0 0 999px rgba(0,0,0,.35); pointer-events:none;
  }
  .scan-placeholder{
    position:absolute; inset:0; display:flex; align-items:center; justify-content:center;
    color:var(--muted); font-size:13px; padding:20px; text-align:center;
  }
  .result{
    margin-top:18px; padding:18px; border-radius:14px; border:1px solid var(--line);
    background:var(--surface); min-height:30px; font-size:15px;
  }
  .result.ok{border-color:var(--ok); color:var(--ok);}
  .result.warn{border-color:var(--gold); color:var(--gold-soft);}
  .result.err{border-color:var(--warn); color:var(--warn);}
  .manual{display:flex; gap:8px; margin-top:18px;}
  .manual input{
    flex:1; background:var(--surface); border:1px solid var(--line); color:var(--cream);
    padding:11px 14px; border-radius:10px; font-family:'JetBrains Mono',monospace; font-size:14px;
  }

  /* ---------- attendance ---------- */
  .summary{display:flex; align-items:center; justify-content:space-between; gap:20px; margin-bottom:18px; flex-wrap:wrap;}
  .summary .count{font-size:26px; font-weight:900; color:var(--gold-soft);}
  .bar{flex:1; min-width:180px; height:8px; background:var(--surface-2); border-radius:99px; overflow:hidden;}
  .bar > div{height:100%; background:var(--gold);}
  .search{
    width:100%; background:var(--surface); border:1px solid var(--line); color:var(--cream);
    padding:11px 14px; border-radius:10px; margin-bottom:16px; font-family:'Tajawal',sans-serif; font-size:14px;
  }
  table{width:100%; border-collapse:collapse; background:var(--surface); border-radius:12px; overflow:hidden;}
  th,td{padding:11px 14px; text-align:right; border-bottom:1px solid var(--line); font-size:14px;}
  th{color:var(--muted); font-weight:700; font-size:12.5px;}
  .pill{display:inline-block; padding:3px 12px; border-radius:99px; font-size:12px; font-weight:700;}
  .pill.yes{background:rgba(79,157,105,.15); color:var(--ok);}
  .pill.no{background:rgba(124,132,148,.15); color:var(--muted);}
  .ts{color:var(--muted); font-size:11.5px;}
  .footer-actions{margin-top:24px; text-align:center;}

  @media print{
    .no-print{display:none !important;}
    html, body{background:var(--bg);}
    *{ -webkit-print-color-adjust:exact; print-color-adjust:exact; color-adjust:exact; }
    .view{padding:0;}
    .hero{display:none;}
    .cards-grid{display:block;}
    .page-frame{
      display:flex; align-items:center; justify-content:center;
      width:100%; height:100vh;
      page-break-after:always; break-after:page;
      page-break-inside:avoid; break-inside:avoid;
      background:var(--bg);
    }
    .page-frame:last-child{page-break-after:auto; break-after:auto;}
    .card{ max-width:420px; width:100%; margin:0 auto; }
  }
  @media (max-width:640px){
    .topbar{flex-direction:column; gap:10px; align-items:stretch;}
    .tabs{justify-content:center;}
  }
</style>
</head>
<body>

<div class="topbar no-print">
  <div class="brand">أسرة ذو النورين</div>
  <div class="tabs">
    <button class="tab active" data-view="cards">البطاقات</button>
    <button class="tab" data-view="scan">تسجيل الدخول</button>
    <button class="tab" data-view="attendance">الحضور</button>
  </div>
</div>

<!-- ===================== CARDS VIEW ===================== -->
<div class="view active" id="view-cards">
  <div class="wrap">
    <div class="hero">
      <div class="glow gold"></div>
      <div class="glow blue"></div>
      <div class="eyebrow">دعوة خاصة — لا تُشارك الباركود</div>
      <h1>تدشين شعار <span>أسرة ذو النورين</span></h1>
      <div class="meta">
        <span>📍 <b>المكان:</b> البدروم</span>
        <span>🗓 <b>التاريخ:</b> الثلاثاء، 25 أغسطس 2026</span>
        <span>🕌 <b>الوقت:</b> بعد صلاة العشاء</span>
      </div>
      <div class="actions no-print">
        <button class="btn primary" onclick="window.print()">طباعة كل البطاقات</button>
      </div>
      <div class="note no-print">كل بطاقة تحمل باركود خاص بصاحبها، يعمل مرة واحدة فقط عند البوابة.</div>
    </div>

    <div class="cards-grid" id="cardsGrid"></div>
  </div>
</div>

<!-- ===================== SCAN VIEW ===================== -->
<div class="view" id="view-scan">
  <div class="wrap scan-wrap">
    <h2 class="display" style="color:var(--gold-soft); font-size:26px; margin-bottom:6px;">تسجيل الدخول</h2>
    <p style="color:var(--muted); font-size:13px; margin-top:0;">وجّه الكاميرا نحو باركود البطاقة — أو أدخل الكود يدويًا.</p>

    <div class="scan-frame" id="scanFrame">
      <video id="video" playsinline muted></video>
      <div class="reticle" id="reticle" style="display:none;"></div>
      <div class="scan-placeholder" id="scanPlaceholder">اضغط "تشغيل الكاميرا" للبدء</div>
    </div>

    <div class="actions" style="margin-top:16px;">
      <button class="btn primary" id="camBtn">تشغيل الكاميرا</button>
    </div>

    <div class="manual">
      <input type="text" id="manualCode" placeholder="أدخل الكود يدويًا — مثال DN01-XXXXX" class="mono">
      <button class="btn ghost" id="manualBtn">تحقق</button>
    </div>

    <div class="result" id="scanResult">بانتظار المسح…</div>
  </div>
</div>

<!-- ===================== ATTENDANCE VIEW ===================== -->
<div class="view" id="view-attendance">
  <div class="wrap">
    <div class="summary">
      <div>
        <div class="count" id="attCount">0 / 38</div>
        <div style="color:var(--muted); font-size:12.5px;">حضروا حتى الآن</div>
      </div>
      <div class="bar"><div id="attBar" style="width:0%"></div></div>
      <button class="btn ghost" id="refreshBtn">تحديث</button>
    </div>
    <input type="text" class="search" id="searchInput" placeholder="بحث عن اسم…">
    <table>
      <thead><tr><th>الاسم</th><th>الحالة</th><th>الوقت</th></tr></thead>
      <tbody id="attBody"></tbody>
    </table>
    <div class="footer-actions no-print">
      <button class="btn danger" id="resetBtn">إعادة تعيين كل الحضور</button>
    </div>
  </div>
</div>

<script>
const EVENT_KEY = "dhunurain-2026-08-25";
const GUESTS = [{"id": 1, "name": "سعود السلمي", "code": "DN01-XAJI0"}, {"id": 2, "name": "ربيع القحطاني", "code": "DN02-Y6DPB"}, {"id": 3, "name": "عبدالعزيز الحارثي", "code": "DN03-HSAHX"}, {"id": 4, "name": "إبراهيم الأزرق", "code": "DN04-THV3A"}, {"id": 5, "name": "عبدالرحمن الحكمي", "code": "DN05-3ZMF8"}, {"id": 6, "name": "عمر الأهدل", "code": "DN06-MDD4V"}, {"id": 7, "name": "يوسف الشهري", "code": "DN07-30T9N"}, {"id": 8, "name": "يزن رزق", "code": "DN08-T3W5U"}, {"id": 9, "name": "ياسر أبو دانه", "code": "DN09-ZBIKC"}, {"id": 10, "name": "نواف شمّاع", "code": "DN10-IDKWN"}, {"id": 11, "name": "نبيل علي", "code": "DN11-NHJ7X"}, {"id": 12, "name": "موسى عبدالرحمن", "code": "DN12-VG0FN"}, {"id": 13, "name": "موسى الكدلاوي", "code": "DN13-9XUY4"}, {"id": 14, "name": "مهند الراجحي", "code": "DN14-1IBLJ"}, {"id": 15, "name": "مصعب أبكر", "code": "DN15-H75LX"}, {"id": 16, "name": "فهد علي", "code": "DN16-O6QJI"}, {"id": 17, "name": "فارس السندي", "code": "DN17-UJV6O"}, {"id": 18, "name": "عوض الشهري", "code": "DN18-H9SDB"}, {"id": 19, "name": "عمر علي", "code": "DN19-DW2PC"}, {"id": 20, "name": "عمر حسن", "code": "DN20-N9T84"}, {"id": 21, "name": "عبدالمجيد الغامدي", "code": "DN21-AZYTJ"}, {"id": 22, "name": "عبداللطيف", "code": "DN22-XEPQ8"}, {"id": 23, "name": "عبدالرحمن الزهراني", "code": "DN23-5JSG6"}, {"id": 24, "name": "زياد إبراهيم", "code": "DN24-5KXVF"}, {"id": 25, "name": "رامس العنزي", "code": "DN25-1T2TA"}, {"id": 26, "name": "رائد الشهري", "code": "DN26-LA753"}, {"id": 27, "name": "خليل جابر", "code": "DN27-LC58D"}, {"id": 28, "name": "جبرين محمد", "code": "DN28-RC11E"}, {"id": 29, "name": "جبريل محمد", "code": "DN29-RTJ5P"}, {"id": 30, "name": "أنس الفقيه", "code": "DN30-HT0HL"}, {"id": 31, "name": "أحمد عزالدين", "code": "DN31-9XPSE"}, {"id": 32, "name": "أحمد بن أحمد", "code": "DN32-IMVIH"}, {"id": 33, "name": "أحمد فقيه", "code": "DN33-CWI64"}, {"id": 34, "name": "محمد حربه", "code": "DN34-CIYHE"}, {"id": 35, "name": "علي حربه", "code": "DN35-7UR23"}, {"id": 36, "name": "إياد الحربي", "code": "DN36-GDPPQ"}, {"id": 37, "name": "إبراهيم لافا", "code": "DN37-0Y9DO"}, {"id": 38, "name": "نواف باطهف", "code": "DN38-M5IGQ"}];

/* ---------------- storage helpers ---------------- */
async function getAttendanceMap(){
  try{
    const r = await window.storage.get(EVENT_KEY, true);
    return r ? JSON.parse(r.value) : {};
  }catch(e){ return {}; }
}
async function saveAttendanceMap(map){
  try{
    await window.storage.set(EVENT_KEY, JSON.stringify(map), true);
    return true;
  }catch(e){ return false; }
}

/* ---------------- tabs ---------------- */
document.querySelectorAll('.tab').forEach(btn=>{
  btn.addEventListener('click', ()=>{
    document.querySelectorAll('.tab').forEach(b=>b.classList.remove('active'));
    document.querySelectorAll('.view').forEach(v=>v.classList.remove('active'));
    btn.classList.add('active');
    document.getElementById('view-'+btn.dataset.view).classList.add('active');
    if(btn.dataset.view === 'attendance') renderAttendance();
  });
});

/* ---------------- render cards ---------------- */
const grid = document.getElementById('cardsGrid');
GUESTS.forEach(g=>{
  const frame = document.createElement('div');
  frame.className = 'page-frame';
  const card = document.createElement('div');
  card.className = 'card';
  card.innerHTML = `
    <div class="eyebrow">دعوة خاصة</div>
    <div class="title">تدشين شعار أسرة ذو النورين</div>
    <div class="subtitle">تدشين الشعار الرسمي للأسرة</div>
    <hr>
    <div class="to">الدعوة موجّهة إلى</div>
    <div class="name">${g.name}</div>
    <div class="details">
      <div><b>المكان:</b> البدروم</div>
      <div><b>التاريخ:</b> الثلاثاء، 25 أغسطس 2026</div>
      <div><b>الوقت:</b> بعد صلاة العشاء</div>
    </div>
    <div class="qr-box" id="qr-${g.id}"></div>
    <div class="code mono">${g.code}</div>
    <div class="single-use">باركود شخصي — يعمل مرة واحدة فقط</div>
  `;
  frame.appendChild(card);
  grid.appendChild(frame);
  new QRCode(document.getElementById('qr-'+g.id), {
    text: g.code, width: 150, height: 150,
    colorDark:"#000000", colorLight:"#ffffff",
    correctLevel: QRCode.CorrectLevel.M
  });
});

/* ---------------- scan / check-in ---------------- */
const video = document.getElementById('video');
const camBtn = document.getElementById('camBtn');
const reticle = document.getElementById('reticle');
const placeholder = document.getElementById('scanPlaceholder');
const resultBox = document.getElementById('scanResult');
let stream = null, scanning = false;
const canvas = document.createElement('canvas');
const ctx = canvas.getContext('2d');

camBtn.addEventListener('click', async ()=>{
  if(scanning){ stopCamera(); return; }
  try{
    stream = await navigator.mediaDevices.getUserMedia({ video:{ facingMode:'environment' } });
    video.srcObject = stream;
    await video.play();
    placeholder.style.display = 'none';
    reticle.style.display = 'block';
    camBtn.textContent = 'إيقاف الكاميرا';
    scanning = true;
    requestAnimationFrame(scanLoop);
  }catch(e){
    setResult('err', 'تعذّر الوصول إلى الكاميرا. استخدم الإدخال اليدوي بالأسفل.');
  }
});

function stopCamera(){
  scanning = false;
  if(stream){ stream.getTracks().forEach(t=>t.stop()); }
  placeholder.style.display = 'flex';
  reticle.style.display = 'none';
  camBtn.textContent = 'تشغيل الكاميرا';
}

function scanLoop(){
  if(!scanning) return;
  if(video.readyState === video.HAVE_ENOUGH_DATA){
    canvas.width = video.videoWidth;
    canvas.height = video.videoHeight;
    ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
    const imgData = ctx.getImageData(0, 0, canvas.width, canvas.height);
    const code = jsQR(imgData.data, imgData.width, imgData.height);
    if(code && code.data){
      handleScan(code.data.trim());
      return;
    }
  }
  requestAnimationFrame(scanLoop);
}

document.getElementById('manualBtn').addEventListener('click', ()=>{
  const v = document.getElementById('manualCode').value.trim();
  if(v) handleScan(v.toUpperCase());
});
document.getElementById('manualCode').addEventListener('keydown', (e)=>{
  if(e.key === 'Enter') document.getElementById('manualBtn').click();
});

function setResult(kind, text){
  resultBox.className = 'result ' + kind;
  resultBox.textContent = text;
}

async function handleScan(code){
  const guest = GUESTS.find(g => g.code === code);
  if(!guest){
    setResult('err', 'الكود غير معروف: ' + code);
    resumeScanSoon();
    return;
  }
  const map = await getAttendanceMap();
  const entry = map[code];
  if(entry && entry.used){
    const t = new Date(entry.ts).toLocaleTimeString('ar-SA', {hour:'2-digit', minute:'2-digit'});
    setResult('warn', 'تم استخدام هذا الباركود مسبقًا — ' + guest.name + ' (الساعة ' + t + ')');
  } else {
    map[code] = { used:true, name:guest.name, ts:new Date().toISOString() };
    await saveAttendanceMap(map);
    setResult('ok', '✓ تم تسجيل الدخول — ' + guest.name);
  }
  document.getElementById('manualCode').value = '';
  resumeScanSoon();
}

function resumeScanSoon(){
  setTimeout(()=>{ if(scanning) requestAnimationFrame(scanLoop); }, 1500);
}

/* ---------------- attendance list ---------------- */
async function renderAttendance(){
  const map = await getAttendanceMap();
  const body = document.getElementById('attBody');
  const search = document.getElementById('searchInput').value.trim();
  body.innerHTML = '';
  let count = 0;
  GUESTS.forEach(g=>{
    if(search && !g.name.includes(search)) return;
    const entry = map[g.code];
    if(entry && entry.used) count++;
    const tr = document.createElement('tr');
    const t = entry && entry.used ? new Date(entry.ts).toLocaleTimeString('ar-SA', {hour:'2-digit', minute:'2-digit'}) : '—';
    tr.innerHTML = `
      <td>${g.name}</td>
      <td>${entry && entry.used ? '<span class="pill yes">حضر</span>' : '<span class="pill no">لم يحضر</span>'}</td>
      <td class="ts">${t}</td>
    `;
    body.appendChild(tr);
  });
  const total = GUESTS.length;
  const allChecked = GUESTS.filter(g=>map[g.code] && map[g.code].used).length;
  document.getElementById('attCount').textContent = allChecked + ' / ' + total;
  document.getElementById('attBar').style.width = Math.round(allChecked/total*100) + '%';
}
document.getElementById('refreshBtn').addEventListener('click', renderAttendance);
document.getElementById('searchInput').addEventListener('input', renderAttendance);

document.getElementById('resetBtn').addEventListener('click', async ()=>{
  if(!confirm('سيتم مسح سجل الحضور بالكامل لجميع المدعوين. هل أنت متأكد؟')) return;
  await saveAttendanceMap({});
  renderAttendance();
});
</script>
</body>
</html>
