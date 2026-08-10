# Mini Guia: Fundamentos da Análise de Dados

> Este mini guia reúne os principais conceitos estudados durante o desenvolvimento deste projeto utilizando o NotebookLM como ferramenta de aprendizagem.
> O objetivo é consolidar os fundamentos da Análise de Dados em um material de consulta rápida.

---

# O que é Análise de Dados?

Análise de Dados é o processo de transformar dados brutos em informações úteis para apoiar a tomada de decisões.

Os dados podem ser comparados ao **petróleo bruto**: possuem grande valor, mas precisam ser organizados, tratados e interpretados antes de gerar conhecimento.

---

# Conceitos Fundamentais

## Dado

Qualquer registro, documento ou informação capaz de contribuir para a geração de conhecimento.

## Estatística

Ciência responsável por coletar, organizar, tratar, interpretar dados e extrapolar resultados.

Ela permite compreender grandes volumes de informação por meio de técnicas e indicadores.

## Elemento

Objeto individual pertencente ao conjunto que será estudado.

## População

Conjunto completo de elementos que se deseja analisar.

## Amostra

Parte representativa da população utilizada quando não é viável analisar todos os elementos.

Exemplo:

O IBGE utiliza amostras de domicílios para representar a população brasileira.

## Dados Quantitativos

Informações numéricas.

Exemplos:

- idade
- faturamento
- quantidade vendida

## Dados Qualitativos

Informações relacionadas a características.

Exemplos:

- cor
- categoria
- satisfação do cliente

---

# Processo de Análise de Dados

Um projeto de análise normalmente segue seis etapas.

## 1. Definição do problema

Toda análise começa com uma pergunta de negócio clara.

Exemplo:

> Por que houve queda nas vendas no último trimestre?

---

## 2. Coleta dos dados

Consiste em reunir informações provenientes de diversas fontes, como:

- planilhas
- sistemas ERP
- CRM
- bancos de dados
- APIs
- redes sociais

---

## 3. Limpeza e tratamento

Os dados reais costumam apresentar:

- duplicidades;
- valores ausentes;
- formatos incorretos;
- inconsistências.

Segundo as fontes estudadas, essa etapa pode consumir entre **60% e 80%** do tempo de um projeto.

---

## 4. Exploração e análise

Após a preparação dos dados, inicia-se a busca por:

- padrões;
- tendências;
- correlações;
- anomalias;
- métricas relevantes.

---

## 5. Visualização

Os resultados são apresentados utilizando:

- gráficos;
- tabelas;
- dashboards.

O objetivo é facilitar a compreensão das informações.

---

## 6. Interpretação e tomada de decisão

A última etapa consiste em transformar os insights obtidos em ações práticas para o negócio.

---

# Os Quatro Tipos de Análise

## Descritiva

**Pergunta:**

> O que aconteceu?

Resume acontecimentos passados utilizando indicadores e gráficos.

---

## Diagnóstica

**Pergunta:**

> Por que aconteceu?

Busca identificar as causas dos resultados observados.

---

## Preditiva

**Pergunta:**

> O que pode acontecer?

Utiliza dados históricos para estimar cenários futuros.

---

## Prescritiva

**Pergunta:**

> O que devemos fazer?

Recomenda ações para melhorar os resultados.

Exemplo:

O aplicativo Waze recomenda a melhor rota utilizando esse tipo de análise.

---

# SQL

SQL (Structured Query Language) é a linguagem utilizada para consultar bancos de dados relacionais.

Permite:

- consultar informações;
- filtrar registros;
- relacionar tabelas;
- inserir dados;
- atualizar registros;
- excluir informações.

## Analogia

Imagine um grande arquivo cheio de gavetas.

- O banco de dados é o armário.
- As tabelas são as gavetas.
- Os registros são as fichas.
- O SQL é a linguagem utilizada para solicitar ao arquivista exatamente qual informação deve ser encontrada.

---

# Python para Dados

Python é uma linguagem muito utilizada devido à sua simplicidade e ao seu amplo ecossistema de bibliotecas.

## Manipulação de dados

- Pandas
- NumPy

## Estatística

- SciPy
- StatsModels

## Visualização

- Matplotlib
- Seaborn
- Plotly

## Machine Learning

- Scikit-Learn
- TensorFlow
- PyTorch
- Keras

---

# ETL

ETL significa:

## Extract

Extrair dados de diferentes fontes.

## Transform

Limpar, organizar e padronizar os dados.

## Load

Carregar os dados preparados para um ambiente de análise.

Esse processo garante qualidade e consistência das informações.

---

# Modelagem Dimensional

A modelagem dimensional organiza os dados para facilitar análises.

Os principais componentes são:

## Tabelas Fato

Armazenam eventos ocorridos.

Exemplos:

- vendas;
- pedidos;
- entregas.

## Tabelas Dimensão

Fornecem contexto para os fatos.

Exemplos:

- clientes;
- produtos;
- tempo;
- vendedores.

---

# Excel x Power BI

## Excel

Indicado para:

- análises rápidas;
- simulações;
- cálculos;
- pequenas bases de dados.

---

## Power BI

Mais indicado para:

- dashboards;
- atualização automática;
- integração com diversas fontes;
- grandes volumes de dados.

---

# Storytelling com Dados

Storytelling consiste em comunicar informações por meio de uma narrativa clara.

Não basta apresentar números.

É necessário transformar os dados em informações compreensíveis para apoiar decisões.

---

# Competências Importantes para um Analista de Dados

Além de Python e SQL, é importante desenvolver conhecimentos em:

- Estatística;
- Matemática básica;
- ETL;
- Limpeza de dados;
- Modelagem dimensional;
- Visualização de dados;
- Storytelling;
- Business Intelligence;
- Conhecimento de negócio;
- Pensamento analítico.

---

# Trilha de Estudos Recomendada

## Etapa 1

Fundamentos de Estatística.

- população;
- amostra;
- tipos de dados.

---

## Etapa 2

Processo completo da análise de dados.

- coleta;
- limpeza;
- exploração;
- visualização.

---

## Etapa 3

Python.

- variáveis;
- estruturas de dados;
- funções;
- bibliotecas.

---

## Etapa 4

SQL.

- SELECT(Selecionar);
- WHERE(Onde);
- GROUP BY(Agrupar;
- JOIN(Juntar).

---

## Etapa 5

ETL e Modelagem de Dados.

---

## Etapa 6

Power BI.

- dashboards;
- indicadores;
- visualizações.

---

## Etapa 7

Storytelling.

- comunicação;
- apresentação de resultados.

---

# Principais Aprendizados

Ao longo deste estudo foi possível compreender que a Análise de Dados vai muito além da utilização de ferramentas.

Um bom profissional precisa:

- compreender o problema de negócio;
- coletar dados confiáveis;
- preparar os dados corretamente;
- identificar padrões;
- comunicar resultados de forma clara;
- apoiar decisões baseadas em evidências.

Esses fundamentos constituem a base para carreiras em Business Intelligence, Ciência de Dados e Engenharia de Dados.

---

# Conclusão

O uso do NotebookLM permitiu transformar diversas fontes de estudo em um material estruturado, 
facilitando a compreensão dos conceitos fundamentais da Análise de Dados e apoiando a organização do conhecimento adquirido ao longo deste projeto.
