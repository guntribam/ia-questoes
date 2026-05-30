# Bateria GTI

Site de resolução de baterias de questões de múltipla escolha com **autoavaliação por alternativa**.

Cada alternativa é tratada como uma questão de **Certo / Errado**: o aluno julga cada afirmação
e registra o quanto sabia (Sabia / Sabia em parte / Não sabia). Ao final, o site gera um
**relatório JSON** que o aluno cola de volta na I.A que criou as questões, para orientar os estudos
com base no desempenho — destacando os quadrantes pedagógicos *acertou sem saber* e
*errou achando que sabia*.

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

## Deploy

Hospedagem estática (GitHub Pages, Coolify, Cloudflare Pages, etc.). Como é um único `index.html`,
o root do projeto já é o diretório a servir.

## Prompts por matéria

A pasta [`prompts/`](prompts/) guarda os prompts de geração de questões por matéria
(Banco do Brasil — T.I). Veja [`prompts/README.md`](prompts/README.md) e o
template [`prompts/_modelo-prompt.md`](prompts/_modelo-prompt.md).

## Ciclo de estudo

1. Use o prompt da matéria → a I.A devolve o JSON da bateria.
2. Cole o JSON no site e resolva alternativa por alternativa.
3. **Resolver bateria** → copie o relatório JSON.
4. Cole o relatório de volta na I.A → ela orienta os próximos estudos.
