<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Laxman Sah - Portfolio</title>
    <link rel="stylesheet" href="style.css">
    <script defer src="script.js"></script>
</head>

<body class="dark">

<!-- HEADER -->
<header>
    <h2 class="logo">Laxman<span>Sah</span></h2>

    <nav id="nav-menu">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
        <button id="theme-toggle">🌙</button>
    </nav>

    <!-- Mobile Menu -->
    <div class="hamburger" id="hamburger">
        ☰
    </div>
</header>

<!-- HERO SECTION -->
<section id="home" class="hero">
    <div class="hero-text">
        <h1>Hello, I'm <span>Laxman Sah</span></h1>
        <p>I am a Class 12 student passionate about coding and technology.</p>
        <a href="#contact" class="btn">Contact Me</a>
        <a href="Laxman-CV.pdf" download class="btn-outline">Download CV</a>
    </div>

    <div class="hero-img">
        <img src="your-photo.jpg" alt="Your Photo">
    </div>
</section>

<!-- ABOUT -->
<section id="about" class="about hidden">
    <h2>About Me</h2>
    <p>
        I'm Laxman Sah, a Class 12 student who loves technology, video editing, and web development.
        I enjoy learning new things and building creative projects.
    </p>
</section>

<!-- SKILLS -->
<section id="skills" class="skills hidden">
    <h2>My Skills</h2>
    <div class="skill-box">
        <span>HTML</span>
        <span>CSS</span>
        <span>Java</span>
        <span>Video Editing</span>
        <span>Coding</span>
        <span>JavaScript</span>
        <span>Web Design</span>
        <span>Responsive UI</span>
    </div>
</section>

<!-- PROJECTS -->
<section id="projects" class="projects hidden">
    <h2>My Projects</h2>

    <div class="project-card">
        <h3>College Computer Project</h3>
        <p>This is the official computer project assigned by my college.</p>
    </div>

    <div class="project-card">
        <h3>Personal Portfolio Website</h3>
        <p>A modern and fully responsive personal portfolio built in HTML, CSS & JS.</p>
    </div>
</section>

<!-- CONTACT -->
<section id="contact" class="contact hidden">
    <h2>Contact Me</h2>
    <p>You can reach me through my YouTube link:</p>

    <a href="https://www.youtube.com/results?search_query=relax+gamer+98" 
       class="btn" target="_blank">
       Visit My YouTube
    </a>
</section>

<!-- FOOTER -->
<footer>
    <p>© 2025 Laxman Sah | All Rights Reserved</p>
</footer>

</body>
</html>
/* BASIC RESET */
*{margin:0;padding:0;box-sizing:border-box;font-family:"Poppins",sans-serif;}
body{transition:0.5s;background:#0d0d0d;color:#fff;}
body.light{background:#f2f2f2;color:#000;}

/* HEADER */
header{
    display:flex;justify-content:space-between;align-items:center;
    padding:20px 50px;position:fixed;width:100%;top:0;z-index:1000;
    background:rgba(255,255,255,0.05);backdrop-filter:blur(10px);
}
header nav a{
    margin-left:25px;text-decoration:none;color:inherit;font-weight:500;
}
header nav{display:flex;align-items:center;}
#theme-toggle{margin-left:20px;padding:5px 15px;border:none;border-radius:5px;}
#theme-toggle:hover{cursor:pointer;}

/* MOBILE MENU */
.hamburger{display:none;font-size:30px;cursor:pointer;}
@media(max-width:800px){
    nav{display:none;position:absolute;top:80px;right:30px;
        background:#111;padding:20px;border-radius:10px;
        display:flex;flex-direction:column;gap:15px;}
    .hamburger{display:block;}
}

/* HERO SECTION */
.hero{
    height:100vh;display:flex;justify-content:space-between;align-items:center;
    padding:0 50px;padding-top:100px;
}
.hero-text h1 span{color:#00eaff;text-shadow:0 0 10px #00eaff;}
.btn{
    display:inline-block;background:#00eaff;color:#000;padding:10px 25px;
    border-radius:5px;margin-top:20px;text-decoration:none;font-weight:600;
    transition:0.3s;
}
.btn:hover{background:#fff;}
.btn-outline{
    display:inline-block;margin-left:10px;padding:10px 25px;
    border:2px solid #00eaff;color:#00eaff;border-radius:5px;text-decoration:none;
}
.btn-outline:hover{background:#00eaff;color:black;}

/* IMAGE */
.hero-img img{
    width:260px;height:260px;border-radius:50%;
    border:3px solid #00eaff;box-shadow:0 0 20px #00eaff;
}

/* SECTIONS */
section{padding:100px 50px;}
h2{margin-bottom:20px;color:#00eaff;text-shadow:0 0 8px #00eaff;}

/* SKILLS */
.skill-box{display:flex;flex-wrap:wrap;gap:15px;}
.skill-box span{
    padding:10px 18px;background:#131313;border-radius:5px;
    border:1px solid #00eaff;
}

/* PROJECT CARDS */
.project-card{
    padding:20px;background:#111;border-left:5px solid #00eaff;
    margin-bottom:20px;border-radius:5px;
}

/* FOOTER */
footer{text-align:center;padding:20px;background:#000;}

/* ANIMATIONS */
.hidden{opacity:0;transform:translateY(60px);transition:1s;}
.show{opacity:1;transform:translateY(0);}
// MOBILE MENU
const hamburger = document.getElementById("hamburger");
const navMenu = document.getElementById("nav-menu");

hamburger.addEventListener("click", () => {
    navMenu.style.display = navMenu.style.display === "flex" ? "none" : "flex";
});

// THEME SWITCH
const toggle = document.getElementById("theme-toggle");
const body = document.body;

toggle.onclick = () => {
    body.classList.toggle("light");
    toggle.textContent = body.classList.contains("light") ? "☀️" : "🌙";
};

// SCROLL ANIMATION
const sections = document.querySelectorAll("section");

const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
        if(entry.isIntersecting){
            entry.target.classList.add("show");
        }
    });
},{ threshold: 0.3 });

sections.forEach(sec => observer.observe(sec));
your-photo.jpg
Laxman-CV.pdf
