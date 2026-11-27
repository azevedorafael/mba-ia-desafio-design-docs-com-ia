# ADR-002: Worker em Processo Separado com Polling de 2 Segundos

## Status

Aceito — definido na reunião técnica de arquitetura (quinta-feira, 09:00).

**Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior, Plataforma), Bruno (Engenheiro Pleno, Pedidos), Marcos (PM).

## Contexto

Com a adoção do padrão Outbox no MySQL ([ADR-001](./ADR-001-outbox-no-mysql.md)), é necessário definir onde e como os eventos pendentes da tabela `webhook_outbox` serão consumidos e entregues aos clientes B2B.

Os clientes definiram que entregas abaixo de 10 segundos atendem à expectativa de "tempo real" (`[09:02] Marcos`). O banco de dados do OMS é MySQL 8.0 ([docker-compose.yml](../../docker-compose.yml)), que não dispõe de um mecanismo nativo de pub/sub como `LISTEN/NOTIFY` do PostgreSQL. Além disso, a aplicação atual possui um único entry-point HTTP em [src/server.ts](../../src/server.ts) e usa `PrismaClient` instanciado em [src/config/database.ts](../../src/config/database.ts).

## Decisão

Executar o consumidor da outbox como um **processo Node.js separado** operando em **polling contínuo a cada 2 segundos**:

1. Criar um novo entry-point `src/worker.ts` (análogo a `src/server.ts`) com script dedicado `npm run worker` em `package.json`, concentrando a lógica de processamento dentro do módulo de webhooks (`src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`).
2. O processo worker abre sua própria instância de `PrismaClient` conectada ao mesmo banco (`DATABASE_URL`), já que o pool do Prisma é isolado por processo.
3. A cada ciclo de **2 segundos**, o worker consulta os eventos pendentes mais antigos em pequenos lotes (ordenados por `created_at`), realiza o disparo HTTP (com timeout de 10 segundos) e atualiza o status do registro.
4. Operar inicialmente em modelo **single-worker**, garantindo ordenação implícita por `order_id` conforme `created_at` na outbox, documentando explicitamente que **não há garantia de ordenação global** caso haja escala horizontal futura.

## Alternativas Consideradas

### 1. Executar o loop do worker dentro do mesmo processo da API (`src/server.ts`)
- **Prós:** Apenas um processo para fazer deploy e monitorar; compartilha o mesmo `PrismaClient`.
- **Contras:** Reinícios, deploys ou falhas da API derrubam ou interrompem o processamento de webhooks; picos de envio HTTP competem por CPU e event loop com as requisições REST do OMS.
- **Motivo do descarte:** Desacoplamento operacional considerado obrigatório (`[09:11] Diego`).

### 2. Triggers do MySQL para notificação reativa
- **Prós:** Reação imediata ao `INSERT` na outbox, sem ciclos de polling ocioso.
- **Contras:** Triggers no MySQL executam apenas SQL e não notificam processos externos nativamente; acionar o worker exigiria soluções frágeis (como escrita em arquivo ou chamadas externas não padronizadas a partir do banco).
- **Motivo do descarte:** Complexidade desnecessária e arquitetura anti-idiomática no MySQL, dado que polling de 2 segundos atende com folga o requisito de `< 10s` (`[09:09] Diego`).

### 3. Múltiplos workers em paralelo com particionamento por `order_id` ou lock pessimista desde o dia 1
- **Prós:** Maior vazão horizontal desde o lançamento.
- **Contras:** Introduz complexidade de coordenação concorrente (particionamento por `order_id` ou lock pessimista) sem demanda de volume comprovada, além de os clientes não exigirem ordenação global.
- **Motivo do descarte:** Adiado para necessidade futura de escala (`[09:12] Diego`, `[09:13] Diego`).

## Consequências

### Positivas
- **Isolamento de ciclo de vida:** Deploys ou restarts da API HTTP não interrompem o worker (e vice-versa).
- **Simplicidade operacional:** Mesma stack TypeScript/Prisma/MySQL, sem dependência de brokers externos ou mecanismos exóticos no banco.
- **SLA atendido com folga:** Latência de polling de no máximo 2 segundos encaixa confortavelmente na meta de `< 10 segundos` validada com produto e clientes.
- **Ordenação implícita por pedido:** Com single-worker lendo por `created_at`, transições rápidas de um mesmo pedido (`PAID` → `PROCESSING` → `SHIPPED`) tendem a ser enviadas na sequência correta.

### Negativas e Trade-offs
- **Latência mínima de até 2 segundos:** Mesmo em carga baixa, um evento pode aguardar até o próximo tick de polling para iniciar o disparo.
- **Consultas periódicas em idle:** O banco recebe uma query leve a cada 2 segundos mesmo quando não há eventos pendentes.
- **Limitação conhecida de escala e ordenação:** O modelo single-worker não escala horizontalmente sem trabalho adicional; ao introduzir múltiplos workers no futuro, será necessário adotar particionamento por `order_id` ou locking explícito, e não existe garantia de ordenação global entre pedidos distintos.
- **Conexões adicionais no MySQL:** O worker mantém seu próprio pool de conexões Prisma separado da API.

## Rastreabilidade

- `TRANSCRICAO.md`: `[09:02] Marcos`, `[09:09] Diego`, `[09:09] Bruno`, `[09:10] Marcos`, `[09:10] Larissa`, `[09:11] Diego`, `[09:11] Larissa`, `[09:11] Bruno`, `[09:12] Larissa`, `[09:12] Diego`, `[09:13] Bruno`, `[09:13] Diego`, `[09:13] Larissa`, `[09:14] Marcos`, `[09:28] Bruno`, `[09:29] Diego`, `[09:30] Bruno`, `[09:42] Diego`
- Código base: `src/server.ts`, `src/config/database.ts`, `package.json`, `docker-compose.yml`
