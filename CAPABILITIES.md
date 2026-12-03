# Harness Core — Catálogo de Capacidades

> **Status:** Aceita (Missão 003, revisado na Missão 005; [DECISIONS.md](DECISIONS.md), D-004, D-011, D-012, D-025, D-031, D-033, D-034). O status de cada capacidade está nas tabelas.
> Este catálogo é **descritivo**: diz o que existe, para que serve, como usar, o que exige e onde funciona. Não é um registro em tempo de execução (ver [ARCHITECTURE.md](ARCHITECTURE.md), seção 10, item 3).

---

## 1. Como ler este catálogo

Cada capacidade tem um **tipo**:

| Tipo | Significado | Código próprio? |
|---|---|---|
| **Nativa** | Artefato do Core (padrão, contrato, orientação, template) | Não |
| **Integração** | Capacidade do host ou de terceiros, descrita para que o agente saiba usá-la | Não (no máximo, um manifesto) |
| **Ferramenta opcional** | Programa próprio e independente, criado só diante de lacuna demonstrada | Sim, quando construída |

E um **status**:

| Status | Significado |
|---|---|
| `disponível` | Existe e pode ser usada |
| `especificada` | Contrato/padrão definido, sem implementação (não precisa de implementação, ou ela ainda não se justificou) |
| `proposta` | Candidata. Só é construída se o gatilho indicado ocorrer |
| `descartada` | Avaliada e rejeitada (com motivo) |

**Convenção de identificadores:** `kebab-case` em inglês, estáveis (por exemplo, `mission-standard`). O texto é em português.

---

## 2. Lista canônica de capacidades de host (Host Capability Check)

O agente usa esta lista no início de uma missão para mapear o que o ambiente já oferece ([ARCHITECTURE.md](ARCHITECTURE.md), seção 8). **Regra:** se o host oferece a capacidade de forma adequada, use a do host.

| ID | Capacidade | Perguntas de verificação | Se ausente |
|---|---|---|---|
| `host.shell` | Executar comandos/terminal | Consigo rodar comandos? Com que timeout? Em sandbox? | Missão limitada a leitura/edição, ou ferramenta opcional/integração específica |
| `host.files` | Ler, criar e editar arquivos | Em quais diretórios? Edição por patch? | Bloqueio: a maioria das missões depende disso |
| `host.search-code` | Buscar em arquivos (glob/grep) | Há busca dedicada ou só via shell? | Usar `host.shell` |
| `host.web-search` | Pesquisar na web | Disponível? Com citação? | Integração (MCP de busca) ou missão sem pesquisa externa |
| `host.web-fetch` | Ler páginas/URLs | Domínios permitidos? | Integração ou `host.shell` com cliente HTTP, se a rede permitir |
| `host.browser` | Navegação interativa (clicar, preencher) | Há navegador controlável? | Integração (servidor MCP de navegador) ou ferramenta opcional |
| `host.mcp` | Conectar servidores MCP | O host aceita configurar servidores MCP? | Integrações via CLI/HTTP |
| `host.network` | Acesso de rede de saída | Liberado? Lista de domínios? | Registrar a limitação no relatório |
| `host.persistence` | O que sobrevive entre sessões | Arquivos do workspace persistem? Fora do repositório? Há memória do host? | Persistir só em arquivos versionados do projeto |
| `host.approval` | Pedir confirmação humana | Há mecanismo de aprovação/pergunta ao usuário? | Fail-closed: não executar ações `external`/`irreversible`; reportar |
| `host.sandbox` | Isolamento técnico de execução | Há modos (somente leitura, workspace)? | Restringir a missão ou usar um executor confinado (proposto) |
| `host.subagents` | Delegar a outros agentes | Há subagentes/tarefas paralelas? | O agente executa sequencialmente |
| `host.background` | Processos longos em segundo plano | Há gestão de processos persistentes? | Evitar tarefas longas ou dividir a missão |
| `host.vcs` | Controle de versão (git/gh) | Autenticado? Pode fazer commit/push/PR? | Entregar artefatos sem versionamento e informar |
| `host.connectors` | Integrações com apps (Notion, Linear, etc.) | Quais estão ativas? | Integração via MCP/API ou fora do escopo |
| `host.secrets` | Credenciais disponíveis por referência | Variáveis de ambiente/cofre? | Não prosseguir com operações autenticadas |

### 2.1 Observações sobre hosts conhecidos (não normativo, **verificar em cada sessão**)
Os recursos dos hosts mudam com frequência. A tabela abaixo serve de ponto de partida para a verificação, **não** a substitui.

| Host | Pontos de atenção conhecidos (a confirmar no ambiente) |
|---|---|
| Arena (Agent Mode) | Shell, arquivos, busca web e conectores costumam estar disponíveis. Só o conteúdo **dentro do repositório** costuma persistir entre turnos. A rede de saída pode ter uma lista de domínios permitidos. |
| OpenAI Codex | Lê `AGENTS.md`. Tem modos de sandbox e políticas de aprovação configuráveis. Suporta MCP. |
| Claude Code | Lê `CLAUDE.md` (pode referenciar outros arquivos de instruções). Tem modos de permissão, hooks, subagentes e suporte a MCP. |

---

## 3. Capacidades nativas (artefatos do Core)

| ID | Capacidade | Para que serve | Como usar | Entradas → Saídas | Compatibilidade | Status |
|---|---|---|---|---|---|---|
| `harness-standard` | Padrão de criação de Harnesses | Criar Harnesses especializados de qualquer domínio sem reinventar os fundamentos | Seguir [HARNESS_STANDARD.md](HARNESS_STANDARD.md) | Necessidade de um domínio ou projeto → Harness derivado (`AGENTS.md` + `harness/`) | Qualquer agente que leia Markdown | `especificada` |
| `contract-schemas` | Schemas de manifesto | Validar automaticamente manifestos de Harness e de ferramenta | Comando de [HARNESS_STANDARD.md](HARNESS_STANDARD.md), seção 12, com um validador existente | Manifesto YAML → aceito ou erros apontados | Qualquer validador JSON Schema 2020-12 | `disponível` |
| `harness-templates` | Templates de Harness derivado | Começar um Harness sem reescrever ponto de entrada, manifesto, procedimento, ferramenta, missão e relatório | Copiar de [templates/](templates/) e preencher os marcadores | Template → arquivo do derivado | Qualquer agente que leia Markdown e YAML | `disponível` |
| `mission-standard` | Padrão de missão | Dar ao agente objetivo, limites, critérios e evidências sem ditar o "como" | Escrever a missão no formato de [MISSION_STANDARD.md](MISSION_STANDARD.md) | Intenção humana → arquivo de missão | Qualquer agente que leia Markdown | `especificada` |
| `mission-report` | Padrão de relatório | Prestação de contas verificável (critérios × evidências, fatos × hipóteses) | Seção 7 do Mission Standard | Execução → relatório | Qualquer agente | `especificada` |
| `tool-contracts` | Contrato de ferramenta | Descrever qualquer ferramenta/integração de forma portável | [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md) | Ferramenta → manifesto | Qualquer linguagem/protocolo | `especificada` |
| `result-envelope` | Envelope de resultado/erro | Resultados e erros legíveis e acionáveis por qualquer agente | TOOL_CONTRACTS.md, seção 5 | Execução → JSON padronizado | CLI/MCP/HTTP | `especificada` |
| `risk-levels` | Vocabulário de risco | Linguagem comum de permissões entre missão, ferramenta e host | ARCHITECTURE.md, seção 6.1 | Ação → nível (`read`…`irreversible`) | Universal | `especificada` |
| `guidelines` | Orientações de segurança, qualidade e evidência | Comportamento seguro e verificável, proporcional ao risco | ARCHITECTURE.md, seção 6 | — | Universal | `especificada` |
| `host-capability-check` | Verificação de capacidades do host | Aproveitar o host e evitar duplicação | Seção 2 deste catálogo | Ambiente → mapa de capacidades (no relatório) | Universal | `especificada` |
| `capability-catalog` | Este catálogo | Saber o que existe e como usar | Este documento | — | Universal | `disponível` |
| `agents-entrypoint` | Ponto de entrada para agentes | Explicar o Core e indicar onde está cada coisa | Ler [AGENTS.md](AGENTS.md) | — | Agentes que leem `AGENTS.md` (ou que são apontados para ele) | `disponível` |
| `decision-log` | Registro de decisões | Preservar o *porquê* entre sessões e agentes | [DECISIONS.md](DECISIONS.md) | Decisão → entrada D-NNN | Universal | `disponível` |

---

## 4. Integrações

As integrações **não exigem código do Core**. Uma entrada de integração diz ao agente como aproveitar algo que já existe.

### 4.1 Integrações de host (aproveitar, nunca duplicar)
Correspondem aos IDs `host.*` da seção 2. A forma de usar depende de cada host. O Core só exige que o uso apareça no relatório quando for relevante para a evidência (por exemplo, o comando de teste executado).

### 4.2 Integrações externas (por protocolo)

| Protocolo | Quando preferir | Como descrever | Observações |
|---|---|---|---|
| **MCP** | A ferramenta deve aparecer como tool nativa em vários hosts | Manifesto com `interfaces.mcp` (TOOL_CONTRACTS.md, seção 4.2) | É o protocolo com maior suporte nos hosts-alvo. As *annotations* MCP mapeiam para os níveis de risco |
| **CLI** | Automação simples, scripts, qualquer linguagem, sem servidor | Manifesto com `interfaces.cli` (seção 4.1) | Funciona em qualquer host com `host.shell`. É o menor custo de manutenção |
| **HTTP** | Serviço já existente, remoto ou compartilhado | Manifesto com `interfaces.http` + referência OpenAPI (seção 4.3) | Exige rede e, quase sempre, credenciais. Risco tipicamente ≥ `external` |
| **Biblioteca** | Só quando o consumidor é código na mesma linguagem | `interfaces.library` (seção 4.4) | Menos portável. Evitar como interface única |

### 4.3 Catálogo inicial de integrações externas
**Vazio por decisão** (DECISIONS.md, D-011 e D-025). As entradas só serão adicionadas quando uma missão real precisar delas. Cada entrada nova segue o modelo da seção 6.

---

## 5. Ferramentas opcionais (candidatas)

Nenhuma ferramenta será construída antes de uma missão real demonstrar a lacuna (D-025). A validação de manifestos por JSON Schema usa um validador **existente**, não uma ferramenta própria (D-033). Ordem das candidatas: `contract-lint` (primeira) → `mission-journal`/`evidence-capture` → `host-probe`/`confined-exec` → navegador. Toda dependência de uma ferramenta segue a política de licenças D-023. A lista abaixo registra as candidatas **já avaliadas pelos critérios de simplicidade** para que decisões futuras não precisem repetir a análise.

| ID | Problema que resolve | Por que o host/agente não resolve | Por que no Core | Alternativa mais simples | Custo | Gatilho para construir | Status |
|---|---|---|---|---|---|---|---|
| `contract-lint` | Validar manifestos de ferramenta e arquivos de missão contra o padrão, nas regras que um validador de JSON Schema existente não cobre (D-033) | O agente pode errar campos. A validação manual é repetitiva | Todos os Harnesses usarão os mesmos padrões | Revisão manual guiada pelos documentos | Baixo (validador de esquema) | Haver ≥ 3 manifestos ou missões em uso, ou um erro de formato causar retrabalho | `proposta` |
| `host-probe` | Gerar automaticamente o mapa do Host Capability Check | Hoje o agente faz isso sozinho | Útil a todos os Harnesses | O checklist manual (seção 2) | Baixo/médio (varia por host) | O mesmo mapeamento ser refeito manualmente em várias missões, ou houver divergência entre agentes | `proposta` |
| `confined-exec` | Executar comandos com limites (caminhos, timeout, rede) onde o host **não** tem sandbox | Alguns hosts podem não oferecer isolamento técnico | Segurança aplicada é princípio do projeto | Usar o sandbox do host; restringir a missão a leitura | Alto (depende do SO: namespaces/Landlock, Seatbelt, etc.) | Uma missão real precisar de execução de risco em um host sem sandbox | `proposta` |
| `mission-journal` | Diário append-only de eventos relevantes da missão, quando o host não preserva histórico | Alguns hosts perdem o histórico entre sessões | A rastreabilidade é universal | Relatório de missão + commits | Baixo (arquivo JSONL/Markdown) | Uma missão longa precisar ser retomada por outro agente e o relatório não bastar | `proposta` |
| `evidence-capture` | Coletar evidências padronizadas (saída de comando, hash, timestamp) | O agente coleta, mas de forma heterogênea | A verificação objetiva é universal | Seguir o padrão de evidência do relatório | Baixo | Divergência recorrente na qualidade das evidências | `proposta` |
| Navegador próprio | Navegação interativa | — | — | Navegador do host ou servidor MCP de navegador existente | Alto | Missão real sem navegador disponível no host nem integração viável | `proposta` (baixa prioridade) |
| Runtime/agent loop próprio | — | O host já tem | Viola o princípio central | — | Muito alto | — | `descartada` (D-002) |
| Banco de dados/memória própria | — | Arquivos versionados bastam | Infraestrutura sem necessidade demonstrada | Artefatos no repositório do projeto | Alto | — | `descartada` no Core (candidata à Aria) |
| Sistema central de permissões/aprovação | — | O host aplica | Duplicaria o host | Vocabulário de risco + mecanismos do host | Alto | — | `descartada` no Core (D-009) |
| Microkernel de plugins | — | — | Complexidade sem necessidade (Fase 1) | Catálogo + config MCP/CLI | Alto | Ver gatilho em ARCHITECTURE.md, seção 11 | `descartada` por ora (D-011) |

---

## 6. Modelo de entrada de catálogo

Para adicionar uma capacidade, use este bloco. Ferramentas e integrações também precisam de um manifesto conforme [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md).

```yaml
id: kebab-case-estavel
name: Nome legível
type: native | integration | optional-tool
status: proposta | especificada | disponível | descartada
purpose: Uma frase sobre o problema que resolve.
usage: Como o agente usa (ou link para o manifesto/documento).
inputs: Resumo das entradas.
outputs: Resumo das saídas.
requirements: [runtime, SO, rede, credenciais por referência]
risk: read | write-local | execute | external | irreversible
compatibility:
  hosts: [arena, codex, claude-code, any-with-shell, any-with-mcp]
  harnesses: [core, engineering, research, project:<nome>]
limitations: Limites conhecidos.
justification:   # obrigatório para optional-tool (critérios de simplicidade)
  problem: ...
  why_not_host_or_agent: ...
  why_core: ...
  simpler_alternative: ...
  maintenance_cost: baixo | médio | alto
  beneficiaries: [...]
owner: quem mantém
manifest: caminho do manifesto, se houver
```

---

## 7. Onde ficam as capacidades de cada camada

| Camada | Onde registra suas capacidades |
|---|---|
| Core | Este documento |
| Functional Harness | Manifestos em `harness/tools/` + seção de ferramentas no `AGENTS.md`; catálogo próprio, no mesmo formato, só se crescer (D-034) |
| Project Harness | Manifestos em `harness/tools/` + seção de ferramentas no `AGENTS.md`; catálogo próprio só se crescer (D-034) |
| Aria | Catálogo próprio; pode referenciar entradas do Core |
