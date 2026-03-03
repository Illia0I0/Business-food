<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>THE DATA LAB | Market Research 2026</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    
    <style>
        :root {
            --bg: #000000;
            --text-main: #FFFFFF;
            --text-dim: #A0A0A0;
            --accent-white: #F0F0F0;
            --border-grey: #333333;
            --glass: rgba(255, 255, 255, 0.05);
        }

        body {
            margin: 0;
            padding: 0;
            background-color: var(--bg);
            color: var(--text-main);
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            line-height: 1.6;
        }

        /* Subtle futuristic background glow */
        body::before {
            content: "";
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle at 50% 0%, #1a1a1a 0%, transparent 70%);
            z-index: -1;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 100px 24px;
        }

        header {
            text-align: center;
            margin-bottom: 150px;
        }

        h1 {
            font-size: clamp(3rem, 10vw, 5rem);
            font-weight: 900;
            letter-spacing: -3px;
            margin: 0;
            text-transform: uppercase;
        }

        .tagline {
            color: var(--text-dim);
            text-transform: uppercase;
            letter-spacing: 0.5em;
            font-size: 0.9rem;
            margin-top: 10px;
        }

        .section {
            display: flex;
            align-items: center;
            gap: 80px;
            padding: 60px;
            margin-bottom: 100px;
            background: var(--glass);
            border: 1px solid var(--border-grey);
            backdrop-filter: blur(20px);
            border-radius: 4px;
        }

        .section.reverse { flex-direction: row-reverse; }

        .chart-box {
            flex: 1.3;
            min-width: 0;
            position: relative;
        }

        .info-box {
            flex: 1;
        }

        .meta {
            font-family: 'Courier New', monospace;
            color: var(--text-dim);
            font-size: 0.8rem;
            margin-bottom: 15px;
            display: block;
        }

        h2 {
            font-size: 2.5rem;
            margin: 0 0 20px 0;
            font-weight: 700;
            color: var(--accent-white);
        }

        p {
            color: var(--text-dim);
            font-size: 1.1rem;
            margin-bottom: 25px;
        }

        .stat-highlight {
            border-left: 2px solid var(--text-main);
            padding-left: 20px;
            color: var(--text-main);
            font-weight: 600;
        }

        @media (max-width: 900px) {
            .section, .section.reverse { flex-direction: column; text-align: center; padding: 40px 20px; }
            .stat-highlight { border-left: none; border-top: 2px solid var(--text-main); padding: 20px 0 0 0; }
        }
    </style>
</head>
<body>

<div class="container">
    <header data-aos="fade-down">
        <h1>THE DATA LAB</h1>
        <div class="tagline">School Consumer Insights // 2026</div>
    </header>

    <section class="section" data-aos="fade-up">
        <div class="info-box">
            <span class="meta">[ SYSTEM_OVERVIEW ]</span>
            <h2>CATEGORY RANKING</h2>
            <p>This master chart compares the average "Likelihood to Purchase" across all four product sectors. It identifies which major category holds the highest market potential.</p>
            <div class="stat-highlight">
                Total Respondents: 108<br>
                Primary Leader: Bakery Items (4.30/5)
            </div>
        </div>
        <div class="chart-box">
            <canvas id="masterChart"></canvas>
        </div>
    </section>

    <section class="section reverse" data-aos="fade-up">
        <div class="info-box">
            <span class="meta">[ DATA_SET_01 ]</span>
            <h2>BAKERY INSIGHTS</h2>
            <p>Analysis of preferred baked goods. The data reveals a high demand for premium pastries over basic cookies, suggesting a "gourmet" preference in the school community.</p>
            <div class="stat-highlight">
                Votes Logged: 27<br>
                Top Item: Pastries & Croissants (7 Votes)
            </div>
        </div>
        <div class="chart-box">
            <canvas id="bakeryChart"></canvas>
        </div>
    </section>

    <section class="section" data-aos="fade-up">
        <div class="info-box">
            <span class="meta">[ DATA_SET_02 ]</span>
            <h2>CHOCOLATE METRICS</h2>
            <p>A breakdown of brand loyalty and preference. This chart helps determine the specific inventory needed for a high-turnover chocolate selection.</p>
            <div class="stat-highlight">
                Votes Logged: 27<br>
                Brand Leader: KitKat (14.8% Market Share)
            </div>
        </div>
        <div class="chart-box">
            <canvas id="chocolateChart"></canvas>
        </div>
    </section>

    <section class="section reverse" data-aos="fade-up">
        <div class="info-box">
            <span class="meta">[ DATA_SET_03 ]</span>
            <h2>CHIPS & SAVORY</h2>
            <p>Evaluating the savory snack market. While scores are slightly lower than bakery items, there is a clear concentration around specific globally recognized brands.</p>
            <div class="stat-highlight">
                Votes Logged: 27<br>
                Tier 1 Brands: Pringles & Lays (Tied)
            </div>
        </div>
        <div class="chart-box">
            <canvas id="chipsChart"></canvas>
        </div>
    </section>

    <section class="section" data-aos="fade-up">
        <div class="info-box">
            <span class="meta">[ DATA_SET_04 ]</span>
            <h2>SWEET ANALYTICS</h2>
            <p>Mapping out the candy preference landscape. The results show a massive bias toward gummy and sour textures compared to traditional hard candies.</p>
            <div class="stat-highlight">
                Votes Logged: 27<br>
                Major Category: Gummies/Sour Candy (13 Combined)
            </div>
        </div>
        <div class="chart-box">
            <canvas id="sweetsChart"></canvas>
        </div>
    </section>
</div>

<script>
    // Animation Init
    AOS.init({ duration: 1000, once: true });

    // Chart Global Defaults for high contrast on black
    Chart.defaults.color = '#FFFFFF';
    Chart.defaults.borderColor = '#333333';
    Chart.defaults.font.family = 'monospace';

    const colors = ['#FFFFFF', '#E0E0E0', '#B0B0B0', '#808080', '#505050'];

    // Master Chart
    new Chart(document.getElementById('masterChart'), {
        type: 'bar',
        data: {
            labels: ['Bakery', 'Chocolate', 'Chips', 'Sweets'],
            datasets: [{
                data: [4.30, 4.26, 3.78, 3.78],
                backgroundColor: colors,
                borderColor: '#FFFFFF',
                borderWidth: 1
            }]
        },
        options: { scales: { y: { beginAtZero: true, max: 5 } } }
    });

    // Bakery Chart
    new Chart(document.getElementById('bakeryChart'), {
        type: 'doughnut',
        data: {
            labels: ['Pastries', 'Savory', 'Cakes', 'Cookies', 'Pizza'],
            datasets: [{
                data: [7, 6, 5, 3, 2],
                backgroundColor: colors,
                borderWidth: 0
            }]
        }
    });

    // Chocolate Chart
    new Chart(document.getElementById('chocolateChart'), {
        type: 'pie',
        data: {
            labels: ['KitKat', 'Snickers', 'Hershey', 'Milka', 'Others'],
            datasets: [{
                data: [4, 3, 3, 2, 15],
                backgroundColor: colors,
                borderWidth: 2,
                borderColor: '#000000'
            }]
        }
    });

    // Chips Chart
    new Chart(document.getElementById('chipsChart'), {
        type: 'polarArea',
        data: {
            labels: ['Pringles', 'Lays', 'Other', 'Lays (S&V)', 'Cheetos'],
            datasets: [{
                data: [7, 7, 4, 2, 1],
                backgroundColor: 'rgba(255, 255, 255, 0.2)',
                borderColor: '#FFFFFF'
            }]
        }
    });

    // Sweets Chart
    new Chart(document.getElementById('sweetsChart'), {
        type: 'bar',
        data: {
            labels: ['Gummies/Sour', 'Haribo', 'Chocolate Candy', 'Mints'],
            datasets: [{
                data: [7, 6, 5, 2],
                backgroundColor: '#FFFFFF'
            }]
        },
        options: { indexAxis: 'y' }
    });
</script>

</body>
</html>
