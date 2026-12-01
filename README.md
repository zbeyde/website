
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kişisel Web Sayfam | Merhaba!</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', sans-serif;
    background: #fff9fc;
    color: #51485b;
    line-height: 1.7;
}

header {
    background: linear-gradient(120deg,
        #f8dce9, #e8ddfa, #d9f2e8);
    padding: 25px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

.logo {
    font-size: 23px;
    font-weight: bold;
    color: #80618e;
}

button {
    cursor: pointer;
    border: none;
    font-family: inherit;
}

.language {
    background: white;
    color: #80618e;
    border-radius: 25px;
    padding: 10px 20px;
    font-weight: bold;
}

.hero {
    text-align: center;
    padding: 90px 20px;
    background: linear-gradient(
        135deg, #fff0f5, #f0eaff, #e9f9f1
    );
}

.hero .emoji {
    font-size: 55px;
}

.hero h1 {
    font-size: clamp(32px, 5vw, 48px);
    color: #946b9f;
    margin: 15px 0;
}

.hero p {
    max-width: 650px;
    margin: auto;
    font-size: 17px;
}

.hero-button {
    display: inline-block;
    margin-top: 25px;
    background: #d8b8e8;
    color: #51405c;
    padding: 12px 28px;
    border-radius: 30px;
    text-decoration: none;
    transition: .3s;
}

.hero-button:hover {
    background: #c49bd9;
    transform: translateY(-3px);
}

.container {
    max-width: 1050px;
    margin: auto;
    padding: 60px 20px;
}

.section-title {
    text-align: center;
    color: #946b9f;
    font-size: 30px;
    margin-bottom: 35px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(
        auto-fit, minmax(240px, 1fr)
    );
    gap: 22px;
}

.card {
    background: white;
    border-radius: 22px;
    padding: 25px;
    box-shadow: 0 5px 20px #80618e12;
    border: 1px solid #f3e7f4;
    transition: .3s;
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 25px #80618e22;
}

.card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    cursor: pointer;
    font-size: 18px;
    font-weight: bold;
    color: #80618e;
}

.card-header span {
    font-size: 25px;
}

.card-content {
    max-height: 0;
    overflow: hidden;
    transition: max-height .4s ease;
}

.card-content p {
    padding-top: 15px;
    font-size: 15px;
}

.card.active .card-content {
    max-height: 300px;
}

.card.active .arrow {
    transform: rotate(180deg);
}

.arrow {
    transition: .3s;
}

.about {
    background: #f9effa;
    border-radius: 25px;
    padding: 35px;
    text-align: center;
}

.tags {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 12px;
    margin-top: 20px;
}

.tag {
    padding: 9px 18px;
    background: #f5e3f1;
    border-radius: 25px;
    color: #805f8e;
}

.contact {
    background: linear-gradient(120deg,
        #fce5ef, #ece4fb);
    text-align: center;
    padding: 55px 20px;
}

.contact p {
    margin: 12px auto;
}

.email-button {
    display: inline-block;
    background: #916d9f;
    color: white;
    padding: 13px 28px;
    border-radius: 30px;
    text-decoration: none;
    margin-top: 15px;
}

footer {
    text-align: center;
    padding: 20px;
    color: #947e9b;
    background: #fff9fc;
}

@media(max-width:600px) {
    header {
        gap: 15px;
    }

    .hero {
        padding: 65px 20px;
    }

    .container {
        padding: 45px 18px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">🌷 My Little World</div>

    <button class="language" onclick="changeLanguage()">
        English 🌍
    </button>
</header>

<section class="hero">
    <div class="emoji">🌸 ✨ 🌿</div>

    <h1 data-tr="Merhaba, Ben [Adın]!"
        data-en="Hello, I'm [Your Name]!">
        Merhaba, Ben [Adın]!
    </h1>

    <p data-tr="Kendimi, hayallerimi, eğitimimi ve ilgi alanlarımı keşfetmeye hoş geldin. Burası benim küçük dünyam!"
       data-en="Welcome to my little world! Discover my education, dreams, interests and the things that make me who I am.">
       Kendimi, hayallerimi, eğitimimi ve ilgi alanlarımı keşfetmeye hoş geldin. Burası benim küçük dünyam!
    </p>

    <a href="#about" class="hero-button"
       data-tr="Beni Tanı 🌷"
       data-en="Get to Know Me 🌷">
       Beni Tanı 🌷
    </a>
</section>

<main>

<section class="container" id="about">

    <h2 class="section-title"
        data-tr="Biraz da Benden 💜"
        data-en="A Little About Me 💜">
        Biraz da Benden 💜
    </h2>

    <div class="about">
        <p data-tr="Merhaba! Ben kendini geliştirmeyi, yeni şeyler öğrenmeyi ve hayatına güzel deneyimler katmayı seven biriyim. İnsanları tanımak, farklı hikâyeler dinlemek ve faydalı işler yapmak benim için çok değerli."
           data-en="Hello! I am someone who enjoys learning new things, improving myself and gaining new experiences. Meeting people, listening to different stories and making a positive difference are important to me.">
           Merhaba! Ben kendini geliştirmeyi, yeni şeyler öğrenmeyi ve hayatına güzel deneyimler katmayı seven biriyim. İnsanları tanımak, farklı hikâyeler dinlemek ve faydalı işler yapmak benim için çok değerli.
        </p>
    </div>

</section>

<section class="container">

    <h2 class="section-title"
        data-tr="Benim Dünyam 🌈"
        data-en="My World 🌈">
        Benim Dünyam 🌈
    </h2>

    <div class="cards">

        <div class="card">
            <div class="card-header">
                <div>🎓 <span data-tr="Eğitimim"
                data-en="My Education">Eğitimim</span></div>
                <span class="arrow">⌄</span>
            </div>
            <div class="card-content">
                <p data-tr="İstanbul Sabahattin Zaim Üniversitesi Sosyal Hizmet Bölümü'nde lisans eğitimime devam ediyorum. Gelecekte sosyal hizmet uzmanı olarak insanlara destek olmayı hedefliyorum."
                   data-en="I am pursuing my undergraduate degree in Social Work at Istanbul Sabahattin Zaim University. My goal is to become a social work professional and support people in need.">
                   İstanbul Sabahattin Zaim Üniversitesi Sosyal Hizmet Bölümü'nde lisans eğitimime devam ediyorum. Gelecekte sosyal hizmet uzmanı olarak insanlara destek olmayı hedefliyorum.
                </p>
            </div>
        </div>

        <div class="card">
            <div class="card-header">
                <div>💗 <span data-tr="Hobilerim"
                data-en="My Hobbies">Hobilerim</span></div>
                <span class="arrow">⌄</span>
            </div>
            <div class="card-content">
                <p data-tr="Buraya sevdiğin hobileri yazabilirsin. Örneğin kitap okumak, müzik dinlemek, fotoğraf çekmek veya yeni yerler keşfetmek."
                   data-en="You can write about your hobbies here, such as reading, listening to music, photography or exploring new places.">
                   Buraya sevdiğin hobileri yazabilirsin.
                </p>
            </div>
        </div>

        <div class="card">
            <div class="card-header">
                <div>🌷 <span data-tr="İlgi Alanlarım"
                data-en="My Interests">İlgi Alanlarım</span></div>
                <span class="arrow">⌄</span>
            </div>
            <div class="card-content">
                <p data-tr="Sosyal hizmet, insan hakları, toplumsal dayanışma, gönüllülük ve kişisel gelişim ilgimi çeken alanlar arasında."
                   data-en="My interests include social work, human rights, social solidarity, volunteering and personal development.">
                   Sosyal hizmet, insan hakları, toplumsal dayanışma, gönüllülük ve kişisel gelişim ilgimi çeken alanlar arasında.
                </p>
            </div>
        </div>

        <div class="card">
            <div class="card-header">
                <div>🤝 <span data-tr="Kulüp Çalışmalarım"
                data-en="Club Activities">Kulüp Çalışmalarım</span></div>
                <span class="arrow">⌄</span>
            </div>
            <div class="card-content">
                <p data-tr="Üniversitemin Sosyal Hizmet Kulübü'nde başkan yardımcısı olarak görev alıyorum. Etkinlikler, projeler ve sosyal sorumluluk çalışmalarında aktif rol alıyorum."
                   data-en="I serve as the vice president of my university's Social Work Club. I take part in events, projects and social responsibility activities.">
                   Üniversitemin Sosyal Hizmet Kulübü'nde başkan yardımcısı olarak görev alıyorum. Etkinlikler, projeler ve sosyal sorumluluk çalışmalarında aktif rol alıyorum.
                </p>
            </div>
        </div>

        <div class="card">
            <div class="card-header">
                <div>🌟 <span data-tr="Hayallerim"
                data-en="My Dreams">Hayallerim</span></div>
                <span class="arrow">⌄</span>
            </div>
            <div class="card-content">
                <p data-tr="Kendimi geliştirmek, eğitimimi başarıyla tamamlamak ve mesleğimde insanlara fayda sağlayabileceğim güzel bir gelecek kurmak istiyorum."
                   data-en="I dream of continuing to grow, completing my education successfully and building a future where I can make a positive difference through my profession.">
                   Kendimi geliştirmek, eğitimimi başarıyla tamamlamak ve mesleğimde insanlara fayda sağlayabileceğim güzel bir gelecek kurmak istiyorum.
                </p>
            </div>
        </div>

        <div class="card">
            <div class="card-header">
                <div>💡 <span data-tr="Kişisel Özelliklerim"
                data-en="My Qualities">Kişisel Özelliklerim</span></div>
                <span class="arrow">⌄</span>
            </div>
            <div class="card-content">
                <p data-tr="Buraya kendini anlatan özelliklerini ekleyebilirsin. Örneğin sorumluluk sahibi, öğrenmeye açık, iletişime önem veren ve üretmeyi seven biri."
                   data-en="You can describe yourself here, for example as responsible, eager to learn, communicative and creative.">
                   Buraya kendini anlatan özelliklerini ekleyebilirsin.
                </p>
            </div>
        </div>

    </div>
</section>

<section class="container">
    <h2 class="section-title"
        data-tr="Sevdiğim Şeyler ☁️"
        data-en="Things I Love ☁️">
        Sevdiğim Şeyler ☁️
    </h2>

    <div class="tags">
        <span class="tag">🌸 <span data-tr="Yeni şeyler öğrenmek"
        data-en="Learning new things">Yeni şeyler öğrenmek</span></span>

        <span class="tag">💜 <span data-tr="Kendimi geliştirmek"
        data-en="Personal growth">Kendimi geliştirmek</span></span>

        <span class="tag">🌿 <span data-tr="Gönüllülük"
        data-en="Volunteering">Gönüllülük</span></span>

        <span class="tag">✨ <span data-tr="Yeni deneyimler"
        data-en="New experiences">Yeni deneyimler</span></span>
    </div>
</section>

<section class="contact" id="contact">

    <h2 data-tr="Benimle İletişime Geç 💌"
        data-en="Let's Get in Touch 💌">
        Benimle İletişime Geç 💌
    </h2>

    <p data-tr="Bana bir şey söylemek, soru sormak veya iletişim kurmak istersen aşağıdaki butonu kullanabilirsin."
       data-en="If you would like to ask a question, share something or get in touch, feel free to use the button below.">
       Bana bir şey söylemek, soru sormak veya iletişim kurmak istersen aşağıdaki butonu kullanabilirsin.
    </p>

    <a class="email-button"
       href="mailto:EMAIL_ADRESIN@ornek.com?subject=Web%20Sitenizden%20Mesaj">
       💌 <span data-tr="Bana E-posta Gönder"
       data-en="Send Me an Email">Bana E-posta Gönder</span>
    </a>

</section>

</main>

<footer>
    <p data-tr="Sevgiyle tasarlandı 💗 | © 2026"
       data-en="Made with love 💗 | © 2026">
       Sevgiyle tasarlandı 💗 | © 2026
    </p>
</footer>

<script>

let currentLanguage = "tr";

function changeLanguage() {

    currentLanguage = currentLanguage === "tr" ? "en" : "tr";

    document.querySelectorAll("[data-tr]").forEach(element => {
        element.textContent = element.getAttribute(
            "data-" + currentLanguage
        );
    });

    document.querySelector(".language").textContent =
        currentLanguage === "tr" ? "English 🌍" : "Türkçe 🌍";

    document.documentElement.lang = currentLanguage;
}

document.querySelectorAll(".card-header").forEach(header => {

    header.addEventListener("click", () => {

        const card = header.parentElement;
        card.classList.toggle("active");

    });

});

</script>

</body>
</html>
