# ADR-007: Snapshot do Payload Enxuto na Inserção da Outbox e Chaves UUID

## Status

Aceito — definido na reunião técnica de arquitetura e alinhamento final pós-call (quinta-feira, 09:43–09:52).

**Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior, Plataforma), Bruno (Engenheiro Pleno, Pedidos), Marcos (PM).

## Contexto

Ao detalhar a modelagem da tabela `webhook_outbox` e o contrato do evento entregue aos clientes, duas decisões de modelagem precisaram ser fechadas:
1. **Momento de renderização do payload:** persistir na outbox o JSON já renderizado no instante da mudança de status, ou gravar apenas `order_id` e montar o payload dinamicamente no momento em que o worker realizar o disparo HTTP.
2. **Tipo de identificador primário:** utilizar chave auto-incremental inteira ou UUID nas novas tabelas de webhooks, considerando que todas as entidades de domínio existentes em [prisma/schema.prisma](../../prisma/schema.prisma) (`User`, `Customer`, `Product`, `Order`, `OrderItem`, `OrderStatusHistory`) utilizam `@id @default(uuid()) @db.Char(36)`.

Adicionalmente, foi definido um teto de segurança de **64 KB** para o payload do webhook (`[09:24] Diego`, `[09:24] Larissa`), com erro explícito (sem truncamento) caso ultrapassado.

## Decisão

1. **Snapshot renderizado na inserção:** O payload JSON do evento é renderizado e persistido como **snapshot imutável** na `webhook_outbox` no momento exato da transação de `OrderService.changeStatus`.
2. **Payload enxuto (sem lista de `items`) e limite de 64 KB:** O snapshot contém apenas os metadados do evento e campos básicos do pedido (`event_id`, `event_type: "order.status_changed"`, `timestamp` em ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents`). Caso o cliente precise dos itens completos, consulta `GET /api/v1/orders/:id`. Payloads acima de **64 KB** falham com erro explícito, sem truncamento.
3. **Chaves primárias UUID:** As novas tabelas do módulo de webhooks (`webhooks`, `webhook_outbox`, `webhook_dead_letter` e registros de entregas) utilizam **UUID** (`Char(36)`), mantendo uniformidade com o schema Prisma do projeto e servindo diretamente como `X-Event-Id` / `X-Webhook-Id`.

## Alternativas Consideradas

### 1. Guardar apenas `order_id` na outbox e renderizar o payload na hora do envio (lazy rendering)
- **Prós:** Menor espaço ocupado por linha na tabela `webhook_outbox`.
- **Contras:** Se o pedido sofrer novas alterações de status ou dados antes do envio (ou durante um retry/replay horas depois), o worker consultaria o estado mais recente do pedido e enviaria um payload inconsistente com o momento em que a transição ocorreu; além disso, exigiria joins/queries adicionais no banco a cada tentativa de envio.
- **Motivo do descarte:** Gera inconsistência temporal nos eventos e efeitos colaterais indesejados em retries (`[09:51] Bruno`, `[09:52] Larissa`, `[09:52] Diego`).

### 2. Incluir todos os `items` do pedido no payload do webhook
- **Prós:** Evita que o cliente precise chamar `GET /api/v1/orders/:id` para obter detalhes dos itens.
- **Contras:** Infla o tamanho do payload na outbox, na DLQ, no histórico de deliveries e na rede, aproximando eventos grandes do limite de 64 KB.
- **Motivo do descarte:** Decidido manter o payload enxuto e delegar detalhamento sob demanda ao endpoint REST existente (`[09:43] Diego`, `[09:44] Bruno`).

### 3. IDs auto-incrementais inteiros na `webhook_outbox`
- **Prós:** Índice primário menor e ordenação natural por inteiro.
- **Contras:** Rompe a convenção de UUID adotada em todas as entidades de domínio do OMS e exige uma coluna extra separada para gerar o UUID do `X-Event-Id`.
- **Motivo do descarte:** Priorizada a padronização com o restante do projeto (`[09:51] Larissa`).

## Consequências

### Positivas
- **Fidelidade histórica do evento:** Mesmo em retries após horas ou replays manuais da DLQ, o payload entregue reflete exatamente o estado do pedido no instante da transição.
- **Worker mais simples e rápido:** O worker envia o payload já serializado e assina exatamente o mesmo corpo sem consultas extras à tabela `orders`.
- **Payload previsível e abaixo de 64 KB:** A exclusão de `items` mantém o tamanho do JSON pequeno e estável.
- **Consistência de schema e API:** Todos os identificadores (`webhookId`, `eventId`, `deliveryId`) seguem o padrão UUID validável via `z.string().uuid()`.

### Negativas e Trade-offs
- **Maior uso de armazenamento na outbox e DLQ:** Persistir o JSON renderizado ocupa mais espaço em disco do que armazenar apenas referências por ID — mitigado pelo payload enxuto sem `items` e pelo teto de 64 KB.
- **Chamada adicional do cliente quando precisar de itens:** Consumidores que necessitem dos itens do pedido precisarão executar um callback em `GET /api/v1/orders/:id`.
- **Ordenação explícita por `created_at`:** Como UUID v4 não é estritamente monotônico, o worker não pode ordenar por `id` e depende do índice em `(status, created_at)` conforme [ADR-001](./ADR-001-outbox-no-mysql.md) e [ADR-002](./ADR-002-worker-separado-em-polling.md).

## Rastreabilidade

- `TRANSCRICAO.md`: `[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`, `[09:43] Marcos`, `[09:43] Diego`, `[09:44] Bruno`, `[09:51] Diego`, `[09:51] Larissa`, `[09:51] Bruno`, `[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`
- Código base: `prisma/schema.prisma`, `src/modules/orders/order.schemas.ts`
