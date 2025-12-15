[prezent.html](https://github.com/user-attachments/files/24163551/prezent.html)
<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portfolio AI</title>
<style>
    /* --- ОСНОВНІ КОЛЬОРИ --- */
    :root {
        --bg-dark: #020205;
        --text-beige: #E8E0D5;
        --glass-bg: rgba(255, 255, 255, 0.05);
        --glass-border: rgba(255, 255, 255, 0.1);
        --card-hover: rgba(255, 255, 255, 0.15);
        --bug-color: #ff4757;
        --contact-color: #2ed573;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        background-color: var(--bg-dark);
        color: var(--text-beige);
        overflow-x: hidden;
        min-height: 100vh;
        display: flex; flex-direction: column;
    }

    /* --- КОСМІЧНИЙ ФОН --- */
    .space-background {
        position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: -2;
        background: radial-gradient(ellipse at bottom, #1B2735 0%, #090A0F 100%);
        overflow: hidden;
    }
    .stars-static {
        width: 1px; height: 1px; background: transparent;
        box-shadow: 10vw 10vh #FFF, 20vw 80vh #FFF, 40vw 30vh #FFF, 60vw 90vh #FFF, 80vw 20vh #FFF, 90vw 60vh #FFF;
        opacity: 0.3;
    }
    .twinkling {
        position: absolute; top: 0; left: 0; width: 100%; height: 100%;
        background: transparent;
        background-image: radial-gradient(2px 2px at 20px 30px, #eee, rgba(0,0,0,0)), radial-gradient(2px 2px at 40px 70px, #fff, rgba(0,0,0,0));
        background-repeat: repeat; background-size: 200px 200px;
        animation: twinkle 4s infinite ease-in-out alternate;
    }
    @keyframes twinkle { 0% { opacity: 0.2; transform: scale(0.8); } 100% { opacity: 1; transform: scale(1.1); } }
    
    .constellations { position: absolute; top: 0; left: 0; width: 100%; height: 100%; opacity: 0.4; pointer-events: none; }
    .constellation-line { stroke: white; stroke-width: 0.5; stroke-dasharray: 5; opacity: 0.6; animation: drawLine 10s infinite alternate; }

    /* --- СКЛО --- */
    .glass {
        background: var(--glass-bg); backdrop-filter: blur(25px); -webkit-backdrop-filter: blur(25px);
        border: 1px solid var(--glass-border); box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.5);
    }

    /* --- ХЕДЕР --- */
    header {
        width: 100%; padding: 20px 5%; display: flex; justify-content: space-between; align-items: center; z-index: 100;
        border-bottom: 1px solid var(--glass-border);
    }
    .logo { font-weight: 700; font-size: 1.2rem; letter-spacing: 1px; text-transform: uppercase; cursor: pointer;}
    .back-btn {
        display: none; cursor: pointer; padding: 8px 20px; border-radius: 20px;
        background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2);
        color: var(--text-beige); font-size: 0.9rem; transition: 0.3s;
    }
    .back-btn:hover { background: rgba(255,255,255,0.3); }

    /* --- КОНТЕНТ --- */
    main { flex: 1; display: flex; justify-content: center; align-items: flex-start; padding: 50px 20px; }

    .content-panel {
        padding: 40px; border-radius: 30px; text-align: center; max-width: 1000px; width: 100%;
        min-height: 60vh; position: relative; z-index: 2;
    }

    h1 { font-size: 3rem; margin-bottom: 10px; font-weight: 800; }
    .subtitle { font-size: 1.1rem; opacity: 0.8; margin-bottom: 40px; }

    /* --- СІТКА КАТЕГОРІЙ --- */
    .apps-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 30px; width: 100%; }
    .app-card {
        border-radius: 24px; padding: 30px 20px; transition: 0.3s;
        text-align: center; cursor: pointer; background: rgba(255, 255, 255, 0.08); border: 1px solid transparent;
    }
    .app-card:hover { transform: translateY(-5px); background: var(--card-hover); border-color: rgba(255,255,255,0.3); }
    .icon {
        width: 60px; height: 60px; margin: 0 auto 20px; border-radius: 14px;
        display: flex; align-items: center; justify-content: center;
        font-weight: bold; font-size: 1.5rem; color: #fff; box-shadow: 0 10px 20px rgba(0,0,0,0.3);
    }
    .word .icon { background: linear-gradient(135deg, #2b5876, #4e4376); }
    .excel .icon { background: linear-gradient(135deg, #11998e, #38ef7d); }
    .access .icon { background: linear-gradient(135deg, #cb2d3e, #ef473a); }
    .ppt .icon { background: linear-gradient(135deg, #f12711, #f5af19); }
    .app-card h3 { font-size: 1.2rem; margin-bottom: 5px; color: var(--text-beige); }

    /* --- СПИСОК РОБІТ --- */
    #works-list { display: none; width: 100%; text-align: left; }
    .work-item {
        background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.05);
        border-radius: 15px; margin-bottom: 15px; overflow: hidden; transition: 0.3s;
    }
    .work-item.active {
        background: rgba(255,255,255,0.08); border-color: rgba(255,255,255,0.2);
        box-shadow: 0 10px 30px rgba(0,0,0,0.3);
    }
    .work-header { display: flex; align-items: center; justify-content: space-between; padding: 20px; cursor: pointer; }
    .work-info h4 { font-size: 1.1rem; margin-bottom: 5px; color: var(--text-beige); }
    .work-info span { font-size: 0.85rem; opacity: 0.6; }
    .arrow { font-size: 1.2rem; opacity: 0.5; transition: 0.3s; }
    .work-item.active .arrow { transform: rotate(90deg); opacity: 1; color: #fff; }
    .work-preview {
        max-height: 0; opacity: 0; transition: max-height 0.5s ease-out, opacity 0.5s ease;
        border-top: 1px solid rgba(255,255,255,0.05); background: rgba(0,0,0,0.2); text-align: center;
    }
    .work-item.active .work-preview { max-height: 1000px; opacity: 1; padding: 20px; }
    .work-preview img { max-width: 100%; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.5); border: 1px solid rgba(255,255,255,0.1); }
    
    /* --- НОВИЙ ФУТЕР (ПАНЕЛЬ РОЗРОБНИКА) --- */
    footer {
        text-align: center; padding: 40px 20px; margin-top: auto;
        animation: fadeInUp 1s ease-out;
    }
    .dev-bar {
        display: inline-flex; flex-wrap: wrap; gap: 20px; justify-content: center;
        background: rgba(0,0,0,0.4); padding: 10px 30px; border-radius: 50px;
        border: 1px solid rgba(255,255,255,0.08);
        backdrop-filter: blur(10px);
    }
    .dev-btn {
        display: flex; align-items: center; gap: 10px;
        color: var(--text-beige); text-decoration: none; font-size: 0.9rem;
        padding: 8px 15px; border-radius: 20px; transition: 0.3s;
        opacity: 0.7;
    }
    .dev-btn:hover { opacity: 1; background: rgba(255,255,255,0.05); transform: translateY(-2px); }
    
    .bug-btn:hover { color: var(--bug-color); text-shadow: 0 0 10px var(--bug-color); }
    .contact-btn:hover { color: var(--contact-color); text-shadow: 0 0 10px var(--contact-color); }

    .fade-in { animation: fadeIn 0.5s ease-in-out; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    @keyframes fadeInUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

    @media (max-width: 600px) { h1 { font-size: 2rem; } .content-panel { padding: 20px; } }
</style>
</head>
<body>

    <div class="space-background">
        <div class="stars-static"></div>
        <div class="twinkling"></div>
        <svg class="constellations" width="100%" height="100%" viewBox="0 0 800 600" preserveAspectRatio="xMidYMid slice">
            <path class="constellation-line" d="M 100 100 L 150 120 L 180 160 L 220 150 L 260 200 L 320 210 L 300 150" fill="none" />
            <circle cx="100" cy="100" r="2" fill="white" /> <circle cx="150" cy="120" r="2" fill="white" />
            <circle cx="180" cy="160" r="2" fill="white" /> <circle cx="220" cy="150" r="2" fill="white" />
            <circle cx="260" cy="200" r="2" fill="white" /> <circle cx="320" cy="210" r="2" fill="white" />
            <circle cx="300" cy="150" r="2" fill="white" />
            <path class="constellation-line" d="M 600 100 L 630 150 L 660 120 L 700 160 L 730 110" fill="none" />
            <circle cx="600" cy="100" r="2" fill="white" /> <circle cx="630" cy="150" r="2" fill="white" />
            <circle cx="660" cy="120" r="2" fill="white" /> <circle cx="700" cy="160" r="2" fill="white" />
            <circle cx="730" cy="110" r="2" fill="white" />
        </svg>
    </div>

    <header class="glass">
        <div class="logo" onclick="goHome()">завдань з прикладної інформатики</div>
        <button class="back-btn" onclick="goHome()">← Назад</button>
    </header>

    <main>
        <div class="content-panel glass">
            
            <div id="main-menu" class="fade-in">
                <h1>Мої роботи</h1>
                <p class="subtitle">Оберіть категорію для перегляду завдань</p>

                <div class="apps-grid">
                    <div class="app-card word" onclick="openCategory('word')"> <div class="icon">W</div> <h3>MS Word</h3> </div>
                    <div class="app-card excel" onclick="openCategory('excel')"> <div class="icon">X</div> <h3>MS Excel</h3> </div>
                    <div class="app-card access" onclick="openCategory('access')"> <div class="icon">A</div> <h3>MS Access</h3> </div>
                    <div class="app-card ppt" onclick="openCategory('ppt')"> <div class="icon">P</div> <h3>PowerPoint</h3> </div>
                </div>
            </div>

            <div id="works-list">
                <h1 id="category-title">Категорія</h1>
                <p class="subtitle">Натисніть на роботу, щоб розгорнути перегляд:</p>
                <div id="works-container"></div>
            </div>

        </div>
    </main>

    <footer>
        <div class="dev-bar">
            <a href="#" class="dev-btn bug-btn" onclick="reportBug()">
                <span>⚠️</span> Повідомити про помилку
            </a>
            <a href="#" class="dev-btn contact-btn" onclick="contactDev()">
                <span>💬</span> Зв'язок з розробником
            </a>
        </div>
    </footer>

<script>
    // --- НАЛАШТУВАННЯ КОНТАКТІВ (ЗМІНИ ТУТ) ---
    const config = {
        telegram: "https://t.me/ТВІЙ_НІКНЕЙМ",  // Встав сюди свій Телеграм
        email: "mailto:tvoya@poshta.com"        // Встав сюди свою пошту
    };

    // --- БАЗА ДАНИХ РОБІТ ---
    const database = {
        word: [
            { title: "Лабораторна робота №1: Мережеві технології та Web-дизайн", desc: "Форматування тексту", image: "Знімок екрана 2025-12-14 135747.png" },
            { title: "Лабораторна робота №2: Текстовий редактор MS Word", desc: "Форматування тексту", image: "Знімок екрана 2025-12-14 135800.png" }
           
        ],
        excel: [
            { title: "Лабораторна робота №3.1: Основи MS Excel", desc: "Формули SUM та IF", image: "Знімок екрана 2025-12-14 135812.png" },
            { title: "Лабораторна робота №3.3: Матриці та рівняння в Excel", desc: "Побудова діаграми", image: "Знімок екрана 2025-12-14 135827.png" },
            { title: "Лабораторна робота №3.6: Фінансовий аналіз", desc: "Використання таблиць", image: "Знімок екрана 2025-12-14 135843.png" },
            { title: "Лабораторна робота №3.7: Прогнозування та статистика", desc: "Створення прогнозу", image: "Знімок екрана 2025-12-14 135900.png" },
            { title: "Лабораторна робота №3.8: Оптимізація (Пошук рішення)", desc: "Використання макросів", image: "Знімок екрана 2025-12-14 135910.png" }
        ],
        access: [
            { title: "Лабораторна робота №4.1: Створення бази даних", desc: "Створення зв'язків", image: "Знімок екрана 2025-12-14 135922.png" },
            { title: "Лабораторна робота №4.2: Фільтрація та прості запити", desc: "Інтерфейс користувача", image: "Знімок екрана 2025-12-14 135952.png" },
            { title: "Лабораторна робота №4.3: Складні запити та SQL", desc: "Аналіз даних", image: "Знімок екрана 2025-12-14 135952.png" }
        ],
        ppt: [
            { title: "Презентація", desc: "1 знімок з моєї презентації", image: "Знімок екрана 2025-12-14 142726.png" }
        ]
    };

    // --- ЛОГІКА САЙТУ ---
    const mainMenu = document.getElementById('main-menu');
    const worksList = document.getElementById('works-list');
    const worksContainer = document.getElementById('works-container');
    const categoryTitle = document.getElementById('category-title');
    const backBtn = document.querySelector('.back-btn');

    function openCategory(type) {
        mainMenu.style.display = 'none'; worksList.style.display = 'block';
        worksList.classList.add('fade-in'); backBtn.style.display = 'block';
        const titles = { word: "MS Word", excel: "MS Excel", access: "MS Access", ppt: "PowerPoint" };
        categoryTitle.textContent = titles[type];
        worksContainer.innerHTML = '';
        database[type].forEach(work => {
            const item = document.createElement('div');
            item.className = 'work-item';
            item.innerHTML = `
                <div class="work-header" onclick="toggleItem(this)">
                    <div class="work-info"><h4>${work.title}</h4><span>${work.desc}</span></div>
                    <div class="arrow">▶</div>
                </div>
                <div class="work-preview"><img src="${work.image}" alt="${work.title}" loading="lazy"></div>
            `;
            worksContainer.appendChild(item);
        });
    }

    function toggleItem(headerElement) { headerElement.parentElement.classList.toggle('active'); }

    function goHome() {
        worksList.style.display = 'none'; mainMenu.style.display = 'block';
        backBtn.style.display = 'none'; mainMenu.classList.add('fade-in');
    }

    // --- ФУНКЦІЇ КНОПОК ВНИЗУ ---
    function reportBug() {
        alert("Щоб повідомити про помилку, напишіть мені на пошту або в Телеграм.");
        window.open(config.email,'_blank');
    }
    function contactDev() {
        window.open(config.telegram, '_blank');
    }
</script>

</body>
</html>
