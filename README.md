# 💳 Detecção de Fraude em Cartão de Crédito

Projeto do bootcamp **Accenture - Python para Análise e Automação de Dados** (DIO).

## 🎯 Objetivo
Identificar transações fraudulentas em um dataset muito desbalanceado: das 284.807 transações, apenas 0,17% são fraude. Por isso, a acurácia engana, e a avaliação usa recall, precisão e PR-AUC.

## 🛠️ Tecnologias
Python, pandas, NumPy, scikit-learn, XGBoost, SHAP e Matplotlib.

## 🔎 Etapas
1. Carregamento e exploração dos dados.
2. Remoção de 1.081 duplicatas e divisão em treino (60%), validação (20%) e teste (20%).
3. Comparação entre regressão logística, Random Forest e XGBoost.
4. Ajuste do limiar de decisão, com meta de 85% de recall na validação.
5. Explicação do modelo com SHAP.

## 📊 Resultados
| Item | Valor |
|---|---|
| Modelo escolhido | preencher |
| Limiar de decisão | preencher |
| Recall no teste | preencher |
| Precisão no teste | preencher |
| Variáveis mais importantes | preencher |

## ⚠️ Limitações
As variáveis `V1` a `V28` são anonimizadas, os dados cobrem apenas dois dias e a divisão foi aleatória, e não temporal.

## ▶️ Como executar
```bash
pip install pandas numpy scikit-learn xgboost shap matplotlib jupyter
jupyter notebook deteccao_fraude.ipynb
```
O dataset é carregado automaticamente por um link público.
