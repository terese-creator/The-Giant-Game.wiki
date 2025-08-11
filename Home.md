Welcome to the The-Giant-Game wiki!
<!DOCTYPE html>
<html dir="ltr" lang="en" class="theme light classic">
<head>
  <base href="/"><meta charset="utf-8">
  <title>The Giant Game Created by T. Swords</title>
  <meta name="app-name" content="export_website"/>
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <!-- Canva export styles/scripts (unchanged) -->
  <link href="_assets/a0684b0780c739e9.vendor.ltr.css" rel="stylesheet" integrity="sha512-JwMCpiHdk95MoUTatfaZJwstzeDnWfvWMJiwnSxZfPmgeCe4yvQDQ+ONMQjIy/Ht72r0TmlE+gvZnYRnpdLdVg==" crossorigin="anonymous">
  <link href="_assets/41486a3f3556b006.ltr.css" rel="stylesheet" integrity="sha512-4Kv3Zsha8ynK/1q8KtFeSG9EVbb1IvcqHyM5L6F6XWPSfxqk4fJ3+EihE11U0cxXbjgEIETcgDbzAtCTJFDsEA==" crossorigin="anonymous">
  <link href="_assets/static_font_4.ltr.css" rel="stylesheet">
  <link href="_assets/44f34d65fd73e1ed.runtime.js" rel="preload" as="script" crossorigin="anonymous" integrity="sha512-X9pbe1KLWNp2Cc2E+rXPrIyh9ypYg03DtN6V9lyoOIjeLc3KwHU1Qbk1spedVyyKQWRAVXQlYuuiJb/jTIb8GA==" nonce="28e65926-a030-4364-b79a-d3b97816359f">
  <link href="_assets/3728e0a9c5b9c68f.s4le6a.vendor.js" rel="preload" as="script" crossorigin="anonymous" integrity="sha512-Q0M8bNXf4EK25TsxODbPA7DtMzU/wFrdoWP7bVnfp9c03h9VLvkwZpcIKwzo1va1YjfjMMUvJ97M5y6Wlr6Rmw==" nonce="28e65926-a030-4364-b79a-d3b97816359f">
  <link href="_assets/f90d92d25d1cd0e3.vendor.js" rel="preload" as="script" crossorigin="anonymous" integrity="sha512-M6jk9jbryq7jIVzbpU8D6Xcjfy+cbuTjsd7w+y2vNHWyKDfRLv47TAc015AIC6WzKoZYT8d/jcFyAshhEE7RAg==" nonce="28e65926-a030-4364-b79a-d3b97816359f">
  <link href="_assets/920527c84ffe9ec8.strings.js" rel="preload" as="script" crossorigin="anonymous" integrity="sha512-q3TsYplVcbtmdbhojyRQvJOaefsY7z07VEnY5FdDOTbV8US0THc9boQW9FoSqGpqAWflTz9u6rnIeXOSM9bUww==" nonce="28e65926-a030-4364-b79a-d3b97816359f">
  <link href="_assets/eca72ef273cc9005.en.js" rel="preload" as="script" crossorigin="anonymous" integrity="sha512-Lnywl2HACRCJCdTQdnYT5nXGEIY4ARUvSLq8u2QmSoFpimwfwN+mvqaED7uX8IzW4Ry7hpyTbK278zbDRt8qgg==" nonce="28e65926-a030-4364-b79a-d3b97816359f">
  <link href="_assets/9bbbab0b3b011006.js" rel="preload" as="script" crossorigin="anonymous" integrity="sha512-5Qmb0qHhAj/ELT1Zr/iswLWaBDeKY6sYbS2JKmpeSwnacFYS6usM1Xx9oWMNY9fQG1YGjOk7o8LX6f9hno3jwA==" nonce="28e65926-a030-4364-b79a-d3b97816359f">

  <meta name="referrer" content="strict-origin-when-cross-origin">
  <meta property="og:title" content="The Giant Game Created by T. Swords">
  <meta property="og:type" content="website">
  <link rel="shortcut icon" href="_assets/images/2d0b56e7e51cf11036ad8734bdb67e2d.png">
  <link rel="icon" href="_assets/images/e53c4bd8da5e491d9ab09e7cf0daf874.png" sizes="192x192">
  <link rel="apple-touch-icon" href="_assets/images/725b756a69a7d4c235070e51acd85560.png" sizes="180x180">

  <!-- Keep Canva inline scripts (unchanged) -->
  <script nonce="28e65926-a030-4364-b79a-d3b97816359f">
    document.addEventListener('contextmenu', (e) => {
      const isMedia = ['img','image','video','svg','picture'].some(tagName =>
        tagName.localeCompare(e.target.tagName, undefined, {sensitivity:'base'}) === 0
      );
      isMedia && e.preventDefault();
    });
  </script>

  <script nonce="28e65926-a030-4364-b79a-d3b97816359f">
    const lang = navigator.language ? navigator.language : 'en';
    window.canva_installFooter = (container) => {
      if (!(container instanceof HTMLDivElement)) return;
      fetch('_footer?lang=' + encodeURIComponent(lang)).then(response => {
        if (response.status !== 200) return;
        response.text().then(footerStr => {
          container.innerHTML = '';
          const div = document.createElement('div'); div.innerHTML = footerStr;
          for (const child of [...div.children]) {
            if (child.tagName.toLowerCase() !== 'script') container.append(child);
          }
          /* (footer modal script kept as-is) */
          (() => { !function(e){"use strict";const t=document.getElementById("modal_backdrop"),o=document.getElementById("modal"),n=document.getElementById("report_button"),c=document.getElementById("form_report"),s=document.getElementById("form_cancel"),d=document.getElementById("form_submit_reason"),l=document.getElementById("form_close"),r=document.getElementById("form_close_initial"),m=document.getElementById("report_reason_0");var i;!function(e){e[e.TERMS=0]="TERMS",e[e.REPORT=1]="REPORT",e[e.SUCCESS=2]="SUCCESS",e[e.REPORT_OTHER=3]="REPORT_OTHER",e[e.REPORT_IP=4]="REPORT_IP"}(i||(i={}));const a=new Map;a.set(i.TERMS,document.getElementById("form_step_terms")),a.set(i.REPORT,document.getElementById("form_step_report_reason")),a.set(i.REPORT_OTHER,document.getElementById("form_step_report_other"));const u=document.getElementById("form_step_report_ip");u&&a.set(i.REPORT_IP,u),a.set(i.SUCCESS,document.getElementById("form_step_success"));const E=document.getElementById("report_reason_4"),_=document.getElementById("form_close_ip"),p=document.getElementById("form_go_back_ip"),R=document.getElementById("report_reason_other"),f=document.getElementById("form_close_other"),y=document.getElementById("form_go_back_other");function g(){t.classList.remove("active"),o.classList.remove("active"),n.classList.remove("active"),n.focus()}function T(e){a.forEach(((t,o)=>{o===e?(t.style.display="block",h(t)):t.style.display="none"}))}function k(){const e={reason:function(){let e="";const t=document.getElementsByName("report_reason");for(let o=0;o<t.length;o++){const n=t[o];n.checked&&(e=n.value)}return e}()},t=window.location.origin+window.location.pathname+"/_api/report";d.classList.add("loading"),fetch(t,{method:"POST",body:JSON.stringify(e),headers:{"Content-Type":"application/json; charset=utf-8"}}).then((e=>{d.classList.remove("loading"),e.ok&&T(i.SUCCESS)}))}t.onclick=g,s.onclick=g,l.onclick=g,r.onclick=g,_&&(_.onclick=g),f.onclick=g,n.onclick=function(){a.forEach(((e,t)=>{e.style.display=t===i.TERMS?"block":"none"})),t.classList.add("active"),o.classList.add("active"),n.classList.add("active"),m.checked=!0,setTimeout((()=>{h(a.get(i.TERMS))}),350)},c.onclick=c.dataset.reportUrl?function(){const{origin:e,pathname:t}=window.location,o=e+t,n=c.dataset.reportUrl+encodeURIComponent(o);window.open(n)}:()=>T(i.REPORT),d.onclick=()=>{null!=u&&E.checked?T(i.REPORT_IP):R.checked?T(i.REPORT_OTHER):k()},p&&(p.onclick=()=>T(i.REPORT)),y.onclick=()=>T(i.REPORT);const I=new Map,h=e=>{const t=I.get(e);null!=t&&document.removeEventListener("keydown",t);const o=e.querySelectorAll('button,[href],input,select,textarea,[tabindex]:not([tabindex="-1"])'),n=e,c=o[o.length-1],s=function(e){("Tab"===e.key||9===e.keyCode)&&(e.shiftKey?document.activeElement===n&&(c.focus(),e.preventDefault()):document.activeElement===c&&(n.focus(),e.preventDefault()))};I.set(e,s),document.addEventListener("keydown",s),n.focus()};e.keepFocus=h}({}); })();
        });
      });
    }
  </script>

  <script nonce="28e65926-a030-4364-b79a-d3b97816359f">window.C_CAPTCHA_IMPLEMENTATION='RECAPTCHA';</script>
  <script nonce="28e65926-a030-4364-b79a-d3b97816359f">window.C_CAPTCHA_KEY='6LdpNmIrAAAAAHQVezN3pBAfDjQQ2qUpo881f24o';</script>

  <!-- Tiny styles for the game box -->
  <style nonce="28e65926-a030-4364-b79a-d3b97816359f">
    #giant-game {
      position: relative;
      width: 100%;
      background: #0b0c0f;
      color: #e9eef6;
      border-top: 4px solid #111827;
      margin-top: 24px;
    }
    #giant-game .wrap {
      max-width: 1200px;
      margin: 0 auto;
      padding: 16px 16px 8px;
    }
    #giant-game h2 {
      margin: 0 0 8px;
      font: 700 20px/1.2 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial;
    }
    #giantGameFrame {
      width: 100%;
      height: min(78vh, 820px); /* keeps it big but not overwhelming */
      border: 1px solid rgba(255,255,255,.15);
      border-radius: 12px;
      overflow: hidden;
      background: #0b0c0f;
    }
    @media (max-width: 640px) {
      #giantGameFrame { height: 72vh; }
    }
  </style>
</head>

<body>
  <script nonce="28e65926-a030-4364-b79a-d3b97816359f">
    document.documentElement.classList.replace('adaptive', window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
  </script>

  <!-- Canva app mount (unchanged) -->
  <div id="root"></div>

  <!-- New: “Play the Game” section at the bottom -->
  <section id="giant-game" aria-label="Play True Giant — Mini Earth">
    <div class="wrap">
      <h2>Play: True Giant — Mini Earth</h2>
      <p style="margin:0 0 10px;opacity:.85">Click inside the game to enable sound. Buttons complete missions & spawn new sites. Third‑person giant is visible.</p>
      <iframe
        id="giantGameFrame"
        title="True Giant — Mini Earth (embedded)"
        loading="eager"
        allow="gamepad *; fullscreen; clipboard-read; clipboard-write; display-capture; encrypted-media"
        sandbox="allow-scripts allow-same-origin allow-pointer-lock allow-popups allow-popups-to-escape-sandbox">
      </iframe>
      <noscript style="display:block;margin-top:8px;opacity:.8">Enable JavaScript to play the game.</noscript>
    </div>
  </section>

  <!-- Inject the latest game into the iframe via srcdoc -->
  <script nonce="28e65926-a030-4364-b79a-d3b97816359f">
    (function(){
      const html = `<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no">
<title>True Giant — Mini Earth (Missions + Chopper + Photo) • Mission FX</title>
<meta name="theme-color" content="#0b0c0f">
<style>
:root{--bg:#0b0c0f;--text:#e9eef6;--muted:#a7b0c0;--accent:#4da3ff;--accent2:#8a7dff}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%}
body{margin:0;background:#0b0c0f;color:var(--text);font-family:system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial}
#game{position:fixed;inset:0;width:100vw;height:100vh;touch-action:none;background:
  radial-gradient(1600px 1100px at 10% -10%, rgba(77,163,255,.08), transparent 60%),
  linear-gradient(#7ec8ff 0%, #dff2ff 45%, #b0e3ff 100%)}
.hud{position:fixed;top:10px;left:10px;right:10px;display:flex;gap:8px;align-items:center;justify-content:space-between;z-index:3}
.hud .title{font-weight:700;padding:6px 10px;border-radius:12px;background:rgba(0,0,0,.25);backdrop-filter:blur(4px)}
.hud .row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
button{min-height:40px;border-radius:12px;padding:8px 12px;border:1px solid rgba(255,255,255,.15);background:rgba(0,0,0,.25);color:var(--text);cursor:pointer}
button.primary{background:linear-gradient(90deg,var(--accent),var(--accent2));border:none}
.badge{padding:6px 10px;border-radius:12px;background:rgba(0,0,0,.25)}
.meter{display:flex;align-items:center;gap:6px}
.meter .bar{width:120px;height:10px;border-radius:999px;background:rgba(255,255,255,.18);overflow:hidden}
.meter .fill{height:100%;width:50%;background:linear-gradient(90deg,#46d36c,#7fffd4)}
#tip{position:fixed;bottom:12px;left:50%;transform:translateX(-50%);font-size:14px;padding:8px 12px;background:rgba(0,0,0,.35);border:1px solid rgba(255,255,255,.15);border-radius:12px;z-index:3}
#healthWrap{position:fixed;top:58px;left:10px;right:10px;height:10px;border-radius:16px;background:rgba(255,255,255,.18);overflow:hidden;z-index:3}
#health{height:100%;width:100%;background:linear-gradient(90deg,#46d36c,#7fffd4)}
.missions{position:fixed;right:10px;top:56px;display:flex;gap:8px;flex-direction:column;z-index:3}
.mission{display:flex;align-items:center;gap:8px;background:rgba(0,0,0,.28);border:1px solid rgba(255,255,255,.15);border-radius:12px;padding:8px 10px}
.mission .go{min-width:90px}
.small{font-size:12px;opacity:.8}
@media (min-width:900px){button{min-height:44px}}
</style>
</head>
<body>
  <div class="hud">
    <div class="title">🦖 True Giant — Mini Earth</div>
    <div class="row">
      <span class="badge" id="humansBadge">— humans</span>
      <div class="meter"><span style="opacity:.8">Reputation</span><div class="bar"><div id="repFill" class="fill"></div></div></div>
      <span class="badge" id="foodBadge">Food: 0</span>
      <button id="btnHelp" class="primary">HELP Aura</button>
      <button id="btnRoar">ROAR</button>
      <button id="btnPhoto">📸 Photo</button>
      <button id="btnReset">Reset</button>
    </div>
  </div>
  <div id="healthWrap"><div id="health"></div></div>

  <div class="missions">
    <div class="mission" id="mWater"><button class="go" id="goWater">Complete Water</button><div><b>Deliver Water</b><div class="small" id="waterHint">Find fire zone</div></div></div>
    <div class="mission" id="mEscort"><button class="go" id="goEscort">Complete Escort</button><div><b>Escort Evac</b><div class="small" id="escortHint">Lead evac to safe zone</div></div></div>
    <div class="mission" id="mBridge"><button class="go" id="goBridge">Complete Bridge</button><div><b>Rebuild Bridge</b><div class="small" id="bridgeHint">Hold to repair</div></div></div>
  </div>

  <div id="tip">Tap ground to stride • Pinch to zoom • Buttons complete missions & spawn new ones</div>
  <canvas id="game" aria-label="Giant on Mini Earth" role="img"></canvas>

<script>
/* Latest build:
   - Mission buttons instantly complete & respawn new targets
   - Third-person: giant is drawn on screen
   - All previous FX kept (spray, bridge planks, escort line, confetti) */
(() => {
  const canvas = document.getElementById('game');
  const ctx = canvas.getContext('2d');
  const tip = document.getElementById('tip');
  const humansBadge = document.getElementById('humansBadge');
  const healthBar = document.getElementById('health');
  const repFill = document.getElementById('repFill');
  const foodBadge = document.getElementById('foodBadge');
  const btnRoar = document.getElementById('btnRoar');
  const btnHelp = document.getElementById('btnHelp');
  const btnReset = document.getElementById('btnReset');
  const btnPhoto = document.getElementById('btnPhoto');
  const goWater = document.getElementById('goWater');
  const goEscort = document.getElementById('goEscort');
  const goBridge = document.getElementById('goBridge');
  const waterHint = document.getElementById('waterHint');
  const escortHint = document.getElementById('escortHint');
  const bridgeHint = document.getElementById('bridgeHint');

  const AudioCtx = window.AudioContext || window.webkitAudioContext;
  const actx = new AudioCtx();
  const now = () => actx.currentTime;
  function tone(f=220,d=.12,t='sine',v=.1,dest){const o=actx.createOscillator(),g=actx.createGain();o.type=t;o.frequency.value=f;g.gain.value=v;o.connect(g);g.connect(dest||actx.destination);o.start();o.stop(actx.currentTime+d);g.gain.setValueAtTime(v,now());g.gain.exponentialRampToValueAtTime(.0001,now()+d)}
  function noise(d=.25,v=.12,dest){const n=actx.createBufferSource(),g=actx.createGain(),b=actx.createBuffer(1,actx.sampleRate*d,actx.sampleRate),data=b.getChannelData(0);for(let i=0;i<data.length;i++)data[i]=Math.random()*2-1;n.buffer=b;n.connect(g);g.connect(dest||actx.destination);g.gain.setValueAtTime(v,now());g.gain.exponentialRampToValueAtTime(.0001,now()+d);n.start();n.stop(now()+d)}
  function stepSfx(){tone(80,.07,'sine',.08)} function roarSfx(){tone(80,.2,'sawtooth',.12);tone(60,.25,'sawtooth',.12);noise(.25,.09)}
  function bombSfxPan(x){const panOK=!!actx.createStereoPanner;if(panOK){const p=actx.createStereoPanner();const rel=clamp((x-giant.x)/600,-1,1);p.pan.value=rel;p.connect(actx.destination);noise(.18,.12,p);tone(240,.07,'triangle',.05,p)}else{noise(.18,.12);tone(240,.07,'triangle',.05)}}
  function cheerSfx(){[660,880,990].forEach((f,i)=>setTimeout(()=>tone(f,.08,'sine',.05),i*60))} function waterSfx(){noise(.2,.1);tone(520,.06,'sine',.04)} function repairSfx(){tone(220,.05,'square',.06)}

  const WORLD={W:3000,H:3000},BUILDING_COUNT=220,HUMAN_START=190,NAMES=["Ava","Mia","Noah","Liam","Zoe","Kai","Oli","Leo","Nia","Ivy","Max","Aria","Ezra","Ada","Remy","Finn","Luca","Milo","Elle","Nova"];
  const lighting={t:0,speed:1/150,dir(){const a=this.t*Math.PI*2;return{x:Math.cos(a)*.8+.2,y:Math.sin(a)*.4-.6}}};
  const isNightNow=()=>lighting.t>.7||lighting.t<.3;

  const giant={x:0,y:0,speed:560,target:null,stepTimer:0,stepBeat:.66,health:1,rep:.5,food:0,roarCD:0,helpCD:0,faceDir:0};
  let zoom=1,baseZoom=1,pinchD0=null;

  const buildings=[],humans=[],bombs=[],particles=[],foods=[],events=[],footprints=[];
  const missions={water:{active:true,target:null,done:false,phase:'idle',sprayT:0,fireScale:1},escort:{active:true,group:[],safe:null,done:false},bridge:{active:true,site:null,done:false,progress:0,angle:0,len:260}};
  const chopper={t:0,radius:900,speed:.2,headline:"Chopper: scanning for headlines…"};
  function rand(a,b){return a+Math.random()*(b-a)} function rint(a,b){return a+Math.floor(Math.random()*(b-a+1))} function clamp(n,a,b){return Math.max(a,Math.min(b,n))}

  function reset(){
    giant.x=0;giant.y=0;giant.target=null;giant.health=1;giant.rep=.5;giant.food=0;zoom=1;baseZoom=1;
    buildings.length=humans.length=bombs.length=particles.length=foods.length=events.length=footprints.length=0;
    missions.water={active:true,target:null,done:false,phase:'idle',sprayT:0,fireScale:1};
    missions.escort={active:true,group:[],safe:null,done:false};
    missions.bridge={active:true,site:null,done:false,progress:0,angle:rand(0,Math.PI*2),len:260};

    for(let i=0;i<BUILDING_COUNT;i++) buildings.push({x:rand(-WORLD.W/2,WORLD.W/2),y:rand(-WORLD.H/2,WORLD.H/2),w:rand(18,46),h:rand(18,46),z:rand(6,22),hue:rint(180,250)});
    for(let i=0;i<HUMAN_START;i++) humans.push({x:rand(-WORLD.W/2,WORLD.W/2),y:rand(-WORLD.H/2,WORLD.H/2),s:rand(.5,.8),hue:rint(0,360),name:NAMES[rint(0,NAMES.length-1)],mood:"idle",moodT:0,fear:rand(0,.15),happy:rand(.2,.6),vx:0,vy:0,cool:0,aggro:0,bombCD:rand(1.8,3.6)});
    for(let i=0;i<4;i++) spawnEvent();
    newWaterMission(); newEscortMission(); newBridgeMission();
    updateHeadlines(); showTip("Buttons now complete missions instantly. New sites spawn right away!");
  }

  function newWaterMission(){missions.water={active:true,target:{kind:'fire',x:rand(-1000,1000),y:rand(-1000,1000)},done:false,phase:'idle',sprayT:0,fireScale:1};waterHint.textContent="Find fire zone"}
  function completeWater(){if(!missions.water.active||!missions.water.target)return;missions.water.phase='spraying';missions.water.sprayT=.4;waterSfx();setTimeout(()=>{missions.water.active=false;missions.water.done=true;waterHint.textContent="Delivered! (+rep, food)";adjustRep(.12);cheerSfx();for(let i=0;i<5;i++)dropFood(missions.water.target.x+rand(-20,20),missions.water.target.y+rand(-20,20));puff(missions.water.target.x,missions.water.target.y,28,'#eaffff');confetti(missions.water.target.x,missions.water.target.y,32);updateHeadlines();newWaterMission();showTip("New fire reported! 🚒")},180)}
  function newEscortMission(){const safe={x:rand(-1200,1200),y:rand(-1200,1200)},group=[];for(let i=0;i<10;i++)group.push({x:giant.x+rand(-180,180),y:giant.y+rand(-180,180),s:.7,hue:rint(0,360),follow:true});missions.escort={active:true,group,safe,done:false};escortHint.textContent="Lead evac to safe zone"}
  function completeEscort(){if(!missions.escort.active)return;missions.escort.group.forEach(g=>{g.x=missions.escort.safe.x+rand(-10,10);g.y=missions.escort.safe.y+rand(-10,10)});missions.escort.active=false;missions.escort.done=true;escortHint.textContent="Evac safe! (+rep, food)";for(let i=0;i<5;i++)dropFood(missions.escort.safe.x+rand(-20,20),missions.escort.safe.y+rand(-20,20));adjustRep(.12);cheerSfx();updateHeadlines();confetti(missions.escort.safe.x,missions.escort.safe.y,44);setTimeout(()=>{newEscortMission();showTip("New evacuation requested! 🚌")},250)}
  function newBridgeMission(){missions.bridge={active:true,site:{x:rand(-1200,1200),y:rand(-1200,1200)},done:false,progress:0,angle:rand(0,Math.PI*2),len:260};bridgeHint.textContent="Hold to repair"}
  function completeBridge(){if(!missions.bridge.active)return;missions.bridge.progress=1;missions.bridge.done=true;missions.bridge.active=false;bridgeHint.textContent="Bridge rebuilt! (+rep, food)";for(let i=0;i<6;i++)dropFood(missions.bridge.site.x+rand(-20,20),missions.bridge.site.y+rand(-20,20));adjustRep(.14);cheerSfx();updateHeadlines();confetti(missions.bridge.site.x,missions.bridge.site.y,48);setTimeout(()=>{newBridgeMission();showTip("Another bridge collapsed! 🧱")},250)}
  function spawnEvent(){const kind=Math.random()<.55?'fire':'car';events.push({kind,x:rand(-WORLD.W/2+80,WORLD.W/2-80),y:rand(-WORLD.H/2+80,WORLD.H/2-80),state:'active',timer:rand(20,40)})}

  function resize(){const DPR=Math.min(window.devicePixelRatio||1,1.5);canvas.width=innerWidth*DPR;canvas.height=innerHeight*DPR;canvas.style.width=innerWidth+'px';canvas.style.height=innerHeight+'px';ctx.setTransform(DPR,0,0,DPR,0,0)}
  addEventListener('resize',resize,{passive:true}); resize(); reset();

  canvas.addEventListener('touchstart',(e)=>{actx.resume();if(e.touches.length===1){const t=e.touches[0];moveToScreen(t.clientX,t.clientY)}else if(e.touches.length===2){const [a,b]=e.touches;pinchD0=Math.hypot(a.clientX-b.clientX,a.clientY-b.clientY);baseZoom=zoom}}, {passive:true});
  canvas.addEventListener('touchmove',(e)=>{if(e.touches.length===2&&pinchD0){const [a,b]=e.touches;const d=Math.hypot(a.clientX-b.clientX,a.clientY-b.clientY);zoom=clamp(baseZoom*(d/pinchD0),.6,1.8)}},{passive:true});
  canvas.addEventListener('touchend',()=>{pinchD0=null},{passive:true});
  canvas.addEventListener('mousedown',(e)=>{actx.resume();moveToScreen(e.clientX,e.clientY)});

  btnRoar.addEventListener('click',()=>{actx.resume();roar()});
  btnHelp.addEventListener('click',()=>{actx.resume();helpAura()});
  btnReset.addEventListener('click',reset);
  btnPhoto.addEventListener('click',takePhoto);
  goWater.addEventListener('click',()=>{actx.resume();completeWater()});
  goEscort.addEventListener('click',()=>{actx.resume();completeEscort()});
  goBridge.addEventListener('click',()=>{actx.resume();completeBridge()});

  function moveToScreen(sx,sy){const w=innerWidth,h=innerHeight;const cx=(sx-w/2)/zoom,cy=(sy-h*.60)/zoom;const worldX=giant.x+cx*2,worldY=giant.y+cy*3;giant.faceDir=Math.atan2(worldY-giant.y,worldX-giant.x);giant.target={x:clamp(worldX,-WORLD.W/2,WORLD.W/2),y:clamp(worldY,-WORLD.H/2,WORLD.H/2)}}
  function roar(){if(giant.roarCD>0)return;giant.roarCD=2.3;humans.forEach(h=>{const d=Math.hypot(h.x-giant.x,h.y-giant.y);if(d<420){h.fear=Math.max(h.fear,.85);h.happy=Math.max(0,h.happy-.15);h.mood='panic';h.moodT=rand(1,2);h.aggro=clamp(h.aggro+.25,0,1)}});cameraShake(9,440);puff(giant.x,giant.y,26,'#fffbe6');adjustRep(-.04);roarSfx();showTip("ROAR! (Reputation slightly decreased)");updateHeadlines()}
  function helpAura(){if(giant.helpCD>0)return;giant.helpCD=3;const helped=humans.filter(h=>Math.hypot(h.x-giant.x,h.y-giant.y)<300);helped.forEach(h=>{h.fear=Math.max(0,h.fear-.35);h.happy=clamp(h.happy+.25,0,1);h.cool=1.2;if(h.happy>.65&&Math.random()<.35)dropFood(h.x+rand(-10,10),h.y+rand(-10,10))});events.forEach(ev=>{if(ev.state==='active'&&Math.hypot(ev.x-giant.x,ev.y-giant.y)<280){ev.state='solved';for(let i=0;i<3;i++)dropFood(ev.x+rand(-14,14),ev.y+rand(-14,14));adjustRep(.08);puff(ev.x,ev.y,28,ev.kind==='fire'?'#ffe69b':'#d9fff0');cheerSfx()}});if(missions.water.active&&missions.water.target){const d=Math.hypot(missions.water.target.x-giant.x,missions.water.target.y-giant.y);if(d<320){missions.water.phase='spraying';missions.water.sprayT=.6;waterSfx();showTip("Spraying water!")}}cameraShake(4,220)}
  function dropFood(x,y){const c=['🍎','🥖','🥛','🍇','🍐'];foods.push({x,y,emoji:c[rint(0,c.length-1)],t:0})}
  function eatFood(f){giant.food+=1;giant.health=clamp(giant.health+.12,0,1);adjustRep(.02);showTip("Yum! Health restored.");cheerSfx();updateHeadlines()}
  function adjustRep(d){giant.rep=clamp(giant.rep+d,0,1)}
  let shakeT=0,shakeMag=0;function cameraShake(m,ms){shakeMag=Math.max(shakeMag,m);shakeT=Math.max(shakeT,ms/1000)}
  function puff(x,y,count,color){for(let i=0;i<count;i++)particles.push({kind:'smoke',x,y,r:rand(2,6),life:rand(.5,1),t:0,vx:rand(-30,30),vy:rand(-24,24),color:color||'rgba(255,255,255,0.9)'})}
  function confetti(x,y,n=30){for(let i=0;i<n;i++){const hue=rint(0,360);particles.push({kind:'confetti',x,y,r:rand(1.5,3.2),life:rand(.8,1.6),t:0,vx:rand(-80,80),vy:rand(-180,-80),color:\`hsl(\${hue},90%,60%)\`})}}
  function launchBomb(h){const dx=giant.x-h.x,dy=giant.y-h.y,dist=Math.hypot(dx,dy),speed=240+Math.random()*60;bombs.push({x:h.x,y:h.y,vx:(dx/dist)*speed,vy:(dy/dist)*speed,fuse:rand(.9,1.3),radius:44,color:'#222'})}
  function takePhoto(){try{const url=canvas.toDataURL('image/png');const w=window.open();if(w){w.document.write(\`<img src="\${url}" style="width:100%;height:auto"/>\`);w.document.close()}else showTip("Popup blocked — long-press to save the photo.")}catch(e){showTip("Could not capture photo (browser security).")}}

  let last=performance.now();requestAnimationFrame(loop);
  function loop(nowT){const dt=Math.min((nowT-last)/1000,.05);last=nowT;update(dt);render();requestAnimationFrame(loop)}

  function update(dt){
    lighting.t=(lighting.t+lighting.speed*dt)%1;
    if(giant.target){const dx=giant.target.x-giant.x,dy=giant.target.y-giant.y,d=Math.hypot(dx,dy);if(d>6){const step=giant.speed*dt,nx=dx/d,ny=dy/d,oldX=giant.x,oldY=giant.y;giant.x+=nx*step;giant.y+=ny*step;if(step>0.001)giant.faceDir=Math.atan2(ny,nx);for(const b of buildings){const px=giant.x-b.x,py=giant.y-b.y,maxR=Math.max(b.w,b.h)*.6;if(Math.abs(px)<maxR&&Math.abs(py)<maxR){if(Math.abs(px)>Math.abs(py))giant.x=b.x+(px>0?maxR:-maxR);else giant.y=b.y+(py>0?maxR:-maxR)}}giant.stepTimer+=dt;if(giant.stepTimer>giant.stepBeat){giant.stepTimer=0;cameraShake(6,260);footprints.push({x:oldX-ny*26,y:oldY+nx*26,t:0});stepSfx();humans.forEach(h=>{const dd=Math.hypot(h.x-giant.x,h.y-giant.y);if(dd<220){if(giant.rep<.4){h.fear=Math.min(1,h.fear+.25);if(Math.random()<.2)h.aggro=Math.min(1,h.aggro+.1)}else{h.fear=Math.max(0,h.fear-.12);h.happy=clamp(h.happy+.06,0,1)}}})}}else giant.target=null}
    giant.roarCD=Math.max(0,giant.roarCD-dt); giant.helpCD=Math.max(0,giant.helpCD-dt); if(shakeT>0)shakeT=Math.max(0,shakeT-dt);
    const night=isNightNow();
    humans.forEach(h=>{h.cool=Math.max(0,h.cool-dt); if(h.moodT>0)h.moodT-=dt; const d=Math.hypot(h.x-giant.x,h.y-giant.y),friendly=giant.rep*.6,inAura=d<340;
      if(inAura){const fearBias=night?.08:0;h.fear=clamp(h.fear+.20*dt+fearBias*dt-friendly*.25*dt,0,1);h.aggro=clamp(h.aggro+.15*dt-friendly*.20*dt,0,1);h.happy=clamp(h.happy+friendly*.22*dt-(night?.02:0),0,1)}
      else{h.fear=Math.max(0,h.fear-.08*dt);h.aggro=Math.max(0,h.aggro-.06*dt);h.happy=Math.max(0,h.happy-.03*dt)}
      if(h.moodT<=0){if(h.fear>.45){h.mood='run';h.moodT=rand(.6,1)}else if(Math.random()<.25){h.mood='stare';h.moodT=rand(.6,1.2)}else{h.mood='idle';h.moodT=rand(.4,1)}}
      let tx=0,ty=0; if(h.mood==='run'){const a=Math.atan2(h.y-giant.y,h.x-giant.x);tx=Math.cos(a)*90;ty=Math.sin(a)*90}
      else if(h.mood==='stare'){const a=Math.atan2(giant.y-h.y,giant.x-h.x);tx=Math.cos(a)*8;ty=Math.sin(a)*8}
      else{const a=Math.random()*Math.PI*2;tx=Math.cos(a)*12;ty=Math.sin(a)*12}
      h.vx+=(tx-h.vx)*.05; h.vy+=(ty-h.vy)*.05; h.x+=h.vx*dt; h.y+=h.vy*dt; h.x=clamp(h.x,-WORLD.W/2+8,WORLD.W/2-8); h.y=clamp(h.y,-WORLD.H/2+8,WORLD.H/2-8);
      h.bombCD-=dt; const willFight=(h.aggro>.55&&giant.rep<.75)||(h.fear>.75&&giant.rep<.6); if(willFight&&h.bombCD<=0&&d<520){launchBomb(h);h.bombCD=rand(2.0,3.8)}
      if(h.happy>.8&&Math.random()<.002)dropFood(h.x+rand(-10,10),h.y+rand(-10,10));
    });
    for(let i=bombs.length-1;i>=0;i--){const b=bombs[i]; b.x+=b.vx*dt;b.y+=b.vy*dt;b.fuse-=dt; if(b.fuse<=0){const d=Math.hypot(b.x-giant.x,b.y-giant.y);bombSfxPan(b.x);if(d<b.radius+35){giant.health=clamp(giant.health-.10,0,1);cameraShake(10,500);showTip("Boom! Ouch.")}else cameraShake(5,240);puff(b.x,b.y,36,'#fff3b0');bombs.splice(i,1)}}
    for(let i=foods.length-1;i>=0;i--){const f=foods[i]; f.t+=dt; const dx=giant.x-f.x,dy=giant.y-f.y,d=Math.hypot(dx,dy); if(d<40){eatFood(f);foods.splice(i,1);continue} const pull=clamp(240/d,0,1)*70*dt; f.x+=(dx/d)*pull; f.y+=(dy/d)*pull}
    for(let i=particles.length-1;i>=0;i--){const p=particles[i]; p.t+=dt; if(p.t>=p.life){particles.splice(i,1);continue} if(p.kind==='confetti'){p.vy+=260*dt;p.x+=p.vx*dt;p.y+=p.vy*dt}else{p.x+=p.vx*dt;p.y+=p.vy*dt;p.vy-=6*dt}}
    for(let i=footprints.length-1;i>=0;i--){footprints[i].t+=dt; if(footprints[i].t>6)footprints.splice(i,1)}
    if(missions.water.active&&missions.water.phase==='spraying'){missions.water.sprayT-=dt;missions.water.fireScale=clamp(missions.water.sprayT/.6,0,1);if(missions.water.sprayT<=0)missions.water.phase='idle'}
    if(missions.escort.active&&missions.escort.safe){missions.escort.group.forEach(g=>{const dx=giant.x-g.x,dy=giant.y-g.y,d=Math.hypot(dx,dy),follow=d>180?60:0;g.x+=(dx/d||0)*follow*dt;g.y+=(dy/d||0)*follow*dt})}
    if(missions.bridge.active&&missions.bridge.site){const d=Math.hypot(missions.bridge.site.x-giant.x,missions.bridge.site.y-giant.y);if(d<260&&missions.bridge.progress<1){missions.bridge.progress=Math.min(1,missions.bridge.progress+.2*dt);if(Math.random()<.2)repairSfx()}}
    chopper.t+=dt*chopper.speed;
    humansBadge.textContent=\`\${humans.length} humans\`; healthBar.style.width=\`\${giant.health*100}%\`; repFill.style.width=\`\${giant.rep*100}%\`; foodBadge.textContent=\`Food: \${giant.food}\`;
  }

  function project(wx,wy,h=0){const dx=wx-giant.x,dy=wy-giant.y;const x=innerWidth/2+dx*.8*zoom;const horizon=innerHeight*.45;const s=(1/(1+Math.abs(dy)/900))*zoom;const y=horizon+dy*.6*zoom-h*.8*s;return{x,y,scale:s,depth:Math.abs(dy)}}
  function drawShadow(px,py,scale,size=24){const L=lighting.dir();const offX=(L.x*60)*scale,offY=(L.y*60)*scale;const rX=size*scale*1.8,rY=size*scale*.9;const a=isNightNow()?.35:.22;ctx.fillStyle=\`rgba(0,0,0,\${a})\`;ctx.beginPath();ctx.ellipse(px+offX,py+offY,rX,rY,0,0,Math.PI*2);ctx.fill()}

  function render(){
    const w=innerWidth,h=innerHeight,night=isNightNow();
    const sky=ctx.createLinearGradient(0,0,0,h*.55); if(night){sky.addColorStop(0,'#0b0c12');sky.addColorStop(1,'#0f2640')} else {sky.addColorStop(0,'#7ec8ff');sky.addColorStop(.45,'#dff2ff');sky.addColorStop(1,'#b0e3ff')} ctx.fillStyle=sky; ctx.fillRect(0,0,w,h*.55);
    const grd=ctx.createLinearGradient(0,h*.55,0,h); grd.addColorStop(0,night?'#7bbd72':'#a8e8a0'); grd.addColorStop(1,night?'#4ea145':'#6acb5c'); ctx.fillStyle=grd; ctx.fillRect(0,h*.55,w,h*.45);
    if(shakeT>0){const m=shakeMag*(shakeT);ctx.save();ctx.translate((Math.random()*2-1)*m,(Math.random()*2-1)*m)} else ctx.save();
    const items=[];
    const mark=(pt,emo)=>{const p=project(pt.x,pt.y,0);items.push({z:p.depth,draw:ctx=>{ctx.font=\`\${Math.max(18,20*p.scale)}px system-ui,apple color emoji\`;ctx.textAlign='center';ctx.textBaseline='middle';ctx.fillText(emo,p.x,p.y-16*p.scale)}})};
    if(missions.water.active&&missions.water.target)mark(missions.water.target,'💧'); if(missions.escort.active&&missions.escort.safe)mark(missions.escort.safe,'🚩'); if(missions.bridge.active&&missions.bridge.site)mark(missions.bridge.site,'🧱');

    for(const ev of events){const p=project(ev.x,ev.y,0),r=22*p.scale;items.push({z:p.depth,draw:ctx=>{drawShadow(p.x,p.y,p.scale,16); if(ev.kind==='fire'){ctx.fillStyle='rgba(255,140,0,.9)';ctx.beginPath();ctx.arc(p.x,p.y-8*p.scale,Math.max(6,r),0,Math.PI*2);ctx.fill();ctx.fillStyle='rgba(255,230,150,.8)';ctx.beginPath();ctx.arc(p.x,p.y-8*p.scale,Math.max(3,r*.6),0,Math.PI*2);ctx.fill()}else{ctx.fillStyle='#2b3bff';ctx.fillRect(p.x-12*p.scale,p.y-6*p.scale,24*p.scale,12*p.scale);ctx.fillStyle='#000';ctx.fillRect(p.x-9*p.scale,p.y+3*p.scale,6*p.scale,6*p.scale);ctx.fillRect(p.x+3*p.scale,p.y+3*p.scale,6*p.scale,6*p.scale)}})}
    for(const b of buildings){const p=project(b.x,b.y,0);if(p.x<-200||p.x>w+200||p.y<-200||p.y>h+200)continue;const bw=b.w*p.scale*1.1,bh=b.z*p.scale*1.8,x=p.x-bw/2,y=p.y-bh;items.push({z:p.depth,draw:ctx=>{drawShadow(p.x,p.y,p.scale,Math.max(b.w,b.z));ctx.fillStyle=\`hsl(\${b.hue},30%,60%)\`;ctx.fillRect(x,y,bw,bh);ctx.fillStyle='#2b2b2b';ctx.fillRect(x+bw*.42,y+bh-8*p.scale,bw*.16,8*p.scale)}})}
    for(const fp of footprints){const p=project(fp.x,fp.y,0),alpha=Math.max(0,1-fp.t/6);ctx.fillStyle=\`rgba(60,60,60,\${.25*alpha})\`;ctx.beginPath();ctx.ellipse(p.x,p.y,22*p.scale,12*p.scale,0,0,Math.PI*2);ctx.fill()}
    for(const hu of humans){const p=project(hu.x,hu.y,0);if(p.x<-120||p.x>w+120||p.y<-120||p.y>h+120)continue;const size=Math.max(1.5,7*p.scale*hu.s);items.push({z:p.depth,draw:ctx=>{drawShadow(p.x,p.y,p.scale,10);ctx.fillStyle=\`hsl(\${hu.hue},60%,40%)\`;ctx.beginPath();ctx.ellipse(p.x,p.y-size*.4,size*.35,size*.55,0,0,Math.PI*2);ctx.fill();ctx.fillStyle='#ffd7b5';ctx.beginPath();ctx.arc(p.x,p.y-size*.9,size*.32,0,Math.PI*2);ctx.fill();if(hu.mood==='panic'){ctx.fillStyle='#fff';ctx.font=\`\${Math.max(10,size*1.2)}px system-ui,-apple-system\`;ctx.textAlign='center';ctx.textBaseline='bottom';ctx.fillText('!',p.x,p.y-size*1.4)}})}
    for(const b of bombs){const p=project(b.x,b.y,0);items.push({z:p.depth,draw:ctx=>{drawShadow(p.x,p.y,p.scale,8);ctx.fillStyle='#222';ctx.beginPath();ctx.arc(p.x,p.y-6*p.scale,6*p.scale,0,Math.PI*2);ctx.fill();ctx.strokeStyle='#ffcc66';ctx.lineWidth=Math.max(1,1.5*p.scale);ctx.beginPath();ctx.moveTo(p.x,p.y-6*p.scale);ctx.lineTo(p.x+6*p.scale,p.y-12*p.scale);ctx.stroke()}})}
    for(const f of foods){const p=project(f.x,f.y,0);items.push({z:p.depth,draw:ctx=>{drawShadow(p.x,p.y,p.scale,6);ctx.font=\`\${Math.max(14,16*p.scale)}px system-ui,apple color emoji\`;ctx.textAlign='center';ctx.textBaseline='middle';ctx.fillText(f.emoji,p.x,p.y-10*p.scale)}})}
    if(missions.escort.safe){const gp=centroid(missions.escort.group.length?missions.escort.group:[{x:giant.x,y:giant.y}]);const a=project(gp.x,gp.y,0),b=project(missions.escort.safe.x,missions.escort.safe.y,0);ctx.setLineDash([6,6]);ctx.lineWidth=2;ctx.strokeStyle='rgba(255,255,255,.35)';ctx.beginPath();ctx.moveTo(a.x,a.y);ctx.lineTo(b.x,b.y);ctx.stroke();ctx.setLineDash([]);ctx.fillStyle='rgba(255,255,255,.08)';ctx.beginPath();ctx.ellipse(b.x,b.y+10,70,18,0,0,Math.PI*2);ctx.fill()}
    if(missions.escort.group.length){for(const g of missions.escort.group){const p=project(g.x,g.y,0);ctx.fillStyle='#ffd7b5';ctx.beginPath();ctx.arc(p.x,p.y-8*p.scale,4*p.scale,0,Math.PI*2);ctx.fill()}}
    if(missions.bridge.site){drawBridge(missions.bridge.site.x,missions.bridge.site.y,missions.bridge.angle,missions.bridge.len,missions.bridge.progress)}
    if(missions.water.target){drawWaterTarget(missions.water.target.x,missions.water.target.y,missions.water.fireScale); if(missions.water.phase==='spraying'){drawWaterSpray(giant.x,giant.y,missions.water.target.x,missions.water.target.y,missions.water.sprayT/.6)}}
    for(const p of particles){const pr=project(p.x,p.y,0);const r=p.r*(1-p.t/p.life)*pr.scale;ctx.fillStyle=p.color;ctx.beginPath();ctx.arc(pr.x,pr.y,Math.max(.5,r),0,Math.PI*2);ctx.fill()}
    const cx=giant.x+Math.cos(chopper.t)*chopper.radius,cy=giant.y+Math.sin(chopper.t)*chopper.radius*.6,cp=project(cx,cy,0);
    items.push({z:-999,draw:ctx=>{ctx.fillStyle='#333';ctx.fillRect(cp.x-18*cp.scale,cp.y-8*cp.scale,36*cp.scale,16*cp.scale);ctx.strokeStyle='#777';ctx.lineWidth=Math.max(1,2*cp.scale);ctx.beginPath();ctx.moveTo(cp.x-26*cp.scale,cp.y);ctx.lineTo(cp.x+26*cp.scale,cp.y);ctx.stroke();if(night){ctx.fillStyle='rgba(255,255,255,0.06)';ctx.beginPath();ctx.ellipse(cp.x,cp.y+10*cp.scale,70,18,0,0,Math.PI*2);ctx.fill()}ctx.fillStyle='rgba(0,0,0,.55)';ctx.fillRect(cp.x-120,cp.y-40,240,22);ctx.fillStyle='#fff';ctx.font='12px system-ui,-apple-system';ctx.textAlign='center';ctx.textBaseline='middle';ctx.fillText(chopper.headline,cp.x,cp.y-29)}});
    const gproj=project(giant.x,giant.y,0); drawShadow(gproj.x,gproj.y,1.2,48);
    items.sort((a,b)=>b.z-a.z); for(const it of items) it.draw(ctx);
    drawGiant(); ctx.restore();
  }

  function drawGiant(){const p=project(giant.x,giant.y,0),s=1.2;ctx.fillStyle='#4b5563';ctx.beginPath();ctx.ellipse(p.x,p.y-36*s,22*s,34*s,0,0,Math.PI*2);ctx.fill();ctx.fillStyle='rgba(255,255,255,0.08)';ctx.beginPath();ctx.ellipse(p.x,p.y-28*s,12*s,16*s,0,0,Math.PI*2);ctx.fill();ctx.fillStyle='#9ca3af';ctx.beginPath();ctx.arc(p.x,p.y-64*s,14*s,0,Math.PI*2);ctx.fill();const ex=Math.cos(giant.faceDir)*2.5*s,ey=Math.sin(giant.faceDir)*1.5*s;ctx.fillStyle='#fff';ctx.beginPath();ctx.arc(p.x-5*s,p.y-67*s,4*s,0,Math.PI*2);ctx.fill();ctx.beginPath();ctx.arc(p.x+5*s,p.y-67*s,4*s,0,Math.PI*2);ctx.fill();ctx.fillStyle='#111';ctx.beginPath();ctx.arc(p.x-5*s+ex,p.y-67*s+ey,2*s,0,Math.PI*2);ctx.fill();ctx.beginPath();ctx.arc(p.x+5*s+ex,p.y-67*s+ey,2*s,0,Math.PI*2);ctx.fill();ctx.strokeStyle='#6b7280';ctx.lineWidth=6*s;ctx.beginPath();ctx.moveTo(p.x-18*s,p.y-40*s);ctx.lineTo(p.x-32*s,p.y-28*s);ctx.stroke();ctx.beginPath();ctx.moveTo(p.x+18*s,p.y-40*s);ctx.lineTo(p.x+32*s,p.y-28*s);ctx.stroke();ctx.strokeStyle='rgba(0,0,0,0.35)';ctx.lineWidth=2;ctx.beginPath();ctx.ellipse(p.x,p.y-36*s,22*s,34*s,0,0,Math.PI*2);ctx.stroke()}
  function centroid(a){if(!a.length)return{x:giant.x,y:giant.y};const s=a.reduce((m,p)=>({x:m.x+p.x,y:m.y+p.y}),{x:0,y:0});return{x:s.x/a.length,y:s.y/a.length}}
  function drawBridge(x,y,angle,len,progress){const p=project(x,y,0),dx=Math.cos(angle),dy=Math.sin(angle),nx=-dy,ny=dx,riverW=110,rp1=project(x+nx*riverW,y+ny*riverW,0),rp2=project(x-nx*riverW,y-ny*riverW,0),g=ctx.createLinearGradient(rp1.x,rp1.y,rp2.x,rp2.y);g.addColorStop(0,'#3aa9ff');g.addColorStop(1,'#0c72c9');ctx.lineWidth=36;ctx.strokeStyle=g;ctx.beginPath();const a=project(x-dx*260,y-dy*260,0),b=project(x+dx*260,y+dy*260,0);ctx.moveTo(a.x,a.y);ctx.lineTo(b.x,b.y);ctx.stroke();const plankCount=8,built=Math.floor(progress*plankCount
