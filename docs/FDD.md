# FDD: Sistema de Webhooks Outbound de Notificação de Pedidos

**Documentos relacionados:** [RFC-001](./RFC.md) | [Índice de ADRs](./adrs/README.md) | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) | [ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) | [ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-por-endpoint.md) | [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-event-id.md) | [ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes.md) | [ADR-007](./adrs/ADR-007-snapshot-de-payload-e-uuids-na-outbox.md)

---

## 1. Contexto e Motivação Técnica

O Order Management System (OMS) opera em Node.js (`>=20`, TypeScript, ESM), Express 4, Prisma `5.22.0` e MySQL 8.0, estruturado em módulos de domínio sob `src/modules/` (`auth`, `users`, `customers`, `products`, `orders`). Atualmente não existe qualquer mecanismo de publicação de eventos, filas ou notificações externas.

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) consomem mudanças de status via polling periódico em `GET /api/v1/orders`, gerando atraso e sobrecarga nas integrações. Conforme definido na reunião técnica e consolidado no [RFC-001](./RFC.md) e nos [ADRs 001–007](./adrs/README.md), este FDD especifica em nível de implementação o módulo `src/modules/webhooks/` e o processo worker `src/worker.ts` para entrega outbound de notificações de mudança de status de pedidos.

---

## 2. Objetivos Técnicos

1. **Entrega em tempo quase real:** Notificar endpoints HTTPS cadastrados em menos de **10 segundos** após a confirmação da mudança de status (com polling do worker a cada **2 segundos**).
2. **Atomicidade transacional:** Persistir o evento na tabela `webhook_outbox` dentro da mesma transação Prisma de `OrderService.changeStatus`, garantindo commit/rollback conjunto.
3. **Resiliência controlada:** Absorver indisponibilidades de clientes por até ~15 horas via **5 tentativas de retry com backoff exponencial** (`1m`, `5m`, `30m`, `2h`, `12h`), timeout HTTP de **10 segundos** e encaminhamento para tabela separada `webhook_dead_letter` com replay manual restrito a `ADMIN`.
4. **Segurança e integridade:** Exigir URLs `https://`, assinar cada requisição com **HMAC-SHA256** utilizando secret única gerada pelo servidor por endpoint, oferecer rotação com **grace period de 24 horas** e proteger secrets contra exposição em logs.
5. **Semântica at-least-once e rastreabilidade:** Propagar UUID imutável em `X-Event-Id` em todas as tentativas e manter histórico consultável das últimas **100 entregas** por webhook.
6. **Reuso máximo da base existente:** Aderir integralmente aos padrões de módulo, `AppError` (prefixo `WEBHOOK_`), `errorMiddleware`, validação Zod, `authenticate`, `requireRole('ADMIN')`, paginação e logger Pino.

---

## 3. Escopo e Exclusões

### Incluso nesta entrega (3 sprints estimadas)
- Modelagem Prisma/MySQL das tabelas `webhooks`, `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter` usando chaves primárias UUID (`@db.Char(36)`).
- Novo módulo `src/modules/webhooks/` contendo `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts`, `webhook.errors.ts`, `webhook.publisher.ts` (`publishWebhookEvent`) e `webhook.processor.ts` (ou `webhook.worker.ts`).
- Novo entry-point `src/worker.ts` e script `npm run worker` em `package.json`, rodando como processo Node.js separado (single-worker) com instância própria de `PrismaClient`.
- Integração transacional em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) com filtragem de status na inserção e snapshot enxuto do payload (limite máximo de 64 KB, erro explícito sem truncar).
- Endpoints REST sob `/api/v1`: CRUD de webhooks (`POST`, `GET`, `PATCH`, `DELETE`), rotação de secret (`POST .../rotate-secret`), histórico das últimas 100 entregas (`GET .../deliveries`) e replay administrativo de DLQ (`POST /api/v1/admin/webhooks/dead-letter/:id/replay` com `requireRole('ADMIN')` e log de auditoria).
- Extensão de `redactPaths` em `src/shared/logger/index.ts` para proteger secrets e assinaturas em log.
- Testes unitários e de integração ponta a ponta (Vitest + Supertest) e reserva mínima de **2 dias úteis** para revisão de segurança pela Sofia antes do deploy.

### Excluído (Fora de Escopo)
- **Webhooks inbound (cliente → OMS):** Escopo estritamente outbound (`[09:02] Marcos/Sofia`).
- **Arquivamento/expurgo automático da `webhook_outbox`:** Política de arquivar linhas entregues após ~30 dias fica para fase posterior (`[09:08] Diego`).
- **Fallback por e-mail em falhas consecutivas:** Excluído desta fase; poderá ser avaliado após medir impacto em produção (`[09:37] Larissa`).
- **Rate limiting outbound por cliente:** Registrado como ponto em aberto para observação pós-lançamento (`[09:38]–[09:39] Diego/Larissa`).
- **Dashboard / painel visual para clientes:** Projeto separado do time de frontend; integração inicial é via API + portal de desenvolvedor (`[09:39]–[09:40] Marcos/Larissa`).
- **Múltiplos workers em paralelo e garantia de ordenação global:** Operação inicial é single-worker com ordenação implícita por `order_id`; particionamento ou lock pessimista ficam para escala futura (`[09:12]–[09:13] Diego/Larissa`).

---

## 4. Integração com o Sistema Existente

A implementação estende de forma cirúrgica os componentes reais já presentes na codebase, preservando todas as convenções do OMS:

| Arquivo real no repositório | Ponto de integração / responsabilidade | Como o módulo de webhooks se integra |
| --- | --- | --- |
| `src/modules/orders/order.service.ts` | `OrderService.changeStatus` (linhas 126–179) e `TxClient = Prisma.TransactionClient` (linha 24) | Dentro do callback `this.prisma.$transaction(async (tx) => { ... })`, imediatamente após gravar `orderStatusHistory` e atualizar `orders.status`, invocar a função pura `await publishWebhookEvent(tx, refreshed, from, to)`. Não injeta `WebhookRepository` no construtor de `OrderService`. Se `publishWebhookEvent` lançar erro (ex.: payload > 64 KB ou falha de banco), a transação sofre rollback integral. |
| `src/modules/orders/order.status.ts` | Enum e transições válidas de `OrderStatus` (`PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`) | Os schemas Zod de criação/edição de webhooks validam `events` contra `z.nativeEnum(OrderStatus)` (aceitando os status alcançáveis por transição: `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`, além de compatibilidade com o enum Prisma). |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Classe base `AppError(message, statusCode, errorCode, details?)` e subclasses (`BadRequestError`, `NotFoundError`, `ConflictError`, `UnprocessableEntityError`) | Criar subclasses específicas do domínio em `src/modules/webhooks/webhook.errors.ts` (ou exportadas em `src/shared/errors/index.ts`) seguindo o padrão de `InsufficientStockError` e `InvalidStatusTransitionError`, todas usando `errorCode` com prefixo `WEBHOOK_`. |
| `src/middlewares/error.middleware.ts` | `errorMiddleware` (linhas 14–65) | Reutilizado **sem alterações estruturais**. Captura automaticamente qualquer `AppError` com código `WEBHOOK_*`, erros de validação `ZodError` e violações Prisma (`P2002` → 409, `P2025` → 404), serializando em `{ error: { code, message, details? } }`. |
| `src/middlewares/auth.middleware.ts` | `authenticate` (linhas 27–47) e `requireRole(...roles)` (linhas 49–61) | Todas as rotas de `webhook.routes.ts` aplicam `authenticate` (popula `req.user` com `id`, `email`, `role`). A rota `POST /api/v1/admin/webhooks/dead-letter/:id/replay` aplica adicionalmente `requireRole('ADMIN')`, repetindo o padrão já usado em `src/modules/users/user.routes.ts` (linhas 12–18), e utiliza `req.user.id` no log de auditoria. |
| `src/middlewares/validate.middleware.ts` | `validate({ body, query, params })` (linhas 11–37) | Reutilizado em todas as rotas de webhooks para validar UUIDs de `params`, filtros/paginação de `query` e payloads de `body` (incluindo obrigatoriedade de URL `https://`). |
| `src/app.ts` e `src/routes/index.ts` | `buildControllers(prisma)` (`src/app.ts:26-53`) e `buildApiRouter(controllers)` (`src/routes/index.ts:21-31`) | Instanciar `WebhookRepository`, `WebhookService` e `WebhookController` em `buildControllers(prisma)`, incluir `webhooks: WebhookController` no tipo `Controllers` e montar `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))` e `router.use('/admin/webhooks', buildAdminWebhookRouter(controllers.webhooks))` sob `/api/v1`. |
| `src/config/database.ts` e `src/server.ts` | `createPrismaClient()` (`src/config/database.ts:4-8`) e padrão de bootstrap + graceful shutdown (`src/server.ts:6-27`) | O novo entry-point `src/worker.ts` chama `createPrismaClient()` para abrir instância isolada de `PrismaClient` no mesmo MySQL (`DATABASE_URL`) e replica o padrão de encerramento gracioso em `SIGINT`/`SIGTERM` (interrompe novos ticks de polling, aguarda o lote atual finalizar e chama `prisma.$disconnect()`). |
| `src/shared/logger/index.ts` e `src/middlewares/request-logger.middleware.ts` | Logger Pino (`redactPaths`, linhas 4–19) e `X-Request-Id` (`request-logger.middleware.ts:6-8`) | Reutilizar o mesmo logger Pino na API e no worker (com child logger `{ component: 'webhook-worker' }`). Estender `redactPaths` em `src/shared/logger/index.ts` adicionando `'*.secret'`, `'*.previousSecret'`, `'req.headers["x-signature"]'` e `'*.signature'` para impedir vazamento acidental de credenciais em log. |
| `src/shared/http/response.ts` e `prisma/schema.prisma` | `paginated(data, page, pageSize, total)` e modelos Prisma com `@id @default(uuid()) @db.Char(36)` | Usar `paginated()` na listagem de webhooks (`GET /api/v1/webhooks`) e modelar as 4 novas tabelas em `prisma/schema.prisma` com chaves UUID `Char(36)` e relação com `Customer` (`customers.id`). |

---

## 5. Modelagem de Dados (Prisma / MySQL)

Todas as novas tabelas seguem a convenção de `prisma/schema.prisma`: chaves primárias UUID (`@id @default(uuid()) @db.Char(36)`), nomes mapeados em `snake_case` (`@@map`) e timestamps padronizados.

### Entidades e Índices

1. **`webhooks`** (configuração por cliente e endpoint):
   - `id` (`Char(36)`, PK, UUID) — enviado como `X-Webhook-Id`
   - `customerId` (`Char(36)`, FK → `customers.id`, indexado)
   - `url` (`VarChar(2048)`, obrigatória `https://`)
   - `events` (`Json`, array não vazio de `OrderStatus`, ex.: `["SHIPPED", "DELIVERED"]`)
   - `secret` (`VarChar(128)`, secret ativa gerada via `crypto.randomBytes(32).toString('hex')`)
   - `previousSecret` (`VarChar(128)`, nullable — preenchida na rotação)
   - `previousSecretExpiresAt` (`DateTime`, nullable — `now + 24h` na rotação)
   - `active` (`Boolean`, default `true`)
   - `createdAt`, `updatedAt` (`DateTime`)
   - Índices: `@@index([customerId, active])`

2. **`webhook_outbox`** (fila transacional):
   - `id` (`Char(36)`, PK, UUID) — utilizado como `event_id` (`X-Event-Id`)
   - `webhookId` (`Char(36)`, FK → `webhooks.id` com `onDelete: Cascade`)
   - `orderId` (`Char(36)`, FK → `orders.id`, indexado)
   - `eventType` (`VarChar(64)`, valor `"order.status_changed"`)
   - `payload` (`Json`, snapshot renderizado na inserção, validado `<= 65536` bytes)
   - `status` (`Enum WebhookOutboxStatus`: `PENDING`, `PROCESSING`, `DELIVERED`, `FAILED`)
   - `attempts` (`Int`, default `0`)
   - `nextRetryAt` (`DateTime`, default `now()`)
   - `lastError` (`VarChar(1000)`, nullable)
   - `createdAt`, `updatedAt` (`DateTime`)
   - Índices: `@@index([status, nextRetryAt, createdAt])`, `@@index([status, createdAt])`, `@@index([orderId])`

3. **`webhook_deliveries`** (histórico de tentativas para consulta `GET /api/v1/webhooks/:id/deliveries`):
   - `id` (`Char(36)`, PK, UUID)
   - `webhookId` (`Char(36)`, FK → `webhooks.id` com `onDelete: Cascade`)
   - `outboxEventId` (`Char(36)`, referencia o `event_id` da outbox)
   - `attempt` (`Int`, 1 a 6 — tentativa inicial + até 5 retries)
   - `success` (`Boolean`)
   - `requestPayload` (`Json`, snapshot enviado)
   - `responseStatus` (`Int`, nullable em caso de timeout/erro de rede)
   - `responseBody` (`Text`, nullable — corpo retornado pelo cliente truncado para armazenamento seguro em auditoria, ex.: até 4 KB)
   - `errorMessage` (`VarChar(1000)`, nullable)
   - `durationMs` (`Int`, tempo de resposta da chamada HTTP)
   - `createdAt` (`DateTime`)
   - Índices: `@@index([webhookId, createdAt])`, `@@index([outboxEventId])`

4. **`webhook_dead_letter`** (DLQ separada para falhas permanentes):
   - `id` (`Char(36)`, PK, UUID)
   - `originalEventId` (`Char(36)`, UUID original do evento preservado para replay idempotente)
   - `webhookId` (`Char(36)`, FK → `webhooks.id` com `onDelete: Cascade`)
   - `orderId` (`Char(36)`)
   - `eventType` (`VarChar(64)`)
   - `payload` (`Json`, snapshot original)
   - `failureReason` (`VarChar(1000)`, último motivo de falha)
   - `attempts` (`Int`)
   - `failedAt` (`DateTime`, timestamp da movimentação para DLQ)
   - `replayedAt` (`DateTime`, nullable)
   - `replayedById` (`Char(36)`, nullable, FK → `users.id`)
   - Índices: `@@index([webhookId, failedAt])`, `@@index([originalEventId])`

---

## 6. Fluxos Detalhados

### 6.1 Criação do Evento na Outbox (`OrderService.changeStatus`)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e3a8a', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#60a5fa', 'actorBkg': '#1e3a8a', 'actorBorder': '#60a5fa', 'actorTextColor': '#f8fafc', 'actorLineColor': '#3b82f6', 'signalColor': '#3b82f6', 'signalTextColor': '#3b82f6', 'labelBoxBkgColor': '#1e293b', 'labelBoxBorderColor': '#60a5fa', 'labelTextColor': '#f8fafc', 'loopTextColor': '#3b82f6' }}}%%
sequenceDiagram
    participant Op as Operador API
    participant OS as OrderService
    participant Pub as WebhookPublisher
    participant DB as MySQL

    Op->>OS: PATCH orders status
    OS->>DB: BEGIN TRANSACTION
    OS->>DB: Valida transição e estoque
    OS->>DB: Atualiza order e history
    OS->>Pub: publishWebhookEvent
    Pub->>DB: Busca webhooks ativos
    alt Nenhum webhook escuta status
        Pub-->>OS: Retorna sem inserir
    else Webhooks compatíveis encontrados
        Pub->>Pub: Monta snapshot enxuto
        alt Payload maior que 64KB
            Pub-->>OS: Erro WEBHOOK_PAYLOAD_TOO_LARGE
            OS->>DB: ROLLBACK
            OS-->>Op: 422 Unprocessable Entity
        else Payload válido
            Pub->>DB: INSERT webhook_outbox
            OS->>DB: COMMIT
            OS-->>Op: 200 OK
        end
    end
```

**Regras operacionais do fluxo:**
1. `publishWebhookEvent(tx, order, fromStatus, toStatus)` consulta em `webhooks` todos os cadastros com `customerId = order.customerId` e `active = true`.
2. Filtra em memória os webhooks cujo array `events` inclui `toStatus`. Se nenhum corresponder, retorna imediatamente sem gravar linha na outbox (`[09:34] Bruno/Diego`).
3. Para cada webhook compatível, gera um `event_id` (UUID v4) e monta o snapshot JSON enxuto (sem `items`).
4. Calcula `Buffer.byteLength(JSON.stringify(payload), 'utf8')`. Caso ultrapasse `65536` bytes (64 KB), lança `WebhookPayloadTooLargeError` (`WEBHOOK_PAYLOAD_TOO_LARGE`), **sem truncar**, abortando a transação (`[09:23]–[09:24] Sofia/Diego/Larissa`).
5. Insere os registros em `webhook_outbox` com `status = 'PENDING'`, `attempts = 0` e `nextRetryAt = now()` usando o mesmo `tx`.

### 6.2 Processamento pelo Worker, Retry e Movimentação para DLQ

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e3a8a', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#60a5fa', 'lineColor': '#3b82f6', 'secondaryColor': '#0f766e', 'tertiaryColor': '#1e293b', 'edgeLabelBackground': '#1e293b', 'textColor': '#f8fafc' }}}%%
flowchart TD
    Tick["Polling a cada 2s"] --> Fetch["Buscar lote pendente"]
    Fetch --> HasItems{"Lote vazio"}
    HasItems -->|Sim| Sleep["Aguardar 2s"]
    HasItems -->|Não| MarkProc["Marcar PROCESSING"]
    MarkProc --> Sign["Assinar HMAC-SHA256"]
    Sign --> Send["HTTP POST timeout 10s"]
    Send --> LogDel["Gravar webhook_deliveries"]
    LogDel --> CheckRes{"HTTP 2xx"}
    CheckRes -->|Sim| MarkDone["Marcar DELIVERED"]
    CheckRes -->|Não| CheckMax{"Tentativas menor 5"}
    CheckMax -->|Sim| Schedule["Agendar backoff exponencial"]
    CheckMax -->|Não| MoveDLQ["Mover para webhook_dead_letter"]
    MarkDone --> Fetch
    Schedule --> Fetch
    MoveDLQ --> Fetch
    Sleep --> Tick
```

**Passo a passo do loop em `src/worker.ts` → `webhook.processor.ts`:**
1. A cada **2 segundos**, o processo single-worker executa uma query em `webhook_outbox` buscando um lote pequeno (ex.: `take: 20`) onde `status = 'PENDING'` e `nextRetryAt <= now()`, ordenado por `createdAt ASC` (usando o índice em `(status, nextRetryAt, createdAt)`).
2. Para cada item do lote (processado em ordem para preservar ordenação implícita por `order_id`):
   - Marca o registro como `PROCESSING`.
   - Carrega o cadastro ativo do webhook (`url`, `secret`, `previousSecret`, `previousSecretExpiresAt`). Se o webhook foi desativado após o enfileiramento, registra o motivo e move o evento para `webhook_dead_letter` para rastreabilidade operacional.
   - Gera `timestamp = new Date().toISOString()` (ISO 8601, conforme seção 7.8) e calcula `HMAC-SHA256` sobre o corpo bruto UTF-8 serializado do snapshot usando `secret`.
   - Dispara `POST <webhook.url>` via `fetch` nativo do Node 20 com `AbortSignal.timeout(10_000)` e headers obrigatórios.
   - Mede `durationMs` com `process.hrtime.bigint()` (mesmo padrão de `src/middlewares/request-logger.middleware.ts:10-13`).
   - Persiste a tentativa em `webhook_deliveries`.
3. **Em caso de sucesso (`200 <= status < 300`):** atualiza `webhook_outbox.status = 'DELIVERED'` e emite log estruturado `webhook_delivery_succeeded`.
4. **Em caso de falha (status `< 200` ou `>= 300`, erro de rede/DNS/TLS ou timeout > 10s):**
   - Incrementa `attempts`.
   - Se `attempts <= 5` (ou seja, ainda restam retentativas dentro das 5 previstas após a tentativa inicial): calcula `nextRetryAt = now + BACKOFF_SCHEDULE[attempts - 1]` (`1m`, `5m`, `30m`, `2h`, `12h`), atualiza `status = 'PENDING'` e `lastError`, e emite log `webhook_delivery_retry_scheduled`.
   - Se esgotadas as 5 retentativas: dentro de uma transação Prisma, cria o registro em `webhook_dead_letter` (com `originalEventId`, `payload`, `failureReason`, `attempts`, `failedAt`) e marca `webhook_outbox.status = 'FAILED'`, emitindo log `webhook_delivery_moved_to_dlq`.

### 6.3 Replay Manual de DLQ (`ADMIN`)

1. Usuário autenticado com papel `ADMIN` chama `POST /api/v1/admin/webhooks/dead-letter/:id/replay`.
2. Os middlewares `authenticate` e `requireRole('ADMIN')` validam o token e a permissão (`401` / `403` caso inválidos).
3. Dentro de uma transação Prisma:
   - Busca o registro em `webhook_dead_letter` (`404 WEBHOOK_DEAD_LETTER_NOT_FOUND` se inexistente).
   - Verifica se o webhook associado ainda existe (`404 WEBHOOK_NOT_FOUND`) e se o item não está atualmente em reprocessamento pendente (`409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`).
   - Reinsere (ou reativa) o evento na `webhook_outbox` com `status = 'PENDING'`, `attempts = 0`, `nextRetryAt = now()`, **preservando o `originalEventId`** no `X-Event-Id` para que a deduplicação do cliente continue íntegra.
   - Atualiza `replayedAt = now()` e `replayedById = req.user.id` na `webhook_dead_letter`.
4. Registra log de auditoria obrigatório (`logger.info({ action: 'webhook_dlq_replayed', deadLetterId, eventId, webhookId, actorUserId: req.user.id, actorEmail: req.user.email, requestId: req.id })`).

### 6.4 Rotação de Secret com Grace Period de 24h

1. Ao chamar `POST /api/v1/webhooks/:id/rotate-secret`, o serviço gera uma nova secret aleatória (`crypto.randomBytes(32).toString('hex')`).
2. Move a `secret` atual para `previousSecret`, grava `previousSecretExpiresAt = now + 24h` e persiste a nova `secret`.
3. **Convivência durante as 24 horas:** Enquanto `previousSecret != null && now < previousSecretExpiresAt`, o OMS inclui no header `X-Signature` a assinatura calculada com a secret nova e, separada por vírgula com prefixo de versão (`v1=<hmac_nova>,v0=<hmac_antiga>`), permitindo que o cliente continue validando com a secret antiga até migrar para a nova sem downtime.
4. Após 24 horas (`now >= previousSecretExpiresAt`), o worker ignora `previousSecret` (envia apenas `v1=<hmac_nova>`) e o valor expirado deixa de ser aceito/assinado.

---

## 7. Contratos Públicos

Todos os endpoints da API seguem o prefixo `/api/v1` definido em `src/app.ts:67`, exigem header `Authorization: Bearer <jwt>` (`authenticate`) e retornam `Content-Type: application/json` e `X-Request-Id`.

### 7.1 `POST /api/v1/webhooks` — Cadastrar Webhook

- **Autorização:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Semântica:** Cadastra um novo endpoint outbound para um `customerId` existente, gera `secret` única no servidor e a retorna **somente nesta resposta**. URL obrigatoriamente `https://`.

**Request:**
```json
{
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://api.atlascomercial.com.br/webhooks/oms",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response `201 Created`:**
```json
{
  "id": "8c1f2e70-6f3b-4c5a-9b21-1a2b3c4d5e6f",
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://api.atlascomercial.com.br/webhooks/oms",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "secret": "<secret-gerada-pelo-servidor-64-hex>",
  "active": true,
  "createdAt": "2026-11-26T12:00:00.000Z",
  "updatedAt": "2026-11-26T12:00:00.000Z"
}
```

**Status codes:** `201 Created`, `400 Bad Request` (`VALIDATION_ERROR` / `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_EVENTS`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_CUSTOMER_NOT_FOUND`).

---

### 7.2 `GET /api/v1/webhooks` — Listar Webhooks por Cliente

- **Autorização:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Query params:** `customerId` (UUID opcional para filtrar os webhooks de um cliente específico, seguindo o padrão de `listOrdersQuerySchema`), `active` (boolean opcional), `page` (int ≥ 1, default `1`), `pageSize` (int 1–100, default `20`).
- **Semântica:** Lista configurações paginadas usando `paginated()` de `src/shared/http/response.ts`. **Nunca retorna o valor em claro de `secret` ou `previousSecret`.**

**Request:**
`GET /api/v1/webhooks?customerId=550e8400-e29b-41d4-a716-446655440000&page=1&pageSize=20`

**Response `200 OK`:**
```json
{
  "data": [
    {
      "id": "8c1f2e70-6f3b-4c5a-9b21-1a2b3c4d5e6f",
      "customerId": "550e8400-e29b-41d4-a716-446655440000",
      "url": "https://api.atlascomercial.com.br/webhooks/oms",
      "events": ["PAID", "SHIPPED", "DELIVERED"],
      "active": true,
      "previousSecretExpiresAt": null,
      "createdAt": "2026-11-26T12:00:00.000Z",
      "updatedAt": "2026-11-26T12:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

**Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`.

---

### 7.3 `PATCH /api/v1/webhooks/:id` — Editar Webhook

- **Autorização:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Semântica:** Atualiza parcialmente `url` (validando `https://`), `events` (lista não vazia de `OrderStatus`) e/ou `active`. Não permite alterar `secret` diretamente (usar rotação).

**Request:**
```json
{
  "url": "https://api.atlascomercial.com.br/v2/webhooks/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response `200 OK`:**
```json
{
  "id": "8c1f2e70-6f3b-4c5a-9b21-1a2b3c4d5e6f",
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://api.atlascomercial.com.br/v2/webhooks/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "previousSecretExpiresAt": null,
  "createdAt": "2026-11-26T12:00:00.000Z",
  "updatedAt": "2026-11-26T12:15:00.000Z"
}
```

**Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR` / `WEBHOOK_INVALID_URL`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 7.4 `DELETE /api/v1/webhooks/:id` — Remover Webhook

- **Autorização:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Semântica:** Remove a configuração de webhook pelo UUID. Novos eventos do cliente deixam de ser enfileirados para esse endpoint.

**Request:**
`DELETE /api/v1/webhooks/8c1f2e70-6f3b-4c5a-9b21-1a2b3c4d5e6f` (sem body)

**Response `204 No Content`:** (corpo vazio)

**Status codes:** `204 No Content`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 7.5 `POST /api/v1/webhooks/:id/rotate-secret` — Rotacionar Secret (Grace Period 24h)

- **Autorização:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Semântica:** Gera nova secret para o endpoint, mantém a anterior válida em paralelo por **24 horas** e retorna a nova secret uma única vez.

**Request:**
`POST /api/v1/webhooks/8c1f2e70-6f3b-4c5a-9b21-1a2b3c4d5e6f/rotate-secret` (corpo `{}` ou vazio)

**Response `200 OK`:**
```json
{
  "id": "8c1f2e70-6f3b-4c5a-9b21-1a2b3c4d5e6f",
  "secret": "<nova-secret-gerada-pelo-servidor-64-hex>",
  "previousSecretExpiresAt": "2026-11-27T12:30:00.000Z",
  "rotatedAt": "2026-11-26T12:30:00.000Z"
}
```

**Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 7.6 `GET /api/v1/webhooks/:id/deliveries` — Histórico de Entregas

- **Autorização:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Query params:** `limit` (int 1–100, default `100` — limite máximo de 100 entregas recentes conforme requisito `[09:34] Marcos`).
- **Semântica:** Retorna as últimas até 100 tentativas de entrega ordenadas da mais recente para a mais antiga, exibindo status de sucesso/falha, payload enviado, resposta recebida e tempo de resposta (`durationMs`).

**Request:**
`GET /api/v1/webhooks/8c1f2e70-6f3b-4c5a-9b21-1a2b3c4d5e6f/deliveries?limit=100`

**Response `200 OK`:**
```json
{
  "data": [
    {
      "id": "2a4e8c10-91ab-4d1e-8c01-f9a2b3c4d5e6",
      "webhookId": "8c1f2e70-6f3b-4c5a-9b21-1a2b3c4d5e6f",
      "eventId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
      "attempt": 1,
      "success": true,
      "requestPayload": {
        "event_id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
        "event_type": "order.status_changed",
        "timestamp": "2026-11-26T12:35:00.120Z",
        "order_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
        "order_number": "ORD-000042",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "550e8400-e29b-41d4-a716-446655440000",
        "total_cents": 15900
      },
      "responseStatus": 200,
      "responseBody": "{\"received\":true}",
      "errorMessage": null,
      "durationMs": 142,
      "createdAt": "2026-11-26T12:35:01.890Z"
    }
  ]
}
```

**Status codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 7.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — Replay Manual de DLQ

- **Autorização:** Exclusiva para role `ADMIN` (`authenticate` + `requireRole('ADMIN')`).
- **Semântica:** Recoloca o evento da `webhook_dead_letter` na `webhook_outbox` com status `PENDING`, preservando `originalEventId` e registrando auditoria com o usuário administrador que disparou o replay.

**Request:**
`POST /api/v1/admin/webhooks/dead-letter/7f9c12ab-34de-45fa-89bc-0123456789ab/replay` (corpo `{}` ou vazio)

**Response `202 Accepted`:**
```json
{
  "deadLetterId": "7f9c12ab-34de-45fa-89bc-0123456789ab",
  "outboxEventId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "webhookId": "8c1f2e70-6f3b-4c5a-9b21-1a2b3c4d5e6f",
  "status": "PENDING",
  "replayedById": "0f1e2d3c-4b5a-4678-9abc-def012345678",
  "replayedAt": "2026-11-26T18:10:00.000Z"
}
```

**Status codes:** `202 Accepted`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `403 Forbidden` (`FORBIDDEN` — operador sem role `ADMIN`), `404 Not Found` (`WEBHOOK_DEAD_LETTER_NOT_FOUND` / `WEBHOOK_NOT_FOUND`), `409 Conflict` (`WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`).

---

### 7.8 Contrato Outbound (OMS Worker → Endpoint do Cliente B2B)

**Método e destino:** `POST <webhook.url>` (TLS/HTTPS obrigatório, timeout de 10 segundos).

**Headers enviados:**
| Header | Exemplo / Formato | Finalidade |
| --- | --- | --- |
| `Content-Type` | `application/json` | Tipo do corpo da requisição |
| `X-Event-Id` | `d290f1ee-6c54-4b01-90e6-d701748f0851` | UUID imutável do evento para deduplicação (`at-least-once`) |
| `X-Webhook-Id` | `8c1f2e70-6f3b-4c5a-9b21-1a2b3c4d5e6f` | Identifica qual cadastro de webhook originou o disparo |
| `X-Timestamp` | `2026-11-26T12:35:01.748Z` | Timestamp ISO 8601 do envio para detecção de *replay attack* |
| `X-Signature` | `v1=<hex_hmac_sha256>` (ou `v1=<hex_nova>,v0=<hex_antiga>` durante grace period de 24h) | Assinatura `HMAC-SHA256(secret, rawBody)` em hexadecimal; comparação em tempo constante (`timingSafeEqual`) recomendada ao cliente |

**Payload JSON (enxuto, sem `items`, limite máximo de 64 KB):**
```json
{
  "event_id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-26T12:35:00.120Z",
  "order_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "order_number": "ORD-000042",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "550e8400-e29b-41d4-a716-446655440000",
  "total_cents": 15900
}
```

**Critério de sucesso esperado do cliente:** responder HTTP `2xx` em menos de 10 segundos e deduplicar por `X-Event-Id`.

---

## 8. Matriz de Erros Previstos (`WEBHOOK_*`)

Todos os erros de domínio estendem `AppError` (`src/shared/errors/app-error.ts`) e seguem o prefixo obrigatório `WEBHOOK_` (`[09:28]–[09:29] Bruno/Larissa`), sendo serializados automaticamente pelo `errorMiddleware` (`src/middlewares/error.middleware.ts`):

| Código (`errorCode`) | HTTP Status | Classe Base (`AppError`) | Cenário de Ocorrência | Comportamento Esperado |
| --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | `404` | `NotFoundError` / `AppError` | `GET .../deliveries`, `PATCH`, `DELETE`, `rotate-secret` ou `replay` com `webhookId` inexistente | Retorna `404` sem alterar estado |
| `WEBHOOK_INVALID_URL` | `400` | `BadRequestError` | Cadastro ou edição com URL que não inicia em `https://` ou formato inválido | Recusado na validação Zod / serviço (`[09:23] Sofia`) |
| `WEBHOOK_INVALID_EVENTS` | `400` | `BadRequestError` | Lista `events` vazia ou contendo status fora de `OrderStatus` | Recusado na validação Zod |
| `WEBHOOK_SECRET_REQUIRED` | `500` / `400` | `AppError` | Tentativa interna de assinar/registrar webhook sem secret válida presente (`[09:28] Bruno`) | Impede disparo sem assinatura HMAC válida e registra erro |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | `404` | `NotFoundError` / `AppError` | `POST /api/v1/webhooks` informando `customerId` inexistente na tabela `customers` | Rejeita criação com `404` |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | `422` | `UnprocessableEntityError` | Snapshot serializado excede **64 KB (65.536 bytes)** durante `publishWebhookEvent` | Lança erro sem truncar payload e provoca rollback da transação (`[09:23]–[09:24]`) |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | `404` | `NotFoundError` / `AppError` | `POST .../dead-letter/:id/replay` com ID inexistente em `webhook_dead_letter` | Retorna `404` |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | `409` | `ConflictError` | Tentativa de replay para item de DLQ cujo evento já foi reenfileirado e ainda está `PENDING`/`PROCESSING` na outbox | Impede duplicação acidental de replay simultâneo |
| `WEBHOOK_DELIVERY_TIMEOUT` | N/A (Worker) | Código interno registrado em `webhook_deliveries` / `webhook_dead_letter` | Endpoint do cliente não responde dentro de **10 segundos** | Trata como falha, grava tentativa e agenda próximo retry (ou move para DLQ) |
| `WEBHOOK_DELIVERY_FAILED` | N/A (Worker) | Código interno registrado em `webhook_deliveries` / `webhook_dead_letter` | Endpoint do cliente retorna HTTP não-`2xx` ou erro de rede/DNS/TLS | Trata como falha, grava `responseStatus`/`errorMessage` e agenda próximo retry (ou move para DLQ) |

> Erros genéricos de autenticação/autorização (`UNAUTHORIZED` 401, `FORBIDDEN` 403) e validação estrutural Zod (`VALIDATION_ERROR` 400) continuam sendo emitidos diretamente pelos middlewares existentes (`auth.middleware.ts`, `validate.middleware.ts`, `error.middleware.ts`).

---

## 9. Estratégias de Resiliência

### 9.1 Timeouts
- Cada requisição HTTP outbound do worker utiliza timeout rígido de **10 segundos** (`AbortSignal.timeout(10_000)`). Respostas acima desse teto são abortadas e classificadas como `WEBHOOK_DELIVERY_TIMEOUT` para retry (`[09:42] Diego`).

### 9.2 Política de Retry e Backoff Exponencial
Após falha na entrega inicial, o worker agenda até **5 retentativas** na seguinte progressão fixa (`[09:16]–[09:17] Diego/Larissa`):

| Retentativa | Atraso após falha anterior | Tempo acumulado aproximado |
| --- | --- | --- |
| 1ª retentativa | `1 minuto` | `1m` |
| 2ª retentativa | `5 minutos` | `6m` |
| 3ª retentativa | `30 minutos` | `36m` |
| 4ª retentativa | `2 horas` | `2h 36m` |
| 5ª retentativa | `12 horas` | `14h 36m` (~15 horas) |
| Após falha da 5ª | Movido para `webhook_dead_letter` | Falha permanente |

### 9.3 Fallback e Recuperação
- **DLQ dedicada (`webhook_dead_letter`):** Nenhum evento é descartado silenciosamente; payload, motivo da falha e timestamp ficam persistidos para diagnóstico.
- **Replay manual (`ADMIN`):** Recuperação controlada via `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, mantendo `X-Event-Id` original.
- **Ausência de fallback por e-mail nesta fase:** Explicitamente fora de escopo (`[09:37] Larissa`); monitoramento de crescimento da DLQ substitui alertas por e-mail ao cliente nesta fase.

### 9.4 Resiliência do Processo Worker e Limitações Conhecidas
- **Isolamento de processo:** `src/worker.ts` executa fora do processo HTTP (`src/server.ts`); restarts da API não interrompem entregas em curso.
- **Graceful shutdown:** Ao receber `SIGINT` ou `SIGTERM`, o worker interrompe o agendamento de novos polls, aguarda a finalização do evento em processamento e chama `prisma.$disconnect()` (seguindo `src/server.ts:13-21`).
- **Recuperação de eventos presos em `PROCESSING`:** Em caso de crash abrupto (`SIGKILL`) do processo worker durante um envio, eventos que permanecerem em `PROCESSING` por tempo superior a um limiar seguro (ex.: > 60s, bem acima do timeout HTTP de 10s) podem ser recuperados pelo worker na inicialização/polling retornando-os para `PENDING` (coberto pela semântica `at-least-once`).
- **Ordenação:** Garantida implicitamente por `order_id` enquanto operar em **single-worker** lendo por `created_at`. Não existe garantia de ordenação global, e eventos em retry podem ser entregues após eventos subsequentes bem-sucedidos (`[09:12]–[09:13]`).

---

## 10. Observabilidade

### 10.1 Logs Estruturados (Pino)
Reutiliza `src/shared/logger/index.ts` (JSON estruturado com `timestamp` ISO e `service: 'order-management-api'`). O worker cria um child logger com `{ component: 'webhook-worker' }`.

**Eventos de log obrigatórios:**
- `webhook_event_enqueued` (`info`): `requestId`, `orderId`, `customerId`, `eventId`, `webhookId`, `fromStatus`, `toStatus`.
- `webhook_delivery_succeeded` (`info`): `eventId`, `webhookId`, `orderId`, `attempt`, `responseStatus`, `durationMs`.
- `webhook_delivery_retry_scheduled` (`warn`): `eventId`, `webhookId`, `orderId`, `attempt`, `nextRetryAt`, `responseStatus`, `errorCode`, `durationMs`.
- `webhook_delivery_moved_to_dlq` (`error`): `eventId`, `deadLetterId`, `webhookId`, `orderId`, `attempts`, `failureReason`.
- `webhook_dlq_replayed` (`info`, **auditoria obrigatória** `[09:36] Sofia`): `requestId`, `deadLetterId`, `eventId`, `webhookId`, `actorUserId`, `actorEmail`.
- `webhook_secret_rotated` (`info`): `requestId`, `webhookId`, `actorUserId`, `previousSecretExpiresAt` (sem jamais logar a secret).

**Segurança de logs:** Estender `redactPaths` em `src/shared/logger/index.ts` com `'*.secret'`, `'*.previousSecret'`, `'*.signature'` e `'req.headers["x-signature"]'` para censurar valores com `'[REDACTED]'`.

### 10.2 Métricas
Métricas recomendadas para instrumentação do worker e da API (exportáveis para o stack de monitoramento da operação):
- **Counters:**
  - `webhook_events_enqueued_total` (labels: `to_status`)
  - `webhook_deliveries_total` (labels: `result=success|failure`, `http_status_class=2xx|4xx|5xx|timeout|network_error`)
  - `webhook_retries_scheduled_total` (labels: `attempt`)
  - `webhook_dlq_events_total`
  - `webhook_dlq_replays_total`
- **Histograms:**
  - `webhook_delivery_http_duration_ms` (duração da chamada HTTP outbound — referência de timeout em 10.000 ms)
  - `webhook_end_to_end_latency_ms` (diferença entre `outbox.createdAt` e conclusão da entrega bem-sucedida — monitoramento direto do SLA `< 10.000 ms`)
- **Gauges:**
  - `webhook_outbox_pending_count` (profundidade da fila pendente)
  - `webhook_dead_letter_count` (volume acumulado aguardando análise/replay)

### 10.3 Tracing e Correlação Ponta a Ponta
- Na camada HTTP, preserva-se o `X-Request-Id` já injetado por `src/middlewares/request-logger.middleware.ts`.
- Na fronteira assíncrona (transação `changeStatus` → `webhook_outbox` → `src/worker.ts` → requisição outbound → `webhook_deliveries` → `webhook_dead_letter`), a correlação ponta a ponta é mantida pelos identificadores `event_id` (`X-Event-Id`), `webhook_id` (`X-Webhook-Id`) e `order_id`, propagados em todos os logs e registros de banco. Caso um tracer distribuído (ex.: OpenTelemetry) seja acoplado futuramente, cada ciclo de entrega do worker cria um span associado ao `event_id` e `order_id`.

---

## 11. Dependências e Compatibilidade

### Dependências Técnicas (Zero novas bibliotecas obrigatórias)
Todas as capacidades necessárias já existem no runtime e em `package.json`:
- **Node.js `>=20`**: fornece `fetch`, `AbortSignal.timeout` e módulo nativo `node:crypto` (`createHmac`, `randomBytes`, `timingSafeEqual`).
- **Bibliotecas existentes**: `@prisma/client` (`5.22.0`), `express` (`4.21.1`), `zod` (`3.23.8`), `pino` (`9.5.0`), `uuid` (`11.0.3`), `jsonwebtoken` (`9.0.2`), `vitest` (`2.1.4`) e `supertest` (`7.0.0`).
- **Infraestrutura:** Mesmo MySQL 8.0 (`DATABASE_URL` em `src/config/env.ts`) e adição de um novo script `"worker": "node --env-file=.env dist/worker.js"` (e `"worker:dev": "tsx watch --env-file=.env src/worker.ts"`) em `package.json`.

### Compatibilidade
- **API existente:** 100% retrocompatível. Nenhuma rota existente (`/api/v1/orders`, `/api/v1/customers`, `/api/v1/users`, `/api/v1/products`, `/api/v1/auth`) altera seu contrato de entrada ou saída.
- **Banco de dados:** Migração Prisma estritamente aditiva (4 novas tabelas e enum `WebhookOutboxStatus`), sem alteração destrutiva nas tabelas atuais.

### Dependências Organizacionais e Cronograma
- **Estimativa total:** 3 sprints (`[09:46] Larissa`):
  1. Modelagem de outbox e DLQ (~1 sprint).
  2. Worker, polling e retry com backoff (~1 sprint).
  3. CRUD de configuração, deliveries, integração no `OrderService`, HMAC/schemas/validações e testes ponta a ponta (~1 sprint incluindo revisão).
- **Revisão de segurança obrigatória:** Reservar **pelo menos 2 dias úteis** para a Sofia revisar implementação de HMAC-SHA256 e geração/rotação de secrets antes do deploy (`[09:46]–[09:47] Sofia/Larissa`).
- **Documentação para clientes:** Marcos publicará no portal de desenvolvedor as instruções de integração via API, verificação HMAC e deduplicação obrigatória por `X-Event-Id` (`[09:26]`, `[09:40] Marcos`).

---

## 12. Critérios de Aceite Técnicos

1. **Atomicidade comprovada:** Em teste de integração, uma falha simulada em `publishWebhookEvent` dentro de `OrderService.changeStatus` reverte a atualização de `orders.status`, `order_status_history` e estoque; um `InsufficientStockError` não grava nada em `webhook_outbox`.
2. **Filtragem na inserção:** Mudanças para status não listados em `webhook.events` (ou de webhooks com `active = false`) não geram linhas em `webhook_outbox`.
3. **Snapshot imutável e limite de 64 KB:** O payload gravado na outbox não contém `items`, reflete o estado no instante da transição mesmo após mutações posteriores do pedido e falha com `WEBHOOK_PAYLOAD_TOO_LARGE` (sem truncar) se exceder 64 KB.
4. **Entrega e SLA:** O processo `src/worker.ts` entrega um evento pendente em `< 10 segundos` (polling de 2s) com todos os 5 headers obrigatórios (`Content-Type`, `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`).
5. **Segurança HMAC e TLS:** URLs `http://` são rejeitadas com `WEBHOOK_INVALID_URL` (`400`); assinatura `X-Signature` é verificável com HMAC-SHA256 sobre o corpo bruto; rotação mantém a secret anterior válida por 24 horas e invalida após expiração; secrets nunca aparecem em respostas de listagem nem nos logs Pino.
6. **Retry, Timeout e DLQ:** Endpoints lentos (`> 10s`) ou retornando não-`2xx` disparam 5 retentativas com backoff `1m / 5m / 30m / 2h / 12h` e movem o evento para `webhook_dead_letter` após a 5ª falha.
7. **Histórico e Replay RBAC:** `GET /api/v1/webhooks/:id/deliveries` retorna até 100 entregas recentes com payload, resposta e `durationMs`; `POST /api/v1/admin/webhooks/dead-letter/:id/replay` retorna `403` para `OPERATOR`, `202` para `ADMIN`, preserva `X-Event-Id` e emite log de auditoria com `actorUserId`.
8. **Gate de segurança:** Código de HMAC e geração/rotação de secrets aprovado na revisão da Sofia (≥ 2 dias úteis antes do deploy).

---

## 13. Riscos e Mitigação

| Risco Técnico | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| **Rollback inesperado em `OrderService.changeStatus` por falha na outbox** | Baixa | Alto | Manter `publishWebhookEvent` enxuto e determinístico, cobrir com testes de integração na transação Prisma e monitorar erros transacionais. |
| **Acúmulo de registros na `webhook_outbox` degradando o polling** | Média | Médio | Índices compostos em `(status, nextRetryAt, createdAt)`, leitura em batches pequenos, isolamento de falhas permanentes na `webhook_dead_letter` e planejamento pós-MVP para arquivamento após 30 dias. |
| **Crash do worker deixando eventos presos em `PROCESSING`** | Baixa | Médio | Graceful shutdown em `SIGINT`/`SIGTERM` aguardando o item em curso + rotina de recuperação de registros `PROCESSING` expirados no início/ciclo do worker. |
| **Vazamento de secret em logs ou respostas da API** | Baixa | Alto | Nunca retornar `secret` fora de `POST /webhooks` e `POST /rotate-secret`; adicionar `*.secret` e `*.previousSecret` ao `redactPaths` do Pino; revisão obrigatória de segurança da Sofia (≥ 2 dias úteis). |
| **Burst de eventos sobrecarregando servidor de cliente sem rate limiting** | Média | Médio | Documentado como questão em aberto (`[09:38]–[09:39]`); leitura controlada em batch pequeno no single-worker reduz rajadas iniciais enquanto monitoramos métricas de timeout/429 para decidir sobre rate limiting futuro. |
| **Cliente não implementar deduplicação por `X-Event-Id`** | Média | Médio | Destacar garantia `at-least-once` e exemplos de deduplicação no portal de desenvolvedor (`[09:26] Marcos`) antes do onboarding de Atlas Comercial, MaxDistribuição e Nova Cargo. |
