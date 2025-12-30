<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MOROCCO 2025 - 2030 | THE GOLDEN HUB</title>
    
    <meta property="og:title" content="Morocco 2025-2030 VIP Hub">
    <meta property="og:image" content="https://imagizer.imageshack.com/img922/5278/pE2zG4.png">
    <link rel="icon" type="image/png" href="https://imagizer.imageshack.com/img922/5278/pE2zG4.png">
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&family=Orbitron:wght@500;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --primary: #C1272D; --secondary: #006233; --gold: #D4AF37;
            --bg-dark: #050505; --card-bg: #111111;
            --gold-gradient: linear-gradient(135deg, #D4AF37 0%, #F1D592 50%, #B49231 100%);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { background: var(--bg-dark); color: #fff; font-family: 'Orbitron', sans-serif; overflow-x: hidden; line-height: 1.6; }
        [dir="rtl"] { font-family: 'Cairo', sans-serif; }

        /* 1. Top Global Ticker */
        .welcome-ticker {
            position: fixed; top: 0; left: 0; width: 100%; background: var(--gold-gradient);
            color: #000; height: 35px; display: flex; align-items: center; z-index: 1005;
            overflow: hidden; font-weight: 900; font-size: 0.8rem;
        }
        .ticker-wrap { display: flex; white-space: nowrap; animation: marquee 30s linear infinite; }
        .ticker-item { padding: 0 30px; }
        @keyframes marquee { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }

        /* Navigation */
        nav {
            position: fixed; top: 35px; width: 100%; z-index: 1004;
            background: rgba(5, 5, 5, 0.95); backdrop-filter: blur(10px);
            padding: 12px 5%; display: flex; justify-content: space-between; align-items: center;
            border-bottom: 1px solid rgba(212, 175, 55, 0.3);
        }

        /* News Ticker Bar */
        .news-bar {
            background: rgba(212, 175, 55, 0.1); color: var(--gold); padding: 5px 0;
            font-size: 0.75rem; position: fixed; top: 90px; width: 100%; z-index: 1003;
        }

        .section-container { padding: 180px 8% 60px; text-align: center; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 25px; margin-top: 40px; }

        .card {
            background: var(--card-bg); border-radius: 20px; border: 1px solid #222;
            transition: 0.4s; overflow: hidden; position: relative;
        }
        .card:hover { border-color: var(--gold); transform: translateY(-10px); }

        .btn-gold {
            background: var(--gold-gradient); color: #000; padding: 15px 30px; border: none;
            font-weight: 900; cursor: pointer; text-transform: uppercase; width: 100%;
            clip-path: polygon(5% 0, 100% 0, 95% 100%, 0 100%); margin-top: 20px;
            text-decoration: none; display: inline-block;
        }

        input { padding: 14px; border-radius: 8px; border: 1px solid #333; background: #1a1a1a; color: #fff; width: 100%; margin-bottom: 10px; }
        
        .whatsapp-float {
            position: fixed; bottom: 30px; left: 30px; background: #25d366; width: 60px; height: 60px;
            border-radius: 50%; display: flex; justify-content: center; align-items: center;
            font-size: 30px; color: white; z-index: 2000; text-decoration: none;
        }
    </style>
</head>
<body>

    <div class="welcome-ticker">
        <div class="ticker-wrap">
            <div class="ticker-item">🇲🇦 DIMA MAGHRIB!</div>
            <div class="ticker-item">✨ WELCOME TO MOROCCO 2025-2030</div>
            <div class="ticker-item">🇲🇦 مرحبا بكم في المغرب</div>
            <div class="ticker-item">🔥 SIIR SIIR SIIR!</div>
            <div class="ticker-item">✨ BIENVENUE AU MAROC</div>
            <div class="ticker-item">🇲🇦 ديما مغرب</div>
            <div class="ticker-item">⚽ THE GOLDEN EMPIRE</div>
        </div>
    </div>

    <nav>
        <div style="display:flex; align-items:center; gap:10px;">
            <img src="https://imagizer.imageshack.com/img922/5278/pE2zG4.png" height="30">
            <span style="color:var(--gold); font-weight:900;">MOROCCO HUB</span>
        </div>
        <select onchange="updateLanguage(this.value)" style="background:var(--gold); border:none; padding:5px 10px; font-weight:bold; border-radius:5px;">
            <option value="en">EN 🇬🇧</option>
            <option value="ar">AR 🇲🇦</option>
        </select>
    </nav>

    <div class="news-bar">
        <marquee>🏆 CASABLANCA STADIUM UPDATES ... 🚄 HIGH-SPEED TRAIN FAN ROUTES ... 🎟️ CAN 2025 TICKETS SOON ...</marquee>
    </div>

    <section class="section-container">
        <h1 data-key="hero_title" style="font-size: clamp(2rem, 8vw, 5rem);">MOROCCO 2025 - 2030</h1>
        <p data-key="hero_sub" style="color:var(--gold); letter-spacing:4px;">THE GOLDEN ERA OF FOOTBALL</p>
        <div id="countdown" style="font-size:2.5rem; margin-top:30px; color:var(--primary); font-weight:900;"></div>
    </section>

    <section class="section-container" style="background: #080808;">
        <h2 data-key="news_title" style="color:var(--gold);">LATEST UPDATES</h2>
        <div class="grid">
            <div class="card" style="text-align:left;">
                <img src="https://images.unsplash.com/photo-1574629810360-7efbbe195018?w=500" style="width:100%;">
                <div style="padding:20px;"><h3>Stadium Progress</h3><p style="font-size:0.8rem; opacity:0.7;">Casablanca Grand Stadium is taking shape for 2030.</p></div>
            </div>
            <div class="card" style="text-align:left;">
                <img src="https://images.unsplash.com/photo-1518091044134-26942fa0f62e?w=500" style="width:100%;">
                <div style="padding:20px;"><h3>CAN 2025 Hosting</h3><p style="font-size:0.8rem; opacity:0.7;">Rabat & Tangier prepare for the African elite.</p></div>
            </div>
        </div>
    </section>

    <section class="section-container">
        <h2 data-key="art_title">ZELLIGE ART ENGINE</h2>
        <div class="card" style="max-width:500px; margin:30px auto; padding:30px;">
            <input type="text" id="playerName" placeholder="Enter Player Name">
            <button onclick="generateArt()" class="btn-gold">GENERATE ART</button>
            <div id="artResult" style="display:none; margin-top:20px;">
                <div style="border:5px solid #fff; outline:2px solid var(--gold); display:inline-block;">
                    <img id="playerImg" src="" width="200">
                </div>
                <h4 id="displayPlayerName" style="margin:10px 0; color:var(--gold);"></h4>
                <a href="https://buy.stripe.com/YOUR_STRIPE" class="btn-gold">BUY POSTER ($4.99)</a>
            </div>
        </div>
    </section>

    <section class="section-container" style="background: #080808;">
        <h2 data-key="trans_title">DARIJA TRANSLATOR</h2>
        <div class="card" style="max-width:500px; margin:30px auto; padding:30px;">
            <input type="text" id="wordInput" placeholder="Try: Hello or Goal">
            <button onclick="runTranslation()" class="btn-gold">TRANSLATE</button>
            <h3 id="translatedWord" style="margin-top:20px; color:var(--gold); font-size:2rem;"></h3>
        </div>
    </section>

    <section class="section-container">
        <h2 data-key="comm_title">FAN DISCUSSIONS</h2>
        <div id="disqus_thread" style="margin-top:30px;"></div>
    </section>

    <footer style="padding:40px; text-align:center; opacity:0.6; font-size:0.8rem;">
        <p data-key="privacy_text">© 2025 MOROCCO HUB | Secure Payments by Stripe</p>
    </footer>

    <a href="https://wa.me/212XXXXXXXXX" class="whatsapp-float"><i class="fab fa-whatsapp"></i></a>

    <script>
        const translations = {
            en: { hero_title: "MOROCCO 2025 - 2030", hero_sub: "THE GOLDEN ERA", news_title: "LATEST UPDATES", art_title: "ZELLIGE ART ENGINE", trans_title: "DARIJA TRANSLATOR", comm_title: "FAN DISCUSSIONS", privacy_text: "© 2025 MOROCCO HUB | Secure Payments" },
            ar: { hero_title: "المغرب 2025 - 2030", hero_sub: "العصر الذهبي", news_title: "آخر التحديثات", art_title: "محرك فن الزليج", trans_title: "مترجم الدارجة", comm_title: "نقاشات المشجعين", privacy_text: "© 2025 المغرب هوب | دفع آمن" }
        };

        function updateLanguage(lang) {
            document.documentElement.dir = (lang === 'ar') ? 'rtl' : 'ltr';
            document.querySelectorAll('[data-key]').forEach(el => el.innerText = translations[lang][el.getAttribute('data-key')]);
        }

        function generateArt() {
            const name = document.getElementById('playerName').value;
            if(name) {
                document.getElementById('playerImg').src = "https://images.unsplash.com/photo-1508098682722-e99c43a406b2?w=400";
                document.getElementById('displayPlayerName').innerText = name.toUpperCase();
                document.getElementById('artResult').style.display = 'block';
            }
        }

        const dict = {'hello': 'Salam', 'goal': 'Beeet!', 'water': 'L-ma', 'thanks': 'Shokran'};
        function runTranslation() {
            const val = document.getElementById('wordInput').value.toLowerCase();
            document.getElementById('translatedWord').innerText = dict[val] || "Try: Hello or Goal";
        }

        function updateCountdown() {
            const diff = new Date("2030-06-10") - new Date();
            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            document.getElementById("countdown").innerText = days + " DAYS UNTIL GLORY";
        }
        setInterval(updateCountdown, 1000); updateCountdown();
    </script>
</body>
</html>
