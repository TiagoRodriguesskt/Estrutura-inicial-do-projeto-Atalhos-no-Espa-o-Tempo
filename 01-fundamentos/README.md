# Ano 1 (dez/2026 – nov/2027): Fundamentos

O Ano 1 não é pesquisa ainda: é preparar o terreno. O objetivo é treinar, em versão
pequena, as quatro habilidades de quem pesquisa: **ler** um texto técnico,
**anotar** com as próprias palavras, **reproduzir** um resultado (cálculo ou
simulação) e **explicar** o que foi feito.

## As três trilhas

- **Matemática:** cálculo (derivada e integral), álgebra linear e equações diferenciais.
- **Física:** mecânica de Newton, energia, gravitação, noções de eletromagnetismo e relatividade restrita.
- **Python:** transformar a matemática em código.

## Livros do ano

| # | Livro | Autor / fonte | Trilha | Quando |
|---|---|---|---|---|
| 1 | Cálculo, Volume 1 (em português) | OpenStax | Matemática | T1–T2 |
| 2 | Física Universitária (apostila/notas em português) | IFUSP | Física | T1–T3 |
| 3 | Python para Matemática | Pedro H. A. Konzen | Python | T1 |
| 4 | Cálculo Numérico com Python | Buriol | Python | T1–T2 |
| 5 | Matrizes, Vetores e Geometria Analítica / Introdução à Álgebra Linear | Reginaldo J. Santos (UFMG) | Matemática | T2 |
| 6 | Introdução às Equações Diferenciais Ordinárias | Reginaldo J. Santos (UFMG) | Matemática | T3 |
| 7 | Matemática Numérica II (cap. 4) | Pedro H. A. Konzen | Python | T3 |
| 8 | Apostila de Relatividade Restrita | USP | Física | T4 |

## Cronograma

| Trimestre | Matemática | Física | Python |
|---|---|---|---|
| **T1** (dez–fev) | OpenStax Cálculo, caps. 1–4 (limites e derivadas) | Cinemática e leis de Newton | Konzen *Python para Matemática*; Buriol caps. 1–2 |
| **T2** (mar–mai) | Integrais; várias variáveis; álgebra linear | Energia e momento | Buriol caps. 5–8 |
| **T3** (jun–ago) | Equações diferenciais | Gravitação, oscilações, eletromagnetismo básico | Konzen *Mat. Numérica II*, cap. 4 → **Projeto 1** |
| **T4** (set–nov) | Revisão | Relatividade restrita | **Projeto 2** |

## Projetos em Python

- **Projeto 1 (T3):** integrador de órbitas newtonianas (um planeta em volta do Sol).
- **Projeto 2 (T4):** diagramas de Minkowski (cones de luz, dilatação do tempo).

Os dois ficam em `script-do-livro/` e usam o ambiente `uv` da raiz do projeto.

## Rotina semanal (6 a 8 h)

| Dia | O quê | Tempo |
|---|---|---|
| 2 dias | Matemática (ler + exercícios no papel) | 1h30 cada |
| 1 dia | Física (ler + exercícios) | 1h30 |
| 1 dia | Python (programar o que estudou) | 1h30 |
| Fim de semana | Revisar e escrever 5 linhas em `notas-livros/` | 30 min |

Constância vale mais que volume.

## O que não precisa fazer neste ano

- Relatividade geral ou tensores.
- Ler os artigos dos outros anos.
- Terminar todos os livros: o que importa é o marco abaixo.

## Marco para avançar

Em novembro de 2027:

1. Projetos 1 e 2 no GitHub, rodando, sabendo explicar cada linha.
2. Saber explicar com as próprias palavras por que nada viaja mais rápido que a luz.

## Pastas

- `artigos/`: um artigo por pasta, cada um com `README.md`, `fichamento.tex`, `referencia.bib` e `codigo/` (a simulação do artigo)
- `script-do-livro/`: projetos em Python que vêm dos livros-texto do ano
- `notas-livros/`: resumos e exercícios dos livros-texto

## Artigos deste ano

- [`1988-morris-thorne`](artigos/1988-morris-thorne/)
