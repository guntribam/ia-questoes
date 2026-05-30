# Bateria DevEstavel

Site de resolução de baterias de questões de múltipla escolha com **autoavaliação por alternativa**.

Cada alternativa é tratada como uma questão de **Certo / Errado**: o aluno julga cada afirmação
e registra o quanto sabia (Sabia / Sabia em parte / Não sabia). Ao final, o site gera um
**relatório JSON** que o aluno cola de volta na I.A que criou as questões, para orientar os estudos
com base no desempenho — destacando os quadrantes pedagógicos *acertou sem saber* e
*errou achando que sabia*.

Identidade visual DevEstavel: **azul-marinho** (âncora) + **laranja** (ação).

## Stack

- **Arquivo único** [`index.html`](index.html) — HTML + CSS + JavaScript vanilla.
- Sem build, sem backend, sem dependências obrigatórias.
- Progresso salvo em `localStorage`.
- Responsivo (celular e desktop).

## Como rodar localmente

Basta abrir o `index.html` no navegador. Ou:

```bash
npx serve .
```

> **Aba "Prompts":** carrega os arquivos de `prompts/` via `fetch`. Funciona na versão
> publicada (ou via `npx serve`). Ao abrir o `index.html` diretamente por `file://`, o
> navegador bloqueia a leitura dos arquivos e a aba mostra o caminho do prompt para abertura manual.

## Deploy

Hospedagem estática (GitHub Pages, Coolify, Cloudflare Pages, etc.). Servir o **root do projeto**
(para que `index.html` e a pasta `prompts/` fiquem acessíveis).

## Prompts por matéria

A pasta [`prompts/`](prompts/) guarda os prompts de geração de questões por matéria do edital
(Banco do Brasil — T.I), organizados em subpastas, mais o `master_prompt.md` (base compartilhada).
Veja [`prompts/README.md`](prompts/README.md). Os mesmos prompts ficam disponíveis para cópia
direto no site, na aba **Prompts**.

## Ciclo de estudo

1. Cole o **Prompt mestre** nas instruções do seu Projeto/GPT/Gem (uma vez).
2. Escolha a matéria na aba **Prompts**, copie e cole numa conversa nova → a I.A devolve o JSON da bateria.
3. Carregue o JSON no site e resolva alternativa por alternativa.
4. **Resolver bateria** → copie o relatório JSON.
5. Cole o relatório de volta na I.A → ela orienta os próximos estudos.
