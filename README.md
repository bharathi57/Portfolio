<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bharathi K – HR & People Operations Portfolio</title>

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <style>

    /* --- your existing CSS here --- */
    
    /* ----------------------------------------
       CONTACT GRID ALIGNMENT FIX (ADD THIS)
    -----------------------------------------*/
    .contact {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 40px;
      align-items: flex-start;
    }
    
    .contact-left p {
      font-size: 16px;
      margin-bottom: 10px;
      color: #e5e7eb;
    }
    
    .contact-left strong {
      color: #93c5fd;
    }
    
    .resume-btn {
      display: inline-block;
      margin-top: 20px;
      padding: 14px 36px;
      border-radius: 50px;
      background: linear-gradient(90deg, #0ea5e9, #2563eb);
      color: #ffffff;
      font-size: 16px;
      font-weight: 600;
      box-shadow: 0 12px 28px rgba(37, 99, 235, 0.7);
      transition: 0.25s ease;
    }
    
    .resume-btn:hover {
      transform: translateY(-3px) scale(1.03);
      filter: brightness(1.1);
      box-shadow: 0 16px 38px rgba(37, 99, 235, 0.9);
    }
    
    .contact-left {
      opacity: 0;
      transform: translateX(-40px);
      transition: all .9s ease;
    }
    
    .contact-left.active {
      opacity: 1;
      transform: translateX(0);
    }
    
    .contact-card {
      opacity: 0;
      transform: translateX(40px);
      transition: all .9s ease;
    }
    
    .contact-card.active {
      opacity: 1;
      transform: translateX(0);
    }
    
    /* Mobile */
    @media (max-width: 900px) {
      .contact {
        grid-template-columns: 1fr;
      }
    }
    
        /* Linkedin Button */

    .linkedin-btn {
  display: inline-block;
  padding: 8px 18px;
  border-radius: 50px;
  background: linear-gradient(90deg, #2563eb, #1d4ed8);
  color: #ffffff;
  font-size: 14px;
  font-weight: 500;
  text-decoration: none;
  box-shadow: 0 6px 16px rgba(37, 99, 235, 0.6);
  transition: 0.25s ease;
}

.linkedin-btn:hover {
  transform: translateY(-2px);
  filter: brightness(1.1);
  box-shadow: 0 10px 22px rgba(37, 99, 235, 0.85);
}
.resume-download {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 25px;
}

    </style>    

  <style>
    /* ------------------------ RESET & GLOBAL ------------------------ */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Poppins", sans-serif;
      background: #020617;
      color: #e5e7eb;
      overflow-x: hidden;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    ul {
      list-style: none;
    }

    h1, h2, h3, h4 {
      color: #60a5fa;
    }

    /* ------------------------ NAVBAR ------------------------ */
    nav {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 70px;
      padding: 0 6vw;
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: rgba(15, 23, 42, 0.9);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(148, 163, 184, 0.2);
      z-index: 1000;
    }

    .logo {
      font-size: 22px;
      font-weight: 600;
      color: #60a5fa;
    }

    .nav-links a {
      margin-left: 26px;
      font-size: 15px;
      color: #e5e7eb;
      position: relative;
      transition: color 0.3s ease;
    }

    .nav-links a:hover {
      color: #60a5fa;
    }

    .nav-links a.active {
      color: #60a5fa;
    }

    .nav-links a.active::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -6px;
      width: 100%;
      height: 2px;
      background: #60a5fa;
      border-radius: 999px;
    }

    /* ------------------------ SECTIONS ------------------------ */
    section {
      padding: 110px 10vw 80px;
      min-height: auto;
    }

    .section-title {
      font-size: 32px;
      margin-bottom: 12px;
    }

    .section-subtitle {
      font-size: 16px;
      color: #9ca3af;
      margin-bottom: 32px;
    }

    /* ------------------------ HERO ------------------------ */
    #home {
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      position: relative;
      overflow: hidden;
      padding-top: 70px;
    }

    #home::before {
      content: "";
      position: absolute;
      width: 900px;
      height: 900px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(37, 99, 235, 0.35), transparent 60%);
      top: -200px;
      left: -250px;
      filter: blur(6px);
      animation: floatGlow 18s infinite alternate ease-in-out;
    }

    #home::after {
      content: "";
      position: absolute;
      width: 800px;
      height: 800px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(56, 189, 248, 0.25), transparent 60%);
      bottom: -250px;
      right: -220px;
      filter: blur(6px);
      animation: floatGlow 20s infinite alternate-reverse ease-in-out;
    }

    @keyframes floatGlow {
      0% { transform: translateY(0) translateX(0) scale(1); }
      100% { transform: translateY(-30px) translateX(40px) scale(1.05); }
    }

    .hero-inner {
      position: relative;
      z-index: 2;
      max-width: 800px;
    }

    .hero-name {
      font-size: clamp(42px, 6vw, 70px);
      font-weight: 700;
      letter-spacing: 0.04em;
      margin-bottom: 10px;
    }

    .hero-typing {
      font-size: 18px;
      color: #cbd5f5;
      min-height: 26px;
    }

    .hero-typing span {
      border-right: 2px solid #60a5fa;
      padding-right: 2px;
      animation: blink 0.8s infinite;
    }

    @keyframes blink {
      0%, 50% { border-color: #60a5fa; }
      50.01%, 100% { border-color: transparent; }
    }

    .hero-text {
      margin-top: 18px;
      color: #9ca3af;
      line-height: 1.6;
      font-size: 16px;
    }

    .hero-btn {
      margin-top: 30px;
      padding: 14px 40px;
      border-radius: 999px;
      border: none;
      background: linear-gradient(90deg, #2563eb, #1d4ed8);
      color: #f9fafb;
      font-size: 16px;
      font-weight: 500;
      cursor: pointer;
      box-shadow: 0 12px 30px rgba(37, 99, 235, 0.45);
      transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;
    }

    .hero-btn:hover {
      transform: translateY(-3px) scale(1.03);
      filter: brightness(1.1);
      box-shadow: 0 18px 40px rgba(37, 99, 235, 0.65);
    }

    .hero-orbit {
      position: absolute;
      width: 360px;
      height: 360px;
      border-radius: 50%;
      border: 1px dashed rgba(148, 163, 184, 0.35);
      top: 52%;
      left: 50%;
      transform: translate(-50%, -50%);
      animation: orbit 26s linear infinite;
      z-index: 1;
      pointer-events: none;
    }

    @keyframes orbit {
      from { transform: translate(-50%, -50%) rotate(0deg); }
      to   { transform: translate(-50%, -50%) rotate(360deg); }
    }

    .hero-dot {
      position: absolute;
      width: 10px;
      height: 10px;
      border-radius: 999px;
      background: #60a5fa;
      top: 0;
      left: 50%;
      transform: translateX(-50%);
      box-shadow: 0 0 16px rgba(59, 130, 246, 0.9);
    }

    /* ------------------------ REVEAL ANIMATIONS ------------------------ */
    .reveal {
      opacity: 0;
      transform: translateY(40px);
      transition: all 0.9s cubic-bezier(0.19, 1, 0.22, 1);
    }

    .reveal.active {
      opacity: 1;
      transform: translateY(0);
    }

    .fade-left { transform: translateX(-40px); }
    .fade-right { transform: translateX(40px); }
    .scale-in { transform: scale(0.95); }

    .fade-left.active,
    .fade-right.active {
      transform: translateX(0);
    }

    .scale-in.active {
      transform: scale(1);
    }

    /* ------------------------ ABOUT ------------------------ */
    .about-wrap {
      display: grid;
      grid-template-columns: minmax(0, 1.1fr) minmax(0, 1.6fr);
      gap: 40px;
      align-items: center;
    }

    .profile-box {
      width: 100%;
      min-height: 280px;
      border-radius: 24px;
      background: radial-gradient(circle at top left, #2563eb, #1d4ed8);
      box-shadow: 0 18px 40px rgba(30, 64, 175, 0.7);
      position: relative;
      overflow: hidden;
      padding: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .profile-img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 20px;
    }

    .profile-box::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(to bottom right, rgba(15,23,42,0.1), transparent);
      pointer-events: none;
    }

    .about-text p {
      font-size: 16px;
      color: #d1d5db;
      line-height: 1.7;
      margin-bottom: 12px;
    }

    .tag-row {
      margin-top: 12px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .tag {
      font-size: 13px;
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.5);
      color: #e5e7eb;
      background: rgba(15, 23, 42, 0.7);
    }

    /* ------------------------ EXPERIENCE ------------------------ */
    .timeline {
      display: grid;
      gap: 24px;
    }

    .experience-card {
      background: #020617;
      border-radius: 18px;
      padding: 22px 24px;
      border: 1px solid rgba(148, 163, 184, 0.35);
      box-shadow: 0 16px 35px rgba(15, 23, 42, 0.7);
      position: relative;
      overflow: hidden;
    }

    .experience-card::before {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at top left, rgba(56, 189, 248, 0.08), transparent 60%);
      opacity: 0;
      transition: opacity 0.4s ease;
      pointer-events: none;
    }

    .experience-card:hover::before {
      opacity: 1;
    }

    .experience-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 6px;
      margin-bottom: 8px;
    }

    .experience-role {
      font-size: 18px;
      font-weight: 600;
    }

    .experience-meta {
      font-size: 13px;
      color: #9ca3af;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      font-size: 12px;
      border-radius: 999px;
      border: 1px solid rgba(96, 165, 250, 0.7);
      padding: 3px 10px;
      color: #bfdbfe;
      background: rgba(15, 23, 42, 0.9);
      margin-top: 4px;
    }

    .experience-card ul {
      margin-top: 10px;
      padding-left: 20px;
      color: #d1d5db;
      font-size: 14px;
      line-height: 1.6;
      list-style: disc;
    }

    .experience-card ul li {
      margin-bottom: 6px;
    }

    .achievements-title {
      margin-top: 14px;
      font-size: 14px;
      font-weight: 600;
      color: #93c5fd;
    }

    .achievements-list {
      margin-top: 6px;
      padding-left: 20px;
      font-size: 14px;
      color: #d1d5db;
      list-style: disc;
    }

    /* ------------------------ SKILLS ------------------------ */
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 18px;
    }

    .skill-card {
      background: #020617;
      border-radius: 16px;
      padding: 16px 18px;
      border: 1px solid rgba(148, 163, 184, 0.4);
      box-shadow: 0 12px 28px rgba(15, 23, 42, 0.7);
      position: relative;
      overflow: hidden;
      transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
    }

    .skill-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 18px 40px rgba(30, 64, 175, 0.8);
      border-color: rgba(96, 165, 250, 0.9);
    }

    .skill-title {
      font-size: 15px;
      font-weight: 600;
      margin-bottom: 4px;
    }

    .skill-detail {
      font-size: 13px;
      color: #9ca3af;
    }

    /* ------------------------ PROJECTS ------------------------ */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 18px;
    }

    .project-card {
      background: #020617;
      border-radius: 16px;
      padding: 18px;
      border: 1px solid rgba(148, 163, 184, 0.4);
      box-shadow: 0 12px 30px rgba(15, 23, 42, 0.9);
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .project-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 20px 40px rgba(37, 99, 235, 0.7);
    }

    .project-card span {
      font-size: 12px;
      color: #9ca3af;
    }

    .project-card p {
      margin-top: 6px;
      font-size: 14px;
      color: #d1d5db;
    }

    /* ------------------------ CERTIFICATIONS ------------------------ */

.cert-wrap {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
}

/* Default state: NO SHADOW (matches Skills behavior) */
.certificate {
  background: #020617;
  border-radius: 16px;
  padding: 14px 16px;
  border: 1px solid rgba(129, 140, 248, 0.7);
  box-shadow: none !important;     /* Remove always-on shadow */
  font-size: 13px;
  color: #e0f2fe;
  display: flex;
  align-items: flex-start;
  gap: 10px;
  transition: transform 0.25s ease, 
              box-shadow 0.25s ease, 
              border-color 0.25s ease;
}

/* Hover state — identical look to Skills */
.certificate:hover {
  transform: translateY(-4px);
  box-shadow: 0 18px 40px rgba(30, 64, 175, 0.85) !important;
  border-color: rgba(191, 219, 254, 0.9);
}

/* Small glowing dot */
.certificate-dot {
  width: 8px;
  height: 8px;
  border-radius: 999px;
  background: #bfdbfe;
  box-shadow: 0 0 10px rgba(191, 219, 254, 0.9);
  flex-shrink: 0;
  margin-top: 4px;
}

    

    /* ------------------------ EDUCATION ------------------------ */
    .edu-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 18px;
    }

    .edu-card {
      background: #020617;
      border-radius: 16px;
      padding: 18px;
      border: 1px solid rgba(148, 163, 184, 0.45);
      box-shadow: 0 12px 30px rgba(15, 23, 50, 0.9);
    }

    .edu-card h3 {
      margin-bottom: 4px;
    }

    .edu-card p {
      font-size: 14px;
      color: #d1d5db;
      margin-bottom: 3px;
    }

    /* ------------------------ CONTACT ------------------------ */
    .contact p {
      font-size: 15px;
      margin-bottom: 8px;
    }

    .contact-highlight {
      margin-top: 18px;
      background: rgba(15, 23, 42, 0.9);
      border-radius: 16px;
      border: 1px solid rgba(148, 163, 184, 0.6);
      padding: 16px 18px;
      font-size: 14px;
      color: #cbd5f5;
    }

    .contact-card {
      background: radial-gradient(circle at top left, #1f2937, #020617);
      border-radius: 20px;
      padding: 22px 24px;
      box-shadow: 0 18px 40px rgba(15, 23, 42, 0.9);
      border: 1px solid rgba(148, 163, 184, 0.7);
      max-width: 520px;
      margin-bottom: 24px;
    }

    .contact-card h3 {
      margin-bottom: 12px;
      font-size: 18px;
      color: #e5e7eb;
    }

    .contact-form label {
      font-size: 13px;
      color: #cbd5f5;
      margin-bottom: 4px;
      display: block;
    }

    .contact-form input,
    .contact-form textarea {
      width: 100%;
      background: #020617;
      border-radius: 10px;
      border: 1px solid rgba(148, 163, 184, 0.6);
      padding: 10px 12px;
      color: #e5e7eb;
      font-size: 13px;
      margin-bottom: 10px;
      outline: none;
      resize: vertical;
      min-height: 40px;
      transition: border 0.2s ease, box-shadow 0.2s ease;
    }

    .contact-form input:focus,
    .contact-form textarea:focus {
      border-color: rgba(96, 165, 250, 0.9);
      box-shadow: 0 0 0 1px rgba(96, 165, 250, 0.6);
    }

    .contact-btn {
      width: 100%;
      border: none;
      border-radius: 999px;
      padding: 10px 0;
      margin-top: 6px;
      background: linear-gradient(90deg, #2563eb, #1d4ed8);
      color: #f9fafb;
      font-size: 15px;
      font-weight: 500;
      cursor: pointer;
      box-shadow: 0 10px 26px rgba(37, 99, 235, 0.7);
      transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;
    }

    .contact-btn:hover {
      transform: translateY(-2px);
      filter: brightness(1.1);
      box-shadow: 0 16px 34px rgba(37, 99, 235, 0.9);
    }

    .contact-note {
      margin-top: 8px;
      font-size: 12px;
      color: #9ca3af;
    }

    .resume-download {
      margin-top: 30px;
      text-align: left;
    }

    .resume-btn {
      display: inline-block;
      padding: 12px 34px;
      border-radius: 999px;
      background: linear-gradient(90deg, #0ea5e9, #2563eb);
      color: #f9fafb;
      font-size: 15px;
      font-weight: 500;
      box-shadow: 0 14px 36px rgba(14, 115, 183, 0.7);
      transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;
    }

    .resume-btn:hover {
      transform: translateY(-3px);
      filter: brightness(1.08);
      box-shadow: 0 18px 40px rgba(37, 99, 205, 0.9);
    }

    /* ------------------------ FOOTER ------------------------ */
    footer {
      padding: 24px 10vw 30px;
      background: #020617;
      border-top: 1px solid rgba(148, 163, 184, 0.25);
      font-size: 13px;
      color: #6b7280;
      text-align: center;
    }

    /* ------------------------ RESPONSIVE ------------------------ */
    @media (max-width: 900px) {
      nav {
        padding: 0 4vw;
      }

      #home {
        padding: 90px 10vw 60px;
      }

      section {
        padding: 90px 7vw 60px;
      }

      .about-wrap {
        grid-template-columns: 1fr;
      }

      .profile-box {
        max-width: 330px;
        margin: 0 auto;
      }

      .cert-wrap {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    @media (max-width: 640px) {
      nav {
        justify-content: space-between;
        padding: 0 4vw;
      }

      .nav-links a {
        margin-left: 16px;
        font-size: 13px;
      }

      .hero-name {
        font-size: 40px;
      }

      .section-title {
        font-size: 26px;
      }

      .cert-wrap {
        grid-template-columns: 1fr;
      }
    }

      
      /* --------------------------------------------
   FINAL CONTACT LAYOUT & ALIGNMENT
---------------------------------------------*/

/* LEFT + RIGHT layout */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 360px;  
  gap: 40px;
  align-items: flex-start;
}

/* Quick Message Card (Right Side) */
.contact-card {
  max-width: 360px !important;
  padding: 18px 20px !important;
  border-radius: 18px !important;
  box-shadow: 0 12px 30px rgba(15, 23, 56, 0.9);
  margin-top: -50px !important;   /* adjust up/down here */
  transform: translateX(50px);    /* small right shift for alignment */
}

/* Labels */
.contact-card label {
  font-size: 12px !important;
  margin-bottom: 2px !important;
}

/* Inputs + Textarea */
.contact-card input,
.contact-card textarea {
  padding: 6px 8px !important;
  font-size: 13px !important;
  min-height: 30px !important;
}

/* Textarea height */
.contact-card textarea {
  height: 65px !important;
  resize: none;
}

/* Send Button */
.contact-card .contact-btn {
  padding: 8px 0 !important;
  font-size: 14px !important;
  margin-top: 6px !important;
}

/* LinkedIn + Resume Buttons Row */
.resume-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 80px !important;
}

/* LinkedIn Button */
.linkedin-btn {
  padding: 8px 18px !important;
  font-size: 14px !important;
  border-radius: 100px !important;
}

.linkedin-btn {
    margin-top: 18px !important;   /* moves LinkedIn button downward */
}


/* Mobile View */
@media (max-width: 900px) {
  .contact-grid {
    grid-template-columns: 1fr !important;
  }
  .contact-card {
    transform: translateX(0);
    margin-top: 20px !important;
    max-width: 100% !important;
  }
}



  </style>


</head>

<body>
  <!-- ------------------------ NAVBAR ------------------------ -->
  <nav>
    <div class="logo">Bharathi K</div>
    <div class="nav-links">
      <a href="#home" class="active">Home</a>
      <a href="#about">About</a>
      <a href="#experience">Experience</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#certifications">Certifications</a>
      <!--Add if we need EDUCATION MENU-->
      <a href="#contact">Contact</a>
    </div>
  </nav>

  <!-- ------------------------ HERO ------------------------ -->
  <section id="home">
    <div class="hero-orbit"><div class="hero-dot"></div></div>

    <div class="hero-inner">
      <div class="hero-name">Bharathi K</div>
      <div class="hero-typing">
        <span id="typing"></span>
      </div>
      <p class="hero-text">
        People Operations & HR professional specializing in onboarding, employee lifecycle management,
        HRIS, payroll inputs, benefits administration, and HR service delivery — committed to building
        a smooth and engaging employee experience.
      </p>
      <button class="hero-btn" onclick="document.getElementById('experience').scrollIntoView({behavior:'smooth'})">
        View My HR Experience
      </button>
    </div>
  </section>

  <!-- ------------------------ ABOUT ------------------------ -->
  <section id="about" class="reveal scale-in">
    <h2 class="section-title">About Me</h2>
    <p class="section-subtitle">Transforming organizations through people-centric HR operations.</p>

    <div class="about-wrap">
      <div class="profile-box reveal fade-left">
        <!-- Place bharathi-profile.jpg in the same folder as this HTML file -->
        <img src="bharathi-profile.jpg" alt="Bharathi Profile" class="profile-img">
      </div>

      <div class="about-text reveal fade-right">
        <p>
          People Operations professional specializing in onboarding experience, employee lifecycle coordination,
          and HR service delivery. Skilled in conducting HR orientations, supporting new joiners throughout
          probation, and collaborating with cross-functional teams to ensure smooth workplace integration.
        </p>
        <p>
          Experienced in HRIS data management, payroll input coordination, benefits and insurance support,
          policy communication, and building HR dashboards for workforce analytics. I enjoy designing HR processes
          that are not only compliant, but also human, inclusive, and easy to experience.
        </p>
        <div class="tag-row">
          <span class="tag">Onboarding Excellence</span>
          <span class="tag">Employee Experience</span>
          <span class="tag">HR Operations</span>
          <span class="tag">People & Culture</span>
        </div>
      </div>
    </div>
  </section>

  <!-- ------------------------ EXPERIENCE ------------------------ -->
  <section id="experience" class="reveal">
    <h2 class="section-title">Experience</h2>
    <p class="section-subtitle">End-to-end HR operations across onboarding, lifecycle, and employee support.</p>

    <div class="timeline">

      <!-- Omnicom / Annalect -->
      <div class="experience-card reveal fade-up">
        <div class="experience-header">
          <div>
            <div class="experience-role">Junior Associate – People Operations | People & Culture</div>
            <div class="experience-meta">Omnicom Global Solutions (Annalect India) · Mar 2025 – Present · Bengaluru</div>
            <div class="badge">Onboarding & Employee Experience</div>
          </div>
        </div>

        <ul>
          <li>Lead end-to-end employee onboarding operations from pre-onboarding documentation and system readiness to Day-1 induction.</li>
          <li>Conduct pre-onboarding engagement including welcome communication, culture introduction, and coordination of pre-joining documents.</li>
          <li>Facilitate orientation sessions covering organization structure, HRMS, attendance & leave, payroll, C&B, insurance, and tax planning.</li>
          <li>Act as primary SPOC for all new hires during onboarding and probation, resolving HR queries and ensuring consistent communication.</li>
          <li>Collaborate with HRBPs, IT, Admin, and Finance to ensure onboarding readiness: credentials, workspace, asset allocation, and BGV.</li>
          <li>Manage employee data accuracy in HRIS/HRMS systems with routine audits for compliance and data privacy.</li>
          <li>Coordinate payroll inputs, attendance validation, and benefits processing to ensure timely and accurate pay & statutory adherence.</li>
          <li>Serve as focal point for insurance and benefits administration, guiding employees on coverage, claims, and escalations.</li>
          <li>Prepare, maintain, and analyze HR trackers, MIS dashboards, and reports to support HRBP decision-making.</li>
          <li>Support engagement programs including cultural events, recognition initiatives, and wellness activities.</li>
          <li>Participate in policy communication and HR process enhancement, aligning with People & Culture frameworks.</li>
          <li>Conduct post-onboarding feedback analysis and recommend improvements for satisfaction and efficiency.</li>
          <li>Partner with HRBPs to support employees through onboarding to probation confirmation.</li>
          <li>Assist in HR audits, compliance reviews, and internal reporting, ensuring audit readiness.</li>
        </ul>

        <div class="achievements-title">Achievements</div>
        <ul class="achievements-list">
          <li>Standardized the onboarding tracker, reducing manual coordination time by ~25% and improving data accuracy.</li>
          <li>Enhanced new hire engagement using pre-onboarding communication templates and welcome kits.</li>
          <li>Recognized by leadership for delivering a positive, consistent onboarding experience aligned with Omnicom’s values.</li>
        </ul>
      </div>

      <!-- Onwords Smart Solutions -->
      <div class="experience-card reveal fade-up">
        <div class="experience-header">
          <div>
            <div class="experience-role">HR Executive</div>
            <div class="experience-meta">Onwords Smart Solutions · Jan 2024 – Jan 2025 · Coimbatore</div>
            <div class="badge">End-to-End HR Operations</div>
          </div>
        </div>

        <ul>
          <li>Managed end-to-end HR operations including onboarding coordination, documentation, HRIS updates, and employee file management.</li>
          <li>Facilitated smooth joining formalities with document validation, record creation, letter issuance, and induction sessions.</li>
          <li>Handled attendance & leave administration and prepared monthly payroll inputs in coordination with Finance.</li>
          <li>Served as key support contact for employees, resolving HR, policy, and workplace-related queries.</li>
          <li>Administered lifecycle processes such as confirmations, role changes, documentation updates, and HR system changes.</li>
          <li>Coordinated separation and exit processes including interviews, clearance workflows, asset retrieval, and F&F alignment.</li>
          <li>Supported performance management cycles via communication, follow-up, documentation, and record maintenance.</li>
          <li>Organized engagement and culture-building activities to strengthen collaboration and belonging.</li>
          <li>Prepared HR trackers, dashboards, headcount reports, and compliance documents supporting audits and data-driven decisions.</li>
        </ul>

        <div class="achievements-title">Achievements</div>
        <ul class="achievements-list">
          <li>Streamlined HR documentation workflow, improving turnaround time and accuracy across lifecycle records.</li>
          <li>Developed simplified HR trackers, improving reporting clarity for leadership and audit preparedness.</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- ------------------------ SKILLS ------------------------ -->
  <section id="skills" class="reveal">
    <h2 class="section-title">Skills</h2>
    <p class="section-subtitle">Combining HR operations, analytics, and people-first communication.</p>

    <div class="skills-grid">
      <div class="skill-card reveal fade-up">
        <div class="skill-title">People Operations</div>
        <div class="skill-detail">Employee lifecycle, onboarding, probation, confirmations, separations.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">Employee Relations & Support</div>
        <div class="skill-detail">HR query resolution, policy clarification, workplace support.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">Employee Engagement & Culture</div>
        <div class="skill-detail">Events, wellness initiatives, recognition, and culture building.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">Cross-Functional Coordination</div>
        <div class="skill-detail">Partnering with HRBPs, IT, Admin, Finance, and external vendors.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">Payroll Input & Attendance</div>
        <div class="skill-detail">Payroll inputs, leave & attendance validation, statutory alignment.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">HRIS / HRMS Data Management</div>
        <div class="skill-detail">Data audits, accuracy, and reporting readiness.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">Policy Communication & HR Services</div>
        <div class="skill-detail">Policy roll-out, employee communications, HR service delivery.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">MIS Dashboards & Reporting</div>
        <div class="skill-detail">HR trackers, MIS, workforce reports, Power BI & Excel analytics.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">Advanced MS Excel</div>
        <div class="skill-detail">Reports, automation, formulas & macros.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">Benefits & Insurance Administration</div>
        <div class="skill-detail">Insurance queries, claims, coordination with partners.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">Power BI (HR Reporting)</div>
        <div class="skill-detail">HR dashboards, visual analytics & insights.</div>
      </div>

      <div class="skill-card reveal fade-up">
        <div class="skill-title">Problem Solving & Communication</div>
        <div class="skill-detail">Stakeholder management, clear communication, empathy.</div>
      </div>
    </div>
  </section>

  <!-- ------------------------ PROJECTS ------------------------ -->
  <section id="projects" class="reveal">
    <h2 class="section-title">Projects</h2>
    <p class="section-subtitle">Academic and data-driven work that complements HR practice.</p>

    <div class="projects-grid">
      <div class="project-card reveal fade-up">
        <h3>Business Intelligence & Impact on Decision Making</h3>
        <span>06/2023 – 11/2023</span>
        <p>Studied how employees actively using Business Intelligence systems contribute to improved quality of organizational decision making.</p>
      </div>

      <div class="project-card reveal fade-up">
        <h3>Rural Innovation Project</h3>
        <span>01/2023 – 05/2023</span>
        <p>Conducted surveys in rural areas to understand awareness of government loans, subsidies, and schemes among local communities.</p>
      </div>

      <div class="project-card reveal fade-up">
        <h3>Social Immersion Project</h3>
        <span>09/2022 – 11/2022</span>
        <p>Worked with Mother Teresa Foundation, gaining exposure to fund management, administrative tasks, and social impact activities.</p>
      </div>

      <div class="project-card reveal fade-up">
        <h3>A Study on Customer Satisfaction – Bajaj Pulsar Bikes</h3>
        <span>01/2022 – 05/2022</span>
        <p>Collected and analyzed customer feedback using Excel to understand satisfaction levels and improvement areas.</p>
      </div>

      <div class="project-card reveal fade-up">
        <h3>Sales Dashboard</h3>
        <span>Power BI & Tableau</span>
        <p>Analyzed large-volume sales data from multiple businesses to build dashboards, track KPIs, and examine sales workflows.</p>
      </div>
    </div>
  </section>

  <!-- ------------------------ CERTIFICATIONS ------------------------ -->
  <section id="certifications" class="reveal">
    <h2 class="section-title">Certifications</h2>
    <p class="section-subtitle">Strengthening HR, analytics, and leadership capabilities.</p>

    <div class="cert-wrap">
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Human Resources: Using Metrics to Drive HR Strategy – LinkedIn Learning
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        HR Leadership – LinkedIn Learning
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Human Resources: Payroll – LinkedIn Learning
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Leveraging Agentic AI in HR – LinkedIn Learning
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Creating a Culture That Inspires Your Employees – LinkedIn Learning
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        NCC Certificate Holder – Ministry of Defence
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Google Analytics – Google
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Marketing Analytics – NPTEL
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Global Immersion Program – Knowskills TVET University, Malaysia
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Administrative Human Resources – LinkedIn Learning
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Creating a Great Onboarding Experience – LinkedIn Learning
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Foundations of Diversity, Equity, Inclusion & Belonging – LinkedIn Learning
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Diversity Recruiting – LinkedIn Learning
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        HR Communication in Fluid Workplace – LinkedIn Learning
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Data Analysis with Python – IBM
      </div>
      <div class="certificate reveal fade-up">
        <div class="certificate-dot"></div>
        Generative AI for Business Leaders – LinkedIn Learning
      </div>
    </div>
  </section>

  <!-- ------------------------ EDUCATION ------------------------ -->
  <section id="education" class="reveal">
    <h2 class="section-title">Education</h2>
    <p class="section-subtitle">Formal education in business, analytics, and finance.</p>

    <div class="edu-grid">
      <div class="edu-card reveal fade-up">
        <h3>MBA – Business Analytics & Finance</h3>
        <p>Hindusthan College of Arts and Science</p>
        <p>2022 – 2024 · Coimbatore, India</p>
      </div>

      <div class="edu-card reveal fade-up">
        <h3>BBA – Business Administration</h3>
        <p>Periyar Maniammai Institute of Science and Technology</p>
        <p>2019 – 2022 · Thanjavur, India</p>
      </div>
    </div>
  </section>

  <!-- ------------------------ CONTACT ------------------------ -->
  <!-- ------------------------ CONTACT ------------------------ -->
  <section id="contact" class="reveal">
  <h2 class="section-title">Contact</h2>
  <p class="section-subtitle">Let’s connect to discuss HR, onboarding, and employee experience.</p>

  <!-- FIXED GRID CONTAINER -->
  <div class="contact-grid">

    <!-- LEFT SIDE -->
    <div class="contact-left reveal fade-left">

      <p><strong>📧 Email:</strong> bharathiofficial7@gmail.com</p>
      <p><strong>📞 Phone:</strong> +91 709 420 0697</p>
      <p>&nbsp;</p>
      

      <!-- Brief highlight -->
      <div class="contact-highlight">
        Open to opportunities in HR, People Operations, and Employee Experience where I can design
        scalable onboarding processes, strengthen HR service delivery, and build inclusive workplaces.
      </div>

      <!-- LinkedIn + Resume Row -->
      <div class="resume-row">
        <a href="https://www.linkedin.com/in/bharathi-k-90422522a"
           target="_blank"
           class="linkedin-btn">
           🔗 LinkedIn
        </a>

        <a href="bharathi-resume.pdf"
           class="resume-btn"
           download="Bharathi-K-Resume.pdf">
           ⬇ Download Resume
        </a>
      </div>

    </div>

    <!-- RIGHT SIDE -->
    <div class="contact-card reveal fade-right">
      <h3>Quick Message </h3>

      <form class="contact-form"
            onsubmit="event.preventDefault(); document.getElementById('contact-note').style.opacity='1';">

        <label>Name</label>
        <input type="text" placeholder="Enter your name">

        <label>Email</label>
        <input type="email" placeholder="Enter your email">

        <label>Message</label>
        <textarea placeholder="Share how we can collaborate"></textarea>

        <button type="submit" class="contact-btn">Send message</button>
      </form>

      <p id="contact-note" class="contact-note">
        Thank you! This is a front-end demo only. Please use email or LinkedIn to actually contact Bharathi.
      </p>
    </div>

  </div>
</section>

     

  <!-- ------------------------ FOOTER ------------------------ -->
  <footer>
    © 2025 · Bharathi · All Rights & Resurved
  </footer>

  <!-- ------------------------ SCRIPT: TYPING + REVEALS + NAV ACTIVE ------------------------ -->
  <script>
    // Typing effect in hero
    const typingEl = document.getElementById("typing");
    const typingTexts = [
      "HR Professional",
      "People Operations ",
      "Onboarding Specialist", 
      "Employee Experience Partner",
      "HR Analytics",
      "People & Culture"
    ];

    let txtIndex = 0;
    let charIndex = 0;
    let deleting = false;

    function typeLoop() {
      const current = typingTexts[txtIndex];
      if (!deleting) {
        charIndex++;
        if (charIndex === current.length + 1) {
          deleting = true;
          setTimeout(typeLoop, 1200);
          typingEl.innerHTML = current.substring(0, charIndex) + "<span></span>";
          return;
        }
      } else {
        charIndex--;
        if (charIndex === 0) {
          deleting = false;
          txtIndex = (txtIndex + 1) % typingTexts.length;
        }
      }
      typingEl.innerHTML = current.substring(0, charIndex) + "<span></span>";
      setTimeout(typeLoop, deleting ? 60 : 110);
    }
    typeLoop();

    // Scroll reveal using IntersectionObserver
    const revealElements = document.querySelectorAll(".reveal, .contact-left, .contact-card");

    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add("active");
            observer.unobserve(entry.target);
          }
        });
      },
      { threshold: 0.15 }
    );

    revealElements.forEach((el) => observer.observe(el));

    // Active nav link based on scroll position
    const sections = document.querySelectorAll("section");
    const navLinks = document.querySelectorAll(".nav-links a");

    window.addEventListener("scroll", () => {
      let currentId = "";
      sections.forEach((section) => {
        const rect = section.getBoundingClientRect();
        if (rect.top <= 90 && rect.bottom >= 90) {
          currentId = section.id;
        }
      });

      navLinks.forEach((link) => {
        link.classList.toggle("active", link.getAttribute("href") === "#" + currentId);
      });
    });
  </script>
</body>
</html>
