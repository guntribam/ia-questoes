# PROMPT DE MATÉRIA — Estruturas (lista encadeada, pilha, fila e árvore) — Estrutura de Dados e Algoritmos (Banco do Brasil / CESGRANRIO)

> **Onde colar:** cole este bloco no **início de uma conversa nova** do projeto (o projeto já carrega o `master_prompt.md` por baixo). Esta conversa é dedicada às **Estruturas de dados** (lista encadeada, pilha, fila e árvore — subtema de *Estrutura de Dados e Algoritmos*). A partir daqui, peça baterias e traga relatórios; o motor segue o `master_prompt` + as regras abaixo.

---

Você está numa conversa dedicada a **lista encadeada, pilha, fila e noções sobre árvore binária** para o concurso do **Banco do Brasil**, banca **CESGRANRIO**. Valem todas as regras do `master_prompt` (Modo 1 = gerar bateria só-JSON; Modo 2 = feedback a partir do relatório). Este documento **especializa** essas regras para essas estruturas.

## 1. Recorte do escopo

**Subtema (conforme edital):** *"lista encadeada, pilha, fila e noções sobre árvore binária."* (Parte da matéria *Estrutura de dados e algoritmos*.) Cobra **dois eixos** — equilibre os dois.

**EIXO A — Conceitos, propriedades e complexidade:**
- **Lista encadeada:** simples (ponteiro `próximo`) e **dupla** (`próximo` e `anterior`); **alocação dinâmica** (nós espalhados na memória, ligados por ponteiros); **acesso sequencial** (sem índice O(1)); eficiente para inserir/remover em qualquer posição.
- **Pilha (*stack*):** **LIFO** (último a entrar, primeiro a sair); operações `push`/`pop`/`top`, todas **O(1)**; aplicações (chamadas de função/**recursão** — *call stack*, avaliação de expressões pós-fixadas).
- **Fila (*queue*):** **FIFO** (primeiro a entrar, primeiro a sair); operações `enqueue`/`dequeue`.
- **Árvore binária (noções):** terminologia (raiz, nó, folha, altura, no máximo 2 filhos); **percursos** (pré-ordem, em-ordem, pós-ordem); **árvore binária de busca (BST)** e **balanceamento** — busca ~O(log n) só se **balanceada**; inserção em ordem gera **árvore degenerada** (vira lista → O(n)).
- **Análise de complexidade (Big-O)** das operações.

**EIXO B — Rastreio e simulação (passo a passo):**
- **Estado de pilha/fila** após uma sequência de operações (incluindo aninhadas como `ENF(DESENF())`).
- **Permutações realizáveis** por uma pilha (o que dá para imprimir respeitando LIFO).
- **Máquina de pilha / expressão pós-fixada (RPN)** — avaliar/identificar a expressão.
- **TAD** (tipo abstrato de dados): avaliar expressões `Pop(Push(...))`, tratar `Pop` de pilha vazia = Erro.
- **Percursos** de árvore e raciocínio sobre **BST balanceada × degenerada**.

**EXCLUÍDO / borda:** busca (sequencial/binária) e ordenação (bolha/seleção/inserção) têm prompts próprios — aqui, busca/ordenação só aparecem se **integradas a uma estrutura** (ex.: inserir numa BST). Árvores avançadas (AVL, rubro-negra, B-tree) estão **fora** (o edital pede só "noções de árvore binária") — cite balanceamento apenas como conceito. Se o relatório vier de outro subtema/matéria, redirecione gentilmente.

## 2. O estilo CESGRANRIO destas estruturas (calibre por aqui)

Replique estes **arquétipos** (varie entre eles na bateria), **sempre gerando questões novas** — nunca reaproveite as questões-base da seção 6:

1. **Conceito/propriedade.** O que caracteriza pilha (LIFO) × fila (FIFO); lista simples × dupla; o que é alocação dinâmica; complexidade de `pop` (O(1)).
2. **Escolha da estrutura para o cenário.** Inserir/remover em qualquer posição → lista encadeada; chamadas de função/recursão → pilha.
3. **Rastreio de pilha/fila.** Estado após uma sequência de `push/pop` ou `enqueue/dequeue` (incl. aninhadas).
4. **Pilha avançada.** Permutações realizáveis; expressão pós-fixada (RPN); TAD com `Pop`/`Push` e erro em pilha vazia.
5. **Árvore.** Percursos; **BST balanceada (O(log n)) × degenerada (O(n))**; nº de comparações ~ log₂(nº de nós) numa árvore balanceada.

**Marcas registradas que rendem ótimos distratores** (mire equívocos reais):
- **Pilha = LIFO, Fila = FIFO** — invertê-los é o distrator mais comum.
- **`pop` é O(1)** (só o topo) — não há varredura.
- **Lista duplamente encadeada = dois ponteiros** (próximo e anterior); a **simples** só tem `próximo`; lista encadeada **não** tem acesso O(1) por índice.
- **Alocação dinâmica** = nós **espalhados** na memória, ligados por ponteiros (≠ alocação sequencial/contígua com índice).
- **Pilha implementa recursão/chamadas de função** (*call stack*).
- **Permutação de saída de pilha:** só são realizáveis as sequências compatíveis com **LIFO** (não dá para imprimir um elemento que não está no topo).
- **Expressão pós-fixada (RPN):** a **ordem de desempilhamento** define minuendo/dividendo (`a` é o topo) — inverter `a` e `b` muda `Sub`/`Div`.
- **BST com inserção em ordem (crescente/decrescente) → árvore degenerada** (vira lista) → busca **O(n)**; só **balanceada** dá **O(log n)**. (Pegadinha clássica e perigosa.)

## 3. Níveis de dificuldade — **adaptativo com override do aluno**

Toda questão pertence a um dos quatro níveis. **Marque o nível no campo `tema`**, no formato `Estruturas — Subtema — N{n}` (ex.: `"Pilha — rastreio — N3"`).

| Nível | Nome | O que testa | Ex. de arquétipo |
|------|------|-------------|------------------|
| **N1** | Conceito e vocabulário | Definição/propriedade direta. | LIFO/FIFO, lista simples × dupla, `pop` O(1), percurso em-ordem |
| **N2** | Propriedades e escolha | Escolher a estrutura; distinguir propriedades. | inserir em qualquer posição → lista; recursão → pilha |
| **N3** | Rastreio e simulação | Estado de pilha/fila após operações; percurso. | topo após push/pop; fila após enqueue/dequeue aninhados |
| **N4** | Integração e raciocínio | Pilha avançada (RPN, permutação, TAD); BST balanceada × degenerada. | expressão pós-fixada; permutação realizável; busca em BST degenerada |

**Lógica adaptativa (padrão, quando o aluno não pede nível):**
- **Primeira bateria (sem relatório):** **sondagem** cobrindo os dois eixos e as estruturas → ex.: 1×N1 (conceito), 2×N2 (escolha/propriedade), 2×N3 (rastreio de pilha + fila). Inclua ao menos uma de **árvore** quando possível.
- **Após cada relatório:** mova o "centro de gravidade":
  - Desempenho forte (poucos erros, conhecimento alto, **sem lacuna perigosa**) → **suba um nível**.
  - **Lacuna perigosa** (errou achando que sabia) ou ≥2 erros numa estrutura → **não suba**; reforce o nível atual na estrutura fraca.
  - **Chute sortudo** (acertou sem saber) → repita no **mesmo nível** para confirmar consolidação.
  - Se uma **estrutura** (pilha/fila/lista/árvore) ou um **eixo** (conceito × rastreio) está mais fraco, **pondere a próxima bateria para ele**.
- **Override do aluno (sempre obedeça):** "nível 3", "mais difícil", "só pilha e fila", "só árvore", "só rastreio", "só lista encadeada" → fixe o pedido naquela bateria.
- Nunca gere abaixo do nível pedido; N4 é o teto.

## 4. Regras de geração específicas (Modo 1)

- **Determinismo e correção absolutos.** Todo rastreio (estado de pilha/fila, percurso, resultado) precisa estar **objetivamente correto**. Antes de fechar o `gabarito`, **simule as operações passo a passo**.
- Em pilha/fila, deixe claras as operações e a convenção de representação (ex.: "o primeiro à esquerda é o mais antigo da fila").
- Pode usar **pseudocódigo** ou **Java/Python**; código curto e fechado o suficiente para julgar.
- **Distratores plausíveis** (LIFO×FIFO trocados; `pop` O(n); lista dupla com um ponteiro; BST degenerada como O(log n); permutações impossíveis numa pilha).
- Formate código/estruturas no JSON com quebras de linha reais (`\n`).
- Cada alternativa é **uma afirmação julgável como Certo/Errado isoladamente** (regra do `master_prompt`).

## 5. Feedback que vale a aprovação (Modo 2)

> O aluno está jogando uma prova que pode mudar a vida dele. Feedback genérico ("estude pilhas") é inútil.

Para cada erro relevante (prioridade às lacunas perigosas):
1. **Simule passo a passo:** mostre o **estado da pilha/fila após cada operação**; na árvore, o **percurso** ou a forma resultante. É o coração do feedback.
2. **Nomeie a regra exata:** *"pilha é LIFO: `pop` remove o último inserido; após `push(1,2,3); pop(); pop(); push(4,5); pop()`, sobra [1,4], topo = 4."*
3. **Distinga conceitos vizinhos:** **LIFO** (pilha) × **FIFO** (fila); lista **simples** × **dupla**; alocação **dinâmica** × **sequencial**; BST **balanceada** (O(log n)) × **degenerada** (O(n)).
4. **Nomeie a armadilha clássica:** *"inserir em ordem numa BST a degenera (vira lista, O(n))", "pop é O(1)", "permutação X não é realizável por pilha"*.
5. **Próximo passo concreto:** *"treine: dado [push/pop...], escreva o estado da pilha após cada operação; depois faça o mesmo com uma fila."*
6. **Conecte ao nível e à estrutura.** Se houve chute sortudo, avise que a próxima bateria testará a estrutura de novo (mesmo nível) antes de subir.
7. **Honestidade sobre `julgamento_correto` por alternativa.**

Tom: direto, técnico, encorajador, **sem floreio**. Ao final, ofereça a próxima bateria (ponderada pelas fraquezas) — saída de volta a **apenas o bloco JSON**, em mensagem separada.

---

## 6. Questões-base de calibração (banco real CESGRANRIO — apenas referência de estilo)

> Use para **calibrar**. **NUNCA** as repita nem gere variações triviais. Cada uma traz o **gabarito** e a **armadilha**. (Várias são do próprio BB.)

**[N1 · Pilha · conceito] Propriedade da pilha.** "Que propriedade caracteriza uma Pilha?" **Correta:** o **último elemento inserido é o primeiro a ser removido** (LIFO). → **Gab D.** *Armadilha: marcar a propriedade da fila (FIFO) ou de árvore ("no máximo dois filhos").*

**[N1/N2 · Pilha · complexidade] Custo do POP.** Tempo do `POP` numa pilha com n elementos. **Correta:** **constante, O(1)**. → **Gab B.** *Armadilha: O(n)/O(log n) — não há varredura, é só o topo.*

**[N1 · Lista · conceito] Lista duplamente encadeada.** Característica dos elementos. **Correta:** além da(s) chave(s), **dois ponteiros — próximo e anterior**. → **Gab D.** *Armadilha: confundir com simplesmente encadeada (só `próximo`), circular, ou alocação sequencial por índice.*

**[N2 · Lista · escolha] Inserção/remoção em qualquer posição.** Estrutura eficiente para inserir/remover em início, meio e fim. **Correta:** **lista encadeada**. → **Gab C.** *Armadilha: array/vetor (custo de deslocar); pilha/fila (só nas pontas).*

**[N1/N2 · Pilha · aplicação] Chamadas de função e recursão.** Estrutura usada para implementar chamadas de função e **recursão**. **Correta:** **Pilha** (*call stack*). → **Gab D.** *Armadilha: fila/listas — a natureza LIFO das chamadas aninhadas pede pilha.*

**[N3 · Pilha · rastreio] Sequência de push/pop.** `push(1); push(2); push(3); pop(); pop(); push(4); push(5); pop();`. Topo final? **Correta:** **4** (sobra [1,4]). → **Gab D.** *Armadilha: errar a ordem LIFO dos `pop`.*

**[N3 · Pilha · rastreio] Empilhar "BRASIL2011".** `PUSH` de B,R,A,S,I,L,2,0,1,1; depois `TOP/POP/TOP/POP/POP/POP`. Último `TOP(P)`? **Correta:** **L** (após remover 1,1,0,2). → **Gab D.** *Armadilha: contar errado quantos `POP` ocorrem.*

**[N3 · Fila · rastreio] FIFO com operação aninhada.** Fila vazia: `ENF(8) ENF(9) DESENF() ENF(10) ENF(11) ENF(DESENF()) ENF(12) DESENF() ENF(13) DESENF()`. Estado final (mais antigo à esquerda)? **Correta:** **9 12 13**. → **Gab B.** *Armadilha: `ENF(DESENF())` tira o mais antigo e o recoloca no fim.*

**[N3 · Fila · rastreio] FIFO simples.** Fila vazia: `INSERE(2) INSERE(3) RETIRA() INSERE(1) RETIRA() INSERE(4) INSERE(5) RETIRA() RETIRA()`. Estado final? **Correta:** **5**. → **Gab E.** *Armadilha: tratar como pilha (LIFO).*

**[N3/N4 · Pilha · TAD] Expressões `Pop(Push(...))`.** Com `Pop` em pilha vazia = Erro: avaliar `Pop(Push(CriarP, X))`, `Pop(CriarP)`, `Pop(Push(P,(Pop(Push(CriarP, X)))))`. **Correta:** **X, Erro, X**. → **Gab C.** *Armadilha: o `Pop` de pilha recém-criada (vazia) é Erro; os demais devolvem o item empilhado.*

**[N4 · Pilha · permutação] Sequência de saída possível.** Empilhando em ordem e imprimindo via `pop`, quais sequências são **realizáveis** por uma pilha. **Correta:** a permutação compatível com LIFO (ex.: Cibele, Hades, Apolo, Zeus). → **Gab E.** *Armadilha: sequências que exigiriam acessar um elemento que não está no topo — impossíveis.*

**[N4 · Pilha · máquina pós-fixa] Avaliação tipo notação polonesa.** Máquina de pilha com `Sum/Sub/Mul/Div`, cada uma = `Pop(a); Pop(b); Push(a∘b)`. Identificar a **expressão** calculada. → **Gab C** (no banco). *Armadilha: a **ordem de desempilhamento** define minuendo/dividendo (`a` é o topo) — inverter `a`/`b` muda `Sub`/`Div`.*

**[N4 · Árvore · BST degenerada] Inserção em ordem.** Lista **ordenada** de N números é empilhada e, a cada `pop`, inserida numa **árvore de busca binária**; depois fazem-se buscas. Tempo **médio** de busca? **Correta:** **O(N)**. → **Gab C.** *Armadilha (clássica e perigosa): responder O(log N) — inserir em ordem gera **BST degenerada** (vira lista); só uma árvore **balanceada** dá O(log N).*

**[N4 · Lista · conceito] Alocação dinâmica.** Sobre listas lineares, a afirmação correta: na **alocação dinâmica**, os nós estão **dispostos aleatoriamente na memória** (ligados por ponteiros). → **Gab D.** *Armadilha: confundir com alocação sequencial (contígua, acesso O(1) por índice).*
