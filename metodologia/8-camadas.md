# Anatomia: as 8 camadas

Diagnosticar um agente é como diagnosticar uma campanha. Primeiro se descobre se o problema é criativo, público, lance ou página, e só depois se mexe. **Um conserto, uma camada.**

| # | Camada | O que é | O erro é desta camada se… |
|---|---|---|---|
| 1 | **SOUL** | O cargo: quem o agente é, a ordem dos passos, o que nunca faz | fez os passos fora de ordem, fez o trabalho de outro cargo ou agiu sem critério |
| 2 | **Skills** | O manual: como fazer bem o trabalho, incluindo o formato da entrega | a regra não estava escrita, estava ambígua ou se contradizia |
| 3 | **Guardrails** | O que nunca pode acontecer. **Sempre em código**, só para o irreversível | o erro não tem volta (apagar, dinheiro, chave, dado para fora) ou o agente fez o que não deveria poder |
| 4 | **Orquestração** | Quantos agentes, em que padrão, quando rodam, com qual modelo | o trabalho saiu na hora errada, em dobro, devagar, caro ou para o agente errado |
| 5 | **Tools** | O que o agente pode chamar. Conta com resposta certa é feita **na ferramenta**, nunca pelo modelo | a ferramenta faltou ou devolveu algo confuso, ou o modelo fez uma conta |
| 6 | **Contexto** | O que entra na janela na hora de decidir | a regra estava certa, mas a informação não chegou, chegou cortada, velha ou afogada |
| 7 | **Memória** | O que fica guardado entre uma execução e outra, com validade | tratou fato velho como verdade, repetiu o que já tinha feito, ou um caso virou regra |
| 8 | **Avaliação** | Prova o erro e aponta a camada. **Não corrige nada** | — |

## As fronteiras que mais confundem

- **Manual × Guardrail:** "está bom para sair?" é do manual e do juiz. "Pode acontecer?" é do código. Critério de qualidade nunca vira trava.
- **Manual × Ferramenta:** o manual ensina a escolher ("prazo de 3 dias úteis"); a conta mora na ferramenta.
- **Contexto × Memória:** a memória decide o que fica **guardado**; o contexto decide o que **sai dela para a janela** em cada tarefa. São as duas pontas do mesmo cano: guardar bem não garante usar bem.
- **Manual × Contexto:** o que vale para todos os clientes vai no manual; a exceção de um cliente vai no contexto dele.

## O diagnóstico da cozinha: 4 perguntas, nesta ordem

A memória é o depósito. O contexto é o ajudante que monta a bancada. O modelo é o cozinheiro. A avaliação é o inspetor que assiste à gravação. Quando o prato sai errado, o inspetor pergunta:

```mermaid
flowchart TD
  E[O agente errou] --> P1{Pergunta 1: o ingrediente<br/>estava no estoque?}
  P1 -- não --> M1[Memória: o fato nunca foi guardado]
  P1 -- sim --> P2{Pergunta 2: estava<br/>dentro da validade?}
  P2 -- não --> M2[Memória: fato vencido continuou valendo]
  P2 -- sim --> P3{Pergunta 3: foi posto na<br/>bancada na hora certa?}
  P3 -- não --> C3[Contexto: estava guardado e não entrou]
  P3 -- sim --> P4{Pergunta 4: estava tudo na<br/>bancada e mesmo assim errou?}
  P4 -- sim --> S4[Manual: a regra faltou ou estava ambígua.<br/>Só aqui é julgamento]
```

As três primeiras perguntas são **encanamento** e se respondem lendo o registro, quase sempre por código. Só a quarta é **julgamento**. Sem esse roteiro, toda falha parece culpa do cozinheiro, e o manual é reescrito quando o problema estava no estoque, na validade ou na bancada.

**Prova:** na primeira bateria de testes do agente de saúde do cliente, **7 das 15 perdas** foram por falta de informação na bancada (pergunta 3), não por julgamento.

## Do tipo do erro à camada

| Tipo | O que aconteceu | Camada provável |
|---|---|---|
| **Especificação** | a regra não estava escrita | Manual, ou Contexto se vale só para um cliente |
| **Generalização** | a regra estava escrita e o modelo não seguiu | Manual com reforço; se continuar, Avaliação; se é conta, Ferramenta |
| **Sistema** | o erro é do encanamento, não do modelo | Contexto, Orquestração, Ferramenta ou Guardrail. **Nunca vira regra no manual** |
