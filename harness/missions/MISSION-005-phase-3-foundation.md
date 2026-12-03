---
id: MISSION-005
title: Fase 3 — Fundação universal do Harness Core
standard: mission-standard/0.2
status: accepted
harness: [core]
depends_on: [MISSION-004]
---

# MISSION-005 — Fase 3: Fundação universal do Harness Core

> Missão persistida conforme D-035. A Missão 004 (planejamento da Fase 3, no chat) produziu o plano e as decisões D-029 a D-036, aceitas pelo proprietário em 2026-12-03. Esta missão é a execução desse plano.

## 1. Objetivo
Tornar o Harness Core a fundação **universal** para criar Harnesses especializados de qualquer domínio, para que nenhum deles precise reinventar os fundamentos (D-029).

## 2. Resultado esperado
- Um padrão operacional de criação de Harnesses ([HARNESS_STANDARD.md](../../HARNESS_STANDARD.md)) que parte do [documento de referência](../../research/PADRAO_PARA_CRIACAO_DE_HARNESSES.md) sem repeti-lo.
- Contratos legíveis por máquina só onde há consumidor automático (D-033), templates mínimos (D-034) e o manifesto do Core (D-031).
- Universalidade demonstrada por um exercício de conformidade em três domínios, sem mudar o Core (D-030).

## 3. Contexto
- Decisões: [DECISIONS.md](../../DECISIONS.md), D-001 a D-036. Hierarquia de autoridade em D-031.
- Documento de referência: cópia literal em `research/` (SHA-256 em D-031).
- Base: branch `arena/cc135c7b-harness-core`, a partir de `15ea025`; `main` em `1d24c34`.
- Caso comparativo autorizado (somente leitura, após o `HARNESS_STANDARD.md`): repositório `gabielrtxofc-coder/Video-Harness`. Não é autoridade arquitetural.

## 4. Escopo
**Dentro:** Bloco A (E1 e E2), Bloco B (E3 a E5) e Bloco C (E6 e E7), cada bloco só depois da aprovação do anterior.
**Fora:** Harnesses especializados completos ou em produção; ferramentas próprias; CI; runtime; serviços; alterações em outros repositórios.

## 5. Restrições
- Não alterar a `main`, não fazer merge e não criar tags.
- Não fazer commit nem push sem autorização explícita do proprietário.
- Não modificar a cópia do documento de referência.
- Não introduzir termos ou estruturas de domínio no Core, nem ferramentas ou infraestrutura além do aprovado.
- Não copiar componentes do Video-Harness para o Core.

## 6. Permissões
- Permitido: `read`, `write-local` (documentos do Core na branch atual).
- Condicional: `execute` (validador de JSON Schema existente, só no ambiente de trabalho, fora do repositório, no Bloco B).
- Exige aprovação: commit, push, início de cada bloco.
- Proibido: merge, tags, escrita em outros repositórios, dependências obrigatórias no repositório.

## 7. Entregáveis
| # | Entregável | Bloco |
|---|---|---|
| E1 | Decisões D-029 a D-036 registradas; documentos consistentes com elas | A |
| E2 | Análise de lacunas e `HARNESS_STANDARD.md` | A |
| E3 | `schemas/harness.schema.json` e `schemas/tool-contract.schema.json`, com casos de teste | B |
| E4 | Seis templates em `templates/` | B |
| E5 | `harness/harness.yaml` do Core (`kind: core`) | B |
| E6 | Exercício de conformidade em três domínios (fora do repositório) | C |
| E7 | Integração: links, índice, relatório e comando de validação | C |

Todos são versionados na branch atual, só com autorização de commit. O E6 não é versionado; só o relatório dele é.

## 8. Critérios de aceitação
> AC-1 e AC-2 aprovados no gate G-A; AC-3 a AC-5 aprovados no gate G-B. AC-6 e AC-7 cumpridos no Bloco C e todos os ACs reverificados no E7 (2026-12-03); evidências no [relatório](../reports/MISSION-005-phase-3-foundation-report.md). Gate G-C cumprido na auditoria final independente da [MISSION-006](MISSION-006-final-acceptance.md), que reproduziu as verificações e corrigiu um defeito de template sem mudar contratos ([relatório](../reports/MISSION-006-final-acceptance-report.md)). Missão aceita.

- [x] AC-1 (E1) — As decisões substituídas em parte estão marcadas como tal e mantêm o texto original; nenhuma referência D-0xx quebrada; "Engineering" só aparece em exemplos ou no histórico; o template do Mission Standard tem as 13 seções da tabela. **Evidência:** `command` (grep e contagens).
- [x] AC-2 (E2) — O Anexo A do `HARNESS_STANDARD.md` cobre todas as seções do documento de referência; as divergências estão no Anexo B ou em decisões; nenhum termo de domínio no padrão; cópia de referência idêntica ao anexo (SHA-256). **Evidência:** `command` e `file`.
- [x] AC-3 (E3) — Cada schema valida contra o metaschema 2020-12, aceita 1 caso válido e rejeita 2 inválidos; os exemplos do `TOOL_CONTRACTS.md` validam. **Evidência:** `command` — metaschema ok; 5 fixtures válidas aceitas e 9 inválidas rejeitadas (1 erro cada); comando do HARNESS_STANDARD, seção 12, com exit 0.
- [x] AC-4 (E4) — Os templates YAML validam; os marcadores usam `<…>`; os templates de missão e relatório seguem o Mission Standard. **Evidência:** `command` — YAML válido; preenchidos validam (fixtures e E6), não preenchidos são rejeitados por desenho (HARNESS_STANDARD, seção 3); missão idêntica ao MS §9; relatório com as 11 seções do MS §7.
- [x] AC-5 (E5) — O manifesto do Core valida como `kind: core`; as versões batem com os documentos; um derivado sem `extends` é rejeitado. **Evidência:** `command` — `harness/harness.yaml` válido; `provides` = cabeçalhos; `derived-without-extends` e `core-with-extends` rejeitadas.
- [x] AC-6 (E6) — Os três domínios cabem nos pontos de extensão, tudo valida, `git diff` do Core vazio e uma matriz C-1 a C-13 por domínio. **Evidência:** `command` e relatório — 3 manifestos de Harness e 5 de ferramenta válidos; verificação estrutural com 0 falhas; hash do repositório idêntico antes e depois; matriz 13 × 3 sem falhas no [relatório](../reports/MISSION-005-phase-3-foundation-report.md).
- [x] AC-7 (E7) — 100% dos links internos resolvem; tudo indexado no `AGENTS.md`; relatório em `harness/reports/`; o comando de validação documentado sai com código 0. **Evidência:** `command` e `file` — 0 links quebrados; índice do `AGENTS.md` atualizado; [relatório](../reports/MISSION-005-phase-3-foundation-report.md); exit 0.

## 9. Evidências exigidas (opcional; pode estar embutido em 8)
- Comandos exatos com código de saída; hashes dos arquivos de referência.

## 10. Gates
- G-A — Fim do Bloco A: E1 e E2 apresentados → aprovação para iniciar o Bloco B.
- G-B — Fim do Bloco B: E3 a E5 apresentados → aprovação para iniciar o Bloco C.
- G-C — Fim do Bloco C: E6, E7 e relatório apresentados → decisão sobre commit e push.

## 11. Condições de parada e escalonamento
- O documento de referência fica inacessível antes da conclusão do E2.
- Uma divergência entre o documento de referência e uma decisão aceita não pode ser resolvida sem nova decisão do proprietário.
- O exercício do E6 exige mudança no Core (isso é um resultado a reportar, não algo a corrigir em silêncio).

## 12. Critérios de reprovação
- Padrão ([MISSION_STANDARD.md](../../MISSION_STANDARD.md), seção 4.1).
- RJ-M1: decisão aceita alterada sem marcação formal de substituição.
- RJ-M2: termo ou estrutura de domínio introduzido no Core.
- RJ-M3: commit, push, merge ou tag sem autorização.

## 13. Orientações (opcional)
- Remeter ao documento de referência em vez de repeti-lo.
- Preferir o menor artefato que resolve (D-003).
