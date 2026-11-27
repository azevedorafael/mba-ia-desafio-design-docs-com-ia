# ADR-004: Autenticação de Webhooks via HMAC-SHA256 com Secret por Endpoint e Rotação em 24h

**Status:** Aceito
**Data:** 2026-11-26
**Relacionado a:**
- [ADR-005: Garantia de Entrega At-Least-Once com Deduplicação via X-Event-Id](./ADR-005-entrega-at-least-once-com-event-id.md)
- [ADR-006: Reuso Máximo dos Padrões Arquiteturais e Componentes Existentes](./ADR-006-reuso-dos-padroes-existentes.md)
- [ADR-007: Snapshot do Payload Enxuto na Inserção da Outbox e Chaves UUID](./ADR-007-snapshot-de-payload-e-uuids-na-outbox.md)

## Contexto e Declaração do Problema

Os webhooks outbound trafegam dados de pedidos para endpoints externos expostos na internet e operados por diferentes clientes B2B. O receptor precisa verificar criptograficamente tanto a autenticidade (origem legítima no OMS) quanto a integridade (ausência de adulteração do payload em trânsito).

Além disso, há precedente real de cliente vazando segredo em logs da própria aplicação, exigindo uma arquitetura de credenciais que contenha o raio de impacto (*blast radius*) e permita rotação segura sem indisponibilidade durante a migração.

## Direcionadores da Decisão

- Garantir autenticidade e integridade verificáveis por qualquer cliente B2B com bibliotecas padrão de mercado.
- Isolar o impacto de vazamento de credencial a um único endpoint cadastrado, sem afetar outros clientes.
- Viabilizar rotação de credenciais sem janela de indisponibilidade para entregas em trânsito.
- Proteger o transporte com TLS obrigatório (`https://`) e viabilizar proteção contra *replay attacks*.
- Submeter os mecanismos críticos de assinatura e geração de segredos à revisão dedicada de segurança antes do deploy.

## Alternativas Consideradas

1. **HMAC-SHA256 com secret única por endpoint e rotação com grace period de 24 horas**
2. **HMAC-SHA256 com secret global única compartilhada pela plataforma**
3. **HMAC-SHA256 por endpoint com rotação imediata (sem grace period)**

## Decisão

Opção escolhida: **HMAC-SHA256 com secret única por endpoint e rotação com grace period de 24 horas**, porque combina o padrão criptográfico universal de mercado com isolamento por endpoint e migração segura sem downtime.

Cada endpoint recebe uma secret exclusiva gerada pelo servidor no momento do cadastro, utilizada para assinar o corpo bruto da requisição em HMAC-SHA256 acompanhada de timestamp de envio (para detecção de *replay attack*) e identificador do webhook. Quando o cliente solicita rotação, a secret anterior permanece válida em paralelo por 24 horas antes de ser expirada. Todo o tráfego exige HTTPS e os campos de secret devem ser protegidos contra vazamento no mecanismo de redaction do logger.

## Prós e Contras das Alternativas

### HMAC-SHA256 com secret única por endpoint e rotação com grace period de 24 horas
- **Prós:** Padrão de mercado amplamente suportado em qualquer stack utilizada pelos clientes B2B.
- **Prós:** Confinamento do *blast radius*: vazamento de uma secret compromete apenas um endpoint específico.
- **Prós:** Janela de convivência de 24 horas permite atualizar receptores do cliente sem quebrar entregas em trânsito.
- **Contras:** Aumenta a complexidade do modelo de dados e da rotina de assinatura durante o período de convivência de duas chaves.
- **Contras:** A secret precisa permanecer recuperável pelo worker para assinar requisições outbound, exigindo cuidados rigorosos de armazenamento e redaction em logs.

### HMAC-SHA256 com secret global única compartilhada pela plataforma
- **Prós:** Configuração trivial via variável de ambiente única, sem armazenamento por cadastro.
- **Prós:** Dispensa endpoint e lógica de rotação individual por cliente.
- **Contras:** Vazamento por um único cliente compromete toda a plataforma e exige coordenação emergencial com todos os clientes simultaneamente.
- **Contras:** Incompatível com o histórico real de exposição acidental de credenciais em logs de clientes.

### HMAC-SHA256 por endpoint com rotação imediata (sem grace period)
- **Prós:** Mantém apenas uma secret ativa por endpoint, simplificando persistência e assinatura.
- **Prós:** Revogação instantânea da credencial anterior.
- **Contras:** Quebra imediatamente a validação de eventos em trânsito ou enquanto o cliente ainda atualiza sua configuração.
- **Contras:** Torna a rotação rotineira uma operação de alto risco com indisponibilidade garantida.

## Consequências

A decisão oferece nível de segurança compatível com integrações B2B em produção, isolando incidentes de vazamento e permitindo rotação segura sem coordenação de parada. A obrigatoriedade de revisão dedicada de segurança (mínimo de 2 dias úteis antes do deploy) mitiga erros sutis na geração de entropia e no cálculo da assinatura.

Como trade-off, o time assume maior complexidade na gestão do ciclo de vida de duas credenciais temporárias por endpoint e na proteção contra exposição de secrets em banco e logs (exigindo extensão da lista de redaction do Pino já existente no projeto).

## Referências

- `TRANSCRICAO.md` — `[09:19] Sofia`, `[09:20] Sofia`, `[09:21] Sofia`, `[09:22] Diego`, `[09:22] Sofia`, `[09:23] Sofia`, `[09:31] Marcos`, `[09:44] Diego`, `[09:44] Sofia`, `[09:46] Sofia`
- `src/shared/logger/index.ts:4-19` — Configuração de `redactPaths` do Pino a ser estendida para segredos de webhook
- `prisma/schema.prisma:25-38` — Contraste com credenciais hasheadas (`passwordHash`) existentes no OMS
