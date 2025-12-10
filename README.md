<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sorteio de Nomes e Cores</title>
    <style>
        /* Passo 2: O CSS */
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f4f4f9;
            color: #333;
            text-align: center;
        }
        .container {
            max-width: 600px;
            margin: 0 auto;
            background: #fff;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        h1 {
            color: #007bff;
        }
        button {
            padding: 10px 20px;
            font-size: 16px;
            background-color: #28a745;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 20px;
            transition: background-color 0.3s;
        }
        button:hover {
            background-color: #218838;
        }
        #resultado {
            margin-top: 30px;
            text-align: left;
            border-top: 1px solid #ccc;
            padding-top: 20px;
        }
        .par {
            padding: 8px;
            margin-bottom: 5px;
            border-left: 5px solid #007bff;
            background-color: #e9f0ff;
        }
        .par strong {
            display: inline-block;
            width: 150px; /* Ajuste para alinhar */
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Sistema de Sorteio Único</h1>
        <p>Clique no botão para sortear aleatoriamente um nome para cada cor. Cada combinação é única.</p>

        <button onclick="realizarSorteio()">Realizar Sorteio</button>

        <div id="resultado">
            </div>
    </div>

    <script>
        function realizarSorteio() {
            // LISTAS DE ENTRADA (MUITO IMPORTANTE: O número de itens deve ser o mesmo!)
            // Você pode copiar e colar seus 20-30 nomes e cores aqui.
            const nomes = [
                "Alice", "Bruno", "Cecília", "Daniel", "Emília",
                "Felipe", "Giovana", "Heitor", "Isabela", "João",
                "Karina", "Lucas", "Marina", "Nícolas", "Olívia",
                "Pedro", "Quésia", "Rafael", "Sofia", "Tiago"
            ];

            const cores = [
                "Vermelho", "Azul Céu", "Verde Musgo", "Amarelo Ouro", "Roxo",
                "Laranja Pôr do Sol", "Rosa Chiclete", "Cinza Chumbo", "Preto Noite", "Branco Gelo",
                "Marrom Café", "Turquesa", "Lilás", "Ciano", "Magenta",
                "Bordô", "Dourado", "Prateado", "Bege", "Verde Lima"
            ];
            
            // 1. Verificação de Tamanho
            if (nomes.length !== cores.length) {
                document.getElementById('resultado').innerHTML = '<p style="color: red;">Erro: O número de Nomes e Cores deve ser o mesmo para um sorteio único!</p>';
                return;
            }

            // 2. Embaralha as Cores (Fisher-Yates)
            function embaralhar(array) {
                for (let i = array.length - 1; i > 0; i--) {
                    const j = Math.floor(Math.random() * (i + 1));
                    [array[i], array[j]] = [array[j], array[i]];
                }
            }

            const coresEmbaralhadas = [...cores]; // Copia a lista de cores
            embaralhar(coresEmbaralhadas);

            // 3. Monta o Resultado
            const resultados = [];
            for (let i = 0; i < nomes.length; i++) {
                resultados.push({
                    nome: nomes[i],
                    cor: coresEmbaralhadas[i]
                });
            }

            // 4. Exibe na Tela
            const resultadoDiv = document.getElementById('resultado');
            resultadoDiv.innerHTML = '<h2>Resultado do Sorteio:</h2>';

            resultados.forEach(item => {
                resultadoDiv.innerHTML += <div class="par"><strong>${item.nome}:</strong> ${item.cor}</div>;
            });
        }
    </script>

</body>
</html>
