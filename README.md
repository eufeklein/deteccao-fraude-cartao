# Detecção de fraude em cartão de crédito

Projeto de classificação com o conjunto real de transações de cartão do desafio, com 284.807 linhas e uma classe de fraude rara. O objetivo é detectar a classe `Class = 1` e comparar modelos usando métricas úteis para esse problema.

## Por que a acurácia não basta

Fraudes representam cerca de 0,17% da base. Um modelo que classifica todas as operações como normais teria acurácia acima de 99%, mas recall de fraude igual a zero. Por isso o projeto acompanha:

- **Recall da fraude:** parcela das fraudes reais que o modelo encontrou;
- **Precisão da fraude:** parcela dos alertas que realmente eram fraude;
- **F1 da fraude:** equilíbrio entre precisão e recall;
- **Average Precision e curva precisão-recall:** resumo da qualidade ao variar o limiar numa classe rara;
- **ROC AUC:** métrica complementar de ordenação.

## Preparação

O notebook lê o CSV diretamente da URL do desafio — o arquivo de aproximadamente 151 MB não é incluído no repositório. `Amount` é transformado em `LogAmount = log1p(Amount)`. A base é dividida em treino e teste com `stratify=y`. A padronização é ajustada dentro de cada pipeline, somente nos dados de treino. As colunas `V1` a `V28` são componentes PCA fornecidos para preservar privacidade.

## Modelos e avaliação

O notebook compara regressão logística com `class_weight="balanced"`, Random Forest com `class_weight="balanced"` e XGBoost com `scale_pos_weight`. A comparação abaixo usa o conjunto de teste estratificado (56.962 transações, 98 fraudes), com limiar 0,50:

| Modelo | Precisão fraude | Recall fraude | F1 fraude |
|---|---:|---:|---:|
| Regressão logística | 0,0602 | 0,9184 | 0,1131 |
| Random Forest | 0,9383 | 0,7755 | 0,8492 |
| XGBoost | 0,5957 | 0,8571 | 0,7029 |

A logística encontrou 90 das 98 fraudes, mas gerou muitos falsos alertas; o Random Forest teve maior precisão e F1, com recall menor. No XGBoost, o limiar 0,30 foi escolhido para priorizar recall: na validação, o recall subiu de 0,8481 (limiar 0,50) para 0,8861, enquanto a precisão caiu de 0,2256 para 0,1006 e os alertas aumentaram de 297 para 696. No teste final, o limiar 0,30 encontrou 88 das 98 fraudes (recall 0,8980), com precisão 0,0728 e F1 0,1348. Isso mostra o custo operacional do limiar mais baixo. As curvas ROC e precisão-recall e os relatórios por classe estão salvos nas saídas do notebook. Os resultados refletem a execução registrada no notebook e podem variar com versões das bibliotecas.

Depois, uma busca `GridSearchCV` seleciona hiperparâmetros do XGBoost pelo recall médio em validação cruzada. O limiar 0,30 é comparado com 0,50 em uma validação separada do teste. A tabela de validação e a avaliação final no teste (que não foi usado para escolher o limiar) estão nas saídas salvas do notebook.

## Explicação

A importância nativa do XGBoost apresenta as principais variáveis. SHAP mostra tanto o impacto global na amostra explicada quanto as contribuições para uma transação fraudulenta específica. Na execução registrada, `V14`, `V10` e `V4` aparecem entre as variáveis com maior importância no XGBoost; a cascata local mostra quais contribuições elevaram ou reduziram a pontuação da fraude selecionada. Valores SHAP positivos aumentam a saída do modelo em direção à fraude; não indicam causalidade. Os componentes PCA não podem ser interpretados como atributos originais.

## O que foi acrescentado

Além da comparação do baseline, Random Forest e XGBoost, o projeto inclui pipelines para evitar vazamento na padronização; validação separada para escolha do limiar; `GridSearchCV` com validação estratificada e critério de recall; comparação adicional de undersampling e oversampling dentro do pipeline; e interpretações global e local com SHAP.

## Como executar

Acesse o arquivo no Google Colab e selecione **Executar tudo**. A primeira célula instala XGBoost, SHAP e imbalanced-learn. É necessária conexão com a internet para carregar a base oficial. O treinamento e a busca de hiperparâmetros podem levar alguns minutos.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eufeklein/deteccao-fraude-cartao/blob/main/deteccao_fraude_cartao.ipynb)
