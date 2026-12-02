# Tracker de Rastreabilidade

Matriz transversal que liga decisões arquiteturais, requisitos funcionais, requisitos não funcionais, contratos, integrações, alternativas descartadas, questões em aberto, restrições e exclusões registrados em `docs/adrs/`, `docs/RFC.md`, `docs/FDD.md` e `docs/PRD.md` diretamente à sua origem na transcrição (`TRANSCRICAO.md`) ou no código base do OMS.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Adoção do padrão Transactional Outbox no MySQL existente na mesma transação da mudança de status | TRANSCRICAO | `[09:06] Diego` |
| ADR-001-IDX | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Tabela `webhook_outbox` indexada em `status` e `created_at` com leitura em lotes pequenos | TRANSCRICAO | `[09:08] Diego` |
| ADR-001-CODE | `docs/adrs/ADR-001-outbox-no-mysql.md` | Integração | Transação existente `OrderService.changeStatus` atualiza pedido, histórico e estoque no MySQL | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-002 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker em processo Node.js separado (`src/worker.ts`, `npm run worker`) desconectado da API HTTP | TRANSCRICAO | `[09:11] Diego` |
| ADR-002-POLL | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Loop de polling a cada 2 segundos atendendo SLA abaixo de 10 segundos | TRANSCRICAO | `[09:09] Diego` |
| ADR-002-ORD | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Restrição | Modelo single-worker com ordenação implícita por `order_id`, sem garantia de ordenação global | TRANSCRICAO | `[09:13] Larissa` |
| ADR-002-CODE | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Integração | Entry-point HTTP atual com graceful shutdown usado como molde para `src/worker.ts` | CODIGO | `src/server.ts` |
| ADR-003 | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Política de 5 retentativas com backoff exponencial `1m / 5m / 30m / 2h / 12h` (~15h) | TRANSCRICAO | `[09:17] Larissa` |
| ADR-003-DLQ | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Dead Letter Queue em tabela separada `webhook_dead_letter` (payload, motivo da falha e timestamp) | TRANSCRICAO | `[09:18] Diego` |
| ADR-003-REPLAY | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Replay manual de DLQ via endpoint administrativo exigindo role `ADMIN` e log de auditoria | TRANSCRICAO | `[09:36] Sofia` |
| ADR-004 | `docs/adrs/ADR-004-autenticacao-hmac-sha256-por-endpoint.md` | Decisão | Assinatura HMAC-SHA256 sobre corpo do request no header `X-Signature` com secret única por endpoint | TRANSCRICAO | `[09:20] Sofia` |
| ADR-004-ROT | `docs/adrs/ADR-004-autenticacao-hmac-sha256-por-endpoint.md` | Decisão | Rotação de secret via API mantendo a secret anterior válida em paralelo por 24 horas (grace period) | TRANSCRICAO | `[09:21] Sofia` |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md` | Decisão | Garantia de entrega `at-least-once` com UUID imutável em `X-Event-Id` para deduplicação no cliente | TRANSCRICAO | `[09:26] Larissa` |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Reuso máximo de `AppError`, Pino, `errorMiddleware`, Zod, `requireRole` e estrutura `src/modules/webhooks` | TRANSCRICAO | `[09:30] Larissa` |
| ADR-006-PUB | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Decisão | Função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` recebendo o `tx` sem injetar repository | TRANSCRICAO | `[09:41] Bruno` |
| ADR-006-CODE | `docs/adrs/ADR-006-reuso-dos-padroes-existentes.md` | Integração | Tratamento centralizado de `AppError`, `ZodError` e erros Prisma reutilizado sem mudanças estruturais | CODIGO | `src/middlewares/error.middleware.ts` |
| ADR-007 | `docs/adrs/ADR-007-snapshot-de-payload-e-uuids-na-outbox.md` | Decisão | Snapshot do payload renderizado no momento da inserção na outbox (evitando inconsistência temporal) | TRANSCRICAO | `[09:52] Larissa` |
| ADR-007-UUID | `docs/adrs/ADR-007-snapshot-de-payload-e-uuids-na-outbox.md` | Decisão | Chaves primárias UUID nas novas tabelas seguindo o padrão do restante do projeto | TRANSCRICAO | `[09:51] Larissa` |
| ADR-007-CODE | `docs/adrs/ADR-007-snapshot-de-payload-e-uuids-na-outbox.md` | Integração | Todas as entidades de domínio no Prisma utilizam `@id @default(uuid()) @db.Char(36)` | CODIGO | `prisma/schema.prisma` |
| RFC-META-01 | `docs/RFC.md` | Restrição | Prazo estimado de 3 sprints com revisão obrigatória de segurança pela Sofia antes do deploy | TRANSCRICAO | `[09:46] Larissa` |
| RFC-CTX-01 | `docs/RFC.md` | Contexto | Demanda formal de 3 clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) e risco de churn da Atlas | TRANSCRICAO | `[09:00] Marcos` |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa Descartada | Disparo HTTP síncrono no `changeStatus` descartado por travar pedidos e conflitar com rollback | TRANSCRICAO | `[09:04] Bruno` |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa Descartada | Redis Streams descartado por exigir nova infraestrutura (Redis Cluster) — overengineering para time pequeno | TRANSCRICAO | `[09:07] Diego` |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa Descartada | Triggers do MySQL descartadas pela ausência de `LISTEN/NOTIFY` nativo como no PostgreSQL | TRANSCRICAO | `[09:09] Diego` |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa Descartada | Retry com 3 tentativas descartado por não cobrir manutenções planejadas de 2h; retry indefinido descartado | TRANSCRICAO | `[09:16] Diego` |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa Descartada | Secret HMAC global descartada pelo alto blast radius em caso de vazamento em logs de cliente | TRANSCRICAO | `[09:21] Sofia` |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa Descartada | Garantia `exactly-once` descartada pela alta complexidade de coordenação bilateral sobre HTTP | TRANSCRICAO | `[09:25] Diego` |
| RFC-OPEN-01 | `docs/RFC.md` | Questão em Aberto | Rate limiting de envio outbound por cliente adiado para observação em produção | TRANSCRICAO | `[09:38] Diego` |
| RFC-OPEN-02 | `docs/RFC.md` | Questão em Aberto | Escala futura para múltiplos workers (particionamento por `order_id` ou lock pessimista) | TRANSCRICAO | `[09:13] Diego` |
| RFC-OPEN-03 | `docs/RFC.md` | Questão em Aberto | Política de arquivamento/expurgo de linhas entregues da outbox (ex.: após 30 dias) | TRANSCRICAO | `[09:08] Diego` |
| RFC-OPEN-04 | `docs/RFC.md` | Questão em Aberto | Endurecimento futuro de permissões/roles no CRUD de configuração de webhooks | TRANSCRICAO | `[09:37] Sofia` |
| FDD-INT-01 | `docs/FDD.md` | Integração | Invocação de `publishWebhookEvent(tx, refreshed, from, to)` dentro de `this.prisma.$transaction` em `changeStatus` | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Validação da lista `events` contra o enum `OrderStatus` e máquina de estados de pedidos | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | Extensão de `AppError` e subclasses para novos erros com códigos `WEBHOOK_*` | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração | Reuso da convenção de subclasses tipadas de erro (ex.: `InsufficientStockError`, `InvalidStatusTransitionError`) | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | Reuso de `authenticate` no CRUD e `requireRole('ADMIN')` no replay de DLQ | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | Padrão de aplicação de `requireRole('ADMIN')` em rota administrativa existente | CODIGO | `src/modules/users/user.routes.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | Reuso do middleware `validate` com schemas Zod para body, query e params | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | Registro de `WebhookController` em `buildControllers` e prefixo `/api/v1` | CODIGO | `src/app.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | Montagem das rotas `/webhooks` e `/admin/webhooks` em `buildApiRouter` | CODIGO | `src/routes/index.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração | Uso de `createPrismaClient()` para abrir instância isolada de `PrismaClient` no processo `src/worker.ts` | CODIGO | `src/config/database.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração | Reuso do logger Pino e extensão de `redactPaths` para censurar `secret` e `previousSecret` | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-12 | `docs/FDD.md` | Integração | Correlação HTTP via `X-Request-Id` e medição de `durationMs` via `process.hrtime.bigint()` | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-INT-13 | `docs/FDD.md` | Integração | Reuso do helper `paginated()` na listagem de webhooks | CODIGO | `src/shared/http/response.ts` |
| FDD-INT-14 | `docs/FDD.md` | Integração | Runtime Node `>=20` e dependências existentes (`@prisma/client`, `zod`, `pino`, `uuid`, `vitest`, `supertest`) | CODIGO | `package.json` |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | `POST /api/v1/webhooks` com `customerId` no body, URL HTTPS, lista de status e retorno único da `secret` | TRANSCRICAO | `[09:31] Marcos` |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | `customer_id` passado no body/path e não extraído do JWT de usuário operador | TRANSCRICAO | `[09:32] Larissa` |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | `GET`, `PATCH` e `DELETE /api/v1/webhooks` para listar por customer, editar e remover webhooks | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | `POST /api/v1/webhooks/:id/rotate-secret` para rotação de secret com grace period de 24h | TRANSCRICAO | `[09:21] Sofia` |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | `GET /api/v1/webhooks/:id/deliveries` retornando até as últimas 100 entregas (payload, response, tempo) | TRANSCRICAO | `[09:34] Marcos` |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` restrito a `ADMIN` com auditoria | TRANSCRICAO | `[09:35] Diego` |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | Payload outbound JSON enxuto (`event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`) sem `items` | TRANSCRICAO | `[09:43] Diego` |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Headers outbound `X-Event-Id`, `X-Signature`, `X-Timestamp`, `Content-Type: application/json` e `X-Webhook-Id` | TRANSCRICAO | `[09:44] Diego` |
| FDD-CONTRATO-09 | `docs/FDD.md` | Contrato | Inclusão do header `X-Webhook-Id` para diferenciar múltiplos cadastros de um mesmo cliente | TRANSCRICAO | `[09:44] Sofia` |
| FDD-ERR-01 | `docs/FDD.md` | Erro | Prefixo obrigatório `WEBHOOK_` nos códigos de erro (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) | TRANSCRICAO | `[09:28] Bruno` |
| FDD-ERR-02 | `docs/FDD.md` | Erro | Erro explícito sem truncamento caso o payload exceda 64 KB (`WEBHOOK_PAYLOAD_TOO_LARGE`) | TRANSCRICAO | `[09:24] Larissa` |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Timeout rígido de 10 segundos para chamada HTTP do worker, tratando lentidão como falha para retry | TRANSCRICAO | `[09:42] Diego` |
| FDD-RES-02 | `docs/FDD.md` | Resiliência | Instância separada de `PrismaClient` no worker conectada à mesma `DATABASE_URL` | TRANSCRICAO | `[09:30] Bruno` |
| FDD-OBS-01 | `docs/FDD.md` | Observabilidade | Log estruturado de auditoria identificando o administrador que executou replay na DLQ | TRANSCRICAO | `[09:36] Sofia` |
| FDD-OBS-02 | `docs/FDD.md` | Observabilidade | Redaction de secrets em logs motivado por incidente anterior de vazamento de secret em log de cliente | TRANSCRICAO | `[09:22] Diego` |
| PRD-OBJ-01 | `docs/PRD.md` | Objetivo/Métrica | Latência de entrega percebida como tempo real abaixo de 10 segundos | TRANSCRICAO | `[09:02] Marcos` |
| PRD-OBJ-02 | `docs/PRD.md` | Objetivo/Métrica | Entrega para Atlas Comercial, MaxDistribuição e Nova Cargo até fim de novembro / 3 sprints | TRANSCRICAO | `[09:45] Marcos` |
| PRD-SCOPE-OUT-01 | `docs/PRD.md` | Fora de Escopo | Webhooks inbound (cliente enviando para o OMS) explicitamente fora de escopo | TRANSCRICAO | `[09:02] Marcos` |
| PRD-SCOPE-OUT-02 | `docs/PRD.md` | Fora de Escopo | Notificação por e-mail como fallback após falhas consecutivas adiada para próxima fase | TRANSCRICAO | `[09:37] Larissa` |
| PRD-SCOPE-OUT-03 | `docs/PRD.md` | Fora de Escopo | Dashboard / painel visual de webhooks fora de escopo (projeto separado de frontend) | TRANSCRICAO | `[09:40] Larissa` |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook outbound autenticado via API com secret gerada pelo sistema | TRANSCRICAO | `[09:31] Marcos` |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Listar webhooks cadastrados de um cliente (`GET`) | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Editar configuração de webhook (`PATCH`) | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Remover configuração de webhook (`DELETE`) | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Filtrar eventos pelos status configurados no webhook no momento da inserção na outbox | TRANSCRICAO | `[09:34] Bruno` |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Enviar payload enxuto com snapshot no momento da transição (sem lista de `items`) | TRANSCRICAO | `[09:52] Diego` |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Assinar requisições com HMAC-SHA256 por endpoint e enviar headers de identificação/segurança | TRANSCRICAO | `[09:22] Sofia` |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Rotacionar secret de webhook via API com grace period de 24 horas | TRANSCRICAO | `[09:21] Sofia` |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Entregar eventos sob garantia `at-least-once` com `X-Event-Id` para deduplicação pelo cliente | TRANSCRICAO | `[09:25] Diego` |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Reenviar eventos falhos em 5 tentativas com backoff exponencial e encaminhar excedentes para DLQ | TRANSCRICAO | `[09:17] Diego` |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Consultar histórico das últimas 100 entregas de um webhook via API | TRANSCRICAO | `[09:34] Marcos` |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Reprocessar eventos da DLQ manualmente via endpoint `ADMIN` auditado | TRANSCRICAO | `[09:36] Larissa` |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | TLS obrigatório: aceitar apenas URLs `https://` com validação Zod | TRANSCRICAO | `[09:23] Sofia` |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Limite máximo de 64 KB por payload, retornando erro sem truncamento se excedido | TRANSCRICAO | `[09:24] Diego` |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Reserva mínima de 2 dias úteis para revisão de segurança da Sofia antes do deploy | TRANSCRICAO | `[09:46] Sofia` |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Documentação de integração e deduplicação por `X-Event-Id` no portal de desenvolvedor | TRANSCRICAO | `[09:26] Marcos` |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Documentação da integração via API no portal substituindo dashboard visual nesta fase | TRANSCRICAO | `[09:40] Marcos` |
| PRD-RISK-01 | `docs/PRD.md` | Risco | Risco de churn da Atlas Comercial para concorrente se não houver entrega até o fim do trimestre | TRANSCRICAO | `[09:00] Marcos` |
| PRD-RISK-02 | `docs/PRD.md` | Risco | Risco de clientes não tratarem duplicidade inerente à garantia `at-least-once` | TRANSCRICAO | `[09:25] Sofia` |
| PRD-RISK-03 | `docs/PRD.md` | Risco | Risco de rollback na mudança de status caso ocorra falha na inserção da outbox | TRANSCRICAO | `[09:40] Bruno` |
