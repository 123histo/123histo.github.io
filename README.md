<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>История и философия мировых религий</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>

/* =====================
   Цветовая система
===================== */
:root {
    --dark-blue: #1c2a3a;
    --brown: #5a4634;
    --gold: #c6a85b;
    --light-bg: #f4f6f8;
    --text-dark: #2b2b2b;
    --border-light: rgba(0,0,0,0.08);
}

/* =====================
   Базовая структура
===================== */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Inter', sans-serif;
    background: var(--light-bg);
    color: var(--text-dark);
    line-height: 1.6;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 40px 20px;
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 24px;
}

/* =====================
   Навигация
===================== */
nav {
    background: var(--dark-blue);
    color: white;
    padding: 20px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

nav h1 {
    font-size: 20px;
    font-weight: 600;
}

nav ul {
    display: flex;
    list-style: none;
    gap: 24px;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: 400;
    opacity: 0.8;
    transition: 0.3s;
}

nav a:hover {
    opacity: 1;
    color: var(--gold);
}

/* =====================
   Hero блок
===================== */
.hero {
    grid-column: span 12;
    padding: 100px 20px;
    text-align: center;
    background: linear-gradient(to bottom, var(--dark-blue), #22384f);
    color: white;
}

.hero h1 {
    font-size: 42px;
    margin-bottom: 20px;
}

.hero p {
    max-width: 700px;
    margin: 0 auto;
    opacity: 0.85;
}

/* =====================
   Секции
===================== */
.section {
    grid-column: span 12;
}

.section h2 {
    font-size: 28px;
    margin-bottom: 20px;
    color: var(--dark-blue);
    border-left: 4px solid var(--gold);
    padding-left: 12px;
}

/* =====================
   Карточки
===================== */
.card-grid {
    grid-column: span 12;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}

.card {
    background: white;
    padding: 24px;
    border: 1px solid var(--border-light);
    border-radius: 6px;
    transition: 0.3s;
}

.card:hover {
    border-color: var(--gold);
}

.card h3 {
    margin-bottom: 12px;
    color: var(--brown);
}

/* =====================
   Таймлайн
===================== */
.timeline {
    position: relative;
    margin-top: 40px;
    padding-left: 40px;
}

.timeline::before {
    content: "";
    position: absolute;
    left: 18px;
    top: 0;
    width: 2px;
    height: 100%;
    background: var(--gold);
}

.timeline-item {
    margin-bottom: 40px;
    position: relative;
}

.timeline-item::before {
    content: "";
    position: absolute;
    left: -26px;
    top: 6px;
    width: 14px;
    height: 14px;
    background: var(--dark-blue);
    border: 2px solid var(--gold);
    border-radius: 50%;
}

/* =====================
   Фильтр и поиск
===================== */
.filter-bar {
    margin-bottom: 20px;
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
}

input, select {
    padding: 8px 12px;
    border: 1px solid var(--border-light);
    border-radius: 4px;
}

/* =====================
   Footer
===================== */
footer {
    background: var(--dark-blue);
    color: white;
    padding: 40px;
    text-align: center;
    margin-top: 60px;
}

/* =====================
   Адаптивность
===================== */
@media(max-width: 900px){
    .card-grid {
        grid-template-columns: repeat(1, 1fr);
    }
}

</style>
</head>

<body>

<nav>
    <h1></h1>
    <ul>
        <li><a href="#">Главная</a></li>
        <li><a href="#">История</a></li>
        <li><a href="#">Философия</a></li>
        <li><a href="#">Символы</a></li>
        <li><a href="#">Современность</a></li>
        <li><a href="#">Архив</a></li>
    </ul>
</nav>

<section class="hero">
    <h1>Религия как система идей, культуры и исторического процесса</h1>
    <p></p>
</section>

<div class="container">

    <section class="section">
        <h2></h2>
        <p></p>
    </section>

    <section class="section">
        <h2></h2>
        <div class="card-grid">
            <div class="card">
                <h3>История идей</h3>
                <p>Развитие религиозных представлений во времени.</p>
            </div>
            <div class="card">
                <h3>Культура</h3>
                <p>Влияние религии на искусство, общество и традиции.</p>
            </div>
            <div class="card">
                <h3>Человек</h3>
                <p>Личностное измерение веры и философии.</p>
            </div>
        </div>
    </section>

    <section class="section">
        <h2>Интерактивная временная шкала</h2>

        <div class="filter-bar">
            <input type="text" id="searchInput" placeholder="Поиск по эпохам...">
            <select id="formatFilter">
                <option value="all">Все форматы</option>
                <option value="статья">Статьи</option>
                <option value="лекция">Лекции</option>
                <option value="архив">Архив</option>
            </select>
        </div>

        <div class="timeline" id="timeline">

            <div class="timeline-item" data-format="статья">
                <h3>Древний мир</h3>
                <p>Возникновение религиозных систем и мифологий.</p>
            </div>

            <div class="timeline-item" data-format="лекция">
                <h3>Средневековье</h3>
                <p>Формирование теологических традиций.</p>
            </div>

            <div class="timeline-item" data-format="архив">
                <h3>Новое время</h3>
                <p>Реформация, философия Просвещения и модернизация.</p>
            </div>

        </div>
    </section>

</div>

<footer>
    © 2026 Цифровая библиотека идей
</footer>

<script>
const searchInput = document.getElementById("searchInput");
const formatFilter = document.getElementById("formatFilter");
const items = document.querySelectorAll(".timeline-item");

function filterTimeline() {
    const searchValue = searchInput.value.toLowerCase();
    const formatValue = formatFilter.value;

    items.forEach(item => {
        const text = item.innerText.toLowerCase();
        const format = item.dataset.format;

        const matchesSearch = text.includes(searchValue);
        const matchesFormat = formatValue === "all" || format === formatValue;

        if (matchesSearch && matchesFormat) {
            item.style.display = "block";
        } else {
            item.style.display = "none";
        }
    });
}

searchInput.addEventListener("input", filterTimeline);
formatFilter.addEventListener("change", filterTimeline);
</script>

</body>
</html>
