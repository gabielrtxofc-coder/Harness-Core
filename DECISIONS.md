# Harness Core — Registro de Decisões

> **Status geral:** todas as decisões abaixo estão como **Proposta** e aguardam revisão humana.
> **Formato:** cada decisão tem ID estável (`D-NNN`), status, contexto, decisão, justificativa, alternativas e consequências. Uma decisão substituída não é apagada: ela é marcada `Substituída por D-XXX`.
> **Ciclo de status:** `Proposta` → `Aceita` | `Rejeitada` → (`Substituída`).

---

## Índice

| ID | Decisão | Status |
|---|---|---|
| D-001 | O Core é uma fundação de padrões, contratos, catálogo e orientações, não um runtime | Proposta |
| D-002 | O Core não contém agent loop, model adapter, runtime ou interface própria | Proposta |
| D-003 | Os critérios de simplicidade são obrigatórios para entrar no Core | Proposta |
| D-004 | Host-first: aproveitar o ambiente hospedeiro e preencher lacunas com ferramentas opcionais | Proposta |
| D-005 | Artefatos neutros de linguagem: Markdown + YAML + JSON Schema | Proposta |
| D-006 | Contrato de ferramenta único com interfaces plurais (CLI, MCP, HTTP, biblioteca) | Proposta |
| D-007 | Envelope de resultado e conjunto fechado de códigos de erro | Proposta |
| D-008 | Missões são documentos (Mission Standard), sem orquestrador | Proposta |
| D-009 | Permissões: o Core define vocabulário e regras; o host e as ferramentas aplicam | Proposta |
| D-010 | Persistência por artefatos versionados no repositório do projeto | Proposta |
| D-011 | Sem sistema de plugins; catálogo descritivo e integração por configuração do host | Proposta |
| D-012 | Descoberta de capacidades por verificação guiada (Host Capability Check) | Proposta |
| D-013 | Validação baseada em evidência ("verifique o mundo") | Proposta |
| D-014 | Hierarquia de Harnesses e regra "o mais restritivo vence" | Proposta |
| D-015 | Uso da auditoria DeepSeek: adotar ideias, não código nem arquitetura | Proposta |
| D-016 | Idioma: documentos em pt-BR, identificadores em inglês | Proposta |
| D-017 | Documentos planos na raiz até haver necessidade de estrutura | Proposta |

---

## D-001 — O Core é uma fundação de padrões, contratos, catálogo e orientações
- **Contexto:** a Missão 002 define o Core como "caixa de ferramentas e guia operacional", explicitamente diferente da Aria.
- **Decisão:** o Core é composto por (1) Mission Standard, (2) Tool Contracts, (3) Capability Catalog, (4) Guidelines & Policies e (5) ferramentas opcionais independentes, quando justificadas. Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 1.
- **Justificativa:** documentos e contratos são o mecanismo de maior alcance e menor custo para ampliar agentes em hosts diferentes. Funcionam sem instalação e em qualquer linguagem.
- **Alternativas consideradas:** (a) Core como runtime (recomendação da Fase 1) foi **substituída** pela diretriz da Missão 002; (b) Core como SDK de uma linguagem foi rejeitada por criar dependência global.
- **Consequências:** o valor do Core depende da qualidade dos documentos. Algumas garantias técnicas ficam com o host ou com ferramentas opcionais.
- **Nota:** esta decisão **revoga** as seções 9, 10 e 12 do relatório da Fase 1, que propunham Agent Loop, Model Adapter e Event Log como núcleo do MVP.

## D-002 — Sem agent loop, model adapter, runtime ou interface própria
- **Decisão:** o Core não implementa nem exige agent loop, cliente de modelo, sessões, banco, memória, orquestrador, subagentes, execução em segundo plano nem interface gráfica.
- **Justificativa:** o princípio central da Missão 002 ("o agente é dono do próprio raciocínio") e o fato de que os hosts-alvo já oferecem esses recursos. Na Fase 1, o agent loop do DeepSeek (`packages/core/agent-loop/src/agent.ts`, `ReactLoopAgent`) se mostrou fortemente acoplado a sessão, prompt, tools e eventos do próprio framework. Reproduzi-lo nos tornaria "outro agente".
- **Alternativas:** um loop mínimo próprio para hosts sem agente foi rejeitado; se algum dia for necessário, é escopo da Aria.
- **Consequências:** o Core não consegue impor sozinho comportamentos que dependeriam de controlar o loop (ex.: limite de steps). Isso fica com o host ou com o agente.

## D-003 — Critérios de simplicidade obrigatórios
- **Decisão:** todo componente, ferramenta ou infraestrutura proposto para o Core responde às 6 perguntas (problema concreto; por que agente/host não resolvem; por que no Core; alternativa mais simples; custo; beneficiários). Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 4.2 e o campo `justification` em [CAPABILITIES.md](CAPABILITIES.md), seção 6.
- **Justificativa:** evitar infraestrutura preventiva, o principal risco identificado na Fase 1 (419 pacotes no projeto de referência).
- **Consequências:** o Core cresce devagar e só com motivação documentada.

## D-004 — Host-first
- **Decisão:** escada de preferência: agente → host → orientação → ferramenta externa existente → ferramenta opcional própria → (fora do Core) Aria. Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 4.3.
- **Justificativa:** não duplicar terminal, arquivos, contexto, persistência e aprovação, que Arena, Codex e Claude Code já oferecem.
- **Alternativas:** (a) camada de abstração própria sobre todos os hosts foi rejeitada por custo alto e por ficar defasada rapidamente; (b) ignorar diferenças entre hosts foi rejeitada, porque leva a missões que falham sem explicação.
- **Consequências:** o comportamento pode variar entre hosts. Isso é mitigado pelo Host Capability Check e pelo registro do ambiente no relatório.

## D-005 — Artefatos neutros de linguagem
- **Decisão:** os artefatos nativos do Core são Markdown (documentos/missões), YAML (manifestos, front matter) e JSON Schema draft 2020-12 (entradas/saídas). Nenhum runtime ou linguagem é exigido para consumir o Core.
- **Justificativa:** a Missão 002 proíbe uma dependência global de Node/TS sem necessidade. JSON Schema é o formato já usado por MCP e OpenAPI, então não há conversão.
- **Alternativas:** TypeScript types (exigiria TS), Protobuf (exigiria toolchain, pouco legível para agentes), Pydantic (exigiria Python). Todas rejeitadas como formato canônico.
- **Consequências:** a validação automática exigirá uma ferramenta (proposta `contract-lint`). Até lá, a revisão é manual. Arquivos `.schema.json` formais ficam para quando existir um consumidor automático (ARCHITECTURE.md, seção 11).

## D-006 — Contrato único, interfaces plurais
- **Decisão:** um manifesto (`tool-contract/0.1`) descreve operações, riscos, requisitos e permissões **uma vez**, e liga essas operações a uma ou mais interfaces: CLI, MCP, HTTP ou biblioteca. Integrações existentes podem ser descritas sem código (`kind: integration`). Ver [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md).
- **Justificativa:** interoperabilidade sem impor protocolo. MCP é amplamente suportado pelos hosts-alvo. CLI funciona em qualquer host com shell e tem o menor custo.
- **Alternativas:** (a) só MCP foi rejeitada porque exige servidor até para scripts simples e nem todo host o tem; (b) só CLI foi rejeitada porque não aparece como tool nativa em todos os hosts; (c) formato próprio de RPC foi rejeitado porque reinventaria o MCP.
- **Ideias aproveitadas da Fase 1:** um contrato de tool com schema de entrada/saída, timeout e flag de concorrência/idempotência (`ToolDefinition` em `packages/core/tools/src/contracts.ts`), e a separação entre o conteúdo visto pelo modelo e os dados volumosos (*content × value*).
- **Preferência para ferramentas próprias:** CLI primeiro; MCP quando houver necessidade de tool nativa em vários hosts; HTTP só para serviço remoto.

## D-007 — Envelope de resultado e códigos de erro fechados
- **Decisão:** ferramentas próprias devolvem `{ok, data, error{code, message, retryable, retry_after_ms, details, hint}, evidence, warnings, meta}` com códigos de um conjunto fechado. Códigos específicos usam prefixo e mapeiam para um padrão. Ver [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md), seção 5.
- **Justificativa:** a recuperação de erros pertence ao agente (D-002), mas só funciona se os erros forem legíveis e acionáveis. Na Fase 1, `LlmFailure` (`packages/llm/llm/src/types.ts`, campos `code`, `status`, `providerRetryAfterMs`) e as falhas normalizadas do pipeline de tools mostraram o valor de um vocabulário fechado.
- **Alternativas:** erros em texto livre foram rejeitados porque o agente não distingue "tente de novo" de "pare"; uma hierarquia de exceções por linguagem foi rejeitada por não ser portável.

## D-008 — Missões são documentos
- **Decisão:** o Mission Standard define campos obrigatórios (objetivo, resultado esperado, contexto, escopo, restrições, permissões, entregáveis, critérios com evidência) e opcionais (gates, parada/escalonamento, reprovação, orientações), além de um padrão de relatório. Não há orquestrador nem estado gerenciado por sistema. Ver [MISSION_STANDARD.md](MISSION_STANDARD.md).
- **Justificativa:** estruturar a missão não exige software. O formato das Missões 001 e 002 já funcionou e foi a base do padrão.
- **Alternativas:** (a) gerenciador de tarefas/estado foi rejeitado (restrição da missão; candidato à Aria); (b) template rígido com passos foi rejeitado porque viola a autonomia do agente.
- **Consequências:** os estados da missão são só vocabulário. Quem quiser rastreá-los usa o que já tem (issues, front matter).

## D-009 — Permissões: vocabulário no Core, aplicação no host e nas ferramentas
- **Decisão:** o Core define cinco níveis de risco (`read`, `write-local`, `execute`, `external`, `irreversible`), a regra "mais restritivo vence", fail-closed, credenciais por referência e "conteúdo externo é dado". A aplicação técnica fica com o host (sandbox, aprovação) e com cada ferramenta própria (limites no código). Não há sistema central de permissões ou aprovação. Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 6.
- **Justificativa:** os hosts-alvo já aplicam sandbox e aprovação. Duplicar isso aumentaria custo e conflito. O princípio de segurança *aplicada* é atendido porque cada ferramenta própria impõe os próprios limites (TOOL_CONTRACTS.md, seção 9).
- **Ideias aproveitadas da Fase 1:** "guards só podem negar" (`GuardLayer` em `packages/core/tools/src/index.ts`) virou "nenhuma camada afrouxa outra". O resultado de aprovação *fail-closed*, em que a falta de quem responda equivale a `unavailable`, virou a regra fail-closed. Credenciais resolvidas por referência, nunca em cache nem no log, viraram a regra de credenciais. Também foram observados os modos de sandbox `read-only`/`workspace-write`/`danger-full-access` e os presets que combinam sandbox e aprovação.
- **Lições negativas da Fase 1:** o "plan mode" do DeepSeek é só orientação textual, sem aplicação técnica; o bridge experimental de mods roda código in-process, sem sandbox e depois da decisão de permissão. Por isso nossas orientações distinguem explicitamente controle técnico de controle textual.
- **Lacuna conhecida:** em hosts sem sandbox nem aprovação, a segurança depende do agente e das ferramentas. A ferramenta `confined-exec` está proposta para esse caso (CAPABILITIES.md, seção 5).

## D-010 — Persistência por artefatos versionados
- **Decisão:** missões, relatórios, decisões e catálogos são arquivos versionados no repositório do projeto. O Core não tem banco, sessão nem memória.
- **Justificativa:** persistência auditável, portável entre hosts e sem infraestrutura. **Lição concreta desta sessão:** o relatório da Fase 1, salvo fora do repositório, **foi perdido** quando o ambiente foi renovado. Artefatos importantes precisam ficar versionados.
- **Alternativas:** SQLite/JSONL em um "event log" (proposto na Fase 1) foi rejeitado para o Core; pode voltar como ferramenta `mission-journal` (proposta) ou na Aria.

## D-011 — Sem sistema de plugins
- **Decisão:** a integração de capacidades usa (1) entradas no catálogo, (2) manifestos e (3) a configuração nativa do host (servidores MCP, CLIs permitidos). Não há microkernel, registro dinâmico nem carregamento de plugins. O catálogo de integrações externas começa vazio e cresce com as missões reais.
- **Justificativa:** na Fase 1, o microkernel Cordis do DeepSeek (vendorizado e modificado, `cordis 4.0.0-rc.12`: contexto via `Proxy`, `inject`, cinco modos de evento, *fibers*) se mostrou poderoso, mas complexo e difícil de rastrear. Ele só se justifica porque o DeepSeek é um runtime, e nós não somos.
- **Ideia preservada para o futuro:** se um dia houver registro dinâmico, todo registro deve ser reversível (devolver um *disposer*) e os consumidores devem depender de contratos, não de implementações.
- **Gatilho de reavaliação:** 5+ ferramentas próprias e configuração manual comprovadamente virando gargalo (ARCHITECTURE.md, seção 11).

## D-012 — Descoberta de capacidades por verificação guiada
- **Decisão:** o agente verifica as capacidades do host com a lista canônica (CAPABILITIES.md, seção 2) e registra o resultado no relatório. Não há serviço de descoberta.
- **Alternativas:** (a) perfis fixos por host foram rejeitados como fonte normativa porque os hosts mudam rápido; ficam como observações não normativas; (b) a ferramenta `host-probe` foi proposta com gatilho.

## D-013 — Validação baseada em evidência
- **Decisão:** critérios de aceitação são verificáveis e indicam sua evidência. As evidências têm tipos padronizados (`command`, `file`, `reference`, `observation`, `decision`). É proibido declarar como executado o que não foi. Ver [MISSION_STANDARD.md](MISSION_STANDARD.md), seções 4–5.
- **Ideia aproveitada da Fase 1:** o princípio "verify the world, not the self-report" do `docs/testing.md` do DeepSeek e seus testes por sessão gravada (inspiração para validação futura de ferramentas).
- **Divisão:** o Core define o padrão; Functional e Project Harnesses fornecem os validadores concretos.

## D-014 — Hierarquia de Harnesses
- **Decisão:** Core → Functional Harnesses → Project Harnesses; a Aria consome o Core e pode integrar Functional Harnesses. Cada camada pode endurecer as restrições, nunca afrouxar. Peças da Aria só descem para o Core se passarem nos critérios de D-003 sem depender da infraestrutura da Aria. Ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 9.
- **Justificativa:** separar o que é universal, de domínio, de projeto e de "organismo completo", evitando que o Core cresça para atender só à Aria.

## D-015 — Uso da auditoria DeepSeek
- **Decisão:** o DeepSeek Harness (`deepseek-ai/deepseek-harness`, commit `841f76d`, MIT © 2026 DeepSeek) é fonte de **ideias**. Nenhum código, subsistema ou arquitetura é adotado.
- **Adotado como ideia:** contrato de tool com schema; envelope e códigos de erro fechados; "guards só negam"; aprovação fail-closed; credenciais por referência; "verify the world"; registro de decisões com ciclo de vida (as *Agent Notes* do DeepSeek inspiraram este documento); níveis de sandbox como vocabulário.
- **Evitado:** microkernel de plugins; agent loop e log de sessão como núcleo; compaction e storage próprios; extensões que o modelo cria e carrega em tempo de execução; código de terceiros in-process sem sandbox; acoplamentos de fornecedor (adapters e headers DeepSeek).
- **Licenciamento:** como nada é copiado, não há obrigação de atribuição hoje. Se algum código for reaproveitado no futuro, será preciso registrar a origem, a licença (o MIT do projeto e a licença upstream de cada vendorizado) e preservar os avisos. Atenção: o projeto de referência depende de pelo menos um pacote **proprietário** (`@anthropic-ai/claude-agent-sdk`) e de pacotes Apache-2.0 (que exigem NOTICE).
- **Nota sobre a fonte:** o relatório `phase-1-deepseek-harness-audit.md` não foi versionado e se perdeu na renovação do ambiente (ver D-010). As conclusões usadas aqui estão registradas neste documento.

## D-016 — Idioma
- **Decisão:** documentos em português (pt-BR). Identificadores (IDs, campos de manifesto, códigos de erro, níveis de risco) em inglês.
- **Justificativa:** a equipe trabalha em português. Identificadores em inglês são o padrão dos ecossistemas (JSON Schema, MCP) e facilitam a interoperabilidade.

## D-017 — Estrutura plana
- **Decisão:** os cinco documentos ficam na raiz do repositório. Diretórios (`tools/`, `schemas/`, `missions/`) só serão criados quando houver conteúdo real para eles.
- **Justificativa:** a restrição da Missão 002 ("não criar documentos ou diretórios sem necessidade concreta") e a simplicidade evolutiva.

---

## Questões abertas (exigem decisão humana)

| ID | Questão | Opções | Recomendação |
|---|---|---|---|
| Q-01 | **Como o Core é distribuído** para Harnesses e projetos? | (a) referência por URL/versão; (b) git submodule; (c) cópia versionada dos documentos; (d) pacote | (a) agora; (b) ou (c) quando houver um primeiro Functional Harness |
| Q-02 | **Arquivo de entrada para agentes**: criar um `AGENTS.md` (lido nativamente pelo Codex; referenciável a partir do `CLAUDE.md` do Claude Code) que aponte para os documentos do Core? | (a) criar agora; (b) só no primeiro Project Harness | (a), com conteúdo curto (não foi criado nesta missão por restrição de escopo) |
| Q-03 | **Primeiro Functional Harness**: Engineering ou Research? | — | Engineering (já há missões de engenharia em andamento) |
| Q-04 | **Primeira ferramenta opcional**: alguma se justifica já? | `contract-lint`, `host-probe`, `mission-journal`, nenhuma | Nenhuma até uma missão real demonstrar a lacuna (D-003) |
| Q-05 | **Onde ficam missões e relatórios** nos projetos? | (a) `missions/` no repositório do projeto; (b) issues/Linear/Notion; (c) ambos | (a) para versionamento + link na ferramenta de gestão |
| Q-06 | **Nível de rigor do Mission Standard**: campos obrigatórios estão no tamanho certo? | — | Revisar após 2–3 missões reais |
| Q-07 | **Níveis de risco**: os cinco níveis bastam? Precisamos de um nível para dados pessoais/sensíveis? | — | Avaliar com o primeiro projeto que lide com esses dados |
| Q-08 | **Política de licenças** para ferramentas próprias e dependências (MIT? Apache-2.0? proibir copyleft/proprietário?) | — | Definir antes da primeira ferramenta |
| Q-09 | **Licença do próprio Harness Core** (o repositório não declara licença hoje) | — | Decidir antes de qualquer distribuição externa |
| Q-10 | **Recuperar o relatório da Fase 1** e versioná-lo (ex.: em `docs/research/`)? | sim / não | Sim, se o histórico de pesquisa tiver valor para futuras decisões |
| Q-11 | **Aprovação de mudanças nos padrões**: quem aprova a mudança de status de `Proposta` para `Aceita`? | — | Responsável humano pelo projeto |
