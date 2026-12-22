# Rastreabilidade dos webhooks

Cada linha liga um item com ID dos documentos à sua origem. Para `TRANSCRICAO`, a localização é `[hh:mm] Nome` da fala que sustenta o item na [transcrição](../TRANSCRICAO.md); para `CODIGO`, o caminho do arquivo real. Quando o FDD faz uma **proposta** (nome de métrica, código HTTP de sucesso, caminho de rota não ditado), a linha aponta a fala ou o arquivo que fundamenta a necessidade e o resumo diz "proposta".

Totais: 218 linhas, 191 com fonte TRANSCRICAO e 27 com fonte CODIGO. A verificação automática está descrita em [VALIDACAO.md](VALIDACAO.md).

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-001 | [docs/adrs/ADR-001-outbox-no-mysql.md](adrs/ADR-001-outbox-no-mysql.md) | Decisão | Outbox no MySQL gravada na mesma transação de changeStatus | TRANSCRICAO | [09:08] Larissa |
| ADR-001-ALT1 | [docs/adrs/ADR-001-outbox-no-mysql.md](adrs/ADR-001-outbox-no-mysql.md) | Alternativa descartada | HTTP síncrono na transação do pedido | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT2 | [docs/adrs/ADR-001-outbox-no-mysql.md](adrs/ADR-001-outbox-no-mysql.md) | Alternativa descartada | Redis Streams exigiria infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| ADR-001-COD | [docs/adrs/ADR-001-outbox-no-mysql.md](adrs/ADR-001-outbox-no-mysql.md) | Integração | Ponto de extensão em OrderService.changeStatus | CODIGO | [src/modules/orders/order.service.ts](../src/modules/orders/order.service.ts) |
| ADR-002 | [docs/adrs/ADR-002-retentativas-e-dlq.md](adrs/ADR-002-retentativas-e-dlq.md) | Decisão | 5 tentativas com backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| ADR-002-DLQ | [docs/adrs/ADR-002-retentativas-e-dlq.md](adrs/ADR-002-retentativas-e-dlq.md) | Decisão | DLQ em tabela separada com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-002-ALT1 | [docs/adrs/ADR-002-retentativas-e-dlq.md](adrs/ADR-002-retentativas-e-dlq.md) | Alternativa descartada | Três tentativas cobrem só ~30 min | TRANSCRICAO | [09:16] Diego |
| ADR-002-ALT2 | [docs/adrs/ADR-002-retentativas-e-dlq.md](adrs/ADR-002-retentativas-e-dlq.md) | Alternativa descartada | Retentativa indefinida deixa evento pendurado | TRANSCRICAO | [09:15] Diego |
| ADR-002-PREM | [docs/adrs/ADR-002-retentativas-e-dlq.md](adrs/ADR-002-retentativas-e-dlq.md) | Premissa | "Quase 15 horas" sustenta 5 retentativas após a chamada inicial | TRANSCRICAO | [09:17] Diego |
| ADR-002-TO | [docs/adrs/ADR-002-retentativas-e-dlq.md](adrs/ADR-002-retentativas-e-dlq.md) | Trade-off | Cliente fora por mais de ~15 h depende de replay; considerado aceitável | TRANSCRICAO | [09:17] Marcos |
| ADR-003 | [docs/adrs/ADR-003-assinatura-por-endpoint.md](adrs/ADR-003-assinatura-por-endpoint.md) | Decisão | HMAC-SHA256 sobre o corpo, segredo por endpoint, rotação com 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-003-ALT1 | [docs/adrs/ADR-003-assinatura-por-endpoint.md](adrs/ADR-003-assinatura-por-endpoint.md) | Alternativa descartada | Segredo global: se vaza um, vaza tudo | TRANSCRICAO | [09:21] Sofia |
| ADR-003-REV | [docs/adrs/ADR-003-assinatura-por-endpoint.md](adrs/ADR-003-assinatura-por-endpoint.md) | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| ADR-004 | [docs/adrs/ADR-004-entrega-e-deduplicacao.md](adrs/ADR-004-entrega-e-deduplicacao.md) | Decisão | At-least-once com X-Event-Id para deduplicação no cliente | TRANSCRICAO | [09:26] Larissa |
| ADR-004-ALT1 | [docs/adrs/ADR-004-entrega-e-deduplicacao.md](adrs/ADR-004-entrega-e-deduplicacao.md) | Alternativa descartada | Exactly-once exigiria coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| ADR-004-TO | [docs/adrs/ADR-004-entrega-e-deduplicacao.md](adrs/ADR-004-entrega-e-deduplicacao.md) | Trade-off | Deduplicação passa a ser responsabilidade do cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-004-COD | [docs/adrs/ADR-004-entrega-e-deduplicacao.md](adrs/ADR-004-entrega-e-deduplicacao.md) | Restrição | IDs UUID Char(36) como nos modelos existentes | CODIGO | [prisma/schema.prisma](../prisma/schema.prisma) |
| ADR-005 | [docs/adrs/ADR-005-worker-separado.md](adrs/ADR-005-worker-separado.md) | Decisão | Worker em polling de 2 s; latência mínima de 2 s aceita | TRANSCRICAO | [09:10] Larissa |
| ADR-005-PROC | [docs/adrs/ADR-005-worker-separado.md](adrs/ADR-005-worker-separado.md) | Decisão | Worker em processo separado da API | TRANSCRICAO | [09:11] Diego |
| ADR-005-ALT1 | [docs/adrs/ADR-005-worker-separado.md](adrs/ADR-005-worker-separado.md) | Alternativa descartada | Trigger MySQL não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| ADR-005-COD | [docs/adrs/ADR-005-worker-separado.md](adrs/ADR-005-worker-separado.md) | Integração | Worker usa createPrismaClient com a mesma DATABASE_URL | CODIGO | [src/config/database.ts](../src/config/database.ts) |
| ADR-006 | [docs/adrs/ADR-006-padroes-do-oms.md](adrs/ADR-006-padroes-do-oms.md) | Decisão | Reuso de AppError, Pino, error middleware, módulos e Zod | TRANSCRICAO | [09:30] Larissa |
| ADR-006-COD | [docs/adrs/ADR-006-padroes-do-oms.md](adrs/ADR-006-padroes-do-oms.md) | Integração | Erros WEBHOOK_* estendem AppError | CODIGO | [src/shared/errors/app-error.ts](../src/shared/errors/app-error.ts) |
| ADR-006-COD2 | [docs/adrs/ADR-006-padroes-do-oms.md](adrs/ADR-006-padroes-do-oms.md) | Integração | Subclasses de erro existentes como modelo (InvalidStatusTransitionError) | CODIGO | [src/shared/errors/http-errors.ts](../src/shared/errors/http-errors.ts) |
| CTX-01 | [docs/PRD.md](PRD.md) | Contexto | Polling em GET /orders é lento e caro para os clientes | TRANSCRICAO | [09:00] Marcos |
| CTX-02 | [docs/PRD.md](PRD.md) | Contexto | Atlas pode migrar para concorrente | TRANSCRICAO | [09:00] Marcos |
| CTX-03 | [docs/PRD.md](PRD.md) | Restrição | Transação de mudança de status já é pesada | TRANSCRICAO | [09:04] Bruno |
| CEN-01 | [docs/PRD.md](PRD.md) | Cenário de uso | Transportadora assina só SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| CEN-02 | [docs/PRD.md](PRD.md) | Cenário de uso | Cliente com vários endpoints usa X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| CEN-03 | [docs/PRD.md](PRD.md) | Cenário de uso | Manutenção de 2 h coberta por retentativa | TRANSCRICAO | [09:16] Diego |
| CEN-04 | [docs/PRD.md](PRD.md) | Cenário de uso | Vazamento de segredo e rotação com 24 h | TRANSCRICAO | [09:22] Diego |
| CEN-05 | [docs/PRD.md](PRD.md) | Cenário de uso | Cliente descarta duplicata pelo X-Event-Id | TRANSCRICAO | [09:26] Marcos |
| CEN-06 | [docs/PRD.md](PRD.md) | Cenário de uso | Investigação pelo histórico e replay da DLQ | TRANSCRICAO | [09:34] Marcos |
| OBJ01 | [docs/PRD.md](PRD.md) | Objetivo e métrica | Entrega em menos de 10 s (p95 é a estatística proposta) | TRANSCRICAO | [09:02] Marcos |
| OBJ02 | [docs/PRD.md](PRD.md) | Objetivo e métrica | Três sprints incluindo revisão de segurança | TRANSCRICAO | [09:47] Larissa |
| EX01 | [docs/PRD.md](PRD.md) | Fora de escopo | E-mail de falha adiado para próxima fase | TRANSCRICAO | [09:37] Larissa |
| EX02 | [docs/PRD.md](PRD.md) | Fora de escopo | Dashboard visual é projeto separado | TRANSCRICAO | [09:40] Larissa |
| EX03 | [docs/PRD.md](PRD.md) | Fora de escopo | Rate limiting: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| EX04 | [docs/PRD.md](PRD.md) | Fora de escopo | Arquivamento de entregues (~30 dias) | TRANSCRICAO | [09:08] Diego |
| EX05 | [docs/PRD.md](PRD.md) | Fora de escopo | Ordem global e múltiplos workers | TRANSCRICAO | [09:13] Larissa |
| EX06 | [docs/PRD.md](PRD.md) | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| RF01 | [docs/PRD.md](PRD.md) | Requisito Funcional | Cadastrar endpoint com customer_id explícito na requisição | TRANSCRICAO | [09:32] Larissa |
| RF01-SEC | [docs/PRD.md](PRD.md) | Requisito Funcional | Segredo gerado pelo OMS e devolvido na criação | TRANSCRICAO | [09:31] Marcos |
| RF02 | [docs/PRD.md](PRD.md) | Requisito Funcional | Editar cadastro e filtros de status | TRANSCRICAO | [09:33] Bruno |
| RF03 | [docs/PRD.md](PRD.md) | Requisito Funcional | Remover cadastro | TRANSCRICAO | [09:33] Bruno |
| RF04 | [docs/PRD.md](PRD.md) | Requisito Funcional | Listar cadastros de um cliente | TRANSCRICAO | [09:33] Bruno |
| RF05 | [docs/PRD.md](PRD.md) | Requisito Funcional | Filtrar inscritos na inserção; sem inscritos não insere | TRANSCRICAO | [09:34] Bruno |
| RF06 | [docs/PRD.md](PRD.md) | Requisito Funcional | Payload JSON enxuto sem itens | TRANSCRICAO | [09:43] Diego |
| RF07 | [docs/PRD.md](PRD.md) | Requisito Funcional | Rotação de segredo com 24 h de convivência | TRANSCRICAO | [09:21] Sofia |
| RF08 | [docs/PRD.md](PRD.md) | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| RF09 | [docs/PRD.md](PRD.md) | Requisito Funcional | Retentativa automática e DLQ | TRANSCRICAO | [09:18] Diego |
| RF10 | [docs/PRD.md](PRD.md) | Requisito Funcional | Replay manual por ADMIN com registro do ator | TRANSCRICAO | [09:36] Sofia |
| RF11 | [docs/PRD.md](PRD.md) | Requisito Funcional | Headers X-Event-Id, X-Signature, X-Timestamp, Content-Type | TRANSCRICAO | [09:44] Diego |
| RF11-WID | [docs/PRD.md](PRD.md) | Requisito Funcional | Header X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| RN01 | [docs/PRD.md](PRD.md) | Requisito Não Funcional | HTTPS obrigatório validado no schema Zod | TRANSCRICAO | [09:23] Sofia |
| RN02 | [docs/PRD.md](PRD.md) | Requisito Não Funcional | Limite de 64 KB com erro | TRANSCRICAO | [09:24] Larissa |
| RN03 | [docs/PRD.md](PRD.md) | Requisito Não Funcional | Atomicidade entre status e evento | TRANSCRICAO | [09:40] Bruno |
| RN04 | [docs/PRD.md](PRD.md) | Requisito Não Funcional | At-least-once com identificador estável | TRANSCRICAO | [09:26] Larissa |
| RN05 | [docs/PRD.md](PRD.md) | Requisito Não Funcional | Polling de 2 s | TRANSCRICAO | [09:10] Larissa |
| RN06 | [docs/PRD.md](PRD.md) | Requisito Não Funcional | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| RN07 | [docs/PRD.md](PRD.md) | Requisito Não Funcional | 5 retentativas com backoff exponencial | TRANSCRICAO | [09:17] Larissa |
| RN08 | [docs/PRD.md](PRD.md) | Restrição | Ordem só por pedido com um único worker | TRANSCRICAO | [09:13] Larissa |
| RN09 | [docs/PRD.md](PRD.md) | Requisito Não Funcional | Worker em processo separado | TRANSCRICAO | [09:11] Diego |
| DEP-01 | [docs/PRD.md](PRD.md) | Dependência | Dois dias úteis de revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| DEP-02 | [docs/PRD.md](PRD.md) | Dependência | Portal do desenvolvedor documenta integração | TRANSCRICAO | [09:40] Marcos |
| DEP-03 | [docs/PRD.md](PRD.md) | Dependência | Atlas pediu fim de novembro; PM confirma prazo | TRANSCRICAO | [09:45] Marcos |
| DEP-04 | [docs/PRD.md](PRD.md) | Restrição | MySQL existente, sem infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| RISCO-01 | [docs/PRD.md](PRD.md) | Risco | Cliente indisponível por horas | TRANSCRICAO | [09:16] Diego |
| RISCO-02 | [docs/PRD.md](PRD.md) | Risco | Vazamento de segredo | TRANSCRICAO | [09:22] Diego |
| RISCO-03 | [docs/PRD.md](PRD.md) | Risco | Cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| RISCO-04 | [docs/PRD.md](PRD.md) | Risco | Prazo de três sprints | TRANSCRICAO | [09:46] Larissa |
| RISCO-05 | [docs/PRD.md](PRD.md) | Risco | Rajadas sobre o receptor | TRANSCRICAO | [09:38] Diego |
| CA-01 | [docs/PRD.md](PRD.md) | Critério de aceitação | Filtro por status entre dois endpoints | TRANSCRICAO | [09:33] Marcos |
| CA-02 | [docs/PRD.md](PRD.md) | Critério de aceitação | Rollback mantém pedido e histórico | TRANSCRICAO | [09:40] Bruno |
| CA-03 | [docs/PRD.md](PRD.md) | Critério de aceitação | OBJ01 no ensaio de aceite | TRANSCRICAO | [09:02] Marcos |
| CA-04 | [docs/PRD.md](PRD.md) | Critério de aceitação | Retentativas, DLQ, replay ADMIN e 403 para operador | TRANSCRICAO | [09:36] Sofia |
| CA-05 | [docs/PRD.md](PRD.md) | Critério de aceitação | Assinatura antes e depois da rotação | TRANSCRICAO | [09:21] Sofia |
| CA-06 | [docs/PRD.md](PRD.md) | Critério de aceitação | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| CA-07 | [docs/PRD.md](PRD.md) | Critério de aceitação | Histórico com até 100 envios | TRANSCRICAO | [09:34] Marcos |
| PRD-TST | [docs/PRD.md](PRD.md) | Estratégia de testes | Testes com o Vitest já configurado no projeto | CODIGO | [vitest.config.ts](../vitest.config.ts) |
| RFC-META | [docs/RFC.md](RFC.md) | Metadado | Revisores = participantes; sessão de revisão do design | TRANSCRICAO | [09:50] Larissa |
| RFC-01 | [docs/RFC.md](RFC.md) | Alternativa descartada | Chamada síncrona na transação | TRANSCRICAO | [09:04] Bruno |
| RFC-02 | [docs/RFC.md](RFC.md) | Alternativa descartada | Redis Streams | TRANSCRICAO | [09:07] Diego |
| RFC-03 | [docs/RFC.md](RFC.md) | Alternativa descartada | Trigger MySQL | TRANSCRICAO | [09:09] Diego |
| RFC-04 | [docs/RFC.md](RFC.md) | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-05 | [docs/RFC.md](RFC.md) | Questão em aberto | Taxa de saída depende de observação | TRANSCRICAO | [09:39] Larissa |
| RFC-06 | [docs/RFC.md](RFC.md) | Questão em aberto | Escala e partição por order_id | TRANSCRICAO | [09:13] Diego |
| RFC-07 | [docs/RFC.md](RFC.md) | Questão em aberto | Retenção e arquivamento | TRANSCRICAO | [09:08] Diego |
| RFC-08 | [docs/RFC.md](RFC.md) | Decisão | Snapshot do pedido na inserção | TRANSCRICAO | [09:52] Larissa |
| RFC-09 | [docs/RFC.md](RFC.md) | Dependência | Portal orienta deduplicação | TRANSCRICAO | [09:26] Marcos |
| OT-01 | [docs/FDD.md](FDD.md) | Objetivo técnico | Evento atômico com a transição | TRANSCRICAO | [09:40] Bruno |
| OT-02 | [docs/FDD.md](FDD.md) | Objetivo técnico | Entrega abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| OT-03 | [docs/FDD.md](FDD.md) | Objetivo técnico | At-least-once | TRANSCRICAO | [09:26] Larissa |
| OT-04 | [docs/FDD.md](FDD.md) | Objetivo técnico | Tolerar ~15 h de indisponibilidade | TRANSCRICAO | [09:17] Diego |
| OT-05 | [docs/FDD.md](FDD.md) | Restrição | Sem infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| EXC-01 | [docs/FDD.md](FDD.md) | Fora de escopo | E-mail de aviso | TRANSCRICAO | [09:37] Larissa |
| EXC-02 | [docs/FDD.md](FDD.md) | Fora de escopo | Rate limiting | TRANSCRICAO | [09:39] Larissa |
| EXC-03 | [docs/FDD.md](FDD.md) | Fora de escopo | Dashboard | TRANSCRICAO | [09:40] Larissa |
| EXC-04 | [docs/FDD.md](FDD.md) | Fora de escopo | Arquivamento | TRANSCRICAO | [09:08] Diego |
| EXC-05 | [docs/FDD.md](FDD.md) | Fora de escopo | Múltiplos workers e ordem global | TRANSCRICAO | [09:13] Larissa |
| EXC-06 | [docs/FDD.md](FDD.md) | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| PREM-01 | [docs/FDD.md](FDD.md) | Premissa | 5 tentativas = 5 retentativas (até 6 chamadas) | TRANSCRICAO | [09:17] Diego |
| PREM-01B | [docs/FDD.md](FDD.md) | Premissa | Teto declarado de 5 tentativas no resumo final | TRANSCRICAO | [09:48] Larissa |
| PREM-02 | [docs/FDD.md](FDD.md) | Premissa | Sucesso = 2xx em até 10 s (critério 2xx é proposta) | TRANSCRICAO | [09:42] Diego |
| PREM-03 | [docs/FDD.md](FDD.md) | Premissa | Um único worker | TRANSCRICAO | [09:12] Diego |
| PREM-04 | [docs/FDD.md](FDD.md) | Premissa | customer_id no corpo ou caminho, não no JWT | TRANSCRICAO | [09:32] Larissa |
| PREM-04B | [docs/FDD.md](FDD.md) | Premissa | CRUD liberado a qualquer papel autenticado nesta fase | TRANSCRICAO | [09:37] Sofia |
| PREM-04C | [docs/FDD.md](FDD.md) | Restrição | JWT contém apenas sub, email e role | CODIGO | [src/middlewares/auth.middleware.ts](../src/middlewares/auth.middleware.ts) |
| PREM-05 | [docs/FDD.md](FDD.md) | Premissa | Payload renderizado na inserção (snapshot) | TRANSCRICAO | [09:52] Bruno |
| INT-01 | [docs/FDD.md](FDD.md) | Integração | changeStatus chama publishWebhookEvent com o tx | CODIGO | [src/modules/orders/order.service.ts](../src/modules/orders/order.service.ts) |
| INT-01-T | [docs/FDD.md](FDD.md) | Decisão | Função publishWebhookEvent(tx, order, fromStatus, toStatus) | TRANSCRICAO | [09:41] Bruno |
| INT-01-T2 | [docs/FDD.md](FDD.md) | Decisão | Função pura recebendo tx, sem injetar repository | TRANSCRICAO | [09:41] Diego |
| INT-02 | [docs/FDD.md](FDD.md) | Integração | Máquina de estados inalterada; transição inválida não gera evento | CODIGO | [src/modules/orders/order.status.ts](../src/modules/orders/order.status.ts) |
| INT-03 | [docs/FDD.md](FDD.md) | Integração | Novos modelos Prisma e reuso do enum OrderStatus | CODIGO | [prisma/schema.prisma](../prisma/schema.prisma) |
| INT-04 | [docs/FDD.md](FDD.md) | Integração | authenticate nas rotas e requireRole('ADMIN') no replay | CODIGO | [src/middlewares/auth.middleware.ts](../src/middlewares/auth.middleware.ts) |
| INT-04-T | [docs/FDD.md](FDD.md) | Decisão | Reaproveitar requireRole com role ADMIN no replay | TRANSCRICAO | [09:36] Larissa |
| INT-05 | [docs/FDD.md](FDD.md) | Integração | Erros WEBHOOK_* como subclasses de AppError | CODIGO | [src/shared/errors/app-error.ts](../src/shared/errors/app-error.ts) |
| INT-05B | [docs/FDD.md](FDD.md) | Integração | Modelo de subclasse de erro existente | CODIGO | [src/shared/errors/http-errors.ts](../src/shared/errors/http-errors.ts) |
| INT-06 | [docs/FDD.md](FDD.md) | Integração | Error middleware serializa AppError sem mudança | CODIGO | [src/middlewares/error.middleware.ts](../src/middlewares/error.middleware.ts) |
| INT-07 | [docs/FDD.md](FDD.md) | Integração | validate converte ZodError em VALIDATION_ERROR; URL https checada no service | CODIGO | [src/middlewares/validate.middleware.ts](../src/middlewares/validate.middleware.ts) |
| INT-08 | [docs/FDD.md](FDD.md) | Integração | Registrar /webhooks e /admin/webhooks em buildApiRouter | CODIGO | [src/routes/index.ts](../src/routes/index.ts) |
| INT-09 | [docs/FDD.md](FDD.md) | Integração | Instanciar controller/service/repository em buildControllers | CODIGO | [src/app.ts](../src/app.ts) |
| INT-10 | [docs/FDD.md](FDD.md) | Integração | src/worker.ts replica o bootstrap de server.ts sem Express | CODIGO | [src/server.ts](../src/server.ts) |
| INT-10B | [docs/FDD.md](FDD.md) | Integração | createPrismaClient para instância própria do worker | CODIGO | [src/config/database.ts](../src/config/database.ts) |
| INT-11 | [docs/FDD.md](FDD.md) | Integração | Logs com o Pino existente | CODIGO | [src/shared/logger/index.ts](../src/shared/logger/index.ts) |
| INT-12 | [docs/FDD.md](FDD.md) | Integração | Script worker no package.json (comando exato é proposta) | CODIGO | [package.json](../package.json) |
| INT-12-T | [docs/FDD.md](FDD.md) | Decisão | Nova entry-point src/worker.ts e script npm run worker | TRANSCRICAO | [09:11] Larissa |
| ARQ-01 | [docs/FDD.md](FDD.md) | Estrutura de arquivos | src/worker.ts como entry separada | TRANSCRICAO | [09:28] Bruno |
| ARQ-02 | [docs/FDD.md](FDD.md) | Estrutura de arquivos | Módulo src/modules/webhooks com controller, service, repository, routes, schemas | TRANSCRICAO | [09:27] Bruno |
| ARQ-03 | [docs/FDD.md](FDD.md) | Estrutura de arquivos | webhook.processor.ts com a lógica de envio | TRANSCRICAO | [09:28] Bruno |
| ARQ-04 | [docs/FDD.md](FDD.md) | Estrutura de arquivos | Padrão de módulo existente usado como molde | CODIGO | [src/modules/orders/order.routes.ts](../src/modules/orders/order.routes.ts) |
| DM-01 | [docs/FDD.md](FDD.md) | Modelo de dados | webhook_endpoints com url, secret, customer_id e ativo | TRANSCRICAO | [09:21] Bruno |
| DM-02 | [docs/FDD.md](FDD.md) | Modelo de dados | previous_secret válido por 24 h | TRANSCRICAO | [09:21] Sofia |
| DM-03 | [docs/FDD.md](FDD.md) | Modelo de dados | Estados pendente, processando, falhou, entregue | TRANSCRICAO | [09:08] Diego |
| DM-04 | [docs/FDD.md](FDD.md) | Modelo de dados | Índices em status e created_at; lote pequeno | TRANSCRICAO | [09:08] Diego |
| DM-05 | [docs/FDD.md](FDD.md) | Modelo de dados | PK UUID na outbox | TRANSCRICAO | [09:51] Larissa |
| DM-06 | [docs/FDD.md](FDD.md) | Modelo de dados | Payload snapshot na inserção | TRANSCRICAO | [09:52] Larissa |
| DM-07 | [docs/FDD.md](FDD.md) | Modelo de dados | webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| DM-08 | [docs/FDD.md](FDD.md) | Modelo de dados | webhook_deliveries com resultado, payload, resposta e duração | TRANSCRICAO | [09:34] Marcos |
| DM-09 | [docs/FDD.md](FDD.md) | Modelo de dados | Auditoria do replay (replayed_by_id) | TRANSCRICAO | [09:36] Sofia |
| DM-10 | [docs/FDD.md](FDD.md) | Modelo de dados | Convenções Char(36), uuid() e enum OrderStatus | CODIGO | [prisma/schema.prisma](../prisma/schema.prisma) |
| DM-11 | [docs/FDD.md](FDD.md) | Modelo de dados | statuses como lista de status de interesse | TRANSCRICAO | [09:33] Marcos |
| FLX-01 | [docs/FDD.md](FDD.md) | Fluxo | Cadastro com segredo gerado e devolvido | TRANSCRICAO | [09:31] Marcos |
| FLX-02 | [docs/FDD.md](FDD.md) | Fluxo | Inserção na outbox dentro da transação, filtrando inscritos | TRANSCRICAO | [09:34] Bruno |
| FLX-02B | [docs/FDD.md](FDD.md) | Fluxo | Rollback se a outbox falhar | TRANSCRICAO | [09:40] Bruno |
| FLX-03 | [docs/FDD.md](FDD.md) | Fluxo | Worker busca pendentes mais antigos a cada 2 s | TRANSCRICAO | [09:09] Diego |
| FLX-04 | [docs/FDD.md](FDD.md) | Fluxo | Retry com intervalos 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FLX-05 | [docs/FDD.md](FDD.md) | Fluxo | Mover para DLQ ao esgotar | TRANSCRICAO | [09:18] Diego |
| FLX-06 | [docs/FDD.md](FDD.md) | Fluxo | Replay recoloca como pendente e audita o ator | TRANSCRICAO | [09:36] Sofia |
| FLX-07 | [docs/FDD.md](FDD.md) | Fluxo | Rotação de segredo com 24 h | TRANSCRICAO | [09:21] Sofia |
| CT-01 | [docs/FDD.md](FDD.md) | Contrato | POST /webhooks devolve o segredo | TRANSCRICAO | [09:31] Marcos |
| CT-02 | [docs/FDD.md](FDD.md) | Contrato | GET de listagem por cliente | TRANSCRICAO | [09:33] Bruno |
| CT-03 | [docs/FDD.md](FDD.md) | Contrato | PATCH de edição | TRANSCRICAO | [09:33] Bruno |
| CT-04 | [docs/FDD.md](FDD.md) | Contrato | DELETE de remoção | TRANSCRICAO | [09:33] Bruno |
| CT-05 | [docs/FDD.md](FDD.md) | Contrato | Rotação de segredo pela API (caminho é proposta) | TRANSCRICAO | [09:21] Sofia |
| CT-06 | [docs/FDD.md](FDD.md) | Contrato | GET /webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| CT-07 | [docs/FDD.md](FDD.md) | Contrato | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| CT-08 | [docs/FDD.md](FDD.md) | Contrato | POST de saída com headers e corpo JSON | TRANSCRICAO | [09:44] Diego |
| CT-08B | [docs/FDD.md](FDD.md) | Contrato | Campos do corpo do evento | TRANSCRICAO | [09:43] Diego |
| CT-08C | [docs/FDD.md](FDD.md) | Contrato | X-Webhook-Id para cliente com vários endpoints | TRANSCRICAO | [09:44] Sofia |
| CT-08D | [docs/FDD.md](FDD.md) | Contrato | Assinatura HMAC-SHA256 em X-Signature | TRANSCRICAO | [09:20] Sofia |
| ERR-01 | [docs/FDD.md](FDD.md) | Erro | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| ERR-02 | [docs/FDD.md](FDD.md) | Erro | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:28] Bruno |
| ERR-03 | [docs/FDD.md](FDD.md) | Erro | WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| ERR-04 | [docs/FDD.md](FDD.md) | Erro | WEBHOOK_PAYLOAD_TOO_LARGE, sem truncar | TRANSCRICAO | [09:23] Sofia |
| ERR-05 | [docs/FDD.md](FDD.md) | Erro | WEBHOOK_DELIVERY_TIMEOUT após 10 s | TRANSCRICAO | [09:42] Diego |
| ERR-06 | [docs/FDD.md](FDD.md) | Erro | WEBHOOK_DELIVERY_FAILED (código proposto) agenda retry | TRANSCRICAO | [09:15] Diego |
| ERR-07 | [docs/FDD.md](FDD.md) | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND no replay | TRANSCRICAO | [09:18] Diego |
| ERR-08 | [docs/FDD.md](FDD.md) | Erro | WEBHOOK_ALREADY_REPLAYED (proposta) | TRANSCRICAO | [09:36] Sofia |
| ERR-PFX | [docs/FDD.md](FDD.md) | Restrição | Prefixo WEBHOOK_ para todos os códigos do módulo | TRANSCRICAO | [09:29] Larissa |
| ERR-ENV | [docs/FDD.md](FDD.md) | Integração | Envelope de erro existente | CODIGO | [src/middlewares/error.middleware.ts](../src/middlewares/error.middleware.ts) |
| RES-01 | [docs/FDD.md](FDD.md) | Resiliência | Timeout HTTP de 10 s | TRANSCRICAO | [09:42] Diego |
| RES-02 | [docs/FDD.md](FDD.md) | Resiliência | Backoff exponencial | TRANSCRICAO | [09:17] Diego |
| RES-03 | [docs/FDD.md](FDD.md) | Resiliência | DLQ e replay como fallback | TRANSCRICAO | [09:18] Diego |
| RES-04 | [docs/FDD.md](FDD.md) | Resiliência | Nenhuma chamada HTTP dentro da transação | TRANSCRICAO | [09:06] Diego |
| RES-05 | [docs/FDD.md](FDD.md) | Resiliência | Worker independente da API | TRANSCRICAO | [09:11] Diego |
| RES-06 | [docs/FDD.md](FDD.md) | Resiliência | Recuperar PROCESSING abandonado (proposta) apoiado em at-least-once | TRANSCRICAO | [09:24] Diego |
| RES-07 | [docs/FDD.md](FDD.md) | Resiliência | Limite de 64 KB | TRANSCRICAO | [09:24] Larissa |
| OBS-M1 | [docs/FDD.md](FDD.md) | Observabilidade | Latência ponta a ponta para OBJ01 | TRANSCRICAO | [09:02] Marcos |
| OBS-M2 | [docs/FDD.md](FDD.md) | Observabilidade | Idade da pendência mais antiga (worker parado) | TRANSCRICAO | [09:11] Diego |
| OBS-M3 | [docs/FDD.md](FDD.md) | Observabilidade | Duração HTTP por endpoint | TRANSCRICAO | [09:42] Diego |
| OBS-M4 | [docs/FDD.md](FDD.md) | Observabilidade | Entregas por resultado | TRANSCRICAO | [09:34] Marcos |
| OBS-M5 | [docs/FDD.md](FDD.md) | Observabilidade | Volume da DLQ | TRANSCRICAO | [09:18] Diego |
| OBS-LOG | [docs/FDD.md](FDD.md) | Observabilidade | Logs com Pino | TRANSCRICAO | [09:29] Bruno |
| OBS-LOG-AUD | [docs/FDD.md](FDD.md) | Observabilidade | Log de quem fez o replay | TRANSCRICAO | [09:36] Sofia |
| OBS-LOG-SEC | [docs/FDD.md](FDD.md) | Restrição | Nunca logar segredo (vazamento em log já ocorreu) | TRANSCRICAO | [09:22] Diego |
| OBS-TRACE | [docs/FDD.md](FDD.md) | Observabilidade | Correlação por event_id (proposta) | TRANSCRICAO | [09:25] Diego |
| OBS-TRACE-COD | [docs/FDD.md](FDD.md) | Observabilidade | req.id do request-logger como correlação de origem | CODIGO | [src/middlewares/request-logger.middleware.ts](../src/middlewares/request-logger.middleware.ts) |
| DEPC-01 | [docs/FDD.md](FDD.md) | Restrição | changeStatus continua respondendo 200 com o pedido | CODIGO | [src/modules/orders/order.controller.ts](../src/modules/orders/order.controller.ts) |
| DEPC-02 | [docs/FDD.md](FDD.md) | Dependência | Node >= 20 permite fetch com timeout sem dependência nova | CODIGO | [package.json](../package.json) |
| DEPC-03 | [docs/FDD.md](FDD.md) | Restrição | Mesmo banco, mesma DATABASE_URL, outro processo | TRANSCRICAO | [09:30] Bruno |
| CAT-01 | [docs/FDD.md](FDD.md) | Critério de aceitação | Filtro de inscrição e zero eventos sem inscritos | TRANSCRICAO | [09:34] Bruno |
| CAT-02 | [docs/FDD.md](FDD.md) | Critério de aceitação | Rollback completo se a outbox falhar | TRANSCRICAO | [09:40] Bruno |
| CAT-03 | [docs/FDD.md](FDD.md) | Critério de aceitação | Headers, assinatura e snapshot | TRANSCRICAO | [09:52] Larissa |
| CAT-04 | [docs/FDD.md](FDD.md) | Critério de aceitação | Mesmo X-Event-Id na reentrega | TRANSCRICAO | [09:25] Diego |
| CAT-05 | [docs/FDD.md](FDD.md) | Critério de aceitação | 6 chamadas nos instantes acordados e DLQ | TRANSCRICAO | [09:17] Diego |
| CAT-06 | [docs/FDD.md](FDD.md) | Critério de aceitação | Replay só para ADMIN, com auditoria | TRANSCRICAO | [09:36] Sofia |
| CAT-07 | [docs/FDD.md](FDD.md) | Critério de aceitação | Timeout de 10 s agenda retry | TRANSCRICAO | [09:42] Diego |
| CAT-08 | [docs/FDD.md](FDD.md) | Critério de aceitação | Rotação com 24 h | TRANSCRICAO | [09:21] Sofia |
| CAT-09 | [docs/FDD.md](FDD.md) | Critério de aceitação | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| CAT-10 | [docs/FDD.md](FDD.md) | Critério de aceitação | Payload acima de 64 KB não é enviado | TRANSCRICAO | [09:24] Larissa |
| CAT-11 | [docs/FDD.md](FDD.md) | Critério de aceitação | Reinício da API não afeta o worker | TRANSCRICAO | [09:11] Diego |
| CAT-12 | [docs/FDD.md](FDD.md) | Critério de aceitação | Histórico limitado a 100 | TRANSCRICAO | [09:34] Marcos |
| CAT-13 | [docs/FDD.md](FDD.md) | Critério de aceitação | p95 abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| RT-01 | [docs/FDD.md](FDD.md) | Risco | Crescimento da outbox sem arquivamento | TRANSCRICAO | [09:07] Bruno |
| RT-02 | [docs/FDD.md](FDD.md) | Risco | Worker parado | TRANSCRICAO | [09:11] Diego |
| RT-03 | [docs/FDD.md](FDD.md) | Risco | Receptor lento consome o único worker | TRANSCRICAO | [09:42] Diego |
| RT-04 | [docs/FDD.md](FDD.md) | Risco | Segredo em log | TRANSCRICAO | [09:22] Diego |
| RT-05 | [docs/FDD.md](FDD.md) | Risco | Linha presa em PROCESSING | TRANSCRICAO | [09:24] Diego |
| RT-06 | [docs/FDD.md](FDD.md) | Risco | Ordem do mesmo pedido durante retry | TRANSCRICAO | [09:12] Diego |
| RT-06B | [docs/FDD.md](FDD.md) | Trade-off | Clientes não pediram ordem global | TRANSCRICAO | [09:14] Marcos |
| RT-07 | [docs/FDD.md](FDD.md) | Risco | Cadastro para cliente que o usuário não representa | TRANSCRICAO | [09:37] Sofia |
| Q-01 | [docs/FDD.md](FDD.md) | Questão em aberto | Vínculo usuário-cliente; endurecer depois | TRANSCRICAO | [09:37] Sofia |
| Q-02 | [docs/FDD.md](FDD.md) | Questão em aberto | Assinatura durante a convivência de segredos | TRANSCRICAO | [09:22] Sofia |
| Q-03 | [docs/FDD.md](FDD.md) | Questão em aberto | Replay duplicado | TRANSCRICAO | [09:36] Sofia |
| Q-04 | [docs/FDD.md](FDD.md) | Questão em aberto | Onde aplicar o erro de 64 KB | TRANSCRICAO | [09:24] Larissa |
| Q-05 | [docs/FDD.md](FDD.md) | Questão em aberto | Pendências de endpoint removido | TRANSCRICAO | [09:33] Bruno |
| Q-06 | [docs/FDD.md](FDD.md) | Questão em aberto | Confirmar a contagem de tentativas na revisão | TRANSCRICAO | [09:50] Larissa |
