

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
```

## 🛠️ Requisitos e Compilação

* Compilador `g++` com suporte a **C++11** (`-std=c++11`).
* Ambiente Linux / WSL / macOS com utilitários padrão (`make`, `diff`, `zip`).

- **Para compilar os dois executáveis sem avisos:**

```bash
make
```
- **Para forçar uma recompilação limpa do zero:**
```bash
make clean && make
```

## 🚀 Como Rodar
Ambos os programas recebem exatamente dois argumentos na linha de comando: o caminho do arquivo de entrada e o caminho do arquivo de saída.
```bash
./solucao1 <arquivo_entrada> <arquivo_saida>
./solucao2 <arquivo_entrada> <arquivo_saida>
```
- **1. Rodando em um único arquivo de teste**
Exemplo com o cenário palestras_mostra_ufv.txt:
```bash
./solucao1 testes/validos/palestras_mostra_ufv.txt saida1.txt
./solucao2 testes/validos/palestras_mostra_ufv.txt saida2.txt
```
Para visualizar as saídas e comparar as diferenças (espera-se a mesma programação ótima e menor contagem de nós na solucao2):
```bash
cat saida1.txt
echo "---"
cat saida2.txt
diff -u saida1.txt saida2.txt || true
```
- **2. Rodando todos os testes válidos em lote**
Para executar e comparar solucao1 e solucao2 em todos os arquivos de testes/validos/:
```bash
for arq in testes/validos/*.txt; do
  echo "=== $arq ==="
  ./solucao1 "$arq" /tmp/s1.txt && ./solucao2 "$arq" /tmp/s2.txt
  diff -u /tmp/s1.txt /tmp/s2.txt || true
  cat /tmp/s2.txt
done
rm -f /tmp/s1.txt /tmp/s2.txt
```
- **3. Testando entradas inválidas e tratamento de erros**
Em caso de erro de arquivo ou entrada inválida, os programas exibem a mensagem de erro no stderr e encerram com código de saída 1:
```bash
./solucao1 testes/invalidos/arquivo_inexistente.txt /tmp/erro.txt
echo "Código de saída: $?"
```

## 🧠 Memória e Tratamento de Exceções
- **Gerenciamento de memória:** Os nós da árvore são alocados dinamicamente com new e liberados recursivamente no destrutor de ArvoreDecisao, evitando vazamentos mesmo quando exceções são disparadas durante a execução.

- **Exceções:** O fluxo principal valida a quantidade de argumentos (argc != 3) e captura exceções padronizadas (ArquivoException, EntradaInvalidaException e std::exception), imprimindo a mensagem em std::cerr e retornando 1.

