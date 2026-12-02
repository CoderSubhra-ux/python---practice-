<!DOCTYPE html>
<html lang="en">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SleepOff - Auto Power Off</title>
<style>
  *{box-sizing:border-box}
  body{margin:0;font-family:'Segoe UI',sans-serif;background:#0a0a12;color:#fff;padding:16px;padding-bottom:90px}
  .top{display:flex;justify-content:space-between;align-items:center}
  .logo{font-size:22px;font-weight:900} .logo span{color:#FFCC00}
  select{ background:#1e1e2e;color:#fff;border:1px solid #333;padding:8px 12px;border-radius:20px;font-size:14px}
  .card{background:#161624;border:1px solid #26263a;border-radius:20px;padding:18px;margin-top:16px}
  .card h3{margin:0 0 12px 0;font-size:16px;color:#ccc}
  .phones{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px}
  .phone-btn{background:#1e1e2e;color:#fff;border:1px solid #333;padding:14px 5px;border-radius:14px;font-size:14px;cursor:pointer}
  .phone-btn.active{background:#FFCC00;color:#000;font-weight:700;border-color:#FFCC00}
  #phoneMsg{background:#1a2a1a;border:1px solid #2e5a2e;color:#aaffaa;padding:12px;border-radius:12px;font-size:14px;margin-top:12px;min-height:40px}
  .time-inputs{display:flex;gap:10px;align-items:center;justify-content:center}
  .time-box{text-align:center}
  .time-box input{width:90px;background:#0a0a12;color:#FFCC00;border:2px solid #333;border-radius:14px;padding:12px;font-size:28px;text-align:center;font-weight:900}
  .time-box label{font-size:12px;color:#888}
  .quick{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-top:12px}
  .quick button{background:#222;color:#fff;border:1px solid #333;padding:8px 14px;border-radius:20px}
  #timeDisplay{font-size:64px;font-weight:900;text-align:center;margin:18px 0 5px;letter-spacing:2px}
  #startBtn{width:100%;background:#FFCC00;color:#000;font-size:18px;font-weight:900;padding:16px;border:none;border-radius:16px;margin-top:10px}
  #cancelBtn{width:100%;background:#ff3b30;color:#fff;font-size:18px;font-weight:900;padding:16px;border:none;border-radius:16px;margin-top:10px;display:none}
  #msg{text-align:center;color:#888;font-size:13px;margin-top:10px}
  .info{font-size:12px;color:#888;text-align:center;margin-top:8px}
  #blackScreen{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:#000;z-index:999;text-align:center;padding-top:30%;padding-left:20px;padding-right:20px}
  /* BANNER AD - Neeche chipka hua patla ad */
  .banner-ad{position:fixed;bottom:0;left:0;width:100%;height:60px;background:#1e1e2e;border-top:1px solid #333;display:flex;align-items:center;justify-content:center;z-index:1000;color:#888;font-size:12px;text-align:center}
  .banner-ad b{color:#fff}
  /* INTERSTITIAL AD - Bada wala ad */
  #interAd{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:#000;z-index:2000;text-align:center;padding:20px}
  #interAd .ad-box{background:#222;border-radius:16px;padding:30px 15px;margin-top:40px}
  #interAd .close-btn{background:#FFCC00;color:#000;font-weight:900;padding:12px 30px;border:none;border-radius:12px;font-size:16px;margin-top:20px}
  #interAd .count{color:#FFCC00;font-size:14px}
</style>
</head>
<body>

<div class="top">
  <div class="logo">Sleep<span>Off</span> 😴</div>
  <select id="langSelect" onchange="changeLang(this.value)">
    <option value="en">English</option>
    <option value="hi">हिन्दी</option>
    <option value="hinglish">Hinglish</option>
  </select>
</div>

<div class="card">
  <h3 id="t1">1. Select Your Phone</h3>
  <div class="phones">
    <button class="phone-btn" onclick="selectPhone('VIVO',this)">Vivo</button>
    <button class="phone-btn" onclick="selectPhone('OPPO',this)">Oppo</button>
    <button class="phone-btn" onclick="selectPhone('REALME',this)">Realme</button>
    <button class="phone-btn" onclick="selectPhone('SAMSUNG',this)">Samsung</button>
    <button class="phone-btn" onclick="selectPhone('REDMI',this)">Redmi</button>
    <button class="phone-btn" onclick="selectPhone('MOTOROLA',this)">Motorola</button>
  </div>
  <div id="phoneMsg">Please select your phone first.</div>
</div>

<div class="card">
  <h3 id="t2">2. Set Timer - As You Want</h3>
  <div class="time-inputs">
    <div class="time-box"><input type="number" id="hourInput" value="0" min="0" max="12" oninput="updateDisplay()"><br><label id="lHour">HOURS</label></div>
    <div style="font-size:30px;font-weight:900">:</div>
    <div class="time-box"><input type="number" id="minInput" value="15" min="0" max="59" oninput="updateDisplay()"><br><label id="lMin">MINUTES</label></div>
  </div>
  <div class="quick">
    <button onclick="setQuick(0,15)">15 Min</button>
    <button onclick="setQuick(0,30)">30 Min</button>
    <button onclick="setQuick(1,0)">1 Hour</button>
    <button onclick="setQuick(2,0)">2 Hours</button>
    <button onclick="setQuick(2,1)">2 Hr 1 Min</button>
  </div>
  <div id="timeDisplay">00:15:00</div>
  <button id="startBtn" onclick="showInterAd()">START TIMER</button>
  <button id="cancelBtn" onclick="cancelTimer()">CANCEL TIMER ❌</button>
  <div id="msg"></div>
  <div class="info" id="t3">Works on any app - YouTube, Spotify, Reels, All Apps</div>
</div>

<!-- BANNER AD - Hamesha neeche dikhega -->
<div class="banner-ad">
  <div>📢 <b>AD</b> - Banner Ad Here<br>Your Ad Will Show Here Always</div>
</div>

<!-- INTERSTITIAL AD - START dabate hi aayega -->
<div id="interAd">
  <div style="text-align:right;color:#888" id="adTimer">Ad closes in 5s...</div>
  <div class="ad-box">
    <h2 style="color:#FFCC00">🔥 Special Offer!</h2>
    <p style="font-size:18px">This is Interstitial Ad Demo</p>
    <p style="color:#aaa;font-size:13px">In Real App, Google AdMob Ad will show here<br>5 / 10 / 20 / 25 Seconds</p>
    <p style="font-size:30px">📱 🎁 💰</p>
  </div>
  <button class="close-btn" id="closeAdBtn" onclick="closeInterAd()" disabled>Please Wait...</button>
  <p style="font-size:11px;color:#666;margin-top:10px">Close Ad to Start Timer</p>
</div>

<div id="blackScreen" onclick="this.style.display='none'">
  <h2>Done! ✅</h2>
  <p>1. Music / Video Stopped</p>
  <p>2. Data + WiFi OFF</p>
  <p>3. Phone Powering OFF...</p>
  <p style="font-size:12px;color:#888;margin-top:20px">(This is Demo in Website, In App phone will really turn OFF)<br>Tap to go back</p>
</div>

<script>
let selectedPhone = "";
let timerInterval;
let totalSec = 15*60;

const LANG = {
  en: { t1:"1. Select Your Phone", t2:"2. Set Timer - As You Want", t3:"Works on any app - YouTube, Spotify, Reels, All Apps", lHour:"HOURS", lMin:"MINUTES", start:"START TIMER", selectFirst:"Please select your phone first.", phoneMsg:{'VIVO':'For Vivo: Please turn ON Auto-start for SleepOff.','OPPO':'For Oppo: Please turn OFF Battery Optimization for SleepOff.','REALME':'For Realme: Please turn OFF Battery Optimization for SleepOff.','SAMSUNG':'For Samsung: No extra setting needed. Easiest phone.','REDMI':'For Redmi: Please set Battery to "No Restrictions" in MIUI, otherwise timer will stop.','MOTOROLA':'For Motorola: No extra setting needed.'}, running:"Timer running for", alertSelect:"Please select your phone first!" },
  hi: { t1:"1. Apna Phone Chune", t2:"2. Timer Set Kare - Jaise Chahiye", t3:"Sabhi App par kaam karega - YouTube, Spotify, Reels, Sabhi Apps", lHour:"GHANTE", lMin:"MINUTE", start:"TIMER START KARE", selectFirst:"Pehle apna phone chune.", phoneMsg:{'VIVO':'Vivo ke liye: SleepOff ke liye Auto-start ON kare.','OPPO':'Oppo ke liye: SleepOff ke liye Battery Optimization OFF kare.','REALME':'Realme ke liye: Battery Optimization OFF kare.','SAMSUNG':'Samsung ke liye: Koi extra setting nahi chahiye. Sabse aasan hai.','REDMI':'Redmi ke liye: MIUI me Battery ko "No Restrictions" par rakhe, warna timer ruk jayega.','MOTOROLA':'Motorola ke liye: Koi extra setting nahi chahiye.'}, running:"Timer chal raha hai", alertSelect:"Pehle apna phone chune!" },
  hinglish: { t1:"1. Apna Phone Select Karo", t2:"2. Timer Set Karo - Jaise Mann Kare", t3:"Sabhi App pe chalega - YouTube, Spotify, Reels, Sabhi Apps", lHour:"HOURS", lMin:"MINUTES", start:"START TIMER", selectFirst:"Pehle apna phone select karo.", phoneMsg:{'VIVO':'Vivo ke liye: SleepOff ke liye Auto-start ON karna padega.','OPPO':'Oppo ke liye: Battery Optimization OFF karna padega.','REALME':'Realme ke liye: Battery Optimization OFF karna padega.','SAMSUNG':'Samsung ke liye: Koi extra setting nahi chahiye, sabse easy hai.','REDMI':'Redmi ke liye: MIUI me "No Restrictions" ON karna padega, warna timer ruk jayega.','MOTOROLA':'Motorola ke liye: Koi extra setting nahi chahiye.'}, running:"Timer chal raha hai", alertSelect:"Pehle apna phone select karo bhai!" }
};
let curLang = 'en';
function changeLang(l){ curLang=l; let d=LANG[l]; document.getElementById('t1').innerText=d.t1; document.getElementById('t2').innerText=d.t2; document.getElementById('t3').innerText=d.t3; document.getElementById('lHour').innerText=d.lHour; document.getElementById('lMin').innerText=d.lMin; document.getElementById('startBtn').innerText=d.start; if(selectedPhone) document.getElementById('phoneMsg').innerText=d.phoneMsg[selectedPhone]; else document.getElementById('phoneMsg').innerText=d.selectFirst; }
function selectPhone(phone,btn){ selectedPhone=phone; document.querySelectorAll('.phone-btn').forEach(b=>b.classList.remove('active')); btn.classList.add('active'); document.getElementById('phoneMsg').innerText=LANG[curLang].phoneMsg[phone]; }
function setQuick(h,m){ document.getElementById('hourInput').value=h; document.getElementById('minInput').value=m; updateDisplay(); }
function updateDisplay(){ let h=parseInt(document.getElementById('hourInput').value)||0; let m=parseInt(document.getElementById('minInput').value)||0; totalSec=h*3600+m*60; let hh=h<10?"0"+h:h; let mm=m<10?"0"+m:m; document.getElementById('timeDisplay').innerHTML=hh+":"+mm+":00"; }

// --- AD + TIMER LOGIC ---
function showInterAd(){
  if(selectedPhone==""){ alert(LANG[curLang].alertSelect); return; }
  updateDisplay();
  if(totalSec<=0){ alert("Please set time"); return; }
  // Bada Ad dikhao
  document.getElementById('interAd').style.display='block';
  let c=5;
  document.getElementById('closeAdBtn').disabled=true;
  document.getElementById('closeAdBtn').innerText="Please Wait...";
  document.getElementById('adTimer').innerText="Ad closes in "+c+"s...";
  let adCount=setInterval(()=>{
    c--;
    if(c>0){ document.getElementById('adTimer').innerText="Ad closes in "+c+"s..."; }
    else{ clearInterval(adCount); document.getElementById('adTimer').innerText="You can close now"; document.getElementById('closeAdBtn').disabled=false; document.getElementById('closeAdBtn').innerText="CLOSE AD ✖"; }
  },1000);
}
function closeInterAd(){
  document.getElementById('interAd').style.display='none';
  startTimerReal(); // Ad band hote hi Timer Start
}
function startTimerReal(){
  let h=Math.floor(totalSec/3600); let m=Math.floor((totalSec%3600)/60);
  document.getElementById('msg').innerText=LANG[curLang].running+" "+selectedPhone+" - "+h+" Hr "+m+" Min";
  document.getElementById('startBtn').style.display='none';
  document.getElementById('cancelBtn').style.display='block';
  // Input lock kar do taaki beech me time na badle
  document.getElementById('hourInput').disabled=true;
  document.getElementById('minInput').disabled=true;
  clearInterval(timerInterval);
  let left=totalSec;
  timerInterval=setInterval(()=>{
    left--;
    let hh=Math.floor(left/3600); let mm=Math.floor((left%3600)/60); let ss=left%60;
    document.getElementById('timeDisplay').innerHTML=(hh<10?"0"+hh:hh)+":"+(mm<10?"0"+mm:mm)+":"+(ss<10?"0"+ss:ss);
    if(left<=0){ clearInterval(timerInterval); timerKhatam(); }
  },1000);
}
function cancelTimer(){
  clearInterval(timerInterval);
  document.getElementById('startBtn').style.display='block';
  document.getElementById('cancelBtn').style.display='none';
  document.getElementById('hourInput').disabled=false;
  document.getElementById('minInput').disabled=false;
  document.getElementById('msg').innerText="Timer Cancelled. Set time again.";
  updateDisplay();
}
function timerKhatam(){
  document.getElementById('blackScreen').style.display='block';
  document.getElementById('msg').innerText="Done! Data OFF + Phone OFF";
  document.getElementById('startBtn').style.display='block';
  document.getElementById('cancelBtn').style.display='none';
  document.getElementById('hourInput').disabled=false;
  document.getElementById('minInput').disabled=false;
}
</script>
</body>
</html>
