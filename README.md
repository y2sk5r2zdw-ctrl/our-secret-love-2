
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OUR SECRET LOVE ♡</title>
<style>
:root{
  --pink:#ff9dcc;--purple:#a98bff;--dark:#211735;
  --panel:#39264f;--cream:#fff2fa;--gold:#ffe39b;
}
*{box-sizing:border-box}
body{
  margin:0;background:linear-gradient(145deg,#211735,#452653,#282047);
  color:var(--cream);font-family:system-ui,sans-serif;
  min-height:100vh;
}
button{font:inherit;cursor:pointer}
button:active{transform:scale(.96)}
header{
  text-align:center;padding:22px 12px 12px;
  background:linear-gradient(90deg,#633d77,#9b5b91,#633d77);
  border-bottom:3px solid #ffb6df;
}
h1{margin:0;color:#ffe0f3;letter-spacing:2px;font-size:clamp(23px,5vw,36px)}
.subtitle{font-size:12px;color:#ffe6f6}
.wrap{max-width:1000px;margin:auto;padding:14px}
.stats{display:flex;justify-content:center;gap:9px;flex-wrap:wrap;margin:12px 0}
.pill{background:#49345e;border:1px solid #9471ad;border-radius:30px;padding:7px 13px;font-size:13px}
.panel{
  background:linear-gradient(145deg,#49345f,#332443);
  border:1px solid #9875ad;border-radius:18px;padding:16px;margin:12px 0;
  box-shadow:0 7px 22px #120b2466;
}
h2{color:#ffc3e4;margin:0 0 12px;font-size:20px}
p{line-height:1.65}
.menu{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
.btn{
  background:linear-gradient(140deg,#a66bb2,#7753a5);
  border:1px solid #d5a9e5;color:white;border-radius:13px;
  padding:12px 8px;min-height:64px;font-weight:650;
}
.btn:hover{filter:brightness(1.13)}
.btn.pink{background:linear-gradient(140deg,#e77eae,#a75bb4)}
.btn.gold{background:linear-gradient(140deg,#bd8b51,#9162a3)}
.small{font-size:12px;opacity:.85;font-weight:400}
.scene{
  position:relative;overflow:hidden;min-height:235px;border-radius:16px;
  border:2px solid #bd91d2;
  background:linear-gradient(#4b3a79 0%,#a76b9e 55%,#49355e 56%,#302447 100%);
  display:flex;align-items:center;justify-content:center;text-align:center;
}
.scene:before{
 content:"✦     ☾       ✧        ♡      ✦";
 position:absolute;top:12px;left:0;right:0;color:#ffe3f6;font-size:21px;
 letter-spacing:9px;
}
.world{font-size:60px;z-index:1;text-shadow:0 5px #4e345e}
.worldtext{position:absolute;bottom:13px;left:8px;right:8px;font-size:13px}
.avatar{font-size:38px;display:inline-block;animation:bob 1.3s infinite alternate}
@keyframes bob{to{transform:translateY(-8px)}}
.tiles{display:grid;grid-template-columns:repeat(3,1fr);gap:9px;margin-top:12px}
.tile{
 background:#5a3d6c;border:1px solid #bd8ac7;border-radius:12px;
 padding:13px 5px;text-align:center;min-height:75px;color:white;
}
.tile b{display:block;font-size:24px}
.photo-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.photo-grid img{
 width:100%;height:190px;object-fit:cover;border-radius:12px;
 border:2px solid #e9acd5;cursor:pointer;background:#59405d;
}
.actionrow{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-top:12px}
input,select{
 background:#281c39;color:white;border:1px solid #c28fca;
 border-radius:10px;padding:10px;max-width:100%;
}
.modal{
 display:none;position:fixed;inset:0;background:#100a1dcc;
 z-index:10;align-items:center;justify-content:center;padding:15px;
}
.modal.show{display:flex}
.dialog{
 width:min(500px,100%);max-height:85vh;overflow:auto;
 background:linear-gradient(145deg,#583a70,#30223f);
 border:2px solid #e6a8d5;border-radius:20px;padding:20px;text-align:center;
}
.dialog h2{font-size:23px}
.big{font-size:45px;margin:10px}
.heartfield{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.heart{
 border:1px solid #e8a9d5;background:#6a447c;border-radius:13px;
 min-height:65px;font-size:28px;
}
.choice{display:block;width:100%;margin:8px 0;text-align:left}
footer{text-align:center;color:#e7c3e7;font-size:12px;padding:20px}
@media(max-width:520px){
 .menu{grid-template-columns:repeat(2,1fr)}
 .photo-grid img{height:145px}
 .panel{padding:12px}
 .scene{min-height:210px}
}
</style>
</head>
<body>
<header>
  <h1>♡ OUR SECRET LOVE ♡</h1>
  <div class="subtitle">A LITTLE WORLD MADE FOR US · 27 MAY 2019</div>
</header>

<main class="wrap">
  <div class="stats">
    <div class="pill">💗 หัวใจ <b id="score">0</b></div>
    <div class="pill">⭐ ความทรงจำ <b id="memories">0</b></div>
    <div class="pill">📅 คบกันมา <b id="days">...</b> วัน</div>
  </div>

  <section class="panel">
    <h2>🌙 โลกของเราสองคน</h2>
    <div class="scene">
      <div>
        <div class="world">🏰 🌸</div>
        <div class="avatar">🧸 💗 🧸</div>
      </div>
      <div class="worldtext">ยินดีต้อนรับสู่โลกเล็ก ๆ ของเรา</div>
    </div>
    <p style="text-align:center">แตะสถานที่ต่าง ๆ เพื่อค้นพบความลับของความรัก 💕</p>
    <div class="tiles">
      <button class="tile" onclick="openBox('letter')"><b>🏡</b>บ้านแห่งรัก</button>
      <button class="tile" onclick="openBox('gift')"><b>🎁</b>ห้องของขวัญ</button>
      <button class="tile" onclick="openBox('album')"><b>📷</b>สวนความทรงจำ</button>
      <button class="tile" onclick="openBox('heartgame')"><b>💖</b>ป่าหัวใจ</button>
      <button class="tile" onclick="openBox('quiz')"><b>❓</b>ห้องคำถาม</button>
      <button class="tile" onclick="openBox('ending')"><b>🌟</b>ประตูอนาคต</button>
    </div>
  </section>

  <section class="panel">
    <h2>💌 กล่องข้อความจากเค้า</h2>
    <div class="menu">
      <button class="btn pink" onclick="openBox('love')">💗<br>ทำไมเค้ารักเธอ</button>
      <button class="btn" onclick="openBox('miss')">🥺<br>เวลาคิดถึงเธอ</button>
      <button class="btn" onclick="openBox('cheer')">🌷<br>กำลังใจของเธอ</button>
      <button class="btn" onclick="openBox('promise')">🤝<br>คำสัญญาของเรา</button>
      <button class="btn" onclick="openBox('future')">🌈<br>อนาคตของเรา</button>
      <button class="btn" onclick="openBox('random')">💬<br>สุ่มข้อความรัก</button>
      <button class="btn gold" onclick="openBox('letter')">✉️<br>จดหมายรัก</button>
      <button class="btn" onclick="openBox('gift')">🎀<br>ของขวัญเซอร์ไพรส์</button>
      <button class="btn" onclick="openBox('album')">🖼️<br>รูปของเรา</button>
    </div>
  </section>

  <section class="panel">
    <h2>🎮 มุมกิจกรรมของเรา</h2>
    <div class="menu">
      <button class="btn" onclick="openBox('heartgame')">💞<br>เก็บหัวใจ</button>
      <button class="btn" onclick="openBox('match')">🧩<br>จับคู่หัวใจ</button>
      <button class="btn" onclick="openBox('quiz')">💕<br>ตอบคำถาม</button>
      <button class="btn" onclick="openBox('wish')">🌠<br>ขอพรด้วยกัน</button>
      <button class="btn" onclick="openBox('message')">💌<br>ฝากข้อความ</button>
      <button class="btn" onclick="openBox('ending')">🎆<br>ดูฉากจบ</button>
    </div>
  </section>

  <section class="panel">
    <h2>🎵 เพลงและเสียงในโลกของเรา</h2>
    <p id="musicStatus">เพลงบรรเลงน่ารัก ๆ สร้างจากเสียงในเกม</p>
    <div class="actionrow">
      <button class="btn pink" onclick="toggleMusic()" id="musicButton">▶ เปิดเพลง</button>
      <button class="btn" onclick="soundEffect()">🔔 ทดลองเสียง</button>
    </div>
    <p class="small">หมายเหตุ: เพลงเป็นทำนองสังเคราะห์ในเกม ไม่ใช่เพลงลิขสิทธิ์</p>
  </section>

  <section class="panel">
    <h2>📜 สมุดบันทึกความรัก</h2>
    <p>ตั้งแต่วันที่ 27 พฤษภาคม 2019 ทุกวันคืออีกหนึ่งหน้าของเรื่องราวเรา</p>
    <div class="actionrow">
      <button class="btn pink" onclick="openBox('album')">เปิดอัลบั้มความทรงจำ</button>
      <button class="btn" onclick="openBox('ending')">ไปยังตอนจบ</button>
    </div>
  </section>
</main>

<footer>MADE WITH LOVE ♡ FOREVER & ALWAYS</footer>

<div class="modal" id="modal" onclick="if(event.target===this)closeBox()">
  <div class="dialog">
    <div id="modalContent"></div>
    <div class="actionrow">
      <button class="btn pink" onclick="closeBox()">กลับสู่โลกของเรา ♡</button>
    </div>
  </div>
</div>

<script>
const $=id=>document.getElementById(id);
let score=0, memories=0, musicOn=false, audioCtx=null, melodyTimer=null;
let matchCards=[], firstCard=null, lockMatch=false, matches=0;

const photos=[
 "IMG_1709.jpeg","IMG_0951.jpeg","IMG_0953.jpeg",
 "IMG_0956.jpeg","IMG_0957.jpeg"
];

const messages={
 love:[
 "เค้ารักเธอเพราะเธอเป็นเธอ ไม่ต้องสมบูรณ์แบบก็ได้ 💗",
 "เธอทำให้วันธรรมดาของเค้ากลายเป็นวันที่พิเศษ",
 "ขอบคุณที่เป็นทั้งรอยยิ้มและความสบายใจของเค้า",
 "ไม่ว่าจะวันดีหรือวันเหนื่อย เค้าก็ยังอยากมีเธออยู่ข้าง ๆ"
 ],
 miss:[
 "ถ้าตอนนี้อยู่ใกล้กัน เค้าอยากกอดเธอมากที่สุด",
 "ระยะทางอาจทำให้เราอยู่ไกล แต่ไม่ได้ทำให้เค้ารักเธอน้อยลง",
 "คิดถึงเสียงหัวเราะและทุกช่วงเวลาของเรา",
 "ส่งกอดผ่านหน้าจอไปให้หนึ่งทีนะ 🫂"
 ],
 cheer:[
 "วันนี้เหนื่อยก็พักก่อนได้นะ เค้าอยู่ตรงนี้เสมอ",
 "เธอเก่งมากแล้ว ไม่ต้องเก่งตลอดเวลาก็ได้",
 "ค่อย ๆ ทำไปทีละอย่างนะ เค้าเชื่อในตัวเธอ",
 "อย่าลืมดูแลหัวใจตัวเองด้วยนะคนเก่ง 🌷"
 ],
 promise:[
 "เค้าจะตั้งใจฟังเธอให้มากขึ้น",
 "เราจะค่อย ๆ เรียนรู้และเติบโตไปด้วยกัน",
 "เค้าจะไม่ลืมใส่ใจเรื่องเล็ก ๆ ของเรา",
 "ไม่ว่าวันไหน เค้าก็อยากจับมือเธอไว้"
 ],
 future:[
 "อยากมีบ้านเล็ก ๆ ที่มีเสียงหัวเราะของเราสองคน",
 "อยากไปเที่ยวและเก็บความทรงจำใหม่ ๆ ด้วยกัน",
 "อยากแก่ไปพร้อมกับเธอ",
 "ขอให้ทุกปีต่อจากนี้ยังมีคำว่าเรา"
 ],
 random:[
 "เธอคือคนโปรดของเค้า 💗",
 "ขอบคุณที่เลือกเดินมาด้วยกันนะ",
 "วันนี้เค้าก็ยังตกหลุมรักเธออีกแล้ว",
 "มีเธออยู่ในวันธรรมดาก็ดีมากแล้ว",
 "รักนะ พูดได้ทุกวันไม่มีเบื่อ",
 "ขอจับมือแบบนี้ไปนาน ๆ เลย"
 ]
};

function updateStats(){
 $("score").textContent=score;
 $("memories").textContent=memories;
 const start=new Date("2019-05-27T00:00:00");
 const today=new Date();
 $("days").textContent=Math.max(0,Math.floor((today-start)/86400000));
}
updateStats();

function openBox(type){
 const c=$("modalContent");
 let html="";
 if(messages[type]){
   const arr=messages[type];
   const msg=arr[Math.floor(Math.random()*arr.length)];
   html=`<h2>💗 ข้อความจากเค้า</h2><div class="big">💌</div><p>${msg}</p>
   <button class="btn pink" onclick="openBox('${type}')">อ่านข้อความใหม่อีกอัน ↻</button>`;
 }
 else if(type==="letter"){
   html=`<h2>จดหมายถึงเธอ 💌</h2>
   <div class="big">💗</div>
   <p>ถึงเธอคนพิเศษของเค้า</p>
   <p>ขอบคุณที่เข้ามาเป็นส่วนหนึ่งในชีวิต ขอบคุณทุกเสียงหัวเราะ ทุกการดูแล และทุกช่วงเวลาที่เราได้มีกัน</p>
   <p>เค้าอาจไม่ได้ทำทุกอย่างได้ดีเสมอไป แต่เค้าอยากเรียนรู้ที่จะรักเธอให้ดีขึ้นในทุก ๆ วัน</p>
   <p><b>เค้ารักเธอนะ ♡</b></p><p>27 MAY 2019 — FOREVER</p>`;
 }
 else if(type==="gift"){
   const gifts=["วันนี้มีคนรักเธอมาก ๆ อยู่หนึ่งคนนะ 💗","ขอให้เธอยิ้มเยอะ ๆ ในทุกวัน 🌷","ของขวัญชิ้นนี้คือกอดหนึ่งทีจากเค้า 🫂","เธอคือของขวัญที่ดีที่สุดของเค้า 🎀","รับหัวใจจากเค้าไปเลยหนึ่งดวง 💝"];
   const g=gifts[Math.floor(Math.random()*gifts.length)];
   html=`<h2>🎁 กล่องของขวัญลับ</h2><button class="btn gold" onclick="openBox('gift')"><div class="big">🎁</div>เปิดกล่องอีกครั้ง</button><p>${g}</p>`;
   score++;updateStats();
 }
 else if(type==="album"){
   html=`<h2>📷 อัลบั้มความทรงจำของเรา</h2><p>แตะรูปเพื่อดูภาพใหญ่</p><div class="photo-grid">
   ${photos.map((p,i)=>`<img src="${p}" alt="ความทรงจำ ${i+1}" onclick="showPhoto('${p}',${i})" onerror="this.alt='ไม่พบไฟล์ ${p}'">`).join("")}
   </div>`;
 }
 else if(type==="heartgame"){
   html=`<h2>💖 ตามหาและเก็บหัวใจ</h2><p>แตะหัวใจให้ได้มากที่สุด! ไม่จำกัดเวลา</p>
   <div class="heartfield">${Array.from({length:12},(_,i)=>`<button class="heart" onclick="collectHeart(this)">♡</button>`).join("")}</div>
   <p id="gameScore">เก็บหัวใจได้ 0 ดวง</p>
   <button class="btn" onclick="openBox('heartgame')">เริ่มรอบใหม่ ↻</button>
   <button class="btn pink" onclick="openBox('gift')">ข้ามไปดูของขวัญ →</button>`;
 }
 else if(type==="match"){
   startMatch();
   html=`<h2>🧩 เกมจับคู่หัวใจ</h2><p>แตะการ์ดสองใบที่เหมือนกัน จับคู่ให้ครบ</p>
   <div class="heartfield" id="matchBoard">${matchCards.map((x,i)=>`<button class="heart" id="mc${i}" onclick="flipCard(${i})">❔</button>`).join("")}</div>
   <p id="matchStatus">จับคู่แล้ว 0 / 6</p>
   <button class="btn" onclick="openBox('match')">เริ่มใหม่ ↻</button>
   <button class="btn pink" onclick="openBox('quiz')">ข้ามกิจกรรม →</button>`;
 }
 else if(type==="quiz"){
   html=`<h2>💕 คำถามจากหัวใจ</h2><p>ถ้าวันหนึ่งเราเหนื่อยจากทุกอย่าง สิ่งที่อยากทำที่สุดคืออะไร?</p>
   ${["กอดกันเงียบ ๆ 🫂","ออกไปกินของอร่อย 🍰","ดูหนังด้วยกัน 🎬","คุยกันจนหลับ 💗"].map(x=>`<button class="btn choice" onclick="quizAnswer('${x}')">${x}</button>`).join("")}
   <p class="small">ไม่มีคำตอบผิด เลือกสิ่งที่เธอชอบได้เลย</p>
   <button class="btn pink" onclick="openBox('wish')">ข้ามคำถาม →</button>`;
 }
 else if(type==="wish"){
   html=`<h2>🌠 อธิษฐานด้วยกัน</h2><div class="big">🌟</div>
   <p>หลับตาแล้วนึกถึงสิ่งดี ๆ ที่อยากให้เกิดขึ้นกับเราสองคน</p>
   <button class="btn gold" onclick="score++;updateStats();this.textContent='พรของเราถูกส่งไปแล้ว 💗';this.disabled=true">ส่งคำอธิษฐาน ✨</button>
   <button class="btn pink" onclick="openBox('ending')">ข้ามไปฉากจบ →</button>`;
 }
 else if(type==="message"){
   html=`<h2>💌 ฝากข้อความถึงเค้า</h2><p>พิมพ์ข้อความน่ารัก ๆ ไว้ในหน้านี้ได้เลย</p>
   <input id="noteInput" placeholder="อยากบอกอะไรเค้า..." style="width:100%">
   <button class="btn pink" onclick="saveNote()">ส่งข้อความ</button><p id="noteResult"></p>`;
 }
 else if(type==="ending"){
   html=`<h2>🎆 YOU ARE MY FOREVER ♡</h2>
   <div class="big">💑 💗 🎆</div>
   <p>เธอเล่นมาถึงช่วงเวลาพิเศษแล้ว</p>
   <p><b>เค้ารักเธอที่สุดเลย</b></p>
   <p>ขอบคุณที่เป็นเรื่องราวที่สวยงามในชีวิตเค้า</p>
   <p>ตั้งแต่ 27 MAY 2019 และต่อจากนี้ไป</p>
   <div class="big">💖✨💖✨💖</div>
   <button class="btn gold" onclick="openBox('letter')">อ่านจดหมายรักอีกครั้ง 💌</button>
   <button class="btn" onclick="openBox('album')">ย้อนดูความทรงจำ 📷</button>`;
 }
 c.innerHTML=html;
 $("modal").classList.add("show");
 if(type==="album")memories=5;
 updateStats();
}
function closeBox(){$("modal").classList.remove("show")}
function showPhoto(file,i){
 $("modalContent").innerHTML=`<h2>ความทรงจำที่ ${i+1} 💗</h2>
 <img src="${file}" style="width:100%;max-height:65vh;object-fit:contain;border-radius:12px">
 <p>อีกหนึ่งช่วงเวลาที่เค้าอยากเก็บไว้เสมอ</p>
 <button class="btn" onclick="openBox('album')">กลับไปอัลบั้ม</button>`;
}
function collectHeart(btn){
 if(btn.disabled)return;
 btn.disabled=true;btn.textContent="💖";score++;updateStats();
 let n=document.querySelectorAll(".heart:disabled").length;
 const p=$("gameScore");if(p)p.textContent="เก็บหัวใจได้ "+n+" ดวง";
 soundEffect();
}
function startMatch(){
 const icons=["💗","🌸","🎀","💌","⭐","🧸"];
 matchCards=[...icons,...icons].sort(()=>Math.random()-.5);
 firstCard=null;lockMatch=false;matches=0;
}
function flipCard(i){
 if(lockMatch)return;
 const btn=$("mc"+i);
 if(!btn||btn.disabled||btn.textContent!=="❔")return;
 btn.textContent=matchCards[i];
 if(firstCard===null){firstCard=i;return}
 lockMatch=true;
 const a=firstCard,b=i;firstCard=null;
 if(matchCards[a]===matchCards[b]){
   $("mc"+a).disabled=true;$("mc"+b).disabled=true;
   matches++;score+=2;updateStats();
   $("matchStatus").textContent="จับคู่แล้ว "+matches+" / 6";
   lockMatch=false;
   if(matches===6)$("matchStatus").textContent="เก่งมาก! จับคู่ครบแล้ว 💗";
 }else{
   setTimeout(()=>{$("mc"+a).textContent="❔";$("mc"+b).textContent="❔";lockMatch=false},750);
 }
}
function quizAnswer(answer){
 score++;updateStats();
 $("modalContent").innerHTML=`<h2>💗 คำตอบน่ารักมาก</h2><div class="big">🥰</div><p>เธอเลือก: ${answer}</p><p>ไม่มีคำตอบไหนผิดเลย ขอแค่เราได้ใช้เวลาด้วยกันก็พอ</p><button class="btn pink" onclick="openBox('ending')">ไปฉากจบ →</button>`;
}
function saveNote(){
 const v=$("noteInput").value.trim();
 $("noteResult").textContent=v?"ส่งข้อความจากหัวใจแล้ว 💗: "+v:"ลองพิมพ์ข้อความก่อนนะ";
}
let melodyStep=0;
function getAudio(){
 if(!audioCtx)audioCtx=new (window.AudioContext||window.webkitAudioContext)();
 if(audioCtx.state==="suspended")audioCtx.resume();
 return audioCtx;
}
function tone(freq,duration=.18,type="sine",volume=.045){
 const ctx=getAudio(),osc=ctx.createOscillator(),gain=ctx.createGain();
 osc.type=type;osc.frequency.value=freq;gain.gain.setValueAtTime(volume,ctx.currentTime);
 gain.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+duration);
 osc.connect(gain);gain.connect(ctx.destination);
 osc.start();osc.stop(ctx.currentTime+duration);
}
function soundEffect(){try{tone(660,.12);setTimeout(()=>tone(880,.18),100)}catch(e){}}
function toggleMusic(){
 if(musicOn){
   clearInterval(melodyTimer);musicOn=false;
   $("musicButton").textContent="▶ เปิดเพลง";
   $("musicStatus").textContent="ปิดเพลงแล้ว";
 }else{
   musicOn=true;getAudio();
   $("musicButton").textContent="⏸ ปิดเพลง";
   $("musicStatus").textContent="กำลังเล่นทำนองแห่งความรัก ♡";
   const notes=[523,659,784,659,587,698,880,698,523,659,784,1046,880,784,659,587];
   melodyTimer=setInterval(()=>{
     tone(notes[melodyStep%notes.length],.34,"sine",.025);
     melodyStep++;
   },390);
 }
}
</script>
</body>
</html>
