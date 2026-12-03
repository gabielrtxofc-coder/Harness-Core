# Harness-Core

Fundação leve, modular e agnóstica de agente/ambiente que amplia o que agentes de IA conseguem realizar. Ela entrega padrões de missão, contratos de ferramentas, um catálogo de capacidades e orientações de segurança e qualidade.

O Harness Core **não** é um agente, runtime, orquestrador ou ambiente de execução: o agente continua dono do próprio raciocínio, e o ambiente hospedeiro continua fornecendo terminal, arquivos, contexto, sandbox e aprovação. Ferramentas próprias só são criadas quando há uma necessidade concreta.

> **Status:** arquitetura e decisões consolidadas (D-001 a D-028, aceitas). Os padrões estão em `0.x` até serem validados pelo **Engineering Harness**, o próximo projeto recomendado (D-019). Não há implementação no Core.

**Agentes:** comecem por [AGENTS.md](AGENTS.md).

| Documento | Conteúdo |
|---|---|
| [AGENTS.md](AGENTS.md) | Ponto de entrada e índice operacional para agentes |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Responsabilidades, limites, camadas, relação com Functional/Project Harnesses e Aria, matriz dos 12 componentes |
| [CAPABILITIES.md](CAPABILITIES.md) | Catálogo de capacidades (nativas, integrações, ferramentas opcionais candidatas) e o Host Capability Check |
| [MISSION_STANDARD.md](MISSION_STANDARD.md) | Padrão de missões e relatórios, evidências e convenção `harness/missions/` · `harness/reports/` |
| [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md) | Manifesto de ferramentas, interfaces (CLI/MCP/HTTP/biblioteca), envelope de resultado e erros |
| [DECISIONS.md](DECISIONS.md) | **Fonte oficial** das decisões, com alternativas e histórico |
| [research/phase-1-deepseek-harness-audit.md](research/phase-1-deepseek-harness-audit.md) | Auditoria do DeepSeek Harness (reconstruída; histórica, não normativa) |

## Licença

[MIT](LICENSE) para o conteúdo próprio deste repositório. A licença não altera as licenças de materiais ou dependências de terceiros.
