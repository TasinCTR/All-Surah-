
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quran Recitation</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#071b17;color:white;
 font-family:Arial,sans-serif;
}
header{
 padding:25px 18px;text-align:center;
 background:linear-gradient(135deg,#064e3b,#092c24);
 border-bottom:1px solid #24634d;
}
header h1{margin:5px;color:#e6c77b;font-size:27px}
header p{color:#c6d8ce}
.container{max-width:700px;margin:auto;padding:18px}
.player{
 background:#10372c;border:1px solid #28634c;
 border-radius:18px;padding:20px;margin-bottom:20px;
 text-align:center;
}
.arabic{font-size:34px;color:#e6c77b;margin:12px}
#playing{font-size:19px;font-weight:bold}
#sub{color:#b8cfc2;margin:8px}
audio{width:100%;margin-top:15px}
.controls{
 display:flex;justify-content:center;gap:12px;
 margin-top:15px;
}
button{
 border:0;border-radius:10px;padding:12px 18px;
 background:#d5b66b;color:#10251c;
 font-weight:bold;cursor:pointer;
}
button:active{transform:scale(.96)}
.search{
 width:100%;padding:14px;border-radius:10px;
 border:1px solid #527667;background:#102c23;
 color:white;font-size:16px;margin-bottom:15px;
}
.list{display:grid;gap:9px}
.surah{
 display:flex;align-items:center;justify-content:space-between;
 padding:14px;background:#102c23;
 border:1px solid #244c3c;border-radius:12px;
 cursor:pointer;
}
.surah.active{border-color:#e6c77b;background:#174b38}
.left{display:flex;align-items:center;gap:12px}
.num{
 width:35px;height:35px;border-radius:9px;
 display:grid;place-items:center;
 background:#20513e;color:#e6c77b;
}
.name{font-weight:bold}
.meaning{font-size:12px;color:#a9c4b5;margin-top:5px}
.arname{font-size:21px;color:#e6c77b}
footer{text-align:center;padding:25px;color:#9bb5a7}
</style>
</head>
<body>

<header>
 <div style="font-size:35px">☪</div>
 <h1>AL-QURAN</h1>
 <p>114 Surah • Quran Recitation</p>
</header>

<div class="container">

<div class="player">
 <div class="arabic">القرآن الكريم</div>
 <div id="playing">Select a Surah</div>
 <div id="sub">Mishary Rashid Alafasy</div>
 <audio id="audio" controls preload="none"></audio>
 <div class="controls">
  <button onclick="previous()">⏮ Previous</button>
  <button onclick="togglePlay()">▶ Play</button>
  <button onclick="next()">Next ⏭</button>
 </div>
 <p id="status" style="color:#c2d5c9;font-size:13px"></p>
</div>

<input class="search" id="search"
 placeholder="🔍 Search Surah..."
 oninput="render()">

<div class="list" id="list">
 <p>Loading Surahs...</p>
</div>
</div>

<footer>
 بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ
 <p>Quran Recitation Website</p>
</footer>

<script>
const names = [
"Al-Fatiha","Al-Baqarah","Aal-Imran","An-Nisa",
"Al-Maidah","Al-Anam","Al-Araf","Al-Anfal",
"At-Tawbah","Yunus","Hud","Yusuf","Ar-Rad",
"Ibrahim","Al-Hijr","An-Nahl","Al-Isra","Al-Kahf",
"Maryam","Ta-Ha","Al-Anbiya","Al-Hajj",
"Al-Muminun","An-Nur","Al-Furqan","Ash-Shuara",
"An-Naml","Al-Qasas","Al-Ankabut","Ar-Rum",
"Luqman","As-Sajdah","Al-Ahzab","Saba",
"Fatir","Ya-Sin","As-Saffat","Sad","Az-Zumar",
"Ghafir","Fussilat","Ash-Shura","Az-Zukhruf",
"Ad-Dukhan","Al-Jathiyah","Al-Ahqaf","Muhammad",
"Al-Fath","Al-Hujurat","Qaf","Adh-Dhariyat",
"At-Tur","An-Najm","Al-Qamar","Ar-Rahman",
"Al-Waqiah","Al-Hadid","Al-Mujadila","Al-Hashr",
"Al-Mumtahanah","As-Saff","Al-Jumuah",
"Al-Munafiqun","At-Taghabun","At-Talaq",
"At-Tahrim","Al-Mulk","Al-Qalam","Al-Haqqah",
"Al-Maarij","Nuh","Al-Jinn","Al-Muzzammil",
"Al-Muddaththir","Al-Qiyamah","Al-Insan",
"Al-Mursalat","An-Naba","An-Naziat","Abasa",
"At-Takwir","Al-Infitar","Al-Mutaffifin",
"Al-Inshiqaq","Al-Buruj","At-Tariq","Al-Ala",
"Al-Ghashiyah","Al-Fajr","Al-Balad","Ash-Shams",
"Al-Layl","Ad-Duha","Ash-Sharh","At-Tin",
"Al-Alaq","Al-Qadr","Al-Bayyinah","Az-Zalzalah",
"Al-Adiyat","Al-Qariah","At-Takathur",
"Al-Asr","Al-Humazah","Al-Fil","Quraysh",
"Al-Maun","Al-Kawthar","Al-Kafirun",
"An-Nasr","Al-Masad","Al-Ikhlas",
"Al-Falaq","An-Nas"
];

const arabic = [
"الْفَاتِحَة","الْبَقَرَة","آلِ عِمْرَان","النِّسَاء",
"الْمَائِدَة","الْأَنْعَام","الْأَعْرَاف","الْأَنْفَال",
"التَّوْبَة","يُونُس","هُود","يُوسُف","الرَّعْد",
"إِبْرَاهِيم","الْحِجْر","النَّحْل","الْإِسْرَاء","الْكَهْف",
"مَرْيَم","طه","الْأَنْبِيَاء","الْحَجّ","الْمُؤْمِنُون",
"النُّور","الْفُرْقَان","الشُّعَرَاء","النَّمْل","الْقَصَص",
"الْعَنْكَبُوت","الرُّوم","لُقْمَان","السَّجْدَة",
"الْأَحْزَاب","سَبَأ","فَاطِر","يس","الصَّافَّات",
"ص","الزُّمَر","غَافِر","فُصِّلَت","الشُّورَى",
"الزُّخْرُف","الدُّخَان","الْجَاثِيَة","الْأَحْقَاف",
"مُحَمَّد","الْفَتْح","الْحُجُرَات","ق","الذَّارِيَات",
"الطُّور","النَّجْم","الْقَمَر","الرَّحْمَٰن",
"الْوَاقِعَة","الْحَدِيد","الْمُجَادِلَة","الْحَشْر",
"الْمُمْتَحَنَة","الصَّفّ","الْجُمُعَة","الْمُنَافِقُون",
"التَّغَابُن","الطَّلَاق","التَّحْرِيم","الْمُلْك",
"الْقَلَم","الْحَاقَّة","الْمَعَارِج","نُوح","الْجِنّ",
"الْمُزَّمِّل","الْمُدَّثِّر","الْقِيَامَة","الْإِنْسَان",
"الْمُرْسَلَات","النَّبَأ","النَّازِعَات","عَبَسَ",
"التَّكْوِير","الْإِنْفِطَار","الْمُطَفِّفِين",
"الْإِنْشِقَاق","الْبُرُوج","الطَّارِق","الْأَعْلَى",
"الْغَاشِيَة","الْفَجْر","الْبَلَد","الشَّمْس",
"اللَّيْل","الضُّحَى","الشَّرْح","التِّين",
"الْعَلَق","الْقَدْر","الْبَيِّنَة","الزَّلْزَلَة",
"الْعَادِيَات","الْقَارِعَة","التَّكَاثُر",
"الْعَصْر","الْهُمَزَة","الْفِيل","قُرَيْش",
"الْمَاعُون","الْكَوْثَر","الْكَافِرُون",
"النَّصْر","الْمَسَد","الْإِخْلَاص",
"الْفَلَق","النَّاس"
];

let current = -1;
const audio = document.getElementById("audio");

function render(){
 const query=document.getElementById("search").value.toLowerCase();
 document.getElementById("list").innerHTML="";
 names.forEach((name,i)=>{
  if(!name.toLowerCase().includes(query) &&
     !arabic[i].includes(query) &&
     !String(i+1).includes(query)) return;

  const item=document.createElement("div");
  item.className="surah"+(current===i?" active":"");
  item.innerHTML=`
   <div class="left">
    <div class="num">${i+1}</div>
    <div>
     <div class="name">${name}</div>
     <div class="meaning">Surah ${i+1} of 114</div>
    </div>
   </div>
   <div class="arname" dir="rtl">${arabic[i]}</div>`;
  item.onclick=()=>play(i);
  document.getElementById("list").appendChild(item);
 });
}

function play(i){
 if(i<0 || i>=114)return;
 current=i;
 audio.src=`https://cdn.islamic.network/quran/audio-surah/128/ar.alafasy/${i+1}.mp3`;
 document.getElementById("playing").textContent=
 (i+1)+". "+names[i];
 document.getElementById("status").textContent="Loading recitation...";
 render();
 audio.play().then(()=>{
  document.getElementById("status").textContent="Now Playing";
 }).catch(()=>{
  document.getElementById("status").textContent=
  "Tap Play to start recitation.";
 });
}

function togglePlay(){
 if(current===-1){play(0);return;}
 if(audio.paused) audio.play();
 else audio.pause();
}

function next(){if(current<113)play(current+1);}
function previous(){if(current>0)play(current-1);}

audio.addEventListener("ended",()=>{
 if(current<113)play(current+1);
 else document.getElementById("status").textContent="All Surahs completed.";
});

audio.addEventListener("error",()=>{
 document.getElementById("status").textContent=
 "Audio unavailable. Check your internet connection.";
});

render();
</script>
</body>
</html>
