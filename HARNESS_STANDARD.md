# Harness Core: Padrão de Harnesses

> **Status:** Aceita (Missão 005; [DECISIONS.md](DECISIONS.md), D-029, D-031, D-032, D-033, D-034, D-035, D-036). O padrão fica em `0.x` até cumprir o critério de D-030.
> **Versão do padrão:** `harness-standard/0.1`
> **Autoridade (D-031):** [DECISIONS.md](DECISIONS.md) prevalece sobre este documento. Este documento é o **padrão operacional normativo**. O [documento de referência](research/PADRAO_PARA_CRIACAO_DE_HARNESSES.md) é a **fundamentação conceitual** e não sobrepõe decisões aprovadas.

---

## 1. Propósito e relação com o documento de referência

Este padrão diz **como criar um Harness especializado** (de qualquer domínio ou projeto) **a partir do Harness Core**, sem reinventar os fundamentos.

- **Os fundamentos estão no documento de referência:** definição de Harness, princípios, componentes, autonomia, portabilidade, antipadrões e definição de sucesso. Leia-o primeiro. Este padrão **não repete** esse conteúdo; ele remete a cada seção pelo número (por exemplo, "Ref. §4.6").
- **O que este padrão acrescenta:** a forma concreta de cumprir cada fundamento usando o que o Core já oferece (missões, contratos de ferramenta, níveis de risco, catálogo, orientações) e o pouco que faltava (manifesto, estrutura mínima, procedimentos, conformidade).
- **Correspondência completa:** o Anexo A mapeia cada seção do documento de referência para o lugar do Core que a atende. O Anexo B registra as divergências encontradas e como foram resolvidas.

O Core **não** é especializado em nenhum domínio (D-029). Tudo que é de domínio pertence ao Harness derivado.

## 2. Tipos de Harness e herança

| `kind` | O que é | Pai |
|---|---|---|
| `core` | O Harness Core. Fornece padrões, contratos, catálogo e orientações universais | Nenhum |
| `functional` | Harness de uma categoria de trabalho (um domínio) | O Core ou outro `functional` |
| `project` | Harness de um projeto ou repositório específico | O Core ou um `functional` |

**Regras de herança** (D-014, D-031; [ARCHITECTURE.md](ARCHITECTURE.md), seção 9):

1. **Um único pai**, declarado em `extends` com uma **referência fixa** (tag ou commit, D-024). Branches não são referências válidas, porque mudam sem aviso.
2. **O derivado herda tudo do pai**: Mission Standard, Tool Contracts, níveis de risco, orientações (ARCHITECTURE.md, seção 6) e as regras do próprio pai.
3. **O derivado pode endurecer, nunca afrouxar.** Ao longo da cadeia vale a restrição mais forte.
4. **Atualizar o pai é deliberado:** mudar a referência em `extends` é uma decisão registrada no próprio derivado.
5. **Derivados podem ter código, scripts e serviços próprios** quando o trabalho justificar (Ref. §1, §9). As restrições de runtime de D-002 valem para o Core, não para os derivados. O que um derivado quiser **promover ao Core** passa pelos critérios de D-003.

## 3. Estrutura de um Harness derivado

Um derivado é só um **ponto de entrada** e uma pasta `harness/`, que podem morar dentro do repositório do projeto (Ref. §1, §7). **Só os dois primeiros itens são obrigatórios.** O resto é criado quando houver necessidade concreta (Ref. §7, §9; D-003).

| Caminho | Quando criar | Conteúdo | Equivalente na Ref. §7 |
|---|---|---|---|
| `AGENTS.md` | Sempre | Ponto de entrada (seção 4) | `AGENTS.md` |
| `harness/harness.yaml` | Sempre | Manifesto (seção 5) | Complemento do Core |
| `harness/procedures/<id>.md` | Há um trabalho recorrente ou delicado que mereça referência prática | Procedimento (seção 6) | `workflows/` |
| `harness/tools/<id>.yaml` | O agente precisa conhecer uma ferramenta, validador ou integração além do que o host já oferece | Manifesto de ferramenta ([TOOL_CONTRACTS.md](TOOL_CONTRACTS.md)) | `scripts/` e `evaluation/` |
| `harness/missions/` e `harness/reports/` | Há trabalho que justifique persistência, auditoria ou continuidade | Missões e relatórios ([MISSION_STANDARD.md](MISSION_STANDARD.md), D-020) | `templates/` (uso) |
| `harness/policies/`, `harness/instructions/` | O `AGENTS.md` ficou longo demais para ser lido de uma vez | Regras ou contexto detalhados, referenciados pelo `AGENTS.md` | `policies/`, `instructions/` |
| `harness/templates/` | O derivado precisa adaptar os templates do Core | Templates adaptados | `templates/` |

- O **código** de ferramentas e scripts próprios fica onde o projeto preferir. O manifesto em `harness/tools/` aponta para ele.
- Os **templates herdáveis** do Core ficam em [templates/](templates/) e espelham esta estrutura (D-034): [AGENTS.md](templates/AGENTS.md), [harness.yaml](templates/harness/harness.yaml), [_procedure.md](templates/harness/procedures/_procedure.md), [_tool.yaml](templates/harness/tools/_tool.yaml), [_mission.md](templates/harness/missions/_mission.md) e [_mission-report.md](templates/harness/reports/_mission-report.md). Copie só os que forem usados e renomeie os que começam com `_`. Nada mais do Core é copiado; em particular, o `harness/` do próprio Core é histórico e nunca é herdado (D-035).
- Nos templates, os marcadores ficam entre aspas (`"<…>"`) para que o YAML seja válido antes do preenchimento. Um template **não preenchido** é rejeitado pelo schema de propósito: os marcadores não satisfazem os formatos exigidos.
- Hosts que leem outro arquivo de instruções (por exemplo, `CLAUDE.md`) recebem um **ponteiro de uma linha** para o `AGENTS.md` (D-018), nunca uma cópia.

## 4. Ponto de entrada (`AGENTS.md`)

O `AGENTS.md` do derivado é um **índice curto**, não um manual (Ref. §7, §10). Ele aponta para as fontes oficiais e só contém regras próprias quando elas são curtas. Seções esperadas:

| Seção | O que contém | Ref. |
|---|---|---|
| Identidade e escopo | O que é este Harness, seu `kind`, seu pai e o que **não** faz | §1, §4.7 |
| Contexto | Links para propósito, arquitetura, estado real, decisões vigentes e glossário. Distingue fatos verificados, decisões, hipóteses e itens não investigados | §4.7 |
| Regras e prioridade | Regras herdadas (por referência) e regras endurecidas do derivado, em ordem de prioridade. Para cada regra crítica, o mecanismo técnico que a aplica (seção 7) | §4.2, §4.5 |
| Ferramentas | O que é necessário, onde estão os manifestos e como detectar indisponibilidade (Host Capability Check, [CAPABILITIES.md](CAPABILITIES.md), seção 2) | §4.1 |
| Procedimentos | Índice de `harness/procedures/`, se existir | §4.6 |
| Verificação | Como verificar o trabalho e interpretar falhas; critérios de reprovação próprios do domínio | §4.3, §4.4 |
| Estado atual e retomada | **Onde** fica o estado atual (por exemplo, o relatório mais recente em `harness/reports/`) e como retomar | §4.10 |
| Quando parar | Condições de parada próprias do domínio, além das do Mission Standard (seção 3.7) | §5 |

Seções não aplicáveis podem ser omitidas, com uma linha de justificativa quando a ausência puder confundir (Ref. §11).

## 5. Manifesto (`harness/harness.yaml`)

Todo Harness, inclusive o Core, tem um manifesto no mesmo local (D-031). Ele identifica o Harness e sua origem. **Não** lista procedimentos, ferramentas ou regras: essas informações ficam nos próprios arquivos, para não haver duplicação.

| Campo | Obrigatório | Descrição |
|---|---|---|
| `standard` | Sim | `harness-standard/0.1` |
| `id` | Sim | `kebab-case`, estável |
| `name` | Sim | Nome legível |
| `kind` | Sim | `core` \| `functional` \| `project` |
| `version` | Sim | SemVer do próprio Harness |
| `summary` | Sim | Uma frase: propósito e área de atuação |
| `entrypoint` | Sim | Caminho do ponto de entrada, relativo à raiz do repositório (normalmente `AGENTS.md`) |
| `extends` | Sim para `functional` e `project`; **proibido** para `core` | `id` do pai, `source` (URL `https` do repositório) e `ref` (tag `vMAJOR.MINOR.PATCH` ou hash de commit; branches são rejeitadas). Opcional: `standards`, no formato `<padrão>/<MAJOR.MINOR>`, com as versões dos padrões efetivamente usadas (D-024) |
| `provides` | Sim para `core`; opcional para derivados | Padrões fornecidos, cada um com `id`, `version` (`MAJOR.MINOR`) e `doc` (caminho do documento, relativo à raiz do repositório) |
| `owner` | Sim | Responsável pela manutenção |
| `x-*` | Não | Extensões livres, sem colisão com versões futuras do padrão |

Exemplo de derivado (os valores entre `<…>` são marcadores; o template copiável é [templates/harness/harness.yaml](templates/harness/harness.yaml)):

```yaml
standard: harness-standard/0.1
id: <id-do-harness>
name: <Nome legível>
kind: functional            # ou project
version: 0.1.0
summary: <propósito e área de atuação, em uma frase>
entrypoint: AGENTS.md
extends:
  id: harness-core
  source: https://github.com/gabielrtxofc-coder/Harness-Core
  ref: <tag ou commit>
  standards: [harness-standard/0.1, mission-standard/0.2, tool-contract/0.1]
owner: <responsável>
```

O formato é validado por [schemas/harness.schema.json](schemas/harness.schema.json) (seção 12). O manifesto do próprio Core é [harness/harness.yaml](harness/harness.yaml).

## 6. Procedimentos (`harness/procedures/<id>.md`)

Um procedimento é uma **referência prática** para um trabalho recorrente ou delicado, **não um roteiro obrigatório** (Ref. §4.6; D-032). O agente pode escolher outro caminho seguro e compatível com as regras.

Formato: Markdown com front matter.

| Campo | Obrigatório | Descrição |
|---|---|---|
| `id` | Sim | `kebab-case`, igual ao nome do arquivo |
| `summary` | Sim | Uma frase: o que o procedimento resolve |
| `when_to_use` | Sim | Situações em que se aplica (e, se útil, quando não se aplica) |
| `risk` | Sim | Maior nível de risco envolvido (`read` … `irreversible`, ARCHITECTURE.md, seção 6.1) |
| `inputs` | Sim | O que é preciso ter antes de começar |
| `outputs` | Sim | O que deve existir ao final |
| `checks` | Sim | Como verificar que o resultado está correto |

O corpo contém orientação: abordagem recomendada, armadilhas conhecidas, como recuperar de erros comuns. **Não** contém permissões novas: um procedimento nunca concede mais do que a missão e as regras concedem.

## 7. Ferramentas, validadores e políticas

- **Ferramentas e integrações** são descritas pelo [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md), com o manifesto em `harness/tools/<id>.yaml` e `provided_by: functional:<id>` ou `project:<id>`. Antes de descrever uma ferramenta, verifique se o host já oferece a capacidade (D-004).
- **Validadores** são ferramentas cuja operação verifica algo (normalmente com risco `read`). Não há um tipo de artefato separado para eles: os critérios ficam na missão ou no `AGENTS.md`, e o mecanismo que verifica fica no manifesto.
- **Políticas** são herdadas (ARCHITECTURE.md, seção 6) e só podem ser endurecidas: exigir aprovação para uma ação que o pai permite, proibir uma classe de ação, acrescentar critérios de reprovação ou condições de parada.
- **Aplicação técnica** (Ref. §4.2): para cada regra crítica, o derivado declara qual mecanismo a aplica (sandbox ou aprovação do host, escopo de credencial, proteção de branch, limite no código de uma ferramenta própria) ou registra que ela é **só textual**. Uma regra só textual não pode ser apresentada como garantia.

## 8. Adaptadores de agente

Os artefatos do Harness ficam em formatos neutros (Markdown, YAML, JSON). Formatos específicos de um agente ou plataforma (por exemplo, `SKILL.md` ou arquivos de instrução próprios de um host) são **adaptações opcionais** (Ref. §6; D-032):

- São derivados da fonte neutra (por exemplo, `id` → `name` e `summary` → `description` em um `SKILL.md`), nunca o contrário.
- **Não alteram** objetivo, critérios de aceitação ou de reprovação, permissões nem políticas.
- Se a fonte neutra mudar, o adaptador é atualizado ou removido. Um adaptador desatualizado não é fonte oficial.

## 9. Continuidade e evidências

O derivado herda do [MISSION_STANDARD.md](MISSION_STANDARD.md) o padrão de evidência (seção 5) e o relatório (seção 7), que inclui **limitações conhecidas** e **estado de continuidade** (D-036). Além disso:

- O `AGENTS.md` diz **onde** está o estado atual (seção 4). Não é preciso um arquivo de estado separado: o relatório mais recente, um registro de decisões ou uma ferramenta de gestão linkada bastam, desde que um agente novo os encontre (Ref. §4.10).
- Registros são atualizados quando o estado muda e não viram diários (Ref. §4.10).
- Decisões que afetam a arquitetura do derivado ficam em um registro de decisões do próprio derivado, no formato de [DECISIONS.md](DECISIONS.md).

## 10. Conformidade

Um derivado está **conforme** quando cada item do checklist da Ref. §11 é atendido ou marcado como não aplicável, com justificativa proporcional. O checklist não deve virar barreira burocrática (Ref. §11).

| # | Item (Ref. §11, resumido) | Herdado do Core | Fornecido pelo derivado |
|---|---|---|---|
| C-1 | Objetivo e resultado claros | Mission Standard, seções 1–2 | Cada missão |
| C-2 | Contexto atualizado localizável | — | `AGENTS.md`, seção Contexto |
| C-3 | Ferramentas disponíveis ou limitações documentadas | Host Capability Check; Tool Contracts | `AGENTS.md`, seção Ferramentas; `harness/tools/` |
| C-4 | Permissões claras e, quando críticas, aplicadas tecnicamente | Níveis de risco e regras (ARCHITECTURE.md, seção 6) | Regras endurecidas e mecanismo declarado (seção 7) |
| C-5 | Regras consistentes, com prioridade definida | "O mais restritivo vence" (ARCHITECTURE.md, seção 6.2) | `AGENTS.md`, seção Regras e prioridade |
| C-6 | Critérios verificáveis de aceitação e de reprovação | Mission Standard, seções 4 e 4.1 | Critérios do domínio |
| C-7 | O agente sabe verificar e interpretar falhas | Envelope de erros (Tool Contracts, seção 5) | `AGENTS.md`, seção Verificação; procedimentos |
| C-8 | Correção sem autorização para cada etapa rotineira | Mission Standard, seção 8 | Nada, salvo endurecimento justificado |
| C-9 | Condições claras para parar | Mission Standard, seção 3.7 | `AGENTS.md`, seção Quando parar |
| C-10 | Estado e decisões recuperáveis em nova sessão | Relatório com estado de continuidade; formato de decisões | `AGENTS.md`, seção Estado atual; `harness/reports/` |
| C-11 | Entrega exige evidências | Mission Standard, seções 5 e 7 | Evidências do domínio |
| C-12 | Utilizável por outro agente compatível | Formatos neutros; `AGENTS.md` (D-018) | Adaptadores só como derivações (seção 8) |
| C-13 | Estrutura proporcional à complexidade | Estrutura mínima (seção 3) | Só o que tem necessidade concreta |

A conformidade é **estrutural**: ela mostra que o Harness oferece as condições certas. A definição de sucesso da Ref. §12 (resultados corretos com menos intervenção) só se demonstra com uso real, por isso a `1.0` exige um Harness derivado real (D-030).

## 11. Evolução

- Problemas reais orientam a evolução do derivado (Ref. §9). Componentes preventivos não entram.
- Uma lacuna que parece universal vira proposta ao Core: ela passa pelos critérios de D-003 e, se aceita, vira decisão em [DECISIONS.md](DECISIONS.md). Ferramentas de um derivado podem ser promovidas ao Core (ARCHITECTURE.md, seção 9).
- Mudanças incompatíveis neste padrão seguem SemVer de `0.x` com nota em DECISIONS.md (D-026).

## 12. Validação automática

Manifestos de Harness e de ferramenta são validados por dois JSON Schemas (draft 2020-12) com um **validador existente**, sem ferramenta própria, sem CI e sem dependência no repositório (D-033).

| Schema | Valida | Casos de teste |
|---|---|---|
| [schemas/harness.schema.json](schemas/harness.schema.json) | `harness/harness.yaml` (seção 5) | [schemas/fixtures/harness/](schemas/fixtures/harness/) |
| [schemas/tool-contract.schema.json](schemas/tool-contract.schema.json) | `harness/tools/<id>.yaml` ([TOOL_CONTRACTS.md](TOOL_CONTRACTS.md)) | [schemas/fixtures/tool-contract/](schemas/fixtures/tool-contract/) |

As fixtures em `valid/` precisam ser aceitas e as de `invalid/` precisam ser rejeitadas. Cada fixture inválida difere de uma válida em um único ponto, descrito no comentário da primeira linha.

**Validador de referência:** `check-jsonschema` (Apache-2.0, dependências permissivas; licenças conferidas conforme D-023), instalado **fora do repositório**. Qualquer validador compatível com o draft 2020-12 serve.

```bash
python3 -m venv ~/.venvs/harness-validate && ~/.venvs/harness-validate/bin/pip install check-jsonschema
```

**Comando de validação do Core** (na raiz do repositório; termina com código 0 só se tudo estiver correto):

```bash
(
  set -e
  V="${V:-$HOME/.venvs/harness-validate/bin/check-jsonschema}"
  "$V" --check-metaschema schemas/harness.schema.json schemas/tool-contract.schema.json
  "$V" --schemafile schemas/harness.schema.json harness/harness.yaml schemas/fixtures/harness/valid/*.yaml
  "$V" --schemafile schemas/tool-contract.schema.json schemas/fixtures/tool-contract/valid/*.yaml
  for s in harness tool-contract; do
    for f in schemas/fixtures/$s/invalid/*.yaml; do
      if "$V" --schemafile "schemas/$s.schema.json" "$f" >/dev/null 2>&1; then
        echo "ERRO: $f deveria ser rejeitada"; exit 1
      fi
    done
  done
  echo "validação ok"
)
```

**Em um Harness derivado**, valide contra o schema da **mesma referência** declarada em `extends.ref` (cópia local ou URL do arquivo nessa tag ou commit):

```bash
check-jsonschema --schemafile <caminho-ou-URL>/schemas/harness.schema.json harness/harness.yaml
check-jsonschema --schemafile <caminho-ou-URL>/schemas/tool-contract.schema.json harness/tools/*.yaml
```

O que os schemas **não** verificam, por depender de comparar valores entre campos ou de olhar outros arquivos, está listado em [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md), seção 10, e continua sujeito a revisão manual.

---

## Anexo A. Matriz de correspondência: documento de referência → Core

Situação: **Coberto** = o Core já atendia antes da Missão 005; **Complementado** = ajustado na Missão 005 para atender; **Novo** = criado neste padrão; **Fora do estrutural** = só demonstrável com uso real.

| Ref. | Tema | Onde o Core atende | Situação |
|---|---|---|---|
| §1 | Definição de Harness | Este padrão, seção 1; glossário (ARCHITECTURE.md, seção 12) | Complementado |
| §2 | Objetivo | ARCHITECTURE.md, seções 1–2; Mission Standard, seção 1 | Coberto |
| §3 | Princípios 1, 2, 3, 6, 7, 8 e 9 | Mission Standard, seção 1; ARCHITECTURE.md, seções 2, 6.2, 6.3 e 7; D-003 | Coberto |
| §3 | Princípio 4 (correção iterativa) | Mission Standard, seção 8, item 6 | Complementado (D-036) |
| §3 | Princípio 5 (continuidade) | Relatório com estado de continuidade; este padrão, seção 9 | Complementado (D-036) |
| §3 | Princípio 10 (intervenção proporcional) | Mission Standard, seções 3.7 e 8; AGENTS.md | Complementado (D-036) |
| §4.1 | Ferramentas | TOOL_CONTRACTS.md; CAPABILITIES.md; Host Capability Check | Coberto |
| §4.2 | Permissões | Mission Standard, seção 3.4 (mesmas quatro categorias); ARCHITECTURE.md, seção 6; este padrão, seção 7 | Coberto; aplicação técnica no derivado: Novo |
| §4.3 | Critérios de aprovação (no Core: aceitação) | Mission Standard, seções 4–5 | Coberto |
| §4.4 | Critérios de reprovação | Mission Standard, seção 4.1 | Complementado (D-036) |
| §4.5 | Regras e políticas | ARCHITECTURE.md, seção 6; este padrão, seções 4 e 7 | Coberto (universais); Novo (derivado) |
| §4.6 | Procedimentos e métodos | Este padrão, seção 6 (D-032) | Novo |
| §4.7 | Contexto | Mission Standard, seção 3.2 (missão); este padrão, seção 4 (Harness) | Novo (nível do Harness) |
| §4.8 | Resultado esperado | Mission Standard, seções 2–3 | Coberto |
| §4.9 | Ciclo de execução | Mission Standard, seção 8 | Complementado (D-036) |
| §4.10 | Memória e continuidade | Mission Standard, seção 7; D-020; D-035; este padrão, seção 9 | Complementado (D-036) |
| §4.11 | Observabilidade e evidências | Mission Standard, seções 5 e 7 | Complementado (D-036: "não verificado", limitações) |
| §5 | Autonomia e intervenção humana | Mission Standard, seções 3.6, 3.7 e 8; ARCHITECTURE.md, seção 2 | Complementado (D-036) |
| §6 | Independência e portabilidade | ARCHITECTURE.md, seção 7; D-005; D-018; este padrão, seção 8 | Coberto; regra de adaptadores: Novo |
| §7 | Organização no repositório | Este padrão, seção 3 | Novo (com correspondência de nomes) |
| §8 | Estrutura de uma missão | Mission Standard, seções 2.1 e 9 | Complementado (D-036) |
| §9 | Evolução do Harness | D-003; ARCHITECTURE.md, seções 4.2, 4.3 e 11; este padrão, seção 11 | Coberto |
| §10 | Antipadrões | D-002, D-003, D-008; ARCHITECTURE.md, seção 2 | Coberto |
| §11 | Checklist de utilização | Este padrão, seção 10 | Novo |
| §12 | Definição de sucesso | D-030 (Harness derivado real) | Fora do estrutural |
| Final | Princípio final | Mission Standard, seção 1 (autonomia, verificação objetiva) | Coberto |

## Anexo B. Divergências e resolução

| # | Documento de referência | Core (antes) | Resolução |
|---|---|---|---|
| B-1 | §8 inclui critérios de reprovação no mínimo de uma missão | Seção opcional | Core alinhado: seção obrigatória com lista padrão (D-036) |
| B-2 | §7 sugere `instructions/`, `workflows/`, `scripts/`, `policies/`, `evaluation/`, `templates/` | Nomes `procedures/`, `tools/`; regras no `AGENTS.md` | Sem conflito: a própria Ref. §7 declara a estrutura como referência. Correspondência na seção 3 (D-031, D-032, D-034) |
| B-3 | §8 agrupa permissões em "Restrições" | Restrições e Permissões em seções separadas | Refinamento compatível; separação mantida (D-008, D-009) |
| B-4 | §4.3 "critérios de aprovação" | "Critérios de aceitação"; "aprovação" = decisão humana | Terminologia do Core mantida para evitar ambiguidade; correspondência no glossário (ARCHITECTURE.md, seção 12) |
| B-5 | §1 um Harness pode conter scripts e evoluir para serviços | O Core não tem runtime (D-001, D-002) | Sem conflito: D-002 restringe o Core, não os derivados (seção 2, regra 5) |
| B-6 | §5 o agente pode criar ferramentas auxiliares | Nenhuma ferramenta própria do Core agora (D-025) | Sem conflito: D-025 trata das ferramentas do Core; ferramentas auxiliares dentro do escopo de uma missão são permitidas, e a promoção ao Core segue D-003 |
| B-7 | §4.10 estado, pendências e retomada sempre preservados | Só missões persistidas, "quando justificar" (D-020) | Complementado: estado de continuidade obrigatório no relatório (D-036); persistir tarefas cotidianas continua opcional |
| B-8 | §4.2 regras críticas aplicadas tecnicamente | O Core não aplica nada sozinho (D-009) | Sem conflito: a aplicação é do host e das ferramentas; o derivado declara o mecanismo (seção 7) |
| B-9 | Documento designado como referência central | Autoridade não definida | Resolvida por D-031: referência conceitual, sem sobrepor decisões aprovadas |
