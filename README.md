# 📚 Miniguia de Métricas de Machine Learning para Negócios utilizando NotebookLM

## 🎯 Contexto

Com o crescimento do uso de Inteligência Artificial em produtos digitais, operações e tomada de decisão, compreender as métricas utilizadas para avaliar modelos de Machine Learning tornou-se uma habilidade fundamental para profissionais de dados, produto e negócios.

Este projeto foi desenvolvido utilizando o **NotebookLM** como ferramenta de aprendizagem ativa, combinando curadoria de conteúdo, engenharia de prompts e organização do conhecimento para consolidar os principais conceitos relacionados às métricas de avaliação de modelos supervisionados e não supervisionados.

# 🎯 Objetivos de Estudo

Os objetivos deste caderno temático foram:

* Entender as principais métricas utilizadas em problemas de classificação.
* Compreender métricas de regressão e seus casos de uso.
* Conhecer métricas utilizadas em clustering.
* Relacionar métricas técnicas aos impactos de negócio.
* Aprender a formular prompts mais eficientes para obtenção de respostas contextualizadas em IA generativa.
* Construir um material reutilizável para futuras revisões e estudos.

# 📖 Curadoria de Fontes

As seguintes fontes abertas foram utilizadas como base para o NotebookLM:

## 1. TensorFlow — Classification on Imbalanced Data

https://www.tensorflow.org/tutorials/structured_data/imbalanced_data

### Motivo da escolha:

Excelente material para compreender datasets desbalanceados e a importância de Precision e Recall.

## 2. Scikit-Learn — Metrics and Scoring

https://scikit-learn.org/stable/modules/model_evaluation.html

### Motivo da escolha:

Documentação oficial das principais métricas utilizadas em Machine Learning.

## 3. Google Machine Learning Crash Course

https://developers.google.com/machine-learning/crash-course

### Motivo da escolha:

Material didático com forte orientação prática e excelente qualidade visual.

## 4. Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow

Autor: Aurélien Géron

### Motivo da escolha:

Referência consolidada para profissionais de dados e cientistas de dados.

## 5. Documentação do XGBoost

https://xgboost.readthedocs.io

### Motivo da escolha:

Referência importante para avaliação de modelos em cenários reais de negócio.

# 🧠 Engenharia de Prompts

## Prompt 1

**Pergunta:**

> Explique a diferença entre Precision e Recall para um executivo de negócios.

### Resultado:

A resposta foi tecnicamente correta, porém excessivamente acadêmica e pouco conectada ao impacto financeiro.

### Aprendizado:

Prompts genéricos produzem respostas pouco acionáveis para o contexto corporativo.

## Prompt 2

**Pergunta:**

> Explique Precision e Recall utilizando exemplos de fraude financeira.

### Resultado:

A IA produziu uma resposta muito mais contextualizada e próxima da realidade empresarial.

### Aprendizado:

Adicionar contexto de negócio aumenta significativamente a qualidade das respostas.

## Prompt 3

**Pergunta:**

> Quando devo priorizar Recall ao invés de Precision?

### Resultado:

Foram apresentados exemplos relevantes em saúde, segurança e prevenção à fraude.

### Aprendizado:

Excelente prompt para compreender trade-offs entre métricas.

## Prompt 4

**Pergunta:**

> Quais os impactos financeiros de falsos positivos e falsos negativos em um sistema antifraude?

### Resultado:

A resposta trouxe consequências práticas para clientes, empresas e operação.

### Aprendizado:

A contextualização financeira melhora significativamente a interpretação das métricas.

## Prompt 5

**Pergunta:**

> Accuracy é uma boa métrica para datasets desbalanceados?

### Resultado:

A IA explicou corretamente as limitações da Accuracy em cenários com classes raras.

### Aprendizado:

Uma métrica aparentemente alta pode esconder péssima capacidade preditiva.

# ⚠️ Cicatrizes e Troubleshooting

Durante o desenvolvimento do caderno foram identificadas algumas dificuldades:

## Problema 1

Prompts excessivamente genéricos geravam respostas superficiais.

### Solução

Adicionar contexto de negócio e exemplos reais.

## Problema 2

Respostas muito técnicas dificultavam a interpretação para públicos não técnicos.

### Solução

Solicitar analogias e exemplos voltados para executivos e gestores.

## Problema 3

Algumas métricas possuíam interpretações semelhantes.

### Solução

Solicitar comparações diretas entre métricas utilizando tabelas.

# 📘 Miniguia de Estudo

# 1. Métricas de Classificação

## Accuracy

### O que mede?

Percentual total de previsões corretas.

### Fórmula

Accuracy = (VP + VN) / Total

### Limitação

Pode ser enganosa em datasets desbalanceados.

---

## Precision

### O que mede?

Entre todas as previsões positivas realizadas pelo modelo, quantas estavam corretas.

### Fórmula

Precision = VP / (VP + FP)

### Quando priorizar?

* Detecção de spam.
* Bloqueio de cartões.
* Alertas automáticos.

---

## Recall

### O que mede?

Entre todos os casos positivos reais, quantos o modelo conseguiu identificar.

### Fórmula

Recall = VP / (VP + FN)

### Quando priorizar?

* Diagnóstico médico.
* Detecção de fraude.
* Sistemas de segurança.

---

## F1-Score

### O que mede?

Equilíbrio entre Precision e Recall.

### Fórmula

F1 = 2 * (Precision * Recall) / (Precision + Recall)

### Quando utilizar?

Quando existe desbalanceamento entre classes.

---

## ROC-AUC

### O que mede?

Capacidade do modelo em separar classes positivas e negativas.

### Interpretação

* 0.50 → aleatório
* 0.70 → aceitável
* 0.80 → bom
* 0.90+ → excelente

---

# 2. Métricas de Regressão

## MAE — Mean Absolute Error

### O que mede?

Erro médio absoluto das previsões.

### Vantagens

* Fácil interpretação.
* Mesma unidade da variável prevista.

---

## MSE — Mean Squared Error

### O que mede?

Média dos erros elevados ao quadrado.

### Vantagens

Penaliza fortemente grandes erros.

---

## RMSE — Root Mean Squared Error

### O que mede?

Raiz quadrada do MSE.

### Vantagens

Mantém a unidade original da variável.

---

## MAPE — Mean Absolute Percentage Error

### O que mede?

Erro percentual médio das previsões.

### Vantagens

Facilita comparações entre diferentes escalas.

---

# 3. Métricas de Clustering

## Silhouette Score

### O que mede?

Qualidade da separação entre clusters.

---

## Calinski-Harabasz Index

### O que mede?

Relação entre compactação interna e separação entre clusters.

### Interpretação

Quanto maior o índice, melhor o agrupamento.

---

## Davies-Bouldin Index

### O que mede?

Similaridade entre clusters.

### Interpretação

Quanto menor o índice, melhor o agrupamento.

---

# 📖 Glossário

## Verdadeiro Positivo (VP)

Caso positivo corretamente identificado.

## Verdadeiro Negativo (VN)

Caso negativo corretamente identificado.

## Falso Positivo (FP)

Caso negativo classificado incorretamente como positivo.

## Falso Negativo (FN)

Caso positivo classificado incorretamente como negativo.

## Overfitting

Quando o modelo aprende excessivamente os dados de treino.

## Underfitting

Quando o modelo é incapaz de capturar padrões relevantes.

## Dataset Desbalanceado

Conjunto de dados onde uma classe possui muito mais exemplos que outra.

## Bias

Erro sistemático do modelo.

## Variance

Sensibilidade excessiva às variações dos dados.

---

# ♻️ Biblioteca de Prompts Reutilizáveis

## Para entendimento conceitual

> Explique este conceito para um gerente de produto.

---

## Para entendimento financeiro

> Qual seria o impacto financeiro de otimizar esta métrica?

---

## Para comparação

> Compare esta métrica com outras alternativas e indique cenários de uso.

---

## Para validação

> Em quais situações esta métrica pode levar a interpretações equivocadas?

---

## Para tomada de decisão

> Se você fosse um executivo, qual métrica priorizaria e por quê?

---

## Para entrevistas

> Como explicar esta métrica em uma entrevista para uma vaga de Analytics?

# 🚀 Conclusão

O uso do NotebookLM demonstrou como ferramentas de IA podem atuar como aceleradores de aprendizagem, desde que acompanhadas de pensamento crítico, curadoria de fontes e engenharia adequada de prompts.

Mais do que gerar respostas rápidas, o objetivo deste projeto foi construir conhecimento estruturado e reutilizável, fortalecendo a capacidade analítica e a tomada de decisão orientada por dados.

## 🛠 Tecnologias utilizadas

* NotebookLM
* GitHub
* Markdown
* Inteligência Artificial Generativa
* Machine Learning Fundamentals

---

## 👩‍💻 Autor

Projeto desenvolvido como parte do desafio prático da DIO utilizando IA como ferramenta de aprendizagem ativa e construção de conhecimento.
