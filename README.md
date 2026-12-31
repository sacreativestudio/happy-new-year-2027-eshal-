<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>For Eshal Fatima | Happy New Year 2027</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Great+Vibes&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: 'Poppins', sans-serif;
    background: #090510;
    color: white;
    overflow-x: hidden;
}

:root {
    --pink: #ff79bd;
    --purple: #a855f7;
    --gold: #ffd782;
}

body::before {
    content: "";
    position: fixed;
    inset: 0;
    background:
    radial-gradient(circle at 15% 20%, #671b5544, transparent 40%),
    radial-gradient(circle at 85% 80%, #702c8044, transparent 40%);
    z-index: -1;
}

/* FLOATING DECORATIONS */

.heart {
    position: fixed;
    bottom: -40px;
    color: #ff80c0;
    pointer-events: none;
    animation: floatUp 8s linear forwards;
    z-index: 10;
}

@keyframes floatUp {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

/* LOCK SCREEN */

#lockScreen {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    text-align: center;
}

.lock-box {
    width: 100%;
    max-width: 430px;
    padding: 35px 25px;
    border: 1px solid #ff83c866;
    border-radius: 25px;
    background: #180d24ed;
    box-shadow: 0 0 40px #ff55b533;
}

.lock-icon {
    font-size: 55px;
}

.lock-box h1 {
    font-family: 'Great Vibes', cursive;
    font-size: 55px;
    color: var(--pink);
    margin: 15px 0;
}

.lock-box h2 {
    color: var(--gold);
    font-size: 21px;
    margin-bottom: 15px;
}

.lock-box p {
    color: #e6d6eb;
    line-height: 1.8;
    font-size: 14px;
}

.code-display {
    margin: 22px 0;
    padding: 13px;
    border: 1px dashed var(--gold);
    border-radius: 12px;
    color: var(--gold);
}

input {
    width: 100%;
    padding: 14px;
    margin: 12px 0;
    background: #0c0715;
    border: 1px solid #c16cff;
    border-radius: 10px;
    color: white;
    font-size: 18px;
    text-align: center;
    letter-spacing: 5px;
    outline: none;
}

.btn {
    display: inline-block;
    padding: 14px 28px;
    border: none;
    border-radius: 30px;
    color: white;
    font-weight: 600;
    font-size: 14px;
    background: linear-gradient(100deg, #e94b9b, #9145ed);
    box-shadow: 0 0 20px #df51bb55;
    transition: .3s;
}

.btn:hover {
    transform: translateY(-4px);
    box-shadow: 0 0 30px #ed63c9;
}

.lock-box .btn {
    width: 100%;
}

#error {
    color: #ff8eae;
    margin-top: 10px;
    font-size: 13px;
}

/* MAIN WEBSITE */

#mainContent {
    display: none;
    animation: appear 1.3s ease;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(25px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* HERO SECTION */

.hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 35px 20px;
}

.hero-img {
    width: 185px;
    height: 185px;
    object-fit: cover;
    border-radius: 50%;
    border: 3px solid var(--pink);
    box-shadow: 0 0 35px #ff73b988;
    margin-bottom: 25px;
    animation: glow 3s infinite alternate;
}

@keyframes glow {
    from {
        box-shadow: 0 0 15px #ff73b955;
    }
    to {
        box-shadow: 0 0 40px #ff73b9cc;
    }
}

.small-heading {
    color: var(--gold);
    letter-spacing: 3px;
    font-size: 11px;
}

.hero h1 {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(55px, 12vw, 90px);
    color: #ff8bc6;
    text-shadow: 0 0 25px #ff63b988;
    margin: 15px 0;
}

.hero h2 {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(38px, 9vw, 55px);
    color: var(--gold);
}

.hero p {
    color: #e0cde4;
    line-height: 1.9;
    margin-top: 18px;
}

.hero .btn {
    margin-top: 30px;
}

/* SECTIONS */

section {
    padding: 70px 20px;
    max-width: 950px;
    margin: auto;
    text-align: center;
}

.subtitle {
    color: var(--gold);
    font-size: 11px;
    letter-spacing: 3px;
    margin-bottom: 12px;
}

.section-title {
    font-family: 'Great Vibes', cursive;
    font-size: 55px;
    color: var(--pink);
    margin-bottom: 30px;
}

/* GALLERY */

.gallery {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 17px;
}

.photo-card {
    position: relative;
    overflow: hidden;
    border-radius: 18px;
    border: 1px solid #ff8bcb77;
    background: #180d24;
    box-shadow: 0 0 20px #ff73b922;
}

.photo-card img {
    display: block;
    width: 100%;
    height: 250px;
    object-fit: cover;
    transition: .5s;
}

.photo-card:hover img {
    transform: scale(1.08);
}

.photo-card p {
    padding: 12px 5px;
    color: #ffd3e9;
    font-size: 12px;
}

/* MESSAGE */

.message-card {
    background: linear-gradient(145deg, #25102f, #140c22);
    padding: 32px 25px;
    border: 1px solid #ff8bc955;
    border-radius: 22px;
    box-shadow: 0 0 30px #a33a8730;
    text-align: left;
}

.message-card p {
    font-size: 14px;
    line-height: 2;
    color: #f0dfed;
    margin-bottom: 20px;
}

.highlight {
    color: #ff94ca;
    font-weight: 600;
}

/* SPECIAL IMAGE */

.special-image {
    width: 100%;
    max-width: 420px;
    height: 450px;
    object-fit: cover;
    border-radius: 22px;
    border: 2px solid #ff80c0;
    box-shadow: 0 0 30px #ff73b955;
}

/* SIGNATURE */

.signature {
    text-align: center;
    margin-top: 40px;
}

.signature h2 {
    font-family: 'Great Vibes', cursive;
    font-size: 60px;
    color: var(--gold);
}

.signature p {
    color: #ff91ca;
    letter-spacing: 3px;
    font-size: 12px;
    margin-top: 10px;
}

/* FINAL SECTION */

.final {
    padding: 90px 20px;
    text-align: center;
}

.final h1 {
    font-family: 'Great Vibes', cursive;
    font-size: 65px;
    color: var(--pink);
}

.final p {
    color: #e6d5e8;
    line-height: 2;
    margin-top: 20px;
}

footer {
    padding: 25px;
    text-align: center;
    border-top: 1px solid #ffffff18;
    color: #c3a9cb;
    font-size: 12px;
}

footer span {
    color: var(--pink);
}

/* MOBILE */

@media(max-width: 550px) {

    .gallery {
        gap: 10px;
    }

    .photo-card img {
        height: 190px;
    }

    .section-title {
        font-size: 45px;
    }

    .message-card {
        padding: 23px 17px;
    }

    .message-card p {
        font-size: 13px;
    }

    .special-image {
        height: 350px;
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
            Someone has prepared a beautiful surprise
            specially for you.
            <br>
            A little collection of love, wishes and happiness.
        </p>

        <div class="code-display">
            Your Unlock Code: <b>2027</b>
        </div>

        <input
            type="password"
            id="password"
            placeholder="Enter Code"
            maxlength="4"
        >

        <button class="btn" onclick="unlock()">
            Unlock Your Surprise ❤️
        </button>

        <div id="error"></div>

    </div>

</div>


<!-- MAIN CONTENT -->

<div id="mainContent">

    <!-- HERO -->

    <div class="hero">

        <img
            class="hero-img"
            src="https://i.ibb.co/DP610cBM/eshalfatimaofficial01-2026-12-31-20-58-50-1798732730195.webp"
            alt="Eshal Fatima"
        >

        <div class="small-heading">
            A SPECIAL WISH FOR SOMEONE SPECIAL
        </div>

        <h1>Happy New Year</h1>

        <h2>Eshal Fatima ❤️</h2>

        <p>
            A new beginning, beautiful memories
            and endless reasons to smile. 🌸
        </p>

        <button
            class="btn"
            onclick="document.getElementById('gallery').scrollIntoView()"
        >
            Discover Your Surprise ↓
        </button>

    </div>


    <!-- GALLERY -->

    <section id="gallery">

        <div class="subtitle">
            A LITTLE COLLECTION OF BEAUTY
        </div>

        <h2 class="section-title">
            Beautiful Memories 🌸
        </h2>

        <div class="gallery">

            <div class="photo-card">
                <img
                    src="https://i.ibb.co/DgvPfvw4/eshalfatimaofficial01-2026-12-31-20-59-55-1798732795836.webp"
                    alt="Memory 2"
                    loading="lazy"
                >
                <p>A Beautiful Memory ❤️</p>
            </div>

            <div class="photo-card">
                <img
                    src="https://i.ibb.co/F4ZfJ5RF/eshalfatimaofficial01-2026-12-31-21-00-51-1798732851993.webp"
                    alt="Memory 3"
                    loading="lazy"
                >
                <p>Moments to Remember 🌸</p>
            </div>

            <div class="photo-card">
                <img
                    src="https://i.ibb.co/6RvLpdtX/eshalfatimaofficial01-2026-12-31-21-02-15-1798732935517.webp"
                    alt="Memory 4"
                    loading="lazy"
                >
                <p>Simply Special ✨</p>
            </div>

            <div class="photo-card">
                <img
                    src="https://i.ibb.co/BVSjhd76/eshalfatimaofficial01-2026-12-31-21-02-44-1798732964674.webp"
                    alt="Memory 5"
                    loading="lazy"
                >
                <p>Forever Beautiful 💗</p>
            </div>

            <div class="photo-card">
                <img
                    src="https://i.ibb.co/FLVt51JT/eshalfatimaofficial01-2026-12-31-21-03-03-1798732983303.webp"
                    alt="Memory 6"
                    loading="lazy"
                >
                <p>A Little Happiness 🦋</p>
            </div>

            <div class="photo-card">
                <img
                    src="https://i.ibb.co/G4Lh30RF/eshalfatimaofficial01-2026-12-27-20-20-40-1798384840614.webp"
                    alt="Memory 7"
                    loading="lazy"
                >
                <p>Special Moments ❤️</p>
            </div>

        </div>

    </section>


    <!-- DEDICATED SECTION -->

    <section>

        <div class="subtitle">
            SPECIALLY FOR YOU
        </div>

        <h2 class="section-title">
            Eshal Fatima 💗
        </h2>

        <img
            class="special-image"
            src="https://i.ibb.co/BVSjhd76/eshalfatimaofficial01-2026-12-31-21-02-44-1798732964674.webp"
            alt="Special Picture"
            loading="lazy"
        >

        <p style="color:#e8cfe5;line-height:2;margin-top:25px;">
            Some people make life more beautiful
            simply by being a part of it. 🌸
        </p>

    </section>


    <!-- SPECIAL MESSAGE -->

    <section id="message">

        <div class="subtitle">
            WORDS FROM THE HEART
        </div>

        <h2 class="section-title">
            A Special Message ❤️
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


    <!-- FINAL -->

    <div class="final">

        <h1>For Eshal Fatima ❤️</h1>

        <p>
            May this new year bring you endless happiness,
            peace, success and countless beautiful moments.

            <br><br>

            May Allah always protect you and bless your life
            with countless reasons to smile.

            <br><br>

            You deserve all the beautiful things life has to offer. 🌸
        </p>

        <div class="signature">

            <h2>saifi_khannn</h2>

            <p>WITH LOVE & BEST WISHES</p>

            <br>

            <div style="font-size:35px;">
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

function unlock() {

    const code = document.getElementById("password").value;

    if (code === "2027") {

        document.getElementById("lockScreen").style.display = "none";

        document.getElementById("mainContent").style.display = "block";

        createHearts();

        window.scrollTo(0, 0);

    } else {

        document.getElementById("error").innerText =
        "Incorrect code! Please try again ❤️";

    }

}


// ENTER KEY SUPPORT

document.getElementById("password").addEventListener("keypress", function(e) {

    if (e.key === "Enter") {
        unlock();
    }

});


// FLOATING HEARTS

function createHearts() {

    setInterval(() => {

        const heart = document.createElement("div");

        heart.className = "heart";

        heart.innerHTML = ["♥", "♡", "💗", "✨", "🌸"][
            Math.floor(Math.random() * 5)
        ];

        heart.style.left = Math.random() * 100 + "vw";

        heart.style.fontSize = (15 + Math.random() * 20) + "px";

        heart.style.animationDuration = (5 + Math.random() * 5) + "s";

        document.body.appendChild(heart);

        setTimeout(() => heart.remove(), 10000);

    }, 450);

}

</script>

</body>
</html>
