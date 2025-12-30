# Análise de Perfil e Segmentação de Crédito Bancário

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Library-Pandas-orange)](https://pandas.pydata.org/)
[![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-green)](https://scikit-learn.org/)

Este projeto realiza uma **Análise Exploratória de Dados (EDA)** e **Segmentação de Clientes** utilizando um dataset de concessão de crédito de uma instituição financeira alemã. O foco é transformar dados brutos em insights estratégicos para o setor bancário.

---

## Contexto do Problema
Entender o perfil do tomador de crédito é o desafio principal de qualquer fintech ou banco tradicional. Este projeto visa responder perguntas como:
* Quais são os principais propósitos para pedidos de empréstimo?
* Como a idade e o tipo de moradia influenciam no montante solicitado?
* É possível agrupar clientes por perfis de comportamento semelhantes?

## Tecnologias e Ferramentas
* **Linguagem:** Python
* **Principais Bibliotecas:**
    * `Pandas`: Limpeza e manipulação.
    * `Seaborn` / `Matplotlib`: Visualização de dados.
    * `Scikit-Learn`: Implementação do algoritmo de Clusterização (K-Means).

## Metodologia

### 1. Tratamento de Dados
Foi realizada uma **imputação estratégica** para valores ausentes nas colunas de `Saving accounts` e `Checking account`. Em vez de excluir os registros, os nulos foram classificados como "unknown", permitindo analisar o comportamento de clientes que não possuem conta ativa na instituição.

### 2. Engenharia de Atributos (Feature Engineering)
Criei a métrica **Parcela Mensal Estimada** (`Monthly_Installment`), dividindo o valor total do crédito pela duração. Isso permite uma visão mais clara do impacto financeiro mensal no orçamento do cliente.

### 3. Clusterização (Machine Learning)
Utilizei o algoritmo **K-Means** (após padronização com `StandardScaler`) para segmentar os clientes em 3 grupos distintos baseados em idade, valor do crédito e duração.



## 📈 Principais Insights
* **Perfil Jovem:** A maioria dos clientes jovens solicita crédito para fins de educação e eletrônicos (Radio/TV).
* **Risco e Moradia:** Clientes que possuem casa própria tendem a solicitar valores mais altos com prazos de pagamento mais longos.
* **Segmentação:** O modelo de Machine Learning identificou um grupo específico de "Empréstimos de Alto Valor" que está fortemente ligado a investimentos em negócios e carros.

---


## Autor
**Justino Felipe Lopes Nunes** [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](www.linkedin.com/in/justino-l-nunes-67a160203)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white)]([Seu_Link_Aqui](https://github.com/Mestrie))
