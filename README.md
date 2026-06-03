<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate">
<meta http-equiv="Pragma" content="no-cache">
<meta http-equiv="Expires" content="0">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1">
<title>⚶ Semavi Bahis</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;900&family=Crimson+Pro:ital,wght@0,300;0,400;0,600;1,300&display=swap');
:root{
--bg:#07070d;--bg2:#0d0d18;--sf:#10101e;--sf2:#161628;
--br:#1e1e35;--br2:#252540;
--gold:#c9a84c;--gold2:#e8c97a;--gold3:#f5dfa0;
--red:#d94f4f;--red2:#ff7070;
--grn:#4fc97a;--grn2:#7fefaa;
--blu:#4f89c9;--pur:#9b6fc9;
--tx:#d4c9b0;--tx2:#a09070;--mt:#555570;
}
*{margin:0;padding:0;box-sizing:border-box;}
html,body{background:var(--bg);color:var(--tx);font-family:'Crimson Pro',serif;font-size:15px;min-height:100vh;overflow-x:hidden;}
body::before{content:'';position:fixed;inset:0;background-image:
radial-gradient(1px 1px at 15% 25%,rgba(255,255,255,.35) 0%,transparent 100%),
radial-gradient(1px 1px at 45% 12%,rgba(255,255,255,.25) 0%,transparent 100%),
radial-gradient(1px 1px at 72% 48%,rgba(255,255,255,.3) 0%,transparent 100%),
radial-gradient(1px 1px at 88% 22%,rgba(255,255,255,.2) 0%,transparent 100%),
radial-gradient(2px 2px at 32% 62%,rgba(201,168,76,.25) 0%,transparent 100%),
radial-gradient(2px 2px at 78% 38%,rgba(201,168,76,.2) 0%,transparent 100%);
pointer-events:none;z-index:0;}
.nav{position:sticky;top:0;z-index:100;background:rgba(7,7,13,.96);backdrop-filter:blur(12px);border-bottom:1px solid var(--br);display:flex;align-items:center;padding:0 10px;height:50px;gap:2px;}
.nav-logo{font-family:'Cinzel',serif;font-size:11px;color:var(--gold);letter-spacing:2px;font-weight:900;margin-right:auto;white-space:nowrap;}
.nb{background:none;border:none;color:var(--mt);font-family:'Cinzel',serif;font-size:9px;letter-spacing:1px;padding:6px 7px;cursor:pointer;border-bottom:2px solid transparent;transition:all .2s;white-space:nowrap;}
.nb.active{color:var(--gold);border-bottom-color:var(--gold);}
.nb:hover{color:var(--tx);}
.main{position:relative;z-index:1;max-width:680px;margin:0 auto;padding:13px;}
.page{display:none;}.page.active{display:block;}
.oracle{background:linear-gradient(135deg,#0d0d20,#141425);border:1px solid var(--br2);border-radius:12px;padding:16px;margin-bottom:13px;position:relative;overflow:hidden;}
.oracle::before{content:'';position:absolute;top:-40px;right:-40px;width:130px;height:130px;background:radial-gradient(circle,rgba(201,168,76,.1) 0%,transparent 70%);border-radius:50%;}
.oracle-head{font-family:'Cinzel',serif;font-size:9px;color:var(--mt);letter-spacing:3px;margin-bottom:11px;}
.oracle-row{display:flex;align-items:center;gap:11px;margin-bottom:13px;}
.op{width:52px;height:52px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:25px;border:2px solid var(--br2);flex-shrink:0;}
.op.good{border-color:var(--grn);box-shadow:0 0 18px rgba(79,201,122,.2);}
.op.bad{border-color:var(--red);box-shadow:0 0 18px rgba(217,79,79,.2);}
.op.neutral{border-color:var(--gold);box-shadow:0 0 18px rgba(201,168,76,.2);}
.oracle-txt h2{font-family:'Cinzel',serif;font-size:14px;color:var(--gold2);font-weight:600;}
.oracle-txt p{font-size:11px;color:var(--tx2);margin-top:3px;line-height:1.4;}
.pills{display:flex;flex-wrap:wrap;gap:4px;margin-bottom:11px;}
.pill{padding:3px 8px;border-radius:20px;font-family:'Cinzel',serif;font-size:9px;letter-spacing:1px;}
.pill.g{background:rgba(79,201,122,.12);color:var(--grn);border:1px solid rgba(79,201,122,.25);}
.pill.r{background:rgba(217,79,79,.12);color:var(--red2);border:1px solid rgba(217,79,79,.25);}
.pill.o{background:rgba(201,168,76,.12);color:var(--gold2);border:1px solid rgba(201,168,76,.25);}
.pill.b{background:rgba(79,137,201,.12);color:var(--blu);border:1px solid rgba(79,137,201,.25);}
.pill.p{background:rgba(155,111,201,.12);color:var(--pur);border:1px solid rgba(155,111,201,.25);}
.verdict{border-radius:8px;padding:10px 12px;font-size:12px;line-height:1.5;}
.verdict.play{background:rgba(79,201,122,.08);border:1px solid rgba(79,201,122,.25);color:var(--grn2);}
.verdict.wait{background:rgba(217,79,79,.08);border:1px solid rgba(217,79,79,.25);color:var(--red2);}
.verdict.caution{background:rgba(201,168,76,.08);border:1px solid rgba(201,168,76,.25);color:var(--gold3);}
.verdict.voc{background:rgba(155,111,201,.1);border:1px solid rgba(155,111,201,.3);color:var(--pur);}
.obtn{width:100%;padding:12px;background:linear-gradient(135deg,rgba(201,168,76,.15),rgba(201,168,76,.05));border:1px solid rgba(201,168,76,.35);border-radius:8px;color:var(--gold2);font-family:'Cinzel',serif;font-size:11px;letter-spacing:2px;cursor:pointer;transition:all .2s;margin-top:11px;}
.obtn:hover{background:rgba(201,168,76,.22);}
.prow{display:flex;flex-wrap:wrap;gap:5px;margin-bottom:13px;}
.pchip{background:var(--sf);border:1px solid var(--br);border-radius:5px;padding:4px 7px;font-size:11px;display:flex;align-items:center;gap:3px;}
.pchip .sym{font-size:13px;}.pchip .pos{color:var(--gold);}.pchip .ret{color:var(--red);font-size:9px;}
.kasa-p{background:linear-gradient(135deg,rgba(201,168,76,.07),rgba(201,168,76,.02));border:1px solid rgba(201,168,76,.18);border-radius:10px;padding:13px;margin-bottom:13px;display:flex;justify-content:space-between;align-items:center;}
.kasa-amt{font-family:'Cinzel',serif;font-size:21px;color:var(--gold2);font-weight:600;}
.kasa-sub{font-size:11px;color:var(--mt);margin-top:2px;}
.kasa-lim{text-align:right;font-size:11px;}
.kasa-lim span{display:block;font-family:'Cinzel',serif;font-size:14px;color:var(--grn);font-weight:600;}
.htbl{width:100%;border-collapse:collapse;font-size:11px;}
.htbl th{font-family:'Cinzel',serif;font-size:9px;color:var(--mt);letter-spacing:1px;padding:5px 6px;border-bottom:1px solid var(--br);text-align:left;}
.htbl td{padding:5px 6px;border-bottom:1px solid rgba(255,255,255,.03);color:var(--tx2);}
.htbl tr:last-child td{border:none;}
.rg{color:var(--grn);font-weight:600;}.rm{color:var(--gold);}.rb{color:var(--red2);font-weight:600;}
.pbar{background:var(--br);border-radius:3px;height:4px;overflow:hidden;margin-top:2px;}
.pfill{height:100%;border-radius:3px;transition:width .5s;}
.st{font-family:'Cinzel',serif;font-size:9px;color:var(--mt);letter-spacing:3px;text-transform:uppercase;margin:16px 0 9px;padding-bottom:5px;border-bottom:1px solid var(--br);}
.card{background:var(--sf);border:1px solid var(--br);border-radius:9px;margin-bottom:10px;overflow:hidden;}
.ch{display:flex;justify-content:space-between;align-items:center;padding:10px 12px;border-bottom:1px solid var(--br);cursor:pointer;}
.ct{font-family:'Cinzel',serif;font-size:10px;color:var(--gold);letter-spacing:1.5px;text-transform:uppercase;}
.cb{padding:12px;}
.fg{margin-bottom:10px;}
.fl{display:block;font-family:'Cinzel',serif;font-size:9px;color:var(--mt);letter-spacing:2px;margin-bottom:4px;text-transform:uppercase;}
.fi{width:100%;background:var(--bg2);border:1px solid var(--br2);border-radius:5px;padding:8px 10px;color:var(--tx);font-family:'Crimson Pro',serif;font-size:13px;outline:none;transition:border-color .2s;}
.fi:focus{border-color:var(--gold);}
.fr{display:grid;grid-template-columns:1fr 1fr;gap:8px;}
.fr3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:7px;}
.fr4{display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:6px;}
.ua{border:2px dashed var(--br2);border-radius:8px;padding:20px;text-align:center;cursor:pointer;transition:all .2s;position:relative;overflow:hidden;}
.ua:hover{border-color:var(--gold);background:rgba(201,168,76,.04);}
.ua input{position:absolute;inset:0;opacity:0;cursor:pointer;}
.ua.has{border-color:var(--grn);background:rgba(79,201,122,.04);}
.ua.loading{border-color:var(--gold);animation:pulse 1s infinite;}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.6}}
.ua .ico{font-size:28px;margin-bottom:6px;}
.ua p{color:var(--mt);font-size:12px;}
#photoPreview{max-width:100%;max-height:150px;border-radius:5px;margin-top:6px;display:none;}
.btn{padding:8px 14px;border-radius:5px;border:none;font-family:'Cinzel',serif;font-size:9px;letter-spacing:1.5px;cursor:pointer;transition:all .2s;text-transform:uppercase;}
.bp{background:linear-gradient(135deg,rgba(201,168,76,.28),rgba(201,168,76,.12));border:1px solid rgba(201,168,76,.45);color:var(--gold2);}
.bp:hover{background:rgba(201,168,76,.32);}
.bs{background:linear-gradient(135deg,rgba(79,201,122,.22),rgba(79,201,122,.08));border:1px solid rgba(79,201,122,.35);color:var(--grn2);}
.bd{background:linear-gradient(135deg,rgba(217,79,79,.22),rgba(217,79,79,.08));border:1px solid rgba(217,79,79,.35);color:var(--red2);}
.bfl{width:100%;padding:11px;font-size:10px;}
.ci{background:var(--sf);border:1px solid var(--br);border-radius:8px;margin-bottom:9px;overflow:hidden;}
.ci.win{border-left:3px solid var(--grn);}
.ci.loss{border-left:3px solid var(--red);}
.ci.pending{border-left:3px solid var(--gold);}
.cih{display:flex;justify-content:space-between;align-items:center;padding:9px 11px;cursor:pointer;}
.cm{font-size:13px;color:var(--tx);font-weight:600;}
.cmt{font-size:10px;color:var(--mt);margin-top:1px;}
.cbg{font-family:'Cinzel',serif;font-size:9px;letter-spacing:1px;padding:2px 7px;border-radius:3px;}
.cbg.win{background:rgba(79,201,122,.13);color:var(--grn);}
.cbg.loss{background:rgba(217,79,79,.13);color:var(--red2);}
.cbg.pending{background:rgba(201,168,76,.13);color:var(--gold);}
.cd{display:none;padding:9px 11px;border-top:1px solid var(--br);font-size:12px;}
.cd.open{display:block;}
.dr{display:flex;justify-content:space-between;padding:2px 0;border-bottom:1px solid rgba(255,255,255,.03);}
.dr:last-child{border:none;}
.dk{color:var(--mt);font-size:11px;}.dv{color:var(--tx);font-size:11px;}
.asp-box{background:var(--bg2);border-radius:5px;padding:8px;margin-top:6px;}
.asp-box h4{font-family:'Cinzel',serif;font-size:9px;color:var(--gold);letter-spacing:2px;margin-bottom:4px;}
.ar{display:flex;align-items:center;gap:5px;padding:2px 0;color:var(--tx2);font-size:11px;}
.ag{color:var(--grn);}.ab{color:var(--red2);}.an{color:var(--gold);}
.sg{display:grid;grid-template-columns:repeat(2,1fr);gap:8px;margin-bottom:13px;}
.sc{background:var(--sf);border:1px solid var(--br);border-radius:8px;padding:12px;text-align:center;}
.sn{font-family:'Cinzel',serif;font-size:22px;font-weight:600;display:block;}
.sl{font-size:9px;color:var(--mt);letter-spacing:1px;margin-top:2px;display:block;}
.srow{display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-bottom:1px solid var(--br);}
.srow:last-child{border:none;}
.slbl{font-size:13px;color:var(--tx);}.ssub{font-size:11px;color:var(--mt);margin-top:2px;}
.tog{width:40px;height:21px;background:var(--br2);border-radius:11px;position:relative;cursor:pointer;transition:background .2s;flex-shrink:0;}
.tog.on{background:var(--grn);}
.tog::after{content:'';position:absolute;top:2px;left:2px;width:17px;height:17px;background:white;border-radius:50%;transition:left .2s;}
.tog.on::after{left:21px;}
.pc{background:var(--sf);border:1px solid var(--br);border-radius:8px;padding:12px;margin-bottom:10px;}
.pci{display:flex;align-items:flex-start;gap:7px;padding:4px 0;font-size:11px;border-bottom:1px solid rgba(255,255,255,.03);}
.pci:last-child{border:none;}
.cpass{color:var(--grn);}.cfail{color:var(--red2);}
.mo{position:fixed;inset:0;background:rgba(0,0,0,.82);backdrop-filter:blur(6px);z-index:200;display:none;align-items:center;justify-content:center;padding:13px;}
.mo.open{display:flex;}
.modal{background:var(--sf2);border:1px solid var(--br2);border-radius:11px;width:100%;max-width:480px;max-height:90vh;overflow-y:auto;}
.mh{display:flex;justify-content:space-between;align-items:center;padding:12px 14px;border-bottom:1px solid var(--br);}
.mt2{font-family:'Cinzel',serif;font-size:11px;color:var(--gold);letter-spacing:1px;}
.mc2{background:none;border:none;color:var(--mt);font-size:18px;cursor:pointer;}
.mb2{padding:14px;}
.toast{position:fixed;bottom:16px;left:50%;transform:translateX(-50%) translateY(100px);background:var(--sf2);border:1px solid var(--br2);border-radius:7px;padding:8px 14px;font-family:'Cinzel',serif;font-size:9px;letter-spacing:1px;color:var(--tx);z-index:300;transition:transform .3s;white-space:nowrap;}
.toast.show{transform:translateX(-50%) translateY(0);}
.toast.green{border-color:rgba(79,201,122,.5);color:var(--grn);}
.toast.red{border-color:rgba(217,79,79,.5);color:var(--red2);}
.empty{text-align:center;padding:32px 18px;color:var(--mt);}
.empty .ico{font-size:34px;margin-bottom:9px;opacity:.45;}
.empty p{font-size:12px;}
.ldots::after{content:'...';animation:ld 1.2s steps(4) infinite;}
@keyframes ld{0%{content:''}25%{content:'.'}50%{content:'..'}75%{content:'...'}}
.sky-panel{background:var(--sf);border:1px solid var(--br);border-radius:9px;padding:12px;margin-bottom:10px;}
.sky-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:7px;}
.api-row{display:flex;gap:7px;margin-bottom:10px;}
.api-row .fi{flex:1;font-size:11px;}
.sep{height:1px;background:var(--br);margin:10px 0;}
.badge-grp{display:flex;gap:5px;flex-wrap:wrap;margin-top:5px;}
.badge{padding:2px 7px;border-radius:3px;font-size:10px;font-family:'Cinzel',serif;}
.badge.g{background:rgba(79,201,122,.13);color:var(--grn);}
.badge.r{background:rgba(217,79,79,.13);color:var(--red2);}
.badge.o{background:rgba(201,168,76,.13);color:var(--gold);}
@media(max-width:480px){.fr3,.fr4{grid-template-columns:1fr 1fr;}}

.min-row{display:flex;align-items:center;gap:6px;padding:4px 6px;border-radius:6px;margin-bottom:2px;}
.min-row.now{background:rgba(201,168,76,.12);border:1px solid rgba(201,168,76,.3);}
.min-time{font-family:Cinzel,serif;font-size:11px;color:var(--gold);min-width:38px;}
.min-ruler{font-size:11px;color:var(--tx2);min-width:60px;}
.min-bar-wrap{flex:1;height:8px;background:var(--br);border-radius:4px;overflow:hidden;}
.min-bar{height:100%;border-radius:4px;transition:width .3s;}
.min-pct{font-family:Cinzel,serif;font-size:11px;min-width:34px;text-align:right;}
.top7-item{display:flex;align-items:center;gap:8px;padding:8px 6px;border-bottom:1px solid var(--br);}
.top7-item:last-child{border-bottom:none;}
.top7-rank{font-family:Cinzel,serif;font-size:10px;color:var(--mt);min-width:16px;}
.top7-time{font-family:Cinzel,serif;font-size:15px;color:var(--gold2);min-width:46px;font-weight:600;}
.top7-ruler{font-size:12px;color:var(--tx2);flex:1;}
.top7-pct{font-family:Cinzel,serif;font-size:18px;font-weight:700;}
.top7-bar{height:4px;background:var(--br);border-radius:2px;margin-top:3px;}
.top7-bfill{height:100%;border-radius:2px;}
</style>
</head>
<body>
<nav class="nav">
<div class="nav-logo">⚶ SEMAVİ</div>
<button class="nb active" onclick="nav('oracle',this)">ORACLE</button>
<button class="nb" onclick="nav('kupon',this)">KUPON</button>
<button class="nb" onclick="nav('analiz',this)">ANALİZ</button>
<button class="nb" onclick="nav('gokyuzu',this)">GÖK</button>
<button class="nb" onclick="nav('ayarlar',this)">AYARLAR</button>
</nav>
<div id="toast" class="toast"></div>

<!-- ORACLE -->
<div id="page-oracle" class="page active main">
<div class="oracle">
<div class="oracle-head">⚶ ANLIK GÖK ANALİZİ</div>
<div class="oracle-row">
<div class="op neutral" id="opIcon">⚶</div>
<div class="oracle-txt"><h2 id="oTitle">Hesaplanıyor...</h2><p id="oSub">Yükleniyor</p></div>
</div>
<div class="pills" id="oPills"></div>
<div class="verdict" id="oVerdict"></div>
<button class="obtn" onclick="refreshOracle()">⟳ ŞU AN OYNAYAYIM MI?</button>
</div>
<div class="st">GEZEGEN POZİSYONLARI</div>
<div class="prow" id="planetRow"></div>
<div class="st">KASA DURUMU</div>
<div class="kasa-p">
<div><div class="kasa-amt" id="kasaDisplay">0 ₺</div><div class="kasa-sub">Mevcut Kasa</div></div>
<div class="kasa-lim"><div style="color:var(--mt);font-size:10px">%10 LİMİT</div><span id="kasaLim">0 ₺</span><div style="color:var(--mt);font-size:10px;margin-top:2px">Max Bahis</div></div>
</div>
<div class="st">🌌 TAM GÖKYÜZÜ ANALİZİ</div>
<div id="skyAnalysisPanel" style="background:var(--sf);border:1px solid var(--br2);border-radius:10px;padding:12px;margin-bottom:8px"></div>

<div class="st">⏱ ÖNÜMÜZDEKİ 60 DAKİKA</div>
<div id="liveMinPanel" style="background:var(--sf);border:1px solid var(--br2);border-radius:10px;padding:10px;margin-bottom:8px;overflow:hidden"></div>

<div class="st">⭐ EN İYİ 7 SAAT (24 SAAT)</div>
<div id="top7Panel" style="background:var(--sf);border:1px solid var(--br2);border-radius:10px;padding:10px;margin-bottom:8px"></div>

<div class="st">🌙 EN İYİ 3 AN — ÖNÜMÜZDEKİ 7 GÜN</div>
<div id="top3MonthPanel" style="background:var(--sf);border:1px solid var(--br2);border-radius:10px;padding:12px;margin-bottom:8px">
<div style="text-align:center;padding:20px;color:var(--mt);font-size:11px;font-family:Cinzel,serif">Hesaplanıyor... (7 gün)</div>
</div>

<div class="st">SAATLİK KAZANMA OLASILIĞI</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="hourTbl"></table></div></div>
<div class="st">PROTOKOL KONTROLÜ</div>
<div id="protocolEl" class="pc"></div>
</div>

<!-- KUPON -->
<div id="page-kupon" class="page main">
<div class="card">
<div class="ch" onclick="toggleCard('apiCard','apiArrow')">
<div class="ct">📡 API ANAHTARI</div>
<span style="color:var(--mt);font-size:10px" id="apiStatus">Ayarlanmamış</span>
</div>
<div class="cb" id="apiCard" style="display:none">
<p style="font-size:12px;color:var(--mt);margin-bottom:8px">Gemini (AQ...) veya Anthropic (sk-ant...) anahtarı.</p>
<div class="api-row">
<input type="password" id="apiKeyInput" class="fi" placeholder="sk-ant-...">
<button class="btn bp" onclick="saveApiKey()">KAYDET</button>
</div>
</div>
</div>
<div class="card">
<div class="ch"><div class="ct">📸 FOTOĞRAFTAN KUPON OKU</div></div>
<div class="cb">
<div class="ua" id="uploadArea" onclick="document.getElementById('photoInput').click()">
<input type="file" id="photoInput" accept="image/*" multiple onchange="handlePhoto(event)">
<div class="ico">📷</div>
<p>Kupon fotoğrafı yükle</p>
<img id="photoPreview">
</div>
<button id="readBtn" class="btn bp bfl" style="margin-top:9px;display:none" onclick="readCoupon()">🔍 KUPONU OKU</button>
<div id="readResult" style="display:none;margin-top:9px"></div>
</div>
</div>
<div class="card">
<div class="ch" onclick="toggleCard('manCard','manArrow')">
<div class="ct">✏️ MANUEL / TAMAMLA</div>
<span id="manArrow" style="color:var(--mt)">▾</span>
</div>
<div class="cb" id="manCard" style="display:none">
<!-- TEMEL BİLGİLER -->
<div style="font-family:Cinzel,serif;font-size:9px;color:var(--gold);letter-spacing:2px;margin-bottom:8px">TEMEL BİLGİLER</div>
<div class="fg"><label class="fl">Maç</label><input type="text" id="m_match" class="fi" placeholder="Takım A — Takım B"></div>
<div class="fg"><label class="fl">Lig</label><input type="text" id="m_league" class="fi" placeholder="Lig adı"></div>
<div class="fr fg">
<div><label class="fl">Seçim</label><input type="text" id="m_pick" class="fi" placeholder="Üst 2.5"></div>
<div><label class="fl">Oran</label><input type="number" id="m_odds" class="fi" placeholder="1.85" step="0.01"></div>
</div>
<div class="fr fg">
<div><label class="fl">Miktar (₺)</label><input type="number" id="m_amount" class="fi" placeholder="1000"></div>
<div><label class="fl">Bahis Saati</label><input type="time" id="m_time" class="fi"></div>
</div>
<div class="fr fg">
<div><label class="fl">Tarih</label><input type="date" id="m_date" class="fi"></div>
<div><label class="fl">Sonuç</label>
<select id="m_outcome" class="fi">
<option value="pending">Açık</option>
<option value="win">Kazandı</option>
<option value="loss">Kaybetti</option>
</select>
</div>
</div>
<div class="sep"></div>
<!-- MAÇ DETAYLARI -->
<div style="font-family:Cinzel,serif;font-size:9px;color:var(--gold);letter-spacing:2px;margin-bottom:8px">MAÇ DETAYLARI</div>
<div class="fr fg">
<div><label class="fl">Bahis Dakikası</label><input type="number" id="m_minute" class="fi" placeholder="0=başlamadan" min="0" max="120"></div>
<div><label class="fl">O Anki Skor</label><input type="text" id="m_liveScore" class="fi" placeholder="0-0, 1-0..."></div>
</div>
<div class="fr fg">
<div><label class="fl">1. Devre Skoru</label><input type="text" id="m_ht" class="fi" placeholder="0-1"></div>
<div><label class="fl">2. Devre Skoru</label><input type="text" id="m_ft" class="fi" placeholder="2-3"></div>
</div>
<div class="fr fg">
<div><label class="fl">1. Devreden Gol</label><input type="number" id="m_htGoals" class="fi" placeholder="1" min="0"></div>
<div><label class="fl">2. Devreden Gol</label><input type="number" id="m_ftGoals" class="fi" placeholder="4" min="0"></div>
</div>
<div class="fr fg">
<div><label class="fl">Toplam Gol</label><input type="number" id="m_totalGoals" class="fi" placeholder="5" min="0"></div>
<div><label class="fl">Eşik Farkı</label><input type="number" id="m_threshDiff" class="fi" placeholder="+2 veya -1" step="0.5"></div>
</div>
<div class="fg"><label class="fl">Seçim Tipi</label>
<select id="m_pickType" class="fi">
<option value="">Seç</option>
<option value="ust_05">Üst 0.5</option>
<option value="ust_15">Üst 1.5</option>
<option value="ust_25">Üst 2.5</option>
<option value="ust_35">Üst 3.5</option>
<option value="ust_45">Üst 4.5</option>
<option value="ust_55">Üst 5.5</option>
<option value="alt_05">Alt 0.5</option>
<option value="alt_15">Alt 1.5</option>
<option value="alt_25">Alt 2.5</option>
<option value="iy_ust_05">1Y Üst 0.5</option>
<option value="iy_ust_15">1Y Üst 1.5</option>
<option value="iy_ust_25">1Y Üst 2.5</option>
<option value="ms1">MS 1</option>
<option value="ms2">MS 2</option>
<option value="msx">MS X</option>
<option value="kgs">KGS</option>
<option value="other">Diğer</option>
</select>
</div>
<button class="btn bp bfl" onclick="addManualCoupon()">💾 KAYDET</button>
</div>
</div>
<div class="st">KUPONLAR</div>
<div id="couponList"></div>
</div>

<!-- ANALİZ -->
<div id="page-analiz" class="page main">
<div class="sg">
<div class="sc"><span class="sn" id="stW" style="color:var(--grn)">0</span><span class="sl">KAZANÇ</span></div>
<div class="sc"><span class="sn" id="stL" style="color:var(--red)">0</span><span class="sl">KAYIP</span></div>
<div class="sc"><span class="sn" id="stR" style="color:var(--gold)">0%</span><span class="sl">BAŞARI</span></div>
<div class="sc"><span class="sn" id="stN" style="color:var(--blu)">0₺</span><span class="sl">NET K/Z</span></div>
</div>
<div class="st">GEZEGEN SAATİ</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="planTbl"></table></div></div>
<div class="st">AY BURCU</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="moonTbl"></table></div></div>
<div class="st">AY ASPEKTİ</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="moonAspTbl"></table></div></div>
<div class="st">ASPEKT TİPİ (UYUMLU/GERİLİMLİ)</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="moonAspTypeTbl"></table></div></div>
<div class="st">AY ASPEKTİ ORB ARALIĞI</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="moonAspOrbTbl"></table></div></div>
<div class="st">JÜPİTER ASPEKTİ</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="jupAspTbl"></table></div></div>
<div class="st">JÜPİTER ASPEKTİ ORB</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="jupAspOrbTbl"></table></div></div>
<div class="st">SATÜRN ASPEKTİ</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="satAspTbl"></table></div></div>
<div class="st">MARS ASPEKTİ</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="marsAspTbl"></table></div></div>
<div class="st">DIŞ GEZEGEN ASPEKTİ (Ü/N/P)</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="outerAspTbl"></table></div></div>
<div class="st">AY EVİ</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="moonHouseTbl"></table></div></div>
<div class="st">JÜPİTER EVİ</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="jupHouseTbl"></table></div></div>
<div class="st">GÜNEŞ EVİ</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="sunHouseTbl"></table></div></div>
<div class="st">AY DİGNİTY</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="moonDigTbl"></table></div></div>
<div class="st">JÜPİTER DİGNİTY</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="jupDigTbl"></table></div></div>
<div class="st">GÜNEŞ DİGNİTY</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="sunDigTbl"></table></div></div>
<div class="st">ASC YAKINI GEZEGEN</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="ascTbl"></table></div></div>
<div class="st">AY FAZI</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="phaseTbl"></table></div></div>
<div class="st">VOC (BOŞ AY) DURUMU</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="vocTbl"></table></div></div>
<div class="st">RETROGRADE DURUMU</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="retroTbl"></table></div></div>
<div class="st">SAAT BLOĞU</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="timeTbl"></table></div></div>
<div class="st">GÜNEŞ BURCU</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="sunSignTbl"></table></div></div>
<div class="st">LİG BAZLI</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="leagueTbl"></table></div></div>
<div class="st">ORAN ARALIĞI</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="oddsTbl"></table></div></div>
<div class="st">SEÇİM TİPİ</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="pickTbl"></table></div></div>
<div class="st">BAHİS DAKİKASI</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="minTbl"></table></div></div>
<div class="st">1. DEVRE GOL</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="htTbl"></table></div></div>
<div class="st">2. DEVRE GOL</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="ftGoalsTbl"></table></div></div>
<div class="st">TOPLAM GOL</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="totalGoalsTbl"></table></div></div>
<div class="st">EŞİK FARKI</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="threshTbl"></table></div></div>
<div class="st">KOMBİNE TAM ANALİZ</div>
<div class="card"><div class="cb" id="combineAnaliz" style="padding:10px"></div></div>
<div class="st">BUGÜN OPTİMAL SAATLER</div>
<div id="optHours"></div>
<div class="st">KAÇINILACAK SAATLER</div>
<div id="avdHours"></div>
</div>

<!-- GÖK YÜZÜ -->
<div id="page-gokyuzu" class="page main">
<div class="st">ANLIK GÖK HARİTASI</div>
<div id="skyMapEl"></div>
<div class="st">TÜM ASPEKTLER</div>
<div class="card"><div class="cb" style="padding:8px;max-height:280px;overflow-y:auto"><table class="htbl" id="aspTbl"></table></div></div>
<div class="st">EV POZİSYONLARI</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="houseTbl"></table></div></div>
<div class="st">GEZEGEN DİGNİTY</div>
<div class="card"><div class="cb" style="padding:8px"><table class="htbl" id="dignTbl"></table></div></div>
</div>

<!-- AYARLAR -->
<div id="page-ayarlar" class="page main">
<div class="card">
<div class="ch"><div class="ct">📍 KONUM</div></div>
<div class="cb">
<div class="fr fg">
<div><label class="fl">Şehir</label><input type="text" id="s_city" class="fi" placeholder="Sakarya"></div>
<div><label class="fl">Timezone</label><input type="number" id="s_tz" class="fi" placeholder="3" step="0.5"></div>
</div>
<div class="fr fg">
<div><label class="fl">Enlem</label><input type="number" id="s_lat" class="fi" placeholder="40.7430" step="0.0001"></div>
<div><label class="fl">Boylam</label><input type="number" id="s_lon" class="fi" placeholder="30.3950" step="0.0001"></div>
</div>
<div style="display:flex;gap:8px">
<button class="btn bp" style="flex:1" onclick="getGPS()">📡 GPS'TEN AL</button>
<button class="btn bp" style="flex:1" onclick="saveLocation()">KAYDET</button>
</div>
</div>
</div>
<div class="card">
<div class="ch"><div class="ct">💰 BAŞLANGIÇ KASASI</div></div>
<div class="cb">
<div class="fg"><label class="fl">Kasa (₺)</label><input type="number" id="s_kasa" class="fi" placeholder="10000"></div>
<button class="btn bp bfl" onclick="saveKasa()">KASAYI AYARLA</button>
</div>
</div>
<div class="card">
<div class="ch"><div class="ct">⚙️ PROTOKOL</div></div>
<div class="cb">
<div class="srow"><div><div class="slbl">Kasa %10 Uyarısı</div><div class="ssub">Limitin üstünde bahis</div></div><div class="tog on" id="tog_kasa" onclick="toggleSetting('kasa')"></div></div>
<div class="srow"><div><div class="slbl">Kombine Engeli</div></div><div class="tog on" id="tog_kombine" onclick="toggleSetting('kombine')"></div></div>
<div class="srow"><div><div class="slbl">Aynı Maç Kontrolü</div></div><div class="tog on" id="tog_sameMatch" onclick="toggleSetting('sameMatch')"></div></div>
<div class="srow"><div><div class="slbl">Kötü Saat Uyarısı</div></div><div class="tog on" id="tog_badHour" onclick="toggleSetting('badHour')"></div></div>
<div class="srow"><div><div class="slbl">VOC Uyarısı</div><div class="ssub">Ay Void of Course</div></div><div class="tog on" id="tog_voc" onclick="toggleSetting('voc')"></div></div>
</div>
</div>
<div class="card"><div class="cb" style="display:flex;flex-direction:column;gap:8px">
<button class="btn bd bfl" onclick="clearAll()">🗑️ TÜM VERİLERİ SİL</button>
<button class="btn bfl" style="background:rgba(201,168,76,.15);border-color:var(--gold);color:var(--gold);font-size:12px" onclick="resetAndReload()">⟳ SIFIRLA VE YENİDEN YÜKLE (Tüm kuponları yenile)</button>
</div></div>
</div>

<script>
// ================================================================
// ASTROLOJI MOTORU
// ================================================================
const SIGNS=['Koç','Boğa','İkizler','Yengeç','Aslan','Başak','Terazi','Akrep','Yay','Oğlak','Kova','Balık'];
const SIGN_SYM=['♈','♉','♊','♋','♌','♍','♎','♏','♐','♑','♒','♓'];
const PLANET_SYM={SUN:'☉',MOON:'☽',MERCURY:'☿',VENUS:'♀',MARS:'♂',JUPITER:'♃',SATURN:'♄',URANUS:'⛢',NEPTUNE:'♆',PLUTO:'♇',NORTH_NODE:'☊',SOUTH_NODE:'☋',CHIRON:'⚷',LILITH:'⚸'};
const PLANET_TR={SUN:'Güneş',MOON:'Ay',MERCURY:'Merkür',VENUS:'Venüs',MARS:'Mars',JUPITER:'Jüpiter',SATURN:'Satürn',URANUS:'Uranüs',NEPTUNE:'Neptün',PLUTO:'Plüton',NORTH_NODE:'K.Düğüm',SOUTH_NODE:'G.Düğüm',CHIRON:'Chiron',LILITH:'Lilith'};
const CHALDEAN=['Saturn','Sun','Moon','Mars','Mercury','Jupiter','Venus'];
const DAY_RULERS=['Sun','Moon','Mars','Mercury','Jupiter','Venus','Saturn'];
const ASPECTS_DEF=[
{name:'Kavuşum',angle:0,orb:8,type:'neutral',sym:'☌',score:0},
{name:'Karşıt',angle:180,orb:8,type:'bad',sym:'☍',score:-12},
{name:'Kare',angle:90,orb:6,type:'bad',sym:'□',score:-10},
{name:'Üçgen',angle:120,orb:6,type:'good',sym:'△',score:10},
{name:'Altılı',angle:60,orb:4,type:'good',sym:'⚹',score:7},
{name:'Yüzelli',angle:150,orb:3,type:'bad',sym:'⚻',score:-5},
{name:'YüzKırkBeş',angle:135,orb:2,type:'bad',sym:'∠',score:-4},
{name:'YüzElliBir',angle:72,orb:2,type:'good',sym:'⬠',score:3},
];
const SIGN_PROPS={
'Koç':{element:'Ateş',quality:'Kardinal',ruler:'Mars'},
'Boğa':{element:'Toprak',quality:'Sabit',ruler:'Venüs'},
'İkizler':{element:'Hava',quality:'Değişken',ruler:'Merkür'},
'Yengeç':{element:'Su',quality:'Kardinal',ruler:'Ay'},
'Aslan':{element:'Ateş',quality:'Sabit',ruler:'Güneş'},
'Başak':{element:'Toprak',quality:'Değişken',ruler:'Merkür'},
'Terazi':{element:'Hava',quality:'Kardinal',ruler:'Venüs'},
'Akrep':{element:'Su',quality:'Sabit',ruler:'Mars'},
'Yay':{element:'Ateş',quality:'Değişken',ruler:'Jüpiter'},
'Oğlak':{element:'Toprak',quality:'Kardinal',ruler:'Satürn'},
'Kova':{element:'Hava',quality:'Sabit',ruler:'Satürn'},
'Balık':{element:'Su',quality:'Değişken',ruler:'Jüpiter'},
};
const PLANET_DIGNITY={
SUN:{exalt:'Koç',fall:'Terazi',home:['Aslan'],detriment:['Kova']},
MOON:{exalt:'Boğa',fall:'Akrep',home:['Yengeç'],detriment:['Oğlak']},
MERCURY:{exalt:'Başak',fall:'Balık',home:['İkizler','Başak'],detriment:['Yay','Balık']},
VENUS:{exalt:'Balık',fall:'Başak',home:['Boğa','Terazi'],detriment:['Koç','Akrep']},
MARS:{exalt:'Oğlak',fall:'Yengeç',home:['Koç','Akrep'],detriment:['Terazi','Boğa']},
JUPITER:{exalt:'Yengeç',fall:'Oğlak',home:['Yay','Balık'],detriment:['İkizler','Başak']},
SATURN:{exalt:'Terazi',fall:'Koç',home:['Oğlak','Kova'],detriment:['Yengeç','Aslan']},
};

function toJD(d){const y=d.getUTCFullYear(),m=d.getUTCMonth()+1,dd=d.getUTCDate(),h=d.getUTCHours()+d.getUTCMinutes()/60+d.getUTCSeconds()/3600;let Y=y,M=m;if(M<=2){Y--;M+=12;}const A=Math.floor(Y/100),B=2-A+Math.floor(A/4);return Math.floor(365.25*(Y+4716))+Math.floor(30.6001*(M+1))+dd+h/24+B-1524.5;}
function norm(x){return((x%360)+360)%360;}
const R=Math.PI/180;
function sunLon(jd){const n=jd-2451545;const L=norm(280.46646+0.9856474n);const g=norm(357.52911+0.9856003n)R;const C=(1.914602-0.004817(n/36525))Math.sin(g)+(0.019993-0.000101(n/36525))Math.sin(2g)+0.000289Math.sin(3g);return norm(L+C);}
function moonLon(jd){const T=(jd-2451545)/36525;let L=norm(218.3164477+481267.88123421T-0.0015786TT);const D=norm(297.8501921+445267.1114034T),M=norm(357.5291092+35999.0502909T),Mp=norm(134.9633964+477198.8675055T),F=norm(93.2720950+483202.0175233T);L+=6.288774Math.sin(MpR)+1.274027Math.sin((2D-Mp)R)+0.658314Math.sin(2DR)+0.213618Math.sin(2MpR)-0.185116Math.sin(MR)-0.114332Math.sin(2FR)+0.058793Math.sin((2D-2Mp)R)+0.057066Math.sin((2D-M-Mp)R)+0.053322Math.sin((2D+Mp)R)+0.045758Math.sin((2D-M)R)-0.040923Math.sin((M-Mp)R)-0.034720Math.sin(DR)-0.030383Math.sin((M+Mp)R)+0.015327Math.sin((2D-2F)R)+0.010980Math.sin((Mp-2F)R)+0.010675Math.sin((4D-Mp)R)+0.010034Math.sin(3MpR);return norm(L);}
function moonPhase(jd){const T=(jd-2451545)/36525,D=norm(297.8501921+445267.1114034T),age=(D/360)29.53;let name,score;if(age<1.85){name='Yeni Ay';score=-5;}else if(age<7.38){name='Büyüyen Hilal';score=5;}else if(age<11.08){name='İlk Dördün';score=0;}else if(age<14.77){name='Büyüyen Dolunay';score=8;}else if(age<18.46){name='Dolunay';score=10;}else if(age<22.15){name='Küçülen Kamb.';score=5;}else if(age<25.84){name='Son Dördün';score=-3;}else{name='Küçülen Hilal';score=-5;}return{name,age:age.toFixed(1),score};}
function mercData(jd){const T=(jd-2451545)/36525,L=norm(252.250906+149472.6746358T),g=norm(357.529+35999.051T)R,lm=LR,corr=6.74Math.sin(lm-g)+0.5Math.sin(2(lm-g)),lon=norm(L+corr),lon2=norm(252.250906+149472.6746358*((jd+1-2451545)/36525)+corr);return{lon,retro:lon2<lon&&Math.abs(lon2-lon)<5};}
function venData(jd){const T=(jd-2451545)/36525,L=norm(181.979801+58517.8156760T),g=norm(357.529+35999.051T)R,lv=LR,corr=0.772Math.sin(2lv)+0.2Math.sin(g),lon=norm(L+corr),lon2=norm(181.979801+58517.8156760((jd+1-2451545)/36525)+corr);return{lon,retro:lon2<lon&&Math.abs(lon2-lon)<3};}
function marData(jd){const T=(jd-2451545)/36525,L=norm(355.433275+19140.2993313T),g=norm(19.387+19140.30T)R,corr=10.691Math.sin(g)+0.623Math.sin(2g),lon=norm(L+corr),lon2=norm(355.433275+19140.2993313*((jd+1-2451545)/36525)+corr);return{lon,retro:lon2<lon&&Math.abs(lon2-lon)<2};}
function jupData(jd){const T=(jd-2451545)/36525,L=norm(34.351519+3034.9056606T),g=norm(19.895+1222.114T)R,corr=5.55Math.sin(g)+0.168Math.sin(2g),lon=norm(L+corr),lon2=norm(34.351519+3034.9056606*((jd+1-2451545)/36525)+corr);return{lon,retro:lon2<lon&&Math.abs(lon2-lon)<1};}
function satData(jd){const T=(jd-2451545)/36525,L=norm(50.077444+1222.1138488T),g=norm(316.967+1222.114T)R,corr=6.25Math.sin(g)+0.623Math.sin(2g),lon=norm(L+corr),lon2=norm(50.077444+1222.1138488*((jd+1-2451545)/36525)+corr);return{lon,retro:lon2<lon&&Math.abs(lon2-lon)<1};}
function uraData(jd){const T=(jd-2451545)/36525,L=norm(313.238+428.48T),lon2=norm(313.238+428.48((jd+1-2451545)/36525));return{lon:norm(L),retro:lon2<norm(L)};}
function nepData(jd){const T=(jd-2451545)/36525,L=norm(304.348+218.46T),lon2=norm(304.348+218.46((jd+1-2451545)/36525));return{lon:norm(L),retro:lon2<norm(L)};}
function pluData(jd){const T=(jd-2451545)/36525,L=norm(238.929+144.96T),lon2=norm(238.929+144.96((jd+1-2451545)/36525));return{lon:norm(L),retro:lon2<norm(L)};}
function northNode(jd){const T=(jd-2451545)/36525;return{lon:norm(125.0445479-1934.1362608T+0.0020762TT),retro:true};}
function chiron(jd){const T=(jd-2451545)/36525;return{lon:norm(209.67+50.077T),retro:false};}
function lilith(jd){const T=(jd-2451545)/36525;return{lon:norm(83.3532+(T365.2540.6602/365.25)),retro:false};}
function obliquity(T){return 23.439291111-0.013004167T-0.000000164TT;}
function GMST(jd){const T=(jd-2451545)/36525;return norm(280.46061837+360.98564736629(jd-2451545)+0.000387933TT);}
function calcASC(jd,lat,lon){const T=(jd-2451545)/36525,eps=obliquity(T)R,LST=norm(GMST(jd)+lon),lstR=LSTR,latR=lat*R,asc=Math.atan2(Math.cos(lstR),-(Math.sin(lstR)*Math.cos(eps)+Math.tan(latR)*Math.sin(eps)));return norm(asc/R);}
function calcMC(jd,lon){const T=(jd-2451545)/36525,eps=obliquity(T)R,LST=norm(GMST(jd)+lon)R,mc=Math.atan2(Math.sin(LST),Math.cos(LST)Math.cos(eps));return norm(mc/R);}
function calcHouses(jd,lat,lon){const asc=calcASC(jd,lat,lon),mc=calcMC(jd,lon),cusps=[];for(let i=0;i<12;i++)cusps.push(norm(asc+i30));cusps[9]=mc;cusps[3]=norm(mc+180);return{cusps,asc,mc};}
function getAllPlanets(date){const jd=toJD(date),slon=sunLon(jd),mlon=moonLon(jd),merc=mercData(jd),ven=venData(jd),mar=marData(jd),jup=jupData(jd),sat=satData(jd),ura=uraData(jd),nep=nepData(jd),plu=pluData(jd),nn=northNode(jd),ch=chiron(jd),li=lilith(jd);return{SUN:{lon:slon,retro:false},MOON:{lon:mlon,retro:false},MERCURY:{lon:merc.lon,retro:merc.retro},VENUS:{lon:ven.lon,retro:ven.retro},MARS:{lon:mar.lon,retro:mar.retro},JUPITER:{lon:jup.lon,retro:jup.retro},SATURN:{lon:sat.lon,retro:sat.retro},URANUS:{lon:ura.lon,retro:ura.retro},NEPTUNE:{lon:nep.lon,retro:nep.retro},PLUTO:{lon:plu.lon,retro:plu.retro},NORTH_NODE:{lon:nn.lon,retro:true},SOUTH_NODE:{lon:norm(nn.lon+180),retro:true},CHIRON:{lon:ch.lon,retro:false},LILITH:{lon:li.lon,retro:false}};}
function lonToSign(lon){const i=Math.floor(lon/30);return{sign:SIGNS[i],signIdx:i,deg:(lon%30).toFixed(2),symbol:SIGN_SYM[i]};}
function getPlanetHouse(lon,cusps){for(let i=0;i<12;i++){const next=cusps[(i+1)%12],cur=cusps[i];if(cur<=next){if(lon>=cur&&lon<next)return i+1;}else{if(lon>=cur||lon<next)return i+1;}}return 1;}
function getAspects(planets){const keys=Object.keys(planets),results=[];for(let i=0;i<keys.length;i++){for(let j=i+1;j<keys.length;j++){let diff=Math.abs(planets[keys[i]].lon-planets[keys[j]].lon);if(diff>180)diff=360-diff;for(const asp of ASPECTS_DEF){const orb=Math.abs(diff-asp.angle);if(orb<=asp.orb)results.push({p1:keys[i],p2:keys[j],name:asp.name,sym:asp.sym,type:asp.type,orb:orb.toFixed(1),score:asp.score,applying:orb<1.5});}}}return results;}
function getMoonAspects(planets){return getAspects(planets).filter(a=>a.p1==='MOON'||a.p2==='MOON');}
function isVOC(p
