# 50 projetos em 50 dias (HTML, CSS e JavaScript)

Mini projetos de front-end feitos para treinar HTML, CSS e JavaScript puro, sem framework, seguindo o desafio "50 Projects in 50 Days" de Brad Traversy e Florin Pop. Até agora o repositório tem os 3 primeiros.

![Expanding Cards](docs/images/expanding-cards.png)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Projetos

| # | Projeto | O que treina |
|---|---------|--------------|
| 1 | [Expanding Cards](proj1-expanding-cards/) | Painéis com foto de fundo. O painel clicado ganha a classe `active` e cresce com `flex` e `transition`; os outros encolhem. |
| 2 | [Progress Steps](proj2-progress-steps/) | Barra de etapas com botões Prev e Next. O JS conta as etapas ativas, ajusta a largura da linha e desabilita o botão nas pontas. |
| 3 | [Rotating Navigation](proj3-rotating-nav-animation/) | O botão de menu gira a página inteira com `transform: rotate` e mostra a navegação embaixo. O X desfaz a rotação. |

## Telas

**1. Expanding Cards**

![Expanding Cards](docs/images/expanding-cards.png)

**2. Progress Steps** (na etapa 3 de 4)

![Progress Steps](docs/images/progress-steps.png)

**3. Rotating Navigation**

| Fechado | Menu aberto |
|---------|-------------|
| ![Artigo com menu fechado](docs/images/rotating-nav.png) | ![Página girada com o menu à mostra](docs/images/rotating-nav-aberto.png) |

## Como abrir

Não tem build nem dependência. Clone e abra o `index.html` de qualquer pasta no navegador:

```bash
git clone https://github.com/felipearian/50projects50days-Js.git
cd 50projects50days-Js/proj1-expanding-cards
start index.html   # no Windows; no macOS use open, no Linux xdg-open
```

As fotos vêm do Unsplash e os ícones do Font Awesome por CDN, então é preciso estar online para ver tudo.

## Estrutura

Cada projeto fica na própria pasta com três arquivos:

```
projN-nome/
├── index.html
├── style.css
└── script.js
```
