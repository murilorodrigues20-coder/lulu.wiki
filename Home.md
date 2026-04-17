<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu Portfólio Pessoal</title>
    
    <style>
        /* Configurações Gerais */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            margin: 0;
            background-color: #f4f4f9;
            color: #333;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        header {
            background-color: #2c3e50;
            color: white;
            width: 100%;
            padding: 2rem 0;
            text-align: center;
        }

        section {
            padding: 20px;
            max-width: 800px;
            width: 90%;
        }

        h2 {
            border-bottom: 2px solid #3498db;
            padding-bottom: 5px;
        }

        /* Cards e Blocos */
        .card, .projeto-card {
            background: white;
            padding: 15px;
            margin: 10px 0;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .lista-projetos {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        .projeto-card {
            flex: 1;
            min-width: 250px;
        }

        /* Formulário */
        form {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        input, textarea {
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-family: inherit;
        }

        button {
            background-color: #3498db;
            color: white;
            border: none;
            padding: 12px;
            cursor: pointer;
            border-radius: 4px;
            font-weight: bold;
            transition: 0.3s;
        }

        button:hover {
            background-color: #2980b9;
        }

        footer {
            margin-top: 30px;
            padding: 20px;
            font-size: 0.9rem;
            color: #777;
        }
    </style>
</head>
<body>

    <header>
        <h1>Seu Nome Aqui</h1>
        <p>Estudante de Desenvolvimento Web</p>
    </header>

    <main>
        <section id="sobre">
            <h2>Sobre Mim</h2>
            <div class="card">
                <p>Olá! Sou apaixonado por tecnologia e estou dando meus primeiros passos no mundo da programação. Gosto de resolver problemas e aprender novas linguagens de desenvolvimento.</p>
            </div>
        </section>

        <section id="projetos">
            <h2>Meus Projetos</h2>
            <div class="lista-projetos">
                <div class="projeto-card">
                    <h3>Sistema Escolar</h3>
                    <p>Um projeto fictício para organizar notas e chamadas de alunos de forma digital.</p>
                    <a href="https://google.com" target="_blank">Ver detalhes</a>
                </div>
                <div class="projeto-card">
                    <h3>Meu Primeiro Site</h3>
                    <p>A estrutura inicial que criei usando apenas HTML e CSS básico.</p>
                    <a href="https://google.com" target="_blank">Ver detalhes</a>
                </div>
            </div>
        </section>

        <section id="contato">
            <h2>Contato</h2>
            <div class="card">
                <p>Envie uma mensagem ou entre em contato pelo email: <strong>contato@exemplo.com</strong></p>
                
                <form id="meuFormulario">
                    <input type="text" id="nome" placeholder="Seu Nome" required>
                    <textarea id="mensagem" rows="4" placeholder="Sua Mensagem" required></textarea>
                    <button type="submit">Enviar Mensagem</button>
                </form>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 - Desenvolvido por [Seu Nome]</p>
    </footer>

    <script>
        // Seleciona o formulário
        const formulario = document.getElementById('meuFormulario');

        // Adiciona a interatividade
        formulario.addEventListener('submit', function(event) {
            // Evita que a página seja recarregada
            event.preventDefault();

            // Pega o nome digitado
            const nomeDigitado = document.getElementById('nome').value;

            // Mostra o alerta de sucesso
            alert("Sucesso, " + nomeDigitado + "! Sua mensagem foi registrada (simulação).");

            // Limpa os campos do formulário
            formulario.reset();
        });
    </script>

</body>
</html>