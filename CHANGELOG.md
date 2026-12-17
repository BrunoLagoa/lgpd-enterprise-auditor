# Changelog

Todas as mudanças relevantes deste projeto são documentadas neste arquivo.

O formato segue o padrão [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o versionamento segue [Semantic Versioning](https://semver.org/lang/pt-BR/). A versão do projeto é a `metadata.version` do `SKILL.md`, repetida em todos os `commands/*.md`; cada versão publicada tem uma tag `vX.Y.Z` correspondente.

## [Não lançado]

## [1.14.0] - 2026-12-17

Base normativa sincronizada em dezembro/2026: guia final da ANPD sobre mecanismos de aferição de idade, novo cronograma de fiscalização do ECA Digital e relatórios de transparência dos Despachos Decisórios CD/ANPD nº 218/2026 e nº 226/2026.

### Alterado
- Aferição de idade: o Guia Orientativo da ANPD "Mecanismos de aferição de idade" (versão 3, publicado em 09/12/2026) substitui as orientações preliminares de março/2026 como referência técnica dos critérios do art. 24 do Decreto nº 12.880/2026. A ANPD o aprovou como solução não normativa, então ele continua sem fundamentar achado. Skill e módulo `eca-digital` passam a dizer que informar CPF ou RG sem evidência adicional é autodeclaração (Decreto, art. 2º, VII), que a inferência por comportamento só serve como camada complementar e que a dispensa do art. 22 do decreto alcança o recebimento do sinal de idade (`ECA-07` não se aplica). O modelo `age-assurance-checklist.md` ganha a seção 2.2, com os critérios do art. 24.
- Cronograma de fiscalização do ECA Digital (Despacho Decisório CD/ANPD nº 218/2026, DOU 11/12/2026): adaptação até 17/03/2027 e fiscalização a partir de 18/03/2027, no lugar de novembro/2026 e janeiro/2027. Os deveres seguem exigíveis desde 17/03/2026.
- Relatório semestral de transparência do ECA Digital: prazos de publicação passam a 1º/03 e 1º/09 (Despacho Decisório CD/ANPD nº 226/2026, DOU 16/12/2026), e o relatório do 2º semestre de 2026 vence em 01/03/2027. Pode sair junto do relatório anual do Marco Civil da Internet, com as obrigações de cada regime separadas.
- `plataformas-digitais`: relatório anual de transparência do Marco Civil da Internet conforme a orientação preliminar do Despacho Decisório CD/ANPD nº 226/2026 — publica o provedor que intermedeia conteúdo de terceiros, inclusive por IA, e tem mais de cinco milhões de usuários ativos mensais no Brasil; primeiro relatório de 20/07 a 31/12/2026, até 01/03/2027; forma e conteúdo mínimo. Antes desse prazo, ou fora desses critérios, a falta do relatório não reprova `PD-10`.
- Normas em monitoramento conferidas em 17/12/2026: o guia de aferição de idade sai da lista, por ter versão final; sem norma final das revisões das Res. CD/ANPD nº 1/2021 e nº 4/2023 (consulta encerrada em 30/11/2026) nem da Portaria ANPD nº 16/2021; Agenda Regulatória 2027-2028 ainda não aprovada; PL nº 2338/2023 com urgência aprovada e parecer preliminar de Plenário apresentado na Câmara em 16/12/2026, ainda sem votação de mérito.

### Corrigido
- `ECA-04` vale para conteúdo pornográfico ou vedado a menores por lei, que o art. 9º, §2º do ECA Digital chama de impróprio ou inadequado e o Decreto nº 12.880/2026 lista como proibido (art. 15, §1º). A redação anterior ("conteúdo impróprio a menores de 18 anos") permitia exigir verificação de idade a cada acesso de qualquer conteúdo impróprio pela classificação indicativa, com achado `CRITICO`, onde o decreto (art. 14) pede classificação indicativa, segurança por padrão e supervisão parental — avaliadas em `ECA-02`, `ECA-03` e `ECA-09`. O guia de aferição de idade da ANPD adota a mesma leitura. Skill, módulo, `children-adolescents.md`, manifesto, `/lgpd-eca-digital`, modelo de checklist e checklist de paridade seguem a regra.

## [1.13.1] - 2026-11-24

Correções da reauditoria e da documentação do comando.

### Corrigido
- `/lgpd-reaudit` não aparecia na tabela de comandos dos dois READMEs nem entre os cenários do site (`docs/index.html`); a linha e a aba foram adicionadas e o item "relatórios comparativos entre releases" saiu do roadmap, porque a reauditoria o entrega.
- `/lgpd-reaudit`: teste de ponta a ponta mostrou duas lacunas na regra. Na auditoria nova só os metadados do relatório anterior são lidos; checklist, achados e decisões ficam para depois de avaliados todos os itens, para que as escolhas da auditoria anterior não contaminem a nova. O comparativo passa a dizer, para cada item que mudou de status, se a causa foi uma mudança no projeto ou só uma mudança de leitura, para não creditar às correções o que foi diferença de avaliação.

## [1.13.0] - 2026-11-23

Reauditoria, comandos mais fáceis de escolher e alinhados ao roteador.

### Adicionado
- Comando `/lgpd-reaudit`: faz uma auditoria nova e completa no cenário do relatório anterior (`.md` ou `.html`) e grava ao lado do relatório novo um comparativo (`<base>-comparativo.md`) com o que foi corrigido, melhorou, piorou ou segue pendente, mudanças de aplicabilidade, itens novos e fora desta auditoria, prazos vencidos, aceites de risco anteriores e a variação do score, da classificação e da cobertura. Os itens são pareados pelo ID do catálogo; o relatório anterior nunca vale como evidência, e a comparação só começa depois de avaliados todos os itens. Quando versão do framework, cenário ou cobertura mudam, o comparativo avisa que parte da variação não vem de correções. As regras ficam em `reports/reaudit-report.md` e são copiadas para a skill (seção "REAUDITORIA") por `scripts/update-generated.py`.
- `test-framework.sh` confere que cada comando de cenário cita o gatilho de todo módulo que o `router.md` pode adicionar e que o cenário não ativa, para que comandos e roteador não voltem a divergir.

### Alterado
- Descrições dos comandos dizem quando usar cada um, além do que fazem. No Antigravity, onde cada comando é uma skill, o modelo escolhe a skill pela descrição; nos menus de slash commands das outras ferramentas, ajuda a escolher o cenário.
- Slash commands alinhados aos gatilhos do `router.md`: todos perguntam o público (menores de 18 anos) e o uso de IA/LLM, entradas mínimas do router; cada comando passa a citar os gatilhos técnicos dos módulos que o seu cenário não ativa (`mobile`, `devsecops`, `cloud`); `/lgpd-devsecops` ganha os gatilhos normativos de `eca-digital` e `plataformas-digitais`, e `/lgpd-eca-digital` o de `plataformas-digitais` (redes sociais e plataformas de vídeo costumam ter conteúdo de terceiros com difusão pública); `/lgpd-eca-digital` e `/lgpd-plataformas-digitais` adotam o gatilho canônico de `ai-llm` (qualquer chamada a provedor ou SDK de LLM ou de IA generativa).
- Normas em monitoramento conferidas em 23/11/2026: sem norma final das revisões das Res. CD/ANPD nº 1/2021 e nº 4/2023, nem da Portaria ANPD nº 16/2021 (consulta encerrada em 23/11/2026); Agenda Regulatória 2027-2028 ainda não aprovada; PL nº 2338/2023 sem parecer na Câmara. As Res. CD/ANPD nº 34/2026 e nº 35/2026 tratam só do regimento e dos cargos da ANPD e não criam obrigação para agentes de tratamento.

## [1.12.0] - 2026-11-23

Suporte ao Antigravity no instalador.

### Adicionado
- Destino `antigravity` no instalador (`install.sh` e `install.ps1`, opção 5 do menu): no Antigravity, os slash commands do usuário são skills, então cada comando é instalado como `.agents/skills/lgpd-<cenário>/SKILL.md` e aparece como `/lgpd-saas`, `/lgpd-full-audit` etc. A skill completa continua opcional (`--with-skill`). Os workflows (`.agents/workflows/`) não são usados, porque o Antigravity deixou de lê-los. Como `antigravity` e `agents` usam a mesma pasta `.agents/skills/`, o instalador avisa quando os dois estão no projeto. A opção `agents` passa a ser a 6 do menu.

## [1.11.0] - 2026-11-10

Base normativa sincronizada em novembro/2026: o Guia Orientativo da ANPD sobre o escopo do ECA Digital (versão 1.0, 28/10/2026) e uma conferência do Decreto nº 12.880/2026, artigo por artigo, contra o catálogo.

### Adicionado
- Quatro itens no módulo `eca-digital`, para deveres do Decreto nº 12.880/2026 que não tinham item: `ECA-24`, IA generativa e agentes conversacionais (art. 11: caráter sintético da interação, manipulação comportamental, risco algorítmico e salvaguardas); `ECA-25`, verificação de idade na venda ou intermediação de produtos proibidos a menores (art. 18); `ECA-26`, avaliação de impacto à segurança e à saúde com resumo publicado (art. 47); `ECA-27`, autorização judicial para conteúdo monetizado ou impulsionado que explore de forma habitual a imagem de criança ou adolescente (art. 34). O catálogo passa a ter 178 itens; o relatório de exemplo não muda, porque não ativa esse módulo.
- Regras de enquadramento do ECA Digital, na skill, no módulo e no roteador: os três elementos de produto ou serviço de TI e o que fica fora; os três requisitos cumulativos do acesso provável; as oito categorias com presunção de acesso provável (rede social, loja de aplicativos, sistema operacional, serviço com controle editorial, jogo eletrônico, conteúdo adulto, IA generativa e comércio de produtos proibidos a menores), afastada só com fundamentação no caso concreto; e os indícios que ajudam fora dessas categorias.
- `scripts/tests/test-html-report.sh` confere os números que a página do projeto repete: total de itens do catálogo e, do exemplo, score, achados, itens avaliados, cobertura e scores técnico e documental.
- `docs/index.html`: landing page do projeto, sem dependências externas, pronta para o GitHub Pages (pasta `/docs`), com a fonte Schibsted Grotesk (SIL OFL 1.1) servida junto em `docs/assets/fonts/`. Explica o problema, o funcionamento (com um terminal que acompanha cada etapa durante a rolagem), os benefícios, os cenários, a compatibilidade, os limites e a instalação (com o comando copiável já no topo), e traz uma demonstração navegável com os 54 achados, o plano de adequação e o cálculo do score do relatório de exemplo (dados fictícios). Tema escuro por padrão e tema claro no botão do cabeçalho (a escolha fica salva no navegador). Respeita `prefers-reduced-motion` e funciona sem JavaScript. Publicada em https://brunolagoa.github.io/lgpd-enterprise-auditor/, com link e uma captura da página (`assets/site-landing.png`) no topo dos dois READMEs, no lugar da imagem do relatório de exemplo.

### Alterado
- Gatilho do `eca-digital`: nenhuma medida de cumprimento afasta o módulo. Antes, só o bloqueio por idade autodeclarada não afastava; agora a aferição de idade, mesmo robusta, os termos de uso que proíbem menores e a declaração de público adulto também não, porque a aferição é obrigação que nasce do enquadramento. Os comandos `/lgpd-saas`, `/lgpd-web`, `/lgpd-mobile`, `/lgpd-ai-llm` e `/lgpd-plataformas-digitais` repetem a regra, e sistema de IA generativa oferecido a usuários passa a ativar o módulo por presunção.
- `ECA-06` passa a exigir também a eliminação imediata da imagem ou cópia de documento usada na aferição de idade (Decreto nº 12.880/2026, art. 24, §3º).
- `ECA-11` aceita as duas formas de cumprir previstas no decreto (art. 23): jogo sem caixas de recompensa, ou com o acesso de menores a elas impedido por verificação de idade ou restrição total por padrão. Antes, qualquer caixa de recompensa reprovava o item.
- `ECA-22` segue a regra transitória do decreto (art. 50): até a regulamentação da ANPD, o aviso na embalagem vale para equipamentos de apresentação exclusivamente direcionada a crianças e adolescentes, fabricados ou importados depois de 18/03/2026.
- Módulo `eca-digital` e domínio 16 da skill com o detalhamento do decreto: mecanismos de incentivo ao uso excessivo (art. 9º), práticas manipulativas (art. 10), conteúdo e produtos proibidos (arts. 14 a 19), dispensa de aferição de idade para serviços com controle editorial (art. 22), sinal de idade e contestação (arts. 24 a 27), publicidade (arts. 31, 33 e 35) e comunicação ao Centro Nacional de Triagem de Notificações (art. 39). A fronteira entre os itens novos e os existentes está escrita ao lado da tabela.
- Normas em monitoramento, situação do início de novembro/2026: o guia de escopo do ECA Digital sai da lista, por ter versão final; entra a Consulta Pública nº 3/2026, sobre a revisão do Regulamento de Dosimetria (Res. CD/ANPD nº 4/2023), aberta até 30/11/2026; entram os atos previstos no Decreto nº 12.880/2026 e ainda não editados. Sem mudança no PL nº 2338/2023, na revisão da Res. CD/ANPD nº 1/2021 e nas agendas regulatórias.
- Modelo `age-assurance-checklist.md` com as categorias presumidas, a eliminação do documento e as alternativas às caixas de recompensa.

### Corrigido
- Página do projeto: o total de itens do catálogo.

## [1.10.1] - 2026-10-26

### Alterado
- Normas em monitoramento, situação de fim de outubro/2026: a consulta pública sobre a revisão da Res. CD/ANPD nº 1/2021 e as tomadas de subsídios das agendas regulatórias aparecem como encerradas, ainda sem norma final, e o PL nº 2338/2023 segue sem parecer do relator na Comissão Especial.

## [1.10.0] - 2026-10-17

### Adicionado
- `scripts/update-generated.py`: gerador único do que o repositório deriva de outra fonte. Além do catálogo, a skill passa a copiar do núcleo, sem paráfrase, o sistema de evidências, o modelo de severidade, o cálculo do score e a classificação final, e copia de `legal/anpd-guidelines.md` a lista de normas em monitoramento. O script também reaplica o modelo HTML ao exemplo. Substitui `scripts/update-skill-catalog.sh` e `scripts/update-example-report.sh`.
- `scripts/tests/test-validate-report.py`: 23 casos que quebram uma regra cada (score, classificação, teto, ID fora do catálogo, severidade de item parcial, prazo, dependência, `.md` incompleto, `<` no bloco de dados) e exigem o erro correspondente do validador. Roda no `run-all.sh` e no CI.
- `scripts/validate-report.py` avisa quando o relatório cita arquivos de regras do framework.

### Alterado
- Normas em monitoramento com uma única lista datada, em `legal/anpd-guidelines.md`, conferida na mesma data da sincronização dos READMEs; os módulos `eca-digital`, `plataformas-digitais` e `ai-llm` só remetem a ela e listam os dispositivos pendentes de regulamentação. O teste do framework reprova carimbo de data fora dessa lista. A regra de que o cronograma de fiscalização não suspende a vigência do ECA Digital, antes só na skill, passa a estar também no módulo.
- Relatório, `.md` e `.html`: cada informação em um só lugar. O checklist vira uma tabela por área, com as colunas `Item | Status | Evidência | Achado`; impacto e correção ficam só na não conformidade, e o `check_item` deixa de ter `impact` e `recommendation`. Os itens `NAO_VERIFICADO` aparecem só na tabela de itens fora do cálculo. O relatório não repete as regras do framework nem cita arquivos dele: traz resultados, memória de cálculo e as decisões da auditoria.
- Relatório em HTML: o item do checklist mostra o resumo da sua não conformidade (título, severidade, prazo e esforço), com link; o cartão do score mostra a classificação uma vez só.
- Relatório de exemplo refeito no novo formato, com os mesmos itens, achados e score: o `.md` cai de 172 KB para 155 KB.
- Skill: exemplos de não conformidade em tabela, ligados aos itens do catálogo (o exemplo de IA dava `CRITICO` a `IA-01` sem dado sensível, contra a criticidade do catálogo); visão geral, princípios e regras de análise condensados; seções "Foco especial" e "Resultado esperado" incorporadas às regras de análise.

## [1.9.0] - 2026-10-16

### Alterado
- READMEs: a seção "Comandos disponíveis" passa a trazer uma tabela com os 8 comandos (cenário, quando usar e módulos ativados), o que cada um verifica, o que todos fazem e os módulos que o roteador acrescenta por gatilho. Ela substitui a seção "Modos de uso".
- Relatório em HTML: o botão de tema mostra só o ícone e o nome do tema para o qual a página muda ("escuro" no tema claro, "claro" no escuro), sem a palavra "tema"; a dica ao passar o mouse diz "Mudar o tema da página".
- Base normativa sincronizada em outubro/2026: o relatório semestral de transparência do ECA Digital traz os ciclos seguintes (publicação até 1º/02 e 1º/08), o conteúdo mínimo, as dispensas do art. 39, §1º e a cópia à ANPD do Despacho Decisório CD/ANPD nº 122/2026, na skill, no módulo `eca-digital`, no modelo e na paridade. As seções "Em monitoramento" registram a situação em outubro/2026: PL nº 2338/2023 sem votação antes das eleições, guias do ECA Digital ainda preliminares, tomadas de subsídios da Agenda Regulatória 2027-2028 e da avaliação de resultado regulatório, consulta sobre a Portaria ANPD nº 16/2021, rejeição da minuta de guia de alto risco pelo Conselho Diretor (a decisão de alto risco segue só a Res. CD/ANPD nº 2/2022) e a nota técnica da Sedigi/MJSP sobre companheiros de IA.
- CI: `actions/checkout` atualizado de v5.1.0 para v7.0.1 em todos os workflows.

## [1.8.1] - 2026-10-05

### Alterado
- Relatório em HTML: o botão de tema passa a mostrar um ícone e o tema para o qual a página muda (lua e "tema escuro" no tema claro, sol e "tema claro" no escuro), no lugar do texto "tema".

## [1.8.0] - 2026-10-05

Quatro pontos que o terceiro teste de ponta a ponta ainda mostrou depender de julgamento (a v1.7.0 coincidiu com o exemplo em 104 dos 108 itens).

### Adicionado
- Item `BL-04`, de minimização (art. 6º, III): os dados coletados em cada formulário, cadastro ou integração se limitam ao necessário para a finalidade. Nos fluxos em que o auditado é só operador, a escolha dos campos é do controlador.
- Lista fechada de dependências entre itens, escrita nos módulos no formato "`GV-05` depende de `GV-02`" e gerada para a skill junto com o catálogo. Com o item de que depende reprovado, o dependente fica `NAO_APLICAVEL`; fora da lista não há dependência. `scripts/validate-report.py` passa a conferir.

### Alterado
- Item com elementos verificáveis e elementos fora do alcance: se um verificável falha, vale a falha; se todos atendem, o item fica `NAO_VERIFICADO`, com o que já foi comprovado registrado. A v1.7.0 dava `CONFORME` com confiança `MEDIA` nesse caso, o que contradizia a regra de que todo `CONFORME` exige evidência `ENCONTRADA` e dava nota cheia a controle visto pela metade.
- `IN-08` passa a tratar só de armazenamento de objetos e de arquivos enviados por usuários; a exposição de outros ativos é avaliada em `IN-09` e `IN-05`.
- Relatório de exemplo (`examples/saas-demo`) refeito: 109 itens, score 20. A queda vem da regra do item misto: `IN-02`, `SE-09` e `DS-11` saem do cálculo como `NAO_VERIFICADO`, e a área `infraestrutura` fica com cobertura baixa.

## [1.7.0] - 2026-10-05

Regras que dois testes de ponta a ponta mostraram depender de julgamento. Em cada teste, um agente sem contexto auditou o projeto de demonstração só com o que o instalador coloca nele. Com estas regras, duas auditorias sobre as mesmas evidências tendem ao mesmo status por item, e não só ao mesmo conjunto de itens.

### Adicionado
- Régua única de status, aplicada em ordem: controle inexistente; controle existente com a violação que ele deveria impedir; contagem dos elementos que o item enumera (todos, pelo menos a metade, menos da metade); cobertura incompleta. Vestígio que não cumpre a função do controle não conta, e documento em rascunho ou não publicado prova o conteúdo, não a vigência.
- Critério de decisão do tratamento de alto risco (Res. CD/ANPD nº 2/2022, art. 4º): critério específico e critério geral, com três situações verificáveis para "impacto significativo", larga escala nunca presumida e decisão conservadora na dúvida. Definição de "exposição explorável confirmada".
- Prazo máximo do achado pela severidade (`CRITICO` imediato, `ALTO` 30 dias, `MEDIO` 90, `BAIXO` 180); pode ser mais curto, nunca mais longo.
- `scripts/tests/run-all.sh`: roda localmente tudo o que o CI roda, para liberar commit, push e release sem esperar o GitHub Actions.

### Alterado
- Severidade do achado de item `PARCIAL`: sempre um nível abaixo da criticidade do item, sem escolha caso a caso. `scripts/validate-report.py` passa a conferir isso e o prazo máximo.
- Dado que revela informação sensível (art. 11, §1º) conta como sensível em todos os itens, e não só nas regras de operador; o agravante vale só quando a condição está no objeto que o item avalia.
- Aplicabilidade pelos fatos do tratamento, não pela documentação: os itens de consentimento valem quando o sistema coleta consentimento na prática ou quando o tratamento só pode se apoiar nele, ainda que nenhuma base legal esteja registrada.
- Limite entre `NAO_VERIFICADO` e `NAO_CONFORME`: controle sem representação em arquivo do repositório (proteção de branch, MFA do painel) é `NAO_VERIFICADO`; controle que costuma ser declarado em arquivo (varreduras no CI, cabeçalhos na configuração da hospedagem) e não está lá é `NAO_CONFORME`. Item com parte verificável e parte fora do alcance é avaliado pela parte verificável.
- Contagem única: critério para decidir quando um item depende de outro (não poderia ser atendido enquanto o outro controle continuar ausente).
- Fronteiras entre itens que se sobrepunham: `BL-01`, `BL-02` e `OP-02`; `CK-02`, `CK-03` e `CK-08`; `SE-02` e `IN-01`; `IN-06` e `IN-12`; e o que cabe ao cliente em `IN-09` e `IN-16` quando a hospedagem é PaaS. O texto de `IN-12` passa a dizer "além das nativas do provedor".
- Agravante de `SE-03` e `SE-05`: "falha explorável que permita ler ou extrair dados pessoais de terceiros", sem exigir exploração real nem incidente.
- Grau da evidência quando a análise encontra a violação: `AUSENTE` se nada do controle existe, `PARCIAL` se parte existe. Com mais de uma evidência, vale a confiança da mais fraca.
- Relatório de exemplo (`examples/saas-demo`) refeito com essas regras: score 25, com duas falhas que o relatório anterior não trazia — a rota pública de agendamento permite, a quem souber o CPF de um paciente, obter nome e data de nascimento e trocar os contatos dele (`SE-03`, `CRITICO`), e o projeto está fixado num runtime fora de suporte (`IN-16`).

## [1.6.1] - 2026-10-05

### Corrigido
Ajustes vindos do primeiro teste de ponta a ponta da v1.6.0 (auditoria feita só com o que o instalador coloca no projeto):
- Marca **classificação limitada por achado crítico**: o núcleo e a skill mandavam mostrá-la sempre que houvesse achado crítico, e o modelo HTML só quando o teto reduz a classificação. Vale a segunda regra nos três.
- Regra "ler só os arquivos de `files`" completada: `core/` vale sempre, `reports/html-report.md` e o modelo são usados quando há `.html`, e referência a módulo não ativado não precisa ser seguida.
- Relatório em `.md`: a célula `Item` do checklist passa a trazer `ID · criticality · control_type`, sem os quais o score não pode ser refeito, e o bloco "Contexto e escopo" antes da seção 1 fica previsto no formato.
- `GV-02` e `GV-11` deixam de poder contar a mesma falta: o texto diz qual dos dois vale em cada caso.
- `reports/html-report.md`: onde registrar a evidência de item `NAO_APLICAVEL` e de onde vem `framework_version`.
- Pasta do relatório fora do `.gitignore`: a auditoria avisa no resumo e não altera o arquivo.

### Alterado
- Comandos de instalação dos READMEs passam a baixar o instalador da última release (`releases/latest/download/`), e não mais da branch `main`: o script executado é o da mesma versão do framework que ele instala, e pode ser conferido com o `SHA256SUMS` da release.

## [1.6.0] - 2026-10-05

### Adicionado
- Catálogo de itens: os checklists dos módulos viram tabelas com ID fixo (ex.: `SE-03`), domínio, criticidade, agravante ou atenuante, tipo de controle e fundamento. A auditoria avalia todos os itens dos módulos ativos, e a criticidade deixa de ser escolhida caso a caso, o que torna o score reproduzível e permite comparar auditorias. Problema sem item correspondente entra como item extra (`EX-nn`).
- Catálogo da skill gerado a partir dos módulos (`scripts/update-skill-catalog.sh`), com conferência no CI: as duas formas passam a ter os mesmos itens e os mesmos pesos.
- Teto de classificação: com achado `CRITICO` aberto, a classificação não passa de `PARCIALMENTE_CONFORME`, qualquer que seja o score.
- Áreas de score `eca_digital` e `plataformas_digitais` (10% cada), aplicáveis só com os respectivos módulos ativos. As sete áreas anteriores mantêm a proporção entre si, então auditorias sem esses módulos chegam ao mesmo score de antes.
- Marca **escopo direcionado** nos relatórios de cenário diferente de `full_audit`, com a lista dos domínios não auditados.
- Campo `files` nos manifestos: cada módulo lista os arquivos que o compõem, e a auditoria lê só os dos módulos ativos.
- Novos itens de auditoria: segredos no histórico do git, permissões do pipeline, proteção de branch e dados reais em ambientes de teste (DevSecOps); TLS, declarações de privacidade nas lojas, eliminação de conta e backup do sistema (mobile); envenenamento de dados, isolamento de memória entre sessões, dado pessoal na saída do modelo, permissões de agentes, contrato com o provedor e transparência (IA/LLM); política de segurança e treinamento (governança).
- Modelos: registro das operações de tratamento (art. 37), teste de balanceamento do legítimo interesse, ato de indicação do encarregado e política de retenção.
- `scripts/validate-report.py`: confere um relatório contra o framework (seções, valores permitidos, IDs do catálogo, relação entre itens e achados e cálculo do score).
- `scripts/tests/test-framework.sh` e workflow `framework.yml`: catálogo, paridade mecânica entre a skill e o framework, cenários e módulos entre router, matriz, README e comandos, manifestos e data de sincronização.
- Workflow `release.yml`: ao publicar uma tag, envia `install.sh`, `install.ps1` e `SHA256SUMS` para a release. Workflow `attribution.yml`: reprova commit com assinatura de agente de IA.

### Alterado
- Pesos das áreas: `bases_legais` 12, `seguranca` 20, `direitos_titular` 12, `governanca` 12, `infraestrutura` 8, `apis_integracoes` 8, `ai_llm` 8, `eca_digital` 10 e `plataformas_digitais` 10. Os domínios 16 (ECA Digital) e 17 (plataformas digitais) saem de `governanca` para as áreas próprias.
- Área `NAO_APLICAVEL` passa a exigir evidência de que o objeto não existe; o cenário não ter ativado o módulo deixa de bastar.
- Gatilho do módulo `ai-llm`: qualquer chamada a provedor ou SDK de LLM ou de IA generativa, e não só embeddings, RAG ou fine-tuning. Os comandos `/lgpd-saas`, `/lgpd-web`, `/lgpd-mobile` e `/lgpd-devsecops` passam a citar o gatilho.
- Contagem única reescrita: o item pontua pelo que resta do seu requisito, fica `NAO_APLICAVEL` quando depende de um controle inexistente e é reprovado quando o requisito inteiro falha.
- Deveres gerais de provedor de aplicações (art. 16-A, I e II) avaliados só em `governance` (`GV-06` e `GV-07`), com o módulo `plataformas-digitais` ativo ou não.
- Arredondamento do score global definido: inteiro mais próximo, com 0,5 para cima.
- Modelos de política de privacidade, RIPD e DPA completados com o que o próprio checklist exige (forma e duração do tratamento, responsabilidades dos agentes, os direitos do art. 18, conteúdo mínimo do art. 38, instruções do controlador).
- Relatório de exemplo (`examples/saas-demo`) refeito com o catálogo completo: 108 itens, score 33.
- Workflows com `permissions: contents: read` e actions fixadas pelo hash do commit.

### Corrigido
- Instalador: falha ao consultar a última versão (sem rede ou limite da API do GitHub) não instala mais a branch `main` em silêncio. No modo interativo o instalador pergunta; com `--non-interactive`, para e pede `--version`.
- Skill: o "Modo de operação" passa a cobrir os 17 domínios; antes citava o domínio 17 e omitia ECA Digital, mobile, cookies, logs, governança, compartilhamento e retenção.

### Removido
- Regra "dados sensíveis elevam a cobertura para `full_audit`", que só existia na matriz de ativação e não era seguida pelo router, pelos comandos nem pela skill.
- Campo `score_partial` do `module_output`: o score é sempre por área, calculado pelo núcleo.

## [1.5.0] - 2026-10-03

### Adicionado
- Escolha do formato de saída: a auditoria pergunta sempre, logo no início, se o relatório deve ser gravado em `.md`, em `.md` e `.html`, ou só em `.html`; sem resposta, grava o `.md`.
- Relatório em HTML: a auditoria pode gravar um `.html` para leitura no navegador, com score e medidor, score por área, checklist e não conformidades com filtro e busca, plano por prazo, tema claro e escuro e versão para impressão ou PDF. É um arquivo único, offline, sem recursos externos.
- Modelo `reports/html-report-template.html` e especificação `reports/html-report.md`: a auditoria copia o modelo e preenche só um bloco de dados em JSON; o modelo recalcula o score a partir do checklist e alerta quando os números declarados não batem.
- Versão em HTML do relatório de exemplo (`examples/saas-demo/relatorio-auditoria-lgpd.html`) e imagem dele nos READMEs.
- Teste `scripts/tests/test-html-report.sh` e workflow `html-report.yml` (modelo preenchível e offline; exemplo em dia com o modelo), e `scripts/update-example-report.sh` para reaplicar o modelo ao exemplo.

### Alterado
- `core/reporting-engine.md`, a skill e os comandos passam a definir os arquivos gerados; quando os dois são gravados, têm o mesmo nome base e os mesmos dados, e em divergência vale o `.md`.
- Com arquivo gravado, a resposta em tela traz só o resumo (score, classificação, cobertura, não conformidades por severidade, "o que fazer agora" e o caminho dos arquivos), sem repetir o relatório inteiro.

## [1.4.0] - 2026-10-03

### Adicionado
- Aplicabilidade por item do checklist: `APLICAVEL`, `NAO_APLICAVEL` (objeto inexistente ou obrigação de outro agente) e `NAO_VERIFICADO` (fora do alcance do auditor), com tabela de itens fora do cálculo, indicador de cobertura, marca de **score parcial** quando a cobertura global fica abaixo de 80% e de **cobertura baixa** para área abaixo de 50% (#17).
- Mais de uma evidência por item, origem `TECNICA + DOCUMENTAL` e confiança da evidência (`ALTA | MEDIA | BAIXA`) no checklist, nos achados e no relatório; lista de verificações pendentes que podem alterar o score (#18).
- Papel do auditado em cada fluxo de dados (controlador, operador ou ambos), com as obrigações do operador (art. 39) e o que deixa de ser achado dele (#19).

### Alterado
- Gatilho do ECA Digital: bloqueio por idade ou data de nascimento autodeclarada não afasta a ativação do módulo quando há outro indício de acesso por menores (#20).
- Evidência no relatório passa ao formato `GRAU (ORIGEM), confiança NIVEL: descrição`.
- Relatório de exemplo (`examples/saas-demo`) refeito com as regras desta versão.

## [1.3.2] - 2026-10-03

### Corrigido
- Skill: os quatro exemplos de não conformidade registravam a evidência como `ENCONTRADA (TECNICA)`, contrariando a regra de que item `NAO_CONFORME` exige grau `PARCIAL` ou `AUSENTE`; passam a usar `AUSENTE (TECNICA)`.
- Regra de evidência explicitada na skill e em `core/evidence-engine.md`: o grau mede a comprovação do controle exigido, não a prova do problema.

## [1.3.1] - 2026-10-02

### Alterado
- Comandos (`commands/*.md`) com acentuação completa, inclusive nas descrições exibidas no menu dos assistentes, e citações legais padronizadas (`nº`, `§`).
- Títulos dos arquivos do framework em português (`Núcleo — …`, `Módulo X — …`, `Manifesto — …`, `Modelo — …`).

## [1.3.0] - 2026-10-02

Mudanças motivadas pelo primeiro uso em projeto real e pela preparação para o lançamento público.

### Adicionado
- Cálculo do score fechado e reproduzível: `CONFORME` = 1, `PARCIAL` = 0,5, `NAO_CONFORME` = 0, com peso do item pela criticidade (4/3/2/1) (#4).
- Mapa de áreas por domínio: cada item do checklist pontua em uma única área; novos campos `score_area`, `criticality` e `control_type` no `check_item` (#5).
- Modulação de severidade por porte e exposição (Res. CD/ANPD nº 2/2022), limitada a um nível e vedada nos casos graves (#6).
- Score técnico e score documental, informativos, ao lado do score global (#7).
- Natureza do agente de tratamento como entrada inicial obrigatória do router, dos comandos e da skill (#8).
- Dados de acesso público e manifestamente públicos (art. 7º, §§ 3º, 4º e 7º), incluindo dado sensível divulgado por órgão oficial (#9).
- Registro de risco aceito no achado (quem, quando, justificativa e revisão), sem efeito no score (#11).
- Relatório: "o que fazer agora" com esforço `P | M | G`, coluna `Área` no checklist, glossário, aviso legal fixo e marcação de confidencialidade (#12, #13, #15).
- Exemplo público em `examples/saas-demo/`: SaaS fictício com falhas propositais e relatório completo (#16).
- Arquivos de comunidade: `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, modelos de issue (bug, atualização normativa, melhoria) e de PR (#16).

### Alterado
- Antes de perguntar, a auditoria lê o que o projeto já documenta (`CLAUDE.md`, `AGENTS.md`, README, `docs/`) e pergunta só o que falta (#14).
- Módulo de cloud generalizado para PaaS e hospedagem compartilhada, com validação das respostas de produção; `cloud/aws-audit.md` passa a ser `cloud/cloud-audit.md` (#10).
- Regras de consistência apontadas ao gerar o exemplo: itens `PARCIAL` também geram achado (severidade da lacuna, limitada à criticidade); contagem única de uma mesma falha; precedência da regra de severidade mais específica; transferência internacional distingue mecanismo comprovadamente ausente (`CRITICO`) de não evidenciado (`ALTO`); dispensa de encarregado e registro simplificado não valem para pequeno porte com tratamento de alto risco; severidade explícita para encarregado/RIPD, resposta a incidentes e DPA com operadores; `IMEDIATO` definido como até 7 dias.
- `README.md` passa a ser em português (canônico) e a versão em inglês vai para `README.en.md`, com resumo do produto, badges, link para o exemplo e aviso legal (#15, #16).

## [1.2.0] - 2026-10-02

### Adicionado
- `CHANGELOG.md` e verificação de versão única (`scripts/tests/test-versions.sh` e workflow `versions.yml`): `SKILL.md`, `commands/*.md`, changelog e tag precisam ter a mesma versão.
- Framework modular com as verificações da skill que faltavam:
  - `appsec`: HTTPS/HSTS/CSP, segregação e trilha de auditoria no backend, JWT/OAuth com escopos mínimos, exposição excessiva de dados, inventário de APIs públicas, API keys fora do código e criptografia em trânsito;
  - `cloud`: criptografia em repouso, backups e réplicas, WAF, IDS/IPS e SIEM;
  - `mobile`: detecção de jailbreak/root e validação de deep links;
  - `devsecops`: varredura de infraestrutura como código (IaC);
  - `governance`: retenção e eliminação (arts. 15 e 16), com eliminação automática, descarte seguro e retenções legais.
- Orientação para incluir `.lgpd-auditor-backup/` no `.gitignore`, nos instaladores e nos READMEs.

### Alterado
- Checklist de paridade entre a skill e o framework verificado item a item (39 de 39), com data da verificação.
- Definição de dado sensível completa, igual ao art. 5º, II ("quando vinculado a uma pessoa natural"), na skill e no framework.
- Adequação da União Europeia (Res. CD/ANPD nº 32/2026) com a ressalva de que dispensa apenas o mecanismo do art. 33, também na skill, no template de DPA e em `anpd-guidelines.md`.
- Skill: base correta da vedação à autodeclaração de idade, os três cortes etários sem unificação, art. 7º, §1º do Decreto nº 12.976/2026, arts. 16-I e 16-P, e exemplos com evidência e fundamento.
- Relatórios por público (`reports/`) passam a remeter ao relatório canônico; normas em monitoramento ficam só em `recomendacoes_tecnicas`.
- `ai-llm`: rotulagem de conteúdo sintético movida para "Em monitoramento"; orientações preliminares da ANPD no `eca-digital` marcadas como não vinculantes.
- README do framework lista os cenários `web_site` e `full_audit`; evidências de teste esperadas incluem `digital_platform`.
- Instaladores: a pergunta do assistente passa a ser "Instalar também a skill?", com o mesmo texto na ajuda de `--with-skill` / `-WithSkill`.
- Terminologia unificada: o projeto deixa de usar designações de versão, "legado" e "monolítica" para suas partes e passa a falar em skill (`SKILL.md`) e framework modular (`.agents/lgpd-enterprise-auditor/`), inclusive na descrição do comando `lgpd-full-audit`, nos títulos dos arquivos e nos READMEs.

### Removido
- Pasta `legacy/` do framework: a cobertura do `full_audit` passa a ficar em `orchestrator/full-audit.md`; a matriz de rastreabilidade foi renomeada para `validation/traceability-matrix.md`.

### Corrigido
- `commands/lgpd-plataformas-digitais.md` estava na versão `1.0.0`; alinhado em `1.1.0`.

## [1.1.0] - 2026-10-02

### Adicionado
- Instalador interativo por projeto: `scripts/install.sh` (macOS, Linux, WSL, Git Bash) e `scripts/install.ps1` (Windows PowerShell 5.1 e PowerShell 7), com as ações `install`, `update`, `uninstall` e `check`, modo `--non-interactive` e manifesto por ferramenta em `.agents/lgpd-enterprise-auditor/.install/`.
- Ferramentas suportadas pelo instalador: `claude`, `cursor`, `vscode`, `opencode` e `agents` (Codex, Gemini CLI e similares); a skill é opcional, exceto em `agents`.
- Testes de regressão dos dois instaladores (`scripts/tests/`) e CI no Ubuntu, no macOS (`/bin/bash` 3.2) e no Windows (PowerShell 7 e 5.1).
- Frontmatter YAML no `SKILL.md` (`name`, `description`, `license`, `metadata`), permitindo instalá-lo como skill.
- Módulo `plataformas-digitais` (Decretos nº 12.975/2026 e nº 12.976/2026): `legal/plataformas-digitais.md`, manifesto, cenário `digital_platform`, gatilho normativo no router, domínio 17 da skill e comando `lgpd-plataformas-digitais`.
- Módulo `eca-digital` (Lei nº 15.211/2025) com templates de relatório semestral de transparência e checklist de aferição de idade.
- Comando `lgpd-web` e cenário `web_site` para sites e landing pages.
- Regra de área `NAO_APLICAVEL` com redistribuição proporcional dos pesos do score (skill e framework).
- Checklists de consentimento (art. 8º), transparência (art. 9º), prazos de atendimento ao titular (art. 19), registro das operações (art. 37, com forma simplificada para pequeno porte), cookies e tracking, e dados pessoais em logs.

### Alterado
- Evidência classificada em dois eixos independentes: `evidence_type` (`ENCONTRADA | PARCIAL | AUSENTE`) e `evidence_source` (`TECNICA | DOCUMENTAL`), na skill e no framework.
- Base normativa atualizada com as resoluções da ANPD e a Lei nº 15.352/2026 (ANPD como Agência); itens com prazo revisados.
- READMEs com seção de instalação; a documentação do `full_audit` aponta para os locais de instalação da skill.

## [1.0.0] - 2026-05-15

### Adicionado
- Versão inicial: skill autocontida (`SKILL.md`) e framework modular em `.agents/lgpd-enterprise-auditor/` (contratos do core, módulos especialistas, orquestrador por cenário, relatórios, templates e validação de paridade).
- Comandos `lgpd-full-audit`, `lgpd-saas`, `lgpd-mobile`, `lgpd-ai-llm` e `lgpd-devsecops`.
- READMEs em inglês e português e licença MIT.

[Não lançado]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.14.0...HEAD
[1.14.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.13.1...v1.14.0
[1.13.1]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.13.0...v1.13.1
[1.13.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.12.0...v1.13.0
[1.12.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.10.1...v1.11.0
[1.10.1]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.10.0...v1.10.1
[1.10.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.8.1...v1.9.0
[1.8.1]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.6.1...v1.7.0
[1.6.1]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.3.2...v1.4.0
[1.3.2]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/releases/tag/v1.1.0
[1.0.0]: https://github.com/BrunoLagoa/lgpd-enterprise-auditor/commit/8e4f21b
