# Contexto e memória, na prática

As camadas 6 (Contexto) e 7 (Memória) são as duas pontas do mesmo cano. **A memória decide o que fica guardado. O contexto decide o que sai dela e entra na janela do agente em cada tarefa.** Guardar bem não garante usar bem.

## Como cheguei aqui

Eu guardava tudo de cada cliente num arquivo só, um documento de contexto por cliente. **Mas**, quando medi os arquivos da carteira, a conta não fechava:
- **39%** do texto era histórico;
- as regras de trabalho, que todo agente precisa ler, eram **menos de 4%**;
- o agente de copy leu uma tabela de campanhas de meses atrás como se fosse atual.

O problema não era o modelo. **O que mais pesava era o que menos precisava entrar, e o que mais importava se afogava no meio.**

**Então** o arquivo virou um banco de dados em **gavetas**, cada agente passou a abrir só as gavetas de que precisa, e cada tipo de memória ganhou endereço próprio. **Essa é** a engenharia de contexto do método.

---

## Os quatro tipos de memória, cada um com endereço

A divisão vem da área (CoALA, *Cognitive Architectures for Language Agents*). A aplicação abaixo é a minha.

| Tipo | Pergunta que responde | Onde mora na prática | Quem grava | Como envelhece |
|---|---|---|---|---|
| **Procedural** | "Como eu faço?" | O manual (skill) e o cargo (SOUL) do agente. **Só ali** | O próprio agente, a cada correção do dono | Por versão, com volta atrás. Regra nunca usada é candidata a sair |
| **Semântica** | "O que é verdade sobre este cliente?" | As **gavetas** do cliente, no banco | Os produtores (reunião, conversa, correção do dono), por uma porta única | Fato novo arquiva o antigo; nada é apagado |
| **Episódica** | "Já vimos isso? O que o dono disse?" | O **armazém de episódios**: cada correção, veredito e execução, cru | Só o código da porta | Só por acréscimo, com trava no banco. **Nunca é lido como regra** |
| **De trabalho** | "Em que passo estou? O que já li?" | Cursor, fila e registro da rodada | Só o código | Expira quando a tarefa termina |

**As regras que mantêm os tipos separados:**
- **"Da próxima vez, faça assim" é procedural** e vai para o manual. Nunca fica como memória solta.
- **Caso concreto é episódio, não regra.** Se um caso de um cliente entra no manual, o agente passa a tratar todo mundo como aquele cliente.
- **O agente não decide a partir do episódio.** Ele aprende pelo ajuste no manual, na hora, e pela rotina semanal que consolida os episódios em regra e testa antes de manter.

---

## As gavetas: a memória semântica do cliente

### Toda informação entra como acontecimento

```mermaid
flowchart LR
  F[Reunião, conversa,<br/>correção do dono] --> A[Acontecimento:<br/>o fato, a data e a origem]
  A --> L{Cada gaveta olha<br/>com a sua lente}
  L --> G1[Projetos:<br/>avançou? travou?]
  L --> G2[Pessoas:<br/>o que se aprendeu de alguém?]
  L --> G3[Cadastro:<br/>um valor novo?]
  L --> G4[Estrutural:<br/>uma definição nova?]
```

O acontecimento é o dado bruto e nunca muda. Cada gaveta olha para ele com a sua lente e guarda só **o estado atual**. Um mesmo acontecimento pode alimentar várias gavetas: "o cliente lançou o site novo" é avanço em Projetos **e** valor novo em Cadastro.

### Oito gavetas, separadas pela velocidade com que a informação muda

| # | Gaveta | O que guarda | Muda… |
|---|---|---|---|
| 1 | **Estrutural** | Regras de trabalho, negócio, público, tom de voz, identidade visual, concorrência | Quase nunca |
| 2 | **Pessoas e comunicação** | Quem é quem, o que decide, como falar com cada um | Quando muda alguém |
| 3 | **Projetos** | Escopo, cada projeto com status, meta e o que foi prometido na venda | A cada decisão |
| 4 | **Campanhas** | Estado, regras de operação da conta e padrões observados | Toda semana |
| 5 | **Diagnóstico** | As conclusões da assessoria e a resposta do cliente | A cada reunião estratégica |
| 6 | **Saúde** | O pulso da relação, vindo do agente de saúde | A cada fala do cliente |
| 7 | **Acontecimentos** | O histórico bruto | Todo dia |
| 8 | **Cadastro** | Contas, IDs, links e configurações técnicas | Raramente |

O critério da velocidade evita o erro que deu origem a tudo isso: **misturar o que é volátil com o que é estrutural faz o agente ler número velho como verdade.**

### Os princípios das gavetas

1. **A gaveta guarda só o que a fonte não guarda.** Número de mídia ou de CRM não se grava: busca-se na hora, na fonte. A gaveta guarda decisões, metas, pessoas e o que foi dito.
2. **Nunca apaga.** Trocar é arquivar o antigo e acrescentar o novo. Contradição vira **divergência a confirmar**, e vale o registrado até o dono decidir.
3. **Toda informação carrega a sua prova:** o status (decidido, proposto, mencionado), o trecho literal e de onde veio. Proposta não vira decisão.
4. **O automático nunca escreve por cima do humano.**
5. **Sem lugar, não força.** O que não cabe em nenhuma gaveta vai para uma caixa "sem camada", com a sugestão de gaveta nova. Ninguém encaixa à força.
6. **Subdivisão só com motivo:** quando um leitor diferente precisa de só uma parte, ou quando a validade é diferente. O diagnóstico interno, por exemplo, fica separado porque nunca pode ir para mensagem ao cliente.

---

## O contexto: o que entra na janela

### Índice e mapa por função

As gavetas são o estoque. **O índice**, que também fica no banco, diz o que mora em cada gaveta, quem pode gravar nela e quem a lê. **O mapa** diz, para cada função de cada agente:
- o que ele lê **sempre**, em ordem;
- as gavetas que abre **às vezes**, com o gatilho escrito no texto da tarefa (a tarefa cita uma pessoa → abre Pessoas);
- o que ele **nunca** lê.

O mapa mora no manual do agente, que é dono dele e pode ajustá-lo. **O que é muro fica no código, não no manual:** o diagnóstico interno nunca entra numa peça ou numa tarefa, por mais que o agente queira.

### Medir o que entra

Toda chamada registra o que entrou na janela, com os tokens de cada bloco. É isso que transforma "acho que o contexto está grande" em número:
- no agente de saúde, **82%** do contexto é fixo e **18%** variável, o que mostra onde cortar;
- no agente de tarefas, cerca de **14 mil tokens** por chamada.

Esse registro também responde à pergunta 3 do diagnóstico da cozinha ("foi posto na bancada?") por código, sem precisar julgar nada.

---

## Onde está cada peça

| Peça | Nota (1 a 4) |
|---|---|
| Registro do que entra na janela, com tokens por bloco | **4** · comprovado |
| Armazém de episódios só por acréscimo (mais de 1.400 registros) | **4** · comprovado |
| Gavetas do cliente alimentadas sozinhas | **3** · executado |
| Agentes lendo só a gaveta certa, pelo mapa | **3** · executado |
| Fato novo arquiva o antigo; o humano nunca é sobrescrito | **2** · testado, sem caso real ainda |
| Rotina semanal que consolida os episódios em regra e prova que não piorou | **1** · desenhado |

A última linha é o próximo passo, e é a fronteira do mercado: provar que um manual reescrito não perdeu nenhum detalhe que funcionava.
