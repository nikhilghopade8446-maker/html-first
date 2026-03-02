# html-first
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nikhil Ghorpade | Video Editor & Cinematographer</title>
    <style>
        /* ============================================
           RESET & VARIABLES
           ============================================ */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --bg: #0a0a0a;
            --text: #f5f5f5;
            --text-muted: #777777;
            --border: #2a2a2a;
            --font-stack: 'Helvetica Neue', Helvetica, Arial, sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            font-family: var(--font-stack);
            font-size: 16px;
            line-height: 1.5;
            -webkit-font-smoothing: antialiased;
        }

        a {
            color: inherit;
            text-decoration: none;
            transition: opacity 0.2s ease;
        }

        a:hover {
            opacity: 0.6;
        }

        img {
            max-width: 100%;
            display: block;
        }

        /* ============================================
           LAYOUT
           ============================================ */
        .container {
            max-width: 1600px;
            margin: 0 auto;
            padding: 0 40px;
        }

        @media (max-width: 768px) {
            .container { padding: 0 20px; }
        }

        /* ============================================
           HEADER
           ============================================ */
        header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            padding: 30px 0;
            background: linear-gradient(to bottom, var(--bg) 80%, transparent);
        }

        header .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-weight: 700;
            font-size: 18px;
            letter-spacing: -0.02em;
            text-transform: uppercase;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 40px;
        }

        nav a {
            font-size: 14px;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: var(--text-muted);
        }

        nav a:hover {
            color: var(--text);
            opacity: 1;
        }

        @media (max-width: 768px) {
            nav ul { gap: 20px; }
            nav a { font-size: 12px; }
        }

        /* ============================================
           HERO SECTION
           ============================================ */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding-top: 80px;
            border-bottom: 1px solid var(--border);
        }

        .hero h1 {
            font-size: clamp(42px, 9vw, 120px);
            font-weight: 700;
            line-height: 0.95;
            letter-spacing: -0.04em;
            max-width: 16ch;
            margin-bottom: 40px;
        }

        .hero p {
            font-size: clamp(18px, 2vw, 22px);
            color: var(--text-muted);
            max-width: 35ch;
            line-height: 1.5;
        }

        .hero-contact {
            margin-top: 50px;
            display: flex;
            gap: 30px;
            flex-wrap: wrap;
        }

        .hero-contact a {
            font-size: 14px;
            color: var(--text-muted);
        }

        .hero-contact a:hover {
            color: var(--text);
        }

        /* ============================================
           WORK SECTION
           ============================================ */
        .work {
            padding: 120px 0;
        }

        .section-label {
            font-size: 12px;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            color: var(--text-muted);
            margin-bottom: 60px;
            display: block;
        }

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 80px 60px;
        }

        @media (max-width: 900px) {
            .projects-grid { grid-template-columns: 1fr; gap: 60px; }
        }

        .project {
            display: block;
        }

        .project-image {
            width: 100%;
            aspect-ratio: 16/9;
            background-color: #1a1a1a;
            margin-bottom: 24px;
            overflow: hidden;
            position: relative;
        }

        .project-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            filter: grayscale(100%);
        }

        .project:hover .project-image img {
            transform: scale(1.05);
            filter: grayscale(0%);
        }

        .project-info h3 {
            font-size: 24px;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .project-info span {
            font-size: 14px;
            color: var(--text-muted);
        }

        /* ============================================
           SKILLS SECTION
           ============================================ */
        .skills {
            padding: 0 0 120px 0;
            border-top: 1px solid var(--border);
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
            margin-top: 40px;
        }

        @media (max-width: 900px) {
            .skills-grid { grid-template-columns: repeat(2, 1fr); }
        }

        @media (max-width: 500px) {
            .skills-grid { grid-template-columns: 1fr; }
        }

        .skill-item {
            padding: 20px 0;
            border-bottom: 1px solid var(--border);
        }

        .skill-item h4 {
            font-size: 16px;
            font-weight: 500;
            color: var(--text-muted);
        }

        /* ============================================
           ABOUT SECTION
           ============================================ */
        .about {
            padding: 120px 0;
            border-top: 1px solid var(--border);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 80px;
        }

        @media (max-width: 900px) {
            .about-content { grid-template-columns: 1fr; gap: 60px; }
        }

        .about-text h2 {
            font-size: clamp(36px, 5vw, 56px);
            font-weight: 700;
            line-height: 1.1;
            margin-bottom: 30px;
            letter-spacing: -0.02em;
        }

        .about-text p {
            font-size: 18px;
            color: var(--text-muted);
            line-height: 1.7;
            margin-bottom: 20px;
        }

        .about-details {
            margin-top: 40px;
        }

        .detail-item {
            margin-bottom: 20px;
        }

        .detail-item strong {
            display: block;
            font-size: 12px;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            color: var(--text-muted);
            margin-bottom: 8px;
        }

        .detail-item span {
            font-size: 16px;
        }

        .contact-links {
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
            gap: 16px;
        }

        .contact-links a {
            font-size: clamp(20px, 3vw, 32px);
            font-weight: 600;
            border-bottom: 2px solid var(--border);
            padding-bottom: 8px;
            display: inline-block;
            width: fit-content;
        }

        .contact-links a:hover {
            border-bottom-color: var(--text);
        }

        /* ============================================
           FOOTER
           ============================================ */
        footer {
            padding: 40px 0;
            border-top: 1px solid var(--border);
        }

        footer .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 14px;
            color: var(--text-muted);
            flex-wrap: wrap;
            gap: 20px;
        }

        @media (max-width: 768px) {
            footer .container {
                flex-direction: column;
                text-align: center;
            }
        }
    </style>
</head>
<body>

    <!-- HEADER -->
    <header>
        <div class="container">
            <a href="#" class="logo">Nikhil Ghorpade</a>
            <nav>
                <ul>
                    <li><a href="#work">Work</a></li>
                    <li><a href="#skills">Skills</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="mailto:nikhilghopade8446@gmail.com">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- HERO -->
    <section class="hero">
        <div class="container">
            <h1>Video Editor & Cinematographer.</h1>
            <p>Creating visual stories through creative editing, cinematography, and motion graphics. Based in Aurangabad, India.</p>
            
            <div class="hero-contact">
                <a href="mailto:nikhilghopade8446@gmail.com">nikhilghopade8446@gmail.com</a>
                <a href="tel:+918999516182">+91 8999516182</a>
                <a href="https://www.instagram.com/black_n_white_digital_studio/" target="_blank">Instagram</a>
            </div>
        </div>
    </section>

    <!-- WORK -->
    <section id="work" class="work">
        <div class="container">
            <span class="section-label">Selected Projects</span>
            
            <div class="projects-grid">
                
                <!-- Project 1 -->
                <a href="https://photos.app.goo.gl/4GTvoN5W3nkdNaGi7" target="_blank" class="project">
                    <div class="project-image">
                        <div style="width:100%;height:100%;background:#1e1e1e;display:flex;align-items:center;justify-content:center;color:#444;font-size:14px;text-transform:uppercase;letter-spacing:2px;">
                            Add Your Video/Photo
                        </div>
                    </div>
                    <div class="project-info">
                        <h3>Wedding Cinematography</h3>
                        <span>Cinematography / Video Editing</span>
                    </div>
                </a>

                <!-- Project 2 -->
                <a href="#" class="project">
                    <div class="project-image">
                        <div style="width:100%;height:100%;background:#1e1e1e;display:flex;align-items:center;justify-content:center;color:#444;font-size:14px;text-transform:uppercase;letter-spacing:2px;">
                            Add Your Video/Photo
                        </div>
                    </div>
                    <div class="project-info">
                        <h3>Brand Video</h3>
                        <span>Video Editing / Color Grading</span>
                    </div>
                </a>

                <!-- Project 3 -->
                <a href="#" class="project">
                    <div class="project-image">
                        <div style="width:100%;height:100%;background:#1e1e1e;display:flex;align-items:center;justify-content:center;color:#444;font-size:14px;text-transform:uppercase;letter-spacing:2px;">
                            Add Your Video/Photo
                        </div>
                    </div>
                    <div class="project-info">
                        <h3>Music Video</h3>
                        <span>Cinematography / Editing</span>
                    </div>
                </a>

                <!-- Project 4 -->
                <a href="#" class="project">
                    <div class="project-image">
                        <div style="width:100%;height:100%;background:#1e1e1e;display:flex;align-items:center;justify-content:center;color:#444;font-size:14px;text-transform:uppercase;letter-spacing:2px;">
                            Add Your Video/Photo
                        </div>
                    </div>
                    <div class="project-info">
                        <h3>Commercial Spot</h3>
                        <span>Video Production / Motion Graphics</span>
                    </div>
                </a>

            </div>
        </div>
    </section>

    <!-- SKILLS -->
    <section id="skills" class="skills">
        <div class="container">
            <span class="section-label">Skills & Expertise</span>
            
            <div class="skills-grid">
                <div class="skill-item">
                    <h4>Video Editing</h4>
                </div>
                <div class="skill-item">
                    <h4>Color Correction</h4>
                </div>
                <div class="skill-item">
                    <h4>Color Grading</h4>
                </div>
                <div class="skill-item">
                    <h4>Audio Editing</h4>
                </div>
                <div class="skill-item">
                    <h4>Audio Mixing</h4>
                </div>
                <div class="skill-item">
                    <h4>Cinematography</h4>
                </div>
                <div class="skill-item">
                    <h4>Photography</h4>
                </div>
                <div class="skill-item">
                    <h4>Graphic Design</h4>
                </div>
                <div class="skill-item">
                    <h4>Motion Graphics</h4>
                </div>
                <div class="skill-item">
                    <h4>Creative Storytelling</h4>
                </div>
                <div class="skill-item">
                    <h4>Project Management</h4>
                </div>
                <div class="skill-item">
                    <h4>Pre-production Planning</h4>
                </div>
            </div>
        </div>
    </section>

    <!-- ABOUT -->
    <section id="about" class="about">
        <div class="container">
            <div class="about-content">
                <div class="about-text">
                    <h2>About Me</h2>
                    <p>I am a professional Video Editor, Cinematographer, and Photographer based in Aurangabad, India. With over 7 years of experience in visual storytelling, I specialize in creating compelling videos that capture emotions and deliver results.</p>
                    <p>I have been awarded by Krida Sankul Aurangabad for my work in photography and videography. My expertise includes video editing, color grading, motion graphics, and creative storytelling.</p>
                    
                    <div class="about-details">
                        <div class="detail-item">
                            <strong>Location</strong>
                            <span>Aurangabad, India 431001</span>
                        </div>
                        <div class="detail-item">
                            <strong>Experience</strong>
                            <span>7+ Years</span>
                        </div>
                        <div class="detail-item">
                            <strong>Languages</strong>
                            <span>Marathi (Native), English (B1)</span>
                        </div>
                        <div class="detail-item">
                            <strong>Certification</strong>
                            <span>Licence of Photography & Videography</span>
                        </div>
                    </div>
                </div>
                
                <div class="contact-links">
                    <a href="mailto:nikhilghopade8446@gmail.com">Email Me</a>
                    <a href="tel:+918999516182">Call Me</a>
                    <a href="https://www.instagram.com/black_n_white_digital_studio/" target="_blank">Instagram</a>
                    <a href="https://photos.app.goo.gl/4GTvoN5W3nkdNaGi7" target="_blank">Google Photos</a>
                </div>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
