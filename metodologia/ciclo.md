# O ciclo: Soltar → Ver → Puxar a rédea

Vale para qualquer agente, automação ou skill que executa sozinha. São três etapas, nesta ordem, e nenhuma é opcional. **Sem a 2, a 1 vira caixa-preta. Sem a 3, a 2 vira só alarme.**

```mermaid
flowchart LR
  S["<b>1. Soltar</b><br/>execução livre<br/>trava só o irreversível"] --> V["<b>2. Ver</b><br/>cada execução mostra<br/>o que fez, na hora"]
  V --> P["<b>3. Puxar a rédea</b><br/>freio num toque<br/>correção vira caso"]
  P -- "o agente se ajusta sozinho" --> S
```

## 1. Soltar: execução livre

- **Nasce funcional, com tudo o que o dono quer que ele faça.** Sem limite chutado e sem regra "por precaução". Não se sabe de antemão quais erros vão aparecer, e uma restrição criada antes dos dados esconde o problema real.
- **Volume primeiro.** Regra nova nasce do que os dados mostraram, nunca da imaginação.
- **Custo é medido, não limitado.**
- **A única trava do dia 1 é o risco estrutural:** apagar, mexer com dinheiro, chave ou senha, mandar dado de cliente para fora, expor cliente em teste, rodar script baixado de fora. Todo o resto é aviso.

## 2. Ver: verificação na hora

- **Toda execução mostra o que fez:** com qual entrada, o resultado e o link.
- **Quem checa depende de onde está o humano:**
  - **onde existe um portão humano que se quer delegar**, outra IA (o juiz) checa, recomenda o que faria e é treinada para assumir esse portão;
  - **onde o dono calibra o agente no dia a dia**, não há juiz. O agente marca o que ficou em dúvida, e o dono olha isso primeiro.
- **O retorno tem que ser:** na hora, contável (acertos, erros, custo) e ao alcance (no celular).
- **Nada espera o humano.** Etapa parada esperando alguém entrar para validar é anomalia grave.
- **Aviso confiável:** só falha real gera aviso. Alarme falso ensina a ignorar o próximo, que pode ser o verdadeiro.

## 3. Puxar a rédea: controle e treino

- **Botão de parar fácil de achar:** o agente inteiro ou um tipo de ação, num toque. É freio, não portão: nada passa por ele para seguir.
- **Controle por conversa simples:** "gostei", "não gostei", "volta", "segue", "para".
- **Toda correção vira um episódio:** um registro cru, nas palavras do dono, sem resumo.
- **Toda correção responde a uma pergunta: "como fazer esse erro impossível de acontecer de novo?"** O conserto vai sempre para o lugar mais barato que resolve:
  1. **Instrução** (o manual do agente): o padrão, que o próprio agente faz na hora;
  2. **Checagem por código**: quando o erro tem um padrão que dá para contar;
  3. **Fluxo** (etapa, ordem, o que o agente recebe): só quando os dois primeiros não resolvem.
  - **O erro que volta depois de consertado sobe um degrau.** Quem mostra que voltou é o "Ver", não a impressão de alguém.
- **Quem corrige é o próprio agente.** O veredito do dono chega como mensagem, e o agente ajusta o próprio manual com a regra geral, nunca com o caso. O dono confere depois, não aprova antes.
- **Aprendizado em dois tempos:** a correção vale na hora. Uma vez por semana, a rotina do agente junta as correções parecidas numa regra geral, testa contra casos com resposta conhecida, desfaz o que piorou e limpa a memória.
- **O juiz é a exceção:** o agente aprende livre, mas a régua do juiz só muda com a calibração do dono.

## As 5 linhas que todo projeto entrega antes de construir

1. **Teste rápido:** como se dispara na hora e quantas vezes dá para testar por dia.
2. **Ver:** o que cada execução mostra, onde o dono vê e quem checa antes dele.
3. **Parar:** como se para tudo e como se para um tipo só.
4. **Correções:** como o dono fala com o agente, onde fica o registro de cada correção e como ela chega ao agente.
5. **Travas estruturais:** a lista curta das únicas restrições do dia 1. Todo o resto: "a definir depois de medir".
