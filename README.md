<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>HMB | Digital Universe</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

:root {
    --bg: #070914;
    --card: #101426;
    --primary: #8b5cf6;
    --secondary: #06b6d4;
    --text: #ffffff;
    --muted: #9ca3af;
}

body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    overflow-x: hidden;
}

/* BACKGROUND */

body::before {
    content: "";
    position: fixed;
    width: 500px;
    height: 500px;
    background: #6d28d9;
    filter: blur(180px);
    opacity: .2;
    top: -200px;
    left: -150px;
    z-index: -1;
}

body::after {
    content: "";
    position: fixed;
    width: 400px;
    height: 400px;
    background: #0891b2;
    filter: blur(180px);
    opacity: .15;
    bottom: -200px;
    right: -100px;
    z-index: -1;
}

/* NAVIGATION */

nav {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(7,9,20,.8);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid #ffffff12;
    z-index: 1000;
}

.logo {
    font-size: 25px;
    font-weight: 900;
    background: linear-gradient(90deg,#a78bfa,#22d3ee);
    -webkit-background-clip: text;
    color: transparent;
}

.nav-links {
    display: flex;
    gap: 30px;
}

.nav-links a {
    color: #bbb;
    text-decoration: none;
    font-size: 13px;
    transition: .3s;
}

.nav-links a:hover {
    color: #a78bfa;
}

.menu-btn {
    display: none;
    background: none;
    border: none;
    color: white;
    font-size: 26px;
}

/* HERO */

.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 120px 20px 70px;
}

.badge {
    display: inline-block;
    padding: 10px 18px;
    border: 1px solid #8b5cf655;
    border-radius: 30px;
    color: #c4b5fd;
    font-size: 12px;
    background: #8b5cf610;
    margin-bottom: 30px;
}

.hero h1 {
    font-size: clamp(45px,9vw,95px);
    font-weight: 900;
    line-height: 1.1;
    letter-spacing: -5px;
}

.gradient {
    background: linear-gradient(90deg,#a78bfa,#22d3ee);
    -webkit-background-clip: text;
    color: transparent;
}

.hero p {
    max-width: 650px;
    margin: 25px auto;
    color: var(--muted);
    line-height: 1.9;
    font-size: 15px;
}

.buttons {
    display: flex;
    justify-content: center;
    gap: 15px;
    flex-wrap: wrap;
    margin-top: 35px;
}

.btn {
    padding: 15px 28px;
    border-radius: 10px;
    text-decoration: none;
    font-size: 13px;
    font-weight: 700;
    transition: .3s;
}

.btn-primary {
    background: linear-gradient(90deg,#7c3aed,#0891b2);
    color: white;
}

.btn-outline {
    border: 1px solid #ffffff30;
    color: white;
}

.btn:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 35px #8b5cf655;
}

/* SECTIONS */

section {
    padding: 100px 8%;
}

.section-title {
    text-align: center;
    font-size: 38px;
    font-weight: 800;
    margin-bottom: 15px;
}

.section-subtitle {
    text-align: center;
    color: var(--muted);
    font-size: 14px;
    margin-bottom: 55px;
}

/* ABOUT */

.about-container {
    max-width: 1000px;
    margin: auto;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
    align-items: center;
}

.profile-box {
    min-height: 350px;
    border-radius: 25px;
    border: 1px solid #ffffff20;
    background: linear-gradient(135deg,#25144b,#102c43);
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
}

.profile-box img {
    width: 100%;
    height: 350px;
    object-fit: cover;
}

.profile-placeholder {
    font-size: 100px;
}

.about-text h3 {
    font-size: 27px;
    margin-bottom: 20px;
}

.about-text p {
    color: var(--muted);
    line-height: 2;
    font-size: 14px;
}

/* SKILLS */

.skills {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
}

.skill {
    padding: 18px 28px;
    background: var(--card);
    border: 1px solid #ffffff12;
    border-radius: 12px;
    color: #c4b5fd;
    transition: .3s;
}

.skill:hover {
    transform: translateY(-7px);
    border-color: var(--primary);
}

/* PROJECTS */

.projects {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(250px,1fr));
    gap: 25px;
    max-width: 1100px;
    margin: auto;
}

.project-card {
    background: var(--card);
    border: 1px solid #ffffff12;
    padding: 30px;
    border-radius: 18px;
    transition: .4s;
}

.project-card:hover {
    transform: translateY(-10px);
    border-color: #8b5cf6;
    box-shadow: 0 15px 40px #8b5cf620;
}

.project-icon {
    font-size: 35px;
    margin-bottom: 25px;
}

.project-card h3 {
    margin-bottom: 15px;
}

.project-card p {
    color: var(--muted);
    font-size: 13px;
    line-height: 1.8;
}

/* CONTACT */

.contact-box {
    max-width: 700px;
    margin: auto;
    padding: 45px;
    background: linear-gradient(135deg,#17132c,#101d2e);
    border: 1px solid #ffffff15;
    border-radius: 20px;
    text-align: center;
}

.contact-box p {
    color: var(--muted);
    line-height: 1.8;
    margin: 20px 0;
}

/* FOOTER */

footer {
    padding: 35px 15px;
    text-align: center;
    border-top: 1px solid #ffffff12;
    color: var(--muted);
    font-size: 12px;
}

/* ANIMATIONS */

.reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: 1s;
}

.reveal.show {
    opacity: 1;
    transform: translateY(0);
}

.clock {
    margin-top: 35px;
    color: #a78bfa;
    font-size: 13px;
    letter-spacing: 2px;
}

/* MOBILE */

@media(max-width:768px) {

    .nav-links {
        display: none;
        position: absolute;
        top: 70px;
        left: 0;
        width: 100%;
        background: #101426;
        padding: 30px;
        flex-direction: column;
        text-align: center;
    }

    .nav-links.active {
        display: flex;
    }

    .menu-btn {
        display: block;
    }

    .hero h1 {
        letter-spacing: -2px;
    }

    .about-container {
        grid-template-columns: 1fr;
    }

    section {
        padding: 75px 6%;
    }

    .section-title {
        font-size: 30px;
    }

    .contact-box {
        padding: 30px 20px;
    }
}

</style>
</head>

<body>

<!-- NAVIGATION -->

<nav>

<div class="logo">HMB.</div>

<div class="nav-links" id="navLinks">
<a href="#home">HOME</a>
<a href="#about">ABOUT</a>
<a href="#skills">SKILLS</a>
<a href="#projects">PROJECTS</a>
<a href="#contact">CONTACT</a>
</div>

<button class="menu-btn" onclick="toggleMenu()">☰</button>

</nav>


<!-- HERO -->

<section class="hero" id="home">

<div class="reveal">

<div class="badge">
✦ WELCOME TO MY DIGITAL UNIVERSE
</div>

<h1>
THINK.<br>
<span class="gradient">CREATE.</span><br>
INNOVATE.
</h1>

<p>
Welcome to my world of technology, creativity and innovation.
I believe every great idea begins with curiosity and becomes
reality through knowledge, dedication and creativity.
</p>

<div class="buttons">

<a href="#about" class="btn btn-primary">
DISCOVER MORE →
</a>

<a href="#projects" class="btn btn-outline">
EXPLORE PROJECTS
</a>

</div>

<div class="clock" id="clock">
Loading digital time...
</div>

</div>

</section>


<!-- ABOUT -->

<section id="about">

<h2 class="section-title reveal">
ABOUT <span class="gradient">ME</span>
</h2>

<p class="section-subtitle reveal">
The person behind the ideas.
</p>

<div class="about-container reveal">

<div class="profile-box">

<!-- REPLACE THIS WITH YOUR PHOTO -->

<img src="profile.jpg" alt="Hassan Muhammad Baba"
onerror="this.style.display='none';document.getElementById('placeholder').style.display='block'">

<div class="profile-placeholder" id="placeholder" style="display:none">
👨‍💻
</div>

</div>

<div class="about-text">

<h3>Hello, I'm <span class="gradient">Hassan.</span></h3>

<p>
I am a Computer Science student at Federal University Gashua,
passionate about technology, programming and the digital world.

My journey is driven by curiosity, continuous learning
and the desire to turn ideas into meaningful digital experiences.

I believe technology is not just about writing code.
It is about solving problems and creating opportunities.
</p>

</div>

</div>

</section>


<!-- SKILLS -->

<section id="skills">

<h2 class="section-title reveal">
MY <span class="gradient">TECHNOLOGIES</span>
</h2>

<p class="section-subtitle reveal">
Tools and technologies on my learning journey.
</p>

<div class="skills reveal">

<div class="skill">HTML5</div>
<div class="skill">CSS3</div>
<div class="skill">JavaScript</div>
<div class="skill">C++</div>
<div class="skill">Python</div>
<div class="skill">Java</div>
<div class="skill">GitHub</div>
<div class="skill">Web Development</div>

</div>

</section>


<!-- PROJECTS -->

<section id="projects">

<h2 class="section-title reveal">
MY <span class="gradient">PROJECTS</span>
</h2>

<p class="section-subtitle reveal">
A collection of ideas becoming reality.
</p>

<div class="projects">

<div class="project-card reveal">

<div class="project-icon">🌐</div>

<h3>Web Development</h3>

<p>
Creating beautiful, responsive and interactive
websites using modern web technologies.
</p>

</div>


<div class="project-card reveal">

<div class="project-icon">💻</div>

<h3>Programming</h3>

<p>
Exploring programming languages and developing
solutions to real-world problems.
</p>

</div>


<div class="project-card reveal">

<div class="project-icon">🚀</div>

<h3>Future Projects</h3>

<p>
Building innovative digital products,
applications and creative technology projects.
</p>

</div>

</div>

</section>


<!-- CONTACT -->

<section id="contact">

<h2 class="section-title reveal">
LET'S <span class="gradient">CONNECT</span>
</h2>

<div class="contact-box reveal">

<h2>Have an idea?</h2>

<p>
Great things happen when creative minds connect.
Let's learn, build and create something extraordinary.
</p>

<a href="mailto:your-hassanmbabanguru@gmail.com"
class="btn btn-primary">
SEND ME AN EMAIL →
</a>

</div>

</section>


<!-- FOOTER -->

<footer>

<p>© 2026 HMB DIGITAL UNIVERSE</p>

<p style="margin-top:10px">
Designed with creativity, powered by curiosity.
</p>

</footer>


<script>

// MOBILE MENU

function toggleMenu() {
document.getElementById("navLinks").classList.toggle("active");
}

// CLOSE MENU AFTER CLICK

document.querySelectorAll(".nav-links a").forEach(link => {
link.addEventListener("click", () => {
document.getElementById("navLinks").classList.remove("active");
});
});

// LIVE DIGITAL CLOCK

function updateClock() {

const now = new Date();

document.getElementById("clock").textContent =
now.toLocaleTimeString();

}

setInterval(updateClock,1000);
updateClock();

// SCROLL ANIMATION

const observer = new IntersectionObserver(entries => {

entries.forEach(entry => {

if(entry.isIntersecting) {
entry.target.classList.add("show");
}

});

});

document.querySelectorAll(".reveal").forEach(element => {
observer.observe(element);
});

</script>

</body>
</html>
