# ADR-002: Worker em Processo Separado com Polling de 2 Segundos

**Status:** Aceito
**Data:** 2026-11-26
**Depende de:** [ADR-001: Adoção do Padrão Transactional Outbox no MySQL](./ADR-001-outbox-no-mysql.md)
**Relacionado a:**
- [ADR-003: Política de Retry com Backoff Exponencial e DLQ em Tabela Separada](./ADR-003-retry-backoff-exponencial-e-dlq.md)
- [ADR-006: Reuso Máximo dos Padrões Arquiteturais e Componentes Existentes](./ADR-006-reuso-dos-padroes-existentes.md)

## Contexto e Declaração do Problema

Com os eventos de notificação persistidos na outbox transacional no MySQL ([ADR-001](./ADR-001-outbox-no-mysql.md)), é necessário definir a estratégia de execução e consumo desses eventos para entregá-los aos clientes B2B abaixo do limite de 10 segundos validado com o negócio.

O banco de dados em produção é MySQL 8.0, que não oferece mecanismo nativo de pub/sub como `LISTEN/NOTIFY` do PostgreSQL. A aplicação atual opera como um processo HTTP único em Node.js conectado via Prisma, sendo necessário decidir entre acoplar o consumidor ao processo da API, adotar disparo reativo via banco ou isolar o worker em um processo dedicado com polling periódico.

## Direcionadores da Decisão

- Atender ao requisito de latência percebida abaixo de 10 segundos com previsibilidade.
- Isolar o ciclo de vida do consumidor de eventos contra reinícios, deploys ou sobrecarga da API HTTP.
- Manter simplicidade arquitetural compatível com MySQL 8.0 e com um time pequeno.
- Preservar ordenação natural das notificações por pedido sem introduzir coordenação distribuída prematura.

## Alternativas Consideradas

1. **Worker em processo Node.js separado com polling a cada 2 segundos (single-worker)**
2. **Loop de consumo embutido no mesmo processo da API HTTP**
3. **Triggers do MySQL para notificação reativa de novos eventos**

## Decisão

Opção escolhida: **Worker em processo Node.js separado com polling a cada 2 segundos (single-worker)**, porque desacopla o ciclo de vida operacional da API REST, atende com folga o requisito de entrega abaixo de 10 segundos e evita gambiarras reativas no MySQL.

O worker compartilha a mesma base de código, stack TypeScript/Prisma e banco MySQL, porém inicia por um ponto de entrada dedicado com sua própria instância de cliente Prisma. Operando inicialmente como instância única e lendo pequenos lotes ordenados cronologicamente, oferece ordenação implícita por pedido (sem promessa de ordenação global).

## Prós e Contras das Alternativas

### Worker em processo Node.js separado com polling a cada 2 segundos (single-worker)
- **Prós:** Reinícios ou deploys da API HTTP não interrompem o processamento de entregas outbound.
- **Prós:** Intervalo de 2 segundos atende confortavelmente a meta de latência abaixo de 10 segundos.
- **Prós:** Modelo single-worker garante ordenação implícita por pedido sem complexidade de locking distribuído.
- **Contras:** Introduz latência mínima de até 2 segundos no pior caso e consultas leves recorrentes mesmo em ociosidade.
- **Contras:** Adiciona um segundo processo Node.js para operar, monitorar e manter pool próprio de conexões no MySQL.

### Loop de consumo embutido no mesmo processo da API HTTP
- **Prós:** Apenas um processo para implantar, monitorar e gerenciar conexões de banco.
- **Prós:** Elimina necessidade de ponto de entrada adicional na aplicação.
- **Contras:** Qualquer reinício, falha ou deploy da API interrompe imediatamente o worker de webhooks.
- **Contras:** Picos de chamadas HTTP outbound competem por event loop e memória com requisições REST de pedidos.

### Triggers do MySQL para notificação reativa de novos eventos
- **Prós:** Reação imediata à inserção do evento sem latência de intervalo de polling.
- **Prós:** Elimina consultas periódicas ao banco quando não há eventos pendentes.
- **Contras:** MySQL não possui `LISTEN/NOTIFY` nativo e triggers executam apenas SQL, não notificando processos externos de forma limpa.
- **Contras:** Exigiria improvisos frágeis (como escrita em arquivos ou chamadas externas a partir do banco), elevando risco operacional.

## Consequências

A separação em processo dedicado estabelece fronteira clara entre tráfego síncrono da API OMS e processamento assíncrono de notificações, garantindo resiliência operacional e previsibilidade de latência dentro do SLA comercial.

Como trade-off explicitamente documentado, o modelo single-worker constitui uma limitação conhecida de escala horizontal e não garante ordenação global entre pedidos distintos. Caso o volume futuro exija múltiplos workers concorrentes, será necessária uma evolução arquitetural posterior (como particionamento por pedido ou lock pessimista).

## Referências

- `TRANSCRICAO.md` — `[09:02] Marcos`, `[09:09] Diego`, `[09:10] Larissa`, `[09:11] Diego`, `[09:11] Larissa`, `[09:12] Diego`, `[09:13] Larissa`, `[09:28] Bruno`, `[09:30] Bruno`
- `src/server.ts:6-22` — Ponto de entrada HTTP atual e padrão de graceful shutdown
- `src/config/database.ts:4-10` — Fábrica de criação de instância Prisma por processo
- `package.json:10-21` — Scripts de execução e build da aplicação
- `docker-compose.yml:1-25` — Ambiente MySQL 8.0 compartilhado
