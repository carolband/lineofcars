[Line Of Cars.html](https://github.com/user-attachments/files/26451085/Line.Of.Cars.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<title>AutoEstética — Gestão</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,wght@0,400;0,500;0,600;0,700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #F4F1EB;
  --surface: #FFFFFF;
  --surface-alt: #ECE8DF;
  --surface-hover: #F8F6F1;
  --text: #1C1B18;
  --text-mid: #4A4840;
  --text-muted: #6F6C63;
  --text-hint: #A09D94;
  --accent: #C44D28;
  --accent-hover: #A93D1D;
  --accent-light: #FBF0EC;
  --accent-pale: #FDF8F6;
  --teal: #10805F;
  --teal-hover: #0A6148;
  --teal-light: #E4F7F0;
  --amber: #8C5610;
  --amber-light: #FDF2DD;
  --blue: #1B68AE;
  --blue-light: #EAF3FC;
  --purple: #5B4FC4;
  --purple-light: #F0EFFE;
  --green: #3F7414;
  --green-light: #ECF5E1;
  --red: #C03030;
  --red-light: #FDECEC;
  --border: rgba(0,0,0,0.07);
  --border-strong: rgba(0,0,0,0.13);
  --r: 14px;
  --r-sm: 8px;
  --r-xs: 6px;
  --shadow: 0 1px 3px rgba(0,0,0,0.04), 0 4px 14px rgba(0,0,0,0.03);
  --shadow-up: 0 -2px 12px rgba(0,0,0,0.06);
  --font: 'DM Sans', -apple-system, sans-serif;
  --mono: 'JetBrains Mono', monospace;
  --ease: cubic-bezier(0.4, 0, 0.2, 1);
}

* { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
html { font-size: 16px; }
body { font-family: var(--font); background: var(--bg); color: var(--text); min-height: 100dvh; overflow-x: hidden; }

/* =========== BOTTOM NAV (MOBILE) =========== */
.bottom-nav { position: fixed; bottom: 0; left: 0; right: 0; z-index: 200; background: var(--surface); border-top: 1px solid var(--border); padding: 6px 8px calc(env(safe-area-inset-bottom, 6px) + 6px); display: flex; justify-content: space-around; box-shadow: var(--shadow-up); }
.bottom-nav button { display: flex; flex-direction: column; align-items: center; gap: 2px; border: none; background: none; padding: 6px 12px; border-radius: var(--r-sm); font-family: var(--font); font-size: 10px; font-weight: 600; color: var(--text-hint); cursor: pointer; transition: color 0.2s; position: relative; }
.bottom-nav button.active { color: var(--accent); }
.bottom-nav button .nav-icon { font-size: 20px; line-height: 1; }
.bottom-nav .badge { position: absolute; top: 0; right: 4px; background: var(--accent); color: white; font-size: 10px; font-weight: 700; min-width: 18px; height: 18px; border-radius: 9px; display: flex; align-items: center; justify-content: center; padding: 0 4px; }

/* =========== LAYOUT =========== */
.app { max-width: 540px; margin: 0 auto; padding: 16px 16px 100px; }
.view { display: none; }
.view.active { display: block; animation: fadeUp 0.25s var(--ease); }
.page { display: none; animation: fadeUp 0.25s var(--ease); }
.page.active { display: block; }
@keyframes fadeUp { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }

/* =========== STEP DOTS =========== */
.steps { display: flex; align-items: center; justify-content: center; gap: 0; margin-bottom: 24px; padding-top: 4px; }
.step-dot { width: 9px; height: 9px; border-radius: 50%; background: var(--surface-alt); border: 2px solid var(--border-strong); transition: 0.3s var(--ease); }
.step-dot.active { background: var(--accent); border-color: var(--accent); transform: scale(1.25); }
.step-dot.done { background: var(--teal); border-color: var(--teal); }
.step-line { width: 24px; height: 2px; background: var(--border); transition: 0.3s var(--ease); }
.step-line.done { background: var(--teal); }

/* =========== TYPOGRAPHY =========== */
.page-title { font-size: 20px; font-weight: 700; letter-spacing: -0.4px; margin-bottom: 3px; }
.page-subtitle { font-size: 13px; color: var(--text-muted); margin-bottom: 20px; }
.section-label { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.8px; color: var(--text-hint); margin-bottom: 10px; margin-top: 24px; }

/* =========== CARDS =========== */
.card-grid { display: flex; flex-direction: column; gap: 8px; }
.card-option { background: var(--surface); border: 1.5px solid var(--border); border-radius: var(--r); padding: 15px 16px; cursor: pointer; transition: 0.2s var(--ease); display: flex; align-items: center; gap: 14px; -webkit-user-select: none; user-select: none; }
.card-option:active { transform: scale(0.98); }
.card-option.selected { border-color: var(--accent); background: var(--accent-pale); }
.card-icon { width: 44px; height: 44px; border-radius: 11px; display: flex; align-items: center; justify-content: center; font-family: var(--mono); font-size: 16px; font-weight: 700; flex-shrink: 0; }
.card-info { flex: 1; min-width: 0; }
.card-info h3 { font-size: 15px; font-weight: 600; }
.card-info p { font-size: 12px; color: var(--text-muted); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.card-price { font-family: var(--mono); font-size: 14px; font-weight: 700; color: var(--accent); white-space: nowrap; }

/* =========== PACKAGE CARDS =========== */
.pkg-card { background: var(--surface); border: 1.5px solid var(--border); border-radius: var(--r); padding: 18px; cursor: pointer; transition: 0.2s var(--ease); }
.pkg-card:active { transform: scale(0.98); }
.pkg-card.selected { border-color: var(--accent); background: var(--accent-pale); }
.pkg-badge { display: inline-block; padding: 2px 9px; border-radius: 5px; font-size: 10px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 8px; }
.pkg-card h3 { font-size: 15px; font-weight: 700; margin-bottom: 4px; }
.pkg-card .pkg-price { font-family: var(--mono); font-size: 18px; font-weight: 700; color: var(--accent); margin-bottom: 10px; }
.pkg-items { list-style: none; font-size: 12px; color: var(--text-muted); }
.pkg-items li { padding: 2px 0; display: flex; align-items: center; gap: 5px; }
.pkg-items li::before { content: '✓'; color: var(--teal); font-weight: 700; font-size: 11px; }

/* =========== ADDONS =========== */
.addon-item { background: var(--surface); border: 1.5px solid var(--border); border-radius: var(--r-sm); padding: 12px 14px; display: flex; align-items: center; gap: 10px; cursor: pointer; transition: 0.2s var(--ease); -webkit-user-select: none; user-select: none; }
.addon-item:active { transform: scale(0.98); }
.addon-item.selected { border-color: var(--teal); background: var(--teal-light); }
.addon-check { width: 20px; height: 20px; border-radius: 5px; border: 2px solid var(--border-strong); display: flex; align-items: center; justify-content: center; flex-shrink: 0; transition: 0.2s var(--ease); font-size: 11px; color: white; }
.addon-item.selected .addon-check { background: var(--teal); border-color: var(--teal); }
.addon-info { flex: 1; min-width: 0; }
.addon-info h4 { font-size: 13px; font-weight: 500; }
.addon-info p { font-size: 11px; color: var(--text-hint); }
.addon-price { font-family: var(--mono); font-size: 12px; font-weight: 700; color: var(--text-muted); white-space: nowrap; }
.addon-item.selected .addon-price { color: var(--teal); }

/* =========== DISCOUNT =========== */
.discount-banner { background: var(--amber-light); border: 1px solid rgba(140,86,16,0.12); border-radius: var(--r-sm); padding: 10px 14px; margin-top: 14px; display: none; align-items: center; gap: 8px; font-size: 12px; font-weight: 600; color: var(--amber); }
.discount-banner.show { display: flex; }

/* =========== SUMMARY =========== */
.summary-card { background: var(--surface); border-radius: var(--r); padding: 20px; box-shadow: var(--shadow); }
.summary-row { display: flex; justify-content: space-between; align-items: center; padding: 6px 0; font-size: 13px; }
.summary-row.total { border-top: 2px solid var(--text); margin-top: 6px; padding-top: 12px; font-weight: 700; font-size: 16px; }
.summary-row .lbl { color: var(--text-muted); }
.summary-row .val { font-family: var(--mono); font-weight: 600; }
.summary-row.disc .val { color: var(--teal); }
.summary-row.total .val { color: var(--accent); font-size: 20px; }

.input-group { margin-top: 16px; }
.input-group label { display: block; font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.6px; color: var(--text-muted); margin-bottom: 5px; }
.input-group input, .input-group select { width: 100%; padding: 11px 12px; border: 1.5px solid var(--border); border-radius: var(--r-sm); font-family: var(--font); font-size: 15px; background: var(--surface); transition: 0.2s var(--ease); color: var(--text); }
.input-group input:focus, .input-group select:focus { outline: none; border-color: var(--accent); box-shadow: 0 0 0 3px rgba(196,77,40,0.08); }
.input-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }

.time-box { background: var(--blue-light); border-radius: var(--r-sm); padding: 14px; margin-top: 16px; text-align: center; }
.time-box .t-val { font-family: var(--mono); font-size: 26px; font-weight: 700; color: var(--blue); }
.time-box .t-lbl { font-size: 11px; color: var(--text-muted); margin-top: 2px; }

/* =========== BUTTONS =========== */
.btn { width: 100%; padding: 13px; border: none; border-radius: var(--r-sm); font-family: var(--font); font-size: 14px; font-weight: 600; cursor: pointer; transition: 0.2s var(--ease); margin-top: 16px; -webkit-user-select: none; user-select: none; }
.btn:active { transform: scale(0.97); }
.btn-primary { background: var(--accent); color: white; }
.btn-primary:hover { background: var(--accent-hover); }
.btn-teal { background: var(--teal); color: white; }
.btn-teal:hover { background: var(--teal-hover); }
.btn-back { background: none; border: 1.5px solid var(--border); color: var(--text-muted); margin-top: 8px; }
.btn-ghost { background: none; border: none; color: var(--text-muted); text-decoration: underline; font-size: 13px; padding: 8px; }

/* =========== QUEUE =========== */
.queue-stats { display: grid; grid-template-columns: repeat(3,1fr); gap: 8px; margin-bottom: 20px; }
.stat-card { background: var(--surface); border-radius: var(--r-sm); padding: 12px 8px; text-align: center; }
.stat-val { font-family: var(--mono); font-size: 20px; font-weight: 700; }
.stat-lbl { font-size: 10px; color: var(--text-muted); margin-top: 1px; text-transform: uppercase; letter-spacing: 0.5px; font-weight: 600; }

.q-item { background: var(--surface); border: 1.5px solid var(--border); border-radius: var(--r); padding: 14px; margin-bottom: 8px; transition: 0.3s var(--ease); animation: fadeUp 0.25s var(--ease); }
.q-item.done { opacity: 0.45; border-style: dashed; }
.q-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px; gap: 8px; }
.q-senha { font-family: var(--mono); font-size: 18px; font-weight: 700; display: flex; align-items: center; gap: 6px; }
.q-placa { font-family: var(--mono); font-size: 12px; background: var(--surface-alt); padding: 2px 8px; border-radius: 5px; font-weight: 600; letter-spacing: 1px; }
.q-details { font-size: 11px; color: var(--text-muted); display: flex; gap: 8px; flex-wrap: wrap; }
.q-bottom { display: flex; justify-content: space-between; align-items: center; margin-top: 8px; }
.q-total { font-family: var(--mono); font-weight: 700; font-size: 14px; color: var(--accent); }
.btn-baixa { padding: 6px 14px; border-radius: 5px; border: none; font-family: var(--font); font-size: 11px; font-weight: 700; cursor: pointer; transition: 0.2s var(--ease); }
.btn-baixa.active { background: var(--teal); color: white; }
.btn-baixa.active:active { transform: scale(0.95); }
.btn-baixa.done { background: var(--surface-alt); color: var(--text-hint); cursor: default; }

.status-pill { display: inline-block; padding: 2px 8px; border-radius: 20px; font-size: 10px; font-weight: 700; }
.status-pill.waiting { background: var(--amber-light); color: var(--amber); }
.status-pill.serving { background: var(--blue-light); color: var(--blue); }
.status-pill.finished { background: var(--green-light); color: var(--green); }

.empty-state { text-align: center; padding: 50px 20px; color: var(--text-hint); }
.empty-state .em-icon { font-size: 40px; margin-bottom: 10px; opacity: 0.3; }
.empty-state p { font-size: 13px; }

/* =========== ADMIN =========== */
.admin-section { background: var(--surface); border-radius: var(--r); padding: 18px; margin-bottom: 12px; }
.admin-section h3 { font-size: 14px; font-weight: 700; margin-bottom: 12px; display: flex; align-items: center; gap: 6px; }
.admin-row { display: grid; grid-template-columns: 1fr auto; gap: 8px; align-items: center; padding: 6px 0; border-bottom: 1px solid var(--border); font-size: 13px; }
.admin-row:last-child { border-bottom: none; }
.admin-row .ar-label { color: var(--text-mid); }
.admin-row input { width: 90px; padding: 7px 8px; border: 1.5px solid var(--border); border-radius: var(--r-xs); font-family: var(--mono); font-size: 13px; text-align: right; background: var(--surface); color: var(--text); }
.admin-row input:focus { outline: none; border-color: var(--accent); }

.admin-service-row { display: grid; grid-template-columns: 1fr 70px 70px 70px 50px auto; gap: 6px; align-items: center; padding: 6px 0; border-bottom: 1px solid var(--border); font-size: 12px; }
.admin-service-row:last-child { border-bottom: none; }
.admin-service-row input { padding: 6px; border: 1.5px solid var(--border); border-radius: var(--r-xs); font-family: var(--mono); font-size: 12px; text-align: right; background: var(--surface); color: var(--text); }
.admin-service-row input.name-input { text-align: left; font-family: var(--font); }
.admin-service-row input:focus { outline: none; border-color: var(--accent); }
.admin-service-header { display: grid; grid-template-columns: 1fr 70px 70px 70px 50px auto; gap: 6px; font-size: 10px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px; color: var(--text-hint); padding-bottom: 6px; border-bottom: 1px solid var(--border-strong); margin-bottom: 4px; }

.btn-add-row { display: inline-flex; align-items: center; gap: 4px; background: none; border: 1.5px dashed var(--border-strong); border-radius: var(--r-xs); padding: 7px 12px; font-family: var(--font); font-size: 12px; font-weight: 600; color: var(--text-muted); cursor: pointer; margin-top: 8px; transition: 0.2s; }
.btn-add-row:hover { border-color: var(--accent); color: var(--accent); }
.btn-del { width: 24px; height: 24px; border-radius: 4px; border: none; background: var(--red-light); color: var(--red); font-size: 14px; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: 0.2s; }
.btn-del:hover { background: var(--red); color: white; }

.admin-pkg-section { margin-top: 12px; padding-top: 12px; border-top: 1px solid var(--border); }
.admin-pkg-header { font-size: 13px; font-weight: 600; margin-bottom: 8px; }
.pkg-services-checklist { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 8px; }
.pkg-check-item { display: flex; align-items: center; gap: 4px; font-size: 11px; background: var(--surface-alt); padding: 4px 8px; border-radius: 4px; cursor: pointer; transition: 0.2s; user-select: none; }
.pkg-check-item.checked { background: var(--teal-light); color: var(--teal); }
.pkg-check-item input { display: none; }

.admin-discount { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }

.toast { position: fixed; top: 20px; left: 50%; transform: translateX(-50%) translateY(-80px); background: var(--text); color: white; padding: 10px 20px; border-radius: var(--r-sm); font-size: 13px; font-weight: 600; z-index: 999; transition: 0.4s var(--ease); opacity: 0; pointer-events: none; }
.toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }

/* =========== RESPONSIVE =========== */
@media (max-width: 400px) {
  .admin-service-row { grid-template-columns: 1fr 56px 56px 56px 40px auto; gap: 4px; font-size: 11px; }
  .admin-service-header { grid-template-columns: 1fr 56px 56px 56px 40px auto; font-size: 9px; }
  .admin-service-row input { padding: 5px 4px; font-size: 11px; }
}
</style>
</head>
<body>

<div class="toast" id="toast"></div>

<div class="app">
  <!-- ============ VIEW: CADASTRO ============ -->
  <div id="v-cadastro" class="view active">
    <div id="step-1" class="page active">
      <div class="steps" id="si-1"></div>
      <h2 class="page-title">Categoria do veículo</h2>
      <p class="page-subtitle">Escolha baseado no porte</p>
      <div class="card-grid" id="cat-list"></div>
    </div>
    <div id="step-2" class="page">
      <div class="steps" id="si-2"></div>
      <h2 class="page-title">Pacote de lavagem</h2>
      <p class="page-subtitle" id="pkg-sub"></p>
      <div class="card-grid" id="pkg-list"></div>
      <button class="btn btn-back" onclick="goStep(1)">← Voltar</button>
    </div>
    <div id="step-3" class="page">
      <div class="steps" id="si-3"></div>
      <h2 class="page-title">Serviços adicionais</h2>
      <p class="page-subtitle" id="addon-sub"></p>
      <div class="card-grid" id="addon-list"></div>
      <div class="discount-banner" id="disc-banner"><span>🏷️</span><span id="disc-text"></span></div>
      <button class="btn btn-primary" onclick="goStep(4)">Continuar →</button>
      <button class="btn btn-back" onclick="goStep(2)">← Voltar</button>
    </div>
    <div id="step-4" class="page">
      <div class="steps" id="si-4"></div>
      <h2 class="page-title">Resumo do serviço</h2>
      <p class="page-subtitle">Confira antes de registrar</p>
      <div class="summary-card">
        <div id="sum-lines"></div>
        <div class="summary-row disc" id="sum-disc" style="display:none"><span class="lbl">Desconto</span><span class="val" id="sum-disc-val"></span></div>
        <div class="summary-row total"><span class="lbl">Total</span><span class="val" id="sum-total"></span></div>
      </div>
      <div class="input-row" style="margin-top:16px">
        <div class="input-group"><label>Placa do veículo</label><input type="text" id="in-placa" placeholder="ABC-1D23" maxlength="8" style="text-transform:uppercase;letter-spacing:2px;font-family:var(--mono)"></div>
        <div class="input-group"><label>Nº senha (prisma)</label><input type="number" id="in-senha" placeholder="01" min="1" max="999" style="font-family:var(--mono)"></div>
      </div>
      <div class="time-box"><div class="t-val" id="t-est">--</div><div class="t-lbl">Tempo estimado para ficar pronto</div></div>
      <button class="btn btn-primary" onclick="registrar()">Registrar na fila ✓</button>
      <button class="btn btn-back" onclick="goStep(3)">← Voltar</button>
    </div>
  </div>

  <!-- ============ VIEW: FILA ============ -->
  <div id="v-fila" class="view">
    <h2 class="page-title" style="margin-bottom:14px">Fila do dia</h2>
    <div class="queue-stats">
      <div class="stat-card"><div class="stat-val" id="st-total" style="color:var(--blue)">0</div><div class="stat-lbl">Na fila</div></div>
      <div class="stat-card"><div class="stat-val" id="st-serv" style="color:var(--amber)">0</div><div class="stat-lbl">Em serviço</div></div>
      <div class="stat-card"><div class="stat-val" id="st-done" style="color:var(--teal)">0</div><div class="stat-lbl">Entregues</div></div>
    </div>
    <div id="q-list"></div>
    <div class="empty-state" id="q-empty"><div class="em-icon">🚗</div><p>Nenhum carro na fila.<br>Cadastre o primeiro!</p></div>
  </div>

  <!-- ============ VIEW: ADMIN ============ -->
  <div id="v-admin" class="view">
    <h2 class="page-title" style="margin-bottom:4px">Configurações</h2>
    <p class="page-subtitle">Edite preços, serviços e regras</p>

    <!-- CATEGORIAS E PREÇOS BASE -->
    <div class="admin-section" id="admin-categories">
      <h3>📐 Categorias e preços dos pacotes</h3>
      <div id="admin-cat-content"></div>
    </div>

    <!-- SERVIÇOS / ADICIONAIS -->
    <div class="admin-section" id="admin-services">
      <h3>🧽 Serviços disponíveis</h3>
      <p style="font-size:11px;color:var(--text-hint);margin-bottom:10px">Estes são todos os serviços. Abaixo você define quais entram em cada pacote.</p>
      <div class="admin-service-header">
        <span>Serviço</span><span style="text-align:right">Peq. R$</span><span style="text-align:right">Méd. R$</span><span style="text-align:right">Gra. R$</span><span style="text-align:right">Min</span><span></span>
      </div>
      <div id="admin-svc-rows"></div>
      <button class="btn-add-row" onclick="addService()">+ Novo serviço</button>
    </div>

    <!-- PACOTES (quais serviços incluem) -->
    <div class="admin-section" id="admin-packages">
      <h3>📦 Composição dos pacotes</h3>
      <p style="font-size:11px;color:var(--text-hint);margin-bottom:10px">Marque quais serviços estão inclusos em cada pacote</p>
      <div id="admin-pkg-checks"></div>
    </div>

    <!-- DESCONTO -->
    <div class="admin-section">
      <h3>🏷️ Regras de desconto</h3>
      <p style="font-size:11px;color:var(--text-hint);margin-bottom:12px">Desconto aplicado ao total quando o cliente soma adicionais</p>
      <div class="admin-discount">
        <div class="input-group"><label>2 extras → desconto %</label><input type="number" id="admin-disc2" value="5" min="0" max="50" style="font-family:var(--mono)"></div>
        <div class="input-group"><label>3+ extras → desconto %</label><input type="number" id="admin-disc3" value="10" min="0" max="50" style="font-family:var(--mono)"></div>
      </div>
    </div>

    <!-- LIMPAR FILA -->
    <div class="admin-section">
      <h3>🔄 Gestão da fila</h3>
      <button class="btn btn-back" onclick="clearDoneFromQueue()" style="margin-top:0;font-size:13px">Limpar entregues da fila</button>
      <button class="btn btn-back" onclick="if(confirm('Zerar toda a fila?')){S.queue=[];save();renderQueue();toast('Fila zerada')}" style="color:var(--red);border-color:var(--red-light)">Zerar fila do dia</button>
    </div>

    <button class="btn btn-teal" onclick="saveAdmin()" style="margin-bottom:16px">Salvar configurações ✓</button>
  </div>
</div>

<!-- ============ BOTTOM NAV ============ -->
<nav class="bottom-nav">
  <button class="active" onclick="showView('cadastro')" id="nav-cad"><span class="nav-icon">＋</span>Cadastro</button>
  <button onclick="showView('fila')" id="nav-fila"><span class="nav-icon">☰</span>Fila<span class="badge" id="fila-badge" style="display:none">0</span></button>
  <button onclick="showView('admin')" id="nav-admin"><span class="nav-icon">⚙</span>Config</button>
</nav>

<script>
// ========================= DEFAULTS =========================
const DEFAULTS = {
  categories: [
    { id: 'peq', name: 'Pequeno', desc: 'Hatch, sedã compacto', icon: 'P', color: 'purple' },
    { id: 'med', name: 'Médio', desc: 'Sedã, SUV compacto', icon: 'M', color: 'blue' },
    { id: 'gra', name: 'Grande', desc: 'SUV, pickup, van', icon: 'G', color: 'accent' }
  ],
  packages: [
    { id: 'simples', name: 'Lavagem simples', badge: 'Básico', services: [], prices: { peq: 40, med: 50, gra: 70 }, time: 30 },
    { id: 'intermediaria', name: 'Lavagem intermediária', badge: 'Popular', services: [], prices: { peq: 70, med: 85, gra: 110 }, time: 50 },
    { id: 'completa', name: 'Lavagem completa', badge: 'Premium', services: [], prices: { peq: 120, med: 150, gra: 190 }, time: 90 }
  ],
  services: [
    { id: 's1', name: 'Aspiração interna', prices: { peq: 20, med: 25, gra: 30 }, time: 15 },
    { id: 's2', name: 'Painel e portas', prices: { peq: 15, med: 20, gra: 25 }, time: 10 },
    { id: 's3', name: 'Pretinho nos pneus', prices: { peq: 10, med: 10, gra: 15 }, time: 5 },
    { id: 's4', name: 'Cera de proteção', prices: { peq: 30, med: 40, gra: 50 }, time: 20 },
    { id: 's5', name: 'Higienização de bancos', prices: { peq: 60, med: 70, gra: 90 }, time: 40 },
    { id: 's6', name: 'Limpeza de motor', prices: { peq: 50, med: 60, gra: 80 }, time: 25 },
    { id: 's7', name: 'Polimento externo', prices: { peq: 80, med: 100, gra: 130 }, time: 50 },
    { id: 's8', name: 'Vitrificação de pintura', prices: { peq: 150, med: 200, gra: 280 }, time: 60 },
    { id: 's9', name: 'Higienização ar-cond.', prices: { peq: 40, med: 40, gra: 50 }, time: 15 },
    { id: 's10', name: 'Cristalização de vidros', prices: { peq: 35, med: 40, gra: 50 }, time: 15 },
    { id: 's11', name: 'Hidratação de couro', prices: { peq: 50, med: 60, gra: 70 }, time: 20 },
  ],
  discounts: { two: 5, three: 10 },
  queue: []
};

// Default package compositions
DEFAULTS.packages[1].services = ['s1','s2','s3'];
DEFAULTS.packages[2].services = ['s1','s2','s3','s4','s5','s6'];

// ========================= STATE / STORAGE =========================
let S;
function load() {
  const raw = localStorage.getItem('autoEstetica_v2');
  if (raw) {
    try { S = JSON.parse(raw); } catch(e) { S = JSON.parse(JSON.stringify(DEFAULTS)); }
  } else {
    S = JSON.parse(JSON.stringify(DEFAULTS));
  }
  // ensure queue array
  if (!S.queue) S.queue = [];
  if (!S.discounts) S.discounts = { two: 5, three: 10 };
}
function save() { localStorage.setItem('autoEstetica_v2', JSON.stringify(S)); updateBadge(); }
load();

// ========================= TOAST =========================
function toast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2200);
}

// ========================= NAV =========================
let currentView = 'cadastro';
function showView(v) {
  currentView = v;
  document.querySelectorAll('.view').forEach(el => el.classList.remove('active'));
  document.getElementById('v-' + v).classList.add('active');
  document.querySelectorAll('.bottom-nav button').forEach(b => b.classList.remove('active'));
  document.getElementById('nav-' + (v === 'cadastro' ? 'cad' : v)).classList.add('active');
  if (v === 'fila') renderQueue();
  if (v === 'admin') renderAdmin();
  if (v === 'cadastro') renderCategories();
  window.scrollTo({ top: 0, behavior: 'smooth' });
}
function updateBadge() {
  const pending = S.queue.filter(q => !q.done).length;
  const badge = document.getElementById('fila-badge');
  if (pending > 0) { badge.style.display = 'flex'; badge.textContent = pending; }
  else { badge.style.display = 'none'; }
}
updateBadge();

// ========================= STEP FLOW =========================
let sel = { cat: null, pkg: null, addons: [] };

function goStep(n) {
  document.querySelectorAll('#v-cadastro .page').forEach(p => p.classList.remove('active'));
  document.getElementById('step-' + n).classList.add('active');
  renderDots(n);
  if (n === 1) renderCategories();
  if (n === 2) renderPackages();
  if (n === 3) renderAddons();
  if (n === 4) renderSummary();
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function renderDots(cur) {
  for (let s = 1; s <= 4; s++) {
    const c = document.getElementById('si-' + s);
    if (!c) continue;
    let h = '';
    for (let i = 1; i <= 4; i++) {
      h += '<div class="step-dot ' + (i < cur ? 'done' : i === cur ? 'active' : '') + '"></div>';
      if (i < 4) h += '<div class="step-line ' + (i < cur ? 'done' : '') + '"></div>';
    }
    c.innerHTML = h;
  }
}
renderDots(1);

// ========================= STEP 1: CATEGORIES =========================
function renderCategories() {
  const colors = { purple: ['var(--purple-light)','var(--purple)'], blue: ['var(--blue-light)','var(--blue)'], accent: ['var(--accent-light)','var(--accent)'] };
  const el = document.getElementById('cat-list');
  el.innerHTML = S.categories.map(c => {
    const clr = colors[c.color] || colors.purple;
    return '<div class="card-option' + (sel.cat === c.id ? ' selected' : '') + '" onclick="pickCat(\'' + c.id + '\',this)">' +
      '<div class="card-icon" style="background:' + clr[0] + ';color:' + clr[1] + '">' + c.icon + '</div>' +
      '<div class="card-info"><h3>' + c.name + '</h3><p>' + c.desc + '</p></div></div>';
  }).join('');
}
renderCategories();

function pickCat(id, el) {
  sel.cat = id; sel.pkg = null; sel.addons = [];
  document.querySelectorAll('#cat-list .card-option').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
  setTimeout(() => goStep(2), 180);
}

// ========================= STEP 2: PACKAGES =========================
function renderPackages() {
  const catObj = S.categories.find(c => c.id === sel.cat);
  document.getElementById('pkg-sub').textContent = 'Valores para veículo ' + (catObj ? catObj.name.toLowerCase() : '');
  const badgeStyles = {
    'Básico': 'background:var(--surface-alt);color:var(--text-muted)',
    'Popular': 'background:var(--blue-light);color:var(--blue)',
    'Premium': 'background:var(--amber-light);color:var(--amber)'
  };
  const el = document.getElementById('pkg-list');
  el.innerHTML = S.packages.map(pkg => {
    const price = pkg.prices[sel.cat] || 0;
    const svcNames = pkg.services.map(sid => { const s = S.services.find(x => x.id === sid); return s ? s.name : sid; });
    return '<div class="pkg-card' + (sel.pkg === pkg.id ? ' selected' : '') + '" onclick="pickPkg(\'' + pkg.id + '\',this)">' +
      '<span class="pkg-badge" style="' + (badgeStyles[pkg.badge] || badgeStyles['Básico']) + '">' + pkg.badge + '</span>' +
      '<h3>' + pkg.name + '</h3>' +
      '<div class="pkg-price">R$ ' + price.toFixed(2).replace('.', ',') + '</div>' +
      '<ul class="pkg-items">' + svcNames.map(n => '<li>' + n + '</li>').join('') + '</ul></div>';
  }).join('');
}

function pickPkg(id, el) {
  sel.pkg = id; sel.addons = [];
  document.querySelectorAll('.pkg-card').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
  setTimeout(() => goStep(3), 180);
}

// ========================= STEP 3: ADDONS =========================
function renderAddons() {
  const pkg = S.packages.find(p => p.id === sel.pkg);
  document.getElementById('addon-sub').textContent = 'Extras além da ' + (pkg ? pkg.name.toLowerCase() : '');
  const included = pkg ? pkg.services : [];
  const available = S.services.filter(s => !included.includes(s.id));
  const el = document.getElementById('addon-list');
  if (available.length === 0) {
    el.innerHTML = '<p style="text-align:center;color:var(--text-hint);padding:16px;font-size:13px">Todos os serviços já estão no pacote.</p>';
  } else {
    el.innerHTML = available.map(a => {
      const isSel = sel.addons.includes(a.id);
      const price = a.prices[sel.cat] || 0;
      return '<div class="addon-item' + (isSel ? ' selected' : '') + '" onclick="toggleAddon(\'' + a.id + '\',this)">' +
        '<div class="addon-check">' + (isSel ? '✓' : '') + '</div>' +
        '<div class="addon-info"><h4>' + a.name + '</h4><p>+' + a.time + ' min</p></div>' +
        '<span class="addon-price">R$ ' + price.toFixed(2).replace('.', ',') + '</span></div>';
    }).join('');
  }
  updateDiscBanner();
}

function toggleAddon(id, el) {
  const idx = sel.addons.indexOf(id);
  if (idx >= 0) { sel.addons.splice(idx, 1); el.classList.remove('selected'); el.querySelector('.addon-check').textContent = ''; }
  else { sel.addons.push(id); el.classList.add('selected'); el.querySelector('.addon-check').textContent = '✓'; }
  updateDiscBanner();
}

function updateDiscBanner() {
  const b = document.getElementById('disc-banner');
  const n = sel.addons.length;
  const d2 = S.discounts.two, d3 = S.discounts.three;
  if (n >= 3) { b.classList.add('show'); document.getElementById('disc-text').textContent = d3 + '% de desconto! (3+ adicionais)'; }
  else if (n >= 2) { b.classList.add('show'); document.getElementById('disc-text').textContent = d2 + '% de desconto! (2 adicionais)'; }
  else { b.classList.remove('show'); }
}

// ========================= STEP 4: SUMMARY =========================
function renderSummary() {
  const pkg = S.packages.find(p => p.id === sel.pkg);
  const pkgPrice = pkg ? (pkg.prices[sel.cat] || 0) : 0;
  const pkgTime = pkg ? (pkg.time || 0) : 0;
  const addons = S.services.filter(s => sel.addons.includes(s.id));
  let sub = pkgPrice, totalTime = pkgTime;

  let html = '<div class="summary-row"><span class="lbl">' + (pkg ? pkg.name : '') + '</span><span class="val">R$ ' + pkgPrice.toFixed(2).replace('.', ',') + '</span></div>';
  addons.forEach(a => {
    const p = a.prices[sel.cat] || 0;
    sub += p; totalTime += a.time;
    html += '<div class="summary-row"><span class="lbl">' + a.name + '</span><span class="val">R$ ' + p.toFixed(2).replace('.', ',') + '</span></div>';
  });
  document.getElementById('sum-lines').innerHTML = html;

  const discPct = sel.addons.length >= 3 ? S.discounts.three : sel.addons.length >= 2 ? S.discounts.two : 0;
  const discVal = sub * discPct / 100;
  const total = sub - discVal;
  const discRow = document.getElementById('sum-disc');
  if (discPct > 0) { discRow.style.display = 'flex'; document.getElementById('sum-disc-val').textContent = '- R$ ' + discVal.toFixed(2).replace('.', ',') + ' (' + discPct + '%)'; }
  else { discRow.style.display = 'none'; }
  document.getElementById('sum-total').textContent = 'R$ ' + total.toFixed(2).replace('.', ',');

  const ahead = S.queue.filter(q => !q.done).reduce((s, q) => s + q.time, 0);
  const est = ahead + totalTime;
  const h = Math.floor(est / 60), m = est % 60;
  document.getElementById('t-est').textContent = (h > 0 ? h + 'h ' : '') + m + 'min';

  sel._total = total; sel._time = totalTime; sel._pkgName = pkg ? pkg.name : ''; sel._addons = addons.map(a => a.name); sel._disc = discPct;
}

// ========================= REGISTER =========================
function registrar() {
  const placa = document.getElementById('in-placa').value.trim().toUpperCase();
  const senha = document.getElementById('in-senha').value.trim();
  if (!placa || !senha) { toast('Preencha placa e senha!'); return; }
  const catObj = S.categories.find(c => c.id === sel.cat);
  S.queue.push({
    id: Date.now(), placa, senha: parseInt(senha),
    category: catObj ? catObj.name : sel.cat,
    pkg: sel._pkgName, addons: sel._addons,
    total: sel._total, time: sel._time, disc: sel._disc,
    done: false, at: new Date().toISOString()
  });
  save();
  document.getElementById('in-placa').value = '';
  document.getElementById('in-senha').value = '';
  sel = { cat: null, pkg: null, addons: [] };
  goStep(1);
  showView('fila');
  toast('Carro registrado na fila!');
}

// ========================= QUEUE =========================
function renderQueue() {
  const pending = S.queue.filter(q => !q.done);
  const done = S.queue.filter(q => q.done);
  document.getElementById('st-total').textContent = pending.length;
  document.getElementById('st-serv').textContent = pending.length > 0 ? 1 : 0;
  document.getElementById('st-done').textContent = done.length;
  const el = document.getElementById('q-list');
  const empty = document.getElementById('q-empty');
  if (S.queue.length === 0) { el.innerHTML = ''; empty.style.display = 'block'; return; }
  empty.style.display = 'none';
  let acc = 0;
  el.innerHTML = [...pending, ...done].map((q, i) => {
    let pill, btn;
    if (q.done) {
      pill = '<span class="status-pill finished">Entregue</span>';
      btn = '<button class="btn-baixa done">✓ Entregue</button>';
    } else {
      pill = i === 0 ? '<span class="status-pill serving">Em serviço</span>' : '<span class="status-pill waiting">Aguardando</span>';
      btn = '<button class="btn-baixa active" onclick="darBaixa(' + q.id + ')">Dar baixa</button>';
      acc += q.time;
    }
    const h = Math.floor(acc / 60), m = acc % 60;
    const eta = q.done ? '—' : (h > 0 ? h + 'h ' : '') + m + 'min';
    return '<div class="q-item' + (q.done ? ' done' : '') + '">' +
      '<div class="q-top"><div class="q-senha"><span style="background:var(--surface-alt);padding:2px 8px;border-radius:5px">#' + String(q.senha).padStart(2, '0') + '</span>' + pill + '</div><div class="q-placa">' + q.placa + '</div></div>' +
      '<div class="q-details"><span>' + q.category + '</span><span>' + q.pkg + '</span>' + (q.addons.length ? '<span>+' + q.addons.length + ' extras</span>' : '') + '<span>~' + q.time + 'min</span></div>' +
      '<div class="q-bottom"><div><span style="font-size:11px;color:var(--text-hint)">Previsão: ' + eta + '</span><br><span class="q-total">R$ ' + q.total.toFixed(2).replace('.', ',') + '</span></div>' + btn + '</div></div>';
  }).join('');
}

function darBaixa(id) {
  const q = S.queue.find(x => x.id === id);
  if (q) { q.done = true; save(); renderQueue(); toast('Carro #' + String(q.senha).padStart(2,'0') + ' entregue!'); }
}

function clearDoneFromQueue() {
  const count = S.queue.filter(q => q.done).length;
  if (count === 0) { toast('Nenhum entregue para limpar'); return; }
  S.queue = S.queue.filter(q => !q.done);
  save(); toast(count + ' entregue(s) removido(s)');
}

// ========================= ADMIN =========================
function renderAdmin() {
  renderAdminCategories();
  renderAdminServices();
  renderAdminPackages();
  document.getElementById('admin-disc2').value = S.discounts.two;
  document.getElementById('admin-disc3').value = S.discounts.three;
}

function renderAdminCategories() {
  let html = '';
  S.packages.forEach(pkg => {
    html += '<div style="margin-bottom:14px"><div style="font-size:13px;font-weight:600;margin-bottom:6px">' + pkg.name + ' (' + pkg.badge + ')</div>';
    S.categories.forEach(cat => {
      html += '<div class="admin-row"><span class="ar-label">' + cat.name + '</span><input type="number" data-pkg="' + pkg.id + '" data-cat="' + cat.id + '" class="pkg-price-input" value="' + (pkg.prices[cat.id] || 0) + '" min="0"></div>';
    });
    html += '<div class="admin-row"><span class="ar-label">Tempo base (min)</span><input type="number" data-pkg="' + pkg.id + '" class="pkg-time-input" value="' + (pkg.time || 0) + '" min="0"></div>';
    html += '</div>';
  });
  document.getElementById('admin-cat-content').innerHTML = html;
}

function renderAdminServices() {
  const el = document.getElementById('admin-svc-rows');
  el.innerHTML = S.services.map((s, i) => {
    return '<div class="admin-service-row" data-idx="' + i + '">' +
      '<input class="name-input" value="' + s.name + '" data-field="name">' +
      '<input type="number" value="' + (s.prices.peq || 0) + '" data-field="peq" min="0">' +
      '<input type="number" value="' + (s.prices.med || 0) + '" data-field="med" min="0">' +
      '<input type="number" value="' + (s.prices.gra || 0) + '" data-field="gra" min="0">' +
      '<input type="number" value="' + (s.time || 0) + '" data-field="time" min="0">' +
      '<button class="btn-del" onclick="delService(' + i + ')">×</button></div>';
  }).join('');
}

function addService() {
  const id = 's' + Date.now();
  S.services.push({ id, name: 'Novo serviço', prices: { peq: 0, med: 0, gra: 0 }, time: 0 });
  renderAdminServices();
  renderAdminPackages();
}

function delService(idx) {
  const sid = S.services[idx].id;
  S.services.splice(idx, 1);
  S.packages.forEach(pkg => { pkg.services = pkg.services.filter(x => x !== sid); });
  renderAdminServices();
  renderAdminPackages();
}

function renderAdminPackages() {
  const el = document.getElementById('admin-pkg-checks');
  el.innerHTML = S.packages.map(pkg => {
    return '<div class="admin-pkg-section"><div class="admin-pkg-header">' + pkg.name + '</div>' +
      '<div class="pkg-services-checklist">' +
      S.services.map(s => {
        const checked = pkg.services.includes(s.id);
        return '<label class="pkg-check-item' + (checked ? ' checked' : '') + '" onclick="togglePkgSvc(this,\'' + pkg.id + '\',\'' + s.id + '\')">' +
          '<input type="checkbox"' + (checked ? ' checked' : '') + '>' + s.name + '</label>';
      }).join('') +
      '</div></div>';
  }).join('');
}

function togglePkgSvc(el, pkgId, svcId) {
  const pkg = S.packages.find(p => p.id === pkgId);
  const idx = pkg.services.indexOf(svcId);
  if (idx >= 0) { pkg.services.splice(idx, 1); el.classList.remove('checked'); }
  else { pkg.services.push(svcId); el.classList.add('checked'); }
}

function saveAdmin() {
  // Read package prices and times
  document.querySelectorAll('.pkg-price-input').forEach(inp => {
    const pkg = S.packages.find(p => p.id === inp.dataset.pkg);
    if (pkg) pkg.prices[inp.dataset.cat] = parseFloat(inp.value) || 0;
  });
  document.querySelectorAll('.pkg-time-input').forEach(inp => {
    const pkg = S.packages.find(p => p.id === inp.dataset.pkg);
    if (pkg) pkg.time = parseInt(inp.value) || 0;
  });
  // Read services
  document.querySelectorAll('.admin-service-row').forEach(row => {
    const idx = parseInt(row.dataset.idx);
    if (idx >= S.services.length) return;
    const s = S.services[idx];
    row.querySelectorAll('input').forEach(inp => {
      const f = inp.dataset.field;
      if (f === 'name') s.name = inp.value;
      else if (f === 'peq') s.prices.peq = parseFloat(inp.value) || 0;
      else if (f === 'med') s.prices.med = parseFloat(inp.value) || 0;
      else if (f === 'gra') s.prices.gra = parseFloat(inp.value) || 0;
      else if (f === 'time') s.time = parseInt(inp.value) || 0;
    });
  });
  // Read discounts
  S.discounts.two = parseInt(document.getElementById('admin-disc2').value) || 0;
  S.discounts.three = parseInt(document.getElementById('admin-disc3').value) || 0;

  save();
  toast('Configurações salvas!');
}

// Init
renderCategories();
</script>
</body>
</html>
