<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <title>Fortnite Pro Hub</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #0b0f1a;
      --primary: #00e5ff;
      --secondary: #ff3d81;
      --card: #12172a;
      --text: #eaeaff;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Orbitron', sans-serif;
    }

    body {
      background: radial-gradient(circle at top, #0f1730, #050814);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
    }

    header {
      position: fixed;
      top: 0;
      width: 100%;
      backdrop-filter: blur(10px);
      background: rgba(10, 15, 30, 0.7);
      border-bottom: 1px solid rgba(255,255,255,0.05);
      z-index: 1000;
    }

    nav {
      max-width: 1200px;
      margin: auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15px 20px;
    }

    .logo {
      font-weight: 700;
      letter-spacing: 2px;
      color: var(--primary);
      text-shadow: 0 0 15px var(--primary);
    }

    .tabs {
      display: flex;
      gap: 15px;
    }

    .tab {
      cursor: pointer;
      padding: 8px 14px;
      border-radius: 6px;
      transition: 0.3s ease;
      opacity: 0.7;
    }

    .tab:hover,
    .tab.active {
      opacity: 1;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: #000;
      box-shadow: 0 0 15px rgba(0,229,255,0.6);
    }

    main {
      max-width: 1200px;
      margin: auto;
      padding: 120px 20px 60px;
    }

    section {
      display: none;
      animation: fade 0.6s ease forwards;
    }

    section.active {
      display: block;
    }

    @keyframes fade {
      from {
        opacity: 0;
        transform: translateY(20px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .hero {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 30px;
      align-items: center;
    }

    .hero h1 {
      font-size: clamp(2rem, 5vw, 3.5rem);
      line-height: 1.2;
    }

    .hero span {
      color: var(--primary);
      text-shadow: 0 0 20px var(--primary);
    }

    .card {
      background: linear-gradient(160deg, #0f1530, #070b18);
      border-radius: 16px;
      padding: 25px;
      border: 1px solid rgba(255,255,255,0.05);
      box-shadow: 0 20px 40px rgba(0,0,0,0.6);
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .card:hover {
      transform: translateY(-6px) scale(1.01);
      box-shadow: 0 30px 60px rgba(0,229,255,0.25);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    footer {
      text-align: center;
      padding: 30px;
      opacity: 0.6;
    }

    .btn {
      display: inline-block;
      margin-top: 20px;
      padding: 12px 20px;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: #000;
      border-radius: 8px;
      text-decoration: none;
      font-weight: bold;
      box-shadow: 0 0 20px rgba(0,229,255,0.6);
      transition: 0.25s ease;
    }

    .btn:hover {
      transform: scale(1.05);
    }

    @media (max-width: 768px) {
      .hero {
        grid-template-columns: 1fr;
        text-align: center;
      }
    }
  </style>
</head>
<body>
  <header>
    <nav>
      <div class="logo">FORTNITE PRO HUB</div>
      <div class="tabs">
        <div class="tab active" data-tab="home">Inicio</div>
        <div class="tab" data-tab="stats">Stats</div>
        <div class="tab" data-tab="shop">Tienda</div>
        <div class="tab" data-tab="about">Sobre mí</div>
      </div>
    </nav>
  </header>

  <main>
    <section id="home" class="active">
      <div class="hero">
        <div>
          <h1>Bienvenido al <span>Cuartel General</span> del Victory Royale</h1>
          <p>Noticias, trucos, stats y contenido pro de Fortnite. Aquí no se campea.</p>
          <a class="btn" href="#">Ver últimos clips</a>
        </div>
        <div class="card">
          <h3>🔥 Highlights</h3>
          <p>– Builds rápidos</p>
          <p>– Rotaciones pro</p>
          <p>– Aim mejorado</p>
        </div>
      </div>
    </section>

    <section id="stats">
      <h2>Estadísticas</h2>
      <div class="grid">
        <div class="card">Victorias: 127</div>
        <div class="card">K/D: 3.4</div>
        <div class="card">Top 10: 412</div>
        <div class="card">Horas jugadas: 980</div>
      </div>
    </section>

    <section id="shop">
      <h2>Tienda / Merch</h2>
      <div class="grid">
        <div class="card">Camiseta Pro Gamer</div>
        <div class="card">Alfombrilla RGB</div>
        <div class="card">Sudadera Tryhard</div>
      </div>
    </section>

    <section id="about">
      <h2>Sobre mí</h2>
      <div class="card">
        <p>Soy creador de contenido de Fortnite. Si no hay build fight, no hay amistad.</p>
      </div>
    </section>
  </main>

  <footer>
    © 2026 Fortnite Pro Hub – No afiliado oficialmente a Epic Games
  </footer>

  <script>
    const tabs = document.querySelectorAll(".tab");
    const sections = document.querySelectorAll("main section");

    tabs.forEach(tab => {
      tab.addEventListener("click", () => {
        tabs.forEach(t => t.classList.remove("active"));
        sections.forEach(s => s.classList.remove("active"));

        tab.classList.add("active");
        document.getElementById(tab.dataset.tab).classList.add("active");
      });
    });
  </script>
</body>
</html>
