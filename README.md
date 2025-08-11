<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="preconnect" href="https://fonts.googleapis.com"&gt;>
    <link rel="stylesheet" href="assets/style.css">
    <link rel="preconnect" href="https://fonts.gstatic.com&quot; crossorigin>
    <link
        href="https://fonts.googleapis.com/css2?family=Bai+Jamjuree:ital,wght@0,200;0,300;0,400;0,500;0,600;0,700;1,200;1,300;1,400;1,500;1,600;1,700&display=swap&quot;
        rel="stylesheet">
    <title>Flashcards</title>
</head>

<body>
    <main>
        <section id="container">

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Matemática</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p> 8x9?</p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p> 72</p>
                    </div>
                </div>
            </article>

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Matemática</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p> Quanto mais você tira maior fica?</p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p> burraco.</p>
                    </div>
                </div>
            </article>

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>diverso</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p> O que tem em cima do céu?</p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p> acento agudo</p>
                    </div>
                </div>
            </article>

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Matemática</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p>Quanto é 7x8 </p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p> 56.</p>
                    </div>
                </div>
            </article>

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Matemática</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p>quanto é 9x9</p>

                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p>81.</p>
                    </div>
                </div>
            </article>

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Matemática</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p>Quanto é 9x3</p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p> 27.</p>
                    </div>
                </div>

            </article>
        </section>

    </main>
    <footer>
        <p>Projeto desenvolvido pela Alura, sem fins lucrativos</p>
    </footer>
    <script src="perguntas.js"></script>
    <script src="app.js"></script>

</body>

</html>



:root {
    --text-color: #0095ff;/*mudei a cor da letra*/
    --card-front-color: #000000;/*mudei para preto para destacar a escrita*/
    --card-back-color: #0095ff;/*mudei acor da letra para azul*/
}

body{
    background: url(https://www.shutterstock.com/image-photo/hd-wallpaper-mountains-landscapes-moon-260nw-2389525731.jpg);
    
    color: rgb(255, 255, 255);
    font-family: bai-Jamjuree;
}

footer{
    background-color: rgb(0, 0, 0);/*mudei a cor para preto*/
    color: rgb(255, 255, 255);
    position: fixed;
    bottom: 0;
    width: 100%;
    height: 2rem;
}
footer p{
    text-align: center;
    font-size: 0,7rem;
    margin-top: 0.5rem;
}

#container {
    display: flex;
     flex-wrap: wrap;
     justify-content: space-between;
     padding: 4rem;
     gap: 3rem;
}

.cartao {
    margin: 1rem 1rem;
    background-color: rgb(4, 167, 255);/*mudei a cor do fundo das cartas*/
    height: 20rem;
    flex-grow: 1;
    flex-basis: calc(33% - 6rem);
}

.cartao-conteudo {
    background-color: var(--card-front-color);
    text-align: center;
    height: 100%;
    transform-style: preserve-3d;
    transition: transform 300ms ease-in-out;
}

.cartao-conteudo h3 {
    color: var(--text-color);
    border: 1px solid var(--text-color);
    text-align: left;
    padding: 0.5rem;
    position: absolute;
    margin: 0.6rem;
    border-radius: 0.6rem;
    font-size: 1vw;
    backface-visibility: hidden;
}

.cartao-conteudo-pergunta p{
    color: var(--text-color);
    font-weight: 500;
}

.cartao-conteudo-resposta p{
    color: var(--card-back-color);
    font-weight: 700;
}

.cartao:hover .cartao-conteudo {
    transform: rotateY(180deg);
}

.cartao-conteudo-pergunta,
.cartao-conteudo-resposta {
    backface-visibility: hidden;
    position: absolute;
    height: 100%;
    width: 100%;
}

.cartao-conteudo-resposta {
    transform: rotateY(180deg);
}
.cartao-conteudo p {
    margin-top: 1rem;
    padding: 2rem;
    margin-top: 4rem;
}
    margin-top: 4rem;
}
