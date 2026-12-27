 <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Yamin Noohani | Full Stack Developer</title>

    <meta name="description" content="Official portfolio of Yamin Noohani, Software Engineering student, Java Backend and Full Stack Developer.">

    <meta name="keywords" content="Yamin Noohani, Java Developer, Full Stack Developer, Software Engineer, Portfolio">

    <meta name="author" content="Yamin Noohani">

    <meta name="theme-color" content="#0b5cff">

    <link rel="stylesheet" href="style.css">

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
</head>

<body>

<!-- PRELOADER -->
<div class="preloader" id="preloader">
    <div class="loader"></div>
    <h2>YN<span>.</span></h2>
</div>

<!-- NAVBAR -->
<header class="header">
    <nav class="navbar container">

        <a href="#home" class="logo">
            YN<span>.</span>
        </a>

        <ul class="nav-menu" id="navMenu">
            <li><a href="#home" class="nav-link active">Home</a></li>
            <li><a href="#about" class="nav-link">About</a></li>
            <li><a href="#skills" class="nav-link">Skills</a></li>
            <li><a href="#services" class="nav-link">Services</a></li>
            <li><a href="#projects" class="nav-link">Projects</a></li>
            <li><a href="#education" class="nav-link">Education</a></li>
            <li><a href="#contact" class="nav-link">Contact</a></li>
        </ul>

        <div class="nav-actions">
            <button id="themeToggle" class="theme-toggle" aria-label="Toggle theme">
                <i class="fas fa-moon"></i>
            </button>

            <a href="#contact" class="btn btn-small">Hire Me <i class="fas fa-arrow-right"></i></a>

            <button class="menu-toggle" id="menuToggle" aria-label="Open menu">
                <i class="fas fa-bars"></i>
            </button>
        </div>

    </nav>
</header>

<main>

<!-- HERO SECTION -->
<section class="hero section" id="home">

    <div class="hero-bg-circle circle-one"></div>
    <div class="hero-bg-circle circle-two"></div>

    <div class="container hero-container">

        <div class="hero-content reveal">

            <div class="available">
                <span class="status-dot"></span>
                Welcome to my portfolio
            </div>

            <p class="hero-intro">HELLO, I'M</p>

            <h1>
                Yamin <span>Noohani</span>
            </h1>

            <h2>
                I'm a <span id="typingText"></span>
            </h2>

            <p class="hero-description">
                I am a Software Engineering student passionate about
                Java Backend Development and Full Stack Web Development.
                I love creating modern, responsive and useful digital
                experiences with clean code.
            </p>

            <div class="hero-buttons">
                <a href="#projects" class="btn">
                    Explore My Work <i class="fas fa-arrow-right"></i>
                </a>

                <a href="#contact" class="btn btn-outline">
                    Contact Me
                </a>
            </div>

            <div class="hero-socials">
                <a href="https://github.com/yaqoob123-glitch" target="_blank" aria-label="GitHub">
                    <i class="fab fa-github"></i>
                </a>

                <a href="https://www.linkedin.com/" target="_blank" aria-label="LinkedIn">
                    <i class="fab fa-linkedin-in"></i>
                </a>

                <a href="mailto:yaminyoqoob123@gmail.com" aria-label="Email">
                    <i class="fas fa-envelope"></i>
                </a>
            </div>

        </div>

        <div class="hero-visual reveal">

            <div class="profile-glow"></div>

            <div class="profile-frame">
                <img src="images/profile.jpg" alt="Yamin Noohani Profile Photo">
            </div>

            <div class="floating-card card-java">
                <i class="fab fa-java"></i>
                <div>
                    <strong>Java</strong>
                    <small>Backend Development</small>
                </div>
            </div>

            <div class="floating-card card-code">
                <i class="fas fa-code"></i>
                <div>
                    <strong>Developer</strong>
                    <small>Always Learning</small>
                </div>
            </div>

        </div>

    </div>

</section>

<!-- ABOUT -->
<section class="about section" id="about">

    <div class="container">

        <div class="section-heading reveal">
            <span class="section-label">GET TO KNOW ME</span>
            <h2>About <span>Me</span></h2>
            <p>Discover my journey, education and passion for technology.</p>
        </div>

        <div class="about-grid">

            <div class="about-image reveal">
                <div class="about-image-box">
                    <img src="images/profile.jpg" alt="Yamin Noohani">
                </div>

                <div class="experience-badge">
                    <i class="fas fa-graduation-cap"></i>
                    <strong>BS</strong>
                    <span>Software Engineering</span>
                </div>
            </div>

            <div class="about-content reveal">

                <h3>Passionate About Building Digital Solutions</h3>

                <p>
                    Hello! I'm Yamin Noohani, a Software Engineering
                    student at the University of Sindh, Jamshoro.
                    I have a strong interest in software development,
                    programming and modern web technologies.
                </p>

                <p>
                    My main focus is Java Backend Development.
                    I am developing my skills in Java, MySQL,
                    HTML, CSS and JavaScript while exploring
                    Spring Boot and Hibernate.
                </p>

                <p>
                    My aim is to become a professional software
                    developer and create practical applications
                    that solve real-world problems.
                </p>

                <div class="about-info">

                    <div><strong>Name:</strong> Yamin Noohani</div>
                    <div><strong>Education:</strong> BS Software Engineering</div>
                    <div><strong>University:</strong> University of Sindh</div>
                    <div><strong>Batch:</strong> 2023–2027</div>
                    <div><strong>Location:</strong> Sindh, Pakistan</div>
                    <div><strong>Email:</strong> yaminyoqoob123@gmail.com</div>

                </div>

                <a href="#contact" class="btn">Let's Connect</a>

            </div>

        </div>

    </div>

</section>

<!-- SKILLS -->
<section class="skills section" id="skills">

    <div class="container">

        <div class="section-heading reveal">
            <span class="section-label">MY EXPERTISE</span>
            <h2>Technical <span>Skills</span></h2>
            <p>Technologies I work with and currently explore.</p>
        </div>

        <div class="skills-grid">

            <div class="skill-card reveal">
                <i class="fab fa-java"></i>
                <h3>Java</h3>
                <p>Programming & OOP</p>
            </div>

            <div class="skill-card reveal">
                <i class="fas fa-database"></i>
                <h3>MySQL</h3>
                <p>Database Management</p>
            </div>

            <div class="skill-card reveal">
                <i class="fab fa-html5"></i>
                <h3>HTML5</h3>
                <p>Web Structure</p>
            </div>

            <div class="skill-card reveal">
                <i class="fab fa-css3-alt"></i>
                <h3>CSS3</h3>
                <p>Web Styling</p>
            </div>

            <div class="skill-card reveal">
                <i class="fab fa-js"></i>
                <h3>JavaScript</h3>
                <p>Web Interactivity</p>
            </div>

            <div class="skill-card reveal">
                <i class="fab fa-bootstrap"></i>
                <h3>Bootstrap</h3>
                <p>Responsive Design</p>
            </div>

            <div class="skill-card reveal">
                <i class="fab fa-github"></i>
                <h3>Git & GitHub</h3>
                <p>Version Control</p>
            </div>

            <div class="skill-card reveal">
                <i class="fas fa-leaf"></i>
                <h3>Spring Boot</h3>
                <p>Currently Learning</p>
            </div>

        </div>

        <div class="learning-box reveal">
            <i class="fas fa-rocket"></i>
            <div>
                <h3>Currently Learning</h3>
                <p>Spring Boot • Hibernate • REST APIs • Backend Development</p>
            </div>
        </div>

    </div>

</section>

<!-- SERVICES -->
<section class="services section" id="services">

    <div class="container">

        <div class="section-heading reveal">
            <span class="section-label">WHAT I DO</span>
            <h2>My <span>Services</span></h2>
            <p>Development areas I am working towards.</p>
        </div>

        <div class="services-grid">

            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-code"></i></div>
                <h3>Web Development</h3>
                <p>Building responsive and modern websites using HTML, CSS and JavaScript.</p>
            </div>

            <div class="service-card reveal">
                <div class="service-icon"><i class="fab fa-java"></i></div>
                <h3>Java Development</h3>
                <p>Developing Java applications using object-oriented programming concepts.</p>
            </div>

            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-database"></i></div>
                <h3>Database Management</h3>
                <p>Working with MySQL to organize, store and manage application data.</p>
            </div>

            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-mobile-alt"></i></div>
                <h3>Responsive Design</h3>
                <p>Creating layouts that adapt to mobile, tablet and desktop screens.</p>
            </div>

            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-server"></i></div>
                <h3>Backend Development</h3>
                <p>Exploring server-side development, Spring Boot and REST APIs.</p>
            </div>

            <div class="service-card reveal">
                <div class="service-icon"><i class="fas fa-lightbulb"></i></div>
                <h3>Problem Solving</h3>
                <p>Improving programming logic and building practical solutions.</p>
            </div>

        </div>

    </div>

</section>

<!-- PROJECTS -->
<section class="projects section" id="projects">

    <div class="container">

        <div class="section-heading reveal">
            <span class="section-label">MY PORTFOLIO</span>
            <h2>Featured <span>Projects</span></h2>
            <p>Some projects and development work.</p>
        </div>

        <div class="projects-grid">

            <article class="project-card reveal">
                <div class="project-image">
                    <img src="https://placehold.co/600x400/eaf2ff/2563eb?text=Mobile+Shop+System" alt="Mobile Shop Project">
                    <span class="project-number">01</span>
                </div>

                <div class="project-content">
                    <span class="project-category">Web Application</span>
                    <h3>Mobile Shop Management</h3>
                    <p>A planned web application for mobile products, users, administration and orders.</p>

                    <div class="project-tags">
                        <span>Java</span><span>MySQL</span><span>Spring Boot</span>
                    </div>

                    <a href="https://github.com/yaqoob123-glitch" target="_blank" class="project-link">
                        View GitHub <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
            </article>

            <article class="project-card reveal">
                <div class="project-image">
                    <img src="https://placehold.co/600x400/eaf2ff/2563eb?text=Portfolio+Website" alt="Portfolio Website">
                    <span class="project-number">02</span>
                </div>

                <div class="project-content">
                    <span class="project-category">Frontend Development</span>
                    <h3>Personal Portfolio</h3>
                    <p>A responsive portfolio website showcasing developer information, skills and projects.</p>

                    <div class="project-tags">
                        <span>HTML</span><span>CSS</span><span>JavaScript</span>
                    </div>

                    <a href="https://github.com/yaqoob123-glitch" target="_blank" class="project-link">
                        View GitHub <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
            </article>

            <article class="project-card reveal">
                <div class="project-image">
                    <img src="https://placehold.co/600x400/eaf2ff/2563eb?text=Java+Applications" alt="Java Applications">
                    <span class="project-number">03</span>
                </div>

                <div class="project-content">
                    <span class="project-category">Java Programming</span>
                    <h3>Java Practice Projects</h3>
                    <p>A collection of Java learning applications demonstrating programming fundamentals and OOP.</p>

                    <div class="project-tags">
                        <span>Java</span><span>OOP</span><span>Logic</span>
                    </div>

                    <a href="https://github.com/yaqoob123-glitch" target="_blank" class="project-link">
                        View GitHub <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
            </article>

        </div>

        <div class="projects-footer">
            <a href="https://github.com/yaqoob123-glitch" target="_blank" class="btn">
                Explore My GitHub <i class="fab fa-github"></i>
            </a>
        </div>

    </div>

</section>

<!-- EDUCATION -->
<section class="education section" id="education">

    <div class="container">

        <div class="section-heading reveal">
            <span class="section-label">MY JOURNEY</span>
            <h2>Education & <span>Learning</span></h2>
            <p>My academic background and development journey.</p>
        </div>

        <div class="timeline">

            <div class="timeline-item reveal">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                    <span>2023 – 2027</span>
                    <h3>BS Software Engineering</h3>
                    <h4>University of Sindh, Jamshoro</h4>
                    <p>Studying software engineering, programming, databases and software development concepts.</p>
                </div>
            </div>

            <div class="timeline-item reveal">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                    <span>Ongoing</span>
                    <h3>Java Backend Development</h3>
                    <h4>Self Learning & Practice</h4>
                    <p>Learning Java, MySQL, Spring Boot, Hibernate and REST API development.</p>
                </div>
            </div>

            <div class="timeline-item reveal">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                    <span>Ongoing</span>
                    <h3>Web Development</h3>
                    <h4>Practical Projects</h4>
                    <p>Practicing HTML, CSS, JavaScript, responsive layouts and GitHub.</p>
                </div>
            </div>

        </div>

    </div>

</section>

<!-- GITHUB -->
<section class="github-section section">

    <div class="container github-box reveal">

        <div>
            <span class="section-label">LET'S BUILD SOMETHING</span>
            <h2>Explore My <span>GitHub</span></h2>
            <p>Check out my repositories, programming practice and development projects.</p>
        </div>

        <a href="https://github.com/yaqoob123-glitch" target="_blank" class="btn">
            Visit GitHub <i class="fab fa-github"></i>
        </a>

    </div>

</section>

<!-- CONTACT -->
<section class="contact section" id="contact">

    <div class="container">

        <div class="section-heading reveal">
            <span class="section-label">GET IN TOUCH</span>
            <h2>Contact <span>Me</span></h2>
            <p>Have a project, opportunity or question? Send me a message.</p>
        </div>

        <div class="contact-grid">

            <div class="contact-info reveal">

                <h3>Let's Talk About Your Project</h3>

                <p>
                    Feel free to contact me for professional
                    opportunities, internships and collaboration.
                </p>

                <div class="contact-detail">
                    <i class="fas fa-envelope"></i>
                    <div>
                        <small>Email</small>
                        <strong>yaminyoqoob123@gmail.com</strong>
                    </div>
                </div>

                <div class="contact-detail">
                    <i class="fab fa-github"></i>
                    <div>
                        <small>GitHub</small>
                        <strong>yaqoob123-glitch</strong>
                    </div>
                </div>

                <div class="contact-detail">
                    <i class="fas fa-map-marker-alt"></i>
                    <div>
                        <small>Location</small>
                        <strong>Sindh, Pakistan</strong>
                    </div>
                </div>

            </div>

            <form class="contact-form reveal" id="contactForm">

                <div class="form-row">
                    <input type="text" id="name" placeholder="Your Name" required>
                    <input type="email" id="email" placeholder="Your Email" required>
                </div>

                <input type="text" id="subject" placeholder="Subject" required>

                <textarea id="message" rows="6" placeholder="Write your message..." required></textarea>

                <button type="submit" class="btn">
                    Send Message <i class="fas fa-paper-plane"></i>
                </button>

                <p class="form-note" id="formNote">
                    Your email application will open with your message.
                </p>

            </form>

        </div>

    </div>

</section>

</main>

<!-- FOOTER -->
<footer class="footer">

    <div class="container">

        <a href="#home" class="footer-logo">YN<span>.</span></a>

        <div class="footer-socials">
            <a href="https://github.com/yaqoob123-glitch" target="_blank"><i class="fab fa-github"></i></a>
            <a href="https://www.linkedin.com/" target="_blank"><i class="fab fa-linkedin"></i></a>
            <a href="mailto:yaminyoqoob123@gmail.com"><i class="fas fa-envelope"></i></a>
        </div>

        <p>Designed & Developed by <strong>Yamin Noohani</strong></p>

        <p class="copyright">
            © <span id="year"></span> Yamin Noohani. All Rights Reserved.
        </p>

    </div>

</footer>

<button class="back-to-top" id="backToTop" aria-label="Back to top">
    <i class="fas fa-arrow-up"></i>
</button>

<script src="script.js"></script>

</body>
</html>
