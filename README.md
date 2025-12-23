# 🏦 Lending Club - Análise de Risco de Crédito

Pipeline end-to-end de análise de risco de crédito usando dados do Lending Club, implementado no Databricks com PySpark e arquitetura Medallion.

## 📊 Contexto do Projeto

Análise de **1.27 milhões de empréstimos** do Lending Club para identificar:
- Características que indicam risco de default
- Segmentos de alto risco
- Oportunidades de redução de perdas

## 🎯 Principais Descobertas

- **Taxa de Default Geral:** 19.55%
- **Maior Risco:** Small Business (29.79% default)
- **Menor Risco:** Wedding (12.21% default)
- **Maior Perda Identificada:** $264M em debt consolidation + Grade D + renda média
- **Segmentos de Alto Risco:** 158 perfis com >25% default identificados

## 🏗️ Arquitetura

Implementação da **Arquitetura Medallion** no Databricks:
```
Bronze (Raw Data)
    ↓
Silver (Clean Data)
    ↓
Gold (Analytics)
```

### **Bronze Layer**
- 2.26M linhas, 150+ colunas
- Dados brutos salvos como Delta Tables

### **Silver Layer**
- 1.27M linhas, 26 colunas selecionadas
- Nulos tratados (99.99% limpo)
- Target `is_default` criado (0 = não default, 1 = default)
- 5 features derivadas (income_range, emp_length_category, etc.)

### **Gold Layer**
- 9 tabelas analíticas otimizadas:
  - `overview_kpis` - KPIs gerais
  - `risk_by_purpose` - Análise por finalidade
  - `risk_by_state` - Análise por estado
  - `risk_by_grade` - Análise por grade de risco
  - `risk_by_loan_amount` - Análise por valor
  - `risk_by_income` - Análise por renda
  - `risk_by_employment` - Análise por tempo de emprego
  - `risk_by_segment` - Análise multidimensional
  - `high_risk_segments` - Segmentos críticos

## 📈 Resultados

### Risco por Grade
| Grade | Taxa de Default | Média Taxa de Juros |
|-------|----------------|---------------------|
| A     | 5.75%          | 7.12%               |
| B     | 12.98%         | 10.68%              |
| C     | 21.96%         | 14.02%              |
| D     | 29.89%         | 17.71%              |
| E     | 38.11%         | 21.09%              |
| F     | 44.77%         | 24.85%              |
| G     | 49.26%         | 27.51%              |

### Risco por Finalidade (Top 5)
| Finalidade          | Taxa de Default | Volume     |
|---------------------|----------------|------------|
| Small Business      | 29.79%         | 15.1K      |
| Renewable Energy    | 24.00%         | 879        |
| Moving              | 22.78%         | 8.9K       |
| House               | 21.70%         | 6.9K       |
| Debt Consolidation  | 20.74%         | 738.7K     |

### Segmentos de Alto Risco (Top 3)
| Purpose | Grade | Income Range | Default Rate | Total Loss |
|---------|-------|--------------|--------------|------------|
| Debt Consolidation | D | Média | 30.72% | $264.7M |
| Debt Consolidation | D | Média-Baixa | 32.41% | $204M |
| Debt Consolidation | E | Média | 39.01% | $190.7M |

## 🛠️ Tecnologias Utilizadas

- **Databricks** - Plataforma de processamento
- **PySpark** - Processamento distribuído de dados
- **Delta Lake** - Armazenamento otimizado
- **Python** - Linguagem principal
- **SQL** - Queries e agregações

## 📂 Estrutura do Projeto
```
├── notebooks/
│   ├── 00_setup_environment.py      # Criação de schemas
│   ├── 01_bronze_ingestion.py       # Ingestão de dados brutos
│   ├── 02_silver_transformation.py  # Limpeza e transformação
│   └── 03_gold_analytics.py         # Tabelas analíticas
├── images/                           # Prints dos resultados
└── data/                             # Informações sobre dataset
```

## 🚀 Como Executar

### Pré-requisitos
- Conta no Databricks (Community Edition ou workspace corporativo)
- Dataset do Lending Club: [Kaggle - Lending Club Dataset](https://www.kaggle.com/datasets/wordsforthewise/lending-club)

### Passos
1. Clone este repositório
2. Baixe o dataset do Lending Club (accepted loans)
3. Faça upload do CSV para o DBFS no Databricks
4. Execute os notebooks na ordem (00 → 01 → 02 → 03)
5. Cada notebook documenta suas entradas e saídas

## 💡 Insights de Negócio

### Recomendações
1. **Endurecer critérios para Grades F/G:** Quase metade dos empréstimos resultam em default
2. **Revisar aprovações de Small Business:** Taxa de default 50% acima da média
3. **Atenção geográfica:** Estados como Mississippi e Nebraska têm taxas >25%
4. **Segmentação de risco:** Focar em perfis específicos (debt consolidation + baixa grade) pode reduzir perdas significativamente

### Próximos Passos
- Implementar modelo preditivo (ML) para scoring automático
- Análise temporal da evolução do risco
- Dashboard interativo no Looker/Power BI
- Testes A/B de novos critérios de aprovação

## 📊 Visualizações

![Overview](images/gold_overview.png)
![Risk by Purpose](images/risk_by_purpose.png)
![Risk by Grade](images/risk_by_grade.png)


## 📄 Licença

Este projeto usa dados públicos do Lending Club disponibilizados no Kaggle.
Dataset original: CC0 1.0 Universal (Public Domain)

---
