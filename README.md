
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nilesh Kumar | <a href="url">link text</a>SolankiNileshkumar.com

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #081225;
    color: white;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: #101d35;
    position: sticky;
    top: 0;
}

.logo {
    color: #00d9ff;
    font-size: 25px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

nav a:hover {
    color: #00d9ff;
}

.hero {
    min-height: 85vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 30px;
    background: linear-gradient(135deg,#081225,#153b65);
}

.hero h1 {
    font-size: 55px;
    margin-bottom: 15px;
}

.hero h1 span {
    color: #00d9ff;
}

.hero p {
    color: #cbd5e1;
    font-size: 19px;
}

.btn {
    display: inline-block;
    margin-top: 25px;
    padding: 13px 28px;
    background: #00c8ee;
    color: #081225;
    border-radius: 30px;
    text-decoration: none;
    font-weight: bold;
}

section {
    padding: 75px 10%;
    text-align: center;
}

h2 {
    color: #00d9ff;
    font-size: 32px;
    margin-bottom: 25px;
}

.about p {
    max-width: 700px;
    margin: auto;
    line-height: 1.8;
    color: #cbd5e1;
}

.skills, .projects {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    background: #152642;
    padding: 25px;
    border-radius: 15px;
    width: 220px;
    border: 1px solid #24466c;
}

.card h3 {
    color: #00d9ff;
    margin-bottom: 12px;
}

.card p {
    color: #cbd5e1;
}

.contact p {
    margin: 12px;
    color: #cbd5e1;
}

footer {
    text-align: center;
    padding: 25px;
    background: #101d35;
    color: #9caec5;
}
</style>
</head>

<body>

<header>
    <div class="logo">NILESH.</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<div class="hero" id="home">
    <h1>Hello, I'm <span>Nilesh Kumar</span></h1>
    <p>Student | Technology Lover | Future Developer</p>
    <a href="#about" class="btn">Explore My Website</a>
</div>

<section class="about" id="about">
    <h2>About Me</h2>
    <p>
        Hello! My name is Nilesh Kumar.
        I am interested in technology, computers,
        gaming, website development and creative projects.
        I love learning new things and building something amazing.
    </p>
</section>

<section id="skills">
    <h2>My Skills & Interests</h2>
    <div class="skills">
        <div class="card"><h3>HTML</h3><p>Website Development</p></div>
        <div class="card"><h3>Python</h3><p>Programming</p></div>
        <div class="card"><h3>Gaming</h3><p>Gaming Enthusiast</p></div>
        <div class="card"><h3>Creativity</h3><p>New Ideas & Projects</p></div>
    </div>
</section>

<section id="projects">
    <h2>My Projects</h2>
    <div class="projects">
        <div class="card">
            <h3>My First Website</h3>
            <p>A personal HTML website.</p>
        </div>
        <div class="card">
            <h3>Python Games</h3>
            <p>Fun games created with Python.</p>
        </div>
        <div class="card">
            <h3>Agri Farmer</h3>
            <p>A farming information project.</p>
        </div>
    </div>
</section>

<section class="contact" id="contact">
    <h2>Contact Me</h2>
    <p>Name: Nilesh Kumar</p>
    <p>Email: Add your email here</p>
    <a href="mailto:your-email@example.com" class="btn">
        Send Email
    </a>
</section>

<footer>
    © 2026 Nilesh Kumar | All Rights Reserved
</footer>

</body>
</html>
