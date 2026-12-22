# Estratégias quant — da mais simples à mais complexa

Catálogo de ideias para o Omicron, em ordem crescente de complexidade. A complexidade aqui junta quatro coisas:
quantos dados a estratégia exige, quão difícil é testá-la sem se enganar, quanta infraestrutura pede para operar e
quanta matemática envolve.

Cada estratégia traz a ideia em uma linha, os dados necessários e uma referência clássica para começar a ler.
"Funcionou no passado" não quer dizer "funciona hoje": muitos desses efeitos encolheram depois de publicados, e todos
precisam passar pelo roteiro de [`estrategias/README.md`](estrategias/README.md) com dados da B3.

**Legenda de dados:** P = preços e volumes · C = dados contábeis · E = datas de eventos · D = derivativos ·
A = analistas/consenso · T = texto · L = livro de ofertas · X = dados alternativos

---

## Nível 1 — Regras simples sobre preço (um ativo, poucas linhas de código)

| # | Estratégia | Ideia | Dados | Referência |
|---|---|---|---|---|
| 1 | Comprar e segurar o índice | O ponto de comparação de todas as outras | P | — |
| 2 | Rebalanceamento fixo (ex.: 60% ações / 40% renda fixa) | Vender o que subiu e comprar o que caiu, numa data fixa | P | — |
| 3 | Cruzamento de médias móveis | Comprado quando a média curta passa da longa | P | Brock, Lakonishok e LeBaron (1992) |
| 4 | Filtro de tendência de 200 dias | Só fica comprado se o preço estiver acima da média de 10 meses | P | Faber (2007) |
| 5 | Rompimento de canal (Donchian, "turtles") | Compra a máxima de N dias, vende a mínima | P | — |
| 6 | Reversão com RSI ou Bandas de Bollinger | Compra o que caiu demais em poucos dias, espera voltar | P | — |
| 7 | Virada do mês | Retornos se concentram nos últimos e primeiros dias do mês | P | Ariel (1987) |
| 8 | Efeito dia da semana | Retornos médios diferentes por dia (ex.: segunda-feira) | P | French (1980) |
| 9 | "Sell in May" / Halloween | Ações rendem mais de novembro a abril | P | Bouman e Jacobsen (2002) |
| 10 | Retorno noturno contra intradiário | Separar o ganho da noite (fechamento → abertura) do ganho do dia | P | Lou, Polk e Skouras (2019) |
| 11 | Fechamento de gap | Aposta que o salto da abertura se desfaz durante o dia | P | — |

## Nível 2 — Fatores em carteira de ações (cross-section)
*Ordena todas as ações por uma característica, compra as melhores e vende as piores. Exige um universo limpo, sem
viés de sobrevivência, e rebalanceamento.*

| # | Estratégia | Ideia | Dados | Referência |
|---|---|---|---|---|
| 12 | Momentum 12-1 | Compra quem mais subiu nos últimos 12 meses (pulando o último) | P | Jegadeesh e Titman (1993) |
| 13 | Reversão de curto prazo | Compra quem mais caiu no último mês | P | Jegadeesh (1990); Lehmann (1990) |
| 14 | Reversão de longo prazo | Compra os perdedores dos últimos 3 a 5 anos | P | De Bondt e Thaler (1985) |
| 15 | Tamanho | Empresas pequenas rendem mais que as grandes | P | Banz (1981) |
| 16 | Valor (P/VP, P/L) | Compra ações baratas em relação ao patrimônio ou ao lucro | P, C | Fama e French (1992) |
| 17 | Baixa volatilidade | Ações menos voláteis têm melhor retorno ajustado ao risco | P | Ang, Hodrick, Xing e Zhang (2006) |
| 18 | Betting against beta | Comprado em baixo beta alavancado, vendido em alto beta | P | Frazzini e Pedersen (2014) |
| 19 | Dividend yield | Compra quem paga mais dividendos em relação ao preço | P, C | — |
| 20 | Lucratividade (qualidade) | Compra empresas com alto lucro bruto sobre ativos | C | Novy-Marx (2013) |
| 21 | Investimento / crescimento de ativos | Empresas que crescem muito o balanço rendem menos depois | C | Cooper, Gulen e Schill (2008) |
| 22 | Accruals | Lucro sustentado por caixa vale mais que lucro contábil | C | Sloan (1996) |
| 23 | F-Score | Nota de 0 a 9 de saúde financeira dentro das ações baratas | C | Piotroski (2000) |
| 24 | Magic Formula | Combina retorno sobre capital e lucro sobre valor da firma | P, C | Greenblatt (2005) |
| 25 | Momentum setorial | Compra os setores que mais subiram | P | Moskowitz e Grinblatt (1999) |
| 26 | Perto da máxima de 52 semanas | Ações perto da máxima do ano continuam subindo | P | George e Hwang (2004) |
| 27 | Iliquidez | Ações menos líquidas pagam prêmio | P | Amihud (2002) |
| 28 | Efeito "loteria" (MAX) | Ações com saltos diários extremos rendem menos depois | P | Bali, Cakici e Whitelaw (2011) |
| 29 | Emissão líquida de ações | Quem emite ações rende menos; quem recompra rende mais | P, C | Pontiff e Woodgate (2008) |
| 30 | Sazonalidade por ação | Uma ação tende a repetir o retorno do mesmo mês em anos anteriores | P | Heston e Sadka (2008) |

## Nível 3 — Eventos e informação
*Exigem datas exatas de quando cada informação ficou pública. O PEAD está aqui.*

| # | Estratégia | Ideia | Dados | Referência |
|---|---|---|---|---|
| 31 | PEAD (drift pós-resultado) | Preço continua andando na direção da surpresa de lucro | P, C, E | Bernard e Thomas (1989) — [estudo no Omicron](estrategias/pead/) |
| 32 | Surpresa de receita | Mesma ideia, com a receita no lugar do lucro | P, C, E | — |
| 33 | Revisão de consenso | Compra ações cujas estimativas de analistas estão subindo | P, A | — |
| 34 | Mudança de recomendação | Reação lenta a upgrades e downgrades | P, A, E | — |
| 35 | Anúncio de recompra | Empresas que anunciam recompra sobem nos meses seguintes | P, E | Ikenberry, Lakonishok e Vermaelen (1995) |
| 36 | Compras de insiders | Diretores comprando a própria ação é sinal positivo (no Brasil, formulários da CVM) | P, E | Lakonishok e Lee (2001) |
| 37 | Entrada e saída de índice | Antecipar o rebalanceamento do Ibovespa e de outros índices | P, E | Shleifer (1986) |
| 38 | Data-ex de dividendos | Comportamento do preço em torno da data-ex | P, E | — |
| 39 | IPOs no longo prazo | Ações recém-listadas rendem menos nos anos seguintes | P, E | Ritter (1991) |
| 40 | Fim do lockup | Pressão vendedora quando acaba o prazo de venda dos sócios | P, E | — |
| 41 | Spin-offs | Empresas separadas da controladora rendem acima do mercado | P, E | Cusatis, Miles e Woolridge (1993) |
| 42 | Arbitragem de fusões | Compra a empresa-alvo e ganha a diferença até o fechamento do negócio | P, E | Mitchell e Pulvino (2001) |
| 43 | Atraso na divulgação | Empresas que adiam o resultado tendem a trazer notícia ruim | P, E | — |
| 44 | Aluguel e posição vendida | Ações muito alugadas (BTC) rendem menos | P, X | — |
| 45 | Tom do release (dicionário) | Contar palavras negativas no fato relevante ou no release | P, T | Loughran e McDonald (2011) |

## Nível 4 — Vários mercados, carry e alocação
*Futuros, câmbio e juros. Exigem rolagem de contratos, margem e gestão de risco entre classes de ativos.*

| # | Estratégia | Ideia | Dados | Referência |
|---|---|---|---|---|
| 46 | Momentum de série temporal (trend following) | Comprado em futuros que subiram, vendido nos que caíram | P, D | Moskowitz, Ooi e Pedersen (2012) |
| 47 | Dual momentum | Combina momentum absoluto e relativo para escolher entre ativos | P | Antonacci (2014) |
| 48 | Carry em moedas | Comprado em moedas de juros altos, vendido nas de juros baixos | P, D | Koijen, Moskowitz, Pedersen e Vrugt (2018) |
| 49 | Inclinação e roll-down da curva de juros | Ganhar com o "rolar" na curva de DI futuro | D | — |
| 50 | Roll yield em commodities | Comprado em contratos em backwardation, vendido em contango | D | — |
| 51 | Valor e momentum em todos os mercados | Os dois fatores combinados em ações, moedas, juros e commodities | P, D | Asness, Moskowitz e Pedersen (2013) |
| 52 | Risk parity | Cada classe de ativo contribui com o mesmo risco | P | Asness, Frazzini e Pedersen (2012) |
| 53 | Volatility targeting | Reduz a exposição quando a volatilidade sobe | P | Moreira e Muir (2017) |
| 54 | Basis (futuro × à vista) | Diferença entre o índice futuro e a carteira ou ETF à vista | P, D | — |
| 55 | Combinação multifator | Junta vários fatores do nível 2 num sinal só | P, C | — |

## Nível 5 — Valor relativo e modelos estatísticos
*O resultado depende de estimar bem uma relação entre ativos, e ela pode mudar sem aviso.*

| # | Estratégia | Ideia | Dados | Referência |
|---|---|---|---|---|
| 56 | Pairs trading por distância | Pares que andavam juntos; aposta na volta quando se afastam | P | Gatev, Goetzmann e Rouwenhorst (2006) |
| 57 | Pairs por cointegração | Pares com relação de equilíbrio testada estatisticamente | P | Engle e Granger (1987) |
| 58 | ON × PN | Diferença entre classes da mesma empresa (ex.: PETR3 e PETR4) | P | — |
| 59 | Ação local × ADR | Mesma empresa em São Paulo e em Nova York, ajustada pelo câmbio | P | — |
| 60 | ETF × cesta | Diferença entre o ETF e a carteira que ele replica | P | — |
| 61 | Arbitragem estatística por resíduos (PCA) | Retira os fatores comuns e aposta na reversão do que sobra | P | Avellaneda e Lee (2010) |
| 62 | Hedge dinâmico com filtro de Kalman | Relação entre ativos estimada continuamente | P | — |
| 63 | Lead-lag | Um ativo ou setor antecipa o movimento de outro | P | — |
| 64 | Modelo bayesiano de probabilidade condicional | P(retorno \| sinal) com incerteza explícita e atualização a cada dado novo | P + qualquer | — (ver [`estrategias/README.md`](estrategias/README.md)) |
| 65 | Regimes de mercado (Markov / HMM) | Identifica regimes (alta, baixa, crise) e muda a alocação | P | Hamilton (1989) |
| 66 | Média-variância com shrinkage | Otimização de carteira com covariância "encolhida" para ser estável | P | Ledoit e Wolf (2004) |
| 67 | Black-Litterman | Combina o equilíbrio de mercado com visões próprias, de forma bayesiana | P | Black e Litterman (1992) |

## Nível 6 — Volatilidade e opções
*Payoffs não lineares, gregas e risco de cauda. O Sharpe engana: ganha pouco quase sempre e perde muito raramente.*

| # | Estratégia | Ideia | Dados | Referência |
|---|---|---|---|---|
| 68 | Venda coberta (covered call) | Comprado na ação, vendido em call | P, D | — |
| 69 | Venda de puts (put-write) | Receber prêmio vendendo proteção | P, D | — |
| 70 | Prêmio de risco de variância | A volatilidade implícita costuma ser maior que a realizada | D | Carr e Wu (2009) |
| 71 | Estrutura a termo da volatilidade | Explorar a diferença entre vencimentos curtos e longos | D | — |
| 72 | Skew | Apostar na inclinação do sorriso de volatilidade | D | — |
| 73 | Gamma scalping | Comprado em opção, rebalanceando o delta para ganhar com a oscilação | P, D | — |
| 74 | Dispersão | Vende volatilidade do índice, compra a das ações que o compõem | D | — |
| 75 | Arbitragem de paridade e box | Paridade put-call e box de 4 pontas (taxa implícita) | D | — |
| 76 | Proteção de cauda | Carregar puts fora do dinheiro para ganhar em crises | D | — |

## Nível 7 — Machine learning e dados alternativos
*Muitos parâmetros e muitas tentativas: o risco de overfitting é o maior de todos os níveis.*

| # | Estratégia | Ideia | Dados | Referência |
|---|---|---|---|---|
| 77 | Regressão penalizada (LASSO, ridge) | Muitos fatores ao mesmo tempo, com controle de overfitting | P, C | — |
| 78 | Árvores e gradient boosting | Prever o retorno de cada ação a partir de dezenas de características | P, C | Gu, Kelly e Xiu (2020) |
| 79 | Redes neurais | Mesma tarefa, com relações não lineares mais ricas | P, C | Gu, Kelly e Xiu (2020) |
| 80 | Meta-labeling | Um segundo modelo decide quando confiar no sinal do primeiro | P + sinal | López de Prado (2018) |
| 81 | NLP com modelos de linguagem | Ler fatos relevantes, teleconferências e notícias | T | — |
| 82 | Sentimento em redes sociais e buscas | Atenção e humor dos investidores como sinal | X | — |
| 83 | Dados alternativos | Satélite, cartão de crédito, tráfego web, vagas de emprego | X | — |
| 84 | Aprendizado por reforço | Agente que aprende a alocar ou executar por tentativa e erro | P | — |

## Nível 8 — Microestrutura e alta frequência
*Exigem dados tick a tick, baixa latência e infraestrutura dedicada. É outro negócio, mais do que outra estratégia.*

| # | Estratégia | Ideia | Dados | Referência |
|---|---|---|---|---|
| 85 | Execução ótima (VWAP, TWAP, Almgren-Chriss) | Fatiar ordens grandes para reduzir o impacto | P, L | Almgren e Chriss (2000) |
| 86 | Desequilíbrio do livro de ofertas | O lado com mais ordens antecipa o próximo movimento | L | — |
| 87 | Market making | Ganhar o spread cotando compra e venda ao mesmo tempo | L | Avellaneda e Stoikov (2008) |
| 88 | Arbitragem estatística intradiária | Reversões de minutos em mini-índice e mini-dólar (WIN, WDO) | L | — |
| 89 | Arbitragem entre mercados | O mesmo ativo cotado em dois lugares, pela diferença de latência | L | — |

---

## Por onde começar no Omicron

Com o que já existe em `omicron/` (backtest, custos e métricas para carteiras de ações):
- **Próximo passo natural:** momentum 12-1 (#12) e baixa volatilidade (#17). Só precisam de preços, e o PEAD
  mostrou que o código de carteira já funciona.
- **Reaproveitando o PEAD:** surpresa de receita (#32) e atraso na divulgação (#43) usam os mesmos dados de eventos.
- **Específicos da B3 e pouco explorados:** ON × PN (#58), entrada no Ibovespa (#37), aluguel no BTC (#44) e
  roll-down do DI (#49).
- **Para praticar o modelo bayesiano:** probabilidade condicional (#64) sobre um sinal simples do nível 1 ou 2.
