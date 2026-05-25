<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Agro Sustentável</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background:#f4f9f4;
      color:#333;
      line-height:1.6;
    }

    header{
      background:linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
      url('https://images.unsplash.com/photo-1501004318641-b39e6451bec6?q=80&w=1200&auto=format&fit=crop');
      background-size:cover;
      background-position:center;
      height:90vh;
      display:flex;
      justify-content:center;
      align-items:center;
      text-align:center;
      color:white;
    }

    header h1{
      font-size:4rem;
      margin-bottom:15px;
    }

    header p{
      font-size:1.3rem;
      max-width:700px;
      margin:auto;
    }

    nav{
      background:#2e7d32;
      padding:15px;
      text-align:center;
      position:sticky;
      top:0;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin:0 15px;
      font-weight:bold;
      transition:0.3s;
    }

    nav a:hover{
      color:#c8e6c9;
    }

    section{
      padding:60px 10%;
    }

    .cards{
      display:grid;
      grid-template-columns:repeat(auto-fit, minmax(250px,1fr));
      gap:25px;
      margin-top:30px;
    }

    .card{
      background:white;
      border-radius:12px;
      padding:25px;
      box-shadow:0 4px 10px rgba(0,0,0,0.1);
      transition:0.3s;
    }

    .card:hover{
      transform:translateY(-5px);
    }

    .card h3{
      color:#2e7d32;
      margin-bottom:10px;
    }

    .banner{
      background:#81c784;
      color:white;
      text-align:center;
      padding:50px 20px;
      border-radius:15px;
    }

    footer{
      background:#1b5e20;
      color:white;
      text-align:center;
      padding:20px;
      margin-top:40px;
    }

    button{
      margin-top:20px;
      padding:12px 25px;
      border:none;
      border-radius:8px;
      background:#1b5e20;
      color:white;
      font-size:1rem;
      cursor:pointer;
      transition:0.3s;
    }

    button:hover{
      background:#388e3c;
    }
  </style>
</head>
<body>

  <header>
    <div>
      <h1>Agro Sustentável</h1>
      <p>
        Produzindo alimentos com responsabilidade ambiental,
        preservando recursos naturais e garantindo um futuro melhor.
      </p>
      <button>Saiba Mais</button>
    </div>
  </header>

  <nav>
    <a href="#sobre">Sobre</a>
    <a href="#praticas">Práticas</a>
    <a href="#beneficios">Benefícios</a>
    <a href="#contato">Contato</a>
  </nav>

  <section id="sobre">
    <h2>Sobre o Agro Sustentável</h2>
    <p>
      O agro sustentável busca unir produtividade agrícola com preservação
      ambiental, utilizando técnicas modernas que respeitam o solo,
      a água e a biodiversidade.
    </p>
  </section>

  <section id="praticas">
    <h2>Práticas Sustentáveis</h2>

    <div class="cards">

      <div class="card">
        <h3>🌱 Rotação de Culturas</h3>
        <p>
          Alternância de plantações para manter a fertilidade do solo
          e reduzir pragas naturalmente.
        </p>
      </div>

      <div class="card">
        <h3>💧 Uso Inteligente da Água</h3>
        <p>
          Sistemas de irrigação eficientes ajudam a economizar água
          e melhorar a produção.
        </p>
      </div>

      <div class="card">
        <h3>♻ Energia Renovável</h3>
        <p>
          Utilização de energia solar e outras fontes limpas
          no campo.
        </p>
      </div>

    </div>
      </div>

      <div class="card">
        <h3>♻ Energia Renovável</h3>
        <p>
          Utilização de energia solar e outras fontes limpas
          no campo.
        </p>
      </div>

    </div>
  </section>

  <section id="beneficios">
    <div class="banner">
      <h2>Benefícios da Sustentabilidade</h2>
      <p>
        Mais produtividade, preservação ambiental e qualidade de vida
        para as próximas gerações.
      </p>
    </div>
  </section>

  <footer id="contato">
    <p>© 2026 Agro Sustentável | Todos os direitos reservados</p>
  </footer>

</body>
</html>