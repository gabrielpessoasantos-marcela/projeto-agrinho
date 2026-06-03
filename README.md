# sustentabilidade ambiental

Sustentabilidade ambiental.
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>EcoVida - Sustentabilidade Ambiental</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      scroll-behavior:smooth;
    }

    body{
      font-family: Arial, Helvetica, sans-serif;
      background:#f5fff5;
      color:#333;
    }

    header{
      background:linear-gradient(135deg,#1b5e20,#43a047);
      color:white;
      text-align:center;
      padding:80px 20px;
    }

    header h1{
      font-size:3rem;
      margin-bottom:15px;
    }

    header p{
      font-size:1.2rem;
    }

    nav{
      background:#2e7d32;
      position:sticky;
      top:0;
      z-index:1000;
      padding:15px;
      text-align:center;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin:0 15px;
      font-weight:bold;
      transition:.3s;
    }

    nav a:hover{
      color:#c8e6c9;
    }

    section{
      padding:70px 10%;
    }

    .titulo{
      text-align:center;
      color:#1b5e20;
      margin-bottom:30px;
      font-size:2rem;
    }

    .sobre{
      text-align:center;
      font-size:1.1rem;
      line-height:1.8;
    }

    .cards{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:25px;
      margin-top:30px;
    }

    .card{
      background:white;
      padding:25px;
      border-radius:15px;
      box-shadow:0 4px 15px rgba(0,0,0,0.1);
      transition:.3s;
    }

    .card:hover{
      transform:translateY(-8px);
    }

    .card h3{
      color:#2e7d32;
      margin-bottom:10px;
    }

    .impacto{
      background:#e8f5e9;
      text-align:center;
    }

    .contador{
      font-size:3rem;
      color:#1b5e20;
      font-weight:bold;
      margin:20px 0;
    }

    button{
      background:#2e7d32;
      color:white;
      border:none;
      padding:15px 30px;
      border-radius:8px;
      cursor:pointer;
      font-size:1rem;
      transition:.3s;
    }

    button:hover{
      background:#1b5e20;
    }

    footer{
      background:#1b5e20;
      color:white;
      text-align:center;
      padding:25px;
    }

    @media(max-width:768px){
      header h1{
        font-size:2rem;
      }
    }
  </style>
</head>
<body>

<header>
  <h1>🌱 EcoVida</h1>
  <p>Construindo um futuro sustentável para todos</p>
</header>

<nav>
  <a href="#sobre">Sobre</a>
  <a href="#acoes">Ações</a>
  <a href="#impacto">Impacto</a>
  <a href="#contato">Contato</a>
</nav>

<section id="sobre">
  <h2 class="titulo">O que é Sustentabilidade Ambiental?</h2>

  <p class="sobre">
    Sustentabilidade ambiental é a prática de utilizar os recursos naturais
    de forma consciente, garantindo que as futuras gerações também possam
    desfrutar deles. Pequenas atitudes diárias fazem grande diferença na
    preservação do planeta.
  </p>
</section>

<section id="acoes">
  <h2 class="titulo">Ações Sustentáveis</h2>

  <div class="cards">

    <div class="card">
      <h3>♻️ Reciclagem</h3>
      <p>
        Separar resíduos corretamente reduz a poluição e economiza recursos
        naturais.
      </p>
    </div>

    <div class="card">
      <h3>💧 Economia de Água</h3>
      <p>
        Fechar torneiras e reutilizar água ajuda a preservar esse recurso vital.
      </p>
    </div>

    <div class="card">
      <h3>⚡ Energia Limpa</h3>
      <p>
        Utilizar fontes renováveis diminui os impactos ambientais e reduz a emissão de gases.
      </p>
    </div>

    <div class="card">
      <h3>🌳 Reflorestamento</h3>
      <p>
        Plantar árvores contribui para a biodiversidade e para a qualidade do ar.
      </p>
    </div>

  </div>
</section>

<section id="impacto" class="impacto">
  <h2 class="titulo">Nosso Impacto</h2>

  <div class="contador" id="arvores">0</div>

  <p>Árvores plantadas simbolicamente por visitantes do site.</p>

  <br>

  <button onclick="plantarArvore()">
    🌳 Plantar uma Árvore
  </button>
</section>

<section id="contato">
  <h2 class="titulo">Como Participar</h2>

  <p class="sobre">
    Você pode contribuir reduzindo o consumo de plástico, economizando água,
    utilizando transporte sustentável e compartilhando informações sobre
    preservação ambiental com sua comunidade.
  </p>
</section>

<footer>
  <p>🌍 EcoVida - Sustentabilidade Ambiental | 2026</p>
</footer>

<script>
let total = 0;

function plantarArvore(){
  total++;
  document.getElementById("arvores").innerText = total;

  alert(
    "Parabéns! Você plantou simbolicamente uma árvore 🌳"
  );
}
</script>

</body>
</html>
