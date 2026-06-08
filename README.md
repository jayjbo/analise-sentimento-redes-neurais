# Análise de Sentimento com Redes Neurais e Regras de Negócio

Este repositório contém um projeto completo de Machine Learning e Processamento de Linguagem Natural (NLP) desenvolvido para classificar o sentimento de avaliações de produtos da Amazon. 

O grande diferencial deste projeto é a aplicação de **análise de faixas de corte (cut-offs)**, traduzindo as probabilidades matemáticas geradas pelo modelo de Inteligência Artificial em estratégias acionáveis e análise de risco para o negócio.

---

## Objetivo do Projeto

Construir um pipeline de dados capaz de ler textos em linguagem natural, vetorizá-los e classificá-los como positivos ou negativos utilizando uma Rede Neural Artificial. Além da classificação binária, o projeto propõe uma segmentação de risco populacional para guiar decisões de negócios (como automatização de marketing vs. análise manual de atendimento).

## Tecnologias e Bibliotecas Utilizadas

* **Python:** Linguagem principal do projeto.
* **Pandas & NumPy:** Manipulação de dados, cálculos e análise exploratória.
* **Scikit-Learn:** 
  * Separação de dados com `train_test_split` (estratificado).
  * Vetorização de texto com `TfidfVectorizer` (limite de 5000 features).
  * Métricas de avaliação (`classification_report`, `roc_auc_score`, `average_precision_score`).
* **TensorFlow / Keras:** Construção da arquitetura da Rede Neural Sequencial.
* **Matplotlib & Seaborn:** Visualização de dados e plotagem das distribuições de probabilidade.
* **Google Colab:** Ambiente de desenvolvimento.

---

## Arquitetura do Modelo

O modelo preditivo foi construído utilizando uma arquitetura de Rede Neural Densa (Deep Learning) com as seguintes características:

1. **Camada de Entrada (Vetorização):** Transformação dos textos em matrizes numéricas esparsas utilizando TF-IDF.
2. **Hidden Layer 1:** Camada Densa com 128 neurônios (ativação `ReLU`) e `Dropout` de 0.5 para regularização e prevenção de overfitting.
3. **Hidden Layer 2:** Camada Densa com 64 neurônios (ativação `ReLU`) e `Dropout` de 0.5.
4. **Camada de Saída:** 1 neurônio com função de ativação `Sigmoid`, retornando a probabilidade contínua (0 a 1) de a avaliação ser positiva.
5. **Otimizador e Perda:** Compilado com otimizador `Adam` e função de perda `binary_crossentropy`.

---

## O Diferencial: Tradução para o Negócio

Em vez de focar apenas em métricas tradicionais de acurácia, este projeto implementou uma lógica de **segmentação de probabilidade** para simular um cenário corporativo real. O output do modelo foi dividido em três faixas de ação:

* **Classe Negativa (Score < 10%):**
  Avaliações com altíssima probabilidade de insatisfação. Baixo risco de "Falsos Negativos", permitindo ações de retenção de clientes automatizadas.
* **Análise Manual (Score entre 10% e 90%):**
  A "zona de incerteza". Casos ambíguos com risco moderado. Essa população é direcionada para a equipe humana de Customer Success, otimizando o tempo dos colaboradores.
* **Classe Positiva (Score > 90%):**
  Certeza elevada de satisfação do cliente. Baixo risco de "Falsos Positivos", ideal para disparos automáticos de marketing ou pedidos de indicação.

---

## Como Executar o Projeto

1. Clone este repositório:
```bash
   git clone [https://github.com/seu-usuario/nome-do-repositorio.git](https://github.com/seu-usuario/nome-do-repositorio.git)
