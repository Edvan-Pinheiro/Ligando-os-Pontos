# Ligando os Pontos

<p align="left">
  <img src="https://img.shields.io/badge/Linguagem-HTML-0088FF?style=flat-square" alt="Linguagem HTML" />
  <img src="https://img.shields.io/badge/Licenca-MIT-0D1117?style=flat-square" alt="Licenca MIT" />
  <img src="https://img.shields.io/badge/Release-v1.0.0-0088FF?style=flat-square" alt="Release v1.0.0" />
  <a href="https://edvan.org/projetos/projeto/ligando-pontos/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Demo-Online-0D1117?style=flat-square" alt="Demonstracao ao Vivo" /></a>
</p>

Jogo de logica em HTML5 Canvas 2D baseado no classico problema matematico das tres casas e tres utilidades (grafo K3,3 nao-planar), desafiando o jogador a conectar os pontos sem cruzar nenhuma linha.

---

## Funcionalidades

- Deteccao geometrica de interseccao de segmentos (`getLineIntersection`) em tempo real no Canvas 2D.
- Criacao de pontos de controle intermediarios (`Shift + Clique`) para tracar curvas e desvios.
- Remocao rapida de conexoes (`D + Clique`) e historico de desfazer jogadas.
- Interface direta e responsiva em arquivo principal `index.html` com artes em `imgs/`.

---

## Tecnologias

| Tecnologia | Papel no Projeto |
| :--- | :--- |
| **HTML5 Canvas 2D** | Desenho interativo de vertices, arestas e pontos de controle |
| **JavaScript** | Geometria computacional e validacao de cruzamento de retas |
| **CSS3** | Layout limpo e visual de alto contraste |

---

## Estrutura do Projeto

```text
Ligando-os-Pontos/
├── imgs/
│   ├── banner.png
│   └── logo.png
├── index.html
├── LICENSE
└── README.md
```

---

## Como Executar Localmente

1. Clone o repositorio ou baixe o pacote ZIP da Release `v1.0.0`:

```bash
git clone https://github.com/Edvan-Pinheiro/Ligando-os-Pontos.git
cd Ligando-os-Pontos
```

2. Abra o arquivo `index.html` diretamente no navegador ou inicie um servidor HTTP local:

```bash
python3 -m http.server 8000
```

3. Acesse `http://localhost:8000` no navegador.

---

## Demonstracao ao Vivo

- **Aplicacao / Demo:** [https://edvan.org/projetos/projeto/ligando-pontos/](https://edvan.org/projetos/projeto/ligando-pontos/)
- **Pagina do Projeto:** [https://edvan.org/projetos/ligando-os-pontos/](https://edvan.org/projetos/ligando-os-pontos/)
- **Portfolio Oficial:** [edvan.org](https://edvan.org)

---

## Licenca

Distribuido sob a licenca **MIT**. Consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.

---

Desenvolvido por **[Edvan Pinheiro](https://edvan.org)** · [oi.edvan.org](https://oi.edvan.org) · [contato@edvan.org](mailto:contato@edvan.org)
