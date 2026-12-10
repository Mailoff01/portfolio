# Time de copy: do briefing à peça, com defesa

**Problema:** uma boa copy depende de pesquisa, estratégia e revisão, e cada uma dessas etapas trava esperando uma pessoa.

**O que faz:** um time de agentes com papéis separados, como numa agência:

| Papel | O que faz |
|---|---|
| **Orquestrador** | A triagem (formato, profundidade, o que pesquisar), as Big Ideas e o Canvas estratégico. Não escreve peça |
| **Pesquisador** | Voz do público, anúncios no ar, concorrentes, o que está acontecendo no mercado |
| **Criação** | Um núcleo (ângulo, Big Idea, prova, o que nunca dizer) e um braço por formato: landing page, estático, vídeo |
| **Juiz** | Dá parecer antes do dono: "eu aprovaria" ou "eu refaria — porque…". Não reescreve nada |

```mermaid
flowchart LR
  B[Briefing] --> O[Orquestrador:<br/>triagem e Canvas]
  O --> P[Pesquisador]
  P --> O
  O --> H1{Dono aprova<br/>o Canvas}
  H1 --> C[Criação:<br/>peça com defesa]
  C --> J[Juiz independente:<br/>parecer]
  J --> H2{Veredito do dono}
  H2 -- concorda ou discorda --> L[O veredito ensina o agente<br/>dono da decisão e o juiz]
```

## Como o método aparece nele

- **Toda peça carrega a sua defesa:** o motivo de compra que atende, as falas literais do público com link da fonte, o ângulo, a hipótese a medir e o parecer do juiz. O dono avalia pela defesa, não só pelo texto.
- **Juiz de outra família de modelo**, para não ter o mesmo ponto cego de quem escreveu.
- **Em implantação: juiz cego ao raciocínio do redator.** Ele passa a receber só a peça, o formato e o objetivo, para não concordar em looping, e a julgar contra uma biblioteca de critérios de sim ou não.
- **Juiz só onde há portão humano a delegar.** Aqui há: o dono aprova peça por peça e quer, um dia, sair desse lugar.
- **O veredito vai para quem causou o erro:** uma crítica sobre o motivo de compra vai ao orquestrador, que o escolheu, e não à criação, que só o escreveu.

## Dois erros, diagnosticados pelo método

1. **Uma regra ensinada reprovou o próprio exemplo que a criou.** O juiz aprendeu "o gancho tem de mostrar a cena do dia" e passou a reprovar uma peça que o dono tinha chamado de perfeita. Lição: no começo, quem calibra o juiz é o dono, veredito a veredito.
2. **Telões de LED de shopping eram forçados no molde de "estático"**, com o limite de caracteres de uma rede social numa peça que nunca iria para ela. O porteiro tinha regras de qualidade presas no código. Lição, que virou princípio do método: **guard rail, não jaula**. Muro em código só para o irreversível; formato e qualidade são do manual, do juiz e do dono.

## Números

- Concordância do juiz com o dono no início da calibração: **3 de 5**. É baixa de propósito: o juiz foi calibrado para ser ousado, porque no começo se quer discordância para aprender.
- `[a medir: concordância atual, campanhas entregues]`

## Em andamento

O time está migrando de uma esteira em código para uma **sala de time num grupo de mensagens**: um tópico por campanha, um bot por papel, os agentes conversando entre si. A primeira fase foi provada ao vivo.

*Os exemplos deste repositório usam dados fictícios.*
