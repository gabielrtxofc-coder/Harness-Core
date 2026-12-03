# Harness-Core

Fundação leve, modular e agnóstica de agente/ambiente que amplia o que agentes de IA conseguem realizar. Ela entrega padrões de missão, contratos de ferramentas, um catálogo de capacidades e orientações de segurança e qualidade.

O Harness Core **não** é um agente, runtime, orquestrador ou ambiente de execução: o agente continua dono do próprio raciocínio, e o ambiente hospedeiro continua fornecendo terminal, arquivos, contexto, sandbox e aprovação. Ferramentas próprias só são criadas quando há uma necessidade concreta.

> **Status:** Fase 3 concluída e aceita: fundação universal para criar Harnesses especializados de qualquer domínio (D-029), auditada na [MISSION-006](harness/reports/MISSION-006-final-acceptance-report.md). Próxima fase: Integração. Decisões D-001 a D-036 aceitas. Os padrões estão em `0.x` até cumprirem o critério de D-030 (a Fase 3 **não** é a `1.0`). Não há implementação de runtime no Core.
>
> **Versão:** Harness Core `0.1.0` ([harness/harness.yaml](harness/harness.yaml)), com `harness-standard/0.1`, `mission-standard/0.2` e `tool-contract/0.1`. Ainda **não há tag** de lançamento: Harnesses derivados fixam `extends.ref` no hash do commit publicado, registrado no [relatório da MISSION-006](harness/reports/MISSION-006-final-acceptance-report.md), seção Registro de publicação.

**Agentes:** comecem por [AGENTS.md](AGENTS.md).

| Documento | Conteúdo |
|---|---|
| [AGENTS.md](AGENTS.md) | Ponto de entrada e índice operacional para agentes |
| [HARNESS_STANDARD.md](HARNESS_STANDARD.md) | Padrão operacional para criar Harnesses derivados: estrutura, manifesto, procedimentos, conformidade |
| [templates/](templates/) | Templates para criar um Harness derivado (ponto de entrada, manifesto, procedimento, ferramenta, missão, relatório) |
| [schemas/](schemas/) | JSON Schemas dos manifestos de Harness e de ferramenta, com casos de teste |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Responsabilidades, limites, camadas, relação com Functional/Project Harnesses e Aria, matriz dos 12 componentes |
| [CAPABILITIES.md](CAPABILITIES.md) | Catálogo de capacidades (nativas, integrações, ferramentas opcionais candidatas) e o Host Capability Check |
| [MISSION_STANDARD.md](MISSION_STANDARD.md) | Padrão de missões e relatórios, evidências e convenção `harness/missions/` · `harness/reports/` |
| [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md) | Manifesto de ferramentas, interfaces (CLI/MCP/HTTP/biblioteca), envelope de resultado e erros |
| [DECISIONS.md](DECISIONS.md) | **Fonte oficial** das decisões, com alternativas e histórico |
| [research/PADRAO_PARA_CRIACAO_DE_HARNESSES.md](research/PADRAO_PARA_CRIACAO_DE_HARNESSES.md) | Documento de referência (cópia literal): fundamentação conceitual, sem autoridade normativa sobre as decisões do Core |
| [research/phase-1-deepseek-harness-audit.md](research/phase-1-deepseek-harness-audit.md) | Auditoria do DeepSeek Harness (reconstruída; histórica, não normativa) |

## Licença

[MIT](LICENSE) para o conteúdo próprio deste repositório. A licença não altera as licenças de materiais ou dependências de terceiros.
