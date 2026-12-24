<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Homem-Aranha: Incursão Terra-1127</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;user-select:none}
html,body{width:100%;height:100%;overflow:hidden;background:#050817;color:#fff;font-family:Arial,sans-serif;touch-action:none}
#game{position:relative;width:100%;height:100%;overflow:hidden}canvas{width:100%;height:100%;display:block}
#hud{position:absolute;top:0;left:0;width:100%;padding:10px;display:flex;justify-content:space-between;gap:5px;z-index:5;background:linear-gradient(#030614ed,transparent)}
.group{display:flex;gap:6px;flex-wrap:wrap}.info,.topbtn{background:#111c38ee;border:1px solid #ffffff45;border-radius:10px;padding:9px;color:white;font-size:11px;font-weight:bold}
.info span{color:#60d9ff}.topbtn{font-size:14px;min-width:42px}
#boss-ui{display:none;position:absolute;top:82px;left:50%;transform:translateX(-50%);width:min(380px,76%);text-align:center;z-index:5}
#boss-name{font-weight:bold;font-size:12px;margin-bottom:5px;text-shadow:0 2px 5px #000}
.bar{height:14px;background:#350d20;border:1px solid white;border-radius:20px;overflow:hidden}#boss-health{height:100%;width:100%;background:linear-gradient(90deg,#dc2626,#facc15)}
#message{position:absolute;top:22%;left:5%;width:90%;text-align:center;font-size:19px;font-weight:900;color:#fde047;text-shadow:0 3px 8px #000;z-index:4;pointer-events:none}
#controls{position:absolute;bottom:12px;left:12px;right:12px;display:flex;justify-content:space-between;align-items:flex-end;z-index:6;pointer-events:none}
.dpad{display:grid;grid-template-columns:60px 60px 60px;grid-template-rows:60px 60px 60px;gap:4px;pointer-events:auto}
.ctrl{background:#172b4cee;border:1px solid #ffffff77;color:white;border-radius:15px;font-size:23px;font-weight:bold;touch-action:none}
.ctrl:active,.ctrl.active{background:#dc2626}
.actions{display:flex;flex-direction:column;align-items:flex-end;gap:9px;pointer-events:auto}.actionrow{display:flex;gap:9px}
.power{width:68px;height:68px;border-radius:50%;border:2px solid #ffffff90;background:#702bb9;color:white;font-size:10px;font-weight:bold;touch-action:none}
#shield{background:#087ca9}#shoot{width:88px;height:88px;background:#bd202b;font-size:13px}
.screen{position:absolute;inset:0;background:#040817f5;z-index:10;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:16px;overflow-y:auto}
.hidden{display:none!important}.tag{font-size:11px;letter-spacing:3px;color:#f87171;font-weight:bold;margin-bottom:10px}
h1{font-size:clamp(28px,7vw,49px);line-height:1.05;font-weight:1000;text-shadow:0 0 25px #dc2626;margin-bottom:10px}
.subtitle{max-width:550px;color:#bdc9dc;font-size:13px;line-height:1.5;margin:8px 0 15px}
.primary{background:linear-gradient(135deg,#ef4444,#991b1b);border:0;color:white;padding:15px 30px;border-radius:12px;font-size:16px;font-weight:900;margin:5px}
.secondary{background:#18294a;border:1px solid #ffffff50;color:white;padding:12px 18px;border-radius:10px;font-weight:bold;margin:4px}
.suits{width:100%;max-width:680px;display:grid;grid-template-columns:repeat(auto-fit,minmax(115px,1fr));gap:7px;margin:10px 0}
.suit{background:#14213e;border:2px solid #ffffff25;border-radius:12px;padding:10px 5px;cursor:pointer}.suit.selected{border-color:#ef4444;background:#51202b}.suit.locked{opacity:.45}
.suit-icon{height:42px;width:42px;border-radius:50%;border:3px solid white;margin:0 auto 7px;display:grid;place-items:center;font-weight:900}
.suit strong{font-size:11px;display:block}.suit small{display:block;font-size:10px;color:#a5b4fc;margin-top:5px}
.modes{display:grid;grid-template-columns:repeat(2,minmax(115px,1fr));gap:8px;width:min(390px,100%);margin:10px 0 15px}
.mode{border:2px solid #ffffff30;border-radius:11px;background:#14213e;color:white;padding:12px 5px;font-weight:bold}.mode.selected{border-color:#facc15;background:#44351a}.mode small{display:block;font-size:10px;color:#cbd5e1;margin-top:5px}
#pause-screen{background:#030817ed}
.credit{font-size:11px;letter-spacing:1.3px;color:#aab8d0;margin-top:16px;line-height:1.7}
.credit b{color:#fff}.credit a{color:#60d9ff;text-decoration:none}
#touch-hint{font-size:10px;color:#94a3b8;margin-top:8px}
#story-screen,#suit-screen{background:radial-gradient(ellipse at 50% 15%,#182b55 0%,#040817 68%)}
.story-card{width:min(620px,100%);text-align:left;background:#101c36;border:1px solid #ffffff30;border-radius:16px;padding:18px;line-height:1.65;color:#dbeafe;font-size:14px;box-shadow:0 15px 50px #0008}
.story-card p+p{margin-top:12px}.story-card strong{color:#fca5a5}
.suit-layout{display:grid;grid-template-columns:150px 1fr;gap:12px;width:min(680px,100%);align-items:center}
.suit-preview{height:180px;border-radius:16px;background:radial-gradient(circle,#263d70,#0a1023 70%);display:grid;place-items:center;border:1px solid #ffffff30}
.preview-spider{width:76px;height:125px;position:relative;filter:drop-shadow(0 0 13px #60a5fa88)}
.preview-head{position:absolute;top:0;left:16px;width:44px;height:44px;border-radius:48% 48% 43% 43%;background:var(--suit-main,#dc2626);border:3px solid var(--suit-dark,#172554)}
.preview-head:before,.preview-head:after{content:"";position:absolute;top:17px;width:13px;height:7px;background:white;border:2px solid var(--suit-dark);transform:skew(-22deg);border-radius:50%}
.preview-head:before{left:4px}.preview-head:after{right:4px}
.preview-body{position:absolute;top:41px;left:8px;width:60px;height:57px;border-radius:17px 17px 10px 10px;background:var(--suit-main,#dc2626);border:3px solid var(--suit-dark,#172554)}
.preview-body:after{content:"✦";position:absolute;left:20px;top:13px;color:var(--suit-accent,#fff);font-size:18px}
.preview-leg{position:absolute;top:90px;width:18px;height:34px;background:var(--suit-dark,#172554);border-radius:8px}
.preview-leg.left{left:13px;transform:rotate(9deg)}.preview-leg.right{right:13px;transform:rotate(-9deg)}
.suit-details{text-align:left;color:#cbd5e1;font-size:12px;line-height:1.5}.suit-details strong{color:white;font-size:16px}
@media(max-width:520px){.suit-layout{grid-template-columns:105px 1fr}.suit-preview{height:150px}.suits{grid-template-columns:repeat(2,minmax(0,1fr));max-height:180px;overflow-y:auto}.story-card{font-size:13px;padding:14px}}
@media(max-height:560px){.dpad{grid-template-columns:46px 46px 46px;grid-template-rows:46px 46px 46px}.power{width:54px;height:54px}#shoot{width:68px;height:68px}#controls{bottom:3px}.suits{margin:4px}.screen{padding:8px}}
@media(max-width:420px){.dpad{grid-template-columns:50px 50px 50px;grid-template-rows:50px 50px 50px}.power{width:58px;height:58px}#shoot{width:74px;height:74px}}
</style>
</head>
<body>
<div id="game">
<canvas id="canvas"></canvas>
<div id="hud"><div class="group"><div class="info">VIDA <span id="hp">100</span></div><div class="info">PTS <span id="score">0</span></div><div class="info">FASE <span id="level">1/10</span></div></div><div class="group"><button class="topbtn" id="music">♫ ON</button><button class="topbtn" id="pause">Ⅱ</button></div></div>
<div id="boss-ui"><div id="boss-name"></div><div class="bar"><div id="boss-health"></div></div></div><div id="message"></div>
<div id="controls">
<div class="dpad"><div></div><button class="ctrl" data-key="up">▲</button><div></div><button class="ctrl" data-key="left">◀</button><div></div><button class="ctrl" data-key="right">▶</button><div></div><button class="ctrl" data-key="down">▼</button><div></div></div>
<div class="actions"><div class="actionrow"><button class="power" id="sense">SENTIDO<br>ARANHA</button><button class="power" id="shield">ESCUDO<br>DE TEIA</button></div><button class="power" id="shoot">DISPARAR<br>TEIA</button></div>
</div>
<div class="screen" id="start">
<div class="tag">MARVEL MULTIVERSE • TERRA-1127</div><h1>HOMEM-ARANHA<br>INCURSÃO</h1>
<p class="subtitle">Uma incursão ameaça conectar realidades diferentes. Atravesse dez mundos, enfrente seus guardiões e impeça que o Doutor Destino controle o multiverso.<br><b>História original de fã — não oficial e sem revelar a trama do filme.</b></p>
<h3>UMA AVENTURA ORIGINAL NO MULTIVERSO</h3>
<p class="subtitle">Dez dimensões. Dez adversários. Uma única chance de impedir a incursão.</p>
<button class="primary" id="startbtn">INICIAR MODO HISTÓRIA</button><div id="touch-hint">PC: WASD/setas • Espaço: teia • Q: sentido aranha • E: escudo</div>
<div class="credit">FEITO POR FÃ<br><b>JOÃO ARTHUR</b><br>Instagram: <b>@j.kubitschek_07</b></div>
</div>
<div class="screen hidden" id="story-screen">
<div class="tag" id="story-kicker">PRÓLOGO • TERRA-1127</div><h1 id="story-title">A INCURSÃO</h1>
<div class="story-card" id="story-text"></div>
<button class="primary" id="story-next">CONTINUAR</button>
</div>
<div class="screen hidden" id="suit-screen">
<div class="tag">PREPARAÇÃO DO HERÓI</div><h1>ESCOLHA SEU TRAJE</h1>
<div class="suit-layout"><div class="suit-preview" id="suit-preview"><div class="preview-spider"><div class="preview-head"></div><div class="preview-body"></div><div class="preview-leg left"></div><div class="preview-leg right"></div></div></div><div class="suit-details"><strong id="suit-name">Terra-1127</strong><p id="suit-desc">Traje equilibrado para enfrentar qualquer ameaça.</p><p id="suit-stats"></p></div></div>
<div class="suits" id="suits"></div><h3>DIFICULDADE</h3>
<div class="modes" id="modes"><button class="mode selected" data-mode="0">FÁCIL<small>Inimigos mais lentos</small></button><button class="mode" data-mode="1">NORMAL<small>Desafio equilibrado</small></button><button class="mode" data-mode="2">DIFÍCIL<small>Chefões resistentes</small></button><button class="mode" data-mode="3">EXTREMO<small>Desafio máximo</small></button></div>
<button class="primary" id="launchbtn">VESTIR TRAJE E COMEÇAR</button><button class="secondary" id="suit-back">VOLTAR</button>
</div>
<div class="screen hidden" id="pause-screen"><div class="tag">MISSÃO INTERROMPIDA</div><h1>PAUSADO</h1><button class="primary" id="resume">CONTINUAR</button><button class="secondary" id="restart">REINICIAR CAMPANHA</button><button class="secondary" id="menu">MENU PRINCIPAL</button></div>
<div class="screen hidden" id="end"><div class="tag" id="endtag"></div><h1 id="endtitle"></h1><p class="subtitle" id="enddesc"></p><button class="primary" id="again">JOGAR NOVAMENTE</button><button class="secondary" id="back">VOLTAR AO MENU</button><div class="credit">FEITO POR FÃ • JOÃO ARTHUR<br>Instagram: <b>@j.kubitschek_07</b></div></div>
</div>
<script>
const canvas=document.getElementById("canvas"),ctx=canvas.getContext("2d");
if(!CanvasRenderingContext2D.prototype.roundRect){CanvasRenderingContext2D.prototype.roundRect=function(x,y,w,h,r){r=Math.min(r,w/2,h/2);this.beginPath();this.moveTo(x+r,y);this.arcTo(x+w,y,x+w,y+h,r);this.arcTo(x+w,y+h,x,y+h,r);this.arcTo(x,y+h,x,y,r);this.arcTo(x,y,x+w,y,r);return this;};}
let W=innerWidth,H=innerHeight,DPR=1,running=false,paused=false,last=0,score=0,hp=100,level=0,boss=null;
let enemies=[],webs=[],bullets=[],particles=[],stars=[],buildings=[],selected=0,mode=0,best=0;try{best=Number(localStorage.getItem("spideyBest")||0)}catch(e){best=0}
let sense=0,shield=0,senseCD=0,shieldCD=0,lastSpawn=0,lastShot=0,messageTimer=0,musicOn=true,audio=null,musicTimer=null,musicStep=0;
let keys={up:false,down:false,left:false,right:false,shoot:false};
const suits=[
{name:"Terra-1127",main:"#dc2626",dark:"#172554",accent:"#fff",unlock:0,rate:220,damage:25,speed:12,type:"impact"},
{name:"Tobey Clássico",main:"#e11d48",dark:"#1d4ed8",accent:"#fff",unlock:400,rate:125,damage:16,speed:13,type:"rapid"},
{name:"Simbionte",main:"#10131d",dark:"#03050a",accent:"#e2e8f0",unlock:900,rate:260,damage:20,speed:12,type:"spread"},
{name:"Andrew Garfield",main:"#ef4444",dark:"#1e3a8a",accent:"#38bdf8",unlock:1500,rate:220,damage:24,speed:14,type:"electric"},
{name:"Tom Holland",main:"#b91c1c",dark:"#0f172a",accent:"#fbbf24",unlock:2200,rate:190,damage:25,speed:13,type:"homing"}];
const levels=[
{name:"CÉU EM COLAPSO",boss:"DEADPOOL",color:"#dc2626",hp:220,sky:"#101b45"},
{name:"TORRES DO BUGLE",boss:"ABUTRE",color:"#64748b",hp:270,sky:"#1d2347"},
{name:"FENDA DIMENSIONAL",boss:"MISTÉRIO",color:"#9333ea",hp:320,sky:"#31154a"},
{name:"TÚNEIS DE NOVA YORK",boss:"DOUTOR OCTOPUS",color:"#16a34a",hp:390,sky:"#102b2a"},
{name:"A AMEAÇA SIMBIONTE",boss:"VENOM",color:"#111827",hp:450,sky:"#17152c"},
{name:"GUERRA MAGNÉTICA",boss:"MAGNETO",color:"#9333ea",hp:520,sky:"#29143e"},
{name:"INVASÃO DAS MÁQUINAS",boss:"SENTINELA",color:"#ec4899",hp:600,sky:"#24203b"},
{name:"MUNDO EM RUÍNAS",boss:"DUENDE VERDE",color:"#22c55e",hp:680,sky:"#30200e"},
{name:"O FIM DO MULTIVERSO",boss:"KANG",color:"#0891b2",hp:760,sky:"#102c43"},
{name:"A SOMBRA DO DESTINO",boss:"DOUTOR DESTINO",color:"#16a34a",hp:1000,sky:"#092a1b"}];
const modes=[{name:"Fácil",enemy:.68,health:.7,damage:.65,spawn:1750},{name:"Normal",enemy:1,health:1,damage:1,spawn:1300},{name:"Difícil",enemy:1.28,health:1.4,damage:1.35,spawn:1000},{name:"Extremo",enemy:1.65,health:1.9,damage:1.8,spawn:750}];
const player={x:120,y:300,r:19,speed:5.2,invincible:0,walk:0};
function resize(){DPR=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;canvas.width=W*DPR;canvas.height=H*DPR;canvas.style.width=W+"px";canvas.style.height=H+"px";ctx.setTransform(DPR,0,0,DPR,0,0);stars=Array.from({length:110},()=>({x:Math.random()*W,y:Math.random()*H,r:Math.random()*1.6+.3}));buildings=Array.from({length:Math.ceil(W/65)+3},(_,i)=>({x:i*65,h:100+Math.random()*180,w:55}));}
addEventListener("resize",resize);resize();
function ensureAudio(){if(!audio)audio=new(window.AudioContext||window.webkitAudioContext)();if(audio.state==="suspended")audio.resume();}
function tone(freq,duration=.12,type="sine",vol=.035){if(!musicOn)return;try{ensureAudio();let o=audio.createOscillator(),g=audio.createGain();o.type=type;o.frequency.value=freq;g.gain.setValueAtTime(vol,audio.currentTime);g.gain.exponentialRampToValueAtTime(.001,audio.currentTime+duration);o.connect(g);g.connect(audio.destination);o.start();o.stop(audio.currentTime+duration);}catch(e){}}
function startMusic(){if(!musicOn||musicTimer)return;try{ensureAudio();const notes=[110,146.83,164.81,220,164.81,146.83,123.47,164.81];musicTimer=setInterval(()=>{if(!running||paused||!musicOn)return;let n=notes[musicStep++%notes.length];tone(n,.34,"triangle",.018);if(musicStep%4===0)tone(n*2,.22,"sine",.012);},380);}catch(e){}}
function stopMusic(){if(musicTimer){clearInterval(musicTimer);musicTimer=null;}}
function announce(t){document.getElementById("message").textContent=t;messageTimer=2300;}
const suitDescriptions=["O uniforme original da Terra-1127: equilibrado em velocidade, defesa e impacto.","Um clássico resistente, com disparos rápidos de teia.","O simbionte aumenta o alcance dos disparos e espalha teias.","Um traje ágil com teias eletrificadas.","Tecnologia avançada para perseguir alvos e acertar disparos teleguiados."];
function updateSuitPreview(){let s=suits[selected];document.getElementById("suit-preview").style.setProperty("--suit-main",s.main);document.getElementById("suit-preview").style.setProperty("--suit-dark",s.dark);document.getElementById("suit-preview").style.setProperty("--suit-accent",s.accent);document.getElementById("suit-name").textContent=s.name;document.getElementById("suit-desc").textContent=suitDescriptions[selected];document.getElementById("suit-stats").textContent="Velocidade: "+s.speed+" • Impacto: "+s.damage+" • Recarga: "+s.rate+" ms";}
function renderSuits(){const box=document.getElementById("suits");box.innerHTML="";suits.forEach((s,i)=>{let unlocked=best>=s.unlock||s.unlock===0,el=document.createElement("div");el.className="suit "+(selected===i?"selected ":"")+(!unlocked?"locked":"");el.innerHTML=`<div class="suit-icon" style="background:${s.main};color:${s.accent}">SP</div><strong>${s.name}</strong><small>${unlocked?"DISPONÍVEL":s.unlock+" PTS"}</small>`;el.onclick=()=>{if(unlocked){selected=i;renderSuits();updateSuitPreview();}};box.appendChild(el);});updateSuitPreview();}
document.querySelectorAll("[data-mode]").forEach(b=>b.onclick=()=>{mode=+b.dataset.mode;document.querySelectorAll("[data-mode]").forEach(x=>x.classList.remove("selected"));b.classList.add("selected");});
function hud(){document.getElementById("hp").textContent=Math.max(0,Math.ceil(hp));document.getElementById("score").textContent=score;document.getElementById("level").textContent=(level+1)+"/10";}
let storyIndex=0,storyReturnToGame=false;
const prologue={kicker:"PRÓLOGO • TERRA-1127",title:"A INCURSÃO",html:"<p>Nova York estava tendo uma noite comum até o céu se partir em linhas vermelhas. Acima dos prédios, uma segunda cidade apareceu por alguns segundos, como um reflexo de outro universo.</p><p>O sentido-aranha de Peter Parker disparou. No laboratório improvisado do Clarim Diário, ele encontrou um sinal vindo de várias realidades ao mesmo tempo.</p><p><strong>Peter:</strong> Isso não é só uma invasão. Se essas dimensões colidirem, todas podem desaparecer.</p><p>Uma transmissão desconhecida surgiu no comunicador: <strong>“As incursões já começaram. Encontre a origem antes que o último portal se abra.”</strong></p><p>Vista seu traje. A primeira pista está no céu de Manhattan.</p>"};
function showPrologue(){storyIndex=0;storyReturnToGame=false;document.getElementById("start").classList.add("hidden");document.getElementById("story-screen").classList.remove("hidden");document.getElementById("story-kicker").textContent=prologue.kicker;document.getElementById("story-title").textContent=prologue.title;document.getElementById("story-text").innerHTML=prologue.html;document.getElementById("story-next").textContent="ESCOLHER TRAJE";}
function showChapter(levelIndex){let l=levels[levelIndex];storyReturnToGame=true;paused=true;document.getElementById("story-kicker").textContent="CAPÍTULO "+(levelIndex+1)+" • TERRA-1127";document.getElementById("story-title").textContent=l.name;document.getElementById("story-text").innerHTML="<p>O portal se abre e revela uma nova realidade. O herói atravessa a fenda enquanto a cidade ao redor começa a se desfazer.</p><p><strong>Peter:</strong> Cada mundo está sendo puxado para o mesmo ponto. " + l.boss + " está no meu caminho. Preciso impedir que essa dimensão caia.</p><p>Prepare-se para enfrentar <strong>"+l.boss+"</strong> e avançar até a origem da incursão.</p>";document.getElementById("story-next").textContent="ENTRAR NA DIMENSÃO";document.getElementById("story-screen").classList.remove("hidden");}
function startGame(){score=0;hp=100;level=0;boss=null;enemies=[];webs=[];bullets=[];particles=[];sense=shield=senseCD=shieldCD=0;player.x=Math.min(125,W*.2);player.y=H*.48;player.invincible=0;player.walk=0;running=true;paused=false;lastSpawn=performance.now();document.getElementById("start").classList.add("hidden");document.getElementById("story-screen").classList.add("hidden");document.getElementById("suit-screen").classList.add("hidden");document.getElementById("end").classList.add("hidden");document.getElementById("pause-screen").classList.add("hidden");document.getElementById("boss-ui").style.display="none";announce("FASE 1: "+levels[0].name);hud();startMusic();}
function endGame(win){running=false;paused=false;stopMusic();if(score>best){best=score;try{localStorage.setItem("spideyBest",best)}catch(e){};}document.getElementById("endtag").textContent=win?"MULTIVERSO SALVO":"MISSÃO FRACASSADA";document.getElementById("endtitle").textContent=win?"VITÓRIA DO ARANHA!":"TERRA EM PERIGO";document.getElementById("enddesc").textContent="Pontuação: "+score+" | Recorde: "+best+" | Dificuldade: "+modes[mode].name;document.getElementById("end").classList.remove("hidden");document.getElementById("boss-ui").style.display="none";renderSuits();}
function spawnEnemy(){let types=["drone","meteor","hunter","tank","phantom"],type=types[Math.floor(Math.random()*types.length)],d=modes[mode],base=20+level*5,h=type==="tank"?base*3:type==="hunter"?base*1.5:base;enemies.push({type,x:W+45,y:90+Math.random()*(H-205),r:type==="tank"?27:type==="meteor"?22:18,hp:h*d.health,max:h*d.health,vx:-(2.5+level*.25+Math.random()*1.3)*d.enemy,phase:Math.random()*6,attack:0});}
function spawnBoss(){let l=levels[level],d=modes[mode];boss={x:W-100,y:H*.43,r:48,hp:l.hp*d.health,max:l.hp*d.health,color:l.color,name:l.boss,dir:1,lastAttack:0,phase:0};document.getElementById("boss-name").textContent="CHEFÃO: "+l.boss;document.getElementById("boss-ui").style.display="block";announce("CHEFÃO: "+l.boss+"!");}
function particle(x,y,color,n=10){for(let i=0;i<n;i++){let a=Math.random()*Math.PI*2,v=1+Math.random()*5;particles.push({x,y,vx:Math.cos(a)*v,vy:Math.sin(a)*v,life:1,color});}}
function shoot(){if(!running||paused)return;let s=suits[selected],now=performance.now();if(now-lastShot<s.rate)return;lastShot=now;tone(780,.07,"sawtooth",.025);let base={x:player.x+28,y:player.y-5,vx:s.speed,vy:0,r:6,damage:s.damage,type:s.type,color:s.accent};if(s.type==="spread")[-2.4,0,2.4].forEach(v=>webs.push({...base,vy:v}));else webs.push({...base});}
function activateSense(){if(!running||paused||senseCD>0)return;sense=4000;senseCD=10000;tone(1000,.3);announce("SENTIDO ARANHA!");}
function activateShield(){if(!running||paused||shieldCD>0)return;shield=4000;shieldCD=11000;tone(350,.3);announce("ESCUDO DE TEIA!");}
function damagePlayer(){if(player.invincible>0)return;if(shield>0){particle(player.x,player.y,"#38bdf8",12);tone(420,.12);}else{hp-=16*modes[mode].damage;player.invincible=750;particle(player.x,player.y,"#ef4444",15);tone(100,.2,"sawtooth");}}
function update(dt){if(!running||paused)return;let t=Math.min(dt/16.67,2),slow=sense>0?.5:1,p=player;sense=Math.max(0,sense-dt);shield=Math.max(0,shield-dt);senseCD=Math.max(0,senseCD-dt);shieldCD=Math.max(0,shieldCD-dt);p.invincible=Math.max(0,p.invincible-dt);messageTimer=Math.max(0,messageTimer-dt);
let ox=p.x,oy=p.y,spd=p.speed*t;if(keys.up)p.y-=spd;if(keys.down)p.y+=spd;if(keys.left)p.x-=spd;if(keys.right)p.x+=spd;p.x=Math.max(30,Math.min(W-30,p.x));p.y=Math.max(75,Math.min(H-110,p.y));if(keys.shoot)shoot();if(p.x!==ox||p.y!==oy)p.walk+=dt*.012;
if(!boss&&performance.now()-lastSpawn>modes[mode].spawn/(1+level*.13)){lastSpawn=performance.now();spawnEnemy();}
if(!boss&&score>=(level+1)*180)spawnBoss();
for(let i=webs.length-1;i>=0;i--){let w=webs[i];if(w.type==="homing"){let target=boss||enemies[0];if(target){let a=Math.atan2(target.y-w.y,target.x-w.x);w.vx=Math.cos(a)*12;w.vy=Math.sin(a)*12;}}w.x+=w.vx*t;w.y+=w.vy*t;if(w.x>W+30||w.y<0||w.y>H){webs.splice(i,1);continue;}let hit=false;
if(boss&&Math.hypot(w.x-boss.x,w.y-boss.y)<w.r+boss.r){boss.hp-=w.damage+(w.type==="electric"?6:0);particle(w.x,w.y,w.color,5);hit=true;if(boss.hp<=0){particle(boss.x,boss.y,boss.color,45);score+=250+level*40;boss=null;document.getElementById("boss-ui").style.display="none";if(level===9){hud();endGame(true);return;}level++;hp=Math.min(100,hp+15);enemies=[];bullets=[];lastSpawn=performance.now();showChapter(level);}}
if(!hit)for(let j=enemies.length-1;j>=0;j--){let e=enemies[j];if(Math.hypot(w.x-e.x,w.y-e.y)<w.r+e.r){e.hp-=w.damage;if(w.type==="electric")e.vx*=.65;particle(w.x,w.y,w.color,5);if(e.hp<=0){score+=35;particle(e.x,e.y,"#f97316",12);enemies.splice(j,1);}hit=true;break;}}if(hit)webs.splice(i,1);}
for(let i=enemies.length-1;i>=0;i--){let e=enemies[i];e.x+=e.vx*t*slow;e.phase+=dt*.003;if(e.type==="drone"||e.type==="meteor")e.y+=Math.sin(e.phase)*2*t;else if(e.type==="hunter")e.y+=(p.y-e.y)*.012*t;else if(e.type==="phantom")e.y+=Math.sin(e.phase*2)*3*t;
if(e.type==="tank"&&performance.now()-e.attack>1800){e.attack=performance.now();bullets.push({x:e.x-10,y:e.y,vx:-5,vy:(p.y-e.y)*.012,r:7,color:"#f97316"});}
if(Math.hypot(e.x-p.x,e.y-p.y)<e.r+p.r){damagePlayer();enemies.splice(i,1);continue;}if(e.x<-60)enemies.splice(i,1);}
if(boss){boss.phase+=dt*.003;boss.y+=boss.dir*2.2*t*slow;if(boss.y<105||boss.y>H-165)boss.dir*=-1;if(performance.now()-boss.lastAttack>1350/modes[mode].enemy){boss.lastAttack=performance.now();let a=Math.atan2(p.y-boss.y,p.x-boss.x),v=5.5*modes[mode].enemy;bullets.push({x:boss.x-30,y:boss.y,vx:Math.cos(a)*v,vy:Math.sin(a)*v,r:10,color:boss.color});if(level>=3)[-.3,.3].forEach(z=>bullets.push({x:boss.x-30,y:boss.y,vx:Math.cos(a+z)*v,vy:Math.sin(a+z)*v,r:8,color:boss.color}));}document.getElementById("boss-health").style.width=Math.max(0,boss.hp/boss.max*100)+"%";}
for(let i=bullets.length-1;i>=0;i--){let b=bullets[i];b.x+=b.vx*t*slow;b.y+=b.vy*t*slow;if(Math.hypot(b.x-p.x,b.y-p.y)<b.r+p.r){damagePlayer();bullets.splice(i,1);continue;}if(b.x<0||b.x>W+20||b.y<0||b.y>H)bullets.splice(i,1);}
for(let i=particles.length-1;i>=0;i--){let a=particles[i];a.x+=a.vx*t;a.y+=a.vy*t;a.life-=.025*t;if(a.life<=0)particles.splice(i,1);}
if(hp<=0){hp=0;hud();endGame(false);return;}hud();}
function drawBackground(){let l=levels[level]||levels[0],g=ctx.createLinearGradient(0,0,W,H);g.addColorStop(0,l.sky);g.addColorStop(.55,"#27123b");g.addColorStop(1,"#080b1a");ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
stars.forEach(s=>{ctx.fillStyle="#ffffffaa";ctx.beginPath();ctx.arc(s.x,s.y,s.r,0,Math.PI*2);ctx.fill();if(running&&!paused)s.x-=.3;if(s.x<0)s.x=W;});
let px=W*.8,py=H*.22,pl=ctx.createRadialGradient(px-25,py-30,4,px,py,145);pl.addColorStop(0,"#fff1ae");pl.addColorStop(.4,l.color);pl.addColorStop(1,"transparent");ctx.fillStyle=pl;ctx.beginPath();ctx.arc(px,py,145,0,Math.PI*2);ctx.fill();
ctx.save();ctx.translate(W*.53,H*.29);ctx.rotate(performance.now()*.0002);ctx.strokeStyle="#a855f7";ctx.lineWidth=5;ctx.shadowColor="#a855f7";ctx.shadowBlur=18;ctx.beginPath();ctx.ellipse(0,0,72,118,0,0,Math.PI*2);ctx.stroke();ctx.strokeStyle="#38bdf8";ctx.lineWidth=2;ctx.beginPath();ctx.ellipse(0,0,53,95,0,0,Math.PI*2);ctx.stroke();ctx.restore();
buildings.forEach((b,i)=>{ctx.fillStyle="#080f22";ctx.fillRect(b.x,H-b.h,b.w,b.h);ctx.fillStyle="#172747";ctx.fillRect(b.x+5,H-b.h+5,b.w-10,5);for(let y=H-b.h+18;y<H-15;y+=21)for(let x=b.x+9;x<b.x+b.w-8;x+=16){ctx.fillStyle=(i+y)%3===0?"#fbbf2466":"#60a5fa55";ctx.fillRect(x,y,7,9);}if(i===3){ctx.fillStyle="#b91c1c";ctx.fillRect(b.x+3,H-b.h-21,b.w-6,21);ctx.fillStyle="#fff";ctx.font="bold 8px Arial";ctx.fillText("DAILY BUGLE",b.x+5,H-b.h-7);}});}
function line(x1,y1,x2,y2,color,width){ctx.strokeStyle=color;ctx.lineWidth=width;ctx.lineCap="round";ctx.lineJoin="round";ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.stroke();}
function drawSpider(){let p=player,s=suits[selected],walk=Math.sin(p.walk)*5,arm=Math.sin(p.walk)*3;ctx.save();ctx.translate(p.x,p.y);if(p.invincible>0&&Math.floor(performance.now()/80)%2===0)ctx.globalAlpha=.38;
if(sense>0){ctx.strokeStyle="#c084fc";ctx.lineWidth=3;ctx.beginPath();ctx.arc(0,0,42+Math.sin(performance.now()*.02)*5,0,Math.PI*2);ctx.stroke();}
if(shield>0){ctx.fillStyle="#38bdf833";ctx.strokeStyle="#38bdf8";ctx.lineWidth=3;ctx.beginPath();ctx.ellipse(0,0,47,55,0,0,Math.PI*2);ctx.fill();ctx.stroke();}
line(-7,12,-12+walk,29,s.dark,13);line(-12+walk,29,-18+walk,43,s.main,11);line(-18+walk,43,-25+walk,47,s.dark,12);
line(7,12,12-walk,29,s.dark,13);line(12-walk,29,18-walk,43,s.main,11);line(18-walk,43,25-walk,47,s.dark,12);
line(-20+walk,43,-26+walk,43,s.accent,2);line(18-walk,43,24-walk,43,s.accent,2);
ctx.fillStyle=s.main;ctx.beginPath();ctx.moveTo(-10,-20);ctx.quadraticCurveTo(-20,-17,-18,-5);ctx.lineTo(-14,12);ctx.quadraticCurveTo(0,21,14,12);ctx.lineTo(18,-5);ctx.quadraticCurveTo(20,-17,10,-20);ctx.closePath();ctx.fill();
ctx.fillStyle=s.dark;ctx.beginPath();ctx.moveTo(-15,-13);ctx.lineTo(-8,-17);ctx.lineTo(-7,8);ctx.lineTo(-13,13);ctx.closePath();ctx.fill();ctx.beginPath();ctx.moveTo(15,-13);ctx.lineTo(8,-17);ctx.lineTo(7,8);ctx.lineTo(13,13);ctx.closePath();ctx.fill();
ctx.fillStyle=s.main;ctx.beginPath();ctx.moveTo(-10,11);ctx.lineTo(10,11);ctx.lineTo(9,22);ctx.lineTo(-9,22);ctx.closePath();ctx.fill();
line(-12,-15,-23+arm,-4,s.dark,13);line(-23+arm,-4,-27+arm,10,s.main,11);line(-27+arm,10,-30+arm,15,s.dark,9);
line(12,-15,24,-8,s.dark,13);line(24,-8,30,-15,s.main,11);line(30,-15,34,-18,s.dark,9);
ctx.strokeStyle=s.accent+"99";ctx.lineWidth=.8;for(let i=-2;i<=2;i++){ctx.beginPath();ctx.moveTo(i*5,-17);ctx.lineTo(i*4,9);ctx.stroke();}for(let y=-12;y<=8;y+=7){ctx.beginPath();ctx.moveTo(-14,y);ctx.quadraticCurveTo(0,y+4,14,y);ctx.stroke();}
ctx.fillStyle=s.accent;ctx.beginPath();ctx.ellipse(0,-1,3,6,0,0,Math.PI*2);ctx.fill();line(-2,-2,-8,-7,s.accent,2);line(2,-2,8,-7,s.accent,2);line(-2,1,-8,5,s.accent,2);line(2,1,8,5,s.accent,2);
ctx.fillStyle=s.dark;ctx.fillRect(-5,-25,10,8);ctx.fillStyle=s.main;ctx.beginPath();ctx.ellipse(0,-36,15,18,0,0,Math.PI*2);ctx.fill();ctx.strokeStyle=s.dark;ctx.lineWidth=1.6;ctx.stroke();
ctx.strokeStyle=s.accent+"99";ctx.lineWidth=.7;for(let i=-2;i<=2;i++){ctx.beginPath();ctx.moveTo(i*4,-52);ctx.lineTo(i*4,-20);ctx.stroke();}ctx.beginPath();ctx.moveTo(-13,-36);ctx.lineTo(13,-36);ctx.stroke();ctx.beginPath();ctx.moveTo(-11,-45);ctx.lineTo(11,-27);ctx.moveTo(11,-45);ctx.lineTo(-11,-27);ctx.stroke();
ctx.fillStyle=s.accent;ctx.beginPath();ctx.moveTo(-12,-40);ctx.quadraticCurveTo(-6,-46,-2,-39);ctx.lineTo(-4,-32);ctx.quadraticCurveTo(-10,-31,-12,-40);ctx.fill();ctx.beginPath();ctx.moveTo(12,-40);ctx.quadraticCurveTo(6,-46,2,-39);ctx.lineTo(4,-32);ctx.quadraticCurveTo(10,-31,12,-40);ctx.fill();ctx.strokeStyle=s.dark;ctx.lineWidth=1.5;ctx.stroke();
ctx.restore();}
function drawEnemy(e){ctx.save();ctx.translate(e.x,e.y);let t=e.type;
if(t==="drone"){ctx.fillStyle="#4c1d95";ctx.beginPath();ctx.ellipse(0,0,20,13,0,0,Math.PI*2);ctx.fill();ctx.fillStyle="#a78bfa";ctx.fillRect(-29,-3,10,6);ctx.fillRect(19,-3,10,6);ctx.fillStyle="#f0abfc";ctx.beginPath();ctx.arc(0,0,5,0,Math.PI*2);ctx.fill();line(-9,-11,-15,-20,"#c4b5fd",3);line(9,-11,15,-20,"#c4b5fd",3);}
else if(t==="meteor"){ctx.fillStyle="#c2410c";ctx.beginPath();ctx.arc(0,0,e.r,0,Math.PI*2);ctx.fill();ctx.fillStyle="#f97316";ctx.beginPath();ctx.arc(-7,-5,7,0,Math.PI*2);ctx.fill();ctx.fillStyle="#fbbf24";ctx.beginPath();ctx.arc(7,6,4,0,Math.PI*2);ctx.fill();}
else if(t==="hunter"){ctx.fillStyle="#0e7490";ctx.beginPath();ctx.moveTo(-19,-18);ctx.lineTo(10,-16);ctx.lineTo(23,-4);ctx.lineTo(18,13);ctx.lineTo(-13,18);ctx.lineTo(-23,3);ctx.closePath();ctx.fill();ctx.fillStyle="#67e8f9";ctx.beginPath();ctx.ellipse(7,-4,9,4,0,0,Math.PI*2);ctx.fill();line(-8,15,-17,25,"#164e63",5);line(9,14,18,24,"#164e63",5);}
else if(t==="tank"){ctx.fillStyle="#475569";ctx.beginPath();ctx.roundRect(-22,-23,44,46,8);ctx.fill();ctx.fillStyle="#94a3b8";ctx.beginPath();ctx.arc(0,-25,12,Math.PI,0);ctx.fill();ctx.fillStyle="#ef4444";ctx.fillRect(-7,-7,14,10);line(-18,19,-22,28,"#cbd5e1",6);line(18,19,22,28,"#cbd5e1",6);}
else{ctx.globalAlpha=.85;ctx.fillStyle="#9d174d";ctx.beginPath();ctx.moveTo(0,-24);ctx.lineTo(17,-11);ctx.lineTo(19,10);ctx.lineTo(7,22);ctx.lineTo(-11,19);ctx.lineTo(-20,0);ctx.closePath();ctx.fill();ctx.strokeStyle="#fbcfe8";ctx.stroke();ctx.fillStyle="#fff";ctx.fillRect(-10,-6,6,3);ctx.fillRect(5,-6,6,3);ctx.globalAlpha=1;}
ctx.fillStyle="#260d1c";ctx.fillRect(-e.r,e.r+7,e.r*2,4);ctx.fillStyle="#22c55e";ctx.fillRect(-e.r,e.r+7,e.r*2*Math.max(0,e.hp/e.max),4);ctx.restore();}
function limb(x1,y1,x2,y2,x3,y3,c,w){line(x1,y1,x2,y2,c,w);line(x2,y2,x3,y3,c,w*.78);}
function drawBoss(){if(!boss)return;let b=boss;ctx.save();ctx.translate(b.x,b.y);ctx.shadowColor=b.color;ctx.shadowBlur=22;
const body=(c)=>{ctx.fillStyle=c;ctx.beginPath();ctx.roundRect(-25,-28,50,58,12);ctx.fill();};
if(level===0){
body("#991b1b");ctx.fillStyle="#111827";ctx.beginPath();ctx.ellipse(0,-37,25,27,0,0,Math.PI*2);ctx.fill();ctx.fillStyle="#dc2626";ctx.beginPath();ctx.ellipse(0,-37,19,22,0,0,Math.PI*2);ctx.fill();ctx.fillStyle="#111827";ctx.beginPath();ctx.ellipse(-10,-39,7,12,-.3,0,Math.PI*2);ctx.ellipse(10,-39,7,12,.3,0,Math.PI*2);ctx.fill();ctx.fillStyle="#fff";ctx.beginPath();ctx.ellipse(-10,-39,4,7,-.3,0,Math.PI*2);ctx.ellipse(10,-39,4,7,.3,0,Math.PI*2);ctx.fill();line(-17,-12,17,19,"#111827",5);line(17,-12,-17,19,"#111827",5);line(-29,-15,-43,-48,"#cbd5e1",5);line(29,-15,43,-48,"#cbd5e1",5);
}else if(level===1){
body("#365314");ctx.fillStyle="#64748b";ctx.beginPath();ctx.ellipse(0,-38,20,22,0,0,Math.PI*2);ctx.fill();ctx.fillStyle="#fef08a";ctx.fillRect(-12,-43,9,5);ctx.fillRect(3,-43,9,5);ctx.fillStyle="#84cc16";ctx.beginPath();ctx.moveTo(-20,-12);ctx.lineTo(-83,-55);ctx.lineTo(-58,9);ctx.lineTo(-15,19);ctx.closePath();ctx.fill();ctx.beginPath();ctx.moveTo(20,-12);ctx.lineTo(83,-55);ctx.lineTo(58,9);ctx.lineTo(15,19);ctx.closePath();ctx.fill();for(let i=0;i<5;i++){line(-23-i*5,-12-i*5,-62-i*3,-34+i*10,"#d9f99d",3);line(23+i*5,-12-i*5,62+i*3,-34+i*10,"#d9f99d",3);}
}else if(level===2){
body("#166534");ctx.fillStyle="#7c3aed";ctx.beginPath();ctx.ellipse(0,-39,25,27,0,0,Math.PI*2);ctx.fill();ctx.fillStyle="#a7f3d0";ctx.beginPath();ctx.arc(0,-39,18,0,Math.PI*2);ctx.fill();ctx.strokeStyle="#d8b4fe";ctx.lineWidth=4;ctx.beginPath();ctx.arc(0,-39,30,0,Math.PI*2);ctx.stroke();ctx.fillStyle="#7c3aed";ctx.beginPath();ctx.moveTo(-25,-12);ctx.lineTo(-55,28);ctx.lineTo(-28,20);ctx.lineTo(0,35);ctx.lineTo(28,20);ctx.lineTo(55,28);ctx.lineTo(25,-12);ctx.closePath();ctx.fill();
}else if(level===3){
body("#166534");ctx.fillStyle="#eab308";ctx.beginPath();ctx.arc(0,-39,22,0,Math.PI*2);ctx.fill();ctx.fillStyle="#111827";ctx.fillRect(-17,-45,34,8);ctx.fillStyle="#fef08a";ctx.fillRect(-12,-43,7,4);ctx.fillRect(5,-43,7,4);ctx.strokeStyle="#16a34a";ctx.lineWidth=8;for(let i=0;i<4;i++){let a=b.phase+i*Math.PI/2;ctx.beginPath();ctx.moveTo(i%2?17:-17,-3);ctx.quadraticCurveTo(Math.cos(a)*55,Math.sin(a)*55,Math.cos(a)*75,Math.sin(a)*75);ctx.stroke();ctx.fillStyle="#94a3b8";ctx.beginPath();ctx.arc(Math.cos(a)*75,Math.sin(a)*75,7,0,Math.PI*2);ctx.fill();}
}else if(level===4){
body("#09090b");ctx.fillStyle="#050505";ctx.beginPath();ctx.ellipse(0,-39,27,30,0,0,Math.PI*2);ctx.fill();ctx.fillStyle="#fff";ctx.beginPath();ctx.moveTo(-23,-47);ctx.quadraticCurveTo(-8,-58,-3,-42);ctx.lineTo(-12,-31);ctx.closePath();ctx.fill();ctx.beginPath();ctx.moveTo(23,-47);ctx.quadraticCurveTo(8,-58,3,-42);ctx.lineTo(12,-31);ctx.closePath();ctx.fill();ctx.fillStyle="#f8fafc";ctx.beginPath();ctx.moveTo(-16,-17);ctx.quadraticCurveTo(0,-8,16,-17);ctx.lineTo(10,-4);ctx.lineTo(-10,-4);ctx.closePath();ctx.fill();ctx.strokeStyle="#ef4444";ctx.lineWidth=5;ctx.beginPath();ctx.moveTo(0,-5);ctx.quadraticCurveTo(14,14,4,28);ctx.stroke();
}else if(level===5){
body("#991b1b");ctx.fillStyle="#6d28d9";ctx.beginPath();ctx.moveTo(-23,-43);ctx.lineTo(-18,-62);ctx.lineTo(0,-70);ctx.lineTo(18,-62);ctx.lineTo(23,-43);ctx.closePath();ctx.fill();ctx.fillStyle="#e9d5ff";ctx.fillRect(-13,-42,26,7);ctx.fillStyle="#7e22ce";ctx.beginPath();ctx.moveTo(-23,-8);ctx.lineTo(-65,43);ctx.lineTo(-25,26);ctx.lineTo(0,36);ctx.lineTo(25,26);ctx.lineTo(65,43);ctx.lineTo(23,-8);ctx.closePath();ctx.fill();ctx.strokeStyle="#c084fc";ctx.lineWidth=3;ctx.beginPath();ctx.arc(0,0,62,0,Math.PI*2);ctx.stroke();
}else if(level===6){
body("#a855f7");ctx.fillStyle="#db2777";ctx.beginPath();ctx.roundRect(-23,-65,46,38,8);ctx.fill();ctx.fillStyle="#f9a8d4";ctx.fillRect(-14,-51,28,9);ctx.fillStyle="#64748b";ctx.fillRect(-38,-18,13,40);ctx.fillRect(25,-18,13,40);ctx.fillStyle="#c084fc";ctx.fillRect(-22,25,15,30);ctx.fillRect(7,25,15,30);ctx.strokeStyle="#f0abfc";ctx.lineWidth=4;ctx.beginPath();ctx.arc(0,0,55,0,Math.PI*2);ctx.stroke();
}else if(level===7){
body("#15803d");ctx.fillStyle="#16a34a";ctx.beginPath();ctx.moveTo(0,-68);ctx.lineTo(26,-48);ctx.lineTo(24,-20);ctx.lineTo(0,-12);ctx.lineTo(-24,-20);ctx.lineTo(-26,-48);ctx.closePath();ctx.fill();ctx.fillStyle="#fef08a";ctx.beginPath();ctx.moveTo(-19,-44);ctx.lineTo(-4,-40);ctx.lineTo(-12,-34);ctx.closePath();ctx.fill();ctx.beginPath();ctx.moveTo(19,-44);ctx.lineTo(4,-40);ctx.lineTo(12,-34);ctx.closePath();ctx.fill();ctx.fillStyle="#7e22ce";ctx.beginPath();ctx.moveTo(-24,-12);ctx.lineTo(-52,42);ctx.lineTo(-20,28);ctx.lineTo(0,40);ctx.lineTo(20,28);ctx.lineTo(52,42);ctx.lineTo(24,-12);ctx.closePath();ctx.fill();ctx.strokeStyle="#a3e635";ctx.lineWidth=4;ctx.beginPath();ctx.ellipse(0,25,66,17,0,0,Math.PI*2);ctx.stroke();
}else if(level===8){
body("#1e40af");ctx.fillStyle="#0e7490";ctx.beginPath();ctx.roundRect(-24,-66,48,40,9);ctx.fill();ctx.strokeStyle="#67e8f9";ctx.lineWidth=3;ctx.strokeRect(-14,-54,28,11);ctx.fillStyle="#a5f3fc";ctx.fillRect(-9,-51,18,5);ctx.strokeStyle="#38bdf8";ctx.lineWidth=4;ctx.beginPath();ctx.arc(0,0,58,0,Math.PI*2);ctx.stroke();ctx.fillStyle="#7c3aed";ctx.fillRect(-30,5,60,9);
}else{
ctx.fillStyle="#14532d";ctx.beginPath();ctx.moveTo(-29,-54);ctx.lineTo(-20,-78);ctx.lineTo(0,-88);ctx.lineTo(20,-78);ctx.lineTo(29,-54);ctx.lineTo(45,49);ctx.lineTo(0,35);ctx.lineTo(-45,49);ctx.closePath();ctx.fill();
ctx.fillStyle="#64748b";ctx.beginPath();ctx.roundRect(-22,-57,44,48,8);ctx.fill();ctx.strokeStyle="#cbd5e1";ctx.lineWidth=2;ctx.stroke();
ctx.fillStyle="#111827";ctx.fillRect(-14,-43,9,5);ctx.fillRect(5,-43,9,5);ctx.fillStyle="#fef08a";ctx.fillRect(-12,-42,5,2);ctx.fillRect(7,-42,5,2);ctx.beginPath();ctx.moveTo(-9,-25);ctx.lineTo(9,-25);ctx.lineTo(0,-17);ctx.closePath();ctx.fill();
ctx.fillStyle="#166534";ctx.beginPath();ctx.moveTo(-24,-8);ctx.lineTo(-38,44);ctx.lineTo(-20,34);ctx.lineTo(0,43);ctx.lineTo(20,34);ctx.lineTo(38,44);ctx.lineTo(24,-8);ctx.closePath();ctx.fill();ctx.strokeStyle="#94a3b8";ctx.lineWidth=4;ctx.strokeRect(-21,-9,42,48);ctx.fillStyle="#a3e635";ctx.beginPath();ctx.arc(0,10,8,0,Math.PI*2);ctx.fill();ctx.fillStyle="#cbd5e1";ctx.fillRect(-28,-5,7,31);ctx.fillRect(21,-5,7,31);ctx.strokeStyle="#d1fae5";ctx.lineWidth=3;ctx.beginPath();ctx.arc(0,0,64,0,Math.PI*2);ctx.stroke();
}
ctx.restore();}
function draw(){ctx.clearRect(0,0,W,H);drawBackground();webs.forEach(w=>{ctx.strokeStyle=w.color;ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(w.x-14,w.y);ctx.lineTo(w.x+5,w.y);ctx.stroke();ctx.fillStyle=w.color;ctx.beginPath();ctx.arc(w.x,w.y,w.r,0,Math.PI*2);ctx.fill();});enemies.forEach(drawEnemy);drawBoss();bullets.forEach(b=>{ctx.fillStyle=b.color;ctx.shadowColor=b.color;ctx.shadowBlur=12;ctx.beginPath();ctx.arc(b.x,b.y,b.r,0,Math.PI*2);ctx.fill();ctx.shadowBlur=0;});particles.forEach(a=>{ctx.globalAlpha=Math.max(0,a.life);ctx.fillStyle=a.color;ctx.beginPath();ctx.arc(a.x,a.y,3,0,Math.PI*2);ctx.fill();ctx.globalAlpha=1;});drawSpider();if(messageTimer>0){ctx.fillStyle="#fde047";ctx.font="bold 16px Arial";ctx.textAlign="center";ctx.fillText(document.getElementById("message").textContent,W/2,H*.19);ctx.textAlign="left";}}
function loop(now){let dt=Math.min(now-last,40)||16;last=now;update(dt);draw();requestAnimationFrame(loop);}requestAnimationFrame(loop);
addEventListener("keydown",e=>{let k=e.key.toLowerCase();if(["arrowup","arrowdown","arrowleft","arrowright"," "].includes(k))e.preventDefault();if(k==="arrowup"||k==="w")keys.up=true;if(k==="arrowdown"||k==="s")keys.down=true;if(k==="arrowleft"||k==="a")keys.left=true;if(k==="arrowright"||k==="d")keys.right=true;if(k===" "){keys.shoot=true;shoot();}if(k==="q")activateSense();if(k==="e")activateShield();if(k==="escape")togglePause();});
addEventListener("keyup",e=>{let k=e.key.toLowerCase();if(k==="arrowup"||k==="w")keys.up=false;if(k==="arrowdown"||k==="s")keys.down=false;if(k==="arrowleft"||k==="a")keys.left=false;if(k==="arrowright"||k==="d")keys.right=false;if(k===" ")keys.shoot=false;});
document.querySelectorAll("[data-key]").forEach(btn=>{let k=btn.dataset.key,down=e=>{e.preventDefault();keys[k]=true;btn.classList.add("active");},up=e=>{e.preventDefault();keys[k]=false;btn.classList.remove("active");};btn.addEventListener("pointerdown",down);["pointerup","pointercancel","pointerleave"].forEach(ev=>btn.addEventListener(ev,up));});
let fire=document.getElementById("shoot");fire.addEventListener("pointerdown",e=>{e.preventDefault();keys.shoot=true;shoot();});["pointerup","pointercancel","pointerleave"].forEach(ev=>fire.addEventListener(ev,()=>keys.shoot=false));
document.getElementById("sense").onclick=activateSense;document.getElementById("shield").onclick=activateShield;
function togglePause(){if(!running)return;paused=!paused;document.getElementById("pause-screen").classList.toggle("hidden",!paused);if(paused)stopMusic();else startMusic();}
document.getElementById("pause").onclick=togglePause;document.getElementById("resume").onclick=togglePause;document.getElementById("startbtn").onclick=showPrologue;
document.getElementById("story-next").onclick=()=>{document.getElementById("story-screen").classList.add("hidden");if(storyReturnToGame){paused=false;announce("FASE "+(level+1)+": "+levels[level].name);}else{document.getElementById("suit-screen").classList.remove("hidden");renderSuits();}};
document.getElementById("launchbtn").onclick=startGame;document.getElementById("suit-back").onclick=()=>{document.getElementById("suit-screen").classList.add("hidden");document.getElementById("story-screen").classList.remove("hidden");};document.getElementById("again").onclick=startGame;document.getElementById("restart").onclick=startGame;
document.getElementById("menu").onclick=()=>{running=false;paused=false;stopMusic();document.getElementById("pause-screen").classList.add("hidden");document.getElementById("story-screen").classList.add("hidden");document.getElementById("suit-screen").classList.add("hidden");document.getElementById("start").classList.remove("hidden");renderSuits();};
document.getElementById("back").onclick=()=>{document.getElementById("end").classList.add("hidden");document.getElementById("story-screen").classList.add("hidden");document.getElementById("suit-screen").classList.add("hidden");document.getElementById("start").classList.remove("hidden");renderSuits();};
document.getElementById("music").onclick=()=>{musicOn=!musicOn;document.getElementById("music").textContent=musicOn?"♫ ON":"♫ OFF";if(musicOn){startMusic();tone(500,.15);}else stopMusic();};
addEventListener("blur",()=>{Object.keys(keys).forEach(k=>keys[k]=false);});renderSuits();hud();
</script>
</body>
</html>
