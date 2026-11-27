# ADR-005: Garantia de Entrega At-Least-Once com Deduplicação via `X-Event-Id`

## Status

Aceito — definido na reunião técnica de arquitetura (quinta-feira, 09:00).

**Decisores:** Diego (Engenheiro Sênior, Plataforma), Larissa (Tech Lead), Bruno (Engenheiro Pleno, Pedidos), Sofia (Segurança), Marcos (PM).

## Contexto

Em sistemas distribuídos com envio HTTP assíncrono, retentativas ([ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md)) e timeouts de rede (10 segundos), é inevitável o cenário em que o servidor do cliente processa um webhook com sucesso, mas a resposta HTTP se perde ou excede o timeout — fazendo o worker reenviar o mesmo evento.

Era necessário definir formalmente qual semântica de entrega o OMS promete aos clientes B2B e qual contrato permite ao receptor tratar reenvios com segurança.

## Decisão

Adotar semântica de entrega **at-least-once** (pelo menos uma vez), fornecendo um identificador único e imutável por evento no header **`X-Event-Id`**:

1. Quando o evento é criado na `webhook_outbox` dentro da transação de `changeStatus`, o OMS gera um **UUID** único (`event_id`).
2. Esse mesmo UUID é incluído no payload JSON (`event_id`) e enviado no header HTTP **`X-Event-Id`** em todas as tentativas de entrega (incluindo retries e replays manuais da DLQ).
3. A responsabilidade pela **idempotência/deduplicação** ao receber eventos repetidos fica com o consumidor (cliente B2B), utilizando `X-Event-Id` como chave de deduplicação.
4. O comportamento at-least-once e a necessidade de deduplicação via `X-Event-Id` serão destacados na documentação do portal de desenvolvedor para os clientes (`[09:26] Marcos`).

## Alternativas Consideradas

### 1. Garantia *exactly-once* (exatamente uma vez)
- **Prós:** Simplifica o lado do consumidor, que não precisaria implementar deduplicação.
- **Contras:** Exige protocolo de coordenação distribuída bilateral entre o OMS e cada servidor externo de cliente, elevando drasticamente a complexidade e fragilidade sobre HTTP.
- **Motivo do descarte:** Complexidade desproporcional; `at-least-once` com ID de evento é o padrão consolidado da indústria (adotado por provedores como Stripe e GitHub) e resolve a vasta maioria dos casos (`[09:25] Diego`).

### 2. Garantia *at-most-once* (disparo único sem retry)
- **Prós:** Nunca entrega eventos duplicados.
- **Contras:** Qualquer instabilidade momentânea de rede ou indisponibilidade do cliente causa perda permanente da notificação, violando o objetivo de negócio de eliminar o polling manual dos clientes.
- **Motivo do descarte:** Incompatível com a confiabilidade esperada e com a política de retry aprovada em [ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md).

## Consequências

### Positivas
- **Alta confiabilidade de entrega:** Combinada com o Transactional Outbox ([ADR-001](./ADR-001-outbox-no-mysql.md)) e retry ([ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md)), garante que eventos válidos não sejam perdidos silenciosamente por falhas transitórias.
- **Alinhamento com o padrão de mercado:** Contrato familiar para equipes de integração B2B acostumadas a webhooks como Stripe e GitHub.
- **Chave estável de rastreamento:** O mesmo `X-Event-Id` correlaciona outbox, logs do worker, histórico de deliveries, DLQ e registros do lado do cliente.

### Negativas e Trade-offs
- **Responsabilidade transferida ao cliente:** O receptor precisa persistir ou cachear os `X-Event-Id` já processados para garantir idempotência de efeitos colaterais no seu sistema (`[09:25] Sofia`).
- **Risco de processamento duplicado em integrações mal implementadas:** Clientes que ignorarem a orientação do portal de desenvolvedor podem processar o mesmo evento duas vezes em cenários de timeout ou replay.

## Rastreabilidade

- `TRANSCRICAO.md`: `[09:24] Diego`, `[09:25] Bruno`, `[09:25] Diego`, `[09:25] Sofia`, `[09:26] Marcos`, `[09:26] Larissa`, `[09:43] Diego`, `[09:44] Diego`, `[09:48] Larissa`
- Código base: `package.json` (dependência `uuid`), `prisma/schema.prisma` (chaves UUID)
