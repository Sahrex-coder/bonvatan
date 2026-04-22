# bonvatan
CAPTURE Correction
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CaptureVault</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Noto+Sans+KR:wght@300;400;500&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0a;
    --surface: #111111;
    --surface2: #1a1a1a;
    --border: #222222;
    --accent: #d4f060;
    --accent2: #60c4f0;
    --text: #f0f0f0;
    --muted: #666;
    --danger: #f06060;

    --cat-경제: #f0c060;
    --cat-주식: #60f0a0;
    --cat-영감: #f060c0;
    --cat-AI: #60c4f0;
    --cat-디자인예술: #c060f0;
    --cat-기타: #aaaaaa;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Noto Sans KR', sans-serif;
    font-weight: 300;
    min-height: 100vh;
  }

  /* HEADER */
  header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(10,10,10,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
    padding: 0 24px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 56px;
  }

  .logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 24px;
    letter-spacing: 3px;
    color: var(--accent);
  }

  .logo span {
    color: var(--muted);
    font-size: 13px;
    font-family: 'DM Mono', monospace;
    letter-spacing: 1px;
    margin-left: 10px;
    vertical-align: middle;
  }

  .header-right {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .api-status {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--muted);
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--accent);
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.3; }
  }

  /* API KEY SETUP */
  .setup-banner {
    background: linear-gradient(135deg, #1a1a00, #111);
    border: 1px solid #333300;
    margin: 20px 24px;
    padding: 20px 24px;
    border-radius: 8px;
    display: flex;
    align-items: center;
    gap: 16px;
    flex-wrap: wrap;
  }

  .setup-banner.hidden { display: none; }

  .setup-banner p {
    font-size: 13px;
    color: #ccc;
    flex: 1;
    min-width: 200px;
  }

  .setup-banner p strong { color: var(--accent); }

  .setup-input-row {
    display: flex;
    gap: 8px;
    flex: 2;
    min-width: 300px;
  }

  input[type="password"], input[type="text"] {
    background: var(--surface2);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 8px 12px;
    border-radius: 4px;
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    flex: 1;
    outline: none;
    transition: border-color 0.2s;
  }

  input:focus { border-color: var(--accent); }

  btn, .btn {
    display: inline-block;
    cursor: pointer;
    border: none;
    border-radius: 4px;
    font-family: 'Noto Sans KR', sans-serif;
    font-size: 13px;
    transition: all 0.15s;
  }

  .btn-accent {
    background: var(--accent);
    color: #000;
    padding: 8px 16px;
    font-weight: 500;
  }

  .btn-accent:hover { background: #c8e850; }

  .btn-ghost {
    background: transparent;
    color: var(--muted);
    border: 1px solid var(--border);
    padding: 7px 14px;
  }

  .btn-ghost:hover { border-color: var(--text); color: var(--text); }

  /* MAIN LAYOUT */
  .main {
    max-width: 1200px;
    margin: 0 auto;
    padding: 24px;
  }

  /* FILTER BAR */
  .filter-bar {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 24px;
    align-items: center;
  }

  .filter-label {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--muted);
    letter-spacing: 1px;
    text-transform: uppercase;
    margin-right: 4px;
  }

  .cat-pill {
    padding: 5px 14px;
    border-radius: 20px;
    font-size: 12px;
    cursor: pointer;
    border: 1px solid transparent;
    transition: all 0.15s;
    background: var(--surface2);
    color: var(--muted);
  }

  .cat-pill:hover { color: var(--text); }

  .cat-pill.active {
    color: #000;
    font-weight: 500;
  }

  .cat-pill[data-cat="전체"].active { background: var(--text); border-color: var(--text); color: #000; }
  .cat-pill[data-cat="경제"].active { background: var(--cat-경제); border-color: var(--cat-경제); }
  .cat-pill[data-cat="주식"].active { background: var(--cat-주식); border-color: var(--cat-주식); }
  .cat-pill[data-cat="영감"].active { background: var(--cat-영감); border-color: var(--cat-영감); }
  .cat-pill[data-cat="AI"].active { background: var(--cat-AI); border-color: var(--cat-AI); }
  .cat-pill[data-cat="디자인&예술"].active { background: var(--cat-디자인예술); border-color: var(--cat-디자인예술); }
  .cat-pill[data-cat="기타"].active { background: var(--cat-기타); border-color: var(--cat-기타); }

  .count-badge {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--muted);
    margin-left: auto;
  }

  /* UPLOAD ZONE */
  .upload-zone {
    border: 1.5px dashed var(--border);
    border-radius: 12px;
    padding: 40px;
    text-align: center;
    margin-bottom: 32px;
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
  }

  .upload-zone:hover, .upload-zone.drag-over {
    border-color: var(--accent);
    background: rgba(212, 240, 96, 0.03);
  }

  .upload-zone input[type="file"] {
    position: absolute;
    inset: 0;
    opacity: 0;
    cursor: pointer;
    width: 100%;
    height: 100%;
  }

  .upload-icon {
    font-size: 36px;
    margin-bottom: 12px;
    opacity: 0.5;
  }

  .upload-zone h3 {
    font-size: 16px;
    font-weight: 400;
    margin-bottom: 6px;
  }

  .upload-zone p {
    font-size: 12px;
    color: var(--muted);
  }

  /* PROGRESS */
  .progress-bar {
    display: none;
    margin-bottom: 24px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 16px 20px;
  }

  .progress-bar.visible { display: block; }

  .progress-header {
    display: flex;
    justify-content: space-between;
    font-size: 12px;
    color: var(--muted);
    margin-bottom: 10px;
    font-family: 'DM Mono', monospace;
  }

  .progress-track {
    height: 3px;
    background: var(--border);
    border-radius: 2px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: var(--accent);
    border-radius: 2px;
    transition: width 0.3s ease;
    width: 0%;
  }

  /* GRID */
  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 16px;
  }

  /* CARD */
  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    overflow: hidden;
    transition: all 0.2s;
    animation: fadeUp 0.3s ease both;
    cursor: pointer;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(12px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .card:hover {
    border-color: #333;
    transform: translateY(-2px);
    box-shadow: 0 8px 24px rgba(0,0,0,0.4);
  }

  .card-img {
    width: 100%;
    aspect-ratio: 9/16;
    object-fit: cover;
    display: block;
    background: var(--surface2);
  }

  .card-body {
    padding: 12px;
  }

  .card-cat {
    display: inline-block;
    font-size: 10px;
    font-family: 'DM Mono', monospace;
    letter-spacing: 0.5px;
    padding: 2px 8px;
    border-radius: 3px;
    margin-bottom: 8px;
    font-weight: 500;
  }

  .card-cat[data-cat="경제"] { background: rgba(240,192,96,0.15); color: var(--cat-경제); }
  .card-cat[data-cat="주식"] { background: rgba(96,240,160,0.15); color: var(--cat-주식); }
  .card-cat[data-cat="영감"] { background: rgba(240,96,192,0.15); color: var(--cat-영감); }
  .card-cat[data-cat="AI"] { background: rgba(96,196,240,0.15); color: var(--cat-AI); }
  .card-cat[data-cat="디자인&예술"] { background: rgba(192,96,240,0.15); color: var(--cat-디자인예술); }
  .card-cat[data-cat="기타"] { background: rgba(170,170,170,0.15); color: var(--cat-기타); }

  .card-summary {
    font-size: 12px;
    color: #aaa;
    line-height: 1.5;
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }

  .card-date {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    color: var(--muted);
    margin-top: 8px;
  }

  .card-del {
    float: right;
    color: var(--muted);
    font-size: 14px;
    background: none;
    border: none;
    cursor: pointer;
    line-height: 1;
    padding: 0;
  }

  .card-del:hover { color: var(--danger); }

  /* MODAL */
  .modal-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.85);
    z-index: 200;
    align-items: center;
    justify-content: center;
    padding: 24px;
    backdrop-filter: blur(4px);
  }

  .modal-overlay.open { display: flex; }

  .modal {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    max-width: 800px;
    width: 100%;
    max-height: 90vh;
    overflow-y: auto;
    display: flex;
    gap: 0;
  }

  .modal-img {
    width: 45%;
    min-width: 200px;
    object-fit: contain;
    background: #000;
    border-radius: 12px 0 0 12px;
  }

  .modal-info {
    flex: 1;
    padding: 28px;
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .modal-cat { font-size: 12px; font-family: 'DM Mono', monospace; }
  .modal-summary { font-size: 14px; color: #ccc; line-height: 1.7; }
  .modal-keywords { display: flex; flex-wrap: wrap; gap: 6px; }

  .kw {
    font-size: 11px;
    font-family: 'DM Mono', monospace;
    background: var(--surface2);
    border: 1px solid var(--border);
    padding: 3px 8px;
    border-radius: 3px;
    color: var(--muted);
  }

  .modal-close {
    position: absolute;
    top: 16px;
    right: 16px;
    background: var(--surface2);
    border: 1px solid var(--border);
    color: var(--text);
    width: 32px;
    height: 32px;
    border-radius: 50%;
    font-size: 18px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .modal-overlay { position: relative; }

  /* EMPTY STATE */
  .empty {
    text-align: center;
    padding: 80px 20px;
    color: var(--muted);
  }

  .empty-icon { font-size: 48px; margin-bottom: 16px; opacity: 0.3; }
  .empty p { font-size: 14px; }

  /* TOAST */
  .toast {
    position: fixed;
    bottom: 24px;
    right: 24px;
    background: var(--surface2);
    border: 1px solid var(--border);
    padding: 12px 20px;
    border-radius: 6px;
    font-size: 13px;
    z-index: 300;
    opacity: 0;
    transform: translateY(8px);
    transition: all 0.2s;
    pointer-events: none;
  }

  .toast.show { opacity: 1; transform: translateY(0); }
  .toast.error { border-color: var(--danger); color: var(--danger); }
  .toast.success { border-color: var(--accent); color: var(--accent); }

  @media (max-width: 600px) {
    .modal { flex-direction: column; }
    .modal-img { width: 100%; border-radius: 12px 12px 0 0; max-height: 280px; }
    .setup-input-row { min-width: 100%; }
  }
</style>
</head>
<body>

<header>
  <div class="logo">CAPTUREVAULT <span>by Claude Vision</span></div>
  <div class="header-right">
    <div class="api-status" id="apiStatus">
      <div class="dot" style="background:var(--muted)"></div>
      <span>API 미연결</span>
    </div>
  </div>
</header>

<!-- API KEY SETUP -->
<div class="setup-banner" id="setupBanner">
  <p>🔑 <strong>Claude API Key</strong>를 입력하면 이미지를 자동으로 분류해드려요.<br>
  키는 브라우저에만 저장되며 외부로 전송되지 않습니다.</p>
  <div class="setup-input-row">
    <input type="password" id="apiKeyInput" placeholder="sk-ant-api03-..." />
    <button class="btn btn-accent" onclick="saveApiKey()">저장</button>
  </div>
</div>

<div class="main">

  <!-- FILTER -->
  <div class="filter-bar">
    <span class="filter-label">필터</span>
    <div class="cat-pill active" data-cat="전체" onclick="setFilter('전체')">전체</div>
    <div class="cat-pill" data-cat="경제" onclick="setFilter('경제')">경제</div>
    <div class="cat-pill" data-cat="주식" onclick="setFilter('주식')">주식</div>
    <div class="cat-pill" data-cat="영감" onclick="setFilter('영감')">영감</div>
    <div class="cat-pill" data-cat="AI" onclick="setFilter('AI')">AI</div>
    <div class="cat-pill" data-cat="디자인&예술" onclick="setFilter('디자인&예술')">디자인&예술</div>
    <div class="cat-pill" data-cat="기타" onclick="setFilter('기타')">기타</div>
    <span class="count-badge" id="countBadge">0장</span>
  </div>

  <!-- UPLOAD -->
  <div class="upload-zone" id="uploadZone">
    <input type="file" id="fileInput" multiple accept="image/*" onchange="handleFiles(this.files)" />
    <div class="upload-icon">📸</div>
    <h3>캡처 이미지를 여기에 끌어다 놓거나 클릭해서 업로드</h3>
    <p>PNG, JPG, WEBP · 여러 장 한번에 가능</p>
  </div>

  <!-- PROGRESS -->
  <div class="progress-bar" id="progressBar">
    <div class="progress-header">
      <span id="progressText">분석 중...</span>
      <span id="progressCount">0 / 0</span>
    </div>
    <div class="progress-track">
      <div class="progress-fill" id="progressFill"></div>
    </div>
  </div>

  <!-- GRID -->
  <div class="grid" id="grid"></div>

  <!-- EMPTY -->
  <div class="empty" id="emptyState">
    <div class="empty-icon">🗂</div>
    <p>아직 저장된 캡처가 없어요.<br>위에서 이미지를 업로드해보세요.</p>
  </div>

</div>

<!-- MODAL -->
<div class="modal-overlay" id="modalOverlay" onclick="closeModal(event)">
  <div class="modal" id="modal">
    <img class="modal-img" id="modalImg" src="" alt="" />
    <div class="modal-info">
      <div>
        <div class="card-cat modal-cat" id="modalCat" data-cat=""></div>
      </div>
      <div class="modal-summary" id="modalSummary"></div>
      <div class="modal-keywords" id="modalKeywords"></div>
      <div class="card-date" id="modalDate"></div>
    </div>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
const CATEGORIES = ['경제','주식','영감','AI','디자인&예술','기타'];
let items = JSON.parse(localStorage.getItem('cv_items') || '[]');
let currentFilter = '전체';
let apiKey = localStorage.getItem('cv_apikey') || '';

// INIT
function init() {
  if (apiKey) {
    document.getElementById('setupBanner').classList.add('hidden');
    document.getElementById('apiStatus').innerHTML = '<div class="dot"></div><span>API 연결됨</span>';
  }
  renderGrid();
  setupDrag();
}

function saveApiKey() {
  const val = document.getElementById('apiKeyInput').value.trim();
  if (!val.startsWith('sk-ant')) { showToast('올바른 API 키를 입력해주세요.', 'error'); return; }
  apiKey = val;
  localStorage.setItem('cv_apikey', val);
  document.getElementById('setupBanner').classList.add('hidden');
  document.getElementById('apiStatus').innerHTML = '<div class="dot"></div><span>API 연결됨</span>';
  showToast('API 키 저장 완료!', 'success');
}

function setupDrag() {
  const zone = document.getElementById('uploadZone');
  zone.addEventListener('dragover', e => { e.preventDefault(); zone.classList.add('drag-over'); });
  zone.addEventListener('dragleave', () => zone.classList.remove('drag-over'));
  zone.addEventListener('drop', e => {
    e.preventDefault();
    zone.classList.remove('drag-over');
    handleFiles(e.dataTransfer.files);
  });
}

async function handleFiles(files) {
  if (!files.length) return;
  const arr = Array.from(files);

  const pb = document.getElementById('progressBar');
  pb.classList.add('visible');
  document.getElementById('progressCount').textContent = `0 / ${arr.length}`;

  for (let i = 0; i < arr.length; i++) {
    document.getElementById('progressText').textContent = `${arr[i].name} 분석 중...`;
    document.getElementById('progressFill').style.width = `${(i / arr.length) * 100}%`;
    document.getElementById('progressCount').textContent = `${i} / ${arr.length}`;

    try {
      const b64 = await fileToBase64(arr[i]);
      let result;
      if (apiKey) {
        result = await analyzeWithClaude(b64, arr[i].type);
      } else {
        result = mockAnalyze();
      }

      const item = {
        id: Date.now() + i,
        src: b64,
        category: result.category,
        summary: result.summary,
        keywords: result.keywords,
        date: new Date().toLocaleDateString('ko-KR', { year:'numeric', month:'short', day:'numeric' })
      };

      items.unshift(item);
      saveItems();
      renderGrid();
    } catch(e) {
      showToast(`${arr[i].name} 처리 실패`, 'error');
    }
  }

  document.getElementById('progressFill').style.width = '100%';
  document.getElementById('progressCount').textContent = `${arr.length} / ${arr.length}`;
  setTimeout(() => pb.classList.remove('visible'), 1000);
  showToast(`${arr.length}장 분류 완료!`, 'success');
}

function fileToBase64(file) {
  return new Promise((res, rej) => {
    const r = new FileReader();
    r.onload = () => res(r.result);
    r.onerror = rej;
    r.readAsDataURL(file);
  });
}

async function analyzeWithClaude(dataUrl, mimeType) {
  const base64Data = dataUrl.split(',')[1];
  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': apiKey,
      'anthropic-version': '2023-06-01',
      'anthropic-dangerous-direct-browser-access': 'true'
    },
    body: JSON.stringify({
      model: 'claude-opus-4-5',
      max_tokens: 400,
      messages: [{
        role: 'user',
        content: [
          {
            type: 'image',
            source: { type: 'base64', media_type: mimeType || 'image/jpeg', data: base64Data }
          },
          {
            type: 'text',
            text: `이 스크린샷/이미지를 분석해서 JSON만 반환하세요. 다른 말 없이 JSON만.

카테고리는 반드시 아래 중 하나:
경제 | 주식 | 영감 | AI | 디자인&예술 | 기타

형식:
{"category":"카테고리","summary":"2~3문장 요약 (한국어)","keywords":["키워드1","키워드2","키워드3"]}`
          }
        ]
      }]
    })
  });

  const data = await response.json();
  const text = data.content[0].text.trim();
  const clean = text.replace(/```json|```/g, '').trim();
  return JSON.parse(clean);
}

function mockAnalyze() {
  const cats = CATEGORIES;
  const cat = cats[Math.floor(Math.random() * cats.length)];
  return {
    category: cat,
    summary: 'API 키 없이 테스트 중입니다. 실제 Claude API를 연결하면 이미지 내용을 분석해 요약해드려요.',
    keywords: ['테스트', '샘플', cat]
  };
}

function setFilter(cat) {
  currentFilter = cat;
  document.querySelectorAll('.cat-pill').forEach(p => {
    p.classList.toggle('active', p.dataset.cat === cat);
  });
  renderGrid();
}

function renderGrid() {
  const filtered = currentFilter === '전체' ? items : items.filter(i => i.category === currentFilter);
  const grid = document.getElementById('grid');
  const empty = document.getElementById('emptyState');

  document.getElementById('countBadge').textContent = `${filtered.length}장`;

  if (!filtered.length) {
    grid.innerHTML = '';
    empty.style.display = 'block';
    return;
  }

  empty.style.display = 'none';
  grid.innerHTML = filtered.map((item, idx) => `
    <div class="card" style="animation-delay:${idx * 0.04}s" onclick="openModal('${item.id}')">
      <img class="card-img" src="${item.src}" alt="" loading="lazy" />
      <div class="card-body">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <span class="card-cat" data-cat="${item.category}">${item.category}</span>
          <button class="card-del" onclick="deleteItem(event, '${item.id}')">×</button>
        </div>
        <div class="card-summary">${item.summary}</div>
        <div class="card-date">${item.date}</div>
      </div>
    </div>
  `).join('');
}

function openModal(id) {
  const item = items.find(i => String(i.id) === String(id));
  if (!item) return;
  document.getElementById('modalImg').src = item.src;
  const catEl = document.getElementById('modalCat');
  catEl.textContent = item.category;
  catEl.setAttribute('data-cat', item.category);
  document.getElementById('modalSummary').textContent = item.summary;
  document.getElementById('modalKeywords').innerHTML = (item.keywords || []).map(k => `<span class="kw">${k}</span>`).join('');
  document.getElementById('modalDate').textContent = item.date;
  document.getElementById('modalOverlay').classList.add('open');
}

function closeModal(e) {
  if (e.target === document.getElementById('modalOverlay')) {
    document.getElementById('modalOverlay').classList.remove('open');
  }
}

function deleteItem(e, id) {
  e.stopPropagation();
  if (!confirm('이 캡처를 삭제할까요?')) return;
  items = items.filter(i => String(i.id) !== String(id));
  saveItems();
  renderGrid();
}

function saveItems() {
  try { localStorage.setItem('cv_items', JSON.stringify(items)); } catch(e) {}
}

function showToast(msg, type='') {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.className = 'toast show' + (type ? ' ' + type : '');
  setTimeout(() => t.className = 'toast', 2800);
}

document.addEventListener('keydown', e => {
  if (e.key === 'Escape') document.getElementById('modalOverlay').classList.remove('open');
});

init();
</script>
</body>
</html>
