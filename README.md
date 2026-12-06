# Previsão de churn de clientes

Análise e modelagem do cancelamento de clientes da **Terra Signal**, uma operadora de telecom fictícia: o que o histórico mostra sobre quem sai, um modelo para prever o risco e a lista de quem a equipe de retenção deve procurar primeiro.

> **Pergunta:** quais clientes têm maior risco de cancelar, e quanto da receita está em jogo?

🔗 **Página do projeto no portfólio:** [amandinha-gomes.github.io/projetos/churn.html](https://amandinha-gomes.github.io/projetos/churn.html)

---

## Os dados

Bases adaptadas do conjunto público [IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

| Base | Linhas | Colunas | Uso |
|---|---|---|---|
| `history.csv` | 5.634 | 23 | Clientes com o resultado conhecido; análise e treino do modelo |
| `inference.csv` | 1.409 | 22 | Clientes atuais, sem a coluna `Churn`; onde o modelo é aplicado |

## Como foi feito

**1. Exploração:** dicionário das 23 variáveis e perfil dos clientes.

**2. Limpeza, sem descartar nenhum cliente:**

| Tratamento | history | inference |
|---|---|---|
| `tenure` "unknown" recuperado por TotalCharges ÷ MonthlyCharges | 18 | 4 |
| `tenure` "unknown" preenchido pela mediana do tipo de contrato | 1 | 0 |
| `TotalCharges` vazio calculado por MonthlyCharges × tenure | 268 | 63 |
| `TotalCharges` vazio = 0 (cliente com menos de 1 mês) | 10 | 1 |
| `PhoneService` padronizado | 70 | 23 |

**Vazamento de informação:** a coluna `CustomerFeedback` ficou fora do modelo. Os textos foram escritos depois do cancelamento: 55% de quem cancelou escreve algo como "I recently canceled my service", contra 1,6% de quem ficou.

**3. Modelagem:** seis modelos comparados (Regressão Logística, KNN, Árvore de Decisão, Random Forest, Gradient Boosting e SVM), com divisão 80/20 estratificada, validação cruzada de 5 partes, ajuste com GridSearchCV e peso maior para a classe minoritária. A escolhida foi a **Regressão Logística**, com o melhor F1 na validação cruzada e mais fácil de explicar.

**4. Previsão e dashboard:** probabilidade e faixa de risco para os 1.409 clientes atuais e painel em Power BI.

## Principais resultados

**Histórico**
- Churn de **26,7%** (1.504 de 5.634 clientes), com **30,8%** da receita mensal perdida.
- Mediana de **10 meses** de casa para quem cancelou, contra 37 para quem ficou; **54,6%** dos cancelamentos aconteceram no primeiro ano.
- **87,9%** dos cancelamentos vieram de contratos mensais.

**Modelo (teste com 1.127 clientes)**

| Recall | Precisão | ROC-AUC | F1 |
|---|---|---|---|
| 79% | 52% | 0,84 | 0,63 |

O modelo encontra 8 em cada 10 clientes que cancelam, e a lista dele é duas vezes mais certeira que escolher clientes ao acaso.

**Novos clientes**
- **577** clientes (41%) com previsão de churn e **354** em risco muito alto (70% ou mais).
- **47,7%** da receita mensal em risco: cerca de USD 43,9 mil por mês.
- Perfil dos clientes em risco: 97% com contrato mensal, 84% sem suporte técnico e 72% com fibra óptica.

## Ferramentas

Python · pandas · scikit-learn · Matplotlib · Google Colab · Power BI · DAX

## Estrutura do repositório

```
├── projeto_integrador.ipynb   # entendimento, exploração e limpeza
├── etapa3_modelagem.ipynb     # comparação de modelos e previsão
├── dados/                     # bases tratadas
├── dashboard_churn.pbix       # painel em Power BI
└── README.md
```

## Autoria

Amanda Ferreira Gomes e grupo · Projeto Integrador, UniSENAI.
