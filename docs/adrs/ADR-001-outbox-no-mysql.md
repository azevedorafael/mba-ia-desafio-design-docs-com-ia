# ADR-001: Adoção do Padrão Transactional Outbox no MySQL

**Status:** Aceito
**Data:** 2026-11-26
**Usado por:**
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](./ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e DLQ em Tabela Separada](./ADR-003-retry-backoff-exponencial-e-dlq.md)
- [ADR-007: Snapshot do Payload Enxuto na Inserção da Outbox e Chaves UUID](./ADR-007-snapshot-de-payload-e-uuids-na-outbox.md)

**Relacionado a:** [ADR-005: Garantia de Entrega At-Least-Once com Deduplicação via X-Event-Id](./ADR-005-entrega-at-least-once-com-event-id.md)

## Contexto e Declaração do Problema

Três clientes B2B estratégicos (Atlas Comercial, MaxDistribuição e Nova Cargo) formalizaram a necessidade de receber notificações outbound em tempo quase real (abaixo de 10 segundos) quando o status de seus pedidos muda no OMS, eliminando o polling recorrente contra a API de listagem de pedidos.

No estado atual da aplicação, a transição de status de um pedido já ocorre dentro de uma transação ACID no MySQL 8.0 que valida a máquina de estados, debita ou repõe estoque e grava o histórico de auditoria. A equipe de engenharia é reduzida e não opera nenhum broker de mensageria ou fila distribuída em produção.

O problema arquitetural é como desacoplar o envio HTTP externo da transação crítica de pedidos garantindo atomicidade estrita: toda mudança de status confirmada deve produzir seu evento correspondente e nenhuma transação revertida pode gerar notificações fantasmas.

## Direcionadores da Decisão

- Garantir atomicidade transacional (ACID) entre a mudança de status do pedido e o registro do evento de notificação.
- Proteger a latência e a disponibilidade da operação crítica de pedidos contra endpoints externos lentos ou fora do ar.
- Evitar introdução de nova infraestrutura de mensageria para um time pequeno, priorizando simplicidade operacional.
- Atender à expectativa comercial de entrega em tempo quase real (abaixo de 10 segundos) dentro do prazo estimado de 3 sprints.
- Evitar escrita desnecessária de eventos para clientes que não assinaram determinado status.

## Alternativas Consideradas

1. **Padrão Transactional Outbox no MySQL existente**
2. **Disparo HTTP síncrono durante a transição de status do pedido**
3. **Broker externo com Redis Streams**

## Decisão

Opção escolhida: **Padrão Transactional Outbox no MySQL existente**, porque assegura atomicidade forte dentro da mesma transação relacional de mudança de status sem introduzir novos componentes de infraestrutura nem degradar a operação central do OMS.

O registro do evento na outbox acontece na mesma transação que atualiza o pedido, aplica o filtro pelos status configurados nos webhooks ativos do cliente no momento da inserção (evitando linhas ociosas) e conta com índices de status e data de criação para consumo assíncrono em pequenos lotes por um worker separado.

## Prós e Contras das Alternativas

### Padrão Transactional Outbox no MySQL existente
- **Prós:** Atomicidade nativa via transação ACID do MySQL (commit e rollback conjuntos com a mudança de status).
- **Prós:** Zero infraestrutura adicional — reutiliza o MySQL 8.0 e o Prisma já operados pela equipe.
- **Prós:** Desacopla totalmente a resposta da API da disponibilidade ou latência dos servidores dos clientes.
- **Contras:** Adiciona uma operação de escrita na transação de mudança de status e leituras periódicas no banco.
- **Contras:** Exige atenção futura ao crescimento histórico da tabela (política de arquivamento pós-30 dias ficou fora de escopo nesta fase).

### Disparo HTTP síncrono durante a transição de status do pedido
- **Prós:** Dispensa novas tabelas de fila e processo assíncrono dedicado.
- **Prós:** Menor esforço inicial de modelagem de dados.
- **Contras:** Clientes lentos mantêm transações e locks de estoque abertos, degradando mudanças de status de outros pedidos.
- **Contras:** Indisponibilidade externa cria conflito insolúvel entre reverter uma transição legítima ou perder silenciosamente a notificação.

### Broker externo com Redis Streams
- **Prós:** Consumo assíncrono nativo em memória com latência de entrega muito baixa.
- **Prós:** Retira a carga de polling assíncrono do banco relacional principal.
- **Contras:** Exige provisionar, monitorar e operar cluster Redis em produção, caracterizando *overengineering* para o porte da equipe.
- **Contras:** Não elimina sozinho o problema de escrita dupla (*dual-write*) entre MySQL e o broker, exigindo coordenação adicional para manter atomicidade.

## Consequências

A decisão consolida o MySQL existente como fonte única de verdade tanto para o estado dos pedidos quanto para a fila transacional de eventos outbound, eliminando toda uma classe de inconsistências entre banco e mensageria. Caso ocorra falha ao inserir na outbox, toda a transação de mudança de status sofre rollback intencionalmente para impedir perda silenciosa de eventos.

Como trade-off operacional, o banco passa a absorver escritas adicionais de eventos e consultas periódicas em lote do processo worker, exigindo indexação adequada por status e ordenação temporal, além de planejamento futuro para arquivamento de registros já entregues.

## Referências

- `TRANSCRICAO.md` — `[09:00] Marcos`, `[09:04] Bruno`, `[09:06] Diego`, `[09:07] Larissa`, `[09:07] Diego`, `[09:08] Diego`, `[09:34] Bruno`, `[09:40] Bruno`, `[09:41] Diego`
- `src/modules/orders/order.service.ts:126-179` — Transação atual de mudança de status de pedidos
- `src/modules/orders/order.status.ts:3-37` — Máquina de estados e regras de movimentação de estoque
- `prisma/schema.prisma:5-9` — Datasource MySQL do projeto
- `docker-compose.yml:1-25` — Serviço MySQL 8.0 de infraestrutura local
