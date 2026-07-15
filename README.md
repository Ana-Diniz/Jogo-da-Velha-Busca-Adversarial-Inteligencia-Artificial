# Trabalho 1: Busca Adversarial — Jogo da Velha Generalizado
**Disciplina:** Inteligência Artificial (2026)  
**Instituição:** UNESP - Instituto de Geociências e Ciências Exatas (IGCE), Rio Claro  

---

## 👥 Autoras
* Ana Maria Diniz da Costa
* Eduarda Moreira da Silva
* Elisa Yamashita Rodrigues
* Pamela Rosa de Oliveira

---

## 🎯 Proposta do Trabalho
O objetivo deste trabalho prático foi desenvolver e analisar comparativamente três algoritmos de busca aplicados ao **Jogo da Velha generalizado**: **Minimax**, **Poda Alfa-Beta** e **A***. 

A análise consistiu em:
1. **Reutilizar e adaptar** a estrutura de código em C vista em aula, incluindo o gerenciamento do tabuleiro (`board.c` / `board.h`) e o algoritmo Minimax padrão (`minimax.c` / `minimax.h`).
2. **Implementar** o algoritmo de **Poda Alfa-Beta** para otimização do espaço de busca adversarial.
3. **Implementar** o algoritmo **A*** utilizando uma heurística admissível baseada no número mínimo de marcações necessárias para fechar uma linha vencedora desimpedida pelo oponente.
4. **Analisar o desempenho** quantificando o custo computacional (tempo de execução e número de nós explorados) variando o nível de marcações iniciais no tabuleiro (de 1 a 4 marcas).
5. **Realizar um torneio cruzado** de partidas por par de algoritmos para avaliar a taxa de vitória e a qualidade de jogo de cada estratégia.

---

## 🛠️ Metodologia e Modelagem

O tabuleiro é representado como uma matriz 3×3 de caracteres, onde:
* 'x' representa o jogador MAX (inicial)
* 'o' representa o jogador MIN
* '_' representa uma célula vazia

A função de utilidade retorna +10 se MAX vence, -10 se MIN vence e 0 para empates ou partidas em andamento.

### 💻 Implementação dos Algoritmos

#### 1. Minimax
Busca exaustiva em profundidade que assume comportamento ótimo de ambos os jogadores.
* **Complexidade temporal:** O(m^p), onde m é o fator de ramificação e p é a profundidade máxima.

#### 2. Poda Alfa-Beta
Otimização do Minimax que carrega os parâmetros adicionais alfa (melhor valor para MAX) e beta (melhor valor para MIN). O algoritmo poda subárvores inteiras que não influenciariam o resultado final.
* **Complexidade temporal:** O(m^(p/2)) no melhor caso.

#### 3. Algoritmo A*
Busca heurística baseada na função de avaliação f(n) = g(n) + h(n), onde g(n) é o custo do caminho (número de marcações feitas) e h(n) é a heurística admissível.
* **Cálculo da Heurística h(n):** Avalia as linhas de vitória que não foram bloqueadas pelo oponente. A estimativa é o número de peças faltantes para preencher aquela linha.
* **Característica:** Como o A* foca apenas no seu objetivo de vitória rápida, ele desconsidera completamente os movimentos do adversário (joga de maneira puramente ofensiva).
* **Complexidade temporal:** O(b^d), onde b é o fator de ramificação e d é a profundidade da solução.

---

## 📊 Resultados Obtidos (Execução Real)

Os testes foram executados utilizando um processador Windows de arquitetura x86/x64 através do terminal MINGW64, avaliando 50 posições aleatórias por nível de marcação inicial sob 5 sementes geradoras distintas (seeds: 42, 7, 123, 2024 e 999).

### 1. Tempo de Execução Médio por Chamada (segundos)
| Marcações Iniciais | Minimax (s) | Alfa-Beta (s) | A* (s) |
| :---: | :---: | :---: | :---: |
| **1** | 1.616e-03 ± 4.64e-04 | 1.500e-04 ± 2.48e-05 | 4.043e-06 ± 3.42e-06 |
| **2** | 1.400e-04 ± 9.14e-05 | 2.146e-05 ± 5.70e-06 | 1.020e-06 ± 4.49e-07 |
| **3** | 1.289e-05 ± 4.23e-06 | 4.271e-06 ± 1.13e-06 | 8.568e-07 ± 3.77e-07 |
| **4** | 1.860e-06 ± 5.59e-07 | 1.045e-06 ± 2.12e-07 | 5.287e-07 ± 2.97e-07 |

### 2. Média de Nós Explorados por Chamada
| Marcações Iniciais | Minimax | Alfa-Beta | A* |
| :---: | :---: | :---: | :---: |
| **1** | 61014.4 ± 446.9 | 6679.7 ± 244.5 | 9.1  ± 0.5 |
| **2** | 7617.3  ± 152.9 | 1833.6 ± 65.2  | 4.2  ± 0.1 |
| **3** | 1090.6  ± 26.0  | 408.2  ± 19.8  | 4.1  ± 0.4 |
| **4** | 181.7   ± 8.2   | 113.0  ± 5.8   | 2.4  ± 0.1 |

### 3. Speedup Relativo ao Minimax (Melhoria de Desempenho)
| Marcações Iniciais | Tempo AB / MM | Nós AB / MM | Tempo A* / MM | Nós A* / MM |
| :---: | :---: | :---: | :---: | :---: |
| **1** | 10.8x | 9.1x | 399.6x | 6719.6x |
| **2** | 6.5x  | 4.2x | 137.3x | 1831.1x |
| **3** | 3.0x  | 2.7x | 15.0x  | 268.9x  |
| **4** | 1.8x  | 1.6x | 3.5x   | 76.2x   |

### 4. Torneio Cruzado (100 partidas por par)
| Jogador X (1º) | Jogador O (2º) | Vitórias X | Vitórias O | Empates | % Vitória X | % Vitória O | % Empate |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Minimax** | **Minimax** | 31 | 0 | 69 | 31.0% | 0.0% | 69.0% |
| **Minimax** | **AlfaBeta** | 35 | 0 | 65 | 35.0% | 0.0% | 65.0% |
| **Minimax** | **AStar** | 99 | 0 | 1 | 99.0% | 0.0% | 1.0% |
| **AlfaBeta** | **Minimax** | 33 | 0 | 67 | 33.0% | 0.0% | 67.0% |
| **AlfaBeta** | **AlfaBeta** | 39 | 0 | 61 | 39.0% | 0.0% | 61.0% |
| **AlfaBeta** | **AStar** | 96 | 0 | 4 | 96.0% | 0.0% | 4.0% |
| **AStar** | **Minimax** | 21 | 54 | 25 | 21.0% | 54.0% | 25.0% |
| **AStar** | **AlfaBeta** | 23 | 65 | 12 | 23.0% | 65.0% | 12.0% |
| **AStar** | **AStar** | 93 | 7 | 0 | 93.0% | 7.0% | 0.0% |

### 5. Consolidação de Resultados do Torneio
| Algoritmo | Vitórias | Derrotas | Empates | Taxa de Vitória |
| :--- | :---: | :---: | :---: | :---: |
| **AlfaBeta** | 233 | 97 | 270 | 38.83% |
| **Minimax** | 219 | 85 | 296 | 36.50% |
| **AStar** | 144 | 414 | 42 | 24.00% |

---

## 📈 Discussão Técnica e Conclusões

* **Poda Alfa-Beta vs Minimax:** A implementação da Poda Alfa-Beta provou ser extremamente vantajosa. Em estados mais complexos (apenas 1 marcação inicial), o algoritmo reduziu em **9.1x o total de nós avaliados**, executando **10.8x mais rápido** que o Minimax sem perder qualquer qualidade de escolha de jogo. No torneio, ambos performaram de forma equivalente, apresentando taxas de vitória muito próximas de 0% para o segundo jogador, corroborando o aspecto ótimo comum de suas tomadas de decisão.
* **O Custo da Velocidade do A\*:** O A* sobressaiu-se como o algoritmo mais rápido por chamada, reduzindo em **6719.6x o número de nós explorados** se comparado ao Minimax em tabuleiros abertos. Entretanto, por ignorar os movimentos defensivos, a abordagem sofreu derrotas em mais de **96% das partidas** quando enfrentou jogadores ótimos.
* **O Caso A* vs A*:** No confronto direto onde nenhum dos oponentes utiliza táticas de interceptação defensiva, **não foram registrados empates**. Quem obteve o primeiro movimento (MAX) faturou **93% das vitórias**, comprovando que a corrida pela meta sem defesa beneficia severamente a iniciativa do primeiro jogador.

---

## 🚀 Como Executar o Projeto

1. Certifique-se de possuir o compilador `gcc` instalado.
2. Devido a diferenças ambientais do terminal em Windows (`Git Bash`), compile diretamente via linha de comando para linkar as variáveis globais de contagem de nós:
   ```bash
   gcc -O3 códigos/board.c códigos/nodes.c códigos/minimax.c códigos/alphabeta.c códigos/astar.c códigos/benchmark.c -o benchmark.exe
