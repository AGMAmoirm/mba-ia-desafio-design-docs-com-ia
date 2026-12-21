# Rastreabilidade dos webhooks

Os IDs RF, RN, OBJ e EX correspondem aos itens do PRD. As linhas da RFC e do FDD usam o resumo para localizar a passagem. Os timestamps apontam para a [transcrição](../TRANSCRICAO.md). No FDD, a fonte sustenta o comportamento; grafia, status HTTP, instrumentação e questões de revisão são propostas de desenho. A cobertura de caminhos e timestamps pode ser verificada separadamente do juízo sobre o conteúdo.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-001 | [docs/adrs/ADR-001-outbox-no-mysql.md](adrs/ADR-001-outbox-no-mysql.md) | Decisão | Registrar o evento na transação do pedido | TRANSCRICAO | [09:06] Diego |
| ADR-002 | [docs/adrs/ADR-002-retentativas-e-dlq.md](adrs/ADR-002-retentativas-e-dlq.md) | Decisão | Limitar retentativas e preservar a falha terminal | TRANSCRICAO | [09:17] Larissa |
| ADR-003 | [docs/adrs/ADR-003-assinatura-por-endpoint.md](adrs/ADR-003-assinatura-por-endpoint.md) | Decisão | Assinar o corpo com uma chave por destino | TRANSCRICAO | [09:22] Sofia |
| ADR-004 | [docs/adrs/ADR-004-entrega-e-deduplicacao.md](adrs/ADR-004-entrega-e-deduplicacao.md) | Decisão | Identificar reentregas pelo UUID do evento | TRANSCRICAO | [09:25] Diego |
| ADR-005 | [docs/adrs/ADR-005-worker-separado.md](adrs/ADR-005-worker-separado.md) | Decisão | Consultar a outbox em um processo independente | TRANSCRICAO | [09:11] Diego |
| ADR-006 | [docs/adrs/ADR-006-padroes-do-oms.md](adrs/ADR-006-padroes-do-oms.md) | Decisão | Estender os padrões de módulo do OMS | TRANSCRICAO | [09:30] Larissa |
| RF01 | [docs/PRD.md](PRD.md) | Requisito funcional | Gerar o segredo no OMS e devolvê-lo ao cadastrar o destino | TRANSCRICAO | [09:31] Marcos |
| RF02 | [docs/PRD.md](PRD.md) | Requisito funcional | Editar o cadastro e os status de interesse de cada destino. | TRANSCRICAO | [09:33] Bruno |
| RF03 | [docs/PRD.md](PRD.md) | Requisito funcional | Remover uma inscrição quando o cliente encerrar a integração. | TRANSCRICAO | [09:33] Bruno |
| RF04 | [docs/PRD.md](PRD.md) | Requisito funcional | Listar as inscrições de um cliente para que ele confira sua configuração. | TRANSCRICAO | [09:33] Bruno |
| RF05 | [docs/PRD.md](PRD.md) | Requisito funcional | Na transição de pedido, selecionar os endpoints ativos do cliente inscritos no novo status. Ausência de assinantes produz zero notificações. | TRANSCRICAO | [09:34] Bruno |
| RF06 | [docs/PRD.md](PRD.md) | Requisito funcional | Enviar o evento de saída com os dados da transição, identificador e total. O cliente consulta o pedido quando precisar dos itens. | TRANSCRICAO | [09:43] Diego |
| RF07 | [docs/PRD.md](PRD.md) | Requisito funcional | Permitir rotação do segredo por endpoint, com convivência da chave anterior durante 24 horas. | TRANSCRICAO | [09:21] Sofia |
| RF08 | [docs/PRD.md](PRD.md) | Requisito funcional | Consultar as últimas 100 entregas de um endpoint, incluindo resultado, payload, resposta e tempo de resposta. | TRANSCRICAO | [09:34] Marcos |
| RF09 | [docs/PRD.md](PRD.md) | Requisito funcional | Recuperar falhas transitórias com retentativas espaçadas e preservar a falha terminal para investigação. | TRANSCRICAO | [09:18] Diego |
| RF10 | [docs/PRD.md](PRD.md) | Requisito funcional | Permitir replay manual ao administrador e registrar quem solicitou o reenvio. | TRANSCRICAO | [09:36] Sofia |
| OBJ01 | [docs/PRD.md](PRD.md) | Critério de produto | Recepção em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| CTX | [docs/PRD.md](PRD.md) | Critério de produto | Três parceiros e risco de migração | TRANSCRICAO | [09:00] Marcos |
| EX01 | [docs/PRD.md](PRD.md) | Critério de produto | Adiar e-mail | TRANSCRICAO | [09:37] Larissa |
| EX02 | [docs/PRD.md](PRD.md) | Critério de produto | Excluir painel | TRANSCRICAO | [09:40] Larissa |
| EX03 | [docs/PRD.md](PRD.md) | Critério de produto | Observar taxa | TRANSCRICAO | [09:39] Diego |
| RN01 | [docs/PRD.md](PRD.md) | Critério de produto | Exigir HTTPS | TRANSCRICAO | [09:23] Sofia |
| RN02 | [docs/PRD.md](PRD.md) | Critério de produto | Teto de 64 KB | TRANSCRICAO | [09:24] Larissa |
| RN03 | [docs/PRD.md](PRD.md) | Critério de produto | Atomicidade | TRANSCRICAO | [09:40] Bruno |
| RN04 | [docs/PRD.md](PRD.md) | Critério de produto | Identidade estável | TRANSCRICAO | [09:26] Larissa |
| PR-PRAZO | [docs/PRD.md](PRD.md) | Critério de produto | Três sprints | TRANSCRICAO | [09:47] Larissa |
| PR-REV | [docs/PRD.md](PRD.md) | Critério de produto | Revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| PR-ATLAS | [docs/PRD.md](PRD.md) | Critério de produto | Pedido de fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PR-R1 | [docs/PRD.md](PRD.md) | Critério de produto | Manutenção prolongada | TRANSCRICAO | [09:16] Diego |
| PR-R2 | [docs/PRD.md](PRD.md) | Critério de produto | Vazamento em log de cliente | TRANSCRICAO | [09:22] Diego |
| PR-CLI | [docs/PRD.md](PRD.md) | Critério de produto | customer_id explícito | TRANSCRICAO | [09:32] Larissa |
| RFC-01 | [docs/RFC.md](RFC.md) | Revisão arquitetural | Chamada síncrona descartada | TRANSCRICAO | [09:04] Bruno |
| RFC-02 | [docs/RFC.md](RFC.md) | Revisão arquitetural | Redis Streams descartado | TRANSCRICAO | [09:07] Diego |
| RFC-03 | [docs/RFC.md](RFC.md) | Revisão arquitetural | Trigger descartada | TRANSCRICAO | [09:09] Diego |
| RFC-04 | [docs/RFC.md](RFC.md) | Revisão arquitetural | Exactly-once descartado | TRANSCRICAO | [09:25] Diego |
| RFC-05 | [docs/RFC.md](RFC.md) | Revisão arquitetural | Taxa depende de observação | TRANSCRICAO | [09:39] Larissa |
| RFC-06 | [docs/RFC.md](RFC.md) | Revisão arquitetural | Escala e partição futuras | TRANSCRICAO | [09:13] Diego |
| RFC-07 | [docs/RFC.md](RFC.md) | Revisão arquitetural | Arquivamento futuro | TRANSCRICAO | [09:08] Diego |
| RFC-08 | [docs/RFC.md](RFC.md) | Revisão arquitetural | Retrato do pedido na origem | TRANSCRICAO | [09:52] Larissa |
| RFC-09 | [docs/RFC.md](RFC.md) | Revisão arquitetural | Portal orienta deduplicação | TRANSCRICAO | [09:26] Marcos |
| FDD-1 | [docs/FDD.md](FDD.md) | Especificação | Filtro ao inserir | TRANSCRICAO | [09:34] Bruno |
| FDD-2 | [docs/FDD.md](FDD.md) | Especificação | Publicação recebe tx | TRANSCRICAO | [09:41] Bruno |
| FDD-3 | [docs/FDD.md](FDD.md) | Especificação | UUID da outbox | TRANSCRICAO | [09:51] Larissa |
| FDD-4 | [docs/FDD.md](FDD.md) | Especificação | Snapshot | TRANSCRICAO | [09:52] Diego |
| FDD-5 | [docs/FDD.md](FDD.md) | Especificação | Índices e lote pequeno | TRANSCRICAO | [09:08] Diego |
| FDD-6 | [docs/FDD.md](FDD.md) | Especificação | Polling de 2 s | TRANSCRICAO | [09:09] Diego |
| FDD-7 | [docs/FDD.md](FDD.md) | Especificação | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-8 | [docs/FDD.md](FDD.md) | Especificação | Progressão das cinco esperas | TRANSCRICAO | [09:17] Diego |
| FDD-9 | [docs/FDD.md](FDD.md) | Especificação | Persistência na DLQ e replay | TRANSCRICAO | [09:18] Diego |
| FDD-10 | [docs/FDD.md](FDD.md) | Especificação | Auditoria e ADMIN | TRANSCRICAO | [09:36] Sofia |
| FDD-11 | [docs/FDD.md](FDD.md) | Especificação | Criar destino | TRANSCRICAO | [09:31] Marcos |
| FDD-12 | [docs/FDD.md](FDD.md) | Especificação | Editar, listar e remover | TRANSCRICAO | [09:33] Bruno |
| FDD-13 | [docs/FDD.md](FDD.md) | Especificação | Rotação de segredo | TRANSCRICAO | [09:21] Sofia |
| FDD-14 | [docs/FDD.md](FDD.md) | Especificação | Histórico e duração | TRANSCRICAO | [09:34] Marcos |
| FDD-15 | [docs/FDD.md](FDD.md) | Especificação | JSON sem itens | TRANSCRICAO | [09:43] Diego |
| FDD-16 | [docs/FDD.md](FDD.md) | Especificação | Cabeçalhos e timestamp | TRANSCRICAO | [09:44] Diego |
| FDD-17 | [docs/FDD.md](FDD.md) | Especificação | Identificação do endpoint | TRANSCRICAO | [09:44] Sofia |
| FDD-18 | [docs/FDD.md](FDD.md) | Especificação | Teto do corpo | TRANSCRICAO | [09:24] Larissa |
| FDD-19 | [docs/FDD.md](FDD.md) | Especificação | Prefixo de erros | TRANSCRICAO | [09:29] Larissa |
| FDD-20 | [docs/FDD.md](FDD.md) | Especificação | Logger e middleware | TRANSCRICAO | [09:29] Bruno |
| FDD-21 | [docs/FDD.md](FDD.md) | Especificação | Ordenação limitada | TRANSCRICAO | [09:13] Larissa |
| FDD-22 | [docs/FDD.md](FDD.md) | Especificação | Prisma por processo | TRANSCRICAO | [09:30] Bruno |
| FDD-23 | [docs/FDD.md](FDD.md) | Especificação | CRUD autenticado | TRANSCRICAO | [09:37] Sofia |
| FDD-24 | [docs/FDD.md](FDD.md) | Especificação | Somente outbound | TRANSCRICAO | [09:02] Marcos |
| FDD-25 | [docs/FDD.md](FDD.md) | Proposta de observabilidade | Correlacionar etapas pelo ID é proposta do FDD; a fala fundamenta somente o UUID para deduplicação | TRANSCRICAO | [09:25] Diego |
| COD-1 | [docs/FDD.md](FDD.md) | Integração | changeStatus preserva transação, estoque, histórico e retorno do pedido atualizado | CODIGO | [src/modules/orders/order.service.ts](../src/modules/orders/order.service.ts) |
| COD-2 | [docs/FDD.md](FDD.md) | Integração | order.status.ts | CODIGO | [src/modules/orders/order.status.ts](../src/modules/orders/order.status.ts) |
| COD-3 | [docs/FDD.md](FDD.md) | Integração | schema.prisma | CODIGO | [prisma/schema.prisma](../prisma/schema.prisma) |
| COD-4 | [docs/FDD.md](FDD.md) | Integração | auth.middleware.ts | CODIGO | [src/middlewares/auth.middleware.ts](../src/middlewares/auth.middleware.ts) |
| COD-5 | [docs/FDD.md](FDD.md) | Integração | app-error.ts | CODIGO | [src/shared/errors/app-error.ts](../src/shared/errors/app-error.ts) |
| COD-6 | [docs/FDD.md](FDD.md) | Integração | error.middleware.ts | CODIGO | [src/middlewares/error.middleware.ts](../src/middlewares/error.middleware.ts) |
| COD-7 | [docs/FDD.md](FDD.md) | Integração | database.ts | CODIGO | [src/config/database.ts](../src/config/database.ts) |
| COD-8 | [docs/FDD.md](FDD.md) | Integração | app.ts | CODIGO | [src/app.ts](../src/app.ts) |
| COD-9 | [docs/FDD.md](FDD.md) | Integração | index.ts | CODIGO | [src/shared/logger/index.ts](../src/shared/logger/index.ts) |
| COD-10 | [docs/FDD.md](FDD.md) | Integração | O controller responde HTTP 200 com o pedido atualizado | CODIGO | [src/modules/orders/order.controller.ts](../src/modules/orders/order.controller.ts) |
| FDD-26 | [docs/FDD.md](FDD.md) | Contrato | Informar o cliente no corpo ou caminho do cadastro | TRANSCRICAO | [09:32] Larissa |
| FDD-27 | [docs/FDD.md](FDD.md) | Restrição | A ata também declara um teto de cinco tentativas | TRANSCRICAO | [09:17] Larissa |
| RF01-CLI | [docs/PRD.md](PRD.md) | Requisito funcional | RF01 usa o cliente indicado explicitamente na requisição | TRANSCRICAO | [09:32] Larissa |
