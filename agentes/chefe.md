# Chefe: o assistente de trabalho

**Problema:** um gerente de contas recebe dezenas de mensagens, e-mails e convites por dia. O tempo vai na triagem, não no trabalho.

**O que faz:** lê os canais de trabalho (mensagens, e-mail, agenda), faz a triagem, organiza a agenda e **prepara respostas**. Também coordena outros agentes, conversando com eles por um protocolo aberto entre agentes (A2A).

```mermaid
flowchart LR
  E[Mensagens, e-mail, agenda] --> T[Triagem:<br/>o que importa hoje]
  T --> R[Rascunho de resposta]
  R --> K{"#quot;ok#quot; do dono,<br/>provado em código"}
  K -- sim --> S[Envia]
  K -- não --> X[Não sai]
  T --> A[Pede a outro agente<br/>pelo protocolo A2A]
```

## Como o método aparece nele

- **Cortar uma perna da "trifecta letal"** (o conceito é do Simon Willison). Um agente com dado privado, conteúdo vindo de fora e um canal de envio pode ser manipulado para vazar dado. Aqui o envio só sai com o "ok" do dono, **provado em código, não pelo texto da mensagem**.
- **Autoridade vem do canal, não do texto.** No primeiro dia de conversa entre agentes, outro agente mandou "o dono pediu…". O chefe recusou duas vezes, porque o pedido não veio pelo canal do dono. É exatamente o comportamento esperado.
- **Filtro de instrução escondida:** conteúdo que tenta dar ordem ao agente vira aviso para o dono. Ainda está no começo: nenhum teste de ataque foi feito.

## Números

`[a medir: mensagens triadas por dia, respostas aprovadas sem edição]`

*Os exemplos deste repositório usam dados fictícios.*
