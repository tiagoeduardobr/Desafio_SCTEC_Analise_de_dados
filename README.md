# Desafio Extra — Introdução ao Data Science (Sample Superstore)

> [!TIP]
> **Repositório Online:** O código-fonte completo, histórico de commits e documentação também podem ser acessados e acompanhados diretamente no repositório público do GitHub:
> [github.com/tiagoeduardobr/Desafio_SCTEC_Analise_de_dados](https://github.com/tiagoeduardobr/Desafio_SCTEC_Analise_de_dados)

Este repositório contém a resolução do **Desafio Extra** do curso **Introdução ao Data Science (IP 20h A)** do programa **SCTEC**, realizado pelo LAB365 SENAI/SC.


O projeto consiste em uma Análise Exploratória de Dados (AED) em Python utilizando o conjunto de dados de vendas de uma loja de departamentos americana (**Sample Superstore**).

---

## 💻 Estrutura do Repositório

O projeto está estruturado de acordo com as especificações exigidas:

```text
├── data/
│   └── Sample - Superstore.csv      # Arquivo original do dataset
├── notebooks/
│   └── analise_superstore.ipynb     # Notebook principal da análise executada
├── outputs/                         # Gráficos e visualizações geradas
│   ├── boxplot_outliers.png
│   ├── desconto_vs_lucro.png
│   ├── heatmap_correlacao.png
│   ├── lucro_mensal.png
│   ├── lucro_por_subcategoria.png
│   ├── top_10_estados_vendas.png
│   ├── vendas_mensais.png
│   └── vendas_por_categoria.png
├── AGENTS.md                        # Diretrizes e workflows de desenvolvimento
├── documentacao.md                  # Relatório técnico completo e insights (>800 caracteres)
├── pyproject.toml                   # Arquivo de configuração do Poetry
├── poetry.lock                      # Arquivo de trava das versões do Poetry
├── requirements.txt                 # Dependências exportadas para retrocompatibilidade
└── README.md                        # Este arquivo de instruções
```

---

## 🛠️ Tecnologias e Dependências

As principais bibliotecas utilizadas neste projeto são:

* **Python** (>= 3.12)
* **Pandas** e **NumPy** para manipulação e tratamento de dados.
* **Matplotlib** e **Seaborn** para construção dos gráficos personalizados e estéticos.
* **Jupyter** para ambiente interativo.

O gerenciamento de dependências e do ambiente virtual é feito utilizando o **Poetry**.

---

## 🚀 Como Executar o Projeto

Siga os comandos abaixo no terminal da pasta raiz para executar e reproduzir o notebook localmente:

### 1. Instalar as Dependências (Ambiente Virtual)

Para criar o ambiente virtual `.venv` no diretório do projeto e instalar as dependências mapeadas:

```bash
poetry install
```

### 2. Executar o Jupyter Notebook Interativamente

Para iniciar o servidor do Jupyter e navegar pela análise de forma interativa:

```bash
poetry run jupyter notebook notebooks/analise_superstore.ipynb
```

### 3. Rodar o Notebook via Terminal (Opcional)

Se desejar reexecutar todas as células do notebook e salvar os resultados em lote de forma não interativa:

```bash
poetry run jupyter nbconvert --to notebook --execute --inplace notebooks/analise_superstore.ipynb
```

---

## 📊 Visualizações e Resultados

Todos os gráficos criados pela análise automática são exportados em formato `.png` com alta resolução e estão disponíveis no diretório [outputs/](file:///c:/Users/Tiago/Desktop/Estudos_Tiago/Desafio_SCTEC_Analise_de_dados/outputs).
Consulte o arquivo [documentacao.md](file:///c:/Users/Tiago/Desktop/Estudos_Tiago/Desafio_SCTEC_Analise_de_dados/documentacao.md) para ver a análise completa de insights no modelo **Achado -> Evidência -> Impacto**.
