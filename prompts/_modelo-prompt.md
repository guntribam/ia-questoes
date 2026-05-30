# Modelo de prompt — gerar bateria de questões

Copie o bloco abaixo, troque `<MATÉRIA>` e os `<...>` e envie para a I.A.

---

Você é um examinador de concursos para o cargo de **Tecnologia da Informação do Banco do Brasil**.

Gere uma bateria de **5 questões** de múltipla escolha sobre **<MATÉRIA>**,
no nível e estilo da banca **<BANCA, ex: CESGRANRIO>**, cobrindo os subtemas:
<liste 3 a 5 subtemas, ex: modelagem relacional, normalização, SQL, transações>.

Requisitos:
- Cada questão tem 5 alternativas (A a E), com **apenas uma correta**.
- As alternativas erradas devem ser plausíveis (distratores realistas), não absurdas.
- Use enunciados claros e objetivos; evite pegadinhas de redação.
- Varie o subtema entre as questões e preencha o campo `tema` com o subtema específico.

Responda **exclusivamente** com um JSON válido neste formato exato, **sem** nenhum texto
antes ou depois e **sem** cercas de código:

```json
{
  "bateria": "<MATÉRIA> — Bateria 01",
  "questoes": [
    {
      "id": 1,
      "tema": "<subtema específico>",
      "enunciado": "<texto da questão>",
      "alternativas": [
        { "letra": "A", "texto": "<...>" },
        { "letra": "B", "texto": "<...>" },
        { "letra": "C", "texto": "<...>" },
        { "letra": "D", "texto": "<...>" },
        { "letra": "E", "texto": "<...>" }
      ],
      "gabarito": "<letra correta>"
    }
  ]
}
```

---

## Prompt de orientação (depois de resolver, cole o relatório)

Aqui está o relatório de desempenho que o site Bateria GTI gerou para a bateria que você
criou. Cada alternativa traz: a verdade objetiva (`verdade`), o meu julgamento
(`julgamento_aluno`), se acertei o Certo/Errado (`julgamento_correto`) e o quanto eu sabia
(`conhecimento`).

Analise com atenção especial aos cruzamentos:
- **errou_achando_que_sabia** → minhas lacunas mais perigosas (priorize).
- **acertou_sem_saber** → acertei por sorte, preciso consolidar.

Com base nisso, monte um plano de estudo objetivo: o que revisar primeiro, conceitos que
eu confundi, e proponha a próxima bateria focada nas minhas fraquezas.

```json
<COLE AQUI O RELATÓRIO JSON>
```
