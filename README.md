# 🤖 Jogo da Memória Robótica

Jogo da memória original com tema de **robótica e tecnologia**, feito em HTML, CSS e JavaScript puro — sem bibliotecas e sem fontes externas. As cartas usam **ilustrações originais** (robô fofo, cobrinha programadora, professor de robótica, cachorrinho, astronauta e "Build. Code. Create."), otimizadas para a web na pasta [`img/`](img/), e viram com animação 3D.

## ▶️ Jogue agora

**https://mattheusbayer.github.io/jogo-da-memoria-robotica/**

Funciona no computador e no celular, direto no navegador — não precisa instalar nada.

## 🎮 Como jogar

1. Escolha o nível de dificuldade: **Fácil (6 pares, só as ilustrações)**, **Médio (8 pares)** ou **Difícil (12 pares)**.
2. Clique ou toque em uma carta para virá-la.
3. Vire uma segunda carta e tente encontrar o par igual.
4. Se errar, as cartas viram de volta — memorize as posições!
5. Encontre todos os pares no menor tempo e com o menor número de jogadas.

## ✨ Recursos

- 🃏 Cartas ilustradas com **virada 3D animada** (CSS `transform` + `perspective`) e brilho verde ao acertar o par
- 🎨 **Ilustrações originais** nas cartas, otimizadas (~290 KB no total) na pasta `img/`
- 🎚️ **3 níveis de dificuldade**: Fácil (6 pares), Médio (8 pares) e Difícil (12 pares)
- ⏱️ **Cronômetro** que começa no primeiro clique
- 👆 Contagem de **jogadas** e de **pares encontrados**
- 🏆 **Melhor tempo por nível** salvo no navegador (`localStorage`)
- 🎉 **Tela de vitória** com confete, tempo, jogadas, aviso de novo recorde e botão "Jogar de novo"
- 🔊 **Sons gerados com WebAudio** (sem arquivos de áudio), com botão para ligar/desligar
- 📱 **Responsivo**: cartas grandes e fáceis de tocar no celular (no nível difícil, a grade se adapta para 4 colunas em telas estreitas)
- 🔀 Embaralhamento correto com o algoritmo de Fisher-Yates e trava de cliques durante a comparação do par
- ♿ Botões com rótulos acessíveis (`aria-label`)

## 🛠️ Tecnologias

- **HTML5** — estrutura da página
- **CSS3** — gradientes, grade responsiva e animação 3D das cartas
- **JavaScript puro (ES6)** — lógica do jogo, cronômetro, `localStorage` e WebAudio

Estrutura: [`index.html`](index.html) com todo o jogo + pasta [`img/`](img/) com as ilustrações das cartas. É só abrir no navegador ou publicar no GitHub Pages.

## 👨‍🏫 Autor

**Matheus Bayer** — professor de robótica, IA e programação.

- 🔗 Links: https://mattheusbayer.github.io/links/
- 💻 GitHub: https://github.com/mattheusbayer

---

Projeto educacional, criado para praticar programação e divertir os alunos. Sinta-se à vontade para estudar o código — ele está comentado em português simples. 🚀
