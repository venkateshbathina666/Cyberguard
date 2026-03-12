<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CyberShield</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500&family=Roboto&display=swap" rel="stylesheet">

<style>

body{
    margin:0;
    font-family:Roboto;
    background:#0a0f1c;
    color:white;
    scroll-behavior:smooth;
}

header{
    position:sticky;
    top:0;
    background:#050816;
    display:flex;
    justify-content:space-between;
    padding:15px 40px;
    border-bottom:1px solid #00ffe7;
}

nav a{
    color:white;
    margin:0 15px;
    text-decoration:none;
}

nav a:hover{
    color:#00ffe7;
}

.hero{
    height:90vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    background:linear-gradient(#050816,#0b1b34);
}

.hero h1{
    font-family:Orbitron;
    font-size:50px;
    color:#00ffe7;
}

.section{
    padding:60px 40px;
}

.services{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
    gap:20px;
}

.card{
    background:#10172b;
    padding:20px;
    border-radius:10px;
    border:1px solid #00ffe7;
    transition:0.3s;
}

.card:hover{
    transform:translateY(-10px);
    box-shadow:0 0 20px #00ffe7;
}

footer{
    text-align:center;
    padding:20px;
    background:#050816;
}

input,textarea{
    width:100%;
    padding:10px;
    margin:10px 0;
    border:none;
}

button{
    background:#00ffe7;
    border:none;
    padding:10px 20px;
}

</style>
</head>

<body>

<header>
<h2>CyberShield</h2>
<nav>
<a href="#home">Home</a>
<a href="#about">About</a>
<a href="#services">Services</a>
<a href="#blog">Blog</a>
<a href="#tools">Tools</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero" id="home">
<div>
<h1>Protecting the Digital World</h1>
<p>Advanced cybersecurity solutions for modern threats.</p>
</div>
</section>

<section class="section" id="about">
<h2>About Us</h2>
<p>CyberShield provides cutting-edge cybersecurity solutions to protect organizations from evolving digital threats.</p>
</section>

<section class="section" id="services">
<h2>Services</h2>
<div class="services">
<div class="card">Network Security</div>
<div class="card">Ethical Hacking</div>
<div class="card">Malware Analysis</div>
<div class="card">Data Protection</div>
<div class="card">Security Consulting</div>
</div>
</section>

<section class="section" id="blog">
<h2>Cyber Blog</h2>
<p>Latest updates on cyber threats, hacking prevention, and security tips.</p>
</section>

<section class="section" id="tools">
<h2>Security Tools</h2>
<p>Explore cybersecurity resources and professional tools.</p>
</section>

<section class="section" id="contact">
<h2>Contact Us</h2>

<form>
<input type="text" placeholder="Name">
<input type="email" placeholder="Email">
<textarea placeholder="Message"></textarea>
<button>Send Message</button>
</form>

</section>

<footer>
<p>© 2026 CyberShield | Stay Secure</p>
</footer>

</body>
</html>
