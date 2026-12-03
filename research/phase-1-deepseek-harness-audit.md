# Fase 1 — Auditoria do DeepSeek Harness (relatório reconstruído)

> **Aviso de procedência.** Este documento **não é o relatório original**. O original (`phase-1-deepseek-harness-audit.md`, produzido na Missão 001) foi salvo fora do repositório e se perdeu quando o ambiente Arena foi renovado (ver [DECISIONS.md](../DECISIONS.md), D-010 e D-015).
> Esta versão foi **reconstruída na Missão 003** a partir de três fontes: (1) as conclusões preservadas no `DECISIONS.md`; (2) o conteúdo da auditoria original disponível no histórico da sessão; (3) uma **revalidação seletiva** no repositório de referência, no mesmo commit da auditoria original.
>
> **Status:** documento de pesquisa, de valor histórico e de referência. **Não é especificação.** As recomendações de arquitetura do relatório original foram **substituídas** pelas decisões das Missões 002 e 003 (seção 9).

| Item | Valor |
|---|---|
| Repositório analisado | `https://github.com/deepseek-ai/deepseek-harness`, branch `master` |
| Commit analisado (original e revalidação) | `841f76d3c51966375ebed9b25512ebce4ac02079`, "Merge pull request #9462 … release-dsh-0.2.3-alpha.3", 2026-11-28 |
| Data da revalidação | 2026-12-03 (Missão 003) |
| Método | Clone parcial isolado (`--filter=blob:none --no-checkout --depth 1`) e leitura de arquivos por `git show`/`git grep`. Análise **apenas estática** |
| O que **não** foi feito | Nenhuma instalação, build, execução de testes ou scripts do projeto de referência, nem na auditoria original nem na revalidação. Nenhum código foi copiado para o Harness Core |

---

## 0. Legenda de evidências

| Marca | Significado |
|---|---|
| **[C]** | **Confirmado no código** em `841f76d` durante a revalidação da Missão 003 (arquivo e linha indicados) |
| **[D]** | Da **documentação** do repositório (`docs/`, READMEs, manifestos). Revalidado quando indicado |
| **[P]** | **Conclusão preservada** da auditoria original, não revalidada nesta reconstrução |
| **[H]** | **Hipótese** ou interpretação |

---

## 1. Resumo executivo

O DeepSeek Harness (`dsh`) é um *agent harness* de propósito geral: um monorepo TypeScript ESM (pnpm) com dezenas de grupos de pacotes, apps (CLI, web, desktop), SDK Python, backends nativos de sandbox e um framework de plugins vendorizado (**Cordis**). Ele se declara software experimental, sem auditoria de segurança.

**Como funciona:** um microkernel (Cordis) guarda serviços nomeados em um contexto (`ctx.tools`, `ctx.llm`, `ctx.sessions`…). Os plugins declaram dependências (`inject`) e se comunicam por eventos tipados. O agente roda um loop ReAct (*turn → steps → requisição + tool calls*) cujo estado autoritativo é um **log de sessão append-only**. As mensagens enviadas ao modelo são derivadas desse log.

**Conclusões que seguem válidas para o Harness Core:**
1. O valor reaproveitável está em **contratos e invariantes**, não no código. Os principais são:
   - contrato de tool com schema;
   - erro normalizado com código;
   - hooks de segurança que só podem negar;
   - aprovação *fail-closed*;
   - credenciais por referência, resolvidas a cada operação;
   - "verify the world, not the self-report";
   - registro de decisões com ciclo de vida.
2. A implementação **não é reutilizável como está**. O projeto é alpha, tem centenas de manifestos de pacote, depende de um framework vendorizado em versão RC com modificações locais e tem forte acoplamento interno.
3. O acoplamento com a DeepSeek está **isolado** em pacotes próprios. O núcleo é neutro em relação ao fornecedor de modelo.
4. Há **segurança aplicada real** (sandbox de SO, aprovação), mas também lacunas: o plan mode é só orientação textual, e o bridge experimental de mods roda sem sandbox.
5. Licenças: a base é MIT. Há dependências Apache-2.0 e pelo menos uma com licença **não permissiva** ("SEE LICENSE IN README.md").

---

## 2. Visão arquitetural

### 2.1 Identidade e stack
- Versão `0.2.3-alpha.3`, `packageManager: pnpm@11.28.5`, `engines.node: ^24.22.3 || >=26.13.1` **[C]** `package.json` L3, L7, L9.
- Licença: "MIT License / Copyright (c) 2026 DeepSeek" **[C]** `LICENSE` L1–3.
- "It has not undergone a security audit and must not be treated as secure or production-ready" **[C]** `SAFETY.md` L7. Sandbox e aprovação "do not guarantee isolation" **[C]** `SAFETY.md` L13.
- Escala: 482 arquivos `package.json` no repositório (todos os workspaces) e 56 diretórios em `packages/` **[C]** (contagem por `git ls-tree`). *Correção:* o relatório original falava em ~419 manifestos e ~57 grupos.
- SDK Python: `python/sdk` e `python/sdk-runtime` controlam o binário `dsh` por JSON-RPC NDJSON sobre stdio **[D]** `python/README.md`.

### 2.2 Kernel de composição: Cordis (vendorizado)
- Origem: `cordis` 4.0.0-rc.12, upstream `cordiverse/cordis`, SHA `01b39624…`, publicado como `@deepseek-ai/cordis` **[C]** `vendor/README.md` L15. Modificações locais documentadas com IDs estáveis (ex.: U1, U2, que são backports de PRs upstream) **[C]** `vendor/README.md` L53–54.
- `Context` é um `Proxy` **[C]** `vendor/cordis/src/context.ts` L76. O contexto raiz instala `events`, `logger`, `reflect` e `registry`, e os contextos filhos são criados por `extend()`/`isolate()`/`intercept()` **[P]**.
- `Service` se auto-registra: `self.ctx.reflect.provide(name, self, this[symbols.check])` **[C]** `vendor/cordis/src/service.ts` L60. Ele é removido com o *fiber* dono **[D]** (docstring do mesmo arquivo).
- Dependências declaradas por `inject` (decorador/mapa estático) **[C]** `vendor/cordis/src/registry.ts` L44.
- Eventos: `type DispatchMode = 'emit' | 'parallel' | 'serial' | 'bail' | 'waterfall'` **[C]** `vendor/cordis/src/events.ts` L31. O `waterfall` funciona como middleware *around* com `next()` **[D]** `docs/cordis-primer.md`.
- Todo registro devolve um *disposer* (efeito reversível) **[C]** (exemplo: `register(tool): () => void`, seção 2.4).

### 2.3 Loop do agente
- `export class ReactLoopAgent implements Agent` **[C]** `packages/core/agent-loop/src/agent.ts` L110. Fases `idle | maintenance | running` **[C]** L54, L204.
- `preStep()` monta o prompt via `this.loopCtx.systemPrompt.assemble(...)` **[C]** L285, L295.
- Reconciliação de tool calls interrompidas: `new ToolCallRecovery()` **[C]** L349.
- Erro do LLM: o loop despacha o waterfall `'agent/request-error'` e só tenta de novo se a ação devolvida for `retry` (`if (action?.kind !== 'retry')` → lança a falha) **[C]** L530, L541.
- Mensagens derivadas do log: `session.deriveMessages()` **[C]** L709. O princípio "model-visible ⟺ logged" vem de **[D]** `docs/agent-lifecycle.md`.
- Vocabulário: um *turn* tem 0 ou mais *steps*; um *step* é uma requisição ao modelo mais suas tool calls; `max-tokens` é "pegajoso" na rodada **[P]**.

### 2.4 Tools
- `export class ToolsService extends Service implements ToolRegistry` **[C]** `packages/core/tools/src/index.ts` L113. `register(tool: ToolDefinition): () => void` **[C]** L166. `class GuardLayer` **[C]** L101.
- `restrict(filter)` (L271) recusa restrição em contexto global **[C]** L274 e recusa o nome reservado `run_code` (PTC) **[C]** L286.
- Pipeline em ordem fixa **[D]** `docs/tool-execution-pipeline.md`, `docs/subsystems/tools.md`:
  `tools/pre-execute` (allow/deny/cancel/ask) → guards monotônicos (só negam) → aprovação → waterfall `tools/execute` com timeout → corpo → `tools/post-execute` (accept/block/replace) → normalização (falha vira `isError`) → `finalizeContent` (roda uma vez, inclusive em falha) → `tools/result` → evento `tool/result`.
- `ToolDefinition`: schema de saída, `execute(args, ctx)`, `timeoutMs`, `isConcurrencySafe` e intenções de apresentação. O resultado é `Success{value}` (o *value* é local e não durável) ou `Failure{error{message, info{code}}}`. A separação entre *content* (o que o modelo vê) e *value* vem daí **[D]**.
- Guards existentes: `packages/guard/{repeat-tool-reminder,timeout-policy}` **[C]** (árvore).

### 2.5 Modelos e providers
- `export interface LlmFailure` com `message`, `code`, `status?`, `providerRetryAfterMs?`, `requestId?` **[C]** `packages/llm/llm/src/types.ts` L48–56. `export type StreamChunk =` é uma união fechada **[C]** L496.
- `export abstract class LlmAdapter` **[C]** `packages/llm/llm/src/index.ts` L190. Contrato: toda requisição HTTP inclui `attributionHeaders()` **[C]** L187.
- "Uma chamada = uma tentativa": os retries de biblioteca ficam desligados e a recuperação acontece por política (`llm-retry`) via `agent/request-error` **[D]** `docs/subsystems/llm-streaming.md`. Isso é coerente com **[C]** agent.ts L530–541.
- Providers: `llm-deepseek*` e `deepseek-llm-api-extensions` (headers `x-dsh-harness-*`, campos `dsh_session_log`) são específicos da DeepSeek. `llm-pi-ai` (biblioteca `@earendil-works/pi-ai`, MIT **[C]** `THIRD_PARTY_NOTICES.md` L49) serve como caminho multi-provider **[D]/[P]**.

### 2.6 Sessão e persistência
- `export class Session` com `append(...)` tipado **[C]** `packages/core/session/src/index.ts` L304. Evento `session/end-seed` **[C]** L428–430. `class SessionStore extends Service` **[C]** L822.
- O log é append-only, lossless e tem `seq` contígua, com cerca de 13 eventos core (turn/step/mensagens/tool call/result/request…) **[P]**. Storage hub com backends json/sqlite e `DomainSpec` **[D]** `docs/subsystems/storage.md`.

### 2.7 Execução, sandbox e permissões
- Modos de sandbox `read-only` → `workspace-write` → `danger-full-access` (escalonamento) **[C]** `packages/sandbox/sandbox/src/escalation.ts` L65–66. Backends bwrap/Landlock, Seatbelt, Windows ACL e SSH **[D]** `docs/subsystems/sandbox.md`.
- Aprovação: `ApprovalDecision = 'allowed-once' | 'rejected'` no contrato de UI **[C]** `packages/client/ui-approval/src/client/contract/slots.ts` L76. O resultado completo `allowed-once | rejected | cancelled | unavailable`, com *fail-closed* quando não há quem responda, vem de **[D]** `docs/subsystems/approval.md`.
- Credenciais: a configuração guarda *referências* (nomes de variáveis de ambiente), e os consumidores "re-resolve at each operation and never cache across operations" **[D, revalidado]** `docs/subsystems/credentials.md` L5, L23.
- Plan mode é "**soft guidance**"; sandbox e aprovação "enforce restrictions independently" **[D, revalidado]** `docs/subsystems/plan.md` L5.

### 2.8 Capacidades de domínio e extensões **[D]/[P]**
Compaction (resumo com lock-bracket, pruner, image offload); skills (`SKILL.md`, registro por rank); MCP (um plugin por servidor, tools prefixadas); subagent (`depthLimit`, `outputSchema`; adapters ACP/Claude Code/Codex); workflow (script JS, `stopReason` fechado); jobs; goal (CAS de revisão, *Ralph loop*); schedule; todo (snapshot de lista inteira); OTel; token meter; extensions (o modelo define plugins em tempo de execução).

### 2.9 Diagrama

```mermaid
flowchart TB
    subgraph Hosts["Clientes"]
        CLI["CLI / Web / Desktop"]
        SDK["SDK TS / Python (JSON-RPC stdio)"]
    end
    subgraph Kernel["Cordis (vendorizado)"]
        CTX["Context (Proxy)"]
        REG["Registry: plugin / inject / disposers"]
        EVT["Events: emit | parallel | serial | bail | waterfall"]
    end
    subgraph Core["Core do agente"]
        LOOP["ReactLoopAgent"]
        SP["SystemPrompt.assemble"]
        SESS["Session (log append-only)"]
        TOOLS["ToolsService + pipeline"]
    end
    subgraph Caps["Capacidades (plugins)"]
        LLM["LLM + LlmAdapter"]
        APPR["Approval"]
        GUARD["Guards"]
        SBX["Sandbox"]
        EXEC["FS / Shell / Subprocess"]
        MORE["Compaction, Skills, MCP, Subagent, Workflow, Jobs, Goal, OTel..."]
    end
    CLI & SDK --> LOOP
    REG --> CTX
    LOOP --> SP
    LOOP --> LLM
    LOOP --> TOOLS
    TOOLS --> GUARD --> APPR
    TOOLS --> EXEC --> SBX
    LOOP --> SESS
    SESS -->|"deriveMessages"| LOOP
    EVT -. "hooks" .- TOOLS
```

---

## 3. Inventário e classificação

Legenda: **R** REUTILIZÁVEL (conceito/contrato) · **A** ADAPTÁVEL · **D** ESPECÍFICO DA DEEPSEEK · **X** DESCARTÁVEL (para o Harness Core). Nenhum item é recomendado para cópia de código.

| Componente | Local | Classe | Nota |
|---|---|---|---|
| Cordis (DI + eventos + disposers) | `vendor/cordis/src/*` | A (conceito) / X (código) | Valor: registro reversível e dependência de contrato |
| Loader/config/presets | `vendor/loader`, `packages/boot/*`, `packages/preset/*` | A | |
| Log de sessão append-only + mensagens derivadas | `packages/core/session` | R (conceito) | No Core, foi substituído por artefatos versionados (D-010) |
| ReactLoopAgent | `packages/core/agent-loop` | X para o Core | O Core não tem loop (D-002) |
| SystemPrompt por seções ordenadas | `packages/core/system-prompt` | R (conceito) | Inspira instruções em camadas |
| Contrato de tool | `packages/core/tools/src/contracts.ts` | R | Inspira TOOL_CONTRACTS (D-006) |
| Pipeline de tools | `packages/core/tools/src/pipeline.ts` | R (conceito) / X (runtime) | Inspira "guards só negam" (D-009) |
| Escopos/restrict/shadowing | `packages/core/tools/src/index.ts`, `packages/core/scope` | X | Complexidade alta |
| LlmAdapter/LlmFailure/StreamChunk | `packages/llm/llm` | R (conceito de erro) / X (adapter no Core) | Inspira o envelope de erro (D-007) |
| Providers DeepSeek e extensões de wire | `packages/llm/*deepseek*` | D | |
| `llm-pi-ai` | `packages/llm/llm-pi-ai` | A | Prova de neutralidade |
| Approval *fail-closed* | `docs/subsystems/approval.md`, `packages/client/ui-approval` | R (conceito) | |
| Guards | `packages/guard/*` | R (conceito) | |
| Sandbox e modos | `packages/sandbox/*`, `native/system` | A | Vocabulário de níveis de risco |
| Credenciais por referência | `packages/credentials` | R | |
| Storage hub | `packages/storage/*` | X para o Core | |
| Compaction | `packages/compaction/*` | X para o Core | Responsabilidade do host |
| Skills (`SKILL.md`) | `packages/skill/*` | A | Formato potencialmente útil a Harnesses |
| MCP | `packages/mcp/*` | A | MCP como interface (D-006); `mcp-account` = D |
| Subagent/Team/Workflow/Jobs/Goal/Schedule | `packages/{subagent,team,workflow,jobs,goal,schedule}` | X para o Core / candidatos à Aria | |
| Todo (snapshot inteiro) | `packages/todo` | R (conceito) | |
| Plan mode | `packages/plan` | A (como lição) | É só orientação textual |
| OTel / token meter | `packages/telemetry/otel`, `packages/llm/token-meter` | X para o Core / Aria | |
| Extensions (plugins criados pelo modelo) | `packages/extensions` | X | Risco > benefício |
| Claude Code mods bridge | `docs/subsystems/claude-code-mods.md` | X | Sem sandbox |
| Account/identity/market/feedback | `packages/{account,identity,boot/plugin-market,feedback}` | D | |
| Agent Notes (ADR com ciclo de vida) | `.agents/notes/README.md` | R (prática) | Inspira DECISIONS.md |
| Testes por sessão gravada + "verify the world" | `docs/testing.md` | R (prática) | Inspira D-013 |
| Manifesto de vendoring (SHAs + mods) | `vendor/README.md` | R (prática) | |

---

## 4. Arquitetura de plugins (síntese)

- **Registro:** `ctx.plugin(plugin, config)`; `Service` se auto-registra **[C]**.
- **Dependências:** `inject`; o plugin ativa quando as dependências existem **[C]/[D]**.
- **Comunicação:** apenas pelo contrato publicado no `ctx` ou por eventos com semântica de despacho explícita **[C]**.
- **Ativar/desativar:** registros reversíveis (disposers), HMR **[C]/[D]**.
- **Desacoplamento:** escopos por agente, *shadowing*, restrições que filtram só o herdado **[C]/[D]**.

**Avaliação.** O *conceito* de capacidades fornecidas por módulos independentes é bom (**A**). A *implementação* é complexa (Proxy, fibers, escopos), depende de um RC modificado e torna o comportamento emergente e difícil de rastrear (**X** para o Core).

**Ideias preservadas:**
- todo registro reversível;
- consumidores dependem de contratos;
- hooks de segurança só restringem.

Destino no Harness Core: **sem sistema de plugins** ([DECISIONS.md](../DECISIONS.md), D-011).

---

## 5. Dependências e licenciamento

| Item | Licença / observação | Evidência |
|---|---|---|
| DeepSeek Harness (base) | MIT, © 2026 DeepSeek | **[C]** `LICENSE` |
| Cordis e ecossistema vendorizado (cosmokit, schemastery, loader, include, …) | MIT (copyright upstream próprio), com mods locais | **[C]** `vendor/README.md` L15; **[P]** demais licenças |
| `@earendil-works/pi-ai` | MIT (com patch local) | **[C]** `THIRD_PARTY_NOTICES.md` L49, L188 |
| `@openai/codex` | Apache-2.0 | **[C]** L68 |
| `@playwright/mcp` | Apache-2.0 | **[C]** L76 |
| `chrome-devtools-mcp` | Apache-2.0 | **[C]** L99 |
| `@anthropic-ai/claude-agent-sdk` | "SEE LICENSE IN README.md" (**não permissiva**). Há uma autorização de distribuição escopada pelo proprietário do projeto, que "does not classify their declared terms as permissive" | **[C]** L43, L207 |

**Implicações:**
- MIT não cobre automaticamente as dependências.
- Apache-2.0 exige preservar o NOTICE.
- Componentes vendorizados têm copyright upstream próprio.
- Nada foi copiado para o Harness Core, então não há obrigação de atribuição atual. A política de licenças do Core está em D-023.

**Acoplamento DeepSeek:** `llm-deepseek*`, `deepseek-llm-api-extensions`, `attributionHeaders()` obrigatório (**[C]** `llm/src/index.ts` L187), conta, MCP account, plugin market e telemetria do produto.

---

## 6. Correspondência com os 12 componentes iniciais

A classificação **vigente** está em [ARCHITECTURE.md](../ARCHITECTURE.md), seção 10. A tabela abaixo registra apenas *onde o DeepSeek implementa* cada capacidade:

| Componente | Equivalente no DeepSeek |
|---|---|
| Agent Instructions | `core/system-prompt` (seções), `context/agent-instructions`, guidance de tools, skills |
| Context Management | `deriveMessages()`, `context/*`, `compaction/*`, `token-meter` |
| Tool Registry | `core/tools` (`ToolsService`, contratos, pipeline) |
| Permission Management | `tools/pre-execute`, guards, `restrict`, sandbox-policy, permission presets |
| Task Management | `todo`, `goal`, `jobs` (não há um conceito central de "missão") |
| Execution Environment | `fs/*`, `shell/*`, `subprocess/*`, `terminal`, `sandbox/*`, `ssh` |
| Workflow Management | `workflow/*`, `subagent/*`, `team`, `goal-round-driver` |
| Validation System | `outputSchema`, normalização e pós-execução de tools; práticas de `docs/testing.md` |
| Error Recovery | `agent/request-error` + `llm-retry`, `LlmFailure`, `ToolCallRecovery` |
| Persistent Memory | `Session`/`SessionStore`, `storage/*` |
| Logging & Observability | Log de sessão, eventos log-only, `otel`, `token-meter` |
| Human Approval | Approval service, perguntas ao usuário, `exit_plan_mode` |

---

## 7. Riscos identificados

| Risco | Evidência |
|---|---|
| Projeto experimental, sem auditoria de segurança | **[C]** `SAFETY.md` L7 |
| Sandbox/aprovação não garantem isolamento | **[C]** `SAFETY.md` L13 |
| Plan mode sem aplicação técnica | **[D]** `plan.md` L5 |
| Mods in-process "with Node's globals, no access rule, and the process's full authority"; "No sandbox is applied to mods" | **[D, revalidado]** `claude-code-mods.md` L16 |
| Extensões definidas pelo modelo rodando no host | **[P]** `docs/subsystems/extensions.md` |
| `danger-full-access` fora do sandbox | **[C]** `escalation.ts` L65–66 (topo da escada); **[D]** `sandbox.md` |
| Framework vendorizado em RC com mods locais (manutenção) | **[C]** `vendor/README.md` |
| Escala e acoplamento interno (482 manifestos) | **[C]** |
| Dependência não permissiva | **[C]** `THIRD_PARTY_NOTICES.md` L43 |
| Gate de 100% de cobertura por arquivo (custo de processo) | **[D]** `docs/testing.md` L10 |

---

## 8. Lições positivas incorporadas ao Harness Core

| Lição | Origem | Onde vive no Core |
|---|---|---|
| Contrato de tool com schema, timeout e idempotência | `core/tools` | TOOL_CONTRACTS.md (D-006) |
| Erro normalizado com código e retry-after | `LlmFailure` | TOOL_CONTRACTS.md §5 (D-007) |
| Guards só negam → "nenhuma camada afrouxa" | `GuardLayer`, pipeline | ARCHITECTURE.md §6.2 (D-009) |
| Aprovação *fail-closed* | `approval.md` | ARCHITECTURE.md §6.2 (D-009) |
| Credenciais por referência, por operação | `credentials.md` | ARCHITECTURE.md §6.2; TOOL_CONTRACTS.md §3.1 |
| Content × value | `ToolDefinition` | TOOL_CONTRACTS.md §5.1 |
| "Verify the world, not the self-report" | `docs/testing.md` L33 | MISSION_STANDARD.md §5 (D-013) |
| Registro de decisões com ciclo de vida | `.agents/notes/README.md` | DECISIONS.md |
| Distinguir controle técnico de controle textual | plan mode, mods bridge | ARCHITECTURE.md §6.2 |

---

## 9. Recomendações originais e o que as substituiu

O relatório original recomendava um MVP com **Event Log, Tool Registry + Pipeline, Policy/Approval, Execution Environment, Model Adapter e Agent Loop** (um runtime próprio). **Essa recomendação foi substituída:**

| Recomendação original | Situação atual | Decisão |
|---|---|---|
| Agent Loop e Model Adapter próprios | **Rejeitada:** o agente é dono do raciocínio | D-001, D-002 |
| Event Log como núcleo | **Rejeitada para o Core:** artefatos versionados; `mission-journal` fica como ferramenta candidata | D-010 |
| Policy Engine + Approval próprios | **Rejeitada:** vocabulário no Core, aplicação no host e nas ferramentas | D-009 |
| Execution Environment próprio | **Rejeitada:** host-first; `confined-exec` fica como candidata | D-004 |
| Registro explícito de capacidades em runtime | **Rejeitada:** catálogo descritivo | D-011 |
| "Não adotar Cordis nem fazer fork" | **Mantida** | D-011, D-015 |
| Contratos de tool/erro, "verify the world", fail-closed | **Mantidas** (como padrão documental) | D-006, D-007, D-009, D-013 |

---

## 10. Limitações desta reconstrução

- Nem todo conteúdo do relatório original foi revalidado. Os itens **[P]** dependem da auditoria original.
- Vários subsistemas foram analisados só pela documentação **[D]**, sem leitura linha a linha.
- Os números de linha valem **apenas** para o commit `841f76d`.
- Nenhum teste, build ou instalação do projeto de referência foi executado.
