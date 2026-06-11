# Auditoria de Realidade DesignOps: O Framework REACH sob a Lente Humana

**Módulo:** ESMD10 – Esteira Ágil de Produção de Software  

---

## Parte 1 — Triangulação de Eficiência e Habilidade (Efficiency & Ability)

### O processo escolhido

O processo que vou auditar é o **fluxo Design-to-Code** definido na Seção 3 do nosso DESIGN_OPS.md, especificamente o pipeline que eu mesmo fui responsável por documentar na Seção 2 (Papéis e Rituais). Conforme escrito, o fluxo deveria funcionar assim:

```
Figma (protótipo validado com foco na adoção do operador)
  → Export de Design Tokens (JSON via Style Dictionary)
  → Commit na branch de feature
  → GitLab CI: lint de CSS + build do Storybook
  → MR com screenshot de comparação
  → Merge na main → publicação automática do Storybook
```

Além disso, o documento previu três rituais operacionais que eu assinei: Design Sync semanal de 30 minutos, handover via Figma + Issue no GitLab para cada mudança de interface, e review de MR com screenshot comparativo entre layout implementado e protótipo aprovado.

A intenção era que nenhum componente chegasse ao código sem ter passado por protótipo validado, tokens exportados via Style Dictionary e registro no Storybook. O DoD de design (Seção 4) adicionou ainda mais requisitos: WCAG AA validado, BackstopJS aprovado e componente documentado como "vivo" no Storybook.

### A falha — evidência

O problema central está visível no próprio Jira do grupo.

---

![Jira — backlog com EMAL-8 e EMAL-9 sem responsável enquanto EMAL-4 avançava](jira4.png)

---

A EMAL-8 ("Criar wireframes e prótotipos das telas de cadastro") ficou sem responsável e sem progresso durante toda a sprint em que o frontend foi construído. A EMAL-9 ("Configurar pipeline de CI/CD") estava na mesma situação. Isso significa que o primeiro passo do nosso fluxo documentado — protótipo validado no Figma — e a infraestrutura que recebia o resultado desse fluxo — o pipeline de CI — eram inexistentes quando o desenvolvedor começou a implementar as telas.

O que aconteceu na prática: o frontend do `orchestrator-web` foi construído com Tailwind via CDN, sem bundler, sem Style Dictionary configurado, sem Storybook instalado. O `package-lock.json` do projeto tem `"packages": {}` — vazio. Nenhuma das ferramentas listadas no nosso DESIGN_OPS.md como pilares do fluxo foi de fato instalada.

---

![Jira — visão geral do projeto evidenciando ausência de progresso nas tarefas de infraestrutura](jira1.png)

---

### Análise crítica

Separando as duas dimensões do REACH que aparecem aqui:

No lado da **Eficiência**: o problema não foi excesso de reunião nem overhead operacional. Foi o oposto — o fluxo que documentamos precisava de uma infraestrutura já pronta para funcionar: Style Dictionary configurado, Storybook rodando, lint de CSS no CI, pipeline aceitando trigger de commit de tokens. Quando a EMAL-8 e a EMAL-9 estavam paradas no backlog, essa infraestrutura simplesmente não existia. Então o que aconteceu foi que alguém foi lá e implementou as telas do jeito que dava — sem esperar o protótipo, sem esperar o pipeline. O fluxo de 5 passos virou passo 4 executado antes dos passos 1, 2 e 3.

No lado da **Habilidade**: essa parte é mais difícil de escrever porque envolve admitir algo sobre mim mesmo. Eu fui responsável pela Seção 2. Li a Seção 7 (versionamento semântico do design system) e entendi a lógica — SemVer para tokens, `conventional-changelog` automatizando entradas no `CHANGELOG.md`, política de breaking changes com sprint de depreciação antes da remoção. Teoricamente sólido. Mas a verdade é que nenhum de nós do grupo tinha chegado perto de configurar isso antes. Conventional Commits não é o padrão dos nossos commits no repositório. O design system não existe como pacote npm. Documentamos práticas que lemos em referências sem ter passado por elas na prática — e isso apareceu quando o projeto avançou e o fluxo não saiu do papel.

No fundo, as duas dimensões se alimentam: sem infraestrutura (Efficiency) não tem como exercitar as habilidades (Ability), e sem habilidade consolidada o time não prioriza montar a infraestrutura. A EMAL-8 ficou sem dono no backlog porque ninguém se sentia seguro o suficiente para pegar essa task e conduzir do jeito certo.

O que funcionou por compensação foi competência individual: as cores definidas diretamente no CSS (`#09090B`, `#22D3EE`, `#34D399`) são consistentes entre si e o Lighthouse chegou a 98 em performance e 100 em acessibilidade — não por processo de DesignOps, mas porque quem implementou tinha bom julgamento visual. Isso é exatamente o que o DesignOps deveria eliminar como dependência: resultado que depende do talento de uma pessoa específica, não de processo replicável.

---

## Parte 2 — O Desafio da Clareza e dos Resultados (Clarity & Results)

### A decisão resgatada

A decisão que vou analisar é a **definição completa da identidade visual e da arquitetura de informação do dashboard** — tema escuro com fundo `#09090B`, tipografia Space Grotesk, hierarquia visual para varredura em F, badges coloridos por severidade (`#34D399` para sucesso, `#FB7185` para erro, `#F59E0B` para aviso) — e como essa decisão chegou ao produto final sem passar pelo processo de validação que o DESIGN_OPS.md prescrevia.

Essa decisão é a mais relevante para auditar porque é o principal entregável de interface do projeto: é o que a Jacto Drones viu quando olhou para o nosso trabalho.

### A evidência

O feedback do Prof. Arakaki na sprint de assessment (feedback individual, sprint de entrega do artefato de configuração da esteira) contém a seguinte observação direta:

> *"faltam data, autoria, identificação da reunião, participantes, link de ata, gravação, transcrição ou qualquer outro mecanismo que permita confirmar a evidência com segurança. Para um assessment AS-IS, isso é importante. A anotação ajuda o grupo a trabalhar, mas não tem força plena de evidência auditável."*

---

![Feedback individual — Prof. Arakaki, parte 1](feedback1.png)

![Feedback individual — Prof. Arakaki, parte 2](feedback2.png)

![Feedback individual — Prof. Arakaki, parte 3 — "Em Referências: fraco em evidencias auditáveis. Nota neste item: 0,5 / 1. Nota final: 6,0 / 10."](feedback3.png)

---

Esse feedback não é sobre interface visual — e é precisamente por isso que ele é a evidência mais forte disponível para esta parte. A lógica é a seguinte: se os artefatos de engenharia, que são o núcleo técnico do projeto e receberam atenção de oito pessoas ao longo de várias semanas, não passaram no critério de auditabilidade do avaliador, o que dizer das decisões de design? Essas nunca tiveram nem issue aberta no GitLab, nunca tiveram data, autoria ou ata de reunião vinculada. Se o núcleo técnico falhou em rastreabilidade, o processo de design — que sequer tinha o canal formal que documentamos operacionalizado — está num nível ainda mais precário. O feedback do professor não é evidência indireta: é a confirmação oficial de que o projeto como um todo não fechou o ciclo de evidência auditável, e o DesignOps estava inserido nesse mesmo projeto.

O complemento vem do feedback de grupo da mesma sprint: *"faltou explicitar uma matriz de premissas, risco e sensibilidade dos deltas projetados"* e *"falta fechar o ciclo de medição"*. O padrão é consistente: o grupo documenta intenções bem, mas não fecha o ciclo com evidência verificável.

### Análise crítica

A dimensão de **Clareza** no REACH pergunta: os parceiros externos entendem o que o time de design faz e como se envolver com eles? O DESIGN_OPS.md previa na Seção 2 que *"toda mudança de interface abre uma issue descrevendo o que muda, por quê e qual comportamento do usuário essa mudança endereça."* Nenhuma issue desse tipo existe no Jira do grupo — nem a EMAL-8, que era justamente a issue de prototipagem, chegou a ter descrição de comportamento do usuário, porque ficou sem responsável e sem conteúdo.

O feedback do professor confirma isso de um ângulo diferente: ele não conseguiu auditar a origem das evidências do projeto porque faltavam data, autoria e vínculo com reunião. Se o avaliador oficial não consegue rastrear de onde vêm as decisões técnicas, a Jacto Drones — que não acompanhou o dia a dia do desenvolvimento — certamente não tinha como entender por que o dashboard foi construído com as escolhas visuais que foi. A Clareza no sentido do REACH depende de artefatos que criem esse canal de compreensão. Eles não existiram.

A dimensão de **Resultados** é onde a falha fica mais precisa. A Seção 4 do DESIGN_OPS.md definia como gate de qualidade o BackstopJS aprovado e como KPI central a "Usabilidade de Gatekeeper": *"tempo que um engenheiro leva para identificar um 'Gargalo de Segurança' no dashboard. O alvo é o reconhecimento em menos de 10 segundos."* Essa é uma boa métrica — específica, mensurável, orientada ao usuário real da Jacto. O problema é que ela nunca foi medida. Não há nenhum registro de teste com engenheiro da Jacto usando o dashboard, nenhum resultado de BackstopJS, nenhum log de sessão de usabilidade.

O que temos como Resultado medido é o Lighthouse: 98 em performance, 100 em acessibilidade. É genuinamente bom, mas é uma métrica técnica de carregamento de página — não responde se um operador de drones entende o estado da pipeline em 10 segundos sob pressão de campo. A distância entre o que o DESIGN_OPS.md definiu como sucesso e o que de fato foi medido é o gap de Resultado central desta auditoria.

O feedback de grupo reforça esse padrão estrutural: *"faltou explicitar uma matriz de premissas, risco e sensibilidade dos deltas projetados."* Aplicado ao DesignOps, isso se traduz assim: definimos métricas como Cycle Time de Handover e Cobertura de Design System, mas nunca declaramos as premissas por trás delas — que o Storybook estaria rodando, que haveria protótipo aprovado antes do código, que a Jacto forneceria um engenheiro para o teste de 10 segundos. Sem premissas explícitas, as métricas são intenções, não resultados. E intenção não é evidência auditável, como o próprio avaliador deixou registrado.

---

## Parte 3 — A Lente Humana e a Saúde do Time (Health)

### A etapa irreal identificada

Vou apontar a seção do DESIGN_OPS.md que, com honestidade, foi escrita para completar o documento bem, não para ser executada: a **Seção 7 inteira — Versionamento Semântico do Design System e Gestão de Changelog**.

Essa seção, cuja responsabilidade foi do Thiago Volcati, descreve com precisão técnica como versionar o design system com SemVer, gerar changelog automático via `conventional-changelog`, implementar política de breaking changes com ciclo de depreciação de uma sprint, bloquear tokens depreciados via `stylelint`. O conteúdo está correto. A lógica é impecável. E não tinha a menor chance de ser implementada.

Para executar o que a Seção 7 descreve, precisaríamos ter: (1) um design system já versionado como pacote npm, (2) Conventional Commits sendo seguidos por todos os membros do grupo em todos os commits que tocam tokens, (3) `stylelint` configurado e rodando no CI bloqueando tokens depreciados, (4) pelo menos um ciclo de sprint em que uma mudança de token foi depreciada antes de ser removida. Nenhum desses pré-requisitos existiu. O design system não é um pacote — as cores vivem como valores hardcoded em `dashboard.css`. O CI não tem stage de lint visual. Os commits do grupo não seguem Conventional Commits.

A mesma crítica se aplica, em grau menor, à **Seção 6** (Gestão de Design Debt): o protocolo de gerar issues com label `design-debt` automaticamente a partir de falhas do BackstopJS pressupõe que o BackstopJS está rodando — e ele nunca foi instalado.

### A evidência

A Seção 7 do DESIGN_OPS.md afirma que todos os commits que tocam `src/tokens/` devem seguir a especificação Conventional Commits — padrões como `feat(tokens): descrição`, `fix(tokens): descrição` e `feat(button)!: breaking change`. A Seção 2 previa que todo MR com mudança de interface teria reviewer atribuído, label descritiva e screenshot comparativo.

O MR !41 do repositório do grupo contradiz os dois requisitos ao mesmo tempo.

---

![MR !41 — "feat: ponderada" — sem reviewer, sem labels, sem milestone, aprovação opcional](commit.png)

---

O artefato de CI desse mesmo MR (!41) registra 32 testes passando com 0 falhas — o pipeline de testes de código funcionava. Mas os estágios de DesignOps que o DESIGN_OPS.md prescrevia — lint de CSS, build do Storybook, screenshot comparativo — não aparecem em nenhum dos estágios da pipeline. O CI era robusto para engenharia de software e inexistente para design.

---

### Análise crítica

O impacto na Saúde do time não foi o que se esperaria ler numa análise corporativa. Não teve burnout por excesso de processo, não teve membros sobrecarregados com tarefas de DesignOps. O impacto foi mais silencioso e mais difícil de nomear: **o plano ambicioso criou uma sensação coletiva de que a parte de design estava "coberta" pelo documento, quando na prática não estava sendo executada por ninguém.**

Eu fui o responsável pela Seção 2. Documentei o Design Sync semanal de 30 minutos como ritual estabelecido. Na realidade, durante o módulo inteiro não houve uma única reunião separada de design — o que houve foram fragmentos de 10 minutos no final das dailies quando alguém lembrava de perguntar "e o Figma, como tá?". Essa pergunta informal nunca virou registro, nunca virou issue, nunca virou protótipo aprovado. O ritual existia no papel e era inexistente na prática.

O efeito concreto na carga de trabalho dos colegas foi esse: quem implementou o frontend — as telas de login, a dashboard, a paleta de cores inteira — fez isso sozinho, sem processo de revisão de design funcionando. Não houve ninguém verificando se a implementação estava alinhada com algum protótipo, porque o protótipo não existia. Toda a carga de decisão visual caiu sobre uma pessoa que já estava com a carga de backend e frontend ao mesmo tempo. Isso não aparece em nenhuma issue do Jira como "tarefa de DesignOps" — aparece implicitamente no fato de que a EMAL-8 ficou sem dono enquanto as telas iam sendo construídas de qualquer jeito.

O efeito na saúde coletiva mais ampla foi uma divisão silenciosa de responsabilidade: como o DESIGN_OPS.md descrevia papéis formais de "UX/UI Lead", "Dev Lead" e "DevOps Engineer" para a parte de design, ninguém se sentiu no papel de perguntar "mas o fluxo de design está funcionando de verdade?". O documento funcionou como substituto da conversa. E quando o documento substitui a conversa, ninguém percebe que o processo parou — porque o papel diz que está rodando.

O que deveria ter sido cortado do plano para que o DesignOps fosse de fato um facilitador:

**Cortar integralmente:** Seção 7 (versionamento semântico do design system). Requer infraestrutura de pacote npm, CI configurado para lint de tokens e histórico de sprints para implementar ciclo de depreciação. Para um projeto de módulo acadêmico de 10 semanas, isso é arquitetura para o futuro, não operação presente.

**Cortar e simplificar:** BackstopJS e testes de regressão visual automatizados (mencionados na Seção 4 e Seção 6). A alternativa viável era: antes de aprovar um MR com mudança visual, um membro do grupo abre o browser, tira screenshot e cola no MR. Manual, feio, mas rastreável. E zero custo de setup.

**Substituir por versão mínima viável:** o Design Sync semanal de 30 min poderia virar uma pergunta obrigatória no template de MR: "Essa mudança afeta alguma tela? Se sim, anexe screenshot comparando com o Figma." Três linhas num template de MR fazem o trabalho de uma cerimônia semanal que nunca aconteceu.

**Manter com pequeno ajuste:** o fluxo de tokens da Seção 3 era o elemento de maior valor real para o projeto. Não precisava de Style Dictionary. Bastava um arquivo `src/tokens/colors.css` com as variáveis CSS versionado no repositório. As cores já estavam definidas consistentemente no código — só faltava extraí-las para um arquivo separado e declarar que aquele era o ponto único de verdade. Isso teria levado uma hora e dado ao fluxo a rastreabilidade que ele não teve.

No final, o melhor indicador de saúde de um time universitário fazendo DesignOps é simples: o processo cabe na rotina real de quem tem aula de manhã, sprint de backend à tarde e entrega na sexta? O nosso plano não cabia. E o sintoma mais claro disso é que eu, responsável pelos rituais de colaboração, não sei dizer em que sprint fizemos o último Design Sync.