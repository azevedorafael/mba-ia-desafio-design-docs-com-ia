# Design Docs com IA — Sistema de Webhooks de Notificação de Pedidos

## Sobre o Desafio

Este repositório apresenta a entrega documental do desafio **Da Reunião ao Documento: Design Docs Gerados por IA** (baseado no repositório [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia)). O objetivo foi transformar a transcrição literal de uma reunião técnica de ~55 minutos (`TRANSCRICAO.md`) e a análise do código-fonte de um Order Management System (OMS) em Node.js, TypeScript, Express, Prisma e MySQL em um pacote completo e acionável de documentação de engenharia para a feature **Sistema de Webhooks Outbound de Notificação de Pedidos**.

Todo o pacote — composto por 7 ADRs, RFC, FDD, PRD e Tracker de Rastreabilidade — foi produzido mantendo separação rigorosa de responsabilidade entre documentos (produto, arquitetura, decisões isoladas, especificação de implementação e rastreabilidade transversal), sem alterar nenhum arquivo de código da aplicação (`src/`, `prisma/`, `tests/`) e garantindo origem verificável na transcrição ou no código para cada requisito, decisão e restrição registrada.

---

## Ferramentas de IA Utilizadas

- **Antigravity (Gemini):** Agente principal de exploração da codebase, leitura da transcrição, geração estruturada de cada documento, refatoração crítica após revisões e execução de validações automatizadas de links, timestamps e arquivos reais.
- **Plugins do repositório oficial do curso ([devfullcycle/claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place)):** Utilizados como referência metodológica e templates de qualidade para a documentação:
  - `adrs-management` (`adr-analyzer`, `adr-generator` e `adr-linker`): baseou a refatoração dos 7 ADRs para o formato MADR estrito de 7 seções em `pt-BR`, remoção de detalhes de implementação fora de lugar e construção do grafo bidirecional de relacionamentos (`Depende de` ↔ `Usado por` e `Relacionado a` ↔ `Relacionado a`).
  - `diagrams-generator` (`mermaid-diagram-generator`): guiou a correção e padronização dos diagramas Mermaid (rótulos curtos com no máximo 3 palavras, IDs ASCII, acentuação correta em português e termos técnicos em inglês).
  - `project-analizer`: orientou o mapeamento arquitetural e de acoplamento da codebase existente antes da escrita do FDD.
- **Scripts Python de validação local:** Executados durante a revisão para checar automaticamente estrutura de seções obrigatórias, integridade de links relativos, existência física de todos os caminhos de código citados e correspondência exata dos timestamps `[hh:mm] Nome` com `TRANSCRICAO.md`.

---

## Workflow Adotado

O trabalho seguiu a ordem de execução bottom-up recomendada no enunciado, com ciclos de revisão crítica e commits incrementais seguindo o padrão `docs:` do histórico do repositório:

1. **Contextualização da codebase e da transcrição:** Leitura completa de `TRANSCRICAO.md`, `prisma/schema.prisma`, `package.json`, middlewares (`auth`, `error`, `validate`, `request-logger`), erros (`AppError`, `http-errors`), logger Pino (`redactPaths`) e `OrderService.changeStatus`, separando explicitamente o que entrou no escopo, o que foi descartado e o que ficou em aberto.
2. **ADRs primeiro (`docs/adrs/ADR-001` a `ADR-007`):** Formalização das 6 decisões arquiteturais centrais mais a decisão de modelagem pós-call (snapshot do payload enxuto e chaves UUID), posteriormente refatoradas segundo o plugin `adrs-management` com grafo bidirecional de relacionamentos.
3. **RFC (`docs/RFC.md`):** Consolidação concisa (nível arquitetural) reunindo proposta geral, 6 alternativas descartadas com seus trade-offs, 4 questões em aberto + itens adiados, impacto/riscos e links para todos os ADRs.
4. **FDD (`docs/FDD.md`):** Especificação profunda de implementação contendo integração com 17 arquivos reais da codebase, modelagem Prisma/MySQL, fluxos com diagramas Mermaid, 7 endpoints REST + contrato outbound, matriz de 10 códigos `WEBHOOK_*`, resiliência e observabilidade (logs, métricas e tracing).
5. **PRD (`docs/PRD.md`):** Consolidação em nível de produto/negócio cobrindo motivação comercial (Atlas Comercial, MaxDistribuição e Nova Cargo), 5 objetivos com metas quantitativas, 12 requisitos funcionais, 8 requisitos não funcionais, exclusões explícitas e estratégia de validação.
6. **Tracker (`docs/TRACKER.md`):** Varredura transversal mapeando itens de todos os documentos diretamente para `[hh:mm] Nome` em `TRANSCRICAO.md` ou caminho real no repositório.
7. **README do processo e revisão final:** Documentação da jornada real de produção e verificação automatizada contra todos os critérios de aceite.

---

## Prompts Customizados

Abaixo estão 3 prompts dirigidos utilizados durante o processo para evitar respostas genéricas e impedir alucinações:

### 1. Prompt de contextualização e filtragem rigorosa de escopo
```text
Leia integralmente TRANSCRICAO.md e os módulos centrais da codebase (prisma/schema.prisma,
src/app.ts, src/routes/index.ts, src/middlewares/*, src/shared/* e src/modules/orders/*).
Produza um mapa estruturado separando estritamente:
1. Componentes reais da codebase que serão reutilizados ou estendidos (com caminho exato).
2. Decisões arquiteturais fechadas na reunião (com timestamp e falante).
3. Requisitos funcionais e não funcionais explícitos.
4. Itens explicitamente descartados ou adiados (NÃO devem virar requisito).
5. Questões deixadas em aberto para observação futura.
Regra absoluta: não invente requisitos, bibliotecas ou caminhos de arquivo que não existam
na transcrição ou no repositório.
```

### 2. Prompt de refatoração dos ADRs com base no plugin `adrs-management`
```text
Use as especificações de plugins/adrs-management (adr-generator.md e adr-linker.md) do
repositório devfullcycle/claude-mkt-place para revisar e refatorar todos os ADRs em docs/adrs/:
- Formato MADR estrito em pt-BR com exatamente 7 seções (Contexto e Declaração do Problema,
  Direcionadores da Decisão, Alternativas Consideradas, Decisão, Prós e Contras das
  Alternativas, Consequências e Referências).
- Cabeçalho contendo apenas Status, Data e relacionamentos bidirecionais (Depende de /
  Usado por / Relacionado a), no máximo 3 links por categoria e sem ciclos.
- Máximo de 3 alternativas por ADR, zero blocos de código, foco na decisão arquitetural
  e até 5 referências de arquivos reais no formato caminho:linhas.
- Elimine qualquer detalhe técnico não fundamentado na transcrição ou no código.
```

### 3. Prompt de elaboração do FDD e auditoria de rastreabilidade no Tracker
```text
Com os 7 ADRs e o RFC-001 fechados, produza docs/FDD.md em nível acionável para um
engenheiro iniciar a implementação:
- Inclua a seção obrigatória "Integração com o Sistema Existente" citando arquivos reais
  do repositório e como OrderService.changeStatus, AppError, errorMiddleware, requireRole,
  validate e logger Pino (incluindo redactPaths) se conectam ao módulo src/modules/webhooks/.
- Especifique todos os endpoints REST sob /api/v1 com payloads JSON de request/response e
  status codes, o contrato outbound (headers + payload enxuto) e a matriz de erros WEBHOOK_*.
- Construa os diagramas Mermaid seguindo as regras do plugin diagrams-generator (rótulos
  curtos sem HTML ou sintaxe que quebre renderização).
- Em seguida, gere docs/TRACKER.md garantindo >= 80% de cobertura, >= 70% de linhas com
  Fonte=TRANSCRICAO ([hh:mm] Nome verificado) e >= 5 linhas com Fonte=CODIGO (arquivo real).
```

---

## Iterações e Ajustes

O resultado final exigiu **6 ciclos principais de revisão crítica e correção**:

1. **Remoção de ADR duplicado (`ADR-007`):** Na primeira geração dos ADRs, uma divergência de nomenclatura (`...-uuid-na-outbox.md` vs `...-uuids-na-outbox.md`) deixou dois arquivos para o ADR-007 em `docs/adrs/`. A duplicidade foi identificada na revisão do diretório e a versão obsoleta foi removida antes do commit.
2. **Eliminação de termos não citados na transcrição:** Na auditoria linha a linha dos ADRs contra `TRANSCRICAO.md`, identificamos menções técnicas extrapoladas pela IA que não haviam sido ditas na reunião (`SELECT ... FOR UPDATE SKIP LOCKED` no ADR-002 e *two-phase commit* no ADR-005). Ambos os trechos foram reescritos mantendo estritamente o vocabulário real da call ("particionamento por `order_id` ou lock pessimista" e "coordenação distribuída bilateral"), além de explicitar o teto de 64 KB na decisão do ADR-007.
3. **Refatoração completa dos 7 ADRs para o padrão dos plugins do curso:** Após incorporar o repositório `devfullcycle/claude-mkt-place`, os 7 ADRs foram refatorados para cumprir 100% do padrão `adr-generator` + `adr-linker`: remoção de campos extras de cabeçalho, padronização nas 7 seções MADR em `pt-BR`, limite de 3 opções por ADR, referências `arquivo:linha` verificadas e validação automatizada de simetria bidirecional em todos os links entre ADRs.
4. **Correção de sintaxe, contraste dark/light e JSON estrito nos diagramas Mermaid (`RFC.md` e `FDD.md`):** A primeira versão do diagrama em `docs/RFC.md` quebrava por tags `<br/>` e caracteres especiais em arestas; em seguida, as linhas pretas padrão do Mermaid ficavam quase invisíveis no tema dark do editor, e aspas simples na diretiva `%%{init: ...}%%` causavam erro em parsers estritos. Todos os 3 diagramas foram reescritos seguindo o `mermaid-diagram-generator` (rótulos curtos com máx. 3 palavras, participantes com espaço entre aspas) e diretiva `%%{init: {"theme": "base", "themeVariables": ...}}%%` em JSON estrito validado com paleta de alto contraste legível em temas dark e light.
5. **Prevenção de falsos positivos de Secret Scanning no `FDD.md`:** Os exemplos iniciais de resposta de criação e rotação de webhook usavam strings fictícias com prefixo de credencial e 64 caracteres hexadecimais, que podem acionar falsos positivos no GitHub Secret Scanning / Push Protection em repositório público. Os valores foram substituídos por placeholders explícitos (`<secret-gerada-pelo-servidor-64-hex>` e `<nova-secret-gerada-pelo-servidor-64-hex>`), removendo a ocorrência também do histórico Git antes do push.
6. **Remoção de ambiguidades no `FDD.md` e auditoria automatizada do pacote:** Na revisão do FDD, eliminamos indecisões de especificação (como formato de `X-Timestamp` padronizado para ISO 8601 e comportamento explícito para webhook desativado em trânsito) e executamos scripts automatizados para validar 100% dos links relativos, a existência física de todos os arquivos de código citados e a correspondência exata de cada timestamp `[hh:mm] Nome` do `TRACKER.md` com `TRANSCRICAO.md`.

---

## Como Navegar a Entrega

### Arquivos Entregues

| Arquivo | Papel | Altura |
| --- | --- | --- |
| [docs/PRD.md](./docs/PRD.md) | Problema, público-alvo, métricas quantitativas, escopo, 12 RFs, 8 RNFs, riscos e critérios de aceite | Produto / Negócio |
| [docs/RFC.md](./docs/RFC.md) | Proposta arquitetural concisa para revisão, alternativas descartadas e questões em aberto | Arquitetura |
| [docs/adrs/README.md](./docs/adrs/README.md) | Índice navegável dos 7 ADRs com mapa de relacionamentos bidirecionais | Decisões Pontuais |
| [docs/adrs/ADR-001-outbox-no-mysql.md](./docs/adrs/ADR-001-outbox-no-mysql.md) | Padrão Transactional Outbox no MySQL existente | Decisão Pontual |
| [docs/adrs/ADR-002-worker-separado-em-polling.md](./docs/adrs/ADR-002-worker-separado-em-polling.md) | Worker em processo separado com polling de 2 segundos | Decisão Pontual |
| [docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md](./docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada | Decisão Pontual |
| [docs/adrs/ADR-004-autenticacao-hmac-sha256-por-endpoint.md](./docs/adrs/ADR-004-autenticacao-hmac-sha256-por-endpoint.md) | Autenticação HMAC-SHA256 por endpoint com rotação e grace period de 24h | Decisão Pontual |
| [docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md](./docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md) | Garantia `at-least-once` com deduplicação via `X-Event-Id` | Decisão Pontual |
| [docs/adrs/ADR-006-reuso-dos-padroes-existentes.md](./docs/adrs/ADR-006-reuso-dos-padroes-existentes.md) | Reuso máximo da arquitetura, middlewares, erros `WEBHOOK_*` e logger Pino | Decisão Pontual |
| [docs/adrs/ADR-007-snapshot-de-payload-e-uuids-na-outbox.md](./docs/adrs/ADR-007-snapshot-de-payload-e-uuids-na-outbox.md) | Snapshot do payload enxuto na inserção da outbox e chaves UUID | Decisão Pontual |
| [docs/FDD.md](./docs/FDD.md) | Especificação completa de implementação: integração com o código existente, dados, fluxos, contratos REST/outbound, erros `WEBHOOK_*`, resiliência e observabilidade | Implementação |
| [docs/TRACKER.md](./docs/TRACKER.md) | Matriz de rastreabilidade cruzando todos os documentos com `TRANSCRICAO.md` e arquivos reais do repositório | Transversal |

### Ordem Sugerida de Leitura

1. Comece pelo **[PRD (`docs/PRD.md`)](./docs/PRD.md)** para entender o problema de negócio, os clientes envolvidos, metas e escopo.
2. Siga para o **[RFC (`docs/RFC.md`)](./docs/RFC.md)** para visualizar a proposta arquitetural consolidada, as alternativas descartadas e as questões em aberto.
3. Consulte os **[ADRs (`docs/adrs/`)](./docs/adrs/README.md)** para aprofundar o racional e os trade-offs de cada decisão fechada.
4. Avance para o **[FDD (`docs/FDD.md`)](./docs/FDD.md)** para o desenho técnico completo de implementação e integração com o OMS existente.
5. Utilize o **[Tracker (`docs/TRACKER.md`)](./docs/TRACKER.md)** a qualquer momento para auditar a origem exata de cada item na [TRANSCRICAO.md](./TRANSCRICAO.md) ou no código base.
