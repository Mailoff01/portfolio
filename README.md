# Rédea Solta

**🇧🇷 Português** · [🇺🇸 Read in English](en/README.md)

**Uma metodologia para criar agentes de IA que trabalham sozinhos e continuam sob controle.**

> Todos os exemplos deste repositório usam **dados fictícios**, criados para demonstração. Nenhum cliente, pessoa ou conversa real aparece aqui.

---

## Em uma frase

Agente de IA é um funcionário novo: precisa de cargo, manual, acessos controlados, rotina e feedback. A Rédea Solta é o método para contratar, treinar e gerir esse funcionário. Ele **nasce solto**, **mostra tudo o que faz** e **aprende com cada correção**. O humano começa como a faísca e termina como o treinador.

## Quem fez e por quê

Sou gerente de contas na V4 Company, uma assessoria de marketing, e não sou engenheiro. Criei a Rédea Solta operando a minha própria carteira de clientes. A maioria das regras do método nasceu de um erro real de um agente em produção; as outras vieram de pesquisa, com crédito no fim desta página. Hoje, quatro agentes trabalham na minha operação: um nasceu com o método, e os outros três foram reformados por ele. São o que transforma conversas em tarefas, o que vigia a saúde de cada cliente, o time que escreve copy e o assistente que faz a triagem do dia.

## O método em três partes

```mermaid
flowchart LR
  M["<b>Montagem</b><br/>como o agente nasce<br/>7 etapas"] --> A["<b>Anatomia</b><br/>do que ele é feito<br/>8 camadas"]
  A --> C["<b>Ciclo</b><br/>como ele roda<br/>Soltar → Ver → Puxar a rédea"]
  C -- "toda correção vira um caso" --> D{"Diagnóstico:<br/>qual camada errou?"}
  D -- "um conserto, uma camada" --> A
```

| Parte | Pergunta que responde | Leia |
|---|---|---|
| **Visão** | Aonde um agente deve chegar? | [metodologia/visao.md](metodologia/visao.md) |
| **Anatomia: as 8 camadas** | Do que um agente é feito, e onde mexer quando ele erra? | [metodologia/8-camadas.md](metodologia/8-camadas.md) |
| **Ciclo: Soltar → Ver → Puxar a rédea** | Como ele roda sem virar caixa-preta? | [metodologia/ciclo.md](metodologia/ciclo.md) |
| **Montagem: 7 etapas** | Como se cria um agente novo do zero? | [metodologia/montagem.md](metodologia/montagem.md) |
| **Contexto e memória, na prática** | O que o agente guarda, e o que entra na cabeça dele em cada tarefa? | [metodologia/contexto-e-memoria.md](metodologia/contexto-e-memoria.md) |

## Três ideias que são minhas

1. **Um conserto, uma camada.** Quando o agente erra, primeiro se descobre **onde** está o erro e só então se mexe nele, como no diagnóstico de uma campanha: criativo, público, lance ou página. Quatro perguntas em ordem (estoque, validade, bancada, cozinheiro) separam o erro de encanamento do erro de julgamento. Na primeira prova de um dos agentes, **7 das 15 perdas eram falta de informação**, não raciocínio ruim. Sem o diagnóstico, o manual teria sido reescrito à toa.
2. **Guard rail, não jaula.** O código barra só o que não tem volta: apagar, dinheiro, chave, dado de cliente saindo para fora. Todo o resto é aviso e medição. Um teste de quatro perguntas decide se uma regra é muro (o código barra) ou trilho (o manual orienta e o desvio fica medido). Regra de qualidade presa no código engessa o agente diante de qualquer trabalho que ninguém previu.
3. **Juiz só onde há um portão humano a delegar.** Se o dono aprova cada entrega e quer um dia sair desse lugar, outra IA julga e é calibrada até poder assumir. Se o dono corrige o agente no dia a dia, um juiz só duplicaria a calibração, e o agente marca as próprias dúvidas.

## Feitos com o método

| Agente | O que faz | Leia |
|---|---|---|
| **Delegador** | Lê grupos de WhatsApp e reuniões e transforma o que foi decidido em tarefas com responsável e prazo. Reformado pelo método | [agentes/delegador.md](agentes/delegador.md) |
| **Acusador (Health Score)** | Lê o que o cliente diz e mede a saúde da relação. O primeiro agente criado do zero com o método | [agentes/acusador.md](agentes/acusador.md) |
| **Time de copy** | Orquestrador, pesquisa, criação e um juiz independente: do briefing à peça, cada uma com a sua defesa | [agentes/time-de-copy.md](agentes/time-de-copy.md) |
| **Chefe** | Assistente de trabalho: triagem, agenda e respostas, que só saem com o "ok" do dono provado em código | [agentes/chefe.md](agentes/chefe.md) |

Os quatro rodam sobre o Hermes Agent, um framework open source de agentes. A metodologia não depende dele.

## Onde cada peça está, com franqueza

Cada peça do método tem uma nota de **1 a 4**:
- **1 · Conhecido:** está escrito, mas não existe em código.
- **2 · Experimentado:** passou nos testes, sem uso real.
- **3 · Executado:** roda com dado real.
- **4 · Comprovado:** roda, com o resultado medido.

Ao lado vai o degrau do mercado em dezembro de 2026: Básico, Maduro ou Fronteira.

| Camada | Peça | Nota | Mercado |
|---|---|---|---|
| Skills | O agente corrige o próprio manual na hora, com as palavras do dono | **4** | Fronteira |
| Guardrails | Muro estrutural em código (porta única para o dado, carteira, nunca apaga) | **4** | Maduro |
| Guardrails | Máscara de dado pessoal antes de gravar ou enviar | **4** | Maduro |
| Contexto | Registro do que entra na janela, com tokens por bloco | **4** | Maduro |
| Memória | Armazém de episódios só por acréscimo (mais de 1.400 registros) | **4** | Maduro |
| Orquestração | Time multiagente em grupo, com agentes conversando entre si | **3** | Fronteira |
| Ferramentas | O agente cria as próprias ferramentas, com aviso e trava | **2** | Fronteira |
| Skills | Prova de que o manual reescrito não piorou | **1** | Fronteira |

A nota baixa numa peça de Fronteira não é atraso, é aposta. E a nota só chega a 4 com o resultado medido.

## De onde vêm as outras peças

O método junta o que aprendi operando com o que o mercado já provou:
- **Os quatro tipos de memória** (procedural, semântica, episódica, de trabalho): CoALA, *Cognitive Architectures for Language Agents* (arXiv 2309.02427).
- **Autonomia do juiz por volume e concordância com o humano:** Hamel Husain e Shreya Shankar.
- **Trifecta letal** (dado privado + conteúdo de fora + canal de envio): Simon Willison.
- **"Como fazer esse erro impossível de acontecer de novo?"**: Lauren Tan.
- **Conversa entre agentes:** o protocolo aberto A2A (Agent2Agent).

## As skills dos agentes

Cada agente trabalha com os próprios manuais e os melhora sozinho a cada correção. A lista, só com o objetivo de cada um: [skills.md](skills.md).
