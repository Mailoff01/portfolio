# Delegador: conversa vira tarefa

**Problema:** numa agência, as decisões acontecem em grupos de WhatsApp e em reuniões. Metade vira tarefa, e a outra metade some até o cliente cobrar.

**O que faz:** a cada rodada, lê **uma fonte de um cliente**: as mensagens novas de um grupo ou uma reunião. O que foi decidido vira tarefa no gerenciador do time, com responsável, prazo sugerido e o contexto para quem não estava na conversa.

```mermaid
flowchart LR
  F[Mensagens novas<br/>ou reunião] --> C{Código: tem algo novo?}
  C -- não --> N[Nada novo.<br/>O modelo nem acorda]
  C -- sim --> P[Pacote de contexto:<br/>só as gavetas do cliente<br/>que a tarefa pede]
  P --> A[Agente decide:<br/>é decisão? de quem? até quando?]
  A --> T[Tarefa criada,<br/>com a fala original colada pelo código]
  A --> D[Dúvida marcada<br/>para o dono olhar primeiro]
  T --> W[Aviso no celular]
```

## Como o método aparece nele

- **Estado de trabalho em código:** um cursor guarda até onde o agente já leu. Ele nunca relê nem duplica.
- **O código confere se há trabalho antes de acordar o modelo.** Rodada sem novidade não gasta nada.
- **A fonte é colada pelo código:** o agente aponta qual mensagem gerou a tarefa, e o código cola o texto original com autor e data. O modelo não tem como inventar a prova.
- **Contexto por gaveta:** o agente lê só as partes do contexto do cliente de que a tarefa precisa, não o arquivo inteiro.
- **Sem juiz:** o dono calibra no dia a dia, e o agente marca o que ficou em dúvida.

## Números

- Em produção desde novembro de 2026.
- Cerca de **14 mil tokens por chamada**, medidos pelo registro do que entra na janela.
- `[a medir: tarefas criadas, % aceitas sem correção]`

## Em aberto, com franqueza

Pela ficha, ele deveria agir direto em qualquer entrada. Nos pedidos feitos diretamente pelo dono, ele ainda mostra o pacote e espera o "ok". É um portão que o método manda tirar.

*Os exemplos deste repositório usam dados fictícios.*
