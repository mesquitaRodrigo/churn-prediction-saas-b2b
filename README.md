# 🔍 Churn Prediction & Receita em Risco — SaaS B2B

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.x-orange)](https://pandas.pydata.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.x-green)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📋 Overview

Este projeto utiliza **Machine Learning** para identificar clientes SaaS B2B com alto risco de cancelamento (churn), explicar os fatores que levam ao churn e calcular a receita em risco — transformando dados brutos em estratégias de retenção acionáveis.

**Stack:** Python · Pandas · SQL (SQLite) · Scikit-Learn · SHAP · Matplotlib · Seaborn

> ⚠️ **Sobre os dados:** os clientes são sintéticos e o rótulo de churn é gerado por uma regra conhecida (plano, inatividade, NPS, reclamações, logins e tempo de contrato). Por isso, o SHAP aqui valida que o pipeline aprende a regra — ele não descobre causas reais de churn. As métricas abaixo devem ser lidas nesse contexto.

---

## 🎯 Objetivo

- **Identificar** clientes com alto risco de churn
- **Explicar** os fatores que contribuem para o cancelamento usando SHAP values
- **Calcular** a receita em risco para priorizar ações de retenção
- **Segmentar** clientes em perfis acionáveis com estratégias específicas

---

## 🏗️ Arquitetura

```
Geração de Dados Sintéticos (2000 clientes)
        ↓
Banco SQLite (3 tabelas: clientes, uso, suporte)
        ↓
Extração SQL → Pandas
        ↓
Análise Exploratória (EDA)
        ↓
Feature Engineering (19 features)
        ↓
Random Forest Classifier (ROC-AUC ~0.69)
        ↓
SHAP — Explicabilidade
        ↓
Score de Risco + Receita em Risco
        ↓
Estratégia de Retenção segmentada
```

---

## 📊 Estrutura dos Dados

### Tabelas no SQLite

**Clientes**
- `id_cliente`: Identificador único
- `plano`: Starter, Professional, Enterprise
- `segmento`: Tech, Financeiro, Saúde, Varejo, Educação
- `tempo_contrato_meses`: Duração do contrato
- `mrr`: Monthly Recurring Revenue
- `num_usuarios`: Número de usuários ativos

**Uso/Engajamento**
- `logins_30d`: Logins nos últimos 30 dias
- `features_usadas`: Quantidade de features utilizadas
- `ultima_atividade_dias`: Dias desde última atividade
- `nps_score`: Net Promoter Score (0-10)

**Suporte**
- `chamados_abertos`: Chamados em aberto
- `reclamacoes_90d`: Reclamações nos últimos 90 dias
- `tempo_medio_resolucao_h`: Tempo médio de resolução (horas)

---

## 🔧 Features Principais

Features derivadas criadas para o modelo:
- `logins_por_usuario`: Engajamento normalizado por usuário
- `mrr_por_usuario`: Receita por usuário
- `razao_features`: % do catálogo de features utilizado
- `score_suporte`: Score composto de chamados e reclamações
- `cliente_novo`: Flag para clientes ≤ 3 meses
- `inativo_30d`: Flag para inatividade > 30 dias
- `nps_detrator`: Flag para NPS ≤ 6

---

## 📈 Resultados

### Métricas do Modelo
- **ROC-AUC (CV)**: 0.690 ± 0.009 (validação cruzada calculada sobre a base inteira, incluindo o teste)
- **ROC-AUC (Test)**: 0.667
- **Acurácia (Test)**: 0.62
- **Churn — Precisão / Recall / F1 (Test)**: 0.49 / 0.62 / 0.54
- **Taxa de Churn**: 36.7%

> Métricas confirmadas ao reexecutar o notebook em 10/12/2026 com as dependências fixadas em requirements.txt.

### Impacto de Negócio
- **Receita total em risco**: R$ 9.48M/ano
- **Clientes em alto risco**: 541
- **Clientes em risco médio/alto**: 1,578

> Os valores de receita em risco são o valor esperado (receita anual × probabilidade prevista) calculado sobre a base inteira, incluindo clientes usados no treino — não são receita perdida observada.

### Perfis de Retenção Identificados

| Perfil | Clientes | Receita em Risco | Risco Médio |
|--------|----------|------------------|-------------|
| 🏆 Alto Valor — CS Dedicado | 285 | R$ 2.91M | 60% |
| ⚠️ Risco Genérico — Monitorar | 507 | R$ 1.87M | 48% |
| 😤 Insatisfeito — Suporte Prioritário | 503 | R$ 1.69M | 53% |
| 💤 Inativo — Campanha de Reativação | 270 | R$ 1.31M | 61% |
| 🌱 Novo sem Adoção — Onboarding | 13 | R$ 45k | 50% |

---

## 🚀 Como Executar

### Pré-requisitos

```bash
pip install -r requirements.txt
```

### Executar o Notebook

```bash
jupyter notebook churn_saas_b2b.ipynb
```

Ou usar Jupyter Lab:

```bash
jupyter lab churn_saas_b2b.ipynb
```

---

## 📁 Estrutura do Projeto

```
.
├── churn_saas_b2b.ipynb          # Notebook principal
├── requirements.txt              # Dependências Python
├── README.md                     # Documentação
├── .gitignore                    # Arquivos ignorados pelo git
└── outputs/                      # Arquivos gerados
    ├── eda_churn.png             # Análise exploratória
    ├── dashboard_executivo.png   # Dashboard executivo
    ├── shap_summary.png          # SHAP summary plot
    ├── shap_waterfall.png        # SHAP waterfall plot
    ├── receita_em_risco.png      # Visualização de receita em risco
    └── lista_acao_cs.csv         # Lista de ação para CS
```

---

## 📸 Outputs Gerados

- **`eda_churn.png`**: Análise exploratória com 6 visualizações
- **`dashboard_executivo.png`**: Dashboard executivo com KPIs e insights
- **`shap_summary.png`**: SHAP beeswarm plot — impacto das features
- **`shap_waterfall.png`**: Explicação individual de cliente em alto risco
- **`receita_em_risco.png`**: Distribuição do score e receita por plano
- **`lista_acao_cs.csv`**: Lista de 1,578 clientes em risco para ação imediata

---

## 🎓 Insights Principais

### Fatores que Mais Impactam o Churn (SHAP)

1. **Inatividade (> 30 dias)**: Maior preditor de churn
2. **NPS Baixo (≤ 6)**: Detratores têm 3x mais risco
3. **Reclamações Frequentes**: ≥ 2 reclamações/90d aumenta risco significativamente
4. **Plano Starter**: Taxa de churn mais alta (baseline)
5. **Baixa Adoção de Features**: Clientes que usam < 30% do catálogo

### Estratégias de Retenção Sugeridas

**🏆 Alto Valor (MRR > R$800, risco > 50%)**
- Alocar Customer Success Manager dedicado
- Propor renovação antecipada com desconto
- EBR (Executive Business Review) trimestral

**💤 Inativo (> 30 dias sem login)**
- Sequência de e-mails de reativação (D+1, D+7, D+14)
- Demonstração de novas features
- Cupom de desconto na próxima renovação

**😤 Insatisfeito (≥ 2 reclamações ou NPS ≤ 5)**
- SLA de resposta em < 2h
- Pesquisa de satisfação com follow-up direto
- Revisão do contrato/plano

**🌱 Novo sem Adoção (≤ 3 meses, < 30% features)**
- Sessão de onboarding guiado (1h)
- Trilha de e-mails de dicas por segmento
- Check-in no D+30

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.8+**: Linguagem principal
- **Pandas**: Manipulação de dados
- **SQLite**: Banco de dados relacional
- **Scikit-Learn**: Machine Learning (Random Forest)
- **SHAP**: Explicabilidade do modelo
- **Matplotlib & Seaborn**: Visualização de dados
- **Jupyter Notebook**: Ambiente de desenvolvimento

---

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

---

## 👤 Autor

Desenvolvido como projeto de portfólio em Data Science & Machine Learning.

---

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests.
