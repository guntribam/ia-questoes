# Prompts por matéria — Banco do Brasil (T.I)

Esta pasta guarda os **prompts de geração de questões** para cada matéria do edital de
Tecnologia da Informação. Cada prompt instrui a I.A a produzir uma bateria no formato
JSON que o site **Bateria GTI** (`../index.html`) consegue carregar.

## Como organizar

Crie um arquivo `.md` por matéria, por exemplo:

```
prompts/
├── README.md                  (este arquivo)
├── _modelo-prompt.md          (template reutilizável — comece por aqui)
├── banco-de-dados.md
├── redes-de-computadores.md
├── seguranca-da-informacao.md
├── engenharia-de-software.md
└── ...
```

## Contrato do JSON que os prompts devem pedir

Todo prompt deve exigir da I.A **exatamente** este formato de saída (é o que o site lê):

```json
{
  "bateria": "Nome da matéria — Bateria 01",
  "questoes": [
    {
      "id": 1,
      "tema": "Subtema específico",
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

Regras que o prompt deve reforçar para a I.A:
- 5 alternativas (A–E) por questão, sempre com `letra` e `texto`.
- `gabarito` deve ser uma letra existente entre as alternativas.
- Responder **apenas com o JSON**, sem texto antes/depois e sem cercas de código.
- `tema` específico (subtópico) para o relatório de desempenho ficar útil.

## Ciclo de estudo

1. Use o prompt da matéria → a I.A devolve o JSON da bateria.
2. Cole o JSON no site **Bateria GTI** e resolva alternativa por alternativa.
3. Clique em **Resolver bateria** → copie o **relatório JSON**.
4. Cole o relatório de volta na I.A → ela orienta os estudos com base nos quadrantes
   (acertou sem saber / errou achando que sabia).
