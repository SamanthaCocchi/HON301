<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Generations Together - Old Skills. New Perspectives. Stronger Communities.">
<title>Generations Together</title>

<style>
:root {
    --light-purple: #f3eafa;
    --medium-purple: #c39bd3;
    --primary-purple: #8e44ad;
    --dark-purple: #633078;
    --text-dark: #2d3436;
    --white: #ffffff;
    --yellow-accent: #f4d35e;
    --baby-boomers-blue: #5b9bd5;
    --millennial-green: #69b578;
    --gen-z-red: #e87979;
    --gen-alpha-yellow: #f4d35e;
}

* {
    box-sizing: border-box;
}

html {
    width: 100%;
    min-width: 100%;
    margin: 0;
    padding: 0;
    font-size: 16px;
    zoom: 1;
    scroll-behavior: smooth;
}

body {
    width: 100%;
    min-width: 100%;
    max-width: none;
    min-height: 100vh;
    margin: 0;
    padding: 0;
    font-family: 'Segoe UI', Arial, sans-serif;
    background-color: var(--light-purple);
    color: var(--text-dark);
    line-height: 1.6;
    overflow-x: hidden;
    transform: none;
    background-image: url("data:image/svg+xml,%3Csvg width='200' height='200' viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Ctext x='20' y='40' fill='%238e44ad' font-size='20' opacity='0.08'%3E+%3C/text%3E%3Ctext x='150' y='30' fill='%238e44ad' font-size='16' opacity='0.06'%3EABC%3C/text%3E%3Ctext x='110' y='110' fill='%238e44ad' font-size='24' opacity='0.04'%3E?%3C/text%3E%3Ctext x='30' y='160' fill='%238e44ad' font-size='18' opacity='0.07'%3E123%3C/text%3E%3C/svg%3E");
}

img {
    max-width: 100%;
    height: auto;
}

h1, h2, h3 {
    line-height: 1.2;
}

h1, h2 {
    color: var(--dark-purple);
}

button {
    font-family: inherit;
}

nav {
    background: white;
    width: 100%;
    padding: 12px 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
    position: sticky;
    top: 0;
    z-index: 1000;
    box-shadow: 0 4px 10px rgba(0,0,0,.06);
    border-bottom: 4px solid var(--medium-purple);
}

.logo-container {
    display: flex;
    align-items: center;
    gap: 10px;
    cursor: pointer;
    font-size: 1.25rem;
    font-weight: 900;
    color: var(--primary-purple);
}

.logo-symbol {
    font-size: 2rem;
}

.nav-links {
    display: flex;
    flex-wrap: wrap;
    gap: 18px;
}

.nav-links a {
    text-decoration: none;
    color: var(--text-dark);
    font-weight: 700;
    cursor: pointer;
}

.nav-links a:hover {
    color: var(--primary-purple);
}

main,
.page-section {
    width: 100%;
    max-width: none;
    margin-left: 0;
    margin-right: 0;
}

.page-section {
    display: none;
    animation: fadeIn .4s ease;
}

.page-section.active {
    display: block;
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

.btn {
    display: inline-block;
    padding: 14px 30px;
    background: var(--primary-purple);
    color: white;
    border: 2px solid var(--primary-purple);
    border-radius: 50px;
    text-decoration: none;
    font-weight: bold;
    font-size: 1rem;
    cursor: pointer;
    transition: .25s;
    margin: 5px;
}

.btn:hover {
    background: white;
    color: var(--primary-purple);
    transform: translateY(-3px);
}

.btn-secondary {
    background: white;
    color: var(--primary-purple);
}

.hero-carousel {
    position: relative;
    min-height: 580px;
    height: 75vh;
    width: 100%;
    max-width: 100%;
    margin: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
}

.slide {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    opacity: 0;
    transition: opacity 1s ease;
}

.slide.current {
    opacity: 1;
}

.slide-one {
    background: linear-gradient(120deg, rgba(65,35,85,.7), rgba(142,68,173,.35)),
    linear-gradient(45deg, #8e44ad, #d8b8e8);
}

.slide-two {
    background: linear-gradient(120deg, rgba(65,35,85,.65), rgba(142,68,173,.3)),
    linear-gradient(45deg, #b58acb, #f4d9b8);
}

.slide-three {
    background: linear-gradient(120deg, rgba(65,35,85,.65), rgba(142,68,173,.3)),
    linear-gradient(45deg, #8aafbd, #d8b8e8);
}

.carousel-overlay {
    position: absolute;
    inset: 0;
    background: rgba(45,52,70,.15);
}

.hero-content {
    position: relative;
    z-index: 3;
    color: white;
    text-align: center;
    padding: 40px;
    max-width: 850px;
    width: calc(100% - 40px);
    background: rgba(70,35,90,.35);
    border: 2px solid rgba(255,255,255,.4);
    border-radius: 30px;
    backdrop-filter: blur(8px);
}

.hero-content h1 {
    color: white;
    font-size: clamp(2.2rem, 5vw, 4rem);
    margin: 0 0 20px;
}

.hero-content p {
    font-size: 1.2rem;
    margin-bottom: 28px;
}

.carousel-dots {
    position: absolute;
    z-index: 4;
    bottom: 22px;
    display: flex;
    gap: 10px;
}

.carousel-dots button {
    width: 12px;
    height: 12px;
    border: 0;
    border-radius: 50%;
    background: rgba(255,255,255,.6);
    cursor: pointer;
}

.carousel-dots button.current-dot {
    background: white;
    transform: scale(1.3);
}

.section-padding {
    width: 100%;
    padding: 75px 8%;
}

.section-heading {
    text-align: center;
    max-width: 900px;
    margin: 0 auto 40px;
}

.section-heading h2 {
    font-size: clamp(2rem, 4vw, 2.8rem);
    margin-bottom: 12px;
}

.section-heading p {
    font-size: 1.05rem;
}

.intro-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 25px;
    margin-top: 35px;
}

.info-card {
    background: white;
    padding: 30px;
    border-radius: 24px;
    box-shadow: 0 8px 25px rgba(0,0,0,.06);
}

.info-card h3 {
    color: var(--primary-purple);
}

.subject-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    margin-top: 40px;
}

.subject-card {
    padding: 30px 20px;
    border-radius: 20px;
    color: white;
    text-align: center;
    box-shadow: 0 10px 20px rgba(0,0,0,.1);
    transition: .25s;
}

.subject-card:hover {
    transform: translateY(-5px);
}

.subject-card h3 {
    color: white;
}

.subject-icon {
    font-size: 2.8rem;
    margin-bottom: 12px;
}

.baby-boomers { background: var(--baby-boomers-blue); }
.millennial { background: var(--millennial-green); }
.gen-z { background: var(--gen-z-red); }

.gen-alpha {
    background: var(--gen-alpha-yellow);
    color: var(--text-dark);
}

.gen-alpha h3 {
    color: var(--text-dark);
}

.depot-container {
    width: 90%;
    max-width: 1100px;
    margin: 35px auto;
    background: white;
    border-radius: 30px;
    overflow: hidden;
    box-shadow: 0 20px 50px rgba(0,0,0,.12);
    border: 6px solid var(--medium-purple);
}

.depot-header {
    background: var(--primary-purple);
    color: white;
    padding: 35px;
    text-align: center;
}

.depot-header h1,
.depot-header h2 {
    color: white;
}

.depot-body {
    padding: 45px;
    text-align: center;
}

.progress-track {
    background: #eee;
    height: 12px;
    border-radius: 20px;
    margin: 0 auto 35px;
    overflow: hidden;
    width: 90%;
}

.progress-train {
    background: var(--yellow-accent);
    height: 100%;
    width: 0%;
    transition: width .4s;
}

.quiz-question {
    font-size: 1.5rem;
    color: var(--dark-purple);
    margin-bottom: 25px;
}

#quiz-options {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 18px;
    max-width: 850px;
    width: 100%;
    margin: 0 auto;
}

.quiz-option {
    padding: 22px;
    background: var(--light-purple);
    border: 3px solid transparent;
    border-radius: 18px;
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    transition: .2s;
    color: var(--text-dark);
}

.quiz-option:hover {
    border-color: var(--primary-purple);
    background: white;
    transform: translateY(-3px);
}

.result-card {
    background: var(--light-purple);
    border-radius: 22px;
    padding: 30px;
    margin-top: 25px;
}

.hidden {
    display: none !important;
}

.program-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 35px;
}

.plan {
    background: white;
    padding: 32px 25px;
    border-radius: 25px;
    text-align: center;
    border: 2px solid var(--medium-purple);
    box-shadow: 0 10px 25px rgba(0,0,0,.05);
    transition: .25s;
}

.plan:hover {
    transform: translateY(-6px);
}

.tier-icon-wrapper {
    background: var(--light-purple);
    width: 100px;
    height: 100px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 20px;
    font-size: 3rem;
    border: 4px solid var(--medium-purple);
}

.conductor-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 35px;
}

.conductor-card {
    background: white;
    padding: 28px;
    border-radius: 25px;
    text-align: center;
    border: 2px solid var(--light-purple);
    box-shadow: 0 8px 25px rgba(0,0,0,.06);
}

.conductor-card .team-icon {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    background: var(--light-purple);
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 18px;
    font-size: 2.7rem;
}

.conductor-card h3 {
    color: var(--primary-purple);
    margin-bottom: 5px;
}

.conductor-card .title {
    color: var(--medium-purple);
    font-weight: bold;
    text-transform: uppercase;
    font-size: .85rem;
}

footer {
    width: 100%;
    text-align: center;
    padding: 35px 20px;
    background: white;
    color: var(--primary-purple);
    font-weight: bold;
}

footer p {
    margin: 5px;
}

@media(max-width: 900px) {
    .subject-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .program-grid,
    .conductor-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width: 650px) {
    html {
        font-size: 16px;
    }

    nav {
        justify-content: center;
        padding: 12px 4%;
    }

    .nav-links {
        justify-content: center;
        gap: 12px;
    }

    .nav-links a {
        font-size: .85rem;
    }

    .hero-carousel {
        min-height: 470px;
        height: 65vh;
    }

    .hero-content {
        padding: 25px;
    }

    .section-padding {
        padding: 45px 5%;
    }

    .intro-grid,
    .subject-grid,
    .program-grid,
    .conductor-grid {
        grid-template-columns: 1fr;
    }

    .depot-container {
        width: 94%;
        border-width: 4px;
    }

    .depot-body {
        padding: 25px 15px;
    }

    #quiz-options {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<nav>
    <div class="logo-container" onclick="showPage('home')">
        <span class="logo-symbol">🌱</span>
        <span>Generations Together</span>
    </div>

    <div class="nav-links">
        <a onclick="showPage('home')">Home</a>
        <a onclick="showPage('about')">About</a>
        <a onclick="showPage('quiz')">Find Your Match</a>
        <a onclick="showPage('programs')">Programs</a>
        <a onclick="showPage('team')">Our Team</a>
    </div>
</nav>

<main>

<section id="home" class="page-section active">

    <div class="hero-carousel">
        <div class="slide slide-one current"></div>
        <div class="slide slide-two"></div>
        <div class="slide slide-three"></div>
        <div class="carousel-overlay"></div>

        <div class="hero-content">
            <h1>Generations Together</h1>
            <p><strong>Old Skills. New Perspectives. Stronger Communities.</strong></p>
            <p>
                Bringing generations together through shared experiences,
                meaningful connections, and the power of learning from one another.
            </p>
            <button class="btn btn-secondary" onclick="showPage('about')">
                Discover Our Mission
            </button>
            <button class="btn" onclick="showPage('quiz')">
                Find Your Match
            </button>
        </div>

        <div class="carousel-dots">
            <button class="current-dot" onclick="goToSlide(0)" aria-label="Slide 1"></button>
            <button onclick="goToSlide(1)" aria-label="Slide 2"></button>
            <button onclick="goToSlide(2)" aria-label="Slide 3"></button>
        </div>
    </div>

    <div class="section-padding">
        <div class="section-heading">
            <h2>Learning Has No Age Limit</h2>
            <p>
                Everyone has something valuable to teach and something new to learn.
                We believe the best communities are built when generations connect.
            </p>
        </div>

        <div class="intro-grid">
            <div class="info-card">
                <h3>💡 Share What You Know</h3>
                <p>
                    From traditional skills to everyday experiences,
                    everyone has knowledge worth sharing.
                </p>
            </div>

            <div class="info-card">
                <h3>🌎 Discover Something New</h3>
                <p>
                    Build relationships, explore different perspectives,
                    and learn skills from people of all ages.
                </p>
            </div>
        </div>

        <div style="text-align:center; margin-top:40px;">
            <button class="btn" onclick="showPage('quiz')">Start Your Journey</button>
        </div>
    </div>
</section>

<section id="about" class="page-section">
    <div class="section-padding">

        <div class="section-heading">
            <h2>Our Mission</h2>
            <p>
                Creating a community where generations learn from each other
                and grow together.
            </p>
        </div>

        <div class="info-card">
            <h3>Why Generations Together?</h3>
            <p>
                Generations Together is a community-based initiative focused on
                bringing younger and older generations together through reciprocal
                learning, shared experiences, and meaningful relationships.
            </p>
            <p>
                Older generations have valuable traditional knowledge, practical
                experience, and life skills. Younger generations bring new
                perspectives, technology skills, and fresh ideas.
            </p>
            <p>
                By creating opportunities for both groups to teach and learn,
                we can build stronger communities and encourage lifelong learning.
            </p>
        </div>

        <div class="intro-grid">
            <div class="info-card">
                <h3>Our Vision</h3>
                <p>
                    A community where age is never a barrier to learning,
                    contributing, or belonging.
                </p>
            </div>
            <div class="info-card">
                <h3>Our Values</h3>
                <p>
                    Connection, respect, lifelong learning, inclusion,
                    and community involvement.
                </p>
            </div>
        </div>

        <div class="section-heading" style="margin-top:65px;">
            <h2>Every Generation Has Something to Offer</h2>
            <p>
                Different experiences create opportunities for everyone
                to learn from one another.
            </p>
        </div>

        <div class="subject-grid">
            <div class="subject-card baby-boomers">
                <div class="subject-icon">🌻</div>
                <h3>Baby Boomers</h3>
                <p>Life experiences, traditional skills, and practical knowledge.</p>
            </div>
            <div class="subject-card millennial">
                <div class="subject-icon">🌿</div>
                <h3>Millennials</h3>
                <p>Creative thinking, communication, and everyday technology.</p>
            </div>
            <div class="subject-card gen-z">
                <div class="subject-icon">✨</div>
                <h3>Generation Z</h3>
                <p>Digital knowledge, new perspectives, and creative ideas.</p>
            </div>
            <div class="subject-card gen-alpha">
                <div class="subject-icon">🌈</div>
                <h3>Generation Alpha</h3>
                <p>Curiosity, creativity, and a fresh approach to learning.</p>
            </div>
        </div>
    </div>
</section>

<section id="quiz" class="page-section">
    <div class="section-padding">

        <div class="section-heading">
            <h2>Find Your Community Match</h2>
            <p>
                Everyone has something to offer. Tell us what you know
                and what you would like to learn so we can help connect you
                with someone who complements your interests.
            </p>
        </div>

        <div class="depot-container">
            <div class="depot-header">
                <h2>Your Skills Exchange</h2>
                <p>Let's find the perfect learning connection!</p>
            </div>

            <div class="depot-body">
                <div class="progress-track">
                    <div class="progress-train" id="progress"></div>
                </div>

                <div id="quiz-content">
                    <h2 id="question-title" class="quiz-question">
                        What is something you can teach someone else?
                    </h2>

                    <p id="question-description">
                        Choose the skill or experience you would enjoy sharing.
                    </p>

                    <div id="quiz-options"></div>
                    <p id="question-counter">Question 1 of 2</p>
                </div>

                <div id="quiz-result" class="hidden">
                    <h2>Your Skills Exchange!</h2>

                    <div class="result-card">
                        <h3>Something You Can Share</h3>
                        <p id="share-result"></p>

                        <h3>Something You Want to Learn</h3>
                        <p id="learn-result"></p>

                        <h3>Your Community Connection</h3>
                        <p id="match-result"></p>
                    </div>

                    <p>
                        Your answers can help connect you with someone
                        who has complementary interests and experiences.
                    </p>

                    <button class="btn" onclick="restartQuiz()">
                        Take the Quiz Again
                    </button>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="programs" class="page-section">
    <div class="section-padding">

        <div class="section-heading">
            <h2>Our Programs</h2>
            <p>
                Opportunities to connect, exchange knowledge,
                and create meaningful relationships.
            </p>
        </div>

        <div class="program-grid">
            <div class="plan">
                <div class="tier-icon-wrapper">📱</div>
                <h3>Technology Together</h3>
                <p>
                    Younger participants can help older adults explore
                    technology, digital tools, and online resources.
                </p>
            </div>

            <div class="plan">
                <div class="tier-icon-wrapper">🧵</div>
                <h3>Traditional Skills Exchange</h3>
                <p>
                    Learn practical skills such as sewing, baking,
                    gardening, crafting, and other hands-on activities.
                </p>
            </div>

            <div class="plan">
                <div class="tier-icon-wrapper">🤝</div>
                <h3>Community Connections</h3>
                <p>
                    Participate in social activities, shared projects,
                    and experiences that bring generations together.
                </p>
            </div>
        </div>

        <div class="info-card" style="margin-top:35px; text-align:center;">
            <h3>Learning Goes Both Ways</h3>
            <p>
                Our programs are designed around shared knowledge.
                Every participant can be both a teacher and a learner.
            </p>
            <button class="btn" onclick="showPage('quiz')">
                Find Your Learning Match
            </button>
        </div>
    </div>
</section>

<section id="team" class="page-section">
    <div class="section-padding">

        <div class="section-heading">
            <h2>Meet Our Team</h2>
            <p>
                The people behind Generations Together and our mission
                to create stronger, more connected communities.
            </p>
        </div>

        <div class="conductor-grid">
            <div class="conductor-card">
                <div class="team-icon">🌷</div>
                <h3>Samantha Cocchi & Madison DeMaio</h3>
                <p class="title">Co-Founders</p>
                <p>
                    Building the vision and bringing the Generations Together
                    community to life.
                </p>
            </div>

            <div class="conductor-card">
                <div class="team-icon">🌱</div>
                <h3>Eugene Kwak & Katelynn Deluca</h3>
                <p class="title">Community Outreach</p>
                <p>
                    Helping create opportunities for people of different
                    generations to connect.
                </p>
            </div>

            <div class="conductor-card">
                <div class="team-icon">💡</div>
                <h3>Christopher Adamczyk</h3>
                <p class="title">Program Development</p>
                <p>
                    Supporting shared learning experiences and meaningful
                    skill exchanges.
                </p>
            </div>
        </div>
    </div>
</section>

</main>

<footer>
    <p>🌱 Generations Together</p>
    <p>Old Skills. New Perspectives. Stronger Communities.</p>
    <p>Learning has no age limit.</p>
</footer>

<script>
/* PAGE NAVIGATION */

function showPage(pageId) {
    document.querySelectorAll('.page-section').forEach(section => {
        section.classList.remove('active');
    });

    const selectedPage = document.getElementById(pageId);

    if (selectedPage) {
        selectedPage.classList.add('active');
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }
}

/* HERO CAROUSEL */

let currentSlide = 0;

const slides = document.querySelectorAll('.slide');
const dots = document.querySelectorAll('.carousel-dots button');

function goToSlide(index) {
    slides[currentSlide].classList.remove('current');
    dots[currentSlide].classList.remove('current-dot');

    currentSlide = index;

    slides[currentSlide].classList.add('current');
    dots[currentSlide].classList.add('current-dot');
}

setInterval(() => {
    goToSlide((currentSlide + 1) % slides.length);
}, 5000);

/* SKILLS MATCHING QUIZ */

const questions = [
    {
        title: "What is something you can teach someone else?",
        description: "Choose a skill or experience you would enjoy sharing.",
        options: [
            "Technology and digital skills",
            "Cooking, baking, or recipes",
            "Arts, crafts, or creative activities",
            "Gardening and practical skills",
            "Life experiences and advice",
            "Communication and organization"
        ]
    },
    {
        title: "What is something you would like to learn?",
        description: "Choose something you would enjoy learning from another person.",
        options: [
            "Technology and digital skills",
            "Cooking, baking, or recipes",
            "Arts, crafts, or creative activities",
            "Gardening and practical skills",
            "Life experiences and advice",
            "Communication and organization"
        ]
    }
];

let currentQuestion = 0;
let answers = [];

function loadQuestion() {
    const question = questions[currentQuestion];

    document.getElementById('question-title').textContent = question.title;
    document.getElementById('question-description').textContent = question.description;

    document.getElementById('question-counter').textContent =
        `Question ${currentQuestion + 1} of ${questions.length}`;

    document.getElementById('progress').style.width =
        `${(currentQuestion / questions.length) * 100}%`;

    const optionsContainer = document.getElementById('quiz-options');
    optionsContainer.innerHTML = '';

    question.options.forEach(option => {
        const button = document.createElement('button');
        button.className = 'quiz-option';
        button.textContent = option;

        button.addEventListener('click', () => {
            selectAnswer(option);
        });

        optionsContainer.appendChild(button);
    });
}

function selectAnswer(answer) {
    answers[currentQuestion] = answer;

    if (currentQuestion < questions.length - 1) {
        currentQuestion++;
        loadQuestion();
    } else {
        showResults();
    }
}

function showResults() {
    document.getElementById('quiz-content').classList.add('hidden');
    document.getElementById('quiz-result').classList.remove('hidden');

    document.getElementById('progress').style.width = '100%';

    document.getElementById('share-result').textContent = answers[0];
    document.getElementById('learn-result').textContent = answers[1];

    const share = answers[0];
    const learn = answers[1];

    let message;

    if (share === learn) {
        message = "You have a passion for this skill! Look for someone who wants to learn it while sharing a different skill with you.";
    } else {
        message = `You could connect with someone who knows more about ${learn} and is interested in learning about ${share}. You each have something valuable to exchange!`;
    }

    document.getElementById('match-result').textContent = message;
}

function restartQuiz() {
    currentQuestion = 0;
    answers = [];

    document.getElementById('quiz-content').classList.remove('hidden');
    document.getElementById('quiz-result').classList.add('hidden');

    loadQuestion();
}

loadQuestion();
</script>

</body>
</html>
