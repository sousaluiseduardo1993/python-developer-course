# Desenvolvedor Python

![Python](https://img.shields.io/badge/Python-306998?style=flat&logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter_Notebook-B54B10?style=flat&logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)

Exercícios e projetos em Python organizados em seis módulos. O percurso começa com decisões e laços de repetição, passa pela criação de funções e classes e chega à automação de tarefas e à análise de dados.

## Conteúdo do curso

| Módulo | Conteúdo |
| --- | --- |
| [01 · Lógica de programação](./parte01_logica_de_programacao/) | Operadores booleanos, expressões condicionais, `match`, laços de repetição e tratamento de exceções. |
| [02 · Coleções](./parte02_colections/) | Listas, tuplas e dicionários. Busca, ordenação, inclusão e exclusão de itens, gravação de arquivos e uso de JSON. |
| [03 · Funções](./parte03_funcoes/) | Parâmetros, argumentos, retorno de valores, módulos, geradores com `yield`, recursão, `lambda` e `map`. |
| [04 · Orientação a objetos](./parte04_orientacao_a_objetos/) | Classes, encapsulamento, herança, interfaces, associação, composição, agregação, métodos especiais e `dataclasses`. |
| [05 · Dependências e automação](./parte05_dependencias/) | Tradução de textos com Translate, geração de piadas com PyJokes e automação de ações de teclado e mouse com PyAutoGUI. |
| [06 · Análise de dados](./parte06_analise_de_dados/) | Leitura de CSV, tratamento de valores ausentes, agrupamentos com pandas e histogramas interativos com Plotly em Jupyter Notebook. |

## Atividades práticas

A pasta [Atividades](./atividades/) reúne desafios dos três primeiros módulos.

- [Cálculo do IMC](./atividades/parte01/atv_01.py) — entrada de dados e operações aritméticas.
- [Peso em diferentes astros](./atividades/parte03/atv01/) — funções e módulos para calcular o peso de acordo com a gravidade.
- [Sequência de Fibonacci](./atividades/parte03/atv02/main.py) — geração de uma sequência numérica com funções.

## Análise de cancelamentos

[Como a taxa de cancelamento varia conforme a duração do contrato?](./parte06_analise_de_dados/02_analise_cancelamentos.ipynb)

O notebook usa a base `cancelamentos.csv` para comparar contratos de diferentes durações. A análise remove registros incompletos, calcula a proporção de cancelamentos por grupo e usa histogramas para comparar os perfis de clientes que cancelaram e dos que permaneceram.

## Organização do repositório

```text
Desenvolvedor Python
├── atividades/
├── parte01_logica_de_programacao/
├── parte02_colections/
├── parte03_funcoes/
├── parte04_orientacao_a_objetos/
├── parte05_dependencias/
└── parte06_analise_de_dados/
```
