# ADR-005: Garantia de Entrega At-Least-Once com Deduplicação via X-Event-Id

**Status:** Aceito
**Data:** 2026-11-26
**Relacionado a:**
- [ADR-001: Adoção do Padrão Transactional Outbox no MySQL](./ADR-001-outbox-no-mysql.md)
- [ADR-003: Política de Retry com Backoff Exponencial e DLQ em Tabela Separada](./ADR-003-retry-backoff-exponencial-e-dlq.md)
- [ADR-004: Autenticação de Webhooks via HMAC-SHA256 com Secret por Endpoint e Rotação em 24h](./ADR-004-autenticacao-hmac-sha256-por-endpoint.md)

## Contexto e Declaração do Problema

Em entregas assíncronas via HTTP com política de retry ([ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md)) e timeout de 10 segundos, existe sempre a possibilidade de o servidor do cliente processar um evento com sucesso mas a resposta HTTP se perder por falha de rede ou latência, levando o worker a reenviar a mesma notificação.

É necessário estabelecer explicitamente qual garantia de entrega o OMS oferece aos integradores B2B e qual contrato técnico permite ao cliente lidar com entregas duplicadas sem efeitos colaterais indesejados.

## Direcionadores da Decisão

- Evitar perda silenciosa de notificações diante de falhas transitórias de rede ou timeouts.
- Adotar um contrato de entrega alinhado aos padrões consolidados da indústria de webhooks (ex.: Stripe e GitHub).
- Evitar protocolos distribuídos complexos que exijam coordenação transacional entre organizações distintas.
- Fornecer identificador imutável que permita deduplicação determinística e rastreabilidade ponta a ponta.

## Alternativas Consideradas

1. **Garantia at-least-once com identificador UUID imutável (`X-Event-Id`)**
2. **Garantia exactly-once com coordenação distribuída bilateral**
3. **Garantia at-most-once (disparo único sem retentativa)**

## Decisão

Opção escolhida: **Garantia at-least-once com identificador UUID imutável (`X-Event-Id`)**, porque maximiza a confiabilidade da entrega sobre HTTP com complexidade proporcional e segue o padrão amplamente conhecido pelos clientes B2B.

Um UUID único por evento é gerado na inserção da outbox e preservado de forma imutável em todas as tentativas de entrega (envio inicial, retries e replays de DLQ). A responsabilidade pela deduplicação fica com o receptor, sendo destacada explicitamente na documentação do portal de desenvolvedor.

## Prós e Contras das Alternativas

### Garantia at-least-once com identificador UUID imutável (`X-Event-Id`)
- **Prós:** Elimina perda silenciosa de eventos em falhas transitórias quando combinado com outbox e retry.
- **Prós:** Contrato familiar no ecossistema de APIs (mesma abordagem de Stripe e GitHub).
- **Prós:** O identificador único serve simultaneamente como chave de deduplicação no cliente e correlação de observabilidade no OMS.
- **Contras:** Transfere ao cliente a responsabilidade de armazenar ou consultar IDs já processados para garantir idempotência.
- **Contras:** Integradores que negligenciarem a deduplicação podem aplicar efeitos colaterais duplicados em cenários de timeout ou replay.

### Garantia exactly-once com coordenação distribuída bilateral
- **Prós:** Reduz a complexidade de idempotência do lado consumidor.
- **Contras:** Exige protocolos de coordenação distribuída entre servidores independentes sobre HTTP, elevando drasticamente complexidade e fragilidade.
- **Contras:** Praticamente inviável para integrações heterogêneas com múltiplos clientes B2B externos.

### Garantia at-most-once (disparo único sem retentativa)
- **Prós:** Nunca entrega notificações duplicadas aos clientes.
- **Contras:** Qualquer instabilidade momentânea ou timeout causa perda definitiva do evento.
- **Contras:** Incompatível com o objetivo de eliminar o polling manual dos clientes e contradiz a estratégia de resiliência adotada.

## Consequências

O OMS estabelece um contrato transparente e defensável: nenhum evento confirmado deixa de ser tentado até entrega ou registro em DLQ, mas duplicidades ocasionais são esperadas em condições de falha parcial de rede.

Como trade-off consciente, parte da robustez da integração depende da disciplina do lado cliente. Esse risco é mitigado por documentação destacada no portal de desenvolvedor e pela estabilidade garantida do identificador `X-Event-Id` entre todas as tentativas.

## Referências

- `TRANSCRICAO.md` — `[09:24] Diego`, `[09:25] Bruno`, `[09:25] Diego`, `[09:25] Sofia`, `[09:26] Marcos`, `[09:26] Larissa`, `[09:43] Diego`, `[09:44] Diego`, `[09:48] Larissa`
- `package.json:25-34` — Dependência `uuid` já adotada no projeto
- `prisma/schema.prisma:25-131` — Convenção de identificadores UUID em todo o domínio
