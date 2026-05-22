# 📊 Análise Estratégica de Vendas E-commerce (SQL + Python)

> **Transformando dados operacionais brutos em inteligência de negócios e indicadores de performance.**

## 📌 Visão Geral do Projeto

Este projeto consiste na construção de um pipeline analítico ponta a ponta para uma base de dados de e-commerce. O objetivo principal foi simular um ambiente real de negócios, onde dados transacionais precisam ser extraídos, higienizados e transformados em métricas acionáveis (KPIs) para suportar a tomada de decisão das equipes de vendas e marketing.

Para garantir performance e flexibilidade, a arquitetura da análise mesclou **consultas em SQL** (via banco de dados em memória) para agregações de alto volume, com a biblioteca **Pandas** para manipulação avançada e tratamento de inconsistências geográficas.

## 🏗️ Arquitetura e Tecnologias

A solução foi estruturada para ser rápida, reprodutível e independente de servidores externos:

* **Linguagem:** Python 3.x
* **Banco de Dados (In-Memory):** SQLite3 (Módulo nativo para simulação de queries DDL/DML)
* **Manipulação e ETL:** Pandas
* **Visualização de Dados:** Matplotlib
* **Ambiente de Desenvolvimento:** Jupyter Notebook / VS Code

## 📁 Estrutura do Repositório

```text
├── analise_ecommerce_sql_py.ipynb   # Notebook contendo o pipeline de dados (ETL, EDA e Visualização)
├── vendas_desafio.csv               # Base de dados original (Inputs)
├── resumo_vendas.csv                # Tabela sumarizada exportada (Outputs)
├── faturamento_por_categoria.png    # Exportação em alta resolução do gráfico principal
└── README.md                        # Documentação do projeto

## 🚀 Como Executar o Projeto Localmente

1. Clone este repositório:
   ```bash
   git clone [https://github.com/nathangomesm/analise-vendas-ecommerce.git](https://github.com/nathangomesm/analise-vendas-ecommerce.git)

1. Clone este repositório:
   ```bash
    python -m venv .venv
    source .venv/bin/activate  # No Windows use: .venv\Scripts\activate
   
   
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
analise_ecommerce_sql_py.ipynb/
│
├── desafio_sql_python.ipynb    # Notebook principal
├── vendas_desafio (1).csv      # Base de dados bruta
├── resumo_vendas.csv           # Exportação gerada pelo código
└── faturamento_por_categoria.png  # Gráfico gerado pelo código
```

```text
├── analise_ecommerce_sql_py.ipynb   # Notebook contendo o pipeline de dados (ETL, EDA e Visualização)
├── vendas_desafio.csv               # Base de dados original (Inputs)
├── resumo_vendas.csv                # Tabela sumarizada exportada (Outputs)
├── faturamento_por_categoria.png    # Exportação em alta resolução do gráfico principal
└── README.md                        # Documentação do projeto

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

## Insights do Negócio & KPIs Principais

Abaixo estão consolidados os principais indicadores de performance (KPIs) extraídos da base de dados através do pipeline analítico, associados ao seu respectivo impacto estratégico:

| Indicador / KPI | Resultado Encontrado | Insight / Impacto Estratégico |
| :--- | :--- | :--- |
| **Top Categoria (Receita)** | Eletrônicos (`R$ 11.741.663,09`) | Representa o *core business* da operação, concentrando a maior parte do faturamento da plataforma. |
| **Top Produto (Faturamento)** | Notebook (`R$ 8.290.852,39`) | Produto de maior ticket médio; item crítico para a saúde financeira e margem de receita. |
| **Top Produto (Volume)** | Monitor (`2.613 unidades`) | Apresenta a maior penetração de mercado; ideal para campanhas de *cross-selling* (vendas casadas). |
| **Performance Comercial** | Ana (`R$ 3.544.588,45`) | Liderança de vendas com distribuição equilibrada no time (média geral de R$ 3.4M por vendedor). |
| **Pico de Sazonalidade** | Abril/2024 (`R$ 1.571.459,42`) | Período de maior atividade operacional, servindo como benchmark para planejamento de estoque. |
| **Retenção e LTV** | 282 Clientes Recorrentes | Base de clientes fiéis mapeada; oportunidade para ativação de programas de fidelidade e CRM. |

---

## Visualização dos Resultados

O mapeamento do faturamento por categoria foi exportado em alta resolução para suportar apresentações executivas e relatórios de desempenho:

![Faturamento Total por Categoria](faturamento_por_categoria.png)
*(Gráfico de barras horizontais gerado via Matplotlib com remoção de spined-borders para um visual clean e moderno).*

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