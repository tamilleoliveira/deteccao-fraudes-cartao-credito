# Detecção de Fraudes em Cartões de Crédito

## Sobre o projeto

Este projeto tem como objetivo desenvolver modelos de Machine Learning capazes de identificar possíveis transações fraudulentas com cartão de crédito.

O trabalho envolve análise exploratória de dados, preparação da base, treinamento de modelos, avaliação de desempenho e interpretação dos resultados.

## Problema de negócio

A identificação de fraudes é um desafio para instituições financeiras. Um sistema de detecção precisa reconhecer transações suspeitas sem classificar indevidamente muitas operações legítimas.

## Base de dados

- Fonte: [Credit Card Fraud Detection](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)
- Variável-alvo: `Class`
- `0`: transação normal
- `1`: transação fraudulenta

A base apresenta um forte desequilíbrio entre as classes, o que exige cuidados na escolha das métricas e dos modelos.

## Tecnologias utilizadas

- Python
- Pandas e NumPy
- Matplotlib e Seaborn
- Scikit-learn
- XGBoost
- Imbalanced-learn
- SHAP
- Google Colab

## Etapas do projeto

1. Análise exploratória dos dados
2. Tratamento e preparação da base
3. Treinamento dos modelos
4. Avaliação com métricas de classificação
5. Otimização dos modelos
6. Testes com técnicas para dados desbalanceados
7. Interpretação dos resultados com SHAP

## Modelos avaliados

- Regressão Logística
- Random Forest
- XGBoost

## Resultados

*Os resultados serão preenchidos após a comparação final dos modelos.*

| Modelo | Precisão (fraudes) | Recall (fraudes) | F1-score |
|---|---:|---:|---:|
| Regressão Logística | A preencher | A preencher | A preencher |
| Random Forest | A preencher | A preencher | A preencher |
| XGBoost | A preencher | A preencher | A preencher |

## Conclusão

O projeto busca demonstrar como técnicas de análise de dados e Machine Learning podem contribuir para a identificação de transações suspeitas, considerando o equilíbrio entre a detecção de fraudes e os falsos positivos.

## Como executar

O notebook pode ser aberto e executado no Google Colab. A base de dados é carregada diretamente da fonte, não sendo necessário armazenar o CSV neste repositório.
