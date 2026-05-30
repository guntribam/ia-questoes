# Estrutura de dados e algoritmos

Item **5** do edital de TI.

## Recorte do edital

> **5. Estrutura de dados e algoritmos:** Busca sequencial e busca binária sobre arrays;
> Ordenação (métodos da bolha, ordenação por seleção, ordenação por inserção), lista encadeada,
> pilha, fila e noções sobre árvore binária.

## Escopo de geração (a detalhar no prompt da matéria)

- **Busca:** sequencial (linear) × **binária** (pré-requisito: array ordenado); custo de cada uma.
- **Ordenação:** **bolha (*bubble*)**, **seleção**, **inserção** — funcionamento passo a passo, número de comparações/trocas, estabilidade, complexidade O(n²).
- **Estruturas lineares:** **lista encadeada** (simples/dupla), **pilha** (LIFO), **fila** (FIFO) — operações e aplicações.
- **Árvores:** **noções sobre árvore binária** (terminologia, percursos pré/in/pós-ordem, BST — noção).
- **Análise:** noção de complexidade (Big-O) aplicada às operações acima.

> **Estilo CESGRANRIO típico:** rastrear o estado da estrutura (pilha/fila/lista) ou a saída
> de um algoritmo de ordenação/busca passo a passo. Calibra bem com leitura de código.

## Status — 3 prompts (estudo separado por assunto)

A matéria foi **dividida em 3 prompts independentes**, cada um seções 1–6 sobre o `../master_prompt.md`,
para o aluno estudar um assunto por vez (cole apenas o do assunto desejado numa conversa nova):

| Prompt | Assunto | Calibração (seção 6) |
|---|---|---|
| [`busca.md`](busca.md) | Busca sequencial e binária | pior caso 1+⌊log₂N⌋, rastreio de `mid`, engenharia reversa, array × lista |
| [`ordenacao.md`](ordenacao.md) | Bolha, seleção, inserção | trocas/comparações, estado após k passadas, complexidade/escala, identificação |
| [`estruturas.md`](estruturas.md) | Lista encadeada, pilha, fila, árvore | LIFO/FIFO, rastreios, RPN/permutação, BST degenerada × balanceada |

Todos calibrados com banco CESGRANRIO (várias questões do próprio BB).
