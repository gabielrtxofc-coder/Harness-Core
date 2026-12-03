# Padrão para criação de Harnesses

> **Propósito:** estabelecer um padrão reutilizável para projetar, construir, avaliar e evoluir Harnesses que permitam a agentes de IA executar trabalhos complexos com autonomia, qualidade, segurança e continuidade.
>
> **Princípio central:** um Harness deve capacitar o agente a alcançar um objetivo, não obrigá-lo a seguir uma lista interminável de microtarefas nem exigir que uma pessoa conduza cada decisão.

---

## 1. Definição

Um **Harness é um sistema operacional de trabalho para agentes de IA**. Ele reúne contexto, ferramentas, permissões, instruções, procedimentos, critérios de qualidade, mecanismos de avaliação, memória e observabilidade para que agentes consigam executar objetivos complexos, verificar os próprios resultados e corrigir falhas com o mínimo de intervenção humana necessário.

Uma instrução comum diz ao agente o que fazer. Um Harness fornece as condições, os recursos e os mecanismos de verificação para que ele consiga executar o trabalho de forma autônoma.

O Harness não é necessariamente um software independente. Ele pode morar dentro do repositório do projeto que pretende desenvolver ou operar, por meio de arquivos de instrução, configurações, scripts, ferramentas, testes e outros recursos versionados. Quando necessário, partes dele podem evoluir para serviços ou aplicações independentes.

## 2. Objetivo

O objetivo de um Harness é permitir que um agente compatível receba uma missão, compreenda o resultado esperado, descubra como alcançá-lo, execute o trabalho, avalie o que produziu, corrija problemas e entregue evidências de conclusão.

O Harness deve reduzir a necessidade de supervisão operacional contínua. Pessoas continuam responsáveis por definir objetivos, estabelecer limites, aprovar ações de alto impacto e resolver situações que realmente exigem julgamento humano. Não devem precisar administrar cada pequena etapa técnica.

## 3. Princípios fundamentais

Todo Harness deve seguir estes princípios:

1. **Orientado a resultados:** definir com clareza o resultado e as condições de conclusão. Não confundir progresso com quantidade de tarefas ou documentos produzidos.
2. **Autonomia com limites:** permitir que o agente escolha como executar a missão dentro de permissões, políticas e critérios explícitos.
3. **Verificação objetiva:** preferir testes, comandos, validações e evidências reproduzíveis a afirmações do próprio agente de que o trabalho está correto.
4. **Correção iterativa:** quando uma verificação falhar, o agente deve investigar, corrigir e verificar novamente, desde que permaneça dentro do escopo e das permissões.
5. **Continuidade entre sessões:** decisões, estado do trabalho e conhecimento operacional importante devem ser preservados fora da memória temporária de uma sessão.
6. **Independência de agente:** sempre que viável, o Harness deve ser utilizável por diferentes agentes e modelos, sem depender de um fornecedor ou sessão específica.
7. **Segurança aplicada:** permissões e restrições críticas devem ser impostas pelo ambiente e pelas ferramentas, não apenas descritas em texto.
8. **Simplicidade evolutiva:** começar com o menor conjunto de mecanismos que permita trabalhar bem. Adicionar complexidade quando problemas reais demonstrarem sua necessidade.
9. **Transparência:** registrar o que foi feito, o que falhou, quais decisões foram tomadas e quais evidências sustentam a entrega.
10. **Intervenção humana proporcional:** interromper para pedir autorização quando houver risco, ambiguidade material, falta de permissão ou mudança de escopo; não pedir confirmação para decisões rotineiras que estejam dentro das regras.

## 4. Componentes de um Harness

Um Harness deve considerar os componentes a seguir. Nem todo projeto precisará da mesma quantidade de implementação em cada componente, mas a necessidade de cada um deve ser avaliada explicitamente.

### 4.1. Ferramentas

Definem **o que o agente consegue utilizar para trabalhar**.

Exemplos:
- Terminal e execução de comandos.
- Leitura e edição de arquivos.
- Acesso ao repositório e controle de versão.
- Compiladores, runtimes e gerenciadores de dependências.
- Testes, linters, formatadores e verificadores estáticos.
- APIs, bancos de dados, serviços e ferramentas externas autorizadas.
- Ferramentas específicas do domínio do projeto.

As ferramentas disponíveis devem ser descritas com seus usos, entradas, saídas, limitações e requisitos de acesso. O Harness não deve presumir que todos os agentes possuem as mesmas ferramentas: deve explicar o que é necessário e como detectar indisponibilidades.

### 4.2. Permissões

Definem **quais ações o agente está autorizado a executar**.

As permissões devem distinguir, quando aplicável:
- Ações rotineiras permitidas sem confirmação.
- Ações permitidas com limites ou condições.
- Ações que exigem aprovação humana explícita.
- Ações proibidas.

Exemplos de operações que podem exigir aprovação: excluir dados persistentes, alterar produção, publicar conteúdo, gastar dinheiro, revelar segredos, modificar credenciais, mudar permissões de usuários ou ampliar significativamente o escopo.

Permissões importantes devem ser aplicadas tecnicamente por sandbox, sistema operacional, credenciais, escopos de API, proteções de branch ou mecanismos equivalentes. Uma regra escrita não substitui uma barreira técnica.

### 4.3. Critérios de aprovação

Definem **como saber se o trabalho está correto e concluído**.

Sempre que possível, devem ser objetivos, mensuráveis e executáveis. Exemplos:
- Testes especificados passam.
- Build ou execução termina sem erros relevantes.
- Contratos e interfaces esperados são respeitados.
- Requisitos funcionais demonstrados por testes ou evidências.
- Documentação necessária atualizada.
- Alterações entregues no local e formato esperados.

Cada missão deve ter critérios de aceitação adequados ao seu resultado. Não exigir verificações sem relação com o risco ou com o objetivo.

### 4.4. Critérios de reprovação

Definem **o que torna o resultado inaceitável**, mesmo que parte do trabalho pareça funcionar.

Exemplos:
- Testes críticos falhando.
- Perda ou corrupção de dados.
- Quebra de compatibilidade exigida.
- Vulnerabilidades ou exposição de segredos.
- Comportamento fora do escopo autorizado.
- Ausência das evidências exigidas.
- Regressões relevantes não investigadas.

O Harness deve orientar o agente a tratar uma reprovação como sinal para investigar e corrigir, não para ocultar, contornar ou declarar sucesso prematuramente.

### 4.5. Regras e políticas

Definem **o que o agente deve, pode e não pode fazer**.

Devem incluir, conforme o projeto:
- Princípios arquiteturais que precisam ser preservados.
- Padrões de código e organização.
- Regras de segurança e privacidade.
- Restrições de dependências, serviços e custos.
- Compatibilidade e plataformas suportadas.
- Regras de versionamento, branches, commits e revisão.
- Limites de escopo e condições para solicitar autorização.

As regras devem ser claras, priorizadas e livres de contradições. Regras críticas devem ser curtas e fáceis de localizar.

### 4.6. Procedimentos e métodos

Definem **como executar trabalhos recorrentes ou operações delicadas**.

Podem incluir:
- Como preparar o ambiente.
- Como iniciar o projeto.
- Como executar testes e diagnósticos.
- Como investigar falhas.
- Como modificar componentes sensíveis.
- Como migrar dados ou estruturas.
- Como produzir e validar entregáveis.
- Como recuperar de erros conhecidos.

Procedimentos são referências práticas, não roteiros rígidos para toda missão. O agente deve poder escolher o caminho mais adequado quando houver alternativas seguras e compatíveis com as regras.

### 4.7. Contexto

Define **o que o agente precisa conhecer para tomar boas decisões**.

Deve fornecer, na medida necessária:
- Propósito do projeto e problema que resolve.
- Arquitetura atual e principais componentes.
- Estado real do repositório e funcionalidades existentes.
- Decisões já tomadas e suas justificativas.
- Restrições técnicas e operacionais.
- Terminologia e conceitos específicos do domínio.
- Problemas conhecidos, riscos e limitações.

O contexto deve distinguir fatos verificados, decisões vigentes, hipóteses e itens ainda não investigados. Evitar documentação duplicada ou desatualizada que concorra com a fonte oficial.

### 4.8. Resultado esperado

Define **o que precisa existir ao final da missão**.

Uma missão deve descrever:
- O objetivo e o motivo do trabalho.
- O comportamento ou artefato esperado.
- O escopo incluído e, quando necessário, o que está excluído.
- As condições de aceitação.
- As evidências e o formato de entrega.

O resultado deve ser suficientemente claro para avaliar o sucesso, mas não precisa antecipar cada decisão de implementação. O agente deve ter liberdade para descobrir e escolher os meios.

### 4.9. Ciclo de execução

Define **como o agente planeja, executa, verifica e conclui o trabalho**.

O ciclo recomendado é:

1. Compreender a missão, o contexto, os limites e os critérios de aceitação.
2. Inspecionar o estado real do projeto antes de alterar qualquer coisa.
3. Identificar informações ausentes, riscos e dependências relevantes.
4. Escolher uma abordagem compatível com o objetivo e as regras.
5. Implementar o resultado, mantendo o trabalho dentro do escopo.
6. Executar verificações proporcionais ao risco e ao tipo de alteração.
7. Investigar falhas, corrigir o que estiver ao seu alcance e repetir as verificações.
8. Avaliar todos os critérios de aceitação e reprovação.
9. Entregar o resultado com evidências, limitações conhecidas e estado de continuidade.

O agente não deve considerar uma tarefa concluída apenas porque terminou de editar arquivos. Conclusão depende dos critérios e das evidências definidos.

### 4.10. Memória e continuidade

Definem **como preservar conhecimento e progresso entre sessões**.

A continuidade não deve depender exclusivamente da memória interna de um modelo ou agente. O repositório ou outro armazenamento persistente deve registrar informações essenciais, como:
- Estado atual do projeto.
- Decisões arquiteturais vigentes.
- Trabalho concluído e trabalho pendente.
- Problemas conhecidos e tentativas já realizadas.
- Como retomar a execução.
- Alterações ainda não integradas ou que exigem atenção.

Um agente novo deve conseguir compreender a situação consultando fontes persistentes, sem precisar reconstruir toda a história da conversa. Registros devem ser atualizados quando o estado mudar e não devem virar diários extensos sem utilidade operacional.

### 4.11. Observabilidade e evidências

Definem **como entender o que o agente fez e verificar os resultados**.

Conforme o projeto, registrar:
- Comandos relevantes executados e seus resultados.
- Testes e verificações realizados.
- Falhas encontradas e como foram tratadas.
- Decisões significativas e suas justificativas.
- Arquivos, commits, artefatos ou entregas produzidos.
- Critérios aprovados, reprovados ou não verificados.
- Limitações que permaneceram.

A entrega deve permitir que outra pessoa ou outro agente confira o resultado sem depender apenas da palavra do agente que o produziu.

---

## 5. Autonomia e intervenção humana

O Harness deve dar liberdade real ao agente para decidir **como** alcançar o objetivo, dentro dos limites estabelecidos.

### O agente deve, em geral, poder:
- Investigar o projeto e consultar fontes relevantes.
- Escolher entre abordagens técnicas compatíveis com os requisitos.
- Implementar e reorganizar código dentro do escopo.
- Criar testes e ferramentas auxiliares necessárias.
- Executar verificações, diagnósticos e correções.
- Atualizar documentação afetada pelo trabalho.
- Dividir internamente uma missão complexa em etapas, sem transformar cada etapa em uma solicitação de aprovação humana.
- Continuar o ciclo de correção enquanto houver progresso seguro e viável.

### O agente deve interromper e solicitar decisão humana quando:
- Uma ação ultrapassar as permissões concedidas.
- Houver risco material de perda de dados, impacto em produção, gasto externo ou exposição de informações.
- Duas instruções vigentes entrarem em conflito e não houver regra de prioridade suficiente para resolvê-lo.
- A missão exigir mudança significativa de escopo, objetivo ou compromisso externo.
- Uma decisão irreversível ou de alto impacto não estiver autorizada.
- Faltar acesso, credencial ou informação que não possa ser obtida de forma segura.
- Depois de tentativas razoáveis, permanecer bloqueado sem caminho seguro de recuperação.

O agente não deve pedir confirmação para cada decisão técnica rotineira quando a escolha estiver coberta pelo objetivo, contexto, regras e permissões.

## 6. Independência de agente e portabilidade

Sempre que possível, o Harness deve ser **agnóstico ao agente e orientado ao resultado**.

Isso significa:
- Não depender da memória de uma sessão específica.
- Não pressupor que um único modelo será utilizado.
- Manter instruções em formatos amplamente legíveis, como Markdown, quando adequado.
- Documentar ferramentas e dependências sem assumir que todos os ambientes as possuem.
- Separar instruções gerais do projeto de configurações específicas de cada plataforma.
- Oferecer uma forma clara para um agente novo descobrir o contexto, as ferramentas disponíveis, os critérios e o estado atual.

Agentes diferentes podem exigir adaptadores ou instruções específicas. Essas adaptações não devem alterar silenciosamente o objetivo, os critérios de qualidade ou as políticas centrais do Harness.

A portabilidade não significa que o GitHub, por si só, forneça execução, credenciais ou permissões. Cada agente ainda precisa de um ambiente de execução compatível e dos acessos necessários.

## 7. Organização dentro de um repositório

Um Harness pode ser versionado junto ao projeto que desenvolve ou opera. Uma estrutura possível é:

```text
projeto/
├── AGENTS.md                  # ponto de entrada e instruções gerais para agentes
├── harness/
│   ├── instructions/          # orientações operacionais e contexto
│   ├── workflows/             # procedimentos de trabalhos recorrentes
│   ├── scripts/               # ferramentas e automações
│   ├── policies/              # regras, limites e permissões documentadas
│   ├── evaluation/            # critérios, verificações e avaliações
│   └── templates/             # modelos de missão e entrega
├── src/                       # código do produto
├── tests/                     # testes do produto e, quando adequado, do Harness
└── docs/                      # documentação oficial do projeto
```

Esta estrutura é apenas uma referência. Não se deve criar diretórios ou documentos sem necessidade concreta. A organização deve respeitar as convenções do repositório e dos agentes que serão utilizados.

O ponto de entrada deve explicar ao agente onde encontrar as informações necessárias, quais comandos usar para começar e quais regras têm prioridade.

## 8. Como estruturar uma missão

Uma missão entregue ao Harness deve conter, no mínimo:

```markdown
# Missão: [nome]

## Objetivo
[O resultado que precisa ser alcançado e por que ele importa.]

## Resultado esperado
[Comportamento, funcionalidade ou artefato que deverá existir ao final.]

## Escopo
[O que está incluído e eventuais limites relevantes.]

## Contexto específico
[Informações que não estejam facilmente disponíveis na documentação geral.]

## Restrições
[Regras, permissões, compatibilidade, segurança e limites aplicáveis.]

## Critérios de aceitação
- [Verificação objetiva 1]
- [Verificação objetiva 2]

## Critérios de reprovação
- [Condição que torna a entrega inaceitável.]

## Evidências e entrega
[Quais testes, arquivos, relatórios, commits ou demonstrações devem ser apresentados.]
```

A missão deve definir o destino, não prescrever cada movimento. O agente pode elaborar seu próprio plano de execução e ajustá-lo diante de descobertas, desde que preserve o objetivo e respeite os limites.

## 9. Evolução do próprio Harness

O Harness deve evoluir junto com o uso real.

Quando surgir um problema recorrente, uma falha de coordenação, uma ambiguidade ou uma dificuldade de validação, avaliar se uma melhoria no Harness resolveria a causa.

Exemplos de melhorias justificadas:
- Uma ferramenta necessária que ainda não está disponível.
- Um teste automático para evitar uma regressão recorrente.
- Uma regra que esclareça uma ambiguidade observada.
- Melhor registro de estado para facilitar a retomada entre sessões.
- Um procedimento de recuperação para uma falha comum.

Não criar componentes preventivamente apenas porque parecem sofisticados. Não transformar cada risco hipotético em um documento, agente, serviço ou fluxo de aprovação adicional.

**A experiência real de trabalho deve orientar a evolução do Harness.**

## 10. Antipadrões a evitar

Um Harness não deve se transformar em:
- Uma coleção gigantesca de documentos que o agente não consegue usar na prática.
- Um roteiro rígido que exige aprovação humana para cada microdecisão.
- Uma camada de burocracia maior que o trabalho que deveria facilitar.
- Uma lista de testes sem relação com o objetivo ou com o risco.
- Um conjunto de regras contraditórias ou duplicadas.
- Um sistema que considera sucesso apenas porque o agente declarou que terminou.
- Uma estrutura presa à memória, identidade ou sessão de um único agente.
- Uma infraestrutura complexa construída antes de existir necessidade demonstrada.
- Um mecanismo que permite ao agente alterar ou ignorar os próprios limites de segurança.

O Harness existe para acelerar e tornar confiável a execução do trabalho, não para substituí-la por planejamento interminável.

## 11. Checklist para considerar um Harness utilizável

Antes de confiar uma missão relevante ao Harness, verificar:

- [ ] O objetivo e o resultado esperado estão claros.
- [ ] O agente sabe onde encontrar o contexto atualizado.
- [ ] As ferramentas necessárias estão disponíveis ou suas limitações estão documentadas.
- [ ] Permissões e ações que exigem aprovação estão claras e, quando críticas, tecnicamente aplicadas.
- [ ] As regras relevantes são consistentes e têm prioridade definida.
- [ ] Existem critérios verificáveis de aprovação e reprovação.
- [ ] O agente sabe como executar as verificações e interpretar falhas.
- [ ] O agente pode corrigir problemas sem pedir autorização para cada etapa rotineira.
- [ ] Existem condições claras para interromper e chamar uma pessoa.
- [ ] O estado e as decisões importantes podem ser recuperados em uma nova sessão.
- [ ] A entrega exige evidências, não apenas uma declaração de conclusão.
- [ ] O Harness pode ser compreendido e utilizado por outro agente compatível.
- [ ] A estrutura é proporcional à complexidade real do projeto.

Este checklist não deve virar uma barreira burocrática. Itens não aplicáveis podem ser marcados como tais, com justificativa proporcional.

## 12. Definição de sucesso

Um Harness está cumprindo seu propósito quando um agente compatível consegue:

1. Compreender uma missão e o resultado esperado.
2. Encontrar o contexto e as decisões relevantes.
3. Descobrir e utilizar as ferramentas necessárias.
4. Trabalhar com autonomia dentro dos limites autorizados.
5. Verificar objetivamente o próprio trabalho.
6. Corrigir falhas sem depender de condução humana contínua.
7. Reconhecer quando precisa de autorização ou ajuda humana.
8. Entregar o resultado com evidências e deixar o estado preparado para continuidade.

A medida principal não é a quantidade de arquivos, regras, agentes ou automações. É a capacidade de produzir resultados corretos, verificáveis e seguros com menos intervenção humana desnecessária.

---

## Princípio final

> **Não construímos um Harness para ensinar o agente a seguir uma lista interminável de tarefas. Construímos um Harness para capacitá-lo a alcançar um objetivo.**
>
> O Harness deve fornecer autonomia, não burocracia; critérios claros, não microgerenciamento; continuidade, não dependência de uma sessão; e evidências, não promessas.
>
> Começar pequeno, trabalhar de verdade, aprender com problemas reais e evoluir conforme a necessidade.
