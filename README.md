# Ligando os Pontos (Ligue os Pontos)

<p align="center">
  <img src="docs/assets/banner_hero_1600x900.png" alt="Banner oficial do desafio Ligando os Pontos exibindo o grafo K3,3 com curvas e cruzamento minimo" width="100%" />
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Linguagem-HTML5%20Canvas-0086C6?style=flat-square" alt="HTML5 Canvas" />
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-DD342B?style=flat-square" alt="JavaScript Puro" />
  <img src="https://img.shields.io/badge/Licenca-MIT-018743?style=flat-square" alt="Licenca MIT" />
  <a href="https://edvan.org/projetos/projeto/ligando-os-pontos/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Demo-Ao%20Vivo-23272A?style=flat-square" alt="Demonstracao ao Vivo" /></a>
</p>

Puzzle matematico interativo em **HTML5 Canvas 2D** baseado no classico problema das tres casas e tres utilidades (grafo bipartido completo `K3,3`). O jogador conecta cada um dos 3 pontos coloridos inferiores (vermelho `#DD342B`, verde `#018743` e azul `#0086C6`) aos 3 circulos cinzas superiores (`#BBB`) tentando evitar cruzamentos entre linhas por meio de desvios em curva e estrategias visuais.

---

## Demonstracao e Capturas Reais

| Tela Inicial (Desktop) | Partida K3,3 com Curvas | Modal de Regras | Responsivo Mobile (390x844) |
| :---: | :---: | :---: | :---: |
| ![Tela inicial](docs/prints/01_tela_inicial.png) | ![Partida K3,3](docs/prints/02_gameplay.png) | ![Modal de regras](docs/prints/03_recursos.png) | ![Mobile responsivo](docs/prints/04_mobile.png) |

---

## Funcionalidades Reais

- **Grafo Bipartido `K3,3` Interativo:** Tracos coloridos entre os 3 nos inferiores (3 ligacoes por cor, totalizando 9) e os 3 nos superiores cinzas, com validacao de limite e proibicao de cores repetidas no mesmo alvo.
- **Deteccao Geometrica em Tempo Real:** Calculo exato de interseccao entre segmentos (`getLineIntersection`) destacando cada cruzamento com marcador amarelo `#F8C300` e atualizando automaticamente ao criar, remover ou desfazer linhas.
- **Desvios em Curva (Mouse e Toque):** Crie pontos intermediarios segurando `Shift + Clique` no desktop ou ativando o botao **Curvar Linha (Shift)** para contornar nos em telas sensiveis ao toque.
- **Remocao Precisa, Cancelamento e Desfazer:** Remova linhas com `D + Clique` ou botao **Remover Linha (D)**, cancele um traco em andamento com `Esc`, botao direito ou **Cancelar Traco (Esc)**, e restaure jogadas anteriores com **Desfazer Ultima Acao**.
- **Feedback Acessivel e Responsivo:** Canvas `720x480` (`3:2`) com mapeamento exato de coordenadas (`getCanvasCoords` via Pointer Events), barra de status inline (`role="status"`), modal **Controles** com suporte a `Esc` e painel de metricas com **Cruzamentos Ativos**, **Passos**, **Pontos de Controle** e **Tempo de Jogo**.

---

## Identidade Visual

<p align="left">
  <img src="docs/assets/icone_512.png" alt="Icone oficial do Ligando os Pontos" width="128" />
</p>

- **Paleta oficial:** fundo `#23272A`, tabuleiro `#36393F`, cartoes `#2C2F33`, vermelho `#DD342B`, verde `#018743`, azul `#0086C6` e alerta de cruzamento `#F8C300`.
- **Links oficiais:**
  - Aplicacao / Demo standalone: [https://edvan.org/projetos/projeto/ligando-os-pontos/](https://edvan.org/projetos/projeto/ligando-os-pontos/)
  - Pagina do projeto no portfolio: [https://edvan.org/projetos/ligando-os-pontos/](https://edvan.org/projetos/ligando-os-pontos/)
  - Repositorio oficial: [https://github.com/Edvan-Pinheiro/Ligando-os-Pontos](https://github.com/Edvan-Pinheiro/Ligando-os-Pontos)

---

## Estrutura do Repositorio

```text
Ligando-os-Pontos/
├── docs/
│   ├── assets/
│   │   ├── banner_hero_1600x900.png
│   │   ├── icone_512.png
│   │   ├── promo_1x1.png
│   │   └── promo_9x16.png
│   └── prints/
│       ├── 01_tela_inicial.png
│       ├── 02_gameplay.png
│       ├── 03_recursos.png
│       └── 04_mobile.png
├── imgs/
│   ├── banner.png
│   └── logo.png
├── index.html
├── LICENSE
└── README.md
```

---

## Como Executar Localmente

1. Clone este repositorio:

```bash
git clone https://github.com/Edvan-Pinheiro/Ligando-os-Pontos.git
cd Ligando-os-Pontos
```

2. Inicie um servidor estatico local ou abra `index.html` no navegador:

```bash
python3 -m http.server 8000
```

3. Acesse `http://localhost:8000` em desktop ou celular.

---

## Licenca

Distribuido sob a licenca **MIT**. Consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.

---

Desenvolvido por **[Edvan Pinheiro](https://edvan.org)** · [contato@edvan.org](mailto:contato@edvan.org)
