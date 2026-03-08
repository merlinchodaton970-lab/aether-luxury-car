# aether-luxury-car
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AETHER - L'Automobile Redéfinie</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;900&family=Montserrat:wght@300;400;600&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        :root {
            --gold: #D4AF37;
            --gold-light: #F4E4BC;
            --black: #0a0a0a;
            --dark-gray: #1a1a1a;
            --white: #ffffff;
        }
        
        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--black);
            color: var(--white);
            overflow-x: hidden;
        }
        
        /* Logo SVG Animation */
        .logo-container {
            position: fixed;
            top: 30px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 1000;
            mix-blend-mode: difference;
        }
        
        .logo-svg {
            width: 120px;
            height: 60px;
            filter: drop-shadow(0 0 20px rgba(212, 175, 55, 0.3));
        }
        
        .logo-path {
            fill: none;
            stroke: var(--gold);
            stroke-width: 2;
            stroke-dasharray: 1000;
            stroke-dashoffset: 1000;
            animation: drawLogo 3s ease-out forwards;
        }
        
        .logo-fill {
            fill: var(--gold);
            opacity: 0;
            animation: fillLogo 1s ease-out 2s forwards;
        }
        
        @keyframes drawLogo {
            to { stroke-dashoffset: 0; }
        }
        
        @keyframes fillLogo {
            to { opacity: 1; }
        }
        
        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 100px 50px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 999;
            background: linear-gradient(to bottom, rgba(0,0,0,0.9) 0%, transparent 100%);
        }
        
        .nav-links {
            display: flex;
            gap: 40px;
            list-style: none;
        }
        
        .nav-links a {
            color: var(--white);
            text-decoration: none;
            font-size: 12px;
            letter-spacing: 3px;
            text-transform: uppercase;
            transition: color 0.3s;
            position: relative;
        }
        
        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 1px;
            background: var(--gold);
            transition: width 0.3s;
        }
        
        .nav-links a:hover {
            color: var(--gold);
        }
        
        .nav-links a:hover::after {
            width: 100%;
        }
        
        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            position: relative;
            overflow: hidden;
        }
        
        .hero-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 20% 50%, rgba(212, 175, 55, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(212, 175, 55, 0.05) 0%, transparent 50%),
                linear-gradient(135deg, var(--black) 0%, var(--dark-gray) 100%);
            z-index: -2;
        }
        
        .hero-car {
            position: absolute;
            bottom: 10%;
            width: 80%;
            max-width: 1200px;
            height: 300px;
            background: linear-gradient(90deg, 
                transparent 0%, 
                rgba(212, 175, 55, 0.1) 20%, 
                rgba(212, 175, 55, 0.2) 50%, 
                rgba(212, 175, 55, 0.1) 80%, 
                transparent 100%);
            border-radius: 200px 200px 50px 50px;
            filter: blur(1px);
            transform: perspective(1000px) rotateX(10deg);
            box-shadow: 
                0 50px 100px rgba(0,0,0,0.8),
                inset 0 -20px 40px rgba(212, 175, 55, 0.1);
            animation: float 6s ease-in-out infinite;
        }
        
        .hero-car::before {
            content: '';
            position: absolute;
            top: -50px;
            left: 10%;
            right: 10%;
            height: 100px;
            background: linear-gradient(to bottom, rgba(255,255,255,0.1), transparent);
            border-radius: 50%;
            filter: blur(20px);
        }
        
        @keyframes float {
            0%, 100% { transform: perspective(1000px) rotateX(10deg) translateY(0); }
            50% { transform: perspective(1000px) rotateX(10deg) translateY(-20px); }
        }
        
        .hero-content {
            text-align: center;
            z-index: 1;
            margin-top: -100px;
        }
        
        .hero h1 {
            font-family: 'Cinzel', serif;
            font-size: 8vw;
            font-weight: 900;
            letter-spacing: 20px;
            background: linear-gradient(135deg, var(--white) 0%, var(--gold-light) 50%, var(--gold) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 20px;
            opacity: 0;
            animation: fadeInUp 1s ease-out 0.5s forwards;
        }
        
        .hero-subtitle {
            font-size: 14px;
            letter-spacing: 10px;
            text-transform: uppercase;
            color: var(--gold);
            margin-bottom: 40px;
            opacity: 0;
            animation: fadeInUp 1s ease-out 0.8s forwards;
        }
        
        .hero-desc {
            font-size: 16px;
            font-weight: 300;
            letter-spacing: 2px;
            max-width: 600px;
            margin: 0 auto;
            line-height: 1.8;
            opacity: 0;
            animation: fadeInUp 1s ease-out 1.1s forwards;
        }
        
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .scroll-indicator {
            position: absolute;
            bottom: 40px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            opacity: 0;
            animation: fadeIn 1s ease-out 2s forwards;
        }
        
        .scroll-line {
            width: 1px;
            height: 60px;
            background: linear-gradient(to bottom, var(--gold), transparent);
            animation: scrollPulse 2s infinite;
        }
        
        @keyframes scrollPulse {
            0%, 100% { opacity: 0.3; height: 60px; }
            50% { opacity: 1; height: 80px; }
        }
        
        @keyframes fadeIn {
            to { opacity: 1; }
        }
        
        /* Features Section */
        .features {
            padding: 150px 50px;
            background: var(--dark-gray);
            position: relative;
        }
        
        .section-title {
            font-family: 'Cinzel', serif;
            font-size: 48px;
            text-align: center;
            margin-bottom: 100px;
            position: relative;
            display: inline-block;
            left: 50%;
            transform: translateX(-50%);
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            bottom: -20px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 2px;
            background: var(--gold);
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 60px;
            max-width: 1400px;
            margin: 0 auto;
        }
        
        .feature-card {
            background: rgba(255,255,255,0.03);
            border: 1px solid rgba(212, 175, 55, 0.2);
            padding: 50px;
            text-align: center;
            transition: all 0.5s;
            position: relative;
            overflow: hidden;
        }
        
        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(212, 175, 55, 0.1), transparent);
            transition: left 0.5s;
        }
        
        .feature-card:hover::before {
            left: 100%;
        }
        
        .feature-card:hover {
            transform: translateY(-10px);
            border-color: var(--gold);
            box-shadow: 0 20px 40px rgba(0,0,0,0.5);
        }
        
        .feature-icon {
            width: 80px;
            height: 80px;
            margin: 0 auto 30px;
            border: 2px solid var(--gold);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 32px;
            color: var(--gold);
        }
        
        .feature-card h3 {
            font-family: 'Cinzel', serif;
            font-size: 24px;
            margin-bottom: 20px;
            color: var(--gold-light);
        }
        
        .feature-card p {
            font-size: 14px;
            line-height: 1.8;
            color: #aaa;
        }
        
        /* Specs Section */
        .specs {
            padding: 150px 50px;
            background: var(--black);
            position: relative;
            overflow: hidden;
        }
        
        .specs::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -20%;
            width: 800px;
            height: 800px;
            background: radial-gradient(circle, rgba(212, 175, 55, 0.05) 0%, transparent 70%);
            border-radius: 50%;
        }
        
        .specs-content {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 100px;
            align-items: center;
        }
        
        .specs-text h2 {
            font-family: 'Cinzel', serif;
            font-size: 42px;
            margin-bottom: 40px;
            line-height: 1.2;
        }
        
        .specs-list {
            list-style: none;
        }
        
        .specs-list li {
            padding: 20px 0;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.3s;
        }
        
        .specs-list li:hover {
            padding-left: 20px;
            color: var(--gold);
        }
        
        .spec-label {
            font-size: 14px;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: #888;
        }
        
        .spec-value {
            font-family: 'Cinzel', serif;
            font-size: 24px;
            color: var(--gold);
        }
        
        .specs-visual {
            position: relative;
            height: 500px;
            background: linear-gradient(135deg, rgba(212, 175, 55, 0.1) 0%, transparent 100%);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px solid rgba(212, 175, 55, 0.2);
        }
        
        .speedometer {
            width: 300px;
            height: 300px;
            border-radius: 50%;
            border: 3px solid rgba(212, 175, 55, 0.3);
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .speedometer::before {
            content: '';
            position: absolute;
            width: 100%;
            height: 100%;
            border-radius: 50%;
            border: 3px solid transparent;
            border-top-color: var(--gold);
            animation: rotate 10s linear infinite;
        }
        
        @keyframes rotate {
            to { transform: rotate(360deg); }
        }
        
        .speed-value {
            font-family: 'Cinzel', serif;
            font-size: 72px;
            font-weight: 900;
            color: var(--gold);
        }
        
        .speed-unit {
            font-size: 18px;
            color: #888;
            margin-left: 10px;
        }
        
        /* Gallery */
        .gallery {
            padding: 150px 50px;
            background: var(--dark-gray);
        }
        
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            max-width: 1400px;
            margin: 0 auto;
        }
        
        .gallery-item {
            position: relative;
            overflow: hidden;
            aspect-ratio: 16/9;
            background: linear-gradient(135deg, #2a2a2a 0%, #1a1a1a 100%);
            cursor: pointer;
        }
        
        .gallery-item:nth-child(2) {
            grid-column: span 2;
            grid-row: span 2;
        }
        
        .gallery-item::after {
            content: 'AETHER';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-family: 'Cinzel', serif;
            font-size: 24px;
            letter-spacing: 10px;
            color: var(--gold);
            opacity: 0;
            transition: opacity 0.3s;
            pointer-events: none;
        }
        
        .gallery-item:hover::after {
            opacity: 1;
        }
        
        .gallery-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            opacity: 0;
            transition: opacity 0.3s;
        }
        
        .gallery-item:hover::before {
            opacity: 1;
        }
        
        /* Configurator */
        .configurator {
            padding: 150px 50px;
            background: var(--black);
            text-align: center;
        }
        
        .config-container {
            max-width: 1000px;
            margin: 60px auto 0;
            background: rgba(255,255,255,0.02);
            border: 1px solid rgba(212, 175, 55, 0.2);
            padding: 60px;
            border-radius: 10px;
        }
        
        .color-options {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-bottom: 40px;
        }
        
        .color-btn {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            border: 3px solid transparent;
            cursor: pointer;
            transition: all 0.3s;
            position: relative;
        }
        
        .color-btn:hover, .color-btn.active {
            border-color: var(--gold);
            transform: scale(1.2);
        }
        
        .color-btn::after {
            content: attr(data-name);
            position: absolute;
            bottom: -30px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 12px;
            letter-spacing: 1px;
            white-space: nowrap;
            opacity: 0;
            transition: opacity 0.3s;
        }
        
        .color-btn:hover::after {
            opacity: 1;
        }
        
        .config-price {
            font-family: 'Cinzel', serif;
            font-size: 48px;
            color: var(--gold);
            margin-top: 40px;
        }
        
        .cta-button {
            display: inline-block;
            margin-top: 40px;
            padding: 20px 60px;
            background: transparent;
            border: 2px solid var(--gold);
            color: var(--gold);
            font-family: 'Montserrat', sans-serif;
            font-size: 14px;
            letter-spacing: 3px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
            text-decoration: none;
        }
        
        .cta-button::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: var(--gold);
            transition: left 0.3s;
            z-index: -1;
        }
        
        .cta-button:hover {
            color: var(--black);
        }
        
        .cta-button:hover::before {
            left: 0;
        }
        
        /* Footer */
        footer {
            padding: 80px 50px 40px;
            background: var(--dark-gray);
            border-top: 1px solid rgba(212, 175, 55, 0.2);
            text-align: center;
        }
        
        .footer-logo {
            font-family: 'Cinzel', serif;
            font-size: 36px;
            letter-spacing: 10px;
            color: var(--gold);
            margin-bottom: 40px;
            display: inline-block;
        }
        
        .footer-links {
            display: flex;
            justify-content: center;
            gap: 40px;
            margin-bottom: 60px;
            list-style: none;
        }
        
        .footer-links a {
            color: #888;
            text-decoration: none;
            font-size: 12px;
            letter-spacing: 2px;
            text-transform: uppercase;
            transition: color 0.3s;
        }
        
        .footer-links a:hover {
            color: var(--gold);
        }
        
        .copyright {
            font-size: 12px;
            color: #555;
            letter-spacing: 1px;
        }
        
        /* Responsive */
        @media (max-width: 968px) {
            .specs-content {
                grid-template-columns: 1fr;
            }
            
            .gallery-grid {
                grid-template-columns: 1fr;
            }
            
            .gallery-item:nth-child(2) {
                grid-column: span 1;
                grid-row: span 1;
            }
            
            .hero h1 {
                font-size: 12vw;
                letter-spacing: 10px;
            }
        }
    </style>
</head>
<body>

    <!-- Logo SVG -->
    <div class="logo-container">
        <svg class="logo-svg" viewBox="0 0 200 100" xmlns="http://www.w3.org/2000/svg">
            <!-- AETHER Logo: Stylized A with wings/velocity lines -->
            <defs>
                <linearGradient id="goldGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" style="stop-color:#F4E4BC;stop-opacity:1" />
                    <stop offset="50%" style="stop-color:#D4AF37;stop-opacity:1" />
                    <stop offset="100%" style="stop-color:#B8941F;stop-opacity:1" />
                </linearGradient>
            </defs>
            
            <!-- Main A shape -->
            <path class="logo-path" d="M 100 10 L 140 90 L 120 90 L 110 70 L 90 70 L 80 90 L 60 90 Z M 95 35 L 85 55 L 105 55 Z" />
            
            <!-- Wings/Lines suggesting speed -->
            <path class="logo-path" d="M 140 50 L 180 30 L 175 40 L 190 35 L 180 50 L 185 55 L 170 60" />
            <path class="logo-path" d="M 60 50 L 20 30 L 25 40 L 10 35 L 20 50 L 15 55 L 30 60" />
            
            <!-- Fill version (appears after animation) -->
            <path class="logo-fill" d="M 100 10 L 140 90 L 120 90 L 110 70 L 90 70 L 80 90 L 60 90 Z M 95 35 L 85 55 L 105 55 Z" />
            <path class="logo-fill" d="M 140 50 L 180 30 L 175 40 L 190 35 L 180 50 L 185 55 L 170 60" />
            <path class="logo-fill" d="M 60 50 L 20 30 L 25 40 L 10 35 L 20 50 L 15 55 L 30 60" />
        </svg>
    </div>

    <!-- Navigation -->
    <nav>
        <ul class="nav-links">
            <li><a href="#concept">Concept</a></li>
            <li><a href="#specs">Performance</a></li>
            <li><a href="#gallery">Galerie</a></li>
        </ul>
        <ul class="nav-links">
            <li><a href="#config">Configurer</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-bg"></div>
        <div class="hero-car"></div>
        <div class="hero-content">
            <h1>AETHER</h1>
            <p class="hero-subtitle">L'Automobile Redéfinie</p>
            <p class="hero-desc">
                Où l'ingénierie quantique rencontre l'artisanat séculaire. 
                Une symphonie de lumière, de vitesse et de silence absolu.
            </p>
        </div>
        <div class="scroll-indicator">
            <span style="font-size: 10px; letter-spacing: 3px; color: var(--gold);">DÉCOUVRIR</span>
            <div class="scroll-line"></div>
        </div>
    </section>

    <!-- Features -->
    <section class="features" id="concept">
        <h2 class="section-title">L'Excellence</h2>
        <div class="features-grid">
            <div class="feature-card">
                <div class="feature-icon">⚡</div>
                <h3>Propulsion Quantique</h3>
                <p>Moteur à fusion froide générant 2000 chevaux avec zéro émission. Autonomie illimitée théorique.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">◈</div>
                <h3>Carrosserie Vivante</h3>
                <p>Alliage de métal liquide mémoire de forme. La carrosserie s'adapte à l'aérodynamique en temps réel.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">◉</div>
                <h3>Conscience Neural</h3>
                <p>IA prédictive fusionnée avec votre esprit via interface neuronale. La voiture devient une extension de vous.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">✦</div>
                <h3>Gravité Zéro</h3>
                <p>Suspension magnétique quantique annulant les forces d'inertie. Confort absolu même à 400 km/h.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">◐</div>
                <h3>Invisibilité Sélective</h3>
                <p>Camouflage optique actif. Devenez invisible... ou affichez votre présence avec éclat.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">∞</div>
                <h3>Intemporalité</h3>
                <p>Matériaux auto-régénérants. Votre AETHER reste immaculée pour l'éternité.</p>
            </div>
        </div>
    </section>

    <!-- Specs -->
    <section class="specs" id="specs">
        <div class="specs-content">
            <div class="specs-text">
                <h2>Performance<br>Transcendante</h2>
                <ul class="specs-list">
                    <li>
                        <span class="spec-label">Accélération 0-100 km/h</span>
                        <span class="spec-value">1.9s</span>
                    </li>
                    <li>
                        <span class="spec-label">Vitesse Maximale</span>
                        <span class="spec-value">480 km/h</span>
                    </li>
                    <li>
                        <span class="spec-label">Puissance</span>
                        <span class="spec-value">2000 CV</span>
                    </li>
                    <li>
                        <span class="spec-label">Couple</span>
                        <span class="spec-value">3000 Nm</span>
                    </li>
                    <li>
                        <span class="spec-label">Masse</span>
                        <span class="spec-value">980 kg</span>
                    </li>
                    <li>
                        <span class="spec-label">Autonomie</span>
                        <span class="spec-value">∞ Illimitée</span>
                    </li>
                </ul>
            </div>
            <div class="specs-visual">
                <div class="speedometer">
                    <div>
                        <span class="speed-value">480</span>
                        <span class="speed-unit">km/h</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery -->
    <section class="gallery" id="gallery">
        <h2 class="section-title">Vision</h2>
        <div class="gallery-grid">
            <div class="gallery-item"></div>
            <div class="gallery-item"></div>
            <div class="gallery-item"></div>
            <div class="gallery-item"></div>
            <div class="gallery-item"></div>
        </div>
    </section>

    <!-- Configurator -->
    <section class="configurator" id="config">
        <h2 class="section-title">Configurez Votre AETHER</h2>
        <div class="config-container">
            <p style="margin-bottom: 30px; color: #888; letter-spacing: 2px;">CHOISISSEZ VOTRE ESSENCE</p>
            <div class="color-options">
                <div class="color-btn active" style="background: linear-gradient(135deg, #1a1a1a, #000);" data-name="Obsidian Noir"></div>
                <div class="color-btn" style="background: linear-gradient(135deg, #D4AF37, #B8941F);" data-name="Or Céleste"></div>
                <div class="color-btn" style="background: linear-gradient(135deg, #C0C0C0, #E8E8E8);" data-name="Argent Lunaire"></div>
                <div class="color-btn" style="background: linear-gradient(135deg, #1e3a5f, #0a1929);" data-name="Bleu Abyssal"></div>
                <div class="color-btn" style="background: linear-gradient(135deg, #722F37, #4a1c24);" data-name="Rouge Nébuleuse"></div>
            </div>
            <div class="config-price">€ 2,400,000</div>
            <a href="#" class="cta-button">Réserver Maintenant</a>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="footer-logo">AETHER</div>
        <ul class="footer-links">
            <li><a href="#">Instagram</a></li>
            <li><a href="#">Twitter</a></li>
            <li><a href="#">YouTube</a></li>
            <li><a href="#">LinkedIn</a></li>
        </ul>
        <p class="copyright">© 2026 AETHER Motors. L'élèvement mécanique. Tous droits réservés.</p>
    </footer>

    <script>
        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });

        // Color selector
        document.querySelectorAll('.color-btn').forEach(btn => {
            btn.addEventListener('click', function() {
                document.querySelectorAll('.color-btn').forEach(b => b.classList.remove('active'));
                this.classList.add('active');
            });
        });

        // Parallax effect
        window.addEventListener('scroll', () => {
            const scrolled = window.pageYOffset;
            const heroCar = document.querySelector('.hero-car');
            if (heroCar) {
                heroCar.style.transform = `perspective(1000px) rotateX(10deg) translateY(${scrolled * 0.5}px)`;
            }
        });
    </script>

</body>
</html>
