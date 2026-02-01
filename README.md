<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Will You Be My Valentine? 💝🐼</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif;}
body{
  min-height:100vh;
  background:linear-gradient(120deg,#ffafbd,#ffc3a0,#fbc2eb,#a18cd1);
  background-size:400% 400%;
  animation:bgMove 15s ease infinite;
  overflow:hidden;
  color:white;
  text-align:center;
}
@keyframes bgMove{0%{background-position:0% 50%}50%{background-position:100% 50%}100%{background-position:0% 50%}}

.glass{
  background:rgba(255,255,255,0.18);
  backdrop-filter:blur(18px);
  border-radius:25px;
  padding:30px;
  max-width:420px;
  margin:80px auto;
  box-shadow:0 0 40px rgba(255,0,100,0.4);
  position:relative;
}

h1{font-family:'Great Vibes',cursive;font-size:3rem;margin-bottom:15px;}

.btn{
  padding:12px 25px;border:none;border-radius:30px;
  background:linear-gradient(45deg,#ff4e50,#f9d423);
  color:white;font-size:1rem;cursor:pointer;
  margin:10px;transition:0.3s;
  box-shadow:0 5px 15px rgba(0,0,0,0.3);
}
.btn:hover{transform:scale(1.1) rotate(-2deg);}

.shake{animation:shake 0.4s;}
@keyframes shake{0%{transform:translateX(0)}25%{transform:translateX(-5px)}50%{transform:translateX(5px)}75%{transform:translateX(-5px)}100%{transform:translateX(0)}}

.heart{position:fixed;font-size:20px;animation:floatUp 10s linear infinite;opacity:0.8;}
@keyframes floatUp{0%{transform:translateY(100vh) scale(0.5);opacity:0}20%{opacity:1}100%{transform:translateY(-10vh) scale(1.5);opacity:0}}

.sparkle{position:fixed;width:6px;height:6px;background:white;border-radius:50%;animation:sparkle 1.5s linear infinite;}
@keyframes sparkle{0%{transform:scale(0);opacity:1}100%{transform:scale(1.5);opacity:0}}

#q2,#q3,#celebration{display:none;}
.love-meter{width:100%;margin:15px 0;}

.trap{position:absolute;top:-30px;right:-30px;font-size:30px;cursor:pointer;}
</style>
</head>
<body>

<div class="glass" id="q1">
  <div class="trap" onclick="fakeYes()">💋</div>
  <h1>Tanu 😘🐼</h1>
  <p id="q1text">Do you like me? 💕</p>
  <button class="btn" id="yes1" onclick="goQ2()">Yes</button>
  <button class="btn" id="no1" onclick="trickyNo(this)">No</button>
  <p id="secret" style="display:none;margin-top:15px;">I don't like you, I love you! ❤️</p>
</div>

<div class="glass" id="q2">
  <h1>How much do you love me? 💖</h1>
  <input type="range" min="0" max="10000" value="100" class="love-meter" id="loveRange">
  <p id="loveText">100%</p>
  <button class="btn" onclick="goQ3()">Next ❤️</button>
</div>

<div class="glass" id="q3">
  <h1 id="finalQ">Will you be my Valentine...? 💝</h1>
  <button class="btn" id="yesFinal" onclick="celebrate()">Yes!</button>
  <button class="btn" id="noFinal" onclick="trickyNo(this)">No</button>
</div>

<div class="glass" id="celebration">
  <h1>Yay! I'm the luckiest person... 💞</h1>
  <p>Now come get your gift... 🎁💖</p>
  <h2>🎁💖🤗💝💋❤️💕</h2>
</div>

<audio id="bgMusic" autoplay loop>
  <source src="https://cdn.pixabay.com/audio/2023/03/07/audio_1f4c1c9b0d.mp3" type="audio/mpeg">
</audio>

<script>
// Floating hearts & bears
setInterval(()=>{const h=document.createElement('div');h.className='heart';const emojis=['❤️','💖','💝','💗','💓','😘','🐼'];h.innerHTML=emojis[Math.floor(Math.random()*emojis.length)];h.style.left=Math.random()*100+'vw';h.style.animationDuration=(6+Math.random()*10)+'s';document.body.appendChild(h);setTimeout(()=>h.remove(),15000);},220);

// Sparkles
setInterval(()=>{const s=document.createElement('div');s.className='sparkle';s.style.left=Math.random()*100+'vw';s.style.top=Math.random()*100+'vh';document.body.appendChild(s);setTimeout(()=>s.remove(),1500);},180);

let noClicks=0;
function trickyNo(btn){
  noClicks++;
  btn.style.position='fixed';
  btn.style.left=Math.random()*90+'vw';
  btn.style.top=Math.random()*90+'vh';
  document.getElementById('secret').style.display='block';
  document.getElementById('q1').classList.add('shake');
  setTimeout(()=>document.getElementById('q1').classList.remove('shake'),400);

  if(noClicks==3){document.getElementById('q1text').innerText="Stop lying 😏💞";}
  if(noClicks==5){document.getElementById('q1text').innerText="Your heart says YES 💖";}
  if(noClicks>=7){goQ2();}
}

function fakeYes(){
  document.getElementById('q1text').innerText="You clicked the kiss 😘 Now you must say YES 💖";
  document.getElementById('yes1').classList.add('shake');
}

function goQ2(){q1.style.display='none';q2.style.display='block';}
function goQ3(){q2.style.display='none';q3.style.display='block';}

const loveRange=document.getElementById('loveRange');
const loveText=document.getElementById('loveText');

loveRange.oninput=()=>{
  const v=parseInt(loveRange.value);
  if(v>5000) loveText.innerText="WOOOOW You love me that much?? 🥰🚀💝";
  else if(v>1000) loveText.innerText="To infinity and beyond! 🚀💝";
  else if(v>100) loveText.innerText="And beyond! 🥰";
  else loveText.innerText=v+"%";
}

let finalNoClicks=0;
document.getElementById('noFinal').onclick=function(){
  finalNoClicks++;
  trickyNo(this);
  if(finalNoClicks==3){document.getElementById('finalQ').innerText="You can't escape love 💘";}
  if(finalNoClicks==5){document.getElementById('finalQ').innerText="Okay enough drama 😏💞";}
  if(finalNoClicks>=7){celebrate();}
}

function celebrate(){
  q3.style.display='none';celebration.style.display='block';
  for(let i=0;i<150;i++){const h=document.createElement('div');h.className='heart';h.innerHTML='💖';h.style.left=Math.random()*100+'vw';h.style.animationDuration=(3+Math.random()*4)+'s';document.body.appendChild(h);setTimeout(()=>h.remove(),8000);}  
}
</script>

</body>
</html>
