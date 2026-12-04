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

import numpy as np
import pandas as pd

# 1. Criar dados de exemplo (252 dias úteis)
np.random.seed(42)
datas = pd.bdate_range(start="2025-01-01", periods=252)
retornos = np.random.normal(loc=0.0005, scale=0.012, size=252)

# 2. Montar uma tabela (DataFrame) com evolução acumulada e drawdown
cota = (1 + pd.Series(retornos, index=datas)).cumprod()
pico = cota.cummax()
drawdown = (cota - pico) / pico

df_risco_diario = pd.DataFrame({
    "Data": datas,
    "Retorno_Diario": retornos,
    "Cota_Acumulada": cota.values,
    "Drawdown": drawdown.values,
})

# 3. Tabela resumo com os indicadores principais
df_resumo = pd.DataFrame({
    "Indicador": [
        "Retorno Acumulado (%)",
        "Volatilidade Anual (%)",
        "Maximum Drawdown (%)",
        "VaR Diário 95% (%)",
    ],
    "Valor": [
        round((cota.iloc[-1] - 1) * 100, 2),
        round(np.std(retornos, ddof=1) * np.sqrt(252) * 100, 2),
        round(drawdown.min() * 100, 2),
        round(np.percentile(retornos, 5) * 100, 2),
    ],
})
---



