# Case iFood — Previsão de Resposta a Campanha de Marketing

**Disciplina:** Machine Learning & Statistical Computing  
**Turma:** 1TIAPR-2025 (2º semestre)  
**Autores:** Alexandre, Mariana, Julia

---

## Objetivo

Identificar quais clientes têm maior probabilidade de responder positivamente a uma campanha de marketing. Como o orçamento é limitado, o modelo precisa ser preciso — melhor abordar poucos clientes certos do que muitos errados.

---

## Estrutura do Projeto

```
├── CP_ML_ALEXANDRE_MARIANA_JULIA.ipynb   # Notebook principal
├── data.csv                               # Dataset do iFood
├── avaliacao_modelo.png                   # Matriz de confusão + Curva Precision-Recall
└── feature_importance.png                 # Top 10 features mais importantes
```

---

## Metodologia

O projeto está dividido em 3 partes:

**Parte 1 — Statistical Computing**  
Teste Z para comparar as médias entre clientes que responderam (Response=1) e os que não responderam (Response=0). Features com p-valor < 0.05 são consideradas estatisticamente significativas.

**Parte 2 — Machine Learning**  
Feature Engineering + treinamento de modelos baseline + tuning de hiperparâmetros via GridSearchCV + avaliação com métricas + extração de Feature Importance.

**Parte 3 — Comparação**  
Cruzamento entre as top 5 features do ML e as features significativas do Teste Z, discutindo onde os dois métodos concordam e onde divergem.

---

## Features Criadas (Feature Engineering)

| Feature | Descrição |
|---|---|
| `Age` | Idade do cliente calculada pelo ano de nascimento |
| `Days_Customer` | Há quantos dias o cliente está cadastrado |
| `TotalMnt` | Total gasto em todos os produtos |
| `TotalPurchases` | Total de compras em todos os canais |
| `TotalCampaigns` | Quantas campanhas anteriores foram aceitas |
| `HasChildren` | Se o cliente tem filhos |
| `IsAlone` | Se o cliente é solteiro/separado/viúvo |

---

## Modelos Utilizados

- Regressão Logística
- Decision Tree
- Random Forest

Todos passaram por tuning de hiperparâmetros via **GridSearchCV**, com **F1-Score** como métrica de otimização.

---

## Métricas de Avaliação

| Métrica | Por que foi usada |
|---|---|
| **Precision** | Evitar desperdício de orçamento com clientes errados |
| **Recall** | Não perder clientes que realmente responderiam |
| **F1-Score** | Equilíbrio entre Precision e Recall |
| **AUC-ROC** | Capacidade geral do modelo de separar as classes |

---

## Principais Conclusões

- **Comportamento de compra** (total gasto, número de compras) e **histórico de campanhas** foram as variáveis mais relevantes nos dois métodos.
- O Teste Z e o ML concordam nas variáveis do topo, mas por caminhos diferentes: o Teste Z analisa cada variável isolada; o ML captura interações entre elas.
- O ideal é usar os dois juntos — o Teste Z para comunicar resultados a stakeholders, o ML para construir predições mais precisas.

---

## Como Executar

1. Clone o repositório
2. Instale as dependências:
```bash
pip install pandas numpy scikit-learn scipy matplotlib seaborn
```
3. Coloque o arquivo `data.csv` na mesma pasta do notebook
4. Execute o notebook `CP_ML_ALEXANDRE_MARIANA_JULIA.ipynb` do início ao fim
