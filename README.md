<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>内装工事 案件進捗管理</title>
<style>
  :root {
    --primary: #2563eb; --primary-light: #dbeafe;
    --success: #16a34a; --success-light: #dcfce7;
    --warning: #d97706; --danger: #dc2626; --danger-light: #fee2e2;
    --gray-50: #f9fafb; --gray-100: #f3f4f6; --gray-200: #e5e7eb;
    --gray-300: #d1d5db; --gray-400: #9ca3af; --gray-500: #6b7280;
    --gray-600: #4b5563; --gray-700: #374151; --gray-800: #1f2937; --gray-900: #111827;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Hiragino Kaku Gothic ProN', 'Yu Gothic', sans-serif; background: var(--gray-50); color: var(--gray-800); min-height: 100vh; }

  /* Header */
  .header { background: var(--primary); color: white; padding: 16px 24px; display: flex; align-items: center; justify-content: space-between; box-shadow: 0 2px 8px rgba(0,0,0,0.15); position: sticky; top: 0; z-index: 100; }
  .header-title { font-size: 18px; font-weight: 700; }
  .header-sub { font-size: 12px; opacity: 0.8; margin-top: 2px; }
  .btn { padding: 8px 16px; border-radius: 8px; border: none; cursor: pointer; font-size: 13px; font-weight: 600; transition: all 0.15s; }
  .btn-white { background: white; color: var(--primary); }
  .btn-white:hover { background: var(--primary-light); }
  .btn-primary { background: var(--primary); color: white; }
  .btn-primary:hover { background: #1d4ed8; }
  .btn-success { background: var(--success); color: white; }
  .btn-success:hover { background: #15803d; }
  .btn-danger { background: var(--danger); color: white; }
  .btn-danger:hover { background: #b91c1c; }
  .btn-gray { background: var(--gray-200); color: var(--gray-700); }
  .btn-gray:hover { background: var(--gray-300); }

  /* Stats bar */
  .stats-bar { background: white; padding: 14px 24px; display: flex; gap: 20px; border-bottom: 1px solid var(--gray-200); overflow-x: auto; flex-wrap: nowrap; }
  .stat-item { text-align: center; min-width: 80px; flex-shrink: 0; }
  .stat-num { font-size: 21px; font-weight: 700; color: var(--primary); }
  .stat-label { font-size: 11px; color: var(--gray-500); margin-top: 2px; }

  /* Filter / View bar */
  .filter-bar { padding: 10px 24px; background: white; border-bottom: 1px solid var(--gray-200); display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
  .filter-btn { padding: 5px 14px; border-radius: 20px; border: 1px solid var(--gray-300); background: white; cursor: pointer; font-size: 13px; color: var(--gray-600); transition: all 0.15s; }
  .filter-btn.active { background: var(--primary); color: white; border-color: var(--primary); }
  .view-btn { padding: 6px 14px; border-radius: 8px; border: 1px solid var(--gray-300); background: white; cursor: pointer; font-size: 13px; color: var(--gray-600); font-weight: 600; }
  .view-btn.active { background: var(--gray-800); color: white; border-color: var(--gray-800); }
  .search-input { padding: 6px 12px; border: 1px solid var(--gray-300); border-radius: 8px; font-size: 13px; outline: none; min-width: 180px; }
  .search-input:focus { border-color: var(--primary); }
  .spacer { flex: 1; }

  /* Card list */
  .list-container { padding: 20px 24px; display: flex; flex-direction: column; gap: 12px; }
  .card { background: white; border-radius: 12px; border: 1px solid var(--gray-200); overflow: hidden; cursor: pointer; transition: all 0.15s; box-shadow: 0 1px 3px rgba(0,0,0,0.05); }
  .card:hover { box-shadow: 0 4px 12px rgba(0,0,0,0.1); transform: translateY(-1px); }
  .card-header { padding: 14px 18px; display: flex; align-items: flex-start; justify-content: space-between; gap: 12px; }
  .card-title { font-size: 15px; font-weight: 700; color: var(--gray-900); }
  .card-sub { font-size: 12px; color: var(--gray-500); margin-top: 3px; }
  .card-body { padding: 0 18px 14px; }
  .progress-row { display: flex; align-items: center; gap: 10px; margin-bottom: 10px; }
  .progress-bar-wrap { flex: 1; background: var(--gray-200); border-radius: 100px; height: 8px; overflow: hidden; }
  .progress-bar-fill { height: 100%; border-radius: 100px; transition: width 0.4s ease; }
  .progress-pct { font-size: 13px; font-weight: 700; min-width: 38px; text-align: right; }
  .step-dots { display: flex; gap: 4px; flex-wrap: wrap; margin-bottom: 10px; }
  .step-dot { width: 22px; height: 22px; border-radius: 50%; border: 2px solid var(--gray-300); display: flex; align-items: center; justify-content: center; font-size: 10px; color: var(--gray-400); }
  .step-dot.done { background: var(--success); border-color: var(--success); color: white; }
  .step-dot.current { border-color: var(--primary); color: var(--primary); font-weight: 700; }
  .card-meta { display: flex; gap: 14px; flex-wrap: wrap; }
  .meta-item { font-size: 11px; color: var(--gray-500); }
  .meta-item span { font-weight: 600; color: var(--gray-800); }
  .badge { display: inline-flex; align-items: center; padding: 3px 10px; border-radius: 100px; font-size: 11px; font-weight: 600; white-space: nowrap; }
  .badge-todo { background: var(--gray-100); color: var(--gray-600); }
  .badge-progress { background: var(--primary-light); color: var(--primary); }
  .badge-done { background: var(--success-light); color: var(--success); }

  /* ===== TABLE VIEW ===== */
  .table-container { padding: 20px 24px; }
  .table-toolbar { display: flex; align-items: center; justify-content: space-between; margin-bottom: 14px; }
  .table-toolbar-title { font-size: 14px; font-weight: 700; color: var(--gray-700); }
  .print-table { width: 100%; border-collapse: collapse; font-size: 13px; background: white; border-radius: 12px; overflow: hidden; box-shadow: 0 1px 4px rgba(0,0,0,0.08); }
  .print-table thead tr { background: var(--gray-800); color: white; }
  .print-table thead th { padding: 11px 12px; text-align: left; font-size: 12px; font-weight: 600; white-space: nowrap; }
  .print-table thead th.num { text-align: center; }
  .print-table thead th.right { text-align: right; }
  .print-table tbody tr { border-bottom: 1px solid var(--gray-200); }
  .print-table tbody tr:hover { background: var(--gray-50); }
  .print-table tbody td { padding: 10px 12px; vertical-align: middle; }
  .print-table tbody td.num { text-align: center; color: var(--gray-500); font-size: 12px; }
  .print-table tbody td.right { text-align: right; font-variant-numeric: tabular-nums; }
  .print-table tfoot tr { background: var(--gray-100); font-weight: 700; border-top: 2px solid var(--gray-300); }
  .print-table tfoot td { padding: 11px 12px; font-size: 13px; }
  .print-table tfoot td.right { text-align: right; color: var(--primary); font-size: 14px; }
  .print-table tfoot td.profit { color: #7c3aed; }
  .tbl-property { font-weight: 600; color: var(--gray-900); }
  .tbl-owner { font-size: 12px; color: var(--gray-600); }
  .tbl-pct-bar { display: flex; align-items: center; gap: 6px; }
  .tbl-pct-wrap { width: 60px; background: var(--gray-200); border-radius: 100px; height: 6px; overflow: hidden; }
  .tbl-pct-fill { height: 100%; border-radius: 100px; }
  .tbl-pct-num { font-size: 12px; font-weight: 700; min-width: 32px; }

  /* Modal */
  .modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.4); z-index: 200; display: flex; align-items: flex-start; justify-content: center; padding: 20px; overflow-y: auto; }
  .modal-overlay.hidden { display: none; }
  .modal { background: white; border-radius: 16px; width: 100%; max-width: 680px; overflow: hidden; box-shadow: 0 20px 60px rgba(0,0,0,0.2); }
  .modal-header { padding: 20px 24px; background: var(--primary); color: white; display: flex; align-items: center; justify-content: space-between; }
  .modal-header h2 { font-size: 17px; font-weight: 700; }
  .modal-close { background: none; border: none; color: white; cursor: pointer; font-size: 22px; line-height: 1; opacity: 0.8; }
  .modal-close:hover { opacity: 1; }
  .modal-body { padding: 24px; }
  .modal-footer { padding: 16px 24px; background: var(--gray-50); border-top: 1px solid var(--gray-200); display: flex; gap: 10px; justify-content: flex-end; }
  .info-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 20px; }
  .info-field { display: flex; flex-direction: column; gap: 5px; }
  .info-field.full { grid-column: 1 / -1; }
  .info-label { font-size: 11px; color: var(--gray-500); font-weight: 700; text-transform: uppercase; letter-spacing: 0.05em; }
  .info-value { font-size: 14px; color: var(--gray-900); font-weight: 500; white-space: pre-wrap; word-break: break-all; }
  .info-input { padding: 9px 12px; border: 1px solid var(--gray-300); border-radius: 8px; font-size: 14px; outline: none; width: 100%; font-family: inherit; }
  .info-input:focus { border-color: var(--primary); box-shadow: 0 0 0 3px rgba(37,99,235,0.1); }
  textarea.info-input { resize: vertical; min-height: 80px; }
  .steps-section { margin-bottom: 24px; }
  .steps-title { font-size: 14px; font-weight: 700; color: var(--gray-800); margin-bottom: 10px; display: flex; align-items: center; gap: 10px; }
  .steps-list { display: flex; flex-direction: column; gap: 5px; }
  .step-item { display: flex; align-items: center; gap: 12px; padding: 10px 14px; border-radius: 10px; border: 1px solid var(--gray-200); cursor: pointer; transition: all 0.15s; user-select: none; }
  .step-item:hover { background: var(--gray-50); }
  .step-item.done { background: var(--success-light); border-color: #86efac; }
  .step-num { width: 26px; height: 26px; border-radius: 50%; background: var(--gray-200); display: flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 700; color: var(--gray-600); flex-shrink: 0; }
  .step-item.done .step-num { background: var(--success); color: white; }
  .step-name { flex: 1; font-size: 14px; font-weight: 500; }
  .step-item.done .step-name { color: var(--success); }
  .step-check { width: 20px; height: 20px; border: 2px solid var(--gray-300); border-radius: 5px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
  .step-item.done .step-check { background: var(--success); border-color: var(--success); }
  .step-check-mark { display: none; color: white; font-size: 13px; font-weight: 700; }
  .step-item.done .step-check-mark { display: block; }
  .section-divider { font-size: 11px; font-weight: 700; color: var(--gray-500); text-transform: uppercase; letter-spacing: 0.08em; padding: 10px 0 14px; border-top: 1px solid var(--gray-200); margin-top: 4px; }
  .empty-state { text-align: center; padding: 60px 24px; color: var(--gray-400); }
  .empty-state .icon { font-size: 48px; margin-bottom: 12px; }
  .empty-state p { font-size: 15px; }

  /* ===== PRINT ===== */
  @media print {
    @page { size: A4 landscape; margin: 12mm 14mm; }
    body { background: white; }
    .header, .stats-bar, .filter-bar, .table-toolbar, .modal-overlay { display: none !important; }
    .list-container { display: none !important; }
    .table-container { padding: 0; display: block !important; }
    .print-header { display: block !important; }
    .print-table { font-size: 11px; box-shadow: none; border: 1px solid #ccc; }
    .print-table thead th { font-size: 10px; padding: 6px 8px; }
    .print-table tbody td { padding: 6px 8px; }
    .print-table tfoot td { padding: 7px 8px; }
    .tbl-pct-wrap { width: 40px; }
    .no-print { display: none !important; }
  }
  .print-header { display: none; text-align: center; margin-bottom: 12px; }
  .print-header h2 { font-size: 16px; font-weight: 700; }
  .print-header p { font-size: 12px; color: #666; margin-top: 4px; }

  @media (max-width: 600px) {
    .list-container, .filter-bar, .stats-bar { padding: 10px 16px; }
    .table-container { padding: 12px 16px; overflow-x: auto; }
    .info-grid { grid-template-columns: 1fr; }
    .modal-overlay { padding: 0; align-items: flex-end; }
    .modal { border-radius: 16px 16px 0 0; max-height: 95vh; overflow-y: auto; }
  }
</style>
</head>
<body>

<div class="header">
  <div>
    <div class="header-title">🏠 内装工事 案件進捗管理</div>
    <div class="header-sub">賃貸物件リフォーム管理システム</div>
  </div>
  <button class="btn btn-white" onclick="openNewModal()">＋ 新規案件</button>
</div>

<div class="stats-bar" id="statsBar"></div>

<div class="filter-bar">
  <button class="filter-btn active" id="fAll" onclick="setFilter('all',this)">すべて</button>
  <button class="filter-btn" id="fInprog" onclick="setFilter('inprogress',this)">進行中</button>
  <button class="filter-btn" id="fDone" onclick="setFilter('completed',this)">完了</button>
  <input class="search-input" id="searchInput" type="text" placeholder="🔍 物件名・オーナーで検索..." oninput="renderCurrent()">
  <div class="spacer"></div>
  <button class="view-btn active" id="vCard" onclick="setView('card')">🃏 カード</button>
  <button class="view-btn" id="vTable" onclick="setView('table')">📋 一覧表</button>
</div>

<!-- Card view -->
<div id="cardView">
  <div class="list-container" id="listContainer"></div>
</div>

<!-- Table view -->
<div id="tableView" style="display:none">
  <div class="table-container">
    <div class="print-header" id="printHeader">
      <h2>内装工事 案件一覧</h2>
      <p id="printDate"></p>
    </div>
    <div class="table-toolbar no-print">
      <div class="table-toolbar-title" id="tableTitle"></div>
      <button class="btn btn-primary" onclick="printTable()">🖨 A4横で印刷</button>
    </div>
    <div style="overflow-x:auto">
      <table class="print-table" id="caseTable">
        <thead>
          <tr>
            <th class="num">No.</th>
            <th>物件名・住所</th>
            <th>オーナー・管理会社</th>
            <th>案件発生日</th>
            <th>初回現地調査日</th>
            <th>ステータス</th>
            <th>進捗</th>
            <th class="right">見積額</th>
            <th class="right">粗利</th>
          </tr>
        </thead>
        <tbody id="tableBody"></tbody>
        <tfoot id="tableFoot"></tfoot>
      </table>
    </div>
  </div>
</div>

<!-- Modal -->
<div class="modal-overlay hidden" id="modalOverlay" onclick="closeModal(event)">
  <div class="modal">
    <div class="modal-header">
      <h2 id="modalTitle">案件詳細</h2>
      <button class="modal-close" onclick="closeModalDirect()">✕</button>
    </div>
    <div class="modal-body" id="modalBody"></div>
    <div class="modal-footer" id="modalFooter"></div>
  </div>
</div>

<script>
const STEPS = ['受注','現地調査','見積作成','見積承認','工事準備','工事着工','工事完了','完了検査','保険申請','請求書発行','入金完了'];
let currentFilter = 'all';
let currentView = 'card';

function load() { try { return JSON.parse(localStorage.getItem('kojoCases')||'[]'); } catch(e) { return []; } }
function save(data) { localStorage.setItem('kojoCases', JSON.stringify(data)); }
function getPct(steps) { return Math.round(steps.filter(Boolean).length / STEPS.length * 100); }
function getStatus(c) { const p = getPct(c.steps); return p===100?'completed':p>0?'inprogress':'todo'; }
function fmtDate(d) { return d ? d.replace(/-/g,'/') : '—'; }
function fmtMoney(v) {
  if (!v) return '—';
  const n = parseInt(String(v).replace(/,/g,''));
  return isNaN(n) ? '—' : n.toLocaleString('ja-JP')+'円';
}
function rawNum(v) { return parseInt(String(v||'').replace(/,/g,''))||0; }
function moneyInput(id, val) {
  const display = val ? parseInt(String(val).replace(/,/g,'')).toLocaleString('ja-JP') : '';
  return `<input class="info-input" id="${id}" type="text" inputmode="numeric" value="${display}"
    oninput="this.value=this.value.replace(/[^0-9]/g,'').replace(/\\B(?=(\\d{3})+(?!\\d))/g,',')"
    placeholder="例：480,000">`;
}
function getRaw(id) { return (document.getElementById(id)?.value||'').replace(/,/g,''); }
function pctColor(p) { return p===100?'#16a34a':p>=60?'#2563eb':p>=30?'#d97706':'#9ca3af'; }
function badgeHtml(s) {
  return {completed:`<span class="badge badge-done">✅ 完了</span>`,inprogress:`<span class="badge badge-progress">🔄 進行中</span>`,todo:`<span class="badge badge-todo">📋 未着手</span>`}[s];
}

/* ---- Stats ---- */
function renderStats() {
  const data = load();
  const total = data.length;
  const done = data.filter(c=>getPct(c.steps)===100).length;
  const inprog = data.filter(c=>{const p=getPct(c.steps);return p>0&&p<100;}).length;
  const totalEst = data.reduce((s,c)=>s+rawNum(c.estimateAmount),0);
  const totalProfit = data.reduce((s,c)=>s+rawNum(c.grossProfit),0);
  document.getElementById('statsBar').innerHTML = `
    <div class="stat-item"><div class="stat-num">${total}</div><div class="stat-label">総案件数</div></div>
    <div class="stat-item"><div class="stat-num" style="color:#d97706">${inprog}</div><div class="stat-label">進行中</div></div>
    <div class="stat-item"><div class="stat-num" style="color:#16a34a">${done}</div><div class="stat-label">完了</div></div>
    <div class="stat-item"><div class="stat-num" style="color:#2563eb;font-size:17px">${totalEst>0?totalEst.toLocaleString('ja-JP')+'円':'—'}</div><div class="stat-label">総見積額</div></div>
    <div class="stat-item"><div class="stat-num" style="color:#7c3aed;font-size:17px">${totalProfit>0?totalProfit.toLocaleString('ja-JP')+'円':'—'}</div><div class="stat-label">粗利合計</div></div>
  `;
}

/* ---- View toggle ---- */
function setView(v) {
  currentView = v;
  document.getElementById('cardView').style.display = v==='card' ? '' : 'none';
  document.getElementById('tableView').style.display = v==='table' ? '' : 'none';
  document.getElementById('vCard').classList.toggle('active', v==='card');
  document.getElementById('vTable').classList.toggle('active', v==='table');
  renderCurrent();
}

function renderCurrent() {
  if (currentView==='card') renderList();
  else renderTable();
}

/* ---- Filter ---- */
function setFilter(f, el) {
  currentFilter = f;
  document.querySelectorAll('.filter-btn').forEach(b=>b.classList.remove('active'));
  el.classList.add('active');
  renderCurrent();
}

function getFiltered() {
  let data = load();
  const q = document.getElementById('searchInput').value.toLowerCase();
  if (q) data = data.filter(c=>(c.property||'').toLowerCase().includes(q)||(c.owner||'').toLowerCase().includes(q)||(c.memo||'').toLowerCase().includes(q));
  if (currentFilter!=='all') data = data.filter(c=>getStatus(c)===currentFilter);
  return data;
}

/* ---- Card view ---- */
function renderList() {
  const data = getFiltered();
  const el = document.getElementById('listContainer');
  if (!data.length) {
    el.innerHTML = `<div class="empty-state"><div class="icon">📋</div><p>${load().length===0?'案件がまだありません。右上の「＋ 新規案件」から登録してください。':'該当する案件はありません。'}</p></div>`;
    return;
  }
  el.innerHTML = data.map(c => {
    const pct=getPct(c.steps), color=pctColor(pct), nextStep=c.steps.indexOf(false);
    const dots = STEPS.map((s,i)=>{
      const cls=c.steps[i]?'done':(i===nextStep?'current':'');
      return `<div class="step-dot ${cls}" title="${s}">${c.steps[i]?'✓':i+1}</div>`;
    }).join('');
    return `
    <div class="card" onclick="openDetail('${c.id}')">
      <div class="card-header">
        <div><div class="card-title">${c.property||'（物件名未設定）'}</div><div class="card-sub">🏢 ${c.owner||'—'}</div></div>
        <div style="flex-shrink:0">${badgeHtml(getStatus(c))}</div>
      </div>
      <div class="card-body">
        <div class="progress-row">
          <div class="progress-bar-wrap"><div class="progress-bar-fill" style="width:${pct}%;background:${color}"></div></div>
          <div class="progress-pct" style="color:${color}">${pct}%</div>
        </div>
        <div class="step-dots">${dots}</div>
        <div class="card-meta">
          ${nextStep>=0?`<div class="meta-item">🔜 次: <span>${STEPS[nextStep]}</span></div>`:''}
          ${c.occurrenceDate?`<div class="meta-item">📅 発生: <span>${fmtDate(c.occurrenceDate)}</span></div>`:''}
          ${c.estimateAmount?`<div class="meta-item">📄 見積: <span>${fmtMoney(c.estimateAmount)}</span></div>`:''}
          ${c.grossProfit?`<div class="meta-item">💹 粗利: <span>${fmtMoney(c.grossProfit)}</span></div>`:''}
        </div>
      </div>
    </div>`;
  }).join('');
}

/* ---- Table view ---- */
function renderTable() {
  const data = getFiltered();
  const totalEst = data.reduce((s,c)=>s+rawNum(c.estimateAmount),0);
  const totalProfit = data.reduce((s,c)=>s+rawNum(c.grossProfit),0);

  document.getElementById('tableTitle').textContent = `案件一覧 （${data.length}件）`;

  if (!data.length) {
    document.getElementById('tableBody').innerHTML = `<tr><td colspan="9" style="text-align:center;padding:40px;color:var(--gray-400)">該当する案件はありません</td></tr>`;
    document.getElementById('tableFoot').innerHTML = '';
    return;
  }

  document.getElementById('tableBody').innerHTML = data.map((c,i) => {
    const pct=getPct(c.steps), color=pctColor(pct);
    const statusLabel = {completed:'✅ 完了',inprogress:'🔄 進行中',todo:'📋 未着手'}[getStatus(c)];
    return `
    <tr style="cursor:pointer" onclick="openDetail('${c.id}')">
      <td class="num">${i+1}</td>
      <td><div class="tbl-property">${c.property||'—'}</div></td>
      <td><div class="tbl-owner">${c.owner||'—'}</div></td>
      <td style="white-space:nowrap;font-size:12px">${fmtDate(c.occurrenceDate)}</td>
      <td style="white-space:nowrap;font-size:12px">${fmtDate(c.firstInspectionDate)}</td>
      <td style="white-space:nowrap;font-size:12px">${statusLabel}</td>
      <td>
        <div class="tbl-pct-bar">
          <div class="tbl-pct-wrap"><div class="tbl-pct-fill" style="width:${pct}%;background:${color}"></div></div>
          <span class="tbl-pct-num" style="color:${color}">${pct}%</span>
        </div>
      </td>
      <td class="right" style="white-space:nowrap">${fmtMoney(c.estimateAmount)}</td>
      <td class="right" style="white-space:nowrap;color:#7c3aed;font-weight:600">${fmtMoney(c.grossProfit)}</td>
    </tr>`;
  }).join('');

  document.getElementById('tableFoot').innerHTML = `
    <tr>
      <td colspan="7" style="text-align:right;color:var(--gray-600);font-size:12px">合　計（${data.length}件）</td>
      <td class="right">${totalEst>0?totalEst.toLocaleString('ja-JP')+'円':'—'}</td>
      <td class="right profit">${totalProfit>0?totalProfit.toLocaleString('ja-JP')+'円':'—'}</td>
    </tr>`;
}

function printTable() {
  const today = new Date();
  const dateStr = today.getFullYear()+'年'+(today.getMonth()+1)+'月'+today.getDate()+'日';
  document.getElementById('printDate').textContent = '出力日: '+dateStr;
  document.getElementById('printHeader').style.display = 'block';
  window.print();
  setTimeout(()=>{ document.getElementById('printHeader').style.display='none'; }, 500);
}

/* ---- Modal ---- */
function openNewModal() { showModal(null); }
function openDetail(id) { showModal(id); }
function showModal(id) {
  const c = id ? load().find(x=>x.id===id) : null;
  document.getElementById('modalTitle').textContent = c ? (c.property||'案件詳細') : '新規案件登録';
  document.getElementById('modalOverlay').classList.remove('hidden');
  c ? renderDetailView(c) : renderEditForm(null);
}

function renderDetailView(c) {
  const pct=getPct(c.steps), color=pctColor(pct);
  const stepsHtml = STEPS.map((name,i)=>`
    <div class="step-item ${c.steps[i]?'done':''}" onclick="toggleStep('${c.id}',${i})">
      <div class="step-num">${c.steps[i]?'✓':i+1}</div>
      <div class="step-name">${name}</div>
      <div class="step-check"><span class="step-check-mark">✓</span></div>
    </div>`).join('');

  document.getElementById('modalBody').innerHTML = `
    <div class="steps-section">
      <div class="steps-title">
        工程チェックリスト
        <div style="flex:1;display:flex;align-items:center;gap:8px">
          <div class="progress-bar-wrap" style="flex:1"><div class="progress-bar-fill" id="mFill" style="width:${pct}%;background:${color}"></div></div>
          <span id="mPct" style="font-size:15px;font-weight:700;color:${color};min-width:38px;text-align:right">${pct}%</span>
        </div>
      </div>
      <div class="steps-list" id="stepsList">${stepsHtml}</div>
    </div>
    <div class="section-divider">案件情報</div>
    <div class="info-grid">
      <div class="info-field full"><div class="info-label">物件名・住所</div><div class="info-value">${c.property||'—'}</div></div>
      <div class="info-field full"><div class="info-label">オーナー・管理会社</div><div class="info-value">${c.owner||'—'}</div></div>
      <div class="info-field"><div class="info-label">案件発生日</div><div class="info-value">${fmtDate(c.occurrenceDate)}</div></div>
      <div class="info-field"><div class="info-label">初回現地調査日</div><div class="info-value">${fmtDate(c.firstInspectionDate)}</div></div>
      <div class="info-field"><div class="info-label">見積額</div><div class="info-value">${fmtMoney(c.estimateAmount)}</div></div>
      <div class="info-field"><div class="info-label">粗利</div><div class="info-value">${fmtMoney(c.grossProfit)}</div></div>
      <div class="info-field full"><div class="info-label">案件詳細メモ</div><div class="info-value" style="color:var(--gray-600)">${c.memo||'—'}</div></div>
    </div>`;

  document.getElementById('modalFooter').innerHTML = `
    <button class="btn btn-danger" onclick="deleteCase('${c.id}')">🗑 削除</button>
    <button class="btn btn-gray" onclick="renderEditForm('${c.id}')">✏️ 編集</button>
    <button class="btn btn-primary" onclick="closeModalDirect()">閉じる</button>`;
}

function renderEditForm(id) {
  const c = id ? load().find(x=>x.id===id) : {property:'',owner:'',occurrenceDate:'',firstInspectionDate:'',memo:'',estimateAmount:'',grossProfit:'',steps:new Array(STEPS.length).fill(false)};
  document.getElementById('modalBody').innerHTML = `
    <div class="info-grid">
      <div class="info-field full">
        <div class="info-label">物件名・住所 *</div>
        <input class="info-input" id="f_property" type="text" value="${(c.property||'').replace(/"/g,'&quot;')}" placeholder="例：〇〇マンション101号室　東京都〇〇区...">
      </div>
      <div class="info-field full">
        <div class="info-label">オーナー・管理会社</div>
        <input class="info-input" id="f_owner" type="text" value="${(c.owner||'').replace(/"/g,'&quot;')}" placeholder="例：〇〇不動産株式会社">
      </div>
      <div class="info-field">
        <div class="info-label">案件発生日</div>
        <input class="info-input" id="f_occurrenceDate" type="date" value="${c.occurrenceDate||''}">
      </div>
      <div class="info-field">
        <div class="info-label">初回現地調査日</div>
        <input class="info-input" id="f_firstInspectionDate" type="date" value="${c.firstInspectionDate||''}">
      </div>
      <div class="info-field">
        <div class="info-label">見積額（円）</div>
        ${moneyInput('f_estimateAmount', c.estimateAmount)}
      </div>
      <div class="info-field">
        <div class="info-label">粗利（円）</div>
        ${moneyInput('f_grossProfit', c.grossProfit)}
      </div>
      <div class="info-field full">
        <div class="info-label">案件詳細メモ</div>
        <textarea class="info-input" id="f_memo" placeholder="工事内容、特記事項など...">${c.memo||''}</textarea>
      </div>
    </div>`;
  document.getElementById('modalFooter').innerHTML = `
    ${id ? `<button class="btn btn-gray" onclick="openDetail('${id}')">← 戻る</button>` : '<button class="btn btn-gray" onclick="closeModalDirect()">キャンセル</button>'}
    <button class="btn btn-success" onclick="saveCase('${id||''}')">💾 保存</button>`;
}

function saveCase(id) {
  const property = document.getElementById('f_property').value.trim();
  if (!property) { alert('物件名・住所を入力してください。'); return; }
  const data = load();
  const fields = { property, owner:document.getElementById('f_owner').value, occurrenceDate:document.getElementById('f_occurrenceDate').value, firstInspectionDate:document.getElementById('f_firstInspectionDate').value, estimateAmount:getRaw('f_estimateAmount'), grossProfit:getRaw('f_grossProfit'), memo:document.getElementById('f_memo').value };
  if (id) {
    const idx = data.findIndex(c=>c.id===id);
    if (idx>=0) { data[idx]={...data[idx],...fields}; save(data); openDetail(id); }
  } else {
    const nc = {id:Date.now().toString(),...fields,steps:new Array(STEPS.length).fill(false)};
    data.push(nc); save(data); openDetail(nc.id);
  }
  renderStats(); renderCurrent();
}

function toggleStep(id, i) {
  const data = load();
  const c = data.find(x=>x.id===id);
  if (!c) return;
  c.steps[i] = !c.steps[i];
  save(data); renderStats(); renderCurrent();
  const pct=getPct(c.steps), color=pctColor(pct);
  const fill=document.getElementById('mFill'), pctEl=document.getElementById('mPct');
  if (fill) { fill.style.width=pct+'%'; fill.style.background=color; }
  if (pctEl) { pctEl.textContent=pct+'%'; pctEl.style.color=color; }
  document.querySelectorAll('.step-item').forEach((el,idx)=>{
    if(c.steps[idx]){el.classList.add('done');el.querySelector('.step-num').textContent='✓';}
    else{el.classList.remove('done');el.querySelector('.step-num').textContent=idx+1;}
  });
}

function deleteCase(id) {
  if (!confirm('この案件を削除しますか？\n※この操作は元に戻せません。')) return;
  save(load().filter(c=>c.id!==id));
  closeModalDirect(); renderStats(); renderCurrent();
}

function closeModal(e) { if (e.target===document.getElementById('modalOverlay')) closeModalDirect(); }
function closeModalDirect() { document.getElementById('modalOverlay').classList.add('hidden'); }

renderStats();
renderList();
</script>
</body>
</html>
