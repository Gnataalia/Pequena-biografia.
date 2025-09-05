# Pequena-biografia.
Meu primeiro repositório no GitHub.
Meu primeiro repositório no GitHub.
<!doctype html>
<html lang="pt-BR">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Portfólio de Natália</title>
    <meta name="description" content="Portfólio simples feito em HTML com informações sobre Natália.">
</head>
<body>
    <!-- Cabeçalho e Navegação -->
    <header>
        <h1>Portfólio de Natália</h1>
        <p>Estudante e apaixonada por futebol, política e café.</p>
        <nav aria-label="Navegação principal">
            <ul>
                <li><a href="#sobre">Sobre</a></li>
                <li><a href="#projetos">Projetos</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>
        </nav>
    </header>

    <!-- Conteúdo Principal -->
    <main>
        <!-- Seção Sobre -->
        <section id="sobre">
            <h2>Sobre</h2>
            <figure>
                <img src="https://via.placeholder.com/240" alt="Foto de Natália sorrindo, com fundo ao ar livre.">
                <figcaption>Foto ilustrativa do perfil</figcaption>
            </figure>
            <p>Oi, sou a Natália! Sou apaixonada por futebol e sempre adorei jogar bola desde pequena. No passado, era bem habilidosa nas partidas e sentia uma verdadeira paixão pelo esporte.</p>
            <p>Atualmente, tenho muito interesse em me aprofundar no universo da política. Já tenho algumas opiniões formadas, mas quero expandir meus conhecimentos e entender mais sobre esse mundo tão complexo.</p>
            <p>Além disso, não posso deixar de mencionar minha paixão por café. Não há nada melhor do que uma boa xícara de café para começar o dia!</p>
        </section>

        <!-- Seção Projetos -->
        <section id="projetos">
            <h2>Projetos</h2>
            <article>
                <h3>Blog sobre Futebol</h3>
                <p>Projeto em andamento onde compartilho minhas análises e opiniões sobre jogos, jogadores e acontecimentos do futebol mundial.</p>
                <ul>
                    <li>Análises de jogos e campeonatos</li>
                    <li>Opiniões sobre táticas e estratégias no futebol</li>
                    <li>Entrevistas e relatos de experiências com outros jogadores</li>
                </ul>
            </article>
            <article>
                <h3>Reflexões Políticas</h3>
                <p>Blog pessoal onde estou começando a explorar tópicos políticos, escrevendo sobre temas como democracia, políticas públicas e direitos civis.</p>
            </article>
        </section>

        <!-- Seção Contato -->
        <section id="contato">
            <h2>Contato</h2>
            <form action="#" method="post">
                <p>
                    <label for="nome">Nome</label><br>
                    <input id="nome" name="nome" type="text" required>
                </p>
                <p>
                    <label for="email">E-mail</label><br>
                    <input id="email" name="email" type="email" required>
                </p>
                <p>
                    <label for="mensagem">Mensagem</label><br>
                    <textarea id="mensagem" name="mensagem" rows="4" required></textarea>
                </p>
                <p>
                    <button type="submit">Enviar</button>
                </p>
            </form>

            <!-- Informações de contato direto -->
            <div>
                <h3>Contato direto</h3>
                <p>Você também pode entrar em contato comigo diretamente:</p>
                <p><strong>E-mail:</strong> <a href="mailto:natgross08@gmail.com">natgross08@gmail.com</a></p>
                <p><strong>WhatsApp:</strong> <a href="https://wa.me/5542974008989">Clique aqui para me chamar no WhatsApp</a></p>
            </div>
        </section>
    </main>

    <!-- Rodapé -->
    <footer>
        <small>&copy; 2025 Natália. Todos os direitos reservados.</small>
    </footer>
</body>
</html>
