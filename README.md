<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Happy New Year Eshal Fatima ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Great+Vibes&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:'Poppins',sans-serif;
background:#090510;
color:white;
overflow-x:hidden;
}

:root{
--pink:#ff75b9;
--purple:#a855f7;
--gold:#ffd782;
}

body::before{
content:"";
position:fixed;
inset:0;
background:
radial-gradient(circle at 20% 20%,#571b5055,transparent 40%),
radial-gradient(circle at 80% 80%,#702c8055,transparent 40%);
z-index:-1;
}

button{
cursor:pointer;
font-family:inherit;
}

/* FLOATING HEARTS */

.heart{
position:fixed;
bottom:-30px;
color:#ff73b9;
animation:floatUp 8s linear forwards;
pointer-events:none;
z-index:10;
}

@keyframes floatUp{
to{
transform:translateY(-110vh) rotate(360deg);
opacity:0;
}
}

/* LOCK SCREEN */

#lockScreen{
min-height:100vh;
display:flex;
align-items:center;
justify-content:center;
padding:20px;
text-align:center;
}

.lock-box{
width:100%;
max-width:430px;
padding:35px 25px;
border:1px solid #ff83c855;
border-radius:25px;
background:#180d24ed;
box-shadow:0 0 40px #ff55b533;
}

.lock-icon{
font-size:55px;
}

.lock-box h1{
font-family:'Great Vibes',cursive;
font-size:53px;
color:var(--pink);
margin:15px 0;
}

.lock-box h2{
font-size:20px;
color:var(--gold);
margin-bottom:15px;
}

.lock-box p{
color:#e6d6eb;
line-height:1.8;
font-size:14px;
}

.code-display{
margin:22px 0;
padding:13px;
border:1px dashed var(--gold);
border-radius:12px;
color:var(--gold);
}

input{
width:100%;
padding:14px;
margin:12px 0;
background:#0c0715;
border:1px solid #c16cff;
border-radius:10px;
color:white;
font-size:18px;
text-align:center;
letter-spacing:5px;
outline:none;
}

.main-btn{
padding:14px 25px;
border:none;
border-radius:30px;
color:white;
font-weight:600;
font-size:14px;
background:linear-gradient(100deg,#e94b9b,#9145ed);
box-shadow:0 0 20px #df51bb55;
transition:.3s;
}

.main-btn:hover{
transform:translateY(-3px);
box-shadow:0 0 30px #ed63c9;
}

.lock-box .main-btn{
width:100%;
}

#error{
color:#ff8eae;
margin-top:10px;
font-size:13px;
}

/* MAIN CONTENT */

#mainContent{
display:none;
animation:appear 1.5s ease;
}

@keyframes appear{
from{
opacity:0;
transform:translateY(25px);
}
to{
opacity:1;
transform:translateY(0);
}
}

/* HERO */

.hero{
min-height:95vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:30px 20px;
}

.hero img{
width:175px;
height:175px;
object-fit:cover;
border-radius:50%;
border:3px solid var(--pink);
box-shadow:0 0 35px #ff73b988;
margin-bottom:25px;
}

.hero .small{
letter-spacing:3px;
color:var(--gold);
font-size:11px;
}

.hero h1{
font-family:'Great Vibes',cursive;
font-size:clamp(55px,12vw,85px);
color:#ff8bc6;
text-shadow:0 0 25px #ff63b988;
margin:15px 0;
}

.hero h2{
font-family:'Great Vibes',cursive;
font-size:45px;
color:var(--gold);
}

.hero p{
color:#d8c6dc;
margin-top:15px;
line-height:1.9;
}

.scroll-btn{
margin-top:30px;
}

/* SECTIONS */

section{
padding:65px 20px;
max-width:900px;
margin:auto;
text-align:center;
}

.section-title{
font-family:'Great Vibes',cursive;
font-size:55px;
color:var(--pink);
margin-bottom:25px;
}

.subtitle{
color:var(--gold);
letter-spacing:2px;
font-size:11px;
margin-bottom:10px;
}

/* GALLERY */

.gallery{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:15px;
}

.gallery img{
width:100%;
height:220px;
object-fit:cover;
border-radius:17px;
border:1px solid #ff8bcb66;
transition:.4s;
}

.gallery img:hover{
transform:scale(1.04);
box-shadow:0 0 25px #ff70b966;
}

/* MESSAGE */

.message-card{
background:linear-gradient(145deg,#25102f,#140c22);
padding:30px 23px;
border:1px solid #ff8bc955;
border-radius:22px;
box-shadow:0 0 30px #a33a8730;
text-align:left;
}

.message-card p{
font-size:14px;
line-height:2;
color:#f0dfed;
margin-bottom:19px;
}

.highlight{
color:#ff94ca;
font-weight:600;
}

/* SIGNATURE */

.signature{
text-align:center;
margin-top:40px;
}

.signature h2{
font-family:'Great Vibes',cursive;
font-size:55px;
color:var(--gold);
}

.signature p{
color:#ff91ca;
letter-spacing:3px;
margin-top:10px;
}

/* FINAL */

.final{
padding:85px 20px;
text-align:center;
}

.final h1{
font-family:'Great Vibes',cursive;
font-size:65px;
color:var(--pink);
}

.final p{
margin-top:20px;
color:#e6d5e8;
line-height:2;
}

footer{
text-align:center;
padding:25px;
border-top:1px solid #ffffff18;
color:#c3a9cb;
font-size:12px;
}

footer span{
color:var(--pink);
}

@media(max-width:500px){

.gallery img{
height:165px;
}

.message-card{
padding:23px 17px;
}

.message-card p{
font-size:13px;
}

.section-title{
font-size:46px;
}

}
</style>
</head>

<body>

<!-- UNLOCK SCREEN -->

<div id="lockScreen">

<div class="lock-box">

<div class="lock-icon">🔐</div>

<h1>A Little Surprise</h1>

<h2>For Eshal Fatima ❤️</h2>

<p>
Someone has created something special
just to bring a beautiful smile to your face.
</p>

<div class="code-display">
Unlock Code: <b>2027</b>
</div>

<input
type="password"
id="password"
placeholder="Enter Code"
maxlength="4"
>

<button class="main-btn" onclick="unlock()">
Open Your Surprise ❤️
</button>

<div id="error"></div>

</div>
</div>


<!-- MAIN WEBSITE -->

<div id="mainContent">

<!-- HERO -->

<div class="hero">

<img
src="https://images.unsplash.com/photo-1513151233558-d860c5398176?w=500"
alt="New Year Celebration"
>

<div class="small">
A SPECIAL WISH FOR SOMEONE SPECIAL
</div>

<h1>Happy New Year</h1>

<h2>Eshal Fatima ❤️</h2>

<p>
A new beginning, beautiful memories
and endless reasons to smile. 🌸
</p>

<button
class="main-btn scroll-btn"
onclick="document.getElementById('gallery').scrollIntoView({behavior:'smooth'})"
>
Discover Your Surprise ↓
</button>

</div>


<!-- GALLERY -->

<section id="gallery">

<div class="subtitle">A LITTLE COLLECTION OF BEAUTY</div>

<h2 class="section-title">
Beautiful Moments 🌸
</h2>

<div class="gallery">

<img
src="https://images.unsplash.com/photo-1490750967868-88aa4486c946?w=600"
alt="Flowers"
>

<img
src="https://images.unsplash.com/photo-1494972308805-463bc619d34e?w=600"
alt="Pink Flowers"
>

<img
src="https://images.unsplash.com/photo-1518199266791-5375a83190b7?w=600"
alt="Flowers"
>

<img
src="https://images.unsplash.com/photo-1512389142860-9c449e58a543?w=600"
alt="Celebration"
>

</div>
</section>


<!-- SPECIAL MESSAGE -->

<section id="message">

<div class="subtitle">WORDS FROM THE HEART</div>

<h2 class="section-title">
For You, Eshal ❤️
</h2>

<div class="message-card">

<p>
✨❤️ <span class="highlight">
Happy New Year 2027, Eshal Fatima!
</span> ❤️✨
</p>

<p>
Naye saal ke is khoobsurat mauqe par main tumhein
bas itna batana chahta hoon ke tum meri zindagi mein
bohat khaas ahmiyat rakhte ho. Kuch log apni
maujoodgi se hi zindagi ke mamooli lamhon ko bhi
khoobsurat bana dete hain, aur tum unhi mein se ek ho. 🌸
</p>

<p>
Meri dil se dua hai ke yeh naya saal tumhari zindagi
mein bepanah khushiyan, sukoon, kamyabi aur
muskurahatain lekar aaye. Tumhari har khwahish
poori ho aur tumhara har khwab haqeeqat ban jaye. 🤲✨
</p>

<p>
Tumhara meri zindagi mein hona mere liye kisi
khoobsurat tohfay se kam nahi hai. Meri khwahish
hai ke aane wala har saal tumhare liye pehle se
zyada haseen ho aur hum saath mil kar bohat si
khoobsurat yaadein banayein. 🦋💞
</p>

<p class="highlight">
Tum mere liye sirf ek special person nahi ho,
balki meri bohat si muskurahaton ki wajah bhi ho. ❤️
</p>

<p>
Allah tumhein hamesha khush rakhe, har pareshani
se mehfooz rakhe aur tumhari zindagi ko apni
rehmaton se bhar de.
</p>

<p class="highlight">
Once again, Happy New Year 2027 to someone
truly special in my life. 🎊🎀
</p>

<p>
Tum hamesha yunhi muskurate raho, kyun ke tumhari
muskurahat bohat khaas hai. ❤️✨
</p>

</div>
</section>


<!-- FINAL SCREEN -->

<div class="final">

<h1>For Eshal Fatima ❤️</h1>

<p>
May your life always be filled with happiness,
peace, success and beautiful surprises.

May every new day bring a new reason to smile.
<br><br>
You deserve all the beautiful things life has to offer. 🌸
</p>

<div class="signature">

<h2>saifi_khannn</h2>

<p>
WITH LOVE & BEST WISHES
</p>

<br>

<div style="font-size:32px;">
💗 🌸 ✨ 🎀
</div>

</div>

</div>


<footer>
Made with <span>♥</span> and warm wishes

<br><br>

A Special New Year Surprise

<br>

© 2027 | saifi_khannn

</footer>

</div>


<script>

// UNLOCK SYSTEM

function unlock(){

const code = document.getElementById("password").value;

if(code === "2027"){

document.getElementById("lockScreen").style.display="none";

document.getElementById("mainContent").style.display="block";

createHearts();

window.scrollTo(0,0);

}else{

document.getElementById("error").innerText=
"Incorrect code! Please try again ❤️";

}

}

// ENTER KEY

document.getElementById("password")
.addEventListener("keypress",function(e){

if(e.key==="Enter"){
unlock();
}

});

// FLOATING HEARTS

function createHearts(){

setInterval(()=>{

const heart=document.createElement("div");

heart.className="heart";

heart.innerHTML=["♥","♡","💗","✨","🌸"][
Math.floor(Math.random()*5)
];

heart.style.left=Math.random()*100+"vw";

heart.style.fontSize=(15+Math.random()*20)+"px";

heart.style.animationDuration=(5+Math.random()*5)+"s";

document.body.appendChild(heart);

setTimeout(()=>heart.remove(),10000);

d},450);

}

</script>

</body>
</html>
