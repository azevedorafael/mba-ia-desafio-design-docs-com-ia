# ADR-006: Reuso Máximo dos Padrões Arquiteturais e Componentes Existentes do Projeto

## Status

Aceito — definido na reunião técnica de arquitetura (quinta-feira, 09:00).

**Decisores:** Larissa (Tech Lead), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Segurança).

## Contexto

O repositório do OMS já possui convenções arquiteturais bem definidas e consistentes entre todos os domínios (`auth`, `users`, `customers`, `products`, `orders`):
- Organização modular em `src/modules/<domínio>/` contendo `controller`, `service`, `repository`, `routes` e `schemas` (ex.: `src/modules/orders/` e `src/modules/customers/`).
- Montagem centralizada de dependências em [src/app.ts](../../src/app.ts) (`buildControllers`) e registro de rotas sob `/api/v1` em [src/routes/index.ts](../../src/routes/index.ts).
- Hierarquia de erros baseada em `AppError` ([src/shared/errors/app-error.ts](../../src/shared/errors/app-error.ts)) com subclasses tipadas e códigos em `UPPER_SNAKE_CASE` ([src/shared/errors/http-errors.ts](../../src/shared/errors/http-errors.ts), como `InsufficientStockError` / `INSUFFICIENT_STOCK` e `InvalidStatusTransitionError` / `INVALID_STATUS_TRANSITION`).
- Tratamento centralizado em [src/middlewares/error.middleware.ts](../../src/middlewares/error.middleware.ts) para `AppError`, `ZodError` e erros conhecidos do Prisma (`P2002`, `P2025`).
- Validação de entrada com Zod via [src/middlewares/validate.middleware.ts](../../src/middlewares/validate.middleware.ts), autenticação/autorização JWT via `authenticate` e `requireRole` em [src/middlewares/auth.middleware.ts](../../src/middlewares/auth.middleware.ts), paginação padronizada em [src/shared/http/response.ts](../../src/shared/http/response.ts) e logging estruturado com Pino em [src/shared/logger/index.ts](../../src/shared/logger/index.ts).

Introduzir bibliotecas paralelas, novo estilo arquitetural ou acoplamento excessivo entre repositórios aumentaria o custo cognitivo e de manutenção para uma equipe pequena, além de arriscar o prazo estimado de 3 sprints.

## Decisão

Implementar a feature de webhooks **reaproveitando integralmente a estrutura, middlewares e convenções já existentes no projeto**:

1. **Módulo padrão:** Criar `src/modules/webhooks/` seguindo exatamente a separação `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts` e `webhook.schemas.ts`, além do processador do worker (`webhook.worker.ts` ou `webhook.processor.ts`) chamado por `src/worker.ts`.
2. **Erros com prefixo `WEBHOOK_`:** Estender `AppError` (e subclasses de `src/shared/errors/http-errors.ts`) adotando o prefixo obrigatório `WEBHOOK_` para todos os códigos de erro do módulo (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`), deixando o `errorMiddleware` existente serializá-los sem alteração estrutural.
3. **Middlewares e utilitários compartilhados:** Reutilizar `authenticate` para todo o CRUD de webhooks, `requireRole('ADMIN')` para o endpoint administrativo de replay de DLQ, `validate` com schemas Zod (incluindo validação de URL `https://`), `paginated` para listagens e o logger `Pino` existente (sem introduzir nova biblioteca de logs).
4. **Integração limpa com `OrderService`:** Em vez de injetar o `WebhookRepository` inteiro dentro de `OrderService` ([src/modules/orders/order.service.ts](../../src/modules/orders/order.service.ts)), expor uma função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `Prisma.TransactionClient` (`tx`) da transação ativa do `changeStatus`.
5. **Reuso de banco e isolamento de processo:** O worker reutiliza `DATABASE_URL` e `createPrismaClient()` ([src/config/database.ts](../../src/config/database.ts)), mantendo instância própria de `PrismaClient` por rodar em processo Node.js separado.

## Alternativas Consideradas

### 1. Extrair webhooks para um microsserviço independente com stack/repositório separado
- **Prós:** Isolamento total de repositório, banco de dados e ciclo de deploy.
- **Contras:** Quebra a atomicidade simples do Outbox no MySQL dentro da transação de `OrderService.changeStatus`, exige duplicação de auth/RBAC/modelos de pedido e aumenta significativamente o esforço operacional além das 3 sprints planejadas.
- **Motivo do descarte:** Desalinhado com o tamanho da equipe e com a decisão de Transactional Outbox no mesmo banco ([ADR-001](./ADR-001-outbox-no-mysql.md), `[09:07] Diego`, `[09:11] Diego`).

### 2. Injetar `WebhookRepository` diretamente no construtor de `OrderService`
- **Prós:** Segue injeção de dependência via classe como os demais services.
- **Contras:** Acopla o domínio de pedidos a todos os métodos de persistência de webhooks, dificultando testes unitários e misturando responsabilidades de módulos.
- **Motivo do descarte:** Substituído pela função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` recebendo o transaction client (`[09:41] Bruno`, `[09:41] Diego`).

## Consequências

### Positivas
- **Curva de aprendizado mínima:** Qualquer desenvolvedor familiarizado com `orders`, `customers` ou `users` entende imediatamente a estrutura de `src/modules/webhooks/`.
- **Consistência de API:** Respostas de erro, validação Zod, autenticação JWT, RBAC e formato de logs seguem o mesmo contrato do restante do OMS.
- **Menor risco de prazo:** Evita setup de novas bibliotecas ou reescrita de infraestrutura transversal, viabilizando a estimativa de 3 sprints.
- **Baixo acoplamento no `OrderService`:** A fronteira entre `orders` e `webhooks` fica restrita à assinatura explícita de `publishWebhookEvent(tx, ...)`.

### Negativas e Trade-offs
- **Base de código monolítica modular:** A evolução do módulo de webhooks continua acoplada ao mesmo repositório, schema Prisma (`prisma/schema.prisma`) e ciclo de versionamento do OMS.
- **Extensão pontual necessária em arquivos compartilhados:** Embora o `errorMiddleware` não exija mudança, será necessário registrar as novas rotas em `src/routes/index.ts`, instanciar o controller em `src/app.ts` e adicionar campos de secret ao `redactPaths` em `src/shared/logger/index.ts`.

## Rastreabilidade

- `TRANSCRICAO.md`: `[09:23] Sofia`, `[09:27] Bruno`, `[09:28] Diego`, `[09:28] Bruno`, `[09:29] Larissa`, `[09:29] Bruno`, `[09:30] Bruno`, `[09:30] Larissa`, `[09:36] Larissa`, `[09:41] Bruno`, `[09:41] Diego`, `[09:48] Larissa`
- Código base: `src/app.ts`, `src/routes/index.ts`, `src/config/database.ts`, `src/modules/orders/order.service.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/shared/http/response.ts`, `src/shared/logger/index.ts`
