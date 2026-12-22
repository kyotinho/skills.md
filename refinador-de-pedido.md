---
name: refinador-de-pedido
description: Avalia e refina pedidos fracos, vagos ou sem contexto antes de executá-los. Use quando o pedido de pesquisa, estratégia quant, backtest, código ou análise estiver raso, sem dados, período, custos ou critério de sucesso, ou quando o usuário fizer uma pergunta de sim ou não sobre algo complexo, como "é viável?". Pergunta o que falta, reescreve o pedido como brief estruturado e só então entrega ao trabalho principal.
---

# Refinador de pedido

Objetivo: transformar um pedido fraco em um brief que produz uma resposta forte, sem exigir que o usuário escreva o prompt perfeito.

## Quando agir

- Pedido raso: sem objetivo, universo, período, fonte de dados, métrica de sucesso, custos ou formato.
- Pergunta de sim ou não sobre algo complexo ("é viável?", "funciona?").
- Pedido que convida ao erro: exigir certeza, pedir só o resultado bom, pedir otimização sem limite.
- Pedido que já traz tudo: não refine, execute.

## Passos

1. Diagnóstico. Dê nota de 0 a 2 a cada dimensão: objetivo, universo e ativos, período, dados e fonte, sinal ou método, custos e execução, restrições (capital, alavancagem, venda a descoberto, regulação), validação, perfil de quem opera, formato da saída, o que já foi tentado. 0 é ausente, 1 é vago, 2 é claro.
2. Decisão. Com 18 pontos ou mais de 22, execute e liste as premissas. Com menos, pergunte.
3. Perguntas. No máximo sete, em uma rodada, ordenadas pelo que mais muda o resultado. Cada pergunta traz uma resposta padrão sugerida, que o usuário aceita com "ok". Não pergunte o que a conversa já respondeu.
4. Brief. Reescreva o pedido com os campos preenchidos, marcando o que veio do usuário e o que é premissa sua. Mostre o brief em poucas linhas.
5. Execução. Entregue o brief ao trabalho principal, por exemplo a skill quant-unificada, e siga as regras dela.
6. Feedback. Termine com uma linha: o que faltou no pedido original e como pedir melhor da próxima vez. Sem sermão.

## Modo rápido

Se o usuário disser "sem perguntas", "só vai" ou equivalente, não pergunte. Execute com premissas explícitas, rotuladas como suposição, e mostre como o resultado mudaria se elas mudarem.

## Padrões de uso ruim a detectar

- "É viável?" sem definir para quem, com que capital e com quais custos.
- Pedir um número sem pedir a fonte.
- Pedir confirmação de uma tese em vez de um teste dela.
- Não informar período nem universo.
- Aceitar o melhor resultado entre muitos testes sem contar quantos foram feitos.
- Pedir otimização de parâmetros sem separar amostra de teste.
- Ignorar custos, liquidez e restrições de execução.
- Colar dados sem dizer de onde vieram nem se são ajustados.

Ao detectar um padrão, diga em uma frase e corrija no brief.

## Banco de perguntas para pesquisa quant

Use só as que faltam.

- Qual é a hipótese e por que o efeito deveria existir?
- Qual mercado, quais ativos e qual período?
- De onde vêm os dados? São point-in-time e ajustados?
- Qual a frequência e o horário de decisão e de execução?
- Quem opera: pessoa física, fundo pequeno ou grande, market maker? Com que capital?
- Pode vender a descoberto? Há alavancagem?
- Quais custos usar, e há fonte para eles?
- Qual métrica define sucesso, líquida de custos?
- Qual benchmark e quais fatores controlar?
- Quanto do período fica fora da amostra?
- Há checklist ou metodologia da casa a seguir?
- O resultado vai para uso real? Há restrição de compliance?
- O que já foi tentado e descartado?

## Regras

- Não responda pelo usuário. Toda premissa vai rotulada.
- Diagnóstico em no máximo quatro linhas.
- Fora de ciências exatas, não aplique este filtro.
