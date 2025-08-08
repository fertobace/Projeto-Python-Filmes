# 🎬 Análise de Dados do Serviço de Streaming MAX

Este projeto realiza uma análise exploratória e estatística dos dados fornecidos pelo serviço de streaming **MAX**.  
O objetivo é identificar padrões, correlações e tendências nas avaliações e popularidade dos filmes disponíveis na plataforma.

---

## 🎯 Objetivo do Projeto
- Explorar e limpar os dados fornecidos.
- Analisar as relações entre gênero, avaliações médias no IMDb e número de votos.
- Identificar os gêneros mais bem avaliados e os menos populares.
- Fornecer insights que possam ajudar em decisões de catálogo e marketing.

---

## 📂 Dataset
- **Nome:** `data.csv`
- **Origem:** Dados fictícios simulando catálogo do serviço MAX.
- **Principais colunas:**
  - `title` — título do filme
  - `genres` — gêneros do filme
  - `imdbAverageRating` — nota média no IMDb
  - `imdbNumVotes` — número de votos no IMDb
  - `imdbId` — identificador (removido por não ser relevante)

---

## 🛠️ Etapas Realizadas
1. **Importação dos dados e bibliotecas**.
2. **Tratamento de valores nulos**:
   - Preenchimento da média em `imdbAverageRating` e `imdbNumVotes`.
   - Remoção da coluna `imdbId` por irrelevância.
3. **Análise de Gêneros**:
   - Gêneros mais bem avaliados no IMDb.
   - Gêneros com piores avaliações.
4. **Visualizações gráficas** para identificar padrões e tendências.

---

## 📈 Principais Resultados
- **Melhor avaliação média**: *Animação, Crime e Drama* (8.9).
- **Pior avaliação média**: *Família e Fantasia* (3.85).
- Gêneros mais bem avaliados tendem a ser populares entre grupos e famílias.

---

## 📊 Tecnologias Utilizadas
- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---
