<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Projeto Agrinho - Educação e Sustentabilidade</title>
    <style>
        /* Estilos Gerais */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f4f9f4;
            color: #333;
            line-height: 1.6;
        }

        /* Cabeçalho */
        header {
            background-color: #2e7d32; /* Verde Natureza */
            color: white;
            padding: 20px 0;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        header h1 {
            font-size: 2.5rem;
            margin-bottom: 5px;
        }

        header p {
            font-style: italic;
            font-size: 1.1rem;
        }

        /* Menu de Navegação */
        nav {
            background-color: #1b5e20;
            text-align: center;
            padding: 10px 0;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #aed581;
        }

        /* Conteúdo Principal */
        .container {
            max-width: 1000px;
            margin: 30px auto;
            padding: 0 20px;
        }

        section {
            background: white;
            padding: 30px;
            margin-bottom: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }

        h2 {
            color: #2e7d32;
            margin-bottom: 15px;
            border-bottom: 2px solid #aed581;
            padding-bottom: 5px;
        }

        /* Cards de Destaque */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .card {
            background: #e8f5e9;
            padding: 20px;
            border-left: 5px solid #4caf50;
            border-radius: 4px;
        }

        .card h3 {
            color: #1b5e20;
            margin-bottom: 10px;
        }

        /* Rodapé */
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 15px 0;
            margin-top: 40px;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>Projeto Agrinho</h1>
        <p>Semeando educação, colhendo cidadania</p>
    </header>

    <nav>
        <a href="#sobre">Sobre</a>
        <a href="#pilares">Pilares</a>
        <a href="#importancia">Importância</a>
    </nav>

    <div class="container">
        
        <section id="sobre">
            <h2>O que é o Agrinho?</h2>
            <p>O <strong>Agrinho</strong> é o maior programa de responsabilidade social do Sistema FAEP/SENAR. Há anos, ele leva para as escolas públicas e particulares uma proposta pedagógica focada em temas transversais, conectando a realidade do campo com a cidade.</p>
            <p>Através de materiais didáticos criativos e do incentivo à pesquisa, o programa estimula hábitos saudáveis, a preservação do meio ambiente e o protagonismo dos estudantes.</p>
        </section>

        <section id="pilares">
            <h2>Nossos Pilares</h2>
            <div class="grid">
                <div class="card">
                    <h3>🌱 Sustentabilidade</h3>
                    <p>Ensinar o uso consciente da água, do solo, a importância da reciclagem e o respeito à biodiversidade.</p>
                </div>
                <div class="card">
                    <h3>🍎 Saúde e Alimentação</h3>
                    <p>Incentivar o consumo de alimentos saudáveis e valorizar a origem do que chega à nossa mesa.</p>
                </div>
                <div class="card">
                    <h3>🚜 Cidadania no Campo</h3>
                    <p>Mostrar a importância do produtor rural e o uso da tecnologia para uma produção sustentável.</p>
                </div>
            </div>
        </section>

        <section id="importancia">
            <h2>Concurso Agrinho</h2>
            <p>Todos os anos, o programa realiza um tradicional concurso que premia os melhores desenhos, redações, relatos pedagógicos e projetos de escolas. É uma forma incrível de reconhecer o esforço de alunos e professores que transformam a comunidade com ideias inovadoras!</p>
        </section>

    </div>

    <footer>
        <p>&copy; 2026 Site Temático do Agrinho. Desenvolvido para fins educacionais.</p>
    </footer>

</body>
</html>
