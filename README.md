# Previsão de Diabetes com Machine Learning em R

Projeto de classificação desenvolvido por **Ana Flávia Filla Makowich** na Especialização em Data Science e Estatística Aplicada (UFG), módulo de Big Data Analytics.

O objetivo foi construir, avaliar e comparar três modelos de aprendizado de máquina para prever a ocorrência de diabetes (`Outcome`) na base pública **Pima Indians Diabetes** (768 observações).

## Destaques

- Tratamento de zeros clinicamente implausíveis como valores ausentes
- Exclusão de `Insulin` (48,7% de dados faltantes)
- Divisão estratificada treino/teste 70/30 com `set.seed(42)`
- Imputação pela mediana e padronização calculadas apenas no treino, evitando *data leakage*
- Comparação de Regressão Logística, Árvore de Decisão e Random Forest

## Resultados no conjunto de teste

| Modelo | Acurácia | Precisão | Recall | Especificidade | F1-score |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 0,75 | 0,64 | 0,56 | 0,85 | 0,60 |
| Árvore de Decisão | 0,76 | 0,62 | 0,64 | 0,81 | 0,63 |
| **Random Forest** | **0,78** | **0,68** | 0,61 | **0,86** | **0,64** |

O **Random Forest** apresentou o melhor desempenho geral (77,83% de acurácia e 64,30% de F1-score). A **Árvore de Decisão** teve o maior recall (64,00%), identificando uma proporção maior dos casos positivos — um ponto relevante em problemas de saúde. `Glucose` foi a variável mais importante para o Random Forest, seguida por `BMI`.

## Método

1. **Análise exploratória:** dimensões, tipos, valores faltantes, estatísticas descritivas e gráficos de distribuição por `Outcome`.
2. **Limpeza:** zeros em `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin` e `BMI` reconhecidos como ausentes; remoção de colunas com mais de 30% de faltantes.
3. **Divisão:** 538 observações para treino e 230 para teste, preservando a proporção das classes (65,1% sem diabetes; 34,9% com diabetes).
4. **Pré-processamento:** imputação pela mediana e padronização (média e desvio-padrão do treino aplicados ao teste).
5. **Modelos:** Regressão Logística; Árvore de Decisão (`cp = 0,01`, `minsplit = 20`); Random Forest (`ntree = 500`, `mtry = 2`).
6. **Avaliação:** matriz de confusão, acurácia, precisão, recall, especificidade e F1-score, com `Outcome = 1` como classe positiva.

## Tecnologias

R · R Markdown · ggplot2 · caret · rpart · rpart.plot · randomForest

## Como reproduzir

Abra `BigDataAnalytics.Rmd` no RStudio e execute *Knit* para gerar o PDF. Os pacotes necessários são carregados no início do arquivo; os dados são lidos de uma cópia pública do conjunto Pima Indians Diabetes.

## Limitações e próximos passos

Base relativamente pequena, presença relevante de valores ausentes, exclusão de `Insulin` e uma única divisão treino/teste. Melhorias futuras: validação cruzada, ajuste de hiperparâmetros, outras estratégias de imputação e validação externa. Projeto com finalidade acadêmica e exploratória — não deve ser usado isoladamente para diagnóstico clínico.

## Fonte dos dados

[Pima Indians Diabetes — Kaggle](https://www.kaggle.com/datasets/mathchi/diabetes-data-set)

---

*English summary: Binary classification project in R comparing Logistic Regression, Decision Tree and Random Forest to predict diabetes on the Pima Indians Diabetes dataset, with missing-value treatment, leakage-safe preprocessing and test-set evaluation. Random Forest achieved the best overall performance (78% accuracy, 0.64 F1-score), while the Decision Tree achieved the highest recall (64%).*
