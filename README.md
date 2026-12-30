# Detecção de Fraude em Cartão de Crédito

## O problema
99,8% das transações são normais e apenas 0,17% são fraude. A acurácia engana: um modelo que prevê "não é fraude" para tudo acerta quase 100% e não detecta nenhuma fraude. Por isso, a avaliação foca na classe Fraude: Recall, Precisão e F1.

## Preparação dos dados
- Criação da variável `Amount_log` com `np.log1p` para reduzir a assimetria de `Amount`.
- Padronização com `StandardScaler` dentro de um `Pipeline`.
- Divisão treino/teste com `stratify=y` para manter a proporção de fraudes.

## Comparação dos modelos (classe Fraude)
| Modelo | Recall | Precisão | F1 |
|---|---|---|---|
| Regressão Logística | (ver notebook) | (ver notebook) | (ver notebook) |
| Random Forest | (ver notebook) | (ver notebook) | (ver notebook) |
| XGBoost | (ver notebook) | (ver notebook) | (ver notebook) |

## Limiar de decisão
Ajustei o limiar de 0,5 para 0,3 no XGBoost, aumentando o recall (captura de fraudes reais) ao custo de mais falsos positivos.

## SHAP
O SHAP mostrou que as variáveis mais influentes foram V14, V4 e V12.

## O que mudei em relação à Expert
- Comparei múltiplos limiares (0,5 a 0,2).
- Usei Random Forest com GridSearchCV otimizando `recall`.
- Usei SHAP com XGBoost para explicabilidade.
