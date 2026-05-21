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