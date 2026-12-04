# risco-performance-carteira
Monitoramento de risco e performance de carteiras de investimento com cálculo de métricas em Python (retorno, volatilidade, drawdown e VaR) e visualização interativa no Power BI.
# Monitoramento de Risco e Performance de Carteira (Python + Power BI)

Projeto prático de análise financeira focado no cálculo de métricas de risco e retorno de carteiras de investimento em **Python** e na apresentação visual interativa em **Power BI**.

## 🎯 Objetivo do Projeto

Estruturar um fluxo de dados reprodutível entre Python e Power BI para acompanhar:
- A evolução da cota acumulada da carteira (base `1,00`).
- A profundidade e duração das quedas em relação ao pico histórico (*Drawdown* e *Maximum Drawdown*).
- Indicadores consolidados de risco e retorno, incluindo volatilidade e *Value at Risk* (VaR histórico a 95%).

---

## 🛠️ Arquitetura e Ferramentas

- **Python (`pandas`, `numpy`):** processamento da série temporal, cálculo de retornos diários, cota acumulada, *drawdown*, desvio padrão/volatilidade e VaR histórico de 95%, gerando os *DataFrames* analíticos (`df_risco_diario` e `df_resumo`).
- **Power BI:** importação dos dados tratados, configuração de tipos numéricos/localidade, construção de cartões de KPI, gráficos temporais, segmentações e tabela resumo.

---

## 📊 Indicadores e Estrutura do Painel

### 1. Série Diária (`df_risco_diario`)
- **Data:** linha temporal da série analisada.
- **Retorno Diário:** variação percentual diária da carteira.
- **Cota Acumulada:** evolução acumulada a partir da base `1,00`.
- **Drawdown:** distância percentual da cota atual em relação ao máximo histórico acumulado até a data.

### 2. Resumo Consolidado (`df_resumo`)
- **Retorno Acumulado (%)**
- **Volatilidade Anual (%)**
- **Maximum Drawdown (%)**
- **VaR Diário 95% (%)**

### 3. Elementos Visuais no Power BI
- **Cartões de KPI:** destaque para *Maximum Drawdown*, *Desvio padrão* e *Valor final da cota*.
- **Evolução da Cota Acumulada (Base 1,00):** gráfico de linha com linha de tendência para leitura da trajetória ao longo do período.
- **Drawdown:** gráfico de área para visualizar os períodos de estresse e recuperação.
- **Tabela Resumo:** consolidação dos principais indicadores calculados em Python.
- **Filtros:** segmentações para exploração do período analisado.

---
