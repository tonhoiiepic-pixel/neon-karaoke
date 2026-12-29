# neon-karaoke[index.html](https://github.com/user-attachments/files/36966303/index.html)
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Neon Karaoke ปาร์ตี้ปีใหม่</title>
<meta name="description" content="สแกน QR วางลิงก์ YouTube แล้วต่อคิวร้องเพลงด้วยกัน ไม่ต้องล็อกอิน">
<meta name="referrer" content="strict-origin-when-cross-origin">
<meta name="theme-color" content="#140b2a">
<!--
  Neon Karaoke: เว็บไฟล์เดียว ไม่มีเซิร์ฟเวอร์ของตัวเอง
  - จอหลัก (host) เป็นเจ้าของคิว มือถือส่งคำขอเข้ามา จอหลักประกาศสถานะกลับไป
  - ข้อความวิ่งผ่านตัวส่งต่อ MQTT สาธารณะ 2 เจ้าพร้อมกัน และเข้ารหัส AES-GCM ด้วยกุญแจจากรหัสห้อง
  - แนวคิดต่อยอดจาก WaterMusic โดย Tonwalter888 https://github.com/Tonwalter888/WaterMusic
    (โค้ดในไฟล์นี้เขียนขึ้นใหม่ ไม่ได้คัดลอกจากต้นทาง)
-->
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' rx='8' fill='%23140b2a'/%3E%3Cg fill='none' stroke='%23ff4fa3' stroke-width='2.6' stroke-linecap='round'%3E%3Ccircle cx='16' cy='10' r='5.5'/%3E%3Cpath d='M12 15l2 12h4l2-12'/%3E%3C/g%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Anuphan:wght@400;500;600&family=Chakra+Petch:wght@500;700&display=swap">
<style>
:root{color-scheme:dark;--bg:#140b2a;--deep:#1f1140;--panel:#2a1955;--line:#51379a;--ink:#fbf3ff;--soft:#cdbce6;--pink:#ff4fa3;--pinkt:#ff8cc4;--cyan:#4de6ff;--dark:#1a0b2e;--bad:#ffb3a1}
*{box-sizing:border-box;min-width:0}
[hidden]{display:none!important}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 Anuphan,Tahoma,sans-serif;min-height:100dvh}
h1,h2,h3,.disp{font-family:"Chakra Petch",Tahoma,sans-serif;font-weight:700;margin:0;line-height:1.3}
h2{font-size:20px}p{margin:0}a{color:var(--cyan)}
button,input,select{font:inherit;color:inherit}
button,.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;min-height:46px;padding:8px 18px;border-radius:12px;border:2px solid var(--line);background:var(--panel);font-weight:600;cursor:pointer;text-decoration:none;color:var(--ink)}
button:hover,.btn:hover{border-color:var(--cyan)}
button:disabled{opacity:.5;cursor:default}
.main{background:var(--pink);border-color:var(--pink);color:var(--dark)}.main:hover{background:#ff7dbb;border-color:#ff7dbb}
.icon{padding:8px;width:46px;flex:none}.icon svg{width:22px;height:22px}
.danger{color:var(--bad)}
input[type=text],select{width:100%;min-height:50px;padding:10px 14px;border-radius:12px;border:2px solid var(--line);background:var(--deep)}
input::placeholder{color:#a893cc}
:focus-visible{outline:3px solid var(--cyan);outline-offset:2px}
input[type=range]{accent-color:var(--pink);height:44px}
label{display:block;font-weight:600;margin-bottom:6px}
.soft{color:var(--soft)}.small{font-size:14px}
svg.i{fill:none;stroke:currentColor;stroke-width:2.2;stroke-linecap:round;stroke-linejoin:round}
.tube{border:3px solid var(--pink);border-radius:20px;box-shadow:0 0 26px rgba(255,79,163,.45),inset 0 0 18px rgba(255,79,163,.16)}
.tube.c{border-color:var(--cyan);box-shadow:0 0 26px rgba(77,230,255,.35),inset 0 0 18px rgba(77,230,255,.12)}
.trunc{overflow:hidden;text-overflow:ellipsis;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow-wrap:anywhere}
.credit{padding:18px 20px;text-align:center;color:var(--soft);font-size:14px}
.row{display:flex;gap:10px;align-items:center}
.dot{width:10px;height:10px;border-radius:50%;background:#ffb84d;flex:none}.dot.ok{background:#5cf2a5;box-shadow:0 0 10px #5cf2a5}
#toasts{position:fixed;inset:auto 0 24px;display:grid;justify-items:center;gap:8px;pointer-events:none;z-index:50;padding:0 16px}
#toasts div{background:var(--ink);color:var(--dark);padding:10px 18px;border-radius:12px;font-weight:600;max-width:480px}
#toasts .err{background:var(--bad)}
.qr{background:#fff;border-radius:14px;padding:10px;display:block}.qr svg{display:block;width:100%;height:auto}
dialog{background:var(--deep);color:var(--ink);border:2px solid var(--line);border-radius:20px;padding:24px;width:min(720px,calc(100vw - 24px));max-height:92dvh;overflow:auto}
dialog::backdrop{background:rgba(10,4,24,.75)}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs>
<symbol id="play" viewBox="0 0 24 24"><path d="M7 4l13 8-13 8z"/></symbol>
<symbol id="pause" viewBox="0 0 24 24"><path d="M8 5v14M16 5v14"/></symbol>
<symbol id="next" viewBox="0 0 24 24"><path d="M5 5l10 7-10 7zM19 5v14"/></symbol>
<symbol id="again" viewBox="0 0 24 24"><path d="M4 12a8 8 0 1 0 3-6.2M4 4v5h5"/></symbol>
<symbol id="vol" viewBox="0 0 24 24"><path d="M4 9v6h4l5 4V5L8 9zM17 9a4 4 0 0 1 0 6"/></symbol>
<symbol id="up" viewBox="0 0 24 24"><path d="M12 19V5M6 11l6-6 6 6"/></symbol>
<symbol id="x" viewBox="0 0 24 24"><path d="M6 6l12 12M18 6L6 18"/></symbol>
<symbol id="gear" viewBox="0 0 24 24"><path d="M4 7h10M18 7h2M4 17h2M10 17h10"/><circle cx="16" cy="7" r="2"/><circle cx="8" cy="17" r="2"/></symbol>
<symbol id="full" viewBox="0 0 24 24"><path d="M4 9V4h5M20 9V4h-5M4 15v5h5M20 15v5h-5"/></symbol>
<symbol id="side" viewBox="0 0 24 24"><path d="M3 5h18v14H3zM15 5v14"/></symbol>
</defs></svg>

<!-- หน้าแรก -->
<style>
#landing{min-height:100dvh;display:grid;grid-template-rows:1fr auto}
.hero{display:grid;grid-template-columns:minmax(0,1.05fr) minmax(0,.95fr);gap:40px;align-items:center;max-width:1180px;margin:auto;padding:40px 24px;width:100%}
.hero h1{font-size:clamp(52px,8.5vw,112px);line-height:1.05}
.hero .lead{font-size:clamp(18px,2vw,23px);margin:18px 0 28px}
.hero form{display:flex;gap:10px;align-items:end;margin-top:18px;max-width:520px}.hero form>div{flex:1}
.mic{width:100%;max-height:78dvh;filter:drop-shadow(0 0 22px rgba(255,79,163,.6))}
.mic .p{animation:zap 1.1s steps(1) both}.mic .c{animation:zap 1.1s .35s steps(1) both}
@keyframes zap{0%,18%,32%{opacity:.12}10%,25%,60%{opacity:1}45%{opacity:.35}}
@media(max-width:820px){.hero{grid-template-columns:minmax(0,1fr);gap:8px;padding-top:12px}.mic{order:-1;max-height:32dvh}.hero form{flex-wrap:wrap}}
</style>
<main id="landing" hidden>
  <div class="hero">
    <div>
      <h1>Neon<br>Karaoke</h1>
      <p class="lead">สแกน QR วางลิงก์ YouTube แล้วต่อคิวร้องเพลงด้วยกัน<br>ไม่ต้องล็อกอิน ไม่ต้องลงแอป</p>
      <p id="resume" hidden><a class="btn main" href="#host"></a></p>
      <form id="fCreate"><div><label for="pname">ชื่อปาร์ตี้</label><input type="text" id="pname" maxlength="40" placeholder="เช่น ปีใหม่บ้านเรา" autocomplete="off"></div><button class="main">เปิดห้องบนจอนี้</button></form>
      <form id="fJoin"><div><label for="jcode">มีรหัสห้องแล้ว</label><input type="text" id="jcode" maxlength="14" placeholder="XXXX-XXXX" autocapitalize="characters" autocomplete="off" spellcheck="false"></div><button>เข้าร่วม</button></form>
    </div>
    <svg class="mic i" viewBox="0 0 480 560" aria-hidden="true"><g transform="rotate(26 240 280)">
      <g class="p" stroke="#ff4fa3" stroke-width="9"><circle cx="240" cy="140" r="96"/><path d="M165 224l30 276q45 24 90 0l30-276"/></g>
      <g class="c" stroke="#4de6ff" stroke-width="6"><path d="M148 140h184M160 94h160M160 186h160M240 50v180M196 58q-26 82 0 164M284 58q26 82 0 164M156 238h168"/><rect x="223" y="292" width="34" height="60" rx="17"/></g></g>
      <g class="c" stroke="#4de6ff" stroke-width="6"><path d="M48 180v-64l54-14v64M428 470v-66q26 12 24 38"/><circle cx="34" cy="181" r="14"/><circle cx="88" cy="167" r="14"/><circle cx="414" cy="471" r="14"/></g></svg>
  </div>
  <footer class="credit" data-credit></footer>
</main>

<!-- จอหลัก -->
<style>
#host{display:grid;grid-template-rows:auto minmax(0,1fr) auto auto;height:100dvh;padding:14px 20px 0;gap:12px}
#host header{display:flex;align-items:center;gap:18px}#host header h1{font-size:26px;flex:1}
.stagegrid{display:grid;grid-template-columns:minmax(0,1fr) 360px;gap:20px;min-height:0}
.wide .stagegrid{grid-template-columns:minmax(0,1fr)}.wide #side{display:none}
#stage{position:relative;overflow:hidden;background:#0b0519;min-height:0}
#stage iframe,#player{position:absolute;inset:0;width:100%;height:100%;border:0}
.cover{position:absolute;inset:0;background:var(--bg);display:grid;place-content:center;justify-items:center;text-align:center;gap:14px;padding:24px;overflow:auto}
#introName{font-size:clamp(44px,7vw,104px);line-height:1.25;color:var(--pinkt);overflow-wrap:anywhere}
#introSec{font-size:64px;color:var(--cyan);line-height:1}
#tapPlay{position:absolute;left:50%;bottom:32px;transform:translateX(-50%);z-index:3}
#side{display:grid;grid-template-rows:auto auto minmax(0,1fr);gap:12px;min-height:0}
.join{display:grid;grid-template-columns:150px minmax(0,1fr);gap:14px;align-items:center}
.code{font-size:27px;letter-spacing:.03em;white-space:nowrap}
.list{list-style:none;margin:0;padding:0;display:grid;gap:8px;align-content:start}
.list li{display:grid;grid-template-columns:76px minmax(0,1fr) auto;gap:12px;align-items:center;background:var(--panel);border-radius:12px;padding:8px}
.list img{width:76px;aspect-ratio:16/9;object-fit:cover;border-radius:8px;background:var(--deep);display:block}
.list .t{font-weight:600;line-height:1.4}.list .by{color:var(--pinkt);font-size:14px}
.list .mine{outline:2px solid var(--cyan)}
.list .acts{display:flex;gap:4px}.list .icon{width:44px;min-height:44px;background:none;border-color:transparent}
#side .list{overflow:auto;padding:2px}
#bar{display:flex;align-items:center;gap:10px;background:var(--deep);border-radius:16px;padding:10px 14px}
#bar .np{flex:1}#bar input{width:130px}
#host .credit{padding:0 0 10px;font-size:13px}
#lobby{z-index:4;grid-template-columns:auto auto;gap:48px;text-align:left;justify-items:start;align-items:center;place-content:center}
#lobbyQr{width:min(46vh,380px)}#lobby h2{font-size:clamp(28px,3.4vw,50px)}#lobby .code{font-size:clamp(38px,4vw,60px);color:var(--cyan)}
@media(max-width:900px){#host{height:auto}.stagegrid{grid-template-columns:minmax(0,1fr)}#stage{aspect-ratio:16/9;min-height:280px}#bar{flex-wrap:wrap}#lobby{gap:16px;grid-template-columns:minmax(0,120px) minmax(0,1fr);padding:14px}#lobbyQr{width:100%}#lobby p{display:none}#host header{flex-wrap:wrap;gap:8px}}
.mgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:24px;margin-top:18px}.mgrid>div{display:grid;gap:16px;align-content:start}
.check{display:flex;gap:12px;align-items:center;cursor:pointer;margin:0;min-height:44px}.check input{width:24px;height:24px;accent-color:var(--pink);flex:none}
#people{list-style:none;margin:0;padding:0;display:grid;gap:6px}#people li{display:flex;align-items:center;gap:8px}#people span{flex:1;overflow-wrap:anywhere}
</style>
<main id="host" hidden>
  <header><h1 class="trunc" id="hName"></h1><span class="row small"><i class="dot" id="hDot"></i><span id="hOnline"></span></span><button id="bManage"><svg class="i" width="20" height="20"><use href="#gear"/></svg>จัดการห้อง</button></header>
  <div class="stagegrid">
    <section id="stage" class="tube">
      <div id="player"></div>
      <div class="cover" id="idle"><h2 style="font-size:clamp(30px,4vw,56px)">คิวว่างอยู่ ใครจะร้องก่อน</h2><p class="soft" style="font-size:20px">สแกน QR แล้ววางลิงก์ YouTube ได้เลย</p></div>
      <div class="cover" id="intro" hidden><p style="font-size:26px">เชิญคุณ</p><div class="disp" id="introName"></div><p class="trunc" id="introTitle" style="font-size:24px;max-width:900px"></p><div class="disp" id="introSec"></div></div>
      <button class="main" id="tapPlay" hidden>กดตรงนี้เพื่อเริ่มเพลง</button>
      <div class="cover" id="lobby"><div class="qr" id="lobbyQr"></div><div><h2>สแกนเพื่อเข้าห้อง</h2><p class="soft" style="font-size:20px;margin:8px 0">หรือเปิดเว็บนี้แล้วใส่รหัส</p><div class="disp code" data-code></div><button class="main" id="bStart" style="margin-top:22px;font-size:20px;min-height:58px;padding:10px 30px">เริ่มปาร์ตี้</button></div></div>
    </section>
    <aside id="side">
      <div class="join"><div class="qr" id="sideQr"></div><div><b>สแกนเพื่อเพิ่มเพลง</b><div class="disp code" style="color:var(--cyan)" data-code></div></div></div>
      <h2 id="hCount"></h2>
      <ol class="list" id="hQueue"></ol>
    </aside>
  </div>
  <div id="bar">
    <button class="icon main" data-cmd="toggle" id="bToggle" aria-label="เล่นหรือหยุด"><svg class="i"><use href="#play"/></svg></button>
    <button class="icon" data-cmd="restart" aria-label="เริ่มเพลงใหม่"><svg class="i"><use href="#again"/></svg></button>
    <button class="icon" data-cmd="skip" aria-label="ข้ามเพลง"><svg class="i"><use href="#next"/></svg></button>
    <div class="np trunc" id="hNow"></div>
    <svg class="i" width="22" height="22" aria-hidden="true"><use href="#vol"/></svg><input type="range" id="hVol" min="0" max="100" aria-label="ระดับเสียง">
    <button class="icon" id="bWide" aria-label="ซ่อนหรือแสดงคิว"><svg class="i"><use href="#side"/></svg></button>
    <button class="icon" id="bFull" aria-label="เต็มจอ"><svg class="i"><use href="#full"/></svg></button>
  </div>
  <footer class="credit" data-credit></footer>
</main>
<dialog id="dManage" aria-labelledby="dmT">
  <div class="row"><h2 id="dmT" style="flex:1;font-size:26px">จัดการห้อง</h2><button class="icon" data-close aria-label="ปิด"><svg class="i"><use href="#x"/></svg></button></div>
  <div class="mgrid">
    <div>
      <div><label for="mName">ชื่อปาร์ตี้</label><input type="text" id="mName" maxlength="40"></div>
      <label class="check"><input type="checkbox" id="mAccept">เปิดรับเพลงใหม่</label>
      <label class="check"><input type="checkbox" id="mFair">สลับคนร้องให้ทั่วถึง</label>
      <div><label for="mLimit">เพลงที่รอได้ต่อคน</label><select id="mLimit"><option value="0">ไม่จำกัด</option><option>1</option><option>2</option><option>3</option><option>5</option></select></div>
      <button id="mClear" class="danger">ล้างคิวทั้งหมด</button>
      <button id="mCloseRoom" class="danger">ปิดห้อง</button>
    </div>
    <div>
      <h3>รีโมตผู้ช่วย</h3>
      <p class="soft small">ให้เฉพาะคนที่ช่วยคุมห้องสแกน คนนั้นจะข้ามเพลง จัดคิว และปรับเสียงได้ อย่าเปิดค้างบนจอใหญ่</p>
      <button id="mShowAdmin">แสดง QR ผู้ช่วย</button>
      <div class="qr" id="adminQr" hidden style="width:200px"></div>
      <h3>คนในห้อง</h3><ul id="people"></ul>
    </div>
  </div>
</dialog>

<!-- มือถือ -->
<style>
#guest{max-width:620px;margin:auto;padding:16px 16px 0;display:grid;gap:18px;align-content:start;min-height:100dvh;grid-template-rows:auto auto auto auto 1fr auto}
#guest header{display:flex;gap:12px;align-items:center}#guest header h1{font-size:22px}
#now{padding:14px;display:grid;grid-template-columns:128px minmax(0,1fr);gap:14px;align-items:center}
#now img{width:128px;aspect-ratio:16/9;object-fit:cover;border-radius:10px}#now.empty{grid-template-columns:minmax(0,1fr)}
#fAdd{display:grid;gap:10px}#fAdd .main{min-height:56px;font-size:19px}
#adminPanel{background:var(--deep);border-radius:16px;padding:14px;display:grid;gap:10px}
#fName{align-self:center;display:grid;gap:14px;padding:26px 20px}
</style>
<main id="guest" hidden>
  <header><div style="flex:1"><h1 class="trunc" id="gName">กำลังเข้าห้อง</h1><div class="row small soft"><i class="dot" id="gDot"></i><span id="gStat">กำลังเชื่อมต่อ</span></div></div><button id="bMe" aria-label="เปลี่ยนชื่อ"></button></header>
  <form id="fName" class="tube" hidden><label for="nick" class="disp" style="font-size:24px;margin:0">ให้เรียกคุณว่าอะไร</label><input type="text" id="nick" maxlength="24" placeholder="ชื่อเล่น" autocomplete="nickname"><button class="main">เข้าปาร์ตี้</button></form>
  <div id="gMain" style="display:contents" hidden>
    <section id="now" class="tube empty" aria-live="polite"></section>
    <form id="fAdd"><label for="link" style="margin:0">วางลิงก์ YouTube</label><div class="row"><input type="text" id="link" inputmode="url" placeholder="ลิงก์ หรือชื่อเพลงที่อยากหา" autocomplete="off"><button type="button" id="bPaste">วาง</button></div><button class="main" id="bAdd">เพิ่มเข้าคิว</button><a class="btn" id="aFind" href="https://www.youtube.com/" target="_blank" rel="noopener">ไปหาเพลงใน YouTube</a><p class="soft small" id="gHint" style="text-wrap:balance">ใน YouTube กด แชร์ แล้ว คัดลอกลิงก์ จากนั้นกลับมาวางที่นี่</p></form>
    <section id="adminPanel" hidden><h2>รีโมตผู้ช่วย</h2><div class="row"><button class="icon main" data-cmd="toggle" id="aToggle" aria-label="เล่นหรือหยุด"><svg class="i"><use href="#play"/></svg></button><button class="icon" data-cmd="restart" aria-label="เริ่มเพลงใหม่"><svg class="i"><use href="#again"/></svg></button><button class="icon" data-cmd="skip" aria-label="ข้ามเพลง"><svg class="i"><use href="#next"/></svg></button><input type="range" id="aVol" min="0" max="100" aria-label="ระดับเสียง" style="flex:1"></div><label class="check"><input type="checkbox" id="aAccept">เปิดรับเพลงใหม่</label></section>
    <section><h2 id="gCount" style="margin-bottom:10px"></h2><ol class="list" id="gQueue"></ol></section>
  </div>
  <footer class="credit" data-credit></footer>
</main>
<dialog id="dAsk"><p id="askT" style="font-size:18px;margin-bottom:18px"></p><div class="row" style="justify-content:flex-end"><button id="askNo">ยกเลิก</button><button id="askYes" class="main"></button></div></dialog>
<div id="toasts" role="status"></div>

<script>//---------------------------------------------------------------------
//
// QR Code Generator for JavaScript
//
// Copyright (c) 2009 Kazuhiko Arase
//
// URL: http://www.d-project.com/
//
// Licensed under the MIT license:
//  http://www.opensource.org/licenses/mit-license.php
//
// The word 'QR Code' is registered trademark of
// DENSO WAVE INCORPORATED
//  http://www.denso-wave.com/qrcode/faqpatent-e.html
//
//---------------------------------------------------------------------

var qrcode = function() {

  //---------------------------------------------------------------------
  // qrcode
  //---------------------------------------------------------------------

  /**
   * qrcode
   * @param typeNumber 1 to 40
   * @param errorCorrectionLevel 'L','M','Q','H'
   */
  var qrcode = function(typeNumber, errorCorrectionLevel) {

    var PAD0 = 0xEC;
    var PAD1 = 0x11;

    var _typeNumber = typeNumber;
    var _errorCorrectionLevel = QRErrorCorrectionLevel[errorCorrectionLevel];
    var _modules = null;
    var _moduleCount = 0;
    var _dataCache = null;
    var _dataList = [];

    var _this = {};

    var makeImpl = function(test, maskPattern) {

      _moduleCount = _typeNumber * 4 + 17;
      _modules = function(moduleCount) {
        var modules = new Array(moduleCount);
        for (var row = 0; row < moduleCount; row += 1) {
          modules[row] = new Array(moduleCount);
          for (var col = 0; col < moduleCount; col += 1) {
            modules[row][col] = null;
          }
        }
        return modules;
      }(_moduleCount);

      setupPositionProbePattern(0, 0);
      setupPositionProbePattern(_moduleCount - 7, 0);
      setupPositionProbePattern(0, _moduleCount - 7);
      setupPositionAdjustPattern();
      setupTimingPattern();
      setupTypeInfo(test, maskPattern);

      if (_typeNumber >= 7) {
        setupTypeNumber(test);
      }

      if (_dataCache == null) {
        _dataCache = createData(_typeNumber, _errorCorrectionLevel, _dataList);
      }

      mapData(_dataCache, maskPattern);
    };

    var setupPositionProbePattern = function(row, col) {

      for (var r = -1; r <= 7; r += 1) {

        if (row + r <= -1 || _moduleCount <= row + r) continue;

        for (var c = -1; c <= 7; c += 1) {

          if (col + c <= -1 || _moduleCount <= col + c) continue;

          if ( (0 <= r && r <= 6 && (c == 0 || c == 6) )
              || (0 <= c && c <= 6 && (r == 0 || r == 6) )
              || (2 <= r && r <= 4 && 2 <= c && c <= 4) ) {
            _modules[row + r][col + c] = true;
          } else {
            _modules[row + r][col + c] = false;
          }
        }
      }
    };

    var getBestMaskPattern = function() {

      var minLostPoint = 0;
      var pattern = 0;

      for (var i = 0; i < 8; i += 1) {

        makeImpl(true, i);

        var lostPoint = QRUtil.getLostPoint(_this);

        if (i == 0 || minLostPoint > lostPoint) {
          minLostPoint = lostPoint;
          pattern = i;
        }
      }

      return pattern;
    };

    var setupTimingPattern = function() {

      for (var r = 8; r < _moduleCount - 8; r += 1) {
        if (_modules[r][6] != null) {
          continue;
        }
        _modules[r][6] = (r % 2 == 0);
      }

      for (var c = 8; c < _moduleCount - 8; c += 1) {
        if (_modules[6][c] != null) {
          continue;
        }
        _modules[6][c] = (c % 2 == 0);
      }
    };

    var setupPositionAdjustPattern = function() {

      var pos = QRUtil.getPatternPosition(_typeNumber);

      for (var i = 0; i < pos.length; i += 1) {

        for (var j = 0; j < pos.length; j += 1) {

          var row = pos[i];
          var col = pos[j];

          if (_modules[row][col] != null) {
            continue;
          }

          for (var r = -2; r <= 2; r += 1) {

            for (var c = -2; c <= 2; c += 1) {

              if (r == -2 || r == 2 || c == -2 || c == 2
                  || (r == 0 && c == 0) ) {
                _modules[row + r][col + c] = true;
              } else {
                _modules[row + r][col + c] = false;
              }
            }
          }
        }
      }
    };

    var setupTypeNumber = function(test) {

      var bits = QRUtil.getBCHTypeNumber(_typeNumber);

      for (var i = 0; i < 18; i += 1) {
        var mod = (!test && ( (bits >> i) & 1) == 1);
        _modules[Math.floor(i / 3)][i % 3 + _moduleCount - 8 - 3] = mod;
      }

      for (var i = 0; i < 18; i += 1) {
        var mod = (!test && ( (bits >> i) & 1) == 1);
        _modules[i % 3 + _moduleCount - 8 - 3][Math.floor(i / 3)] = mod;
      }
    };

    var setupTypeInfo = function(test, maskPattern) {

      var data = (_errorCorrectionLevel << 3) | maskPattern;
      var bits = QRUtil.getBCHTypeInfo(data);

      // vertical
      for (var i = 0; i < 15; i += 1) {

        var mod = (!test && ( (bits >> i) & 1) == 1);

        if (i < 6) {
          _modules[i][8] = mod;
        } else if (i < 8) {
          _modules[i + 1][8] = mod;
        } else {
          _modules[_moduleCount - 15 + i][8] = mod;
        }
      }

      // horizontal
      for (var i = 0; i < 15; i += 1) {

        var mod = (!test && ( (bits >> i) & 1) == 1);

        if (i < 8) {
          _modules[8][_moduleCount - i - 1] = mod;
        } else if (i < 9) {
          _modules[8][15 - i - 1 + 1] = mod;
        } else {
          _modules[8][15 - i - 1] = mod;
        }
      }

      // fixed module
      _modules[_moduleCount - 8][8] = (!test);
    };

    var mapData = function(data, maskPattern) {

      var inc = -1;
      var row = _moduleCount - 1;
      var bitIndex = 7;
      var byteIndex = 0;
      var maskFunc = QRUtil.getMaskFunction(maskPattern);

      for (var col = _moduleCount - 1; col > 0; col -= 2) {

        if (col == 6) col -= 1;

        while (true) {

          for (var c = 0; c < 2; c += 1) {

            if (_modules[row][col - c] == null) {

              var dark = false;

              if (byteIndex < data.length) {
                dark = ( ( (data[byteIndex] >>> bitIndex) & 1) == 1);
              }

              var mask = maskFunc(row, col - c);

              if (mask) {
                dark = !dark;
              }

              _modules[row][col - c] = dark;
              bitIndex -= 1;

              if (bitIndex == -1) {
                byteIndex += 1;
                bitIndex = 7;
              }
            }
          }

          row += inc;

          if (row < 0 || _moduleCount <= row) {
            row -= inc;
            inc = -inc;
            break;
          }
        }
      }
    };

    var createBytes = function(buffer, rsBlocks) {

      var offset = 0;

      var maxDcCount = 0;
      var maxEcCount = 0;

      var dcdata = new Array(rsBlocks.length);
      var ecdata = new Array(rsBlocks.length);

      for (var r = 0; r < rsBlocks.length; r += 1) {

        var dcCount = rsBlocks[r].dataCount;
        var ecCount = rsBlocks[r].totalCount - dcCount;

        maxDcCount = Math.max(maxDcCount, dcCount);
        maxEcCount = Math.max(maxEcCount, ecCount);

        dcdata[r] = new Array(dcCount);

        for (var i = 0; i < dcdata[r].length; i += 1) {
          dcdata[r][i] = 0xff & buffer.getBuffer()[i + offset];
        }
        offset += dcCount;

        var rsPoly = QRUtil.getErrorCorrectPolynomial(ecCount);
        var rawPoly = qrPolynomial(dcdata[r], rsPoly.getLength() - 1);

        var modPoly = rawPoly.mod(rsPoly);
        ecdata[r] = new Array(rsPoly.getLength() - 1);
        for (var i = 0; i < ecdata[r].length; i += 1) {
          var modIndex = i + modPoly.getLength() - ecdata[r].length;
          ecdata[r][i] = (modIndex >= 0)? modPoly.getAt(modIndex) : 0;
        }
      }

      var totalCodeCount = 0;
      for (var i = 0; i < rsBlocks.length; i += 1) {
        totalCodeCount += rsBlocks[i].totalCount;
      }

      var data = new Array(totalCodeCount);
      var index = 0;

      for (var i = 0; i < maxDcCount; i += 1) {
        for (var r = 0; r < rsBlocks.length; r += 1) {
          if (i < dcdata[r].length) {
            data[index] = dcdata[r][i];
            index += 1;
          }
        }
      }

      for (var i = 0; i < maxEcCount; i += 1) {
        for (var r = 0; r < rsBlocks.length; r += 1) {
          if (i < ecdata[r].length) {
            data[index] = ecdata[r][i];
            index += 1;
          }
        }
      }

      return data;
    };

    var createData = function(typeNumber, errorCorrectionLevel, dataList) {

      var rsBlocks = QRRSBlock.getRSBlocks(typeNumber, errorCorrectionLevel);

      var buffer = qrBitBuffer();

      for (var i = 0; i < dataList.length; i += 1) {
        var data = dataList[i];
        buffer.put(data.getMode(), 4);
        buffer.put(data.getLength(), QRUtil.getLengthInBits(data.getMode(), typeNumber) );
        data.write(buffer);
      }

      // calc num max data.
      var totalDataCount = 0;
      for (var i = 0; i < rsBlocks.length; i += 1) {
        totalDataCount += rsBlocks[i].dataCount;
      }

      if (buffer.getLengthInBits() > totalDataCount * 8) {
        throw 'code length overflow. ('
          + buffer.getLengthInBits()
          + '>'
          + totalDataCount * 8
          + ')';
      }

      // end code
      if (buffer.getLengthInBits() + 4 <= totalDataCount * 8) {
        buffer.put(0, 4);
      }

      // padding
      while (buffer.getLengthInBits() % 8 != 0) {
        buffer.putBit(false);
      }

      // padding
      while (true) {

        if (buffer.getLengthInBits() >= totalDataCount * 8) {
          break;
        }
        buffer.put(PAD0, 8);

        if (buffer.getLengthInBits() >= totalDataCount * 8) {
          break;
        }
        buffer.put(PAD1, 8);
      }

      return createBytes(buffer, rsBlocks);
    };

    _this.addData = function(data, mode) {

      mode = mode || 'Byte';

      var newData = null;

      switch(mode) {
      case 'Numeric' :
        newData = qrNumber(data);
        break;
      case 'Alphanumeric' :
        newData = qrAlphaNum(data);
        break;
      case 'Byte' :
        newData = qr8BitByte(data);
        break;
      case 'Kanji' :
        newData = qrKanji(data);
        break;
      default :
        throw 'mode:' + mode;
      }

      _dataList.push(newData);
      _dataCache = null;
    };

    _this.isDark = function(row, col) {
      if (row < 0 || _moduleCount <= row || col < 0 || _moduleCount <= col) {
        throw row + ',' + col;
      }
      return _modules[row][col];
    };

    _this.getModuleCount = function() {
      return _moduleCount;
    };

    _this.make = function() {
      if (_typeNumber < 1) {
        var typeNumber = 1;

        for (; typeNumber < 40; typeNumber++) {
          var rsBlocks = QRRSBlock.getRSBlocks(typeNumber, _errorCorrectionLevel);
          var buffer = qrBitBuffer();

          for (var i = 0; i < _dataList.length; i++) {
            var data = _dataList[i];
            buffer.put(data.getMode(), 4);
            buffer.put(data.getLength(), QRUtil.getLengthInBits(data.getMode(), typeNumber) );
            data.write(buffer);
          }

          var totalDataCount = 0;
          for (var i = 0; i < rsBlocks.length; i++) {
            totalDataCount += rsBlocks[i].dataCount;
          }

          if (buffer.getLengthInBits() <= totalDataCount * 8) {
            break;
          }
        }

        _typeNumber = typeNumber;
      }

      makeImpl(false, getBestMaskPattern() );
    };

    _this.createTableTag = function(cellSize, margin) {

      cellSize = cellSize || 2;
      margin = (typeof margin == 'undefined')? cellSize * 4 : margin;

      var qrHtml = '';

      qrHtml += '<table style="';
      qrHtml += ' border-width: 0px; border-style: none;';
      qrHtml += ' border-collapse: collapse;';
      qrHtml += ' padding: 0px; margin: ' + margin + 'px;';
      qrHtml += '">';
      qrHtml += '<tbody>';

      for (var r = 0; r < _this.getModuleCount(); r += 1) {

        qrHtml += '<tr>';

        for (var c = 0; c < _this.getModuleCount(); c += 1) {
          qrHtml += '<td style="';
          qrHtml += ' border-width: 0px; border-style: none;';
          qrHtml += ' border-collapse: collapse;';
          qrHtml += ' padding: 0px; margin: 0px;';
          qrHtml += ' width: ' + cellSize + 'px;';
          qrHtml += ' height: ' + cellSize + 'px;';
          qrHtml += ' background-color: ';
          qrHtml += _this.isDark(r, c)? '#000000' : '#ffffff';
          qrHtml += ';';
          qrHtml += '"/>';
        }

        qrHtml += '</tr>';
      }

      qrHtml += '</tbody>';
      qrHtml += '</table>';

      return qrHtml;
    };

    _this.createSvgTag = function(cellSize, margin, alt, title) {

      var opts = {};
      if (typeof arguments[0] == 'object') {
        // Called by options.
        opts = arguments[0];
        // overwrite cellSize and margin.
        cellSize = opts.cellSize;
        margin = opts.margin;
        alt = opts.alt;
        title = opts.title;
      }

      cellSize = cellSize || 2;
      margin = (typeof margin == 'undefined')? cellSize * 4 : margin;

      // Compose alt property surrogate
      alt = (typeof alt === 'string') ? {text: alt} : alt || {};
      alt.text = alt.text || null;
      alt.id = (alt.text) ? alt.id || 'qrcode-description' : null;

      // Compose title property surrogate
      title = (typeof title === 'string') ? {text: title} : title || {};
      title.text = title.text || null;
      title.id = (title.text) ? title.id || 'qrcode-title' : null;

      var size = _this.getModuleCount() * cellSize + margin * 2;
      var c, mc, r, mr, qrSvg='', rect;

      rect = 'l' + cellSize + ',0 0,' + cellSize +
        ' -' + cellSize + ',0 0,-' + cellSize + 'z ';

      qrSvg += '<svg version="1.1" xmlns="http://www.w3.org/2000/svg"';
      qrSvg += !opts.scalable ? ' width="' + size + 'px" height="' + size + 'px"' : '';
      qrSvg += ' viewBox="0 0 ' + size + ' ' + size + '" ';
      qrSvg += ' preserveAspectRatio="xMinYMin meet"';
      qrSvg += (title.text || alt.text) ? ' role="img" aria-labelledby="' +
          escapeXml([title.id, alt.id].join(' ').trim() ) + '"' : '';
      qrSvg += '>';
      qrSvg += (title.text) ? '<title id="' + escapeXml(title.id) + '">' +
          escapeXml(title.text) + '</title>' : '';
      qrSvg += (alt.text) ? '<description id="' + escapeXml(alt.id) + '">' +
          escapeXml(alt.text) + '</description>' : '';
      qrSvg += '<rect width="100%" height="100%" fill="white" cx="0" cy="0"/>';
      qrSvg += '<path d="';

      for (r = 0; r < _this.getModuleCount(); r += 1) {
        mr = r * cellSize + margin;
        for (c = 0; c < _this.getModuleCount(); c += 1) {
          if (_this.isDark(r, c) ) {
            mc = c*cellSize+margin;
            qrSvg += 'M' + mc + ',' + mr + rect;
          }
        }
      }

      qrSvg += '" stroke="transparent" fill="black"/>';
      qrSvg += '</svg>';

      return qrSvg;
    };

    _this.createDataURL = function(cellSize, margin) {

      cellSize = cellSize || 2;
      margin = (typeof margin == 'undefined')? cellSize * 4 : margin;

      var size = _this.getModuleCount() * cellSize + margin * 2;
      var min = margin;
      var max = size - margin;

      return createDataURL(size, size, function(x, y) {
        if (min <= x && x < max && min <= y && y < max) {
          var c = Math.floor( (x - min) / cellSize);
          var r = Math.floor( (y - min) / cellSize);
          return _this.isDark(r, c)? 0 : 1;
        } else {
          return 1;
        }
      } );
    };

    _this.createImgTag = function(cellSize, margin, alt) {

      cellSize = cellSize || 2;
      margin = (typeof margin == 'undefined')? cellSize * 4 : margin;

      var size = _this.getModuleCount() * cellSize + margin * 2;

      var img = '';
      img += '<img';
      img += '\u0020src="';
      img += _this.createDataURL(cellSize, margin);
      img += '"';
      img += '\u0020width="';
      img += size;
      img += '"';
      img += '\u0020height="';
      img += size;
      img += '"';
      if (alt) {
        img += '\u0020alt="';
        img += escapeXml(alt);
        img += '"';
      }
      img += '/>';

      return img;
    };

    var escapeXml = function(s) {
      var escaped = '';
      for (var i = 0; i < s.length; i += 1) {
        var c = s.charAt(i);
        switch(c) {
        case '<': escaped += '&lt;'; break;
        case '>': escaped += '&gt;'; break;
        case '&': escaped += '&amp;'; break;
        case '"': escaped += '&quot;'; break;
        default : escaped += c; break;
        }
      }
      return escaped;
    };

    var _createHalfASCII = function(margin) {
      var cellSize = 1;
      margin = (typeof margin == 'undefined')? cellSize * 2 : margin;

      var size = _this.getModuleCount() * cellSize + margin * 2;
      var min = margin;
      var max = size - margin;

      var y, x, r1, r2, p;

      var blocks = {
        '██': '█',
        '█ ': '▀',
        ' █': '▄',
        '  ': ' '
      };

      var blocksLastLineNoMargin = {
        '██': '▀',
        '█ ': '▀',
        ' █': ' ',
        '  ': ' '
      };

      var ascii = '';
      for (y = 0; y < size; y += 2) {
        r1 = Math.floor((y - min) / cellSize);
        r2 = Math.floor((y + 1 - min) / cellSize);
        for (x = 0; x < size; x += 1) {
          p = '█';

          if (min <= x && x < max && min <= y && y < max && _this.isDark(r1, Math.floor((x - min) / cellSize))) {
            p = ' ';
          }

          if (min <= x && x < max && min <= y+1 && y+1 < max && _this.isDark(r2, Math.floor((x - min) / cellSize))) {
            p += ' ';
          }
          else {
            p += '█';
          }

          // Output 2 characters per pixel, to create full square. 1 character per pixels gives only half width of square.
          ascii += (margin < 1 && y+1 >= max) ? blocksLastLineNoMargin[p] : blocks[p];
        }

        ascii += '\n';
      }

      if (size % 2 && margin > 0) {
        return ascii.substring(0, ascii.length - size - 1) + Array(size+1).join('▀');
      }

      return ascii.substring(0, ascii.length-1);
    };

    _this.createASCII = function(cellSize, margin) {
      cellSize = cellSize || 1;

      if (cellSize < 2) {
        return _createHalfASCII(margin);
      }

      cellSize -= 1;
      margin = (typeof margin == 'undefined')? cellSize * 2 : margin;

      var size = _this.getModuleCount() * cellSize + margin * 2;
      var min = margin;
      var max = size - margin;

      var y, x, r, p;

      var white = Array(cellSize+1).join('██');
      var black = Array(cellSize+1).join('  ');

      var ascii = '';
      var line = '';
      for (y = 0; y < size; y += 1) {
        r = Math.floor( (y - min) / cellSize);
        line = '';
        for (x = 0; x < size; x += 1) {
          p = 1;

          if (min <= x && x < max && min <= y && y < max && _this.isDark(r, Math.floor((x - min) / cellSize))) {
            p = 0;
          }

          // Output 2 characters per pixel, to create full square. 1 character per pixels gives only half width of square.
          line += p ? white : black;
        }

        for (r = 0; r < cellSize; r += 1) {
          ascii += line + '\n';
        }
      }

      return ascii.substring(0, ascii.length-1);
    };

    _this.renderTo2dContext = function(context, cellSize) {
      cellSize = cellSize || 2;
      var length = _this.getModuleCount();
      for (var row = 0; row < length; row++) {
        for (var col = 0; col < length; col++) {
          context.fillStyle = _this.isDark(row, col) ? 'black' : 'white';
          context.fillRect(row * cellSize, col * cellSize, cellSize, cellSize);
        }
      }
    }

    return _this;
  };

  //---------------------------------------------------------------------
  // qrcode.stringToBytes
  //---------------------------------------------------------------------

  qrcode.stringToBytesFuncs = {
    'default' : function(s) {
      var bytes = [];
      for (var i = 0; i < s.length; i += 1) {
        var c = s.charCodeAt(i);
        bytes.push(c & 0xff);
      }
      return bytes;
    }
  };

  qrcode.stringToBytes = qrcode.stringToBytesFuncs['default'];

  //---------------------------------------------------------------------
  // qrcode.createStringToBytes
  //---------------------------------------------------------------------

  /**
   * @param unicodeData base64 string of byte array.
   * [16bit Unicode],[16bit Bytes], ...
   * @param numChars
   */
  qrcode.createStringToBytes = function(unicodeData, numChars) {

    // create conversion map.

    var unicodeMap = function() {

      var bin = base64DecodeInputStream(unicodeData);
      var read = function() {
        var b = bin.read();
        if (b == -1) throw 'eof';
        return b;
      };

      var count = 0;
      var unicodeMap = {};
      while (true) {
        var b0 = bin.read();
        if (b0 == -1) break;
        var b1 = read();
        var b2 = read();
        var b3 = read();
        var k = String.fromCharCode( (b0 << 8) | b1);
        var v = (b2 << 8) | b3;
        unicodeMap[k] = v;
        count += 1;
      }
      if (count != numChars) {
        throw count + ' != ' + numChars;
      }

      return unicodeMap;
    }();

    var unknownChar = '?'.charCodeAt(0);

    return function(s) {
      var bytes = [];
      for (var i = 0; i < s.length; i += 1) {
        var c = s.charCodeAt(i);
        if (c < 128) {
          bytes.push(c);
        } else {
          var b = unicodeMap[s.charAt(i)];
          if (typeof b == 'number') {
            if ( (b & 0xff) == b) {
              // 1byte
              bytes.push(b);
            } else {
              // 2bytes
              bytes.push(b >>> 8);
              bytes.push(b & 0xff);
            }
          } else {
            bytes.push(unknownChar);
          }
        }
      }
      return bytes;
    };
  };

  //---------------------------------------------------------------------
  // QRMode
  //---------------------------------------------------------------------

  var QRMode = {
    MODE_NUMBER :    1 << 0,
    MODE_ALPHA_NUM : 1 << 1,
    MODE_8BIT_BYTE : 1 << 2,
    MODE_KANJI :     1 << 3
  };

  //---------------------------------------------------------------------
  // QRErrorCorrectionLevel
  //---------------------------------------------------------------------

  var QRErrorCorrectionLevel = {
    L : 1,
    M : 0,
    Q : 3,
    H : 2
  };

  //---------------------------------------------------------------------
  // QRMaskPattern
  //---------------------------------------------------------------------

  var QRMaskPattern = {
    PATTERN000 : 0,
    PATTERN001 : 1,
    PATTERN010 : 2,
    PATTERN011 : 3,
    PATTERN100 : 4,
    PATTERN101 : 5,
    PATTERN110 : 6,
    PATTERN111 : 7
  };

  //---------------------------------------------------------------------
  // QRUtil
  //---------------------------------------------------------------------

  var QRUtil = function() {

    var PATTERN_POSITION_TABLE = [
      [],
      [6, 18],
      [6, 22],
      [6, 26],
      [6, 30],
      [6, 34],
      [6, 22, 38],
      [6, 24, 42],
      [6, 26, 46],
      [6, 28, 50],
      [6, 30, 54],
      [6, 32, 58],
      [6, 34, 62],
      [6, 26, 46, 66],
      [6, 26, 48, 70],
      [6, 26, 50, 74],
      [6, 30, 54, 78],
      [6, 30, 56, 82],
      [6, 30, 58, 86],
      [6, 34, 62, 90],
      [6, 28, 50, 72, 94],
      [6, 26, 50, 74, 98],
      [6, 30, 54, 78, 102],
      [6, 28, 54, 80, 106],
      [6, 32, 58, 84, 110],
      [6, 30, 58, 86, 114],
      [6, 34, 62, 90, 118],
      [6, 26, 50, 74, 98, 122],
      [6, 30, 54, 78, 102, 126],
      [6, 26, 52, 78, 104, 130],
      [6, 30, 56, 82, 108, 134],
      [6, 34, 60, 86, 112, 138],
      [6, 30, 58, 86, 114, 142],
      [6, 34, 62, 90, 118, 146],
      [6, 30, 54, 78, 102, 126, 150],
      [6, 24, 50, 76, 102, 128, 154],
      [6, 28, 54, 80, 106, 132, 158],
      [6, 32, 58, 84, 110, 136, 162],
      [6, 26, 54, 82, 110, 138, 166],
      [6, 30, 58, 86, 114, 142, 170]
    ];
    var G15 = (1 << 10) | (1 << 8) | (1 << 5) | (1 << 4) | (1 << 2) | (1 << 1) | (1 << 0);
    var G18 = (1 << 12) | (1 << 11) | (1 << 10) | (1 << 9) | (1 << 8) | (1 << 5) | (1 << 2) | (1 << 0);
    var G15_MASK = (1 << 14) | (1 << 12) | (1 << 10) | (1 << 4) | (1 << 1);

    var _this = {};

    var getBCHDigit = function(data) {
      var digit = 0;
      while (data != 0) {
        digit += 1;
        data >>>= 1;
      }
      return digit;
    };

    _this.getBCHTypeInfo = function(data) {
      var d = data << 10;
      while (getBCHDigit(d) - getBCHDigit(G15) >= 0) {
        d ^= (G15 << (getBCHDigit(d) - getBCHDigit(G15) ) );
      }
      return ( (data << 10) | d) ^ G15_MASK;
    };

    _this.getBCHTypeNumber = function(data) {
      var d = data << 12;
      while (getBCHDigit(d) - getBCHDigit(G18) >= 0) {
        d ^= (G18 << (getBCHDigit(d) - getBCHDigit(G18) ) );
      }
      return (data << 12) | d;
    };

    _this.getPatternPosition = function(typeNumber) {
      return PATTERN_POSITION_TABLE[typeNumber - 1];
    };

    _this.getMaskFunction = function(maskPattern) {

      switch (maskPattern) {

      case QRMaskPattern.PATTERN000 :
        return function(i, j) { return (i + j) % 2 == 0; };
      case QRMaskPattern.PATTERN001 :
        return function(i, j) { return i % 2 == 0; };
      case QRMaskPattern.PATTERN010 :
        return function(i, j) { return j % 3 == 0; };
      case QRMaskPattern.PATTERN011 :
        return function(i, j) { return (i + j) % 3 == 0; };
      case QRMaskPattern.PATTERN100 :
        return function(i, j) { return (Math.floor(i / 2) + Math.floor(j / 3) ) % 2 == 0; };
      case QRMaskPattern.PATTERN101 :
        return function(i, j) { return (i * j) % 2 + (i * j) % 3 == 0; };
      case QRMaskPattern.PATTERN110 :
        return function(i, j) { return ( (i * j) % 2 + (i * j) % 3) % 2 == 0; };
      case QRMaskPattern.PATTERN111 :
        return function(i, j) { return ( (i * j) % 3 + (i + j) % 2) % 2 == 0; };

      default :
        throw 'bad maskPattern:' + maskPattern;
      }
    };

    _this.getErrorCorrectPolynomial = function(errorCorrectLength) {
      var a = qrPolynomial([1], 0);
      for (var i = 0; i < errorCorrectLength; i += 1) {
        a = a.multiply(qrPolynomial([1, QRMath.gexp(i)], 0) );
      }
      return a;
    };

    _this.getLengthInBits = function(mode, type) {

      if (1 <= type && type < 10) {

        // 1 - 9

        switch(mode) {
        case QRMode.MODE_NUMBER    : return 10;
        case QRMode.MODE_ALPHA_NUM : return 9;
        case QRMode.MODE_8BIT_BYTE : return 8;
        case QRMode.MODE_KANJI     : return 8;
        default :
          throw 'mode:' + mode;
        }

      } else if (type < 27) {

        // 10 - 26

        switch(mode) {
        case QRMode.MODE_NUMBER    : return 12;
        case QRMode.MODE_ALPHA_NUM : return 11;
        case QRMode.MODE_8BIT_BYTE : return 16;
        case QRMode.MODE_KANJI     : return 10;
        default :
          throw 'mode:' + mode;
        }

      } else if (type < 41) {

        // 27 - 40

        switch(mode) {
        case QRMode.MODE_NUMBER    : return 14;
        case QRMode.MODE_ALPHA_NUM : return 13;
        case QRMode.MODE_8BIT_BYTE : return 16;
        case QRMode.MODE_KANJI     : return 12;
        default :
          throw 'mode:' + mode;
        }

      } else {
        throw 'type:' + type;
      }
    };

    _this.getLostPoint = function(qrcode) {

      var moduleCount = qrcode.getModuleCount();

      var lostPoint = 0;

      // LEVEL1

      for (var row = 0; row < moduleCount; row += 1) {
        for (var col = 0; col < moduleCount; col += 1) {

          var sameCount = 0;
          var dark = qrcode.isDark(row, col);

          for (var r = -1; r <= 1; r += 1) {

            if (row + r < 0 || moduleCount <= row + r) {
              continue;
            }

            for (var c = -1; c <= 1; c += 1) {

              if (col + c < 0 || moduleCount <= col + c) {
                continue;
              }

              if (r == 0 && c == 0) {
                continue;
              }

              if (dark == qrcode.isDark(row + r, col + c) ) {
                sameCount += 1;
              }
            }
          }

          if (sameCount > 5) {
            lostPoint += (3 + sameCount - 5);
          }
        }
      };

      // LEVEL2

      for (var row = 0; row < moduleCount - 1; row += 1) {
        for (var col = 0; col < moduleCount - 1; col += 1) {
          var count = 0;
          if (qrcode.isDark(row, col) ) count += 1;
          if (qrcode.isDark(row + 1, col) ) count += 1;
          if (qrcode.isDark(row, col + 1) ) count += 1;
          if (qrcode.isDark(row + 1, col + 1) ) count += 1;
          if (count == 0 || count == 4) {
            lostPoint += 3;
          }
        }
      }

      // LEVEL3

      for (var row = 0; row < moduleCount; row += 1) {
        for (var col = 0; col < moduleCount - 6; col += 1) {
          if (qrcode.isDark(row, col)
              && !qrcode.isDark(row, col + 1)
              &&  qrcode.isDark(row, col + 2)
              &&  qrcode.isDark(row, col + 3)
              &&  qrcode.isDark(row, col + 4)
              && !qrcode.isDark(row, col + 5)
              &&  qrcode.isDark(row, col + 6) ) {
            lostPoint += 40;
          }
        }
      }

      for (var col = 0; col < moduleCount; col += 1) {
        for (var row = 0; row < moduleCount - 6; row += 1) {
          if (qrcode.isDark(row, col)
              && !qrcode.isDark(row + 1, col)
              &&  qrcode.isDark(row + 2, col)
              &&  qrcode.isDark(row + 3, col)
              &&  qrcode.isDark(row + 4, col)
              && !qrcode.isDark(row + 5, col)
              &&  qrcode.isDark(row + 6, col) ) {
            lostPoint += 40;
          }
        }
      }

      // LEVEL4

      var darkCount = 0;

      for (var col = 0; col < moduleCount; col += 1) {
        for (var row = 0; row < moduleCount; row += 1) {
          if (qrcode.isDark(row, col) ) {
            darkCount += 1;
          }
        }
      }

      var ratio = Math.abs(100 * darkCount / moduleCount / moduleCount - 50) / 5;
      lostPoint += ratio * 10;

      return lostPoint;
    };

    return _this;
  }();

  //---------------------------------------------------------------------
  // QRMath
  //---------------------------------------------------------------------

  var QRMath = function() {

    var EXP_TABLE = new Array(256);
    var LOG_TABLE = new Array(256);

    // initialize tables
    for (var i = 0; i < 8; i += 1) {
      EXP_TABLE[i] = 1 << i;
    }
    for (var i = 8; i < 256; i += 1) {
      EXP_TABLE[i] = EXP_TABLE[i - 4]
        ^ EXP_TABLE[i - 5]
        ^ EXP_TABLE[i - 6]
        ^ EXP_TABLE[i - 8];
    }
    for (var i = 0; i < 255; i += 1) {
      LOG_TABLE[EXP_TABLE[i] ] = i;
    }

    var _this = {};

    _this.glog = function(n) {

      if (n < 1) {
        throw 'glog(' + n + ')';
      }

      return LOG_TABLE[n];
    };

    _this.gexp = function(n) {

      while (n < 0) {
        n += 255;
      }

      while (n >= 256) {
        n -= 255;
      }

      return EXP_TABLE[n];
    };

    return _this;
  }();

  //---------------------------------------------------------------------
  // qrPolynomial
  //---------------------------------------------------------------------

  function qrPolynomial(num, shift) {

    if (typeof num.length == 'undefined') {
      throw num.length + '/' + shift;
    }

    var _num = function() {
      var offset = 0;
      while (offset < num.length && num[offset] == 0) {
        offset += 1;
      }
      var _num = new Array(num.length - offset + shift);
      for (var i = 0; i < num.length - offset; i += 1) {
        _num[i] = num[i + offset];
      }
      return _num;
    }();

    var _this = {};

    _this.getAt = function(index) {
      return _num[index];
    };

    _this.getLength = function() {
      return _num.length;
    };

    _this.multiply = function(e) {

      var num = new Array(_this.getLength() + e.getLength() - 1);

      for (var i = 0; i < _this.getLength(); i += 1) {
        for (var j = 0; j < e.getLength(); j += 1) {
          num[i + j] ^= QRMath.gexp(QRMath.glog(_this.getAt(i) ) + QRMath.glog(e.getAt(j) ) );
        }
      }

      return qrPolynomial(num, 0);
    };

    _this.mod = function(e) {

      if (_this.getLength() - e.getLength() < 0) {
        return _this;
      }

      var ratio = QRMath.glog(_this.getAt(0) ) - QRMath.glog(e.getAt(0) );

      var num = new Array(_this.getLength() );
      for (var i = 0; i < _this.getLength(); i += 1) {
        num[i] = _this.getAt(i);
      }

      for (var i = 0; i < e.getLength(); i += 1) {
        num[i] ^= QRMath.gexp(QRMath.glog(e.getAt(i) ) + ratio);
      }

      // recursive call
      return qrPolynomial(num, 0).mod(e);
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // QRRSBlock
  //---------------------------------------------------------------------

  var QRRSBlock = function() {

    var RS_BLOCK_TABLE = [

      // L
      // M
      // Q
      // H

      // 1
      [1, 26, 19],
      [1, 26, 16],
      [1, 26, 13],
      [1, 26, 9],

      // 2
      [1, 44, 34],
      [1, 44, 28],
      [1, 44, 22],
      [1, 44, 16],

      // 3
      [1, 70, 55],
      [1, 70, 44],
      [2, 35, 17],
      [2, 35, 13],

      // 4
      [1, 100, 80],
      [2, 50, 32],
      [2, 50, 24],
      [4, 25, 9],

      // 5
      [1, 134, 108],
      [2, 67, 43],
      [2, 33, 15, 2, 34, 16],
      [2, 33, 11, 2, 34, 12],

      // 6
      [2, 86, 68],
      [4, 43, 27],
      [4, 43, 19],
      [4, 43, 15],

      // 7
      [2, 98, 78],
      [4, 49, 31],
      [2, 32, 14, 4, 33, 15],
      [4, 39, 13, 1, 40, 14],

      // 8
      [2, 121, 97],
      [2, 60, 38, 2, 61, 39],
      [4, 40, 18, 2, 41, 19],
      [4, 40, 14, 2, 41, 15],

      // 9
      [2, 146, 116],
      [3, 58, 36, 2, 59, 37],
      [4, 36, 16, 4, 37, 17],
      [4, 36, 12, 4, 37, 13],

      // 10
      [2, 86, 68, 2, 87, 69],
      [4, 69, 43, 1, 70, 44],
      [6, 43, 19, 2, 44, 20],
      [6, 43, 15, 2, 44, 16],

      // 11
      [4, 101, 81],
      [1, 80, 50, 4, 81, 51],
      [4, 50, 22, 4, 51, 23],
      [3, 36, 12, 8, 37, 13],

      // 12
      [2, 116, 92, 2, 117, 93],
      [6, 58, 36, 2, 59, 37],
      [4, 46, 20, 6, 47, 21],
      [7, 42, 14, 4, 43, 15],

      // 13
      [4, 133, 107],
      [8, 59, 37, 1, 60, 38],
      [8, 44, 20, 4, 45, 21],
      [12, 33, 11, 4, 34, 12],

      // 14
      [3, 145, 115, 1, 146, 116],
      [4, 64, 40, 5, 65, 41],
      [11, 36, 16, 5, 37, 17],
      [11, 36, 12, 5, 37, 13],

      // 15
      [5, 109, 87, 1, 110, 88],
      [5, 65, 41, 5, 66, 42],
      [5, 54, 24, 7, 55, 25],
      [11, 36, 12, 7, 37, 13],

      // 16
      [5, 122, 98, 1, 123, 99],
      [7, 73, 45, 3, 74, 46],
      [15, 43, 19, 2, 44, 20],
      [3, 45, 15, 13, 46, 16],

      // 17
      [1, 135, 107, 5, 136, 108],
      [10, 74, 46, 1, 75, 47],
      [1, 50, 22, 15, 51, 23],
      [2, 42, 14, 17, 43, 15],

      // 18
      [5, 150, 120, 1, 151, 121],
      [9, 69, 43, 4, 70, 44],
      [17, 50, 22, 1, 51, 23],
      [2, 42, 14, 19, 43, 15],

      // 19
      [3, 141, 113, 4, 142, 114],
      [3, 70, 44, 11, 71, 45],
      [17, 47, 21, 4, 48, 22],
      [9, 39, 13, 16, 40, 14],

      // 20
      [3, 135, 107, 5, 136, 108],
      [3, 67, 41, 13, 68, 42],
      [15, 54, 24, 5, 55, 25],
      [15, 43, 15, 10, 44, 16],

      // 21
      [4, 144, 116, 4, 145, 117],
      [17, 68, 42],
      [17, 50, 22, 6, 51, 23],
      [19, 46, 16, 6, 47, 17],

      // 22
      [2, 139, 111, 7, 140, 112],
      [17, 74, 46],
      [7, 54, 24, 16, 55, 25],
      [34, 37, 13],

      // 23
      [4, 151, 121, 5, 152, 122],
      [4, 75, 47, 14, 76, 48],
      [11, 54, 24, 14, 55, 25],
      [16, 45, 15, 14, 46, 16],

      // 24
      [6, 147, 117, 4, 148, 118],
      [6, 73, 45, 14, 74, 46],
      [11, 54, 24, 16, 55, 25],
      [30, 46, 16, 2, 47, 17],

      // 25
      [8, 132, 106, 4, 133, 107],
      [8, 75, 47, 13, 76, 48],
      [7, 54, 24, 22, 55, 25],
      [22, 45, 15, 13, 46, 16],

      // 26
      [10, 142, 114, 2, 143, 115],
      [19, 74, 46, 4, 75, 47],
      [28, 50, 22, 6, 51, 23],
      [33, 46, 16, 4, 47, 17],

      // 27
      [8, 152, 122, 4, 153, 123],
      [22, 73, 45, 3, 74, 46],
      [8, 53, 23, 26, 54, 24],
      [12, 45, 15, 28, 46, 16],

      // 28
      [3, 147, 117, 10, 148, 118],
      [3, 73, 45, 23, 74, 46],
      [4, 54, 24, 31, 55, 25],
      [11, 45, 15, 31, 46, 16],

      // 29
      [7, 146, 116, 7, 147, 117],
      [21, 73, 45, 7, 74, 46],
      [1, 53, 23, 37, 54, 24],
      [19, 45, 15, 26, 46, 16],

      // 30
      [5, 145, 115, 10, 146, 116],
      [19, 75, 47, 10, 76, 48],
      [15, 54, 24, 25, 55, 25],
      [23, 45, 15, 25, 46, 16],

      // 31
      [13, 145, 115, 3, 146, 116],
      [2, 74, 46, 29, 75, 47],
      [42, 54, 24, 1, 55, 25],
      [23, 45, 15, 28, 46, 16],

      // 32
      [17, 145, 115],
      [10, 74, 46, 23, 75, 47],
      [10, 54, 24, 35, 55, 25],
      [19, 45, 15, 35, 46, 16],

      // 33
      [17, 145, 115, 1, 146, 116],
      [14, 74, 46, 21, 75, 47],
      [29, 54, 24, 19, 55, 25],
      [11, 45, 15, 46, 46, 16],

      // 34
      [13, 145, 115, 6, 146, 116],
      [14, 74, 46, 23, 75, 47],
      [44, 54, 24, 7, 55, 25],
      [59, 46, 16, 1, 47, 17],

      // 35
      [12, 151, 121, 7, 152, 122],
      [12, 75, 47, 26, 76, 48],
      [39, 54, 24, 14, 55, 25],
      [22, 45, 15, 41, 46, 16],

      // 36
      [6, 151, 121, 14, 152, 122],
      [6, 75, 47, 34, 76, 48],
      [46, 54, 24, 10, 55, 25],
      [2, 45, 15, 64, 46, 16],

      // 37
      [17, 152, 122, 4, 153, 123],
      [29, 74, 46, 14, 75, 47],
      [49, 54, 24, 10, 55, 25],
      [24, 45, 15, 46, 46, 16],

      // 38
      [4, 152, 122, 18, 153, 123],
      [13, 74, 46, 32, 75, 47],
      [48, 54, 24, 14, 55, 25],
      [42, 45, 15, 32, 46, 16],

      // 39
      [20, 147, 117, 4, 148, 118],
      [40, 75, 47, 7, 76, 48],
      [43, 54, 24, 22, 55, 25],
      [10, 45, 15, 67, 46, 16],

      // 40
      [19, 148, 118, 6, 149, 119],
      [18, 75, 47, 31, 76, 48],
      [34, 54, 24, 34, 55, 25],
      [20, 45, 15, 61, 46, 16]
    ];

    var qrRSBlock = function(totalCount, dataCount) {
      var _this = {};
      _this.totalCount = totalCount;
      _this.dataCount = dataCount;
      return _this;
    };

    var _this = {};

    var getRsBlockTable = function(typeNumber, errorCorrectionLevel) {

      switch(errorCorrectionLevel) {
      case QRErrorCorrectionLevel.L :
        return RS_BLOCK_TABLE[(typeNumber - 1) * 4 + 0];
      case QRErrorCorrectionLevel.M :
        return RS_BLOCK_TABLE[(typeNumber - 1) * 4 + 1];
      case QRErrorCorrectionLevel.Q :
        return RS_BLOCK_TABLE[(typeNumber - 1) * 4 + 2];
      case QRErrorCorrectionLevel.H :
        return RS_BLOCK_TABLE[(typeNumber - 1) * 4 + 3];
      default :
        return undefined;
      }
    };

    _this.getRSBlocks = function(typeNumber, errorCorrectionLevel) {

      var rsBlock = getRsBlockTable(typeNumber, errorCorrectionLevel);

      if (typeof rsBlock == 'undefined') {
        throw 'bad rs block @ typeNumber:' + typeNumber +
            '/errorCorrectionLevel:' + errorCorrectionLevel;
      }

      var length = rsBlock.length / 3;

      var list = [];

      for (var i = 0; i < length; i += 1) {

        var count = rsBlock[i * 3 + 0];
        var totalCount = rsBlock[i * 3 + 1];
        var dataCount = rsBlock[i * 3 + 2];

        for (var j = 0; j < count; j += 1) {
          list.push(qrRSBlock(totalCount, dataCount) );
        }
      }

      return list;
    };

    return _this;
  }();

  //---------------------------------------------------------------------
  // qrBitBuffer
  //---------------------------------------------------------------------

  var qrBitBuffer = function() {

    var _buffer = [];
    var _length = 0;

    var _this = {};

    _this.getBuffer = function() {
      return _buffer;
    };

    _this.getAt = function(index) {
      var bufIndex = Math.floor(index / 8);
      return ( (_buffer[bufIndex] >>> (7 - index % 8) ) & 1) == 1;
    };

    _this.put = function(num, length) {
      for (var i = 0; i < length; i += 1) {
        _this.putBit( ( (num >>> (length - i - 1) ) & 1) == 1);
      }
    };

    _this.getLengthInBits = function() {
      return _length;
    };

    _this.putBit = function(bit) {

      var bufIndex = Math.floor(_length / 8);
      if (_buffer.length <= bufIndex) {
        _buffer.push(0);
      }

      if (bit) {
        _buffer[bufIndex] |= (0x80 >>> (_length % 8) );
      }

      _length += 1;
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // qrNumber
  //---------------------------------------------------------------------

  var qrNumber = function(data) {

    var _mode = QRMode.MODE_NUMBER;
    var _data = data;

    var _this = {};

    _this.getMode = function() {
      return _mode;
    };

    _this.getLength = function(buffer) {
      return _data.length;
    };

    _this.write = function(buffer) {

      var data = _data;

      var i = 0;

      while (i + 2 < data.length) {
        buffer.put(strToNum(data.substring(i, i + 3) ), 10);
        i += 3;
      }

      if (i < data.length) {
        if (data.length - i == 1) {
          buffer.put(strToNum(data.substring(i, i + 1) ), 4);
        } else if (data.length - i == 2) {
          buffer.put(strToNum(data.substring(i, i + 2) ), 7);
        }
      }
    };

    var strToNum = function(s) {
      var num = 0;
      for (var i = 0; i < s.length; i += 1) {
        num = num * 10 + chatToNum(s.charAt(i) );
      }
      return num;
    };

    var chatToNum = function(c) {
      if ('0' <= c && c <= '9') {
        return c.charCodeAt(0) - '0'.charCodeAt(0);
      }
      throw 'illegal char :' + c;
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // qrAlphaNum
  //---------------------------------------------------------------------

  var qrAlphaNum = function(data) {

    var _mode = QRMode.MODE_ALPHA_NUM;
    var _data = data;

    var _this = {};

    _this.getMode = function() {
      return _mode;
    };

    _this.getLength = function(buffer) {
      return _data.length;
    };

    _this.write = function(buffer) {

      var s = _data;

      var i = 0;

      while (i + 1 < s.length) {
        buffer.put(
          getCode(s.charAt(i) ) * 45 +
          getCode(s.charAt(i + 1) ), 11);
        i += 2;
      }

      if (i < s.length) {
        buffer.put(getCode(s.charAt(i) ), 6);
      }
    };

    var getCode = function(c) {

      if ('0' <= c && c <= '9') {
        return c.charCodeAt(0) - '0'.charCodeAt(0);
      } else if ('A' <= c && c <= 'Z') {
        return c.charCodeAt(0) - 'A'.charCodeAt(0) + 10;
      } else {
        switch (c) {
        case ' ' : return 36;
        case '$' : return 37;
        case '%' : return 38;
        case '*' : return 39;
        case '+' : return 40;
        case '-' : return 41;
        case '.' : return 42;
        case '/' : return 43;
        case ':' : return 44;
        default :
          throw 'illegal char :' + c;
        }
      }
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // qr8BitByte
  //---------------------------------------------------------------------

  var qr8BitByte = function(data) {

    var _mode = QRMode.MODE_8BIT_BYTE;
    var _data = data;
    var _bytes = qrcode.stringToBytes(data);

    var _this = {};

    _this.getMode = function() {
      return _mode;
    };

    _this.getLength = function(buffer) {
      return _bytes.length;
    };

    _this.write = function(buffer) {
      for (var i = 0; i < _bytes.length; i += 1) {
        buffer.put(_bytes[i], 8);
      }
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // qrKanji
  //---------------------------------------------------------------------

  var qrKanji = function(data) {

    var _mode = QRMode.MODE_KANJI;
    var _data = data;

    var stringToBytes = qrcode.stringToBytesFuncs['SJIS'];
    if (!stringToBytes) {
      throw 'sjis not supported.';
    }
    !function(c, code) {
      // self test for sjis support.
      var test = stringToBytes(c);
      if (test.length != 2 || ( (test[0] << 8) | test[1]) != code) {
        throw 'sjis not supported.';
      }
    }('\u53cb', 0x9746);

    var _bytes = stringToBytes(data);

    var _this = {};

    _this.getMode = function() {
      return _mode;
    };

    _this.getLength = function(buffer) {
      return ~~(_bytes.length / 2);
    };

    _this.write = function(buffer) {

      var data = _bytes;

      var i = 0;

      while (i + 1 < data.length) {

        var c = ( (0xff & data[i]) << 8) | (0xff & data[i + 1]);

        if (0x8140 <= c && c <= 0x9FFC) {
          c -= 0x8140;
        } else if (0xE040 <= c && c <= 0xEBBF) {
          c -= 0xC140;
        } else {
          throw 'illegal char at ' + (i + 1) + '/' + c;
        }

        c = ( (c >>> 8) & 0xff) * 0xC0 + (c & 0xff);

        buffer.put(c, 13);

        i += 2;
      }

      if (i < data.length) {
        throw 'illegal char at ' + (i + 1);
      }
    };

    return _this;
  };

  //=====================================================================
  // GIF Support etc.
  //

  //---------------------------------------------------------------------
  // byteArrayOutputStream
  //---------------------------------------------------------------------

  var byteArrayOutputStream = function() {

    var _bytes = [];

    var _this = {};

    _this.writeByte = function(b) {
      _bytes.push(b & 0xff);
    };

    _this.writeShort = function(i) {
      _this.writeByte(i);
      _this.writeByte(i >>> 8);
    };

    _this.writeBytes = function(b, off, len) {
      off = off || 0;
      len = len || b.length;
      for (var i = 0; i < len; i += 1) {
        _this.writeByte(b[i + off]);
      }
    };

    _this.writeString = function(s) {
      for (var i = 0; i < s.length; i += 1) {
        _this.writeByte(s.charCodeAt(i) );
      }
    };

    _this.toByteArray = function() {
      return _bytes;
    };

    _this.toString = function() {
      var s = '';
      s += '[';
      for (var i = 0; i < _bytes.length; i += 1) {
        if (i > 0) {
          s += ',';
        }
        s += _bytes[i];
      }
      s += ']';
      return s;
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // base64EncodeOutputStream
  //---------------------------------------------------------------------

  var base64EncodeOutputStream = function() {

    var _buffer = 0;
    var _buflen = 0;
    var _length = 0;
    var _base64 = '';

    var _this = {};

    var writeEncoded = function(b) {
      _base64 += String.fromCharCode(encode(b & 0x3f) );
    };

    var encode = function(n) {
      if (n < 0) {
        // error.
      } else if (n < 26) {
        return 0x41 + n;
      } else if (n < 52) {
        return 0x61 + (n - 26);
      } else if (n < 62) {
        return 0x30 + (n - 52);
      } else if (n == 62) {
        return 0x2b;
      } else if (n == 63) {
        return 0x2f;
      }
      throw 'n:' + n;
    };

    _this.writeByte = function(n) {

      _buffer = (_buffer << 8) | (n & 0xff);
      _buflen += 8;
      _length += 1;

      while (_buflen >= 6) {
        writeEncoded(_buffer >>> (_buflen - 6) );
        _buflen -= 6;
      }
    };

    _this.flush = function() {

      if (_buflen > 0) {
        writeEncoded(_buffer << (6 - _buflen) );
        _buffer = 0;
        _buflen = 0;
      }

      if (_length % 3 != 0) {
        // padding
        var padlen = 3 - _length % 3;
        for (var i = 0; i < padlen; i += 1) {
          _base64 += '=';
        }
      }
    };

    _this.toString = function() {
      return _base64;
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // base64DecodeInputStream
  //---------------------------------------------------------------------

  var base64DecodeInputStream = function(str) {

    var _str = str;
    var _pos = 0;
    var _buffer = 0;
    var _buflen = 0;

    var _this = {};

    _this.read = function() {

      while (_buflen < 8) {

        if (_pos >= _str.length) {
          if (_buflen == 0) {
            return -1;
          }
          throw 'unexpected end of file./' + _buflen;
        }

        var c = _str.charAt(_pos);
        _pos += 1;

        if (c == '=') {
          _buflen = 0;
          return -1;
        } else if (c.match(/^\s$/) ) {
          // ignore if whitespace.
          continue;
        }

        _buffer = (_buffer << 6) | decode(c.charCodeAt(0) );
        _buflen += 6;
      }

      var n = (_buffer >>> (_buflen - 8) ) & 0xff;
      _buflen -= 8;
      return n;
    };

    var decode = function(c) {
      if (0x41 <= c && c <= 0x5a) {
        return c - 0x41;
      } else if (0x61 <= c && c <= 0x7a) {
        return c - 0x61 + 26;
      } else if (0x30 <= c && c <= 0x39) {
        return c - 0x30 + 52;
      } else if (c == 0x2b) {
        return 62;
      } else if (c == 0x2f) {
        return 63;
      } else {
        throw 'c:' + c;
      }
    };

    return _this;
  };

  //---------------------------------------------------------------------
  // gifImage (B/W)
  //---------------------------------------------------------------------

  var gifImage = function(width, height) {

    var _width = width;
    var _height = height;
    var _data = new Array(width * height);

    var _this = {};

    _this.setPixel = function(x, y, pixel) {
      _data[y * _width + x] = pixel;
    };

    _this.write = function(out) {

      //---------------------------------
      // GIF Signature

      out.writeString('GIF87a');

      //---------------------------------
      // Screen Descriptor

      out.writeShort(_width);
      out.writeShort(_height);

      out.writeByte(0x80); // 2bit
      out.writeByte(0);
      out.writeByte(0);

      //---------------------------------
      // Global Color Map

      // black
      out.writeByte(0x00);
      out.writeByte(0x00);
      out.writeByte(0x00);

      // white
      out.writeByte(0xff);
      out.writeByte(0xff);
      out.writeByte(0xff);

      //---------------------------------
      // Image Descriptor

      out.writeString(',');
      out.writeShort(0);
      out.writeShort(0);
      out.writeShort(_width);
      out.writeShort(_height);
      out.writeByte(0);

      //---------------------------------
      // Local Color Map

      //---------------------------------
      // Raster Data

      var lzwMinCodeSize = 2;
      var raster = getLZWRaster(lzwMinCodeSize);

      out.writeByte(lzwMinCodeSize);

      var offset = 0;

      while (raster.length - offset > 255) {
        out.writeByte(255);
        out.writeBytes(raster, offset, 255);
        offset += 255;
      }

      out.writeByte(raster.length - offset);
      out.writeBytes(raster, offset, raster.length - offset);
      out.writeByte(0x00);

      //---------------------------------
      // GIF Terminator
      out.writeString(';');
    };

    var bitOutputStream = function(out) {

      var _out = out;
      var _bitLength = 0;
      var _bitBuffer = 0;

      var _this = {};

      _this.write = function(data, length) {

        if ( (data >>> length) != 0) {
          throw 'length over';
        }

        while (_bitLength + length >= 8) {
          _out.writeByte(0xff & ( (data << _bitLength) | _bitBuffer) );
          length -= (8 - _bitLength);
          data >>>= (8 - _bitLength);
          _bitBuffer = 0;
          _bitLength = 0;
        }

        _bitBuffer = (data << _bitLength) | _bitBuffer;
        _bitLength = _bitLength + length;
      };

      _this.flush = function() {
        if (_bitLength > 0) {
          _out.writeByte(_bitBuffer);
        }
      };

      return _this;
    };

    var getLZWRaster = function(lzwMinCodeSize) {

      var clearCode = 1 << lzwMinCodeSize;
      var endCode = (1 << lzwMinCodeSize) + 1;
      var bitLength = lzwMinCodeSize + 1;

      // Setup LZWTable
      var table = lzwTable();

      for (var i = 0; i < clearCode; i += 1) {
        table.add(String.fromCharCode(i) );
      }
      table.add(String.fromCharCode(clearCode) );
      table.add(String.fromCharCode(endCode) );

      var byteOut = byteArrayOutputStream();
      var bitOut = bitOutputStream(byteOut);

      // clear code
      bitOut.write(clearCode, bitLength);

      var dataIndex = 0;

      var s = String.fromCharCode(_data[dataIndex]);
      dataIndex += 1;

      while (dataIndex < _data.length) {

        var c = String.fromCharCode(_data[dataIndex]);
        dataIndex += 1;

        if (table.contains(s + c) ) {

          s = s + c;

        } else {

          bitOut.write(table.indexOf(s), bitLength);

          if (table.size() < 0xfff) {

            if (table.size() == (1 << bitLength) ) {
              bitLength += 1;
            }

            table.add(s + c);
          }

          s = c;
        }
      }

      bitOut.write(table.indexOf(s), bitLength);

      // end code
      bitOut.write(endCode, bitLength);

      bitOut.flush();

      return byteOut.toByteArray();
    };

    var lzwTable = function() {

      var _map = {};
      var _size = 0;

      var _this = {};

      _this.add = function(key) {
        if (_this.contains(key) ) {
          throw 'dup key:' + key;
        }
        _map[key] = _size;
        _size += 1;
      };

      _this.size = function() {
        return _size;
      };

      _this.indexOf = function(key) {
        return _map[key];
      };

      _this.contains = function(key) {
        return typeof _map[key] != 'undefined';
      };

      return _this;
    };

    return _this;
  };

  var createDataURL = function(width, height, getPixel) {
    var gif = gifImage(width, height);
    for (var y = 0; y < height; y += 1) {
      for (var x = 0; x < width; x += 1) {
        gif.setPixel(x, y, getPixel(x, y) );
      }
    }

    var b = byteArrayOutputStream();
    gif.write(b);

    var base64 = base64EncodeOutputStream();
    var bytes = b.toByteArray();
    for (var i = 0; i < bytes.length; i += 1) {
      base64.writeByte(bytes[i]);
    }
    base64.flush();

    return 'data:image/gif;base64,' + base64;
  };

  //---------------------------------------------------------------------
  // returns qrcode function.

  return qrcode;
}();

// multibyte support
!function() {

  qrcode.stringToBytesFuncs['UTF-8'] = function(s) {
    // http://stackoverflow.com/questions/18729405/how-to-convert-utf8-string-to-byte-array
    function toUTF8Array(str) {
      var utf8 = [];
      for (var i=0; i < str.length; i++) {
        var charcode = str.charCodeAt(i);
        if (charcode < 0x80) utf8.push(charcode);
        else if (charcode < 0x800) {
          utf8.push(0xc0 | (charcode >> 6),
              0x80 | (charcode & 0x3f));
        }
        else if (charcode < 0xd800 || charcode >= 0xe000) {
          utf8.push(0xe0 | (charcode >> 12),
              0x80 | ((charcode>>6) & 0x3f),
              0x80 | (charcode & 0x3f));
        }
        // surrogate pair
        else {
          i++;
          // UTF-16 encodes 0x10000-0x10FFFF by
          // subtracting 0x10000 and splitting the
          // 20 bits of 0x0-0xFFFFF into two halves
          charcode = 0x10000 + (((charcode & 0x3ff)<<10)
            | (str.charCodeAt(i) & 0x3ff));
          utf8.push(0xf0 | (charcode >>18),
              0x80 | ((charcode>>12) & 0x3f),
              0x80 | ((charcode>>6) & 0x3f),
              0x80 | (charcode & 0x3f));
        }
      }
      return utf8;
    }
    return toUTF8Array(s);
  };

}();

(function (factory) {
  if (typeof define === 'function' && define.amd) {
      define([], factory);
  } else if (typeof exports === 'object') {
      module.exports = factory();
  }
}(function () {
    return qrcode;
}));
</script>
<script>
"use strict";
{
// ---------- ตั้งค่า ----------
const RELAYS = window.NK_RELAYS || ["wss://broker.emqx.io:8084/mqtt", "wss://broker.hivemq.com:8884/mqtt"];
const INTRO = window.NK_INTRO ?? 6;      // วินาทีที่ขึ้นชื่อคนร้องก่อนเพลงเริ่ม
const MAX_QUEUE = 100;
const ALPHA = "ABCDEFGHJKMNPQRSTVWXYZ23456789";

// ---------- ตัวช่วย ----------
const $ = id => document.getElementById(id);
const enc = new TextEncoder(), dec = new TextDecoder();
const rnd = (n, set = ALPHA) => { let s = ""; while (s.length < n) for (const b of crypto.getRandomValues(new Uint8Array(32))) if (b < 256 - 256 % set.length && s.length < n) s += set[b % set.length]; return s; };
const hex = b => [...new Uint8Array(b)].map(x => x.toString(16).padStart(2, "0")).join("");
const sha = async s => hex(await crypto.subtle.digest("SHA-256", enc.encode(s))).slice(0, 16);
const norm = c => String(c || "").toUpperCase().replace(/[^A-Z0-9]/g, "");
const pretty = c => c.slice(0, 4) + "-" + c.slice(4);
const clean = (s, n) => String(s ?? "").replace(/[\u0000-\u001f\u200b-\u200f\u202a-\u202e]/g, " ").trim().slice(0, n);
const store = { get(k) { try { return JSON.parse(localStorage.getItem("nk." + k)); } catch { return null; } }, set(k, v) { try { v == null ? localStorage.removeItem("nk." + k) : localStorage.setItem("nk." + k, JSON.stringify(v)); } catch {} } };
const baseUrl = () => location.href.split("#")[0];
function el(tag, props = {}, ...kids) { const e = document.createElement(tag); for (const [k, v] of Object.entries(props)) k in e ? e[k] = v : e.setAttribute(k, v); e.append(...kids.filter(k => k != null)); return e; }
function icon(name) { const s = document.createElementNS("http://www.w3.org/2000/svg", "svg"), u = document.createElementNS(s.namespaceURI, "use"); s.setAttribute("class", "i"); u.setAttribute("href", "#" + name); s.append(u); return s; }
function toast(msg, err) { const t = el("div", { textContent: msg, className: err ? "err" : "" }); $("toasts").append(t); setTimeout(() => t.remove(), 4200); }
function ask(text, yes) { return new Promise(r => { $("askT").textContent = text; $("askYes").textContent = yes; const d = $("dAsk"); let ok = false; $("askYes").onclick = () => { ok = true; d.close(); }; $("askNo").onclick = () => d.close(); d.onclose = () => r(ok); d.showModal(); }); }
function drawQr(box, text) { const q = qrcode(0, "M"); q.addData(text); q.make(); box.innerHTML = q.createSvgTag({ cellSize: 4, margin: 2, scalable: true }); }
function videoId(s) {
  s = String(s || "").trim();
  if (/^[\w-]{11}$/.test(s) && /[\d_A-Z-]/.test(s)) return s;
  const m = s.match(/(?:https?:\/\/)?(?:[\w-]+\.)?(?:youtube(?:-nocookie)?\.com|youtu\.be)\/\S+/i);
  if (!m) return null;
  try {
    const u = new URL(/^http/i.test(m[0]) ? m[0] : "https://" + m[0]), p = u.pathname.split("/").filter(Boolean);
    const id = u.hostname.endsWith("youtu.be") ? p[0] : p[0] === "watch" ? u.searchParams.get("v") : ["shorts", "embed", "live", "v"].includes(p[0]) ? p[1] : null;
    return /^[\w-]{11}$/.test(id || "") ? id : null;
  } catch { return null; }
}
const thumb = v => `https://i.ytimg.com/vi/${v}/mqdefault.jpg`;
for (const f of document.querySelectorAll("[data-credit]")) f.append("ต่อยอดแนวคิดจากโปรเจกต์ ", el("a", { href: "https://github.com/Tonwalter888/WaterMusic", target: "_blank", rel: "noopener", textContent: "WaterMusic" }), " โดย Tonwalter888 (GPL-3.0)");

// ---------- ช่องทาง real-time: MQTT 3.1.1 ผ่าน WebSocket ----------
class Link {
  constructor(url, topic, onData, onStatus) { Object.assign(this, { url, topic, onData, onStatus, up: false, wait: 1000, dead: false }); this.open(); }
  open() {
    if (this.dead) return;
    clearTimeout(this.timer);
    let ws; try { ws = new WebSocket(this.url, "mqtt"); } catch { return this.retry(); }
    this.ws = ws; ws.binaryType = "arraybuffer"; let buf = new Uint8Array(0); this.last = Date.now();
    ws.onopen = () => { const id = enc.encode("nk" + rnd(16)); this.send(0x10, new Uint8Array([0, 4, 77, 81, 84, 84, 4, 2, 0, 30, 0, id.length, ...id])); };
    ws.onmessage = e => {
      if (this.ws !== ws) return;
      this.last = Date.now();
      const add = new Uint8Array(e.data), all = new Uint8Array(buf.length + add.length); all.set(buf); all.set(add, buf.length); buf = all;
      for (;;) {
        let len = 0, mul = 1, i = 1, b;
        do { if (i >= buf.length) return; b = buf[i++]; len += (b & 127) * mul; mul *= 128; } while (b & 128);
        if (buf.length < i + len) return;
        const type = buf[0] >> 4, body = buf.slice(i, i + len); buf = buf.slice(i + len);
        if (type === 2) { if (body[1]) return ws.close(); const t = enc.encode(this.topic); this.send(0x82, new Uint8Array([0, 1, 0, t.length, ...t, 0])); }
        else if (type === 9) { this.up = true; this.wait = 1000; this.onStatus(true); }
        else if (type === 3) this.onData(body.slice(2 + body[0] * 256 + body[1]));
      }
    };
    ws.onclose = () => { if (this.ws === ws) { this.up = false; this.onStatus(false); this.retry(); } };
    clearInterval(this.ping);
    this.ping = setInterval(() => { if (Date.now() - this.last > 50000) { this.kick(); } else if (this.up) this.send(0xc0, new Uint8Array(0)); }, 20000);
  }
  retry() { clearTimeout(this.timer); if (!this.dead) { this.timer = setTimeout(() => this.open(), this.wait * (0.7 + Math.random() * 0.6)); this.wait = Math.min(this.wait * 2, 15000); } }
  kick() { const old = this.ws; this.ws = null; this.up = false; try { old?.close(); } catch {} this.wait = 1000; this.open(); }
  send(head, body) {
    if (this.ws?.readyState !== 1) return;
    const l = []; let n = body.length; do { let b = n % 128; n = Math.floor(n / 128); l.push(n ? b | 128 : b); } while (n);
    const p = new Uint8Array(1 + l.length + body.length); p[0] = head; p.set(l, 1); p.set(body, 1 + l.length); this.ws.send(p);
  }
  publish(topic, data) { if (!this.up) return; const t = enc.encode(topic), b = new Uint8Array(2 + t.length + data.length); b[1] = t.length; b.set(t, 2); b.set(data, 2 + t.length); this.send(0x30, b); }
  stop() { this.dead = true; clearInterval(this.ping); clearTimeout(this.timer); try { this.ws?.close(); } catch {} }
}
// ห้องหนึ่งห้อง: กุญแจและหัวข้อคำนวณจากรหัสห้อง ตัวส่งต่อจึงเห็นแต่ข้อความที่เข้ารหัสแล้ว
async function openChannel(code, side, onMsg, onStatus) {
  const base = await crypto.subtle.importKey("raw", enc.encode(code), "PBKDF2", false, ["deriveBits"]);
  const bits = await crypto.subtle.deriveBits({ name: "PBKDF2", hash: "SHA-256", salt: enc.encode("neon-karaoke-v1"), iterations: 200000 }, base, 384);
  const key = await crypto.subtle.importKey("raw", bits.slice(0, 32), "AES-GCM", false, ["encrypt", "decrypt"]);
  const root = "neonkaraoke/1/" + hex(bits.slice(32)) + "/", mine = root + side, other = root + (side === "h" ? "g" : "h");
  const seen = new Set(); let links = [];
  const onData = async d => {
    let m; try { m = JSON.parse(dec.decode(await crypto.subtle.decrypt({ name: "AES-GCM", iv: d.slice(0, 12), additionalData: enc.encode(side) }, key, d.slice(12)))); } catch { return; }
    if (!m || typeof m !== "object" || seen.has(m.mid)) return;
    seen.add(m.mid); if (seen.size > 3000) seen.delete(seen.values().next().value);
    onMsg(m);
  };
  links = RELAYS.map(u => new Link(u, mine, onData, () => onStatus(links.some(l => l.up))));
  const wake = () => { if (document.visibilityState === "visible") links.forEach(l => { if (!l.up || Date.now() - l.last > 30000) l.kick(); }); };
  document.addEventListener("visibilitychange", wake); addEventListener("online", wake);
  return {
    async send(m) {
      const iv = crypto.getRandomValues(new Uint8Array(12)), body = await crypto.subtle.encrypt({ name: "AES-GCM", iv, additionalData: enc.encode(side === "h" ? "g" : "h") }, key, enc.encode(JSON.stringify({ mid: rnd(14), ...m })));
      const d = new Uint8Array(12 + body.byteLength); d.set(iv); d.set(new Uint8Array(body), 12); links.forEach(l => l.publish(other, d));
    },
    stop() { document.removeEventListener("visibilitychange", wake); removeEventListener("online", wake); links.forEach(l => l.stop()); }
  };
}
async function mac(secret, text) { const k = await crypto.subtle.importKey("raw", enc.encode(secret), { name: "HMAC", hash: "SHA-256" }, false, ["sign"]); return hex(await crypto.subtle.sign("HMAC", k, enc.encode(text))); }

// ---------- แถวเพลง ----------
function songRow(s, opts) {
  const acts = [];
  if (opts.up) acts.push(el("button", { className: "icon", ariaLabel: "เลื่อนขึ้น " + s.title, onclick: opts.up }, icon("up")));
  if (opts.del) acts.push(el("button", { className: "icon", ariaLabel: "ลบ " + s.title, onclick: opts.del }, icon("x")));
  return el("li", { className: opts.mine ? "mine" : "" }, el("img", { src: thumb(s.vid), alt: "", loading: "lazy" }), el("div", {}, el("div", { className: "t trunc", textContent: s.title }), el("div", { className: "by", textContent: opts.mine ? s.by + " (คุณ)" : s.by })), el("div", { className: "acts" }, ...acts));
}

// ---------- จอหลัก ----------
async function startHost() {
  const S = store.get("host"); if (!S) { location.hash = ""; return; }
  if (navigator.locks) {
    const got = await new Promise(r => navigator.locks.request("nk-host", { ifAvailable: true }, l => { r(!!l); return l ? new Promise(() => {}) : null; }));
    if (!got) { show("landing"); toast("จอหลักเปิดอยู่ในอีกแท็บหนึ่งแล้ว", true); return; }
  }
  show("host");
  const seen = new Map(), done = new Map(); let ch, player, ready = false, phase = "lobby", tick, pushT, watch, pos = S.pos || 0, closed = false, retried = false;
  S.banned ||= [];
  const url = baseUrl() + "#" + S.code;
  drawQr($("lobbyQr"), url); drawQr($("sideQr"), url);
  document.querySelectorAll("[data-code]").forEach(e => e.textContent = pretty(S.code));
  const online = () => [...seen].filter(([, v]) => Date.now() - v.ts < 70000);
  const save = () => { if (!closed) store.set("host", { ...S, pos }); };
  const view = () => ({ t: "state", name: S.name, now: S.now && slim(S.now), queue: S.queue.map(slim), playing: S.playing, phase, vol: S.vol, accept: S.accept, limit: S.limit, banned: S.banned, online: online().length });
  const slim = ({ id, vid, title, by, own }) => ({ id, vid, title, by, own });
  const push = () => { clearTimeout(pushT); pushT = setTimeout(() => ch?.send(view()), 120); };
  function changed() { save(); draw(); push(); }
  function draw() {
    $("hName").textContent = S.name; $("hOnline").textContent = `${online().length} คนในห้อง`;
    $("hCount").textContent = S.queue.length ? `คิวต่อไป ${S.queue.length} เพลง` : "ยังไม่มีเพลงรอ";
    $("hQueue").replaceChildren(...S.queue.map((s, i) => songRow(s, { up: i ? () => cmd({ a: "up", id: s.id }) : null, del: () => cmd({ a: "del", id: s.id }) })));
    $("hNow").textContent = S.now ? `${S.now.title} ร้องโดย ${S.now.by}` : "";
    $("hVol").value = S.vol; $("bToggle").firstElementChild.firstElementChild.setAttribute("href", S.playing ? "#pause" : "#play");
    $("idle").hidden = !!S.now; $("intro").hidden = phase !== "intro"; $("lobby").hidden = phase !== "lobby"; if (phase !== "playing") $("tapPlay").hidden = true;
    if ($("dManage").open) people();
  }
  function people() { const l = online(); $("people").replaceChildren(...(l.length ? l.map(([own, v]) => el("li", {}, el("span", { textContent: v.name }), S.banned.includes(own) ? el("button", { textContent: "เลิกบล็อก", onclick: () => { S.banned = S.banned.filter(x => x !== own); changed(); } }) : el("button", { textContent: "บล็อก", className: "danger", onclick: () => { S.banned.push(own); S.queue = S.queue.filter(s => s.own !== own); changed(); } }))) : [el("li", { className: "soft", textContent: "ยังไม่มีใครเข้าห้อง" })])); }

  // เล่นเพลง
  function loadYT() { return new Promise((res, rej) => { if (window.YT?.Player) return res(); window.onYouTubeIframeAPIReady = res; const s = el("script", { src: "https://www.youtube.com/iframe_api" }); s.onerror = rej; document.head.append(s); }); }
  function makePlayer() {
    player = new YT.Player("player", { width: "100%", height: "100%", playerVars: { rel: 0, playsinline: 1, origin: location.origin }, events: {
      onReady() { ready = true; player.setVolume(S.vol); if (S.now) intro(pos); else if (S.queue.length) advance(); },
      onStateChange(e) {
        if (phase !== "playing") return;
        if (e.data === 0) { pos = 0; advance(); }
        else if (e.data === 1) { $("tapPlay").hidden = true; clearTimeout(watch); if (!S.playing) { S.playing = true; changed(); } }
        else if (e.data === 2 && S.playing) setTimeout(() => { if (phase === "playing" && player.getPlayerState() === 2) { S.playing = false; changed(); } }, 400);
      },
      onError(e) {
        if (!S.now || (phase !== "playing" && phase !== "intro")) return;
        if (e.data === 5 && !retried) { retried = true; return intro(0); }
        toast(`เล่น "${S.now.title}" ไม่ได้ ข้ามไปเพลงถัดไป`, true); ch?.send({ t: "say", msg: `ข้าม "${S.now.title}" เพราะเล่นนอก YouTube ไม่ได้` }); advance();
      }
    } });
  }
  function advance() { clearInterval(tick); clearTimeout(watch); pos = 0; retried = false; S.now = S.queue.shift() || null; if (S.now) intro(0); else { phase = "idle"; S.playing = false; try { player.stopVideo(); } catch {} changed(); } }
  function intro(at) {
    clearInterval(tick); clearTimeout(watch); phase = "intro"; S.playing = true; let n = INTRO; pos = at;
    $("introName").textContent = S.now.by; $("introTitle").textContent = S.now.title; $("introSec").textContent = n;
    player.cueVideoById({ videoId: S.now.vid, startSeconds: Math.floor(at) });
    tick = setInterval(() => { if (!S.playing) return; $("introSec").textContent = Math.max(--n, 0); if (n <= 0) { clearInterval(tick); play(); } }, 1000);
    changed();
  }
  function play() { phase = "playing"; player.setVolume(S.vol); player.playVideo(); clearTimeout(watch); watch = setTimeout(() => { if (phase === "playing" && S.playing && ![1, 3].includes(player.getPlayerState())) $("tapPlay").hidden = false; }, 7000); changed(); }
  function cmd(c) {
    const i = S.queue.findIndex(s => s.id === c.id);
    switch (c.a) {
      case "toggle": if (!S.now || !ready) return; S.playing = !S.playing; if (phase === "playing") S.playing ? player.playVideo() : player.pauseVideo(); break;
      case "skip": if (!S.now || !ready) return; return advance();
      case "restart": if (phase !== "playing") return; player.seekTo(0, true); player.playVideo(); S.playing = true; break;
      case "vol": S.vol = Math.min(100, Math.max(0, Math.round(+c.v) || 0)); if (ready) player.setVolume(S.vol); break;
      case "up": if (i < 1) return; S.queue.splice(i - 1, 0, S.queue.splice(i, 1)[0]); break;
      case "del": if (i < 0) return; S.queue.splice(i, 1); break;
      case "accept": S.accept = !!c.v; break;
      default: return;
    }
    changed();
  }

  // รับคำขอจากมือถือ
  async function meta(vid) {
    const w = encodeURIComponent("https://www.youtube.com/watch?v=" + vid);
    try {
      const r = await fetch("https://www.youtube.com/oembed?format=json&url=" + w, { signal: AbortSignal.timeout(7000) });
      if (r.status === 401 || r.status === 403) return { err: "คลิปนี้เจ้าของไม่ให้เล่นนอก YouTube ลองลิงก์อื่น" };
      if (r.status === 404 || r.status === 400) return { err: "ไม่พบคลิปนี้ หรือเป็นคลิปส่วนตัว" };
      if (r.ok) return { title: clean((await r.json()).title, 140) };
    } catch {}
    try { const j = await (await fetch("https://noembed.com/embed?url=" + w, { signal: AbortSignal.timeout(7000) })).json(); if (j.title) return { title: clean(j.title, 140) }; } catch {}
    return { title: "วิดีโอ YouTube " + vid };
  }
  const waiting = own => S.queue.filter(s => s.own === own).length;
  function refuse(own) {
    if (S.banned.includes(own)) return "คุณเพิ่มเพลงในห้องนี้ไม่ได้";
    if (!S.accept) return "ห้องนี้ปิดรับเพลงชั่วคราว";
    if (S.queue.length >= MAX_QUEUE) return "คิวเต็มแล้ว รออีกสักพัก";
    if (S.limit && waiting(own) >= S.limit) return `รอคิวได้คนละ ${S.limit} เพลง`;
  }
  function fairSpot(own) { const mine = waiting(own), cnt = {}; for (let i = 0; i < S.queue.length; i++) { const o = S.queue[i].own, r = cnt[o] || 0; if (r > mine) return i; cnt[o] = r + 1; } return S.queue.length; }
  async function add(m, own) {
    const vid = videoId(m.vid), by = clean(m.name, 24) || "ไม่บอกชื่อ";
    if (!vid) return { ok: false, msg: "ลิงก์ไม่ถูกต้อง" };
    let no = refuse(own); if (no) return { ok: false, msg: no };
    const info = await meta(vid); if (info.err) return { ok: false, msg: info.err };
    if ((no = refuse(own))) return { ok: false, msg: no };
    const song = { id: rnd(8), vid, title: info.title, by, own };
    const at = S.fair ? fairSpot(own) : S.queue.length; S.queue.splice(at, 0, song);
    if (phase === "idle" && ready) advance(); else changed();
    return { ok: true, msg: S.now?.id === song.id ? "ถึงคิวคุณแล้ว" : `อยู่คิวที่ ${at + 1}` };
  }
  async function onMsg(m) {
    if (closed) return;
    if (m.t === "cmd") { if (typeof m.body === "string" && m.sig === await mac(S.secret, m.mid + m.body)) { try { cmd(JSON.parse(m.body)); } catch {} } return; }
    if (typeof m.cid !== "string" || m.cid.length < 8 || m.cid.length > 40) return;
    const own = await sha(S.code + m.cid);
    if (seen.has(own) || seen.size < 300) seen.set(own, { name: clean(m.name, 24) || "ไม่บอกชื่อ", ts: Date.now() });
    if (m.t === "hello") { draw(); push(); }
    else if (m.t === "bye") { seen.delete(own); draw(); push(); }
    else if (m.t === "del") { const i = S.queue.findIndex(s => s.id === m.id && s.own === own); if (i >= 0) { S.queue.splice(i, 1); changed(); } }
    else if (m.t === "add" && typeof m.rid === "string") {
      const rid = own + m.rid.slice(0, 20); if (!done.has(rid)) { done.set(rid, add(m, own)); if (done.size > 500) done.delete(done.keys().next().value); }
      ch.send({ t: "ack", rid: m.rid.slice(0, 20), ...await done.get(rid) });
    }
  }
  draw();
  ch = await openChannel(S.code, "h", onMsg, up => { $("hDot").className = "dot" + (up ? " ok" : ""); if (up) push(); });
  setInterval(() => { if (closed) return; if (phase === "playing" && S.playing) { try { pos = player.getCurrentTime() || pos; } catch {} save(); } $("hOnline").textContent = `${online().length} คนในห้อง`; push(); }, 8000);

  $("bStart").onclick = async () => {
    $("bStart").disabled = true;
    try { await loadYT(); } catch { $("bStart").disabled = false; return toast("โหลดตัวเล่น YouTube ไม่ได้ ตรวจอินเทอร์เน็ตแล้วลองใหม่", true); }
    phase = "idle"; draw(); makePlayer(); push();
    const awake = () => navigator.wakeLock?.request("screen").catch(() => {}); awake(); document.addEventListener("visibilitychange", () => document.visibilityState === "visible" && awake());
  };
  $("tapPlay").onclick = () => { $("tapPlay").hidden = true; player.playVideo(); };
  document.querySelectorAll("#bar [data-cmd]").forEach(b => b.onclick = () => cmd({ a: b.dataset.cmd }));
  $("hVol").oninput = e => cmd({ a: "vol", v: e.target.value });
  $("bWide").onclick = () => $("host").classList.toggle("wide");
  $("bFull").onclick = () => document.fullscreenElement ? document.exitFullscreen() : document.documentElement.requestFullscreen?.().catch(() => toast("เบราว์เซอร์นี้เปิดเต็มจอไม่ได้", true));
  $("bManage").onclick = () => { $("mName").value = S.name; $("mAccept").checked = S.accept; $("mFair").checked = S.fair; $("mLimit").value = S.limit; $("adminQr").hidden = true; $("dManage").showModal(); people(); };
  $("mName").onchange = e => { S.name = clean(e.target.value, 40) || S.name; changed(); };
  $("mAccept").onchange = e => { S.accept = e.target.checked; changed(); };
  $("mFair").onchange = e => { S.fair = e.target.checked; changed(); };
  $("mLimit").onchange = e => { S.limit = +e.target.value; changed(); };
  $("mShowAdmin").onclick = () => { drawQr($("adminQr"), url + "." + S.secret); $("adminQr").hidden = !$("adminQr").hidden; };
  $("mClear").onclick = async () => { if (await ask(`ลบเพลงที่รออยู่ทั้งหมด ${S.queue.length} เพลง`, "ล้างคิว")) { S.queue = []; changed(); } };
  $("mCloseRoom").onclick = async () => { if (!await ask("ปิดห้องแล้วคิวจะหายไป และ QR เดิมจะใช้ไม่ได้อีก", "ปิดห้อง")) return; closed = true; clearTimeout(pushT); await ch.send({ t: "closed" }); store.set("host", null); setTimeout(() => { location.hash = ""; location.reload(); }, 500); };
}

// ---------- มือถือ ----------
async function startGuest(code, secret) {
  show("guest");
  const me = store.get("me") || { cid: rnd(20), name: "" }; store.set("me", me);
  const admins = store.get("admin") || {}; if (secret) { admins[code] = secret; store.set("admin", admins); history.replaceState(null, "", "#" + code); } else secret = admins[code];
  const own = await sha(code + me.cid); let ch, up = false, S = null, last = 0, busy = false, ended = false; const acks = new Map();
  const hello = () => { if (me.name && !ended) ch?.send({ t: "hello", cid: me.cid, name: me.name }); };
  const cmd = async b => { const mid = rnd(14), body = JSON.stringify(b); ch.send({ mid, t: "cmd", body, sig: await mac(secret, mid + body) }); };
  function status() {
    const live = up && Date.now() - last < 26000; $("gDot").className = "dot" + (live ? " ok" : "");
    $("gStat").textContent = ended ? "ห้องนี้ปิดแล้ว" : live ? `${S.online} คนในห้อง` : !up ? "กำลังเชื่อมต่อ" : last ? "จอหลักไม่ตอบ รอสักครู่" : "กำลังหาจอหลัก"; $("bAdd").disabled = busy || !live || ended;
  }
  function draw() {
    status(); if (!S) return;
    $("gName").textContent = S.name;
    const n = S.now; $("now").className = "tube" + (n ? "" : " empty");
    $("now").replaceChildren(...(n ? [el("img", { src: thumb(n.vid), alt: "" }), el("div", {}, el("div", { className: "small soft", textContent: S.phase === "intro" ? "กำลังจะเริ่ม" : S.playing ? "กำลังร้อง" : "หยุดอยู่" }), el("div", { className: "disp trunc", textContent: n.title }), el("div", { style: "color:var(--pinkt)", textContent: n.by }))] : [el("p", { className: "disp", style: "font-size:20px", textContent: "คิวว่างอยู่ ร้องเพลงแรกเลย" })]));
    const first = S.queue.findIndex(s => s.own === own);
    $("gCount").textContent = !S.queue.length ? "ยังไม่มีเพลงรอ" : first < 0 ? `คิวต่อไป ${S.queue.length} เพลง` : `คิวต่อไป ${S.queue.length} เพลง ของคุณคิวที่ ${first + 1}`;
    $("gQueue").replaceChildren(...S.queue.map((s, i) => songRow(s, { mine: s.own === own, up: secret && i ? () => cmd({ a: "up", id: s.id }) : null, del: secret ? () => cmd({ a: "del", id: s.id }) : s.own === own ? () => ch.send({ t: "del", cid: me.cid, name: me.name, id: s.id }) : null })));
    $("adminPanel").hidden = !secret;
    if (secret) { if (document.activeElement !== $("aVol")) $("aVol").value = S.vol; $("aAccept").checked = S.accept; $("aToggle").firstElementChild.firstElementChild.setAttribute("href", S.playing ? "#pause" : "#play"); }
    if (!busy) $("bAdd").textContent = S.accept ? "เพิ่มเข้าคิว" : "ปิดรับเพลงชั่วคราว";
  }
  function onMsg(m) {
    if (m.t === "state") { if (ended) return; const was = S?.now?.id; S = m; last = Date.now(); if (S.now && S.now.id !== was && S.now.own === own && S.phase === "intro") { toast("ถึงคิวคุณแล้ว ไปที่ไมค์ได้เลย"); navigator.vibrate?.([200, 100, 200]); } draw(); }
    else if (m.t === "ack") acks.get(m.rid)?.(m);
    else if (m.t === "say") toast(clean(m.msg, 200), true);
    else if (m.t === "closed") { ended = true; draw(); toast("เจ้าของห้องปิดห้องแล้ว ขอบคุณที่มาร้องด้วยกัน"); }
  }
  function name() { const has = !!me.name; $("fName").hidden = has; $("gMain").hidden = !has; $("bMe").textContent = me.name; $("bMe").hidden = !has; }
  $("fName").onsubmit = e => { e.preventDefault(); const n = clean($("nick").value, 24); if (!n) return $("nick").focus(); me.name = n; store.set("me", me); name(); hello(); };
  $("bMe").onclick = () => { $("nick").value = me.name; $("fName").hidden = false; $("gMain").hidden = true; $("nick").focus(); };
  const find = () => { const t = $("link").value.trim(), q = t && !videoId(t) && !/^https?:/i.test(t) ? t : ""; $("aFind").href = "https://www.youtube.com/" + (q ? "results?search_query=" + encodeURIComponent(q + " karaoke") : ""); $("aFind").textContent = q ? `ค้นหา "${q.slice(0, 24)}" ใน YouTube` : "ไปหาเพลงใน YouTube"; };
  $("link").oninput = find;
  $("bPaste").onclick = async () => { try { $("link").value = (await navigator.clipboard.readText()).trim().slice(0, 500); find(); } catch { $("link").focus(); toast("แตะค้างในช่องแล้วเลือก วาง"); } };
  $("fAdd").onsubmit = async e => {
    e.preventDefault(); if (busy || ended) return;
    const vid = videoId($("link").value); if (!vid) { toast($("link").value.trim() ? "ยังไม่ใช่ลิงก์ YouTube กดปุ่มค้นหาด้านล่างเพื่อหาเพลง" : "วางลิงก์ YouTube ก่อน", true); return; }
    busy = true; $("bAdd").textContent = "กำลังส่ง"; status();
    const rid = rnd(12); let r = null;
    for (let i = 0; i < 5 && !r; i++) r = await new Promise(res => { const t = setTimeout(() => res(null), 5000); acks.set(rid, m => { clearTimeout(t); res(m); }); ch.send({ t: "add", rid, vid, cid: me.cid, name: me.name }); });
    acks.delete(rid); busy = false; draw();
    if (r?.ok) { $("link").value = ""; find(); toast("เพิ่มแล้ว " + clean(r.msg, 80)); } else toast(r ? clean(r.msg, 120) : "ส่งไม่ถึงจอหลัก ลองใหม่อีกครั้ง", true);
  };
  document.querySelectorAll("#adminPanel [data-cmd]").forEach(b => b.onclick = () => cmd({ a: b.dataset.cmd }));
  $("aVol").onchange = e => cmd({ a: "vol", v: +e.target.value }); $("aAccept").onchange = e => cmd({ a: "accept", v: e.target.checked });
  name(); status();
  ch = await openChannel(code, "g", onMsg, u => { up = u; status(); if (u) hello(); });
  setInterval(() => { hello(); status(); }, 20000); setInterval(status, 3000);
  addEventListener("pagehide", () => ch.send({ t: "bye", cid: me.cid, name: me.name }));
  document.addEventListener("visibilitychange", () => document.visibilityState === "visible" && hello());
}

// ---------- เลือกหน้า ----------
function show(id) { for (const v of ["landing", "host", "guest"]) $(v).hidden = v !== id; }
function route() {
  const h = decodeURIComponent(location.hash.slice(1));
  if (!window.isSecureContext || !crypto.subtle) { show("landing"); return toast("ต้องเปิดผ่าน https ถึงจะใช้งานได้", true); }
  if (h === "host") return startHost();
  const [c, s] = h.split("."), code = norm(c);
  if (code.length === 8) return startGuest(code, s || "");
  show("landing");
  if (location.protocol === "file:") toast("เปิดจากไฟล์ตรงๆ จะเล่น YouTube ไม่ได้ ต้องอัปขึ้นโฮสต์ก่อน", true);
  const old = store.get("host"); if (old) { $("resume").hidden = false; $("resume").firstElementChild.textContent = `กลับไปห้อง ${old.name}`; }
}
$("fCreate").onsubmit = async e => {
  e.preventDefault();
  if (store.get("host") && !await ask("มีห้องเดิมอยู่บนเครื่องนี้ เปิดห้องใหม่แล้วคิวเดิมจะหายไป", "เปิดห้องใหม่")) return;
  store.set("host", { code: rnd(8), secret: rnd(24), name: clean($("pname").value, 40) || "ปาร์ตี้ปีใหม่", now: null, queue: [], playing: false, vol: 80, accept: true, fair: true, limit: 0 }); location.hash = "host";
};
$("fJoin").onsubmit = e => { e.preventDefault(); const c = norm($("jcode").value); if (c.length !== 8) return toast("รหัสห้องมี 8 ตัว", true); location.hash = c; };
document.querySelectorAll("[data-close]").forEach(b => b.onclick = () => b.closest("dialog").close());
addEventListener("hashchange", () => location.reload());
route();
}
</script>
</body>
</html>
