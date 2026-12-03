# AGENTS.md — <Nome do Harness>

<!--
Template de ponto de entrada de um Harness derivado (HARNESS_STANDARD.md, seção 4).
Copie para a raiz do repositório do Harness e substitua os marcadores <…>.
Este arquivo é um índice curto, não um manual: aponte para as fontes oficiais em vez de copiá-las.
Omita seções que não se aplicam; se a ausência puder confundir, deixe uma linha com a justificativa.
Remova este comentário depois de preencher.
-->

## Identidade e escopo

- **O que é:** <propósito do Harness em uma ou duas frases>.
- **Tipo e origem:** `<functional | project>`, derivado de `<id do pai>` em `<tag ou commit>` (ver [harness/harness.yaml](harness/harness.yaml)).
- **Não faz:** <o que está fora do escopo deste Harness>.

Este Harness herda do pai os padrões de missão e de ferramentas, os níveis de risco e as orientações de segurança, qualidade e evidência. Ele pode endurecer essas regras, nunca afrouxá-las.

## Contexto

| Precisa de... | Fonte | Natureza |
|---|---|---|
| Propósito e problema que resolve | <link> | <fato verificado \| decisão \| hipótese> |
| Arquitetura e componentes principais | <link> | <…> |
| Estado real e funcionalidades existentes | <link> | <…> |
| Decisões vigentes e justificativas | <link para o registro de decisões> | Decisão |
| Terminologia do domínio | <link para o glossário> | <…> |
| Problemas conhecidos, riscos e limitações | <link> | <…> |

## Regras e prioridade

1. Regras do pai, por referência: <link para as orientações do pai>.
2. Regras endurecidas deste Harness, em ordem de prioridade:

| Regra | Aplicação |
|---|---|
| <regra crítica> | <mecanismo técnico que a aplica (sandbox, aprovação do host, escopo de credencial, proteção de branch, limite em ferramenta própria) \| só textual> |

Em caso de conflito, vale a restrição mais forte.

## Ferramentas

- **Necessárias:** <capacidades exigidas>. Verifique a disponibilidade no host antes de usar.
- **Manifestos:** [harness/tools/](harness/tools/) <ou "nenhuma ferramenta além do host">.
- **Se faltar algo:** <alternativa, ou reportar o bloqueio>.

## Procedimentos

| Procedimento | Quando usar |
|---|---|
| [<id>](harness/procedures/<id>.md) | <situação> |

## Verificação

- **Como verificar:** <comandos, validadores ou observações e como interpretar falhas>.
- **Critérios de reprovação do domínio** (além da lista padrão do padrão de missões): <critérios>.

## Estado atual e retomada

- **Estado atual:** <onde está, ex.: relatório mais recente em `harness/reports/`>.
- **Como retomar:** <passos mínimos para um agente novo continuar o trabalho>.

## Quando parar

Além das condições de parada do padrão de missões: <condições próprias do domínio>.
