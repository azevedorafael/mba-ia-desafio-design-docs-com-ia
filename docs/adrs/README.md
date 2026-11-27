# Architectural Decision Records (ADRs)

Este diretório armazena os ADRs (Architectural Decision Records) da feature **Sistema de Webhooks de Notificação de Pedidos**, estruturados no formato MADR (7 seções) com relacionamentos bidirecionais conforme o padrão do plugin `adrs-management` (`devfullcycle/claude-mkt-place`) e convenção de nomenclatura `ADR-NNN-titulo-em-kebab-case.md`.

## Índice

| ADR | Título | Status | Relacionamentos Principais |
| --- | --- | --- | --- |
| [ADR-001](./ADR-001-outbox-no-mysql.md) | Adoção do Padrão Transactional Outbox no MySQL | Aceito | Usado por ADR-002, ADR-003, ADR-007; Relacionado a ADR-005 |
| [ADR-002](./ADR-002-worker-separado-em-polling.md) | Worker em Processo Separado com Polling de 2 Segundos | Aceito | Depende de ADR-001; Relacionado a ADR-003, ADR-006 |
| [ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md) | Política de Retry com Backoff Exponencial e DLQ em Tabela Separada | Aceito | Depende de ADR-001; Relacionado a ADR-002, ADR-005 |
| [ADR-004](./ADR-004-autenticacao-hmac-sha256-por-endpoint.md) | Autenticação de Webhooks via HMAC-SHA256 com Secret por Endpoint e Rotação em 24h | Aceito | Relacionado a ADR-005, ADR-006, ADR-007 |
| [ADR-005](./ADR-005-entrega-at-least-once-com-event-id.md) | Garantia de Entrega At-Least-Once com Deduplicação via X-Event-Id | Aceito | Relacionado a ADR-001, ADR-003, ADR-004 |
| [ADR-006](./ADR-006-reuso-dos-padroes-existentes.md) | Reuso Máximo dos Padrões Arquiteturais e Componentes Existentes | Aceito | Relacionado a ADR-002, ADR-004, ADR-007 |
| [ADR-007](./ADR-007-snapshot-de-payload-e-uuids-na-outbox.md) | Snapshot do Payload Enxuto na Inserção da Outbox e Chaves UUID | Aceito | Depende de ADR-001; Relacionado a ADR-004, ADR-006 |
