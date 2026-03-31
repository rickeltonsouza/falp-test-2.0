# falp-test-2.0
art of the steal
[index.html](https://github.com/user-attachments/files/26366381/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>FLAPPY DONALD - The Art of the Dodge</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Oswald:wght@400;600;700&display=swap');
  * { margin:0; padding:0; box-sizing:border-box; }
  body {
    background: radial-gradient(ellipse at center, #1a0a00 0%, #000 100%);
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    height:100vh; font-family:'Oswald',sans-serif; overflow:hidden; user-select:none;
  }
  #title {
    font-family:'Bebas Neue',cursive; font-size:2rem; color:#FFD700;
    letter-spacing:4px; text-shadow:3px 3px 0 #cc0000,6px 6px 0 rgba(0,0,0,0.6);
    margin-bottom:4px;
  }
  #subtitle { font-size:0.68rem; color:#aaa; letter-spacing:2px; margin-bottom:6px; text-transform:uppercase; }
  canvas { border:3px solid #FFD700; box-shadow:0 0 30px rgba(255,215,0,0.5),0 0 70px rgba(255,0,0,0.2); border-radius:4px; display:block; cursor:pointer; }
  #score-bar { display:flex; justify-content:space-between; width:420px; margin-top:6px; padding:0 4px; }
  .score-item { font-family:'Bebas Neue',cursive; font-size:1rem; color:#FFD700; letter-spacing:2px; }
  .score-item span { color:white; }
  /* Popup banter bubble — sits ABOVE score bar */
  #banter-popup {
    width:420px; min-height:32px;
    background:rgba(0,0,0,0.88); border:2px solid #FFD700; border-radius:8px;
    padding:7px 16px; font-size:0.95rem; color:#FFD700; text-align:center;
    letter-spacing:1px; font-style:italic; font-weight:600;
    opacity:0; transition:opacity 0.3s; pointer-events:none;
    margin-bottom:5px;
  }
  #banter-popup.show { opacity:1; }
  #wrapper { display:flex; flex-direction:column; align-items:center; }
  #pause-btn {
    position:absolute; top:8px; right:8px; z-index:20;
    background:rgba(0,0,0,0.65); border:2px solid #FFD700; border-radius:6px;
    color:#FFD700; font-family:'Bebas Neue',cursive; font-size:1.1rem;
    letter-spacing:2px; padding:4px 10px; cursor:pointer; user-select:none;
    transition:background 0.15s;
  }
  #pause-btn:hover { background:rgba(255,215,0,0.2); }
  #mute-btn {
    position:absolute; top:8px; left:8px; z-index:20;
    background:rgba(0,0,0,0.65); border:2px solid #FFD700; border-radius:6px;
    color:#FFD700; font-family:'Bebas Neue',cursive; font-size:1.1rem;
    letter-spacing:2px; padding:4px 10px; cursor:pointer; user-select:none;
    transition:background 0.15s;
  }
  #mute-btn:hover { background:rgba(255,215,0,0.2); }

  /* Initials entry overlay */
  #initials-overlay {
    display:none; position:absolute; top:0; left:0; width:100%; height:100%;
    background:rgba(0,0,0,0.82); z-index:50;
    flex-direction:column; align-items:center; justify-content:center; gap:10px;
  }
  #initials-overlay.show { display:flex; }
  #initials-title {
    font-family:'Bebas Neue',cursive; font-size:1.8rem; color:#FFD700;
    letter-spacing:4px; text-shadow:2px 2px 0 #cc0000;
  }
  #initials-sub { font-size:0.8rem; color:#aaa; letter-spacing:2px; }
  #initials-score { font-family:'Bebas Neue',cursive; font-size:1.4rem; color:white; letter-spacing:3px; }
  #initials-input {
    font-family:'Bebas Neue',cursive; font-size:2.4rem; letter-spacing:14px;
    text-align:center; width:130px; background:rgba(0,0,0,0.7);
    border:3px solid #FFD700; border-radius:8px; color:#FFD700;
    padding:6px 10px; text-transform:uppercase; outline:none;
  }
  #initials-submit {
    font-family:'Bebas Neue',cursive; font-size:1.1rem; letter-spacing:3px;
    background:#FFD700; color:#000; border:none; border-radius:6px;
    padding:8px 28px; cursor:pointer; transition:background 0.15s;
  }
  #initials-submit:hover { background:#ffd000; }
  #initials-skip { font-size:0.75rem; color:#666; cursor:pointer; text-decoration:underline; }
  #initials-skip:hover { color:#aaa; }
</style>
</head>
<body>

<!-- PASSWORD GATE — covers entire page until correct password entered -->
<div id="pw-gate" style="
  position:fixed; top:0; left:0; width:100%; height:100%; z-index:9999;
  background:#000; display:flex; flex-direction:column;
  align-items:center; justify-content:center; gap:16px;
  font-family:'Georgia',serif;
">
  <div style="color:#fff; font-size:2.2rem; letter-spacing:6px; font-weight:bold;">🦅 SOUZA GAMES</div>
  <div style="color:rgba(255,255,255,0.4); font-size:0.75rem; letter-spacing:3px; text-transform:uppercase; margin-bottom:8px;">Beta Access Required</div>
  <input id="pw-input" type="password" placeholder="Enter password"
    style="
      background:#111; border:2px solid #444; border-radius:6px;
      color:#fff; font-size:1.1rem; padding:10px 18px; text-align:center;
      outline:none; width:220px; letter-spacing:2px;
    "
    onkeydown="if(event.key==='Enter') checkPw()"
  />
  <button onclick="checkPw()" style="
    background:#fff; color:#000; border:none; border-radius:6px;
    font-family:'Georgia',serif; font-size:0.95rem; font-weight:bold;
    letter-spacing:3px; padding:10px 28px; cursor:pointer;
    text-transform:uppercase;
  ">ENTER</button>
  <div id="pw-error" style="color:#ff4444; font-size:0.8rem; letter-spacing:1px; height:16px;"></div>
  <div style="color:rgba(255,255,255,0.15); font-size:0.65rem; letter-spacing:2px; position:absolute; bottom:20px;">PRIVATE BETA</div>
</div>

<script>
  // Check sessionStorage first — so friends only type password once per session
  (function(){
    if(sessionStorage.getItem('sg_auth')==='1'){
      document.getElementById('pw-gate').style.display='none';
    } else {
      // Focus input on load
      window.addEventListener('load',()=>{
        var inp=document.getElementById('pw-input');
        if(inp) setTimeout(()=>inp.focus(),100);
      });
    }
  })();
  function checkPw(){
    var v=document.getElementById('pw-input').value.trim().toLowerCase();
    // Password stored obfuscated — not plain text in source
    var ok=v===atob('YW1lcmljYTEyMw==');
    if(ok){
      sessionStorage.setItem('sg_auth','1');
      var gate=document.getElementById('pw-gate');
      gate.style.transition='opacity 0.5s';
      gate.style.opacity='0';
      setTimeout(()=>gate.style.display='none',500);
    } else {
      var err=document.getElementById('pw-error');
      err.textContent='Incorrect password. Try again.';
      document.getElementById('pw-input').value='';
      document.getElementById('pw-input').focus();
      setTimeout(()=>err.textContent='',2500);
    }
  }
</script>

<div id="title">🦅 FLAPPY DONALD II 🦅</div>
<div id="subtitle">The Art of the Dodge — Tap / Space to Flap</div>
<div id="wrapper">
  <canvas id="gc" width="420" height="520"></canvas>
  <button id="mute-btn" onclick="toggleMute()">🔊 SOUND</button>
  <button id="pause-btn" onclick="togglePause()">⏸ PAUSE</button>
  <div id="initials-overlay">
    <div id="initials-title">🏆 NEW SCORE!</div>
    <div id="initials-sub">ENTER YOUR INITIALS</div>
    <div id="initials-score"></div>
    <input id="initials-input" type="text" maxlength="3" placeholder="AAA" autocomplete="off" spellcheck="false"/>
    <button id="initials-submit" onclick="submitInitials()">SUBMIT</button>
    <span id="initials-skip" onclick="skipInitials()">skip</span>
  </div>
</div>
<div id="banter-popup"></div>
<div id="score-bar">
  <div class="score-item">SCORE: <span id="sd">0</span></div>
  <div class="score-item">LEVEL: <span id="ld">1</span></div>
  <div class="score-item">BEST: <span id="bd">0</span></div>
</div>

<script>
const canvas=document.getElementById('gc'), ctx=canvas.getContext('2d');
const W=420, H=520;

// ── BANTER POPUP ──────────────────────────────────────────────────
let banterTimeout=null;
const BANTER={
  idle:['"Nobody flaps better than me."','"YUGE air gap. The best gap."','"Believe me, the jets are beautiful."'],
  score:[
    [5,'"Five points! That\'s HUGE."'],
    [10,'"Ten dodges! Fake news won\'t cover this."'],
    [20,'"Twenty! Obama never dodged this many."'],
    [30,'"Thirty! They said it couldn\'t be done."'],
    [40,'"Forty! My wiggle is perfect, many say."'],
    [50,'"FIFTY. We are winning SO much!"'],
    [75,'"Seventy-five! Greatest flapping in history."'],
    [100,'"ONE HUNDRED. I am the chosen one."'],
  ],
  constitution:['"The Constitution saved me — beautiful document!"','"Extra life! Must be the Second Amendment."'],
  putin:['"Vladdy just flew past. Very powerful man."','"Is that Putin? We had a perfect flight."'],
  zelenskyy:['"Zelenskyy wants a no-fly zone. Sad!"','"Ze-man is asking for more airspace. Again."'],
  iran:['"Iran sent their best pilot. NOT good."','"Fake nuclear deal jet incoming. Disaster!"'],
  russia:[
    "Russian jet! Very unfair. Witch hunt in the sky.",
    "Putin boys again. Rigged airspace.",
    "Russia Russia Russia - always blaming me for the jets.",
    "Dodged a Russian jet. Putin will hear about this."
  ],
  ukraine:[
    "Zelenskyy air force! He wants more jets than anyone.",
    "Ukraine jet! Ze-man asks for more airspace. Again.",
    "Zelenskyy keeps sending jets. Wants a no-fly zone. SAD!",
    "Dodged a Ukrainian jet! Nobody dodges Zelenskyy like me."
  ],
  iran:[
    "Iran sent their best pilot. NOT good.",
    "Fake nuclear deal jet! Dodged it beautifully.",
    "Iran air force is a total disaster, believe me.",
    "Dodged another Iranian jet. They hate how fast I am."
  ],
  china:[
    '"China sent jets again. Very unfair — worst trade deal in the sky!"',
    '"Chinese jet! We had a deal. Not a good deal for America."',
    '"China, China, China. Always with the jets!"',
    '"Dodged a Chinese jet. We are going to tariff that plane."'
  ],
  death:['"That\'s okay. I always come back."','"Rigged! The jet cheated. Total fraud."','"They got me. I have the best lawyers."','"Fake crash. This didn\'t happen."'],
  levelup:['"NEW LEVEL. Nobody levels up like me."','"Harder jets? I love a challenge."','"Level up! I told you we\'d be winning."'],
  vance:['"JD was just sitting there. On a couch. +10 points!"','"Grabbed the Vance couch! Tremendous loyalty bonus."','"JD Vance — always on the couch, always ready to help."'],
  kim:['"Kim rode a ROCKET. Nobody rides rockets like Kim."','"Fifty points! That missile was beautiful, actually."','"Kim Jong Un — very talented, very powerful. +50!"'],
  takaichi:['"Japan hug! Takaichi is a tremendous woman."','"Five bonus points! Japan loves me, I love Japan."','"Sanae Takaichi! Great relationship. Beautiful hug."'],
  americanflag:['"USA! Invincible Donald!"','"American flag! Totally protected."','"Ten seconds of pure winning!"'],
};
function showBanter(key,sc){
  let lines;
  if(key==='score'){
    lines=BANTER.score.filter(([s])=>s===sc).map(([,t])=>t);
  } else { lines=BANTER[key]||[]; }
  if(!lines.length) return;
  const box=document.getElementById('banter-popup');
  box.textContent=lines[Math.floor(Math.random()*lines.length)];
  box.classList.add('show');
  if(banterTimeout) clearTimeout(banterTimeout);
  banterTimeout=setTimeout(()=>box.classList.remove('show'),2800);
}

// ── STATE ─────────────────────────────────────────────────────────
let state='splash',score=0,best=0,lives=3,level=1,frameCount=0;
let splashTimer=0; // counts up, transition at 180 frames (~3s)
let powerupTimer=0, paused=false;
let leaderboard=[], pendingScore=0, showingLeaderboard=false;

// ── LEADERBOARD STORAGE ───────────────────────────────────────────
async function loadLeaderboard(){
  try {
    const r=await window.storage.get('flappydonald_lb',true);
    leaderboard=r?JSON.parse(r.value):[];
  } catch(e){ leaderboard=[]; }
  // Sync in-session best from stored leaderboard so Personal Best is always accurate
  if(leaderboard.length) best=leaderboard[0].score;
}
async function saveLeaderboard(){
  try { await window.storage.set('flappydonald_lb',JSON.stringify(leaderboard),true); }
  catch(e){}
}
let lastEntryId=null;
function addToLeaderboard(initials,sc){
  const id=Date.now()+'_'+Math.random().toString(36).slice(2,6);
  lastEntryId=id;
  leaderboard.push({id,initials:initials.toUpperCase().slice(0,3).padEnd(3,'_'),score:sc,date:new Date().toLocaleDateString()});
  leaderboard.sort((a,b)=>b.score-a.score);
  leaderboard=leaderboard.slice(0,10); // top 10
  // Keep lastEntryId only if it made the board
  if(!leaderboard.find(e=>e.id===id)) lastEntryId=null;
  saveLeaderboard();
  // Keep best in sync
  if(leaderboard.length) best=leaderboard[0].score;
}
function showInitialsEntry(sc){
  pendingScore=sc;
  document.getElementById('initials-score').textContent='SCORE: '+sc;
  const inp=document.getElementById('initials-input');
  inp.value='';
  document.getElementById('initials-overlay').classList.add('show');
  setTimeout(()=>inp.focus(),100);
}
function submitInitials(){
  let v=document.getElementById('initials-input').value.trim().toUpperCase().replace(/[^A-Z]/g,'');
  if(!v) v='???';
  addToLeaderboard(v,pendingScore);
  hideInitialsEntry();
}
function skipInitials(){
  addToLeaderboard('???',pendingScore);
  hideInitialsEntry();
}
function hideInitialsEntry(){
  document.getElementById('initials-overlay').classList.remove('show');
  pendingScore=0;
}
loadLeaderboard();

// ── AUDIO SYSTEM ─────────────────────────────────────────────────
let audioCtx=null, muted=false, bgGain=null, bgPlaying=false, fartInterval=null;
// Create AudioContext immediately — some browsers allow autoplay before first gesture
// if the context is created synchronously at page load
try{
  audioCtx=new(window.AudioContext||window.webkitAudioContext)();
}catch(e){ audioCtx=null; }
function getAudioCtx(){
  if(!audioCtx){ try{ audioCtx=new(window.AudioContext||window.webkitAudioContext)(); }catch(e){ return null; } }
  // Don't block on resume here — callers handle it with .then() where needed
  return audioCtx;
}
function toggleMute(){
  muted=!muted;
  document.getElementById('mute-btn').textContent=muted?'🔇 MUTED':'🔊 SOUND';
  if(bgGain) bgGain.gain.value=muted?0:0.18;
  if(muted) stopFartLoop();
  else if(powerupTimer>0) startFartLoop(); // resume farts if powerup still active
}

// 64-bit YMCA presidential remix — multi-layer procedural arrangement
function playBgMusic(){
  if(bgPlaying||muted) return;
  bgPlaying=true;
  const ac=getAudioCtx();

  // Master output chain: compressor -> gain -> out
  const master=ac.createDynamicsCompressor();
  master.threshold.value=-18; master.ratio.value=4;
  bgGain=ac.createGain(); bgGain.gain.value=0.32;
  master.connect(bgGain); bgGain.connect(ac.destination);

  // Note frequencies
  const N={
    C3:130.8, D3:146.8, E3:164.8, F3:174.6, G3:196,  A3:220,  B3:246.9,
    C4:261.6, D4:293.7, E4:329.6, F4:349.2, G4:392,  A4:440,  B4:493.9,
    C5:523.3, D5:587.3, E5:659.3, F5:698.5, G5:784,  A5:880,  B5:987.8,
    C6:1046.5,D6:1174.7,E6:1318.5
  };

  const BPM=128, B=60/BPM;          // disco tempo
  const BAR=B*4;                     // 1 bar = 4 beats

  // ── YMCA-inspired chord progression (C major, disco feel) ──
  // YMCA: C - Am - F - G repeating
  // We add a bridge with Dm - G - C flourish (the "twist")
  // Each chord = [root, third, fifth] freq arrays
  const chords=[
    // Verse: Y-M-C-A feel
    {r:N.C3, t:N.E3, f:N.G3, b:N.C2||65.4},  // C
    {r:N.A3, t:N.C4, f:N.E4, b:N.A2||110},    // Am
    {r:N.F3, t:N.A3, f:N.C4, b:N.F2||87.3},   // F
    {r:N.G3, t:N.B3, f:N.D4, b:N.G2||98},     // G
    // Bridge twist: march feel
    {r:N.C3, t:N.E3, f:N.G3, b:N.C2||65.4},   // C
    {r:N.F3, t:N.A3, f:N.C4, b:N.F2||87.3},   // F
    {r:N.D3, t:N.F3, f:N.A3, b:N.D2||73.4},   // Dm
    {r:N.G3, t:N.B3, f:N.D4, b:N.G2||98},     // G (build to repeat)
  ];

  // ── MELODY: YMCA lead (sawtooth for brass feel) ──────────────────
  // "Young man..." melody approximation with YMCA hook shape
  // Y  M  C  A / Y  M  C  A
  const melody=[
    // "Young man there's no need to feel down"
    [N.E5,0.5],[N.E5,0.25],[N.D5,0.25],[N.C5,0.5],[N.E5,0.5],
    [N.G5,1.0],[N.G5,0.5],[N.E5,0.5],
    [N.D5,0.5],[N.C5,0.5],[N.D5,0.5],[N.E5,0.5],
    [N.C5,2.0],
    // "I said young man pick yourself off the ground"
    [N.E5,0.5],[N.E5,0.25],[N.D5,0.25],[N.C5,0.5],[N.E5,0.5],
    [N.A5,1.0],[N.G5,0.5],[N.E5,0.5],
    [N.F5,0.5],[N.E5,0.5],[N.D5,0.5],[N.C5,0.5],
    [N.D5,2.0],
    // YMCA hook twist - "Y M C A!"
    [N.G5,0.5],[N.A5,0.5],[N.G5,0.5],[N.E5,0.5],
    [N.C5,0.25],[N.D5,0.25],[N.E5,0.5],[N.G5,1.0],
    [N.G5,0.5],[N.A5,0.5],[N.G5,0.5],[N.F5,0.5],
    [N.E5,0.5],[N.D5,0.5],[N.C5,1.0],
    // Presidential march twist — "Make it great!"
    [N.G4,0.25],[N.G4,0.25],[N.C5,0.5],[N.E5,0.5],[N.G5,0.5],
    [N.E5,0.5],[N.D5,0.5],[N.C5,1.0],[0,0.5],
    [N.G4,0.25],[N.A4,0.25],[N.B4,0.25],[N.C5,0.25],[N.D5,0.5],[N.E5,0.5],
    [N.G5,2.0],
  ];

  // ── BASSLINE: Walking disco bass (triangle for warmth) ───────────
  // Follows chord roots with passing tones
  const bass=[
    [N.C3,0.5],[N.C3,0.25],[N.D3,0.25],[N.E3,0.5],[N.C3,0.5],
    [N.A2||110,0.5],[N.A2||110,0.25],[N.B2||123.5,0.25],[N.C3,0.5],[N.A2||110,0.5],
    [N.F2||87.3,0.5],[N.F2||87.3,0.25],[N.G2||98,0.25],[N.A3,0.5],[N.F2||87.3,0.5],
    [N.G2||98,0.5],[N.G2||98,0.25],[N.A2||110,0.25],[N.B2||123.5,0.5],[N.G2||98,0.5],
    [N.C3,0.5],[N.E3,0.25],[N.G3,0.25],[N.C3,0.5],[N.G2||98,0.5],
    [N.F2||87.3,0.5],[N.A3,0.25],[N.C3,0.25],[N.F2||87.3,0.5],[N.C3,0.5],
    [N.D3,0.5],[N.F3,0.25],[N.A3,0.25],[N.D3,0.5],[N.A2||110,0.5],
    [N.G2||98,0.5],[N.B2||123.5,0.25],[N.D3,0.25],[N.G3,0.5],[N.D3,0.5],
  ];

  // ── CHORDS: Staccato disco stabs (square wave) ───────────────────
  // Off-beat chord stabs (beats 2 and 4 of each bar = disco rhythm)
  function makeChordStabs(){
    const stabs=[];
    chords.forEach((ch,i)=>{
      const barStart=i*BAR;
      // Stabs on beat 2 and beat 4 (off-beats)
      [B,B*3].forEach(offset=>{
        stabs.push({t:barStart+offset, ch});
      });
      // Extra 16th note stabs for groove
      [B*1.5, B*3.5].forEach(offset=>{
        stabs.push({t:barStart+offset, ch, short:true});
      });
    });
    return stabs;
  }

  // ── PERCUSSION: 64-bit drum kit via noise/tone ───────────────────
  function makePercussion(){
    const perc=[];
    for(let bar=0;bar<chords.length;bar++){
      const bs=bar*BAR;
      // Kick on 1 and 3
      perc.push({t:bs,       type:'kick'});
      perc.push({t:bs+B*2,   type:'kick'});
      // Snare on 2 and 4
      perc.push({t:bs+B,     type:'snare'});
      perc.push({t:bs+B*3,   type:'snare'});
      // Hi-hat every 8th note
      for(let h=0;h<8;h++) perc.push({t:bs+h*B*0.5, type:'hat'});
      // Open hat on beat 2.5
      perc.push({t:bs+B*2.5, type:'openhat'});
    }
    return perc;
  }

  // ── SCHEDULE A FULL SONG LOOP ────────────────────────────────────
  let t=ac.currentTime+0.05;
  const totalDuration=chords.length*BAR;

  function scheduleNote(freq, startT, durBeats, type, vol, detune=0){
    if(!freq||freq<=0) return;
    const dur=durBeats*B;
    const osc=ac.createOscillator();
    const g=ac.createGain();
    osc.type=type;
    osc.frequency.value=freq;
    if(detune) osc.detune.value=detune;
    g.gain.setValueAtTime(0,startT);
    g.gain.linearRampToValueAtTime(vol,startT+0.008);
    g.gain.setValueAtTime(vol*0.85,startT+dur*0.6);
    g.gain.linearRampToValueAtTime(0,startT+dur*0.92);
    osc.connect(g); g.connect(master);
    osc.start(startT); osc.stop(startT+dur+0.02);
  }

  function scheduleKick(st){
    const osc=ac.createOscillator(), g=ac.createGain();
    osc.frequency.setValueAtTime(160,st);
    osc.frequency.exponentialRampToValueAtTime(40,st+0.12);
    g.gain.setValueAtTime(0.9,st); g.gain.linearRampToValueAtTime(0,st+0.18);
    osc.connect(g); g.connect(master);
    osc.start(st); osc.stop(st+0.2);
  }
  function scheduleSnare(st){
    // Noise burst
    const buf=ac.createBuffer(1,ac.sampleRate*0.15,ac.sampleRate);
    const d=buf.getChannelData(0);
    for(let i=0;i<d.length;i++) d[i]=(Math.random()*2-1)*Math.pow(1-i/d.length,1.5);
    const src=ac.createBufferSource(), g=ac.createGain();
    src.buffer=buf; g.gain.setValueAtTime(0.55,st); g.gain.linearRampToValueAtTime(0,st+0.12);
    src.connect(g); g.connect(master); src.start(st);
    // Tone layer
    const osc=ac.createOscillator(), g2=ac.createGain();
    osc.type='triangle'; osc.frequency.value=200;
    g2.gain.setValueAtTime(0.3,st); g2.gain.linearRampToValueAtTime(0,st+0.08);
    osc.connect(g2); g2.connect(master); osc.start(st); osc.stop(st+0.1);
  }
  function scheduleHat(st,open){
    const buf=ac.createBuffer(1,ac.sampleRate*(open?0.12:0.04),ac.sampleRate);
    const d=buf.getChannelData(0);
    for(let i=0;i<d.length;i++) d[i]=(Math.random()*2-1)*Math.pow(1-i/d.length,open?0.8:2);
    const src=ac.createBufferSource();
    const hf=ac.createBiquadFilter(); hf.type='highpass'; hf.frequency.value=7000;
    const g=ac.createGain(); g.gain.setValueAtTime(open?0.28:0.18,st); g.gain.linearRampToValueAtTime(0,st+(open?0.1:0.03));
    src.connect(hf); hf.connect(g); g.connect(master); src.start(st);
  }

  function scheduleLoop(){
    const base=t;
    // Melody (sawtooth lead — fuller than square)
    let mt=base;
    melody.forEach(([freq,dur])=>{
      if(freq>0) scheduleNote(freq,mt,dur,'sawtooth',0.22);
      // Harmony a third below for richness
      if(freq>0) scheduleNote(freq*0.794,mt,dur,'sine',0.08);
      mt+=dur*B;
    });

    // Bass (triangle for warmth, with slight detune for fatness)
    let bt=base;
    bass.forEach(([freq,dur])=>{
      scheduleNote(freq,bt,dur,'triangle',0.35);
      bt+=dur*B;
    });

    // Chord stabs
    makeChordStabs().forEach(({t:ct,ch,short})=>{
      const st=base+ct, dur=short?0.08:0.18;
      scheduleNote(ch.r*2,st,dur,'square',0.12);
      scheduleNote(ch.t*2,st,dur,'square',0.10);
      scheduleNote(ch.f*2,st,dur,'square',0.08);
    });

    // Percussion
    makePercussion().forEach(({t:pt,type})=>{
      const st=base+pt;
      if(type==='kick')    scheduleKick(st);
      else if(type==='snare') scheduleSnare(st);
      else if(type==='hat')   scheduleHat(st,false);
      else if(type==='openhat') scheduleHat(st,true);
    });

    t=base+totalDuration;
  }

  scheduleLoop();
  const iv=setInterval(()=>{
    if(!bgPlaying){clearInterval(iv);return;}
    // Schedule next loop ~0.5s before current ends
    if(t-ac.currentTime<1.0) scheduleLoop();
  },400);
}

// Sound effects
function playTone(freq,dur,type='square',vol=0.3){
  if(muted) return;
  try{
    const ac=getAudioCtx();
    const osc=ac.createOscillator(), g=ac.createGain();
    osc.type=type; osc.frequency.value=freq;
    g.gain.setValueAtTime(vol,ac.currentTime);
    g.gain.linearRampToValueAtTime(0,ac.currentTime+dur);
    osc.connect(g); g.connect(ac.destination);
    osc.start(); osc.stop(ac.currentTime+dur);
  }catch(e){}
}
function playFreqs(freqs,type='square',vol=0.25){
  if(muted) return;
  try{
    const ac=getAudioCtx();
    freqs.forEach(([freq,start,dur])=>{
      const osc=ac.createOscillator(), g=ac.createGain();
      osc.type=type; osc.frequency.value=freq;
      g.gain.setValueAtTime(vol,ac.currentTime+start);
      g.gain.linearRampToValueAtTime(0,ac.currentTime+start+dur);
      osc.connect(g); g.connect(ac.destination);
      osc.start(ac.currentTime+start); osc.stop(ac.currentTime+start+dur);
    });
  }catch(e){}
}
function sfxHit(){
  // Descending crunch
  if(muted)return;
  try{
    const ac=getAudioCtx();
    const osc=ac.createOscillator(), g=ac.createGain();
    osc.type='sawtooth';
    osc.frequency.setValueAtTime(300,ac.currentTime);
    osc.frequency.exponentialRampToValueAtTime(60,ac.currentTime+0.2);
    g.gain.setValueAtTime(0.5,ac.currentTime);
    g.gain.linearRampToValueAtTime(0,ac.currentTime+0.25);
    osc.connect(g); g.connect(ac.destination);
    osc.start(); osc.stop(ac.currentTime+0.3);
  }catch(e){}
}
function sfxInvincible(){
  // Ascending power-up fanfare
  playFreqs([
    [440,0,0.08],[554,0.07,0.08],[659,0.14,0.08],
    [880,0.21,0.15],[1108,0.30,0.2],[1318,0.42,0.3]
  ],'square',0.3);
}
function sfxFart(){
  if(muted) return;
  try{
    const ac=getAudioCtx();
    // Longer, more substantial duration
    const dur=0.5+Math.random()*0.5;
    const bufLen=Math.floor(ac.sampleRate*dur);
    const buf=ac.createBuffer(1,bufLen,ac.sampleRate);
    const d=buf.getChannelData(0);
    // Deep bubbly wobble — lower frequencies (15Hz + 5Hz) for a bass-heavy rumble
    for(let i=0;i<bufLen;i++){
      const t=i/ac.sampleRate;
      const wobble=Math.sin(2*Math.PI*15*t)*Math.sin(2*Math.PI*5*t);
      d[i]=(Math.random()*2-1)*Math.pow(Math.max(0,1-t/dur),0.3)*(0.7+0.3*wobble);
    }
    const src=ac.createBufferSource();
    src.buffer=buf;
    // Drop bandpass centre frequency way down for deeper tone (50–120 Hz)
    const bp=ac.createBiquadFilter();
    bp.type='bandpass'; bp.frequency.value=55+Math.random()*50; bp.Q.value=0.8;
    // Aggressive low-shelf boost — +18dB below 300Hz
    const ls=ac.createBiquadFilter();
    ls.type='lowshelf'; ls.frequency.value=300; ls.gain.value=18;
    // Extra sub-bass layer via oscillator for real depth
    const subOsc=ac.createOscillator();
    subOsc.type='sine';
    subOsc.frequency.setValueAtTime(60+Math.random()*30, ac.currentTime);
    subOsc.frequency.linearRampToValueAtTime(30, ac.currentTime+dur);
    const subG=ac.createGain();
    subG.gain.setValueAtTime(0,ac.currentTime);
    subG.gain.linearRampToValueAtTime(0.5,ac.currentTime+0.03);
    subG.gain.setValueAtTime(0.4,ac.currentTime+dur*0.5);
    subG.gain.linearRampToValueAtTime(0,ac.currentTime+dur);
    subOsc.connect(subG); subG.connect(ac.destination);
    subOsc.start(); subOsc.stop(ac.currentTime+dur+0.05);
    // Main noise path — loud
    const g=ac.createGain();
    g.gain.setValueAtTime(0,ac.currentTime);
    g.gain.linearRampToValueAtTime(1.4,ac.currentTime+0.025);
    g.gain.setValueAtTime(1.2,ac.currentTime+dur*0.5);
    g.gain.linearRampToValueAtTime(0,ac.currentTime+dur);
    src.connect(bp); bp.connect(ls); ls.connect(g); g.connect(ac.destination);
    src.start(); src.stop(ac.currentTime+dur+0.05);
  }catch(e){}
}
function startFartLoop(){
  stopFartLoop(); // clear any existing
  // Play first fart immediately
  sfxFart();
  // Then schedule more at random intervals for 10 seconds
  let elapsed=0;
  function scheduleNextFart(){
    if(powerupTimer<=0){ stopFartLoop(); return; }
    // Random gap between farts: 0.5–1.4s
    const gap=500+Math.random()*900;
    fartInterval=setTimeout(()=>{
      if(powerupTimer>0&&!muted) sfxFart();
      scheduleNextFart();
    }, gap);
  }
  scheduleNextFart();
}
function stopFartLoop(){
  if(fartInterval){ clearTimeout(fartInterval); fartInterval=null; }
}
function sfxSmooch(){
  // Kiss sound: short noise burst + descending tone
  if(muted)return;
  try{
    const ac=getAudioCtx();
    // Noise
    const buf=ac.createBuffer(1,ac.sampleRate*0.15,ac.sampleRate);
    const d=buf.getChannelData(0);
    for(let i=0;i<d.length;i++) d[i]=(Math.random()*2-1)*Math.pow(1-i/d.length,2);
    const src=ac.createBufferSource(), g=ac.createGain();
    src.buffer=buf; g.gain.value=0.4;
    src.connect(g); g.connect(ac.destination); src.start();
    // Descending smack
    const osc=ac.createOscillator(), g2=ac.createGain();
    osc.type='sine'; osc.frequency.setValueAtTime(600,ac.currentTime);
    osc.frequency.linearRampToValueAtTime(200,ac.currentTime+0.2);
    g2.gain.setValueAtTime(0.3,ac.currentTime); g2.gain.linearRampToValueAtTime(0,ac.currentTime+0.2);
    osc.connect(g2); g2.connect(ac.destination); osc.start(); osc.stop(ac.currentTime+0.25);
  }catch(e){}
}
function sfxFakeNews(){
  // "Fake news!" ascending alarm
  playFreqs([
    [800,0,0.06],[600,0.06,0.06],[800,0.12,0.06],[600,0.18,0.06],
    [1000,0.26,0.12]
  ],'square',0.28);
}
function sfxRomantic(){
  // Dreamy ascending thirds
  playFreqs([
    [330,0,0.2],[415,0.15,0.2],[523,0.3,0.25],[659,0.48,0.3]
  ],'sine',0.25);
}
function sfxDeath(){
  // Descending failure melody
  playFreqs([
    [523,0,0.15],[415,0.14,0.15],[330,0.28,0.15],[262,0.42,0.3]
  ],'square',0.3);
}
function sfxScore(){
  // Quick blip
  playTone(880,0.06,'square',0.15);
}
const don={x:90,y:H/2,vy:0,gravity:0.44,jump:-8.2,w:52,h:56,rot:0,invincible:0};
let obstacles=[],pickups=[],particles=[];
const BASE_SPEED=3.0, GAP=148, OW=64;
function getSpeed(){
  const base=BASE_SPEED+(level-1)*1.0;
  return powerupTimer>0 ? base*2.8 : base;
}
function getLevel(s){ return s<50?1:s<100?2:s<150?3:4; }

// ── PARTICLES ─────────────────────────────────────────────────────
function spawnExplosion(x,y,colors=['#FFD700','#FF4500','#FF0000','#fff','#ff8800'],count=40){
  // Fireballs
  for(let i=0;i<count;i++){
    const a=Math.random()*Math.PI*2, s=Math.random()*6+1;
    particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-3,r:Math.random()*7+3,
      color:colors[Math.floor(Math.random()*colors.length)],life:55,maxLife:55,type:'fire'});
  }
  // Smoke puffs
  for(let i=0;i<12;i++){
    const a=Math.random()*Math.PI*2, s=Math.random()*2.5;
    particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-1.5,r:Math.random()*12+6,
      color:`rgba(80,80,80,0.7)`,life:70,maxLife:70,type:'smoke'});
  }
  // Debris
  for(let i=0;i<15;i++){
    const a=Math.random()*Math.PI*2, s=Math.random()*8+2;
    particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-4,r:Math.random()*3+1,
      color:['#888','#aaa','#666','#FFD700'][Math.floor(Math.random()*4)],life:80,maxLife:80,type:'debris'});
  }
}
function spawnSparkle(x,y){
  const cols=['#FFD700','#fff','#00e5ff','#76ff03'];
  for(let i=0;i<14;i++){
    const a=Math.random()*Math.PI*2, s=Math.random()*3+1;
    particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-1,r:Math.random()*4+1,
      color:cols[Math.floor(Math.random()*cols.length)],life:35,maxLife:35,type:'fire'});
  }
}
function drawParticles(){
  particles=particles.filter(p=>p.life>0);
  particles.forEach(p=>{
    const t=p.life/p.maxLife;
    if(p.type==='smoke'){
      ctx.globalAlpha=t*0.5;
      ctx.fillStyle=p.color;
      ctx.beginPath(); ctx.arc(p.x,p.y,p.r*(2-t),0,Math.PI*2); ctx.fill();
    } else if(p.type==='debris'){
      ctx.globalAlpha=t;
      ctx.fillStyle=p.color;
      ctx.save(); ctx.translate(p.x,p.y); ctx.rotate(p.life*0.2);
      ctx.fillRect(-p.r,-p.r/2,p.r*2,p.r); ctx.restore();
    } else if(p.type==='tear'){
      const ta=p.life/p.maxLife;
      ctx.globalAlpha=Math.min(1,ta*1.2);
      ctx.save(); ctx.translate(p.x,p.y);
      // Outer glow
      const tg=ctx.createRadialGradient(0,0,0,0,0,p.r*2);
      tg.addColorStop(0,'rgba(100,210,255,0.6)');
      tg.addColorStop(1,'rgba(30,120,255,0)');
      ctx.fillStyle=tg;
      ctx.beginPath(); ctx.arc(0,0,p.r*2,0,Math.PI*2); ctx.fill();
      // Main teardrop body
      ctx.fillStyle='#29b6f6';
      ctx.beginPath();
      ctx.arc(0,0,p.r,0,Math.PI*2);
      ctx.fill();
      // Pointed tail going down
      ctx.beginPath();
      ctx.moveTo(-p.r*0.6,p.r*0.2);
      ctx.quadraticCurveTo(0,p.r*2.8,p.r*0.6,p.r*0.2);
      ctx.closePath(); ctx.fill();
      // Bright shine highlight
      ctx.fillStyle='rgba(255,255,255,0.7)';
      ctx.beginPath(); ctx.arc(-p.r*0.28,-p.r*0.28,p.r*0.38,0,Math.PI*2); ctx.fill();
      // Rim stroke for definition
      ctx.strokeStyle='rgba(0,150,255,0.5)'; ctx.lineWidth=1;
      ctx.beginPath(); ctx.arc(0,0,p.r,0,Math.PI*2); ctx.stroke();
      ctx.restore();
    } else if(p.type==='poop'){
      ctx.globalAlpha=t*0.9;
      ctx.save();
      ctx.translate(p.x,p.y);
      ctx.rotate(p.wobble+p.life*0.08);
      const ps=p.r*(0.5+t*0.5);
      // Main poop pile
      ctx.fillStyle='#5D3A1A';
      ctx.beginPath(); ctx.arc(0,0,ps,0,Math.PI*2); ctx.fill();
      // Second lump
      ctx.fillStyle='#6D4C41';
      ctx.beginPath(); ctx.arc(ps*0.3,-ps*0.5,ps*0.65,0,Math.PI*2); ctx.fill();
      // Top swirl
      ctx.fillStyle='#795548';
      ctx.beginPath(); ctx.arc(ps*0.1,-ps*0.9,ps*0.4,0,Math.PI*2); ctx.fill();
      // Shine
      ctx.fillStyle='rgba(255,255,255,0.25)';
      ctx.beginPath(); ctx.arc(-ps*0.2,-ps*0.15,ps*0.25,0,Math.PI*2); ctx.fill();
      // Stink lines
      ctx.strokeStyle='rgba(180,220,50,0.5)'; ctx.lineWidth=1; ctx.lineCap='round';
      ctx.beginPath(); ctx.moveTo(ps*0.5,-ps*1.1); ctx.quadraticCurveTo(ps*0.9,-ps*1.6,ps*0.5,-ps*2.0); ctx.stroke();
      ctx.beginPath(); ctx.moveTo(-ps*0.1,-ps*1.3); ctx.quadraticCurveTo(-ps*0.5,-ps*1.8,-ps*0.1,-ps*2.2); ctx.stroke();
      ctx.restore();
    } else {
      ctx.globalAlpha=t;
      ctx.fillStyle=p.color;
      ctx.beginPath(); ctx.arc(p.x,p.y,p.r*t,0,Math.PI*2); ctx.fill();
    }
    p.x+=p.vx; p.y+=p.vy; p.vy+=0.12; p.life--;
  });
  ctx.globalAlpha=1;
}

// ── BACKGROUND: BEACH / MAR-A-LAGO ────────────────────────────────
// Pre-generate wave points for beautiful animated water
const WAVE_ROWS=[
  {y:H-115,speed:0.7,amp:5,wl:0.018,col:'#1565C0',alpha:1.0},
  {y:H-100,speed:0.55,amp:4,wl:0.022,col:'#1976D2',alpha:1.0},
  {y:H-88, speed:0.4, amp:3,wl:0.028,col:'#1E88E5',alpha:1.0},
  {y:H-75, speed:0.3, amp:3,wl:0.032,col:'#42A5F5',alpha:1.0},
];
let waveOffset=0;
const FOAM=[];
for(let i=0;i<18;i++) FOAM.push({x:Math.random()*W,row:Math.floor(Math.random()*4),phase:Math.random()*Math.PI*2,r:Math.random()*6+3});

// Cartoon birds
const BIRDS=[];
for(let i=0;i<5;i++) BIRDS.push({x:Math.random()*W,y:40+Math.random()*80,spd:0.4+Math.random()*0.6,phase:Math.random()*Math.PI*2,wing:0});

function drawBeachBg(){
  // === SKY ===
  const sky=ctx.createLinearGradient(0,0,0,H*0.5);
  sky.addColorStop(0,'#1a6fa8'); sky.addColorStop(0.5,'#5eb8d4'); sky.addColorStop(1,'#a8e0f0');
  ctx.fillStyle=sky; ctx.fillRect(0,0,W,H*0.5+10);

  // Distant hazy horizon glow
  const horiz=ctx.createLinearGradient(0,H*0.38,0,H*0.52);
  horiz.addColorStop(0,'rgba(255,220,150,0)'); horiz.addColorStop(0.5,'rgba(255,200,100,0.35)'); horiz.addColorStop(1,'rgba(255,180,80,0)');
  ctx.fillStyle=horiz; ctx.fillRect(0,H*0.38,W,H*0.14);

  // SUN with halo
  const sunX=370, sunY=58;
  const halo=ctx.createRadialGradient(sunX,sunY,20,sunX,sunY,80);
  halo.addColorStop(0,'rgba(255,240,100,0.5)'); halo.addColorStop(1,'rgba(255,240,100,0)');
  ctx.fillStyle=halo; ctx.fillRect(sunX-80,sunY-80,160,160);
  ctx.fillStyle='#FFF176'; ctx.beginPath(); ctx.arc(sunX,sunY,32,0,Math.PI*2); ctx.fill();
  ctx.fillStyle='#FFEE58'; ctx.beginPath(); ctx.arc(sunX,sunY,22,0,Math.PI*2); ctx.fill();
  ctx.strokeStyle='rgba(255,238,58,0.3)'; ctx.lineWidth=2.5;
  for(let i=0;i<10;i++){
    const a=(i/10)*Math.PI*2+(frameCount*0.004);
    ctx.beginPath(); ctx.moveTo(sunX+Math.cos(a)*34,sunY+Math.sin(a)*34);
    ctx.lineTo(sunX+Math.cos(a)*54,sunY+Math.sin(a)*54); ctx.stroke();
  }

  // Cartoon clouds
  drawCloud(30,55,0.9); drawCloud(160,35,1.1); drawCloud(260,70,0.7);

  // Birds
  BIRDS.forEach(b=>{
    b.wing=Math.sin(frameCount*0.1+b.phase);
    if(state==='playing'){ b.x-=b.spd; if(b.x<-20) b.x=W+20; }
    ctx.strokeStyle='rgba(40,40,80,0.7)'; ctx.lineWidth=1.5;
    ctx.beginPath();
    ctx.moveTo(b.x-6,b.y); ctx.quadraticCurveTo(b.x-3,b.y-4+b.wing*3,b.x,b.y);
    ctx.quadraticCurveTo(b.x+3,b.y-4+b.wing*3,b.x+6,b.y); ctx.stroke();
  });

  // === OCEAN ===
  if(state==='playing') waveOffset+=0.8;
  // Deep ocean base
  const ocean=ctx.createLinearGradient(0,H*0.46,0,H-85);
  ocean.addColorStop(0,'#0D47A1'); ocean.addColorStop(0.4,'#1565C0'); ocean.addColorStop(1,'#1E88E5');
  ctx.fillStyle=ocean; ctx.fillRect(0,H*0.46,W,H-85-H*0.46);

  // Animated wave rows (layered, filled polygons for depth)
  WAVE_ROWS.forEach((wr,ri)=>{
    ctx.fillStyle=wr.col; ctx.globalAlpha=wr.alpha;
    ctx.beginPath(); ctx.moveTo(0,H);
    for(let x=0;x<=W;x+=3){
      const y=wr.y+Math.sin(x*wr.wl+waveOffset*wr.speed+ri)*wr.amp;
      if(x===0) ctx.lineTo(0,y); else ctx.lineTo(x,y);
    }
    ctx.lineTo(W,H); ctx.closePath(); ctx.fill();
    ctx.globalAlpha=1;

    // White foam crests on top of each wave
    ctx.strokeStyle='rgba(255,255,255,0.55)'; ctx.lineWidth=1.5;
    ctx.beginPath();
    for(let x=0;x<=W;x+=3){
      const y=wr.y+Math.sin(x*wr.wl+waveOffset*wr.speed+ri)*wr.amp;
      if(x===0) ctx.moveTo(0,y); else ctx.lineTo(x,y);
    }
    ctx.stroke();
  });

  // Foam dots
  FOAM.forEach(f=>{
    const wr=WAVE_ROWS[f.row];
    const fy=wr.y+Math.sin(f.x*wr.wl+waveOffset*wr.speed)*wr.amp;
    const alpha=0.4+Math.sin(frameCount*0.06+f.phase)*0.3;
    ctx.globalAlpha=alpha;
    ctx.fillStyle='white';
    ctx.beginPath(); ctx.arc(f.x,fy-2,f.r*(0.5+Math.sin(frameCount*0.08+f.phase)*0.3),0,Math.PI*2); ctx.fill();
    if(state==='playing'){ f.x-=0.5; if(f.x<-10) f.x=W+10; }
  });
  ctx.globalAlpha=1;

  // Light sparkles on water
  for(let i=0;i<8;i++){
    const sx=(Math.sin(i*137.5+frameCount*0.02)*0.5+0.5)*W;
    const sy=H-120+Math.sin(i*73+frameCount*0.015)*20;
    const sa=0.2+Math.sin(frameCount*0.07+i)*0.2;
    ctx.globalAlpha=sa;
    ctx.fillStyle='#fff';
    ctx.beginPath(); ctx.arc(sx,sy,1.5,0,Math.PI*2); ctx.fill();
  }
  ctx.globalAlpha=1;

  // === BEACH / SAND ===
  const sand=ctx.createLinearGradient(0,H-90,0,H);
  sand.addColorStop(0,'#F5C842'); sand.addColorStop(0.3,'#E8B830'); sand.addColorStop(1,'#C8921A');
  ctx.fillStyle=sand; ctx.beginPath();
  ctx.moveTo(0,H-90);
  // Wavy sand edge
  for(let x=0;x<=W;x+=5){
    ctx.lineTo(x, H-90+Math.sin(x*0.04+frameCount*0.01)*3);
  }
  ctx.lineTo(W,H); ctx.lineTo(0,H); ctx.closePath(); ctx.fill();

  // Sand texture dots
  ctx.fillStyle='rgba(200,150,50,0.3)';
  for(let i=0;i<30;i++){
    const sx=(i*73.1)%W, sy=H-75+(i*17.3)%50;
    ctx.beginPath(); ctx.arc(sx,sy,1+Math.sin(i)*0.5,0,Math.PI*2); ctx.fill();
  }
  // Wet sand gleam near water
  const wetSand=ctx.createLinearGradient(0,H-95,0,H-80);
  wetSand.addColorStop(0,'rgba(255,255,255,0)'); wetSand.addColorStop(0.5,'rgba(255,255,200,0.2)'); wetSand.addColorStop(1,'rgba(255,255,255,0)');
  ctx.fillStyle=wetSand; ctx.fillRect(0,H-95,W,15);

  // Seashells
  drawShell(80,H-68,0.8); drawShell(200,H-72,1.0); drawShell(330,H-65,0.7);

  // === PALM TREES ===
  drawCartoonPalm(28,H-82,1.0,false);
  drawCartoonPalm(W-38,H-82,1.0,true);

  // Mar-a-Lago sign
  ctx.fillStyle='rgba(255,255,255,0.22)'; ctx.font='bold 10px Oswald'; ctx.textAlign='left';
  ctx.fillText('⛳ MAR-A-LAGO RESTRICTED AIRSPACE',8,H-98);
}

function drawCloud(x,y,scale){
  ctx.save(); ctx.translate(x,y); ctx.scale(scale,scale);
  ctx.fillStyle='rgba(255,255,255,0.9)';
  ctx.beginPath(); ctx.arc(0,0,18,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.arc(24,4,14,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.arc(-22,5,13,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.arc(10,-8,12,0,Math.PI*2); ctx.fill();
  ctx.fillStyle='rgba(255,255,255,0.95)';
  ctx.fillRect(-22,0,60,16);
  ctx.restore();
}

function drawShell(x,y,s){
  ctx.save(); ctx.translate(x,y); ctx.scale(s,s);
  ctx.fillStyle='#f4d0a0'; ctx.strokeStyle='#c8a070'; ctx.lineWidth=0.8;
  ctx.beginPath(); ctx.arc(0,0,5,Math.PI,0); ctx.fill(); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(-5,0); ctx.lineTo(0,6); ctx.lineTo(5,0); ctx.closePath(); ctx.fill(); ctx.stroke();
  // ridges
  ctx.strokeStyle='rgba(180,130,80,0.5)'; ctx.lineWidth=0.5;
  for(let i=-3;i<=3;i+=1.5){ ctx.beginPath(); ctx.moveTo(i,-0.5); ctx.lineTo(i*0.6,5); ctx.stroke(); }
  ctx.restore();
}

function drawCartoonPalm(x,baseY,scale,mirrorX){
  ctx.save(); ctx.translate(x,baseY);
  if(mirrorX) ctx.scale(-1,1);

  const sway=Math.sin(frameCount*0.015)*3;
  const trunkH=115;

  // Shadow
  ctx.fillStyle='rgba(0,0,0,0.18)';
  ctx.beginPath(); ctx.ellipse(10,0,22,6,0,0,Math.PI*2); ctx.fill();

  // Trunk — segmented cartoon look
  ctx.strokeStyle='#5D4037'; ctx.lineWidth=11; ctx.lineCap='round';
  ctx.beginPath();
  ctx.moveTo(0,0);
  ctx.quadraticCurveTo(sway*2,-trunkH*0.4, sway*1.5+4,-trunkH*0.75);
  ctx.quadraticCurveTo(sway+8,-trunkH*0.88, sway+6,-trunkH);
  ctx.stroke();
  // Trunk highlight
  ctx.strokeStyle='#6D4C41'; ctx.lineWidth=5;
  ctx.beginPath();
  ctx.moveTo(3,0);
  ctx.quadraticCurveTo(sway*2+3,-trunkH*0.4, sway*1.5+7,-trunkH*0.75);
  ctx.quadraticCurveTo(sway+11,-trunkH*0.88, sway+9,-trunkH);
  ctx.stroke();
  // Bark segments
  ctx.strokeStyle='rgba(80,50,30,0.4)'; ctx.lineWidth=9;
  for(let i=0.1;i<1;i+=0.12){
    const px=sway*(1-i)*1.8+4*i, py=-trunkH*i;
    ctx.beginPath(); ctx.moveTo(px-4,py); ctx.lineTo(px+5,py); ctx.stroke();
  }

  // Crown base (coconuts)
  const cx=sway+6, cy=-trunkH;
  ctx.fillStyle='#5D3A1A';
  ctx.beginPath(); ctx.arc(cx,cy,7,0,Math.PI*2); ctx.fill();
  // 2 coconuts
  [[cx-5,cy+4],[cx+6,cy+3]].forEach(([nx,ny])=>{
    ctx.fillStyle='#6D4C41'; ctx.beginPath(); ctx.arc(nx,ny,5,0,Math.PI*2); ctx.fill();
    ctx.fillStyle='#4E342E'; ctx.beginPath(); ctx.arc(nx,ny,2,0,Math.PI*2); ctx.fill();
  });

  // Fronds — 7 detailed palm leaves
  const fronds=[
    {a:-0.3,len:52,droop:0.55},  // right
    {a:-0.9,len:48,droop:0.5},
    {a:-1.5,len:50,droop:0.45},
    {a:0.3,len:48,droop:0.5},
    {a:0.9,len:44,droop:0.55},
    {a:1.6,len:46,droop:0.5},
    {a:-0.05,len:44,droop:0.35},
  ];
  fronds.forEach(f=>{
    const windSway=Math.sin(frameCount*0.015+f.a)*4;
    const fa=f.a+windSway*0.04;
    const tipX=cx+Math.cos(fa-Math.PI/2)*f.len;
    const tipY=cy+Math.sin(fa-Math.PI/2)*f.len+f.len*f.droop;
    const midX=cx+Math.cos(fa-Math.PI/2)*f.len*0.55;
    const midY=cy+Math.sin(fa-Math.PI/2)*f.len*0.55+f.len*f.droop*0.3;

    // Main frond spine
    ctx.strokeStyle='#2E7D32'; ctx.lineWidth=2.5; ctx.lineCap='round';
    ctx.beginPath(); ctx.moveTo(cx,cy); ctx.quadraticCurveTo(midX,midY,tipX,tipY); ctx.stroke();

    // Leaflets along frond
    for(let t=0.2;t<=1;t+=0.18){
      const lx=cx+(tipX-cx)*t, ly=cy+(tipY-cy)*t + Math.pow(t,2)*f.len*f.droop*0.6;
      const leafAngle=fa-Math.PI/2+Math.sin(t*3)*0.3;
      const leafLen=8+t*10;
      // Left leaflet
      ctx.fillStyle=`hsl(${115+t*15},${55+t*20}%,${28+t*12}%)`;
      ctx.save(); ctx.translate(lx,ly); ctx.rotate(leafAngle-0.5);
      ctx.beginPath(); ctx.moveTo(0,0); ctx.quadraticCurveTo(-leafLen*0.3,-leafLen*0.5,-leafLen*0.1,-leafLen);
      ctx.quadraticCurveTo(leafLen*0.2,-leafLen*0.5,0,0); ctx.closePath(); ctx.fill();
      ctx.restore();
      // Right leaflet
      ctx.fillStyle=`hsl(${118+t*15},${50+t*20}%,${32+t*10}%)`;
      ctx.save(); ctx.translate(lx,ly); ctx.rotate(leafAngle+0.5);
      ctx.beginPath(); ctx.moveTo(0,0); ctx.quadraticCurveTo(leafLen*0.3,-leafLen*0.5,leafLen*0.1,-leafLen);
      ctx.quadraticCurveTo(-leafLen*0.2,-leafLen*0.5,0,0); ctx.closePath(); ctx.fill();
      ctx.restore();
    }
  });
  ctx.restore();
}

// ── OTHER BACKGROUNDS ─────────────────────────────────────────────
let wStars=[];
for(let i=0;i<50;i++) wStars.push({x:Math.random()*W,y:Math.random()*H*0.55,r:Math.random()*1.2+0.3});
function drawWhiteHouseBg(){
  const g=ctx.createLinearGradient(0,0,0,H);
  g.addColorStop(0,'#0D1B2A');g.addColorStop(0.5,'#1565C0');g.addColorStop(1,'#1a1a1a');
  ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
  wStars.forEach(s=>{ctx.fillStyle=`rgba(255,255,200,${0.5+Math.sin(frameCount*0.04+s.x)*0.3})`;ctx.beginPath();ctx.arc(s.x,s.y,s.r,0,Math.PI*2);ctx.fill();});
  ctx.fillStyle='rgba(255,255,255,0.13)';ctx.fillRect(100,H-130,220,80);
  for(let i=0;i<6;i++){ctx.fillStyle='rgba(255,255,255,0.1)';ctx.fillRect(110+i*36,H-130,10,80);}
  ctx.fillStyle='rgba(255,255,255,0.15)';ctx.fillRect(90,H-140,240,15);ctx.fillRect(140,H-160,140,25);
  const lawnG=ctx.createLinearGradient(0,H-55,0,H);lawnG.addColorStop(0,'#2E7D32');lawnG.addColorStop(1,'#1B5E20');
  ctx.fillStyle=lawnG;ctx.fillRect(0,H-55,W,55);
  ctx.fillStyle='#388E3C';ctx.fillRect(0,H-55,W,5);
  ctx.fillStyle='#B71C1C';ctx.fillRect(310,H-220,30,5);ctx.fillRect(310,H-210,30,5);ctx.fillRect(310,H-200,30,5);
  ctx.fillStyle='#0D47A1';ctx.fillRect(310,H-220,14,10);
  ctx.strokeStyle='#9E9E9E';ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(310,H-55);ctx.lineTo(310,H-220);ctx.stroke();
  ctx.fillStyle='rgba(200,180,0,0.4)';ctx.font='bold 11px Oswald';ctx.textAlign='left';
  ctx.fillText('RESTRICTED AIRSPACE — 1600 PENN.',6,H-62);
}
let spaceStars=[];
for(let i=0;i<120;i++) spaceStars.push({x:Math.random()*W,y:Math.random()*H,r:Math.random()*1.5+0.2,spd:Math.random()*0.8+0.1});
function drawSpaceBg(){
  ctx.fillStyle='#000';ctx.fillRect(0,0,W,H);
  spaceStars.forEach(s=>{
    ctx.fillStyle=`rgba(255,255,230,${0.4+Math.sin(frameCount*0.03+s.x)*0.4})`;
    ctx.beginPath();ctx.arc(s.x,s.y,s.r,0,Math.PI*2);ctx.fill();
    if(state==='playing'){s.x-=s.spd;if(s.x<0){s.x=W;s.y=Math.random()*H;}}
  });
  const eg=ctx.createRadialGradient(W/2,H+80,0,W/2,H+80,200);
  eg.addColorStop(0,'rgba(30,100,200,0.5)');eg.addColorStop(1,'rgba(0,0,0,0)');
  ctx.fillStyle=eg;ctx.fillRect(0,H-100,W,100);
  const nb=ctx.createRadialGradient(300,80,0,300,80,120);
  nb.addColorStop(0,'rgba(180,0,255,0.15)');nb.addColorStop(1,'rgba(0,0,0,0)');
  ctx.fillStyle=nb;ctx.fillRect(0,0,W,H);
  const goldG=ctx.createLinearGradient(0,H-40,0,H);goldG.addColorStop(0,'#FFD700');goldG.addColorStop(1,'#B8860B');
  ctx.fillStyle=goldG;ctx.fillRect(0,H-40,W,40);
  ctx.fillStyle='rgba(255,215,0,0.3)';ctx.font='bold 11px Oswald';ctx.textAlign='left';
  ctx.fillText('TRUMP SPACE FORCE COMMAND',6,H-48);
}
function drawNukeBg(){
  const t=frameCount*0.01;
  const g=ctx.createLinearGradient(0,0,0,H);
  g.addColorStop(0,`hsl(${20+Math.sin(t)*10},90%,12%)`);g.addColorStop(0.5,`hsl(${30+Math.sin(t)*15},80%,20%)`);g.addColorStop(1,'#000');
  ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
  ctx.fillStyle='rgba(255,80,0,0.07)';ctx.beginPath();ctx.arc(W/2,H/2,120+Math.sin(t*3)*10,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle='rgba(255,100,0,0.15)';ctx.lineWidth=1;
  for(let i=0;i<W;i+=40){ctx.beginPath();ctx.moveTo(i,0);ctx.lineTo(i,H);ctx.stroke();}
  for(let i=0;i<H;i+=40){ctx.beginPath();ctx.moveTo(0,i);ctx.lineTo(W,i);ctx.stroke();}
  ctx.fillStyle='#1a0a00';ctx.fillRect(0,H-40,W,40);
  ctx.fillStyle='rgba(255,80,0,0.5)';ctx.fillRect(0,H-40,W,3);
  ctx.fillStyle='rgba(255,120,0,0.5)';ctx.font='bold 11px Oswald';ctx.textAlign='left';
  ctx.fillText('⚠ DEFCON 1 AIRSPACE',6,H-48);
}
function drawBg(){
  const l=getLevel(score);
  if(l===1) drawBeachBg();
  else if(l===2) drawWhiteHouseBg();
  else if(l===3) drawSpaceBg();
  else drawNukeBg();
}

// ── DONALD ────────────────────────────────────────────────────────
function drawDonald(x,y,rot){
  ctx.save(); ctx.translate(x+don.w/2,y+don.h/2); ctx.rotate(rot);
  if(don.invincible>0&&Math.floor(frameCount/4)%2===0) ctx.globalAlpha=0.35;
  const hw=don.w/2,hh=don.h/2;
  ctx.fillStyle='rgba(0,0,0,0.2)';ctx.beginPath();ctx.ellipse(2,hh+4,hw-4,5,0,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#1a237e';ctx.beginPath();ctx.roundRect(-hw+4,-2,don.w-8,hh+8,4);ctx.fill();
  ctx.fillStyle='#fff';ctx.beginPath();ctx.moveTo(-6,-2);ctx.lineTo(6,-2);ctx.lineTo(4,hh+6);ctx.lineTo(-4,hh+6);ctx.closePath();ctx.fill();
  ctx.fillStyle='#cc0000';ctx.beginPath();ctx.moveTo(-4,0);ctx.lineTo(4,0);ctx.lineTo(6,hh+10);ctx.lineTo(0,hh+14);ctx.lineTo(-6,hh+10);ctx.closePath();ctx.fill();
  ctx.fillStyle='#1a237e';
  ctx.beginPath();ctx.moveTo(-hw+4,-2);ctx.lineTo(-6,-2);ctx.lineTo(-10,-hh+14);ctx.closePath();ctx.fill();
  ctx.beginPath();ctx.moveTo(hw-4,-2);ctx.lineTo(6,-2);ctx.lineTo(10,-hh+14);ctx.closePath();ctx.fill();
  ctx.fillStyle='#f4c47a';ctx.fillRect(-6,-hh+12,12,8);
  ctx.fillStyle='#f4a550';ctx.beginPath();ctx.ellipse(0,-hh+4,18,20,0,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#e8954a';
  ctx.beginPath();ctx.ellipse(-17,-hh+6,5,7,0.2,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(17,-hh+6,5,7,-0.2,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#D4A017';
  ctx.beginPath();ctx.moveTo(-18,-hh+2);ctx.quadraticCurveTo(-20,-hh-14,0,-hh-18);ctx.quadraticCurveTo(20,-hh-14,18,-hh+2);ctx.quadraticCurveTo(8,-hh-4,-4,-hh-2);ctx.closePath();ctx.fill();
  ctx.fillStyle='#e8b820';
  ctx.beginPath();ctx.moveTo(-10,-hh-4);ctx.quadraticCurveTo(0,-hh-16,10,-hh-10);ctx.quadraticCurveTo(2,-hh-8,-10,-hh-4);ctx.closePath();ctx.fill();
  ctx.fillStyle='#1a1a1a';
  ctx.beginPath();ctx.ellipse(-7,-hh+8,3.5,3,0,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(7,-hh+8,3.5,3,0,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='white';
  ctx.beginPath();ctx.ellipse(-7,-hh+7,2,1.5,0,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(7,-hh+7,2,1.5,0,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle='#8B6914';ctx.lineWidth=2;
  ctx.beginPath();ctx.moveTo(-12,-hh+4);ctx.lineTo(-3,-hh+5);ctx.stroke();
  ctx.beginPath();ctx.moveTo(12,-hh+4);ctx.lineTo(3,-hh+5);ctx.stroke();
  ctx.strokeStyle='#c06020';ctx.lineWidth=2.5;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(-7,-hh+15);ctx.quadraticCurveTo(0,-hh+13,7,-hh+15);ctx.stroke();
  ctx.fillStyle='#f4a550';
  ctx.beginPath();ctx.ellipse(-hw+2,4,5,7,-0.3,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(hw-2,4,5,7,0.3,0,Math.PI*2);ctx.fill();
  ctx.globalAlpha=1; ctx.restore();
}

// ── FLAG DRAWING ──────────────────────────────────────────────────
// Flags are drawn in the jet's local (x-flipped) space.
// All horizontal-stripe flags look identical mirrored, so no correction needed.
// The US canton will appear on the correct side because the whole jet is mirrored.
function drawFlag(ctx, type, x, y, w, h){
  ctx.save(); ctx.beginPath(); ctx.rect(x,y,w,h); ctx.clip();
  if(type==='china'){
    // Red background
    ctx.fillStyle='#DE2910'; ctx.fillRect(x,y,w,h);
    // Large yellow star
    ctx.fillStyle='#FFDE00';
    ctx.save(); ctx.translate(x+w*0.25,y+h*0.3);
    const bigR=h*0.22;
    ctx.beginPath();
    for(let i=0;i<10;i++){
      const ang=(i*Math.PI/5)-Math.PI/2;
      const rr=i%2===0?bigR:bigR*0.4;
      if(i===0) ctx.moveTo(Math.cos(ang)*rr,Math.sin(ang)*rr);
      else ctx.lineTo(Math.cos(ang)*rr,Math.sin(ang)*rr);
    }
    ctx.closePath(); ctx.fill(); ctx.restore();
    // 4 small stars
    const smR=h*0.09;
    [[w*0.55,h*0.12],[w*0.65,h*0.25],[w*0.65,h*0.45],[w*0.55,h*0.58]].forEach(function(pos){
      ctx.save(); ctx.translate(x+pos[0],y+pos[1]);
      ctx.beginPath();
      for(let i=0;i<10;i++){
        const ang=(i*Math.PI/5)-Math.PI/2;
        const rr=i%2===0?smR:smR*0.4;
        if(i===0) ctx.moveTo(Math.cos(ang)*rr,Math.sin(ang)*rr);
        else ctx.lineTo(Math.cos(ang)*rr,Math.sin(ang)*rr);
      }
      ctx.closePath(); ctx.fill(); ctx.restore();
    });
  } else if(type==='russia'){
    // White/Blue/Red top to bottom
    ctx.fillStyle='#FFFFFF'; ctx.fillRect(x,y,w,h/3);
    ctx.fillStyle='#1C3F95'; ctx.fillRect(x,y+h/3,w,h/3);
    ctx.fillStyle='#CE2028'; ctx.fillRect(x,y+2*h/3,w,h/3);
  } else if(type==='iran'){
    // Green/White/Red top to bottom
    ctx.fillStyle='#239F40'; ctx.fillRect(x,y,w,h/3);
    ctx.fillStyle='#FFFFFF'; ctx.fillRect(x,y+h/3,w,h/3);
    ctx.fillStyle='#DA0000'; ctx.fillRect(x,y+2*h/3,w,h/3);
    // Crescent - drawn as shape, not text, so no mirroring issue
    ctx.fillStyle='#DA0000';
    ctx.beginPath(); ctx.arc(x+w/2,y+h*0.5,h*0.22,0,Math.PI*2); ctx.fill();
    ctx.fillStyle='#FFFFFF';
    ctx.beginPath(); ctx.arc(x+w/2+h*0.06,y+h*0.5,h*0.17,0,Math.PI*2); ctx.fill();
  } else if(type==='ukraine'){
    ctx.fillStyle='#005BBB'; ctx.fillRect(x,y,w,h/2);
    ctx.fillStyle='#FFD500'; ctx.fillRect(x,y+h/2,w,h/2);
  }
  ctx.restore();
}

// ── JET DRAWINGS (with flags + realistic engine) ────────
// Jet is drawn nose-left (toward Donald), engine-right (trailing)
// x,y = top-left corner of bounding box. Jet occupies roughly x to x+OW+24, y to y+30
function drawJetWithFlag(x,y,_unused,type){
  // Translate to center of jet bounding box, flip X so nose faces LEFT (toward Donald)
  ctx.save();
  ctx.translate(x + (OW+24)/2, y+15);  // center of jet
  ctx.scale(-1,1);                       // mirror so nose points left
  ctx.translate(-(OW+24)/2, -15);       // shift back to draw coords

  const palette={
    china: {body:'#78909c',dark:'#455a64',wing:'#90a4ae',shade:'#546e7a'},
    russia:{body:'#4a5568',dark:'#2d3748',wing:'#5a6780',shade:'#3a4a5e'},
    iran:  {body:'#5d4e37',dark:'#3e3020',wing:'#6e5a42',shade:'#4a3a28'},
    ukraine:{body:'#4a6741',dark:'#2e4228',wing:'#5a7a50',shade:'#3a5232'},
  };
  const p=palette[type]||palette.us;

  // ── Fuselage (main body, tapered tube shape) ──
  ctx.fillStyle=p.body;
  ctx.beginPath();
  ctx.moveTo(OW+24,15);       // nose tip
  ctx.lineTo(OW,10);          // nose-body join top
  ctx.lineTo(OW*0.6,7);       // fuselage top front
  ctx.lineTo(OW*0.1,9);       // fuselage top rear
  ctx.lineTo(-14,13);          // tail top
  ctx.lineTo(-14,17);          // tail bottom
  ctx.lineTo(OW*0.1,21);      // fuselage bottom rear
  ctx.lineTo(OW*0.6,23);      // fuselage bottom front
  ctx.lineTo(OW,20);          // nose-body join bottom
  ctx.closePath(); ctx.fill();

  // Fuselage top sheen
  ctx.fillStyle='rgba(255,255,255,0.1)';
  ctx.beginPath();
  ctx.moveTo(OW+22,14); ctx.lineTo(OW,10); ctx.lineTo(OW*0.3,8); ctx.lineTo(OW*0.3,12); ctx.lineTo(OW,14); ctx.closePath(); ctx.fill();

  // Fuselage underside shadow
  ctx.fillStyle='rgba(0,0,0,0.25)';
  ctx.beginPath();
  ctx.moveTo(OW*0.1,21); ctx.lineTo(OW*0.6,23); ctx.lineTo(OW,20); ctx.lineTo(OW,18); ctx.lineTo(OW*0.6,20); ctx.lineTo(OW*0.1,19); ctx.closePath(); ctx.fill();

  // ── Nose cone ──
  ctx.fillStyle=p.dark;
  ctx.beginPath();
  ctx.moveTo(OW,10); ctx.lineTo(OW+24,15); ctx.lineTo(OW,20); ctx.closePath(); ctx.fill();
  // Nose highlight
  ctx.fillStyle='rgba(255,255,255,0.15)';
  ctx.beginPath();
  ctx.moveTo(OW,10); ctx.lineTo(OW+20,14); ctx.lineTo(OW+14,15); ctx.lineTo(OW,12); ctx.closePath(); ctx.fill();

  // ── Main swept wing ──
  ctx.fillStyle=p.wing;
  ctx.beginPath();
  ctx.moveTo(OW*0.55,10);     // wing root leading
  ctx.lineTo(OW*0.1, -8);     // wingtip leading
  ctx.lineTo(-8,-4);           // wingtip trailing
  ctx.lineTo(OW*0.25,13);     // wing root trailing
  ctx.closePath(); ctx.fill();
  // Wing top sheen
  ctx.fillStyle='rgba(255,255,255,0.1)';
  ctx.beginPath();
  ctx.moveTo(OW*0.55,10); ctx.lineTo(OW*0.2,-6); ctx.lineTo(OW*0.05,-4); ctx.lineTo(OW*0.3,13); ctx.closePath(); ctx.fill();
  // Wing bottom shadow
  ctx.fillStyle='rgba(0,0,0,0.2)';
  ctx.beginPath();
  ctx.moveTo(OW*0.25,13); ctx.lineTo(-8,-4); ctx.lineTo(-6,0); ctx.lineTo(OW*0.2,14); ctx.closePath(); ctx.fill();

  // ── Horizontal stabilizer (rear small wing) ──
  ctx.fillStyle=p.shade;
  ctx.beginPath();
  ctx.moveTo(OW*0.08,13);
  ctx.lineTo(-12,4);
  ctx.lineTo(-14,6);
  ctx.lineTo(-4,15);
  ctx.closePath(); ctx.fill();

  // ── Vertical tail fin ──
  ctx.fillStyle=p.shade;
  ctx.beginPath();
  ctx.moveTo(-4,13);
  ctx.lineTo(-14,4);
  ctx.lineTo(-14,13);
  ctx.closePath(); ctx.fill();

  // ── Flag on fuselage (centered) ──
  drawFlag(ctx, type, 12, 10, 22, 12);
  ctx.strokeStyle='rgba(0,0,0,0.35)'; ctx.lineWidth=0.6;
  ctx.strokeRect(12,10,22,12);

  // ── Cockpit ──
  ctx.fillStyle='#1a2a35';
  ctx.beginPath(); ctx.ellipse(OW*0.75,15,10,5.5,0,0,Math.PI*2); ctx.fill();
  // Canopy glass with gradient
  const cg=ctx.createLinearGradient(OW*0.75-8,10,OW*0.75+8,20);
  cg.addColorStop(0,'#b2dfdb'); cg.addColorStop(0.4,'#4dd0e1'); cg.addColorStop(1,'#006064');
  ctx.fillStyle=cg;
  ctx.beginPath(); ctx.ellipse(OW*0.75,15,8,4,0,0,Math.PI*2); ctx.fill();
  // Canopy frame
  ctx.strokeStyle='rgba(0,0,0,0.5)'; ctx.lineWidth=0.8;
  ctx.beginPath(); ctx.ellipse(OW*0.75,15,8,4,0,0,Math.PI*2); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(OW*0.75-8,15); ctx.lineTo(OW*0.75+8,15); ctx.stroke();
  // Glare highlight
  ctx.fillStyle='rgba(255,255,255,0.4)';
  ctx.beginPath(); ctx.ellipse(OW*0.72,12.5,3.5,1.8,-0.3,0,Math.PI*2); ctx.fill();

  // ── Engine / afterburner ──
  // Engine housing
  ctx.fillStyle=p.dark;
  ctx.beginPath(); ctx.ellipse(-11,15,7,9,0,0,Math.PI*2); ctx.fill();
  // Engine ring detail
  ctx.strokeStyle='rgba(255,255,255,0.2)'; ctx.lineWidth=1.5;
  ctx.beginPath(); ctx.ellipse(-11,15,5,7,0,0,Math.PI*2); ctx.stroke();
  // Core glow
  const coreG=ctx.createRadialGradient(-11,15,0,-11,15,7);
  coreG.addColorStop(0,'#ffffff'); coreG.addColorStop(0.15,'#fff9c4');
  coreG.addColorStop(0.4,'#ff8f00'); coreG.addColorStop(0.75,'#e64a19'); coreG.addColorStop(1,'rgba(150,0,0,0)');
  ctx.fillStyle=coreG; ctx.beginPath(); ctx.ellipse(-11,15,7,9,0,0,Math.PI*2); ctx.fill();
  // Afterburner flame plume (animated flicker)
  const fl=10+Math.sin(frameCount*0.35+x*0.1)*5;
  const flG=ctx.createLinearGradient(-11,15,-11-fl,15);
  flG.addColorStop(0,'rgba(255,200,50,0.95)'); flG.addColorStop(0.4,'rgba(255,80,0,0.7)'); flG.addColorStop(1,'rgba(255,100,0,0)');
  ctx.fillStyle=flG;
  ctx.beginPath();
  ctx.moveTo(-11,10); ctx.lineTo(-11-fl,14+Math.sin(frameCount*0.2)*1.5);
  ctx.lineTo(-11,20); ctx.closePath(); ctx.fill();
  // Outer flame
  const fl2=fl*0.6;
  ctx.fillStyle='rgba(255,160,0,0.3)';
  ctx.beginPath();
  ctx.moveTo(-11,8); ctx.lineTo(-11-fl2,15); ctx.lineTo(-11,22); ctx.closePath(); ctx.fill();

  // ── Panel line detail ──
  ctx.strokeStyle='rgba(0,0,0,0.18)'; ctx.lineWidth=0.6; ctx.setLineDash([3,3]);
  ctx.beginPath(); ctx.moveTo(OW*0.5,10); ctx.lineTo(OW*0.15,10); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(OW*0.5,20); ctx.lineTo(OW*0.15,20); ctx.stroke();
  ctx.setLineDash([]);

  ctx.restore();
}

// ── CONSTITUTION ──────────────────────────────────────────────────
function drawConstitution(x,y){
  ctx.save(); ctx.translate(x,y);
  const t=frameCount*0.05;
  ctx.shadowColor='#FFD700'; ctx.shadowBlur=14+Math.sin(t)*5;
  ctx.fillStyle='#f5e6b8'; ctx.beginPath(); ctx.roundRect(-18,-24,36,48,4); ctx.fill();
  ctx.fillStyle='#d4b87a'; ctx.fillRect(-18,-24,36,6); ctx.fillRect(-18,18,36,6);
  ctx.fillStyle='#5d3a1a'; ctx.font='bold 6px Oswald'; ctx.textAlign='center';
  ctx.fillText('WE THE',0,-10); ctx.fillText('PEOPLE',0,-2);
  ctx.fillStyle='#8b6030'; ctx.font='5px Oswald';
  ctx.fillText('Art. I — Congress',0,8); ctx.fillText('Art. II — POTUS',0,15);
  ctx.fillStyle='#FFD700'; ctx.font='bold 12px serif'; ctx.fillText('★',0,-18);
  ctx.shadowBlur=0; ctx.restore();
}

function drawVanceCouch(x,y){
  ctx.save(); ctx.translate(x,y);
  const bob=Math.sin(frameCount*0.06)*2;
  // Glow aura
  ctx.shadowColor='#a855f7'; ctx.shadowBlur=16+Math.sin(frameCount*0.05)*4;

  // === COUCH ===
  // Back cushion
  ctx.fillStyle='#7c3aed';
  ctx.beginPath(); ctx.roundRect(-30,-28+bob,60,20,5); ctx.fill();
  // Seat cushion
  ctx.fillStyle='#8b5cf6';
  ctx.beginPath(); ctx.roundRect(-30,-8+bob,60,18,4); ctx.fill();
  // Couch legs
  ctx.fillStyle='#5b21b6';
  ctx.fillRect(-26,10+bob,8,8); ctx.fillRect(18,10+bob,8,8);
  // Armrests
  ctx.fillStyle='#6d28d9';
  ctx.beginPath(); ctx.roundRect(-36,-14+bob,12,26,4); ctx.fill();
  ctx.beginPath(); ctx.roundRect(24,-14+bob,12,26,4); ctx.fill();
  // Cushion seam lines
  ctx.strokeStyle='rgba(255,255,255,0.2)'; ctx.lineWidth=1;
  ctx.beginPath(); ctx.moveTo(0,-8+bob); ctx.lineTo(0,10+bob); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(-30,2+bob); ctx.lineTo(30,2+bob); ctx.stroke();

  // === JD VANCE (sitting) ===
  const vy=-8+bob;
  // Body / suit
  ctx.fillStyle='#1e3a5f';
  ctx.beginPath(); ctx.roundRect(-11,vy-14,22,20,3); ctx.fill();
  // Shirt/tie
  ctx.fillStyle='#fff'; ctx.beginPath(); ctx.moveTo(-4,vy-14); ctx.lineTo(4,vy-14); ctx.lineTo(3,vy+6); ctx.lineTo(-3,vy+6); ctx.closePath(); ctx.fill();
  ctx.fillStyle='#dc2626'; ctx.beginPath(); ctx.moveTo(-2,vy-12); ctx.lineTo(2,vy-12); ctx.lineTo(3,vy+6); ctx.lineTo(0,vy+9); ctx.lineTo(-3,vy+6); ctx.closePath(); ctx.fill();
  // Legs
  ctx.fillStyle='#1e3a5f'; ctx.fillRect(-10,vy+6,8,12); ctx.fillRect(2,vy+6,8,12);
  // Shoes
  ctx.fillStyle='#111'; ctx.beginPath(); ctx.ellipse(-6,vy+19,6,3,0,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(6,vy+19,6,3,0,0,Math.PI*2); ctx.fill();
  // Head
  ctx.fillStyle='#e8b08a';
  ctx.beginPath(); ctx.ellipse(0,vy-22,9,10,0,0,Math.PI*2); ctx.fill();
  // Dark hair (JD's signature short dark hair)
  ctx.fillStyle='#2c1810';
  ctx.beginPath(); ctx.ellipse(0,vy-29,9,5,0,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.rect(-9,vy-32,18,6); ctx.fill();
  // Beard shadow
  ctx.fillStyle='rgba(44,24,16,0.35)';
  ctx.beginPath(); ctx.ellipse(0,vy-17,7,5,0,0,Math.PI*2); ctx.fill();
  // Eyes
  ctx.fillStyle='#1a1a1a';
  ctx.beginPath(); ctx.arc(-3,vy-24,1.2,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.arc(3,vy-24,1.2,0,Math.PI*2); ctx.fill();
  // Slight smile
  ctx.strokeStyle='#a0522d'; ctx.lineWidth=1.2; ctx.lineCap='round';
  ctx.beginPath(); ctx.moveTo(-3,vy-19); ctx.quadraticCurveTo(0,vy-17,3,vy-19); ctx.stroke();

  // "+10" floating label
  const pulse=0.8+Math.sin(frameCount*0.1)*0.2;
  ctx.globalAlpha=pulse;
  ctx.fillStyle='#FFD700'; ctx.font='bold 11px "Bebas Neue",cursive'; ctx.textAlign='center';
  ctx.fillText('+10 PTS',0,-44+bob);
  ctx.globalAlpha=1;

  ctx.shadowBlur=0; ctx.restore();
}

// ── KIM JONG-UN ON ICBM ──────────────────────────────────────────
function drawKimICBM(x,y){
  ctx.save(); ctx.translate(x,y);
  const bob=Math.sin(frameCount*0.07)*3;
  const t=frameCount*0.05;

  // Glow aura - red/orange nuclear
  ctx.shadowColor='#ff4400'; ctx.shadowBlur=20+Math.sin(t)*6;

  // === ICBM MISSILE ===
  const mx=0, my=bob;
  // Missile body
  const missileGrad=ctx.createLinearGradient(mx-12,my,mx+12,my);
  missileGrad.addColorStop(0,'#b0bec5'); missileGrad.addColorStop(0.3,'#eceff1');
  missileGrad.addColorStop(0.7,'#cfd8dc'); missileGrad.addColorStop(1,'#78909c');
  ctx.fillStyle=missileGrad;
  ctx.beginPath(); ctx.roundRect(mx-12,my+5,24,38,3); ctx.fill();
  // Nose cone
  ctx.fillStyle='#e53935';
  ctx.beginPath(); ctx.moveTo(mx-10,my+5); ctx.lineTo(mx,my-12); ctx.lineTo(mx+10,my+5); ctx.closePath(); ctx.fill();
  // Nose tip glint
  ctx.fillStyle='rgba(255,255,255,0.5)';
  ctx.beginPath(); ctx.moveTo(mx-3,my+2); ctx.lineTo(mx,my-10); ctx.lineTo(mx+2,my+1); ctx.closePath(); ctx.fill();
  // North Korea flag on missile body
  ctx.save();
  const nkx=mx-10, nky=my+8, nkw=20, nkh=13;
  ctx.beginPath(); ctx.rect(nkx,nky,nkw,nkh); ctx.clip();
  ctx.fillStyle='#024FA2'; ctx.fillRect(nkx,nky,nkw,nkh*0.2);
  ctx.fillStyle='#FFFFFF'; ctx.fillRect(nkx,nky+nkh*0.2,nkw,nkh*0.08);
  ctx.fillStyle='#C40000'; ctx.fillRect(nkx,nky+nkh*0.28,nkw,nkh*0.44);
  ctx.fillStyle='#FFFFFF'; ctx.fillRect(nkx,nky+nkh*0.72,nkw,nkh*0.08);
  ctx.fillStyle='#024FA2'; ctx.fillRect(nkx,nky+nkh*0.8,nkw,nkh*0.2);
  ctx.fillStyle='#FFFFFF'; ctx.beginPath(); ctx.arc(nkx+nkw*0.3,nky+nkh*0.5,nkh*0.22,0,Math.PI*2); ctx.fill();
  ctx.fillStyle='#C40000'; ctx.save(); ctx.translate(nkx+nkw*0.3,nky+nkh*0.5); drawStarShape(0,0,nkh*0.08,nkh*0.18,5); ctx.restore();
  ctx.restore();
  ctx.strokeStyle='rgba(0,0,0,0.3)'; ctx.lineWidth=0.5; ctx.strokeRect(nkx,nky,nkw,nkh);
  // Fin details
  ctx.fillStyle='#546e7a';
  ctx.beginPath(); ctx.moveTo(mx-12,my+40); ctx.lineTo(mx-20,my+50); ctx.lineTo(mx-12,my+50); ctx.closePath(); ctx.fill();
  ctx.beginPath(); ctx.moveTo(mx+12,my+40); ctx.lineTo(mx+20,my+50); ctx.lineTo(mx+12,my+50); ctx.closePath(); ctx.fill();
  // Engine flame
  const fh=14+Math.sin(frameCount*0.4)*5;
  const fGrad=ctx.createLinearGradient(mx,my+43,mx,my+43+fh);
  fGrad.addColorStop(0,'#fff9c4'); fGrad.addColorStop(0.2,'#ffcc02');
  fGrad.addColorStop(0.6,'#ff6d00'); fGrad.addColorStop(1,'rgba(255,80,0,0)');
  ctx.fillStyle=fGrad;
  ctx.beginPath(); ctx.moveTo(mx-6,my+43); ctx.lineTo(mx,my+43+fh); ctx.lineTo(mx+6,my+43); ctx.closePath(); ctx.fill();
  // Side flame wisps
  ctx.fillStyle='rgba(255,150,0,0.4)';
  ctx.beginPath(); ctx.moveTo(mx-8,my+42); ctx.lineTo(mx-12,my+42+fh*0.7); ctx.lineTo(mx-4,my+42); ctx.closePath(); ctx.fill();
  ctx.beginPath(); ctx.moveTo(mx+8,my+42); ctx.lineTo(mx+12,my+42+fh*0.7); ctx.lineTo(mx+4,my+42); ctx.closePath(); ctx.fill();

  // === KIM JONG-UN (sitting astride missile, arms raised triumphantly) ===
  const ky=my-8+bob;
  // Legs straddling missile
  ctx.fillStyle='#1a237e'; // dark blue suit trousers
  ctx.beginPath(); ctx.ellipse(mx-10,ky+14,7,5,0.4,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(mx+10,ky+14,7,5,-0.4,0,Math.PI*2); ctx.fill();
  // Body - Mao suit (dark)
  ctx.fillStyle='#212121';
  ctx.beginPath(); ctx.roundRect(mx-11,ky-2,22,18,3); ctx.fill();
  // Suit collar detail
  ctx.fillStyle='#333'; ctx.beginPath(); ctx.moveTo(mx-4,ky-2); ctx.lineTo(mx,ky+4); ctx.lineTo(mx+4,ky-2); ctx.closePath(); ctx.fill();
  // Arms raised (V for victory / waving)
  ctx.strokeStyle='#e8b08a'; ctx.lineWidth=4; ctx.lineCap='round';
  ctx.beginPath(); ctx.moveTo(mx-10,ky+4); ctx.lineTo(mx-18,ky-10); ctx.stroke(); // left arm up
  ctx.beginPath(); ctx.moveTo(mx+10,ky+4); ctx.lineTo(mx+18,ky-10); ctx.stroke(); // right arm up
  // Hands
  ctx.fillStyle='#e8b08a';
  ctx.beginPath(); ctx.arc(mx-18,ky-11,4,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.arc(mx+18,ky-11,4,0,Math.PI*2); ctx.fill();
  // Head (round, chubby)
  ctx.fillStyle='#d4a574';
  ctx.beginPath(); ctx.ellipse(mx,ky-12,11,12,0,0,Math.PI*2); ctx.fill();
  // Kim's iconic flat-top haircut
  ctx.fillStyle='#1a1a1a';
  ctx.beginPath(); ctx.rect(mx-11,ky-24,22,10); ctx.fill();
  ctx.beginPath(); ctx.ellipse(mx,ky-22,11,4,0,0,Math.PI,true); ctx.fill(); // flat top
  // Ears
  ctx.fillStyle='#c89060';
  ctx.beginPath(); ctx.ellipse(mx-11,ky-12,3,4,0,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(mx+11,ky-12,3,4,0,0,Math.PI*2); ctx.fill();
  // Eyes (small, squinting with glee)
  ctx.fillStyle='#1a1a1a';
  ctx.beginPath(); ctx.ellipse(mx-4,ky-13,2.5,1.5,0,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(mx+4,ky-13,2.5,1.5,0,0,Math.PI*2); ctx.fill();
  // Big grin
  ctx.strokeStyle='#8b4513'; ctx.lineWidth=1.5; ctx.lineCap='round';
  ctx.beginPath(); ctx.moveTo(mx-5,ky-7); ctx.quadraticCurveTo(mx,ky-4,mx+5,ky-7); ctx.stroke();
  // Teeth
  ctx.fillStyle='white'; ctx.fillRect(mx-3,ky-8,6,2);

  // "+50" label
  const pulse=0.8+Math.sin(frameCount*0.12)*0.2;
  ctx.globalAlpha=pulse;
  ctx.fillStyle='#ff4400'; ctx.font='bold 13px "Bebas Neue",cursive'; ctx.textAlign='center';
  ctx.fillText('+50 PTS',mx,my-30+bob);
  ctx.globalAlpha=1;

  ctx.shadowBlur=0; ctx.restore();
}

// ── TAKAICHI PICKUP ───────────────────────────────────────────────
function drawTakaichi(x,y){
  ctx.save(); ctx.translate(x,y);
  const bob=Math.sin(frameCount*0.06)*2;
  const t=frameCount*0.04;

  // Soft pink/red glow
  ctx.shadowColor='#ff69b4'; ctx.shadowBlur=14+Math.sin(t)*4;

  const py=bob;
  // === TAKAICHI character ===
  // Body - Japan-flag shirt (white with red circle)
  ctx.fillStyle='#ffffff';
  ctx.beginPath(); ctx.roundRect(-11,py-2,22,22,3); ctx.fill();
  // Red circle on shirt (Japan flag)
  ctx.fillStyle='#bc002d';
  ctx.beginPath(); ctx.arc(0,py+8,7,0,Math.PI*2); ctx.fill();
  // Shirt collar
  ctx.strokeStyle='#ddd'; ctx.lineWidth=1;
  ctx.beginPath(); ctx.moveTo(-4,py-2); ctx.lineTo(0,py+4); ctx.lineTo(4,py-2); ctx.stroke();
  // Skirt (dark, formal)
  ctx.fillStyle='#2d2d5e';
  ctx.beginPath(); ctx.moveTo(-11,py+20); ctx.lineTo(-14,py+38); ctx.lineTo(14,py+38); ctx.lineTo(11,py+20); ctx.closePath(); ctx.fill();
  // Arms in open hug gesture
  ctx.strokeStyle='#f4c2a0'; ctx.lineWidth=4; ctx.lineCap='round';
  ctx.beginPath(); ctx.moveTo(-11,py+6); ctx.quadraticCurveTo(-22,py+2,-24,py+10); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(11,py+6); ctx.quadraticCurveTo(22,py+2,24,py+10); ctx.stroke();
  // Hands open
  ctx.fillStyle='#f4c2a0';
  ctx.beginPath(); ctx.arc(-24,py+11,4,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.arc(24,py+11,4,0,Math.PI*2); ctx.fill();
  // Legs
  ctx.fillStyle='#1a1a2e';
  ctx.fillRect(-7,py+38,5,10); ctx.fillRect(2,py+38,5,10);
  // Shoes
  ctx.fillStyle='#111';
  ctx.beginPath(); ctx.ellipse(-5,py+49,5,3,0,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(5,py+49,5,3,0,0,Math.PI*2); ctx.fill();
  // Neck
  ctx.fillStyle='#f4c2a0'; ctx.fillRect(-4,py-6,8,7);
  // Head
  ctx.fillStyle='#f0c8a0';
  ctx.beginPath(); ctx.ellipse(0,py-16,10,11,0,0,Math.PI*2); ctx.fill();
  // Hair - short dark bob style
  ctx.fillStyle='#1a1a1a';
  ctx.beginPath(); ctx.ellipse(0,py-22,10,6,0,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.rect(-10,py-22,20,8); ctx.fill();
  ctx.beginPath(); ctx.ellipse(-10,py-17,3,6,0.2,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(10,py-17,3,6,-0.2,0,Math.PI*2); ctx.fill();
  // Eyes
  ctx.fillStyle='#1a1a1a';
  ctx.beginPath(); ctx.ellipse(-4,py-17,2,1.5,0,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(4,py-17,2,1.5,0,0,Math.PI*2); ctx.fill();
  // Smile
  ctx.strokeStyle='#c06060'; ctx.lineWidth=1.5; ctx.lineCap='round';
  ctx.beginPath(); ctx.moveTo(-4,py-11); ctx.quadraticCurveTo(0,py-8,4,py-11); ctx.stroke();
  // Japanese flag small badge on collar
  ctx.fillStyle='white'; ctx.beginPath(); ctx.roundRect(-16,py-4,10,7,1); ctx.fill();
  ctx.fillStyle='#bc002d'; ctx.beginPath(); ctx.arc(-11,py-1,2.5,0,Math.PI*2); ctx.fill();

  // "JAPAN HUG +5" label
  const pulse=0.8+Math.sin(frameCount*0.1)*0.2;
  ctx.globalAlpha=pulse;
  ctx.fillStyle='#ff69b4'; ctx.font='bold 10px "Bebas Neue",cursive'; ctx.textAlign='center';
  ctx.fillText('🇯🇵 HUG +5',0,py-36+bob);
  ctx.globalAlpha=1;

  ctx.shadowBlur=0; ctx.restore();
}


// -- AMERICAN FLAG POWERUP --
function drawAmericanFlag(x,y){
  ctx.save(); ctx.translate(x,y);
  const bob=Math.sin(frameCount*0.08)*3;
  ctx.shadowColor="#FFD700"; ctx.shadowBlur=18+Math.sin(frameCount*0.05)*6;
  ctx.strokeStyle="#aaa"; ctx.lineWidth=2; ctx.lineCap="round";
  ctx.beginPath(); ctx.moveTo(-2,30+bob); ctx.lineTo(-2,-30+bob); ctx.stroke();
  ctx.fillStyle="#FFD700"; ctx.beginPath(); ctx.arc(-2,-32+bob,4,0,Math.PI*2); ctx.fill();
  const fw=36,fh=22,fx=-2,fy=-28+bob;
  ctx.save();
  ctx.beginPath();
  ctx.moveTo(fx,fy);
  for(let i=0;i<=fw;i+=2) ctx.lineTo(fx+i,fy+Math.sin(i*0.22+frameCount*0.12)*3);
  ctx.lineTo(fx+fw,fy+fh);
  for(let i=fw;i>=0;i-=2) ctx.lineTo(fx+i,fy+fh+Math.sin(i*0.22+frameCount*0.12)*2);
  ctx.closePath(); ctx.clip();
  const sH=fh/7;
  for(let i=0;i<7;i++){ctx.fillStyle=i%2===0?"#B22234":"#FFFFFF";ctx.fillRect(fx,fy+i*sH,fw,sH+0.5);}
  ctx.fillStyle="#3C3B6E"; ctx.fillRect(fx,fy,fw*0.42,fh*0.55);
  ctx.fillStyle="white";
  for(let r=0;r<3;r++) for(let c=0;c<4;c++){
    ctx.beginPath();ctx.arc(fx+fw*0.07+c*fw*0.09,fy+fh*0.1+r*fh*0.15,1,0,Math.PI*2);ctx.fill();
  }
  ctx.restore();
  ctx.globalAlpha=0.7+Math.sin(frameCount*0.15)*0.3;
  ctx.fillStyle="#FFD700"; ctx.font="bold 10px Oswald"; ctx.textAlign="center";
  ctx.fillText("INVINCIBLE 10s",0,46+bob);
  ctx.globalAlpha=1; ctx.shadowBlur=0; ctx.restore();
}

function drawPowerupOverlay(){
  if(powerupTimer<=0) return;
  const t=powerupTimer/600;
  const flash=Math.sin(frameCount*0.4)*0.5+0.5;
  ctx.strokeStyle="rgba("+(Math.floor(200+55*flash))+","+(Math.floor(50*flash))+",50,0.75)";
  ctx.lineWidth=6; ctx.strokeRect(3,3,W-6,H-6);
  ctx.fillStyle="rgba(0,0,0,0.4)"; ctx.fillRect(10,H-18,W-20,8);
  const barW=(W-20)*t;
  const bG=ctx.createLinearGradient(10,0,10+barW,0);
  bG.addColorStop(0,"#B22234");bG.addColorStop(0.5,"#FFFFFF");bG.addColorStop(1,"#3C3B6E");
  ctx.fillStyle=bG; ctx.fillRect(10,H-18,barW,8);
  ctx.fillStyle="rgba(255,255,255,0.85)"; ctx.font="bold 9px Oswald"; ctx.textAlign="center";
  ctx.fillText("USA MODE - INVINCIBLE",W/2,H-11);
  for(let i=0;i<5;i++){
    const sx=(Math.sin(frameCount*0.06+i*1.3)*0.4+0.5)*W;
    const sy=(Math.cos(frameCount*0.05+i*0.9)*0.35+0.5)*H;
    ctx.globalAlpha=0.25+Math.sin(frameCount*0.1+i)*0.2;
    ctx.fillStyle="#FFD700"; ctx.font=(12+i*3)+"px serif"; ctx.textAlign="center";
    ctx.fillText("*",sx,sy);
  }
  ctx.globalAlpha=1;
}

function drawStarShape(cx,cy,ir,or,pts){
  ctx.beginPath();
  for(let i=0;i<pts*2;i++){
    const a=(i*Math.PI/pts)-Math.PI/2, r=i%2===0?or:ir;
    if(i===0) ctx.moveTo(cx+Math.cos(a)*r,cy+Math.sin(a)*r);
    else ctx.lineTo(cx+Math.cos(a)*r,cy+Math.sin(a)*r);
  }
  ctx.closePath(); ctx.fill();
}
function drawStar(cx,cy,ir,or,pts){
  ctx.beginPath();
  for(let i=0;i<pts*2;i++){
    const a=(i*Math.PI/pts)-Math.PI/2, r=i%2===0?or:ir;
    if(i===0) ctx.moveTo(cx+Math.cos(a)*r,cy+Math.sin(a)*r);
    else ctx.lineTo(cx+Math.cos(a)*r,cy+Math.sin(a)*r);
  }
  ctx.closePath(); ctx.fill();
}

// ── OBSTACLE MANAGEMENT ───────────────────────────────────────────
function obstacleType(){
  const r=Math.random();
  if(r<0.30) return 'china';
  if(r<0.52) return 'russia';
  if(r<0.70) return 'iran';
  if(r<0.88) return 'ukraine';
  return 'russia';
}
function spawnObstacle(){
  const minY=60,maxY=H-80-GAP;
  const topH=minY+Math.random()*(maxY-minY);
  obstacles.push({x:W+20,topH,scored:false,type:obstacleType()});
}
function spawnConstitution(){
  if(Math.random()<0.15){
    // Place it in the GAP of the most recently spawned obstacle so it's always reachable and never overlapping jets
    if(obstacles.length>0){
      const lastOb=obstacles[obstacles.length-1];
      const gapCenter=lastOb.topH+GAP/2;
      // Offset horizontally so it appears midway between this obstacle and the next
      pickups.push({x:lastOb.x-OW/2-30, y:gapCenter, type:'constitution'});
    } else {
      pickups.push({x:W+60, y:H/2, type:'constitution'});
    }
  }
  // Rare JD Vance couch (~5% chance)
  if(Math.random()<0.05){
    pickups.push({x:W+80, y:H*0.3+Math.random()*H*0.4, type:'vance'});
  }
  // Very rare Kim Jong-un ICBM (~3% chance, +50pts)
  if(Math.random()<0.03){
    pickups.push({x:W+100, y:H*0.2+Math.random()*H*0.45, type:'kim'});
  }
  // Takaichi hug bonus (~8% chance, +5pts)
  if(Math.random()<0.08){
    pickups.push({x:W+60, y:H*0.25+Math.random()*H*0.5, type:'takaichi'});
  }
  if(Math.random()<0.02){
    pickups.push({x:W+70, y:H*0.2+Math.random()*H*0.5, type:'americanflag'});
  }
}
function drawObstacle(ob){
  // Top jet: y so that bottom of 30px-tall body = ob.topH  => y = ob.topH - 30
  // Bottom jet: y so that top of body = ob.topH + GAP      => y = ob.topH + GAP
  // Both use identical orientation (no flip) — nose faces left toward Donald
  drawJetWithFlag(ob.x-OW, ob.topH-30,      false, ob.type); // top jet
  drawJetWithFlag(ob.x-OW, ob.topH+GAP,     false, ob.type); // bottom jet
}

// ── HUD ───────────────────────────────────────────────────────────
function drawHUD(){
  for(let i=0;i<3;i++){
    ctx.globalAlpha=i<lives?1:0.2;
    ctx.font='20px serif'; ctx.textAlign='left';
    ctx.fillText('❤',10+i*26,30);
  }
  ctx.globalAlpha=1;
  ctx.fillStyle='rgba(0,0,0,0.45)'; ctx.beginPath(); ctx.roundRect(W/2-50,10,100,36,8); ctx.fill();
  ctx.fillStyle='#FFD700'; ctx.font='bold 28px "Bebas Neue",cursive'; ctx.textAlign='center';
  ctx.fillText(score,W/2,40);
  ctx.fillStyle='rgba(0,0,0,0.45)'; ctx.beginPath(); ctx.roundRect(W-70,10,60,28,6); ctx.fill();
  ctx.fillStyle='#fff'; ctx.font='bold 14px Oswald'; ctx.textAlign='center';
  ctx.fillText('LVL '+level,W-40,28);
  ctx.textAlign='left';
}

// ── SPLASH SCREEN ─────────────────────────────────────────────────
// AudioContext needs a user gesture — we queue the jingle and fire it
// on the very first user interaction (canvas click/touch/keydown).
let splashJinglePlayed=false, splashJingleQueued=false;
function playSplashJingle(){
  if(splashJinglePlayed||muted) return;
  try{
    const ac=getAudioCtx();
    if(!ac){ return; }
    splashJinglePlayed=true;
    // Use resume() promise to guarantee audio is running before scheduling notes
    const scheduleNotes=()=>{
      const now=ac.currentTime;
      // 5-note cinematic chime: C4-E4-G4-C5-E5
      [[261.6,0,0.5],[329.6,0.22,0.5],[392,0.44,0.5],[523.3,0.68,0.7],[659.3,0.95,1.2]].forEach(([f,t,dur])=>{
        const o=ac.createOscillator(), g=ac.createGain();
        o.type='sine'; o.frequency.value=f;
        g.gain.setValueAtTime(0, now+t);
        g.gain.linearRampToValueAtTime(0.35, now+t+0.06);
        g.gain.exponentialRampToValueAtTime(0.001, now+t+dur);
        o.connect(g); g.connect(ac.destination);
        o.start(now+t); o.stop(now+t+dur+0.05);
      });
      // Warm bass harmonics
      [[130.8,0,1.2],[164.8,0.44,0.9],[261.6,0.68,1.5]].forEach(([f,t,dur])=>{
        const o=ac.createOscillator(), g=ac.createGain();
        o.type='triangle'; o.frequency.value=f;
        g.gain.setValueAtTime(0, now+t);
        g.gain.linearRampToValueAtTime(0.15, now+t+0.08);
        g.gain.exponentialRampToValueAtTime(0.001, now+t+dur);
        o.connect(g); g.connect(ac.destination);
        o.start(now+t); o.stop(now+t+dur+0.05);
      });
    };
    if(ac.state==='suspended'){
      ac.resume().then(scheduleNotes).catch(()=>{ splashJinglePlayed=false; });
    } else {
      scheduleNotes();
    }
  }catch(e){ splashJinglePlayed=false; }
}
// Fire jingle on very first user gesture — no state check needed
// (jump() may have already changed state by the time this runs,
//  so we check splashJinglePlayed only, not state)
function tryPlaySplashJingle(){
  if(!splashJinglePlayed) playSplashJingle();
}

function drawSplash(){
  // Total splash = 360 frames (6s at 60fps)
  const TOTAL=360;
  const prog=Math.min(1, splashTimer/TOTAL);

  // Pure black background
  ctx.fillStyle='#000';
  ctx.fillRect(0,0,W,H);

  // Scanlines for atmosphere
  for(let y=0;y<H;y+=3){
    ctx.fillStyle='rgba(255,255,255,0.03)';
    ctx.fillRect(0,y,W,1);
  }

  // Card slides in from top — settles by prog=0.3, stays through to end
  const slideEase=prog<0.3 ? 1-Math.pow(1-prog/0.3,3) : 1;
  const cardY = H/2 + (1-slideEase)*(-H-100);

  ctx.save();
  ctx.translate(W/2, cardY);

  const cardW=300, cardH=160;

  // Card drop shadow
  ctx.fillStyle='rgba(255,255,255,0.06)';
  ctx.fillRect(-cardW/2+8, -cardH/2+8, cardW, cardH);

  // Card body — pure black with white border
  ctx.fillStyle='#000';
  ctx.fillRect(-cardW/2, -cardH/2, cardW, cardH);

  // Clean white border — double line for elegance
  ctx.strokeStyle='#fff';
  ctx.lineWidth=3;
  ctx.strokeRect(-cardW/2, -cardH/2, cardW, cardH);
  ctx.strokeStyle='rgba(255,255,255,0.25)';
  ctx.lineWidth=1;
  ctx.strokeRect(-cardW/2+7, -cardH/2+7, cardW-14, cardH-14);

  // Fade-in alpha for everything inside card (starts at prog=0.25)
  const innerAlpha = Math.min(1, Math.max(0,(prog-0.25)*5));
  ctx.globalAlpha = innerAlpha * slideEase;

  // ── SOUZA — large, bold, white, elegant serif-ish font ──────
  // Letter-by-letter stamp-in effect: each letter scales from 1.4→1.0
  const letters='SOUZA';
  const lSpacing=44;
  const totalLW=(letters.length-1)*lSpacing;
  // Letters start appearing at prog=0.35, spaced 0.06 apart
  letters.split('').forEach((ch,li)=>{
    const lp=Math.min(1,Math.max(0,(prog-0.35-li*0.05)*12));
    const scale=1+(1-lp)*0.5; // stamp from big down to normal
    const lAlpha=lp;
    ctx.save();
    ctx.translate(-totalLW/2+li*lSpacing, -24);
    ctx.scale(scale, scale);
    ctx.globalAlpha=lAlpha*innerAlpha*slideEase;
    // White shadow for depth
    ctx.fillStyle='rgba(255,255,255,0.18)';
    ctx.font='bold 54px Georgia, "Times New Roman", serif';
    ctx.textAlign='center';
    ctx.fillText(ch, 2, 2);
    // White letter
    ctx.fillStyle='#fff';
    ctx.fillText(ch, 0, 0);
    ctx.restore();
  });

  ctx.globalAlpha=innerAlpha*slideEase;

  // Thin horizontal rule under SOUZA
  const ruleProg=Math.min(1,Math.max(0,(prog-0.62)*8));
  const ruleW=(cardW-48)*ruleProg;
  ctx.strokeStyle='rgba(255,255,255,0.7)';
  ctx.lineWidth=1;
  ctx.beginPath();
  ctx.moveTo(-ruleW/2, 12);
  ctx.lineTo(ruleW/2, 12);
  ctx.stroke();

  // ── GAMES — spaced caps below the rule ──────────────────────
  const gamesProg=Math.min(1,Math.max(0,(prog-0.66)*10));
  ctx.globalAlpha=gamesProg*innerAlpha*slideEase;
  ctx.fillStyle='rgba(255,255,255,0.75)';
  ctx.font='500 13px Georgia, "Times New Roman", serif';
  ctx.textAlign='center';
  ctx.letterSpacing='10px';
  ctx.fillText('G A M E S', 0, 38);
  ctx.letterSpacing='0px';

  // ── copyright line ───────────────────────────────────────────
  const cpProg=Math.min(1,Math.max(0,(prog-0.75)*8));
  ctx.globalAlpha=cpProg*innerAlpha*slideEase*0.4;
  ctx.fillStyle='#fff';
  ctx.font='10px Georgia, serif';
  ctx.fillText('© 2025 Souza Games', 0, 62);

  ctx.restore();
  ctx.globalAlpha=1;

  // ── Blinking "PRESS ANY KEY" prompt ─────────────────────────
  const promptProg=Math.min(1,Math.max(0,(prog-0.85)*8));
  if(promptProg>0){
    const blink=Math.sin(splashTimer*0.14)*0.5+0.5;
    ctx.globalAlpha=promptProg*0.5*blink;
    ctx.fillStyle='#fff';
    ctx.font='11px Georgia, "Times New Roman", serif';
    ctx.textAlign='center';
    ctx.fillText('PRESS ANY KEY TO CONTINUE', W/2, H-36);
  }
  ctx.globalAlpha=1;
  ctx.textAlign='left';
}

function drawIdle(){
  ctx.fillStyle='rgba(0,0,0,0.62)'; ctx.fillRect(0,0,W,H);
  ctx.textAlign='center';
  ctx.fillStyle='#FFD700'; ctx.font='bold 58px "Bebas Neue",cursive'; ctx.fillText('FLAPPY',W/2,H/2-115);
  ctx.fillStyle='#FF4444'; ctx.font='bold 58px "Bebas Neue",cursive'; ctx.fillText('DONALD II',W/2,H/2-60);
  ctx.fillStyle='white'; ctx.font='15px Oswald'; ctx.fillText('"The Art of the Dodge"',W/2,H/2-28);
  drawDonald(W/2-don.w/2,H/2-10,0);
  ctx.fillStyle='#FF4444'; ctx.font='24px serif'; ctx.fillText('❤ ❤ ❤  3 Lives',W/2,H/2+80);
  ctx.fillStyle='#FFD700'; ctx.font='bold 20px Oswald'; ctx.fillText('TAP or SPACE to begin',W/2,H/2+112);
  ctx.fillStyle='#aaa'; ctx.font='12px Oswald'; ctx.fillText('Dodge jets · Grab the Constitution · Survive',W/2,H/2+134);
  ctx.textAlign='left';
}

let levelUpTimer=0;
function drawLevelUp(){
  if(levelUpTimer<=0) return;
  const alpha=Math.min(1,levelUpTimer/30);
  ctx.globalAlpha=alpha;
  ctx.fillStyle='rgba(0,0,0,0.55)'; ctx.fillRect(0,H/2-50,W,100);
  ctx.fillStyle='#FFD700'; ctx.font='bold 52px "Bebas Neue",cursive'; ctx.textAlign='center';
  ctx.fillText('LEVEL '+level+'!',W/2,H/2+14);
  ctx.fillStyle='white'; ctx.font='bold 16px Oswald';
  const msgs=['NEW TERRITORY. WINNING!','HARDER JETS. STRONGER DONALD.','SPACE FORCE ENGAGED!','DEFCON 1. MAXIMUM DODGING.'];
  ctx.fillText(msgs[Math.min(level-2,3)],W/2,H/2+38);
  ctx.globalAlpha=1; ctx.textAlign='left';
  levelUpTimer--;
}

function drawLeaderboard(startY){
  const lb=leaderboard;
  ctx.textAlign='center';
  // Header
  ctx.fillStyle='#FFD700'; ctx.font='bold 18px "Bebas Neue",cursive';
  ctx.fillText('🏆  LEADERBOARD  🏆',W/2,startY);
  // Column headers
  ctx.fillStyle='#888'; ctx.font='11px Oswald';
  ctx.fillText('RANK',W/2-130,startY+18);
  ctx.fillText('NAME',W/2-70,startY+18);
  ctx.fillText('SCORE',W/2+20,startY+18);
  ctx.fillText('DATE',W/2+90,startY+18);
  // Divider
  ctx.strokeStyle='rgba(255,215,0,0.3)'; ctx.lineWidth=1;
  ctx.beginPath(); ctx.moveTo(W/2-145,startY+22); ctx.lineTo(W/2+145,startY+22); ctx.stroke();
  if(!lb.length){
    ctx.fillStyle='#555'; ctx.font='13px Oswald'; ctx.textAlign='center';
    ctx.fillText('No scores yet — be the first!',W/2,startY+46);
    return;
  }
  const medals=['🥇','🥈','🥉'];
  lb.slice(0,8).forEach((e,i)=>{
    const ry=startY+38+i*24;
    const isMe=(lastEntryId&&e.id===lastEntryId);
    ctx.fillStyle=isMe?'#FFD700':(i<3?['#FFD700','#C0C0C0','#CD7F32'][i]:'#ccc');
    ctx.font=isMe?'bold 13px Oswald':'13px Oswald';
    ctx.textAlign='center';
    ctx.fillText(medals[i]||(i+1)+'.',W/2-130,ry);
    ctx.fillText(e.initials,W/2-70,ry);
    ctx.fillText(e.score,W/2+20,ry);
    ctx.fillStyle=isMe?'#FFD700':'#666';
    ctx.font='11px Oswald';
    ctx.fillText(e.date,W/2+90,ry);
  });
}

function drawDead(){
  ctx.fillStyle='rgba(0,0,0,0.78)'; ctx.fillRect(0,0,W,H);
  ctx.textAlign='center';
  ctx.fillStyle='#FF4444'; ctx.font='bold 52px "Bebas Neue",cursive'; ctx.fillText('WRONG!',W/2,52);
  ctx.fillStyle='#FFD700'; ctx.font='19px Oswald'; ctx.fillText('SAD! Total disaster.',W/2,80);
  ctx.fillStyle='white'; ctx.font='bold 17px Oswald'; ctx.fillText('Final Score: '+score,W/2,106);
  const trueBest=leaderboard.length?leaderboard[0].score:score;
  if(leaderboard.length && lastEntryId && leaderboard[0].id===lastEntryId){
    ctx.fillStyle='#FFD700'; ctx.font='bold 14px Oswald'; ctx.fillText('🏆 NEW RECORD! TREMENDOUS! 🏆',W/2,128);
  } else if(leaderboard.length){
    ctx.fillStyle='#aaa'; ctx.font='13px Oswald'; ctx.fillText('All-time Best: '+trueBest,W/2,128);
  }
  // Leaderboard
  ctx.fillStyle='rgba(255,255,255,0.05)';
  ctx.beginPath(); ctx.roundRect(W/2-150,142,300,290,8); ctx.fill();
  ctx.strokeStyle='rgba(255,215,0,0.2)'; ctx.lineWidth=1;
  ctx.beginPath(); ctx.roundRect(W/2-150,142,300,290,8); ctx.stroke();
  drawLeaderboard(158);
  ctx.fillStyle='#FFD700'; ctx.font='bold 18px Oswald'; ctx.textAlign='center';
  ctx.fillText('TAP / SPACE to Play Again',W/2,452);
  ctx.textAlign='left';
}

// ── COLLISION ─────────────────────────────────────────────────────
// Gap is the safe zone: ob.topH (top edge) to ob.topH+GAP (bottom edge).
// A hit only occurs if Donald's hitbox overlaps the JET BODIES themselves:
//   - Top jet body: y = ob.topH-30 to ob.topH       → Donald's BOTTOM goes above ob.topH → clipping top jet
//   - Bottom jet body: y = ob.topH+GAP to ob.topH+GAP+30 → Donald's TOP goes below ob.topH+GAP → clipping bottom jet
// Donald hitbox shrunk 10px each side for fairness.
function checkHit(){
  if(don.invincible>0) return false;
  // Ground and ceiling
  if(don.y+don.h>=H-42||don.y<=2) return true;
  // Donald inner hitbox
  const dx1=don.x+10,  dx2=don.x+don.w-10;
  const dy1=don.y+8,   dy2=don.y+don.h-8;
  for(const ob of obstacles){
    // Jet horizontal span on screen (nose left, engine right)
    const jLeft  = ob.x - OW;
    const jRight = ob.x + 24;
    // No horizontal overlap → safe
    if(dx2 <= jLeft || dx1 >= jRight) continue;
    // Jet has fully passed Donald already → safe
    if(jRight <= don.x) continue;
    // Hit top jet: Donald's bottom edge rises into the top jet body (above the gap top)
    if(dy2 < ob.topH && dy2 > ob.topH - 30) return true;
    // Hit bottom jet: Donald's top edge drops into the bottom jet body (below the gap bottom)
    if(dy1 > ob.topH + GAP && dy1 < ob.topH + GAP + 30) return true;
    // Donald fully inside a jet (e.g. spawned inside or extreme speed)
    if(dy2 >= ob.topH && dy1 <= ob.topH) {
      // Donald straddles the top gap edge — this is a hit on top jet
      return true;
    }
    if(dy1 <= ob.topH + GAP && dy2 >= ob.topH + GAP) {
      // Donald straddles the bottom gap edge — hit on bottom jet
      return true;
    }
  }
  return false;
}

// ── MAIN LOOP ─────────────────────────────────────────────────────
const SPAWN_BASE=105;
function update(){
  // Splash screen timer
  if(state==='splash'){
    splashTimer++;
    // Try to play jingle at frame 126 (when first letter appears, prog=0.35)
    // This works on desktop without gesture; mobile falls back to tryPlay on tap
    if(splashTimer===126 && !splashJinglePlayed){
      // Attempt autoplay — browsers may allow if AudioContext created early
      if(!audioCtx){
        try{ audioCtx=new(window.AudioContext||window.webkitAudioContext)(); }catch(e){}
      }
      if(audioCtx){
        audioCtx.resume().then(()=>{ playSplashJingle(); }).catch(()=>{});
      }
    }
    if(splashTimer>=360) state='idle';
    return;
  }
  if(state!=='playing') return;
  frameCount++;
  don.vy+=don.gravity; don.y+=don.vy;
  don.rot=Math.max(-0.4,Math.min(0.55,don.vy*0.055));
  // invincible/powerup tick moved to AFTER checkHit — see end of update()
  // Poop contrail ONLY during American flag powerup (not regular hit-invincible)
  if(powerupTimer>0 && frameCount%3===0){
    particles.push({
      x: don.x+4, y: don.y+don.h-4,
      vx: (Math.random()-0.5)*0.8 - getSpeed()*0.3,
      vy: Math.random()*1.5+0.5,
      r: 5+Math.random()*5,
      life: 38, maxLife: 38,
      type: 'poop',
      wobble: Math.random()*Math.PI*2
    });
  }

  const interval=Math.max(55,SPAWN_BASE-(level-1)*8);
  if(frameCount%interval===0){ spawnObstacle(); spawnConstitution(); }

  const spd=getSpeed();
  obstacles.forEach(o=>o.x-=spd);
  // Remove once the entire jet (nose at ob.x-OW, engine at ob.x+24) is past left edge
  obstacles=obstacles.filter(o=>o.x-OW>-10);
  pickups.forEach(p=>p.x-=spd*0.8);
  pickups=pickups.filter(p=>p.x>-40);

  obstacles.forEach(ob=>{
    if(!ob.scored&&ob.x<don.x){
      ob.scored=true; score++;
      sfxScore();
      document.getElementById('sd').textContent=score;
      if(score>best){best=score;document.getElementById('bd').textContent=best;}
      if([5,10,20,30,40,50,75,100].includes(score)){
        showBanter('score',score);
      } else {
        // Random probability per flag type
        if(ob.type==='russia'  && Math.random()<0.45) showBanter('russia');
        else if(ob.type==='ukraine' && Math.random()<0.45) showBanter('ukraine');
        else if(ob.type==='iran'    && Math.random()<0.40) showBanter('iran');
        else if(ob.type==='china'   && Math.random()<0.40) showBanter('china');
      }
      const newLevel=getLevel(score);
      if(newLevel>level){
        level=newLevel;
        document.getElementById('ld').textContent=level;
        levelUpTimer=90;
        showBanter('levelup');
      }
    }
  });

  pickups=pickups.filter(p=>{
    const hit=don.x+don.w>p.x-22&&don.x<p.x+22&&don.y+don.h>p.y-28&&don.y<p.y+28;
    if(!hit) return true;
    if(p.type==='constitution'){
      if(lives<3) lives++;
      spawnSparkle(p.x,p.y);
      sfxFakeNews();
      showBanter('constitution');
    } else if(p.type==='vance'){
      score+=10;
      document.getElementById('sd').textContent=score;
      if(score>best){best=score;document.getElementById('bd').textContent=best;}
      spawnSparkle(p.x,p.y);
      spawnExplosion(p.x,p.y,['#a855f7','#FFD700','#fff','#c084fc'],16);
      sfxRomantic();
      showBanter('vance');
    } else if(p.type==='kim'){
      score+=50;
      document.getElementById('sd').textContent=score;
      if(score>best){best=score;document.getElementById('bd').textContent=best;}
      spawnSparkle(p.x,p.y);
      spawnExplosion(p.x,p.y,['#ff4400','#FFD700','#fff','#ff8800'],30);
      showBanter('kim');
    } else if(p.type==='takaichi'){
      score+=5;
      document.getElementById('sd').textContent=score;
      if(score>best){best=score;document.getElementById('bd').textContent=best;}
      spawnSparkle(p.x,p.y);
      spawnExplosion(p.x,p.y,['#ff69b4','#fff','#bc002d','#FFD700'],12);
      sfxSmooch();
      showBanter('takaichi');
    } else if(p.type==='americanflag'){
      powerupTimer=600;
      don.invincible=600;
      spawnExplosion(p.x,p.y,['#B22234','#FFFFFF','#3C3B6E','#FFD700'],35);
      sfxInvincible();
      startFartLoop();
      showBanter('americanflag');
    }
    return false;
  });

  if(checkHit()){
    lives--;
    const cx=don.x+don.w/2, cy=don.y+don.h/2;
    if(lives>0){
      don.invincible=120;
      sfxHit();
      spawnExplosion(cx,cy,['#FF4444','#FFD700','#fff'],18);
      // Tears — two streams from each eye
      const faceX=don.x+don.w/2, faceY=don.y+16;
      [-8,8].forEach(ex=>{
        for(let i=0;i<14;i++){
          particles.push({
            x:faceX+ex+(Math.random()-0.5)*3,
            y:faceY+(i*3),
            vx:ex>0?Math.random()*0.8:-(Math.random()*0.8),
            vy:Math.random()*3+2.5,
            r:3.5+Math.random()*3,
            life:65, maxLife:65,
            type:'tear'
          });
        }
      });
    } else {
      spawnExplosion(cx,cy);
      sfxDeath();
      stopFartLoop();
      // Dramatic death tears — thick streams from both eyes
      const faceX=don.x+don.w/2, faceY=don.y+16;
      [-8,8].forEach(ex=>{
        for(let i=0;i<22;i++){
          particles.push({
            x:faceX+ex+(Math.random()-0.5)*4,
            y:faceY+(i*3),
            vx:ex>0?Math.random()*1.2:-(Math.random()*1.2),
            vy:Math.random()*4+3,
            r:4+Math.random()*4,
            life:80, maxLife:80,
            type:'tear'
          });
        }
      });
      state='dead';
      showBanter('death');
      // Show initials overlay immediately — blocks restart until submitted
      showInitialsEntry(score);
    }
  }
  // Decrement AFTER hit check — invincible=1 still blocks THIS frame
  if(don.invincible>0) don.invincible--;
  if(powerupTimer>0){ powerupTimer--; if(powerupTimer>0) don.invincible=Math.max(don.invincible,1); }
}

function draw(){
  ctx.clearRect(0,0,W,H);
  // Splash screen takes over entirely
  if(state==='splash'){ drawSplash(); return; }
  drawBg();
  pickups.forEach(p=>{
    if(p.type==='constitution') drawConstitution(p.x,p.y);
    else if(p.type==='vance') drawVanceCouch(p.x,p.y);
    else if(p.type==='kim') drawKimICBM(p.x,p.y);
    else if(p.type==='takaichi') drawTakaichi(p.x,p.y);
    else if(p.type==='americanflag') drawAmericanFlag(p.x,p.y);
  });
  obstacles.forEach(drawObstacle);
  drawParticles();
  if(state!=='idle') drawDonald(don.x,don.y,don.rot);
  drawHUD();
  drawPowerupOverlay();
  drawLevelUp();
  if(state==='idle') drawIdle();
  if(state==='dead') drawDead();
}

function jump(){
  if(document.getElementById('initials-overlay').classList.contains('show')) return;
  if(state==='splash'){ tryPlaySplashJingle(); state='idle'; splashTimer=360; return; } // skip splash
  if(state==='idle'){ state='playing'; don.y=H/2-don.h/2; don.vy=don.jump; playBgMusic(); return; }
  if(state==='dead'){ reset(); return; }
  if(state==='playing') don.vy=don.jump;
}
function reset(){
  don.y=H/2;don.vy=0;don.rot=0;don.invincible=0;
  obstacles=[];pickups=[];particles=[];powerupTimer=0;
  stopFartLoop();
  score=0;lives=3;level=1;frameCount=0;levelUpTimer=0;waveOffset=0;
  lastEntryId=null; // clear highlight for new game
  document.getElementById('sd').textContent='0';
  document.getElementById('ld').textContent='1';
  state='playing';
}
function togglePause(){
  if(state!=='playing') return;
  paused=!paused;
  document.getElementById('pause-btn').textContent=paused?'▶ RESUME':'⏸ PAUSE';
}
function drawPaused(){
  ctx.fillStyle='rgba(0,0,0,0.78)'; ctx.fillRect(0,0,W,H);
  ctx.textAlign='center';
  ctx.fillStyle='#FFD700'; ctx.font='bold 48px "Bebas Neue",cursive';
  ctx.fillText('⏸ PAUSED',W/2,52);
  ctx.fillStyle='white'; ctx.font='13px Oswald';
  ctx.fillText('Press P or tap RESUME to continue',W/2,76);
  // Leaderboard panel
  ctx.fillStyle='rgba(255,255,255,0.05)';
  ctx.beginPath(); ctx.roundRect(W/2-150,92,300,310,8); ctx.fill();
  ctx.strokeStyle='rgba(255,215,0,0.2)'; ctx.lineWidth=1;
  ctx.beginPath(); ctx.roundRect(W/2-150,92,300,310,8); ctx.stroke();
  drawLeaderboard(108);
  ctx.fillStyle='#555'; ctx.font='12px Oswald'; ctx.textAlign='center';
  ctx.fillText('Current score: '+score,W/2,H-16);
  ctx.textAlign='left';
}
function loop(){
  if(!paused) update();
  draw();
  if(paused) drawPaused();
  requestAnimationFrame(loop);
}

canvas.addEventListener('click',()=>{ tryPlaySplashJingle(); jump(); });
canvas.addEventListener('touchstart',e=>{e.preventDefault();tryPlaySplashJingle();jump();},{passive:false});
document.addEventListener('keydown',e=>{ tryPlaySplashJingle();
  if(e.code==='Space'||e.code==='ArrowUp'){e.preventDefault();if(!paused)jump();}
  if(e.code==='KeyP'||e.code==='Escape'){e.preventDefault();togglePause();}
});

setInterval(()=>{ if(state==='idle') showBanter('idle'); },4000);

// Initials input keyboard handling
document.getElementById('initials-input').addEventListener('keydown',function(e){
  if(e.code==='Enter'){ e.preventDefault(); submitInitials(); }
  e.stopPropagation(); // don't let flap/pause intercept
});
document.getElementById('initials-input').addEventListener('input',function(){
  this.value=this.value.toUpperCase().replace(/[^A-Z]/g,'').slice(0,3);
});
loop();
</script>
</body>
</html>
