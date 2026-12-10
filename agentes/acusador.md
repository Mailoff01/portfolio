# Acusador (Health Score): a saúde de cada cliente

**Problema:** o cancelamento de um cliente quase nunca é surpresa. A insatisfação aparece antes, espalhada em mensagens e reuniões, mas ninguém lê tudo todo dia.

**O que faz:** lê o dia de conversa ou a reunião de cada cliente e registra o humor de cada ideia que o cliente expressou, com o trecho que justifica. **A cor e o alerta não são decididos pelo modelo, e sim pelo código**, por uma regra fixa: insatisfação em qualquer canal é amarelo; vermelho só para fala de cancelamento.

```mermaid
flowchart LR
  F[Conversa do dia<br/>ou reunião] --> A[Agente: o que o cliente sentiu,<br/>ideia por ideia, com o trecho]
  A --> R[Registro com a prova]
  R --> C{Código aplica a régua}
  C --> V[Verde]
  C --> Y[Amarelo: insatisfação]
  C --> X[Vermelho: fala de cancelamento]
  Y & X --> W[Alerta no celular]
  W --> K[Dono corrige → o agente<br/>ajusta o próprio manual]
```

## Como o método aparece nele

- **O primeiro agente criado do zero seguindo o método**: ficha, travas, freio e aviso antes da primeira linha de trabalho.
- **Regra de ouro na prática:** o modelo julga o conteúdo (o que o cliente sentiu); o código decide a consequência (a cor).
- **Sem juiz:** o dono calibra direto no dia a dia, então um juiz só duplicaria a calibração.
- **Dado pessoal mascarado** (telefone, documento, senha) antes de qualquer envio para o modelo.

## Dois erros, diagnosticados pelo método

1. **Na primeira bateria de testes, 7 das 15 perdas eram falta de informação no pacote** (pergunta 3 da cozinha: estava guardado, não foi para a bancada), e não julgamento ruim. O conserto foi no contexto, não no manual.
2. **O manual dizia "o código cuida disso", e nenhum código cuidava.** O agente relaxava naquele ponto, e o erro passava sem ninguém olhar. Virou regra do método: toda frase do manual que promete um comportamento do código é conferida contra o código.

## Números

- O contexto de cada chamada é **82% fixo e 18% variável**, medido pelo registro da janela. Isso diz onde cortar custo.
- `[a medir: concordância com o dono após a calibração]`

*Os exemplos deste repositório usam dados fictícios.*
