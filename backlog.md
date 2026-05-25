# Backlog de Execução — Desafio Extra de Introdução ao Data Science

> Objetivo: concluir o desafio com máxima aderência aos critérios de avaliação, entregando um projeto funcional, bem documentado, com dataset, código em Python, visualizações e análise exploratória completa. O desafio exige uso de uma base pública Sample Superstore em CSV, tratamento de dados, análise exploratória, gráficos e documentação com identificação, etapas, decisões, insights e guia de execução [cite:1][cite:2].

## Persona de trabalho

- [ ] Assumir postura de **Analista de Dados Júnior com padrão profissional de entrega**.
- [ ] Priorizar clareza, organização, reprodutibilidade e interpretação dos resultados.
- [ ] Escrever código e documentação pensando na banca avaliadora: fácil de executar, fácil de entender e sem erros.

## Critérios de nota máxima

- [ ] Garantir documentação com mais de 800 caracteres para atingir a faixa máxima nesse critério [cite:1].
- [ ] Entregar projeto com Python, fonte de dados carregada e visualizações geradas para atingir a faixa máxima em linguagens e arquivos utilizados [cite:1].
- [ ] Atender integralmente às etapas obrigatórias: importação, tratamento, conversão de tipos, organização das colunas, análise exploratória, gráficos, interpretação e boas práticas de codificação [cite:1].
- [ ] Validar que o projeto abre, executa e não possui falhas críticas, pois submissões corrompidas, incompatíveis ou não executáveis recebem nota zero [cite:1].

## Estrutura de pastas

- [ ] Criar a estrutura abaixo no projeto:

```text
projeto-superstore/
├── data/
│   └── Sample - Superstore.csv
├── notebooks/
│   └── analise_superstore.ipynb
├── outputs/
│   ├── vendas_por_categoria.png
│   ├── lucro_por_subcategoria.png
│   ├── desconto_vs_lucro.png
│   ├── vendas_mensais.png
│   └── heatmap_correlacao.png
├── documentacao.md
├── requirements.txt
└── README.md
```

- [ ] Manter nomes de arquivos simples, sem espaços excessivos e com padrão consistente.
- [ ] Confirmar que todos os arquivos necessários estarão dentro do `.zip` final, com tamanho máximo de 20 MB [cite:1].

## Dataset

- [ ] Baixar a base pública Sample Superstore no Kaggle e salvar em `data/` [cite:2].
- [ ] Confirmar que o arquivo CSV acompanha a entrega final, pois o enunciado exige inclusão do conjunto de dados utilizado [cite:1].
- [ ] Registrar na documentação a fonte do dataset com link.

## Ambiente de desenvolvimento

- [ ] Escolher uma das opções: Jupyter Notebook local, VS Code com notebook, ou Google Colab [cite:1].
- [ ] Criar ambiente virtual, se estiver local:

```bash
python -m venv .venv
```

- [ ] Ativar o ambiente virtual.
- [ ] Instalar bibliotecas mínimas:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

- [ ] Gerar `requirements.txt`:

```bash
pip freeze > requirements.txt
```

## Notebook ou script principal

- [ ] Criar um notebook com seções bem separadas por títulos Markdown.
- [ ] Usar a sequência abaixo como estrutura mínima do arquivo principal:
  - [ ] 1. Importação das bibliotecas.
  - [ ] 2. Carregamento do dataset.
  - [ ] 3. Exploração inicial da estrutura.
  - [ ] 4. Limpeza e tratamento dos dados.
  - [ ] 5. Análise exploratória.
  - [ ] 6. Visualizações.
  - [ ] 7. Insights finais.
  - [ ] 8. Conclusão técnica.

## Importação e compreensão dos dados

- [ ] Importar `pandas`, `numpy`, `matplotlib.pyplot` e `seaborn`.
- [ ] Carregar o CSV com `pd.read_csv()` [cite:1].
- [ ] Exibir as primeiras linhas com `head()`.
- [ ] Verificar quantidade de linhas e colunas com `shape`.
- [ ] Analisar nomes das colunas.
- [ ] Inspecionar tipos de dados com `info()`.
- [ ] Produzir estatísticas iniciais com `describe()`.
- [ ] Registrar, em texto, o que o dataset contém e quais colunas serão mais relevantes.

## Padronização das colunas

- [ ] Padronizar nomes das colunas para snake_case.
- [ ] Remover espaços extras dos nomes.
- [ ] Garantir consistência em nomes como `order_date`, `ship_date`, `sales`, `profit`, `discount`, `category`, `sub_category`, `segment`, `region`, `state`.
- [ ] Documentar essa decisão na análise e na documentação final [cite:1].

## Tratamento de dados

- [ ] Verificar valores nulos com `isnull().sum()` [cite:1].
- [ ] Tratar nulos, se existirem, com regra explícita e justificada.
- [ ] Verificar duplicados com `duplicated().sum()` [cite:1].
- [ ] Remover duplicados, se necessário, e registrar quantos foram removidos.
- [ ] Converter colunas de data para `datetime`, especialmente `order_date` e `ship_date` [cite:1].
- [ ] Garantir que colunas numéricas estejam corretamente tipadas.
- [ ] Criar colunas auxiliares para análise temporal, como:
  - [ ] `order_year`
  - [ ] `order_month`
  - [ ] `order_year_month`
- [ ] Conferir consistência de valores categóricos, como categorias, segmentos e regiões.

## Outliers

- [ ] Identificar possíveis outliers em `sales`, `profit` e `discount` [cite:1].
- [ ] Gerar boxplots para visualizar a dispersão.
- [ ] Definir abordagem: manter, limitar ou apenas sinalizar outliers.
- [ ] Preferir não remover outliers sem justificativa forte, pois podem representar pedidos reais importantes.
- [ ] Explicar claramente a decisão tomada na documentação [cite:1].

## Análise exploratória obrigatória

- [ ] Aplicar filtros, ordenações e agrupamentos com `groupby()` [cite:1].
- [ ] Responder, no próprio notebook, perguntas analíticas objetivas.

### Vendas e lucro por categoria

- [ ] Agrupar por `category`.
- [ ] Calcular soma de `sales`.
- [ ] Calcular soma de `profit`.
- [ ] Interpretar quais categorias vendem mais e quais lucram mais.

### Vendas e lucro por subcategoria

- [ ] Agrupar por `sub_category`.
- [ ] Ordenar por vendas.
- [ ] Ordenar por lucro.
- [ ] Identificar subcategorias com alto faturamento e baixo lucro.
- [ ] Identificar subcategorias com prejuízo.

### Segmento de cliente

- [ ] Agrupar por `segment`.
- [ ] Calcular vendas totais, lucro total e ticket médio.
- [ ] Interpretar qual segmento é mais rentável.

### Região, estado ou cidade

- [ ] Agrupar por `region`.
- [ ] Separar top 10 estados por vendas.
- [ ] Separar top 10 estados por lucro.
- [ ] Identificar locais com vendas altas, mas lucratividade baixa.

### Análise temporal

- [ ] Agrupar por mês ou ano-mês.
- [ ] Avaliar tendência de vendas ao longo do tempo [cite:1].
- [ ] Avaliar tendência de lucro ao longo do tempo.
- [ ] Identificar sazonalidade ou meses de pico.

### Desconto versus lucro

- [ ] Investigar a relação entre `discount` e `profit`, pois esse exemplo é citado diretamente no enunciado [cite:1].
- [ ] Criar análise com dispersão ou média de lucro por faixa de desconto.
- [ ] Verificar se descontos elevados reduzem a rentabilidade.
- [ ] Traduzir o resultado em insight de negócio claro.

## Visualizações obrigatórias

- [ ] Gerar gráficos adequados para representar os dados e apoiar a análise [cite:1].
- [ ] Salvar todos os gráficos na pasta `outputs/`.
- [ ] Padronizar cores, títulos, legendas e rótulos.
- [ ] Garantir legibilidade, sem elementos cortados.

### Lista mínima de gráficos

- [ ] Gráfico de barras: vendas por categoria.
- [ ] Gráfico de barras: lucro por subcategoria.
- [ ] Gráfico de barras horizontal: top 10 estados por vendas.
- [ ] Gráfico de linha: vendas ao longo do tempo.
- [ ] Gráfico de linha: lucro ao longo do tempo.
- [ ] Gráfico de dispersão: desconto versus lucro.
- [ ] Boxplot: distribuição de `sales` ou `profit`.
- [ ] Heatmap de correlação para variáveis numéricas.

## KPIs recomendados

- [ ] Exibir KPIs no notebook ou na documentação:
  - [ ] Vendas totais.
  - [ ] Lucro total.
  - [ ] Quantidade de pedidos.
  - [ ] Ticket médio.
  - [ ] Desconto médio.
  - [ ] Margem de lucro aproximada.

## Insights que fortalecem a avaliação

- [ ] Escrever insights em linguagem de negócio, não apenas descrever números [cite:1].
- [ ] Produzir pelo menos 5 insights relevantes.

### Modelo de formulação de insight

- [ ] Usar a estrutura:
  - [ ] **Achado**: o que foi observado.
  - [ ] **Evidência**: qual gráfico, agrupamento ou métrica sustenta isso.
  - [ ] **Impacto**: por que isso importa para a empresa.

### Exemplos de linhas de raciocínio

- [ ] Categorias com alta receita podem não ser as mais lucrativas.
- [ ] Subcategorias com desconto alto podem gerar lucro baixo ou negativo.
- [ ] Determinadas regiões podem vender muito, mas com margem inferior.
- [ ] Um segmento de cliente pode concentrar maior retorno financeiro.
- [ ] Há períodos sazonais com crescimento ou queda de desempenho.

## Boas práticas de código

- [ ] Organizar o notebook em ordem lógica e sem células soltas [cite:1].
- [ ] Evitar código repetido.
- [ ] Usar nomes de variáveis claros.
- [ ] Inserir comentários curtos apenas quando necessário.
- [ ] Reiniciar o kernel e executar tudo do zero antes de finalizar.
- [ ] Confirmar ausência de erros de execução, pois isso pesa diretamente no critério de desenvolvimento [cite:1].

## Documentação obrigatória

- [ ] Criar `documentacao.md` com mais de 800 caracteres [cite:1].
- [ ] Incluir obrigatoriamente os itens exigidos no edital [cite:1]:
  - [ ] Identificação do projeto e do autor.
  - [ ] Descrição das etapas de desenvolvimento.
  - [ ] Principais decisões tomadas durante o tratamento dos dados.
  - [ ] Principais insights obtidos.
  - [ ] Guia rápido de como executar ou visualizar o projeto.

### Estrutura sugerida da documentação

- [ ] Título do projeto.
- [ ] Nome do autor.
- [ ] Objetivo do trabalho.
- [ ] Fonte dos dados.
- [ ] Ferramentas utilizadas.
- [ ] Etapas do desenvolvimento.
- [ ] Tratamento dos dados.
- [ ] Análises realizadas.
- [ ] Principais insights.
- [ ] Instruções de execução.

## README opcional, mas recomendado

- [ ] Criar `README.md` enxuto com visão geral do projeto.
- [ ] Explicar estrutura de pastas.
- [ ] Mostrar dependências.
- [ ] Explicar como executar o notebook.
- [ ] Informar que os gráficos salvos estão em `outputs/`.

## Dashboard opcional

- [ ] Avaliar se haverá tempo para criar dashboard no Looker Studio, pois ele é opcional e pode agregar valor, mas não substitui as etapas obrigatórias [cite:1].
- [ ] Caso faça dashboard:
  - [ ] incluir KPIs;
  - [ ] incluir filtros por categoria, segmento e período;
  - [ ] manter coerência visual com a análise.
- [ ] Não depender do dashboard para atingir a nota máxima; o núcleo da nota está na execução correta do projeto [cite:1].

## Checklist final antes de compactar

- [ ] Confirmar que o notebook abre normalmente.
- [ ] Confirmar que o CSV está incluído.
- [ ] Confirmar que os gráficos foram gerados e salvos.
- [ ] Confirmar que a documentação está completa e acima de 800 caracteres [cite:1].
- [ ] Confirmar que não há arquivos quebrados ou caminhos absolutos do computador local.
- [ ] Confirmar que o `.zip` contém tudo o que a avaliação exige [cite:1].
- [ ] Confirmar que o tamanho final está abaixo de 20 MB [cite:1].

## Ordem de execução recomendada

- [ ] 1. Baixar dataset.
- [ ] 2. Criar estrutura de pastas.
- [ ] 3. Configurar ambiente e dependências.
- [ ] 4. Implementar leitura e exploração inicial.
- [ ] 5. Realizar limpeza e padronização.
- [ ] 6. Fazer análises com `groupby()` e filtros.
- [ ] 7. Gerar e salvar gráficos.
- [ ] 8. Escrever insights no notebook.
- [ ] 9. Produzir `documentacao.md`.
- [ ] 10. Revisar execução do zero.
- [ ] 11. Compactar tudo em `.zip`.

## Entregáveis mínimos para nota máxima

- [ ] `analise_superstore.ipynb` funcional.
- [ ] Dataset CSV incluído.
- [ ] Pasta `outputs/` com visualizações.
- [ ] `documentacao.md` completo.
- [ ] Projeto organizado, coerente e executável [cite:1].

## Definição de pronto

- [ ] O projeto usa Python, dataset real e gráficos gerados [cite:1].
- [ ] O projeto cumpre todas as etapas técnicas exigidas [cite:1].
- [ ] O projeto apresenta insights claros e interpretação dos resultados [cite:1].
- [ ] A documentação atende integralmente aos itens obrigatórios [cite:1].
- [ ] O material está pronto para ser compactado e enviado sem risco técnico aparente [cite:1].
