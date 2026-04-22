# RELATÓRIO DE MACHINE LEARNING

## Predição de Vitória (blueWins)

---

# 1.  Objetivo

O objetivo deste projeto foi construir modelos de **Machine Learning** capazes de prever o resultado de uma partida (vitória ou derrota do time azul — `blueWins`) com base em métricas iniciais do jogo.

---

# 2.  Descrição do Dataset

O dataset contém **9.879 observações** e **6 variáveis**, sendo:

###  Variável alvo (target)

* `blueWins` → indica se o time azul venceu (1) ou perdeu (0)

###  Variáveis explicativas (features)

* `goldDiff` → diferença de ouro
* `xpDiff` → diferença de experiência
* `killDiff` → diferença de eliminações
* `towerDiff` → diferença de torres destruídas
* `dragonDiff` → diferença de dragões

Essas variáveis representam **vantagens acumuladas no início do jogo**.

---

# 3.  Metodologia

## 3.1 Preparação dos dados

* Separação entre **features (X)** e **target (y)**
* Divisão em:

  * 80% treino
  * 20% teste
* Uso de **normalização (StandardScaler)** para modelos sensíveis à escala

---

## 3.2 Modelos testados

Foram avaliados diferentes algoritmos:

* Regressão Logística
* SVM (Support Vector Machine)
* Random Forest
* XGBoost

O objetivo foi comparar abordagens:

* **Modelos lineares**
* **Modelos baseados em árvores**
* **Modelos de boosting**

---

# 4.  Resultados

Os resultados obtidos foram:

| Modelo              | Accuracy  |
| ------------------- | --------- |
| Random Forest       | **0.722** |
| SVM (linear)        | 0.719     |
| XGBoost             | 0.718     |
| Logistic Regression | 0.717     |

---

# 5.  Análise dos Resultados

## 5.1 Desempenho semelhante entre modelos

Todos os modelos apresentaram desempenho muito próximo (~72%), indicando:

>  O problema possui **limitação de informação nas variáveis disponíveis**

---

## 5.2 Estrutura do problema

As features representam **diferenças diretas de vantagem** (ouro, XP, objetivos), o que gera uma relação:

 **quase linear com o resultado da partida**

Isso explica por que:

* Modelos simples (Logistic Regression, SVM) performaram tão bem
* Modelos complexos (XGBoost) não tiveram grande vantagem

---

## 5.3 Random Forest como melhor modelo

O Random Forest apresentou o melhor resultado, porém com vantagem mínima.

Isso ocorre porque:

* Ele captura pequenas não-linearidades
* Mas o dataset não possui interações complexas suficientes para grande ganho

---

# 6.  Tentativa de Feature Engineering

Foram criadas novas variáveis, como:

* Combinações de features (`gold + xp`)
* Métricas derivadas (ex: eficiência de kills)
* Scores compostos

## Resultado:

 Não houve melhora de performance (e em alguns casos houve piora)

### Motivo:

* As novas features eram **redundantes**
* Algumas introduziram **ruído**
* O modelo já capturava bem a informação original

---

# 7.  Validação e Ajustes

* Uso de **validação cruzada** para maior confiabilidade
* Ajuste de hiperparâmetros no XGBoost:

  * aumento de árvores
  * redução de learning rate
  * controle de profundidade

Resultado:

* Maior estabilidade
* Sem ganhos significativos de accuracy

---

# 8.  Interpretação

O modelo aprende essencialmente:

> Quanto maior a vantagem (ouro, XP, objetivos), maior a probabilidade de vitória.

Ou seja:

O problema é fortemente baseado em **vantagem acumulada**

---

# 9. Limitações

O desempenho foi limitado por:

* Pouca quantidade de variáveis (apenas 5 features)
* Falta de informações mais detalhadas do jogo
* Ausência de variáveis temporais (ex: minuto da partida)

---

# 10. Possíveis Melhorias

Para melhorar o modelo, seriam necessárias:

###  Novas variáveis

* Tempo de jogo
* First blood
* Controle de visão (wards)
* Objetivos detalhados

###  Mais dados

* Histórico completo das partidas
* Dados por minuto

###  Técnicas avançadas

* Ensemble (stacking)
* Feature engineering automática

---

# 11. Conclusão

O projeto demonstrou que:

* Modelos simples podem ter desempenho equivalente a modelos complexos
* O principal limitador de performance é a **qualidade das features**
* Feature engineering deve ser feita com cuidado, evitando redundância

Conclusão principal:

> O ganho em Machine Learning nem sempre vem de modelos mais complexos,
> mas sim da qualidade e relevância dos dados utilizados.

---

# 12. Considerações finais

Este projeto demonstra:

* Capacidade de construção de pipeline completo
* Comparação de múltiplos modelos
* Interpretação crítica dos resultados
* Entendimento de limitações reais de dados
