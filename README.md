# 🛒 Análise de Vendas E-commerce com SQL e Python

## 📌 Sobre o Projeto
Este é um projeto de Análise de Dados focado em extrair insights estratégicos de uma base de vendas de e-commerce. O objetivo foi demonstrar a integração entre consultas SQL para extração bruta e a biblioteca Pandas para manipulação, limpeza e geração de indicadores de negócios, culminando em visualizações de dados claras e diretas.

## 🛠️ Tecnologias e Ferramentas Utilizadas
* **Linguagem:** Python
* **Manipulação e Análise:** Pandas
* **Banco de Dados:** SQLite (In-Memory)
* **Visualização:** Matplotlib
* **Ambiente:** Jupyter Notebook / VS Code

## 📊 Principais Etapas e Insights
O notebook documenta o passo a passo da análise exploratória:

1. **Configuração e Carga de Dados:** Leitura de arquivos CSV e integração rápida com um banco SQLite em memória.
2. **Análise via SQL:**
   * Levantamento de faturamento total por produto, categoria e cidade.
   * Cálculo de ticket médio por cliente.
   * Identificação de sazonalidade (Faturamento Mês a Mês).
3. **Tratamento via Pandas:** Correção de inconsistências nos dados geográficos (mapeamento Cidade -> Estado correto) diretamente no DataFrame.
4. **Visualização Estratégica:** Criação de gráficos de barras horizontais limpos para apresentação corporativa.
5. **Indicadores de Retenção:** Identificação da taxa de recorrência (282 clientes com mais de uma compra).

## 🚀 Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone [https://github.com/nathangomesm/analise-vendas-ecommerce.git](https://github.com/nathangomesm/analise-vendas-ecommerce.git)

   # Desafio de Dados — SQL + Python

**Contexto:** Empresa de e-commerce com base de vendas.  
**Objetivo:** Transformar dados brutos em insights de negócio usando SQL e Python.

---

## Dicionário de Dados

| Campo | Descrição |
|---|---|
| `id_venda` | Identificador único da venda |
| `data_venda` | Data em que a venda ocorreu |
| `cliente` | Nome do cliente |
| `produto` | Nome do produto vendido |
| `categoria` | Categoria do produto |
| `quantidade` | Quantidade vendida |
| `preco_unitario` | Preço unitário do produto |
| `vendedor` | Nome do vendedor |
| `cidade` | Cidade da venda |
| `estado` | Estado da venda |

---

## Estrutura do Desafio

```
desafio_15_04_python_SQL/
│
├── desafio_sql_python.ipynb    # Notebook principal
├── vendas_desafio (1).csv      # Base de dados bruta
├── resumo_vendas.csv           # Exportação gerada pelo código
└── faturamento_por_categoria.png  # Gráfico gerado pelo código
```

---

## Setup — Imports e Carregamento dos Dados

```python
import pandas as pd          # Biblioteca principal para manipulação de dados tabulares
import sqlite3               # Módulo nativo do Python para usar banco SQLite
import matplotlib.pyplot as plt    # Para criar gráficos
import matplotlib.ticker as mticker  # Para formatar os eixos dos gráficos (ex: R$)
```

> **Por que essas bibliotecas?**
> - `pandas` → lê CSV, cria DataFrames, faz groupby, exporta arquivos
> - `sqlite3` → cria um banco em memória para rodar SQL puro sem instalar nada
> - `matplotlib` → gera gráficos prontos para apresentação

---

```python
# Configurações de exibição
pd.set_option('display.float_format', lambda x: f'R$ {x:,.2f}')
```
- `pd.set_option(...)` → altera o comportamento padrão do pandas
- `'display.float_format'` → opção que define como números decimais aparecem nas tabelas
- `lambda x: f'R$ {x:,.2f}'` → função anônima: recebe qualquer float `x` e retorna ele formatado
  - `R$` → prefixo fixo de texto
  - `{x:,.2f}` → formata com separador de milhar (`,`) e 2 casas decimais
  - Resultado: `1500.5` vira `R$ 1,500.50`

```python
plt.rcParams['figure.figsize'] = (10, 5)
```
- `plt.rcParams` → dicionário de configurações globais do matplotlib
- `'figure.figsize'` → tamanho padrão de todos os gráficos
- `(10, 5)` → largura 10 polegadas, altura 5 polegadas

```python
plt.rcParams['axes.spines.top'] = False
plt.rcParams['axes.spines.right'] = False
```
- Remove as bordas superior e direita dos gráficos → visual mais limpo e moderno
- `spines` = bordas do gráfico (top, bottom, left, right)

---

```python
df = pd.read_csv('vendas_desafio (1).csv', parse_dates=['data_venda'])
```
- `pd.read_csv(...)` → lê um arquivo CSV e retorna um DataFrame
- `'vendas_desafio (1).csv'` → nome do arquivo (entre aspas porque tem espaço e parênteses)
- `parse_dates=['data_venda']` → instrui o pandas a converter a coluna `data_venda` de texto para `datetime`
  - Sem isso, datas ficam como string e não conseguimos fazer filtros por mês/ano

```python
print(f'Linhas: {df.shape[0]} | Colunas: {df.shape[1]}')
```
- `df.shape` → tupla com `(linhas, colunas)`
- `df.shape[0]` → número de linhas
- `df.shape[1]` → número de colunas
- `f'...'` → f-string: permite inserir variáveis dentro do texto com `{}`

```python
df.head()
```
- Exibe as primeiras 5 linhas do DataFrame
- Útil para validar que os dados foram carregados corretamente

```python
df.info()
```
- Exibe um resumo do DataFrame:
  - Nome de cada coluna
  - Tipo de dado (int, float, object, datetime)
  - Quantidade de valores não-nulos
  - Uso de memória

```python
df.isnull().sum()
```
- `df.isnull()` → cria um DataFrame de `True/False` onde `True` significa valor nulo
- `.sum()` → soma os `True` por coluna (True = 1, False = 0)
- Resultado: quantidade de valores nulos por coluna

---

## Parte 1 — SQL com SQLite em Memória

> **Conceito importante:** SQLite em memória simula um banco de dados real sem precisar instalar PostgreSQL, MySQL ou qualquer servidor. Os dados existem apenas enquanto o notebook está rodando.

```python
conn = sqlite3.connect(':memory:')
```
- `sqlite3.connect(...)` → abre (ou cria) uma conexão com um banco SQLite
- `':memory:'` → parâmetro especial: o banco existe **apenas na RAM**, não salva arquivo no disco
- `conn` → objeto de conexão que usamos para enviar comandos ao banco

```python
df.to_sql('vendas', conn, index=False, if_exists='replace')
```
- `df.to_sql(...)` → carrega o DataFrame inteiro para dentro do banco SQL como uma tabela
- `'vendas'` → nome da tabela que será criada no banco
- `conn` → a conexão que criamos acima (onde o banco está)
- `index=False` → não inclui o índice do pandas como coluna na tabela SQL
- `if_exists='replace'` → se a tabela já existir, apaga e recria
  - Outras opções: `'fail'` (erro), `'append'` (adiciona linhas)

---

```python
def sql(query):
    return pd.read_sql_query(query, conn)
```
- `def sql(query)` → define uma função chamada `sql` que recebe uma string de query como parâmetro
- `pd.read_sql_query(query, conn)` → executa a query SQL na conexão `conn` e retorna um DataFrame
- `return` → a função devolve esse DataFrame para quem a chamou
- **Por que criar essa função?** → Evitar repetir `pd.read_sql_query(...)` em cada célula. Com ela, basta chamar `sql("SELECT ...")` e já temos o resultado formatado como tabela pandas

---

### Q1 — Faturamento total por produto

```sql
SELECT
    produto,
    ROUND(SUM(quantidade * preco_unitario), 2) AS faturamento_total
FROM vendas
GROUP BY produto
ORDER BY faturamento_total DESC
```

| Cláusula | O que faz |
|---|---|
| `SELECT produto` | Traz a coluna produto |
| `SUM(quantidade * preco_unitario)` | Soma o faturamento linha a linha (qtd × preço) |
| `ROUND(..., 2)` | Arredonda para 2 casas decimais |
| `AS faturamento_total` | Renomeia a coluna calculada |
| `GROUP BY produto` | Agrupa os resultados por produto (1 linha por produto) |
| `ORDER BY faturamento_total DESC` | Ordena do maior para o menor faturamento |

---

### Q2 — Faturamento total por categoria

```sql
SELECT
    categoria,
    ROUND(SUM(quantidade * preco_unitario), 2) AS faturamento_total
FROM vendas
GROUP BY categoria
ORDER BY faturamento_total DESC
```

- Mesma lógica da Q1, mas agrupado por `categoria`
- Permite ver qual segmento gera mais receita para a empresa

---

### Q3 — Ticket médio por cliente

> **Ticket médio** = quanto cada cliente gasta em média por compra

```sql
SELECT
    cliente,
    COUNT(id_venda)                                        AS total_compras,
    ROUND(SUM(quantidade * preco_unitario), 2)             AS faturamento_total,
    ROUND(SUM(quantidade * preco_unitario) / COUNT(*), 2)  AS ticket_medio
FROM vendas
GROUP BY cliente
ORDER BY ticket_medio DESC
LIMIT 10
```

| Cláusula | O que faz |
|---|---|
| `COUNT(id_venda)` | Conta quantas vendas o cliente fez |
| `SUM(...) / COUNT(*)` | Faturamento total ÷ número de compras = ticket médio |
| `LIMIT 10` | Retorna apenas os 10 primeiros resultados |

---

### Q4 — Faturamento total por vendedor

```sql
SELECT
    vendedor,
    COUNT(id_venda)                            AS total_vendas,
    ROUND(SUM(quantidade * preco_unitario), 2) AS faturamento_total
FROM vendas
GROUP BY vendedor
ORDER BY faturamento_total DESC
```

- `COUNT(id_venda)` → número de vendas realizadas por cada vendedor
- Permite comparar produtividade entre vendedores (volume vs. valor)

---

### Q5 — Faturamento por mês

```sql
SELECT
    STRFTIME('%Y-%m', data_venda) AS mes,
    COUNT(id_venda)               AS total_vendas,
    ROUND(SUM(quantidade * preco_unitario), 2) AS faturamento_total
FROM vendas
GROUP BY mes
ORDER BY mes
```

- `STRFTIME('%Y-%m', data_venda)` → função de data do SQLite
  - `%Y` → ano com 4 dígitos (ex: 2024)
  - `%m` → mês com 2 dígitos (ex: 03)
  - Resultado: `'2024-03'` → permite agrupar por mês
- `ORDER BY mes` → ordena cronologicamente (crescente)

---

### Q6 — Top 5 produtos mais vendidos (em quantidade)

```sql
SELECT
    produto,
    SUM(quantidade) AS quantidade_total
FROM vendas
GROUP BY produto
ORDER BY quantidade_total DESC
LIMIT 5
```

- Diferente das queries anteriores: aqui ordenamos por **quantidade** vendida, não por faturamento
- Um produto barato mas muito vendido pode aparecer aqui mas não no ranking de faturamento

---

### Q7 — Cidade com maior faturamento

```sql
SELECT
    cidade,
    estado,
    ROUND(SUM(quantidade * preco_unitario), 2) AS faturamento_total
FROM vendas
GROUP BY cidade, estado
ORDER BY faturamento_total DESC
LIMIT 5
```

- `GROUP BY cidade, estado` → agrupamos por **dois campos** porque pode haver cidades com o mesmo nome em estados diferentes (ex: "São Paulo" em SP e SC)

---

### Q8 — Cliente que mais comprou em valor

```sql
SELECT
    cliente,
    COUNT(id_venda)                            AS total_compras,
    ROUND(SUM(quantidade * preco_unitario), 2) AS faturamento_total
FROM vendas
GROUP BY cliente
ORDER BY faturamento_total DESC
LIMIT 5
```

- Identifica os clientes mais valiosos (top 5 em faturamento)
- Útil para estratégias de fidelização e campanhas VIP

---

### Criar tabela `resumo_vendas` no SQLite (DDL)

```python
conn.execute("""
    CREATE TABLE IF NOT EXISTS resumo_vendas AS
    SELECT
        produto,
        categoria,
        SUM(quantidade)                            AS quantidade_total,
        ROUND(SUM(quantidade * preco_unitario), 2) AS faturamento_total
    FROM vendas
    GROUP BY produto, categoria
    ORDER BY faturamento_total DESC
""")
```

- `conn.execute(...)` → executa SQL que **não retorna linhas** (DDL e DML)
  - Diferente de `pd.read_sql_query` que é para `SELECT`
- `CREATE TABLE IF NOT EXISTS` → cria a tabela, mas não dá erro se já existir
- `resumo_vendas AS SELECT ...` → **CTAS** (Create Table As Select): cria a tabela já preenchida com o resultado do SELECT

```python
conn.commit()
```
- Confirma (salva) as alterações feitas na conexão
- Necessário após operações de escrita (CREATE, INSERT, UPDATE, DELETE)

---

## Parte 2 — Python com Pandas

---

### 2.1 — Criar coluna `faturamento`

```python
df['faturamento'] = df['quantidade'] * df['preco_unitario']
```
- `df['faturamento']` → cria uma **nova coluna** no DataFrame chamada `faturamento`
- `df['quantidade'] * df['preco_unitario']` → multiplica coluna por coluna, linha a linha
  - Operação vetorizada: sem loop, pandas processa todas as linhas de uma vez

```python
df[['produto', 'quantidade', 'preco_unitario', 'faturamento']].head()
```
- `df[[...]]` → seleciona um subconjunto de colunas (lista dentro de colchetes duplos)
- `.head()` → exibe as 5 primeiras linhas dessa seleção para validar o cálculo

---

### 2.2 — Faturamento por produto (pandas)

```python
fat_produto = (
    df.groupby('produto')['faturamento']   # Agrupa por produto e seleciona a coluna faturamento
    .sum()                                  # Soma o faturamento de cada produto
    .sort_values(ascending=False)           # Ordena do maior para o menor
    .reset_index()                          # Transforma o índice em coluna normal
    .rename(columns={'faturamento': 'faturamento_total'})  # Renomeia a coluna
)
```

**Linha a linha:**

| Método | O que faz |
|---|---|
| `groupby('produto')` | Agrupa o DataFrame por produto |
| `['faturamento']` | Seleciona apenas a coluna faturamento dentro do grupo |
| `.sum()` | Soma os valores de cada grupo |
| `.sort_values(ascending=False)` | Ordena decrescente (True = crescente) |
| `.reset_index()` | Após o groupby, `produto` vira índice — isso o traz de volta como coluna |
| `.rename(columns={...})` | Renomeia colunas usando um dicionário `{nome_atual: nome_novo}` |

> **Dica de live:** Mostrar o resultado intermediário a cada método para o aluno ver a transformação acontecendo.

---

### 2.3 — Faturamento por categoria

```python
fat_categoria = (
    df.groupby('categoria')['faturamento']
    .sum()
    .sort_values(ascending=False)
    .reset_index()
    .rename(columns={'faturamento': 'faturamento_total'})
)
```

- Mesma estrutura da seção 2.2, mas agrupando por `categoria`
- Resultado: um DataFrame com 1 linha por categoria, ordenado por faturamento

---

### 2.4 — Faturamento por cliente

```python
fat_cliente = (
    df.groupby('cliente')['faturamento']
    .sum()
    .sort_values(ascending=False)
    .reset_index()
    .rename(columns={'faturamento': 'faturamento_total'})
)

fat_cliente.head(10)  # Exibe os 10 clientes com maior faturamento
```

---

### 2.5 — Gráfico: Faturamento por categoria

```python
cores = ['#2563EB', '#16A34A', '#DC2626', '#D97706', '#7C3AED']
```
- Lista de cores em **hexadecimal** para as barras do gráfico
- Cada cor corresponde a uma categoria

```python
fig, ax = plt.subplots()
```
- `plt.subplots()` → cria uma figura (`fig`) e um eixo (`ax`)
- `fig` → o "canvas" completo do gráfico
- `ax` → a área de plotagem onde desenhamos as barras, títulos, etc.
- Usar `ax` diretamente é a forma mais controlada de customizar gráficos

```python
bars = ax.barh(
    fat_categoria['categoria'],      # Eixo Y: nomes das categorias
    fat_categoria['faturamento_total'],  # Eixo X: valores de faturamento
    color=cores[:len(fat_categoria)] # Usa as primeiras N cores da lista
)
```
- `ax.barh(...)` → gráfico de **barras horizontais** (h = horizontal)
  - Melhor para rótulos longos como nomes de categorias
- `cores[:len(fat_categoria)]` → fatia a lista de cores para ter exatamente o mesmo tamanho que o número de categorias

```python
for bar in bars:
    valor = bar.get_width()          # Pega o comprimento da barra (= valor do faturamento)
    ax.text(
        valor + 1000,                # Posição X: um pouco além da barra
        bar.get_y() + bar.get_height() / 2,  # Posição Y: centro vertical da barra
        f'R$ {valor:,.0f}',          # Texto: faturamento formatado sem centavos
        va='center',                 # Alinhamento vertical: centralizado
        fontsize=10                  # Tamanho da fonte do rótulo
    )
```
- Loop que percorre cada barra e adiciona um rótulo de texto com o valor
- `bar.get_width()` → valor numérico da barra (eixo X em gráfico horizontal)
- `bar.get_y()` → posição Y de início da barra
- `bar.get_height()` → altura da barra; dividir por 2 encontra o centro
- `ax.text(x, y, texto, ...)` → insere texto em coordenadas específicas do gráfico

```python
ax.set_title('Faturamento Total por Categoria', fontsize=14, fontweight='bold', pad=15)
```
- `set_title(...)` → define o título do gráfico
- `fontsize=14` → tamanho da fonte
- `fontweight='bold'` → negrito
- `pad=15` → espaçamento entre o título e o gráfico (em pontos)

```python
ax.set_xlabel('Faturamento (R$)')
```
- Rótulo do eixo X

```python
ax.xaxis.set_major_formatter(mticker.FuncFormatter(lambda x, _: f'R$ {x:,.0f}'))
```
- `ax.xaxis.set_major_formatter(...)` → customiza como os valores do eixo X são exibidos
- `mticker.FuncFormatter(...)` → cria um formatador baseado em uma função
- `lambda x, _: f'R$ {x:,.0f}'` → função anônima que formata o número com prefixo `R$` e sem centavos
  - `_` → segundo parâmetro (posição do tick) que não usamos, por isso o underscore

```python
ax.invert_yaxis()
```
- Inverte o eixo Y para a categoria de maior faturamento aparecer **no topo** do gráfico
- Sem isso, matplotlib plotaria de baixo para cima

```python
plt.tight_layout()
```
- Ajusta automaticamente as margens para nenhum elemento ficar cortado

```python
plt.savefig('faturamento_por_categoria.png', dpi=150, bbox_inches='tight')
```
- `savefig(...)` → salva o gráfico como imagem no disco
- `'faturamento_por_categoria.png'` → nome do arquivo de saída
- `dpi=150` → resolução (dots per inch); 150 é boa qualidade para apresentação
- `bbox_inches='tight'` → corta espaços em branco nas bordas da imagem

```python
plt.show()
```
- Renderiza e exibe o gráfico no notebook

---

### 2.6 — Exportar `resumo_vendas.csv`

```python
resumo = (
    df.groupby(['produto', 'categoria'])   # Agrupa por dois campos ao mesmo tempo
    .agg(
        quantidade_total=('quantidade', 'sum'),     # Soma da coluna quantidade → nova col
        faturamento_total=('faturamento', 'sum')    # Soma da coluna faturamento → nova col
    )
    .sort_values('faturamento_total', ascending=False)
    .reset_index()
)
```

- `groupby(['produto', 'categoria'])` → agrupa por **múltiplas colunas** (lista)
- `.agg(...)` → forma avançada de agregar: permite aplicar funções diferentes por coluna e nomear o resultado
  - Sintaxe: `nome_novo=(coluna_original, função_agregadora)`
  - `'sum'`, `'mean'`, `'count'`, `'max'`, `'min'` são funções válidas

```python
resumo['faturamento_total'] = resumo['faturamento_total'].round(2)
```
- `.round(2)` → arredonda todos os valores da coluna para 2 casas decimais
- Substituímos a coluna existente com os valores arredondados

```python
resumo.to_csv('resumo_vendas.csv', index=False)
```
- `to_csv(...)` → exporta o DataFrame para um arquivo CSV
- `'resumo_vendas.csv'` → nome do arquivo de saída
- `index=False` → não inclui o índice do pandas como coluna (evita coluna `0, 1, 2, ...` no CSV)

---

## Parte 3 — Insights de Negócio

```python
top_categoria = fat_categoria.iloc[0]
```
- `fat_categoria` já está ordenado por faturamento (decrescente)
- `.iloc[0]` → seleciona a **primeira linha** pelo índice numérico de posição
- Resultado: uma Series com os dados da categoria com maior faturamento

```python
top_produto_qtd = df.groupby('produto')['quantidade'].sum().idxmax()
```
- `groupby('produto')['quantidade'].sum()` → soma de quantidade por produto
- `.idxmax()` → retorna o **índice** (nome do produto) com o maior valor
  - Diferente de `.max()` que retornaria o valor numérico

```python
top_produto_fat = df.groupby('produto')['faturamento'].sum().idxmax()
```
- Mesmo padrão, mas para faturamento
- Permite comparar: produto mais vendido em quantidade x produto mais lucrativo

```python
top_vendedor = df.groupby('vendedor')['faturamento'].sum().idxmax()
fat_top_vendedor = df.groupby('vendedor')['faturamento'].sum().max()
```
- `.idxmax()` → nome do melhor vendedor
- `.max()` → valor do faturamento do melhor vendedor

```python
df['mes'] = df['data_venda'].dt.to_period('M')
```
- `df['data_venda'].dt` → acessa o **accessor de datas** (funciona porque `data_venda` é datetime)
- `.to_period('M')` → converte cada data para o período mensal correspondente
  - Ex: `2024-03-15` vira `2024-03`
  - Tipo `Period` é ideal para agrupamentos temporais

```python
top_mes = df.groupby('mes')['faturamento'].sum().idxmax()
fat_top_mes = df.groupby('mes')['faturamento'].sum().max()
```
- Identifica o mês com maior faturamento e o valor correspondente

```python
compras_por_cliente = df.groupby('cliente')['id_venda'].count()
clientes_recorrentes = compras_por_cliente[compras_por_cliente > 1]
```
- `count()` → conta o número de compras por cliente
- `compras_por_cliente > 1` → cria uma **máscara booleana**: `True` para clientes com mais de 1 compra
- `compras_por_cliente[...]` → filtra a Series mantendo só os clientes recorrentes

```python
print(f'  Clientes recorrentes:  {len(clientes_recorrentes)} clientes')
```
- `len(clientes_recorrentes)` → conta quantos clientes passaram no filtro

```python
print(clientes_recorrentes.sort_values(ascending=False).to_string())
```
- `.sort_values(ascending=False)` → ordena do mais fiel ao menos fiel
- `.to_string()` → converte a Series inteira para texto sem truncamento
  - Sem `.to_string()`, o pandas limita a exibição e mostra `...` no meio

---

## Resumo: SQL vs Pandas — Equivalências

| Operação | SQL | Pandas |
|---|---|---|
| Agrupar e somar | `GROUP BY + SUM(...)` | `groupby().sum()` |
| Ordenar | `ORDER BY ... DESC` | `.sort_values(ascending=False)` |
| Limitar resultados | `LIMIT N` | `.head(N)` |
| Renomear coluna | `AS novo_nome` | `.rename(columns={...})` |
| Múltiplas funções | `SUM(...), COUNT(...)` | `.agg(col=('orig', 'func'))` |
| Filtrar grupos | `HAVING COUNT(*) > 1` | `series[series > 1]` |
| Extrair mês de data | `STRFTIME('%Y-%m', col)` | `.dt.to_period('M')` |
| Criar tabela | `CREATE TABLE AS SELECT` | `df.to_sql(...)` |
| Exportar CSV | — | `df.to_csv(index=False)` |

---

## Conclusão

| Ponto | Ferramenta | O que aprendemos |
|---|---|---|
| Carregar dados | Python / Pandas | `read_csv` com `parse_dates` |
| Coluna calculada | Python / Pandas | `df['col'] = expressão` |
| Agrupamentos | SQL | `GROUP BY` + `SUM`, `COUNT`, `AVG` |
| Agrupamentos | Python | `groupby().agg()` |
| Ranking | SQL | `ORDER BY ... DESC LIMIT N` |
| Data/tempo | SQL | `STRFTIME('%Y-%m', ...)` |
| Data/tempo | Python | `.dt.to_period('M')` |
| Visualização | Python | `matplotlib` barras horizontais |
| Exportar | Python | `to_csv(index=False)` |
| DDL | SQL | `CREATE TABLE ... AS SELECT` |