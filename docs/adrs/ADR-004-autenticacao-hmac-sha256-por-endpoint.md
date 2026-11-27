# ADR-004: Autenticação de Webhooks via HMAC-SHA256 com Secret por Endpoint e Rotação em 24h

## Status

Aceito — definido na reunião técnica de arquitetura (quinta-feira, 09:00).

**Decisores:** Sofia (Segurança), Larissa (Tech Lead), Diego (Engenheiro Sênior, Plataforma), Bruno (Engenheiro Pleno, Pedidos), Marcos (PM).

## Contexto

O OMS enviará eventos contendo dados de pedidos para endpoints HTTP externos operados por clientes B2B. Como os endpoints dos clientes ficam expostos à internet, o receptor precisa validar de forma criptográfica:
1. **Autenticidade:** que a requisição foi realmente emitida pelo OMS.
2. **Integridade:** que o corpo do payload não foi adulterado em trânsito.

Além disso, já houve histórico de cliente vazando credencial em logs da própria aplicação (`[09:22] Diego`), o que torna indispensável isolar o impacto de um vazamento e viabilizar troca de segredo sem indisponibilidade (zero-downtime rotation).

## Decisão

Adotar assinatura **HMAC-SHA256 sobre o corpo bruto da requisição** com **secret única por endpoint de webhook** e **rotação via API com período de carência (grace period) de 24 horas**:

1. **Algoritmo e header:** O worker calcula o HMAC-SHA256 do payload JSON usando a secret do endpoint e envia o resultado no header `X-Signature`, acompanhado de `X-Timestamp` (permitindo detecção de replay attack pelo cliente) e `X-Webhook-Id` (identificando qual cadastro originou o envio).
2. **Secret gerada pelo servidor, única por endpoint:** No cadastro do webhook (`POST`), o OMS gera uma secret exclusiva para aquele endpoint e a retorna na criação. Cada configuração armazena sua própria secret associada a `url`, `customer_id` e estado ativo.
3. **Rotação com grace period de 24h:** Expor endpoint para o cliente solicitar rotação da secret. Durante 24 horas após a rotação, tanto a secret nova quanto a anterior permanecem válidas em paralelo para permitir migração segura do lado do cliente; encerrado o prazo, a secret antiga é invalidada.
4. **Higiene de logs e revisão de segurança:** O transporte exige HTTPS (validação Zod) e a implementação de HMAC e geração de secret passará por revisão obrigatória de segurança (mínimo de 2 dias úteis reservados para Sofia antes do deploy). No logger Pino ([src/shared/logger/index.ts](../../src/shared/logger/index.ts)), os campos de secret devem ser protegidos contra exposição em log via `redactPaths`.

## Alternativas Consideradas

### 1. Secret global única compartilhada por toda a plataforma OMS
- **Prós:** Implementação mais simples (uma variável de ambiente) e sem necessidade de armazenar secret por cadastro.
- **Contras:** Raio de impacto (blast radius) catastrófico: se um único cliente vazar a secret em seus logs — cenário já ocorrido no passado —, todos os demais clientes B2B ficam expostos a forjamento de eventos e precisariam rotacionar credenciais simultaneamente.
- **Motivo do descarte:** Risco inaceitável de segurança multi-tenant (`[09:21] Sofia`, `[09:22] Diego`).

### 2. Rotação imediata sem período de carência (invalidação instantânea da secret antiga)
- **Prós:** Modelo de dados mais simples (apenas uma coluna `secret`, sem controle de expiração da anterior).
- **Contras:** Qualquer evento em trânsito ou atraso na atualização da configuração no servidor do cliente causaria falhas imediatas de verificação de assinatura, gerando janela de indisponibilidade a cada rotação.
- **Motivo do descarte:** Incompatível com operação segura sem downtime na migração dos clientes (`[09:21] Sofia`, `[09:22] Sofia`).

## Consequências

### Positivas
- **Padrão de mercado:** HMAC-SHA256 possui suporte nativo e bibliotecas consolidadas em todas as linguagens usadas pelos clientes B2B.
- **Isolamento de incidentes:** Vazamento de uma secret afeta exclusivamente um único endpoint de um único cliente.
- **Rotação sem indisponibilidade:** O grace period de 24 horas permite atualizar o receptor do cliente com segurança antes de aposentar a credencial antiga.
- **Proteção complementar contra replay:** Combinado com `X-Timestamp` e TLS obrigatório (`https://`), fornece base sólida de segurança de transporte e aplicação.

### Negativas e Trade-offs
- **Complexidade na assinatura durante o grace period:** Durante as 24 horas de transição, o modelo de dados precisa manter a secret anterior com timestamp de expiração, e o mecanismo de envio/validação deve comportar a convivência temporária das duas chaves até a expiração.
- **Armazenamento sensível no banco:** Diferente de senhas de usuários (hasheadas com `bcrypt` em `users.passwordHash`), a secret HMAC precisa ser legível pelo worker para assinar payloads outbound, exigindo cuidados redobrados de acesso ao banco e redaction em logs.
- **Dependência de revisão de segurança no cronograma:** Exige reserva explícita de 2 dias úteis de revisão da equipe de segurança antes do deploy em produção.

## Rastreabilidade

- `TRANSCRICAO.md`: `[09:19] Sofia`, `[09:20] Sofia`, `[09:20] Bruno`, `[09:21] Sofia`, `[09:21] Bruno`, `[09:22] Diego`, `[09:22] Sofia`, `[09:23] Sofia`, `[09:31] Marcos`, `[09:44] Diego`, `[09:44] Sofia`, `[09:46] Sofia`
- Código base: `src/shared/logger/index.ts`, `prisma/schema.prisma`
