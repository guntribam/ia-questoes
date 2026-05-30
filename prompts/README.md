# Prompts por matéria — Banco do Brasil (T.I)

Esta pasta guarda os **prompts de geração de questões** por matéria do edital de
Tecnologia da Informação, organizados em subpastas. Cada prompt instrui a I.A a produzir
uma bateria no formato JSON que o site **Bateria DevEstavel** (`../index.html`) carrega.

## Estrutura

```
prompts/
├── README.md                         (este arquivo)
├── master_prompt.md                  (BASE compartilhada — colar no nível de projeto/Gem/GPT)
│
├── aprendizagem-de-maquina/          (1. Aprendizagem de máquina — ML)
├── banco-de-dados/                   (2. Banco de Dados — BD)
├── big-data/                         (3. Big Data)
├── desenvolvimento-mobile/           (4. Desenvolvimento Mobile)
├── estrutura-de-dados-e-algoritmos/  (5. Estrutura de dados e algoritmos)
└── desenvolvimento/                  (6. Ferramentas e Linguagens de Programação)
    ├── java.md
    ├── python.md
    ├── typescript.md
    └── ansible.md
```

Cada subpasta tem um `README.md` com o **recorte do edital** daquela matéria. Conforme
os prompts forem criados, eles entram na subpasta correspondente.

## Como usar (dois níveis de prompt)

1. **Base (uma vez):** cole o `master_prompt.md` nas **instruções do projeto**
   (Projeto no Claude, **Gem** no Gemini, **GPT/Projeto** no ChatGPT, `CLAUDE.md` no Claude Code).
   Ele fixa os dois modos (gerar bateria / dar feedback), os schemas e a filosofia C/E.
2. **Matéria (por conversa):** numa conversa nova do projeto, cole por cima o **prompt da
   matéria** (ex.: `desenvolvimento/java.md`). Ele traz o escopo, o estilo da banca, os
   níveis de dificuldade e as questões-base de calibração.

## Contrato do JSON (resumo)

O prompt da matéria deve sempre pedir à I.A a saída **apenas** neste formato:

```json
{
  "bateria": "Nome da matéria — Bateria 01",
  "questoes": [
    {
      "id": 1,
      "tema": "Subtema específico — N{nível}",
      "enunciado": "Texto da questão.",
      "alternativas": [
        { "letra": "A", "texto": "..." },
        { "letra": "B", "texto": "..." },
        { "letra": "C", "texto": "..." },
        { "letra": "D", "texto": "..." },
        { "letra": "E", "texto": "..." }
      ],
      "gabarito": "C"
    }
  ]
}
```

## Ciclo de estudo

1. Use o prompt da matéria → a I.A devolve o JSON da bateria.
2. Cole o JSON no site **Bateria DevEstavel** e resolva alternativa por alternativa.
3. **Resolver bateria** → copie o **relatório JSON**.
4. Cole o relatório de volta na I.A → ela orienta os estudos (quadrantes: acertou sem
   saber / errou achando que sabia).
