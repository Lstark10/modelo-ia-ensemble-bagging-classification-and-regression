# Ensemble Bagging - Classificação e Regressão

Este projeto implementa técnicas de **Ensemble Learning** utilizando **Bagging** (Bootstrap Aggregating) para problemas de classificação e regressão. O repositório contém dois notebooks Jupyter que demonstram a aplicação prática dessas técnicas em datasets reais.

## 📋 Sumário

- [Sobre o Projeto](#sobre-o-projeto)
- [Datasets](#datasets)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Instalação](#instalação)
- [Como Usar](#como-usar)
- [Metodologia](#metodologia)
- [Resultados](#resultados)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Contribuição](#contribuição)

## 🎯 Sobre o Projeto

O **Bagging** é uma técnica de ensemble que combina múltiplos modelos de aprendizado de máquina para melhorar a performance preditiva e reduzir overfitting. Este projeto demonstra sua aplicação em dois cenários:

### 1. **Classificação** (bagging_classification.ipynb)

- **Dataset**: Leads de vendas
- **Objetivo**: Predizer se um lead se tornará cliente
- **Técnica**: BaggingClassifier com Logistic Regression
- **Métricas**: Accuracy, Precision, Recall, F1-Score

### 2. **Regressão** (bagging_regression.ipynb)

- **Dataset**: Custos de saúde
- **Objetivo**: Predizer custos médicos
- **Técnica**: BaggingRegressor com Linear Regression
- **Métricas**: RMSE, R²

## 📊 Datasets

### Leads Dataset (`leads.csv` / `leads_cleaned.csv`)

Dataset contendo informações sobre leads de vendas, incluindo características demográficas, comportamentais e de engajamento que influenciam a conversão em vendas.

**Principais variáveis:**

- Características demográficas dos leads
- Histórico de interações
- Canais de aquisição
- Variável target: conversão (sim/não)

### Health Costs Dataset (`healthcosts.csv` / `healthcosts_cleaned.csv`)

Dataset com informações sobre custos médicos de pacientes, utilizado para predição de gastos com saúde.

**Principais variáveis:**

- Idade, sexo, IMC
- Histórico de tabagismo
- Número de dependentes
- Região geográfica
- Variável target: custos médicos

## 📁 Estrutura do Projeto

```
ensemble_bagging_classification_and_regression/
├── bagging_classification.ipynb      # Notebook de classificação
├── bagging_regression.ipynb          # Notebook de regressão
├── leads.csv                         # Dataset original de leads
├── leads_cleaned.csv                 # Dataset de leads pré-processado
├── healthcosts.csv                   # Dataset original de custos
├── healthcosts_cleaned.csv           # Dataset de custos pré-processado
├── preprocessor_dataset_leads.pkl    # Preprocessador para leads
├── preprocessor_dataset_healthcosts.pkl # Preprocessador para health costs
├── requirements.txt                  # Dependências do projeto
└── README.md                        # Este arquivo
```

## 🚀 Instalação

OBS: Caso queira optar por executar em ambientes como Google collab ou Anaconda jupyter, basta descomentar a primeira célula do arquivo ipynb e executar o arquivo caso esteja faltando alguma dependencia. É uma alternativa ao arquivo requirements.txt.

### Pré-requisitos

- Python 3.12+
- Jupyter Notebook ou JupyterLab

### Passos para instalação

1. **Clone o repositório**:

   ```bash
   git clone <url-do-repositorio>
   cd ensemble_bagging_classification_and_regression
   ```

2. **Crie um ambiente virtual (recomendado)**:

   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # ou
   venv\Scripts\activate     # Windows
   ```

3. **Instale as dependências**:

   ```bash
   pip install -r requirements.txt
   ```

4. **Inicie o Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

## 💻 Como Usar

### 1. Classificação com Bagging

Abra o notebook `bagging_classification.ipynb` e execute as células sequencialmente:

- **Análise Exploratória**: Visualização e estatísticas descritivas dos dados de leads
- **Pré-processamento**: Limpeza e transformação dos dados
- **Modelagem**: Implementação do BaggingClassifier
- **Avaliação**: Métricas de performance e visualizações

### 2. Regressão com Bagging

Abra o notebook `bagging_regression.ipynb` e execute as células sequencialmente:

- **Análise Exploratória**: Estatísticas e visualizações dos dados de custos de saúde
- **Pré-processamento**: Preparação dos dados para modelagem
- **Modelagem**: Implementação do BaggingRegressor
- **Avaliação**: Métricas de regressão e análise de resíduos

## 🔬 Metodologia

### Bagging (Bootstrap Aggregating)

O Bagging é uma técnica de ensemble que:

1. **Bootstrap Sampling**: Cria múltiplas amostras bootstrap do dataset original
2. **Modelo Base**: Treina um modelo em cada amostra bootstrap
3. **Agregação**: Combina as predições através de:
   - **Classificação**: Voto majoritário
   - **Regressão**: Média das predições

### Pipeline de Processamento

1. **Carregamento dos Dados**
2. **Análise Exploratória de Dados (EDA)**
   - Estatísticas descritivas
   - Visualizações interativas com Plotly
   - Análise de correlações
3. **Pré-processamento**
   - Tratamento de valores ausentes
   - Encoding de variáveis categóricas
   - Normalização/Padronização
4. **Divisão dos Dados** (train/test split)
5. **Treinamento do Modelo Bagging**
6. **Avaliação e Métricas**
7. **Visualização dos Resultados**

## 📈 Resultados

### Classificação

- **Modelo Base**: Logistic Regression
- **Ensemble**: BaggingClassifier
- **Benefícios observados**:
  - Redução de overfitting
  - Maior estabilidade das predições
  - Melhoria na generalização

### Regressão

- **Modelo Base**: Linear Regression
- **Ensemble**: BaggingRegressor
- **Benefícios observados**:
  - Menor variância nas predições
  - Melhor performance em dados não vistos
  - Redução do erro quadrático médio

## 🛠️ Tecnologias Utilizadas

### Análise de Dados

- **Pandas**: Manipulação e análise de dados
- **NumPy**: Computação numérica
- **SciPy**: Estatísticas e testes científicos

### Visualização

- **Matplotlib**: Gráficos estáticos
- **Seaborn**: Visualizações estatísticas
- **Plotly**: Gráficos interativos

### Machine Learning

- **Scikit-learn**: Algoritmos de ML e métricas
  - `BaggingClassifier`: Ensemble para classificação
  - `BaggingRegressor`: Ensemble para regressão
  - `LogisticRegression`: Modelo base para classificação
  - `LinearRegression`: Modelo base para regressão

### Ambiente de Desenvolvimento

- **Jupyter Notebook**: Desenvolvimento interativo
- **Python 3.12+**: Linguagem de programação
