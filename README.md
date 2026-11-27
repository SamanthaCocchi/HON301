
/* ==========================================
   GENERATIONS TOGETHER - COMPLETE CSS
========================================== */

:root {
    --light-purple: #f3e8fa;
    --primary-purple: #8e44ad;
    --medium-purple: #bb8fce;
    --white: #ffffff;
    --text-dark: #2d3436;
    --yellow-accent: #f4d03f;

    --Baby-Boomers-blue: #6495b1;
    --Millennial-green: #72b59a;
    --Gen-Z-red: #d77b83;
    --gen-Alpha-yellow: #f4d77a;
}

/* GLOBAL */
* {
    box-sizing: border-box;
}

html {
    font-size: 16px;
    width: 100%;
    overflow-x: hidden;
}

body {
    font-family: 'Segoe UI', sans-serif;
    margin: 0;
    padding: 0;
    width: 100%;
    min-width: 320px;
    background-color: var(--light-purple);
    color: var(--text-dark);
    background-image: url("data:image/svg+xml,%3Csvg width='200' height='200' viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Ctext x='20' y='40' fill='%238e44ad' font-size='20' opacity='0.08'%3E+%3C/text%3E%3Ctext x='150' y='30' fill='%238e44ad' font-size='16' opacity='0.06'%3EABC%3C/text%3E%3Ctext x='110' y='110' fill='%238e44ad' font-size='24' opacity='0.04'%3E?%3C/text%3E%3Ctext x='30' y='160' fill='%238e44ad' font-size='18' opacity='0.07'%3E123%3C/text%3E%3Ctext x='160' y='170' fill='%238e44ad' font-size='22' opacity='0.05'%3E=%3C/text%3E%3Ctext x='90' y='50' fill='%238e44ad' font-size='14' opacity='0.06'%3E%C3%B7%3C/text%3E%3C/svg%3E");
    background-repeat: repeat;
    line-height: 1.6;
}

/* NAVIGATION */
nav {
    background-color: var(--white);
    padding: 0.35rem 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.05);
    position: sticky;
    top: 0;
    z-index: 1000;
    border-bottom: 4px solid var(--medium-purple);
}

.logo-container {
    display: flex;
    align-items: center;
    gap: 10px;
    cursor: pointer;
    min-width: 0;
    flex: 0 0 auto;
}

.logo-image {
    display: block;
    width: 190px;
    height: auto;
    max-height: 128px;
    object-fit: contain;
}

.nav-links {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
}

.nav-links a {
    text-decoration: none;
    color: var(--text-dark);
    margin-left: 8px;
    font-weight: 700;
    cursor: pointer;
}

.nav-links a:hover {
    color: var(--primary-purple);
}

/* PAGE MANAGEMENT */
.page-section {
    display: none;
    animation: fadeIn 0.6s ease-out;
}

.active {
    display: block;
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

/* BUTTONS */
.btn {
    background-color: var(--primary-purple);
    color: white;
    padding: 18px 40px;
    border: 2px solid var(--primary-purple);
    border-radius: 50px;
    font-size: 1.2rem;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
    text-decoration: none;
    display: inline-block;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.btn:hover {
    background-color: white;
    color: var(--primary-purple);
    transform: scale(1.05);
}

/* HERO CAROUSEL */
.hero-carousel {
    position: relative;
    height: 75vh;
    min-height: 450px;
    width: 100%;
    overflow: hidden;
    display: flex;
    justify-content: center;
    align-items: center;
}

.slide {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-size: cover;
    background-position: center;
    opacity: 0;
    transition: opacity 1.5s ease-in-out;
}

.slide.current {
    opacity: 1;
}

.carousel-overlay {
    position: absolute;
    inset: 0;
    background: rgba(45, 52, 70, 0.4);
    z-index: 2;
}

.hero-content {
    position: relative;
    z-index: 3;
    text-align: center;
    color: white;
    padding: 40px;
    background: rgba(142, 68, 173, 0.2);
    backdrop-filter: blur(8px);
    border-radius: 30px;
    border: 2px solid rgba(255,255,255,0.3);
    max-width: 800px;
    width: calc(100% - 40px);
    margin: 0 20px;
}

/* SUBJECTS AND GENERATIONS */
.subject-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
    margin-top: 40px;
}

.subject-card {
    padding: 30px;
    border-radius: 20px;
    color: white;
    text-align: center;
    box-shadow: 0 10px 20px rgba(0,0,0,0.1);
}

.baby-boomers {
    background-color: var(--Baby-Boomers-blue);
}

.millennial {
    background-color: var(--Millennial-green);
}

.gen-z {
    background-color: var(--Gen-Z-red);
}

.gen-alpha {
    background-color: var(--gen-Alpha-yellow);
    color: #2d3436;
}

/* QUIZ */
.depot-container {
    width: 90%;
    max-width: 1400px;
    margin: 40px auto;
    background: white;
    border-radius: 40px;
    overflow: hidden;
    box-shadow: 0 25px 60px rgba(0,0,0,0.15);
    border: 8px solid var(--medium-purple);
    min-height: 600px;
    display: flex;
    flex-direction: column;
}

.depot-header {
    background: var(--primary-purple);
    color: white;
    padding: 40px;
    text-align: center;
}

.depot-body {
    padding: 60px;
    text-align: center;
    flex-grow: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.progress-track {
    background: #eee;
    height: 15px;
    border-radius: 10px;
    margin: 0 auto 40px;
    overflow: hidden;
    width: 80%;
}

.progress-train {
    background: var(--yellow-accent);
    height: 100%;
    width: 0%;
    transition: width 0.4s ease;
}

#quiz-options {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 20px;
    max-width: 1000px;
    width: 100%;
    margin: 0 auto;
}

.quiz-option {
    padding: 25px;
    background: var(--light-purple);
    border: 3px solid transparent;
    border-radius: 20px;
    font-size: 1.3rem;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

.quiz-option:hover {
    border-color: var(--primary-purple);
    background: white;
    transform: translateY(-3px);
}

/* CONDUCTOR CARDS */
.conductor-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 30px;
    padding: 40px 10%;
}

.conductor-card {
    background: white;
    padding: 30px;
    border-radius: 30px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.05);
    border: 2px solid var(--light-purple);
    text-align: center;
}

.conductor-card img {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    border: 5px solid var(--light-purple);
    object-fit: cover;
    object-position: center;
    margin-bottom: 20px;
}

.conductor-card h3 {
    color: var(--primary-purple);
    font-size: 1.5rem;
    margin: 0;
}

.conductor-card .title {
    font-weight: bold;
    color: var(--medium-purple);
    font-size: 0.9rem;
    text-transform: uppercase;
    margin-bottom: 15px;
    display: block;
}

.conductor-card .bio {
    font-size: 0.95rem;
    color: #555;
    font-style: italic;
    line-height: 1.4;
}

/* PRICING */
.pricing-container {
    display: flex;
    justify-content: center;
    gap: 24px;
    flex-wrap: wrap;
    align-items: stretch;
    padding: 20px 8px;
}

/* PROGRAMS */
.Programs {
    display: flex;
    justify-content: center;
    gap: 30px;
    flex-wrap: wrap;
    padding: 40px 0;
}

.plan {
    background: white;
    padding: 40px;
    border-radius: 30px;
    width: 300px;
    flex: 0 1 300px;
    text-align: center;
    border: 2px solid var(--medium-purple);
    box-shadow: 0 10px 30px rgba(0,0,0,0.05);
    transition: 0.3s;
}

.plan:hover {
    transform: translateY(-10px);
}

.tier-icon-wrapper {
    background-color: var(--light-purple);
    width: 120px;
    height: 120px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 20px;
    font-size: 4rem;
    border: 4px solid var(--medium-purple);
}

/* LAYOUT */
.section-padding {
    padding: 80px 10%;
}

footer {
    text-align: center;
    padding: 40px;
    background: white;
    color: var(--primary-purple);
    font-weight: bold;
}

/* TABLET */
@media (max-width: 900px) {
    .pricing-container {
        justify-content: flex-start;
        overflow-x: auto;
    }
}

/* MOBILE */
@media (max-width: 700px) {
    .logo-image {
        width: 145px;
        max-height: 98px;
    }

    nav {
        padding-left: 4%;
        padding-right: 4%;
    }

    .nav-links {
        gap: 6px;
    }

    .nav-links a {
        margin-left: 5px;
        font-size: 0.82rem;
    }

    .hero-carousel {
        height: 65vh;
        min-height: 380px;
    }

    .hero-content {
        padding: 25px 18px;
    }

    .depot-body {
        padding: 30px 18px;
    }

    #quiz-options {
        grid-template-columns: 1fr;
    }

    .depot-header {
        padding: 25px 15px;
    }

    .section-padding {
        padding: 45px 6%;
    }

    .conductor-grid {
        padding: 25px 6%;
    }

    .plan {
        flex-basis: min(300px, 100%);
    }

    .Programs {
        padding: 25px 10px;
    }
}

/* SMALL PHONES */
@media (max-width: 400px) {
    .nav-links a {
        font-size: 0.75rem;
    }

    .btn {
        padding: 14px 24px;
        font-size: 1rem;
    }

    .quiz-option {
        font-size: 1.05rem;
        padding: 18px;
    }
}
