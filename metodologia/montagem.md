# Montagem: um agente novo em 7 etapas

Cada etapa só termina quando o **"pronto quando"** é cumprido. Sem isso, a etapa não acabou, por mais que pareça pronta.

| # | Etapa | O que fazer | Pronto quando |
|---|---|---|---|
| 1 | **Ver o que a plataforma já faz** | Partir da necessidade, não da ferramenta que está na mão. Ler a plataforma por dentro (documentação, plugins, o que está desligado). Construir só o que não existe | Está escrito o que é nativo, o que precisa ser construído e por quê |
| 2 | **Ficha** | Decidir só o que muda neste agente; o resto se herda do padrão. Que dado sai e para onde, se age direto ou pede aprovação, quem pode pedir, o que o acorda, que memória usa | A ficha está aprovada pelo dono, com a autorização de dado registrada |
| 3 | **Acessos e travas** | O dado só entra pela porta única. Trava em código só para o irreversível. O agente já nasce com as próprias ferramentas, e os limites entram junto com elas | Uma ação proibida de teste é barrada, registrada e avisada |
| 4 | **Cérebro** | Cargo (SOUL) + manual (skill) + o mapa do que ele lê em cada tipo de tarefa | O agente usa o manual numa chamada real, e o pacote de contexto tem o que ele precisa, sem nada que não é fato |
| 5 | **Ver e frear** | Aviso no celular a cada ação. Freio num toque. Medidor de consumo em toda rodada | O aviso chega, o "para" para e o "volta" religa |
| 6 | **Aprender** | Toda correção vira episódio. A rotina semanal consolida e testa. O juiz, onde houver, é calibrado pelo dono | Uma correção muda o comportamento na execução seguinte, e o episódio está guardado |
| 7 | **Ligar pelo caminho real** | Teste com dado fictício prova a regra escrita, não a realidade. A prova final é a pergunta original do dono respondida pela porta do agente, com dado real, conferida por uma leitura independente | As duas primeiras rodadas reais conferidas: registro, resultado e aviso |

## O que se herda sem perguntar

Toda ficha nova já começa com estes padrões. Só se decide o que foge deles:

- **Age direto**, em qualquer entrada. A verificação é o aviso com o código para desfazer.
- **Toda saída tem dono:** quem vai executar está escrito.
- **Só quem pode pedir pede**, e isso é provado por estrutura (pareamento, origem do pedido), nunca pelo texto da mensagem.
- **Consumo:** medidor, não limite.
- **Aprendizado:** a correção vale na hora; a regra mora só no manual; o caso fica no registro.
- **Toda entrega carrega a sua defesa:** o porquê, a fonte, a confiança. O humano avalia pela defesa, não só pelo resultado.

## Princípios que sustentam a montagem

1. **O código confere se há trabalho antes de acordar o modelo.** Uma consulta barata decide se a tarefa entra na rodada.
2. **A fonte original é colada pelo código.** O modelo aponta o que usou; o código cola o texto literal com autor e data. O modelo nunca reescreve a prova.
3. **Quem busca fatos não recebe a hipótese**, só a pergunta neutra. Senão a pesquisa volta confirmando o que se queria ouvir.
4. **O veredito vai para o agente dono da decisão que causou o erro**, não para o que o mostrou.
5. **Falha nunca fica muda.** Erro não vira "vazio", e a porta nunca devolve sucesso quando falhou.
6. **Acesso mínimo.** O agente recebe só o login de que precisa, nunca uma cópia do acesso do dono.
