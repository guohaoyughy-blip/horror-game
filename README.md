# horror-game
A horror game
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Ultimate Horror Game PWA</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<link rel="manifest" href="manifest.json">
<style>
body{margin:0;overflow:hidden;background:#0a0a0a;touch-action:none;}
#gameCanvas{display:block;background:#111;}
#ui{position:absolute;top:10px;left:10px;color:#fff;font-family:monospace;z-index:10;}
.bar{width:220px;height:20px;background:#333;border:1px solid #555;margin-bottom:5px;position:relative;border-radius:4px;overflow:hidden;}
.inner{height:100%;transition:0.2s;}
#healthInner{background:red;width:100%;}
#sanityInner{background:#55f;width:100%;}
#inventory{display:flex;margin-top:5px;}
.slot{width:45px;height:45px;border:1px solid #555;margin-right:5px;background:#222;display:flex;justify-content:center;align-items:center;color:#fff;font-weight:bold;border-radius:4px;transition:0.2s;}
#message{margin-top:5px;font-size:14px;color:#f55;animation:blink 1s infinite;}
@keyframes blink{0%,50%,100%{opacity:1}25%,75%{opacity:0.3}}
</style>
</head>
<body>
<div id="ui">
<div id="health" class="bar"><div id="healthInner" class="inner"></div></div>
<div id="sanity" class="bar"><div id="sanityInner" class="inner"></div></div>
<div id="inventory">
<div class="slot" id="slot0">-</div>
<div class="slot" id="slot1">-</div>
<div class="slot" id="slot2">-</div>
<div class="slot" id="slot3">-</div>
<div class="slot" id="slot4">-</div>
</div>
<div id="message">探索房间，寻找线索...</div>
</div>
<canvas id="gameCanvas" width="900" height="600"></canvas>

<script>
// Canvas
const canvas=document.getElementById("gameCanvas");
const ctx=canvas.getContext("2d");

// Input
const keys={}; let touchStart=null;
document.addEventListener('keydown',e=>keys[e.key]=true);
document.addEventListener('keyup',e=>keys[e.key]=false);
canvas.addEventListener('touchstart',e=>{e.preventDefault();touchStart=e.touches[0];});
canvas.addEventListener('touchmove',e=>{e.preventDefault();if(touchStart){const t=e.touches[0];player.x+=(t.clientX-touchStart.clientX)*0.1;player.y+=(t.clientY-touchStart.clientY)*0.1;touchStart=t;}});
canvas.addEventListener('touchend',e=>{touchStart=null;});

// Player
const player={x:100,y:100,size:15,speed:2,flashRadius:120};
let health=100,sanity=100;
const inventory=["-","-","-","-","-"];

// Floors & Rooms
let floors=[]; const floorCount=3;
for(let f=0;f<floorCount;f++){
  let rooms=[];
  for(let i=0;i<6;i++){
    rooms.push({x:Math.random()*700+50,y:Math.random()*400+50,w:Math.random()*150+100,h:Math.random()*100+80});
  }
  floors.push(rooms);
}
let currentFloor=0; let currentRoomIndex=0;

// Monsters
let monsters=[{x:200,y:100,size:20,speed:1.2,flash:false},{x:600,y:200,size:20,speed:0.9,flash:false},{x:400,y:450,size:20,speed:1.0,flash:false}];

// Ghost events
let ghosts=[];

// Items
let items=[{x:100,y:80,type:"Key",picked:false},{x:650,y:300,type:"Potion",picked:false},{x:350,y:250,type:"Candle",picked:false},{x:500,y:100,type:"Key",picked:false}];

// Audio
const bgMusic=new Audio("https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3"); bgMusic.loop=true; bgMusic.volume=0.2; bgMusic.play();
const monsterSound=new Audio("https://www.soundjay.com/horror/horror-ghost-1.mp3"); monsterSound.volume=0.4;
const pickupSound=new Audio("https://www.soundjay.com/button/beep-07.mp3"); pickupSound.volume=0.5;
const ghostSound=new Audio("https://www.soundjay.com/horror/horror-ghost-2.mp3"); ghostSound.volume=0.5;
const trapSound=new Audio("https://www.soundjay.com/horror/horror-ambient-1.mp3"); trapSound.volume=0.3;

// Draw functions
function drawRoom(r){ctx.fillStyle="#222";ctx.fillRect(r.x,r.y,r.w,r.h);ctx.strokeStyle="#555";ctx.strokeRect(r.x,r.y,r.w,r.h);}
function drawPlayer(){const grad=ctx.createRadialGradient(player.x,player.y,0,player.x,player.y,player.flashRadius);grad.addColorStop(0,'rgba(255,255,255,0.4)');grad.addColorStop(1,'rgba(0,0,0,1)');ctx.fillStyle=grad;ctx.fillRect(0,0,canvas.width,canvas.height);ctx.fillStyle='white';ctx.beginPath();ctx.arc(player.x,player.y,player.size,0,Math.PI*2);ctx.fill();}
function drawMonsters(){monsters.forEach(m=>{ctx.save();ctx.globalAlpha=m.flash?0.4:1.0;ctx.fillStyle='purple';ctx.beginPath();ctx.arc(m.x,m.y,m.size,0,Math.PI*2);ctx.fill();ctx.restore();});}
function drawGhosts(){ghosts.forEach(g=>{if(g.visible){ctx.save();ctx.globalAlpha=0.3+0.7*Math.sin(g.flashTimer);ctx.fillStyle='white';ctx.beginPath();ctx.arc(g.x,g.y,20,0,Math.PI*2);ctx.fill();ctx.restore();g.flashTimer+=0.2;}});}
function drawItems(){items.forEach(it=>{if(!it.picked){ctx.fillStyle=(it.type==="Key")?"yellow":(it.type==="Potion")?"red":"orange";ctx.beginPath();ctx.arc(it.x,it.y,10,0,Math.PI*2);ctx.fill();}});}
function movePlayer(){if(keys['ArrowUp'])player.y-=player.speed;if(keys['ArrowDown'])player.y+=player.speed;if(keys['ArrowLeft'])player.x-=player.speed;if(keys['ArrowRight'])player.x+=player.speed; const r=floors[currentFloor][currentRoo{
  "name": "Ultimate Horror Game",
  "short_name": "HorrorGame",
  "start_url": "./index.html",
  "display": "standalone",
  "background_color": "#0a0a0a",
  "theme_color": "#0a0a0a",
  "icons":[
    {"src":"icon-192.png","sizes":"192x192","type":"image/png"},
    {"src":"icon-512.png","sizes":"512x512","type":"image/png"}
  ]
  }const cacheName='horror-game-cache-final';
const filesToCache=['./index.html','./manifest.json','./service-worker.js'];
self.addEventListener('install',e=>{e.waitUntil(caches.open(cacheName).then(cache=>cache.addAll(filesToCache)));});
self.addEventListener('fetch',e=>{e.respondWith(caches.match(e.request).then(r=>r||fetch(e.request)));});icon-192.png 和 icon-512.png
