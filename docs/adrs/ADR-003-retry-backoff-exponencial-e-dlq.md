# ADR-003: Política de Retry com Backoff Exponencial e DLQ em Tabela Separada

**Status:** Aceito
**Data:** 2026-11-26
**Depende de:** [ADR-001: Adoção do Padrão Transactional Outbox no MySQL](./ADR-001-outbox-no-mysql.md)
**Relacionado a:**
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](./ADR-002-worker-separado-em-polling.md)
- [ADR-005: Garantia de Entrega At-Least-Once com Deduplicação via X-Event-Id](./ADR-005-entrega-at-least-once-com-event-id.md)

## Contexto e Declaração do Problema

Endpoints de webhook pertencem à infraestrutura externa dos clientes B2B e estão sujeitos a falhas transitórias, timeouts (definido em 10 segundos) e janelas de manutenção planejada — historicamente, clientes da plataforma já permaneceram indisponíveis por cerca de 2 horas durante manutenções.

Sem uma estratégia formal de tolerância a falhas e descarte controlado, quedas temporárias resultariam em perda de notificações, enquanto retentativas ilimitadas fariam eventos de endpoints permanentemente desativados permanecerem presos na fila ativa indefinidamente.

## Direcionadores da Decisão

- Absorver indisponibilidades temporárias e janelas de manutenção planejada de várias horas sem intervenção manual.
- Estabelecer um teto finito de tentativas para impedir acúmulo eterno de eventos irrecuperáveis na outbox ativa.
- Manter a tabela ativa de outbox limpa e performática para o polling contínuo do worker.
- Preservar evidências de falhas permanentes (payload, motivo e timestamp) para diagnóstico e reprocessamento controlado.
- Garantir governança e trilha de auditoria no reprocessamento manual, restringindo-o a administradores.

## Alternativas Consideradas

1. **5 tentativas com backoff exponencial (1m, 5m, 30m, 2h, 12h) e DLQ em tabela separada com replay administrativo**
2. **Política agressiva de 3 tentativas com marcação de falha na própria outbox**
3. **Retry indefinido com backoff exponencial sem DLQ**

## Decisão

Opção escolhida: **5 tentativas com backoff exponencial (1m, 5m, 30m, 2h, 12h) e DLQ em tabela separada com replay administrativo**, porque cobre uma janela de quase 15 horas (superando com folga manutenções planejadas de 2 horas), evita retenção infinita na fila ativa e isola eventos mortos para investigação e recuperação auditável.

Após esgotar as 5 tentativas, o evento é movido para uma tabela dedicada de Dead Letter Queue contendo payload, motivo da falha e timestamp. O reprocessamento ocorre exclusivamente via ação manual de usuários com papel `ADMIN`, reaproveitando o controle RBAC existente e registrando auditoria do responsável.

## Prós e Contras das Alternativas

### 5 tentativas com backoff exponencial (1m, 5m, 30m, 2h, 12h) e DLQ em tabela separada com replay administrativo
- **Prós:** Janela aproximada de 15 horas absorve quedas temporárias e manutenções planejadas sem perda de eventos.
- **Prós:** Segregação em tabela própria mantém o polling da outbox principal limpo e fornece evidências isoladas para debug.
- **Prós:** Reprocessamento restrito a `ADMIN` com auditoria evita manipulação indevida da fila por operadores comuns.
- **Contras:** Exige uma tabela adicional no banco e fluxo explícito de movimentação e replay entre DLQ e outbox.
- **Contras:** Indisponibilidades acima de ~15 horas demandam intervenção operacional manual (fallback por e-mail ficou fora de escopo nesta fase).

### Política agressiva de 3 tentativas com marcação de falha na própria outbox
- **Prós:** Modelo de dados mais enxuto, com menos uma tabela no schema.
- **Prós:** Falhas permanentes são encerradas rapidamente em cerca de 30 minutos.
- **Contras:** Descarta prematuramente eventos durante manutenções planejadas de 2 horas já registradas em clientes reais.
- **Contras:** Mistura registros operacionais pendentes com eventos mortos na mesma tabela, degradando clareza e consultas.

### Retry indefinido com backoff exponencial sem DLQ
- **Prós:** Elimina a necessidade de replay manual caso o cliente retorne após dias fora do ar.
- **Prós:** Simplifica o fluxo por não exigir movimentação para DLQ.
- **Contras:** Endpoints abandonados ou desativados por clientes mantêm eventos pendurados indefinidamente na outbox.
- **Contras:** Mascara falhas crônicas e dificulta a governança de capacidade da fila ativa.

## Consequências

A combinação de backoff exponencial progressivo com DLQ isolada estabelece um equilíbrio robusto entre resiliência automática e higiene operacional da fila. Administradores ganham controle auditável sobre o reenvio de eventos irrecuperáveis sem expor operações sensíveis a perfis operacionais.

Como trade-off, eventos que entram em retry deixam de cumprir o SLA inicial de `< 10 segundos` e podem ser entregues posteriormente a notificações mais recentes que passaram na primeira tentativa. Além disso, sem notificação automática por e-mail nesta fase, a identificação de acúmulo em DLQ depende de observabilidade operacional.

## Referências

- `TRANSCRICAO.md` — `[09:14] Larissa`, `[09:15] Diego`, `[09:16] Bruno`, `[09:16] Diego`, `[09:17] Diego`, `[09:17] Larissa`, `[09:18] Diego`, `[09:35] Diego`, `[09:36] Sofia`, `[09:36] Larissa`, `[09:37] Larissa`, `[09:42] Diego`
- `src/middlewares/auth.middleware.ts:49-61` — Middleware `requireRole` existente para controle de acesso `ADMIN`
- `src/modules/users/user.routes.ts:12-18` — Padrão de proteção de rota administrativa com `requireRole('ADMIN')`
- `src/app.ts:66-67` — Prefixo versionado `/api/v1` da API REST
