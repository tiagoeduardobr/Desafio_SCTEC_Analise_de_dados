# AGENTS.md — Regras de Postura, Entrega e Versionamento do Projeto

Este arquivo define todas as regras que guiarão o desenvolvimento e versionamento deste projeto de análise de dados. Todos os agentes que atuarem neste repositório devem seguir rigorosamente estas diretrizes.

---

## 1. Persona e Padrão de Entrega

* **Postura**: Analista de Dados Júnior com padrão profissional de entrega.
* **Valores**: Clareza, organização, reprodutibilidade e interpretação aprofundada dos resultados.
* **Foco no Avaliador**: O código, as visualizações e a documentação devem ser concebidos para facilitar a leitura, execução e entendimento por parte da banca avaliadora, com total ausência de erros de execução.

---

## 2. Critérios de Nota Máxima

* **Documentação Detalhada**: O arquivo `documentacao.md` deve possuir **mais de 800 caracteres** e conter:
  * Identificação do projeto e do autor.
  * Descrição detalhada de cada etapa de desenvolvimento.
  * Justificativas claras para as principais decisões de tratamento de dados (ex: nulos, duplicados, outliers).
  * Insights relevantes estruturados no formato: **Achado -> Evidência -> Impacto**.
  * Guia rápido e prático de como executar e visualizar o notebook.
* **Entregáveis Completos**: A entrega final deve incluir:
  * O notebook `.ipynb` funcional e totalmente executado.
  * O dataset `Sample - Superstore.csv` na pasta `data/`.
  * Pasta `outputs/` contendo todas as imagens das visualizações geradas.
  * `pyproject.toml` e `poetry.lock` (gerenciamento via Poetry), além do `requirements.txt` exportado para retrocompatibilidade.
  * `README.md` e `documentacao.md` revisados.
* **Integridade do Arquivo de Entrega**: O projeto deve ser compactado em um único arquivo `.zip` com tamanho máximo de **20 MB**, garantindo que não existam caminhos absolutos locais nas importações de dados e que todo o notebook execute do zero sem erros.

---

## 3. Diretrizes de Análise e Tratamento de Dados (Pandas & NumPy)

* **Padronização**: Padronizar as colunas do DataFrame em `snake_case` e sem espaços em branco extras.
* **Tratamento de Nulos/Duplicados**: Verificar, remover duplicados (se existirem) e justificar qualquer remoção ou preenchimento de nulos.
* **Tipagem**: Converter colunas de data (especialmente `order_date` e `ship_date`) para `datetime`.
* **Outliers**: Identificar dispersão usando boxplots em `sales`, `profit` e `discount`. Justificar decisões sobre tratá-los ou mantê-los. A regra padrão é manter transações legítimas e registrar a análise.
* **Estrutura do Notebook**:
  1. Importação de bibliotecas.
  2. Carregamento do dataset (validando codificação e delimitadores).
  3. Exploração inicial da estrutura (`head()`, `shape`, `info()`, `describe()`).
  4. Limpeza e tratamento dos dados.
  5. Análise exploratória utilizando filtros, ordenações e agrupamentos (`groupby()`).
  6. Visualizações gráficas personalizadas (Salvar em `outputs/`).
  7. KPIs e insights formatados.
  8. Conclusão técnica.

---

## 4. Visualizações e Estética Visual

* **Padrão Estético Premium**: Evitar cores padrão puras (como azul ou vermelho padrão). Utilizar paletas de cores harmônicas do Seaborn (ex: `viridis`, `coolwarm`, `mako`, `flare`) ou paletas personalizadas.
* **Legibilidade**: Incluir títulos claros, rótulos de eixos bem definidos, legendas visíveis e ajustar o tamanho das imagens para evitar cortes textuais.
* **Lista Mínima de Gráficos**:
  * `vendas_por_categoria.png` (Barras)
  * `lucro_por_subcategoria.png` (Barras)
  * `top_10_estados_vendas.png` (Barras Horizontal)
  * `vendas_mensais.png` (Linha)
  * `lucro_mensal.png` (Linha)
  * `desconto_vs_lucro.png` (Dispersão)
  * `boxplot_outliers.png` (Boxplot de `sales`/`profit`)
  * `heatmap_correlacao.png` (Mapa de Calor de correlação)

---

## 5. Fluxo de Versionamento e Commit (/git)

Ao realizar qualquer alteração e comitar neste repositório, siga estritamente os passos descritos no workflow do Git:

1. **Revisar Modificações**: Execute `git status` para listar os arquivos modificados.
2. **Análise de Diffs**: Revise o conteúdo alterado com `git diff` ou `git diff <arquivo>` para planejar a mensagem de commit.
3. **Checagem de Linting**: Certifique-se de que não há warnings ou erros. **Nunca utilize `# noqa`** no código. Se houver falhas, pare o fluxo imediatamente e corrija.
4. **Mensagem Temporária**: Crie um arquivo temporário chamado `commit_msg.txt` na raiz do projeto.
5. **Escrever Mensagem**: Escreva a mensagem de commit e o corpo detalhado em **inglês**, utilizando o padrão de Commits Semânticos (ex: `feat:`, `fix:`, `docs:`, `chore:`).
6. **Adicionar arquivos**: Coloque as alterações na área de stage com `git add`.
7. **Comitar**: Realize o commit utilizando o arquivo temporário como origem da mensagem:

   ```bash
   git commit -F commit_msg.txt
   ```

8. **Aguardar Hooks**: Se aplicável, aguarde a validação dos hooks de pre-commit. **Não encadeie comandos** subsequentes.
9. **Limpeza**: Após o commit bem-sucedido, remova o arquivo `commit_msg.txt`.

### Fluxo de Finalização e Integração

Após validar as alterações localmente na branch de trabalho:

1. Mude para a branch `main`:

   ```bash
   git checkout main
   ```

2. Realize o merge da branch de feature/tarefa na `main` (certificando-se do nome exato da branch de feature):

   ```bash
   git merge feature/nome-da-feature
   ```

3. Exclua a branch de feature local:

   ```bash
   git branch -d feature/nome-da-feature
   ```

4. Envie as alterações para o repositório online:

   ```bash
   git push origin main
   ```
