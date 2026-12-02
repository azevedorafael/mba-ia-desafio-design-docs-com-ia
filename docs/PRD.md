# PRD: Sistema de Webhooks de Notificação de Pedidos

**Stakeholders:** Marcos (Product Manager), Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança)
**Documentos relacionados:** [RFC-001](./RFC.md) | [FDD](./FDD.md) | [Índice de ADRs](./adrs/README.md)

---

## 1. Resumo e Contexto da Feature

O Order Management System (OMS) gerencia atualmente usuários, clientes, produtos e o ciclo de vida completo de pedidos (`PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`), mas não possui nenhum mecanismo de notificação externa quando o status de um pedido muda.

Esta feature introduz um **Sistema de Webhooks Outbound de Notificação de Pedidos**, permitindo que clientes B2B cadastrem endpoints HTTPS via API para receber notificações automáticas, autenticadas e em tempo quase real (abaixo de 10 segundos) sempre que o status de seus pedidos for alterado. A entrega tem prazo estimado de **3 sprints**, incluindo revisão obrigatória de segurança antes do lançamento em produção.

---

## 2. Problema e Motivação

Três clientes B2B estratégicos — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — formalizaram a necessidade de ser notificados automaticamente quando seus pedidos mudam de status no OMS.

Atualmente, esses integradores precisam executar *polling* periódico contra `GET /api/v1/orders` para detectar alterações, o que gera:
- **Latência operacional e atraso de integração** nos fluxos internos dos clientes;
- **Custo e carga desnecessária** tanto para a infraestrutura dos clientes quanto para a API do OMS;
- **Risco direto de perda de receita (churn):** a **Atlas Comercial** sinalizou que pode migrar para um concorrente caso a funcionalidade não seja entregue até o fim do trimestre (com meta comercial para o fim de novembro).

---

## 3. Público-Alvo e Cenários de Uso

### Perfis Envolvidos
1. **Clientes B2B Integradores (Atlas Comercial, MaxDistribuição, Nova Cargo e futuros clientes):** consomem notificações HTTPS em seus sistemas/ERPs e consultam `GET /api/v1/orders/:id` caso precisem dos itens completos do pedido.
2. **Usuários Operadores / Representantes de Clientes (`OPERATOR` e `ADMIN` autenticados via JWT):** cadastram, editam, listam e removem configurações de webhook, rotacionam credenciais e consultam o histórico das últimas entregas diretamente pela API do OMS.
3. **Administradores da Plataforma (`ADMIN`):** investigam falhas permanentes na Dead Letter Queue (DLQ) e executam reprocessamento manual (replay) com trilha de auditoria.

### Cenários Principais de Uso
- **Cenário 1 — Onboarding de notificações seletivas:** Um representante da Atlas Comercial cadastra um webhook HTTPS para o `customer_id` da empresa escolhendo ouvir apenas `SHIPPED` e `DELIVERED`, recebendo uma secret exclusiva para validar assinaturas HMAC-SHA256.
- **Cenário 2 — Notificação automática em tempo quase real:** Quando um pedido da Atlas muda para `SHIPPED`, o OMS envia automaticamente um payload enxuto assinado em menos de 10 segundos, permitindo que o ERP do cliente reaja sem fazer polling em `GET /api/v1/orders`.
- **Cenário 3 — Indisponibilidade temporária do cliente:** Durante uma manutenção planejada de 2 horas da MaxDistribuição, o OMS retenta o envio automaticamente com backoff exponencial por até ~15 horas; assim que o cliente volta ao ar, recebe o evento com o mesmo `X-Event-Id`.
- **Cenário 4 — Recuperação de falha prolongada:** Se a Nova Cargo ficar fora do ar por mais de 15 horas, os eventos não entregues ficam preservados na DLQ; após normalização, um usuário `ADMIN` executa o replay manual via endpoint administrativo auditado.
- **Cenário 5 — Rotação segura de credencial:** Após suspeita de vazamento de secret em logs do cliente, o integrador solicita rotação via API e tem 24 horas de convivência entre a chave antiga e a nova para migrar seus servidores sem interrupção.

---

## 4. Objetivos e Métricas de Sucesso

| Objetivo | Métrica | Meta Quantitativa | Origem |
| --- | --- | --- | --- |
| **Entregar notificações em tempo quase real** | Latência ponta a ponta entre mudança de status no OMS e envio ao cliente | **< 10 segundos** (com polling do worker a cada 2s) | `[09:02] Marcos`, `[09:10] Larissa` |
| **Reter clientes B2B estratégicos e eliminar polling manual** | Clientes demandantes atendidos na entrega inicial e prazo de entrega | **3 de 3 clientes B2B** (Atlas Comercial, MaxDistribuição, Nova Cargo) habilitados dentro de **3 sprints** (meta: fim de novembro) | `[09:00] Marcos`, `[09:45]`–`[09:47]` |
| **Absorver janelas de manutenção de clientes sem perda de eventos** | Janela de resiliência automática de retries antes de DLQ | **5 retentativas** cobrindo janela de **~15 horas** (`1m`, `5m`, `30m`, `2h`, `12h`), com **0 eventos perdidos silenciosamente** | `[09:16]`–`[09:18] Diego` |
| **Permitir troca segura de credenciais sem downtime** | Período de convivência (grace period) na rotação de secret HMAC | **24 horas** de validade simultânea entre secret antiga e nova | `[09:21]`–`[09:22] Sofia` |
| **Dar visibilidade de diagnóstico ao integrador** | Profundidade do histórico consultável por endpoint de webhook | Últimas **100 entregas** disponíveis via API com status, payload, resposta e tempo de resposta | `[09:34] Marcos` |

---

## 5. Escopo

### Incluso nesta Fase
- Notificações estritamente **outbound** (OMS → endpoint HTTPS do cliente) disparadas a partir de mudanças de status de pedidos.
- CRUD completo de configuração de webhooks via API autenticada (`POST`, `GET` por cliente, `PATCH`, `DELETE`), com `customer_id` informado no body/path e filtro configurável de status de pedido.
- Geração automática de secret exclusiva por endpoint, assinatura **HMAC-SHA256** (`X-Signature`) e rotação via API com **grace period de 24 horas**.
- Entrega **at-least-once** com identificador único por evento (`X-Event-Id`), payload JSON enxuto (snapshot no momento da transição, sem lista de `items`, teto de 64 KB) e headers de identificação e segurança (`X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`).
- Persistência atômica via padrão outbox no MySQL e worker separado em polling de 2 segundos (single-worker).
- Política de 5 tentativas com backoff exponencial (`1m / 5m / 30m / 2h / 12h`), timeout HTTP de 10 segundos e tabela separada de Dead Letter Queue (`webhook_dead_letter`).
- Endpoint de consulta de histórico das últimas 100 entregas (`GET /api/v1/webhooks/:id/deliveries`).
- Endpoint administrativo de replay manual da DLQ (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`) restrito à role `ADMIN` e com log de auditoria.
- Documentação da integração (incluindo deduplicação via `X-Event-Id`) no portal de desenvolvedor.

### Fora de Escopo (Descartado ou Adiado na Reunião)
1. **Webhooks inbound (cliente → OMS):** Explicitamente excluído — clientes desejam apenas receber notificações (`[09:02] Sofia/Marcos`).
2. **Notificação por e-mail como fallback de falha:** Alertar clientes por e-mail após falhas consecutivas (ex.: 3 falhas seguidas) foi adiado para fase futura após medição de impacto (`[09:37]–[09:38] Marcos/Larissa`).
3. **Dashboard / painel visual para clientes:** Gestão visual de webhooks foi explicitamente removida desta entrega (projeto separado do time de frontend); clientes operam exclusivamente via API (`[09:39]–[09:40] Marcos/Larissa`).
4. **Arquivamento/expurgo automático da tabela outbox:** Arquivar linhas entregues após ~30 dias foi registrado como fora de escopo desta fase (`[09:08] Diego`).
5. **Rate limiting outbound por cliente:** Adiado para observação pós-lançamento; será implementado caso se torne um problema real em produção (`[09:38]–[09:39] Diego/Larissa`).
6. **Garantia de ordenação global e múltiplos workers concorrentes:** Escala horizontal com particionamento por `order_id` ou lock pessimista foi adiada para necessidade futura (`[09:12]–[09:14] Diego/Larissa/Marcos`).

---

## 6. Requisitos Funcionais

| ID | Requisito Funcional | Origem |
| --- | --- | --- |
| **PRD-FR-01** | **Cadastrar webhook outbound:** Permitir cadastrar um webhook via `POST` autenticado informando `customer_id` (no body/path, não inferido do JWT), `url` (HTTPS obrigatória) e lista de status de pedido de interesse; gerar secret exclusiva no servidor e retorná-la na criação. | `[09:21]`, `[09:23]`, `[09:31]`–`[09:32]` |
| **PRD-FR-02** | **Listar webhooks por cliente:** Permitir consultar via `GET` os webhooks cadastrados de um cliente (`customer_id`), sem expor a secret em texto claro. | `[09:33] Bruno` |
| **PRD-FR-03** | **Editar webhook:** Permitir atualizar parcialmente via `PATCH` a URL (mantendo validação HTTPS), os status assinados e o estado ativo/inativo do endpoint. | `[09:21] Bruno`, `[09:33] Bruno` |
| **PRD-FR-04** | **Remover webhook:** Permitir excluir uma configuração de webhook via `DELETE`. | `[09:33] Bruno` |
| **PRD-FR-05** | **Filtragem por status na gravação do evento:** Cada endpoint escolhe quais status de pedido deseja receber; se nenhum webhook ativo do cliente assinar o novo status, nenhum evento é inserido na fila outbox. | `[09:33]`–`[09:34] Marcos/Bruno/Diego` |
| **PRD-FR-06** | **Envio de payload enxuto com snapshot:** Enviar evento JSON contendo `event_id`, `event_type` (`"order.status_changed"`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents` (sem lista de `items`), refletindo o estado exato no momento da transição. | `[09:43]`–`[09:44] Diego/Bruno`, `[09:51]`–`[09:52] Larissa/Diego` |
| **PRD-FR-07** | **Assinatura HMAC-SHA256 e headers de segurança/identificação:** Assinar o corpo do request com HMAC-SHA256 usando a secret do endpoint e enviar os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`. | `[09:20]`–`[09:22] Sofia`, `[09:44]`–`[09:45] Diego/Sofia` |
| **PRD-FR-08** | **Rotação de secret com grace period de 24h:** Disponibilizar endpoint para o cliente solicitar nova secret, mantendo a secret anterior válida em paralelo por 24 horas antes de expirar. | `[09:21]`–`[09:22] Sofia` |
| **PRD-FR-09** | **Garantia at-least-once com `X-Event-Id`:** Gerar UUID único por evento na inserção e mantê-lo constante em todas as tentativas de entrega para permitir deduplicação no cliente. | `[09:24]`–`[09:26] Diego/Larissa` |
| **PRD-FR-10** | **Retry automático com backoff exponencial e DLQ:** Reenviar automaticamente eventos com falha ou timeout em 5 tentativas (`1m`, `5m`, `30m`, `2h`, `12h`) e mover falhas permanentes para tabela dedicada de Dead Letter Queue com payload, motivo e timestamp. | `[09:14]`–`[09:18] Diego/Larissa` |
| **PRD-FR-11** | **Histórico de entregas por webhook:** Permitir consultar via `GET /api/v1/webhooks/:id/deliveries` as últimas 100 entregas de um webhook, informando sucesso/falha, payload, resposta recebida e tempo de resposta. | `[09:34] Marcos` |
| **PRD-FR-12** | **Replay manual de DLQ restrito a `ADMIN` com auditoria:** Permitir que usuários com papel `ADMIN` recolocem eventos da DLQ como pendentes via `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, registrando em log de auditoria quem executou o replay. | `[09:18] Diego`, `[09:35]`–`[09:36] Diego/Sofia/Larissa` |

---

## 7. Requisitos Não Funcionais

| ID | Categoria | Requisito Não Funcional | Origem |
| --- | --- | --- | --- |
| **PRD-NFR-01** | Performance / SLA | Tempo entre mudança de status e tentativa inicial de entrega inferior a **10 segundos** (atendido por worker em polling de **2 segundos**). | `[09:02] Marcos`, `[09:09]`–`[09:10]` |
| **PRD-NFR-02** | Confiabilidade / Consistência | Atomicidade transacional entre atualização do status do pedido e registro do evento; indisponibilidade ou lentidão de clientes não pode travar nem reverter `PATCH /api/v1/orders/:id/status`. | `[09:04]`–`[09:06]`, `[09:40]`–`[09:41]` |
| **PRD-NFR-03** | Resiliência | Timeout rígido de **10 segundos** para cada chamada HTTP outbound do worker; ausência de resposta nesse prazo caracteriza falha elegível a retry. | `[09:42] Sofia/Diego` |
| **PRD-NFR-04** | Segurança de Transporte | **TLS obrigatório:** apenas URLs `https://` são aceitas no cadastro e edição de webhooks; URLs `http://` são rejeitadas com erro de validação. | `[09:23] Sofia` |
| **PRD-NFR-05** | Segurança / Integridade | **Limite de tamanho de payload de 64 KB:** eventos que excederem 64 KB devem falhar explicitamente com erro, sem truncamento. | `[09:23]`–`[09:24] Sofia/Diego/Larissa` |
| **PRD-NFR-06** | Disponibilidade / Isolamento | Worker executando em **processo separado** da API HTTP para que reinícios da API não interrompam entregas. | `[09:11] Diego/Larissa` |
| **PRD-NFR-07** | Ordenação (Limitação Conhecida) | Ordenação implícita por `order_id` no modelo single-worker inicial; **sem promessa de ordenação global** entre pedidos. | `[09:12]`–`[09:14] Diego/Larissa/Marcos` |
| **PRD-NFR-08** | Controle de Acesso e Padronização | Autenticação JWT em todos os endpoints; role `ADMIN` obrigatória no replay de DLQ; reuso dos padrões do OMS (erros com prefixo `WEBHOOK_`, chaves UUID e logs Pino sem vazamento de secrets). | `[09:28]`–`[09:30]`, `[09:36]`, `[09:51]` |

---

## 8. Decisões e Trade-offs Principais

As decisões arquiteturais detalhadas constam no [RFC-001](./RFC.md) e nos [ADRs 001–007](./adrs/README.md). Em nível de produto e engenharia, os principais trade-offs acordados são:

1. **Outbox no MySQL em vez de fila externa (Redis Streams):** Evita nova infraestrutura para time enxuto e garante atomicidade com pedidos, aceitando gerenciar arquivamento da outbox em fase futura ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)).
2. **Polling de 2 segundos em single-worker:** Cumpre com folga o SLA `< 10s` e preserva ordenação por pedido, aceitando latência mínima de até 2s e adiando escala multi-worker para quando o volume exigir ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)).
3. **5 retries (~15h) + DLQ com replay manual `ADMIN`:** Cobre manutenções planejadas de clientes sem acumular falhas eternas, exigindo ação manual de administrador caso um cliente fique offline por mais de 15h ([ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)).
4. **HMAC-SHA256 com secret por endpoint + rotação de 24h:** Contém vazamentos em um único endpoint e evita downtime na troca de chave, adicionando gestão temporária de duas chaves e exigindo revisão de segurança dedicada ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-por-endpoint.md)).
5. **Entrega `at-least-once` com `X-Event-Id`:** Elimina perda silenciosa de eventos com complexidade realista, transferindo ao cliente a responsabilidade de deduplicar eventos repetidos ([ADR-005](./adrs/ADR-005-entrega-at-least-once-com-event-id.md)).
6. **Payload enxuto (sem `items`) em snapshot imutável:** Mantém mensagens abaixo de 64 KB e fiéis ao momento da transição, exigindo que clientes que precisem dos itens consultem `GET /api/v1/orders/:id` ([ADR-007](./adrs/ADR-007-snapshot-de-payload-e-uuids-na-outbox.md)).

---

## 9. Dependências

### Dependências Técnicas
- **Módulo de Pedidos (`src/modules/orders/order.service.ts`):** Integração transacional no método `changeStatus` para enfileirar eventos sem quebrar fluxos de estoque e histórico.
- **Infraestrutura transversal do OMS:** Autenticação JWT e `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`), tratamento de erros (`src/middlewares/error.middleware.ts`), logger Pino (`src/shared/logger/index.ts`) e banco MySQL via Prisma (`prisma/schema.prisma`).
- **Operação de novo processo:** Provisionamento e monitoramento do processo separado `npm run worker` (`src/worker.ts`) no ambiente de produção.

### Dependências de Time e Processo
- **Revisão de Segurança (Sofia):** Reserva obrigatória de **pelo menos 2 dias úteis** antes do deploy para revisar implementação de HMAC-SHA256 e geração/rotação de secrets (`[09:46] Sofia`).
- **Documentação no Portal de Desenvolvedor (Marcos):** Publicar guia de integração via API, validação HMAC e orientação destacada sobre deduplicação por `X-Event-Id` antes do onboarding dos clientes (`[09:26]`, `[09:40] Marcos`).
- **Alinhamento comercial (Marcos):** Confirmação do prazo de 3 sprints (fim de novembro) com Atlas Comercial, MaxDistribuição e Nova Cargo (`[09:47]–[09:49] Marcos`).

---

## 10. Riscos e Mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| **Atraso além do prazo comercial da Atlas Comercial (fim de novembro)** | Média | Alto (risco de churn para concorrente) | Escopo estritamente controlado em 3 sprints (sem e-mail, dashboard ou rate limit), reuso máximo dos padrões existentes do OMS e revisão da Sofia já prevista no cronograma. |
| **Clientes não implementarem deduplicação por `X-Event-Id`** | Média | Médio (processamento duplicado no sistema do cliente) | Documentação destacada no portal de desenvolvedor pelo PM e validação assistida durante o onboarding dos 3 clientes piloto. |
| **Vazamento de secret de webhook em logs internos ou do cliente** | Baixa | Alto (forjamento de eventos) | Secret exclusiva por endpoint (contém blast radius), rotação com grace period de 24h, extensão de `redactPaths` no Pino e revisão de segurança obrigatória da Sofia (≥ 2 dias úteis). |
| **Falha na inserção da outbox impactar a mudança de status de pedidos** | Baixa | Alto (erro ao atualizar pedido) | Função `publishWebhookEvent` enxuta e testada em transação Prisma, payload compacto bem abaixo de 64 KB e monitoramento de erros transacionais. |
| **Acúmulo de eventos na outbox ou na DLQ sem ação proativa** | Média | Médio (degradação de leitura ou notificações represadas) | Índices em `(status, created_at)`, leitura em batches pequenos, separação física da DLQ, métricas de profundidade de fila/DLQ e planejamento pós-MVP para arquivamento após 30 dias. |

---

## 11. Critérios de Aceitação

- [ ] Usuários autenticados conseguem cadastrar (`POST`), listar por `customer_id` (`GET`), editar (`PATCH`) e remover (`DELETE`) webhooks HTTPS via API.
- [ ] Cadastro ou edição com URL `http://` é rejeitado com erro de validação.
- [ ] Apenas transições para status presentes na lista de eventos configurada no webhook geram notificações.
- [ ] Alterações de status de pedido notificam endpoints ativos em menos de **10 segundos** em condições normais, com payload JSON enxuto (sem `items`) contendo todos os campos definidos e headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id`.
- [ ] A assinatura `X-Signature` é verificável via HMAC-SHA256 usando a secret retornada na criação; após rotação de secret, a chave antiga segue válida por **24 horas** e deixa de ser aceita após esse prazo.
- [ ] Falhas HTTP ou timeouts superiores a **10 segundos** disparam **5 retentativas** (`1m`, `5m`, `30m`, `2h`, `12h`) e, persistindo a falha, movem o evento para `webhook_dead_letter`.
- [ ] O endpoint `GET /api/v1/webhooks/:id/deliveries` exibe até as últimas **100 entregas** com status, payload, resposta e tempo de resposta.
- [ ] O endpoint `POST /api/v1/admin/webhooks/dead-letter/:id/replay` aceita apenas usuários com role `ADMIN`, recoloca o evento na fila preservando `X-Event-Id` e registra auditoria de quem acionou.
- [ ] Eventos com payload acima de **64 KB** falham explicitamente sem truncamento.
- [ ] A implementação de HMAC e geração/rotação de secrets foi formalmente aprovada na revisão de segurança da Sofia, e a documentação de integração (incluindo `at-least-once` + `X-Event-Id`) está publicada no portal de desenvolvedor.

---

## 12. Estratégia de Testes e Validação

1. **Testes automatizados (Vitest + Supertest):**
   - **Unitários:** validação de schemas Zod (URL HTTPS, lista de `OrderStatus`), cálculo e verificação HMAC-SHA256 (incluindo janela de grace period de 24h), cálculo de backoff exponencial (`1m/5m/30m/2h/12h`) e validação do teto de 64 KB.
   - **Integração e ponta a ponta:** CRUD completo e RBAC (`OPERATOR` bloqueado com `403` no replay de DLQ; `ADMIN` autorizado), atomicidade transacional em `OrderService.changeStatus` (commit conjunto e rollback em erro de estoque ou erro de outbox), ciclo completo do worker contra receptor HTTP mockado (entrega `2xx`, timeout `> 10s`, retry e movimentação para DLQ, replay preservando `X-Event-Id`, histórico de deliveries).
2. **Revisão de segurança (Gate de lançamento):**
   - Revisão dedicada de pelo menos **2 dias úteis** pela Sofia cobrindo entropia na geração de secrets, implementação HMAC-SHA256, fluxo de rotação em 24h, obrigatoriedade de TLS e redaction de logs.
3. **Validação piloto com clientes B2B:**
   - Onboarding assistido em ambiente de homologação/produção com **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo**, validando verificação de assinatura, latência `< 10s`, consulta de deliveries e comportamento idempotente com `X-Event-Id`.
