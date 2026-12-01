[pozarni-utok-sdh-kondrac.html](https://github.com/user-attachments/files/35697784/pozarni-utok-sdh-kondrac.html)<!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Požární útok – SDH Kondrac</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#14213d;color:#fff;font:16px/1.45 system-ui,sans-serif}
main{max-width:max(360px,min(1800px,calc((100vh - 75px)*4/3 + 16px)));margin:auto;padding:4px 8px}
h1{margin:4px 0;color:#ffb703}
.bar{display:flex;justify-content:space-between;align-items:center;gap:8px}
#hud{position:absolute;top:1.2%;right:1.2%;width:14%;display:flex;flex-direction:column;gap:4px}
#time{font:700 clamp(14px,2.8vw,30px) ui-monospace,monospace;text-align:center;background:#101c33dd;border-radius:10px;padding:2px 0}
#restart{padding:6px 0;font-size:clamp(11px,1.8vw,18px);border:2px solid #fff;background:#d62828}
canvas{width:100%;aspect-ratio:4/3;display:block;border-radius:12px;touch-action:none;user-select:none;-webkit-user-select:none;cursor:crosshair}
button{font:700 16px system-ui;border:0;border-radius:8px;padding:10px 20px;background:#d62828;color:#fff;cursor:pointer}
button.alt{background:#3a4a6b}
.row{display:flex;gap:8px;margin:10px 0;flex-wrap:wrap}
input{font:16px system-ui;padding:9px;border-radius:8px;border:0}
table{width:100%;border-collapse:collapse}
td,th{text-align:left;padding:5px;border-bottom:1px solid #3a4a6b}
.stage{position:relative}
#start{position:absolute;left:50%;top:38%;transform:translate(-50%,-50%);width:70%;padding:3.5% 0;font-size:clamp(28px,7vw,56px);border:4px solid #fff;border-radius:18px;box-shadow:0 8px 24px #0008;white-space:nowrap}
.stage:fullscreen{display:flex;align-items:center;justify-content:center;background:#000}
.stage:fullscreen canvas{width:min(100vw,133.33vh);border-radius:0}
#save{position:absolute;left:50%;top:60%;transform:translate(-50%,-50%);width:min(430px,88%);display:flex;flex-direction:column;gap:8px;text-align:center;padding:14px 18px;background:#101c33f5;border:3px solid #ffb703;border-radius:16px;box-shadow:0 8px 24px #000a}
#myTime{font-size:24px;color:#ffb703;padding:0 36px}
#close{position:absolute;right:8px;top:8px;width:34px;height:34px;padding:0;font-size:24px;line-height:1;background:#3a4a6b}
#save button:disabled{opacity:.4;cursor:default}
.time{padding:3px 10px;font-size:15px;background:#3a4a6b}
.detail td{background:#0b1427}
[hidden]{display:none!important}
</style>
</head>
<body>
<main>
<div class="bar"><h1>Požární útok · SDH Kondrac</h1></div>
<div class="stage"><canvas id="c" width="800" height="600"></canvas><div id="hud"><div id="time">0.00</div><button type="button" id="restart">Restart</button></div><button id="start">Start</button>
<div id="save" hidden>
 <button type="button" id="close" aria-label="Zavřít bez zapsání">×</button>
 <b id="myTime"></b>
 <span id="note">Chceš čas zapsat do žebříčku?</span>
 <input id="name" maxlength="20" placeholder="Tvoje jméno" aria-label="Tvoje jméno" required>
 <button type="button" id="ok">Zapsat čas</button>
</div></div>
<div class="row">
 <button id="full">Celá obrazovka</button>
 <button id="snd" class="alt">Zvuk: zapnutý</button>
</div>
<div id="splits"></div>
<h2>Žebříček</h2>
<p>Kliknutím na čas zobrazíš mezičasy.</p>
<p id="info" role="status"></p>
<table><thead><tr><th>#</th><th>Jméno</th><th>Čas</th><th>Datum</th></tr></thead><tbody id="board"></tbody></table>
<h2>Jak se hraje</h2>
<ol>
<li><b>Start:</b> počkej na „Vpřed!“ a hned klepni nebo stiskni mezerník.</li>
<li><b>Savice:</b> přetáhni konec 1. savice do stroje, spoj s ní 2. savici a její druhý konec přetáhni do kádě a drž ho tam vteřinu.</li>
<li><b>Hadice B:</b> myší nebo prstem přitáhni světle červené koncovky dvou hadic k sobě.</li>
<li><b>Běh:</b> střídej šipky ← → nebo klávesy A a D (na mobilu levou a pravou půlku obrazu).</li>
<li><b>Rozdělovač:</b> myší nebo prstem přetáhni nejdřív přívodní hadici dolů do rozdělovače, potom dvě hadice do horních vývodů.</li>
<li><b>Běh k terčům:</b> krátký úsek se dvěma hadicemi, ovládá se stejně.</li>
<li><b>Terče:</b> voda stříká sama, stačí mířit myší nebo prstem a držet proud na terči, dokud se nerozsvítí.</li>
</ol>
</main>
<script>
const cv=document.getElementById('c'),g=cv.getContext('2d'),$=id=>document.getElementById(id);
const SC=Math.min(3,Math.max(2,(window.devicePixelRatio||1)*1.5));cv.width=800*SC;cv.height=600*SC;g.scale(SC,SC);
const RUN=1700;
const goal=()=>k===3?RUN*1.5:RUN; /* druhý úsek k terčům je poloviční */
const COUPLINGS=['Savice','Hadice B','Rozdělovač'];
let state='idle',t0=0,goAt=0,result=0,splits=[],k=0,ang=0,zone=0,block=0,dist=0,speed=0,last='',
    aim={x:400,y:450},spray=false,fill=[0,0],msg='',sound=true,ac,prev=performance.now();
const targets=[{x:180,y:260},{x:620,y:260}];

function beep(f,d=.12){if(!sound)return;try{ac=ac||new AudioContext();ac.resume();const o=ac.createOscillator(),v=ac.createGain();
 o.frequency.value=f;v.gain.value=.08;o.connect(v).connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}
const elapsed=now=>(now-t0)/1000;
function split(n){splits.push([n,elapsed(performance.now())]);showSplits()}
function showSplits(){$('splits').innerHTML=splits.length?'<h2>Mezičasy</h2><table>'+splits.map(s=>`<tr><td>${s[0]}</td><td>${s[1].toFixed(2)} s</td></tr>`).join('')+'</table>':''}

function start(){state='ready';goAt=performance.now()+1500+Math.random()*2500;splits=[];showSplits();k=0;dist=0;speed=0;last='';fill=[0,0];spray=false;msg='';
 $('save').hidden=true;$('start').hidden=true;$('time').textContent='0.00';$('start').textContent='Zkusit znovu';beep(440)}
function newZone(){zone=Math.random()*Math.PI*2;ang=zone+Math.PI}
const ZW=()=>[1.5,1.4,1.4][k];
const diff=(a,b)=>Math.atan2(Math.sin(a-b),Math.cos(a-b));

function action(){
 const now=performance.now();
 if(state==='ready'){state='false';$('start').hidden=false;msg='Předčasný start! Zkus to znovu.';beep(150,.4)}
 else if(state==='go'){split('Reakce');state='suction';newSuction();beep(600)}
 else if(state==='couple'&&now>block){
  if(Math.abs(diff(ang,zone))<=ZW()/2){beep(880);split(COUPLINGS[k]);k++;
   if(k===2){state='run'}else newZone()}
  else{block=now+800;beep(150,.25)}
 }
}
function step(side){
 if(state!=='run'||side===last)return;
 last=side;speed=Math.min(speed+75,450);beep(side==='L'?220:260,.04)
}
function finish(){state='done';result=elapsed(performance.now());split('Terče');$('time').textContent=result.toFixed(2);
 openSave();beep(660);setTimeout(()=>beep(990,.3),150)}

addEventListener('keydown',e=>{
 if(e.code==='Escape'&&!$('save').hidden)closeSave();
 if(e.target.tagName==='INPUT')return;
 if(['Space','ArrowLeft','ArrowRight'].includes(e.code))e.preventDefault();
 if(e.repeat)return;
 if(e.code==='Space')action();
 if(e.code==='ArrowLeft'||e.code==='KeyA')step('L');
 if(e.code==='ArrowRight'||e.code==='KeyD')step('R');
});
function pos(e){const r=cv.getBoundingClientRect();return{x:(e.clientX-r.left)*800/r.width,y:(e.clientY-r.top)*600/r.height}}
cv.addEventListener('pointerdown',e=>{e.preventDefault();const p=pos(e);cv.setPointerCapture(e.pointerId);
 if(state==='run')step(p.x<400?'L':'R');
 else if(state==='aim')aim=p
 else if(state==='plug')grab(p);
 else if(state==='suction')sGrab(p);
 else if(state==='joinb')bGrab(p);
 else action()});
cv.addEventListener('pointermove',e=>{if(state==='aim')aim=pos(e);if(state==='plug')drag(pos(e));if(state==='suction')sDrag(pos(e));if(state==='joinb')bDrag(pos(e))});
['pointerup','pointercancel'].forEach(n=>cv.addEventListener(n,()=>{if(state==='plug')drop();if(state==='suction')sDrop();if(state==='joinb')bHeld=null}));
$('start').onclick=e=>{e.target.blur();start()};
$('full').onclick=e=>{e.target.blur();const el=document.querySelector('.stage');
 try{el.requestFullscreen().catch(()=>e.target.textContent='Tady nejde – otevři soubor v prohlížeči')}catch(x){e.target.textContent='Tady nejde – otevři soubor v prohlížeči'}};
$('restart').onclick=e=>{e.currentTarget.blur();start()};
$('snd').onclick=e=>{sound=!sound;e.target.textContent='Zvuk: '+(sound?'zapnutý':'vypnutý');e.target.blur()};

/* žebříček – jen v tomto prohlížeči */
let board=[];try{board=(JSON.parse(localStorage.getItem('utok-kondrac'))||[]).slice(0,10)}catch(e){}
let opened=null; /* rozbalený je vždy nejvýš jeden čas */
function renderBoard(){const b=$('board');b.textContent='';
 if(!board.length){b.innerHTML='<tr><td colspan="4">Zatím žádný čas.</td></tr>';return}
 board.forEach((r,i)=>{const tr=b.insertRow();[i+1,r.n].forEach(v=>tr.insertCell().textContent=v);
  const btn=document.createElement('button');btn.type='button';btn.className='time';
  btn.textContent=r.t.toFixed(2)+' s '+(opened===r.n?'▲':'▼');btn.setAttribute('aria-expanded',opened===r.n);
  btn.onclick=()=>{opened=opened===r.n?null:r.n;renderBoard()};
  tr.insertCell().appendChild(btn);tr.insertCell().textContent=r.d;
  if(opened!==r.n)return;
  const row=b.insertRow();row.className='detail';const c=row.insertCell();c.colSpan=4;
  if(!r.s){c.textContent='U tohoto staršího času nejsou mezičasy uložené.';return}
  const t=c.appendChild(document.createElement('table'));
  const head=t.insertRow();['Stanoviště','Úsek','Mezičas'].forEach(v=>head.appendChild(document.createElement('th')).textContent=v);
  let last=0;r.s.forEach(([n,v])=>{const q=t.insertRow();[n,(v-last).toFixed(2)+' s',v.toFixed(2)+' s'].forEach(x=>q.insertCell().textContent=x);last=v})})}
/* okno po doběhu: zapsat, nebo zavřít křížkem; teprve potom „Zkusit znovu“ */
function openSave(){const fits=board.length<10||result<board[board.length-1].t;
 $('myTime').textContent='Tvůj čas: '+result.toFixed(2)+' s';
 $('note').textContent=fits?'Chceš čas zapsat do žebříčku?':'Na 10 nejlepších to tentokrát nestačí.';
 $('name').hidden=$('ok').hidden=!fits;$('name').disabled=!fits;$('info').textContent='';$('save').hidden=false}
function closeSave(){$('save').hidden=true;$('start').hidden=false;document.activeElement.blur()}
$('close').onclick=closeSave;
function saveTime(){const n=$('name').value.trim();if(state!=='done')return;
 if(!n){$('note').textContent='Nejdřív napiš svoje jméno.';$('name').focus();return}
 const old=board.find(r=>r.n.toLowerCase()===n.toLowerCase());
 if(!old||result<old.t){board=board.filter(r=>r!==old);board.push({n,t:result,d:new Date().toLocaleDateString('cs-CZ'),s:splits.map(q=>[...q])});$('info').textContent='Čas je zapsaný pod jménem '+n+'.'}
 else $('info').textContent='Pod jménem '+n+' už je zapsaný lepší nebo stejný čas, zůstává ten.';
 board.sort((a,b)=>a.t-b.t);board=board.slice(0,10);
 try{localStorage.setItem('utok-kondrac',JSON.stringify(board))}catch(e){}
 closeSave();renderBoard();$('info').scrollIntoView({behavior:'smooth',block:'start'})}
$('ok').onclick=saveTime;
$('name').onkeydown=e=>{if(e.key==='Enter'){e.preventDefault();saveTime()}};

/* kreslení – pohled shora, souřadnice dráhy se posouvají s kamerou */
function rect(x,y,w,h,c){g.fillStyle=c;g.fillRect(x,y,w,h)}
function circle(x,y,r,c){g.fillStyle=c;g.beginPath();g.arc(x,y,r,0,7);g.fill()}
function box(x,y,w,h,r,c){g.fillStyle=c;g.beginPath();g.roundRect(x,y,w,h,r);g.fill()}
function text(s,x,y,size=32,c='#fff'){g.font=`700 ${size}px system-ui`;g.textAlign='center';g.lineWidth=5;g.lineJoin='round';g.strokeStyle='#0008';g.strokeText(s,x,y);g.fillStyle=c;g.fillText(s,x,y)}
function label(s,x,y,size){g.font=`700 ${size}px system-ui`;g.textAlign='center';g.fillStyle='#fff';g.fillText(s,x,y)}
function hose(pts,w,c){g.strokeStyle=c;g.lineWidth=w;g.lineCap='round';g.beginPath();g.moveTo(pts[0],pts[1]);g.bezierCurveTo(...pts.slice(2));g.stroke()}
function field(cam){
 rect(0,0,800,600,'#5a9e3f');
 for(let y=100;y<600;y+=70)rect(0,y,800,35,'#ffffff0c');
 /* diváci za zábradlím */
 rect(0,0,800,95,'#8b7e66');
 const off=((cam%960)+960)%960;
 for(let i=-1;i<75;i++){const x=i*24-off+(i+48)%48*0,j=((i%40)+40)%40,y=22+(j*37%50);
  box(x-12,y-7,24,15,7,['#264653','#e76f51','#f4f1de','#3d5a80','#9b2226','#6d597a'][j%6]);circle(x,y,6,['#4a3022','#d9a066','#222','#b0b0b0'][j%4])}
 rect(0,92,800,6,'#6f4e37');for(let x=-(cam%60);x<800;x+=60)rect(x,86,7,18,'#4f3626');
 const bx=520-cam*1;for(const x of [bx,bx+900,bx+1700]){box(x-110,74,220,30,5,'#b5171e');text('SDH KONDRAC',x,96,20,'#ffea00')}
 /* dráha */
 rect(0,135,800,4,'#fffc');rect(0,535,800,4,'#fffc');
 for(let x=-(cam%130);x<820;x+=130){box(x,560,26,14,4,'#ffb703');box(x+65,116,26,8,3,'#eee')}
 rect(470-cam,135,5,404,'#fffa');
}
function man(x,y,phase,angle=0){
 g.save();g.translate(x,y);g.rotate(angle);
 circle(4,6,27,'#0003');
 const s=Math.sin(phase)*18;
 box(-8+s,-17,22,11,5,'#14213d');box(-8-s,6,22,11,5,'#14213d');
 box(-13,-25,26,50,11,'#181a1f');rect(-10,-23,6,46,'#ffe600');
 box(0,-26,26,9,4,'#181a1f');box(0,17,26,9,4,'#181a1f');rect(15,-26,5,9,'#ffe600');rect(15,17,5,9,'#ffe600');
 circle(3,0,15,'#1d4ed8');rect(-9,-3,24,6,'#60a5fa');
 g.restore()
}
function base(cam){
 const o=-cam;
 /* káď */
 circle(95+o,370,66,'#343a40');circle(95+o,370,55,'#48a9d6');g.strokeStyle='#ffffff88';g.lineWidth=3;for(const r of[20,36]){g.beginPath();g.arc(95+o,370,r,.4,2.2);g.stroke()}
 /* plachta se strojem */
 box(185+o,290,190,180,14,'#2f4858');g.strokeStyle='#ffffff55';g.lineWidth=2;g.strokeRect(193+o,298,174,164);
 if(k>=1)hose([125+o,370,155+o,300,180+o,345,232+o,365],17,'#222');else hose([205+o,448,250+o,425,300+o,468,355+o,445],17,'#222');
 box(232+o,338,92,62,12,'#d62828');circle(262+o,369,17,'#adb5bd');circle(262+o,369,7,'#343a40');box(288+o,350,26,38,5,'#6a040f');rect(228+o,330,100,6,'#ced4da');rect(228+o,402,100,6,'#ced4da');
 label('SDH Kondrac',278+o,397,11);text('PS 12',278+o,428,16);
 /* hadice B vede ze stroje za běžcem až k rozdělovači */
 if(k>=2){const end=Math.min(Math.max(345,290+dist),RUN+255)-cam;hose([324+o,370,380+o,430,end-60,340,end,370],11,'#adb5bd')}
 else{circle(345+o,320,20,'#adb5bd');circle(345+o,320,8,'#6c757d')}
 /* rozdělovač a dvě hadice k hasiči */
 const d=RUN+250-cam;
 if(k>=3){const e=Math.max(d+95,300);for(const q of[-1,1])hose([d+42,370+q*24,d+90,370+q*70,e-50,370+q*45,e,370+q*14],7,'#adb5bd')}
 distributor(d+18,370,.3,Math.PI/2);
}
/* pohled zezadu na terče */
function oval(x,y,rx,ry,c){g.fillStyle=c;g.beginPath();g.ellipse(x,y,rx,ry,0,0,7);g.fill()}
function poly(c,...p){g.fillStyle=c;g.beginPath();g.moveTo(p[0],p[1]);for(let i=2;i<p.length;i+=2)g.lineTo(p[i],p[i+1]);g.fill()}
function backdrop(){
 const sky=g.createLinearGradient(0,0,0,320);sky.addColorStop(0,'#7cc4ff');sky.addColorStop(1,'#e3f3ff');rect(0,0,800,320,sky);
 for(let x=-20;x<860;x+=70)oval(x,322,62,34+(x*7%23+23)%23,'#3b7a3a');
 for(const [x,w] of[[300,52],[362,40],[412,58]]){rect(x,290,w,32,'#f4ead5');poly('#b8432f',x-5,291,x+w/2,265,x+w+5,291);rect(x+w/2-5,303,10,19,'#6f4e37')}
 rect(490,258,17,64,'#fdf6e3');poly('#7f2a1d',486,260,498.5,230,511,260);
 const gr=g.createLinearGradient(0,320,0,600);gr.addColorStop(0,'#74bd58');gr.addColorStop(1,'#3f8a35');rect(0,320,800,280,gr);
}
function targetsDraw(){targets.forEach((t,i)=>{const full=fill[i]>=1;
 oval(t.x,447,70,12,'#0003');rect(t.x-6,t.y,12,185,'#6c757d');poly('#495057',t.x-45,448,t.x,405,t.x+45,448,t.x+34,448,t.x,418,t.x-34,448);
 rect(t.x-3,t.y-100,6,50,'#6c757d');
 if(full){g.save();g.shadowColor='#ffea00';g.shadowBlur=30;circle(t.x,t.y-108,18,'#ffea00');g.restore()}else{circle(t.x,t.y-108,18,'#343a40');circle(t.x,t.y-108,13,'#adb5bd')}
 box(t.x-62,t.y-62,124,124,16,'#c1121f');box(t.x-52,t.y-52,104,104,9,'#fff');circle(t.x,t.y,40,'#c1121f');circle(t.x,t.y,30,'#fff');circle(t.x,t.y,19,'#14213d');
 const bx=t.x+(i?-94:76);box(bx,t.y-62,18,124,9,'#14213d99');if(fill[i]>0)box(bx,t.y+62-124*fill[i],18,124*fill[i],Math.min(9,62*fill[i]),'#219ebc')})}
/* hasič zezadu: černá zásahová bunda se žlutými reflexními pruhy */
function backMan(){
 hose([450,520,480,570,530,585,590,640],24,'#adb5bd');
 g.lineCap='round';
 g.strokeStyle='#181a1f';g.lineWidth=36;g.beginPath();g.moveTo(405,515);g.quadraticCurveTo(475,565,462,505);g.stroke();
 box(345,448,70,34,15,'#0d0e11');
 poly('#181a1f',262,600,274,520,305,482,352,466,408,466,455,482,486,520,498,600);g.closePath();
 g.save();g.clip(); /* poslední cesta = obrys bundy */
 for(const y of[510,566]){rect(250,y,260,18,'#ffe600');rect(250,y+6,260,6,'#d9dee3')}
 rect(311,450,10,150,'#ffe600');rect(439,450,10,150,'#ffe600');
 g.restore();
 label('SDH KONDRAC',380,551,12);
 circle(380,430,45,'#1d4ed8');box(376,387,8,22,4,'#60a5fa');g.save();g.beginPath();g.arc(380,430,45,0,7);g.clip();rect(335,455,90,8,'#ffe600');g.restore();label('SDH Kondrac',380,436,12);
}
function spraying(h){
 g.lineCap='round';const nx=520,ny=473;
 for(const [w,c] of[[18,'#bde0fe77'],[10,'#caf0f8dd'],[4,'#fff']]){g.strokeStyle=c;g.lineWidth=w;g.beginPath();g.moveTo(nx,ny);g.quadraticCurveTo((nx+h.x)/2,Math.min(ny,h.y)-70,h.x,h.y);g.stroke()}
 for(let j=0;j<28;j++){const a=Math.random()*7,d=Math.random()*42;circle(h.x+Math.cos(a)*d,h.y+Math.sin(a)*d,2+Math.random()*5,'#e3f6ff99')}
}
function nozzle(){
 g.lineCap='round';g.strokeStyle='#495057';g.lineWidth=19;g.beginPath();g.moveTo(450,500);g.lineTo(520,473);g.stroke();g.strokeStyle='#ced4da';g.lineWidth=11;g.stroke();
 circle(466,495,17,'#2b2d33');
}
function aimView(now){
 const h=hit(now);backdrop();targetsDraw();backMan();nozzle();
 if(state==='aim'){spraying(h);g.strokeStyle='#14213d';g.lineWidth=3;g.beginPath();g.arc(h.x,h.y,16,0,7);g.stroke();
  box(225,44,350,40,20,'#14213dcc');text('Miř a nastříkej oba terče',400,72,22)}
 else{text('HOTOVO!',400,100,56,'#ffea00');text(result.toFixed(2)+' s',400,155,44)}
}
/* panel se spojkou */
function arc(x,y,r,from,to,w,c){g.strokeStyle=c;g.lineWidth=w;g.lineCap='round';g.beginPath();g.arc(x,y,r,from,to);g.stroke()}
/* spojka na hadici: savice je černá žebrovaná, ostatní hadice bílé */
function coupling(x,y){
 g.save();g.beginPath();g.arc(x,y,r0,0,7);g.clip();g.translate(x,y);g.rotate(.7);
 const suction=k===0,half=suction?31:28;
 const h=g.createLinearGradient(-half,0,half,0);
 (suction?['#0b0b0b','#4a4a4a','#0b0b0b']:['#6c757d','#ced4da','#6c757d']).forEach((c,i)=>h.addColorStop(i/2,c));
 rect(-half,30,half*2,90,h);
 if(suction)for(let yy=62;yy<110;yy+=11)box(-half-3,yy,half*2+6,5,2,'#2b2b2b');
 box(-half-6,44,half*2+12,12,4,'#6c757d');
 const m=g.createLinearGradient(-55,-55,55,55);m.addColorStop(0,'#ffffff');m.addColorStop(.5,'#c3cad5');m.addColorStop(1,'#7d889b');
 for(const turn of[0,Math.PI]){g.save();g.rotate(turn+Math.PI/2);box(40,-14,30,28,8,m);g.restore()}
 circle(0,0,55,m);circle(0,0,44,'#8d99ae');circle(0,0,39,'#c3cad5');circle(0,0,31,'#101c33');
 g.restore();
}
const r0=100;
function wheel(now){
 const x=595,y=335,r=118,miss=now<block;
 g.save();g.shadowColor='#0008';g.shadowBlur=24;g.shadowOffsetY=8;box(415,110,360,400,26,'#101c33ee');g.restore();
 g.strokeStyle=miss?'#ff6b6b':'#ffb703';g.lineWidth=3;g.beginPath();g.roundRect(415,110,360,400,26);g.stroke();
 text(['Spoj savice!','Spoj hadici B!','Spoj rozdělovač!'][k],x,160,32);
 arc(x,y,r,0,Math.PI*2,30,'#46536b');arc(x,y,r,zone-ZW()/2+.12,zone+ZW()/2-.12,30,'#2dc653');
 coupling(x,y);
 g.fillStyle='#fff';g.font='700 24px system-ui';g.textAlign='center';g.fillText('B',x,y+8);
 const mx=x+r*Math.cos(ang),my=y+r*Math.sin(ang);
 g.save();g.shadowColor='#000a';g.shadowBlur=10;circle(mx,my,23,'#101c33');g.restore();circle(mx,my,17,miss?'#ff6b6b':'#fff');
 if(miss)text('Vedle!',x,494,24,'#ff6b6b');
 box(190,552,420,36,18,'#101c33dd');text('Mezerník / klepni v zeleném poli',400,577,19);
}
/* časová osa nahoře: savice na začátku, rozdělovač za půlkou, terče na konci */
function timeline(){
 const x=150,w=500,y=18,p=state==='aim'||state==='done'?1:Math.min(dist/(RUN*1.5),1);
 box(x-18,y-13,w+36,26,13,'#101c33aa');box(x,y-3,w,6,3,'#ffffff55');box(x,y-3,w*p,6,Math.min(3,w*p/2),'#fff');
 for(const q of[0,2/3,1])circle(x+w*q,y,8,'#fff');
 if(state!=='done')circle(x+w*p,y,6,'#ffb703');
}
const IN='#ff9b9b',OUT='#2dc653'; /* barvy koncovek: přívod světle červená, výstupy zelené */
/* rozdělovač: vstup dole, tři vývody nahoře */
function distributor(x,y,sc,turn=0){
 g.save();g.translate(x,y);g.rotate(turn);g.scale(sc,sc);g.lineCap='round';g.lineJoin='round';
 for(const [w,c] of[[50,'#7a0c12'],[40,'#d62828']]){g.strokeStyle=c;g.lineWidth=w;g.beginPath();g.moveTo(0,90);g.lineTo(0,0);g.lineTo(-90,-90);g.moveTo(0,0);g.lineTo(0,-120);g.moveTo(0,0);g.lineTo(90,-90);g.stroke()}
 for(const [cx,cy,c] of[[0,90,IN],[-90,-90,OUT],[0,-120,'#ced4da'],[90,-90,OUT]])circle(cx,cy,24,c),circle(cx,cy,12,'#6c757d');
 circle(0,0,18,'#343a40');circle(0,0,7,'#ced4da');g.restore();
}
/* přetahování hadic k rozdělovači (pohled shora) */
let plugs=[],held=null;
function newPlug(){held=null;plugs=[
 {from:[270,640],x:100,y:490,tx:270,ty:384,done:false},
 {from:[110,-30],x:80,y:330,tx:216,ty:276,done:false},
 {from:[430,-30],x:430,y:390,tx:324,ty:276,done:false}]}
const free=i=>!plugs[i].done&&(i===0||plugs[0].done);
function grab(p){const i=plugs.findIndex((h,i)=>free(i)&&Math.hypot(p.x-h.x,p.y-h.y)<60);if(i>=0){held=i;beep(500,.04)}}
function drag(p){if(held===null)return;const h=plugs[held];h.x=Math.max(20,Math.min(780,p.x));h.y=Math.max(50,Math.min(580,p.y));
 if(Math.hypot(h.x-h.tx,h.y-h.ty)<30)drop()}
function drop(){if(held===null)return;const h=plugs[held];held=null;
 if(Math.hypot(h.x-h.tx,h.y-h.ty)>60)return;
 Object.assign(h,{x:h.tx,y:h.ty,done:true});beep(880);
 if(plugs.every(q=>q.done)){split('Rozdělovač');k=3;state='run';speed=0;last=''}}
/* velký hasič shora: ramena, ruce v rukavicích a helma, zčásti mimo obraz */
function bigMan(){
 const limb=(w,c,...p)=>{g.strokeStyle=c;g.lineWidth=w;g.lineCap='round';g.lineJoin='round';g.beginPath();g.moveTo(p[0],p[1]);g.quadraticCurveTo(p[2],p[3],p[4],p[5]);g.stroke()};
 oval(760,455,200,235,'#0002');
 for(const [y,my,hy] of[[290,235,315],[610,665,585]]){
  limb(92,'#181a1f',730,y,625,my,550,hy);
  g.save();g.translate(578,hy+(y<400?-17:17));g.rotate(y<400?-.65:.65);box(-9,-47,18,94,6,'#ffe600');box(-3,-47,6,94,3,'#d9dee3');g.restore();
  circle(532,hy+(y<400?10:-10),37,'#3b3f46');circle(512,hy+(y<400?24:-24),15,'#3b3f46');
 }
 oval(750,450,112,212,'#181a1f');
 g.save();g.beginPath();g.ellipse(750,450,112,212,0,0,7);g.clip();
 for(const y of[292,590]){rect(620,y,260,22,'#ffe600');rect(620,y+8,260,6,'#d9dee3')}g.restore();
 const h=g.createRadialGradient(695,420,10,725,450,105);h.addColorStop(0,'#60a5fa');h.addColorStop(.5,'#1d4ed8');h.addColorStop(1,'#122f8a');
 circle(725,450,100,h);box(660,442,130,16,8,'#60a5fa');
 g.save();g.translate(765,450);g.rotate(-Math.PI/2);label('SDH Kondrac',0,0,19);g.restore();
}
function plugView(now){
 rect(0,0,800,600,'#5a9e3f');for(let x=0;x<800;x+=120)rect(x,0,60,600,'#ffffff0c');
 distributor(270,330,.6);
 /* hasič v životní velikosti vůči rozdělovači, částečně mimo obraz */
 bigMan();
 plugs.forEach((h,i)=>{
  if(i&&!plugs[0].done&&!h.done){g.globalAlpha=.55}
  const [fx,fy]=h.from,my=(fy+h.y)/2;
  /* hadice přichází ke spojce zdola (první) nebo shora (dvě další) */
  const cy=h.done?h.y+(i?-110:110):my;
  hose([fx,fy,fx,my,h.x,cy,h.x,h.y],23,'#6c757d');hose([fx,fy,fx,my,h.x,cy,h.x,h.y],16,'#adb5bd');
  circle(h.x,h.y,18,i?OUT:IN);circle(h.x,h.y,10,'#868e96');g.globalAlpha=1;
  if(free(i)){const pulse=Math.sin(now/180)*5;
   g.setLineDash([10,8]);g.strokeStyle='#ffea00';g.lineWidth=5;g.beginPath();g.arc(h.tx,h.ty,29+pulse,0,7);g.stroke();g.setLineDash([]);
   g.strokeStyle='#fff';g.lineWidth=3;g.beginPath();g.arc(h.x,h.y,27,0,7);g.stroke()}
 });
 box(210,44,380,40,20,'#101c33dd');text(plugs[0].done?'Přetáhni 2 hadice nahoru':'Přetáhni hadici k rozdělovači',400,72,22);
}
/* savice: 1. do stroje, 2. spojit s první, druhý konec podržet v kádi */
const INLET={x:560,y:265},JOINT={x:350,y:300},TUB={x:160,y:410,r:105};
let sx;
const SCOL=['#ff9b9b','#ffe600','#2dc653'];
function newSuction(){sx={step:0,held:false,hold:0,ends:[{x:430,y:130},{x:500,y:440},{x:660,y:520}]}}
const inTub=e=>Math.hypot(e.x-TUB.x,e.y-TUB.y)<TUB.r-20;
function sGrab(p){const e=sx.ends[sx.step];if(Math.hypot(p.x-e.x,p.y-e.y)<60){sx.held=true;beep(500,.04)}}
function sDrag(p){if(!sx.held)return;const e=sx.ends[sx.step];e.x=Math.max(25,Math.min(775,p.x));e.y=Math.max(100,Math.min(575,p.y));
 const t=[INLET,JOINT][sx.step];if(t&&Math.hypot(e.x-t.x,e.y-t.y)<30)sDrop()}
function sDrop(){if(!sx.held)return;sx.held=false;sx.hold=0;
 const e=sx.ends[sx.step],t=[INLET,JOINT][sx.step];
 if(t&&Math.hypot(e.x-t.x,e.y-t.y)<=60){e.x=t.x;e.y=t.y;sx.step++;beep(880)}}
function sHold(dt){
 if(sx.step!==2)return;
 sx.hold=sx.held&&inTub(sx.ends[2])?sx.hold+dt:0;
 if(sx.hold>=1){sx.held=false;beep(1200,.2);split('Savice');k=1;state='joinb';newB()}
}
function savice(a,b,bend){
 const m=(a.x+b.x)/2,pts=[a.x,a.y,m,a.y+bend,m,b.y+bend,b.x,b.y];
 hose(pts,40,'#111');g.setLineDash([4,12]);hose(pts,44,'#3a3a3a');g.setLineDash([]);hose(pts,26,'#1c1c1c');
}
function end(e,c){circle(e.x,e.y,28,c);circle(e.x,e.y,17,'#495057')}
function suctionView(now){
 rect(0,0,800,600,'#5a9e3f');for(let x=0;x<800;x+=120)rect(x,0,60,600,'#ffffff0c');
 /* káď */
 circle(TUB.x,TUB.y,TUB.r+16,'#343a40');circle(TUB.x,TUB.y,TUB.r,'#48a9d6');g.strokeStyle='#ffffff88';g.lineWidth=4;for(const q of[35,70]){g.beginPath();g.arc(TUB.x,TUB.y,q+Math.sin(now/300)*4,.4,2.2);g.stroke()}
 /* stroj */
 box(555,170,215,190,22,'#2f4858');box(580,200,170,130,20,'#d62828');circle(630,248,30,'#adb5bd');circle(630,248,12,'#343a40');box(680,225,50,60,9,'#6a040f');label('SDH Kondrac',665,315,17);
 const [a,c,d]=sx.ends,b=JOINT;
 savice(a,b,sx.step>0?60:20);savice(sx.step>1?b:c,d,40);
 /* barvy: do stroje světle červená, spoj savic žlutá, do kádě zelená */
 const [RED,YEL,GRN]=SCOL;
 end(INLET,RED);end(a,RED);end(b,YEL);if(sx.step<2)end(c,YEL);end(d,GRN);
 g.strokeStyle=GRN;g.lineWidth=9;g.beginPath();g.arc(TUB.x,TUB.y,TUB.r+8,0,7);g.stroke();
 const e=sx.ends[sx.step],t=[INLET,JOINT,TUB][sx.step];
 g.setLineDash([10,8]);g.strokeStyle=SCOL[sx.step];g.lineWidth=6;g.beginPath();g.arc(t.x,t.y,(sx.step===2?TUB.r-12:42)+Math.sin(now/180)*5,0,7);g.stroke();g.setLineDash([]);
 g.strokeStyle='#fff';g.lineWidth=3;g.beginPath();g.arc(e.x,e.y,37,0,7);g.stroke();
 if(sx.hold>0){arc(e.x,e.y,50,-Math.PI/2,-Math.PI/2+Math.PI*2*Math.min(sx.hold,1),10,GRN)}
 box(170,44,460,40,20,'#101c33dd');text(['Zapoj 1. savici do stroje','Spoj 2. savici s první','Dej konec do kádě a vteřinu drž'][sx.step],400,72,22);
}
/* terče na konci dráhy – vynoří se během druhého běhu */
function trackTargets(cam){
 const x=RUN*1.5+500-cam;if(x>880)return;
 for(const y of[250,470]){
  circle(x+8,y+10,48,'#0003');rect(x-5,y+30,10,34,'#6c757d');box(x-24,y+58,48,10,4,'#495057');
  box(x-40,y-40,80,80,11,'#c1121f');box(x-33,y-33,66,66,6,'#fff');circle(x,y,25,'#c1121f');circle(x,y,19,'#fff');circle(x,y,12,'#14213d');
  circle(x,y-52,10,'#343a40');circle(x,y-52,7,'#adb5bd');
 }
}
/* hadice B: dvě oddělené hadice, koncovky se přitáhnou k sobě */
let bEnds,bHeld=null;
function newB(){bHeld=null;bEnds=[{x:260,y:230,from:-30},{x:540,y:420,from:830}]}
function bGrab(p){const i=bEnds.findIndex(e=>Math.hypot(p.x-e.x,p.y-e.y)<60);if(i>=0){bHeld=i;beep(500,.04)}}
function bDrag(p){if(bHeld===null)return;const e=bEnds[bHeld],o=bEnds[1-bHeld];
 e.x=Math.max(60,Math.min(740,p.x));e.y=Math.max(100,Math.min(550,p.y));
 if(Math.hypot(e.x-o.x,e.y-o.y)<55){bHeld=null;beep(880);split('Hadice B');k=2;state='run';speed=0;last=''}}
function joinView(now){
 rect(0,0,800,600,'#5a9e3f');for(let x=0;x<800;x+=120)rect(x,0,60,600,'#ffffff0c');
 for(const e of bEnds){const fy=e.from<0?330:300,m=(e.from+e.x)/2,pts=[e.from,fy,m,fy,m,e.y,e.x,e.y];hose(pts,34,'#6c757d');hose(pts,25,'#adb5bd')}
 for(const e of bEnds){circle(e.x,e.y,30,'#ff9b9b');circle(e.x,e.y,17,'#868e96');
  g.setLineDash([10,8]);g.strokeStyle='#ff9b9b';g.lineWidth=5;g.beginPath();g.arc(e.x,e.y,44+Math.sin(now/180)*5,0,7);g.stroke();g.setLineDash([])}
 box(190,44,420,40,20,'#101c33dd');text('Přitáhni koncovky hadic B k sobě',400,72,22);
}
function draw(now){
 if(state==='joinb'){joinView(now);return}
 if(state==='suction'){suctionView(now);return}
 if(state==='plug'){plugView(now);return}
 if(state==='aim'||state==='done'){aimView(now);return}
 const atEnd=state==='aim'||state==='done'||(state==='couple'&&k===2);
 const cam=atEnd?RUN:state==='run'?dist:0;
 field(cam);base(cam);trackTargets(cam);
 if(state==='run'){man(300,370,dist/30);
  text('Běž! Střídej ← → nebo A D',400,165);text('← levá',150,578,26,last==='L'?'#999':'#fff');text('pravá →',650,578,26,last==='R'?'#999':'#fff');
 }else{
  man(atEnd?210:388,370,0);
  if(state==='couple'){wheel(now);
  }else{
   if(state==='idle'){text('Zvládneš útok sám za celé družstvo?',400,135,30)}
   if(state==='ready')text('Připravit… pozor…',400,200,44);
   if(state==='go')text('VPŘED!',400,220,80,'#ffea00');
   if(state==='false')text(msg,400,200,34,'#ffea00');
  }
 }
}
/* proud se lehce chvěje */
function hit(now){return{x:aim.x+Math.sin(now/170)*22+Math.sin(now/71)*8,y:aim.y+Math.cos(now/230)*18}}

function loop(now){
 const dt=Math.max(0,Math.min((now-prev)/1000,.05));prev=now;
 if(state==='ready'&&now>=goAt){state='go';t0=now;beep(880,.35)}
 if(state==='couple')ang+=dt*5;
 if(state==='suction')sHold(dt);
 if(state==='run'){dist+=speed*dt;speed*=Math.exp(-1*dt);if(dist>=goal()){if(k<3){split('Běh');state='plug';newPlug()}else{split('Běh k terčům');state='aim';spray=true;aim={x:400,y:360}}}}
 if(state==='aim'&&spray){const h=hit(now);targets.forEach((t,i)=>{if(Math.hypot(h.x-t.x,h.y-t.y)<60&&fill[i]<1){fill[i]=Math.min(1,fill[i]+dt/1.4);if(fill[i]===1)beep(1200,.2)}});
  if(fill[0]>=1&&fill[1]>=1)finish()}
 if(['go','suction','joinb','couple','plug','run','aim'].includes(state))$('time').textContent=Math.max(0,elapsed(now)).toFixed(2);
 draw(now);timeline();requestAnimationFrame(loop)
}
renderBoard();requestAnimationFrame(loop);
</script>
</body>
</html>
