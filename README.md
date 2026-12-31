# deteccao-fraudes-desafio-dio-santander

# Detecção de Fraudes em Cartões de Crédito

## Sobre o projeto

Projeto desenvolvido durante o bootcamp **Santander - Dados com Python e IA**, da DIO.

O objetivo é analisar transações de cartão de crédito e identificar possíveis fraudes usando Python.

## Base de dados

Foi utilizada uma base de dados disponibilizada pelo TensorFlow:

https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

A base contém transações normais e fraudulentas. Como as fraudes representam apenas 0,17% dos dados, foi necessário ter um cuidado maior na análise dos resultados.

## Ferramentas utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP

## Etapas do projeto

- Carregamento e análise dos dados.
- Preparação das informações.
- Treinamento de diferentes modelos para identificar fraudes.
- Comparação dos resultados.
- Ajustes para melhorar a identificação de fraudes.
- Análise das informações que mais influenciaram as previsões.

## Resultados

Foram testados três modelos: Regressão Logística, Random Forest e XGBoost.

Também foram feitos ajustes para tentar melhorar a identificação de transações fraudulentas.

A análise mostrou que as variáveis V4 e V14 tiveram maior influência nas previsões do modelo.

## Conclusão

Este projeto foi uma oportunidade de praticar Python e aprender a trabalhar com dados, testar modelos e identificar possíveis fraudes em transações financeiras.
