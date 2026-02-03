# Análise Comparativa entre KNN e Regressão Logística na Predição de Acidentes Aéreos

## 📌 Sobre o Projeto

Este trabalho realiza uma análise comparativa entre dois modelos populares de aprendizado de máquina: **K-Nearest Neighbors (KNN)** e **Regressão Logística**. O objetivo principal é classificar a gravidade de ocorrências aéreas, distinguindo se um evento é um **acidente aéreo** ou um **incidente**, utilizando dados históricos.

## 📊 Base de Dados

O projeto utiliza dados provenientes do **Centro de Investigação de Prevenção de Acidentes Aeronáuticos (CENIPA)**. A base de dados original contém informações detalhadas sobre ocorrências aeronáuticas no Brasil.

### Principais Variáveis (Features) Utilizadas:

Para a construção dos modelos de classificação, foram selecionadas as seguintes características:

* `total_recomendacoes`: Quantidade de recomendações de segurança geradas.
* `ocorrencia_saida_pista`: Indica se houve saída de pista.
* `total_aeronaves_envolvidas`: Número de aeronaves no evento.
* `divulgacao_relatorio_publicado`: Status da publicação do relatório final.
* `ocorrencia_classificacao`: Variável alvo (target) para classificação.

## 🛠️ Tecnologias e Bibliotecas

O projeto foi desenvolvido em Python, utilizando as seguintes bibliotecas principais:

* **Pandas**: Manipulação e análise de dados.
* **Scikit-learn**: Implementação dos modelos de ML (KNN e Logistic Regression) e métricas.
* **Matplotlib & Seaborn**: Visualização de dados e gráficos de desempenho.
* **Numpy**: Operações matemáticas.

## 🚀 Como Executar

1. Certifique-se de ter o Python instalado.
2. Instale as dependências necessárias:
```bash
pip install pandas seaborn matplotlib scikit-learn

```


3. O notebook espera um arquivo CSV de ocorrências (ex: `ocorrencia.csv`) configurado no caminho local.
4. Execute as células do arquivo `cenipa_machine_learning.ipynb` sequencialmente.

## 📈 Resultados e Avaliação

Os modelos são avaliados com base em:

* **Matriz de Confusão**: Para visualizar erros e acertos por classe.
* **Relatório de Classificação**: Incluindo métricas como precisão, recall e F1-score.
* **Gráfico Comparativo**: Uma visualização final que compara o desempenho de ambos os modelos para determinar qual é mais seguro/eficaz na predição.

---
