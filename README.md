<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Happy New Year Surprise</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Pacifico&family=Poppins:wght@300;400;600;700&display=swap');
*{box-sizing:border-box}
body{margin:0;font-family:Poppins,sans-serif;color:#503b68;background:linear-gradient(135deg,#fff0f7,#eeeaff,#e4faff);text-align:center}
section{width:92%;max-width:920px;margin:28px auto;padding:34px 20px;border:2px solid white;border-radius:30px;background:#ffffffdf;box-shadow:0 14px 40px #9b76b533;position:relative;overflow:hidden}
.hero{min-height:550px;display:flex;flex-direction:column;justify-content:center;background:linear-gradient(140deg,#ffdeef,#e5dcff,#d9f8ff)}
h1{font:clamp(3rem,10vw,6rem) Pacifico,cursive;color:#ff5598;text-shadow:3px 4px white}
h2{font:clamp(2rem,6vw,3rem) Pacifico,cursive;color:#a16be7}
p{line-height:1.8}.decor{font-size:30px}
button,.pill{border:0;border-radius:30px;padding:12px 20px;background:linear-gradient(90deg,#ff79a9,#a17bff);color:white;font-weight:bold;cursor:pointer;margin:7px}
/* More detailed floating balloons */
.balloon{position:absolute;width:48px;height:61px;border-radius:50% 50% 46% 46%;z-index:0;animation:balloonFloat 5s ease-in-out infinite;box-shadow:inset -8px -7px 12px #00000018,inset 8px 7px 12px #ffffff88,0 7px 12px #8a6c9a22}
.balloon:before{content:"";position:absolute;width:10px;height:7px;left:19px;bottom:-5px;background:inherit;clip-path:polygon(0 0,100% 0,50% 100%)}
.balloon:after{content:"";position:absolute;width:1px;height:55px;top:66px;left:24px;background:#a88eaa;transform-origin:top;animation:stringSway 2s ease-in-out infinite alternate}
.b1{background:radial-gradient(circle at 30% 25%,#ffd3e5,#ff579b 65%,#d83279);left:8%;top:20%}
.b2{background:radial-gradient(circle at 30% 25%,#e4dcff,#9876f4 65%,#6946c8);right:8%;top:30%;animation-delay:1s}
.b3{background:radial-gradient(circle at 30% 25%,#fff0b9,#ffc94e 65%,#e69b21);left:20%;bottom:15%;animation-delay:2s}
.b4{background:radial-gradient(circle at 30% 25%,#d7fff8,#62d9ca 65%,#27a99b);right:20%;bottom:20%;animation-delay:.5s}
@keyframes balloonFloat{0%,100%{transform:translateY(0) rotate(-4deg)}50%{transform:translateY(-24px) rotate(5deg)}}
@keyframes stringSway{from{transform:rotate(-8deg)}to{transform:rotate(8deg)}}
.wish-grid,.gift-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:15px;margin-top:20px}
.wish,.gift{padding:20px;border-radius:22px;background:linear-gradient(135deg,#fff0f7,#eeeaff);box-shadow:0 6px 18px #9d7bc522}
.wish span{font-size:30px}
.gift{cursor:pointer;transition:.3s;border:2px solid white;position:relative;overflow:hidden;min-height:175px;display:flex;flex-direction:column;align-items:center;justify-content:center}
.gift:hover{transform:translateY(-7px)}
.gift-number{width:76px;height:76px;border-radius:50%;display:grid;place-items:center;background:linear-gradient(135deg,#ff9fc4,#a58aff);color:white;font-size:38px;font-weight:700;box-shadow:0 7px 18px #b68bd866;border:3px solid white;margin:4px auto 12px}
.gift strong{display:block;color:#8d63c8;margin:5px}
.photo-frame{margin:20px auto;max-width:550px;min-height:260px;border:3px dashed #d49ce9;border-radius:24px;display:flex;justify-content:center;align-items:center;overflow:hidden;background:#fff8fd}
.photo-frame img{width:100%;max-height:400px;object-fit:contain;display:none}
.surprise{display:none;padding:20px;background:#fff0f7;border-radius:20px;margin-top:20px}.surprise.show{display:block}
#floatLayer{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:10}
.fly{position:absolute;bottom:-70px;font-size:30px;animation:rise 4s forwards}
@keyframes rise{to{transform:translateY(-110vh) rotate(25deg);opacity:0}}
footer{padding:25px;color:#957fa8}
</style>
</head>
<body>
<div id="floatLayer"></div>
<section class="hero">
 <i class="balloon b1"></i><i class="balloon b2"></i><i class="balloon b3"></i><i class="balloon b4"></i>
 <div class="decor">🎆 🏮 🎈 🎉 🏮 🎆</div>
 <h1>Happy<br>New Year!</h1>
 <p>A brand-new chapter, a thousand little hopes<br>and endless reasons to smile. ✨</p>
 <button onclick="celebrate()">Celebrate! 🎊</button>
 <button id="musicBtn" onclick="toggleMusic()">♫ Play music</button>
</section>
<section><div class="decor">🎈 ✨ 🎈</div><h2>A New Beginning</h2><p>May this New Year bring you peaceful mornings, unexpected happiness and beautiful memories. May every little step lead you closer to your dreams. Leave the worries behind, keep the lessons close, and welcome the year with a hopeful heart! Here's to more laughter, kindness and lovely moments! 💗</p><div class="decor">🎈 🥂 🎈</div></section>
<section><div class="decor">🎈🎈🎈</div><h2>Five Wishes for You</h2><div class="wish-grid">
<div class="wish"><span>🎈</span><h3>Happiness</h3>May your days be filled with genuine smiles.</div>
<div class="wish"><span>🎈</span><h3>Good Health</h3>May you feel strong and peaceful.</div>
<div class="wish"><span>🎈</span><h3>Success</h3>May your hard work bring lovely results.</div>
<div class="wish"><span>🎈</span><h3>Friendship</h3>May your life stay full of kind people.</div>
<div class="wish"><span>🎈</span><h3>Beautiful Memories</h3>May this year give you stories to treasure.</div>
</div></section>
<section><div class="decor">🎈 🌷 🎈</div><h2>Our Little Memory</h2><p>Add a favourite photo here 📸</p><div class="photo-frame"><div id="placeholder">🌸<br>Your photo goes here</div><img id="photo" alt="Your photo"></div><label class="pill" for="photoInput">Choose Photo 📷</label><input type="file" id="photoInput" accept="image/*" hidden></section>
<section><div class="decor">🎁 🎈 🎁</div><h2>Three Little Gifts</h2><p>Choose a number to open your surprise! 💝</p>
<div class="gift-grid">
 <div class="gift" onclick="openGift(1)"><div class="gift-number">1</div><strong>Open Gift One</strong><span>Tap to reveal ✨</span></div>
 <div class="gift" onclick="openGift(2)"><div class="gift-number">2</div><strong>Open Gift Two</strong><span>Tap to reveal ✨</span></div>
 <div class="gift" onclick="openGift(3)"><div class="gift-number">3</div><strong>Open Gift Three</strong><span>Tap to reveal ✨</span></div>
</div>
<div class="surprise" id="surprise"><div id="surpriseEmoji" style="font-size:50px"></div><h2 id="surpriseTitle"></h2><p id="surpriseText"></p></div>
</section>
<footer>Made with love, balloons and New Year magic ✨</footer>
<script>
function burst(){const layer=document.getElementById('floatLayer');const items=['🎈','🎉','✨','💖','🏮','🎊'];for(let i=0;i<24;i++){let e=document.createElement('span');e.className='fly';e.textContent=items[Math.floor(Math.random()*items.length)];e.style.left=Math.random()*100+'%';e.style.animationDelay=Math.random()+'s';layer.appendChild(e);setTimeout(()=>e.remove(),5000)}}
function celebrate(){burst()}
function openGift(n){const data={1:['🐼🎀','Forever friendship','May our friendship stay full of laughter, trust and lovely memories. You are a precious part of my story!'],2:['🧸☁️','Forever soft for you','You deserve gentle days, kind words and all the soft happiness this world can offer. Keep your heart warm!'],3:['🥺💌','Txt me what you want','A tiny wish, a big dream, or just a random thought—tell me what would make you happy!']};document.getElementById('surpriseEmoji').textContent=data[n][0];document.getElementById('surpriseTitle').textContent=data[n][1];document.getElementById('surpriseText').textContent=data[n][2];document.getElementById('surprise').classList.add('show');burst();document.getElementById('surprise').scrollIntoView({behavior:'smooth'})}
document.getElementById('photoInput').addEventListener('change',function(e){const file=e.target.files[0];if(!file)return;const reader=new FileReader();reader.onload=function(ev){const img=document.getElementById('photo');img.src=ev.target.result;img.style.display='block';document.getElementById('placeholder').style.display='none'};reader.readAsDataURL(file)});
let audioCtx=null,musicTimer=null,isPlaying=false;
function toggleMusic(){const btn=document.getElementById('musicBtn');if(isPlaying){clearInterval(musicTimer);isPlaying=false;btn.textContent='♫ Play music';return}audioCtx=new(window.AudioContext||window.webkitAudioContext)();const notes=[523,659,784,659,587,698,880,698];let i=0;function note(){if(!isPlaying)return;let osc=audioCtx.createOscillator(),gain=audioCtx.createGain();osc.type='sine';osc.frequency.value=notes[i%notes.length];gain.gain.setValueAtTime(.001,audioCtx.currentTime);gain.gain.exponentialRampToValueAtTime(.07,audioCtx.currentTime+.04);gain.gain.exponentialRampToValueAtTime(.001,audioCtx.currentTime+.4);osc.connect(gain);gain.connect(audioCtx.destination);osc.start();osc.stop(audioCtx.currentTime+.42);i++}isPlaying=true;note();musicTimer=setInterval(note,470);btn.textContent='♫ Pause music'}
</script>
</body>
</html>
