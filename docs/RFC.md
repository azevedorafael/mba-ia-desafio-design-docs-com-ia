# RFC-001: Sistema de Webhooks Outbound de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| **Autor** | Larissa (Tech Lead) |
| **Status** | Em Revisão (Alinhado em reunião técnica — aguardando revisão formal de design) |
| **Data** | 2026-11-26 |
| **Revisores** | Diego (Engenheiro Sênior, Plataforma), Bruno (Engenheiro Pleno, Pedidos), Sofia (Engenheira de Segurança), Marcos (Product Manager) |
| **Prazo alvo** | 3 sprints (incluindo ≥ 2 dias úteis de revisão de segurança antes do deploy; expectativa comercial: fim de novembro) |

---

## Resumo Executivo (TL;DR)

Propomos implementar um sistema de **webhooks outbound** no Order Management System (OMS) para notificar clientes B2B em menos de 10 segundos sobre mudanças de status de pedidos, eliminando o polling atual em `GET /api/v1/orders`.

A arquitetura baseia-se no padrão **Transactional Outbox no MySQL existente** — gravando o snapshot enxuto do evento dentro da mesma transação de `OrderService.changeStatus` — combinado com um **worker em processo Node.js separado** (`src/worker.ts`) fazendo polling a cada 2 segundos. A confiabilidade é garantida por semântica **at-least-once** (`X-Event-Id`), **5 tentativas de retry com backoff exponencial** (`1m`, `5m`, `30m`, `2h`, `12h`) e **Dead Letter Queue (DLQ)** em tabela dedicada com replay manual restrito a `ADMIN`. A segurança utiliza **TLS obrigatório (`https://`)** e **HMAC-SHA256** com secret única por endpoint e rotação com grace period de 24h. Todo o módulo reaproveita a estrutura, erros (`AppError` com prefixo `WEBHOOK_`), validação Zod, autenticação JWT/RBAC e logger Pino já existentes no OMS.

---

## Contexto e Problema

Atualmente, o OMS não possui qualquer mecanismo de eventos, filas ou notificações externas. Três clientes B2B estratégicos — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — formalizaram a necessidade de receber notificações em tempo quase real (definido junto ao produto como `< 10 segundos`) sempre que o status de um pedido mudar.

Hoje esses clientes executam polling periódico no endpoint `GET /api/v1/orders`, o que torna a integração lenta, onerosa e sujeita a atrasos operacionais. A Atlas Comercial sinalizou risco de migração para concorrente caso a capacidade não seja entregue até o fim do trimestre (com expectativa de entrega para o fim de novembro).

Do ponto de vista técnico, a transição de status em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) já executa uma transação crítica no MySQL envolvendo validação da máquina de estados (`src/modules/orders/order.status.ts`), atualização de `orders`, inserção em `order_status_history` e débito/reposição de estoque em `products`. Qualquer solução de notificação precisa preservar a atomicidade e o desempenho dessa transação sem introduzir infraestrutura desproporcional para um time pequeno.

---

## Proposta Técnica

> Esta seção apresenta a arquitetura geral proposta. Contratos HTTP completos, payloads, schemas detalhados, matriz de erros `WEBHOOK_*` e especificações de implementação estão detalhados no FDD ([docs/FDD.md](./FDD.md)).

### Visão Arquitetural

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#1e3a8a', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#60a5fa', 'lineColor': '#3b82f6', 'secondaryColor': '#0f766e', 'tertiaryColor': '#1e293b', 'edgeLabelBackground': '#1e293b', 'textColor': '#f8fafc' }}}%%
flowchart LR
    API["API OMS"] -->|Transação atômica| DB[("MySQL Outbox")]
    DB -->|Polling 2s| Worker["Webhook Worker"]
    Worker -->|HTTPS e HMAC| Client["Cliente B2B"]
    Worker -->|Após 5 retries| DLQ[("MySQL DLQ")]
    Admin["Usuário ADMIN"] -->|Replay manual| API
    DLQ -.->|Reenfileira pendente| DB
```

### Pilares da Solução

1. **Escopo direcional (Outbound Only):** O OMS apenas emite notificações para endpoints externos cadastrados; recebimento de webhooks inbound está fora de escopo.
2. **Persistência atômica via Transactional Outbox ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md), [ADR-007](./adrs/ADR-007-snapshot-de-payload-e-uuids-na-outbox.md)):**
   - Dentro da transação existente de `OrderService.changeStatus`, será invocada uma função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` recebendo o `Prisma.TransactionClient`.
   - A filtragem por status assinados pelos webhooks ativos do cliente ocorre no momento da inserção, evitando linhas desnecessárias.
   - O payload JSON enxuto (metadados do evento + dados básicos do pedido, sem lista de `items`, sujeito ao teto de 64 KB com erro explícito sem truncamento) é persistido já renderizado como snapshot imutável, usando chaves UUID no padrão de `prisma/schema.prisma`.
3. **Processamento assíncrono em processo isolado ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)):**
   - Novo entry-point `src/worker.ts` (`npm run worker`) com instância própria de `PrismaClient` conectada ao mesmo MySQL (`DATABASE_URL`).
   - Loop de polling a cada **2 segundos** consumindo eventos pendentes em pequenos lotes ordenados por `created_at` (índices em `status` e `created_at`).
   - Operação **single-worker** nesta fase, entregando ordenação implícita por `order_id` (sem garantia de ordenação global) e respeitando com folga a meta de `< 10 segundos`.
4. **Resiliência, retries e DLQ ([ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-event-id.md)):**
   - Timeout HTTP de **10 segundos** por tentativa.
   - **5 tentativas de retry** com backoff exponencial (`1m`, `5m`, `30m`, `2h`, `12h` — janela total próxima a 15h).
   - Esgotadas as tentativas, o evento é movido para a tabela dedicada `webhook_dead_letter` (payload, motivo da falha, timestamp), com reprocessamento manual via endpoint restrito a `ADMIN` e registro de auditoria.
   - Semântica **at-least-once** com UUID imutável em `X-Event-Id` para deduplicação pelo cliente.
5. **Segurança e autenticidade ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-por-endpoint.md)):**
   - Validação obrigatória de URL `https://` via Zod.
   - Assinatura **HMAC-SHA256** sobre o corpo da requisição no header `X-Signature`, acompanhada de `X-Timestamp` (mitigação de replay attack) e `X-Webhook-Id`.
   - Secret gerada pelo servidor e única por endpoint, com rotação via API oferecendo **grace period de 24 horas** para migração sem indisponibilidade.
6. **Superfície de API e reuso do OMS ([ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes.md)):**
   - Novo módulo `src/modules/webhooks/` seguindo o padrão dos demais módulos (`controller`, `service`, `repository`, `routes`, `schemas` + processador do worker).
   - Endpoints sob `/api/v1` autenticados via JWT existente (`authenticate`): CRUD de configuração de webhooks (`POST`, `GET` por `customerId`, `PATCH`, `DELETE`), rotação de secret, consulta de histórico das últimas 100 entregas (`GET /api/v1/webhooks/:id/deliveries`) e replay administrativo de DLQ (`POST /api/v1/admin/webhooks/dead-letter/:id/replay` com `requireRole('ADMIN')`).
   - Reuso de `AppError` (novos códigos com prefixo `WEBHOOK_`), `errorMiddleware`, `validate` (Zod), paginação e logger Pino.

---

## Alternativas Consideradas

| Alternativa descartada | Descrição | Trade-off que motivou o descarte | Referência |
| --- | --- | --- | --- |
| **Disparo HTTP síncrono no `OrderService.changeStatus`** | Enviar a requisição HTTP do webhook diretamente durante a atualização de status do pedido. | Acoplaria a transação crítica de pedidos e estoque à latência/disponibilidade de terceiros; clientes lentos travariam mudanças de status e clientes offline forçariam escolher entre rollback indevido do pedido ou perda do evento. | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) (`[09:04] Bruno`, `[09:06] Diego`) |
| **Fila externa com Redis Streams** | Publicar eventos em um broker Redis separado consumido pelo worker. | Introduziria nova infraestrutura (Redis Cluster) e custo operacional excessivo (*overengineering*) para um time pequeno, além de não resolver sozinho a atomicidade entre escrita no MySQL e publicação na fila. | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) (`[09:07] Larissa`, `[09:07] Diego`) |
| **Triggers do MySQL para notificação reativa** | Usar triggers SQL na tabela `webhook_outbox` para acordar o worker imediatamente. | MySQL não oferece `LISTEN/NOTIFY` nativo como PostgreSQL; triggers executam apenas SQL e exigiriam mecanismos improvisados e frágeis para notificar processos externos, enquanto polling de 2s atende `< 10s` com simplicidade. | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) (`[09:09] Diego`) |
| **Retry agressivo (3 tentativas) ou retry indefinido** | Encerrar após 3 tentativas (~30 min) ou retentar indefinidamente na outbox. | 3 tentativas descartariam eventos durante manutenções planejadas de ~2h já observadas em clientes; retry indefinido manteria eventos eternamente pendurados para clientes inativos. | [ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) (`[09:15]–[09:16] Diego`) |
| **Secret HMAC global única da plataforma** | Compartilhar uma única chave de assinatura entre todos os clientes. | Vazamento da secret em logs de um único cliente (incidente já ocorrido no passado) comprometeria a segurança de todos os clientes simultaneamente. | [ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-por-endpoint.md) (`[09:21] Sofia`, `[09:22] Diego`) |
| **Garantia *exactly-once*** | Coordenar produtor e consumidor para impedir qualquer entrega duplicada. | Complexidade distribuída bilateral desproporcional sobre HTTP; o padrão de mercado (Stripe, GitHub) é `at-least-once` com deduplicação via `X-Event-Id`. | [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-event-id.md) (`[09:25] Diego`) |

---

## Questões em Aberto

Os pontos abaixo foram levantados durante a reunião e permanecem em aberto ou conscientemente adiados para observação pós-lançamento:

1. **Rate limiting de envio outbound por cliente (`[09:38]–[09:39] Diego/Larissa`):** Caso um cliente tenha dezenas de mudanças de status em um único minuto (ex.: 50 eventos/min), o worker atual enviará todas as chamadas conforme drenar os lotes. Decidiu-se observar o comportamento em produção antes de introduzir controle de taxa por endpoint.
2. **Escala horizontal do worker e ordenação concorrente (`[09:12]–[09:13] Diego/Larissa`):** O desenho inicial é single-worker. Se o volume futuro exigir múltiplos workers em paralelo, será necessário definir entre particionamento por `order_id` ou lock pessimista, reavaliando o impacto sobre a ordenação por pedido.
3. **Política de arquivamento e retenção da `webhook_outbox` (`[09:08] Diego`):** Foi mencionado arquivar registros entregues após ~30 dias, mas a automação de retenção/expurgo ficou fora desta fase. Será preciso definir job periódico e política de retenção antes que o crescimento da tabela afete o banco.
4. **Endurecimento de permissões (RBAC) no CRUD de webhooks (`[09:36]–[09:37] Marcos/Sofia`):** Nesta primeira fase, qualquer usuário autenticado (`ADMIN` ou `OPERATOR`) poderá gerenciar configurações de webhooks (enquanto o replay de DLQ já exige `ADMIN`). Permanece em aberto restringir o CRUD ou associar escopo por cliente em revisões futuras.
5. **Itens explicitamente adiados para próximas fases (fora de escopo atual):**
   - Fallback por e-mail quando o webhook de um cliente falhar consecutivamente (ex.: 3 falhas seguidas) (`[09:37]–[09:38] Marcos/Larissa`).
   - Dashboard / painel visual de gestão de webhooks (projeto separado do time de frontend; clientes integrarão via API e documentação no portal de desenvolvedor) (`[09:39]–[09:40] Marcos/Larissa`).

---

## Impacto e Riscos

### Impacto no Sistema e na Operação
- **Código existente:** Alteração cirúrgica em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) para invocar `publishWebhookEvent(tx, ...)`, registro das novas rotas em `src/routes/index.ts` e composição em `src/app.ts`, além de extensão de `redactPaths` no Pino (`src/shared/logger/index.ts`) para evitar vazamento de secrets em log.
- **Banco de dados:** Migração Prisma adicionando tabelas de configuração de webhooks, `webhook_outbox`, histórico de entregas e `webhook_dead_letter`, com índices em `(status, created_at)` na outbox.
- **Infraestrutura / Deploy:** Inclusão de um segundo processo Node.js (`npm run worker` via `src/worker.ts`) com monitoramento de saúde, reinício automático e pool de conexões Prisma próprio no mesmo MySQL.
- **Cronograma e governança:** Estimativa de **3 sprints** (modelagem outbox/DLQ, worker/retry, CRUD/deliveries, integração `order.service` + testes ponta a ponta e segurança), com **reserva obrigatória de pelo menos 2 dias úteis para revisão de segurança pela Sofia** (foco em HMAC e geração de secrets) antes do deploy em produção.

### Principais Riscos e Mitigações

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| **Falha na inserção da outbox abortar mudança de status** | Alto — `PATCH /api/v1/orders/:id/status` retorna erro por rollback da transação. | Testes automatizados cobrindo `publishWebhookEvent` na transação, schema enxuto validado (< 64 KB) e observabilidade sobre falhas transacionais. |
| **Crescimento descontrolado da `webhook_outbox`** | Médio — degradação gradual do polling no MySQL. | Índices em `(status, created_at)`, leitura em lotes pequenos, separação de falhas permanentes na `webhook_dead_letter` e acompanhamento para implementar arquivamento pós-30 dias. |
| **Vazamento ou erro de implementação em HMAC/secret** | Alto — forjamento de webhooks ou comprometimento de credenciais. | Secret única por endpoint, rotação com grace period de 24h, redaction de secrets no Pino (`src/shared/logger/index.ts`) e revisão obrigatória de ≥ 2 dias úteis pela Sofia antes do go-live. |
| **Clientes não tratarem duplicidade (`at-least-once`)** | Médio — processamento duplicado de mudança de status no ERP do cliente. | Envio consistente de `X-Event-Id` em todas as tentativas e destaque explícito na documentação do portal de desenvolvedor (`[09:26] Marcos`). |
| **Atraso na janela comercial da Atlas Comercial** | Alto — risco de churn para concorrente. | Planejamento fechado em 3 sprints com revisão de segurança já encaixada no cronograma e escopo estritamente controlado (sem e-mail, dashboard ou rate limit nesta fase). |

---

## Decisões Relacionadas

Todas as decisões arquiteturais fechadas nesta proposta estão formalizadas individualmente nos ADRs abaixo:

- [ADR-001: Adoção do Padrão Transactional Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](./adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e DLQ em Tabela Separada](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)
- [ADR-004: Autenticação de Webhooks via HMAC-SHA256 com Secret por Endpoint e Rotação em 24h](./adrs/ADR-004-autenticacao-hmac-sha256-por-endpoint.md)
- [ADR-005: Garantia de Entrega At-Least-Once com Deduplicação via `X-Event-Id`](./adrs/ADR-005-entrega-at-least-once-com-event-id.md)
- [ADR-006: Reuso Máximo dos Padrões Arquiteturais e Componentes Existentes do Projeto](./adrs/ADR-006-reuso-dos-padroes-existentes.md)
- [ADR-007: Snapshot do Payload Enxuto na Inserção da Outbox e Chaves UUID](./adrs/ADR-007-snapshot-de-payload-e-uuids-na-outbox.md)
