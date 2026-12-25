<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>BMW Universe — Interactive Garage</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#070b12;color:#f4f7fc;font-family:Arial,sans-serif}
header{position:sticky;top:0;background:#070b12e8;backdrop-filter:blur(12px);border-bottom:1px solid #253449;z-index:5;padding:15px}
.nav{max-width:1100px;margin:auto;display:flex;align-items:center;justify-content:space-between;gap:15px;flex-wrap:wrap}
.logo{font-weight:900;letter-spacing:2px}.logo span,.blue{color:#168bff}
nav{display:flex;gap:15px;flex-wrap:wrap}nav a{color:#d6dfeb;text-decoration:none;font-size:13px}
main{max-width:1100px;margin:auto;padding:25px 17px}.tag{color:#48a5ff;font-size:12px;letter-spacing:2px;text-transform:uppercase}
h1{font-size:clamp(32px,6vw,60px);margin:10px 0}h2{margin:8px 0 15px}
p{color:#aab7c8;line-height:1.6}.panel{background:linear-gradient(145deg,#152337,#0c121b);border:1px solid #ffffff17;border-radius:16px;padding:20px;margin:20px 0}
.controls{display:flex;gap:9px;flex-wrap:wrap;margin:15px 0}
button{background:#172638;border:1px solid #344b65;color:#eaf3ff;padding:11px 15px;border-radius:9px;cursor:pointer;font-weight:bold}
button:hover,button.active{background:#168bff;border-color:#168bff}
.viewer{position:relative;background:radial-gradient(ellipse at center,#243b55,#0a1018 70%);border-radius:14px;overflow:hidden;min-height:300px;display:flex;align-items:center;justify-content:center}
.viewer img{width:100%;max-height:470px;object-fit:contain;user-select:none;transition:transform .2s}
.viewer .hint{position:absolute;bottom:12px;left:12px;background:#0009;padding:8px 10px;border-radius:7px;font-size:12px;color:#d8e5f4}
.viewer .label{position:absolute;top:12px;right:12px;background:#168bff;padding:7px 10px;border-radius:7px;font-size:12px}
.viewer img.engine{filter:brightness(.8) saturate(.9);transform:scale(1.04)}
.split{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.enginebox{background:#0a111b;border:1px solid #293b50;border-radius:12px;padding:15px;display:none}
.enginebox.show{display:block;animation:fade .3s}
@keyframes fade{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
.engineart{height:210px;border-radius:10px;background:linear-gradient(135deg,#1b2c40,#090e15);display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden}
.motor{width:65%;height:55%;background:linear-gradient(135deg,#5a6470,#1b222b);border:5px solid #8795a4;border-radius:20px;box-shadow:inset 0 0 20px #000;position:relative}
.motor:before{content:"BMW";position:absolute;top:30%;left:30%;font-weight:900;font-size:25px;color:#dce8f4;letter-spacing:3px}
.motor:after{content:"ENGINE • DEMO";position:absolute;bottom:10%;left:20%;font-size:10px;color:#7dbaff}
.bay{position:absolute;inset:15px;border:2px dashed #7c8c9d55;border-radius:12px}
.cabin{display:none;background:#0b1119;border-radius:12px;padding:15px}
.cabin.show{display:block}
.cabin img{width:100%;max-height:260px;object-fit:cover;border-radius:9px}
.notice{font-size:12px;color:#8496aa}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:13px}.model{padding:15px;background:#111b28;border-radius:11px;border:1px solid #ffffff12}.model h3{margin:5px 0}
footer{text-align:center;padding:30px;color:#72839a;border-top:1px solid #ffffff12}
#snow{position:fixed;inset:0;pointer-events:none;z-index:9}
@media(max-width:700px){.split{grid-template-columns:1fr}.grid{grid-template-columns:1fr 1fr}.viewer{min-height:230px}}
@media(max-width:450px){.grid{grid-template-columns:1fr}.panel{padding:13px}}
</style>
</head>
<body>
<canvas id="snow"></canvas>
<header><div class="nav"><div class="logo">BMW <span>UNIVERSE</span></div><nav><a href="#home">Bosh sahifa</a><a href="#garage">Interaktiv garaj</a><a href="#models">Modellar</a></nav></div></header>
<main id="home">
<div class="tag">Interactive concept garage</div>
<h1>BMW’ni <span class="blue">o‘zing o‘rgan.</span></h1>
<p>Avtomobil ko‘rinishini aylantirish, kapot ostini va salon rejimini ko‘rish uchun interaktiv demo.</p>
<section class="panel" id="garage">
<div class="tag">Virtual ko‘rish</div><h2>BMW M5 F90 — Explorer</h2>
<div class="viewer" id="viewer">
<img id="carimg" src="https://images.unsplash.com/photo-1552519507-da3b142c6e3d?auto=format&fit=crop&w=1400&q=85" alt="BMW M5 F90 ko‘rinishi">
<span class="label" id="modeLabel">Tashqi ko‘rinish</span>
<div class="hint" id="hint">Barmoq bilan suring yoki 360° demo tugmalaridan foydalaning</div>
</div>
<div class="controls">
<button class="active" id="outside">🚘 Tashqi ko‘rinish</button>
<button id="hood">🔧 Kapotni ochish</button>
<button id="inside">🪑 Salon</button>
<button id="rotate">⟳ 360° demo aylantirish</button>
<button id="stop">■ To‘xtatish</button>
</div>
<div class="split">
<div class="enginebox" id="enginebox">
<div class="tag">Kapot osti — demo</div><h3>Motor bo‘limi</h3>
<div class="engineart"><div class="bay"></div><div class="motor"></div></div>
<p>BMW M5 F90 haqiqiy motorining 4.4L V8 twin-turbo joylashuvi haqidagi ko‘rgazmali demo. Bu aniq fotografik motor tasviri emas.</p>
</div>
<div class="cabin" id="cabin">
<div class="tag">Salon ko‘rinishi</div><h3>Ichki makon</h3>
<img src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1000&q=80" alt="Avtomobil saloni">
<p>Salon rasmini namuna sifatida ko‘rsatadi. Modelga mos haqiqiy interyer fotosuratini keyin qo‘shish mumkin.</p>
</div>
</div>
<p class="notice">Eslatma: hozirgi tashqi ko‘rinish fotosuratli demo. Tugmalar va motor/salon ko‘rsatish ishlaydi, lekin haqiqiy 360° 3D aylanish uchun BMW M5 F90’ning 3D modeli yoki ketma-ket burchak rasmlari kerak.</p>
</section>
<section id="models"><div class="tag">BMW catalog</div><h2>Keyingi modellar</h2><div class="grid">
<div class="model"><div class="tag">M Series</div><h3>BMW M2</h3><p>Sport kupe</p><button onclick="choose('BMW M2')">Explorer’da ko‘rish</button></div>
<div class="model"><div class="tag">M Series</div><h3>BMW M3</h3><p>Sport sedan</p><button onclick="choose('BMW M3')">Explorer’da ko‘rish</button></div>
<div class="model"><div class="tag">M Series</div><h3>BMW M5 F90</h3><p>V8 twin-turbo sedan</p><button onclick="choose('BMW M5 F90')">Explorer’da ko‘rish</button></div>
<div class="model"><div class="tag">X Series</div><h3>BMW X5</h3><p>Premium SUV</p><button onclick="choose('BMW X5')">Explorer’da ko‘rish</button></div>
<div class="model"><div class="tag">i Series</div><h3>BMW i7</h3><p>Elektr flagman</p><button onclick="choose('BMW i7')">Explorer’da ko‘rish</button></div>
<div class="model"><div class="tag">Classic</div><h3>BMW E39 M5</h3><p>Klassik sport sedan</p><button onclick="choose('BMW E39 M5')">Explorer’da ko‘rish</button></div>
</div></section>
</main><footer>BMW UNIVERSE · Interaktiv avtomobil demo · BMW brendi o‘z egalariga tegishli</footer>
<script>
const img=document.getElementById('carimg'),label=document.getElementById('modeLabel'),engine=document.getElementById('enginebox'),cabin=document.getElementById('cabin'),hint=document.getElementById('hint');
let timer=null,dragging=false,startX=0,turn=0;
function mode(m){stop();engine.classList.toggle('show',m==='hood');cabin.classList.toggle('show',m==='inside');img.style.display=m==='inside'?'none':'block';label.textContent=m==='hood'?'Kapot ochiq — demo':m==='inside'?'Salon rejimi':'Tashqi ko‘rinish';document.querySelectorAll('.controls button').forEach(b=>b.classList.remove('active'));document.getElementById(m==='hood'?'hood':m==='inside'?'inside':'outside').classList.add('active');hint.textContent=m==='hood'?'Motor bo‘limi ko‘rgazmali demo sifatida ochildi':m==='inside'?'Salon rasmi namoyish qilinmoqda':'Tashqi avtomobil fotosurati'}
function stop(){if(timer){clearInterval(timer);timer=null}document.getElementById('rotate').classList.remove('active')}
document.getElementById('outside').onclick=()=>mode('outside');document.getElementById('hood').onclick=()=>mode('hood');document.getElementById('inside').onclick=()=>mode('inside');document.getElementById('stop').onclick=stop;
document.getElementById('rotate').onclick=()=>{mode('outside');timer=setInterval(()=>{turn=(turn+1)%360;img.style.transform=`perspective(700px) rotateY(${Math.sin(turn*Math.PI/180)*8}deg) scale(${1+Math.abs(Math.sin(turn*Math.PI/180))*.025})`;},40);document.getElementById('rotate').classList.add('active');hint.textContent='360° aylanish animatsiyasi — demo';};
document.getElementById('viewer').addEventListener('pointerdown',e=>{dragging=true;startX=e.clientX;img.setPointerCapture(e.pointerId)});document.getElementById('viewer').addEventListener('pointermove',e=>{if(dragging){turn+=(e.clientX-startX)*.5;startX=e.clientX;img.style.transform=`perspective(700px) rotateY(${Math.sin(turn*Math.PI/180)*8}deg)`}});document.getElementById('viewer').addEventListener('pointerup',()=>dragging=false);document.getElementById('viewer').addEventListener('pointercancel',()=>dragging=false);
function choose(name){document.getElementById('garage').scrollIntoView({behavior:'smooth'});hint.textContent=name+' tanlandi. Hozirgi interaktiv ko‘rish M5 F90 demo tasviridan foydalanadi.'}
const cv=document.getElementById('snow'),ctx=cv.getContext('2d');let flakes=[];function resize(){cv.width=innerWidth;cv.height=innerHeight;flakes=Array.from({length:Math.min(100,Math.floor(innerWidth/8))},()=>({x:Math.random()*cv.width,y:Math.random()*cv.height,r:Math.random()*2+.5,s:Math.random()*1.4+.5,w:Math.random()-.5}))}function snow(){ctx.clearRect(0,0,cv.width,cv.height);ctx.fillStyle='rgba(255,255,255,.7)';flakes.forEach(f=>{ctx.beginPath();ctx.arc(f.x,f.y,f.r,0,6.28);ctx.fill();f.y+=f.s;f.x+=f.w;if(f.y>cv.height){f.y=-5;f.x=Math.random()*cv.width}});requestAnimationFrame(snow)}addEventListener('resize',resize);resize();snow();
</script></body></html>
