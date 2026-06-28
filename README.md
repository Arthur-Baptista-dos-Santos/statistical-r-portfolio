# `statistical-r-portfolio: Computacao Estatistica com R`

> Portfolio completo de Statistical Computing with R: analise exploratoria, modelos preditivos e visualizacoes sobre roubos de carga e datasets de seguros. Evolucao do Sprint 1 ao Sprint 4, FIAP 2025.

---

## `Tecnologias`

![R](https://img.shields.io/badge/R-4.x-276DC3)
![tidyverse](https://img.shields.io/badge/tidyverse-ggplot2%20%2B%20dplyr-blue)
![Excel](https://img.shields.io/badge/Dados-Excel%20%2B%20CSV-green)
![License](https://img.shields.io/badge/license-MIT-green)

---

## `Estrutura`

```
statistical-r-portfolio/
├── sprint1/
│   ├── analise_sprint1.R          Analise exploratoria de roubos de carga 2024
│   └── base_roubo_cargas_2024.xlsx Dataset original
├── sprint2/
│   ├── analise_sprint2.R          Modelos preditivos de risco
│   └── base_roubo_de_cargas_2024.xlsx Dataset atualizado
├── sprint3/
│   ├── analise_sprint3.R          Analise avancada com clustering
│   └── dados_challenge.xlsx       Dataset do challenge
└── sprint4/
    ├── analise_sprint4.R          Pipeline completo com regressao e validacao
    └── dados_reais.csv            Dataset final com dados reais
```

---

## `Evolucao por Sprint`

| Sprint | Foco | Tecnicas |
|--------|------|---------|
| Sprint 1 | EDA de roubos de carga | `summary()`, histogramas, boxplots, `cor()` |
| Sprint 2 | Modelos preditivos | Regressao logistica, confusion matrix, ROC |
| Sprint 3 | Clustering e segmentacao | K-means, dendrogramas, PCA |
| Sprint 4 | Pipeline completo | Cross-validation, feature selection, GGplot2 dashboard |

---

## `Como executar`

```r
# Abra RStudio ou use o terminal
install.packages(c("tidyverse","readxl","ggplot2","caret","cluster","factoextra"))

# Execute qualquer script diretamente
source("sprint1/analise_sprint1.R")
```

---

## `Datasets`

Os dados referem-se a roubos de carga no Brasil (2024), incluindo:
- Tipo de carga, valor, estado/municipio, data
- Classificacao de risco: Alto / Medio / Baixo
- Features: tipo de veiculo, horario, rodovia, seguradora

---

## `Licenca`

Distribuido sob a licenca MIT.

---

## `Autor`

**Arthur Baptista dos Santos**
RM 565346 · Inteligencia Artificial · FIAP 2025-2026

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Arthur%20Baptista-0077B5?logo=linkedin)](https://linkedin.com/in/arthur-baptista-dos-santos)
[![GitHub](https://img.shields.io/badge/GitHub-Arthur--Baptista--dos--Santos-181717?logo=github)](https://github.com/Arthur-Baptista-dos-Santos)
