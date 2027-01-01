# Horror
This game has many jumpscares so do not play this at night
<!DOCTYPE html>
<html><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
<title>GRANNY HOUSE</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial}
body{background:#000;color:#fff;overflow:hidden;touch-action:none}
#menu,#game{position:fixed;inset:0}
#menu{background:linear-gradient(rgba(0,0,0,.4),rgba(0,0,0,.95)),url(https://images.unsplash.com/photo-1509248961158-e54f6934749c?w=1600) center/cover;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center}
h1{font-size:72px;letter-spacing:8px;color:#ddd;text-shadow:0 0 30px #000}
button{cursor:pointer}
.play{margin-top:20px;padding:16px 60px;font-size:26px;font-weight:bold;background:#222;color:#fff;border:2px solid #888}
#game{display:none}
canvas{width:100%;height:100%;display:block;background:#181410}
#hud{position:absolute;top:10px;left:10px;background:rgba(0,0,0,.7);padding:10px;border:1px solid #666;line-height:1.5}
#msg{position:absolute;top:12%;width:100%;text-align:center;font-size:26px;text-shadow:2px 2px #000}
#joy{position:absolute;left:22px;bottom:22px;width:120px;height:120px;border:2px solid #fff6;border-radius:50%}
#stick{position:absolute;left:35px;top:35px;width:50px;height:50px;background:#fff9;border-radius:50%}
.btn{position:absolute;right:22px;width:82px;height:82px;border-radius:50%;background:rgba(0,0,0,.7);color:#fff;border:2px solid #fff8;font-weight:bold}
#use{bottom:115px}#crouch{bottom:22px;right:115px}#run{bottom:22px}
</style></head><body>

<div id="menu">
<div style="font-size:80px">👵🏻</div>
<h1>GRANNY</h1>
<p>She hears everything. You have 5 days.</p>
<button class="play" onclick="play()">▶ PLAY</button>
<p style="margin-top:15px">Find: 🔨 Hammer → 🔑 Padlock Key → 🚪 Escape</p>
</div>

<div id="game">
<canvas id="c"></canvas>
<div id="hud">📅 Day <span id="day">1</span>/5<br>🎒 <span id="inv">Empty</span></div>
<div id="msg">You woke up in Granny's house...</div>
<div id="joy"><div id="stick"></div></div>
<button class="btn" id="use">USE</button>
<button class="btn" id="crouch">CROUCH</button>
<button class="btn" id="run">RUN</button>
</div>

<script>
let c=document.getElementById('c'),x=c.getContext('2d'),W,H;
let p,e,items,day=1,inv=[],crouch=false,run=false,hidden=false,over=false,noise=0;
let joy={x:0,y:0},keys={};
let walls=[[300,0,24,280],[300,400,24,500],[620,100,24,380],[620,580,24,400],[0,340,430,24],[760,340,500,24]];
let spots=[{x:120,y:120,t:'🛏️ Bed',hide:1},{x:180,y:520,t:'🚪 Closet',hide:1},{x:850,y:140,t:'🚪 Closet',hide:1}];

function resize(){W=c.width=innerWidth;H=c.height=innerHeight}
addEventListener('resize',resize);resize();
addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=1;if(e.key=='e')use()});
addEventListener('keyup',e=>keys[e.key.toLowerCase()]=0);

function resetDay(){
 p={x:110,y:110,r:16}; e={x:W-140,y:H-120,r:20,s:1.35+day*.18,state:'wander',tx:400,ty:200,t:0};
 hidden=false;
 document.getElementById('day').textContent=day;
 msg('Day '+day+' - Find a way out...');
}
function play(){
 document.getElementById('menu').style.display='none';
 document.getElementById('game').style.display='block';
 document.documentElement.requestFullscreen?.();
 items=[
  {x:480,y:150,icon:'🔨',name:'Hammer',taken:false},
  {x:820,y:520,icon:'🔑',name:'Padlock Key',taken:false},
  {x:450,y:560,icon:'✂️',name:'Cutting Pliers',taken:false}
 ];
 resetDay();loop();
}
function msg(t){document.getElementById('msg').textContent=t}
function has(n){return inv.includes(n)}
function use(){
 if(hidden){hidden=false;msg('You came out...');return}
 for(let s of spots) if(Math.hypot(p.x-s.x,p.y-s.y)<55){hidden=true;msg('Hiding in '+s.t+' - Press USE to exit');return}
 for(let i of items) if(!i.taken&&Math.hypot(p.x-i.x,p.y-i.y)<45){
   i.taken=true;inv.push(i.name);noise=120;
   document.getElementById('inv').textContent=inv.join(', ');
   msg('Picked up '+i.icon+' '+i.name);return;
 }
 // front door top right
 if(Math.hypot(p.x-(W-50),p.y-70)<70){
   if(!has('Hammer'))msg('🚪 Door is boarded with planks. Need 🔨');
   else if(!has('Padlock Key'))msg('Planks removed! Need 🔑 Padlock Key');
   else if(!has('Cutting Pliers'))msg('Padlock opened! Need ✂️ for the wire');
   else{over=true;document.body.innerHTML='<div style="height:100vh;background:#000;color:#0f0;display:flex;align-items:center;justify-content:center;font-size:52px;text-align:center">🎉 YOU ESCAPED GRANNY!</div>'}
 }
}
document.getElementById('use').onclick=use;
let cr=document.getElementById('crouch'),rn=document.getElementById('run');
cr.onclick=()=>{crouch=!crouch;cr.style.background=crouch?'#555':'rgba(0,0,0,.7)';msg(crouch?'Crouching - quiet':'Standing')};
rn.ontouchstart=rn.onmousedown=()=>run=true;rn.ontouchend=rn.onmouseup=()=>run=false;

let joyEl=document.getElementById('joy'),stick=document.getElementById('stick');
joyEl.ontouchmove=joyEl.onmousemove=ev=>{
 let t=ev.touches?ev.touches[0]:ev,r=joyEl.getBoundingClientRect();
 joy.x=Math.max(-1,Math.min(1,(t.clientX-r.left-60)/45));
 joy.y=Math.max(-1,Math.min(1,(t.clientY-r.top-60)/45));
 stick.style.left=35+joy.x*35+'px';stick.style.top=35+joy.y*35+'px';
};
joyEl.ontouchend=()=>{joy={x:0,y:0};stick.style.left='35px';stick.style.top='35px'};

function hit(nx,ny,r){return walls.some(w=>nx+r>w[0]&&nx-r<w[0]+w[2]&&ny+r>w[1]&&ny-r<w[1]+w[3])}
function move(o,dx,dy){if(!hit(o.x+dx,o.y,o.r))o.x+=dx;if(!hit(o.x,o.y+dy,o.r))o.y+=dy;
 o.x=Math.max(o.r,Math.min(W-o.r,o.x));o.y=Math.max(o.r,Math.min(H-o.r,o.y))}

function caught(){
 day++;
 if(day>5){over=true;document.body.innerHTML='<div style="height:100vh;background:#000;color:red;display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:64px">👵🏻<div>GAME OVER</div><div style="font-size:22px;color:#fff">Granny kept you forever</div></div>';return}
 document.body.style.background='red';msg('👵🏻 GRANNY CAUGHT YOU!');
 setTimeout(()=>{document.body.style.background='#000';resetDay()},1600);
}

function loop(){
 if(over)return;
 let dx=joy.x+(keys.d?1:0)-(keys.a?1:0),dy=joy.y+(keys.s?1:0)-(keys.w?1:0);
 let moving=Math.abs(dx)+Math.abs(dy)>.1;
 let speed=crouch?1.5:(run?4.2:2.6);
 if(!hidden&&moving)move(p,dx*speed,dy*speed);
 noise=moving&&!hidden?(run?320:crouch?55:150):0;

 let dist=Math.hypot(p.x-e.x,p.y-e.y);
 let canSee=!hidden&&dist<260, canHear=noise>dist;
 if(canSee||canHear){e.state='chase';if(canHear&&!canSee)msg('👵🏻 "I hear you..."')}
 else if(e.state=='chase'&&dist>340)e.state='wander';

 if(e.state=='chase'){
   let a=Math.atan2(p.y-e.y,p.x-e.x);move(e,Math.cos(a)*e.s,Math.sin(a)*e.s);
 }else{
   e.t--;if(e.t<=0){e.tx=60+Math.random()*(W-120);e.ty=60+Math.random()*(H-120);e.t=180}
   let a=Math.atan2(e.ty-e.y,e.tx-e.x);move(e,Math.cos(a)*1.1,Math.sin(a)*1.1);
 }
 if(!hidden&&dist<36)caught();

 // draw house
 x.fillStyle='#241d16';x.fillRect(0,0,W,H);
 x.strokeStyle='#3a2f23';for(let i=0;i<W;i+=60){x.beginPath();x.moveTo(i,0);x.lineTo(i,H);x.stroke()}
 x.fillStyle='#4a3826';walls.forEach(w=>x.fillRect(...w));
 x.fillStyle='#5b3a1e';x.fillRect(W-85,20,70,100);
 x.fillStyle='#fff';x.font='16px Arial';x.fillText('FRONT DOOR',W-92,140);
 spots.forEach(s=>{x.font='36px Arial';x.fillText(s.t.split(' ')[0],s.x-18,s.y+12);x.font='13px Arial';x.fillText(s.t,s.x-28,s.y+32)});
 items.forEach(i=>{if(!i.taken){x.font='34px Arial';x.fillText(i.icon,i.x-17,i.y+12)}});
 if(!hidden){x.font='34px Arial';x.fillText('🧍',p.x-17,p.y+12)}
 x.font='46px Arial';x.fillText('👵🏻',e.x-23,e.y+16);
 x.font='24px Arial';x.fillText('🏏',e.x+18,e.y+10);

 let g=x.createRadialGradient(p.x,p.y,50,p.x,p.y,300);
 g.addColorStop(0,'rgba(0,0,0,0)');g.addColorStop(1,'rgba(0,0,0,.94)');
 x.fillStyle=g;x.fillRect(0,0,W,H);
 if(e.state=='chase'&&dist<220){x.fillStyle=`rgba(255,0,0,${(220-dist)/600})`;x.fillRect(0,0,W,H)}
 requestAnimationFrame(loop);
}
</script></body></html>
