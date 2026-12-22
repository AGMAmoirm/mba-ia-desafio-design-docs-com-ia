# FDD · Webhooks de mudança de status de pedidos

Documento de implementação. As decisões estão nos [ADRs](adrs/README.md) e a proposta arquitetural na [RFC](RFC.md). Cada item com ID tem origem no [TRACKER](TRACKER.md). Onde a reunião não definiu um detalhe (grafia de campos, caminhos de rota, códigos HTTP de sucesso, nomes de métricas), o texto diz **"proposta"**: são escolhas de desenho para revisão, não decisões da reunião.

## Contexto e motivação técnica

Hoje o OMS não tem mecanismo de notificação externa: os clientes B2B consultam `GET /orders` periodicamente ([09:00] Marcos). A mudança de status é feita por `OrderService.changeStatus` em uma transação Prisma que valida a transição, debita ou repõe estoque, atualiza `orders` e grava `order_status_history` ([order.service.ts](../src/modules/orders/order.service.ts)). Uma chamada HTTP dentro dessa transação travaria mudanças de status de outros pedidos ([09:04] Bruno). A solução precisa: registrar o evento de forma atômica com a transição, entregá-lo fora da transação, tolerar clientes indisponíveis e permitir investigação.

## Objetivos técnicos

| ID | Objetivo | Fonte |
|---|---|---|
| OT-01 | Gravar o evento na mesma transação da mudança de status; rollback desfaz os dois | [09:40] Bruno |
| OT-02 | Entregar em menos de 10 s com o worker em condição normal (p95, ver PRD OBJ01) | [09:02] Marcos |
| OT-03 | Nunca perder evento: at-least-once com `X-Event-Id` estável | [09:26] Larissa |
| OT-04 | Tolerar até ~15 h de indisponibilidade do receptor antes da DLQ | [09:17] Diego |
| OT-05 | Não introduzir infraestrutura nova: mesmo MySQL, mesma stack | [09:07] Diego |

## Escopo e exclusões

**Incluso:** módulo `src/modules/webhooks`, CRUD de cadastro de endpoints, rotação de segredo, publicação na outbox a partir de `changeStatus`, worker separado, retentativa com backoff, DLQ, replay administrativo e histórico de entregas.

**Excluído nesta fase:**

| ID | Exclusão | Fonte |
|---|---|---|
| EXC-01 | E-mail de aviso quando o webhook falha repetidamente | [09:37] Larissa |
| EXC-02 | Rate limiting de saída por cliente (observar e decidir depois) | [09:39] Larissa |
| EXC-03 | Dashboard visual para o cliente | [09:40] Larissa |
| EXC-04 | Arquivamento automático de linhas entregues (~30 dias) | [09:08] Diego |
| EXC-05 | Múltiplos workers e ordenação global | [09:13] Larissa |
| EXC-06 | Webhooks de entrada (o cliente enviando para o OMS) | [09:02] Marcos |

## Premissas

| ID | Premissa adotada | Justificativa e fonte |
|---|---|---|
| PREM-01 | **"5 tentativas" significa 5 retentativas depois da chamada inicial: até 6 chamadas HTTP por evento.** | A reunião decide "5 tentativas, backoff 1m/5m/30m/2h/12h" ([09:17] Larissa) e Diego descreve "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego). Os cinco intervalos somam 14 h 36 min: só há "quase 15 horas" se houver uma espera antes de cada uma das cinco tentativas. A leitura "5 chamadas no total" usaria só quatro intervalos (2 h 36 min) e deixaria o de 12 h sem uso. A premissa vale para implementação e testes; a sessão de revisão do design ([09:50] Larissa) pode revertê-la, e nesse caso só muda a constante `MAX_RETRIES` e o teste CAT-05. |
| PREM-02 | Sucesso de entrega = resposta HTTP 2xx dentro de 10 s. Qualquer outro status, erro de rede ou timeout conta como falha. | **Proposta.** A reunião define o timeout ([09:42] Diego), mas não o critério de sucesso. |
| PREM-03 | Um único worker em execução. | [09:12] Diego, [09:13] Larissa |
| PREM-04 | O `customer_id` do cadastro vem no corpo (POST) ou na query (GET); o JWT identifica só o operador. Qualquer papel autenticado pode gerir cadastros nesta fase. | [09:32] Larissa, [09:37] Sofia. O JWT tem apenas `sub`, `email` e `role` ([auth.middleware.ts](../src/middlewares/auth.middleware.ts)). |
| PREM-05 | O payload é renderizado e congelado na inserção na outbox (snapshot). | [09:52] Larissa, [09:52] Bruno |

## Integração com o sistema existente

| ID | Arquivo real | Como o módulo de webhooks se integra |
|---|---|---|
| INT-01 | [src/modules/orders/order.service.ts](../src/modules/orders/order.service.ts) | Em `changeStatus`, depois de `tx.order.update` e `tx.orderStatusHistory.create` e antes do `findUnique` final, chamar `publishWebhookEvent(tx, order, from, to)` com o `tx` da transação ([09:41] Bruno). Passar `to` explicitamente: o objeto `order` lido no início ainda tem o status anterior. Exceção lançada pela publicação propaga e o Prisma faz rollback de tudo ([09:40] Bruno). O `OrderService` não recebe repositório novo: a função é pura e recebe o `tx` ([09:41] Diego). |
| INT-02 | [src/modules/orders/order.status.ts](../src/modules/orders/order.status.ts) | Sem alteração. `canTransition`, `shouldDebitStock` e `shouldReplenishStock` continuam decidindo antes da publicação: transição rejeitada lança `InvalidStatusTransitionError` e não gera evento. O enum `OrderStatus` é a lista válida para o filtro `statuses`. |
| INT-03 | [prisma/schema.prisma](../prisma/schema.prisma) | Novos modelos da seção "Modelo de dados" e nova migration. Relação `Customer 1—N WebhookEndpoint`; reuso do enum `OrderStatus`; IDs `String @id @default(uuid()) @db.Char(36)` como nos demais modelos ([09:51] Larissa). |
| INT-04 | [src/middlewares/auth.middleware.ts](../src/middlewares/auth.middleware.ts) | `router.use(authenticate)` em `webhook.routes.ts`, como em `order.routes.ts`. Na rota de replay, também `requireRole('ADMIN')` ([09:36] Larissa). `req.user.id` alimenta o registro de auditoria do replay ([09:36] Sofia). |
| INT-05 | [src/shared/errors/app-error.ts](../src/shared/errors/app-error.ts) e [src/shared/errors/http-errors.ts](../src/shared/errors/http-errors.ts) | Erros do módulo estendem `AppError` ou as subclasses existentes (`NotFoundError` não serve porque fixa o código `NOT_FOUND`; criar, por exemplo, `class WebhookNotFoundError extends AppError` com `404` e `WEBHOOK_NOT_FOUND`), seguindo o desenho de `InvalidStatusTransitionError` ([09:28] Bruno). |
| INT-06 | [src/middlewares/error.middleware.ts](../src/middlewares/error.middleware.ts) | Sem alteração. Já serializa qualquer `AppError` em `{"error":{"code","message","details"}}` ([09:29] Bruno). |
| INT-07 | [src/middlewares/validate.middleware.ts](../src/middlewares/validate.middleware.ts) | Validar body/params/query com os schemas Zod de `webhook.schemas.ts`. Atenção: esse middleware converte todo `ZodError` em `VALIDATION_ERROR`. Para devolver `WEBHOOK_INVALID_URL`, o service verifica o protocolo `https:` e lança o erro de domínio (o schema só garante que é URL). O middleware compartilhado não muda. |
| INT-08 | [src/routes/index.ts](../src/routes/index.ts) | Acrescentar `webhooks: WebhookController` ao tipo `Controllers` e, em `buildApiRouter`, `router.use('/webhooks', buildWebhookRouter(...))` e `router.use('/admin/webhooks', buildWebhookAdminRouter(...))`. O roteador fica aqui, não em `app.ts`. |
| INT-09 | [src/app.ts](../src/app.ts) | Em `buildControllers`, instanciar `WebhookRepository`, `WebhookService` e `WebhookController` com o `prisma` recebido, como nos outros módulos. `buildApp` não muda: já monta `/api/v1` com `buildApiRouter`. |
| INT-10 | [src/server.ts](../src/server.ts) e [src/config/database.ts](../src/config/database.ts) | `src/worker.ts` replica o bootstrap de `server.ts` (logger, tratamento de `SIGINT`/`SIGTERM`, `prisma.$disconnect()`), sem subir o Express. Usa `createPrismaClient()` para ter instância própria com a mesma `DATABASE_URL` ([09:30] Bruno). |
| INT-11 | [src/shared/logger/index.ts](../src/shared/logger/index.ts) | Logs de publicação, tentativa, DLQ e replay com o Pino existente ([09:29] Bruno). |
| INT-12 | [package.json](../package.json) | Novo script `worker` ([09:11] Larissa). **Proposta**, espelhando `dev`/`start`: `"worker": "node --env-file=.env dist/worker.js"` e `"worker:dev": "tsx watch --env-file=.env src/worker.ts"`. |

## Estrutura de arquivos

Arquivos que a implementação vai criar (novos) ou alterar. Nomes marcados com * são **proposta**; os demais foram citados na reunião.

```text
src/
├── server.ts                          existente, sem mudança (entry-point da API)
├── worker.ts                          NOVO entry-point do worker          [09:11] Larissa, [09:28] Bruno
├── app.ts                             ALTERADO: buildControllers           (INT-09)
├── routes/index.ts                    ALTERADO: registra /webhooks e /admin/webhooks (INT-08)
├── modules/orders/order.service.ts    ALTERADO: chama publishWebhookEvent  (INT-01)
└── modules/webhooks/                  NOVO módulo                          [09:27] Bruno
    ├── webhook.controller.ts          handlers HTTP
    ├── webhook.service.ts             regras de cadastro, rotação, replay
    ├── webhook.repository.ts          acesso Prisma às 4 tabelas
    ├── webhook.routes.ts              buildWebhookRouter / buildWebhookAdminRouter*
    ├── webhook.schemas.ts             schemas Zod (url, statuses, ids)
    ├── webhook.errors.ts*             subclasses de AppError com prefixo WEBHOOK_
    ├── webhook.publisher.ts*          publishWebhookEvent(tx, order, from, to)   [09:41] Bruno
    ├── webhook.processor.ts           loop de polling, envio, retry e DLQ        [09:28] Bruno
    └── webhook.signer.ts*             HMAC-SHA256 do corpo
prisma/
├── schema.prisma                      ALTERADO: 4 modelos + 2 enums (INT-03)
└── migrations/<timestamp>_webhooks/   NOVA migration
package.json                           ALTERADO: scripts worker e worker:dev (INT-12)
tests/                                 NOVOS testes dos critérios CAT-01..CAT-12
```

A reunião sugeriu `webhook.worker.ts` ou `webhook.processor.ts` ([09:28] Bruno); este FDD adota `webhook.processor.ts` para não confundir com a entry-point `src/worker.ts`.

## Modelo de dados

Quatro tabelas novas no MySQL existente. A coluna "Origem" indica o timestamp que sustenta o campo ou "proposta".

### `webhook_endpoints` (cadastro)

| Campo | Tipo | Origem |
|---|---|---|
| `id` | `Char(36)` UUID, PK | [09:51] Larissa |
| `customer_id` | `Char(36)`, FK `customers.id` | [09:21] Bruno |
| `url` | `VarChar(2048)`, somente `https://` | [09:21] Bruno, [09:23] Sofia (tamanho: proposta) |
| `secret` | `VarChar(128)`, gerado pelo OMS | [09:21] Bruno, [09:31] Marcos |
| `previous_secret` | `VarChar(128)` nulo | [09:21] Sofia (rotação) |
| `previous_secret_expires_at` | `DateTime` nulo = rotação + 24 h | [09:21] Sofia |
| `statuses` | `Json` (lista de `OrderStatus`) | [09:33] Marcos |
| `active` | `Boolean` | [09:21] Bruno |
| `created_at`, `updated_at` | `DateTime` | proposta (padrão dos modelos atuais) |

Índice: `@@index([customer_id, active])` (proposta, para a seleção de destinos na transição).

### `webhook_outbox` (fila)

| Campo | Tipo | Origem |
|---|---|---|
| `id` | `Char(36)` UUID, PK = `event_id` enviado em `X-Event-Id` | [09:25] Diego, [09:51] Larissa |
| `webhook_id` | `Char(36)`, FK `webhook_endpoints.id` | proposta (uma linha por destino inscrito) |
| `order_id` | `Char(36)` | [09:43] Diego |
| `event_type` | `VarChar(64)` = `order.status_changed` | [09:43] Diego |
| `payload` | `Json`, snapshot renderizado na inserção | [09:52] Larissa |
| `status` | enum `WebhookEventStatus` | [09:08] Diego |
| `attempts` | `Int` (retentativas já feitas, 0 a 5) | proposta, derivada de PREM-01 |
| `next_attempt_at` | `DateTime` | proposta, necessária para o backoff |
| `last_error` | `VarChar(500)` nulo | proposta |
| `created_at`, `updated_at` | `DateTime` | [09:08] Diego (`created_at`) |

Índices: `@@index([status])` e `@@index([created_at])` como dito em [09:08] Diego; **proposta** adicional de índice composto `@@index([status, next_attempt_at, created_at])` para a consulta do worker.

**Estados (`WebhookEventStatus`)**, os quatro citados em [09:08] Diego:

| Estado | Significado neste desenho |
|---|---|
| `PENDING` | Elegível para envio quando `next_attempt_at <= now()` |
| `PROCESSING` | Reservado pelo worker, chamada HTTP em curso |
| `FAILED` | Última chamada falhou; aguarda `next_attempt_at` para retentar |
| `DELIVERED` | Receptor respondeu 2xx |

```mermaid
stateDiagram-v2
    [*] --> PENDING: changeStatus commit (publishWebhookEvent)
    PENDING --> PROCESSING: worker reserva o lote
    FAILED --> PROCESSING: next_attempt_at vencido
    PROCESSING --> DELIVERED: HTTP 2xx em até 10 s
    PROCESSING --> FAILED: erro, não-2xx ou timeout, attempts < 5
    PROCESSING --> DLQ: falha com attempts = 5 (6a chamada)
    DLQ --> PENDING: replay ADMIN (mesmo id)
    DELIVERED --> [*]
```

Ao ir para a DLQ, a linha sai de `webhook_outbox` e entra em `webhook_dead_letter` na mesma transação, deixando a outbox "mais limpa" ([09:18] Diego).

### `webhook_dead_letter` (DLQ)

| Campo | Tipo | Origem |
|---|---|---|
| `id` | `Char(36)` UUID, PK (usado em `/dead-letter/:id/replay`) | [09:18] Diego |
| `event_id` | `Char(36)`, único | [09:25] Diego |
| `webhook_id`, `order_id` | `Char(36)` | proposta |
| `payload` | `Json` | [09:18] Diego |
| `reason` | `VarChar(500)`, motivo da falha | [09:18] Diego |
| `failed_at` | `DateTime` | [09:18] Diego |
| `replayed_by_id`, `replayed_at` | `Char(36)` FK `users.id` nulo, `DateTime` nulo | [09:36] Sofia (auditoria; colunas: proposta) |

### `webhook_deliveries` (histórico consultado pelo cliente)

| Campo | Tipo | Origem |
|---|---|---|
| `id` | `Char(36)` UUID | proposta |
| `event_id`, `webhook_id` | `Char(36)` | [09:34] Marcos |
| `attempt` | `Int` (1 a 6) | proposta |
| `result` | `VarChar(16)`: `delivered`, `failed`, `timeout` | [09:34] Marcos ("sucesso/falha") |
| `payload` | `Json` | [09:34] Marcos |
| `response_status`, `response_body` | `Int` nulo, `Text` nulo | [09:34] Marcos ("response") |
| `duration_ms` | `Int` | [09:34] Marcos ("tempo de resposta") |
| `created_at` | `DateTime` | proposta |

Índice: `@@index([webhook_id, created_at])` (proposta, para "os últimos 100").

## Fluxos detalhados

```mermaid
sequenceDiagram
    participant API as API (server.ts)
    participant DB as MySQL
    participant W as Worker (worker.ts)
    participant C as Receptor do cliente
    API->>DB: BEGIN, update orders, insert history, insert webhook_outbox (PENDING), COMMIT
    loop a cada 2 s
        W->>DB: seleciona lote pequeno elegível por created_at, marca PROCESSING
        W->>C: POST url (X-Event-Id, X-Signature, ...) timeout 10 s
        alt 2xx
            W->>DB: DELIVERED + webhook_deliveries
        else falha e attempts < 5
            W->>DB: FAILED, attempts+1, next_attempt_at + webhook_deliveries
        else falha e attempts = 5
            W->>DB: BEGIN, insert webhook_dead_letter, delete outbox, COMMIT
        end
    end
```

### FLX-01 · Cadastro

1. `POST /webhooks` valida `customer_id` (existe em `customers`), `url` (`https:`), `statuses` (subconjunto de `OrderStatus`).
2. Gera segredo aleatório (proposta: 32 bytes de `crypto.randomBytes`, hexadecimal) e grava o cadastro com `active = true`.
3. Devolve o segredo só nesta resposta e na rotação ([09:31] Marcos). Listagens não o exibem.

### FLX-02 · Criação do evento na outbox (dentro de `changeStatus`)

1. `publishWebhookEvent(tx, order, from, to)` busca, com o `tx`, os endpoints `active` do `order.customerId` cujo `statuses` contém `to`.
2. Nenhum endpoint: retorna sem inserir ([09:34] Bruno: "nem insere").
3. Para cada endpoint: renderiza o payload (seção "Contratos públicos") e mede o corpo serializado. Até 64 KB: insere uma linha `PENDING`, `attempts = 0`, `next_attempt_at = now()`. Acima de 64 KB: não trunca nem envia; grava direto em `webhook_dead_letter` com `reason = WEBHOOK_PAYLOAD_TOO_LARGE` e loga o erro (ver ERR-04).
4. Qualquer erro sobe e a transação inteira faz rollback ([09:40] Bruno).

### FLX-03 · Processamento pelo worker

1. A cada 2 s ([09:09] Diego): em transação curta, seleciona até N linhas (`N` proposta: 10) com `status IN (PENDING, FAILED)` e `next_attempt_at <= now()`, ordenadas por `created_at`, e marca `PROCESSING`. Com um único worker não há disputa; `SELECT ... FOR UPDATE SKIP LOCKED` fica como preparação para escala futura (não exigido agora).
2. Para cada linha, fora de qualquer transação: assina o corpo, faz o `POST` com timeout de 10 s ([09:42] Diego) e grava uma linha em `webhook_deliveries`.
3. 2xx: `DELIVERED`.

### FLX-04 · Retry com backoff

Em falha com `attempts < 5`: `status = FAILED`, `attempts += 1`, `last_error`, `next_attempt_at = now() + intervalo[attempts]`.

| Chamada | Momento após a 1ª falha | Espera antes dela |
|---|---|---|
| 1 (inicial) | — | — |
| 2 (retentativa 1) | 1 min | 1 min |
| 3 (retentativa 2) | 6 min | 5 min |
| 4 (retentativa 3) | 36 min | 30 min |
| 5 (retentativa 4) | 2 h 36 min | 2 h |
| 6 (retentativa 5) | 14 h 36 min | 12 h |

Intervalos: [09:17] Diego. Contagem: PREM-01.

### FLX-05 · DLQ

Falha na 6ª chamada (`attempts = 5`): em uma transação, insere em `webhook_dead_letter` (payload, `reason = last_error`, `failed_at`) e remove a linha da outbox ([09:18] Diego). Loga `webhook_moved_to_dlq`.

### FLX-06 · Replay manual

`POST /admin/webhooks/dead-letter/:id/replay` com `requireRole('ADMIN')`: em uma transação, reinsere na outbox como `PENDING` com o **mesmo** `id`/`event_id` e o mesmo payload, `attempts = 0`, e preenche `replayed_by_id`/`replayed_at`; loga `webhook_replay_requested` com `userId` ([09:36] Sofia). Replay de entrada já reprocessada responde 409 (proposta; ver questão em aberto Q-03).

### FLX-07 · Rotação de segredo

`POST /webhooks/:id/rotate-secret`: copia `secret` para `previous_secret`, define `previous_secret_expires_at = now() + 24 h` ([09:21] Sofia), gera novo segredo e o devolve.

## Contratos públicos

Rotas relativas a `/api/v1`. Todas exigem `Authorization: Bearer <JWT>` e usam `Content-Type: application/json` quando há corpo. C, W, D e E representam UUIDs de cliente, endpoint, entrada de DLQ e evento. Caminhos citados na reunião: `POST/PATCH/DELETE/GET` de cadastro ([09:31] Marcos, [09:33] Bruno), `GET /webhooks/:id/deliveries` ([09:34] Marcos) e o replay ([09:18] Diego). Grafia dos campos, rota de rotação e códigos de sucesso são **proposta**.

| ID | Operação | Requisição de exemplo | Sucesso | Erros |
|---|---|---|---|---|
| CT-01 | `POST /webhooks` | `{"customer_id":"C","url":"https://cliente.example/oms","statuses":["SHIPPED","DELIVERED"]}` | `201` `{"id":"W","customer_id":"C","url":"https://cliente.example/oms","statuses":["SHIPPED","DELIVERED"],"active":true,"secret":"<gerado>"}` | 400 `WEBHOOK_INVALID_URL` / `VALIDATION_ERROR`, 401, 404 `NOT_FOUND` (cliente) |
| CT-02 | `GET /webhooks?customer_id=C` | sem corpo | `200` `[{"id":"W","url":"https://cliente.example/oms","statuses":["SHIPPED"],"active":true}]` | 400, 401 |
| CT-03 | `PATCH /webhooks/W` | `{"statuses":["SHIPPED","DELIVERED"],"active":true}` | `200` `{"id":"W","statuses":["SHIPPED","DELIVERED"],"active":true}` | 400, 401, 404 `WEBHOOK_NOT_FOUND` |
| CT-04 | `DELETE /webhooks/W` | sem corpo | `204` corpo vazio | 401, 404 `WEBHOOK_NOT_FOUND` |
| CT-05 | `POST /webhooks/W/rotate-secret` | sem corpo | `200` `{"secret":"<novo>","previous_valid_until":"2026-06-02T10:00:00Z"}` | 401, 404 `WEBHOOK_NOT_FOUND` |
| CT-06 | `GET /webhooks/W/deliveries` | sem corpo | `200` até 100 entradas, mais recentes primeiro (exemplo abaixo) | 401, 404 `WEBHOOK_NOT_FOUND` |
| CT-07 | `POST /admin/webhooks/dead-letter/D/replay` | sem corpo; JWT com `role = ADMIN` | `202` `{"event_id":"E","state":"pending"}` | 401, 403 `FORBIDDEN`, 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND`, 409 `WEBHOOK_ALREADY_REPLAYED` |

Resposta de `CT-06`:

```json
[{"event_id":"E","attempt":1,"result":"delivered","payload":{"event_id":"E","to_status":"SHIPPED"},"response":{"status":204,"body":""},"duration_ms":84,"created_at":"2026-06-01T10:00:02Z"}]
```

### CT-08 · POST de saída para a URL cadastrada

Headers ([09:44] Diego, [09:44] Sofia):

| Header | Valor |
|---|---|
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento (igual a `event_id` do corpo; estável em retentativas e replay) |
| `X-Webhook-Id` | id do cadastro, para clientes com vários endpoints |
| `X-Timestamp` | instante do envio (ISO 8601), para o cliente detectar replay attack |
| `X-Signature` | HMAC-SHA256 dos bytes do corpo com o segredo do endpoint ([09:22] Sofia); formato textual (proposta): `sha256=<hex>` |

Corpo ([09:43] Diego), sem itens do pedido; o cliente consulta `GET /orders/:id` se precisar:

```json
{"event_id":"51a0b330-a43d-46e3-a859-f82707ecc587","event_type":"order.status_changed","timestamp":"2026-06-01T10:00:00Z","order_id":"932d916f-f3db-422e-bc86-4e54cbbdf6f7","order_number":"ORD-000023","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"31639ff4-28e3-42dc-8c4a-26c40991b771","total_cents":12500}
```

O `timestamp` do corpo é o da transição (snapshot); o `X-Timestamp` é o da tentativa. Respostas esperadas do receptor: `2xx` = entregue (PREM-02); qualquer outra = falha com retry.

## Matriz de erros

| ID | Código | HTTP / efeito | Condição | Fonte |
|---|---|---|---|---|
| ERR-01 | `WEBHOOK_NOT_FOUND` | 404 | Endpoint inexistente em PATCH, DELETE, rotação ou histórico | [09:28] Bruno |
| ERR-02 | `WEBHOOK_INVALID_URL` | 400 | URL sem `https://` no cadastro ou edição | [09:28] Bruno, [09:23] Sofia |
| ERR-03 | `WEBHOOK_SECRET_REQUIRED` | Falha interna do worker, registrada na entrega sem POST | Endpoint sem segredo no momento de assinar | [09:28] Bruno |
| ERR-04 | `WEBHOOK_PAYLOAD_TOO_LARGE` | Na publicação: não trunca nem envia; registra o evento direto na DLQ com esse motivo e loga erro | Corpo serializado acima de 64 KB | [09:23] Sofia, [09:24] Larissa |
| ERR-05 | `WEBHOOK_DELIVERY_TIMEOUT` | Registrado em `webhook_deliveries`; agenda retry | Receptor não responde em 10 s | [09:42] Diego |
| ERR-06 | `WEBHOOK_DELIVERY_FAILED` | Registrado em `webhook_deliveries`; agenda retry | Resposta não-2xx ou erro de rede (proposta de código) | [09:15] Diego |
| ERR-07 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Replay de id inexistente na DLQ | [09:18] Diego |
| ERR-08 | `WEBHOOK_ALREADY_REPLAYED` | 409 | Replay de entrada já reprocessada (proposta, Q-03) | [09:36] Sofia (auditoria) |

Token ausente ou inválido e papel insuficiente continuam com `UNAUTHORIZED` (401) e `FORBIDDEN` (403) do middleware existente. Envelope: `{"error":{"code":"WEBHOOK_NOT_FOUND","message":"Webhook not found"}}`.

Sobre ERR-04: Sofia defende "erra" em vez de truncar ([09:23] Sofia) e Larissa fecha "erro caso ultrapasse" ([09:24] Larissa). A reunião não disse onde o erro aparece. Este FDD **não** bloqueia a mudança de status por causa do tamanho (a outbox existe para desacoplar a transição da entrega, [09:06] Diego): o evento vai para a DLQ com o motivo, fica investigável e não é transmitido. Como o payload exclui itens, "nenhum evento nosso vai chegar perto disso" ([09:24] Diego). Ver Q-04.

## Estratégias de resiliência

| ID | Mecanismo | Parâmetro | Fonte |
|---|---|---|---|
| RES-01 | Timeout HTTP por chamada | 10 s | [09:42] Diego |
| RES-02 | Retentativa com backoff exponencial | 1 min, 5 min, 30 min, 2 h, 12 h; 5 retentativas (PREM-01) | [09:17] Diego, [09:17] Larissa |
| RES-03 | Fallback: DLQ persistida + replay manual auditado | tabela `webhook_dead_letter` | [09:18] Diego, [09:36] Sofia |
| RES-04 | Isolamento da transação do pedido | outbox; nenhuma chamada HTTP dentro da transação | [09:06] Diego |
| RES-05 | Worker independente da API | processo separado; reinício da API não afeta | [09:11] Diego |
| RES-06 | Recuperação de linhas presas em `PROCESSING` após queda do worker | **proposta:** ao iniciar e a cada ciclo, linhas `PROCESSING` com `updated_at` acima de 60 s voltam a `PENDING` (pode gerar reentrega, coberta por at-least-once) | proposta; base: [09:24] Diego |
| RES-07 | Limite de tamanho | 64 KB, sem truncar; excedente vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` | [09:24] Larissa |

Fallback por e-mail está fora desta fase (EXC-01).

## Observabilidade

### Métricas (proposta de nomes; a reunião não escolheu backend de métricas)

| ID | Métrica | Uso |
|---|---|---|
| OBS-M1 | `webhook_e2e_latency_seconds` (commit da transição → 2xx do receptor), p50/p95/p99 | OBJ01 do PRD |
| OBS-M2 | `webhook_outbox_oldest_pending_age_seconds` | Alarme de worker parado ou atrasado |
| OBS-M3 | `webhook_delivery_duration_ms` por endpoint | Receptores lentos |
| OBS-M4 | `webhook_delivery_total{result}` (`delivered`, `failed`, `timeout`) | Taxa de falha |
| OBS-M5 | `webhook_dead_letter_total` e volume atual da DLQ | Fila manual a tratar |

### Logs (Pino existente, JSON)

Eventos: `webhook_event_enqueued`, `webhook_delivery_attempt`, `webhook_delivery_succeeded`, `webhook_delivery_failed`, `webhook_moved_to_dlq`, `webhook_replay_requested` (com `userId` do ADMIN, [09:36] Sofia), `webhook_secret_rotated`. Campos comuns: `eventId`, `webhookId`, `orderId`, `attempt`, `durationMs`, `responseStatus`. **Nunca** logar `secret`, `previous_secret` nem o header `X-Signature` (vazamento em log já ocorreu do lado de cliente, [09:22] Diego).

### Tracing

O projeto não tem biblioteca de tracing (as dependências em [package.json](../package.json) incluem Pino, não OpenTelemetry). Proposta: usar o `event_id` como identificador de correlação entre publicação (log da API), tentativas (logs do worker), `webhook_deliveries`, DLQ e replay; quando houver `req.id` do [request-logger](../src/middlewares/request-logger.middleware.ts), registrá-lo em `webhook_event_enqueued`. Adotar OpenTelemetry fica para decisão posterior.

## Dependências e compatibilidade

- **Banco:** migration com as quatro tabelas aplicada antes de ativar a publicação em `changeStatus`.
- **Processo:** `npm run worker` em execução contínua, com a mesma `DATABASE_URL` da API.
- **Biblioteca:** `crypto` nativo do Node para HMAC e geração de segredo; cliente HTTP nativo (`fetch` com `AbortSignal.timeout(10_000)`, Node ≥ 20 conforme `engines` do [package.json](../package.json)). Nenhuma dependência nova.
- **Compatibilidade de `changeStatus`:** a assinatura e o retorno não mudam. O controller ([order.controller.ts](../src/modules/orders/order.controller.ts)) continua respondendo 200 com o pedido atualizado; consumidores atuais não precisam enviar campos novos.

| Cenário de regressão | Resultado esperado |
|---|---|
| Nenhum endpoint cadastrado, todos inativos ou sem inscrição no novo status | Mudança confirmada com os efeitos atuais e zero linhas na outbox |
| Destinos inscritos, worker parado | Mudança confirmada; uma linha `PENDING` por destino; processadas quando o worker voltar |
| Falha na consulta de destinos ou na gravação da outbox | Rollback completo, inclusive estoque e histórico |
| Transição inválida | Mesmo `InvalidStatusTransitionError` de hoje; nada gravado |

## Critérios de aceite técnicos

| ID | Critério verificável |
|---|---|
| CAT-01 | Dois endpoints do mesmo cliente, um inscrito em `SHIPPED` e outro só em `DELIVERED`: mudar para `SHIPPED` gera exatamente uma linha na outbox; cliente sem cadastro gera zero. |
| CAT-02 | Forçar erro na inserção da outbox: pedido, histórico e estoque ficam no estado anterior e a API responde erro. |
| CAT-03 | Receptor de teste recebe o POST com os cinco headers, `X-Signature` verificável com o segredo, corpo sem itens; mudar o pedido de novo antes do envio não altera o payload já enfileirado (snapshot). |
| CAT-04 | Receptor que processa e não responde em 10 s: a retentativa chega com o mesmo `X-Event-Id` e corpo idêntico. |
| CAT-05 | Com relógio controlado: 6 chamadas nos instantes 0, 1 min, 6 min, 36 min, 2 h 36 min e 14 h 36 min; após a 6ª falha a linha está em `webhook_dead_letter` e não na outbox. |
| CAT-06 | Replay como OPERATOR → 403; como ADMIN → 202, linha `PENDING` com o mesmo id e log com `userId`. |
| CAT-07 | Receptor lento além de 10 s → tentativa registrada como `timeout` e retry agendado. |
| CAT-08 | Após rotação, assinatura com segredo novo é aceita pelo cliente de referência; a anterior é aceita até 24 h e recusada depois. |
| CAT-09 | Cadastro com `http://` → 400 `WEBHOOK_INVALID_URL`. |
| CAT-10 | Payload acima de 64 KB (fixture de teste) → nenhuma chamada HTTP, transição confirmada e entrada na DLQ com `reason = WEBHOOK_PAYLOAD_TOO_LARGE`. |
| CAT-11 | Reiniciar a API com eventos pendentes não interrompe o worker; parar o worker acumula pendências que são enviadas quando ele volta. |
| CAT-12 | `GET /webhooks/W/deliveries` devolve no máximo 100 entradas, com resultado, payload, resposta e duração. |
| CAT-13 | Latência ponta a ponta p95 < 10 s no ensaio de aceite com receptor disponível (OBJ01). |

## Riscos e mitigação

| ID | Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|---|
| RT-01 | Crescimento contínuo da outbox e do histórico (sem arquivamento nesta fase) | Alta | Médio: consultas do worker ficam lentas | Índices por estado e `created_at`; lote pequeno ([09:08] Diego); métrica OBS-M2; arquivamento planejado (EXC-04) |
| RT-02 | Worker parado sem ninguém perceber | Média | Alto: clientes deixam de receber | Processo supervisionado; alarme em OBS-M2 |
| RT-03 | Receptor lento consome o ciclo do único worker | Média | Médio: atraso para outros clientes | Timeout de 10 s; lote pequeno; métrica OBS-M3; escala futura por partição ([09:13] Diego) |
| RT-04 | Vazamento de segredo em log do OMS | Baixa | Alto | Proibição explícita de logar segredo e assinatura; revisão de segurança ([09:46] Sofia) |
| RT-05 | Linha presa em `PROCESSING` após queda | Média | Médio: evento não sai | RES-06; at-least-once tolera a reentrega |
| RT-06 | Evento posterior do mesmo pedido entregue antes de um anterior em retry | Média | Baixo: clientes não pedem ordem global ([09:14] Marcos) | Documentar no portal; `timestamp` da transição no corpo permite ao cliente ordenar; ver RFC |
| RT-07 | Usuário cadastra endpoint para cliente que não representa | Média | Alto: vazamento de dados entre clientes | Qualquer papel autenticado nesta fase ([09:37] Sofia); vínculo usuário-cliente a definir na revisão de segurança (Q-01) |

## Questões em aberto para a revisão do design

| ID | Questão |
|---|---|
| Q-01 | Como autorizar um usuário sobre um `customer_id` (o modelo `User` não tem vínculo com `Customer`). |
| Q-02 | Formato da assinatura durante as 24 h de convivência de segredos (uma assinatura com a chave nova ou duas). |
| Q-03 | Resultado de dois replays da mesma entrada (proposta: 409). |
| Q-04 | Payload acima de 64 KB: confirmar o registro direto na DLQ (proposta atual) em vez de bloquear a transição. |
| Q-05 | O que fazer com pendências de um endpoint removido ou desativado. |
| Q-06 | Confirmar PREM-01 (contagem de tentativas). |
