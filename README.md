<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Snake PRO MAX – FUTURE EDITION</title>
<meta name="viewport" content="width=device-width,initial-scale=1">

<style>
/* ================= GLOBAL ================= */
body{
margin:0;
font-family:Orbitron,Arial;
color:#0ff;
overflow:hidden;
background:radial-gradient(circle at 30% 30%,#003333,#000 60%),radial-gradient(circle at 70% 70%,#001111,#000 60%);
animation:bgMove 12s infinite alternate linear;
}
@keyframes bgMove{0%{background-position:0 0,0 0}100%{background-position:200px 200px,-200px -200px}}

/* ================= PANELS ================= */
.panel{backdrop-filter:blur(10px);background:rgba(0,0,0,0.6);border:2px solid #00ffff55;border-radius:14px;box-shadow:0 0 15px #00ffff88;padding:10px;}

/* ================= SCREENS ================= */
.screen{position:fixed;inset:0;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:15px;background:#000d;z-index:10;}
.hidden{display:none}
button,input,select{padding:10px 18px;border-radius:12px;border:2px solid #0ff;background:#000;color:#0ff;font-weight:bold;cursor:pointer;}
canvas{display:block;margin:auto;border-radius:16px;box-shadow:0 0 40px #00ffffaa;background:#000;}

/* ================= PROFILE ================= */
#profile{position:absolute;top:12px;left:12px;width:180px;}
#avatar{width:40px;height:40px;border-radius:50%;background:linear-gradient(45deg,#00ffff,#0066ff);box-shadow:0 0 10px #0ff;display:inline-block;margin-right:8px;}

/* ================= EVENT ================= */
#eventBanner{position:absolute;top:0;left:0;right:0;text-align:center;padding:6px;font-weight:bold;background:linear-gradient(90deg,#ff00ff,#00ffff);color:#000;}

/* ================= JOYSTICK ================= */
#joy{position:absolute;bottom:25px;left:50%;transform:translateX(-50%);width:170px;height:170px;border-radius:50%;border:2px solid #0ff;box-shadow:0 0 20px #0ff inset;}
#stick{position:absolute;width:70px;height:70px;border-radius:50%;background:#0ff;left:50px;top:50px;box-shadow:0 0 20px #0ff;}

/* ================= DAILY ================= */
#daily{position:fixed;inset:0;display:none;justify-content:center;align-items:center;flex-direction:column;font-size:26px;font-weight:bold;background:linear-gradient(45deg,#ff00ff,#00ffff,#ffff00);color:#000;z-index:20;}

/* ================= MISSION ================= */
#mission{position:fixed;bottom:10px;left:50%;transform:translateX(-50%);padding:8px 14px;background:rgba(0,0,0,0.7);border:2px solid #0ff;border-radius:12px;z-index:20;color:#0ff;font-weight:bold;}

/* ================= SHOP ================= */
#shop{position:fixed;top:60px;right:12px;padding:10px;background:rgba(0,0,0,0.8);border:2px solid #0ff;border-radius:12px;display:flex;flex-direction:column;gap:10px;}
.shop-item{display:flex;justify-content:space-between;align-items:center;gap:8px;}
</style>
</head>

<body>

<!-- SIGN IN -->
<div id="login" class="screen">
<h2>⚡ Snake PRO MAX</h2>
<input id="nameInput" placeholder="Enter name">
<button onclick="goInstructions()">Continue</button>
</div>

<!-- INSTRUCTIONS -->
<div id="instructions" class="screen hidden">
<h2>How To Play</h2>
<p>Eat apples • avoid walls • use shields & powers</p>
<button onclick="goSelect()">Next</button>
</div>

<!-- SELECTION -->
<div id="select" class="screen hidden">
<h2>Select Mode</h2>
<select id="modeSel">
<option>Classic</option>
<option>Endless</option>
<option>Hardcore</option>
</select>
<select id="skinSel">
<option value="#0ff">Neon</option>
<option value="#0f0">Green</option>
<option value="gold">Gold</option>
<option value="purple">Galaxy</option>
</select>
<button onclick="startGame()">Start Game</button>
</div>

<!-- DAILY -->
<div id="daily">
🎁 Daily Reward<br>
<button onclick="claimDaily()">CLAIM +50</button>
</div>

<div id="eventBanner">🔥 DOUBLE COINS EVENT ACTIVE</div>

<canvas id="game" width="400" height="400"></canvas>

<!-- PROFILE -->
<div id="profile" class="panel">
<div style="display:flex;align-items:center;">
<div id="avatar"></div>
<div>
<div id="nameEl">Player</div>
<div>Coins: <span id="coinsEl">0</span></div>
<div>Shield: <span id="shieldEl">0</span></div>
<div>Score: <span id="scoreEl">0</span></div>
</div>
</div>
</div>

<!-- MISSION -->
<div id="mission">Mission: Eat 10 apples</div>

<!-- SHOP -->
<div id="shop">
<div class="shop-item">Skin Neon <button onclick="buy('Neon',30)">30 Coins</button></div>
<div class="shop-item">Shield +1 <button onclick="buy('Shield',50)">50 Coins</button></div>
</div>

<div id="joy"><div id="stick"></div></div>

<script>
const ctx=game.getContext("2d");
const grid=20,tiles=20;

let snake,dir,apple,score,coins=0,shield=1,loop,playerName="Player";
let missionCount=0, missionTarget=10;

// ===== AUDIO =====
const sounds={apple:new Audio(),gameover:new Audio(),click:new Audio(),mission:new Audio()};
sounds.apple.src='https://assets.mixkit.co/sfx/preview/mixkit-arcade-game-jump-coin-216.wav';
sounds.gameover.src='https://assets.mixkit.co/sfx/preview/mixkit-video-game-failure-2059.wav';
sounds.click.src='https://assets.mixkit.co/sfx/preview/mixkit-select-click-1109.wav';
sounds.mission.src='https://assets.mixkit.co/sfx/preview/mixkit-achievement-bell-600.wav';

/* ===== FLOW ===== */
function goInstructions(){playerName=nameInput.value||"Player";nameEl.textContent=playerName;login.classList.add("hidden");instructions.classList.remove("hidden");}
function goSelect(){instructions.classList.add("hidden");select.classList.remove("hidden");}
function startGame(){sounds.click.play();select.classList.add("hidden");daily.style.display="flex";setTimeout(()=>daily.style.display="none",1500);reset();loop=setInterval(step,110);}

/* ===== GAME ===== */
function reset(){snake=[{x:10,y:10}];dir={x:1,y:0};apple=spawn();score=0;missionCount=0;missionTarget=10;updateMission();}
function spawn(){return{x:r(),y:r()}}function r(){return Math.floor(Math.random()*tiles)}
function step(){
let h={x:snake[0].x+dir.x,y:snake[0].y+dir.y};
if(h.x<0||h.y<0||h.x>=tiles||h.y>=tiles){
if(shield>0){shield--;return}
sounds.gameover.play();reset();return;
}
snake.unshift(h);
if(h.x===apple.x&&h.y===apple.y){score++;coins+=2;missionCount++;sounds.apple.play();apple=spawn();updateMission();}else snake.pop();
draw();hud();}

/* ===== DRAW ===== */
function draw(){ctx.fillStyle="#000";ctx.fillRect(0,0,400,400);
ctx.shadowBlur=25;ctx.shadowColor=skinSel.value;ctx.fillStyle=skinSel.value;snake.forEach(s=>ctx.fillRect(s.x*grid,s.y*grid,grid,grid));
ctx.shadowBlur=10;ctx.fillStyle="red";ctx.fillRect(apple.x*grid,apple.y*grid,grid,grid);}

/* ===== HUD ===== */
function hud(){coinsEl.textContent=coins;shieldEl.textContent=shield;scoreEl.textContent=score;}

/* ===== DAILY ===== */
function claimDaily(){coins+=50;daily.style.display="none";sounds.click.play();}

/* ===== MISSION ===== */
function updateMission(){mission.textContent=`Mission: Eat ${missionTarget} apples (${missionCount}/${missionTarget})`; if(missionCount>=missionTarget){mission.textContent="Mission Complete!";coins+=20;sounds.mission.play();missionCount=0;}} 

/* ===== SHOP ===== */
function buy(item,cost){if(coins>=cost){coins-=cost;sounds.click.play();if(item==='Shield'){shield++;}else if(item==='Neon'){skinSel.value='#0ff';}}hud();}

/* ===== KEYBOARD ===== */
document.addEventListener("keydown",e=>{if(e.key==="ArrowUp")dir={x:0,y:-1};if(e.key==="ArrowDown")dir={x:0,y:1};if(e.key==="ArrowLeft")dir={x:-1,y:0};if(e.key==="ArrowRight")dir={x:1,y:0};});

/* ===== JOYSTICK ===== */
let dragging=false;joy.onpointerdown=()=>dragging=true;joy.onpointerup=()=>{dragging=false;stick.style.left="50px";stick.style.top="50px"};
joy.onpointermove=e=>{if(!dragging)return;let r=joy.getBoundingClientRect();let dx=e.clientX-(r.left+85);let dy=e.clientY-(r.top+85);stick.style.left=(dx+50)+"px";stick.style.top=(dy+50)+"px";if(Math.abs(dx)>Math.abs(dy))dir={x:dx>0?1:-1,y:0};else dir={x:0,y:dy>0?1:-1};};
</script>
</body>
</html>
