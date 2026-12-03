# Harness Core — Registro de Decisões

> **Fonte oficial** das decisões do Harness Core. Os demais documentos detalham, e em caso de conflito vale a decisão `Aceita` mais recente.
> **Formato:** ID estável (`D-NNN`), status, contexto, decisão, justificativa, alternativas e consequências. Decisões substituídas não são apagadas: são marcadas `Substituída por D-XXX`. IDs **nunca** são renumerados.
> **Ciclo de status:** `Proposta` → `Aceita` | `Rejeitada` → (`Substituída`). Governança em D-028.

## Histórico do registro

| Data | Missão | Mudança |
|---|---|---|
| 2026-12-03 | 002 | D-001 a D-017 criadas como `Proposta`; questões Q-01 a Q-11 abertas |
| 2026-12-03 | 003 | D-001 a D-017 revisadas e **aceitas**; Q-01 a Q-11 **resolvidas** (D-018 a D-028); D-001, D-010, D-015 e D-017 complementadas (ver nota "Revisão M003" em cada uma) |

---

## Índice

| ID | Decisão | Status |
|---|---|---|
| D-001 | O Core é uma fundação de padrões, contratos, catálogo e orientações, não um runtime | Aceita |
| D-002 | O Core não contém nem exige agent loop, model adapter, runtime ou interface própria | Aceita |
| D-003 | Critérios de simplicidade obrigatórios para entrar no Core | Aceita |
| D-004 | Host-first: agente → host → orientação → ferramenta existente → ferramenta própria | Aceita |
| D-005 | Artefatos neutros de linguagem: Markdown, YAML, JSON e JSON Schema | Aceita |
| D-006 | Contrato de ferramenta único com interfaces plurais (CLI, MCP, HTTP, biblioteca) | Aceita |
| D-007 | Envelope de resultado e conjunto fechado de códigos de erro | Aceita |
| D-008 | Missões são documentos (Mission Standard), sem orquestrador | Aceita |
| D-009 | Permissões: níveis de risco, restrição mais forte prevalece, fail-closed; aplicação no host e nas ferramentas | Aceita |
| D-010 | Sem banco de dados obrigatório: persistência por arquivos versionados | Aceita |
| D-011 | Sem sistema de plugins obrigatório: catálogo descritivo e configuração do host | Aceita |
| D-012 | Descoberta de capacidades por verificação guiada (Host Capability Check) | Aceita |
| D-013 | Validação baseada em evidência ("verifique o mundo") | Aceita |
| D-014 | Hierarquia de Harnesses e "nenhuma camada afrouxa outra" | Aceita |
| D-015 | Auditoria DeepSeek: adotar ideias, não código nem arquitetura; perda e reconstrução do relatório | Aceita |
| D-016 | Idioma: documentos em pt-BR, identificadores em inglês | Aceita |
| D-017 | Estrutura mínima de diretórios | Aceita |
| D-018 | `AGENTS.md` como ponto de entrada (Q-02) | Aceita |
| D-019 | Engineering Harness é o primeiro Harness especializado (Q-03) | Aceita |
| D-020 | Missões e relatórios em `harness/missions/` e `harness/reports/` nos projetos (Q-05) | Aceita |
| D-021 | Licença MIT para o conteúdo próprio do Harness Core (Q-09) | Aceita |
| D-022 | Relatório da Fase 1 reconstruído em `research/` (Q-10) | Aceita |
| D-023 | Política de licenças para ferramentas e dependências (Q-08) | Aceita |
| D-024 | Distribuição do Core por referência versionada (Q-01) | Aceita |
| D-025 | Nenhuma ferramenta própria agora; `contract-lint` é a primeira candidata (Q-04) | Aceita |
| D-026 | Rigor e versionamento dos padrões (Q-06) | Aceita |
| D-027 | Cinco níveis de risco mantidos; regra para dados sensíveis (Q-07) | Aceita |
| D-028 | Governança das decisões (Q-11) | Aceita |

> **Nota de correspondência (Missão 003):** o texto da Missão 003 se refere à "ausência de sistema de plugins" como D-010 e à "ausência de banco de dados" como D-011. No registro, os IDs são o inverso (**D-010 = banco/persistência**, **D-011 = plugins**). Os IDs originais foram mantidos para não quebrar referências. O conteúdo das duas decisões confere com a intenção da missão.

---

## Decisões de fundação (D-001 a D-017)

### D-001 — O Core é uma fundação de padrões, contratos, catálogo e orientações
- **Status:** Aceita (M003). **Contexto:** a Missão 002 define o Core como "caixa de ferramentas e guia operacional", diferente da Aria.
- **Decisão:** o Core é composto por (1) Mission Standard, (2) Tool Contracts, (3) Capability Catalog, (4) Guidelines & Policies, (5) o ponto de entrada `AGENTS.md` (D-018) e (6) ferramentas opcionais independentes, só quando justificadas. Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 1.
- **Justificativa:** documentos e contratos são o mecanismo de maior alcance e menor custo para ampliar agentes em hosts diferentes.
- **Alternativas:** Core como runtime (recomendação da Fase 1) e Core como SDK de uma linguagem. Ambas rejeitadas.
- **Consequências:** o valor do Core depende da qualidade dos documentos. As garantias técnicas ficam com o host ou com as ferramentas opcionais.
- **Revisão M003:** esta decisão substitui as recomendações de arquitetura do relatório da Fase 1 (Agent Loop, Model Adapter e Event Log como núcleo do MVP). A substituição está registrada em [research/phase-1-deepseek-harness-audit.md](research/phase-1-deepseek-harness-audit.md), seção 9. O item (5) foi acrescentado por D-018.

### D-002 — Sem agent loop, model adapter, runtime ou interface própria
- **Status:** Aceita (M003; preservada por exigência da Missão 003).
- **Decisão:** o Core não implementa nem exige agent loop, cliente de modelo, sessões, banco, memória, orquestrador, subagentes, execução em segundo plano nem interface gráfica.
- **Justificativa:** o agente é dono do próprio raciocínio, e os hosts-alvo já oferecem esses recursos. O loop do DeepSeek (`ReactLoopAgent`, `packages/core/agent-loop/src/agent.ts`) é acoplado a sessão, prompt, tools e eventos do próprio framework. Reproduzi-lo nos tornaria "outro agente".
- **Alternativas:** um loop mínimo próprio para hosts sem agente foi rejeitado; é escopo da Aria, se um dia for necessário.
- **Consequências:** limites que dependem de controlar o loop (ex.: número de steps) ficam com o host ou com o agente.

### D-003 — Critérios de simplicidade obrigatórios
- **Status:** Aceita (M003).
- **Decisão:** todo componente, ferramenta, documento ou infraestrutura proposto para o Core responde às 6 perguntas: problema concreto; por que agente/host não resolvem; por que no Core; alternativa mais simples; custo; beneficiários. Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 4.2, e o campo `justification` em [CAPABILITIES.md](CAPABILITIES.md), seção 6.
- **Justificativa:** evitar infraestrutura preventiva. O projeto de referência tem 482 manifestos de pacote.

### D-004 — Host-first
- **Status:** Aceita (M003; preservada por exigência da Missão 003).
- **Decisão:** a ordem de preferência para obter uma capacidade é: (1) o próprio agente; (2) o host; (3) uma orientação ou procedimento escrito; (4) uma ferramenta independente já existente; (5) só então, uma ferramenta própria. O que exige infraestrutura persistente ou compartilhada fica fora do Core (candidato à Aria). Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 4.3.
- **Justificativa:** não duplicar terminal, arquivos, contexto, persistência e aprovação, que Arena, Codex e Claude Code já oferecem.
- **Alternativas:** uma camada de abstração sobre todos os hosts foi rejeitada (custo alto, defasagem rápida). Ignorar as diferenças entre hosts também foi rejeitado (gera falhas sem explicação).
- **Consequências:** o comportamento pode variar entre hosts. Isso é mitigado pelo Host Capability Check (D-012) e pelo registro do ambiente no relatório.

### D-005 — Artefatos neutros de linguagem
- **Status:** Aceita (M003; preservada por exigência da Missão 003).
- **Decisão:** os artefatos do Core são Markdown (documentos/missões), YAML (manifestos, front matter), JSON (envelopes, dados) e JSON Schema draft 2020-12 (entradas/saídas). Consumir o Core não exige nenhuma linguagem ou runtime. Cada ferramenta escolhe sua tecnologia conforme a finalidade.
- **Justificativa:** proibição de dependência global de Node/TS. JSON Schema já é usado por MCP e OpenAPI.
- **Alternativas:** tipos TypeScript, Protobuf e Pydantic foram rejeitados como formato canônico.
- **Consequências:** a validação automática depende de uma ferramenta futura (`contract-lint`, D-025). Arquivos `.schema.json` formais só serão criados quando houver um consumidor automático.

### D-006 — Contrato único, interfaces plurais
- **Status:** Aceita (M003; preservada por exigência da Missão 003).
- **Decisão:** um manifesto (`tool-contract/0.1`) descreve operações, riscos, requisitos e permissões uma vez, e liga essas operações a uma ou mais interfaces: CLI, MCP, HTTP ou biblioteca. Integrações existentes são descritas sem código (`kind: integration`). Preferência para ferramentas próprias: CLI → MCP (quando precisar ser tool nativa em vários hosts) → HTTP (serviço remoto). Ver [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md).
- **Justificativa:** interoperabilidade sem impor protocolo.
- **Alternativas:** só MCP, só CLI ou um RPC próprio. Todas rejeitadas.
- **Ideias da Fase 1:** `ToolDefinition` com schema, timeout e flag de concorrência; separação entre *content* e *value*.
- **Consequências:** nenhum adaptador é desenvolvido agora. A integração com cada host usa a configuração nativa dele.

### D-007 — Envelope de resultado e códigos de erro fechados
- **Status:** Aceita (M003; preservada por exigência da Missão 003).
- **Decisão:** ferramentas próprias devolvem `{ok, data, error{code, message, retryable, retry_after_ms, details, hint}, evidence, warnings, meta}`. Os códigos vêm de um conjunto fechado de 12. Códigos específicos usam prefixo e mapeiam para um padrão. Ver [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md), seção 5.
- **Justificativa:** a recuperação de erros é do agente, mas exige erros acionáveis. Inspiração: `LlmFailure` (`packages/llm/llm/src/types.ts` L48 no DeepSeek).
- **Alternativas:** texto livre ou exceções por linguagem. Ambas rejeitadas.

### D-008 — Missões são documentos
- **Status:** Aceita (M003).
- **Decisão:** o Mission Standard define os campos obrigatórios e opcionais e o padrão de relatório. Não há orquestrador nem estado gerenciado por sistema. O armazenamento segue D-020. Ver [MISSION_STANDARD.md](MISSION_STANDARD.md).
- **Justificativa:** estruturar uma missão não exige software. O formato das Missões 001–003 foi a base do padrão.
- **Alternativas:** gerenciador de tarefas (candidato à Aria) e template com passos obrigatórios (viola a autonomia). Ambos rejeitados.

### D-009 — Permissões
- **Status:** Aceita (M003; preservada por exigência da Missão 003).
- **Decisão:** o Core define cinco níveis de risco (`read`, `write-local`, `execute`, `external`, `irreversible`; refinados em D-027), a regra "a restrição mais forte prevalece" (nenhuma camada afrouxa outra), o comportamento fail-closed, credenciais por referência e o princípio "conteúdo externo é dado". A aplicação técnica fica com o host (sandbox, aprovação) e com cada ferramenta própria (limites no código). Não há sistema central de permissões ou aprovação. Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 6.
- **Justificativa:** os hosts-alvo já aplicam sandbox e aprovação. A segurança *aplicada* é garantida pelos limites que cada ferramenta própria impõe ([TOOL_CONTRACTS.md](TOOL_CONTRACTS.md), seção 9).
- **Ideias da Fase 1:** guards que só negam; aprovação *fail-closed*; credenciais resolvidas a cada operação; modos de sandbox como vocabulário.
- **Lições negativas da Fase 1:** o plan mode do DeepSeek é só orientação textual, e o bridge de mods roda sem sandbox. Por isso distinguimos controle técnico de controle textual.
- **Lacuna conhecida:** em hosts sem sandbox nem aprovação, a segurança depende do agente e das ferramentas. A candidata para esse caso é `confined-exec` ([CAPABILITIES.md](CAPABILITIES.md), seção 5).

### D-010 — Sem banco de dados obrigatório: persistência por arquivos versionados
- **Status:** Aceita (M003; preservada por exigência da Missão 003; ver a nota de correspondência no índice).
- **Decisão:** missões, relatórios, decisões e catálogos são arquivos versionados nos repositórios. O Core não tem banco, sessão nem memória.
- **Justificativa:** persistência auditável e portável, sem infraestrutura.
- **Lição concreta:** o relatório da Fase 1, salvo fora do repositório, se perdeu quando o ambiente foi renovado (ver D-015, D-022).
- **Alternativas:** um event log em SQLite/JSONL foi rejeitado para o Core. Pode voltar como a ferramenta `mission-journal` (candidata) ou na Aria.
- **Revisão M003:** a convenção de local para missões e relatórios dos projetos foi definida em D-020.

### D-011 — Sem sistema de plugins obrigatório
- **Status:** Aceita (M003; preservada por exigência da Missão 003; ver a nota de correspondência no índice).
- **Decisão:** as capacidades são integradas por (1) entradas no catálogo, (2) manifestos e (3) a configuração nativa do host (servidores MCP, CLIs permitidos). Não há microkernel, registro dinâmico nem carregamento de plugins. O catálogo de integrações externas começa vazio e cresce conforme as missões reais.
- **Justificativa:** o microkernel Cordis do DeepSeek se justifica porque o DeepSeek é um runtime. O Core não é.
- **Ideia preservada:** se um dia houver registro dinâmico, todo registro deve ser reversível e os consumidores devem depender de contratos.
- **Gatilho de reavaliação:** 5 ou mais ferramentas próprias e a configuração manual comprovadamente virando gargalo ([ARCHITECTURE.md](ARCHITECTURE.md), seção 11).

### D-012 — Descoberta de capacidades por verificação guiada
- **Status:** Aceita (M003).
- **Decisão:** o agente verifica as capacidades do host com a lista canônica ([CAPABILITIES.md](CAPABILITIES.md), seção 2) e registra o resultado no relatório. Não há serviço de descoberta.
- **Alternativas:** perfis fixos por host ficam só como observação não normativa. A ferramenta `host-probe` fica como candidata com gatilho.

### D-013 — Validação baseada em evidência
- **Status:** Aceita (M003).
- **Decisão:** os critérios de aceitação são verificáveis e indicam sua evidência, com tipos padronizados (`command`, `file`, `reference`, `observation`, `decision`). É proibido declarar como executado o que não foi. Ver [MISSION_STANDARD.md](MISSION_STANDARD.md), seções 4–5.
- **Divisão:** o Core define o padrão; Functional e Project Harnesses fornecem os validadores.

### D-014 — Hierarquia de Harnesses
- **Status:** Aceita (M003).
- **Decisão:** Core → Functional Harnesses → Project Harnesses. A Aria consome o Core e pode integrar Functional Harnesses, mas tem liberdade para ter infraestrutura própria (execução, memória, coordenação). Cada camada pode endurecer as restrições, nunca afrouxar. Uma peça da Aria só desce para o Core se passar em D-003 sem depender da infraestrutura da Aria. Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 9.

### D-015 — Uso da auditoria DeepSeek; perda e reconstrução do relatório
- **Status:** Aceita (M003; preservada por exigência da Missão 003).
- **Decisão:** o DeepSeek Harness (`deepseek-ai/deepseek-harness`, commit `841f76d`, MIT © 2026 DeepSeek) é fonte de **ideias**. Nenhum código, subsistema ou arquitetura é adotado.
- **Adotado como ideia:** contrato de tool com schema; envelope e códigos de erro fechados; guards que só negam; aprovação fail-closed; credenciais por referência; "verify the world"; registro de decisões com ciclo de vida; níveis de sandbox como vocabulário.
- **Evitado:** microkernel de plugins; agent loop e log de sessão como núcleo; compaction e storage próprios; extensões criadas pelo modelo; código de terceiros in-process sem sandbox; acoplamentos de fornecedor.
- **Licenciamento:** nada foi copiado, então não há obrigação de atribuição. Um reaproveitamento futuro de código exige registrar a origem e a licença (o MIT do projeto e as licenças upstream dos vendorizados) e preservar os avisos. O projeto de referência depende de um pacote com licença não permissiva (`@anthropic-ai/claude-agent-sdk`) e de pacotes Apache-2.0. Aplica-se D-023.
- **Registro da perda:** o relatório original `phase-1-deepseek-harness-audit.md` não foi versionado e se perdeu quando o ambiente Arena foi renovado.
- **Revisão M003:** o relatório foi **reconstruído** (não é o original) em [research/phase-1-deepseek-harness-audit.md](research/phase-1-deepseek-harness-audit.md), com revalidação seletiva no mesmo commit `841f76d`. Ver D-022. Duas correções factuais resultaram da revalidação: são 482 manifestos `package.json` (o original falava em ~419), e no código de UI o tipo de decisão de aprovação é `'allowed-once' | 'rejected'` (a união de 4 valores vem da documentação).

### D-016 — Idioma
- **Status:** Aceita (M003).
- **Decisão:** documentos em português (pt-BR). Identificadores (IDs, campos, códigos de erro, níveis de risco) em inglês.

### D-017 — Estrutura mínima de diretórios
- **Status:** Aceita (M003).
- **Decisão:** os documentos normativos ficam na raiz. Diretórios só são criados com conteúdo real e justificativa.
- **Revisão M003:** foi criado `research/`, porque há um conteúdo concreto (D-022) e ele separa material histórico, não normativo, dos documentos normativos. `harness/missions/` e `harness/reports/` (D-020) são convenções **para os repositórios dos projetos**. Não foram criados no Core porque não há missões persistidas aqui (ver D-020, "Consequências"). `tools/` e `schemas/` continuam adiados até a primeira ferramenta ou o primeiro consumidor automático.

---

## Resolução das questões Q-01 a Q-11

| Questão (texto original) | Resolução | Decisão |
|---|---|---|
| Q-01 — Como o Core é distribuído para Harnesses e projetos? (opções: URL/versão; submodule; cópia versionada; pacote) | Referência versionada (URL + tag/commit). Cópia e submodule são opcionais. Sem pacote | D-024 |
| Q-02 — Criar `AGENTS.md` como arquivo de entrada para agentes? | **Aprovado pela Missão 003**. Criado | D-018 |
| Q-03 — Primeiro Functional Harness: Engineering ou Research? | **Engineering** (definido pela Missão 003) | D-019 |
| Q-04 — Alguma ferramenta opcional se justifica já? | Nenhuma. `contract-lint` é a primeira candidata, com gatilho concreto | D-025 |
| Q-05 — Onde ficam missões e relatórios nos projetos? | `harness/missions/` e `harness/reports/` nos repositórios dos projetos (definido pela Missão 003) | D-020 |
| Q-06 — Os campos obrigatórios do Mission Standard estão no tamanho certo? | Mantidos. Revisão obrigatória após a validação pelo Engineering Harness. Os padrões ficam em `0.x` até lá | D-026 |
| Q-07 — Os cinco níveis de risco bastam? Precisamos de um nível para dados sensíveis? | Bastam. Dados sensíveis viram uma regra de classificação, não um nível novo | D-027 |
| Q-08 — Política de licenças para ferramentas próprias e dependências | Ferramentas próprias em MIT; dependências permissivas permitidas; copyleft forte e proprietárias só com aprovação do proprietário | D-023 |
| Q-09 — Licença do próprio Harness Core | **MIT** (definido pela Missão 003). `LICENSE` adicionado | D-021 |
| Q-10 — Recuperar o relatório da Fase 1 e versioná-lo? | **Autorizado pela Missão 003**. Reconstruído em `research/` | D-022 |
| Q-11 — Quem aprova a mudança de status `Proposta` → `Aceita`? | O proprietário do repositório, diretamente ou por delegação explícita em uma missão | D-028 |

**Questões bloqueadas:** nenhuma. Os pontos que dependem de ação jurídica ou estratégica do proprietário estão registrados como *ações recomendadas*, não como bloqueios: exceções de licença (D-023), nome legal do titular (D-021) e criação de tags de release (D-024).

---

## Decisões de fechamento (D-018 a D-028)

### D-018 — `AGENTS.md` como ponto de entrada (Q-02)
- **Status:** Aceita (decidida pela Missão 003).
- **Decisão:** `AGENTS.md` na raiz é o índice operacional curto para agentes. Ele explica o que é o Core, seus limites, onde estão as especificações, como descobrir e usar capacidades, e qual é a fonte oficial das decisões (este documento). Não duplica conteúdo.
- **Justificativa:** `AGENTS.md` é uma convenção lida nativamente por vários agentes (por exemplo, o Codex) e pode ser referenciado a partir de arquivos de outros hosts (por exemplo, o `CLAUDE.md` do Claude Code). É o mecanismo de descoberta mais barato e portável.
- **Alternativas:** arquivos específicos por host (`CLAUDE.md` etc.) foram rejeitados por enquanto, porque duplicariam conteúdo. Podem ser criados nos projetos como ponteiros de uma linha, se algum host exigir.
- **Consequências:** toda mudança estrutural nos documentos exige atualizar o índice do `AGENTS.md`.

### D-019 — Engineering Harness é o primeiro Harness especializado (Q-03)
- **Status:** Aceita (decidida pela Missão 003).
- **Decisão:** o Engineering Harness (desenvolvimento, debugging, testes, revisão de código, investigação de problemas) é o **próximo projeto recomendado**, a ser desenvolvido em repositório e missão próprios, depois da consolidação do Core.
- **Justificativa:** é o domínio com missões reais já em andamento e com validadores objetivos (testes, builds, linters). Por isso é o melhor caso para validar se os padrões e contratos do Core facilitam de fato a construção de um Harness.
- **Critérios de validação do Core** (a observar na construção do Engineering Harness):
  - (1) o Mission Standard foi suficiente sem campos *ad hoc*?
  - (2) o Tool Contract descreveu as ferramentas usadas (host, CLIs, MCP) sem lacunas?
  - (3) o Host Capability Check evitou duplicar o host?
  - (4) alguma ferramenta candidata atingiu seu gatilho?
  - (5) houve contradição entre os documentos?
- **Consequências:** nada do Engineering Harness é construído nesta missão. Lacunas encontradas voltam ao Core como novas decisões (D-026).

### D-020 — Local de missões e relatórios nos projetos (Q-05)
- **Status:** Aceita (decidida pela Missão 003).
- **Decisão:** nos repositórios dos projetos, as missões persistidas ficam em `harness/missions/` e seus relatórios e evidências em `harness/reports/`. Nomes: `MISSION-NNN-slug.md` e `MISSION-NNN-slug-report.md` (evidências volumosas em `harness/reports/MISSION-NNN-slug/`). Só se persistem trabalhos que justifiquem **persistência, auditoria ou continuidade**; tarefas cotidianas não precisam de registro. O Core fornece o padrão, e cada projeto mantém seus registros.
- **Justificativa:** é a opção mais simples, versionável e portável (D-010). O prefixo `harness/` evita colisão com pastas do projeto.
- **Alternativas:** só em ferramentas de gestão (issues, Linear, Notion) foi rejeitado como fonte primária, porque fica fora do versionamento. Ainda é permitido *linkar* essas ferramentas.
- **Consequências:** o próprio repositório Harness Core **não** cria `harness/` agora. As Missões 001–003 foram emitidas no chat, e o resultado delas está consolidado nos documentos e neste registro. Se o Core vier a ter missões que precisem de continuidade, elas seguirão a mesma convenção.

### D-021 — Licença MIT (Q-09)
- **Status:** Aceita (decidida pela Missão 003).
- **Decisão:** o conteúdo próprio do Harness Core é licenciado sob MIT ([LICENSE](LICENSE)), com titular "gabielrtxofc-coder", a conta proprietária do repositório, e ano 2026.
- **Escopo:** a licença não altera as licenças de dependências, de materiais de terceiros nem de componentes externos. O material de referência citado em `research/` continua sob a licença de origem (nenhum código foi copiado).
- **Ação recomendada ao proprietário (não bloqueante):** se preferir seu nome legal ou o de uma organização como titular, basta trocar a linha de copyright do `LICENSE`.

### D-022 — Relatório da Fase 1 reconstruído (Q-10)
- **Status:** Aceita (decidida pela Missão 003).
- **Decisão:** o relatório foi reconstruído em [research/phase-1-deepseek-harness-audit.md](research/phase-1-deepseek-harness-audit.md). Ele se declara como **reconstrução** (não original), registra o commit analisado (`841f76d3c51966375ebed9b25512ebce4ac02079`) e marca cada afirmação como confirmada no código, vinda da documentação, conclusão preservada ou hipótese. Não afirma que houve testes, builds ou instalações.
- **Justificativa:** preservar o conhecimento da auditoria sem depender do histórico do Arena (D-010).
- **Consequências:** o relatório é **histórico e não normativo**. As recomendações de arquitetura originais estão marcadas como substituídas (seção 9 do relatório).

### D-023 — Política de licenças para ferramentas e dependências (Q-08)
- **Status:** Aceita (M003).
- **Decisão:**
  1. Ferramentas próprias do Core usam MIT por padrão (coerente com D-021).
  2. Dependências e integrações **permitidas** sem aprovação: licenças permissivas (MIT, BSD-2/3, ISC, Apache-2.0 preservando o NOTICE, Unlicense/CC0).
  3. Copyleft fraco (MPL-2.0, LGPL): permitido como dependência não modificada, com registro e justificativa no manifesto.
  4. Copyleft forte (GPL, AGPL), licenças proprietárias, "SEE LICENSE" não permissivas e código sem licença: **não** entram como dependência de ferramenta do Core sem aprovação explícita do proprietário.
  5. Integrações `external` que só *chamam* um serviço ou binário de terceiros (sem redistribuí-lo) registram a licença ou os termos no manifesto (`license`).
  6. Código copiado de terceiros exige registro de origem, licença e preservação de avisos.
- **Justificativa:** é a política mais simples que preserva a redistribuição sob MIT. A Fase 1 mostrou o risco real de dependências não permissivas.
- **Consequências:** as exceções são decisão do proprietário, por terem natureza jurídica. Nenhuma está pendente hoje.

### D-024 — Distribuição por referência versionada (Q-01)
- **Status:** Aceita (M003).
- **Decisão:** Harnesses e projetos consomem o Core **por referência versionada**: URL do repositório + tag (`vMAJOR.MINOR.PATCH`) ou commit, e versão de cada padrão (`mission-standard/0.1`, `tool-contract/0.1`). Projetos **podem** copiar documentos ou usar submodule quando precisarem de uso offline ou fixação forte, preservando o aviso MIT. Não haverá pacote (npm, PyPI etc.), porque o Core não tem código para distribuir.
- **Justificativa:** é a opção mais simples, portátil e reversível, sem impor um gerenciador de pacotes ou uma linguagem (D-005).
- **Alternativas:** submodule obrigatório (atrito operacional) e pacote (exigiria escolher um ecossistema). Ambos rejeitados como padrão.
- **Ação recomendada ao proprietário (não bloqueante):** criar a primeira tag (`v0.1.0`) quando esta consolidação for integrada à `main`. Isso envolve push e não foi feito nesta missão.

### D-025 — Nenhuma ferramenta própria agora (Q-04)
- **Status:** Aceita (M003).
- **Decisão:** nenhuma ferramenta opcional será construída antes de uma missão real demonstrar a lacuna (D-003, D-004). Ordem de candidatas, com gatilhos em [CAPABILITIES.md](CAPABILITIES.md), seção 5:
  1. `contract-lint`: primeira candidata. Gatilho: 3 ou mais manifestos ou missões em uso, ou retrabalho por erro de formato. Provavelmente surgirá no Engineering Harness.
  2. `mission-journal` e `evidence-capture`: candidatas para continuidade e evidência.
  3. `host-probe` e `confined-exec`: candidatas condicionadas ao host.
  4. Navegador: baixa prioridade.
- **Consequências:** o catálogo continua documentando as candidatas e seus gatilhos.

### D-026 — Rigor e versionamento dos padrões (Q-06)
- **Status:** Aceita (M003).
- **Decisão:** os campos obrigatórios do Mission Standard e do Tool Contract ficam como estão. Missões pequenas podem ser escritas direto no chat com as seções obrigatórias. Os padrões continuam em `0.x` até serem validados pelo Engineering Harness (D-019) em pelo menos **3 missões reais**. Depois disso, uma revisão registrada aqui decide pela versão `1.0`. Mudanças antes da `1.0` seguem SemVer de `0.x` (minor pode quebrar, com nota em DECISIONS).
- **Justificativa:** não há evidência para mudar os campos agora. Validar com o uso é a forma mais barata e reversível.

### D-027 — Níveis de risco e dados sensíveis (Q-07)
- **Status:** Aceita (M003).
- **Decisão:** os cinco níveis continuam. Em vez de um nível novo, entra uma **regra de classificação**: transferir, publicar ou expor dados pessoais, sensíveis, confidenciais ou credenciais para fora do limite autorizado pela missão é sempre `irreversible`, porque uma divulgação não pode ser desfeita. Ler esses dados dentro do escopo segue o nível normal da ação, mas eles não podem ser copiados para relatórios, evidências ou logs (devem ser mascarados). Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 6.1.
- **Justificativa:** preserva a simplicidade do vocabulário e cobre o risco real (a exposição). Projetos com requisitos regulatórios podem endurecer a regra (D-014).
- **Alternativas:** um nível `sensitive` foi rejeitado, porque mistura "tipo de dado" com "tipo de ação". Um atributo ortogonal de sensibilidade foi adiado até haver um projeto que exija.

### D-028 — Governança das decisões (Q-11)
- **Status:** Aceita (M003).
- **Decisão:**
  - Agentes podem **propor** decisões (status `Proposta`).
  - A mudança para `Aceita` ou `Rejeitada` é feita pelo **proprietário do repositório**, diretamente ou por **delegação explícita em uma missão**. A Missão 003 delegou essa autonomia, e por isso D-001 a D-028 estão como `Aceita`.
  - Mudar uma decisão aceita exige uma nova entrada ou a marcação `Substituída por D-XXX`, preservando o histórico.
  - Decisões com compromisso jurídico, financeiro ou estratégico não coberto por instruções existentes ficam como recomendação até o proprietário decidir.
- **Justificativa:** é a governança mínima que preserva a rastreabilidade sem criar processo burocrático.
