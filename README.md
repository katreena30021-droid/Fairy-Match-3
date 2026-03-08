<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Fairy Grove Match - Ultimate</title>
<style>
body {
  margin:0; font-family:-apple-system,Arial; text-align:center;
  background:linear-gradient(to bottom,#ffe6f0,#fff9f0);
  overflow:hidden;
}
h2 {margin:10px; color:#fff; text-shadow:0 0 12px #ff99cc;}
#stats {display:flex; justify-content:space-around; font-size:16px; margin:5px; color:#fff; text-shadow:0 0 6px #000;}
#game {
  display:grid; grid-template-columns:repeat(8,80px); grid-template-rows:repeat(8,80px);
  gap:6px; justify-content:center; margin-top:15px;
  background: rgba(255,255,255,0.1); padding:10px; border-radius:15px; backdrop-filter: blur(6px);
  position:relative;
}
.tile {
  width:80px; height:80px; border-radius:15px;
  background: rgba(255,255,255,0.5); display:flex; align-items:center; justify-content:center;
  box-shadow:0 0 12px rgba(0,0,0,0.3); touch-action:none; transition: transform 0.3s, box-shadow 0.3s;
}
.tile svg {width:60px; height:60px; filter: drop-shadow(0 0 4px #fff);}
.tile.selected {outline:4px solid #ff99cc; transform: scale(1.1);}
#message {height:28px; color:#ffccff; margin-top:5px; font-weight:bold; text-shadow:0 0 4px #000; position:relative;}
.firefly {
  position:absolute; width:4px; height:4px; background:rgba(255,255,255,0.8); border-radius:50%;
  animation: floatFirefly 5s linear infinite; pointer-events:none;
}
@keyframes floatFirefly {
  0% {transform: translate(0,0);}
  50% {transform: translate(20px,-20px);}
  100% {transform: translate(0,0);}
}
.particle {
  position:absolute; width:5px; height:5px; background:rgba(255,255,255,0.9); border-radius:50%;
  pointer-events:none; animation: floatParticle 1s ease-out forwards;
}
@keyframes floatParticle {0% {opacity:1; transform: translate(0,0);} 100% {opacity:0; transform: translateY(-30px) translateX(10px);}}
</style>
</head>
<body>
<h2>🧚 Fairy Grove Match</h2>
<div id="stats">
  <div>Score: <span id="score">0</span></div>
  <div>Coins: <span id="coins">0</span></div>
  <div>Level: <span id="level">1</span></div>
</div>
<div id="message"></div>
<div id="game"></div>

<script>
// Core setup
const width=8;
let board=[], score=0, coins=0, level=1, levelGoal=10;
const game=document.getElementById("game");
const scoreEl=document.getElementById("score");
const coinsEl=document.getElementById("coins");
const levelEl=document.getElementById("level");
const messageEl=document.getElementById("message");

// Fireflies
for(let i=0;i<20;i++){
  const f=document.createElement("div"); f.className="firefly";
  f.style.left=Math.random()*window.innerWidth+"px";
  f.style.top=Math.random()*window.innerHeight+"px";
  f.style.animationDuration=(3+Math.random()*3)+"s";
  game.appendChild(f);
}

// High-quality layered SVG tiles
const svgs={
wing:`<svg viewBox="0 0 64 64"><defs><radialGradient id="grad1" cx="50%" cy="50%" r="50%"><stop offset="0%" stop-color="#ffc0ff"/><stop offset="100%" stop-color="#ff66cc"/></radialGradient></defs><path d="M32 2c10 0 18 8 18 18s-18 18-18 18S14 32 14 14 22 2 32 2z" fill="url(#grad1)"/><circle cx="32" cy="14" r="3" fill="#fff"/></svg>`,
mushroom:`<svg viewBox="0 0 64 64"><defs><radialGradient id="grad2" cx="50%" cy="50%" r="50%"><stop offset="0%" stop-color="#ffcccc"/><stop offset="100%" stop-color="#ff6666"/></radialGradient></defs><ellipse cx="32" cy="28" rx="18" ry="10" fill="url(#grad2)"/><rect x="28" y="28" width="8" height="20" fill="#fff"/></svg>`,
flower:`<svg viewBox="0 0 64 64"><defs><radialGradient id="grad3" cx="50%" cy="50%" r="50%"><stop offset="0%" stop-color="#ffe6ff"/><stop offset="100%" stop-color="#ff99ff"/></radialGradient></defs><circle cx="32" cy="32" r="8" fill="url(#grad3)"/><path d="M32 0 L32 16 M32 48 L32 64 M0 32 L16 32 M48 32 L64 32 M12 12 L24 24 M40 40 L52 52 M12 52 L24 40 M40 24 L52 12" stroke="#ff99cc" stroke-width="2"/></svg>`,
wand:`<svg viewBox="0 0 64 64"><defs><radialGradient id="grad4" cx="50%" cy="50%" r="50%"><stop offset="0%" stop-color="#ffff99"/><stop offset="100%" stop-color="#ffcc66"/></radialGradient></defs><rect x="30" y="10" width="4" height="30" fill="#ffcc66"/><circle cx="32" cy="8" r="6" fill="url(#grad4)"/></svg>`
};
const icons=["wing","mushroom","flower","wand"];

let startX,startY,movingTile=null;

function randIcon(){return icons[Math.floor(Math.random()*icons.length)];}
function createTile(icon){
  const div=document.createElement("div");
  div.className="tile"; div.dataset.icon=icon;
  div.innerHTML=svgs[icon]; div.dataset.index=board.length;
  div.addEventListener("touchstart",touchStart);
  div.addEventListener("touchend",touchEnd);
  return div;
}
function createBoard(){
  for(let i=0;i<width*width;i++){
    const icon=randIcon();
    const tile=createTile(icon);
    board.push(tile); game.appendChild(tile);
  }
  updateStats();
}

// Swipe
function touchStart(e){startX=e.changedTouches[0].clientX; startY=e.changedTouches[0].clientY; movingTile=this;}
function touchEnd(e){
  if(!movingTile) return;
  let dx=e.changedTouches[0].clientX-startX;
  let dy=e.changedTouches[0].clientY-startY;
  let dir=null;
  if(Math.abs(dx)>Math.abs(dy)){ if(dx>10) dir="right"; else if(dx<-10) dir="left"; }
  else{ if(dy>10) dir="down"; else if(dy<-10) dir="up"; }
  if(dir) trySwap(movingTile,dir); movingTile=null;
}
function trySwap(tile,dir){
  let i=parseInt(tile.dataset.index), target;
  if(dir==="left"&&i%width>0) target=i-1;
  else if(dir==="right"&&i%width<width-1) target=i+1;
  else if(dir==="up"&&i>=width) target=i-width;
  else if(dir==="down"&&i<width*(width-1)) target=i+width;
  else return;
  swapTiles(i,target);
  if(checkMatches()) resolveBoard(); else swapTiles(i,target);
}
function swapTiles(a,b){
  const tIcon=board[a].dataset.icon;
  board[a].dataset.icon=board[b].dataset.icon;
  board[b].dataset.icon=tIcon;
  board[a].innerHTML=svgs[board[a].dataset.icon];
  board[b].innerHTML=svgs[board[b].dataset.icon];
}

// Match detection & resolve
function checkMatches(){
  let found=false;
  for(let i=0;i<width*width;i++){
    const v=board[i].dataset.icon;if(!v) continue;
    if(i%width<width-2 && v===board[i+1].dataset.icon && v===board[i+2].dataset.icon) found=true;
    if(i<width*(width-2) && v===board[i+width].dataset.icon && v===board[i+2*width].dataset.icon) found=true;
  }
  return found;
}

function resolveBoard(){
  let removed=false;
  for(let i=0;i<width*width;i++){
    const v=board[i].dataset.icon;if(!v) continue;
    if(i%width<width-2 && v===board[i+1].dataset.icon && v===board[i+2].dataset.icon){
      board[i].dataset.icon=""; board[i+1].dataset.icon=""; board[i+2].dataset.icon="";
      board[i].innerHTML=""; board[i+1].innerHTML=""; board[i+2].innerHTML="";
      score+=30; coins+=5; removed=true;
      spawnParticle(board[i]); spawnParticle(board[i+1]); spawnParticle(board[i+2]);
    }
    if(i<width*(width-2) && v===board[i+width].dataset.icon && v===board[i+2*width].dataset.icon){
      board[i].dataset.icon=""; board[i+width].dataset.icon=""; board[i+2*width].dataset.icon="";
      board[i].innerHTML=""; board[i+width].innerHTML=""; board[i+2*width].innerHTML="";
      score+=30; coins+=5; removed=true;
      spawnParticle(board[i]); spawnParticle(board[i+width]); spawnParticle(board[i+2*width]);
    }
  }
  dropTiles(); updateStats(); rewardCheck();
  if(score/100>=level*levelGoal){level++; messageEl.textContent="🎉 Level "+level+"!"; setTimeout(()=>messageEl.textContent="",2000);}
  if(removed) setTimeout(resolveBoard,200);
}

function dropTiles(){
  for(let i=width*(width-1)-1;i>=0;i--){
    if(board[i+width].dataset.icon===""){
      board[i+width].dataset.icon=board[i].dataset.icon; board[i].dataset.icon="";
      board[i+width].innerHTML=svgs[board[i+width].dataset.icon] || "";
      board[i].innerHTML="";
    }
  }
  for(let i=0;i<width;i++){if(board[i].dataset.icon===""){board[i].dataset.icon=randIcon(); board[i].innerHTML=svgs[board[i].dataset.icon];}}
}

function updateStats(){scoreEl.textContent=score; coinsEl.textContent=coins; levelEl.textContent=level;}
function rewardCheck(){if(score>0 && score%500<30){coins+=50; messageEl.textContent="🎁 Fairy Reward +50 Coins"; setTimeout(()=>messageEl.textContent="",2000);}}
createBoard();

// Particle spawn
function spawnParticle(tile){
  const p=document.createElement("div"); p.className="particle";
  const rect=tile.getBoundingClientRect();
  p.style.left=(rect.left+rect.width/2)+"px"; p.style.top=(rect.top+rect.height/2)+"px";
  document.body.appendChild(p); setTimeout(()=>p.remove(),1000);
}
</script>
</body>
</html>
