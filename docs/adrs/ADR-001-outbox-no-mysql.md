# ADR-001: Adoção do Padrão Transactional Outbox no MySQL

## Status

Aceito — definido na reunião técnica de arquitetura (quinta-feira, 09:00).

**Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior, Plataforma), Bruno (Engenheiro Pleno, Pedidos), Marcos (PM), Sofia (Segurança).

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) solicitaram notificações outbound em tempo quase real (abaixo de 10 segundos) quando o status de seus pedidos muda no OMS, em substituição ao polling recorrente em `GET /api/v1/orders`.

Na aplicação atual, a transição de status ocorre em `OrderService.changeStatus` ([src/modules/orders/order.service.ts](../../src/modules/orders/order.service.ts)), dentro de uma transação Prisma (`this.prisma.$transaction`) que já executa validação da máquina de estados ([src/modules/orders/order.status.ts](../../src/modules/orders/order.status.ts)), débito ou reposição de estoque em `products`, atualização de `orders.status` e gravação em `order_status_history`. O banco de dados único em produção é MySQL 8.0 ([prisma/schema.prisma](../../prisma/schema.prisma)), e o time de engenharia é enxuto, sem infraestrutura dedicada de mensageria ou broker de filas no projeto.

É necessário garantir que nenhuma mudança de status confirmada deixe de gerar evento de webhook, e que nenhuma transação revertida (ex.: `InsufficientStockError` ou falha de banco) dispare notificações fantasmas.

## Decisão

Adotar o padrão **Transactional Outbox** utilizando o próprio banco MySQL existente:

1. Criar uma tabela `webhook_outbox` no MySQL, indexada pelos campos de `status` (pendente, processando, falhou, entregue) e `created_at`.
2. Registrar os eventos de webhook **dentro da mesma transação SQL** executada por `OrderService.changeStatus` em `src/modules/orders/order.service.ts`. Caso a inserção na outbox falhe, toda a transação de mudança de status sofre rollback.
3. Aplicar o filtro de status configurados nos webhooks ativos do cliente **no momento da inserção**: se nenhum webhook do cliente escuta o novo status, nenhum registro é inserido na outbox.
4. Um worker separado (detalhado em [ADR-002](./ADR-002-worker-separado-em-polling.md)) lê os registros pendentes em pequenos lotes e realiza os envios HTTP assincronamente.

## Alternativas Consideradas

### 1. Disparo HTTP síncrono dentro de `OrderService.changeStatus`
- **Prós:** Sem tabelas adicionais nem processo worker; implementação inicial mais curta.
- **Contras:** Acopla a transação crítica de pedidos e estoque à latência e disponibilidade de endpoints externos. Um cliente lento travaria mudanças de status e manteria locks de banco abertos; um cliente fora do ar criaria o dilema insolúvel entre reverter uma mudança de status legítima ou perder o evento.
- **Motivo do descarte:** Incompatível com a confiabilidade da transação de pedidos (`[09:04] Bruno`, `[09:06] Diego`).

### 2. Broker dedicado com Redis Streams (ou fila externa)
- **Prós:** Mecanismo nativo de consumo assíncrono e baixa latência de entrega.
- **Contras:** Exige provisionar, monitorar e operar nova infraestrutura (ex.: Redis Cluster) em um time pequeno, além de não eliminar sozinho o problema de dual-write entre MySQL e o broker (ainda exigiria outbox ou coordenação adicional para atomicidade).
- **Motivo do descarte:** Considerado *overengineering* para o porte atual da equipe e da operação (`[09:07] Larissa`, `[09:07] Diego`).

## Consequências

### Positivas
- **Atomicidade forte (ACID):** Se a mudança de status comita, o evento na `webhook_outbox` está garantidamente persistido; se sofre rollback, o evento é descartado junto.
- **Isolamento de falhas externas:** Lentidão ou indisponibilidade do cliente não impactam o tempo de resposta nem o sucesso de `PATCH /api/v1/orders/:id/status`.
- **Zero nova infraestrutura:** Reaproveita o MySQL 8.0 e o Prisma já operados pela equipe.
- **Menor volume de escrita na outbox:** A filtragem por status na inserção evita registros desnecessários para clientes que não assinam determinado evento.

### Negativas e Trade-offs
- **Carga adicional no MySQL:** A tabela `webhook_outbox` adiciona escritas na transação de pedidos e leituras periódicas do worker, exigindo índices bem definidos em `status` e `created_at` e leitura em batches pequenos.
- **Crescimento histórico da tabela:** Registros entregues acumulam ao longo do tempo; a estratégia de arquivamento/expurgo (ex.: após 30 dias) foi explicitamente deixada fora do escopo desta fase e precisará ser endereçada futuramente.
- **Acoplamento transacional no `changeStatus`:** Uma falha inesperada ao inserir na outbox provocará rollback da mudança de status do pedido — trade-off aceito intencionalmente para impedir inconsistência silenciosa.

## Rastreabilidade

- `TRANSCRICAO.md`: `[09:00] Marcos`, `[09:02] Marcos`, `[09:04] Bruno`, `[09:06] Diego`, `[09:07] Larissa`, `[09:07] Diego`, `[09:08] Diego`, `[09:08] Larissa`, `[09:34] Bruno`, `[09:40] Bruno`, `[09:41] Diego`
- Código base: `src/modules/orders/order.service.ts`, `src/modules/orders/order.status.ts`, `prisma/schema.prisma`
