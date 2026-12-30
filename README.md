
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Nahidul Islam — IT Executive | MIS & ERP Specialist</title>
<meta name="description" content="Nahidul Islam — IT Executive, MIS & ERP Specialist. ERP administration, MIS reporting, data analysis, and IT systems support." />

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
<link rel="stylesheet" href="css/style.css" />
</head>
<body>

<!-- Background canvas -->
<canvas id="bg-canvas"></canvas>
<div class="noise-overlay"></div>

<!-- Custom cursor -->
<div class="cursor-dot" id="cursorDot"></div>
<div class="cursor-outline" id="cursorOutline"></div>

<!-- Loader -->
<div class="loader" id="loader">
  <div class="loader-text">NI<span class="dot">.</span></div>
</div>

<!-- Progress bar -->
<div class="scroll-progress"><div class="scroll-progress-bar" id="progressBar"></div></div>

<!-- NAV -->
<nav class="navbar" id="navbar">
  <div class="nav-container">
    <a href="#home" class="logo">N<span class="accent">I</span></a>
    <ul class="nav-links" id="navLinks">
      <li><a href="#home" class="nav-link active" data-section="home">Home</a></li>
      <li><a href="#about" class="nav-link" data-section="about">About</a></li>
      <li><a href="#experience" class="nav-link" data-section="experience">Experience</a></li>
      <li><a href="#skills" class="nav-link" data-section="skills">Skills</a></li>
      <li><a href="#projects" class="nav-link" data-section="projects">Projects</a></li>
      <li><a href="#education" class="nav-link" data-section="education">Education</a></li>
      <li><a href="#contact" class="nav-link" data-section="contact">Contact</a></li>
    </ul>
    <a href="#contact" class="nav-cta">Let's Talk</a>
    <button class="hamburger" id="hamburger" aria-label="Toggle menu">
      <span></span><span></span><span></span>
    </button>
  </div>
</nav>

<!-- HERO -->
<header class="hero" id="home">
  <div class="hero-grid"></div>
  <div class="hero-content">
    <p class="eyebrow fade-in"><span class="pulse-dot"></span> Available for new opportunities</p>
    <h1 class="hero-title">
      <span class="fade-in" style="--d:0">Hi, I'm</span>
      <span class="hero-name fade-in" style="--d:1">Nahidul Islam</span>
    </h1>
    <h2 class="hero-sub fade-in" style="--d:2">
      <span class="type-target" id="typeTarget"></span><span class="type-cursor">|</span>
    </h2>
    <p class="hero-desc fade-in" style="--d:3">
      Results-driven IT &amp; MIS professional specializing in ERP administration, MIS reporting,
      data analysis, system support, and automated business reporting — turning raw data and
      fragile systems into reliable, decision-ready operations.
    </p>
    <div class="hero-actions fade-in" style="--d:4">
      <a href="#contact" class="btn btn-primary"><span>Get In Touch</span><i class="fa-solid fa-arrow-right"></i></a>
      <a href="Nahidul_Islam_CV.docx" class="btn btn-ghost" download><i class="fa-solid fa-download"></i><span>Download CV</span></a>
    </div>
    <div class="hero-social fade-in" style="--d:5">
      <a href="https://github.com/nahidkhan070" target="_blank" rel="noopener" aria-label="GitHub"><i class="fa-brands fa-github"></i></a>
      <a href="https://linkedin.com/in/nahidkhan0070" target="_blank" rel="noopener" aria-label="LinkedIn"><i class="fa-brands fa-linkedin-in"></i></a>
      <a href="mailto:meghnahid@gmail.com" aria-label="Email"><i class="fa-solid fa-envelope"></i></a>
      <a href="tel:+8801609597666" aria-label="Phone"><i class="fa-solid fa-phone"></i></a>
    </div>
  </div>
  <div class="scroll-cue">
    <span>Scroll</span>
    <div class="scroll-line"><div class="scroll-line-fill"></div></div>
  </div>
</header>

<main>

<!-- ABOUT -->
<section class="section" id="about">
  <div class="container">
    <p class="section-tag reveal">01 — About</p>
    <h2 class="section-title reveal">Building reliable systems, <span class="accent-text">one process at a time.</span></h2>

    <div class="about-grid">
      <div class="about-copy reveal">
        <p>
          I'm an IT &amp; MIS professional currently serving as <strong>MIS Executive &amp; ERP Admin at Labib Dyeing
          Mills Ltd. (Labib Group)</strong>, where I keep ERP systems running, manage access and
          permissions, train staff, and translate raw operational data into reports leadership can
          act on.
        </p>
        <p>
          My work sits at the intersection of IT operations and business intelligence — SQL queries,
          Excel-driven dashboards, user access governance, and the quiet discipline of keeping
          critical systems at near-100% uptime.
        </p>
        <div class="about-highlights">
          <div class="highlight-chip"><i class="fa-solid fa-server"></i> ERP Administration</div>
          <div class="highlight-chip"><i class="fa-solid fa-chart-line"></i> MIS Reporting</div>
          <div class="highlight-chip"><i class="fa-solid fa-database"></i> SQL &amp; Data Analysis</div>
          <div class="highlight-chip"><i class="fa-solid fa-shield-halved"></i> Access &amp; Security</div>
        </div>
      </div>

      <div class="about-stats reveal">
        <div class="stat-card">
          <span class="stat-num" data-count="99.9">0</span><span class="stat-suffix">%</span>
          <p>ERP system uptime maintained</p>
        </div>
        <div class="stat-card">
          <span class="stat-num" data-count="3">0</span><span class="stat-suffix">+</span>
          <p>Years of professional experience</p>
        </div>
        <div class="stat-card">
          <span class="stat-num" data-count="2">0</span>
          <p>Data science certifications</p>
        </div>
        <div class="stat-card">
          <span class="stat-num" data-count="4">0</span>
          <p>Core technology domains</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section class="section section-alt" id="experience">
  <div class="container">
    <p class="section-tag reveal">02 — Experience</p>
    <h2 class="section-title reveal">Where I've <span class="accent-text">made an impact.</span></h2>

    <div class="timeline">
      <div class="timeline-item reveal">
        <div class="timeline-dot"></div>
        <div class="timeline-card">
          <span class="timeline-date">May 2023 — Present</span>
          <h3>MIS Executive &amp; ERP Admin</h3>
          <p class="timeline-company">Labib Dyeing Mills Ltd. (Labib Group) · Dhaka, Bangladesh</p>
          <ul>
            <li>Install, configure, and maintain ERP systems supporting daily operations</li>
            <li>Manage user accounts, roles, and permissions across the organization</li>
            <li>Train staff on ERP tools and coordinate with external IT vendors</li>
            <li>Build SQL- and Excel-based MIS reports used directly by leadership</li>
            <li>Maintain approximately 99.9% ERP system uptime</li>
          </ul>
        </div>
      </div>

      <div class="timeline-item reveal">
        <div class="timeline-dot"></div>
        <div class="timeline-card">
          <span class="timeline-date">Nov 2022 — May 2023</span>
          <h3>Sales Executive</h3>
          <p class="timeline-company">bdCalling IT Ltd.</p>
          <ul>
            <li>Qualified leads and guided customers through conversion</li>
            <li>Managed order processing end-to-end</li>
          </ul>
        </div>
      </div>

      <div class="timeline-item reveal">
        <div class="timeline-dot"></div>
        <div class="timeline-card">
          <span class="timeline-date">Oct 2019 — Jan 2023</span>
          <h3>Event Manager &amp; Volunteer Lead</h3>
          <p class="timeline-company">Research Society &amp; Volunteer for Bangladesh (BSMRSTU Branch)</p>
          <ul>
            <li>Organized events, workshops, and community programs</li>
            <li>Led and coordinated student volunteer teams</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section class="section" id="skills">
  <div class="container">
    <p class="section-tag reveal">03 — Skills</p>
    <h2 class="section-title reveal">Tools of the <span class="accent-text">trade.</span></h2>

    <div class="skills-grid">
      <div class="skill-card reveal">
        <div class="skill-icon"><i class="fa-solid fa-server"></i></div>
        <h3>ERP &amp; Systems</h3>
        <p>Installation, configuration, role management, system maintenance, staff training</p>
      </div>
      <div class="skill-card reveal">
        <div class="skill-icon"><i class="fa-solid fa-database"></i></div>
        <h3>Databases</h3>
        <div class="tag-row">
          <span class="tag">SQL</span><span class="tag">MySQL</span><span class="tag">Data Extraction</span>
        </div>
      </div>
      <div class="skill-card reveal">
        <div class="skill-icon"><i class="fa-solid fa-code"></i></div>
        <h3>Programming</h3>
        <div class="tag-row">
          <span class="tag">C</span><span class="tag">C++</span><span class="tag">Python</span>
        </div>
      </div>
      <div class="skill-card reveal">
        <div class="skill-icon"><i class="fa-solid fa-table-cells"></i></div>
        <h3>Productivity</h3>
        <div class="tag-row">
          <span class="tag">Excel (Advanced)</span><span class="tag">Word</span><span class="tag">PowerPoint</span>
          <span class="tag">Access</span><span class="tag">Teams</span><span class="tag">Outlook</span>
        </div>
      </div>
      <div class="skill-card reveal">
        <div class="skill-icon"><i class="fa-solid fa-wand-magic-sparkles"></i></div>
        <h3>Creative &amp; Dev Tools</h3>
        <div class="tag-row">
          <span class="tag">WordPress</span><span class="tag">Photoshop</span><span class="tag">CorelDRAW</span>
          <span class="tag">Code::Blocks</span><span class="tag">Anaconda</span>
        </div>
      </div>
      <div class="skill-card reveal">
        <div class="skill-icon"><i class="fa-solid fa-desktop"></i></div>
        <h3>Operating Systems</h3>
        <div class="tag-row">
          <span class="tag">Windows</span><span class="tag">Kali Linux</span><span class="tag">Phoenix OS</span>
        </div>
      </div>
    </div>

    <div class="cert-row reveal">
      <div class="cert-card">
        <i class="fa-solid fa-certificate"></i>
        <div>
          <h4>Python 101 for Data Science</h4>
          <span>IBM Developer Skills Network · Mar 25, 2021</span>
        </div>
      </div>
      <div class="cert-card">
        <i class="fa-solid fa-certificate"></i>
        <div>
          <h4>Introduction to Python</h4>
          <span>Analytics Vidhya · Mar 16, 2021</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section class="section section-alt" id="projects">
  <div class="container">
    <p class="section-tag reveal">04 — Projects</p>
    <h2 class="section-title reveal">Selected <span class="accent-text">work.</span></h2>
    <p class="section-note reveal">A few representative projects — swap these placeholders for your real case studies, repos, and results.</p>

    <div class="projects-grid">
      <article class="project-card reveal">
        <div class="project-top">
          <i class="fa-solid fa-gauge-high"></i>
          <div class="project-links">
            <a href="https://github.com/nahidkhan070" target="_blank" rel="noopener" aria-label="View code"><i class="fa-brands fa-github"></i></a>
          </div>
        </div>
        <h3>ERP Uptime &amp; Access Dashboard</h3>
        <p>An internal SQL + Excel reporting dashboard tracking ERP system health, user access changes, and incident response times for leadership review.</p>
        <div class="tag-row">
          <span class="tag">SQL</span><span class="tag">Excel</span><span class="tag">ERP</span>
        </div>
      </article>

      <article class="project-card reveal">
        <div class="project-top">
          <i class="fa-solid fa-chart-column"></i>
          <div class="project-links">
            <a href="https://github.com/nahidkhan070" target="_blank" rel="noopener" aria-label="View code"><i class="fa-brands fa-github"></i></a>
          </div>
        </div>
        <h3>Automated MIS Reporting Toolkit</h3>
        <p>A set of Python and Excel scripts that automate recurring MIS reports, cutting manual preparation time and reducing reporting errors.</p>
        <div class="tag-row">
          <span class="tag">Python</span><span class="tag">MySQL</span><span class="tag">Automation</span>
        </div>
      </article>

      <article class="project-card reveal">
        <div class="project-top">
          <i class="fa-solid fa-users-gear"></i>
          <div class="project-links">
            <a href="https://github.com/nahidkhan070" target="_blank" rel="noopener" aria-label="View code"><i class="fa-brands fa-github"></i></a>
          </div>
        </div>
        <h3>User Access &amp; Role Governance System</h3>
        <p>A structured process (with supporting spreadsheets/tools) for provisioning, auditing, and revoking ERP user roles across departments.</p>
        <div class="tag-row">
          <span class="tag">ERP</span><span class="tag">Security</span><span class="tag">Process Design</span>
        </div>
      </article>
    </div>
  </div>
</section>

<!-- EDUCATION -->
<section class="section" id="education">
  <div class="container">
    <p class="section-tag reveal">05 — Education</p>
    <h2 class="section-title reveal">Academic <span class="accent-text">background.</span></h2>

    <div class="edu-grid">
      <div class="edu-card reveal">
        <div class="edu-icon"><i class="fa-solid fa-graduation-cap"></i></div>
        <span class="edu-date">2016 — 2017</span>
        <h3>Bachelor of Science in Computer Science &amp; Engineering</h3>
        <p class="edu-school">Gopalganj Science and Technology University</p>
        <p class="edu-meta">CGPA 2.70 / 4.00</p>
      </div>
      <div class="edu-card reveal">
        <div class="edu-icon"><i class="fa-solid fa-flask"></i></div>
        <span class="edu-date">2016</span>
        <h3>Higher Secondary Certificate (Science)</h3>
        <p class="edu-school">Birshreshtha Noor Mohammad Public College, Dhaka</p>
        <p class="edu-meta">GPA 5.00 / 5.00</p>
      </div>
      <div class="edu-card reveal">
        <div class="edu-icon"><i class="fa-solid fa-book"></i></div>
        <span class="edu-date">2014</span>
        <h3>Secondary School Certificate (Science)</h3>
        <p class="edu-school">Birshreshtha Noor Mohammad Public College, Dhaka</p>
        <p class="edu-meta">GPA 5.00 / 5.00</p>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="section section-contact" id="contact">
  <div class="container">
    <p class="section-tag reveal">06 — Contact</p>
    <h2 class="section-title reveal">Let's build something <span class="accent-text">reliable together.</span></h2>
    <p class="section-note reveal">Open to new opportunities in ERP administration, MIS, and IT systems support. Reach out any time.</p>

    <div class="contact-grid">
      <div class="contact-info reveal">
        <a class="contact-item" href="mailto:meghnahid@gmail.com">
          <i class="fa-solid fa-envelope"></i>
          <div><span>Email</span><strong>meghnahid@gmail.com</strong></div>
        </a>
        <a class="contact-item" href="tel:+8801609597666">
          <i class="fa-solid fa-phone"></i>
          <div><span>Phone</span><strong>+880 1609 597 666</strong></div>
        </a>
        <a class="contact-item" href="https://linkedin.com/in/nahidkhan0070" target="_blank" rel="noopener">
          <i class="fa-brands fa-linkedin-in"></i>
          <div><span>LinkedIn</span><strong>linkedin.com/in/nahidkhan0070</strong></div>
        </a>
        <a class="contact-item" href="https://github.com/nahidkhan070" target="_blank" rel="noopener">
          <i class="fa-brands fa-github"></i>
          <div><span>GitHub</span><strong>github.com/nahidkhan070</strong></div>
        </a>
        <a class="contact-item" href="#">
          <i class="fa-solid fa-location-dot"></i>
          <div><span>Location</span><strong>Gopalganj, Bangladesh</strong></div>
        </a>
      </div>

      <form class="contact-form reveal" id="contactForm">
        <div class="form-row">
          <div class="form-group">
            <input type="text" id="name" required placeholder=" " />
            <label for="name">Your Name</label>
          </div>
          <div class="form-group">
            <input type="email" id="email" required placeholder=" " />
            <label for="email">Your Email</label>
          </div>
        </div>
        <div class="form-group">
          <input type="text" id="subject" required placeholder=" " />
          <label for="subject">Subject</label>
        </div>
        <div class="form-group">
          <textarea id="message" rows="5" required placeholder=" "></textarea>
          <label for="message">Message</label>
        </div>
        <button type="submit" class="btn btn-primary btn-full">
          <span>Send Message</span><i class="fa-solid fa-paper-plane"></i>
        </button>
        <p class="form-hint">This form opens your email client via <code>mailto:</code> — no backend required.</p>
      </form>
    </div>
  </div>
</section>

</main>

<footer class="footer">
  <div class="container footer-inner">
    <a href="#home" class="logo">N<span class="accent">I</span></a>
    <p>&copy; <span id="year"></span> Nahidul Islam. Crafted with care.</p>
    <a href="#home" class="back-to-top" aria-label="Back to top"><i class="fa-solid fa-arrow-up"></i></a>
  </div>
</footer>

<script src="js/script.js"></script>
</body>
</html>
