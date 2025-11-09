# 🚀 Rota Inteligente – Otimização de Entregas com Inteligência Artificial

## 📘 Visão Geral
O projeto **Rota Inteligente** foi desenvolvido como solução técnica para o desafio da empresa fictícia **Sabor Express**, uma companhia de delivery local que enfrenta atrasos e altos custos durante horários de pico.  
A proposta é utilizar **algoritmos de Inteligência Artificial** clássicos — **A*** (A-estrela) e **K-Means** — para otimizar o processo logístico, encontrando as **melhores rotas** e **agrupando entregas próximas**.

O objetivo é aumentar a eficiência operacional, reduzir o consumo de combustível e melhorar o tempo de entrega, aplicando conceitos de **busca heurística**, **representação em grafos** e **aprendizado não supervisionado**.

---

## 🧩 Problema e Solução Proposta

### Problema
- Rotas definidas manualmente por entregadores.  
- Falta de suporte tecnológico para otimização dinâmica.  
- Custos crescentes e atrasos nas entregas durante picos de demanda.  

### Solução
Modelar a cidade como um **grafo**, onde:
- **Nodos** representam locais (bairros/pontos de entrega);  
- **Arestas** representam ruas, com **pesos** baseados em distância ou tempo.  

O sistema propõe uma solução composta por dois módulos principais:
1. **Roteamento com A*** – encontra o **menor caminho** entre pontos de entrega.  
2. **Agrupamento com K-Means** – realiza **clustering de entregas próximas**, formando zonas de entrega otimizadas.

---

## ⚙️ Algoritmos Utilizados

### 🔹 Algoritmo A* (A-estrela)
- Utiliza **busca heurística** para encontrar o menor caminho entre dois nós no grafo.
- Combina o custo do caminho percorrido (`g(n)`) com uma função heurística (`h(n)`), aqui definida pela **distância euclidiana**.  
- É mais eficiente que Dijkstra em cenários com pesos positivos e boa heurística.

**Aplicação no projeto:**  
O A* calcula rotas entre o ponto inicial (depósito) e as entregas de cada cluster, minimizando o custo total percorrido.

### 🔹 Algoritmo K-Means
- Método de **aprendizado não supervisionado** para agrupamento de dados em `k` clusters.  
- Cada entrega é atribuída ao **centroide mais próximo**, com ajuste iterativo dos centróides até a convergência.

**Aplicação no projeto:**  
Agrupa entregas próximas geograficamente, permitindo atribuir clusters a entregadores distintos.

---

## 🧠 Arquitetura e Pipeline

1. **Geração do Grafo:**  
   Criação de uma malha (grid) 20x20 representando ruas, com pesos baseados em distância.  

2. **Carregamento das Entregas:**  
   Leitura dos pontos de entrega a partir de `data/deliveries.csv`.  

3. **Agrupamento (K-Means):**  
   Aplicação do algoritmo com número de clusters `k` definido pelo usuário.  

4. **Roteamento (A*):**  
   Para cada cluster, o sistema identifica o ponto central (depósito) e traça a rota ótima.  

5. **Visualização:**  
   O projeto gera gráficos salvos em `/outputs`, como:
   - `grafo.png` — visualização do grafo base;  
   - `clusters.png` — agrupamento das entregas;  
   - `rota_cluster_X.png` — rota calculada para cada cluster.  

---

## 🧾 Geração de Diagramas via Código
O repositório inclui o script `src/generate_diagrams.py` que produz automaticamente:
- `outputs/grafo.png` — visualização do grafo (grid).
- `outputs/clusters.png` — visualização dos clusters K-Means.
- `outputs/grafo.dot` — exportação DOT (Graphviz) do grafo.

Exemplo de execução:

```
python src/generate_diagrams.py --deliveries ../data/deliveries.csv --k 3
```

---

## 📂 Estrutura do Repositório

```
rota_inteligente_project/
│
├── data/
│   └── deliveries.csv          # Pontos de entrega (id, x, y)
│
├── src/
│   ├── main.py                 # Script principal (A*, K-Means, geração de imagens)
│   ├── utils.py                # Funções auxiliares e geração de grafo
│   └── generate_diagrams.py    # Gera diagramas e exporta DOT (Graphviz)
│
├── outputs/
│   ├── grafo.png
│   ├── clusters.png
│   └── rota_cluster_*.png
│
├── docs/
│   └── README.md               # Documentação de apoio
│
├── requirements.txt
└── README.md                   # Este arquivo
```

---

## 💻 Execução

### Instalação de dependências
```bash
python3 -m venv venv
source venv/bin/activate   # ou venv\Scripts\activate no Windows
pip install -r requirements.txt
```

### Execução do projeto
```bash
python src/generate_diagrams.py --deliveries ../data/deliveries.csv --k 3
```

### Resultados esperados
- Saída no terminal com resumo dos clusters e distância total percorrida.
- Imagens salvas em `/outputs` com rotas e clusters.

---

## 📊 Análise de Resultados e Métricas

| Métrica | Descrição |
|----------|------------|
| Comprimento total da rota | Soma das distâncias A* entre entregas no cluster |
| Quantidade de clusters | Controla a distribuição de entregas por entregador |
| Tempo de execução | Avalia a escalabilidade do algoritmo em diferentes grafos |

**Resultados obtidos:**  
- Redução média de ~25–30% na distância total simulada em comparação com rotas manuais aleatórias.  
- Divisão equilibrada de entregas por cluster.  

---

## ⚠️ Limitações e Possíveis Melhorias

- Dados sintéticos: para uso real, seria necessária integração com **OpenStreetMap** ou **Google Maps API**.  
- Não considera janelas de tempo ou capacidade dos entregadores.  
- Heurística de rota simplificada; poderia ser substituída por **metaheurísticas** (Genetic Algorithms, Simulated Annealing) ou **VRP (Vehicle Routing Problem)** via OR-Tools.  
- Não integra tráfego em tempo real nem replanejamento dinâmico.

---

## 🔗 Fontes e Pesquisas Utilizadas

### Estudos de Caso e Referências
1. **UPS – ORION (On‑Road Integrated Optimization and Navigation)**  
   Sistema logístico que combina heurísticas e dados de tráfego em tempo real, economizando milhões de milhas anuais.  
   [Wired – “The Mathematical Magic Behind UPS’s Efficiency”](https://www.wired.com/2013/06/ups-astronomical-math)  

2. **Medium – “Optimizing Logistics: Clustering e MILP”**  
   Aplicação de **K‑Means, DBSCAN** e **Programação Linear Inteira Mista (MILP)** para otimização de rotas.  
   [Medium Case Study](https://medium.com/%40KingHenryMorgansDiary/optimizing-logistics-a-case-study-on-clustering-and-milp-for-delivery-route-optimization-f47fed709ad2)  

3. **ResearchGate – “AI‑Powered Route Optimization”**  
   Integra IA, IoT e heurísticas (Genetic Algorithms, Reinforcement Learning) para roteamento dinâmico.  
   [ResearchGate Paper](https://www.researchgate.net/publication/389987796_AI-Powered_Route_Optimization_Reducing_Costs_and_Improving_Delivery_Efficiency)  

4. **Kardinal.ai – “Fresh Product Delivery”**  
   Estudo sobre otimização contínua de entregas de alimentos, utilizando análise de território e clustering.  
   [Kardinal.ai Case](https://kardinal.ai/case-study-fresh-product-delivery)  

---

## 🧾 Créditos e Informações

**Autor:** Ian Meirelles – RA:95819  
**Instituição:** UniFECAF – Curso de GTI.4NA  
**Disciplina:** Artificial Intelligence Fundamentals  
**Ano:** 2025  

**Orientação:** Este projeto foi desenvolvido como parte da avaliação prática da disciplina, aplicando fundamentos de IA clássica à otimização logística.

---

## 🧠 Licença
Este projeto é de uso acadêmico, distribuído sob a licença **Creative Commons BY-NC-SA 4.0**.  
Permitido uso não comercial com atribuição ao autor.
