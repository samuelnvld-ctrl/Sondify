<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sondify - Premium Player</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
<style>
  body {
    margin: 0;
    padding: 0;
    font-family: 'Poppins', sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    background: linear-gradient(180deg, #030014, #0b0033);
    color: #fff;
    overflow: hidden;
  }

  .app {
    background: rgba(255,255,255,0.05);
    padding: 30px;
    border-radius: 25px;
    width: 90%;
    max-width: 480px;
    backdrop-filter: blur(12px);
    box-shadow: 0 0 30px rgba(0,255,255,0.3);
    position: relative;
    transition: 0.5s;
  }

  .app::before {
    content: "";
    position: absolute;
    top: -10px; left: -10px; right: -10px; bottom: -10px;
    border-radius: 30px;
    background: linear-gradient(45deg, #00e6ff, #ff00ff, #00ffea);
    filter: blur(50px);
    opacity: 0.6;
    animation: pulse 3s infinite alternate;
    z-index: -1;
  }

  @keyframes pulse {
    0% { opacity: 0.5; }
    100% { opacity: 0.9; }
  }

  h1 {
    font-size: 2.2em;
    color: #00e6ff;
    text-shadow: 0 0 20px #00e6ff;
    margin-bottom: 10px;
    font-weight: 600;
  }

  select {
    background: #0a0020;
    color: white;
    border: 1px solid #00e6ff;
    border-radius: 10px;
    padding: 10px 15px;
    margin-top: 15px;
    font-size: 0.95em;
    outline: none;
    width: 100%;
  }

  .controls {
    margin-top: 20px;
  }

  button {
    background: #00e6ff;
    border: none;
    border-radius: 15px;
    padding: 12px 22px;
    font-size: 1em;
    color: #000;
    cursor: pointer;
    font-weight: bold;
    margin: 5px;
    transition: 0.3s;
  }

  button:hover { background: #00b8cc; box-shadow: 0 0 25px #00e6ff; }

  .btn-premium {
    border: none;
    border-radius: 20px;
    font-weight: bold;
    padding: 12px 25px;
    margin-top: 12px;
    width: 100%;
    cursor: pointer;
    transition: 0.4s;
  }

  .premium-comum {
    background: linear-gradient(90deg, #ffe600, #ff9100);
    box-shadow: 0 0 20px rgba(255,200,0,0.6);
    color: #000;
  }

  .premium-ultra {
    background: linear-gradient(90deg, #ff00ff, #00ffff);
    box-shadow: 0 0 20px rgba(0,255,255,0.6);
    color: #000;
  }

  .ads {
    margin-top: 20px;
    padding: 10px;
    border-radius: 10px;
    font-size: 0.9em;
    color: #000;
    text-align: center;
  }

  .premium-theme { 
    background: linear-gradient(180deg, #0b0011, #30004b);
    box-shadow: 0 0 50px rgba(255,215,0,0.8);
  }

  footer {
    margin-top: 25px;
    font-size: 0.8em;
    opacity: 0.7;
    color: #b5b5b5;
  }
</style>
</head>
<body>

<div class="app" id="app">
  <h1>Sondify Player</h1>
  <p>🔥 Escolha seu plano e ouça sem limites 🔥</p>

  <select id="songSelect">
    <option>Suas músicas irão aqui</option>
  </select>

  <div class="controls">
    <button>⏮️</button>
    <button>▶️</button>
    <button>⏸️</button>
    <button>⏭️</button>
  </div>

  <!-- Anúncio Google AdSense -->
  <div class="ads">
    <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
    <ins class="adsbygoogle"
         style="display:block"
         data-ad-client="ca-pub-SEUCLIENTEID"
         data-ad-slot="SEUSLOTID"
         data-ad-format="auto"
         data-full-width-responsive="true"></ins>
    <script>
         (adsbygoogle = window.adsbygoogle || []).push({});
    </script>
  </div>

  <!-- Botões de cobrança reais -->
  <button class="btn-premium premium-comum"
    onclick="window.open('https://00020101021126580014br.gov.bcb.pix0136c57dc516-e2d0-4a9b-a590-1c743ba74b6d5204000053039865802BR5922PRISCILA F DE CARVALHO6010CATAGUASES62070503***6304468B/premium19', '_blank')">
    💎 Assinar Premium Comum - R$19,90/mês
  </button>

  <button class="btn-premium premium-ultra"
    onclick="window.open('https://00020101021126580014br.gov.bcb.pix0136c57dc516-e2d0-4a9b-a590-1c743ba74b6d5204000053039865802BR5922PRISCILA F DE CARVALHO6010CATAGUASES62070503***6304468B/premium29', '_blank')">
    🚀 Assinar Premium Ultra - R$29,90/mês
  </button>

  <footer>© 2025 Sondify • Player Neon</footer>
</div>

</body>
</html>
