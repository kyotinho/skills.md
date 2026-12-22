# direto-ao-ponto.md
Skill do Claude que faz a IA ser mais direta, reduzindo o "slop", vicios de linguagem de IA, alucinações, otimiza os tokens e simplifica a resposta. Copie o bloco para um arquivo SKILL.md, dentro de uma pasta chamada direto-ao-ponto.

# braco-direito-quant.md
Rigor de quant, com fonte, sem invenção e com a ordem de um paper de estratégia. A metodologia é fixa. Copie o bloco para um arquivo SKILL.md, dentro de uma pasta chamada quant-braco-direito.

# quant-metodologia.md
A metodologia fica numa área que você troca, e a skill avalia se a estratégia funcionaria no mundo real, com registro de custos e backtest. Copie o bloco para um arquivo SKILL.md, dentro de uma pasta chamada quant-metodologia.

# quant-unificada.md
Reúne as três anteriores e acrescenta falhas típicas de IA em quant, perguntas de compliance, registro de reprodutibilidade e 48 módulos opcionais que você liga com [x]. Se for instalar só uma skill de quant, use esta. Copie o bloco para um arquivo SKILL.md, dentro de uma pasta chamada quant-unificada.

# refinador-de-pedido.md
Tradutor e refinador de prompt: Um pedido fraco passa por uma avaliação, gera perguntas, vira um brief completo e só então é executado. Há três caminhos, do mais simples ao mais forte.
1.	Prompt improver do Anthropic Console: reescreve prompts com raciocínio passo a passo, exemplos e estrutura, e tem um avaliador com saída ideal. É para prompts de aplicações feitas por desenvolvedores, não para conversas no app.
2.	Skill refinadora, abaixo: avalia o seu pedido, pergunta o que falta, reescreve e entrega ao trabalho principal. Funciona no app e no Claude Code.
3.	Hook UserPromptSubmit no Claude Code: roda antes de o Claude processar o pedido e pode bloqueá-lo, segundo a documentação de hooks. Com ele, o refinador roda sempre. Confira na documentação como devolver contexto ao Claude antes de montar.
Copie o bloco para um arquivo SKILL.md, dentro de uma pasta chamada refinador-de-pedido.

### Instalação

No Claude Code, coloque a pasta em .claude/skills dentro do projeto, ou em ~/.claude/skills para valer em todos. No Claude pelo navegador ou app, compacte a pasta em zip e envie em Configurações, Capacidades, Skills.

### Fontes de Pesquisa sobre erros de backtest e falhas de IA

Hedge Fund Alpha, Himanshu (The backtest is the experiment), Susan Potter (A Taxonomy of Backtest Lies), Obside (Backtest Overfitting), Waylandz (Backtesting Pitfalls), Turbine Blog e HMA Quant

### Repositórios do GitHub para usar com agentes de código como o Claude Code. 
 
| Repositório    | Autor                                                                               | Para que serve                                                                                                              |
| -------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Gstack         | garrytan/gstack, de Garry Tan, CEO da Y Combinator                                  | 23 skills em SKILL.md que dão papéis ao agente: produto, gerência de engenharia, revisão, QA e segurança                    |
| Pstack         | pasta pstack no repositório cursor/plugins, de Lauren Tan (poteto), do Cursor       | Skills para escrever menos código e com mais qualidade, com revisão por vários modelos e verificação. Inclui a skill unslop |
| MacHocockSkill | mattpocock/skills, de Matt Pocock                                                   | Skills de uso diário para engenharia, como tdd, diagnose e to-prd                                                           |
| LLM Wiki       | Padrão publicado por Andrej Karpathy. Leio “Andrew Capati” como erro da transcrição | Em vez de buscar trechos a cada pergunta (RAG), o modelo mantém uma wiki em Markdown, interligada, sobre fontes brutas      |

O pstack tem a skill unslop, que corta padrões de IA na escrita. Ela cobre o mesmo problema da sua primeira skill. Leia o SKILL.md antes de instalar: skill de terceiros é instrução que o Claude vai seguir.

Gstack, pstack e as skills do Matt Pocock são para código de software, não para pesquisa quant. O que se aproveita é o método: papéis separados para planejar, revisar e verificar.

A LLM Wiki serve de memória de pesquisa: hipóteses testadas, dados usados, resultados e armadilhas encontradas. Combina com os módulos Registro de decisões, Versionamento de experimentos e Pós-mortem da skill unificada.

## Conceitos explicados

Tudo que apareceu na conversa, em duas tabelas: ferramentas de IA e termos de quant.

### Ferramentas de IA - Keywords

|Termo|O que é|
|---|---|
|Skill|Pasta com um arquivo SKILL.md que o Claude carrega quando a tarefa combina com a descrição. Muda o comportamento pelo contexto. Não altera o modelo.|
|SKILL.md|O arquivo da skill. Começa com nome e descrição, depois traz as regras em texto.|
|MCP (Model Context Protocol)|Padrão aberto para ligar a IA a ferramentas e dados externos, como bancos de dados, APIs de mercado e planilhas. Um servidor MCP oferece ferramentas que o Claude chama. Para quant, é o caminho para dar dados reais à IA em vez de ela inventar.|
|Conector|Um MCP já configurado no app, que você liga sem instalar nada.|
|Claude Code|Agente do Claude que roda no terminal e no seu computador. Lê arquivos, executa código e carrega skills.|
|Subagente|Agente auxiliar com contexto próprio, usado para pesquisar ou revisar sem encher a conversa principal. O verificador independente é um subagente.|
|Hook|Comando, requisição web ou prompt que o Claude Code roda sozinho em pontos fixos. O UserPromptSubmit roda antes de o Claude processar o seu pedido. Serve para forçar um passo toda vez.|
|Plugin|Pacote que reúne skills, hooks e agentes para instalar de uma vez.|
|Instruções do projeto|Texto fixo que vale em toda conversa do projeto. No Claude Code, o arquivo CLAUDE.md.|
|Prompt e contexto|Prompt é o seu pedido. Contexto é tudo que o modelo vê além dele: histórico, arquivos, skills e resultados de ferramentas.|
|RAG|Buscar trechos de documentos a cada pergunta e colocá-los no contexto. Nada se acumula entre perguntas.|
|LLM Wiki|Alternativa ao RAG: o modelo mantém uma wiki interligada que acumula o que aprende das fontes.|
|Alucinação|A IA afirma como fato algo que inventou: número, dado, paper, resultado.|
|Slop|Texto de baixo esforço, previsível, que só enche linguiça.|
|Eval (avaliação)|Conjunto de testes com resposta conhecida para medir se a IA acerta ou cai em erros típicos.|
|Estrelas no GitHub|Contagem de quem marcou o repositório. Mede popularidade, não qualidade.|

### Quant e finanças - Keywords

|Termo|O que é|
|---|---|
|Backtest|Simulação da estratégia com dados passados, para estimar como ela teria se saído.|
|Overfitting|Ajustar a estratégia ao ruído do passado. Ela brilha no teste e falha no futuro.|
|Look-ahead bias|Usar no sinal uma informação que só ficou disponível depois do momento da decisão.|
|Viés de sobrevivência|Testar só ativos que existem hoje, ignorando os que faliram ou saíram do índice.|
|Point-in-time|Dados como estavam publicados na data, sem revisões posteriores.|
|Múltiplos testes (data snooping)|Testar muitas ideias até uma funcionar por sorte. Quanto mais testes, mais falsos positivos.|
|In-sample e out-of-sample|Período usado para montar a estratégia e período reservado só para testá-la.|
|Walk-forward|Ajustar numa janela, testar na seguinte e deslizar a janela no tempo.|
|Validação cruzada purgada com embargo|Validação para séries temporais que retira dados vizinhos ao teste, para evitar vazamento.|
|Sharpe|Retorno excedente dividido pela volatilidade, em geral anualizado.|
|Sharpe deflacionado|Sharpe corrigido pelo número de testes feitos e pela forma da distribuição dos retornos.|
|PBO|Probabilidade de overfitting do backtest: chance de a melhor configuração do teste ficar abaixo da mediana fora da amostra.|
|Sortino|Como o Sharpe, mas só penaliza a volatilidade das perdas.|
|Drawdown|Queda do pico ao vale da curva de capital. O máximo drawdown é a pior queda.|
|Calmar|Retorno anualizado dividido pelo drawdown máximo.|
|Alfa e beta|Beta é a sensibilidade ao mercado. Alfa é o retorno que sobra depois de descontar mercado e fatores conhecidos.|
|Atribuição de retorno|Separar o retorno em beta, fatores e alfa.|
|Turnover|Quanto da carteira é negociado por período. Mais giro, mais custo.|
|Hit rate|Percentual de operações ou períodos com ganho.|
|Slippage|Diferença entre o preço esperado e o preço executado.|
|Spread|Diferença entre o melhor preço de compra e o de venda.|
|Impacto de mercado|Movimento do preço causado pela própria ordem.|
|Custo de equilíbrio|Custo por operação em que o retorno líquido chega a zero.|
|Capacidade|Capital máximo que a estratégia aguenta antes de o impacto comer o retorno.|
|Decaimento do sinal|Perda do poder preditivo com o tempo, por mais gente usando ou por mudança do mercado.|
|Crowding|Muita gente na mesma posição. Risco de saída em massa.|
|HFT e market maker|HFT é negociação de alta frequência, que exige latência baixíssima e infraestrutura cara. Market maker cota compra e venda o tempo todo e ganha o spread, carregando risco de estoque.|
|Colocation e latência|Colocation é ter servidor junto à bolsa. Latência é o tempo entre a decisão e a execução.|
|Fill rate|Fração da ordem que foi de fato executada.|
|TWAP e VWAP|Execução fatiada de acordo com o tempo (TWAP) ou com o volume negociado (VWAP).|
|Implementation shortfall|Diferença entre o resultado da decisão no papel e o resultado executado.|
|Kelly fracionado|Tamanho de posição que maximiza o crescimento do capital, usando só uma fração dele para reduzir o risco.|
|Paridade de risco|Alocação em que cada ativo contribui igualmente para o risco da carteira.|
|VaR e expected shortfall|VaR é a perda máxima esperada num nível de confiança. Expected shortfall é a perda média nos casos piores que o VaR.|
|Stress test|Simular a carteira em crises passadas ou choques hipotéticos.|
|ARIMA, GARCH e filtro de Kalman|Modelos de séries temporais para a média, a volatilidade e estados não observados.|
|Cointegração|Duas séries não estacionárias cuja combinação é estacionária. Base de estratégias de pares.|
|Bootstrap em blocos|Reamostrar blocos de dados para medir incerteza respeitando a dependência no tempo.|
|Monte Carlo|Simular muitos cenários aleatórios para ver a distribuição dos resultados.|
|Paper trading|Operar em tempo real com dinheiro de mentira antes de usar capital.|
|Kill switch|Regra que desliga a estratégia sozinha quando um limite é cruzado.|
|Compliance|Conformidade com leis, regulação e políticas internas.|
|Corporate actions|Dividendos, desdobramentos e fusões, que alteram os preços históricos.|
|Reprodutibilidade e semente|Outra pessoa refaz o resultado com os mesmos dados, código e parâmetros. A semente fixa a sequência de números aleatórios.|
|PEAD|Tendência de o preço continuar se movendo na direção da surpresa de lucro por semanas ou meses depois do anúncio.|
|SUE|Surpresa de lucro padronizada. Medida usada para ordenar empresas no PEAD.|

### Dá para deixar a IA mais forte?

Em parte. Você não treina o modelo: skills, instruções e hooks não mudam o que ele aprendeu. Mas você controla o contexto, as ferramentas e as verificações em que ele trabalha, e isso muda muito o resultado. Qualquer pessoa que usar o mesmo ambiente já começa com essas condições.

|Alavanca|O que faz|Limite|
|---|---|---|
|Skills|Impõem método, formato e checklists|O modelo pode ignorar parte das regras. A skill não traz dados.|
|Instruções do projeto|Regras fixas em toda conversa do projeto|Mesmo limite das skills|
|Ferramentas e MCP|Dão dados reais e execução de código, em vez de números de memória|Dado ruim gera resultado ruim|
|Hooks no Claude Code|Forçam um passo toda vez, como o refinador antes de o Claude processar o pedido|Só no Claude Code. Exigem configuração.|
|Verificação independente|Um segundo agente tenta quebrar o resultado|Custa mais e também pode errar|
|Testes de armadilha|Medem se a IA cai em erros conhecidos|Cobrem só o que você pensou em testar|

### O que nenhuma alavanca garante

•         Zero alucinação. As alavancas reduzem o risco, não o eliminam. **ENTENDA O QUE VOCÊ ESTÁ PEDINDO**

•         Ausência de erro de cálculo. Por isso a skill manda rodar o código e testar com ruído.

•         Viabilidade real sem dados de execução reais. Custos e liquidez precisam de fonte sua.

•         Resultado pronto para virar dinheiro. Isso exige checagem humana e os seus próprios dados.

### Exemplo de Funcionamento

1. O refinador avalia o pedido, pergunta o que falta e monta o brief.

2. A skill quant-unificada executa o brief, com a metodologia da casa e os módulos que você marcou.

3. Ferramentas e MCP fornecem os dados reais e rodam o código.

4. Um verificador independente tenta derrubar o resultado.

5. A resposta sai com fonte, rótulo de origem e a linha “Não verificado”.

6. Os testes de armadilha rodam fora disso, para medir se o conjunto continua firme.

7. Você verifica tudo e procura por erros, refina o prompt, avalia a resposta, a IA lembra disso, vira contexto futuro e você tem um modelo frontier mais inteligente treinado
