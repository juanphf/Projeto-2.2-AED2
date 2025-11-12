# Análise de Rede Viária Mínima para Conexão de POIs

Este projeto utiliza a biblioteca OSMnx e algoritmos de grafos para estimar o comprimento mínimo da rede viária (em km) necessária para interligar um conjunto de Pontos de Interesse (POIs) em 8 cidades do mundo.

O Ponto de Interesse (POI) escolhido para esta análise foi **'University'** (`amenity=university`).

---

## 👨‍💻 Equipe

* **Juan Pablo** 
* **Lucas Gabriel Ferreira**

## 📺 Vídeo de Apresentação

Assista à nossa apresentação detalhada do projeto, metodologia e resultados no link abaixo:

**[Clique aqui para assistir ao vídeo (Link do Google Drive)](https://drive.google.com/file/d/10tpIeGBSqk8tP54ZoQgSFxDQgqUGYJNZ/view?usp=drive_link)**

---

## 🚀 Metodologia

Para cada uma das 8 cidades, o script principal (`projeto.ipynb`) executa os seguintes passos:

1.  **Obtenção de Dados:** Baixa a malha viária (ruas) e os POIs (Universidades) de dentro do polígono geográfico da cidade usando **OSMnx**.
2.  **Projeção:** Converte o grafo de Latitude/Longitude para um sistema métrico (UTM) para que as distâncias possam ser medidas em metros.
3.  **Cálculo de Rotas (A\*)**: Encontra o caminho de rua mais curto entre *todos os pares* de universidades. Isso é feito usando o algoritmo **A\***, que usa uma heurística de distância Euclidiana para otimizar a busca.
4.  **Otimização de Rede (MST)**: Com as distâncias reais calculadas, o script constrói uma **Árvore Geradora Mínima (MST)**. Isso nos dá a "rede" de conexões mais curta possível que interliga todos os POIs.
5.  **Análise:** O script soma o comprimento (em km) de todas as arestas da MST para encontrar a resposta final e gera métricas comparativas.

---

## 📊 Resultados

A análise resultou nos seguintes dados visuais e tabulares.

### Visualização Comparativa (Grid)

O gráfico abaixo mostra a rede de ruas (cinza), os POIs (azul) e a rede mínima calculada (vermelho) para cada uma das 8 cidades.

![Grid Comparativo das 8 Cidades](mapa.png)

### Tabela Comparativa

A tabela a seguir consolida as métricas-chave do projeto.

| Cidade | Nº de POIs | Comprimento MST (km) | km/POI | km/Aresta-MST |
|:---|---:|---:|---:|---:|
| Natal | 14 | 17.64 | 1.26 | 1.36 |
| Kyoto | 96 | 114.98 | 1.20 | 1.21 |
| Zurich | 18 | 15.72 | 0.87 | 0.92 |
| London | 142 | 195.08 | 1.37 | 1.38 |
| Caicó | 4 | 2.14 | 0.53 | 0.71 |
| Munich | 57 | 56.02 | 0.98 | 1.00 |
| Venice | 6 | 7.53 | 1.25 | 1.51 |
| Bern | 39 | 15.23 | 0.39 | 0.40 |

---

## 📈 Análise Crítica

A coluna principal é a **`Comprimento MST (km)`**, que mostra o total de quilômetros de vias necessários para conectar todas as universidades. Vemos que **Londres** (195 km) e **Kyoto** (115 km) exigem as maiores redes, o que é esperado dado o seu tamanho e o alto `Nº de POIs`.

Para uma comparação mais justa, usamos as colunas de normalização (`km/POI` e `km/Aresta-MST`). Aqui, vemos dados interessantes:

* **Berna (Bern)** se destaca com o menor `km/POI` (0.39), indicando que suas 39 universidades são muito próximas, formando a rede mais densa e eficiente do estudo.
* **Veneza (Venice)** possui o maior `km/Aresta-MST` (1.51). Embora tenha poucos POIs, a geografia única da cidade (canais) força o algoritmo A\* a encontrar rotas muito longas, aumentando a distância média de cada conexão.
* **Caicó** e **Natal** mostram como cidades de diferentes escalas no RN se comparam, onde Caicó, com 4 POIs, precisa de apenas 2.14 km de rede.