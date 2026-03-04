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
        <h1>THE GLAZE LAB</h1>
        <div class="tagline">MADE by NADEEM , ILLIA and MAX// 2026</div>
    </header>

    <section class="section" data-aos="fade-up">
        <div class="info-box">
            <span class="meta">[ FOOOOD!]</span>
            <p>Market Segmentation

                Our business will segment the market by focusing on three main areas based on our recent research. First, we are looking at the location of the school campus during break times, specifically targeting students and staff at RIS. Second, we are looking at the lifestyle of our consumers, specifically the gourmet preference for high-quality bakery items over standard snacks. Third, we are segmenting by demographics, focusing on the 11 to 18 age bracket and their specific brand loyalties.</p>
            <div class="stat-highlight">
                Total Respondents: 27<br>
                Leader: Bakery Items (4.30/5)

            </div>
            <p>Business Orientation and Strategy

                This project is market-oriented because we are using the 27 responses from our Glaze Lab survey to decide what to sell. Instead of just picking our own favorite snacks, we are following the data that shows bakery items have the highest purchase likelihood at 4.3 out of 5. We are using a niche marketing strategy because we are catering specifically to the school community's cravings rather than the general public. This allows us to focus on the high demand for sour candies and branded chocolates like KitKat that we know the students already want.</p>
        </div>
        <div class="chart-box">
            <canvas id="masterChart"></canvas>
        </div>
    </section>

    <section class="section reverse" data-aos="fade-up">
        <div class="info-box">
            <span class="meta">[ WHAT TYPE OF BAKERY ITEMS STUDENTS PREFER]</span>
            <h2>BAKERY INSIGHTS</h2>
            <p>Customer Needs and Loyalty

                To satisfy customer needs, we will prioritize pastries and croissants since they were the top-voted items in our bakery insights. We will build relationships by consistently stocking the tier 1 brands identified in our metrics, such as Pringles and Lays, which students already trust. To keep customer loyalty, we can focus on the gummy and sour candy category which had 13 combined votes, making it a major area for repeat business. We estimate our potential market share by looking at the 14.8 percent lead KitKat has in the chocolate sector and the high average scores for bakery items, which suggests we can capture a large portion of the daily school snack spend.</p>
            <div class="stat-highlight">
                Responses: 27<br>
                Top Item: Pastries & Croissants (7 Votes)
            </div>
        </div>
        <div class="chart-box">
            <canvas id="bakeryChart"></canvas>
        </div>
    </section>

    <section class="section" data-aos="fade-up">
        <div class="info-box">
            <span class="meta">[ STUDENTS FAVOURITE CHOCOLATE]</span>
            <h2>CHOCOLATE BARS</h2>
            <p>Here we can see students' favourite sweets. From a biological standpoint, all sweets contain glucose which is an important substance in the human body, so actually sweets are healthier than people think, but of course in normal amounts—unless you’re a dentist, in which case they’re just "future job security."</p>
            <div class="stat-highlight">
                Brand Leader: KitKat (14.8% Market Share)
            </div>
        </div>
        <div class="chart-box">
            <canvas id="chocolateChart"></canvas>
        </div>
    </section>

    <section class="section reverse" data-aos="fade-up">
        <div class="info-box">
            <span class="meta">[ WHAT STUDENTS PREFER FROM CHIPS AND SAVORY?]</span>
            <h2>CHIPS & SAVORY</h2>
            <p>While the average interest scores for savory snacks are slightly lower than for bakery items, the market shows a heavy concentration around globally recognized "Tier 1" brands. Our research identified Pringles and Lay's as the dominant leaders, showing that students in the school community prioritize brand familiarity and consistent quality over variety. This suggests that while the savory category might have a smaller overall footprint than the bakery section, it is a highly predictable market. By focusing our inventory on these specific power-brands, we can ensure high turnover and reduce the risk of unsold stock, as these products already have established customer trust and a strong "social share" among the 11–18 age group.</p>
            <div class="stat-highlight">
                Votes: 27<br>
                Tier 1 Brands: Pringles & Lays (Tied)
            </div>
        </div>
        <div class="chart-box">
            <canvas id="chipsChart"></canvas>
        </div>
    </section>

    <section class="section" data-aos="fade-up">
        <div class="info-box">
            <span class="meta">[ WHAT TYPE OF SWEET DO YOU PREFER? ]</span>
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
