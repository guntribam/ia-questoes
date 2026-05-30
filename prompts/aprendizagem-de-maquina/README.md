# Aprendizagem de máquina (ML)

Item **1** do edital de TI.

## Recorte do edital

> **1. Aprendizagem de máquina:** Fundamentos básicos; Noções de algoritmos de aprendizado
> supervisionados e não supervisionados; Noções de processamento de linguagem natural.

## Escopo de geração (a detalhar no prompt da matéria)

- **Fundamentos:** o que é ML; aprendizado supervisionado × não supervisionado × por reforço (noção); treino/validação/teste; *overfitting*/*underfitting*; viés × variância; features/labels.
- **Supervisionado:** classificação × regressão; algoritmos clássicos (regressão linear/logística, árvores, k-NN, SVM, Naive Bayes) em nível de noção; métricas (acurácia, precisão, recall, F1, matriz de confusão).
- **Não supervisionado:** clusterização (k-means), redução de dimensionalidade (PCA) — noção.
- **PLN (noções):** tokenização, *stop words*, *bag of words*/TF-IDF, *embeddings* (noção), tarefas (classificação de texto, NER).

> **Fronteira:** aqui é **teoria/conceito de ML**. A *implementação em Python* (Scikit-learn etc.)
> é a matéria **Desenvolvimento → python.md**. Não confundir os dois recortes.

## Status

✅ Prompt criado: [`aprendizagem-de-maquina.md`](aprendizagem-de-maquina.md) — seções 1–6 sobre o `../master_prompt.md`.

**Calibração:** banco CESGRANRIO (várias do BB) cobrindo **supervisionado × não supervisionado**, algoritmos
(K-NN, SVM, árvore de decisão, clustering, Apriori, ensemble), **pré-processamento/mineração** (PCA, z-score,
outliers, CRISP-DM, suporte/confiança) e **noções de PLN** (RAG).
