

# TP3 — Otimização de Grade de Palestras (Força Bruta vs. Backtracking)

Projeto desenvolvido para a disciplina **INF112**, focado na seleção ótima de palestras dentro de um tempo limite disponível para maximizar o público total. O trabalho compara duas abordagens clássicas de exploração do espaço de busca usando árvores de decisão alocadas dinamicamente em C++:

* **`solucao1` (Força Bruta):** Explora exaustivamente as combinações possíveis na árvore de decisão.
* **`solucao2` (Backtracking):** Aplica poda durante a construção da árvore ao detectar ramos que ultrapassam o tempo disponível, reduzindo drasticamente o número de nós criados e mantendo exatamente o mesmo resultado ótimo.

---

## 📁 Estrutura do Projeto

```text
tp3/
├── include/               # Arquivos de cabeçalho (.hpp)
│   ├── arvoredecisao.hpp
│   ├── excecoes.hpp
│   ├── gerenciadorarquivo.hpp
│   └── palestra.hpp
├── src/                   # Implementações das classes (.cpp)
│   ├── arvoredecisao.cpp
│   ├── excecoes.cpp
│   ├── gerenciadorarquivo.cpp
│   └── palestra.cpp
├── testes/
│   ├── validos/           # Casos de entrada válidos e casos de borda
│   └── invalidos/         # Cenários de erro para validação de exceções
├── Makefile               # Regras de compilação (g++ -std=c++11 -Wall -Wextra -Iinclude)
├── solucao1.cpp           # Executável da abordagem por Força Bruta
├── solucao2.cpp           # Executável da abordagem por Backtracking
└── README.md
