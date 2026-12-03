# Harness-Core

Fundação leve, modular e agnóstica de agente/ambiente que amplia o que agentes de IA conseguem realizar. Ela entrega padrões de missão, contratos de ferramentas, um catálogo de capacidades e orientações operacionais.

O Harness Core **não** é um agente, runtime ou orquestrador: o agente continua dono do próprio raciocínio, e o ambiente hospedeiro continua fornecendo execução, contexto e aprovação.

> Status: especificação v0.1 em revisão. Ainda não há implementação.

| Documento | Conteúdo |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Responsabilidades, limites, camadas, relação com Functional/Project Harnesses e Aria, matriz dos 12 componentes |
| [CAPABILITIES.md](CAPABILITIES.md) | Catálogo de capacidades (nativas, integrações, ferramentas opcionais) e o Host Capability Check |
| [MISSION_STANDARD.md](MISSION_STANDARD.md) | Padrão de missões, critérios de aceitação, evidências e relatório |
| [TOOL_CONTRACTS.md](TOOL_CONTRACTS.md) | Manifesto de ferramentas, interfaces (CLI/MCP/HTTP), envelope de resultado e erros |
| [DECISIONS.md](DECISIONS.md) | Decisões arquiteturais, alternativas e questões abertas |
