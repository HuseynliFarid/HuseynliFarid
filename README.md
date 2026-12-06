<!DOCTYPE html>
<html lang="az">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ferid Huseynli | Backend & Game Developer</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-main: #090d16;
            --bg-card: #111827;
            --bg-card-hover: #1a2336;
            --border: rgba(255, 255, 255, 0.08);
            --accent: #38bdf8;
            --accent-2: #818cf8;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-main);
            color: var(--text-main);
            line-height: 1.6;
            background-image: 
                radial-gradient(circle at 15% 15%, rgba(56, 189, 248, 0.08), transparent 35%),
                radial-gradient(circle at 85% 30%, rgba(129, 140, 248, 0.08), transparent 35%);
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        /* Navbar */
        nav {
            position: sticky;
            top: 0;
            z-index: 100;
            backdrop-filter: blur(12px);
            background: rgba(9, 13, 22, 0.8);
            border-bottom: 1px solid var(--border);
        }

        .nav-container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 1rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'JetBrains Mono', monospace;
            font-weight: 700;
            font-size: 1.15rem;
            color: var(--accent);
        }

        .nav-links {
            display: flex;
            gap: 1.8rem;
            font-size: 0.92rem;
            color: var(--text-muted);
        }

        .nav-links a:hover {
            color: var(--text-main);
        }

        /* Container */
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 0 1.5rem;
        }

        /* Hero Section */
        .hero {
            padding: 5.5rem 0 4rem;
            display: grid;
            grid-template-columns: 1.4fr 0.8fr;
            gap: 3rem;
            align-items: center;
        }

        .badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.4rem 0.9rem;
            border-radius: 999px;
            background: rgba(56, 189, 248, 0.12);
            border: 1px solid rgba(56, 189, 248, 0.25);
            color: var(--accent);
            font-size: 0.85rem;
            font-weight: 500;
            margin-bottom: 1.2rem;
        }

        .hero h1 {
            font-size: 3.1rem;
            font-weight: 800;
            line-height: 1.15;
            margin-bottom: 1rem;
            letter-spacing: -0.02em;
        }

        .hero h1 span {
            background: linear-gradient(90deg, var(--accent), var(--accent-2));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero p {
            color: var(--text-muted);
            font-size: 1.05rem;
            max-width: 580px;
            margin-bottom: 1.8rem;
        }

        .hero-meta {
            display: flex;
            flex-wrap: wrap;
            gap: 1.2rem;
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 2rem;
        }

        .hero-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .btn {
            padding: 0.75rem 1.5rem;
            border-radius: 10px;
            font-weight: 600;
            font-size: 0.95rem;
            transition: all 0.2s ease;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--accent), var(--accent-2));
            color: #090d16;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(56, 189, 248, 0.25);
        }

        .btn-outline {
            background: var(--bg-card);
            border: 1px solid var(--border);
            color: var(--text-main);
        }

        .btn-outline:hover {
            border-color: var(--accent);
            background: var(--bg-card-hover);
        }

        .profile-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 20px;
            padding: 2rem;
            text-align: center;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.35);
        }

        .avatar-box {
            width: 150px;
            height: 150px;
            margin: 0 auto 1.2rem;
            border-radius: 50%;
            padding: 4px;
            background: linear-gradient(135deg, var(--accent), var(--accent-2));
        }

        .avatar-box img {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            object-fit: cover;
            background: #1e293b;
        }

        .profile-card h3 {
            font-size: 1.25rem;
            margin-bottom: 0.2rem;
        }

        .profile-card .handle {
            font-family: 'JetBrains Mono', monospace;
            font-size: 0.85rem;
            color: var(--accent);
            margin-bottom: 1rem;
        }

        .tags {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 0.5rem;
        }

        .tag {
            font-size: 0.78rem;
            padding: 0.3rem 0.7rem;
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.05);
            color: var(--text-muted);
        }

        /* Section Title */
        section {
            padding: 3.5rem 0;
        }

        .section-header {
            margin-bottom: 2rem;
        }

        .section-header h2 {
            font-size: 1.8rem;
            font-weight: 700;
            margin-bottom: 0.4rem;
        }

        .section-header p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        /* Skills Grid */
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }

        .skill-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 1.6rem;
            transition: border-color 0.2s ease;
        }

        .skill-card:hover {
            border-color: rgba(56, 189, 248, 0.4);
        }

        .skill-card h3 {
            font-size: 1.1rem;
            margin-bottom: 1rem;
            color: var(--accent);
        }

        .skill-list {
            display: flex;
            flex-wrap: wrap;
            gap: 0.6rem;
        }

        .skill-pill {
            padding: 0.45rem 0.85rem;
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid var(--border);
            font-family: 'JetBrains Mono', monospace;
            font-size: 0.85rem;
        }

        /* Projects Grid */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
            gap: 1.5rem;
        }

        .project-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 1.6rem;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s ease, border-color 0.2s ease;
        }

        .project-card:hover {
            transform: translateY(-4px);
            border-color: rgba(129, 140, 248, 0.45);
        }

        .project-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 0.8rem;
        }

        .project-title {
            font-size: 1.12rem;
            font-weight: 700;
            color: var(--text-main);
        }

        .lang-badge {
            font-family: 'JetBrains Mono', monospace;
            font-size: 0.75rem;
            padding: 0.25rem 0.6rem;
            border-radius: 6px;
            background: rgba(56, 189, 248, 0.12);
            color: var(--accent);
        }

        .project-desc {
            color: var(--text-muted);
            font-size: 0.9rem;
            margin-bottom: 1.3rem;
        }

        .project-link {
            font-size: 0.88rem;
            font-weight: 600;
            color: var(--accent);
            display: inline-flex;
            align-items: center;
            gap: 0.35rem;
        }

        .project-link:hover {
            text-decoration: underline;
        }

        /* Contact & Footer */
        .contact-box {
            background: linear-gradient(135deg, rgba(56, 189, 248, 0.1), rgba(129, 140, 248, 0.1));
            border: 1px solid var(--border);
            border-radius: 20px;
            padding: 2.5rem;
            text-align: center;
        }

        .contact-box h2 {
            font-size: 1.8rem;
            margin-bottom: 0.6rem;
        }

        .contact-box p {
            color: var(--text-muted);
            margin-bottom: 1.6rem;
        }

        .socials {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        footer {
            text-align: center;
            padding: 2rem 0;
            color: var(--text-muted);
            font-size: 0.85rem;
            border-top: 1px solid var(--border);
            margin-top: 3rem;
        }

        @media (max-width: 820px) {
            .hero {
                grid-template-columns: 1fr;
                text-align: center;
                padding-top: 3.5rem;
            }
            .hero p {
                margin-left: auto;
                margin-right: auto;
            }
            .hero-meta, .hero-buttons {
                justify-content: center;
            }
            .hero h1 {
                font-size: 2.3rem;
            }
        }
    </style>
</head>
<body>

    <nav>
        <div class="nav-container">
            <a href="#" class="logo">&lt;Ferid.Dev /&gt;</a>
            <div class="nav-links">
                <a href="#skills">Bacarıqlar</a>
                <a href="#projects">Layihələr</a>
                <a href="#contact">Əlaqə</a>
            </div>
        </div>
    </nav>

    <div class="container">
        <!-- Hero -->
        <section class="hero">
            <div>
                <div class="badge">🚀 Backend & C# Developer</div>
                <h1>Salam, mən <span>Fərid Hüseynli</span></h1>
                <p>
                    C#, .NET və MySQL ilə backend sistemlər quran, eyni zamanda Unity ilə 3D oyun mexanikaları üzərində işləyən proqramçıyam. Problem həll etməyi və təmiz arxitektura yazmağı sevirəm.
                </p>
                <div class="hero-meta">
                    <span>📍 Sumqayıt, Azərbaycan</span>
                    <span>💻 C# / .NET / Unity</span>
                    <span>🌌 SpaceX & Gym həvəskarı</span>
                </div>
                <div class="hero-buttons">
                    <a href="#projects" class="btn btn-primary">Layihələrimə Bax</a>
                    <a href="https://github.com/HuseynliFarid" target="_blank" class="btn btn-outline">GitHub Profili ↗</a>
                </div>
            </div>

            <div class="profile-card">
                <div class="avatar-box">
                    <!-- Öz şəklinin linkini və ya lokal fayl adını (məs: avatar.jpg) bura qoy -->
                    <img src="https://avatars.githubusercontent.com/HuseynliFarid" alt="Ferid Huseynli">
                </div>
                <h3>Ferid Huseynli</h3>
                <div class="handle">@HuseynliFarid</div>
                <div class="tags">
                    <span class="tag">C# Developer</span>
                    <span class="tag">.NET</span>
                    <span class="tag">Unity 3D</span>
                    <span class="tag">MySQL</span>
                    <span class="tag">Problem Solving</span>
                </div>
            </div>
        </section>

        <!-- Skills -->
        <section id="skills">
            <div class="section-header">
                <h2>Texniki Bacarıqlarım</h2>
                <p>İstifadə etdiyim və öyrənməyə davam etdiyim texnologiyalar</p>
            </div>
            <div class="skills-grid">
                <div class="skill-card">
                    <h3>⚙️ Backend & Core</h3>
                    <div class="skill-list">
                        <span class="skill-pill">C#</span>
                        <span class="skill-pill">.NET Core</span>
                        <span class="skill-pill">OOP</span>
                        <span class="skill-pill">MySQL</span>
                        <span class="skill-pill">REST API</span>
                    </div>
                </div>
                <div class="skill-card">
                    <h3>🎮 Game Development</h3>
                    <div class="skill-list">
                        <span class="skill-pill">Unity Engine</span>
                        <span class="skill-pill">HDRP / Lighting</span>
                        <span class="skill-pill">Blender 3D</span>
                        <span class="skill-pill">Game Physics</span>
                    </div>
                </div>
                <div class="skill-card">
                    <h3>🌐 Frontend & Alətlər</h3>
                    <div class="skill-list">
                        <span class="skill-pill">HTML5</span>
                        <span class="skill-pill">CSS3</span>
                        <span class="skill-pill">Git & GitHub</span>
                        <span class="skill-pill">Problem Solving</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects -->
        <section id="projects">
            <div class="section-header">
                <h2>Seçilmiş Layihələr</h2>
                <p>GitHub üzərində paylaşdığım əsas repozitoriyalar</p>
            </div>
            <div class="projects-grid">
                <div class="project-card">
                    <div>
                        <div class="project-top">
                            <span class="project-title">To4023SurvivalGame</span>
                            <span class="lang-badge">C# / Unity</span>
                        </div>
                        <p class="project-desc">Unity mühərrikində C# ilə hazırlanmış 3D survival oyun layihəsi və oyun mexanikaları.</p>
                    </div>
                    <a href="https://github.com/HuseynliFarid/To4023SurvivalGame" target="_blank" class="project-link">GitHub-da bax →</a>
                </div>

                <div class="project-card">
                    <div>
                        <div class="project-top">
                            <span class="project-title">OOPTASKS</span>
                            <span class="lang-badge">C#</span>
                        </div>
                        <p class="project-desc">Obyekt Yönümlü Proqramlaşdırma (OOP) prinsipləri və alqoritmik məsələlərin C# həlləri.</p>
                    </div>
                    <a href="https://github.com/HuseynliFarid/OOPTASKS" target="_blank" class="project-link">GitHub-da bax →</a>
                </div>

                <div class="project-card">
                    <div>
                        <div class="project-top">
                            <span class="project-title">ProgrammingInCSharpCourse</span>
                            <span class="lang-badge">C# / .NET</span>
                        </div>
                        <p class="project-desc">C# və .NET Core üzrə praktik tapşırıqlar, struktur və backend əsasları.</p>
                    </div>
                    <a href="https://github.com/HuseynliFarid/ProgrammingInCSharpCourse" target="_blank" class="project-link">GitHub-da bax →</a>
                </div>

                <div class="project-card">
                    <div>
                        <div class="project-top">
                            <span class="project-title">Test-Project100</span>
                            <span class="lang-badge">C#</span>
                        </div>
                        <p class="project-desc">Yeni texnologiyaların, kod strukturlarının və backend yanaşmalarının sınaq layihəsi.</p>
                    </div>
                    <a href="https://github.com/HuseynliFarid/Test-Project100" target="_blank" class="project-link">GitHub-da bax →</a>
                </div>

                <div class="project-card">
                    <div>
                        <div class="project-top">
                            <span class="project-title">My-ATW101-Repository</span>
                            <span class="lang-badge">HTML / CSS</span>
                        </div>
                        <p class="project-desc">Veb texnologiyaları və frontend strukturunun qurulması üzrə təcrübə layihəsi.</p>
                    </div>
                    <a href="https://github.com/HuseynliFarid/My-ATW101-Repository" target="_blank" class="project-link">GitHub-da bax →</a>
                </div>
            </div>
        </section>

        <!-- Contact -->
        <section id="contact">
            <div class="contact-box">
                <h2>Əlaqə Saxlayaq</h2>
                <p>Layihələr, əməkdaşlıq və ya suallar üçün mənə yaza bilərsiniz.</p>
                <div class="socials">
                    <a href="mailto:huseynliferid@gmail.com" class="btn btn-primary">✉️ E-poçt Göndər</a>
                    <a href="https://github.com/HuseynliFarid" target="_blank" class="btn btn-outline">GitHub</a>
                    <a href="https://stackoverflow.com" target="_blank" class="btn btn-outline">Stack Overflow</a>
                </div>
            </div>
        </section>
    </div>

    <footer>
        © 2026 Ferid Huseynli. Bütün hüquqlar qorunur.
    </footer>

</body>
</html>
