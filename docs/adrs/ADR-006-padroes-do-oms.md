# ADR-006 · Reusar os padrões existentes do OMS no módulo de webhooks

| Campo | Valor |
|---|---|
| Status | Aceita (decidida na reunião técnica; implementação futura) |
| Data da decisão | Reunião técnica de quinta-feira, [09:30] (a transcrição não registra o dia do mês) |
| Data do registro | 19/12/2026, revisado em 21/12/2026 |
| Decisores | Larissa (Tech Lead), Bruno (Pedidos) |
| Consultados | Diego (Plataforma) |
| Relacionadas | [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-assinatura-por-endpoint.md), [ADR-005](ADR-005-worker-separado.md) |

## Contexto e problema

O OMS tem convenções claras: cada domínio é um módulo em `src/modules/<domínio>` com `controller`, `service`, `repository`, `routes` e `schemas` ([09:27] Bruno; ex.: [src/modules/orders/](../../src/modules/orders/order.routes.ts)). Os erros derivam de [AppError](../../src/shared/errors/app-error.ts), com subclasses como `InvalidStatusTransitionError` e `InsufficientStockError` em [http-errors.ts](../../src/shared/errors/http-errors.ts) e códigos como `INVALID_STATUS_TRANSITION` ([09:28] Bruno). O logger é Pino ([shared/logger](../../src/shared/logger/index.ts)) e o [error.middleware.ts](../../src/middlewares/error.middleware.ts) trata `AppError`, `ZodError` e erros conhecidos do Prisma ([09:29] Bruno). A autorização por papel usa `requireRole` de [auth.middleware.ts](../../src/middlewares/auth.middleware.ts) ([09:36] Larissa). O roteamento é montado em [src/routes/index.ts](../../src/routes/index.ts). A questão é se o módulo de webhooks segue essas convenções ou cria as suas.

## Drivers da decisão

- Consistência para quem mantém e opera o OMS (mesmo envelope de erro, mesmos logs).
- Velocidade: prazo de três sprints ([09:47] Larissa).
- Não introduzir dependências novas ([09:29] Bruno).

## Opções consideradas

1. **Subsistema próprio** com validação, logger e formato de erro independentes. Opção plausível, não defendida na reunião; incluída para explicitar o custo evitado.
2. **Reuso máximo** dos padrões existentes ([09:30] Larissa).

## Decisão

**Opção 2.** "Reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros" ([09:30] Larissa). Concretamente:

- Módulo `src/modules/webhooks/` com `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts` e `webhook.schemas.ts` ([09:27] Bruno), registrado em `buildApiRouter` de [src/routes/index.ts](../../src/routes/index.ts) e instanciado em `buildControllers` de [src/app.ts](../../src/app.ts).
- Erros como subclasses de `AppError` com prefixo `WEBHOOK_` ([09:29] Larissa), por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno).
- Validação com Zod via [validate.middleware.ts](../../src/middlewares/validate.middleware.ts); a regra de HTTPS é validação de schema, não decisão arquitetural ([09:23] Sofia).
- Logs com Pino ([09:29] Bruno); replay protegido por `requireRole('ADMIN')` ([09:36] Larissa).
- IDs UUID como no resto do projeto ([09:51] Larissa).

## Consequências

**Positivas**

- O cliente da API recebe o mesmo envelope `{"error":{"code","message","details"}}` que já conhece.
- Nenhuma dependência nova; o middleware de erro "vai pegar nossos erros sem precisar mudar nada" ([09:29] Bruno).
- Revisão de código mais rápida: o revisor reconhece a estrutura.

**Negativas (trade-offs aceitos)**

- O módulo herda limitações das convenções atuais. Exemplo concreto: o `validate.middleware.ts` converte qualquer `ZodError` em `VALIDATION_ERROR`; para devolver `WEBHOOK_INVALID_URL` será preciso validar a URL no service ou mapear esse caso específico (detalhado no FDD), sem alterar o middleware compartilhado.
- O worker não é um módulo HTTP; o padrão controller/routes não se aplica a ele e a lógica fica em `webhook.processor.ts` ([09:28] Bruno), uma extensão da convenção.
- Mudanças futuras nas convenções globais afetam também o módulo de webhooks.

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. Subsistema próprio | Liberdade para modelar erros específicos de entrega | Duplica logger, envelope e validação; dois padrões para operar |
| 2. Reuso máximo (escolhida) | Consistência, zero dependência nova, prazo menor | Herda limitações (ex.: mapeamento de erro Zod) |

## Confirmação

- Revisão de código: nenhum `new Error` cru no módulo; todos os erros de domínio estendem `AppError` e usam prefixo `WEBHOOK_`.
- Teste de contrato: `GET /api/v1/webhooks/<uuid-inexistente>` retorna 404 com `code = WEBHOOK_NOT_FOUND` no envelope padrão.

## Mais informações

- Fontes: [09:23] Sofia, [09:27] Bruno, [09:28] Bruno, [09:29] Larissa, [09:29] Bruno, [09:30] Larissa, [09:36] Larissa, [09:51] Larissa.
- Integração arquivo a arquivo: [FDD](../FDD.md), seção "Integração com o sistema existente".
- Rastreabilidade: [TRACKER](../TRACKER.md).
