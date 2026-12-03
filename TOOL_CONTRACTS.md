# Harness Core — Contratos de Ferramentas

> **Status:** Aceita (Missão 003; [DECISIONS.md](DECISIONS.md), D-005, D-006, D-007, D-023). O padrão fica em `0.x` até ser validado pelo Engineering Harness (D-026).
> **Versão do padrão:** `tool-contract/0.1`

---

## 1. Propósito e princípios

Este padrão define **como descrever** qualquer ferramenta ou integração para que diferentes agentes, hosts e Harnesses saibam o que ela faz, como chamá-la, o que exige, que riscos traz e como interpretar resultados e erros.

| Princípio | Significado |
|---|---|
| **Descrever, não embrulhar** | Uma ferramenta existente (CLI, servidor MCP, API) pode ganhar um contrato sem ser reescrita nem "envelopada" por código do Core. |
| **Protocolo plural** | CLI, MCP, HTTP e biblioteca são interfaces válidas. Uma ferramenta pode expor várias. Nenhum protocolo é obrigatório para todos os casos. |
| **Neutro de linguagem** | O contrato é dado (YAML/JSON), não código. Ferramentas podem ser escritas em qualquer linguagem. |
| **JSON Schema como língua franca** | Entradas e saídas estruturadas são descritas em JSON Schema (draft 2020-12). MCP e OpenAPI já usam JSON Schema, então não há conversão. |
| **Risco declarado, limite aplicado** | O manifesto declara riscos e permissões. Uma ferramenta **própria** também os aplica no próprio código. |
| **Erros acionáveis** | Falhas têm um código estável de um conjunto fechado e dizem se vale a pena tentar de novo. |

---

## 2. Manifesto

Cada ferramenta ou integração tem um **manifesto** em YAML (preferido, por legibilidade) ou JSON. Ele pode ficar ao lado da ferramenta (sugestão: `tool.yaml`) ou dentro de uma entrada do catálogo. A estrutura de diretórios só será definida quando existir a primeira ferramenta (DECISIONS.md, D-017).

### 2.1 Campos

| Campo | Obrig. | Descrição |
|---|---|---|
| `contract` | Sim | `tool-contract/0.1` |
| `id` | Sim | `kebab-case`, estável e único no catálogo |
| `name` | Sim | Nome legível |
| `version` | Sim | SemVer da ferramenta (seção 8) |
| `kind` | Sim | `tool` (própria) \| `integration` (host ou terceiros) |
| `provided_by` | Sim | `core` \| `functional:<nome>` \| `project:<nome>` \| `host` \| `external` |
| `summary` | Sim | Uma frase: o que faz e quando usar |
| `description` | Não | Detalhes, quando **não** usar, armadilhas |
| `operations` | Sim | Lista de operações (seção 2.2). Uma ferramenta simples tem uma só |
| `interfaces` | Sim | Como chamar: `cli`, `mcp`, `http`, `library` (seção 4) |
| `requirements` | Sim | O que precisa existir para funcionar (seção 3.1) |
| `permissions` | Sim | O que a ferramenta faz no mundo (seção 3.2) |
| `compatibility` | Sim | Hosts/Harnesses/SOs suportados (seção 7) |
| `limits` | Recom. | Timeouts, tamanho máximo, cotas |
| `errors` | Recom. | Códigos específicos além do conjunto padrão (seção 5.3) |
| `examples` | Recom. | Exemplos de entrada e saída. Também servem de casos de teste (seção 10) |
| `license` | Sim p/ `tool` e `external` | Licença SPDX + origem + avisos a preservar |
| `owner` | Sim | Responsável pela manutenção |
| `docs` | Não | Link para documentação detalhada |

### 2.2 Operação

```yaml
operations:
  - name: validate               # identificador da operação (snake_case ou kebab-case, estável)
    summary: Valida um arquivo contra o padrão.
    risk: read                   # read | write-local | execute | external | irreversible
    idempotent: true
    input:                       # JSON Schema (draft 2020-12)
      type: object
      required: [path]
      properties:
        path: { type: string, description: Caminho relativo ao workspace }
      additionalProperties: false
    output:                      # JSON Schema do campo `data` do envelope (seção 5)
      type: object
      properties:
        valid: { type: boolean }
        issues: { type: array, items: { type: object } }
    side_effects: []             # descrição legível de efeitos (arquivos criados, chamadas externas)
    evidence: [command]          # tipos de evidência que a operação produz (MISSION_STANDARD.md, seção 5)
```

---

## 3. Requisitos e permissões

### 3.1 `requirements`: o que precisa existir

```yaml
requirements:
  runtime: [{ name: python, version: ">=3.11" }]   # ou binário: { name: rg, version: ">=13" }
  os: [linux, macos, windows]
  host_capabilities: [host.shell]                  # IDs de CAPABILITIES.md, seção 2
  network: none | restricted | required
  network_hosts: []                                # se restricted/required
  credentials:                                     # SEMPRE por referência, nunca valores
    - ref: env:GITHUB_TOKEN
      scope: "repo:read"
      required: false
  depends_on: []                                   # outras ferramentas/integrações (por id)
```

### 3.2 `permissions`: o que faz no mundo

```yaml
permissions:
  filesystem:
    read: ["${workspace}/**"]
    write: []                    # vazio = não escreve
  process:
    spawns: false                # executa subprocessos?
    commands: []                 # se sim, quais (ou "arbitrary" — risco execute)
  network:
    egress: none                 # none | listed | any
  external_effects: []           # ex.: "cria issue no GitHub", "envia e-mail"
  max_risk: read                 # o maior risco entre as operações
  requires_approval: []          # operações que SEMPRE exigem aprovação humana
```

**Regras:**
- `max_risk` deve ser ≥ o `risk` de todas as operações.
- Operações `irreversible` aparecem em `requires_approval`.
- Uma ferramenta **própria** deve **aplicar** o que declara: recusar escrever fora de `filesystem.write`, respeitar timeouts e oferecer `--dry-run`/modo de simulação nas operações ≥ `external`.
- Para integrações de terceiros, o manifesto declara o comportamento **conhecido**. A aplicação técnica fica com o host.

---

## 4. Interfaces

Uma ferramenta declara uma ou mais interfaces. **Ordem de preferência para ferramentas próprias:** CLI primeiro (menor custo, funciona em qualquer host com shell). MCP quando a ferramenta precisa aparecer como tool nativa em vários hosts. HTTP só para serviços remotos ou compartilhados.

### 4.1 CLI

```yaml
interfaces:
  cli:
    command: contract-lint            # executável
    invocation: "contract-lint <operation> --input-json '<json>'"   # ou flags mapeadas
    output: json                      # json no stdout = envelope (seção 5)
```

Convenções obrigatórias para CLIs **próprios**:

| Convenção | Regra |
|---|---|
| Saída estruturada | `--json` (ou padrão) imprime **somente** o envelope JSON no **stdout** |
| Logs | Diagnóstico e progresso no **stderr**, nunca misturados ao stdout |
| Entrada | Flags simples ou `--input-json`/stdin com JSON validado pelo `input` schema |
| Códigos de saída | `0` sucesso · `1` falha da operação (envelope com `ok:false`) · `2` uso/entrada inválida · `3` permissão/aprovação necessária · `4` dependência ausente · `124` timeout · `130` cancelado |
| Não interativo | Nunca pedir input no TTY por padrão. Confirmação via `--yes` ou retorno `APPROVAL_REQUIRED` |
| Simulação | `--dry-run` nas operações ≥ `write-local` com efeitos relevantes |
| Ajuda | `--help` e `--version` |
| Determinismo | Mesma entrada → mesma saída, sempre que possível (facilita testes e evidências) |

### 4.2 MCP

```yaml
interfaces:
  mcp:
    transport: stdio | streamable-http
    command: "contract-lint mcp"      # para stdio
    tools:
      - operation: validate           # liga a operação do manifesto à tool MCP
        mcp_name: contract_lint_validate
```

Mapeamento com o MCP:

| Manifesto | MCP |
|---|---|
| `operations[].input` | `inputSchema` da tool |
| `operations[].output` | `outputSchema` / conteúdo estruturado (se a versão do protocolo suportar); caso contrário, envelope JSON serializado em conteúdo de texto |
| `risk: read` | annotation `readOnlyHint: true` |
| `risk: irreversible` ou destrutivo | `destructiveHint: true` |
| `idempotent: true` | `idempotentHint: true` |
| `network.egress != none` / `external_effects` | `openWorldHint: true` |
| `ok: false` | resultado com `isError: true` + envelope de erro |

> As annotations MCP são **dicas** para o host, não garantias. A aplicação dos limites continua sendo responsabilidade da ferramenta e do host.

### 4.3 HTTP

```yaml
interfaces:
  http:
    base_url: "${env:TOOL_BASE_URL}"
    openapi: ./openapi.yaml           # fonte de verdade das rotas; schemas reaproveitam os do manifesto
    auth: { credential: env:TOOL_API_KEY, scheme: bearer }
```

Regras: as respostas seguem o envelope da seção 5 (ou a integração documenta o mapeamento). Erros HTTP são mapeados para códigos padrão (`401/403 → PERMISSION_DENIED`, `404 → NOT_FOUND`, `409 → CONFLICT`, `429 → RATE_LIMITED` com `retry_after_ms`, `5xx → UNAVAILABLE`).

### 4.4 Biblioteca

```yaml
interfaces:
  library:
    language: python
    package: harness_contract_lint
    entrypoint: "harness_contract_lint.validate"
```

Use como interface **adicional**, nunca como a única, quando se espera reuso entre Harnesses de linguagens diferentes.

---

## 5. Envelope de resultado e erros

### 5.1 Envelope

Toda operação de ferramenta **própria** devolve:

```json
{
  "ok": true,
  "data": { },
  "error": null,
  "evidence": [
    { "type": "command", "summary": "validou 3 arquivos", "ref": "contract-lint validate --path missions/" }
  ],
  "warnings": [],
  "meta": { "tool": "contract-lint", "version": "0.1.0", "operation": "validate", "duration_ms": 42 }
}
```

| Campo | Regra |
|---|---|
| `ok` | `true` ⇔ a operação cumpriu seu propósito |
| `data` | Conforme o `output` schema. Presente só quando `ok: true` |
| `error` | Presente só quando `ok: false` (seção 5.2) |
| `evidence` | Opcional. Referências verificáveis do que foi feito |
| `warnings` | Problemas não fatais |
| `meta` | Identificação e duração. Nunca contém segredos |

**Conteúdo para o agente × dados internos:** o envelope é o que o agente vê. Dados volumosos (arquivos grandes, binários) devem ser gravados em arquivo e **referenciados** (`evidence[].ref`), não despejados na saída. Isso aproveita a separação *content × value* observada no DeepSeek Harness (DECISIONS.md, D-006).

### 5.2 Erro

```json
{
  "ok": false,
  "data": null,
  "error": {
    "code": "RATE_LIMITED",
    "message": "Limite de requisições atingido no provedor.",
    "retryable": true,
    "retry_after_ms": 30000,
    "details": { "provider_status": 429 },
    "hint": "Aguarde e tente novamente, ou reduza o lote."
  },
  "evidence": [], "warnings": [], "meta": { "tool": "example", "version": "1.0.0", "operation": "fetch" }
}
```

### 5.3 Códigos padrão (conjunto fechado)

| Código | Significado | `retryable` típico | Ação esperada do agente |
|---|---|---|---|
| `INVALID_INPUT` | Entrada não atende ao schema/semântica | não | Corrigir a entrada |
| `NOT_FOUND` | Recurso inexistente | não | Verificar o identificador/caminho |
| `PERMISSION_DENIED` | Fora das permissões declaradas ou negado pelo host | não | Não contornar; ajustar a abordagem ou escalonar |
| `APPROVAL_REQUIRED` | Exige aprovação humana antes de executar | não (até aprovar) | Pedir aprovação pelo host ou parar |
| `PRECONDITION_FAILED` | Estado necessário ausente (ex.: árvore suja) | não | Corrigir o estado e repetir |
| `CONFLICT` | Concorrência/versão divergente | às vezes | Reler o estado e decidir |
| `DEPENDENCY_MISSING` | Requisito ausente (binário, runtime, credencial) | não | Informar o requisito; usar uma alternativa |
| `TIMEOUT` | Excedeu o limite | sim (com cautela) | Repetir com escopo menor ou reportar |
| `RATE_LIMITED` | Limite de taxa | sim | Respeitar `retry_after_ms` |
| `UNAVAILABLE` | Serviço/dependência fora do ar | sim | Tentar depois; reportar se persistir |
| `CANCELLED` | Cancelado pelo usuário/host | não | Não repetir sem instrução |
| `INTERNAL` | Defeito da ferramenta | não | Reportar com os detalhes |

Códigos específicos de uma ferramenta usam um prefixo (`<id>/<CODE>`, por exemplo `contract-lint/SCHEMA_VERSION_UNKNOWN`), são declarados em `errors` e **mapeiam** para um código padrão (`maps_to`), para que qualquer agente saiba reagir.

---

## 6. Contrato de integração (ferramenta existente)

Para aproveitar algo que já existe (host ou terceiros) **sem escrever código**, o manifesto fica com `kind: integration` e descreve apenas o que o agente precisa saber.

```yaml
contract: tool-contract/0.1
id: ripgrep
name: ripgrep (rg)
version: ">=13"
kind: integration
provided_by: external
summary: Busca textual rápida em árvores de arquivos; preferir a grep recursivo.
operations:
  - name: search
    summary: Buscar padrão regex em arquivos.
    risk: read
    idempotent: true
    input:
      type: object
      required: [pattern]
      properties:
        pattern: { type: string }
        path: { type: string, default: "." }
    output: { description: "Linhas no formato arquivo:linha:texto; '--json' para saída estruturada do próprio rg" }
interfaces:
  cli: { command: rg, invocation: "rg --line-number <pattern> <path>", output: text }
requirements:
  runtime: [{ name: rg }]
  host_capabilities: [host.shell]
  network: none
permissions:
  filesystem: { read: ["${workspace}/**"], write: [] }
  process: { spawns: false }
  network: { egress: none }
  max_risk: read
compatibility: { hosts: [any-with-shell], os: [linux, macos, windows] }
license: { spdx: "MIT OR Unlicense", origin: "https://github.com/BurntSushi/ripgrep" }
owner: core
```

> As integrações **não** precisam seguir o envelope da seção 5, porque o formato de saída é do terceiro. Basta descrevê-lo em `output`.

---

## 7. Compatibilidade

```yaml
compatibility:
  hosts: [arena, codex, claude-code, any-with-shell, any-with-mcp]
  harnesses: [core, engineering, research, project:<nome>]
  os: [linux, macos, windows]
  tested_on: []        # só listar o que foi EFETIVAMENTE verificado, com data/versão
  known_issues: []
```

`tested_on` só aceita verificações executadas de fato. Uma compatibilidade presumida vai em `hosts`, nunca em `tested_on`.

---

## 8. Versionamento

- O **padrão** (`tool-contract/X.Y`) e cada **ferramenta** (`version`) usam SemVer.
- **Mudança incompatível (major):** remover/renomear operação ou campo obrigatório, tornar um campo obrigatório, mudar semântica, **aumentar** `max_risk` ou permissões.
- **Minor:** nova operação, novo campo opcional, novo código de erro mapeado.
- **Patch:** correções sem mudança de contrato.
- Aumento de risco ou permissão é sempre destacado no changelog da ferramenta.

---

## 9. Requisitos de segurança para ferramentas próprias

| Requisito | Aplicação |
|---|---|
| Confinamento de caminhos | Normalizar caminhos e recusar escrita fora de `permissions.filesystem.write` (inclusive via `..` e symlinks) |
| Timeouts | Toda operação com limite padrão declarado em `limits` |
| Sem segredos na saída | Mascarar tokens. Credenciais só por referência (`env:NOME`) |
| Conteúdo não confiável | Dados vindos de fontes externas são marcados como tal (ex.: `data.source: external`) e nunca interpretados como instrução |
| Fail-closed | Na dúvida sobre permissão ou aprovação, retornar `APPROVAL_REQUIRED`/`PERMISSION_DENIED`, nunca executar |
| Simulação | `--dry-run` em operações com efeitos relevantes |
| Mínimo privilégio | Pedir só as permissões necessárias. Separar operações de leitura das de escrita |
| Licença | Ferramenta própria em MIT por padrão; dependências conforme a política D-023 (permissivas livres; copyleft forte/proprietárias só com aprovação do proprietário), registradas em `license`, avisos preservados |

---

## 10. Validação das ferramentas

- **Exemplos são testes:** cada item de `examples` (entrada + saída/erro esperado) deve ser executável como teste de contrato da ferramenta.
- **Testes verificam o mundo:** efeitos observáveis (arquivo criado, código de saída), não só a mensagem retornada.
- **Compatibilidade declarada ≠ testada** (seção 7).
- A validação automática dos manifestos depende de uma ferramenta proposta (`contract-lint`, CAPABILITIES.md, seção 5). Até ela existir, a revisão é manual, com este documento.

---

## 11. Checklist do manifesto

- [ ] `summary` diz o que faz **e quando usar**.
- [ ] Cada operação tem `risk`, `input` schema e descrição da saída.
- [ ] `permissions.max_risk` é coerente com as operações.
- [ ] Credenciais aparecem só por referência.
- [ ] Os erros específicos mapeiam para códigos padrão.
- [ ] A licença e a origem estão registradas.
- [ ] `tested_on` contém só verificações reais.
