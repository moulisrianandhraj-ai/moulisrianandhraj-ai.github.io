# moulisrianandhraj-ai.github.io
My personal portfolio 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Moulisri A | Personal Portfolio</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: 'Segoe UI', Arial, sans-serif;
  background: #f5f7fc;
  color: #25334a;
  line-height: 1.7;
}

nav {
  background: #101b32;
  padding: 18px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: sticky;
  top: 0;
  z-index: 10;
}

.logo {
  color: #ffffff;
  font-size: 25px;
  font-weight: bold;
}

nav a {
  color: #d5dfef;
  text-decoration: none;
  margin-left: 20px;
  font-size: 14px;
}

nav a:hover {
  color: #79aaff;
}

.hero {
  background: linear-gradient(135deg, #101b32, #244b78);
  color: white;
  padding: 105px 9%;
  min-height: 450px;
  display: flex;
  align-items: center;
}

.hero-content {
  max-width: 700px;
}

.hero .intro {
  color: #a9c9ff;
  letter-spacing: 3px;
  font-weight: bold;
}

.hero h1 {
  font-size: clamp(40px, 7vw, 65px);
  margin: 12px 0;
}

.hero h2 {
  color: #c5d8f5;
  font-size: 23px;
  font-weight: normal;
}

.hero p {
  color: #d4dfed;
  margin: 20px 0;
  max-width: 570px;
}

.btn {
  display: inline-block;
  background: #8db7ff;
  color: #101b32;
  text-decoration: none;
  padding: 12px 25px;
  border-radius: 7px;
  font-weight: bold;
  margin-top: 12px;
}

section {
  max-width: 1050px;
  margin: auto;
  padding: 75px 25px;
}

.section-title {
  font-size: 30px;
  color: #17365f;
  margin-bottom: 12px;
}

.line {
  width: 55px;
  height: 4px;
  background: #588bd3;
  margin-bottom: 28px;
  border-radius: 5px;
}

.about-box {
  background: white;
  padding: 30px;
  border-radius: 14px;
  box-shadow: 0 5px 22px rgba(30,50,80,.06);
}

.skills {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.skill {
  background: #e7effc;
  color: #244c7d;
  padding: 11px 18px;
  border-radius: 7px;
  font-weight: 600;
  font-size: 14px;
}

.projects {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 22px;
}

.project-card {
  background: white;
  padding: 25px;
  border-radius: 13px;
  border: 1px solid #e7edf6;
  box-shadow: 0 5px 18px rgba(30,50,80,.05);
  transition: transform .25s;
}

.project-card:hover {
  transform: translateY(-5px);
}

.project-card h3 {
  color: #214b7c;
  margin-bottom: 10px;
}

.project-card p {
  color: #65738a;
  font-size: 14px;
}

.contact-box {
  background: #152b4b;
  color: white;
  padding: 35px;
  border-radius: 14px;
}

.contact-box h2 {
  color: white;
  margin-bottom: 15px;
}

.contact-box p {
  margin: 8px 0;
  color: #d4dfed;
}

.contact-box a {
  color: #a9c9ff;
  text-decoration: none;
}

footer {
  text-align: center;
  background: #101b32;
  color: #b8c6db;
  padding: 25px;
  font-size: 13px;
}

@media(max-width:650px) {
  nav {
    padding: 15px;
    flex-wrap: wrap;
    gap: 12px;
  }

  nav a {
    margin-left: 8px;
    font-size: 12px;
  }

  .hero {
    padding: 75px 25px;
  }

  .hero h2 {
    font-size: 19px;
  }

  .projects {
    grid-template-columns: 1fr;
  }

  section {
    padding: 50px 20px;
  }
}
</style>
</head>

<body>

<nav>
  <div class="logo">MA.</div>
  <div>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<header class="hero" id="home">
  <div class="hero-content">
    <div class="intro">HELLO, I'M</div>

    <h1>Moulisri A.</h1>

    <h2>Electronics & Communication Engineering Student</h2>

    <p>
      Passionate about electronics, embedded systems,
      programming and developing innovative engineering
      solutions. Learning today, building tomorrow.
    </p>

    <a href="#projects" class="btn">Explore My Projects →</a>
  </div>
</header>

<section id="about">
  <h2 class="section-title">About Me</h2>
  <div class="line"></div>

  <div class="about-box">
    <p>
      I am a first-year B.E. Electronics and Communication
      Engineering student at KPRIET, Coimbatore.

      I enjoy exploring technology, learning new skills
      and working on practical engineering projects.
      My interests include electronics, Arduino,
      embedded systems and programming.
    </p>
  </div>
</section>

<section id="skills">
  <h2 class="section-title">My Skills</h2>
  <div class="line"></div>

  <div class="skills">
    <span class="skill">C Programming</span>
    <span class="skill">Arduino</span>
    <span class="skill">Basic Electronics</span>
    <span class="skill">Sensor Interfacing</span>
    <span class="skill">Problem Solving</span>
    <span class="skill">Teamwork</span>
  </div>
</section>

<section id="projects">
  <h2 class="section-title">My Projects</h2>
  <div class="line"></div>

  <div class="projects">

    <div class="project-card">
      <h3>01. Drain Guard</h3>
      <p>
        An Arduino Uno based drainage monitoring
        project using an ultrasonic sensor and
        float switch to monitor water levels and
        identify potential drainage blockages.
      </p>
    </div>

    <div class="project-card">
      <h3>02. Solar Tracking System</h3>
      <p>
        A renewable energy project designed to
        track sunlight and adjust solar panel
        direction for better sunlight exposure.
      </p>
    </div>

    <div class="project-card">
      <h3>03. Ultrasonic Object Detection</h3>
      <p>
        A sensor-based project that uses
        ultrasonic technology to detect objects
        and measure distance.
      </p>
    </div>

    <div class="project-card">
      <h3>04. Water Turbidity Testing</h3>
      <p>
        A project focused on testing water
        turbidity to understand water clarity
        and quality.
      </p>
    </div>

  </div>
</section>

<section id="certificates">
  <h2 class="section-title">Certificates & Achievements</h2>
  <div class="line"></div>

  <div class="about-box">
    <p>
      Technical certifications and learning
      achievements will be added here.
    </p>
  </div>
</section>

<section id="contact">
  <div class="contact-box">
    <h2>Let's Connect</h2>
    <p>Thank you for visiting my portfolio!</p>
    <p>GitHub:
      <a href="https://github.com/moulisrianandhraj-ai">
        Visit my GitHub
      </a>
    </p>
    <p>LinkedIn: Add your LinkedIn profile link</p>
    <p>Email: Add your professional email</p>
  </div>
</section>

<footer>
  <p>© 2026 Moulisri A. | Designed with passion.</p>
</footer>

</body>
</html>
