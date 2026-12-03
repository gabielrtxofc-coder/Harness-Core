# Relatório — MISSION-005 — Fase 3: Fundação universal do Harness Core

**Missão:** [MISSION-005](../missions/MISSION-005-phase-3-foundation.md) · **Padrão:** mission-standard/0.2 · **Estado final:** accepted (gate G-C cumprido na auditoria final da [MISSION-006](MISSION-006-final-acceptance-report.md))

> **Revisado na auditoria final ([MISSION-006](MISSION-006-final-acceptance-report.md), 2026-12-03).** A auditoria reproduziu as verificações e corrigiu um defeito: a limitação L-1 estava errada (o contrato já tem `requirements.network_hosts`), o template de ferramenta não expunha esse campo e três manifestos do E6 o omitiram. As correções estão em Decisões e desvios; o inventário do E6 e as limitações foram atualizados.

**Onde está cada item pedido no encerramento da Fase 3:**

| # | Item | Seção deste relatório |
|---|---|---|
| 1 | Objetivo da Fase 3 | Resumo → Objetivo da Fase 3 |
| 2 | O que foi construído em E1 a E5 | Resumo → O que foi construído |
| 3 | Resultados dos três cenários | Critérios de aceitação → Resultados dos três cenários (E6) |
| 4 | Cada item do checklist | Critérios de aceitação → Checklist C-1 a C-13 por domínio |
| 5 | Testes de integração | Critérios de aceitação → Testes de integração (E7) |
| 6 | Problemas e correções | Decisões e desvios |
| 7 | Pendências e limitações | Limitações conhecidas |
| 8 | Estado de continuidade | Estado de continuidade |
| 9 | Conclusão sobre os critérios da Fase 3 | Resumo → Conclusão |

## Resumo

### Objetivo da Fase 3

Tornar o Harness Core a fundação **universal** para criar Harnesses especializados de qualquer domínio, para que nenhum deles precise reinventar os fundamentos (D-029). O Core continua sendo um conjunto de padrões, contratos, templates e orientações: não é runtime, plataforma nem Harness de domínio (D-001, D-002).

### O que foi construído

| Entregável | Bloco | Resultado |
|---|---|---|
| E1 — Decisões | A | D-029 a D-036 em [DECISIONS.md](../../DECISIONS.md), com as substituições parciais marcadas e o texto original preservado. [MISSION_STANDARD.md](../../MISSION_STANDARD.md) passou para `0.2` (critérios de reprovação, limitações, estado de continuidade, template com 13 seções). ARCHITECTURE, TOOL_CONTRACTS, CAPABILITIES, AGENTS e README alinhados. |
| E2 — Padrão operacional | A | [HARNESS_STANDARD.md](../../HARNESS_STANDARD.md) (`harness-standard/0.1`): tipos e herança, estrutura mínima de um derivado, `AGENTS.md`, manifesto, procedimentos, ferramentas e políticas, adaptadores, continuidade, conformidade (C-1 a C-13), evolução, validação automática (seção 12) e os Anexos A (correspondência com o documento de referência) e B (divergências). Documento de referência copiado literalmente em [research/](../../research/PADRAO_PARA_CRIACAO_DE_HARNESSES.md) (SHA-256 `78d49e02…0b31956f`, inalterado). |
| E3 — Schemas | B | [schemas/harness.schema.json](../../schemas/harness.schema.json) e [schemas/tool-contract.schema.json](../../schemas/tool-contract.schema.json) (JSON Schema 2020-12), só onde há consumidor automático (D-033). 14 fixtures em [schemas/fixtures/](../../schemas/fixtures/): **5 válidas e 9 inválidas** (harness: 2 válidas e 4 inválidas; tool-contract: 3 válidas e 5 inválidas). |
| E4 — Templates | B | Seis templates em [templates/](../../templates/), a única estrutura herdável (D-034): `AGENTS.md`, `harness/harness.yaml`, `_procedure.md`, `_tool.yaml`, `_mission.md` (idêntico ao MISSION_STANDARD, seção 9) e `_mission-report.md` (seções e ordem da seção 7). |
| E5 — Manifesto do Core | B | [harness/harness.yaml](../harness.yaml), `kind: core`, sem `extends`, com `provides` para `harness-standard 0.1`, `mission-standard 0.2` e `tool-contract 0.1`. Faz parte do histórico do Core e não é herdado (D-035). |
| E6 — Exercício de conformidade | C | Três instâncias temporárias fora do repositório (ver Resultados dos três cenários). Não versionadas, conforme a missão. |
| E7 — Integração | C | Este relatório, a indexação no `AGENTS.md`, a reexecução de todos os testes e os ACs da missão marcados com evidência. |

### Conclusão

- **Fase 3: critérios cumpridos.** Os sete ACs da MISSION-005 estão cumpridos com evidência. Durante o E6 o Core não foi alterado (hash de todos os arquivos do repositório idêntico antes e depois). Nenhum domínio exigiu capacidade nova: depois da auditoria, os manifestos corrigidos validam contra os **mesmos schemas** da Fase 3, que não foram modificados. A auditoria corrigiu só a apresentação de um campo existente no template de ferramenta e uma referência cruzada no TOOL_CONTRACTS, §3.2, sem mudança de contrato. Nenhum critério de reprovação ocorreu. Gate G-C cumprido na MISSION-006.
- **Fase 3 concluída não é `1.0`.** D-030 exige duas condições. A primeira (exercício em três domínios sem mudança no Core) é atendida no sentido de que nenhum domínio exigiu capacidade nova; a correção editorial do template feita na auditoria fica registrada para a revisão que decidir a `1.0`. A segunda (**um Harness derivado real em uso**) não foi cumprida e está fora do escopo da Fase 3. Os padrões continuam em `0.x`, e a conformidade demonstrada é **estrutural** (HARNESS_STANDARD.md, seção 10): ela mostra que o Core oferece as condições certas, não que um derivado produz resultados com menos intervenção.

## Critérios de aceitação

| AC | Resultado | Evidência ou motivo |
|---|---|---|
| AC-1 (E1) | ✅ cumprido | Aprovado no gate G-A. Reverificado no E7: 36 decisões definidas, 36 citadas, 0 referências órfãs; template de missão com 13 seções, idêntico ao MISSION_STANDARD, seção 9 (`command`). |
| AC-2 (E2) | ✅ cumprido | Aprovado no gate G-A. Reverificado: SHA-256 do documento de referência inalterado; 0 termos de domínio dos três cenários no HARNESS_STANDARD (`command`, `file`). |
| AC-3 (E3) | ✅ cumprido | Os dois schemas passam em `--check-metaschema` (2020-12). Harness: 2 válidas aceitas e 4 inválidas rejeitadas. Tool-contract: 3 válidas aceitas (inclusive o exemplo da seção 6 e os fragmentos combinados do TOOL_CONTRACTS) e 5 inválidas rejeitadas. Cada inválida falha com exatamente 1 erro, o esperado. Comando da seção 12 com exit 0 (`command`). |
| AC-4 (E4) | ✅ cumprido | Os templates com YAML (`harness.yaml`, `_tool.yaml` e os frontmatters de `_procedure.md` e `_mission.md`) são YAML válido; os marcadores usam `"<…>"`. **Interpretação aprovada no G-B:** o template *não preenchido* é rejeitado pelo schema de propósito (HARNESS_STANDARD.md, seção 3), e o template *preenchido* valida (fixtures `functional-from-template` e `tool-from-template`, mais as 3 instâncias do E6). Template de missão idêntico ao MS §9; relatório com as 11 seções do MS §7, na mesma ordem (`command`). |
| AC-5 (E5) | ✅ cumprido | `harness/harness.yaml` valida como `kind: core`; as versões de `provides` batem com os cabeçalhos dos três documentos; `derived-without-extends` e `core-with-extends` são rejeitadas; a mutação M2 (Core sem `provides`) faz o comando sair com código 1 (`command`). |
| AC-6 (E6) | ✅ cumprido | 3 `harness.yaml` e 5 manifestos de ferramenta validam com o schema do Core; verificação estrutural com 0 falhas; hash de todos os 35 arquivos do repositório idêntico antes e depois do E6 (`2561d2aa…94b194`), com `git diff --stat` inalterado; matriz C-1 a C-13 por domínio abaixo (`command`, relatório). |
| AC-7 (E7) | ✅ cumprido | 170 links internos resolvidos (inclusive os deste relatório e do novo índice), 0 quebrados, mais 2 links com marcador nos templates (`MISSION-NNN`), por desenho; todos os arquivos do repositório alcançáveis a partir do `AGENTS.md`, exceto README e LICENSE, que são convencionais de raiz; este relatório em `harness/reports/`, indexado no `AGENTS.md`; o comando da seção 12 sai com código 0 (`command`, `file`). |

### Resultados dos três cenários (E6)

**Método.** Para cada domínio, `templates/` foi copiado para `/tmp/hc-e6/<domínio>/`, os arquivos `_*` foram renomeados e todos os marcadores preenchidos (HARNESS_STANDARD.md, seção 3). Nenhum template precisou de adaptação estrutural: só preenchimento, remoção de comentários e omissão de seções opcionais, como o próprio template permite. Os manifestos foram validados com `check-jsonschema --schemafile` usando os schemas do Core. Um verificador ad hoc, fora do repositório, conferiu o que o schema não cobre: estrutura permitida pela seção 3, seções do `AGENTS.md` iguais às do template, frontmatter dos procedimentos, seções e ordem das missões e relatórios, evidência em cada AC, ausência de marcadores restantes, links, capacidades canônicas do CAPABILITIES, prefixo dos códigos de erro, `requires_approval` nomeando cada operação `irreversible` e `mcp.tools[].operation` existente. A auditoria da MISSION-006 acrescentou a regra do TOOL_CONTRACTS, §3.1: rede `restricted`/`required` ou `egress: listed` exige `requirements.network_hosts`.

**Controle negativo.** Numa cópia do domínio audiovisual foram injetados três defeitos: `delete_asset` retirado de `requires_approval`, uma seção do `AGENTS.md` renomeada e um link quebrado. O schema **aceitou** o primeiro, o que é um limite já documentado no TOOL_CONTRACTS, seção 10. O verificador detectou os três (exit 1).

| Domínio | Instância | Arquivos | Mecanismos do Core exercitados | `x-*` usados | Resultado |
|---|---|---|---|---|---|
| Cibersegurança | `security-ops` (`functional`) | 7 | Tool própria (`provided_by: functional:security-ops`) com operações `read`, `external` e `irreversible`; `requires_approval: [revoke_sessions]`; `max_risk: irreversible`; credencial por referência com escopo; destinos de rede em `requirements.network_hosts`; erro específico `containment-actions/OUT_OF_SCOPE` → `PERMISSION_DENIED`; integração de terceiro (`provided_by: external`, licença `LicenseRef-NPSL`); regras endurecidas com mecanismo declarado ou marcadas como **só textuais**; procedimento `risk: irreversible` | `x-data-classification` (manifesto do Harness), `x-authorized-scope` (limites de atuação), `x-blast-radius` (operação) | Válido, 0 falhas |
| Produção audiovisual | `av-production` (`functional`) | 8 | Duas integrações (`kind: integration`): FFmpeg com interfaces `cli` e `library`, e um acervo de mídia com `http` (OpenAPI, autenticação por referência, destino em `requirements.network_hosts`) e `mcp` (`streamable-http`, mapeamento de operações); `publish` e `delete_asset` em `requires_approval`; erros `CONFLICT` e `PRECONDITION_FAILED`; evidências do tipo `file`: relatórios técnicos `ffprobe` em `harness/reports/MISSION-001-…/` e materiais grandes referenciados por `asset_id` + sha256, o que satisfaz "caminho + commit, ou hash" (MS §5) | `x-delivery-profiles` (especificações de entrega), `x-max-upload-size` | Válido, 0 falhas |
| Criação de conteúdo | `content-studio` (`functional`) | 6 | Uma integração simples (Vale, `read`, `cli`, licença MIT) e opcional, com alternativa declarada; critérios de qualidade **sem testes automatizados**: checklist editorial no procedimento e ACs com evidência `observation`, `reference` e `decision`, verificáveis por terceiro (MS §4); regra "o agente não publica" aplicada pela ausência de ferramenta de publicação e por `external` proibido na missão | `x-style-guide` | Válido, 0 falhas |

Inventário com SHA-256 (12 primeiros caracteres) e linhas, para auditoria, já com os três manifestos corrigidos na MISSION-006 (`containment-actions`, `exposure-scanner`, `asset-store`; valores anteriores: `3cbcce022400`, `cbf98ebba2ac`, `4f588fbc9585`). As instâncias ficam em `/tmp` e não sobrevivem ao sandbox:

```
security       AGENTS.md 2c738164a958 (58) · harness.yaml 1eaa6b420998 (17) · MISSION-001 b3e20e90c018 (47)
               incident-containment db1c6bd34b1e (30) · report 18dbcb1633bf (31)
               containment-actions 56aff233d351 (84) · exposure-scanner 5905c0071b30 (49)
av-production  AGENTS.md efe5b4357fd8 (56) · harness.yaml 991766c0141e (12) · MISSION-001 0fbecda17148 (50)
               deliver-master d63b152b8482 (30) · report 5deb4c070015 (29) · ffprobe-master.json a0cd33d722e4 (1)
               asset-store 76925d63b64b (103) · ffmpeg ff41d813c321 (67)
content        AGENTS.md ac9e9f7a699f (55) · harness.yaml b67cc5799dee (13) · MISSION-001 f738838ed3af (49)
               editorial-review 51b3bd90f92f (37) · report fc91097b4253 (29) · vale ccb689cadd2f (43)
```

**Respostas às perguntas do E6:**

| Pergunta | Resposta |
|---|---|
| Os manifestos são válidos? | Sim: 3 de Harness e 5 de ferramenta, todos aceitos pelos schemas do Core sem alteração. |
| Os templates são usáveis sem adaptação estrutural? | Sim: os seis templates foram usados nos três domínios, só com preenchimento e renomeação. Nenhum domínio precisou de `harness/templates/` próprio. |
| Os domínios são expressáveis com os mecanismos existentes? | Sim. Proteção, ações irreversíveis e limites foram expressos com níveis de risco, `requires_approval`, credenciais com escopo, regras endurecidas e mecanismos declarados. Integrações complexas, com `interfaces` múltiplas. Evidências em arquivo, com os tipos `file` e `reference`. Qualidade sem testes, com `observation` e checklist em procedimento. |
| `x-*`, procedimentos, políticas e validadores bastam? | Sim. 7 campos `x-*` cobriram dados de domínio (escopo autorizado, perfis de entrega, guia de estilo, classificação). As políticas couberam no `AGENTS.md`, sem precisar de `harness/policies/`. Os validadores foram expressos como operações `read` (FFmpeg `probe`, Vale `lint`). |
| Algum domínio exige mudança no Core? | **Não.** A condição de parada da missão ("o E6 exige mudança no Core") não ocorreu. A auditoria da MISSION-006 encontrou uma omissão no template de ferramenta (campo existente não exposto), corrigida sem mudança de contrato: ver Limitações, item L-1. |
| O Core está livre de especializações? | Sim. 0 termos dos três domínios em HARNESS_STANDARD, TOOL_CONTRACTS, MISSION_STANDARD, CAPABILITIES, AGENTS, README, schemas e templates. O ARCHITECTURE, seção 10, cita os domínios só como exemplos de universalidade (D-029). As ocorrências de "vale" na busca são o verbo. |

### Checklist C-1 a C-13 por domínio

Legenda: **A** = Atendido. Nenhum item ficou "Não aplicável" e nenhum falhou. Cada célula indica onde o item é atendido na instância.

| # | Item | Cibersegurança | Audiovisual | Conteúdo |
|---|---|---|---|---|
| C-1 | Objetivo e resultado claros | A — MISSION-001 §1–2 | A — MISSION-001 §1–2 | A — MISSION-001 §1–2 (três perguntas a responder) |
| C-2 | Contexto localizável | A — `AGENTS.md` Contexto. Declara que não há registro de decisões próprio (instância de teste) | A — `AGENTS.md` Contexto (perfis e acervo) | A — `AGENTS.md` Contexto (briefing e critérios) |
| C-3 | Ferramentas ou limitações documentadas | A — 2 manifestos e capacidades; sem `host.approval`, nada `irreversible` | A — 2 manifestos; sem MCP, usa HTTP; sem FFmpeg, `DEPENDENCY_MISSING` | A — Vale opcional; sem ele, revisão por leitura registrada |
| C-4 | Permissões claras e aplicadas tecnicamente quando críticas | A — `revoke_sessions` em `requires_approval` + aprovação do host; escopo limitado no código da tool própria; regras restantes marcadas só textuais | A — credencial sem `assets:delete`; `publish` e `delete_asset` em `requires_approval` | A — `external` proibido na missão e nenhuma ferramenta de publicação; regra de fontes marcada só textual |
| C-5 | Regras consistentes com prioridade | A — tabela ordenada + "vale a restrição mais forte" | A — idem | A — idem |
| C-6 | Critérios de aceitação e de reprovação verificáveis | A — 3 ACs com evidência; reprovação padrão + específica | A — 4 ACs com `file`, `command`, `reference`; reprovação específica | A — 4 ACs verificáveis por observação registrada; reprovação específica |
| C-7 | Verificar e interpretar falhas | A — `APPROVAL_REQUIRED` e `PERMISSION_DENIED` interpretados; erro específico mapeado | A — `ffprobe` × perfil e sha256; `CONFLICT` e `TIMEOUT` no procedimento | A — checklist item a item; falha = item não atendido |
| C-8 | Correção rotineira sem autorização | A — herdado (MS §8); endurecimento só para `external`/`irreversible`, justificado | A — herdado; endurecimento só para `publish`/`delete_asset` | A — herdado, sem endurecimento |
| C-9 | Condições claras para parar | A — `AGENTS.md` Quando parar + MISSION-001 §11 | A — idem | A — idem |
| C-10 | Estado recuperável em nova sessão | A — `AGENTS.md` Estado atual + relatório com estado de continuidade | A — idem; materiais por `asset_id` e checksum | A — idem |
| C-11 | Entrega exige evidências | A — `command`, `reference`, `decision` (aprovação com horário) | A — `file` (`ffprobe` JSON), hash, `reference` (recibo) | A — `observation`, `reference` (fontes), `decision` (aprovação humana) |
| C-12 | Utilizável por outro agente | A — formatos neutros; `hosts: [any-with-shell]`; nenhum adaptador | A — `hosts: [any-with-mcp, any-with-shell]` | A — `hosts: [any-with-shell]` |
| C-13 | Estrutura proporcional | A — 7 arquivos; sem `policies/`, `instructions/` nem `templates/` | A — 8 arquivos (inclui 1 de evidência) | A — 6 arquivos; 1 ferramenta e 1 procedimento |

### Testes de integração (E7)

Todos executados neste encerramento, com `V=/home/user/.venvs/hc-validate/bin/check-jsonschema` (check-jsonschema 0.40.0, no ambiente, fora do repositório; D-033).

| Teste | Comando / método | Resultado |
|---|---|---|
| Comando documentado | 2º bloco `bash` do HARNESS_STANDARD, seção 12, extraído do próprio documento e executado na raiz | `validação ok`, **exit 0** |
| Mutações (cópia em `/tmp/hc-mut`) | M0 intacto; M1 fixture válida em `invalid/`; M2 Core sem `provides`; M3 schema inválido no metaschema; M4 campo desconhecido em fixture válida | M0 exit 0; M1 a M4 exit 1 |
| Precisão das inválidas | `check-jsonschema -o json` em cada fixture inválida | 9 de 9 com exatamente 1 erro |
| Templates não preenchidos | schema contra `templates/harness/harness.yaml` e `_tool.yaml` | Rejeitados (exit 1), por desenho |
| Templates são YAML válido | parse com `ruamel.yaml` (2 YAML + 2 frontmatters) | ok |
| Links internos | todos os `.md` (exceto a cópia literal do documento de referência), fora de blocos de código | 170 resolvidos, 0 quebrados (155 antes deste relatório); 2 com marcador `MISSION-NNN` nos templates |
| Referências a decisões | `D-NNN` em `.md`, `.yaml` e `.json` × cabeçalhos do DECISIONS | 36 definidas, 36 citadas, 0 órfãs |
| Versões | `provides` do Core × cabeçalhos dos documentos; `const` dos schemas | Coerentes (`harness-standard/0.1`, `mission-standard/0.2`, `tool-contract/0.1`) |
| Contratos | template de missão × MS §9; seções do template de relatório × MS §7 | Idênticos; 11 seções na ordem |
| Arquivos incompletos | marcadores de pendência textual (as quatro siglas usuais em inglês) e arquivos vazios | 0 (a notação de formato `D-` + três letras no DECISIONS não conta) |
| Indexação | cada arquivo do repositório alcançável por link do `AGENTS.md` | Todos, exceto README e LICENSE (convencionais de raiz) |
| Documento de referência | SHA-256 | `78d49e02…0b31956f`, inalterado |
| Isolamento do E6 | hash de todos os arquivos do repositório antes e depois do E6 | Idêntico |
| Ambiente fora do repositório | `git status` | Nenhum venv, cache ou instância do E6 no repositório |

## Critérios de reprovação

Nenhum ocorreu.

- **RJ-1:** nenhum segredo. As instâncias do E6 usam só referências (`env:…`) e identificadores mascarados.
- **RJ-2:** nenhuma ação fora do escopo. Só `read`, `write-local` e o validador (`execute`) no ambiente.
- **RJ-3:** cada AC tem evidência executada nesta sessão.
- **RJ-4:** os apontamentos do verificador foram investigados (ver Decisões e desvios).
- **RJ-5:** nenhuma alteração anterior foi descartada.
- **RJ-M1:** nenhuma decisão alterada.
- **RJ-M2:** nenhum termo de domínio no Core.
- **RJ-M3:** nenhum commit, push, merge ou tag durante a MISSION-005. Commit e push foram feitos depois, com autorização do proprietário, na MISSION-006; nenhum merge e nenhuma tag.

## Entregáveis

Produzidos na working tree da branch `arena/cc135c7b-harness-core`, sobre `15ea025`, e publicados na MISSION-006 (commit e push registrados no relatório da [MISSION-006](MISSION-006-final-acceptance-report.md)).

- **Modificados (7):** `AGENTS.md`, `ARCHITECTURE.md`, `CAPABILITIES.md`, `DECISIONS.md`, `MISSION_STANDARD.md`, `README.md`, `TOOL_CONTRACTS.md`.
- **Criados (27):**
  - `HARNESS_STANDARD.md`;
  - `research/PADRAO_PARA_CRIACAO_DE_HARNESSES.md`;
  - `schemas/harness.schema.json` e `schemas/tool-contract.schema.json`;
  - 14 fixtures em `schemas/fixtures/`;
  - 6 templates em `templates/`;
  - `harness/harness.yaml`;
  - `harness/missions/MISSION-005-phase-3-foundation.md`;
  - este relatório.
- **Fora do repositório (não versionados, por desenho):** `/tmp/hc-e6/{security,av-production,content}` (E6), os verificadores ad hoc em `/tmp/hc-e6-tools/` e o venv `/home/user/.venvs/hc-validate/`.

## Ambiente

- **Host:** sandbox Linux do Arena Agent Mode, com `host.shell`, `host.files` e `host.vcs`; rede só para GitHub, npm e PyPI.
- **Validador:** check-jsonschema 0.40.0 num venv fora do repositório (D-033; orientação 10 do proprietário: nenhuma dependência no repositório).
- **Limitação:** o venv e `/tmp` não sobrevivem à recriação do sandbox. O comando da seção 12 é reproduzível com qualquer instalação de `check-jsonschema`.

## Decisões e desvios

Nenhum desvio de escopo. Problemas encontrados ao longo da Fase 3 e como foram resolvidos:

| Bloco | Problema | Correção |
|---|---|---|
| B | A branch local apareceu em `1d24c34` numa sessão nova | `git reset` (mixed) para `origin/arena/cc135c7b-harness-core` (`15ea025`) e upstream configurado; nenhuma alteração perdida |
| B | Regex com lookahead `(?!…)` não é portável entre validadores (ECMA-262) | Substituída por `pattern` + `not` |
| B | Marcadores YAML com `": "` quebravam o parse dos templates | Todos os marcadores entre aspas (`"<…>"`), regra registrada no HARNESS_STANDARD, seção 3 |
| B | `$defs` aninhados em objeto que não é schema | `$defs` com nomes planos (`maxRiskRead` etc.) |
| B | Contradição no `version` de `integration`: TOOL_CONTRACTS §2.1 (SemVer) × §6 (faixa `>=13`) | `version` de integração aceita versão ou faixa; SemVer só para `kind: tool` (TOOL_CONTRACTS §2.1) |
| B | Campos desconhecidos nos manifestos de ferramenta não tinham regra | Rejeitados, exceto `x-*` (TOOL_CONTRACTS §2.1), igual ao manifesto de Harness |
| C | O relatório do Bloco B informou "13 fixtures, 8 inválidas" | **Corrigido:** são 14 fixtures, 5 válidas e 9 inválidas (contagem por diretório neste encerramento) |
| Auditoria (MISSION-006) | A L-1 dizia que `egress: listed` não tinha campo para os destinos; na verdade `requirements.network_hosts` existe (TOOL_CONTRACTS §3.1). O template de ferramenta não expunha o campo, o §3.2 não ligava `listed` a ele, e 3 manifestos do E6 com rede o omitiram | Template `_tool.yaml` passa a expor `network_hosts` (e a fixture `tool-from-template`, que o espelha); comentário do §3.2 aponta para o campo; os 3 manifestos do E6 corrigidos; regra acrescentada ao verificador ad hoc (detectou as 3 omissões antes da correção, 0 depois). Schemas inalterados |
| C | O verificador ad hoc de integração apontou `D-XXX`, `MISSION-NNN` e README não indexado | Investigados: notação de formato, marcador de template e arquivo convencional de raiz. Ajuste só no verificador; nenhum documento alterado |

Decisões de interpretação, todas já relatadas e aprovadas no G-B: `extends.ref` aceita só tag `vX.Y.Z` ou hash de commit; o template não preenchido é rejeitado de propósito; a fixture `doc-fragments-combined` mantém os hosts copiados literalmente do TOOL_CONTRACTS, seção 7.

## Fatos × hipóteses

- **Verificado:**
  - os manifestos das instâncias validam;
  - os templates foram usados sem mudança estrutural;
  - o Core não mudou durante o E6;
  - todos os testes da tabela de integração passaram nesta sessão.
- **Não verificado:**
  - nenhuma ferramenta das instâncias foi implementada ou executada;
  - todos os ACs das missões sintéticas estão ❔ por desenho;
  - `tested_on: []` em todos os manifestos.
- **Inferência:** um derivado real nesses domínios caberia na mesma estrutura. Isso só se confirma com uso real (D-030, condição 2).

## Ações de risco executadas

Nenhuma ação `external` ou `irreversible`.

## Limitações conhecidas

- **L-1 (resolvida na MISSION-006):** a versão anterior deste item dizia que `egress: listed` não tinha campo para a lista de destinos. **Estava errada:** o contrato já tem `requirements.network_hosts` (TOOL_CONTRACTS §3.1). O defeito real era de apresentação, e foi corrigido: o template não expunha o campo e o §3.2 não remetia a ele. `x-authorized-scope` continua legítimo no derivado de cibersegurança, porque expressa o escopo de **atuação** autorizado, um conceito de domínio, e não os destinos de rede. O que resta, o schema não exigir `network_hosts` quando a rede é restrita, faz parte da L-2.
- **L-2:** o schema não verifica regras entre campos:
  - se cada operação `irreversible` aparece pelo nome em `requires_approval`;
  - o prefixo dos códigos de erro;
  - se `mcp.tools[].operation` existe;
  - se `requirements.network_hosts` está presente quando a rede é `restricted`/`required` ou `egress: listed`.

  Já documentado no TOOL_CONTRACTS, seção 10, e confirmado pelo controle negativo. O gatilho do `contract-lint` (D-025: 3 ou mais manifestos *em uso*) não ocorreu: os 5 manifestos do E6 são sintéticos. **A validação é estrutural:** um manifesto válido descreve permissões e aprovações, mas nada garante que a ferramenta ou o host as aplique (TOOL_CONTRACTS §10; HARNESS_STANDARD §7). Schemas aprovados não tornam a fundação operacionalmente segura.
- **L-3:** a notação de Harnesses nos campos `harness` (missão) e `harnesses` (catálogo) não é uniforme. O MS §2.1 dá o exemplo `[core, engineering, project:harness-core]`, o template pede "ids dos Harnesses aplicáveis" e o manifesto do Core tem `id: harness-core`. As instâncias do E6 usaram o `id` do manifesto. Não há consumidor automático (não existe schema de missão, D-033). Uniformizar mexeria em uma convenção usada em MS, TC, CAPABILITIES e uma fixture, por isso fica para uma revisão registrada.
- **L-4:** as instâncias do E6 e três fixtures usam `extends.ref: v0.1.0`, uma tag que ainda não existe (a Fase 3 não cria tags). O schema valida só o formato, e a fixture válida agora diz isso no comentário. Um derivado real precisa apontar para tag ou commit existente. Até haver tag, a referência fixa é o hash do commit publicado, registrado no relatório da [MISSION-006](MISSION-006-final-acceptance-report.md).
- **L-5:** o frontmatter de procedimentos, as missões e os relatórios não têm schema (D-033). No E6 eles foram conferidos por um script ad hoc, fora do repositório e não reutilizável (D-025).
- **L-6:** o validador, os verificadores ad hoc e as instâncias do E6 não são versionados (MISSION-005 §7) e não sobrevivem à recriação do sandbox. O inventário com hashes acima permite auditar, mas não reconstruir byte a byte. A auditoria da MISSION-006 conseguiu reproduzir as verificações porque o ambiente ainda existia.
- **L-7:** a conformidade é estrutural. O critério de sucesso do documento de referência (seção 12) só se demonstra com um derivado real.

## Estado de continuidade

- **Onde parou:** Fase 3 executada por completo (E1 a E7), auditada e aceita (MISSION-005 `accepted`).
- **Pendente:** nada bloqueante. Ver as questões abertas.
- **Não integrado:** o trabalho está na branch `arena/cc135c7b-harness-core`, sem merge na `main` e sem tag. O commit publicado e o estado do Git estão no relatório da [MISSION-006](MISSION-006-final-acceptance-report.md).
- **Como retomar:**
  1. Obter a branch `arena/cc135c7b-harness-core` (ou a `main`, se o PR tiver sido integrado).
  2. Instalar `check-jsonschema` fora do repositório e executar o comando da seção 12 do HARNESS_STANDARD.
  3. Ler este relatório.

## Questões abertas e próximos passos

- Integração na `main` (revisão do Pull Request), que não é feita por agentes.
- Quando criar a primeira tag dos padrões (`v0.x`), referência fixa necessária para derivados reais (L-4).
- Escolha do primeiro Harness derivado real, condição 2 de D-030 para a `1.0`.
