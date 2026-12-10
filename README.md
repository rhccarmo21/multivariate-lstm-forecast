# Multivariate Time Series Forecasting

## Project overview

Multivariate forecasting with LSTM architectures.

## Research or development question

Do recurrent models outperform simpler forecasting baselines?

## Objectives and proposed methodology

Use chronological splits, scaling fitted on training data and horizon-specific metrics.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.


# 📈 Multivariate Time Series Forecast

[![Licença MIT](https://img.shields.io/badge/Licença-MIT-green)](https://pt.wikipedia.org/wiki/Licen%C3%A7a_MIT)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/downloads/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.8+-orange)](https://www.tensorflow.org/)
[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seu-usuario/multivariate-lstm-forecast)

## 📌 Sumário
1. [Visão Geral](#-visão-geral)
2. [Arquiteturas Implementadas](#-arquiteturas-implementadas)
3. [Fluxo de Trabalho](#-fluxo-de-trabalho)
4. [Instalação](#-instalação)
5. [Como Usar](#-como-usar)
6. [Exemplos](#-exemplos)
7. [Estrutura do Projeto](#-estrutura-do-projeto)
8. [Contribuição](#-contribuição)
9. [Licença](#-licença)
10. [Contato](#-contato)

---

## 🌐 Visão Geral

Sistema avançado de previsão de séries temporais multivariadas utilizando:

- 🧠 **Redes LSTM** para captura de dependências temporais
- ⚡ **Transformers** para relações entre variáveis
- 📊 **Feature Engineering** especializado
- 🔄 **Pipeline automatizado** de treino/previsão

**Aplicações típicas:**
- Previsão de demanda
- Análise financeira
- Monitoramento industrial
- Dados meteorológicos

---

## 🏗️ Arquiteturas Implementadas

### 1. LSTM Multivariada
```python
model = Sequential([
    LSTM(64, input_shape=(window_size, n_features)),
    Dense(n_features)
])
```

### 2. Transformer Temporal
```python
inputs = Input(shape=(window_size, n_features))
x = TransformerEncoder(num_heads=4)(inputs)
outputs = TimeDistributed(Dense(1))(x)
```

### Comparação:
| Modelo | RMSE | Tempo Treino | Melhor Para |
|--------|------|--------------|-------------|
| LSTM | 0.45 | 2h | Padrões temporais complexos |
| Transformer | 0.38 | 3h | Relações entre variáveis |

---

## 🔄 Fluxo de Trabalho

```mermaid
graph TD
    A[Coleta de Dados] --> B[Normalização]
    B --> C[Janelamento]
    C --> D[Treino do Modelo]
    D --> E[Previsão]
    E --> F[Pós-processamento]
```

---

## ⚙️ Instalação

### Requisitos
- Python 3.9+
- GPU recomendada
- 8GB RAM (16GB para grandes datasets)

### Via pip
```bash
pip install multivariate-forecast
```

### Modo Desenvolvimento
```bash
git clone https://github.com/seu-usuario/multivariate-lstm-forecast.git
cd multivariate-lstm-forecast
pip install -e ".[dev]"
```

---

## 🚀 Como Usar

### 1. Previsão Básica
```python
from forecast import MultivariateForecast

forecaster = MultivariateForecast(model_type='lstm')
forecaster.fit(train_data)

predictions = forecaster.predict(steps=24)
```

### 2. API REST
```bash
uvicorn forecast_api:app --host 0.0.0.0 --port 8000
```

### 3. Linha de Comando
```bash
forecast --input data.csv --output predictions.csv --model transformer
```

---

## 📈 Exemplos Práticos

### Caso 1: Demanda Energética
```python
results = forecaster.analyze(
    energy_data,
    features=['consumo', 'temperatura', 'preço'],
    test_size=0.2
)

results.plot_comparison()
```

**Saída:**
![Comparação Real vs Previsto](https://exemplo.com/forecast-plot.png)

### Caso 2: Avaliação de Modelos
```python
from forecast import compare_models

scores = compare_models(
    dataset=stock_data,
    models=['lstm', 'transformer'],
    cv_splits=5
)
```

---

## 🗂 Estrutura do Projeto

```
multivariate-lstm-forecast/
├── dados/
│   ├── brutos/            # Séries temporais originais
│   └── processados/       # Janelas temporais
├── modelos/
│   ├── lstm/              # Modelos LSTM
│   └── transformer/       # Modelos Transformer
├── notebooks/
│   ├── exploratorio.ipynb # Análises
├── forecast/
│   ├── preprocessing/     # Pipelines
│   ├── training/          # Scripts de treino
│   └── api/               # FastAPI
├── requirements.txt
└── README.md
```

---

## 🤝 Contribuição

1. **Reporte Problemas** via [issues](https://github.com/seu-usuario/multivariate-lstm-forecast/issues)
2. **Padrões de Código**:
   ```python
   def create_window_dataset(data, window_size):
       """Cria janelas temporais para treino
       
       Args:
           data: DataFrame com séries multivariadas
           window_size: Tamanho da janela histórica
           
       Returns:
           Array 3D (amostras, timesteps, features)
       """
       return windowed_data
   ```
3. **Fluxo Recomendado**:
   ```bash
   git checkout -b feature/nova-arquitetura
   git commit -m "Adiciona modelo ConvLSTM"
   git push origin feature/nova-arquitetura
   ```

---

## 📜 Licença

```text
Copyright 2023 Multivariate Time Series Forecast

Permissão é concedida, gratuitamente...
```

---

## 📧 Contato

**Equipe de Forecast**  
[forecast@timemodels.com.br](mailto:forecast@timemodels.com.br)  

**Demonstração Interativa**  
[![Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://share.streamlit.io/seu-usuario/multivariate-forecast-app)

---

💡 **Para Cientistas de Dados:**  
Acesse nosso notebook tutorial:  
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seu-usuario/multivariate-lstm-forecast/blob/main/notebooks/tutorial.ipynb)

> **Nota Técnica:** Para melhores resultados, normalize os dados antes do treino.
``` 

### Destaques:
1. **Suporte Multivariado**: Modela relações entre múltiplas variáveis temporais
2. **Flexibilidade**: Escolha entre LSTM e Transformers conforme o caso
3. **Pronto para Produção**: API REST e CLI integrados
4. **Visualização**: Gráficos comparativos incorporados
5. **Reprodutibilidade**: DVC para versionamento de dados

### Para Implementação:
1. Defina window_size conforme a sazonalidade dos seus dados
2. Experimente diferentes combinações de features
3. Monitore performance em dados não vistos
4. Para deployment em produção, utilize o Dockerfile incluso
