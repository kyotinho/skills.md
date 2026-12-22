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
