# ADR-006: Reuso Máximo dos Padrões Arquiteturais e Componentes Existentes

**Status:** Aceito
**Data:** 2026-11-26
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](./ADR-002-worker-separado-em-polling.md)
- [ADR-004: Autenticação de Webhooks via HMAC-SHA256 com Secret por Endpoint e Rotação em 24h](./ADR-004-autenticacao-hmac-sha256-por-endpoint.md)
- [ADR-007: Snapshot do Payload Enxuto na Inserção da Outbox e Chaves UUID](./ADR-007-snapshot-de-payload-e-uuids-na-outbox.md)

## Contexto e Declaração do Problema

A codebase atual do OMS possui uma arquitetura modular monolítica muito consistente entre seus domínios existentes (`auth`, `users`, `customers`, `products` e `orders`), compartilhando a mesma convenção de camadas por módulo, hierarquia centralizada de erros de aplicação, middleware unificado de tratamento de exceções, validação de entrada via Zod, autenticação/autorização JWT e logging estruturado com Pino.

Ao introduzir o novo domínio de webhooks e seu ponto de integração com a mudança de status de pedidos, é necessário decidir se a funcionalidade seguirá integralmente as convenções internas do repositório ou se adotará estrutura independente, novas bibliotecas ou acoplamento direto entre repositórios de módulos distintos.

## Direcionadores da Decisão

- Reduzir carga cognitiva e tempo de entrega para viabilizar o cronograma estimado de 3 sprints em uma equipe pequena.
- Manter contratos consistentes de validação, paginação, autenticação, autorização e formato de erros em toda a API REST.
- Reaproveitar integralmente a infraestrutura transversal existente sem adicionar bibliotecas concorrentes de logging ou tratamento de erro.
- Minimizar acoplamento entre o domínio de pedidos e o domínio de webhooks no ponto transacional de publicação de eventos.

## Alternativas Consideradas

1. **Novo módulo seguindo integralmente os padrões do OMS com função pura transacional para integração**
2. **Injeção direta do repositório completo de webhooks no serviço de pedidos**
3. **Microsserviço independente de webhooks em repositório e stack separados**

## Decisão

Opção escolhida: **Novo módulo seguindo integralmente os padrões do OMS com função pura transacional para integração**, porque maximiza a consistência arquitetural, preserva a atomicidade do Transactional Outbox e mantém baixo acoplamento entre domínios.

O domínio de webhooks será estruturado como mais um módulo padrão sob `src/modules/webhooks/`, reutilizando `AppError` (com todos os novos códigos de erro sob o prefixo `WEBHOOK_`), `errorMiddleware`, validação Zod, `authenticate`, `requireRole('ADMIN')`, paginação padrão e logger Pino. A fronteira com `OrderService` fica restrita a uma função pura de publicação que recebe o cliente de transação Prisma ativo, evitando injeção do repositório completo de webhooks no módulo de pedidos.

## Prós e Contras das Alternativas

### Novo módulo seguindo integralmente os padrões do OMS com função pura transacional para integração
- **Prós:** Consistência imediata para qualquer engenheiro do time em estrutura de pastas, contratos de erro, validação e logs.
- **Prós:** O middleware de erro centralizado trata automaticamente as novas exceções `WEBHOOK_*` sem mudanças estruturais.
- **Prós:** Fronteira enxuta e facilmente testável entre o domínio de pedidos e o enfileiramento na outbox.
- **Contras:** Evolução do módulo de webhooks permanece acoplada ao ciclo de versionamento, dependências e schema Prisma do monólito modular.
- **Contras:** Requer pequenos pontos de extensão em arquivos compartilhados de composição, roteamento e redaction de logs.

### Injeção direta do repositório completo de webhooks no serviço de pedidos
- **Prós:** Segue o mesmo estilo de injeção baseada em classes usado em outros serviços.
- **Contras:** Acopla o domínio de pedidos a toda a interface de persistência e consulta de webhooks.
- **Contras:** Torna os testes do módulo de pedidos mais pesados e expande desnecessariamente o grafo de dependências.

### Microsserviço independente de webhooks em repositório e stack separados
- **Prós:** Independência completa de deploy, escalabilidade e ciclo de vida de código.
- **Contras:** Inviabiliza a simplicidade do Transactional Outbox dentro da transação local do MySQL de pedidos.
- **Contras:** Duplica infraestrutura de autenticação, logging e modelos de domínio, excedendo a capacidade da equipe e o prazo de 3 sprints.

## Consequências

A decisão acelera a implementação e reduz drasticamente riscos de regressão e divergência de contratos na API do OMS. Os padrões existentes de erro (`AppError` com prefixo `WEBHOOK_`), validação (Zod), RBAC (`requireRole`) e observabilidade (Pino) passam a cobrir webhooks de forma uniforme.

Como trade-off, o módulo compartilha o mesmo repositório e pipeline de build da API principal, exigindo disciplina na fronteira entre módulos e atenção explícita para estender o `redactPaths` do Pino antes do go-live para proteger segredos de webhook.

## Referências

- `TRANSCRICAO.md` — `[09:27] Bruno`, `[09:28] Bruno`, `[09:29] Larissa`, `[09:29] Bruno`, `[09:30] Larissa`, `[09:36] Larissa`, `[09:41] Bruno`, `[09:41] Diego`
- `src/app.ts:26-76` — Composição modular de controllers e montagem da aplicação Express
- `src/middlewares/error.middleware.ts:14-65` — Tratamento centralizado de `AppError`, `ZodError` e Prisma
- `src/shared/errors/http-errors.ts:3-63` — Hierarquia de erros de domínio e convenção de códigos
- `src/middlewares/auth.middleware.ts:27-61` — Autenticação JWT e autorização `requireRole`
- `src/modules/orders/order.service.ts:126-179` — Ponto transacional de integração com o domínio de pedidos
