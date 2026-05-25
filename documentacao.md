# Documentação Técnica — Desafio Extra de Introdução ao Data Science

## 1. Identificação do Projeto e do Autor

* **Projeto:** Análise Exploratória de Dados — Sample Superstore
* **Autor:** Tiago
* **Curso:** Introdução ao Data Science (Desafio Extra)
* **Postura de Trabalho:** Analista de Dados Júnior (Padrão Profissional de Entrega)
* **Instituição de Ensino:** LAB365 SENAI/SC
* **Data:** Maio de 2026

---

## 2. Objetivo da Análise

O objetivo deste projeto é realizar uma Análise Exploratória de Dados (AED) detalhada a partir do conjunto de dados público **Sample Superstore**, que engloba transações comerciais de uma grande rede de varejo nos Estados Unidos de 2014 a 2017. A meta é analisar padrões de vendas, lucratividade geral e setorial, comportamento de segmentos de clientes, dinâmicas regionais e, principalmente, o impacto direto de descontos promocionais na lucratividade operacional.

---

## 3. Descrição Detalhada das Etapas de Desenvolvimento

O desenvolvimento do projeto seguiu rigorosamente uma metodologia de Ciência de Dados estruturada em fases:

1. **Configuração do Ambiente Virtual:** Utilização do gerenciador **Poetry** para isolar dependências (Pandas, Numpy, Matplotlib, Seaborn, Jupyter/nbconvert).
2. **Exploração Estrutural Inicial:** Carregamento dos dados com codificação `latin1` e inspeção do tamanho (`shape`), tipos de dados (`.info()`) e estatísticas básicas (`.describe()`).
3. **Limpeza e Padronização:**
   * Conversão dos nomes das colunas de CamelCase com espaços para `snake_case`.
   * Conversão de tipos de dados textuais de datas para `datetime`.
   * Criação de colunas temporais adicionais (`order_year`, `order_month`, `order_year_month`).
   * Verificação sistemática de valores nulos e duplicados.
4. **Análise de Outliers:** Construção de gráficos Boxplot para avaliar valores aberrantes nos campos de vendas, lucro e desconto.
5. **Agrupamento e Agregação de Dados (`groupby()`):** Análises multidimensionais por categoria, subcategoria, segmento, regiões geográficas, tempo (cronológico) e níveis de desconto.
6. **Visualização Gráfica:** Criação de 8 visualizações estatísticas refinadas e salvas na pasta `outputs/`.
7. **Formulação de Insights:** Geração de análises com foco de negócios seguindo a metodologia estruturada.

---

## 4. Principais Decisões no Tratamento de Dados

* **Codificação de Leitura:** O arquivo CSV original gerava erro de codificação UTF-8 na leitura do caractere `ö` (byte `0xf6` na palavra *Office* ou nomes de produtos). A leitura foi contornada especificando o parâmetro `encoding='latin1'` no Pandas.
* **Valores Nulos e Duplicados:** A base de dados não continha valores nulos em nenhuma de suas 9.994 linhas e 21 colunas originais, e nenhuma linha duplicada integralmente foi identificada. Assim, nenhuma linha foi removida.
* **Padronização das Colunas:** Todos os nomes de colunas contendo espaços e hifens foram transformados para o padrão `snake_case` (ex: `Order Date` -> `order_date`, `Sub-Category` -> `sub_category`). Isso garante maior agilidade de digitação no Python e evita erros de sintaxe de colunas como atributos.
* **Abordagem de Outliers:** Identificamos transações com faturamento altíssimo e lucros extremamente positivos ou negativos. A decisão tomada foi **manter a integridade de todos os registros**. Excluí-los mascararia transações corporativas genuínas de alto volume (B2B), as quais são fundamentais para entender o faturamento global da empresa. Os prejuízos elevados, por sua vez, revelam ineficiências reais de precificação e logística a serem tratadas pelo negócio.

---

## 5. Insights de Negócio Estruturados

Abaixo estão descritos os 5 principais insights extraídos dos dados, estruturados na metodologia **Achado -> Evidência -> Impacto**:

### Insight 1: Concessão de Descontos Elevados Destrói a Margem de Lucro

* **Achado:** Descontos acima de 20% tornam as transações sistematicamente deficitárias (geradoras de prejuízo).
* **Evidência:** O gráfico de dispersão [desconto_vs_lucro.png](file:///c:/Users/Tiago/Desktop/Estudos_Tiago/Desafio_SCTEC_Analise_de_dados/outputs/desconto_vs_lucro.png) e o agrupamento revelam que descontos de 50% geram perda média de -$300 por transação, e descontos de 80% geram perda média de -$400 por transação.
* **Impacto:** A força de vendas está abusando de descontos para fechar vendas rápidas, diminuindo drasticamente o caixa da empresa. É urgente implementar limites rígidos de alçada para descontos (teto de 10% a 20%).

### Insight 2: Ineficiência Crítica na Subcategoria de Mesas (Tables)

* **Achado:** A subcategoria de **Mesas (Tables)** possui vendas expressivas, mas acumula um prejuízo severo.
* **Evidência:** O gráfico [lucro_por_subcategoria.png](file:///c:/Users/Tiago/Desktop/Estudos_Tiago/Desafio_SCTEC_Analise_de_dados/outputs/lucro_por_subcategoria.png) mostra que `Tables` faturou $206.965,54 mas resultou em um prejuízo acumulado de -$17.725,48.
* **Impacto:** Quanto mais a empresa vende mesas no modelo comercial atual, maior é o rombo operacional. Há necessidade imediata de renegociar custos com fornecedores ou elevar os preços finais desses produtos.

### Insight 3: Alta Rentabilidade do Segmento de Tecnologia

* **Achado:** A categoria **Tecnologia (Technology)** é o motor mais eficiente de lucros da empresa.
* **Evidência:** A tabela de categoria indica que Tecnologia obteve lucro acumulado de $145.454,94, resultando em uma margem de lucro de 17,4% (contra apenas $18.451,27 e margem de 2,4% para Móveis/Furniture).
* **Impacto:** Campanhas de marketing e incentivos de vendas devem priorizar o portfólio tecnológico para obter melhor aproveitamento do capital investido.

### Insight 4: Elevada Concentração Geográfica

* **Achado:** Mais de 35% de todo o faturamento da Superstore concentra-se em apenas dois estados: Califórnia e Nova York.
* **Evidência:** O gráfico de barras horizontal [top_10_estados_vendas.png](file:///c:/Users/Tiago/Desktop/Estudos_Tiago/Desafio_SCTEC_Analise_de_dados/outputs/top_10_estados_vendas.png) coloca a Califórnia ($457.687,63) e Nova York ($310.876,27) muito acima dos demais estados.
* **Impacto:** A operação depende fortemente dessas duas praças geográficas. Mudanças tributárias locais ou concorrência agressiva nessas regiões representam risco sistêmico. Recomenda-se expandir a atuação em estados promissores como Texas e Washington.

### Insight 5: Ciclo de Sazonalidade Cronológica

* **Achado:** O último trimestre do ano (Q4) concentra o maior pico histórico de vendas e lucro operacional.
* **Evidência:** Os gráficos temporais de linha [vendas_mensais.png](file:///c:/Users/Tiago/Desktop/Estudos_Tiago/Desafio_SCTEC_Analise_de_dados/outputs/vendas_mensais.png) e [lucro_mensal.png](file:///c:/Users/Tiago/Desktop/Estudos_Tiago/Desafio_SCTEC_Analise_de_dados/outputs/lucro_mensal.png) demonstram picos acentuados e repetidos nos meses de setembro, novembro e dezembro.
* **Impacto:** O planejamento de estoque e capacidade logística deve ser dimensionado anualmente para esse período crítico de pico de vendas para evitar falta de produtos (ruptura) ou perda de eficiência na entrega.

---

## 6. Guia Rápido de Execução e Visualização do Projeto

Siga o passo a passo abaixo para reproduzir e executar todo o projeto em sua máquina local:

### Pré-requisitos

* Ter o Python (versão >= 3.12) e o **Poetry** instalados globalmente.

### Passos de Execução

1. Abra o terminal na pasta raiz do projeto.
2. Certifique-se de que as pastas `data/`, `notebooks/` e `outputs/` estão estruturadas.
3. Instale as dependências declaradas e crie o ambiente virtual rodando:

   ```bash
   poetry install
   ```

4. Para abrir o notebook interativamente, execute:

   ```bash
   poetry run jupyter notebook notebooks/analise_superstore.ipynb
   ```

5. Caso queira reexecutar o notebook inteiro de forma automática via terminal, salvando os outputs inline, execute:

   ```bash
   poetry run jupyter nbconvert --to notebook --execute --inplace notebooks/analise_superstore.ipynb
   ```

6. Os gráficos gerados são salvos automaticamente na pasta `outputs/`.
