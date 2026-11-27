# ADR-003: Política de Retry com Backoff Exponencial e DLQ em Tabela Separada

## Status

Aceito — definido na reunião técnica de arquitetura (quinta-feira, 09:00).

**Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior, Plataforma), Bruno (Engenheiro Pleno, Pedidos), Marcos (PM), Sofia (Segurança).

## Contexto

Endpoints de webhook pertencem à infraestrutura dos clientes B2B e estão sujeitos a indisponibilidades temporárias, lentidão (timeout de 10 segundos definido em `[09:42] Diego`) ou janelas de manutenção planejada — historicamente, clientes do OMS já passaram por indisponibilidades de cerca de 2 horas em manutenção (`[09:16] Diego`).

Sem uma política estruturada de reenvio e descarte controlado, falhas temporárias causariam perda imediata de notificações, enquanto retentativas ilimitadas fariam eventos de clientes definitivamente fora do ar ficarem presos eternamente degradando a outbox.

## Decisão

Adotar uma política finita de **5 tentativas de retry com backoff exponencial** seguida de movimentação para uma **Dead Letter Queue (DLQ) persistida em tabela separada**, com **replay manual restrito a administradores**:

1. **Progressão de backoff (5 retentativas):** `1 minuto` → `5 minutos` → `30 minutos` → `2 horas` → `12 horas` (janela total de aproximadamente **15 horas** entre a primeira falha e a última tentativa).
2. **Tabela dedicada `webhook_dead_letter`:** Esgotadas as 5 tentativas sem sucesso, o evento é considerado falha permanente e movido para `webhook_dead_letter`, preservando o payload, o motivo da falha e o timestamp.
3. **Replay manual protegido por RBAC e auditoria:** O reprocessamento ocorre manualmente via endpoint administrativo `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, protegido por autenticação JWT e `requireRole('ADMIN')` ([src/middlewares/auth.middleware.ts](../../src/middlewares/auth.middleware.ts)), que reinsere o evento na `webhook_outbox` como pendente e registra em log de auditoria qual usuário `ADMIN` disparou o replay.

## Alternativas Consideradas

### 1. Retry agressivo com apenas 3 tentativas
- **Prós:** Libera rapidamente eventos com falha e simplifica o ciclo de vida.
- **Contras:** Com apenas 3 tentativas em cerca de 30 minutos, eventos seriam descartados durante janelas reais de manutenção planejada de clientes (que já chegaram a 2 horas).
- **Motivo do descarte:** Insuficiente para o perfil operacional dos clientes B2B (`[09:16] Bruno`, `[09:16] Diego`).

### 2. Retry indefinido com backoff
- **Prós:** Garante que nenhum evento seja descartado automaticamente enquanto o cliente voltar em algum momento futuro.
- **Contras:** Clientes que desativam ou abandonam endpoints deixam eventos pendentes indefinidamente na outbox, poluindo a fila ativa e mascarando falhas crônicas.
- **Motivo do descarte:** Risco de acúmulo infinito na tabela ativa (`[09:15] Diego`).

### 3. Marcar falhas permanentes apenas com status `failed` na própria `webhook_outbox`
- **Prós:** Uma tabela a menos no schema Prisma.
- **Contras:** Mistura a fila operacional de trabalho ativo com registros mortos de investigação, poluindo consultas/índices da outbox e enfraquecendo a separação de evidências para debug e reprocessamento.
- **Motivo do descarte:** A tabela dedicada `webhook_dead_letter` mantém a leitura da outbox limpa e preserva evidências isoladas para auditoria e replay (`[09:17] Larissa`, `[09:18] Diego`).

## Consequências

### Positivas
- **Resiliência a janelas de manutenção:** A janela total de ~15 horas absorve quedas temporárias e manutenções planejadas dos clientes sem intervenção manual.
- **Outbox principal enxuta:** A segregação em `webhook_dead_letter` evita que eventos irrecuperáveis degradem o polling do worker.
- **Recuperação controlada e auditável:** Falhas permanentes não se perdem; administradores podem diagnosticar a causa e reprocessar via endpoint autenticado com role `ADMIN` e trilha de auditoria.

### Negativas e Trade-offs
- **Intervenção manual necessária após ~15h:** Clientes que ficarem offline além da janela de backoff dependem de ação operacional (`ADMIN`) para replay, já que notificação automática por e-mail ficou fora do escopo desta fase (`[09:37] Larissa`).
- **Modelagem adicional:** Introduz uma segunda tabela de eventos (`webhook_dead_letter`) e fluxo transacional de movimentação/replay entre DLQ e outbox.
- **Atraso em reenvios:** Um evento em retry perde a meta de `< 10s` e pode ser entregue fora de ordem em relação a eventos posteriores do mesmo pedido que tiveram sucesso na primeira tentativa.

## Rastreabilidade

- `TRANSCRICAO.md`: `[09:14] Larissa`, `[09:15] Diego`, `[09:15] Bruno`, `[09:16] Bruno`, `[09:16] Diego`, `[09:16] Larissa`, `[09:17] Diego`, `[09:17] Marcos`, `[09:17] Larissa`, `[09:18] Diego`, `[09:18] Bruno`, `[09:19] Larissa`, `[09:35] Diego`, `[09:35] Larissa`, `[09:36] Sofia`, `[09:36] Larissa`, `[09:37] Larissa`, `[09:42] Diego`
- Código base: `src/middlewares/auth.middleware.ts`, `src/modules/users/user.routes.ts`, `src/app.ts`
