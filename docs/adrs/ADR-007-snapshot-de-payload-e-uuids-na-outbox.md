# ADR-007: Snapshot do Payload Enxuto na Inserção da Outbox e Chaves UUID

**Status:** Aceito
**Data:** 2026-11-26
**Depende de:** [ADR-001: Adoção do Padrão Transactional Outbox no MySQL](./ADR-001-outbox-no-mysql.md)
**Relacionado a:**
- [ADR-004: Autenticação de Webhooks via HMAC-SHA256 com Secret por Endpoint e Rotação em 24h](./ADR-004-autenticacao-hmac-sha256-por-endpoint.md)
- [ADR-006: Reuso Máximo dos Padrões Arquiteturais e Componentes Existentes](./ADR-006-reuso-dos-padroes-existentes.md)

## Contexto e Declaração do Problema

Ao definir o modelo de dados da outbox transacional ([ADR-001](./ADR-001-outbox-no-mysql.md)) e o contrato dos eventos enviados aos clientes B2B, surgiram duas escolhas estruturais com impacto direto em consistência temporal, desempenho e aderência ao schema existente do OMS:

Primeiro, decidir se o payload do evento deve ser renderizado e persistido já no instante da mudança de status (snapshot) ou montado dinamicamente pelo worker no momento do envio, considerando também o teto máximo de 64 KB sem truncamento e a exclusão da lista de itens do pedido. Segundo, definir se as novas entidades de webhooks utilizam chaves primárias UUID ou inteiros auto-incrementais, dado que todas as entidades de domínio existentes em `prisma/schema.prisma` utilizam UUID.

## Direcionadores da Decisão

- Preservar fidelidade histórica exata do estado do pedido no instante da transição, inclusive em retries tardios ou replays de DLQ.
- Manter payloads enxutos, previsíveis e bem abaixo do limite de 64 KB definido pela engenharia e segurança.
- Desacoplar o worker de consultas adicionais às tabelas de pedidos no momento do envio HTTP.
- Manter uniformidade de identificadores UUID em todo o schema de banco e contratos de validação da API.

## Alternativas Consideradas

1. **Snapshot imutável do payload enxuto (sem itens) na inserção da outbox com chaves UUID**
2. **Persistir apenas referência do pedido na outbox e renderizar payload no envio (*lazy rendering*)**
3. **Snapshot completo incluindo todos os itens do pedido com chaves auto-incrementais**

## Decisão

Opção escolhida: **Snapshot imutável do payload enxuto (sem itens) na inserção da outbox com chaves UUID**, porque garante integridade temporal dos eventos mesmo horas após a transição, mantém as mensagens compactas abaixo do teto de 64 KB e respeita o padrão uniforme de UUIDs do projeto.

O payload gravado na inserção carrega apenas metadados do evento e atributos básicos do pedido (sem a lista de itens); caso o consumidor precise de detalhamento dos itens, consulta a API de pedidos existente. Payloads acima de 64 KB falham explicitamente sem truncamento.

## Prós e Contras das Alternativas

### Snapshot imutável do payload enxuto (sem itens) na inserção da outbox com chaves UUID
- **Prós:** Fidelidade temporal absoluta — retries após horas ou replays manuais refletem exatamente o estado no momento da mudança de status.
- **Prós:** Worker permanece desacoplado do domínio de pedidos, enviando e assinando diretamente o corpo já persistido.
- **Prós:** Ausência de itens mantém o tamanho previsível abaixo de 64 KB e UUIDs mantêm uniformidade em todo o projeto.
- **Contras:** Consome mais espaço de armazenamento na outbox e DLQ em comparação a gravar apenas um identificador de referência.
- **Contras:** Clientes que necessitarem dos itens precisam realizar chamada adicional à API REST de consulta de pedido.

### Persistir apenas referência do pedido na outbox e renderizar payload no envio (*lazy rendering*)
- **Prós:** Reduz o espaço ocupado por registro na tabela de outbox.
- **Contras:** Mutações posteriores no pedido antes do envio ou durante retries fazem o evento refletir estado divergente da transição original.
- **Contras:** Obriga o worker a realizar consultas e joins adicionais nas tabelas de pedidos a cada tentativa de disparo.

### Snapshot completo incluindo todos os itens do pedido com chaves auto-incrementais
- **Prós:** Evita requisição subsequente do cliente para buscar itens e reduz fragmentação de índice primário no MySQL.
- **Contras:** Pedidos com muitos itens inflam armazenamento, tráfego e histórico de entregas, aproximando-se do limite de 64 KB.
- **Contras:** Quebra a convenção de chaves UUID adotada em todas as entidades de domínio do schema Prisma.

## Consequências

A persistência de snapshots enxutos em chaves UUID torna os eventos autocontidos, imutáveis e seguros para assinatura HMAC e reprocessamento tardio, além de simplificar o processamento no worker.

Como trade-off, o armazenamento na outbox e na DLQ cresce proporcionalmente ao JSON serializado, a ordenação de leitura do worker depende explicitamente de índice temporal (pois UUIDs não são sequenciais) e consumidores que desejam o detalhamento de itens assumem uma consulta adicional à API de pedidos.

## Referências

- `TRANSCRICAO.md` — `[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`, `[09:43] Diego`, `[09:44] Bruno`, `[09:51] Diego`, `[09:51] Larissa`, `[09:51] Bruno`, `[09:52] Larissa`, `[09:52] Diego`
- `prisma/schema.prisma:25-131` — Padrão uniforme de chaves primárias UUID (`@db.Char(36)`) nas entidades do OMS
- `src/modules/orders/order.schemas.ts:4-16` — Validação padronizada de identificadores UUID com Zod
- `src/modules/orders/order.repository.ts:47-60` — Consulta existente de pedido com itens para detalhamento sob demanda
