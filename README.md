# 🤖 Jogo da Memória Robótica

Jogo da memória original com tema de **robótica e tecnologia**, feito em HTML, CSS e JavaScript puro — um único arquivo, sem bibliotecas, sem imagens e sem fontes externas. As cartas usam emojis (🤖 🦾 🔋 💡 ⚙️ 🛰️ 🚀 e mais) e viram com animação 3D.

## ▶️ Jogue agora

**https://mattheusbayer.github.io/jogo-da-memoria-robotica/**

Funciona no computador e no celular, direto no navegador — não precisa instalar nada.

## 🎮 Como jogar

1. Escolha o nível de dificuldade: **Fácil (4×3)**, **Médio (4×4)** ou **Difícil (6×4)**.
2. Clique ou toque em uma carta para virá-la.
3. Vire uma segunda carta e tente encontrar o par igual.
4. Se errar, as cartas viram de volta — memorize as posições!
5. Encontre todos os pares no menor tempo e com o menor número de jogadas.

## ✨ Recursos

- 🃏 Cartas com **virada 3D animada** (CSS `transform` + `perspective`)
- 🎚️ **3 níveis de dificuldade**: Fácil 4×3 (6 pares), Médio 4×4 (8 pares) e Difícil 6×4 (12 pares)
- ⏱️ **Cronômetro** que começa no primeiro clique
- 👆 Contagem de **jogadas** e de **pares encontrados**
- 🏆 **Melhor tempo por nível** salvo no navegador (`localStorage`)
- 🎉 **Tela de vitória** com tempo, jogadas, aviso de novo recorde e botão "Jogar de novo"
- 🔊 **Sons gerados com WebAudio** (sem arquivos de áudio), com botão para ligar/desligar
- 📱 **Responsivo**: cartas grandes e fáceis de tocar no celular (no nível difícil, a grade se adapta para 4 colunas em telas estreitas)
- 🔀 Embaralhamento correto com o algoritmo de Fisher-Yates e trava de cliques durante a comparação do par
- ♿ Botões com rótulos acessíveis (`aria-label`)

## 🛠️ Tecnologias

- **HTML5** — estrutura da página
- **CSS3** — gradientes, grade responsiva e animação 3D das cartas
- **JavaScript puro (ES6)** — lógica do jogo, cronômetro, `localStorage` e WebAudio

Tudo em um único arquivo: [`index.html`](index.html). É só abrir no navegador ou publicar no GitHub Pages.

## 👨‍🏫 Autor

**Matheus Bayer** — professor de robótica, IA e programação.

- 🔗 Links: https://mattheusbayer.github.io/links/
- 💻 GitHub: https://github.com/mattheusbayer

---

Projeto educacional, criado para praticar programação e divertir os alunos. Sinta-se à vontade para estudar o código — ele está comentado em português simples. 🚀
